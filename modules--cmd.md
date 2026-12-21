# cmd

> 汇聚 CodeBridge 的全部可执行程序入口：V1 远程设备代理客户端（client）、中心服务端（manager）、V2 本机守护进程与多功能 CLI（codebridged）、独立多机 Hub（hub）、运维自检（doctor）以及隔离验收与冒烟测试工具（run-smoke、store-smoke、unified-smoke、p27qualification）。修改命令行参数、环境变量优先级、启动装配或进程级隔离边界时需查阅本模块。

## 职责定位

`/cmd/` 目录只负责进程入口编排：解析命令行参数、环境变量与配置文件，装配底层 `internal/*` 服务，管理 OS 信号、重连循环与进程退出码，不承载核心业务状态机。其中包含两代运行形态与配套验收工具：

- V1 中心化架构：`client` 通过 gRPC 双向流接入 `manager`，`manager` 对外暴露 `/mcp` 与 `/admin/`，并可选内置 OAuth 2.1 授权服务器。
- V2 本机守护与多机 Hub 架构：`codebridged` 提供常驻守护、独立 `files-only` 模式、诊断控制与 `mcp-stdio` 桥接；`hub` 是 `modules/mcphub` 的独立无 CGO 可执行封装。
- 诊断与验收：`doctor` 检测线上部署，`run-smoke`、`store-smoke`、`unified-smoke` 与构建标签受限的 `p27qualification` 在隔离临时目录中验证存储约束、权限拒绝边界、真实 provider 续跑及签名宿主身份。

```mermaid
flowchart LR
  CLI["codebridged"] --> D["modules/daemon"]
  CLI --> H["modules/hostipc"]
  CLI --> P["modules/agentprovider"]
  CLI --> MH["modules/mcphub"]
  HubBin["hub"] --> MH
  Client["client"] --> AO["modules/agentops"]
  Client -->|"gRPC bidi"| Mgr["manager"]
  Mgr --> M["modules/manager"]
  Mgr --> AS["modules/authserver"]
  Smoke["run-smoke / store-smoke / unified-smoke / p27qualification"] --> D
  Smoke --> R["modules/runtime"]
```

## 关键入口与核心机制

### `client`：远程设备代理

`cmd/client/main.go` 维护 `runtime` 与原子状态 `clientState`（`Credential`、`EnrollmentCode`、`connected`、`reconnects`）（[`cmd/client/main.go:40-73`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L40-L73)）。进程启动时仅创建一次 `agentops.RunManager` 并绑定到 `atomic.Pointer[agentops.Service]`，使配置热重载或 gRPC 断线重连不会终止正在执行的子代理任务（[`cmd/client/main.go:155-232`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L155-L232)）。

