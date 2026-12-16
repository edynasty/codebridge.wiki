# 守护进程装配、CLI 与隧道托管

> 解析 codebridged 的 CLI 子命令分发、Config 环境变量与路径派生、Daemon 装配启动与优雅停机顺序，以及 Unix Socket Streamable HTTP MCP 鉴权入口、本地 mcp-stdio 代理过滤、SQLite Store 领域接口契约和 OpenAI tunnel-client 子进程托管与热切换机制。修改守护进程生命周期、入口鉴权、本地桥接或隧道监管前应先阅读本条目。

## 组件边界与依赖方向

`codebridged` 是每用户单实例守护进程，由 `/cmd/codebridged/`（组合根与 CLI 入口）和 `/internal/daemon/`（核心运行时与端口抽象）组成。组合根负责打开 `modules/runtime` 的 SQLite 存储、构造 `modules/agentprovider` 适配器并注入 `daemon.Config`；`/internal/daemon/` 本身不直接导入底层存储实现，仅依赖 `store.go` 定义的窄接口契约，并通过 `modules/hostipc` 提供 Unix Socket 传输与对端凭证校验（[`cmd/codebridged/main.go:144-201`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L144-L201)、[`internal/daemon/store.go:13-59`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L13-L59)）。所有网络与 IPC 监听均绑定到 `0700` 运行目录下的 Unix Socket，不监听任何 TCP 端口（[`internal/daemon/daemon.go:341-387`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L341-L387)、[`internal/daemon/ingress.go:82-160`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L82-L160)）。

```mermaid
flowchart LR
    CLI["codebridged CLI (main.go)"] -->|"run"| RunDaemon["runDaemon + Config"]
    CLI -->|"files-only"| FilesOnly["runFilesOnly (files_only.go)"]
    CLI -->|"mcp-stdio"| StdioBridge["mcpStdioBridge (mcpstdio.go)"]
    CLI -->|"ctl"| HostIPCClient["hostipc.Dial"]
    CLI -->|"probe / msg"| ProbeMCP["daemon.ProbeMCP"]
    CLI -->|"files"| FileCtrl["NativeFileAccess (files-control.sock)"]
    CLI -->|"tunnel doctor"| TunnelDoctor["TunnelSupervisor dry-run"]

    RunDaemon --> Daemon["Daemon (daemon.go)"]
    FilesOnly -->|"NativeFilesOnly=true"| Daemon

    Daemon --> Ingress["MCP Ingress (mcp.sock, ingressAuth)"]
    Daemon --> HostSrv["hostipc.Server (hostipc.sock)"]
    Daemon --> TunnelSup["TunnelSupervisor (tunnel.go)"]
    Daemon --> StorePort["Store & Optional Ports (store.go)"]

    TunnelSup -->|"env Bearer + Unix URL"| TunnelProc["tunnel-client child"]
    TunnelProc -->|"Bearer -> remote_ai"| Ingress
    StdioBridge -->|"Peer UID -> local_mcp"| Ingress
    ProbeMCP --> Ingress
    HostIPCClient --> HostSrv
```

## CLI 子命令分发

`main` 根据 `os.Args[1]` 分发子命令，未提供参数或未知命令均返回退出码 `2`（[`cmd/codebridged/main.go:34-99`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L34-L99)）：

