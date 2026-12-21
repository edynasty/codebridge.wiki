# 统一 MCP HTTP 服务与传输层

> 定义 internal/mcphub.Server 与 ServerConfig 如何在单一 http.Handler 上装配健康检查、OAuth 发现与可选内置 AS、Streamable HTTP、Legacy SSE、单机隔离路径与 ExtraRoutes，并实现有状态/无状态会话管理、fail-closed 鉴权与 DELETE /mcp 拆除探测处理、ConnectedClients 指纹脱敏聚合及 RFC 9110 gzipMiddleware。修改 Hub HTTP 路由、会话策略、客户端身份解析或响应压缩前应先阅读本文。

## 职责与总体请求链路

`Server` 与 `ServerConfig` 为 Embedded 和 Split 两种运行模式提供统一的 MCP HTTP 服务契约（[`internal/mcphub/server.go:38-74`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L38-L74)），其核心默认常量为（[`internal/mcphub/server.go:26-35`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L26-L35)）：

- `DefaultSessionTimeout`：`2 * time.Hour`，用于有状态 Streamable HTTP 会话空闲超时与无状态客户端缓存过期（注释说明该值避免长周期云端 Agent 会话因 404 频繁重连，同时保持有界回收）。
- `DefaultMaxSessions`：`256`，限制并发有状态 MCP 会话总数（Streamable HTTP + SSE）。
- `DefaultMaxRequestBodyBytes`：`4 << 20`（4 MiB），限制入站 MCP JSON-RPC 请求体大小。

`NewServer` 执行 fail-closed 构造校验：拒绝空的 `Authenticator` 与 `Provider`，补齐默认值（`Version` 默认 `"dev"`，默认丢弃日志输出），关闭 SDK 内置 localhost 保护（`DisableLocalhostProtection: true`）以改由 `HostAndOriginGuardWithDynamic` 统一防护直连与反代流量，为 Streamable HTTP 开启 `JSONResponse: true`，创建轻量级 `protoServer`，订阅 `Provider.OnCatalogChanged` 并调用 `buildHandler` 生成根 `http.Handler`（[`internal/mcphub/server.go:134-182`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L134-L182)）。对外方法包含 `Handler()`、`Close()`（取消目录变更订阅）与 `ActiveSessions()`（先清理过期条目再返回 `len(streamSessions)+len(statelessServers)+activeSSECount`）（[`internal/mcphub/server.go:185-204`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L185-L204)）。

```mermaid
flowchart LR
    Client["MCP / OAuth 客户端"] --> Gzip["gzipMiddleware"]
    Gzip --> Mux["http.ServeMux (buildHandler)"]
    Mux --> Health["/healthz (handleHealthz)"]
    Mux --> PRM["/.well-known/oauth-protected-resource"]
    Mux --> AS["EmbeddedAS (可选 OAuth 2.1 AS)"]
    Mux --> Extra["ExtraRoutes (自定义扩展)"]
    Mux --> Guard["HostAndOriginGuardWithDynamic"]
    Guard --> RootMCP["/ (精确匹配) 与 /mcp"]
    Guard --> LegacySSE["/sse 与 /messages"]
    Guard --> Scoped["/hosts/{host_id}/* (handleHostScoped)"]
    RootMCP --> StreamH["handleStreamable (+可选 EventsMiddleware)"]
    Scoped --> StreamH
    LegacySSE --> SSEH["handleSSE"]
    Scoped --> SSEH
    StreamH --> Resolve["serverForRequest"]
    SSEH --> Resolve
    Resolve --> SessionSrv["sessionMCPServer"]
    SessionSrv --> Provider["ToolProvider + compat.SanitizeResult"]
```

## 路由装配与安全守卫

`buildHandler` 在单一 `http.ServeMux` 上注册全部端点，并在最外层包裹 `gzipMiddleware`（[`internal/mcphub/server.go:305-379`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L305-L379)）：

