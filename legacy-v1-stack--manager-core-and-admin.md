# Manager 调度中心与管理控制台

> 传统 V1 自托管架构中 Manager 控制平面的核心实现，涵盖公网 HTTPS MCP 入口与 gRPC 设备调度中心的启动装配、路由和限流鉴权中间件、多账号映射（AccountResolver）、在线设备注册表、动态工具策略过滤、结构化输出 Schema 与运行事件 Broker；同时包含管理面 Admin API、内嵌维护 Web UI、插件清单与静态资源服务，以及仅记录元数据的 JSONL 审计日志（auditlog）和基于 SQLite 的 MCP 调用历史库（mcpcallstore）。在修改 V1 路由、多租户隔离、工具裁剪或运维控制台前阅读本条目。

## 职责与架构总览

V1 Manager 是面向公网 HTTPS（通常由反向代理终结 TLS）与本地代理（Agent）之间的控制平面：对外提供无状态 Streamable HTTP/SSE 的 MCP 协议入口与管理控制台，对内通过独立 gRPC 监听端口维护设备长连接并路由工具调用与运行事件回放（[`cmd/manager/main.go:41-115`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L41-L115)、[`cmd/manager/main.go:116-195`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L116-L195)）。

```mermaid
flowchart LR
    Client["MCP Client (ChatGPT / OAuth)"] --> HTTP["http.Server (:8080) + logRequests"]
    Operator["Operator Browser / CLI"] --> HTTP
    HTTP --> MCPPipe["withRequestID -> limitMCP -> OAuth/optionalBearer"]
    MCPPipe --> MCPHandler["StreamableHTTPHandler (/mcp)"]
    MCPHandler --> ToolSvc["ToolService (AccountResolver + ToolPolicy + OutputSchema)"]
    ToolSvc --> Reg["Registry (Account Isolation + Per-Device Sem)"]
    ToolSvc --> Audit["auditlog.Logger (Metadata JSONL)"]
    ToolSvc --> CallDB["mcpcallstore.Store (SQLite WAL)"]
    HTTP --> AdminPipe["withRequestID -> AdminHandler (/admin/)"]
    AdminPipe --> AuthStore["authstore.Store (auth.json)"]
    AdminPipe --> Reg
    AdminPipe --> AuditTail["AuditTailer"]
    AdminPipe --> CallDB
    HTTP --> WellKnown["/.well-known/* (OAuth Metadata / Plugin Manifest / Assets)"]
    Agent["Local Client (gRPC Bidi Stream)"] --> GRPC["GRPCAgentServer (:8081)"]
    GRPC --> AuthStore
    GRPC --> Reg
    GRPC --> Broker["RunEventBroker (In-Memory Head/Gap)"]
```

认证凭据持久化（`authstore`）、内嵌 OAuth 2.1 授权服务器（`authserver`）、JWT 校验器（`oauthresource`）以及 gRPC/信封线协议（`pb`/`protocol`，见 `legacy-v1-stack/grpc-wire-protocol`）均在独立包中实现，由 `cmd/manager/main.go` 统一装配。

## 启动装配、路由与中间件

### CLI 参数与核心装配

`main()` 解析 `-addr`（默认 `CODEBRIDGE_ADDR` 或 `:8080`）、`-state-file`（默认 `CODEBRIDGE_STATE_FILE` 或 `./data/auth.json`）和 `-version`，按序初始化 `auditlog.Logger`、`authstore.Store`、可选内嵌 OAuth 授权服务器（设置 `CODEBRIDGE_AS_ADMIN_PASSWORD` 或 `CODEBRIDGE_AS_USERS` 时要求 `CODEBRIDGE_PUBLIC_URL` 为 `https://`，并在状态目录生成 `as-key.pem` 与 `as-store.json`）、`mcpcallstore.Store`、`Registry`、`AccountResolver`、`ToolService`、无状态 `mcp.NewStreamableHTTPHandler`（`Stateless: true` 以支持 SSE 进度流）以及 gRPC 监听器（`CODEBRIDGE_GRPC_ADDR`，默认 `:8081`）（[`cmd/manager/main.go:41-115`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L41-L115)、[`cmd/manager/main.go:116-195`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L116-L195)）。

