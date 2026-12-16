# 远端 Client 节点与本地配置 UI

> 覆盖传统 V1 自托管远端节点 cmd/client 及其配套配置、凭据、工作区校验与本地 Web UI 模块：包括启动参数与配置合并、进程级 RunManager 装配、首次注册码入网与设备凭据原子持久化、gRPC 双向流指数退避重连、工具请求与子代理生命周期代理、断线后运行头同步与游标事件回放，以及默认绑定回环地址、带随机 CSRF Token 校验与环形日志缓冲的本地配置 UI。修改 V1 客户端连接、凭据存储、配置热重载、工具转发或本地控制台前阅读。

## 职责与架构概览

本模块构成传统 V1 架构（`legacy-v1-stack`）的远端执行端：部署在开发者本机或远端服务器上，主动向自托管 Manager 建立 gRPC 双向流，将工作区工具调用与子代理执行委托给 `agentops`（`runtime-and-agents`），并提供仅面向本机的配置与状态 Web 控制台。

模块内各目录分工如下：
- `cmd/client`：进程入口、运行时装配、gRPC 会话与退避重连循环、工具与子代理生命周期路由、运行事件头同步与回放。
- `internal/clientconfig`：客户端 JSON 配置文件的路径解析、读取、规范化与原子保存。
- `internal/clientcred`：按 `managerHost|deviceID` 维度存储设备凭据的本地 JSON 仓库。
- `internal/config`：工作区列表（环境变量串或 JSON Map）合法性校验与本地绝对路径映射。
- `internal/ui`：内嵌单页配置 UI、随机 CSRF Token 鉴权中间件、HTTP API 以及环形日志缓冲区 `AttachLogRing`。

```mermaid
flowchart LR
    CLI["cmd/client main()"] -->|"ResolvePath / Load"| Cfg["internal/clientconfig"]
    CLI -->|"ParseWorkspaces / ParseWorkspaceMap"| WS["internal/config"]
    CLI -->|"Load / Save"| Cred["internal/clientcred"]
    CLI -->|"NewLogRing / startUI"| UI["internal/ui Server (127.0.0.1:8190)"]
    UI -->|"reload / disconnect"| CLI
    CLI -->|"newRunManager (runs.db)"| RM["agentops.RunManager"]
    CLI -->|"runGRPCSession (bidi stream)"| Mgr["Manager gRPC AgentService"]
    Mgr -->|"TypeRequest"| Dispatch["executeRequest (agent_tools.go)"]
    Dispatch -->|"agent / agent_*"| RM
    Dispatch -->|"other tools"| Svc["agentops.Service"]
    RM -->|"TypeRunHeads / TypeRunEvent"| Mgr
    Mgr -->|"TypeRunReplay"| Replay["replayRunEvents (runtime_events.go)"]
    Replay -->|"EventsAfter"| RM
```

## 启动初始化、凭据管理与重连循环

### 启动配置合并与进程级 `RunManager`

`main` 在调用 `flag.Parse()` 前先通过 `clientconfig.ResolvePath` 和 `clientconfig.Load` 加载 JSON 配置作为命令行默认值，再依次接受环境变量与 CLI flags 覆盖（[`cmd/client/main.go:75-148`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L75-L148)）。关键配置项包括：
- 连接与身份：`--manager-host` / `CODEBRIDGE_MANAGER_HOST`（默认 `127.0.0.1:8081`）、`--device-id` / `CODEBRIDGE_DEVICE_ID`（默认 `hostnameSlug()`）、`--device-name` / `CODEBRIDGE_DEVICE_NAME`（默认 `hostname()`）、`CODEBRIDGE_GRPC_TARGET`（若显式设置则直接作为拨号目标）。
- 凭据与入网：`--enrollment-code` / `CODEBRIDGE_ENROLL_CODE`、`--credential-file` / `CODEBRIDGE_CREDENTIAL_FILE`、`--device-credential` / `CODEBRIDGE_DEVICE_CREDENTIAL`。
- 工作区与能力开关：`--workspaces` / `CODEBRIDGE_WORKSPACES`、`--writable-workspaces` / `CODEBRIDGE_WRITABLE_WORKSPACES`、`CODEBRIDGE_ALLOW_SENSITIVE_FILES`、`CODEBRIDGE_ENABLE_LSP`、`CODEBRIDGE_BASH_PERMISSIONS`（`full` 或 `deny`）、`CODEBRIDGE_STATE_DIR`、`CODEBRIDGE_INDEX_DIR`、`--ui-addr` / `CODEBRIDGE_UI_ADDR`（默认 `127.0.0.1:8190`）。