- **重连与退避**：`nextBackoff` 在 `reconnectBackoffBase`（1s）到 `reconnectBackoffMax`（15s）之间倍增；若会话存活超过 `stableConnectionThreshold`（60s），下一次断线重置退避阶梯；`newRunManagerWith` 与 `resolveSubagentRoot` 在每次执行和预检时动态读取最新 `Service`（[`cmd/client/main.go:246-325`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L246-L325)）。
- **配置装配**：`buildRuntime` 按"环境变量/参数 > JSON 配置文件 > 默认值"合并配置，未显式固定（pinned）的布尔项与可写工作区仍允许由本地配置 UI 修改（[`cmd/client/main.go:378-445`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L378-L445)）；`assemble` 将 `CODEBRIDGE_BASH_PERMISSIONS` 映射为允许/拒绝规则，注册规则落盘回调，构建 `ToolPolicy` 并决定 `grpcTarget`（[`cmd/client/main.go:446-505`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L446-L505)）。
- **gRPC 会话与事件同步**：`runGRPCSession` 建立带 HTTP/2 keepalive（15s/10s）的双向流，每次重连都从 `clientState` 重新填入最新凭据或注册码，在收到 `registered` 后持久化下发凭据（[`cmd/client/main.go:509-580`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L509-L580)）。接收循环分别处理 `TypeRunReplay`、`TypeRequest` 与 `TypeHeartbeat`：`agent` 工具允许通过 `timeout_seconds` 指定或取消客户端超时，其余工具固定 30s 预算，响应体上限为 `maxAgentResponseBytes`（768 KiB）（[`cmd/client/main.go:628-704`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L628-L704)）。TLS 开启完全依赖 `isPublicGRPCHost` 的域名启发式判断（[`cmd/client/main.go:729-753`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L729-L753)）。
- **本地事件重放**：`cmd/client/runtime_events.go` 限制单次头同步最多 256 个 run（`maxRunSyncHeads`），单批重放 200 条（`runReplayBatchSize`），超限事件载荷会被替换为长度占位提示（[`cmd/client/runtime_events.go:12-65`](https://github.com/edynasty/codebridge/blob/main/cmd/client/runtime_events.go#L12-L65)）。`replayRunEvents` 严格要求 `ev.Seq == next+1`，出现序号缺口或无进展立即返回错误（[`cmd/client/runtime_events.go:67-115`](https://github.com/edynasty/codebridge/blob/main/cmd/client/runtime_events.go#L67-L115)）。
- **本地 UI 与自定义工具过滤**：`startUI` 通过 `LoadConfig`/`SaveConfig` 与主循环的 `reload`/`disconnect` 通道协同（[`cmd/client/main.go:776-850`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L776-L850)）；`sanitizeCustomTools` 仅放行目标属于硬编码 `builtins` 集合且不覆盖内置名称、长度不超过 64 的工具包装（[`cmd/client/main.go:956-976`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L956-L976)）。

### `manager`：中心 MCP 与 gRPC 服务端

`cmd/manager/main.go` 组装 `modules/manager` 与可选的 `modules/authserver`（OAuth 2.1 + PKCE + CIMD/DCR）。设置 `CODEBRIDGE_AS_ADMIN_PASSWORD` 或 `CODEBRIDGE_AS_USERS` 时启用内嵌授权服务器，要求 `CODEBRIDGE_PUBLIC_URL` 为 HTTPS，并将 `as-key.pem` 与 `as-store.json` 置于状态文件同级目录（[`cmd/manager/main.go:68-107`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L68-L107)）。

- 服务初始化并发与体大小限额、可选 SQLite `mcpcallstore` 自动过期清理及无状态 `StreamableHTTPHandler`（[`cmd/manager/main.go:115-183`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L115-L183)）。
- 启用 OAuth 时挂载 RFC 9728 受保护资源元数据（含 `/mcp` 路径形式）与 `RequireBearerToken`；未启用时退回 `optionalBearer` 静态令牌（[`cmd/manager/main.go:215-292`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L215-L292)）。`loadOAuthConfig` 在未显式指定外部 IdP 且启用内嵌 AS 时，自动将 `issuer` 和 `jwksURL` 指向 `CODEBRIDGE_PUBLIC_URL`（[`cmd/manager/main.go:294-342`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L294-L342)）。
- 辅助中间件 `withRequestID`、`limitMCP`、`optionalBearer` 与 `logRequests` 负责请求追踪、基于信号量的并发限流（超限返回 429 与 `Retry-After: 1`）、`MaxBytesReader` 体大小限制以及恒定时间令牌比对（[`cmd/manager/main.go:450-501`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L450-L501)）。

### `codebridged` 与 `hub`：V2 守护进程及通用 CLI

`cmd/codebridged/main.go` 按子命令分发 `run`、`files-only`、`smoke`、`probe`、`ctl`、`tunnel`、`mcp-stdio`、`hub`、`files`、`msg`/`message` 与 `agent-mcp-shim`（[`cmd/codebridged/main.go:36-80`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L36-L80)）。

- `runDaemon` 依次打开 `RuntimeStore`、组装 `omp`/`codex`/`opencode` provider 并通过 `DeniedEnvironment` 隔离隧道令牌环境变量，再启动 `AgentRuntime` 与 `daemon.New`（[`cmd/codebridged/main.go:149-206`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L149-L206)）。
- `runProbe` 通过 Unix socket 调用 MCP ingress 工具并原样透出 `_meta` 供审批调试，同时支持 `-expect unauthorized` 断言（[`cmd/codebridged/main.go:237-307`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L237-L307)）。
- `runCtl` 通过 `hostipc.Dial` 与运行中守护进程握手，执行 `health`/`smoke`/`probe`/`call`（[`cmd/codebridged/main.go:325-418`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L325-L418)）。
- `runTunnel`（`doctor`）只报告二进制存在性、参数及 API Key 文件路径/权限状态，不读取或打印密钥值（[`cmd/codebridged/main.go:420-503`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L420-L503)）。
- `parseMCPStdioArgs` 强制互斥本地 `-socket` 与远程 `-hub-url`（及配套 `-hub-token-file`/`-hub-host`）模式，并通过 `compat.ParseSchemaProfile` 校验 schema 档位（[`cmd/codebridged/main.go:525-606`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L525-L606)）。
- `runFilesOnly` 刻意不继承 `CODEBRIDGE_*` 环境变量，默认切换至独立的 `CodeBridgeNativeFiles` 目录并使用 `service.lock` 防止多开（[`cmd/codebridged/files_only.go:18-95`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/files_only.go#L18-L95)）；`resolvedServicePath` 会逐级解析已存在祖先的符号链接，配合 `validateFilesOnlyPaths` 拒绝任何指向或嵌套于 legacy 数据目录的路径（[`cmd/codebridged/files_only.go:122-187`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/files_only.go#L122-L187)）。
- `cmd/hub/main.go` 仅是 `mcphub.RunCLI` 的 17 行独立入口封装（[`cmd/hub/main.go:1-17`](https://github.com/edynasty/codebridge/blob/main/cmd/hub/main.go#L1-L17)）。

### 诊断、冒烟与资格验收入口

- `doctor`：解析 `--url`、`--admin-url`、`--admin-token`、`--device-id`、`--workspace` 等参数及 `CODEBRIDGE_ACCESS_TOKEN`，委托 `doctor.Run` 输出文本或 JSON 报告（[`cmd/doctor/main.go:17-69`](https://github.com/edynasty/codebridge/blob/main/cmd/doctor/main.go#L17-L69)）。
- `p27qualification`：受 `//go:build darwin && p27qualification` 约束的独立验收程序，支持 `identity-probe` 与 `run`；拒绝 `-tunnel=true` 或非 `com.codebridge.app` bundle ID，错误统一以退出码 `64` 拒绝（[`cmd/p27qualification/main.go:1-60`](https://github.com/edynasty/codebridge/blob/main/cmd/p27qualification/main.go#L1-L60)）。
- `run-smoke`：在临时目录启动隔离 `codebridged` 测试真实 provider 的单次 Run 与同会话续跑；涉及真实浏览器（`-browser-binary` / `-browser-matched-benchmark`）时强制要求显式传入 `-authorize-real-browser`（[`cmd/run-smoke/main.go:37-110`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/main.go#L37-L110)）。
- `store-smoke`：直接面向 `modules/runtime` 验证单活跃 run 约束、终态不可逆状态机（`ErrIllegalTransition`）（[`cmd/store-smoke/main.go:189-254`](https://github.com/edynasty/codebridge/blob/main/cmd/store-smoke/main.go#L189-L254)），以及 `ApplyComputerState` 语义重放去重与 `SuspendComputerStateOnLoss` 失联挂起语义（[`cmd/store-smoke/main.go:346-415`](https://github.com/edynasty/codebridge/blob/main/cmd/store-smoke/main.go#L346-L415)）。
- `unified-smoke`（非 Windows）：离线拉起临时 `codebridged`，验证 `read`/`write`/`edit`/`bash`/`grep`/`find`/`ls` 默认拒绝、控制 socket 无法自行授权以及无宿主 App 时 `computer_start` fail-closed（[`cmd/unified-smoke/main.go:167-235`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/main.go#L167-L235)）；`start` 通过隔离的 `HOME`/`PATH`/`TMPDIR`/`LANG=C` 环境直启或借助 `env -i` 临时 launchd job 启动守护进程（[`cmd/unified-smoke/main.go:726-795`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/main.go#L726-L795)）。

## 配置与错误约定

- **配置优先级**：`client` 遵循"flag/env > JSON 文件 > 默认值"；`codebridged run` 通过 `configWithEnv` 先加载 `ApplyEnv` 再解析 flag 使显式参数胜出；`codebridged files-only` 完全隔离环境变量以防凭据与路径泄漏（[`cmd/codebridged/files_only.go:18-95`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/files_only.go#L18-L95)）。
- **退出码**：`codebridged`、`manager` 等常规命令以 `2` 表示参数/配置校验失败、`1` 表示运行时或连接失败；`p27qualification` 对任何非法调用统一退出 `64` 并丢弃诊断日志路径以避免泄露敏感材料（[`cmd/p27qualification/main.go:1-60`](https://github.com/edynasty/codebridge/blob/main/cmd/p27qualification/main.go#L1-L60)）。
- **标准输出纯净性**：`mcp-stdio` 的告警与错误日志只允许输出到 stderr 或 `-log` 文件，避免污染 stdio JSON-RPC 帧；`unified-smoke` 只输出固定诊断文本与 JSON 报告。

## 修改注意事项与已知陷阱

- `cmd/manager/main.go` 中 `mgr.AccountFromRequest` 先被赋值一次，随后立即被基于 `oauthVerifier` 的闭包覆盖（[`cmd/manager/main.go:115-183`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L115-L183)）；改动账号解析逻辑时勿误改前一段死代码。
- `CODEBRIDGE_MAX_AGENT_CONNECTIONS` 在启动时被解析并打印到日志，但当前 `cmd/manager/main.go` 并未将其传入 `mgr.ServeGRPC` 或 `mgr.NewRegistry`（[`cmd/manager/main.go:115-183`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L115-L183)、[`cmd/manager/main.go:215-292`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L215-L292)）。
- `CODEBRIDGE_ADMIN_TOKEN_LOG` 未显式设为 `"false"` 时，`manager` 启动日志会直接输出管理令牌；`CODEBRIDGE_AS_ADMIN_PASSWORD` 仅在 `CODEBRIDGE_AS_USERS` 为空时生效（[`cmd/manager/main.go:68-107`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L68-L107)、[`cmd/manager/main.go:215-292`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L215-L292)）。
- `client` 的 `SaveConfig` 约定 `in.ManagerHost == "\x00enroll-only"` 为仅更新注册码并触发重连的哨兵值，修改 UI 保存协议需保持一致（[`cmd/client/main.go:776-850`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L776-L850)）。
- 新增内置工具时必须同步更新 `sanitizeCustomTools` 里的硬编码 `builtins` 集合，否则自定义包装可能覆盖内置名或无法引用新工具（[`cmd/client/main.go:956-976`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L956-L976)）。
- `isPublicGRPCHost` 对纯 IP 及 `.local`/`.internal` 后缀关闭 TLS；在内网使用自定义公网样式域名但期望明文时会导致握手失败（[`cmd/client/main.go:729-753`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L729-L753)）。