| 路径 | 处理器与行为 | 守卫与鉴权 |
| --- | --- | --- |
| `/healthz` | `handleHealthz`，仅允许 `GET`/`HEAD`（其余返回 `405` 与 `Allow: GET, HEAD`），设置 `Cache-Control: no-store`，返回 `status`、`version`、`hub_id`、`multi_host`、`stateless`、`active_sessions`（[`internal/mcphub/server.go:381-397`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L381-L397)） | 无鉴权，不在 `guard` 内 |
| `/.well-known/oauth-protected-resource` 与尾斜杠变体 | `Authenticator.ProtectedResourceMetadataHandler()`（RFC 9728） | 不在 `guard` 内 |
| `/.well-known/oauth-authorization-server`（含尾斜杠）、`/.well-known/openid-configuration`、`/authorize`、`/token`、`/register`、`/jwks.json` | 仅当 `ServerConfig.EmbeddedAS != nil` 时挂载对应 `EmbeddedAS` 方法 | 不在 `guard` 内 |
| `/` 与 `/mcp` | `/` 仅精确匹配根路径（非 `/` 路径返回 `404`），与 `/mcp` 均委托 `handleStreamable` 并传入对应 `resourcePath` | `guard` + `AuthenticateRequest` |
| `/sse` 与 `/messages` | 均委托 `handleSSE`，且 `resourcePath` 统一为 `"/sse"` | `guard` + `AuthenticateRequest` |
| `/hosts/{host_id}/{mcp,sse,messages}` | `handleHostScoped` 剥离 `/hosts/` 并要求恰好两段且 `host_id` 非空，否则返回 `404`；分别路由至 `handleStreamable` 或 `handleSSE` 并固定 `fixedHostID`（[`internal/mcphub/server.go:399-419`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L399-L419)） | `guard` + `AuthenticateRequest` + `id.AllowsHost(fixedHostID)` |
| `ExtraRoutes(mux)` | 直接在 `mux` 上追加自定义路由（例如 Split 模式的反向 WS 端点，见 `universal-mcp-hub`） | 不自动经过 `guard`，但仍经过外层 `gzipMiddleware` |

`guard` 由 `HostAndOriginGuardWithDynamic(allowedHosts, cfg.AllowedOrigins, dynamicHosts)` 构建：`allowedHosts` 复制 `cfg.AllowedHosts` 并在非空时追加 `cfg.PublicURL`；当 `DynamicPublicURL` 或 `EmbeddedAS` 任一非空时，构造 `dynamicHosts` 实时汇总 `DynamicPublicURL()` 与 `EmbeddedAS.Issuer()`（具体校验实现见 `universal-mcp-hub/auth-tokens-and-admin`）。

## 会话管理与 Fail-Closed 处理

请求上下文通过 `requestTarget` 与 `sessionOwner{AccountID, ScopeChannel, FixedHostID}` 传递鉴权身份与隔离范围（[`internal/mcphub/server.go:76-131`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L76-L131)）。

### Streamable HTTP（`handleStreamable`）

1. **鉴权与 `DELETE /mcp` 拆除探测**：先调用 `Authenticator.AuthenticateRequest(w, r, resourcePath)`；失败直接返回（保持 fail-closed 401）。当 `r.Method == http.MethodDelete` 且无 `Authorization`/`X-API-Key` 但携带 `Mcp-Session-Id` 时（如云端 MCP 客户端发送的未鉴权拆除探测），仍拒绝返回 401，仅将 `"mcphub auth rejected"` 日志级别从 `Warn` 降至 `Debug`（[`internal/mcphub/server.go:421-552`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L421-L552)）。
2. **主机隔离与会话归属校验**：`fixedHostID != ""` 且 `!id.AllowsHost(fixedHostID)` 返回 `403`。有状态模式下先调用 `pruneExpiredLocked`；携带已知 `Mcp-Session-Id` 时核对 `existing.owner == owner`（不匹配返回 `403 "forbidden session"`）并刷新 `lastActive`；新建 `POST` 若 `len(streamSessions)+activeSSECount >= MaxSessions` 返回 `503` 与 `Retry-After: 5`。
3. **中间件与会话生命周期**：注入 `WithAuthIdentity` 与 `requestTarget`；若配置了 `EventsMiddleware` 则仅包裹 `s.streamable`。无状态模式直接转发；有状态且带 `reqSessionID` 的 `DELETE` 在委托 SDK 后从 `streamSessions` 与 `liveServers` 中移除。其余有状态请求经 `headerCaptureWriter` 包装（状态码 `>= 400` 记 `Warn`），响应首次分配 `Mcp-Session-Id` 时写入 `sess_` 指纹并登记到 `streamSessions` 与 `liveServers`（[`internal/mcphub/server.go:421-552`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L421-L552)）。

### Legacy SSE（`handleSSE`）