进程将 `log.SetOutput` 重定向至容量 500 行的 `ui.NewLogRing(500, os.Stderr)`，并通过 `clientState` 以原子字段维护在线状态、重连次数、当前凭据与一次性注册码（[`cmd/client/main.go:43-73`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L43-L73)，[`cmd/client/main.go:75-148`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L75-L148)）。`bootOptions` 记录启动期来源及环境变量锁定标记（`envBoolPinned`，[`cmd/client/main.go:729-774`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L729-L774)），由 `buildRuntime` 与 `assemble` 合并最新 JSON 文件产出一次连接所需的 `runtime` 快照（[`cmd/client/main.go:351-423`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L351-L423)，[`cmd/client/main.go:425-505`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L425-L505)）：
- `assemble` 先调用 `validateManagerHost` 拒绝含 `://` 或 `/` 的 URL 形式（[`cmd/client/main.go:729-774`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L729-L774)），并合并 `cfg.Permissions` 与 `CODEBRIDGE_BASH_PERMISSIONS` 调用 `agentops.SetPermissions`，同时挂载 `service.SetRulePersister` 将运行时授予的权限规则回写至 JSON 配置文件。
- 调用 `subagentProfilesFrom` 过滤空名、重复名及超 64 字节条目后注入 `agentops.SubagentProfiles`，并调用 `sanitizeCustomTools` 过滤非法或与内置工具重名的自定义工具包装器，组装为 `protocol.ToolPolicy`（[`cmd/client/main.go:936-976`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L936-L976)）。

子代理运行管理器 `agentops.RunManager` 在 `main` 中仅随进程创建一次（绑定 `SIGINT`/`SIGTERM` 根上下文，持久化路径为 `<stateDir>/runs.db`），不隶属任何单次 gRPC 会话（[`cmd/client/main.go:149-189`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L149-L189)）。`newRunManagerWith` 通过 `atomic.Pointer[agentops.Service]` 在每次执行与 `SubagentPreflight` 时动态读取当前活跃 `Service`，经 `resolveSubagentRoot` 同时兼容工作区逻辑名和本地根路径；每次配置切换仅调用 `activateRuntime` 替换活跃 `Service`，不中断进行中的子代理运行（[`cmd/client/main.go:272-347`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L272-L347)）。

### 首次注册码入网与设备凭据原子持久化

