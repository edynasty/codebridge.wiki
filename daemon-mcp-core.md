# 守护进程与 MCP 核心引擎

> 解析 codebridged 守护进程启动装配、CLI 子命令、Unix Socket Streamable HTTP MCP 入口、 tunnel-client 托管机制、批量代码/原生文件/异步 Shell 工具面、projectops 安全文件系统与补丁引擎、 隔离浏览器与 WebRTC 桌面预览代理、MCP Events 双向消息以及脱敏与 TCC 守卫边界。修改守护进程生命周期、 工具鉴权或安全路径逻辑前应先阅读本条目。

## 职责与架构总览

`codebridged` 是 CodeBridge V2 的每用户守护进程权威，集中承载 MCP 流量入口、Host IPC 服务端（对接 `modules/codebridgeapp`）、OpenAI `tunnel-client` 子进程托管、运行时存储恢复（对接 `modules/runtime`）及各类受控原生能力代理。默认未启用嵌入式 Hub 时守护进程不监听 TCP 端口（`tcp_listeners` 为 `0`），全部核心本地与远端入口均收敛于 `0700` 运行目录下的 Unix Socket；启用嵌入式 MCP Hub（对接 `modules/mcphub`）后则额外启动一个 TCP HTTP 监听（`tcp_listeners` 为 `1`），并通过 `MCPSocket` 回连本地 MCP Ingress（[`internal/daemon/daemon.go:284-488`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L284-L488)、[`internal/daemon/ingress.go:163-195`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L163-L195)、[`internal/daemon/embeddedhub.go:326-636`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/embeddedhub.go#L326-L636)）。

```mermaid
flowchart LR
  subgraph Entry["入口与托管"]
    TC["tunnel-client 子进程"] -->|"Unix Socket + Bearer"| AUTH["ingressAuth"]
    CF["cloudflared 子进程 (可选)"] -->|"loopback HTTP"| HUB
    HUB["Embedded / Split Hub"] -->|"Unix Socket + Hub Bearer"| AUTH
    STDIO["codebridged mcp-stdio / msg"] -->|"Unix Socket (无 Bearer)"| AUTH
    APP["签名 CodeBridge.app"] -->|"Host IPC Unix Socket"| HIPC["hostipc.Server"]
  end

  subgraph Core["Daemon 核心引擎"]
    AUTH -->|"events/*"| EV["mcpEventsManager (host.message)"]
    AUTH -->|"remote_ai"| SRVR["mcp.Server (remote_ai)"]
    AUTH -->|"local_mcp"| SRVL["mcp.Server (local_mcp)"]
    SUP["TunnelSupervisor"] -.->|"监督 / env 传密钥"| TC
    EHR["embeddedHubRuntime (可选 TCP)"] -.->|"启停 / LocalProvider / AcceptPeers"| HUB
    CFT["cloudflareTunnelRuntime"] -.->|"监督 / 进程组回收"| CF
    RED["secretRedactor"] -.->|"输出脱敏"| SRVR
    RED -.->|"输出脱敏"| SRVL
    TCC["computerTCCGuard"] -.->|"被动 TCC 守卫"| CB
  end

  subgraph Tools["工具与安全执行面"]
    SRVR & SRVL --> FAST["批量代码工具 (fasttools)"]
    SRVR & SRVL --> NF["nativeFileGate + projectops.NativeFiles"]
    SRVR & SRVL --> NS["nativeShellGate + shellJobManager (bg_N)"]
    SRVR & SRVL --> BR["browserBroker + cdpBrowser (fd 3/4)"]
    SRVR & SRVL --> CB["computerBroker + previewBroker (WebRTC)"]
  end

  CB <-->|"computer.* / preview_*"| HIPC
  EV -->|"Standard Webhooks"| WH["远端订阅回调"]
```

## 启动装配与 CLI 子命令

[`cmd/codebridged/main.go:36-104`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L36-L104) 将二进制分发为多个子命令，覆盖常驻运行、本地桥接、Hub 管理、诊断探测与控制操作：

- `run`：前台守护进程入口（通常由 LaunchAgent 托管）。`configWithEnv` 按“默认值 → 环境变量 → 显式标志”顺序解析配置并派生 socket 路径；随后 `runDaemon` 打开运行时存储、为 `omp`/`codex`/`opencode` 组装 `modules/agentprovider`（通过 `DeniedEnvironment` 剥离隧道 token 与控制面密钥文件路径变量）、初始化代理运行时并启动 `Daemon.Run`（[`cmd/codebridged/main.go:123-205`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L123-L205)）。
- `mcp-stdio`：将本地标准输入/输出桥接到本地守护进程的 MCP Unix Socket（走 `local_mcp` 路径），或通过 `-hub-url`（环境变量 `CODEBRIDGE_HUB_URL`）切换到远端多机 Universal MCP Hub 模式。本地模式下拒绝 `-hub-token-file` 与 `-hub-host`，并强制校验非空绝对 `-socket` 路径；远端模式下清空 `SocketPath`，必须经 `-hub-token-file`（`CODEBRIDGE_HUB_TOKEN_FILE`，通过 `daemon.ReadTokenFile` 读取 `0600` 文件）或 `CODEBRIDGE_HUB_TOKEN` 提供 Hub Bearer 令牌，并支持可选 `-hub-host`（`CODEBRIDGE_HUB_HOST`）固定指向 `/hosts/{host_id}/mcp`。两种模式共用 `-allow-computer=false`、`-schema-profile=universal`（经 `compat.ParseSchemaProfile` 校验，支持 `universal|raw`）、连接/调用超时及最大帧字节上限（`1..16<<20`）（[`cmd/codebridged/main.go:525-606`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L525-L606)）。
- `hub`：委托 `mcphub.RunCLI(args, version)`（对接 `modules/mcphub`）运行或管理通用多机 MCP Hub（`serve|enroll|hosts|tokens|doctor`）（[`cmd/codebridged/main.go:36-104`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L36-L104)）。
- `files-only` / `smoke native-host` / `probe ingress` / `ctl health|smoke|probe|call` / `tunnel doctor` / `msg send|hook|list|wait|subs` / `agent-mcp-shim`：分别用于纯原生文件隔离模式、无害宿主自检、直连 MCP Socket 探针、经 `modules/hostipc` 调用运行中守护进程、检查非敏感隧道配置、收发双向消息及代理回调桥接（[`cmd/codebridged/main.go:36-104`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L36-L104)）。
- `files status|revoke`：通过独立控制套接字 `files-control.sock` 查询或吊销持久化原生文件授权；需特别注意，虽然帮助文本列出了 `grant`，实际入口明确拒绝 CLI 授权，仅允许签名后的 `CodeBridge.app` 发起授权（[`cmd/codebridged/file_access.go:16-54`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/file_access.go#L16-L54)）。

### 隔离运行、环境变量裁剪与消息 CLI

- `agentEnvironment(tokenEnv)`：过滤 `os.Environ()` 并移除 `tokenEnv`、`CODEBRIDGE_TUNNEL_TOKEN`、`CODEBRIDGE_TUNNEL_TOKEN_FILE` 与 `CODEBRIDGE_TUNNEL_CONTROL_PLANE_API_KEY_FILE`，避免代理 harness 获得守护进程入口 Bearer 密钥，同时保留各 provider 自有的 API Key 环境变量（[`cmd/codebridged/agent_environment.go:1-20`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/agent_environment.go#L1-L20)）。
- `runFilesOnly`：强制 `NativeFilesOnly = true`、`Tunnel.Enabled = false` 且不继承 `CODEBRIDGE_*` 环境变量，默认独立目录为 `CodeBridgeNativeFiles`（Windows 取默认 `DataDir` 同级目录，其他平台取 `~/Library/Application Support/CodeBridgeNativeFiles`），启用 `-enable-tunnel` 时必须显式提供可执行文件、新隧道 ID 与有效的独立凭据文件。`validateFilesOnlyPaths` 通过 `resolvedServicePath` 逐级解析已存在祖先路径以防符号链接逃逸，禁止与默认旧 `DataDir` 重叠（`insideService`），并要求 `RunDir`、`RuntimeDB`、`MCPSocket`、`HostSocket`、`Tunnel.TokenFile`、`Tunnel.HealthSocket` 及非空 `LogFile` 严格位于 `cfg.DataDir` 之下、独立隧道凭据文件位于 `cfg.DataDir` 之内；启动后对 `service.lock` 获取独占非阻塞文件锁（Unix 使用 `syscall.Flock` 的 `LOCK_EX|LOCK_NB`，Windows 使用 `windows.LockFileEx` 的 `LOCKFILE_EXCLUSIVE_LOCK|LOCKFILE_FAIL_IMMEDIATELY`）（[`cmd/codebridged/files_only.go:20-187`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/files_only.go#L20-L187)、[`cmd/codebridged/lock_unix.go:1-16`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/lock_unix.go#L1-L16)、[`cmd/codebridged/lock_windows.go:1-26`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/lock_windows.go#L1-L26)）。
- `runMessage`：实现 `msg send|dispatch`（经 MCP Events 与静态 webhooks 调用 `message_dispatch`，45 秒超时；`-text -` 从标准输入最多读取 256 KiB，支持 `-channel`/`-task`/`-target`/`-sender`/`-meta`/`-key`）、`msg hook|complete`（发送任务完成 hook，同样调用 `message_dispatch`，45 秒超时；`-text -` 从标准输入最多读取 256 KiB，`-channel` 默认 `tasks`、`-sender` 默认 `hook`、`-status` 支持 `completed|failed|cancelled`、`-notify` 默认 `true`，并支持 `-task`/`-target`/`-meta`/`-key`）、`msg list|inbox`（`message_list`，15 秒超时，支持 `-direction`/`-channel`/`-task`/`-after`/`-limit`）、`msg wait`（`message_wait`，客户端超时取 `max(15s, timeout_sec+10s)`）与 `msg subs|subscriptions`（`message_subscriptions`，15 秒超时，支持 `-all`）；全部子命令经 `callLocalMessageTool` 调用 `daemon.ProbeMCP(ctx, socket, "", tool, args)` 无令牌直连本地 MCP Unix Socket（[`cmd/codebridged/dot.go:16-293`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/dot.go#L16-L293)）。

### 守护进程装配、Fail-Closed 恢复与有序停机

`Daemon.New` 生成每次启动独立的 `embeddedHubToken` 与 `splitHubToken`（与主隧道 `token` 分离），组装 `nativeFileGate`、`nativeShellGate`、`shellJobManager`、`nativeComputerGate`、`previewBroker`、`browserBroker`、`secretRedactor`、`TunnelSupervisor`、`approvalService` 和 `mcpEventsManager`（注入 `d.resolvePrincipal`，并将 `newMessageWebhookStore(cfg.DataDir)` 挂载至 `d.mcpEvents.webhooks`）；若存在由 `tunnel.configure` 写入的持久化隧道覆写配置则优先于 launchd 环境变量生效，随后调用 `initEmbeddedHubConfig()` 初始化嵌入式 MCP Hub 有效配置与覆写（并按需预先加载或创建 `localHubID` 写入 `SetLocalHubID`）、调用 `initCloudflareTunnelConfig()` 初始化 `cfTunnel`（`cloudflareTunnelRuntime`，默认 `CFModeQuick`/`CFStateStopped`/`source: "none"`，存在持久化配置时置 `source: "override"`），再调用 `initHubLinkConfig()` 初始化 `hubLinkRuntime`（默认 `state: HubLinkNotConfigured`、`source: "none"`；优先加载持久化 Hub Link 配置并置 `source: "override"`，存在 `HubID` 时调用 `SetRemoteHubID`，否则在 `d.cfg.HubLink.HubURL` 非空时回退到 `d.cfg.HubLink` 并置 `source: "config"`，凭据文件含 `HubID` 时同样调用 `SetRemoteHubID`），且在启动期立即执行 `buildMCPServers()` 以使非法工具 Schema 尽早失败（[`internal/daemon/daemon.go:148-253`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L148-L253)、[`internal/daemon/embeddedhub.go:326-636`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/embeddedhub.go#L326-L636)、[`internal/daemon/cloudflaretunnel.go:286-390`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/cloudflaretunnel.go#L286-L390)、[`internal/daemon/hublink.go:122-172`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/hublink.go#L122-L172)）。

`Daemon.Run` 在监听任何套接字之前强制执行一连串 fail-closed 恢复：创建 `0700` 运行/数据目录并写入 `0600` 令牌文件，随后回收残留浏览器回调工作区、将未终结浏览器会话标为失败、对账中断的凭据变更、将 Computer 投影标记不可用并挂起所有非终结 `ComputerSession`、令全部历史待审批令牌过期，然后才启动 `hostipc.Server`、MCP Ingress、文件控制监听、按需启动嵌入式 MCP Hub（`startEmbeddedHub`，启动失败则调用 `shutdown` 并返回错误；运行时就绪日志的 `tcp_listeners` 在 `EmbeddedHubStatus().Running` 为真时记为 `1`，否则为 `0`），以及依次启动 `TunnelSupervisor`、`d.startCloudflareTunnel(ctx)` 与 `d.startHubLink(ctx)`（[`internal/daemon/daemon.go:284-488`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L284-L488)、[`internal/daemon/cloudflaretunnel.go:286-390`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/cloudflaretunnel.go#L286-L390)）。

`Daemon.shutdown` 按反向依赖顺序停机：先终止活跃 Shell 进程组、关闭文件控制监听、停止 `tunnel-client`、调用 `d.stopHubLink()` 与 `d.stopCloudflareTunnel()`、停止嵌入式 MCP Hub（`stopEmbeddedHub`，置空 `embeddedAS`、`hasExternalOAuth`、`peerAuth` 等运行态字段并取出 `peerReg` 后先 2 秒优雅关闭 HTTP 服务与监听并等待最多 3 秒，再依次关闭 `hubSrv`、`peerReg` 与 `provider`）与 MCP HTTP 服务，再依次关闭代理运行时、后台浏览器引擎、挂起持久化 Computer 状态、停止维护/完成尾随协程、关闭 Host IPC 与存储，最后清理 socket 文件（[`internal/daemon/daemon.go:284-488`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L284-L488)、[`internal/daemon/embeddedhub.go:638-697`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/embeddedhub.go#L638-L697)、[`internal/daemon/cloudflaretunnel.go:286-390`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/cloudflaretunnel.go#L286-L390)）。

## Unix Socket Streamable HTTP MCP 入口与 Tunnel 托管

### Unix Socket 入口与双 CallerClass 隔离

`startMCPIngress` 使用 `hostipc.ListenUnix` 监听 MCP Unix Socket，并在 `http.Server.ConnContext` 中读取操作系统级 `hostipc.PeerCredentials` 注入请求上下文（[`internal/daemon/ingress.go:163-195`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L163-L195)）。

`ingressHandler` 仅在 `/mcp` 路径暴露无状态 Streamable HTTP MCP 服务（`Stateless: true`，请求体上限 4 MiB），外层包裹 `handleMCPEventsIngress` 与 `ingressAuth`；非 `/mcp` 路径（包括 OAuth 发现探测）在完成鉴权后返回 `404`，避免伪造 OAuth 元数据（[`internal/daemon/ingress.go:52-69`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L52-L69)）。`ingressAuth` 依次校验（[`internal/daemon/ingress.go:82-142`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L82-L142)）：

1. `Host` 头仅允许 `localhost`、`127.0.0.1`、`::1`（防御 DNS Rebinding）；
2. 连接对端 UID 必须等于守护进程自身 UID；
3. 未携带 `Authorization` 头时归类为 `CallerLocalMCP`（`local_mcp`）。若携带 `Authorization`，须为非空的 `Bearer <secret>` 并以 `subtle.ConstantTimeCompare` 依次比对三类每次启动生成的随机令牌（否则返回 `401`）：匹配 `d.token` 归类为 `CallerRemoteAI`（`remote_ai`）；匹配 `d.embeddedHubToken` 须经 `validHubID(d.LocalHubID())` 校验（否则返回 `401`）并注入 `CallerPrincipal{ID: "hub:embedded:" + localID, Universal: true}`；匹配 `d.splitHubToken` 须经 `validHubID(d.RemoteHubID())` 校验（否则返回 `401`）并注入 `CallerPrincipal{ID: "hub:" + remoteID, Universal: true}`。`resolvePrincipal` 在 `CallerRemoteAI` 下优先采用上下文绑定的 `CallerPrincipal`，否则回退到 `nativeFilePrincipal`（[`internal/daemon/principal.go:52-130`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/principal.go#L52-L130)）。

`Daemon` 在进程生命周期内缓存两个长驻 `*mcp.Server` 实例（`remote_ai` 与 `local_mcp`），并统一挂载 `mcpToolAuditMiddleware`；其中 `NativeFilesOnly` 模式仅注册 `health` 与原生文件工具，审批类与 opt-in Widget 工具仅向 `CallerRemoteAI` 暴露，不向 `local_mcp` 开放（[`internal/daemon/mcpserver.go:178-223`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpserver.go#L178-L223)）。

嵌入式 MCP Hub 仅在 `cfg.EmbeddedHub.ListenAddr` 非空或持久化覆写启用时运行，启动时先通过 `mcphub.ValidateListenPolicy` 校验监听策略并解析鉴权模式与 `SchemaProfile`，打开 `embedded-tokens.json`（缺失时创建默认 `embedded-local` 令牌），经 `buildEmbeddedOAuth` 构建内置 OAuth 2.1 授权服务器 `embeddedAS`（`*authserver.Server`）与外部 OAuth 验证器 `externalVerifier`（状态写入 `embeddedHubRuntime` 的 `embeddedAS` 与 `hasExternalOAuth`），并将 `d.effectiveEmbeddedPublicURL` 作为 `DynamicPublicURL` 同时注入 `mcphub.NewAuthenticator` 与 `mcphub.NewServer`（`effectiveEmbeddedPublicURL` 优先采用 `https://` 开头的显式 `PublicURL`，否则回退调用 `d.activeCloudflarePublicURL()`）；同时为 `mcphub.NewServer` 配置 `EventsMiddleware: d.embeddedHubEventsMiddleware(localHubID)`，并通过 `mcphub.HostAndOriginGuardWithDynamic` 构造 `hookGuard`（允许 `cfg.PublicURL` 以及动态的 `d.effectiveEmbeddedPublicURL()` 与 `embeddedAS.Issuer()`），在 `combinedExtra` 中于原有 `extraRoutes` 之外调用 `d.registerEmbeddedHookRoutes(mux, auth, hookGuard)`。随后以 `mcphub.NewLocalProvider` 携带 `d.EmbeddedHubToken()` 经 `MCPSocket` 访问上述 Ingress 并通过 `net.Listen("tcp", listenAddr)` 对外提供 HTTP 服务。`Daemon` 保留 `embeddedHubProviderHook` 覆盖钩子；未设置该钩子且 `cfg.AcceptPeers` 为真时，`startEmbeddedHubLocked` 打开 `embedded-peers-auth.json` 作为 `peerAuth`（`authstore.Store`），构造 `mcphub.NewHostRegistry`（`peerReg`，名称为 `localProv.HostName() + " (Embedded Hub)"`），使用 `mcphub.NewMultiHostRouter` 包装 `localProv` 与 `peerReg` 并挂载 `/hub/v1/connect`（`reg.ConnectHandler()`），同时将 `peerAuth`/`peerReg` 保存在 `embeddedHubRuntime` 上（[`internal/daemon/daemon.go:50-55`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L50-L55)、[`internal/daemon/embeddedhub.go:75-247`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/embeddedhub.go#L75-L247)、[`internal/daemon/embeddedhub.go:326-636`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/embeddedhub.go#L326-L636)）。

OAuth 2.1 与嵌入式 Hub 运维管理方面：`buildEmbeddedOAuth` 在 `AuthModeOAuth` 或 `AuthModeBoth` 下按 `ASUsers` → `ASAdminPassword` → `loadEmbeddedOAuthUser` 优先级加载用户凭据并结合 `embedded-as-key.pem`、`embedded-as-store.json` 与 `IssuerFunc: dynamicPublicURL` 构造 `embeddedAS`，若同时配置了 `OAuthIssuer` 与 `OAuthJWKSURL` 则构建外部 `oauthresource.Verifier`（[`internal/daemon/embeddedhub.go:949-1058`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/embeddedhub.go#L949-L1058)）。`ConfigureEmbeddedHubRequest` 接收 `EmbeddedHubConfigureRequest`（扩展 `EmbeddedHubOverride` 与瞬态 `OAuthUsername`/`OAuthPassword`）：明文密码绝不落盘至 `embedded-hub.json`，而是经 `normalizeOAuthUsername`（默认 `"admin"`，1–64 字节且不含 `:`、`,`、空白或空字符）与 `saveEmbeddedOAuthUser`（密码至少 4 字符、`bcrypt.DefaultCost` 哈希）原子写入 `0600` 的 `<data-dir>/private/embedded-oauth-users.json`（`embeddedOAuthUserFile`）；启用 `oauth`/`both` 前校验存在外部 OAuth、CLI 用户或已保存用户，应用配置后调用 `d.syncCloudflareTunnelWithEmbeddedHub()` 同步 Cloudflare 隧道（[`internal/daemon/embeddedhub.go:75-247`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/embeddedhub.go#L75-L247)、[`internal/daemon/embeddedhub.go:709-922`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/embeddedhub.go#L709-L922)）。`EmbeddedHubStatus()` 返回无密钥状态快照（含 `OAuthEnabled`、`OAuthIssuer`、`OAuthUsername`、`OAuthHasPassword` 与 `OAuthClients`），`CreateEmbeddedOAuthClient` 与 `DeleteEmbeddedOAuthClient` 用于在运行中的 `embeddedAS` 上创建或吊销静态/DCR OAuth 2.1 客户端，`CreateEmbeddedPeerEnrollment(ttl, accountID)` 在 `AcceptPeers` 开启且 `peerAuth` 可用时签发一次性入网码（默认 TTL 10 分钟、默认账户 `authstore.DefaultAccount`），供其他主机的 `codebridged` 接入（[`internal/daemon/embeddedhub.go:709-922`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/embeddedhub.go#L709-L922)、[`internal/daemon/embeddedhub.go:949-1058`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/embeddedhub.go#L949-L1058)）。此外，`Daemon.hubLink`（`hubLinkRuntime`）负责本机到 Split Hub 或其他主机 Embedded-with-Peers Hub 的出站连接状态与配置（[`internal/daemon/daemon.go:50-55`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L50-L55)、[`internal/daemon/hublink.go:33-42`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/hublink.go#L33-L42)）。

### OpenAI `tunnel-client` 子进程监督

`TunnelSupervisor` 托管外部 `tunnel-client` 子进程：通过 `--mcp.server-url url=http://localhost/mcp,unix-socket=<MCPSocket>` 将隧道流量指向本地 Unix Socket，借助 `--mcp.extra-headers` / `--mcp.discovery-extra-headers` 以 `Authorization: env:<TokenEnv>` 间接引用环境变量中的 `"Bearer <token>"`，控制面 API Key 仅以 `file:<path>` 路径形式传入，确保密钥永不出现在命令行参数或日志中（[`internal/daemon/tunnel.go:83-127`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L83-L127)）。

监督循环 `loop` 通过 `configureIsolatedProcess(cmd)`（Unix 实现见 [`internal/daemon/platform_unix.go:17-31`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/platform_unix.go#L17-L31)，设置 `Setpgid: true`）以隔离进程组拉起子进程并将输出写入轮转日志 `tunnel.log`（[`internal/daemon/tunnel.go:160-214`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L160-L214)）；异常退出后按指数退避（`growBackoff`）重启，若子进程稳定运行超过 `stableRunWindow`（默认为 `tunnelStableRunWindow`，5 分钟，见 [`internal/daemon/tunnel.go:25-78`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L25-L78)）则清零连续重启计数，仅在短时间崩溃循环达到 `MaxRestarts` 时转入 `TunnelFailed` 状态（[`internal/daemon/tunnel.go:215-262`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L215-L262)）。停机路径 `Stop` 调用 `terminateProcessGracefully(cmd.Process)`（Unix 发送 `SIGTERM`，见 [`internal/daemon/platform_unix.go:93-118`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/platform_unix.go#L93-L118)），超时 `ShutdownGrace` 后强制 `Kill`（[`internal/daemon/tunnel.go:265-302`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L265-L302)）。

除主隧道外，`Daemon.cfTunnel`（`cloudflareTunnelRuntime`）负责监督可选的 `cloudflared` 子进程以对外暴露嵌入式 MCP Hub：`initCloudflareTunnelConfig` 与 `startCloudflareTunnel` 在启用后触发 `reconcileCloudflareTunnelLocked`，依次校验 `cloudflared` 二进制可用性（缺失则置 `CFStateBinaryMissing`）、嵌入式 Hub 监听状态与回环目标地址 `loopbackTargetURL(emb.EffectiveAddr)`（未就绪则置 `CFStateWaitingForHub`）及 `CFModeNamed` 下的令牌文件有效性（无效则置 `CFStateFailed`），随后在独立协程 `cloudflareLoop` 中运行；`CloudflareTunnelStatus` 对外返回不含令牌明文的只读状态快照（[`internal/daemon/daemon.go:50-55`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L50-L55)、[`internal/daemon/cloudflaretunnel.go:286-390`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/cloudflaretunnel.go#L286-L390)、[`internal/daemon/cloudflaretunnel.go:502-604`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/cloudflaretunnel.go#L502-L604)）。停机或重置配置时，`stopCloudflareTunnel` 经 `stopCloudflareTunnelChildLocked` 取消上下文并调用 `terminateProcessGroupGracefully` 向子进程组发送 `SIGTERM`，在最多 2 秒优雅宽限期（受 `ShutdownGrace` 约束）超时后调用 `killProcessGroup` 发送 `SIGKILL` 回收整个进程组（[`internal/daemon/cloudflaretunnel.go:502-604`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/cloudflaretunnel.go#L502-L604)、[`internal/daemon/platform_unix.go:93-118`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/platform_unix.go#L93-L118)）。

## MCP 工具面、异步 Shell 与 `projectops` 引擎

### 批量代码工具（`fasttools`）

针对隧道约 60 秒单次响应上限，守护进程注册了 5 个高频批量工具以压缩往返次数（[`internal/daemon/fasttools.go:246-324`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L246-L324)）：

- `read_batch`：单次最多读取 40 个文件行片段，共享字节预算（默认 32 KB，硬上限 64 KB），支持 `start_line`/`end_line` 或 `tail_lines`。
- `quick_outline`：单次最多解析 40 个文件的符号大纲或去函数体签名（`mode='skeleton'`），覆盖 Go、Swift、TS/JS、Python、Rust、Java/Kotlin、C/C++、Markdown、JSON/YAML/TOML 与 SQL。
- `batch_search`：单次最多并行执行 20 个目录列举（`type='ls'`）、文本/正则/glob/模糊搜索或只读 Git 查询（`status`/`diff`/`log`/`show`/`branch`/`rev-parse`/`ls-files`/`blame`/`grep`），自动跳过 `.git`、`node_modules`、锁文件与压缩产物。
- `apply_edits`：单次最多编辑或创建 30 个文件，默认写前全量校验，支持 `dry_run`、`diff`、`best_effort` 及需独立 Shell 授权的内联 `verify`（但不提供跨文件事务回滚）。
- `run_checks`：单次并发执行 1..12 条非交互构建/测试命令（默认并发 4、上限 8，`CI=1`），支持 `compact`/`full` 输出折叠与 `fail_fast`，对 `CallerRemoteAI` 施加统一的远端总时限（[`internal/daemon/fasttools_checks.go:53-103`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_checks.go#L53-L103)）。

所有批量文件工具共用 `withNativeFileBatchGate`：读操作持 `RLock`、写操作额外加 `writeMu`，每次调用经 `d.resolvePrincipal(ctx, class)` 解析主体（含上下文绑定的 Hub 主体）并实时经 `g.effectiveLiveGrant(class, principalID)` 向信任存储查询存活授权、记录 fail-closed 审计；若文件已落盘而完成审计失败，返回 `commit_uncertain`（[`internal/daemon/fasttools.go:168-215`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L168-L215)）。

### 原生文件工具与 `projectops` 安全路径/补丁引擎

单文件原生工具注册为 `read`、`write`、`edit`、`ls`、`find`、`grep`（[`internal/daemon/nativefiletools.go:251-319`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefiletools.go#L251-L319)）。`nativeFileCallAs` 同样采用 `RLock` 与 `writeMu` 读写锁分离（避免长耗时读阻塞写、同时允许吊销时用写锁排空在途操作），经 `d.resolvePrincipal(ctx, class)` 解析主体并调用 `g.effectiveLiveGrant(class, principalID)` 获取存活授权，在构造 `projectops.NewScopedNativeFiles` 后对解析符号链接后的规范路径逐项校验授权与行为动词，并对所有返回路径与匹配文本执行密钥脱敏（[`internal/daemon/nativefiletools.go:116-223`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefiletools.go#L116-L223)）。其中 `nativePiEdit` 要求所有替换片段精确唯一、互不重叠并携带源摘要写入；`readNativeFile` 通过 `ReadFiltered` 对命中的已知密钥执行等长 `*` 掩码，确保字节分页偏移与源摘要保持一致（[`internal/daemon/nativefiletools.go:358-434`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefiletools.go#L358-L434)）。

`internal/projectops` 提供底层文件系统边界与项目补丁引擎：

- **防符号链接逃逸与原子快照**：`resolveCreateTarget` 校验绝对路径、根目录边界（`clean == filepath.Dir(clean)`）、悬空符号链接及各级缺失祖先的授权边界（[`internal/projectops/native_files.go:73-146`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L73-L146)）；Unix 实现中，`EnsureParentDir` 通过 `nativeOpenDir` 逐级使用 `O_DIRECTORY|O_NOFOLLOW|O_CLOEXEC` 打开目录描述符并以 `unix.Mkdirat` 创建缺失父目录，中途失败自动逆序清理（[`internal/projectops/native_files_unix.go:40-108`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files_unix.go#L40-L108)）；`nativePath` 显式拒绝悬空末端符号链接（[`internal/projectops/native_files.go:156-189`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L156-L189)）。Unix 侧 `nativeSnapshotAt` 使用 `AT_SYMLINK_NOFOLLOW`、`O_NONBLOCK|O_NOFOLLOW|O_CLOEXEC` 防阻塞 FIFO，验证 `S_IFREG` 常规文件与可写权限位（`0222`）（[`internal/projectops/native_files_unix.go:110-157`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files_unix.go#L110-L157)），并在 `ReadFiltered` 中基于解析后的规范路径校验 `s.authorized`（[`internal/projectops/native_files.go:202-250`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L202-L250)）。
- **精确补丁与无损补偿回滚**：`Service.ApplyPatch` 保留精确匹配语义（空 `OldText` 创建、空 `NewText` 全文匹配删除、非空则要求恰出现 1 次），强制 UTF-8 非二进制与文件数/字节上限，并支持 `preview` 模式（[`internal/projectops/patch.go:92-159`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/patch.go#L92-L159)）。`Service.apply` 在写入前再次核对全部前置状态并持久化 `ArtifactPatch` 回滚记录；若多文件替换中途冲突或失败，逆序补偿仅在当前磁盘内容仍精确等于本批次写入后的状态时才恢复原值，绝不静默覆盖外部用户的并发修改（[`internal/projectops/patch.go:200-267`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/patch.go#L200-L267)）。

### 原生 Shell 与异步后台任务（`bg_N` / `shell_wait`）

原生 Shell 授权独立于文件授权，通过 `bash` 与 `shell_wait` 暴露。`nativeShellPathAllowed`（经 `pathWithinRoot`）与 `nativeShellSandboxProfile` 构造基于授权根目录与临时隔离目录的沙箱策略并按 `allowNetwork` 显式控制网络权限（[`internal/daemon/nativeshelltool.go:134-164`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L134-L164)、[`internal/daemon/platform_unix.go:93-118`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/platform_unix.go#L93-L118)）。Unix/macOS 实现 `startNativeBash` 为每条命令设置独立进程组（`Setpgid: true`）并接入有界 `tailBuffer`；当授权作用域为 `grant.Scope == "project"` 时，自动创建 `0o700` 隔离 `HOME`/`TMP` 并经 macOS `/usr/bin/sandbox-exec` 启动 `/bin/bash --noprofile --norc`（[`internal/daemon/nativeshell_unix.go:153-228`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshell_unix.go#L153-L228)）。`runningNativeBash` 与 `wait` 通过 `terminateNativeProcessGroup` / `cleanupNativeProcessGroup` 回收进程组并提取退出码（[`internal/daemon/nativeshelltool.go:166-223`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L166-L223)、[`internal/daemon/nativeshell_unix.go:120-151`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshell_unix.go#L120-L151)）。

为规避约 60 秒的隧道超时限制，远端 `bash` 运行超过 30 秒（或显式传入 `async=true`）会自动提升为 `shellJobManager` 托管的后台任务 `bg_N`（最多并发运行 `shellJobMaxRunning = 8`，单次 `shell_wait` 阻塞上限 25 秒，默认总超时 300 秒、上限 1800 秒）（[`internal/daemon/nativeshelljobs.go:17-47`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L17-L47)）。`promoteOrRelease` 原子切换前后台状态，`visibleJobsLocked` 严格按 `callerClass`、`principalID` 与 `grantGeneration` 隔离任务可见性，并在授权吊销或守护进程停机时通过进程组信号完整回收子进程（[`internal/daemon/nativeshelljobs.go:157-233`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L157-L233)）。

## 隔离浏览器、WebRTC 实时桌面预览与 Computer Broker

### 后台隔离浏览器引擎

后台浏览器受独立门控 `BrowserPolicy` 约束，默认 `BrowserPolicyAsk`（fail-closed 返回 `approval_required`），仅显式 `-browser-policy allow` 放行；引擎接口 `browserEngine` 强制以无 TCP、无 WebSocket 的 CDP 管道模式驱动受管 Chromium，URL 协议限定 `http/https/about/data` 并拒绝 `file:`（[`internal/daemon/browserengine.go:34-90`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/browserengine.go#L34-L90)）。

`cdpBrowser.Launch` 拒绝隐式选用用户日常 Chrome，必须显式提供合规受管二进制，使用独立 `0700` `--user-data-dir` 与 `--remote-debugging-pipe`，通过 `cmd.ExtraFiles` 将 fd 3/4 绑定为命令/响应管道——一旦守护进程崩溃，管道关闭即令浏览器自动退出，杜绝孤儿进程；同时启用浏览器级递归 `Target.setAutoAttach` 与下载禁止守卫（[`internal/daemon/browserengine.go:395-470`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/browserengine.go#L395-L470)）。输出侧由 `browserOutputPage` 校验每次导航的已批准站点与实际提交安全源（origin）是否一致，一旦出现跨站跳转、弹窗或未知目标即置为 `withholding` + `unsafeContinuation`，禁止泄露未授权页面内容（[`internal/daemon/browseroutputgate.go:58-97`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/browseroutputgate.go#L58-L97)）。

### Computer Broker 与 WebRTC 桌面预览代理

桌面控制采用“守护进程仲裁身份与策略、签名 App 执行采集与注入”的职责拆分：`engineConn` 仅采信已通过代码签名校验、角色为 `RoleApp`、持有 `computer.state` 报告权且协商了 `CapComputer` 的唯一连接；所有操作入口 `computerAuthorization` 委托给 `computerAuthorizationCtx`（携带请求上下文调用 `lockNativeComputerGrantCtx`），按序强制校验守护进程 TCC 守卫、持久化存储、引擎在线状态以及主体级持久化 `NativeComputerGrant`，并在整个 Host IPC 请求期间持有授权锁防止与吊销竞态（[`internal/daemon/computerbroker.go:83-162`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L83-L162)）。

实时桌面预览由 `previewBroker` 仅负责 WebRTC 传输层（基于 `pion/webrtc/v4`），采集、VideoToolbox 编码与控制权仲裁留在 `modules/codebridgeapp` 与 `modules/codebridgecomputer`。`signalPreview` 校验一次性 `pv_` 能力令牌哈希与 `nonce` 绑定、协商 H.264 视频轨道并接收由 Widget 端发起的 `"control"` DataChannel；连接就绪后通过 `startFramePump` 经 Host IPC 附件持续拉取编码帧写入轨道，断链或失败则触发 `linkLost` 将控制权重置为 `none`（永不自动退回给 agent）（[`internal/daemon/previewbroker.go:315-391`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L315-L391)）。DataChannel 收到的 `pause`/`takeover`/`resume_agent`/`stop`/`input`/`link_lost` 指令经 `forwardControlEvent` 二次校验控制权限、动作白名单与实时桌面授权后，转发至 App 侧 `computer.preview_event` 执行仲裁（[`internal/daemon/previewbroker.go:501-558`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L501-L558)）。

## MCP Events 双向消息、敏感脱敏与 TCC 守卫

### MCP Events（`host.message`）与双向消息工具

`mcpEventsManager` 在 HTTP Ingress 层直接拦截 JSON-RPC `events/list`、`events/subscribe` 与 `events/unsubscribe` 方法，暴露 `host.message` 事件及可选 `channel`/`target` 规范化过滤条件；订阅时经 `m.principal(ctx, class)`（由 `Daemon.New` 注入 `d.resolvePrincipal`）解析订阅主体，校验 Webhook URL（禁私有/环回地址）与签名密钥，通过确定性哈希生成 `sub_` ID，经回调质询验证（带 10 分钟缓存）后持久化订阅并支持 `secretRotationWindow` 密钥轮换窗口（[`internal/daemon/mcpevents.go:423-509`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L423-L509)）。

配套的 MCP 工具实现无回环双向通信：`message_post`（远端 ChatGPT/Dot/子代理回传宿主机，落盘并通知 App 与本地等待者，绝不反向触发 `host.message` 出站 Webhook）和 `message_get`（按 `message_id` 拉取被截断的完整消息）面向双端开放；而 `message_dispatch`、`message_list`、`message_wait`（事件驱动零轮询）与 `message_subscriptions`（隐藏签名密钥）仅对 `local_mcp` 开放（[`internal/daemon/mcpdottools.go:13-42`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpdottools.go#L13-L42)）。

### 敏感信息脱敏与被动 TCC 守卫

- **`secretRedactor` 统一输出边界**：维护容量上限 512 条的精确密钥表，按密钥长度降序构造单遍 `strings.Replacer` 将精确匹配替换为 `[redacted]`（单遍扫描防止占位符被短密钥二次误匹配），统一注入浏览器输出、原生文件、批量工具、Shell 输出、代理运行输出与 MCP Events 载荷（[`internal/daemon/browsercredential.go:152-207`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/browsercredential.go#L152-L207)）。
- **`DAEMON_COMPUTER_TCC_MUST_BE_NONE` 不变量**：`computerTCCGuard` 与 `ComputerTCCBoundaryCheck` 仅执行被动探测（绝不触发系统授权弹窗），检测守护进程自身是否意外获得了屏幕录制（Screen）、辅助功能（AXTrusted）或输入监听（Listen）权限；一旦 `Safe=false`，`GuardUnsafe()` 返回真并立即 fail-closed 禁用 Computer Broker、代理/测试 harness 拉起并在健康检查中上报降级，直至用户手动移除守护进程的 TCC 授权（[`internal/daemon/guard.go:15-59`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/guard.go#L15-L59)）。

## 代理运行时门控与回调 Shim

- **`AgentRuntime` 端口与授权门控**：定义 `AgentRuntime` 接口（`Describe`/`Validate`/`Lookup`/`Start`/`Get`/`List`/`Cancel`/`Close`）、`AgentStartSpec`、`AgentRunRecord` 及 `AgentPolicyStore`；`autonomyRank` 按 `read-only`(1) < `workspace-write`(2) < `host-full`(3) 排序，`agentSelector` 输出版本化 JSON 选择器（`role == "browser_executor"` 时为 `v:2`，否则 `v:1`）。`prepareAgentStartCtx` 依次校验会话归属（`nativeFileClass` 走 `ownedPrincipalSessionCtx`）与项目绑定、被动 TCC 守卫 `state.Safe`、浏览器委托角色边界、`AgentAutonomyCeiling`（默认 `workspace-write`）、provider 自治模式、项目首根 `project.Roots[0]`（经 `filepath.EvalSymlinks` 解析并核对可写性）及超时范围 `1..86400`。`authorizeAgentModeCtx` 对带 `Role` 的委托先校验无角色基线策略的 `deny`，再核对选择器策略、`trustedAgentAllowsCtx` 与 `ConsumeAgentGrant`；仅当 `requestMissing=true` 时才创建绑定主体的 `requestApprovalBound` 审批，防止等待后续行误生二次审批。`runtimeWatchGate` 签发最多 1024 个、1 小时过期的 SHA-256 摘要会话观察令牌（仅经工具结果 `_meta` 传递，重启即失）（[`internal/daemon/agentruntime.go:20-317`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/agentruntime.go#L20-L317)）。
- **浏览器委托回调 Shim**：`RunAgentMCPShim` 读取 `CODEBRIDGE_AGENT_MCP_SOCKET`（须为绝对路径）与 `CODEBRIDGE_AGENT_MCP_TOKEN`（须为不含空白/控制字符的 64 字符密钥），经 `dialUnixClient` 连接隔离的 run 级 MCP Unix Socket（不接收守护进程主入口密钥），逐项校验上游工具均属于 `browserOnlyToolNames`（`browser_observe`、`browser_act`、`browser_navigate`、`browser_status`、`browser_stop`、`browser_auth_required`，否则 fail-closed 拒绝），并在转发结果前清空 `result.Meta = nil` 以隔绝审批令牌与仅限人类可见的元数据，最后以 `MaxLineLength: 1 << 20` 运行 stdio MCP（[`internal/daemon/agentshim.go:13-62`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/agentshim.go#L13-L62)）。

## 维护与变更注意要点

- **禁止静默放宽 CallerClass 或 CLI 授权面**：`local_mcp` 不得暴露审批工具，CLI `files` 子命令不得绕过签名 `CodeBridge.app` 签发持久化文件授权；修改鉴权路径时须同步核查 `ingressAuth` 与 `mcpserver` 注册逻辑。
- **隧道 60 秒时限约束**：任何向 `remote_ai` 暴露的同步批量工具或等待原语（`run_checks`、`apply_edits` 内联验证、`shell_wait`）都必须保持在远端墙钟预算内，耗时命令应走 `bg_N` 异步模式。
- **Fail-Closed 审计与状态一致性**：新增文件/Shell/浏览器副作用操作时，必须延续先写 `request` 审计或前置持久化、后执行副作用、并在完成审计失败时明确上报不确定状态（如 `commit_uncertain`）的约定，禁止在恢复路径中采信上一进程生命周期残留的易失令牌或状态投影。