并发与载荷上限由 `envInt` 解析并做区间校验（越界直接 `log.Fatalf`）：
- `CODEBRIDGE_MAX_INFLIGHT_PER_DEVICE`：默认 `8`（范围 `1..64`），传入 `mgr.NewRegistry`
- `CODEBRIDGE_MAX_MCP_INFLIGHT`：默认 `16`（范围 `1..128`），传入 `limitMCP`
- `CODEBRIDGE_MAX_MCP_REQUEST_BYTES`：默认 `1 MiB`（范围 `64 KiB..8 MiB`），传入 `limitMCP`
- `CODEBRIDGE_MAX_AGENT_CONNECTIONS`：默认 `32`（范围 `1..512`）

### OAuth 配置校验与 HTTP 路由表

`loadOAuthConfig()` 在 `CODEBRIDGE_PUBLIC_URL`、`CODEBRIDGE_OAUTH_ISSUER`、`CODEBRIDGE_OAUTH_JWKS_URL`、`CODEBRIDGE_OAUTH_RESOURCE`、`CODEBRIDGE_OAUTH_ALLOWED_SUBJECTS` 任一非空时开启 OAuth 模式；若已启用内嵌 AS 且未显式指定外部 IdP，则自动将 `Issuer` 与 `JWKSURL` 指向 `CODEBRIDGE_PUBLIC_URL` 和 `/jwks.json`（[`cmd/manager/main.go:294-379`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L294-L379)）。`CODEBRIDGE_OAUTH_SCOPE` 默认 `codebridge.read` 且只允许单个值；`validatePublicURL` 与 `validateResourceURI` 强制使用 `https`（仅 `localhost` 或回环 IP 允许 `http`），且 `CODEBRIDGE_PUBLIC_URL` 不得携带路径、查询参数或片段（[`cmd/manager/main.go:407-448`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L407-L448)）。`parseCSVValues` 与 `parseAccountMap` 均将条目上限约束为 `100`（`subject <= 256B`、`account <= 128B`，禁止重复 subject）（[`cmd/manager/main.go:294-379`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L294-L379)）。

HTTP `ServeMux` 挂载以下端点，外层统一由 `logRequests` 包裹，`http.Server` 超时设为 `ReadHeaderTimeout: 10s`、`ReadTimeout: 15s`、`WriteTimeout: 45s`、`IdleTimeout: 60s`（[`cmd/manager/main.go:200-288`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L288)）：
- 内嵌 AS（启用时）：`/.well-known/oauth-authorization-server`、`/jwks.json`、`/authorize`、`/token`、`/register`
- 插件清单与静态资源：`/.well-known/ai-plugin.json`、`/.well-known/codebridge/ai-plugin.json`、`/.well-known/codebridge-logo.png`、`/.well-known/codebridge-legal.txt`
- RFC 9728 受保护资源元数据（OAuth 启用时）：`/.well-known/oauth-protected-resource` 与 `/.well-known/oauth-protected-resource/mcp`
- 核心入口与探活：`/mcp`、`/admin/`、`/healthz`（返回 `200 ok`）、`/`（返回服务描述 JSON）

### 请求中间件与多账号映射

