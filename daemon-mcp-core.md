# 守护进程与 MCP 核心引擎

> 解析 codebridged 守护进程启动装配、CLI 子命令、Unix Socket Streamable HTTP MCP 入口、 tunnel-client 托管机制、批量代码/原生文件/异步 Shell 工具面、projectops 安全文件系统与补丁引擎、 隔离浏览器与 WebRTC 桌面预览代理、MCP Events 双向消息以及脱敏与 TCC 守卫边界。修改守护进程生命周期、 工具鉴权或安全路径逻辑前应先阅读本条目。

## 职责与架构总览

`codebridged` 是 CodeBridge V2 的每用户守护进程权威，集中承载 MCP 流量入口、Host IPC 服务端（对接 `modules/codebridgeapp`）、OpenAI `tunnel-client` 子进程托管、运行时存储恢复（对接 `modules/runtime`）及各类受控原生能力代理。整个守护进程不监听任何 TCP 端口，全部本地与远端入口均收敛于 `0700` 运行目录下的 Unix Socket（[`internal/daemon/daemon.go:258-335`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L258-L335)、[`internal/daemon/ingress.go:128-160`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L128-L160)）。

```mermaid
flowchart LR
  subgraph Entry["入口与托管"]
    TC["tunnel-client 子进程"] -->|"Unix Socket + Bearer"| AUTH["ingressAuth"]
    STDIO["codebridged mcp-stdio / msg"] -->|"Unix Socket (无 Bearer)"| AUTH
    APP["签名 CodeBridge.app"] -->|"Host IPC Unix Socket"| HIPC["hostipc.Server"]
  end

  subgraph Core["Daemon 核心引擎"]
    AUTH -->|"events/*"| EV["mcpEventsManager (host.message)"]
    AUTH -->|"remote_ai"| SRVR["mcp.Server (remote_ai)"]
    AUTH -->|"local_mcp"| SRVL["mcp.Server (local_mcp)"]
    SUP["TunnelSupervisor"] -.->|"监督 / env 传密钥"| TC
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

[`cmd/codebridged/main.go:34-99`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L34-L99) 将二进制分发为多个子命令，覆盖常驻运行、本地桥接、诊断探测与控制操作：

- `run`：前台守护进程入口（通常由 LaunchAgent 托管）。`configWithEnv` 按“默认值 → 环境变量 → 显式标志”顺序解析配置并派生 socket 路径；随后 `runDaemon` 打开运行时存储、为 `omp`/`codex`/`opencode` 组装 `modules/agentprovider`（通过 `DeniedEnvironment` 剥离隧道 token 与控制面密钥文件路径变量）、初始化代理运行时并启动 `Daemon.Run`（[`cmd/codebridged/main.go:118-197`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L118-L197)）。
- `mcp-stdio`：将本地标准输入/输出桥接到运行中守护进程的 MCP Unix Socket（走 `local_mcp` 路径），默认 `-allow-computer=false`，并强制校验绝对 `-socket` 路径、连接/调用超时及最大帧字节上限（[`cmd/codebridged/main.go:520-566`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L520-L566)）。
- `files-only` / `smoke native-host` / `probe ingress` / `ctl health|smoke|probe|call` / `tunnel doctor` / `msg send|list|wait|subs` / `agent-mcp-shim`：分别用于纯原生文件隔离模式、无害宿主自检、直连 MCP Socket 探针、经 `modules/hostipc` 调用运行中守护进程、检查非敏感隧道配置、收发双向消息及代理回调桥接（[`cmd/codebridged/main.go:34-99`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L34-L99)）。
- `files status|revoke`：通过独立控制套接字 `files-control.sock` 查询或吊销持久化原生文件授权；需特别注意，虽然帮助文本列出了 `grant`，实际入口明确拒绝 CLI 授权，仅允许签名后的 `CodeBridge.app` 发起授权（[`cmd/codebridged/file_access.go:16-54`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/file_access.go#L16-L54)）。

### 守护进程装配、Fail-Closed 恢复与有序停机

`Daemon.New` 组装 `nativeFileGate`、`nativeShellGate`、`shellJobManager`、`nativeComputerGate`、`previewBroker`、`browserBroker`、`secretRedactor`、`TunnelSupervisor`、`approvalService` 和 `mcpEventsManager`；若存在由 `tunnel.configure` 写入的持久化隧道覆写配置则优先于 launchd 环境变量生效，且在启动期立即执行 `buildMCPServers()` 以使非法工具 Schema 尽早失败（[`internal/daemon/daemon.go:148-226`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L148-L226)）。

`Daemon.Run` 在监听任何套接字之前强制执行一连串 fail-closed 恢复：创建 `0700` 运行/数据目录并写入 `0600` 令牌文件，随后回收残留浏览器回调工作区、将未终结浏览器会话标为失败、对账中断的凭据变更、将 Computer 投影标记不可用并挂起所有非终结 `ComputerSession`、令全部历史待审批令牌过期，然后才启动 `hostipc.Server`、MCP Ingress、文件控制监听和 `TunnelSupervisor`（[`internal/daemon/daemon.go:258-335`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L258-L335)）。

`Daemon.shutdown` 按反向依赖顺序停机：先终止活跃 Shell 进程组、关闭文件控制监听、停止 `tunnel-client` 与 MCP HTTP 服务，再依次关闭代理运行时、后台浏览器引擎、挂起持久化 Computer 状态、停止维护/完成尾随协程、关闭 Host IPC 与存储，最后清理 socket 文件（[`internal/daemon/daemon.go:389-449`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L389-L449)）。

## Unix Socket Streamable HTTP MCP 入口与 Tunnel 托管

### 零 TCP 监听与双 CallerClass 隔离

`startMCPIngress` 使用 `hostipc.ListenUnix` 监听 MCP Unix Socket，并在 `http.Server.ConnContext` 中读取操作系统级 `hostipc.PeerCredentials` 注入请求上下文（[`internal/daemon/ingress.go:128-160`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L128-L160)）。

`ingressHandler` 仅在 `/mcp` 路径暴露无状态 Streamable HTTP MCP 服务（`Stateless: true`，请求体上限 4 MiB），外层包裹 `handleMCPEventsIngress` 与 `ingressAuth`；非 `/mcp` 路径（包括 OAuth 发现探测）在完成鉴权后返回 `404`，避免伪造 OAuth 元数据（[`internal/daemon/ingress.go:52-124`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L52-L124)）。`ingressAuth` 依次校验：

1. `Host` 头仅允许 `localhost`、`127.0.0.1`、`::1`（防御 DNS Rebinding）；
2. 连接对端 UID 必须等于守护进程自身 UID；
3. 若携带 `Authorization: Bearer <secret>`，使用 `subtle.ConstantTimeCompare` 校验每次启动生成的 32 字节随机令牌，匹配则归类为 `CallerRemoteAI`（`remote_ai`），不匹配返回 `401`；未携带头则归类为 `CallerLocalMCP`（`local_mcp`）（[`internal/daemon/ingress.go:52-124`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L52-L124)）。

`Daemon` 在进程生命周期内缓存两个长驻 `*mcp.Server` 实例（`remote_ai` 与 `local_mcp`），并统一挂载 `mcpToolAuditMiddleware`；其中 `NativeFilesOnly` 模式仅注册 `health` 与原生文件工具，审批类与 opt-in Widget 工具仅向 `CallerRemoteAI` 暴露，不向 `local_mcp` 开放（[`internal/daemon/mcpserver.go:178-223`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpserver.go#L178-L223)）。

### OpenAI `tunnel-client` 子进程监督

`TunnelSupervisor` 托管外部 `tunnel-client` 子进程：通过 `--mcp.server-url url=http://localhost/mcp,unix-socket=<MCPSocket>` 将隧道流量指向本地 Unix Socket，借助 `--mcp.extra-headers` / `--mcp.discovery-extra-headers` 以 `Authorization: env:<TokenEnv>` 间接引用环境变量中的 `"Bearer <token>"`，控制面 API Key 仅以 `file:<path>` 路径形式传入，确保密钥永不出现在命令行参数或日志中（[`internal/daemon/tunnel.go:83-127`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L83-L127)）。