- 鉴权失败一律记录 `Warn`（`has_session_id` 取查询参数 `sessionid`），不应用 `DELETE` 降级逻辑；同样校验 `id.AllowsHost(fixedHostID)`（[`internal/mcphub/server.go:554-664`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L554-L664)）。
- `POST` 若携带的 `sessionid` 已登记在 `sseSessionOwners` 且与当前 `owner` 不符，返回 `403 "forbidden session"`，否则转发至 `s.sse`。
- `GET` 在 `pruneExpiredLocked` 后检查 `len(streamSessions)+activeSSECount >= MaxSessions`（满载返回 `503` + `Retry-After: 5`），递增 `activeSSECount` 并通过 `defer` 保证连接结束时回收计数、`sseSessionOwners` 与 `liveServers`。请求经 `sseEndpointCaptureWriter` 捕获 `sessionid=` 后写入指纹和归属表。
- 其他 HTTP 方法返回 `405` 与 `Allow: GET, POST`。

### 过期清理、目录同步与 `serverForRequest`

- `EvictOAuthClient(clientID string) int` 与 `EvictToken(tokenID string) int` 会在加锁状态下立即从 `streamSessions`、`statelessServers` 与 `liveServers` 中删除匹配会话：前者匹配 `Kind == "oauth"` 且 `ClientID` 相等的条目，后者匹配 `Kind == "bearer"` 且 `TokenID` 相等的条目，均返回驱逐计数（[`internal/mcphub/server.go:666-735`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L666-L735)）。
- `isRevokedOAuthSession` 仅在配置了 `EmbeddedAS`、会话类型为 `oauth` 且 `clientID` 非空时调用 `EmbeddedAS.IsClientActive(clientID)` 并将结果取反；`pruneExpiredLocked` 除按 `now.Add(-SessionTimeout)` 清理 `streamSessions` 与 `statelessServers`/`liveServers` 外，还会清理已撤销的 OAuth 会话及对应的 `liveServers` 条目；`notifyCatalogChanged` 快照 `liveServers`，调用 `invalidateToolSync` 后以 5 秒超时异步执行 `syncTools`（[`internal/mcphub/server.go:737-793`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L737-L793)）。
- `serverForRequest` 分支逻辑（[`internal/mcphub/server.go:795-906`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L795-L906)）：
  - **无状态 `streamable_http`**：按 `statelessClientKey`（含 `AccountID`、`ScopeChannel`、`FixedHostID`、`AuthKind`、`TokenID`、`OAuthClientID`、`Subject` 与经 `sanitizeUserAgentName` 清洗的 `UserAgent`）复用或创建 `sessionMCPServer`（首次同步 10 秒超时）。若 `len(statelessServers) >= MaxSessions`，按最旧 `lastActive` 驱逐一条缓存条目，再二次检查并发重复创建。
  - **有状态 `streamable_http` 且带 `SessionID`**：命中 `streamSessions` 则返回对应 `srv.server`；若未知或已过期，直接返回轻量 `s.protoServer`，使 SDK 返回 `404` 而无需触发一次无意义的 `syncTools`。
  - **新有状态会话 / SSE `GET`**：构造新 `sessionMCPServer`，执行 10 秒超时初始 `syncTools` 并经 `Slot`/`CaptureSrv` 回填。

`newSessionMCPServer` 声明 `Tools.ListChanged: true` 与 `compat.UniversalInstructions`，并挂载接收中间件：每次调用更新 `recordActivity`，在 `tools/list` 且 `needsToolSync(5 * time.Second)` 时重同步工具（失败返回 JSON-RPC `CodeInternalError`）（[`internal/mcphub/server.go:931-978`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L931-L978)）。`syncTools` 基于 `toolDigest`（工具 JSON 的 SHA-256 前 8 字节十六进制）增量调用 `AddTool` 与 `RemoveTools`（[`internal/mcphub/server.go:1169-1221`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L1169-L1221)）。`makeToolHandler` 与 `decodeToolArgs` 要求参数为 JSON 对象（空或 `null` 视为空 map），向 `Provider.CallTool` 传入 `WithCallerClientName`，结果经 `compat.SanitizeResult` 净化，错误转为 `CallToolResult.SetError`，且审计日志仅记录元数据（工具名、调用方、鉴权类型、耗时等），不记录参数或凭据（[`internal/mcphub/server.go:1223-1287`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L1223-L1287)）。

## ConnectedClients 聚合与客户端标识解析