- **`withRequestID`**：调用 `auditlog.NewRequestID()`，写入请求头 `X-CodeBridge-Request-ID` 与响应头 `X-Request-ID`，供后续工具调用、管理审计与 `logRequests` 关联同一请求（[`cmd/manager/main.go:450-501`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L450-L501)）。
- **`limitMCP`**：先检查 `r.ContentLength > maxBodyBytes` 返回 `413`，再用 `http.MaxBytesReader` 限制流式读取；通过带缓冲信号量 channel 控制并发上限，满载时设置 `Retry-After: 1` 并返回 `429`（[`cmd/manager/main.go:450-501`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L450-L501)）。
- **鉴权层**：OAuth 启用时以 `mcpauth.RequireBearerToken(verifier.Verify, ...)`（`ClockSkew: 30s`）保护 `/mcp`；未启用 OAuth 时交由 `optionalBearer(CODEBRIDGE_MCP_TOKEN, ...)` 使用 `subtle.ConstantTimeCompare` 校验静态 Bearer（若 token 为空则直接放行并输出公网警告）（[`cmd/manager/main.go:200-288`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L288)、[`cmd/manager/main.go:450-501`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L450-L501)）。
- **`AccountResolver`**：`ForSubject(subject)` 在空 subject（本地无 OAuth 模式）时返回 `authstore.DefaultAccount`；命中 `CODEBRIDGE_OAUTH_ACCOUNT_MAP` 时返回共享账号；未命中时返回 subject 自身，确保不同 OAuth 主体默认相互隔离（[`internal/manager/accounts.go:10-38`](https://github.com/edynasty/codebridge/blob/main/internal/manager/accounts.go#L10-L38)）。`ToolService.accountFor` 从 `req.Extra.TokenInfo.UserID` 提取 subject，而每个 HTTP 请求构建 MCP Server 时通过 `mgr.AccountFromRequest` 解析账号（[`cmd/manager/main.go:116-195`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L116-L195)）。

## gRPC 调度、在线设备注册表与运行事件 Broker

### gRPC 设备接入与生命周期

`ServeGRPC` 启动 TCP gRPC 服务并开启 HTTP/2 keepalive（`Time: 20s`、`Timeout: 10s`、`MinTime: 10s`、`PermitWithoutStream: true`）（[`internal/manager/grpc_agent.go:28-89`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L28-L89)）。每个设备连接对应一次 `GRPCAgentServer.Connect` 双向流（[`internal/manager/grpc_agent.go:91-171`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L91-L171)）：
1. 首帧必须为 `type="register"`，经 `sanitizeRegistration` 校验 `device_id`（<=128B）、`device_name`（<=256B）、`version`（<=64B）与工作区列表（<=64 个、去重、名称 1–128B），并强制清空 `Workspaces[i].Path` 以免信任或转发客户端本地物理路径（[`internal/manager/agent_helpers.go:10-47`](https://github.com/edynasty/codebridge/blob/main/internal/manager/agent_helpers.go#L10-L47)）。
2. 先执行 `Auth.VerifyDevice`；失败时回落到 `Auth.EnrollDevice` 消费一次性注册码并签发新凭据，记录 `device.enroll` 审计事件。租户归属始终从持久化状态 `Auth.DeviceAccount` 读取，不采信入站载荷。
3. 创建带 64 缓冲通道的 `grpcConn` 与独立 writer goroutine，通过 `grpcAgentAdapter` 写入 `Registry.Put`（返回 `TypeRegistered` 确认帧并记 `device.connect` / 退出时 `device.disconnect` 审计）。
4. 接收循环持续更新 `lastSeen` 与 `Registry.Touch`，另设 `45s` 应用层心跳兜底超时（主循环每 `10s` 检视，超时返回 `codes.DeadlineExceeded`），并按信封类型分派（[`internal/manager/grpc_agent.go:176-264`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L176-L264)）：
   - `TypeHeartbeat`：保活
   - `TypeResponse`：超 `maxAgentPayloadBytes`（`1 MiB`）时替换为错误响应，否则 `registryConn.Deliver`
   - `TypeProgress`：`registryConn.DeliverEvent` 透传流式进度
   - `TypeRunEvent`：超 1 MiB 丢弃，合法事件交给 `RunEventBroker.Accept`
   - `TypeRunHeads`：交给 `RunEventBroker.Missing` 计算缺口，若存在未同步事件则下发 `TypeRunReplay`

### 在线设备注册表（`Registry`）

`Registry` 用 `sync.RWMutex` 维护 `map[string]*AgentConn`，通过传输无关接口 `streamConn` 解耦底层连接（[`internal/manager/registry.go:15-94`](https://github.com/edynasty/codebridge/blob/main/internal/manager/registry.go#L15-L94)）：
- `Put` 注册同 `device_id` 新连接时会主动 `FailPending("agent connection replaced")` 并关闭旧连接；`Remove` 仅在映射仍指向当前 `target` 时删除并失败挂起请求。
- `List()` 服务管理端全局视图；`ListAccount(account)`、`Workspaces(account, id)` 与 `CallProgress` 均校验 `AccountID`，跨账号访问与离线/不存在设备返回完全相同的 `"device %q is offline or unknown"`，避免越权探测设备 ID（[`internal/manager/registry.go:104-162`](https://github.com/edynasty/codebridge/blob/main/internal/manager/registry.go#L104-L162)、[`internal/manager/registry.go:164-243`](https://github.com/edynasty/codebridge/blob/main/internal/manager/registry.go#L164-L243)）。
- `CallProgress` 为每个在途请求占用单设备信号量 `conn.sem`、分配原子递增 `seq` 请求号并注册 `pendingCall{ch, onEvent}`，通过 `conn.ws.WriteJSON` 发送 `protocol.TypeRequest` 后阻塞等待响应或上下文取消；`Disconnect` 用于管理端踢出设备。

### 运行事件 Broker（`RunEventBroker`）

`RunEventBroker` 按 `(account, deviceID, runID)` 仅在内存中追踪连续高水位 `head`、乱序待补齐集合 `pending` 及最后推进事件 `last`，持久化事件日志由客户端保留（[`internal/manager/run_events.go:11-96`](https://github.com/edynasty/codebridge/blob/main/internal/manager/run_events.go#L11-L96)）：
- `Accept` 校验非空字段与正数 `Seq`，忽略 `<= head` 或已暂存的重复序号；当 `Seq == head + 1` 时推进 `head` 并连续排空 `pending`；乱序事件暂存上限为 `maxPendingRunEvents = 512`，超限返回错误。
- `Missing` 接收设备重连时上报的 `RunHead` 列表（上限 `maxRunSyncHeads = 256`，拒绝非法或重复 `RunID`），对 `LastSeq > managerHead` 的运行生成 `RunReplayCursor{AfterSeq: managerHead, ThroughSeq: advertised.LastSeq}`；`Head` 与 `Last` 提供只读查询（[`internal/manager/run_events.go:98-163`](https://github.com/edynasty/codebridge/blob/main/internal/manager/run_events.go#L98-L163)）。

## MCP 工具策略、结构化输出与调用转发

### 动态工具面与策略过滤

`ToolService.ServerForRequest` 针对每次 HTTP 请求按 `AccountFromRequest(r)` 构建独立 `*mcp.Server`，调用 `registerWithPolicy` 动态注册可用工具（[`internal/manager/tool_policy.go:84-145`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L84-L145)）：
- 内置工具共 17 个（`builtinToolNames`），默认精简集 `piCoreTools` 包含其中 15 个（未配置策略或 `EnabledTools` 为空时默认隐藏 `apply_patch` 和 `rollback_patch`）（[`internal/manager/tool_policy.go:14-82`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L14-L82)）。
- `customToolsForAccount` 合并账号下所有在线设备声明的 `CustomTool`（按名称去重，且目标必须属于 `builtinToolNames`）；`registerCustom` 将调用方参数覆盖到预设参数之上，但锁定 `device_id` 与 `workspace` 防止调用方突破预设边界，并复用底层内置工具的 `OutputSchema`（[`internal/manager/tool_policy.go:84-145`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L84-L145)、[`internal/manager/tool_policy.go:147-178`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L147-L178)）。

### 工具注解、结构化输出 Schema 与进度转发

`annotatedTool` 为每个工具绑定 `toolOutputSchemas[outputSource]`（缺失时直接 `panic`）、`mcp.ToolAnnotations`（`ReadOnlyHint`、`DestructiveHint`、`OpenWorldHint: false`）以及 OAuth 模式下的 `_meta.securitySchemes`（兼容 Go MCP SDK v1.8.0）（[`internal/manager/mcp_tools.go:14-64`](https://github.com/edynasty/codebridge/blob/main/internal/manager/mcp_tools.go#L14-L64)、[`internal/manager/mcp_tools.go:388-416`](https://github.com/edynasty/codebridge/blob/main/internal/manager/mcp_tools.go#L388-L416)）。

MCP 规范要求 `structuredContent` 为 JSON 对象。`tool_output.go` 提供 `schemaObject`/`schemaArray`/`schemaEnum` 等辅助构造器定义全部 17 个内置工具的输出契约（[`internal/manager/tool_output.go:17-64`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_output.go#L17-L64)）；`toolOutputPayload` 在返回前做载荷规整：将 `list` 的裸数组包装为 `{"path", "entries", "count"}`（非数组时返回 `errMalformedPayload`），并将 `rollback_patch` 中客户端可能返回的 `restored_files: null` 归一化为空数组 `[]`（[`internal/manager/tool_output.go:384-425`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_output.go#L384-L425)）。

`invokeArgs` 与 `forwardProgress` 负责执行与可观测性（[`internal/manager/mcp_invoke.go:20-77`](https://github.com/edynasty/codebridge/blob/main/internal/manager/mcp_invoke.go#L20-L77)、[`internal/manager/mcp_invoke.go:144-186`](https://github.com/edynasty/codebridge/blob/main/internal/manager/mcp_invoke.go#L144-L186)）：
1. 提取 `X-CodeBridge-Request-ID` 与 `TokenInfo.UserID`（无请求头时自动生成新请求 ID）。
2. 当请求携带 MCP `ProgressToken` 时，向 `Registry.CallProgress` 注入回调，经 `summarizeProgress` 解析子代理 JSON 进度行（`tool_use`/`tool_result`/`text`/`step_start`/`step_finish`，文本截断至 120 字节）并调用 `session.NotifyProgress` 推送给上游。
3. 通过 `auditErrorKind` 将错误归类为 `timeout`、`canceled`、`device_unavailable`、`invalid_request` 或 `tool_error`（[`internal/manager/mcp_invoke.go:81-142`](https://github.com/edynasty/codebridge/blob/main/internal/manager/mcp_invoke.go#L81-L142)），最后双写 `CallStore`（可选，失败仅打日志不阻断响应）与 `Audit`（必写）。

## 管理面 Admin API、Web UI 与插件清单

### Admin API 路由与安全控制

`AdminHandler` 挂在 `/admin/` 下；当 `CODEBRIDGE_ADMIN_TOKEN` 为空时，包含 UI 在内的全部路径均返回 `404`（[`internal/manager/admin_handler.go:16-103`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_handler.go#L16-L103)）。除 `GET /admin/ui` 外，所有接口均须通过 `bearerMatches`（常量时间比对 `Authorization: Bearer <token>`）：

| 路由 | 方法 | 行为与约束 | 审计事件 |
|---|---|---|---|
| `/admin/ui` | `GET` | 返回内嵌单页 `admin.html`（无密钥静态页，令牌仅存于浏览器 `sessionStorage`），响应头含 `Cache-Control: no-store`、`X-Frame-Options: DENY`、`Referrer-Policy: no-referrer`（[`internal/manager/admin_ui.go:24-95`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_ui.go#L24-L95)） | — |
| `/admin/enrollments` | `POST` | 签发一次性设备注册码，支持 `ttl_seconds`（默认 10 分钟）与 `account_id`（<=128B，默认 `DefaultAccount`）（[`internal/manager/admin_handler.go:16-103`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_handler.go#L16-L103)） | `admin.enrollment.create` |
| `/admin/devices` | `GET` | 汇总 `Auth.ListDevices()` 与 `Registry.List()` 的在线状态及工作区计数（[`internal/manager/admin_handler.go:105-186`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_handler.go#L105-L186)） | — |
| `/admin/devices/{id}` | `DELETE` | 吊销设备凭据并调用 `Registry.Disconnect(id)` 强制断连（[`internal/manager/admin_handler.go:105-186`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_handler.go#L105-L186)） | `admin.device.revoke` |
| `/admin/devices/{id}/rotate` | `POST` | 轮换设备凭据（明文仅返回一次）并断开现有连接（[`internal/manager/admin_handler.go:105-186`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_handler.go#L105-L186)） | `admin.device.rotate` |
| `/admin/audit` | `GET` | 调用 `AuditTailer.Tail(200)` 环形读取审计文件最新 200 行；纯 stdout 模式返回 `available: false`（[`internal/manager/admin_ui.go:24-95`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_ui.go#L24-L95)） | — |
| `/admin/mcp-calls` | `GET` | 按 `tool`/`actor`/`device_id`/`workspace`/`q`/`success`/`since`/`until`/`limit`/`offset` 分页查询并汇总 `CallStore.List`；未配置 `CODEBRIDGE_MCP_DB` 时返回 `404`（[`internal/manager/admin_ui.go:97-148`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_ui.go#L97-L148)） | — |

### GPT 插件清单与内嵌静态资源

`AdminHandler.ServePluginManifest` 服务于 `/.well-known/ai-plugin.json` 与 `/.well-known/codebridge/ai-plugin.json`，仅允许 `GET`/`HEAD`；若 `CODEBRIDGE_PUBLIC_URL` 未配置或非 `https://` 开头则返回 `404`（[`internal/manager/plugin_manifest.go:16-77`](https://github.com/edynasty/codebridge/blob/main/internal/manager/plugin_manifest.go#L16-L77)）。清单声明 `schema_version: "1"`、`auth.type: "none"`（认证由 `/mcp` 的 RFC 9728 流程完成，清单不含凭据）、`api.type: "mcp"`、`api.is_consequential: true`，并引用 `/.well-known/codebridge-logo.png` 与 `/.well-known/codebridge-legal.txt`。这两个静态文件由 `//go:embed` 编译进二进制，经 `ServeEmbeddedAsset` 以 `Cache-Control: public, max-age=3600` 输出（[`internal/manager/assets.go:11-35`](https://github.com/edynasty/codebridge/blob/main/internal/manager/assets.go#L11-L35)）。

## 审计日志（`auditlog`）与调用历史存储（`mcpcallstore`）

### 仅记录元数据的 JSONL 审计日志

`internal/auditlog` 将追加式 JSONL 作为审计真相源：`Event` 仅包含 `time`、`event`、`request_id`、`actor_id`、`tool`、`device_id`、`workspace`、`success`、`duration_ms`、`error_kind`，刻意不记录文件内容或命令参数（[`internal/auditlog/audit.go:15-90`](https://github.com/edynasty/codebridge/blob/main/internal/auditlog/audit.go#L15-L90)）。`New(path)` 在路径为空时输出到 `os.Stdout`；指定文件路径时以 `0700` 创建父目录、`O_CREATE|O_APPEND|O_WRONLY` 和 `0600` 权限打开并显式 `os.Chmod(path, 0o600)`。`Log` 校验 `Event` 非空、补齐 UTC 时间并用互斥锁串行写入；`NewRequestID` 读取 16 字节 `crypto/rand` 输出十六进制 ID，若系统熵源异常则退回 UTC 纳秒时间戳以维持服务可用。

### 基于 SQLite 的 MCP 调用历史库

`internal/mcpcallstore` 使用无 CGO 依赖的 `modernc.org/sqlite`，当 `CODEBRIDGE_MCP_DB` 为空时 `Open` 返回 `(nil, nil)` 关闭该功能（JSONL 审计不受影响）；开启时启用 `busy_timeout(5000)`、`journal_mode(WAL)` 与 `synchronous(NORMAL)`，初始化 `mcp_calls` 表及 `time DESC`/`tool`/`actor_id`/`device_id` 索引，并通过忽略错误的 `ALTER TABLE mcp_calls ADD COLUMN args` 兼容既有库结构（[`internal/mcpcallstore/store.go:22-101`](https://github.com/edynasty/codebridge/blob/main/internal/mcpcallstore/store.go#L22-L101)）。

- **写入与截断**：`Insert` 写入单条调用并将 `ArgsJSON` 截断在 `maxArgsBytes = 16 KiB`（超出附加 `…(truncated)`）；与 `auditlog` 不同，`args` 列保存 bash 命令或子代理任务等工具入参，选址需按敏感数据保护（[`internal/mcpcallstore/store.go:105-178`](https://github.com/edynasty/codebridge/blob/main/internal/mcpcallstore/store.go#L105-L178)、[`internal/mcpcallstore/store.go:180-240`](https://github.com/edynasty/codebridge/blob/main/internal/mcpcallstore/store.go#L180-L240)）。
- **查询与聚合**：`List(Filter)` 经 `filterSQL` 构建纯参数化 `WHERE` 子句（支持精确匹配、时间区间及覆盖 6 个字段的 `LIKE` 子串检索；`limit` 越界回落 `100`、上限 `500`），并同口径聚合 `Stats{Total, Failed, AvgMS, TotalMS}`（[`internal/mcpcallstore/store.go:105-178`](https://github.com/edynasty/codebridge/blob/main/internal/mcpcallstore/store.go#L105-L178)、[`internal/mcpcallstore/store.go:180-240`](https://github.com/edynasty/codebridge/blob/main/internal/mcpcallstore/store.go#L180-L240)）。
- **过期清理**：`Prune(olderThan)` 按 `time < ?` 删除旧记录；Manager 仅在进程启动时依据 `CODEBRIDGE_MCP_DB_RETAIN_DAYS`（默认 `30`，范围 `1..3650`）调用一次（[`cmd/manager/main.go:116-195`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L116-L195)）。

## 已知实现细节与陷阱

- **多设备工具策略短路语义**：`ServerForRequest` 注释描述为“仅当账号下所有设备都禁用某内置工具时才隐藏”，但 `toolDisabledForAccount` 的循环在遇到账号下**任意**一台未允许或禁用该工具的在线设备时即返回 `true` 隐藏工具；当账号下无在线设备时循环不执行并返回 `false`，此时会暴露全部 17 个内置工具（[`internal/manager/tool_policy.go:14-82`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L14-L82)、[`internal/manager/tool_policy.go:84-145`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L84-L145)）。
- **未落地的最大连接数开关**：`CODEBRIDGE_MAX_AGENT_CONNECTIONS` 在启动时被解析并打印到日志，但尚未传给 `ServeGRPC` 或 `Registry` 施加硬性连接数限制（[`cmd/manager/main.go:116-195`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L116-L195)、[`cmd/manager/main.go:200-288`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L288)）。
- **`AccountFromRequest` 覆盖与回落**：[`cmd/manager/main.go:116-195`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L116-L195) 中对 `mgr.AccountFromRequest` 连续赋值两次，实际生效的是后者（调用 `oauthVerifier.Verify`）；其验签失败分支返回 `authstore.DefaultAccount`，依赖外层 `RequireBearerToken` 先行拦截未授权请求，重构路由顺序时不可移除外层鉴权包裹。
- **启动期单次清理与 45s 写超时**：`callStore.Prune` 仅在启动时执行一次，长期运行进程不会自动定期裁剪 SQLite；同时 `http.Server` 配置了 `WriteTimeout: 45s`（[`cmd/manager/main.go:200-288`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L288)），长耗时 MCP 工具与 SSE 进度流受此全局写超时约束。
- **`permission_grant` 审计字段空缺**：`permission_grant` 注册回调调用 `t.invoke(req, "permission_grant", "", "", ...)` 时未填入 `in.DeviceID` 与 `in.Workspace`（仅在内部 `forward` 时传入），导致审计日志与调用库记录该工具时两字段为空（[`internal/manager/mcp_tools.go:388-416`](https://github.com/edynasty/codebridge/blob/main/internal/manager/mcp_tools.go#L388-L416)）。
- **Admin Token 默认输出日志**：启用 `CODEBRIDGE_ADMIN_TOKEN` 后，除非显式设置 `CODEBRIDGE_ADMIN_TOKEN_LOG=false`，否则启动日志会直接打印明文 Admin Token（[`cmd/manager/main.go:200-288`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L288)）。