启动时若未提供 `--device-credential` 覆盖值，客户端从 `clientcred.Load` 按 `clientcred.Key(managerHost, deviceID)` 读取已有凭据；若提供了覆盖值则立即持久化落盘（[`cmd/client/main.go:75-148`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L75-L148)）。`internal/clientcred/store.go` 实现凭据仓库（[`internal/clientcred/store.go:10-66`](https://github.com/edynasty/codebridge/blob/main/internal/clientcred/store.go#L10-L66)）：
- 默认路径 `DefaultPath()` 为 `~/.config/codebridge/credentials.json`（无法解析 Home 时回退 `.codebridge-credentials.json`），索引键为 `managerURL + "|" + deviceID`，文件结构为 `{"credentials": {"<key>": "<cred>"}}`。
- `Save` 对空凭据直接返回；非空时先读取并合并既有条目，创建 `0700` 父目录，写入 `<path>.tmp`（`0600`）并显式 `os.Chmod(tmp, 0o600)` 后 `os.Rename` 原子替换目标文件。

`runGRPCSession` 建立 gRPC 连接前通过 `isPublicGRPCHost` 判定传输安全模式：剥离端口与 IPv6 方括号后，若目标非纯 IP、包含 `.` 且不以 `.local` 或 `.internal` 结尾，则启用系统 CA TLS 并设置 `ServerName`；否则使用明文 `insecure.NewCredentials()`（[`cmd/client/main.go:509-585`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L509-L585)，[`cmd/client/main.go:729-774`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L729-L774)）。拨号启用 HTTP/2 keepalive（`Time: 15s`、`Timeout: 10s`、`PermitWithoutStream: true`），应用层另起 20 秒定时器发送 `protocol.TypeHeartbeat`（[`cmd/client/main.go:646-719`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L646-L719)）。

每次重连时，`runGRPCSession` 均从 `clientState` 刷新最新的 `EnrollmentCode` 与 `DeviceCredential` 写入 `protocol.RegisterRequest` 并发送 `Type: "register"` 信封；收到 `Type: "registered"` 且 `rr.Accepted == true` 后，若 Manager 下发了新 `rr.DeviceCredential`，立即调用 `persistCredential` 原子写入 `clientcred`、更新内存 `state.credential` 并清空一次性 `state.enrollCode`（[`cmd/client/main.go:272-347`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L272-L347)，[`cmd/client/main.go:509-585`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L509-L585)）。

### 指数退避重连与热重载主循环

若启动时初始配置非法导致 `rt == nil`，主循环每 3 秒重新读取配置文件尝试 `buildRuntime`（[`cmd/client/main.go:149-189`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L149-L189)）。当 `rt` 有效时，主循环为每次会话派生独立 `sessionCtx` 并在 `select` 中处理四类事件（[`cmd/client/main.go:190-265`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L190-L265)）：
1. **进程退出（`ctx.Done()`）**：取消当前会话并退出。
2. **配置热重载（`reload`）**：取消旧会话并等待其退出，重新加载 JSON 文件构造新 `runtime`；若新配置校验失败则保留旧 `rt` 不中断服务，成功后 `activateRuntime` 并将退避时间重置为 `reconnectBackoffBase`（1 秒）立即重连。
3. **手动重连（`disconnect`）**：取消旧会话并等待退出，沿用当前 `rt` 立即重连。
4. **会话异常结束（`sessionDone`）**：将 `connected` 置为 `false`、`reconnects` 加 1，调用 `nextBackoff(backoff, time.Since(sessionStarted))` 计算等待时长。退避参数为 `reconnectBackoffBase = 1s`、`reconnectBackoffMax = 15s`、`stableConnectionThreshold = 60s`：若上次会话健康运行至少 60 秒则重置回 1 秒，否则每次翻倍直至封顶 15 秒；无错退出则固定休眠 1 秒。

## 配置文件解析与工作区校验

### JSON 配置模型与读写（`internal/clientconfig`）

`clientconfig.Config` 定义了客户端持久化字段：连接与设备标识（`manager_host`、`device_id`、`device_name`、`access_mode`）、工作区与写权限（`workspaces`、`writable_workspaces`）、工具策略（`enabled_tools`、`disabled_tools`、`custom_tools`）、子代理配置（`subagent_profiles`、`subagent_tabs`）及安全与运行开关（`credential_file`、`allow_sensitive_files`、`enable_lsp`、`bash_allowlist`、`permissions`、`checkpoint_dir`）（[`internal/clientconfig/config.go:15-59`](https://github.com/edynasty/codebridge/blob/main/internal/clientconfig/config.go#L15-L59)）。其中：
- `SubagentProfile` 描述具名子代理配置，涵盖执行 harness（`client`：默认 `omp`，支持 `opencode`/`codex`）、`agent`、`model`、`thinking`、`timeout_seconds`、`extra_args` 与 UI 分组字段 `tab`。
- `SubagentTab` 仅用于本地 UI 分组展示与锁定标记（`name`/`client`/`locked`），运行时实际使用的 harness 始终取自 `SubagentProfile.Client`。

`ResolvePath(args)` 在 `flag.Parse()` 前手工解析 `--config path` / `--config=path`（`required=true`），其次检查 `CODEBRIDGE_CONFIG`（`required=true`），缺省回退 `~/.config/codebridge/client.json`（`required=false`），统一执行 `expandHome` 处理 `~` 前缀（[`internal/clientconfig/config.go:61-130`](https://github.com/edynasty/codebridge/blob/main/internal/clientconfig/config.go#L61-L130)）。`Load` 在非必需且文件不存在时返回空结构体，存在时反序列化并对 `ManagerHost`、`DeviceID`、`DeviceName`、`CredentialFile` 和 `Workspaces` 键值做空白裁剪与 `~` 展开；`Save` 以 2 空格缩进编码 JSON，创建 `0700` 目录并经 `<path>.tmp`（`0600`）原子重命名落盘（[`internal/clientconfig/config.go:132-173`](https://github.com/edynasty/codebridge/blob/main/internal/clientconfig/config.go#L132-L173)）。

### 工作区映射校验（`internal/config`）

`config.ParseWorkspaces(raw, writable)` 解析 `CODEBRIDGE_WORKSPACES` 的逗号分隔 `name=/path` 文本，拒绝空串、缺失 `=`、空名/空路径与重复工作区名，然后委托给 `ParseWorkspaceMap`（[`internal/config/workspaces.go:18-93`](https://github.com/edynasty/codebridge/blob/main/internal/config/workspaces.go#L18-L93)）。

`config.ParseWorkspaceMap(entries, writable)` 直接服务于 JSON 配置文件（允许本地路径包含逗号），执行以下校验：
1. 至少配置 1 个工作区；`writable` 集合中的每个名称必须存在于 `entries` 中，否则报错。
2. 按名称字典序遍历：要求名称与路径均非空、名称不超过 128 字节、去首尾空白后不与已有键重名。
3. 通过 `filepath.Abs` 转为绝对路径并调用 `os.Stat` 验证路径存在且为目录。

校验通过后返回两份结果：仅本地使用的 `roots`（`逻辑名 -> 绝对路径`）和上报给 Manager 的 `[]protocol.Workspace`（仅含逻辑名与 `Writable` 布尔值，不暴露本机文件系统路径）。

## 工具代理执行与子代理生命周期

`runGRPCSession` 收到 `protocol.TypeRequest` 后为每个请求启动独立 goroutine（[`cmd/client/main.go:646-719`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L646-L719)）：
- **超时预算**：普通工具固定 30 秒超时；当 `req.Tool == "agent"` 时读取参数 `timeout_seconds`，大于 0 则按该秒数限时，小于等于 0 则不设客户端硬截止（`budget = 0`，由子代理 harness 自身超时控制）。
- **进度回调**：构造 fire-and-forget 的 `progress` 闭包，将每行进度编码为 `protocol.ProgressEvent` 并以 `protocol.TypeProgress` 发送，写流失败被静默忽略，绝不因进度上报失败中止底层任务。
- **响应上限**：序列化结果若超过 `maxAgentResponseBytes`（`768 KiB`），返回明确错误要求缩小请求范围；最终通过 `protocol.TypeResponse` 回传。

`executeRequest` 负责请求分流（[`cmd/client/agent_tools.go:18-85`](https://github.com/edynasty/codebridge/blob/main/cmd/client/agent_tools.go#L18-L85)）：
- `req.Tool == "agent"`（且 `rt.runs != nil`）交由 `runAgentTool` 通过 `RunManager` 同步等待执行并转发进度；
- `agent_start`、`agent_status`、`agent_result`、`agent_cancel`、`agent_runs` 均由 `handleAgentRunTool` 映射到进程级 `RunManager`；
- 其余文件、搜索、Git、符号与 Bash 工具全部透传给 `rt.service.Execute(ctx, req)`。

`agent_*` 工具族及旧版 `agent` 的生命周期处理如下（[`cmd/client/agent_tools.go:92-169`](https://github.com/edynasty/codebridge/blob/main/cmd/client/agent_tools.go#L92-L169)，[`cmd/client/agent_tools.go:173-212`](https://github.com/edynasty/codebridge/blob/main/cmd/client/agent_tools.go#L173-L212)，[`cmd/client/agent_tools.go:214-275`](https://github.com/edynasty/codebridge/blob/main/cmd/client/agent_tools.go#L214-L275)）：
- **`agent_start`（`startAgentRun`）**：使用 `context.Background()` 调用 `runs.Start`，同步完成参数与 `SubagentPreflight` 准入检查（未知工作区或权限拒绝在此即刻返回错误），通过后立即返回 `agentStartReply`（含 `run_id`/`status`/`started_at` 等），后台运行生命周期脱离该次 RPC。
- **`agent_status`（`agentStatus`）**：经 `lookupRun` 校验必填 `run_id` 后返回 `agentStatusReply`，包含当前状态、实时或终态耗时 `elapsed_ms`、`event_count` 与 `last_event`。
- **`agent_result`（`agentResult`）**：运行未达终态（`!snap.Status.Terminal()`）时返回 `agentResultPending{RunID, Status}`；终态返回 `agentResultTerminal`（含 `output`、`error`、`elapsed_ms`、`finished_at`）。
- **`agent_cancel`（`agentCancel`）**：若已终态直接返回 `Cancelled: false`；否则调用 `runs.Cancel` 并在 `cancelSettleTimeout`（5 秒）内 `runs.Wait` 等待状态收敛，超窗时仍按目标态返回 `status: cancelled, cancelled: true`。
- **`agent_runs`（`agentRuns`）**：按时间倒序列出本地已知运行（默认 20 条，上限 `agentRunsMaxLimit = 100`），因持久化在 `runs.db`，客户端重启后历史记录仍可查询。
- **旧版同步 `agent`（`runAgentTool` / `waitRun` / `forwardRunEvents`）**：启动托管运行后，在 `waitRun` 中以 `runProgressInterval`（250ms）轮询 `runs.Get` 与 `runs.Events`，将新增日志行逐条喂给 `onEvent` 转为 `TypeProgress`（落后于缓冲容量时尽力跳过已淘汰行）。若 RPC 上下文因断流结束，`waitRun` 返回错误并提示调用方使用 `agent_result` 拉取结果，底层运行不受影响。

## 重连运行头同步与游标事件回放

由于 `RunManager` 跨 gRPC 会话存活，客户端在每次注册成功后立即执行“实时订阅 + 历史头通告”两步握手，使 Manager 仅需拉取断线期间缺失的事件后缀（[`cmd/client/main.go:599-645`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L599-L645)，[`cmd/client/runtime_events.go:12-65`](https://github.com/edynasty/codebridge/blob/main/cmd/client/runtime_events.go#L12-L65)）：
1. 调用 `rt.runs.SubscribeEvents("", 256)` 订阅全量实时 `RunEvent` 通道，随后调用 `sendRunHeads` 拉取最近最多 `maxRunSyncHeads`（256）个 `LastSeq > 0` 的运行头（`RunID`/`LastSeq`/`Status`），封装为 `protocol.TypeRunHeads` 发送（超 `768 KiB` 时报错终止本次会话握手）。
2. 启动后台协程消费实时订阅通道，经 `runtimeEventEnvelope` 转为 `protocol.TypeRunEvent` 推送。若单条事件序列化后超过 `768 KiB`，`runtimeEventEnvelope` 会将 `Payload` 替换为 `[runtime event payload omitted: <N> bytes]` 再重编码，确保单条大事件不阻塞事件流。

当 Manager 下发 `protocol.TypeRunReplay`（`protocol.RunReplayRequest`）时，客户端派发异步 goroutine 执行 `replayRunEvents`（[`cmd/client/main.go:599-645`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L599-L645)，[`cmd/client/runtime_events.go:71-115`](https://github.com/edynasty/codebridge/blob/main/cmd/client/runtime_events.go#L71-L115)）：
- 校验游标数量不超过 256，且每个游标满足 `RunID != ""`、`AfterSeq >= 0`、`ThroughSeq >= AfterSeq`。
- 以 `runReplayBatchSize`（200）为批次循环调用 `runs.EventsAfter(cursor.RunID, next, 200)`，严格验证序号连续递增（`ev.Seq == next+1`）且每次循环确有推进，遇缺失空洞立即返回错误。
- 回放上界锁定在握手捕获的 `ThroughSeq`，避免并发追加的新事件导致回放循环无限延伸（新事件由实时订阅流送达）。

## 本地配置 Web UI 与环形日志缓冲

`cmd/client` 在 `startUI` 中初始化并启动 `internal/ui.Server`，默认监听 `127.0.0.1:8190`；当 `--ui-addr` 为空或端口监听失败时仅记录日志禁用 UI，不影响客户端连接 Manager（[`cmd/client/main.go:776-845`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L776-L845)，[`cmd/client/main.go:846-896`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L846-L896)，[`internal/ui/server.go:92-161`](https://github.com/edynasty/codebridge/blob/main/internal/ui/server.go#L92-L161)）。前端界面通过 `//go:embed` 内嵌为单文件字符串 `indexPage`（[`internal/ui/embed.go:1-9`](https://github.com/edynasty/codebridge/blob/main/internal/ui/embed.go#L1-L9)）。

### CSRF 防护与 HTTP 接口

`ui.NewServer()` 启动时用 `crypto/rand` 生成 16 字节随机数并编码为 32 位十六进制 `token`（[`internal/ui/server.go:92-161`](https://github.com/edynasty/codebridge/blob/main/internal/ui/server.go#L92-L161)）。页面与接口采用以下安全边界与路由（[`internal/ui/server.go:22-90`](https://github.com/edynasty/codebridge/blob/main/internal/ui/server.go#L22-L90)，[`internal/ui/server.go:163-226`](https://github.com/edynasty/codebridge/blob/main/internal/ui/server.go#L163-L226)，[`internal/ui/server.go:228-278`](https://github.com/edynasty/codebridge/blob/main/internal/ui/server.go#L228-L278)）：
- `GET /`（`handleIndex`）：仅匹配精确路径 `/`，将内嵌页面中的 `__TOKEN__` 替换为本次进程随机 `token`，响应头强制设置 `Cache-Control: no-store` 与 `X-Frame-Options: DENY`。
- 写操作守卫（`requirePOST`）：所有变更接口必须为 `POST` 且携带精确匹配的 `X-Codebridge-Token` 请求头，否则返回 `405` 或 `401`，阻止本机其他浏览器页面跨站调用。所有 JSON 响应均携带 `Cache-Control: no-store`。
- `GET /api/state`：返回只读运行态快照 `ui.State`（在线态、连接地址、设备 ID/名称、入网状态、凭据与配置路径、工作区状态、启动时间、重连计数、版本号）。
- `GET /api/config`：读取生效配置并将 `SubagentProfiles`/`SubagentTabs` 转换为 `agentops` DTO 返回，`enrollment_code` 恒为空字符串不回显。
- `POST /api/config`：限制请求体不超过 `256 KiB`（`maxConfigBodyBytes`），经 `SaveConfig` 校验 `validateManagerHost` 与 `config.ParseWorkspaceMap`、清洗 `CustomTools`、原子写入 JSON 文件（若提交了新 `enrollment_code` 则同步存入 `state.enrollCode`），并向非阻塞 `reload` 通道发信号触发重连。
- `POST /api/enroll`：限制请求体 `4096` 字节、校验非空 `enrollment_code`，通过特殊哨兵 `ManagerHost: "\x00enroll-only"`（`enrollOnlySentinel`）调用 `SaveConfig`，仅更新内存 `state.enrollCode`、置 `connected=false` 并发送 `reload` 信号，不改写磁盘 JSON 配置。
- `POST /api/disconnect`：向 `disconnect` 通道发信号强制断开重连。
- `GET /api/logs`：调用 `LogTail(200)` 返回最近 200 行日志。

### 环形日志缓冲区 `AttachLogRing`

`AttachLogRing` 实现 `io.Writer`，在互斥锁保护下将每次写入按 `\n` 拆分为非空日志行追加至预分配切片，长度超出 `cap(r.lines)` 时丢弃最旧行，并把原始字节流透传写入底层 `io.Writer`（`os.Stderr`）；`Tail(n)` 在锁内复制末尾 `n` 行返回，供 `/api/logs` 实时轮询展示（[`internal/ui/server.go:92-161`](https://github.com/edynasty/codebridge/blob/main/internal/ui/server.go#L92-L161)）。

## 交互边界、扩展点与注意事项

- **跨模块交互**：上游依赖 Manager 的 gRPC `AgentService.Connect` 流与 `internal/protocol` 信封类型（`legacy-v1-stack`）；下游依赖 `agentops.Service` 与 `agentops.RunManager` 完成具体代码/Shell 工具与子代理执行（`runtime-and-agents`）。
- **测试与扩展点**：`newRunManagerWith` 接受自定义 `adapt func(*agentops.Service) agentops.ExecutorFunc` 参数，允许测试替换真实子代理进程为假执行器，从而在真实 gRPC 流上端到端验证重连、事件回放与准入逻辑（[`cmd/client/main.go:272-347`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L272-L347)）。业务侧可通过 `Config.CustomTools` 封装内置工具别名，通过 `Config.SubagentProfiles` 扩展 `omp`/`opencode`/`codex` 执行配置。
- **实现注意事项（排障必读）**：
  1. **启动值对热重载的遮蔽与状态快照捕获**：`main` 中 `boot.managerHostFromEnvOrFlag`、`boot.deviceID`、`boot.deviceName` 直接承接了含默认回退的非空 flag 值（[`cmd/client/main.go:75-148`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L75-L148)），导致 `buildRuntime` 在热重载时 `firstNonEmpty` 始终命中启动值，UI 修改这三个字段并保存 JSON 后需重启进程才会生效（[`cmd/client/main.go:351-423`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L351-L423)）；同样，若启动时 `fileConfig.WritableWorkspaces` 非空，则 `boot.writableRaw` 非空也会遮蔽热重载的 `WritableWorkspaces` 变更。此外，`startUI` 的 `StateSnapshot` 闭包按值捕获启动时的 `rt` 指针，后续 `reload` 替换 `rt` 不会更新快照里的 `ManagerHost`/`DeviceID`/`DeviceName`（[`cmd/client/main.go:149-189`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L149-L189)，[`cmd/client/main.go:846-896`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L846-L896)）。
  2. **部分布尔 CLI flag 未接入运行时**：`--allow-sensitive-files`、`--enable-lsp` 与 `--transport` 在 `flag` 注册后返回值被丢弃（[`cmd/client/main.go:75-148`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L75-L148)），前两项实际仅由对应环境变量或 JSON 配置控制。
  3. **UI 回环绑定依赖默认参数**：`internal/ui.Server.Listen` 直接监听传入的 `addr` 而不校验是否回环地址（[`internal/ui/server.go:92-161`](https://github.com/edynasty/codebridge/blob/main/internal/ui/server.go#L92-L161)），回环安全隔离依赖默认 `--ui-addr=127.0.0.1:8190`，切勿将其暴露到公网网卡。
  4. **gRPC 单流并发写串行化**：`runGRPCSession` 并发产生心跳、响应、进度、实时事件与回放事件，统一经容量 1 的 `sendMu` 通道串行调用 `stream.Send`（[`cmd/client/main.go:509-585`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L509-L585)），修改发送路径时必须复用 `send` 闭包。
  5. **固定临时文件名落盘**：`clientconfig.Save` 与 `clientcred.Save` 均写入固定 `<path>.tmp` 后重命名（[`internal/clientconfig/config.go:132-173`](https://github.com/edynasty/codebridge/blob/main/internal/clientconfig/config.go#L132-L173)，[`internal/clientcred/store.go:10-66`](https://github.com/edynasty/codebridge/blob/main/internal/clientcred/store.go#L10-L66)），注意 UI 配置保存与 `service.SetRulePersister` 运行时写权限规则均会写同一配置文件。