`ConnectedClients` 先执行 `pruneExpiredLocked`，再将 `liveServers` 快照按 `appKey{clientName(小写去空白), transport, authKind, tokenID, oauthClientID, subject, scopeChannel, fixedHostID}` 合并为 `[]ConnectedClientInfo`：累加 `SessionCount`（单条 `<=0` 视为 `1`）和 `RequestCount`，保留最早 `ConnectedAt`，以最新 `LastActiveAt` 的条目更新 `SessionID` 与非空 `ClientVersion`（缺失时补齐 `ClientVersion`/`TokenLabel`），最后按 `LastActiveAt` 降序、`ConnectedAt` 降序、`SessionID` 升序排列（[`internal/mcphub/server.go:210-283`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L210-L283)）。

- **指纹脱敏与 UA 规范化**：`sessionFingerprint` 计算 `SHA-256` 前 6 字节十六进制并加 `"sess_"` 前缀，避免泄露真实 `Mcp-Session-Id`；`sanitizeUserAgentName` 仅取首个空白分隔的产品 token 且截断至 64 字节（[`internal/mcphub/server.go:285-303`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L285-L303)）。
- **活动记录**：`recordActivity` 对非 `notifications/` 方法累加 `requestCount`，截取 `ClientInfo.Name`（最多 128 字节）与 `Version`（最多 64 字节），在 `initialize` 时记录初始化日志（[`internal/mcphub/server.go:989-1044`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L989-L1044)）。
- **标识解析优先级**：配合 `isGenericMCPClientName`、`isGenericTokenLabel`、`isGenericUserAgent` 过滤通用 SDK/占位名与通用浏览器/HTTP 库 UA（[`internal/mcphub/server.go:1046-1085`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L1046-L1085)），`resolvedClientIdentityLocked` 按序选取：
  1. 非通用的实时 OAuth 客户端名（`auth.ClientDisplayName` 优先于 `id.ClientName`）；若 `mcpName` 也非通用且互不包含，则拼为 `oauthName (mcpName)`。
  2. 非通用 `mcpName`。
  3. 非通用 `tokenLabel`。
  4. 非通用 `userAgent`。
  5. 兜底依次为 `tokenLabel`、`mcpName`、`userAgent`、`"MCP Client"`。

  `resolvedAuditClientName` 在名称非 `"MCP Client"` 且尚未包含版本号时追加版本号供下游审计使用（[`internal/mcphub/server.go:1087-1144`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L1087-L1144)）。

## 响应写入包装器与 gzipMiddleware

`server.go` 定义两类轻量 `ResponseWriter` 包装器（[`internal/mcphub/server.go:1289-1364`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L1289-L1364)）：

- `headerCaptureWriter`：记录首次 `statusCode`（直接 `Write` 时默认为 `200`），实现 `Flush()` 与 `Unwrap()`。
- `sseEndpointCaptureWriter`：在每次 `Write` 时即时透传字节不阻塞流式帧，同时在内部缓冲（上限 4096 字节）中扫描 `sessionid=`（至 `\r`/`\n`/`&`/空格截止），捕获一次后重置缓冲并回调 `onSessionID`，实现 `Flush()`、`Hijack()` 与 `Unwrap()`。