- `run`（`runDaemon`）：加载环境与命令行配置，初始化轮转日志（`NewRotatingLogWriter`），在 `!cfg.NoStore` 时打开 `RuntimeDB` 并装配 `omp`/`codex`/`opencode` 三个 provider（通过 `agentEnvironment` 剔除 `cfg.Tunnel.TokenEnv`、`CODEBRIDGE_TUNNEL_TOKEN`、`CODEBRIDGE_TUNNEL_TOKEN_FILE` 与 `CODEBRIDGE_TUNNEL_CONTROL_PLANE_API_KEY_FILE`，并在 `DeniedEnvironment` 中双重禁止），随后构建 `Daemon` 并监听 `SIGINT`/`SIGTERM` 运行（[`cmd/codebridged/main.go:144-201`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L144-L201)、[`cmd/codebridged/agent_environment.go:10-20`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/agent_environment.go#L10-L20)）。
- `files-only`（`runFilesOnly`）：隔离的原生文件与健康服务。该路径刻意不调用 `ApplyEnv`，将默认 `DataDir` 切换至与默认目录同级的 `CodeBridgeNativeFiles`（Windows）或 `~/Library/Application Support/CodeBridgeNativeFiles`（其他平台），通过 `validateFilesOnlyPaths` 解析符号链接并强制所有运行路径及可选隧道密钥文件均位于独立 `DataDir` 内且禁止与主 `DataDir` 重叠，最后在 `service.lock` 上通过 `tryLockFile` / `unlockFile` 获取文件锁（失败则提示 `service already running`）（[`cmd/codebridged/files_only.go:19-96`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/files_only.go#L19-L96)、[`cmd/codebridged/files_only.go:153-187`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/files_only.go#L153-L187)）。
- `mcp-stdio`（`runMCPStdioWithIO`）：由 `parseMCPStdioArgs` 解析 `-socket`、`-allow-computer`、`-connect-timeout`、`-call-timeout`、`-max-frame-bytes`（上限 `16 MiB`）与 `-log`（警告日志只写 stderr 或文件，绝不写 stdout），再调用 `daemon.ServeMCPStdio` 桥接至运行中守护进程的 MCP Unix Socket（[`cmd/codebridged/main.go:520-595`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L520-L595)）。
- `ctl`（`runCtl`）：通过 `hostipc.Dial` 连接 `hostipc.sock`（默认角色 `diagnostics`，可选 `app`/`harness`），先向 stderr 打印握手摘要，再路由 `health|ping`（`MethodHealth`）、`smoke`（`MethodNativeHostSmoke`）、`probe`（`MethodPhase0Probe`）和 `call -method M -params JSON`（[`cmd/codebridged/main.go:341-413`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L341-L413)）。
- `tunnel`（`runTunnel`）：仅接受 `doctor` 子命令；构造无令牌的 `TunnelSupervisor` 输出 JSON 诊断报告（含解析后的 `args`、`server_url`、二进制可执行性与 `ControlPlaneKeyFile()` 检查结果；目标非目录且在 Windows 上或具备 `0111` 权限位时判定为可执行），传入 `-exec` 时以脱敏令牌环境变量执行 `<binary> --help`（[`cmd/codebridged/main.go:415-498`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L415-L498)）。
- `files`（`runFileAccess`，定义于 `file_access.go`）：本地紧急控制命令，通过 `files-control.sock` 调用 `daemon.NativeFileAccess`。尽管 `usage` 列出 `files status|grant|revoke`，实际仅允许 `status` 与 `revoke`（按 `-caller` 或 `-grant-id` 吊销），并明确拒绝在 CLI 执行 `grant`（持久授权仅限签名校验通过的 `CodeBridge.app`）（[`cmd/codebridged/main.go:34-99`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L34-L99)、[`cmd/codebridged/file_access.go:16-54`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/file_access.go#L16-L54)）。
- `msg` / `message`（`runMessage`，定义于 `dot.go`）：提供 `send|dispatch`、`list|inbox`、`wait`、`subs|subscriptions` 四个子命令，统一通过 `callLocalMessageTool` 以空令牌调用 `daemon.ProbeMCP`（归类为 `CallerLocalMCP`），分别转发到 `message_dispatch`、`message_list`、`message_wait` 与 `message_subscriptions`（[`cmd/codebridged/dot.go:16-86`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/dot.go#L16-L86)、[`cmd/codebridged/dot.go:150-225`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/dot.go#L150-L225)）。
- `probe`（`runProbe`）：仅接受 `ingress` 子命令，默认读取 `-token-file`（传 `-no-token` 走 `local_mcp` 路径）调用 `daemon.ProbeMCP`，对比 `-expect authorized|unauthorized` 并输出结构化结果及 `_meta`（不打印 bearer 密钥）（[`cmd/codebridged/main.go:232-302`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L232-L302)）。
- `smoke`（`runSmoke`）：仅接受 `native-host` 子命令，创建本地 `Daemon` 实例并在 2 分钟超时内运行 `RunNativeHostSmoke`，输出 JSON 报告（[`cmd/codebridged/main.go:203-230`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L203-L230)）。
- `agent-mcp-shim`：内部运行的浏览器回调 stdio 桥接，调用 `daemon.RunAgentMCPShim(ctx)`（[`cmd/codebridged/main.go:34-99`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L34-L99)）。

## Config 参数、环境变量与路径派生

配置覆盖遵循“默认值 -> 环境变量 -> CLI Flag -> 路径派生 -> 强校验”顺序，由 `configWithEnv` 统一驱动（[`cmd/codebridged/main.go:118-142`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L118-L142)）：

1. **默认值（`DefaultConfig`）**：通过 `defaultPlatformPaths()` 获取各平台默认的 `DataDir`、`RunDir`、`LogFile` 与 `PingCommand`，并在其下设置 `RuntimeDB`（`<DataDir>/runtime.db`）以及 `MCPSocket`、`HostSocket`、`Tunnel.HealthSocket`、`Tunnel.TokenFile`（均位于 `<RunDir>` 下）；设置 `ProtocolMinor`、`BrowserPolicyAsk`、固定签名与版本区间的专用 Chromium 身份约束、超时（`SmokeTimeout=10s`、`ProbeTimeout=60s`、`ShutdownGrace=5s`）及默认隧道配置（`Enabled=true`、`Subcommand="run"`、`TokenEnv=DefaultTunnelTokenEnv`、`RestartBackoff=2s`、`RestartBackoffMax=60s`）（[`internal/daemon/config.go:197-244`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/config.go#L197-L244)）。
2. **环境变量叠加与路径派生（`ApplyEnv` / `DerivePaths`）**：`ApplyEnv` 覆盖 `CODEBRIDGE_DATA_DIR`、`CODEBRIDGE_RUN_DIR`、`CODEBRIDGE_MCP_SOCKET`、`CODEBRIDGE_HOSTIPC_SOCKET`、`CODEBRIDGE_TUNNEL_*`、`CODEBRIDGE_BROWSER_*` 及布尔开关（`CODEBRIDGE_DISABLE_TUNNEL`、`CODEBRIDGE_NO_STORE`、`CODEBRIDGE_ENABLE_AGENT_TOOLS`、`CODEBRIDGE_WIDGET_SPIKE`、`CODEBRIDGE_PHASE0_DEBUG`）；随后 `configWithEnv` 通过 `fs.Visit` 和 `DerivedFlagEnv` 收集显式设置项，`DerivePaths` 将未显式指定的 `RuntimeDB` 派生自 `DataDir`，并将 `MCPSocket`、`HostSocket`、`Tunnel.HealthSocket`、`Tunnel.TokenFile` 派生自 `RunDir`（[`cmd/codebridged/main.go:118-142`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L118-L142)、[`internal/daemon/config.go:308-394`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/config.go#L308-L394)）。
3. **校验与前提约定（`Validate` / `ControlPlaneKeyFile`）**：`Validate` 要求 `MCPSocket != HostSocket`、`BrowserPolicy` 为 `ask|allow`、专用浏览器标识与构建区间合法、`BrowserOSCryptMode` 为 `login_keychain|mock_keychain`，并在 `BrowserExecutor.Enabled` 时校验 shim 绝对路径、可执行性（`isExecutableInfo`）与模型绑定。`Tunnel.Enabled` 且 `Tunnel.Binary == ""` 不会阻断启动（转为 `not_configured`），但非空时必须是绝对路径；`AppSigningConfigured` 检查 `AppTeamID` 与 `AppBundleID` 均非空；`ControlPlaneKeyFile` 仅检查文件存在、非目录、通过 `checkPrivateKeyModeAndOwner` 校验权限与属主并尝试打开验证可读性，绝不读取内容（[`internal/daemon/config.go:397-475`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/config.go#L397-L475)、[`internal/daemon/config.go:501-531`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/config.go#L501-L531)）。

## Daemon 装配、启动恢复与优雅停机

### 装配阶段（`daemon.New`）

`daemon.New` 依次完成：校验 `Config` 与 `NativeFilesOnly` 约束（禁止装配 `Agents`/`WidgetSpike`/`BrowserExecutor` 且要求 `NativeFileAuditStore`）、加载 `PreviewICEConfigFile`、生成 32 字节随机 hex 入口令牌 `newIngressToken()`、按需通过接口类型断言从 `cfg.Store` 装配各领域门禁（`nativeFiles`、`nativeShell`、`shellJobs`、`nativeComputer`、`preview`、`browser`、`approvals`、`mcpEvents`）并绑定 `secretRedactor` 输出脱敏和 `prepareBrowserExecution` 回调（[`internal/daemon/daemon.go:121-200`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L121-L200)、[`internal/daemon/daemon.go:202-253`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L202-L253)）。

随后读取 `<DataDir>/tunnel.json` 持久覆盖（`loadTunnelOverride`）：有效覆盖优先于 launchd 环境变量并标记 `tunnelSourceOverride`；格式错误仅记警告并回退到 launchd 配置。在非 `NativeFilesOnly` 模式下执行被动 TCC 守卫检查（`computerTCCGuard`），若守护进程持有系统 Computer 权限则 fail-closed 记录 `UNSAFE_DAEMON_COMPUTER_PERMISSION`。最后调用 `buildMCPServers()` 在启动期 fail-fast 暴露工具注册或 schema 错误（[`internal/daemon/daemon.go:121-200`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L121-L200)、[`internal/daemon/daemon.go:202-253`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L202-L253)）。

### 运行与启动前 fail-closed 恢复（`(*Daemon).Run`）

若 `NativeFilesOnly` 为真，直接进入 `runNativeFiles`：仅准备目录与令牌文件，启动 MCP 入口、`files-control.sock` 与可选隧道，不开启 Host IPC 也不触发其他领域恢复（[`internal/daemon/nativefilesonly.go:10-42`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefilesonly.go#L10-L42)）。

完整模式的 `Run` 严格在监听任何外部连接前完成五项 fail-closed 恢复，再开放入口并启动隧道（[`internal/daemon/daemon.go:258-335`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L258-L335)、[`internal/daemon/daemon.go:341-387`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L341-L387)）：

1. 创建并 `chmod 0700` `RunDir`/`DataDir`，写入 `0600` 令牌文件（退出时 `defer os.Remove`）。
2. 依次恢复并清理残留状态：`recoverBrowserDelegateWorkspaces` -> `recoverBrowserSessionsOnStartup` -> `recoverCredentialsOnStartup` -> `recoverComputerStateOnStartup` -> `approvals.expireAllPending`。
3. 构建并监听 `hostipc.Server`（使用 `verifyAppPeer` 委托 `verifyAppPeerPlatform` 做平台签名校验、`hostCapabilities` 按已注入的 Store 子接口动态宣告能力、`OnDisconnect: handleHostDisconnect`），启动 `startCompletionTail` 和 `startStoreMaintenance`（[`internal/daemon/daemon.go:258-335`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L258-L335)、[`internal/daemon/daemon.go:497-502`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L497-L502)）。
4. 启动 `startMCPIngress` 与 `startNativeFileControl`，在 `tunnelMu` 下保存 `runCtx` 并异步启动 `TunnelSupervisor`；随后通过 `appRoleConfigured(d.cfg)` 记录并校验 `app` 角色配置状态，未配置时打印 `signing_identity_not_configured` 告警并拒绝 `app` 角色（[`internal/daemon/daemon.go:341-387`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L341-L387)）。
5. 阻塞等待 `ctx.Done()` 或 `errCh` 首个致命监听错误（`reportErr` 通过 `errOnce` 去重）。

### 优雅停机顺序（`(*Daemon).shutdown`）

`shutdown` 由 `stopOnce` 保证幂等，总超时受 `cfg.ShutdownGrace` 约束，并按依赖反序释放资源（[`internal/daemon/daemon.go:389-449`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L389-L449)）：

1. 终止活跃原生 Shell 任务（`nativeShell.stopActive(true)`）并关闭 `files-control.sock`。
2. 停止隧道子进程（`sup.Stop()`），再优雅关闭 MCP HTTP 入口（`stopMCPIngress`，超时回退强制 `Close`）。
3. 关闭 `cfg.Agents`；在非 `NativeFilesOnly` 模式下关闭后台浏览器引擎（`shutdownBrowser`），并在 Store 关闭前持久化挂起 Computer 状态（`suspendComputerStateOnShutdown`）。
4. 取消 `completionCancel`/`maintenanceCancel`，关闭 `hostSrv` 与 `hostLn` 以解除出站推送阻塞，等待 `completionDone` 与 `maintenanceDone` 回收完毕。
5. 关闭 `cfg.Store`，最后删除 `MCPSocket`（以及非 `NativeFilesOnly` 下的 `HostSocket`）。

## Unix Socket Streamable HTTP MCP 入口鉴权

`startMCPIngress` 通过 `hostipc.ListenUnix` 监听 `MCPSocket`，在 `http.Server.ConnContext` 中对每条 `*net.UnixConn` 提取内核级 `hostipc.PeerCredentials` 存入 `connCredKey{}`，并配置 `ReadHeaderTimeout=10s`、`IdleTimeout=5m`（[`internal/daemon/ingress.go:82-160`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L82-L160)）。

`ingressHandler` 使用 `mcp.NewStreamableHTTPHandler`（`Stateless: true`、`MaxRequestBodyBytes: 4 MiB`），外层包裹 `handleMCPEventsIngress` 与 `ingressAuth`。路径检查位于 `ingressAuth` 内部：所有非 `/mcp` 路径（例如隧道 OAuth 发现探测）在通过鉴权后一律返回 `404`，确保不伪造 OAuth 元数据且鉴权策略覆盖发现请求（[`internal/daemon/ingress.go:26-69`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L26-L69)）。

`ingressAuth` 依次执行三道校验（[`internal/daemon/ingress.go:82-160`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L82-L160)）：

1. **Host 防重绑定检查（`hostAllowed`）**：剥离端口后仅允许 `localhost`、`127.0.0.1`、`::1`（大小写不敏感），否则返回 `403 Forbidden`。
2. **内核对端 UID 校验**：验证 `connCredKey{}` 存在且 `cred.UID == os.Getuid()`，不满足返回 `401 Unauthorized`。
3. **Bearer 令牌与调用方分级**：未携带 `Authorization` 头时归类为 `CallerLocalMCP`；携带 `Authorization` 时必须匹配 `Bearer ` 前缀并通过 `subtle.ConstantTimeCompare` 校验每启动随机生成的 `d.token`，校验失败返回 `401 Unauthorized`，通过则归类为 `CallerRemoteAI`。分类结果写入请求上下文，供 `d.serverForRequest` 路由到对应工具集。

## 本地 MCP Stdio 桥接与过滤机制

`ServeMCPStdio`（及泛化入口 `ServeMCPTransport`）将本地客户端的换行分隔 JSON-RPC（`mcp.IOTransport`，默认 `MaxFrameBytes=4 MiB`）代理到运行中守护进程的 Unix Socket，在启动期即执行带 `ConnectTimeout`（默认 `10s`）的 `syncTools`，若套接字不可达或 UID 被拒则立即 fail-closed 退出（[`internal/daemon/mcpstdio.go:105-179`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpstdio.go#L105-L179)）。

上游连接与转发策略包含以下安全边界（[`internal/daemon/mcpstdio.go:193-264`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpstdio.go#L193-L264)、[`internal/daemon/mcpstdio.go:278-357`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpstdio.go#L278-L357)、[`internal/daemon/mcpstdio.go:360-426`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpstdio.go#L360-L426)）：

- **零令牌本地身份**：`getUpstream` 通过自定义 Unix `DialContext` 访问 `http://localhost/mcp`（`DisableStandaloneSSE: true`、`MaxRetries: -1`），永不发送 `Authorization` 头，确保始终以内核 UID 归类为 `CallerLocalMCP`。
- **动态工具同步与非幂等防重放**：通过 `AddReceivingMiddleware` 拦截每次 `tools/list` 触发 `syncTools`；只读的 `listUpstreamTools`（最多分页 32 页）在缓存会话断开时自动重置重连一次，但 `makeToolHandler` 执行 `CallTool`（默认 `CallTimeout=2m`）绝不自动重试，防止重放具副作用的浏览器或桌面操作，仅在失败且未超时时重置上游会话并将返回错误中的 `SocketPath` 脱敏替换为 `<mcp-socket>`。
- **双层工具过滤与元数据清洗**（在 `syncTools` 的 `allowTool` 与 `makeToolHandler` 中双重校验，[`internal/daemon/mcpstdio.go:447-522`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpstdio.go#L447-L522)）：
  - `isRemoteUIOnlyTool` 屏蔽 `approval_decide`、`approvals_pending`、`events_wait`、`preview_*`/`preview.*`、`phase0_*` 以及 `Meta["ui"]["visibility"]` 仅包含 `"app"` 的工具。
  - `isComputerTool` 默认屏蔽 `computer`、`computer_*`、`computer.*`，除非本地操作者显式开启 `-allow-computer`。
  - `sanitizeLocalMCPTool` 补齐默认 `InputSchema` 并移除 `ui`、`openai/widgetAccessible`、`openai/outputTemplate`；`sanitizeLocalMCPResult` 从结果 `_meta` 中剥离 `codebridge/approval`、`codebridge/preview`、`approval_token`、`openai/outputTemplate`，防止内存审批令牌泄露到本地 stdout。

## SQLite Store 领域接口契约

`internal/daemon/store.go` 采用接口隔离模式：基础 `Store` 接口仅暴露生命周期、健康探活、schema 版本、全局日志头与流读取及 `StoreStats`（供 `storeHealth` 渲染），各业务领域通过独立可选接口按需断言启用；若底层 Store 未实现某接口，对应能力在 `hostCapabilities` 与工具层 fail-closed 返回 `unsupported`/`unavailable`，避免伪造持久化（[`internal/daemon/store.go:13-59`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L13-L59)、[`internal/daemon/daemon.go:466-490`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L466-L490)、[`internal/daemon/store.go:594-626`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L594-L626)）：

| 端口接口 | 覆盖领域与核心契约 | 关键约束 / 哨兵错误 |
|---|---|---|
| `Store` | 基础连接、日志游标（`JournalHead`/`EventsAfter`/`EventsForStream`）与 `Stats` | [`internal/daemon/store.go:13-59`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L13-L59) |
| `ComputerStateStore` | 事务提交宿主机权限与仲裁状态（`ApplyComputerState`）、断连/启动挂起（`SuspendComputerStateOnLoss`） | 幂等回执 `Duplicate` 与机器可读拒绝 `ComputerStateRejection`（[`internal/daemon/store.go:153-197`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L153-L197)） |
| `ComputerBrokerStore` | 会话归属校验（`ResolveSession`/`OwnedSession`/`OwnedComputerSession`）与桌面会话生命周期 | 按 `callerClass` 严格隔离归属（[`internal/daemon/store.go:153-197`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L153-L197)） |
| `BrowserBrokerStore` | 浏览器 Profile/Session 状态机、单非终态占用预约、启动恢复及 Policy 授权消费 | `ErrBrowserProfileNotFound`、`ErrBrowserProfileBusy`、`ErrBrowserProfileNotReady`（[`internal/daemon/store.go:203-266`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L203-L266)） |
| `ApprovalStore` | 持久审批记录、加写锁后采样的决策时钟（`DecideApproval`）、原子单次消费 `ConsumeGrant` | 持久化记录与事件绝不携带审批令牌（[`internal/daemon/store.go:412-443`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L412-L443)） |
| `CredentialStore` | 网站凭证元数据的两阶段暂存（`staged/updating/deleting` -> `ready/deleted`）与 `StoreInstallID` | 乐观并发 `ErrCredentialConflict`、`ErrStoreInstallIDMissing`；不保存密钥本体（[`internal/daemon/store.go:490-522`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L490-L522)） |
| `RemoteSessionStore` | 统计活跃 `remote_ai` 会话数（`RemoteSessionsOpen`） | 支撑 `runtime.health` 的 `remote` 标记（[`internal/daemon/store.go:594-626`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L594-L626)） |

此外，`daemon.go` 还按同样模式在装配期断言 `NativeFileAuditStore`/`NativeFileTrustStore`、`NativeShellAuditStore`/`NativeShellTrustStore`、`NativeComputerTrustStore`、`mcpEventsStore` 与 `runtimeCompletionStore`（[`internal/daemon/daemon.go:121-200`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L121-L200)、[`internal/daemon/daemon.go:466-490`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L466-L490)）。

## OpenAI tunnel-client 子进程托管与热切换

`TunnelSupervisor` 负责监管上游 `tunnel-client` 子进程，状态机包含 `disabled`、`not_configured`、`running`、`restarting`、`failed` 与 `stopped`（[`internal/daemon/tunnel.go:16-85`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L16-L85)）：

- **命令行与环境变量构造**：`ServerURL()` 固定渲染为 `url=http://localhost/mcp,unix-socket=<MCPSocket>`；`BuildArgs()` 依次组装子命令（默认 `run`）、`--mcp.server-url`、`--health.unix-socket`、令牌头引用（`--mcp.extra-headers` 与 `--mcp.discovery-extra-headers` 均为 `Authorization: env:<TokenEnv>`）、可选 `--control-plane.tunnel-id`、可选 `--control-plane.api-key file:<path>`（只传路径，守护进程不读取或打印密钥值）以及 `ExtraArgs`。`BuildEnv()` 继承当前环境并仅通过环境变量追加 `<TokenEnv>=Bearer <token>`（[`internal/daemon/tunnel.go:89-151`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L89-L151)）。
- **子进程启动、日志轮转与退避重连**：`loop` 将子进程 stdout/stderr 定向至同目录轮转文件 `tunnel.log`（失败回退 stderr），并调用 `configureIsolatedProcess(cmd)` 隔离进程。子进程启动失败或退出（即使退出码为 `0` 且上下文未取消）均记录错误并累加 `restarts`：若单次运行达到 `tunnelStableRunWindow`（5 分钟），先将连续重启计数 `restarts` 清零再计数，避免长期偶发崩溃耗尽 `MaxRestarts`；当 `MaxRestarts > 0` 且达到上限时进入终态 `failed`，否则按可取消的 `sleepCtx` 等待退避时间并通过 `growBackoff` 翻倍至 `RestartBackoffMax`（注意当前实现在稳定运行后仅清零 `restarts`，未重置当前 `backoff` 值）（[`internal/daemon/tunnel.go:160-239`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L160-L239)、[`internal/daemon/tunnel.go:240-262`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L240-L262)、[`internal/daemon/tunnel.go:317-378`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L317-L378)）。
- **优雅停止与健康上报**：`Stop()` 由 `stopOnce` 保护，取消监管上下文并调用 `terminateProcessGracefully(cmd.Process)` 优雅终止子进程，按 50ms 轮询等待最多 `ShutdownGrace`（默认 `5s`），仍存活则发送 `SIGKILL`（`cmd.Process.Kill()`），最后等待监管循环退出。`Health()` 返回无敏感信息的 `TunnelHealth` 快照（含 `state`、`pid`、`restarts`、`last_error`、`server_url` 与控制面配置布尔位），汇总到 `host.health`、MCP `health` 及 `tunnelStatus`（[`internal/daemon/tunnel.go:265-302`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L265-L302)、[`internal/daemon/tunnel.go:317-378`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L317-L378)）。
- **免重启持久热切换（`switchTunnel`）**：当操作者通过 Host IPC `tunnel.configure` 切换隧道目标时，`switchTunnel` 在校验 `tunnelID` 与 `0600` 密钥文件后加 `tunnelSwitchMu` 串行执行：先以临时文件 `0600` + `os.Rename` 原子落盘 `<DataDir>/tunnel.json`（`saveTunnelOverride`，避免 App 重写 LaunchAgent plist 时配置丢失），再在 `tunnelMu` 下替换 `d.tunnel` 并标记 `tunnelSourceOverride`，最后停止旧监管器并在原 `d.runCtx` 上启动新监管器，整个过程不中断 MCP 入口、Store 与 Host IPC 连接（[`internal/daemon/tunnelconfig.go:78-106`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnelconfig.go#L78-L106)、[`internal/daemon/tunnelconfig.go:211-256`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnelconfig.go#L211-L256)）。
