# MCP 路由、双向事件与审批审计

> 定义 CodeBridge daemon 的 /mcp 调用方分级路由（CallerClass）、工具集注册总控、 工具调用审计脱敏中间件、MCP Events（host.message）双向消息与 Webhook 投递协议， 以及工具调用审批门控（approvalGate）、本地/远程决策与 Grant 作用域校验契约。 修改 MCP 工具可见性、审计字段、事件订阅或审批流前必读。

## 整体契约与请求流

`Daemon` 通过 Unix Socket 暴露唯一的 Streamable HTTP 入口 `/mcp`（无 TCP 监听与 OAuth 端点），并经 Host IPC 接收签名验证的本地 `CodeBridge.app` 审批决策（[`internal/daemon/ingress.go:52-107`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L52-L107)、[`internal/daemon/approvalipc.go:48-126`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalipc.go#L48-L126)）。所有持久化与事件表结构由 `modules/runtime` 与 `modules/hostipc` 提供，daemon 层负责鉴权分级、路由拦截、安全校验和状态通知。

```mermaid
flowchart LR
    Client["MCP Client / tunnel-client"] --> Auth["ingressAuth (UID + Host + Bearer)"]
    Auth -->|"CallerRemoteAI / CallerLocalMCP"| EvIngress["handleMCPEventsIngress"]
    EvIngress -->|"events/list|subscribe|unsubscribe"| EvMgr["mcpEventsManager"]
    EvIngress -->|"initialize / server/discover (inject capabilities.events)"| HTTP["StreamableHTTPHandler -> serverForRequest"]
    EvIngress -->|"tools/call & others"| HTTP
    HTTP --> Audit["mcpToolAuditMiddleware"]
    Audit --> Tools["Registered MCP Tools"]
    Tools -->|"message_*"| EvMgr
    Tools -->|"policy_ask"| Gate["Daemon.approvalGate"]
    EvMgr -->|"Standard Webhooks POST"| Webhook["External Callback Endpoint"]
    EvMgr -->|"notify.post"| HostIPC["hostSrv -> CodeBridge.app"]
    Gate --> ApprSvc["approvalService"]
    Tools -->|"approval_decide (remote_ai + token)"| ApprSvc
    App["CodeBridge.app (signed)"] -->|"Host IPC approval.decision"| ApprIPC["handleApprovalDecision"]
    ApprIPC --> ApprSvc
    ApprSvc -->|"notify.post"| HostIPC
```

## MCP 路由与工具集注册总控

### 调用方分级与入口鉴权

- **分级定义**：`CallerClass` 区分 `CallerRemoteAI` (`"remote_ai"`) 与 `CallerLocalMCP` (`"local_mcp"`)，通过 `withCallerClass` / `callerClassFrom` 写入请求上下文，缺省回退为 `CallerLocalMCP`（[`internal/daemon/mcpserver.go:15-37`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpserver.go#L15-L37)）。
- **认证规则**：`ingressAuth` 强制校验 `Host` 仅限 `localhost` / `127.0.0.1` / `::1`（否则 `403`）、同 UID `PeerCred`（否则 `401`）；携带与启动期 32 字节随机 bearer secret 恒定时间匹配的 `Authorization: Bearer <token>` 归类为 `CallerRemoteAI`，无 `Authorization` 头归类为 `CallerLocalMCP`，错误 token 返回 `401`；非 `/mcp` 路径返回 `404`（[`internal/daemon/ingress.go:52-107`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L52-L107)）。

### 双实例总控与工具可见性矩阵

`Daemon.buildMCPServers` 在启动期（[`internal/daemon/daemon.go:200-227`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L200-L227)）一次性构建 `CallerRemoteAI` 与 `CallerLocalMCP` 两套常驻 `*mcp.Server`，确保审批 token 等跨请求状态存活并使错误的工具 schema 在启动期 fail-fast；运行期由 `serverForRequest` 按 `CallerClass` 选择实例（[`internal/daemon/mcpserver.go:87-103`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpserver.go#L87-L103)、[`internal/daemon/mcpserver.go:178-232`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpserver.go#L178-L232)）。

| 工具集 / 能力 | `NativeFilesOnly=true` | 完整模式 `CallerLocalMCP` | 完整模式 `CallerRemoteAI` | 备注 |
|---|---|---|---|---|
| `mcpServerInstructions` | 禁用 | 注入 | 注入 | [`internal/daemon/mcpserver.go:178-184`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpserver.go#L178-L184) |
| `health`、`registerNativeFileTools` | 注册 | 注册 | 注册 | 基础面 |
| `ping`、`registerComputerTools`、`registerBrowserTools`、`registerProjectManagementTools`、`registerNativeShellTool`、`registerFastTools` | 不注册 | 注册 | 注册 | `agent_*` 额外受 `cfg.EnableAgentTools` 门控 |
| `registerDotTools` (`message_post`, `message_get`) | 不注册 | 注册 | 注册 | 需 `d.mcpEvents != nil`（[`internal/daemon/mcpdottools.go:65-130`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpdottools.go#L65-L130)） |
| `registerDotTools` (`message_dispatch`, `message_list`, `message_wait`, `message_subscriptions`) | 不注册 | 注册 | **禁止** | 防止远端自触发 webhook 或枚举回调（[`internal/daemon/mcpdottools.go:125-215`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpdottools.go#L125-L215)） |
| `registerApprovalTools` (`approval_decide`, `approvals_pending`, `approval-v5.html`) | 不注册 | **禁止** | 注册 | 需持久化 `ApprovalStore`（[`internal/daemon/mcpserver.go:216-221`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpserver.go#L216-L221)、[`internal/daemon/mcpapprovaltools.go:103-203`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpapprovaltools.go#L103-L203)） |
| `registerWidgetSpike` | 不注册 | **禁止** | 仅 `cfg.WidgetSpike` 时注册 | 可选集成钩子（[`internal/daemon/mcpserver.go:194-198`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpserver.go#L194-L198)） |

### Agent 授权、Runtime Watch 与 Delegate MCP 边界

- **`agent_start` 授权与等待**：`agent_start` 在 `d.agentAdmission` 互斥锁内调用 `authorizeAgentMode`（[`internal/daemon/mcpagenttools.go:85-164`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpagenttools.go#L85-L164)、[`internal/daemon/agentruntime.go:201-261`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/agentruntime.go#L201-L261)）：若 `spec.Role != ""` 先检查剥离 `Role` 的旧选择器是否被 `deny`，再检查当前 `agentSelector(spec)` 的策略效应、`trustedAgentAllows` 与 `ConsumeAgentGrant` 原子扣减。未获授权时，`CallerRemoteAI` 返回 `approvalRequiredResult`；`CallerLocalMCP` 释放锁并经 `waitForDecision` 阻塞等待后以 `requestMissing=false` 重新进入 `admit`，若审批被拒、撤销或过期则 fail-closed 返回 `permission_denied: approval_grant_unavailable`，不会二次发起审批。
- **`codebridge/runtime_watch` 与 `events_wait`**：`agent_start` 与 `agent_status` 经 `runtimeWatchMeta` 在 `CallToolResult.Meta["codebridge/runtime_watch"]` 写入 `runtimeWatchGate.mint` 签发的 32 字节 hex 能力 token（绑定 `SessionID`、有效期 1 小时、内存按 SHA-256 键控且上限 1024 条，重启清空）（[`internal/daemon/mcpagenttools.go:85-164`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpagenttools.go#L85-L164)、[`internal/daemon/agentruntime.go:263-305`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/agentruntime.go#L263-L305)）。`events_wait` 仅在 `CallerRemoteAI` 注册（`ui.visibility: ["app"]`、`openai/widgetAccessible: true`），校验会话归属与 `runtimeWatchGate.valid`，约束 `cursor >= 0` 且 `timeout_seconds` 在 `[1, 25]`，以 `100ms` 轮询 `EventsAfter(out.Cursor, 200)` 并仅回放同 `SessionID` 且 `run:` 前缀流事件（[`internal/daemon/mcpagenttools.go:213-276`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpagenttools.go#L213-L276)、[`internal/daemon/agentruntime_test.go:110-189`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/agentruntime_test.go#L110-L189)）。
- **Delegate MCP Shim 与浏览器输出/鉴权边界**：`RunAgentMCPShim` 为 provider 子进程通过独立 run-scoped Unix Socket（`CODEBRIDGE_AGENT_MCP_SOCKET` 与 64 字符 `CODEBRIDGE_AGENT_MCP_TOKEN`，不持有主 daemon ingress secret）提供 `codebridge-browser-delegate` stdio 代理；启动时严格校验上游工具集仅限 `browserOnlyToolNames`（`browser_observe`、`browser_act`、`browser_navigate`、`browser_status`、`browser_stop`、`browser_auth_required`），并在每次工具响应前清空 `result.Meta = nil`，阻止审批 token 与 `runtime_watch` 流入 delegate（[`internal/daemon/agentshim.go:13-62`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/agentshim.go#L13-L62)）。浏览器交互结果由 `finishBrowserResult` 核对 Grant 存活性、输出门控与弹窗状态，Grant 失效或处于认证状态时抑制 `Observation`（[`internal/daemon/browseract.go:899-945`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/browseract.go#L899-L945)）；`browser_auth_required` 经 `browserAuthRequiredCaller` 校验会话与页面归属并在 `browserLane` 内将状态切换为 `auth_required`（`caller_declared`），仅返回安全状态与 `JournalCursor`（[`internal/daemon/browseract.go:950-985`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/browseract.go#L950-L985)）。

## 工具调用审计与敏感字段脱敏中间件

每个 `*mcp.Server` 创建时即挂载 `d.mcpToolAuditMiddleware(class)`（[`internal/daemon/mcpserver.go:186`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpserver.go#L186)）：

- **拦截范围与排除名单**：仅拦截 `method == "tools/call"`；排除 `appOnlyAuditExcludedTools`（`approval_decide`、`approvals_pending`、`events_wait`、`preview_handoff`、`preview_signal`、`preview_status`、`preview_stop`），防止一次性审批 token 或内部 plumbing 回调进入审计库（[`internal/daemon/mcptoolaudit.go:16-68`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcptoolaudit.go#L16-L68)）。
- **字段采集与落盘**：当 `d.cfg.Store` 实现 `toolCallAuditStore` 时，`buildToolCallAuditRecord` 采集调用方分级、`ServerSession.InitializeParams().ClientInfo`、工具目标摘要（`summarizeToolTarget`）、耗时、参数/结果字节数及估算 token 数（覆盖 `TextContent`、`ImageContent`、`AudioContent`、`EmbeddedResource` 与回退 `StructuredContent`），以 2 秒独立超时写入 `RecordMCPToolCall`；写库错误仅记 warn 日志，不影响工具返回（[`internal/daemon/mcptoolaudit.go:54-65`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcptoolaudit.go#L54-L65)、[`internal/daemon/mcptoolaudit.go:70-125`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcptoolaudit.go#L70-L125)、[`internal/daemon/mcptoolaudit.go:236-318`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcptoolaudit.go#L236-L318)）。
- **双重脱敏与截断**：
  1. JSON 结构脱敏：`scrubAuditValue` 递归检查对象键名，凡包含 `isSensitiveAuditKey` 关键词（`token`、`password`、`passwd`、`secret`、`api_key`、`apikey`、`authorization`、`cookie`、`credential`、`private_key`）一律替换为 `"[REDACTED]"`（[`internal/daemon/mcptoolaudit.go:161-223`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcptoolaudit.go#L161-L223)）；
  2. 文本脱敏与 UTF-8 安全截断：参数 JSON 与结果摘要再经 `d.redactor.redact` 处理并按 `16384` 字节截断（错误消息按 `1024` 字节截断）（[`internal/daemon/mcptoolaudit.go:83-104`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcptoolaudit.go#L83-L104)、[`internal/daemon/mcptoolaudit.go:320-342`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcptoolaudit.go#L320-L342)）。
- **状态分类**：`classifyCallToolOutcome` 将传输层错误归类为 `ToolCallError` (`transport_error`)；检测到 `res.Meta["codebridge/approval"]`（仅判存在性，不读 token）或 `approval_required` 归类为 `ToolCallApprovalRequired`；匹配授权/作用域拒绝关键词（如 `permission_denied`、`native_shell_grant_required`、`native_files_scope_denied`、`desktop_access_required` 等）归类为 `ToolCallDenied`；其余 `IsError` 归类为 `ToolCallError`（[`internal/daemon/mcptoolaudit.go:320-369`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcptoolaudit.go#L320-L369)）。

## MCP Events 双向消息（`host.message`）与 Webhook 投递

### 能力声明注入与 JSON-RPC 路由

`handleMCPEventsIngress` 包裹在 `StreamableHTTPHandler` 之外（[`internal/daemon/ingress.go:53-57`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/ingress.go#L53-L57)），仅检查非 `NativeFilesOnly` 且 `POST`、请求体不超过 `4 MiB` 的 JSON-RPC 报文（[`internal/daemon/mcpevents.go:1039-1144`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L1039-L1144)）：

- `initialize` 与 `server/discover`：经 `bufferedResponseWriter` 缓冲 2xx 响应，在 `application/json` 或 `text/event-stream` 的 `data:` JSON 帧中向 `result.capabilities` 注入 `"events": {}`，并重算 `Content-Length`。
- `events/list`、`events/subscribe`、`events/unsubscribe`：直接由 `mcpEventsManager.handleRPC` 拦截处理（无 `id` 通知返回 `202 Accepted`）；`events/list` 校验调用方 principal 后返回唯一事件定义 `host.message`（交付模式 `webhook`）（[`internal/daemon/mcpevents.go:235-349`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L235-L349)、[`internal/daemon/mcpevents.go:395-481`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L395-L481)）。

### 订阅过滤、确定性 ID 与 TTL 规则

- **过滤规范化**：`parseAndCanonicalizeMessageFilter` 仅接受可选字符串字段 `channel` 与 `target`（`<= 128` 字节、禁 `\x00\r\n`、拒未知字段），序列化为键有序的规范 JSON；`deterministicSubscriptionID` 对 `principalID\0callbackURL\0host.message\0canonicalArgs` 做 SHA-256 取前 12 字节 hex 生成 `sub_<24hex>`（[`internal/daemon/mcpevents.go:235-349`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L235-L349)）。
- **TTL 管理**：`parseSubscribeTTL` 省略 `ttlMs` 默认 `24h`；显式 `ttlMs: null` 创建永不过期订阅（`refreshBefore: null`）；正整数毫秒裁剪至 `[5m, 30d]`；非正值或非法类型返回 JSON-RPC `-32602`（[`internal/daemon/mcpevents.go:24-90`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L24-L90)、[`internal/daemon/mcpevents.go:319-349`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L319-L349)）。
- **订阅更新与退订**：`handleEventsSubscribe` 校验后写入 `UpsertMCPEventSubscription` 并保留 `10m` 旧密钥轮换窗口（`secretRotationWindow`）；`handleEventsUnsubscribe` 按 `principalID` 与确定性 `subID` 删除（[`internal/daemon/mcpevents.go:395-481`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L395-L481)、[`internal/daemon/mcpevents.go:483-514`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L483-L514)）。

### Webhook 安全校验、Challenge 与重试投递

- **防 SSRF 与代理策略**：`validateWebhookURL` 强制绝对 `https://`、无凭证/fragment、禁止 `localhost`/`.localhost`/`.local`/`.internal` 及非公网 IP。代理优先级为 `CODEBRIDGE_WEBHOOK_PROXY`（`"direct"`/`"none"` 强制直连）→ tunnel 参数 `--control-plane.http-proxy` → `HTTPS_PROXY`/`HTTP_PROXY`。直连模式下 `validatedWebhookDial` 在拨号时解析 DNS 并逐一通过 `publicWebhookAddress` 拦截回环、私有、链路本地、CGNAT 及保留网段；HTTP 客户端超时 `10s` 且禁用自动重定向（[`internal/daemon/mcpevents_webhook.go:89-140`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents_webhook.go#L89-L140)、[`internal/daemon/mcpevents_webhook.go:147-215`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents_webhook.go#L147-L215)、[`internal/daemon/mcpevents_webhook.go:220-290`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents_webhook.go#L220-L290)）。
- **密钥与 Standard Webhooks 签名**：`validateWebhookSecret` 要求 `whsec_` 前缀及严格 Base64 解码为 `24–64` 字节。`signStandardWebhook` 用 HMAC-SHA256 计算 `msgID.timestamp.body` 生成 `v1,<base64>`；在 10 分钟轮换窗口内同时附带旧密钥签名（空格分隔）（[`internal/daemon/mcpevents_webhook.go:220-290`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents_webhook.go#L220-L290)）。
- **回调 Challenge 验证**：订阅首次出现 `(principalID, callbackURL, sha256(secret))`（未命中 `10m` / 上限 `256` 条的内存验证缓存）时，`verifyWebhookCallback` 发送 `{"type":"verification","challenge":"<48hex>"}` 并附 `webhook-id`/`webhook-timestamp`/`webhook-signature`/`X-MCP-Subscription-Id`，要求 2xx JSON 恒定时间比对回显相同 `challenge`；失败返回 JSON-RPC `-32015` 及 `data.reason`（如 `invalid_url`、`timeout`、`unreachable`、`redirect_blocked`、`http_status`、`invalid_response`、`challenge_failed`）（[`internal/daemon/mcpevents.go:395-481`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L395-L481)、[`internal/daemon/mcpevents_webhook.go:302-398`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents_webhook.go#L302-L398)）。
- **出站派发 (`dispatchDotMessage`)**：先脱敏并按 `idempotency_key` 落盘 `outbound` 消息（重复直接返回 `duplicate=true` 不重发），再按 `channel`/`target` 过滤活跃订阅。`buildDotMessageEventBody` 超过 `240 KiB` 时截断 `text`（必要时置空 `metadata`）并设 `truncated=true`，严格不超 `256 KiB`（远端可调 `message_get(message_id)` 读取全文）。投递并发上限 `4`（`maxWebhookDispatchConcurrency`）；`deliverWebhookEvent` 跨重试复用 `eventID` 并重算时间戳与签名，默认退避 `[1s, 3s]`（最多 3 次），仅对网络错误、`429`、`5xx` 重试；收到 `410 Gone` 自动删除订阅，拒绝 `3xx`、`413` 及其他 `4xx`（[`internal/daemon/mcpevents.go:615-698`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L615-L698)、[`internal/daemon/mcpevents.go:714-864`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L714-L864)、[`internal/daemon/mcpevents_webhook.go:404-508`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents_webhook.go#L404-L508)）。

### 入站回复与零轮询等待

- `message_post` 触发 `receiveDotReply` 写入 `inbound` 消息，**永不**触发出站 `host.message`（防反馈环）；非重复消息调用 `wakeWaiters()` 广播关闭等待 channel，并经 `broadcastDotMessageNotify` 广播 Host IPC `notify.post`（`kind: "host.message.received"`）通知 `CodeBridge.app`（[`internal/daemon/mcpevents.go:866-972`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L866-L972)、[`internal/daemon/mcpevents.go:1159-1185`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L1159-L1185)）。
- `message_wait` 触发 `waitDotReply`：每轮循环先取 `waitSignal()` 再查库以防漏唤醒，超时默认 `25s`、裁剪至 `[0.1s, 60s]`，命中后返回 `found=true`、`latest_seq` 与消息列表（[`internal/daemon/mcpevents.go:866-972`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpevents.go#L866-L972)、[`internal/daemon/mcpdottools.go:132-215`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpdottools.go#L132-L215)）。

## 工具调用审批门控、决策流与 Grant 校验

### `approvalGate` 与一次性内存 Token 契约

1. **门控判定**：`Daemon.approvalGate` 在 `policyAsk == false` 时直接放行；否则要求 `d.approvals` 已装配，并先调用 `grantAvailable(verb, selector, sessionID)` 检查存活 Grant（仅探测不消费，真正原子扣减由业务层调用 `consumeGrant` 在单事务内撤销 `once` Grant，防并发双花）（[`internal/daemon/approvalservice.go:499-591`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L499-L591)、[`internal/daemon/approvalservice.go:713-820`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L713-L820)、[`internal/daemon/store.go:412-443`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L412-L443)）。
2. **创建待审批与防洪**：无存活 Grant 时，`requestApprovalBound` 在写库前校验 `maxPendingPerSession = 3`（超限返 `invalid_state`/`approval_pending_overflow`）；本地调用方同 `session+verb+selector+channel` 复用已有 pending 并刷新 token，`CallerRemoteAI` 保留每次请求独立 token 以免破坏已挂载 Widget。32 字节随机 hex token 仅按 `sha256(token)` 存内存 `tokens` map，绝不持久化或记日志（[`internal/daemon/approvalservice.go:38-102`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L38-L102)、[`internal/daemon/approvalservice.go:238-321`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L238-L321)）。
3. **Widget 透传与脱敏边界**：`approvalRequiredResult` 返回 `IsError: true` 但 JSON-RPC 无 transport error（确保 `CallToolResult.Meta["codebridge/approval"]` 穿透隧道抵达审批 Widget）；文本内容和 `approvalHintOutput` 绝不携带 token（[`internal/daemon/mcpapprovaltools.go:21-78`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpapprovaltools.go#L21-L78)）。

### 远程与本地双轨决策流

- **远程决策（`remote_human` / MCP UI-only）**：仅在 `CallerRemoteAI` 注册 `ui://codebridge/approval-v5.html`（空 CSP，并由只读中间件兼容 `v2`/`v3`/`v4` 缓存 URI）、`approval_decide`（`visibility: ["app"]`，`openai/widgetAccessible: true`）与无 token 的 `approvals_pending`。`decideRemote` **任何尝试都会立即删除内存 token**（严格一次性），恒定时间校验 `approvalID` 与绑定 `principalID`，并核对 `sessionID`；`verb` 与 `selector` 仅取自持久化记录，不可由入参覆盖（[`internal/daemon/mcpapprovaltools.go:103-203`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpapprovaltools.go#L103-L203)、[`internal/daemon/approvalservice.go:348-484`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L348-L484)）。
- **本地决策（`local_ui` / Host IPC `approval.decision`）**：`handleApprovalDecision` 校验 `RoleApp`、`SignatureVerified()`、`CapRuntime` 并复验 `verifyAppPeer(PID)`；`decideLocal` 无需 token，但会主动吊销该 `approvalID` 对应的所有内存 token，阻断后续远程重放。创建与决策成功后均经 `broadcastApprovalNotify` 广播不含 token/selector 的 `notify.post` (`kind: "approval"`)（[`internal/daemon/approvalipc.go:48-126`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalipc.go#L48-L126)、[`internal/daemon/approvalservice.go:348-484`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L348-L484)）。本地阻塞等待方通过 `waitForDecision`（每 `250ms` 轮询持久化状态至终态、取消或超时触发过期）获取结果（[`internal/daemon/approvalservice.go:499-591`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L499-L591)）。

### Grant 作用域与权限收窄规则

`decideLocked` 与 `approvalAllowedScopes` 联合 `ApprovalStore.DecideApproval` 写锁内校验，强制执行以下约束（违规映射为 `permission_denied` / `invalid_state`，Host IPC 通过 `approvalErrorCode` 转换为对应错误码）（[`internal/daemon/approvalservice.go:348-484`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L348-L484)、[`internal/daemon/approvalservice.go:713-820`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L713-L820)、[`internal/daemon/approvalipc.go:48-126`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalipc.go#L48-L126)、[`internal/daemon/store.go:412-443`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/store.go#L412-L443)）：

| 请求渠道 / 动词条件 | 决策渠道 | 允许作用域 | 拒绝错误码 (`reason`) |
|---|---|---|---|
| 任意 `local_ui` 请求 | `remote_human` | 禁止（空集） | `approval_invalid_channel` |
| `secret.read` 或 `cloud.upload` | `remote_human` | 禁止（空集） | `approval_verb_forbidden` |
| 任意允许动词 | `remote_human` | 仅 `once` (`5m`) / `session` (`1h`) | 请求 `project`/`always` 报 `approval_scope_widening` |
| `browser.browse`（`site==""` 或 `site=="*"`） | 任意允许渠道 | 仅 `once` | 请求其他作用域报 `approval_scope_denied` / `approval_scope_widening` |
| `browser.browse`（精确 profile + canonical site） | `local_ui` | `once`、`session`、有 `ProjectID` 时含 `project`、`always` | 超出范围报 `approval_scope_denied` |
| `secret.read`、`cloud.upload`、`agent.start` 及其他动词 | `local_ui` | `once`、`session` | 请求 `project`/`always` 报 `approval_scope_denied` / `approval_scope_widening` |

### 待审批队列过期与重启失效

- **生命周期常量**：待审批与 token 有效期 `approvalTTL = 10m`，`once` 未使用准入窗口 `approvalOnceTTL = 5m`，`session` 有效期 `approvalSessionTTL = 1h`（[`internal/daemon/approvalservice.go:38-102`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L38-L102)）。
- **启动期 fail-closed 清空**：`Daemon.Run` 在打开监听前调用 `d.approvals.expireAllPending()`，清空内存 `tokens` 并调用 `store.InitializeApprovalLifecycle(now)` 原子失效遗留 `pending` 审批与旧 `once` Grant，避免重启后残留悬空审批（[`internal/daemon/daemon.go:302-308`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/daemon.go#L302-L308)、[`internal/daemon/approvalservice.go:596-669`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L596-L669)）。
- **惰性过期清扫**：`sweepLocked(now)` 在 `requestApprovalLocked`、`grantAvailable`、`consumeGrant`、`pendingCount`、`pendingExists`、`summaries` 入口执行：每次先清理过期内存 token，再按 `approvalSweepInterval = 1m` 节流调用 `store.ExpirePendingApprovals(now - approvalTTL)` 标记过期并写入 `policy.approval.expired` 审计事件（[`internal/daemon/approvalservice.go:596-669`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalservice.go#L596-L669)）。

### 审批管理查询、Grant 吊销与 Widget 前端状态机

- **Host IPC 审批状态与 Grant 吊销**：`hostipc.MethodRuntimeCommand` 支持 `"approval_status"` 与 `"approval_revoke"`（仅 `RoleApp` + `CapRuntime` + 签名验证可调用），分别路由到 `approvalService.status` 与 `approvalService.revoke`，出错时经 `approvalErrorCode` 转换或返回 `approval_management_failed`（[`internal/daemon/runtimecommand.go:170-186`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/runtimecommand.go#L170-L186)、[`internal/daemon/runtimecommand.go:430-445`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/runtimecommand.go#L430-L445)）。`status()` 先清理过期审批，返回 `approval_api_version: 1`、`once_ttl_seconds: 300`、待审批列表（含按 `channelLocalUI` 计算的 `AllowedScopes`、`RequestChannel`、`SessionCallerClass`，绝不泄露 token）及最近最多 `approvalRecentGrantLimit = 100` 条 Grant，且存储异常时显式报错而不返回空状态；`revoke()` 校验 `grant_id` 与 `approval_id` 成对绑定（不匹配报 `approval_grant_binding_mismatch`），将未消费 Grant 设为 `revoked` 阻断后续准入，已 `consumed` 的 Grant 保持终态幂等（[`internal/daemon/approvalstatus.go:55-118`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalstatus.go#L55-L118)、[`internal/daemon/approval_lifecycle_test.go:139-197`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approval_lifecycle_test.go#L139-L197)、[`internal/daemon/approval_continue_lifecycle_test.go:106-146`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approval_continue_lifecycle_test.go#L106-L146)）。
- **统一审批与运行完成 Widget (`approvalwidget.html`)**：在审批分支下读取 `meta["codebridge/approval"]`，通过 `decisions` `Map` 防重提交并限定 `once`/`session` 作用域调用 `approval_decide`；遭遇传输失败时禁止重试并提示在签名 App 核对状态，批准后先用 `setWidgetState({codebridge_approval_followup})` 持久化围栏再发送至多一次 `sendFollowUpMessage`；无待审批与 watch 元数据时隐藏 `#activity` 并请求宿主关闭（[`internal/daemon/approvalwidget.html:19-97`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalwidget.html#L19-L97)）。在 `codebridge/runtime_watch` 分支下校验标识符、3600s 期限及 `run_id`/`session_id`/`project_id` 一致性，页面可见时每 `250ms` 轮询 `events_wait`（隐藏或 `pagehide` 暂停），检测到终态事件（`completed`/`failed`/`cancelled`/`timeout`/`interrupted`）后经 `setWidgetState({codebridge_followup})` 防重放围栏触发至多一次完成 follow-up（[`internal/daemon/approvalwidget.html:105-175`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/approvalwidget.html#L105-L175)）。