`gzipMiddleware` 面向 JSON/文本响应提供按需压缩（[`internal/mcphub/gzip.go:13-50`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/gzip.go#L13-L50)）：

- **直接透传条件**：`HEAD` 请求、`Upgrade` 请求（`isUpgradeRequest`）、路径等于或结尾为 `/sse`（`isSSEEndpointPath`），以及 `Accept-Encoding` 不允许 gzip。
- **RFC 9110 `Accept-Encoding` 解析与 MIME 白名单**：`acceptsGzip` 支持多头与逗号分隔列表、`q` 权重（默认 `1.0`）、`gzip`/`x-gzip` 与 `*`，显式 `gzip`/`x-gzip` 优先于 `*`（例如 `gzip;q=0, *;q=1` 返回 `false`）。`isCompressibleContentType` 剥离 `;` 参数并转小写，仅压缩 `application/json`、`application/problem+json`、`text/plain`、`text/html` 与 `*+json`，因此 `POST /mcp` 等非 `/sse` 路径返回 `text/event-stream` 时同样跳过压缩；`appendVaryHeader` 大小写无关地去重追加 `Vary: Accept-Encoding`（[`internal/mcphub/gzip.go:53-119`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/gzip.go#L53-L119)）。
- **阈值缓冲与池化写入**：`gzipResponseWriter` 仅在响应体预计或累积达到 `minGzipResponseBytes`（512 字节）时才调用 `startGzip` 删除 `Content-Length`、设置 `Content-Encoding: gzip` 并从 `gzipWriterPool`（`sync.Pool`，`gzip.DefaultCompression`）借出 `*gzip.Writer`；`<200`、`204`、`304`、已有 `Content-Encoding`、非可压缩 MIME 或已知 `Content-Length < 512` 的响应直接透传（[`internal/mcphub/gzip.go:121-203`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/gzip.go#L121-L203)）。未达阈值即 `Flush()` 或 `Close()` 时通过 `flushRawBypass` 原始输出，压缩结束后重置为 `io.Discard` 归还对象池（[`internal/mcphub/gzip.go:205-259`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/gzip.go#L205-L259)）。

## 边界条件、测试覆盖与变更注意点

### 关键测试覆盖

- `TestServerStreamableHTTPSSEHostScopedAndSecurity`（[`internal/mcphub/server_test.go:144-416`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server_test.go#L144-L416)）：覆盖 `/healthz`、未鉴权 `401` + RFC 9728 `WWW-Authenticate`、DNS Rebinding `Host` 返回 `403`、有状态 `/mcp`、跨账号复用 `Mcp-Session-Id` 拦截、`compat` 净化与 `Meta` 剥离、Legacy SSE、脱敏 `ConnectedClients`、`MaxSessions=2` 限流以及 OAuth JWT 访问 `/hosts/mac-1/mcp`。
- `TestServerRootPathMCPCompatibilityAndUnknownPath404`（[`internal/mcphub/server_test.go:418-579`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server_test.go#L418-L579)）：验证 `/` 的 RFC 9728 401、未知路径 `404`、不可信 `Host` `403`，以及根 audience JWT、`/mcp` audience JWT 与静态 Bearer token 在 `/` 上的兼容性。
- `TestServerConnectedClientsDeduplicatesRepeatedSessionsAndPropagatesCallerName`（[`internal/mcphub/server_test.go:581-713`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server_test.go#L581-L713)）与 `TestResolvedClientIdentityFallbacksAndGenericSDKNames`（[`internal/mcphub/server_test.go:715-766`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server_test.go#L715-L766)）：验证多会话聚合去重、`RequestCount` 汇总、调用方名称透传及通用名回退规则。
- `TestServerStatelessModeCachesClientAndTracksConnectedClients`（[`internal/mcphub/server_test.go:768-846`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server_test.go#L768-L846)）：验证无状态缓存与 `ConnectedClients` 统计。
- `TestAcceptsGzipParsing` 与 `TestGzipMiddlewareNeverCompressesSSEOrSmallPayloads`（[`internal/mcphub/gzip_test.go:20-97`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/gzip_test.go#L20-L97)）：覆盖 RFC 9110 `q` 权重规则及 `/sse`、`text/event-stream`、小响应透传。
- `TestServerStreamableJSONResponseGzipAndSyncCache`（[`internal/mcphub/gzip_test.go:109-275`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/gzip_test.go#L109-L275)）：在禁用客户端自动解压下验证 `tools/list` gzip 压缩率（>=3x）、复用 `initialize` 同步缓存（`ListTools` 仅调用 1 次）及 `OnCatalogChanged` 触发动态刷新。

### 变更注意点

- `gzipResponseWriter` 未实现 `http.Hijacker` 与 `Unwrap()`（[`internal/mcphub/gzip.go:121-259`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/gzip.go#L121-L259)）；任何依赖连接劫持的扩展路由（如 WebSocket）必须携带 `Upgrade` 头或位于 `isSSEEndpointPath` 旁路范围内，否则升级会失败。
- `ExtraRoutes` 挂载在 `guard` 之外但处于 `gzipMiddleware` 之内（[`internal/mcphub/server.go:305-379`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L305-L379)）；新增自定义路由须自行承担 Host/Origin 与鉴权校验。
- `EventsMiddleware` 仅包裹 `handleStreamable` 的 `s.streamable`，不作用于 `handleSSE`。
- 无状态 `statelessServers` 的 `MaxSessions` LRU 驱逐计数独立于有状态 `streamSessions + activeSSECount`（[`internal/mcphub/server.go:795-906`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L795-L906)），无状态模式下 `sessionFP` 也保持为初始化时的 `AccountID|Subject|RFC3339Nano` 哈希。
- 修改 `handleStreamable` 日志噪声控制时不得放宽未鉴权 `DELETE /mcp` 探测的 fail-closed 401 响应（[`internal/mcphub/server.go:421-552`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L421-L552)）。