监督循环 `loop` 通过 `configureIsolatedProcess(cmd)`（Unix 实现见 [`internal/daemon/platform_unix.go:17-31`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/platform_unix.go#L17-L31)，设置 `Setpgid: true`）以隔离进程组拉起子进程并将输出写入轮转日志 `tunnel.log`（[`internal/daemon/tunnel.go:160-214`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L160-L214)）；异常退出后按指数退避（`growBackoff`）重启，若子进程稳定运行超过 `stableRunWindow`（默认为 `tunnelStableRunWindow`，5 分钟，见 [`internal/daemon/tunnel.go:25-78`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L25-L78)）则清零连续重启计数，仅在短时间崩溃循环达到 `MaxRestarts` 时转入 `TunnelFailed` 状态（[`internal/daemon/tunnel.go:215-262`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L215-L262)）。停机路径 `Stop` 调用 `terminateProcessGracefully(cmd.Process)`（Unix 发送 `SIGTERM`，见 [`internal/daemon/platform_unix.go:93-108`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/platform_unix.go#L93-L108)），超时 `ShutdownGrace` 后强制 `Kill`（[`internal/daemon/tunnel.go:265-302`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/tunnel.go#L265-L302)）。

## MCP 工具面、异步 Shell 与 `projectops` 引擎

### 批量代码工具（`fasttools`）

针对隧道约 60 秒单次响应上限，守护进程注册了 5 个高频批量工具以压缩往返次数（[`internal/daemon/fasttools.go:246-324`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L246-L324)）：

- `read_batch`：单次最多读取 40 个文件行片段，共享字节预算（默认 32 KB，硬上限 64 KB），支持 `start_line`/`end_line` 或 `tail_lines`。
- `quick_outline`：单次最多解析 40 个文件的符号大纲或去函数体签名（`mode='skeleton'`），覆盖 Go、Swift、TS/JS、Python、Rust、Java/Kotlin、C/C++、Markdown、JSON/YAML/TOML 与 SQL。
- `batch_search`：单次最多并行执行 20 个目录列举（`type='ls'`）、文本/正则/glob/模糊搜索或只读 Git 查询（`status`/`diff`/`log`/`show`/`branch`/`rev-parse`/`ls-files`/`blame`/`grep`），自动跳过 `.git`、`node_modules`、锁文件与压缩产物。
- `apply_edits`：单次最多编辑或创建 30 个文件，默认写前全量校验，支持 `dry_run`、`diff`、`best_effort` 及需独立 Shell 授权的内联 `verify`（但不提供跨文件事务回滚）。
- `run_checks`：单次并发执行 1..12 条非交互构建/测试命令（默认并发 4、上限 8，`CI=1`），支持 `compact`/`full` 输出折叠与 `fail_fast`，对 `CallerRemoteAI` 施加统一的远端总时限（[`internal/daemon/fasttools_checks.go:53-103`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_checks.go#L53-L103)）。

所有批量文件工具共用 `withNativeFileBatchGate`：读操作持 `RLock`、写操作额外加 `writeMu`，每次调用实时向信任存储查询当前主体（principal）的存活授权并记录 fail-closed 审计；若文件已落盘而完成审计失败，返回 `commit_uncertain`（[`internal/daemon/fasttools.go:168-215`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L168-L215)）。

### 原生文件工具与 `projectops` 安全路径/补丁引擎

单文件原生工具注册为 `read`、`write`、`edit`、`ls`、`find`、`grep`（[`internal/daemon/nativefiletools.go:251-319`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefiletools.go#L251-L319)）。`nativeFileCallAs` 同样采用 `RLock` 与 `writeMu` 读写锁分离（避免长耗时读阻塞写、同时允许吊销时用写锁排空在途操作），在构造 `projectops.NewScopedNativeFiles` 后对解析符号链接后的规范路径逐项校验授权与行为动词，并对所有返回路径与匹配文本执行密钥脱敏（[`internal/daemon/nativefiletools.go:116-188`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefiletools.go#L116-L188)）。其中 `nativePiEdit` 要求所有替换片段精确唯一、互不重叠并携带源摘要写入；`readNativeFile` 通过 `ReadFiltered` 对命中的已知密钥执行等长 `*` 掩码，确保字节分页偏移与源摘要保持一致（[`internal/daemon/nativefiletools.go:358-434`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefiletools.go#L358-L434)）。

`internal/projectops` 提供底层文件系统边界与项目补丁引擎：

- **防符号链接逃逸与原子快照**：`resolveCreateTarget` 校验绝对路径、根目录边界（`clean == filepath.Dir(clean)`）、悬空符号链接及各级缺失祖先的授权边界（[`internal/projectops/native_files.go:73-146`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L73-L146)）；Unix 实现中，`EnsureParentDir` 通过 `nativeOpenDir` 逐级使用 `O_DIRECTORY|O_NOFOLLOW|O_CLOEXEC` 打开目录描述符并以 `unix.Mkdirat` 创建缺失父目录，中途失败自动逆序清理（[`internal/projectops/native_files_unix.go:40-108`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files_unix.go#L40-L108)）；`nativePath` 显式拒绝悬空末端符号链接（[`internal/projectops/native_files.go:156-189`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L156-L189)）。Unix 侧 `nativeSnapshotAt` 使用 `AT_SYMLINK_NOFOLLOW`、`O_NONBLOCK|O_NOFOLLOW|O_CLOEXEC` 防阻塞 FIFO，验证 `S_IFREG` 常规文件与可写权限位（`0222`）（[`internal/projectops/native_files_unix.go:110-157`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files_unix.go#L110-L157)），并在 `ReadFiltered` 中基于解析后的规范路径校验 `s.authorized`（[`internal/projectops/native_files.go:202-250`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L202-L250)）。
- **精确补丁与无损补偿回滚**：`Service.ApplyPatch` 保留精确匹配语义（空 `OldText` 创建、空 `NewText` 全文匹配删除、非空则要求恰出现 1 次），强制 UTF-8 非二进制与文件数/字节上限，并支持 `preview` 模式（[`internal/projectops/patch.go:79-146`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/patch.go#L79-L146)）。`Service.apply` 在写入前再次核对全部前置状态并持久化 `ArtifactPatch` 回滚记录；若多文件替换中途冲突或失败，逆序补偿仅在当前磁盘内容仍精确等于本批次写入后的状态时才恢复原值，绝不静默覆盖外部用户的并发修改（[`internal/projectops/patch.go:187-254`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/patch.go#L187-L254)）。

### 原生 Shell 与异步后台任务（`bg_N` / `shell_wait`）

原生 Shell 授权独立于文件授权，通过 `bash` 与 `shell_wait` 暴露。`nativeShellPathAllowed`（经 `pathWithinRoot`）与 `nativeShellSandboxProfile` 构造基于授权根目录与临时隔离目录的沙箱策略并按 `allowNetwork` 显式控制网络权限（[`internal/daemon/nativeshelltool.go:134-164`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L134-L164)、[`internal/daemon/platform_unix.go:93-108`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/platform_unix.go#L93-L108)）。Unix/macOS 实现 `startNativeBash` 为每条命令设置独立进程组（`Setpgid: true`）并接入有界 `tailBuffer`；当授权作用域为 `grant.Scope == "project"` 时，自动创建 `0o700` 隔离 `HOME`/`TMP` 并经 macOS `/usr/bin/sandbox-exec` 启动 `/bin/bash --noprofile --norc`（[`internal/daemon/nativeshell_unix.go:153-228`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshell_unix.go#L153-L228)）。`runningNativeBash` 与 `wait` 通过 `terminateNativeProcessGroup` / `cleanupNativeProcessGroup` 回收进程组并提取退出码（[`internal/daemon/nativeshelltool.go:166-223`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L166-L223)、[`internal/daemon/nativeshell_unix.go:120-151`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshell_unix.go#L120-L151)）。

为规避约 60 秒的隧道超时限制，远端 `bash` 运行超过 30 秒（或显式传入 `async=true`）会自动提升为 `shellJobManager` 托管的后台任务 `bg_N`（最多并发运行 `shellJobMaxRunning = 8`，单次 `shell_wait` 阻塞上限 25 秒，默认总超时 300 秒、上限 1800 秒）（[`internal/daemon/nativeshelljobs.go:17-47`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L17-L47)）。`promoteOrRelease` 原子切换前后台状态，`visibleJobsLocked` 严格按 `callerClass`、`principalID` 与 `grantGeneration` 隔离任务可见性，并在授权吊销或守护进程停机时通过进程组信号完整回收子进程（[`internal/daemon/nativeshelljobs.go:157-233`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L157-L233)）。

## 隔离浏览器、WebRTC 实时桌面预览与 Computer Broker

### 后台隔离浏览器引擎

后台浏览器受独立门控 `BrowserPolicy` 约束，默认 `BrowserPolicyAsk`（fail-closed 返回 `approval_required`），仅显式 `-browser-policy allow` 放行；引擎接口 `browserEngine` 强制以无 TCP、无 WebSocket 的 CDP 管道模式驱动受管 Chromium，URL 协议限定 `http/https/about/data` 并拒绝 `file:`（[`internal/daemon/browserengine.go:34-90`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/browserengine.go#L34-L90)）。

`cdpBrowser.Launch` 拒绝隐式选用用户日常 Chrome，必须显式提供合规受管二进制，使用独立 `0700` `--user-data-dir` 与 `--remote-debugging-pipe`，通过 `cmd.ExtraFiles` 将 fd 3/4 绑定为命令/响应管道——一旦守护进程崩溃，管道关闭即令浏览器自动退出，杜绝孤儿进程；同时启用浏览器级递归 `Target.setAutoAttach` 与下载禁止守卫（[`internal/daemon/browserengine.go:395-470`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/browserengine.go#L395-L470)）。输出侧由 `browserOutputPage` 校验每次导航的已批准站点与实际提交安全源（origin）是否一致，一旦出现跨站跳转、弹窗或未知目标即置为 `withholding` + `unsafeContinuation`，禁止泄露未授权页面内容（[`internal/daemon/browseroutputgate.go:58-97`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/browseroutputgate.go#L58-L97)）。

### Computer Broker 与 WebRTC 桌面预览代理

桌面控制采用“守护进程仲裁身份与策略、签名 App 执行采集与注入”的职责拆分：`engineConn` 仅采信已通过代码签名校验、角色为 `RoleApp`、持有 `computer.state` 报告权且协商了 `CapComputer` 的唯一连接；所有操作入口 `computerAuthorization` 按序强制校验守护进程 TCC 守卫、持久化存储、引擎在线状态以及主体级持久化 `NativeComputerGrant`，并在整个 Host IPC 请求期间持有授权锁防止与吊销竞态（[`internal/daemon/computerbroker.go:83-162`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L83-L162)）。

实时桌面预览由 `previewBroker` 仅负责 WebRTC 传输层（基于 `pion/webrtc/v4`），采集、VideoToolbox 编码与控制权仲裁留在 `modules/codebridgeapp` 与 `modules/codebridgecomputer`。`signalPreview` 校验一次性 `pv_` 能力令牌哈希与 `nonce` 绑定、协商 H.264 视频轨道并接收由 Widget 端发起的 `"control"` DataChannel；连接就绪后通过 `startFramePump` 经 Host IPC 附件持续拉取编码帧写入轨道，断链或失败则触发 `linkLost` 将控制权重置为 `none`（永不自动退回给 agent）（[`internal/daemon/previewbroker.go:315-391`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L315-L391)）。DataChannel 收到的 `pause`/`takeover`/`resume_agent`/`stop`/`input`/`link_lost` 指令经 `forwardControlEvent` 二次校验控制权限、动作白名单与实时桌面授权后，转发至 App 侧 `computer.preview_event` 执行仲裁（[`internal/daemon/previewbroker.go:501-558`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L501-L558)）。

## MCP Events 双向消息、敏感脱敏与 TCC 守卫

### MCP Events（`host.message`）与双向消息工具

`mcpEventsManager` 在 HTTP Ingress 层直接拦截 JSON-RPC `events/list`、`events/subscribe` 与 `events/unsubscribe` 方法，暴露 `host.message` 事件及可选 `channel`/`target` 规范化过滤条件；订阅时校验 Webhook URL（禁私有/环回地址）与签名密钥，通过确定性哈希生成 `sub_` ID，经回调质询验证（带 10 分钟缓存）后持久化订阅并支持 `secretRotationWindow` 密钥轮换窗口（[`internal/daemon/mcpevents.go:395-474`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L395-L474)）。

配套的 MCP 工具实现无回环双向通信：`message_post`（远端 ChatGPT/Dot/子代理回传宿主机，落盘并通知 App 与本地等待者，绝不反向触发 `host.message` 出站 Webhook）和 `message_get`（按 `message_id` 拉取被截断的完整消息）面向双端开放；而 `message_dispatch`、`message_list`、`message_wait`（事件驱动零轮询）与 `message_subscriptions`（隐藏签名密钥）仅对 `local_mcp` 开放（[`internal/daemon/mcpdottools.go:13-42`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpdottools.go#L13-L42)）。

### 敏感信息脱敏与被动 TCC 守卫

- **`secretRedactor` 统一输出边界**：维护容量上限 512 条的精确密钥表，按密钥长度降序构造单遍 `strings.Replacer` 将精确匹配替换为 `[redacted]`（单遍扫描防止占位符被短密钥二次误匹配），统一注入浏览器输出、原生文件、批量工具、Shell 输出、代理运行输出与 MCP Events 载荷（[`internal/daemon/browsercredential.go:152-207`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/browsercredential.go#L152-L207)）。
- **`DAEMON_COMPUTER_TCC_MUST_BE_NONE` 不变量**：`computerTCCGuard` 与 `ComputerTCCBoundaryCheck` 仅执行被动探测（绝不触发系统授权弹窗），检测守护进程自身是否意外获得了屏幕录制（Screen）、辅助功能（AXTrusted）或输入监听（Listen）权限；一旦 `Safe=false`，`GuardUnsafe()` 返回真并立即 fail-closed 禁用 Computer Broker、代理/测试 harness 拉起并在健康检查中上报降级，直至用户手动移除守护进程的 TCC 授权（[`internal/daemon/guard.go:15-59`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/guard.go#L15-L59)）。

## 维护与变更注意要点

- **禁止静默放宽 CallerClass 或 CLI 授权面**：`local_mcp` 不得暴露审批工具，CLI `files` 子命令不得绕过签名 `CodeBridge.app` 签发持久化文件授权；修改鉴权路径时须同步核查 `ingressAuth` 与 `mcpserver` 注册逻辑。
- **隧道 60 秒时限约束**：任何向 `remote_ai` 暴露的同步批量工具或等待原语（`run_checks`、`apply_edits` 内联验证、`shell_wait`）都必须保持在远端墙钟预算内，耗时命令应走 `bg_N` 异步模式。
- **Fail-Closed 审计与状态一致性**：新增文件/Shell/浏览器副作用操作时，必须延续先写 `request` 审计或前置持久化、后执行副作用、并在完成审计失败时明确上报不确定状态（如 `commit_uncertain`）的约定，禁止在恢复路径中采信上一进程生命周期残留的易失令牌或状态投影。
