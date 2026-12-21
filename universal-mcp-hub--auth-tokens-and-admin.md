# Fail-Closed 鉴权、安全防护与回环管理面

> 定义 internal/mcphub 的 fail-closed 鉴权管线（Bearer/OAuth/Both 与 AccountResolver 租户隔离）、SHA-256 哈希落盘的 cbk_ 令牌库与权限边界、非回环监听策略及动态 Host/Origin 守卫，以及仅限回环的 cba_ 管理 API。修改 Hub 登录鉴权、令牌字段、公网隧道域名校验或管理面接口前应先阅读本文。

## 职责与安全边界

本模块覆盖 `internal/mcphub` 中所有入站信任校验与本地运维控制面，包含四个核心文件：`auth.go`（`Authenticator`、`AccountResolver` 与 RFC 9728 元数据）、`tokens.go`（`TokenStore`）、`security.go`（监听策略与 Host/Origin 守卫）以及 `admin.go`（回环 Admin API）。Hub 装配、HTTP 路由与多机转发边界见 `universal-mcp-hub`。

```mermaid
flowchart LR
    Req["MCP HTTP 请求"] --> Guard["HostAndOriginGuardWithDynamic"]
    Guard -->|"403 非法 Host / Origin"| Deny403["拒绝 (DNS Rebinding / CSRF)"]
    Guard --> Auth["Authenticator.AuthenticateRequest"]
    Auth -->|"cbk_ (Bearer / X-API-Key)"| Store["TokenStore (SHA-256 0600 JSON)"]
    Auth -->|"JWT (仅 Bearer)"| OAuth["EmbeddedAS / ExternalVerifier"]
    OAuth --> Resolver["AccountResolver"]
    Store -->|"校验 ScopeChannel / 过期 / 吊销"| Identity["AuthIdentity"]
    Resolver -->|"single_user / multi_account"| Identity
    AdminReq["Admin 请求 (回环监听)"] --> AdminAuth["cba_ 常量时间比对"]
    AdminAuth --> AdminMux["AdminHandler (/admin/v1/*)"]
    AdminMux --> Store
    AdminMux --> Reg["HostRegistry / AuthStore"]
```

## Fail-Closed 鉴权与租户映射

- **认证模式与装配校验**：`AuthMode` 仅支持 `bearer`、`oauth`、`both`，不支持无鉴权 HTTP 监听；`ParseAuthMode` 将空串映射为 `AuthModeBearer`，拒绝其余取值（[`internal/mcphub/auth.go:18-67`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L18-L67)）。`NewAuthenticator` 按 fail-closed 原则校验：`bearer`/`both` 必须提供 `TokenStore`；`oauth`/`both` 必须提供 `EmbeddedAS` 或 `ExternalVerifier`（缺省 `PublicURL` 时回退至 `EmbeddedAS.Issuer()`）；`ScopesSupported` 未指定时取 `EmbeddedAS.ScopesSupported()` 或 `["codebridge.mcp", "codebridge.read"]`（[`internal/mcphub/auth.go:234-297`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L234-L297)）。
- **AccountMode 与 AccountResolver**：`ParseAccountMode` 仅允许空串、`single_user`、`multi_account`（[`internal/mcphub/auth.go:18-67`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L18-L67)）。`AccountResolver.Resolve` 拒绝空 `subject` 与空接收者（[`internal/mcphub/auth.go:69-102`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L69-L102)）：
  - `single_user`：仅当 `AllowedSubjects` 非空且显式包含该 `subject` 时映射为 `authstore.DefaultAccount`（`"default"`），否则拒绝（空白名单同样 fail-closed）。
  - `multi_account`：若配置了非空 `AllowedSubjects` 则先做白名单过滤；再优先采用 `SubjectMap[subject]` 显式覆盖，未映射主体回落为 `subject` 本身，避免静默塌缩至 `"default"`。
  - 若 `AuthConfig.AccountMode` 留空，代码按架构注释所述仅在无 `ExternalVerifier`、无 `SubjectAccountMap` 且 `EmbeddedAS.Usernames()` 长度为 1 时默认选 `single_user`（并自动填入该唯一用户名），其余场景默认 `multi_account`（[`internal/mcphub/auth.go:234-297`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L234-L297)）。
- **请求鉴权分发与 401 响应**：`AuthenticateRequest` 先由 `extractRequestToken` 解析 `Authorization: Bearer`（优先）或 `X-API-Key`（标记 `fromAPIKey=true`）；接收者为空或无凭据均返回 401（[`internal/mcphub/auth.go:299-378`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L299-L378)、[`internal/mcphub/auth.go:587-641`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L587-L641)）。
  - `cbk_` 前缀凭据走 `TokenStore.VerifyToken`（要求 `BearerEnabled()`），命中的 `local_mcp` 令牌还会再次校验 `cfg.EmbeddedMode && isDirectLoopbackRequest(r)`（拒绝携带 `X-Forwarded-For`、`Forwarded`、`X-Real-IP`、`CF-Connecting-IP` 或非回环 `RemoteAddr` 的请求）。
  - `X-API-Key` 仅接受 `cbk_` 令牌，OAuth JWT 必须经 `Authorization: Bearer` 传入且要求 `OAuthEnabled()`。
  - `writeUnauthorized` 忽略内部错误原因文本，统一返回 `401`、`Cache-Control: no-store` 与响应体 `unauthorized`；启用 OAuth 时附带 `WWW-Authenticate: Bearer resource_metadata="<base>/.well-known/oauth-protected-resource<path>", scope="<scope>"`（[`internal/mcphub/auth.go:504-585`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L504-L585)）。
- **OAuth 2.1 JWT 校验与 RFC 9728 元数据**：`verifyOAuthToken` 先尝试 `EmbeddedAS.VerifyAccessToken`，候选 `aud` 由 `acceptedAudiences` 汇总 `OAuthResource`、`PublicURL`、`DynamicPublicURL()`、`EmbeddedAS.Issuer()` 及其拼装的 `base+resourcePath`（根路径 `""`/`"/"` 同步兼容 `base+"/mcp"`）；若内置 AS 未命中且配置了 `ExternalVerifier`，则回退至 `ExternalVerifier.Verify`（[`internal/mcphub/auth.go:380-502`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L380-L502)）。`scopeSatisfied` 在 `RequiredScope` 为空时放行，非空时校验精确包含，并在 `RequiredScope == "codebridge.mcp"` 时额外兼容 `"codebridge.read"`。校验通过后经 `AccountResolver.Resolve` 生成 `AuthIdentity`（`Kind: "oauth"`、`ScopeChannel: ScopeChannelRemoteAI`、`AllowComputer: cfg.OAuthAllowComputer`）。`ProtectedResourceMetadataHandler` 服务 `/.well-known/oauth-protected-resource` 及任意子路径，开启宽松 CORS、`GET/HEAD/OPTIONS`（其余 405），未启用 OAuth 返回 404，尚未就绪 `authorization_servers` 时返回 503 `temporarily_unavailable`（[`internal/mcphub/auth.go:504-585`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L504-L585)）。`effectivePublicURL` 按 `PublicURL`、`DynamicPublicURL()`、请求 `scheme://Host`（缺省 `127.0.0.1`）顺序解析（[`internal/mcphub/auth.go:587-641`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L587-L641)）。
- **身份上下文与客户端审计名称**：`AuthIdentity` 及 `AllowsHost` 承载鉴权结果，经 `WithAuthIdentity`/`AuthIdentityFromContext` 传递（[`internal/mcphub/auth.go:104-147`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L104-L147)）。`HeaderClientName`（`X-CodeBridge-Client-Name`）用于向 `codebridged` 透传下游客户端显示名；`SanitizeClientName` 将控制字符（`< 0x20`、`0x7f`）、空格与制表符折叠为单空格，并在 `b.Len()+4 > 128` 时截断以限制为不超过 128 UTF-8 字节，配套 `WithCallerClientName`/`CallerClientNameFromContext` 读写上下文（[`internal/mcphub/auth.go:149-206`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L149-L206)）。`ClientDisplayName` 从 `EmbeddedAS` 读取操作员配置的最新客户端名称（[`internal/mcphub/auth.go:299-378`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L299-L378)）。

## TokenStore 与权限边界

`TokenStore` 以 `tokenStoreVersion = 1` 管理可撤销 `cbk_` Bearer 令牌（[`internal/mcphub/tokens.go:24-78`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L24-L78)、[`internal/mcphub/tokens.go:98-154`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L98-L154)）：

- **只存哈希与原子写入**：`CreateToken` 使用 `randomPrefixedSecret` 生成 `cbk_` + 32 随机字节（base64url）明文与 `tok_` + 9 随机字节 ID，仅将 `sha256Hex` 摘要写入 `TokenRecord.TokenHash`，明文仅返回一次且从不落盘（[`internal/mcphub/tokens.go:156-221`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L156-L221)、[`internal/mcphub/tokens.go:415-449`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L415-L449)）。`persistLocked` 先创建 `0o700` 父目录，再写入 `<path>.tmp`、`Chmod(0o600)` 并 `os.Rename` 替换；写盘失败时回滚内存映射。`PublicTokenRecord` 在列表和 Admin 响应中剥离 `TokenHash`。
- **生命周期与轮换**：`OpenTokenStore(path, allowLocalMCP)` 支持空路径内存模式，文件不存在时不报错；Split 模式须传 `allowLocalMCP = false`。`RotateLocalToken` 在加锁快照后吊销所有活跃 `local_mcp` 令牌并签发新令牌（默认标签 `"embedded-local"`），失败可回滚（[`internal/mcphub/tokens.go:223-300`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L223-L300)）。`VerifyToken` 要求 `cbk_` 前缀且长度 `>= 16`，通过 `subtle.ConstantTimeCompare` 全量扫描哈希表后拒绝已吊销、已过期或 `!allowLocalMCP` 下的 `local_mcp` 令牌（[`internal/mcphub/tokens.go:302-356`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L302-L356)）。`RevokeToken` 对已吊销令牌幂等；`ListTokens` 按 `CreatedAt` 与 `TokenID` 排序，另有 `ActiveRemoteTokenCount`、`ActiveCount` 与 `ActiveLocalToken`（[`internal/mcphub/tokens.go:223-300`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L223-L300)、[`internal/mcphub/tokens.go:358-413`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L358-L413)）。
- **三重权限边界**：
  - `ScopeChannel`：`local_mcp` 同时受限于创建（`CreateToken`/`RotateLocalToken`）、校验（`VerifyToken`）和请求层（`Authenticator.AuthenticateRequest` 强制 `EmbeddedMode` 且无代理头的直连回环）。
  - `AllowComputer`：随 `TokenRecord` 持久化并写入 `AuthIdentity.AllowComputer`；OAuth 身份取 `AuthConfig.OAuthAllowComputer`。
  - `AllowedHosts`：为空表示不限主机，非空时经 `TokenRecord.AllowsHost` 与 `AuthIdentity.AllowsHost` 实施去空白精确匹配（[`internal/mcphub/tokens.go:24-78`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L24-L78)、[`internal/mcphub/auth.go:104-147`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L104-L147)）。

## 监听策略与动态 Host/Origin 防护

- **非回环 HTTP 拒绝策略**：`IsLoopbackHost` 接受 `localhost` 或 `ip.IsLoopback()`；`IsLoopbackListenAddr` 对空 host（如 `:8090`，绑定所有网卡）返回 `false`。`ValidateListenPolicy(listenAddr, publicURL, behindReverseProxy, insecureLAN, tlsConfigured)` 放行回环监听；非回环监听除非满足 `tlsConfigured`、`insecureLAN`，或同时满足 `behindReverseProxy` 且 `publicURL` 以 `https://`（大小写不敏感）开头，否则直接报错拒绝启动（[`internal/mcphub/security.go:12-67`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/security.go#L12-L67)）。
- **DNS Rebinding 与 CSRF 守卫**：`HostAndOriginGuard` 是 `HostAndOriginGuardWithDynamic(..., nil)` 的薄封装，默认放行 `localhost`、`127.0.0.1`、`::1` 并合并归一化后的 `allowedHosts`；每次请求都会实时调用 `dynamicHosts()`（例如 Cloudflare Tunnel 动态 URL），使域名上线即生效、停止即失效而无需重启（[`internal/mcphub/security.go:69-130`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/security.go#L69-L130)）。
  - `r.Host` 经 `normalizeHostname` 去协议/端口/方括号并小写后若不在白名单内，返回 `403 forbidden host`。
  - 省略 `Origin` 的非浏览器客户端直接放行；携带 `Origin` 时，`originAllowed` 要求 `http`/`https` 协议且 host 非空，仅放行命中 `allowedOrigins`（含端口精确匹配）、回环到回环互访，或与当前合法 `reqHost` 同域的 `https` `Origin`，否则返回 `403 forbidden origin`（[`internal/mcphub/security.go:132-176`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/security.go#L132-L176)）。

## 回环 Admin API

- **回环约束与 `cba_` 令牌**：`ValidateAdminListenAddr` 委托 `IsLoopbackListenAddr` 强制 Admin 监听仅绑定 `127.0.0.1`、`::1` 或 `localhost`。`LoadOrCreateAdminToken` 读取非空令牌（空文件报错）；不存在时生成 `cba_` + 32 随机字节，以目录 `0o700`、临时文件 `0o600` + `Chmod` + `Rename` 原子落盘（[`internal/mcphub/admin.go:22-68`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L22-L68)）。
- **常量时间鉴权与统一编解码**：`NewAdminHandler` 拒绝空 `AdminToken`，缺省时从 `Registry` 补齐 `AuthStore`/`HubID`/`HubName`。外层中间件经 `extractAdminToken` 按 `X-Admin-Token`、`Authorization: Bearer` 顺序提取凭据，使用 `subtle.ConstantTimeCompare` 校验，失败返回 `401` 与 `WWW-Authenticate: Bearer realm="codebridge-hub-admin"`；`decodeAdminJSON` 限制请求体 1 MiB 且允许空体，`writeAdminJSON`/`writeAdminError` 统一输出 `Cache-Control: no-store`（[`internal/mcphub/admin.go:321-382`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L321-L382)、[`internal/mcphub/admin.go:384-422`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L384-L422)）。

| 方法与路径 | 关键行为与约束 |
| --- | --- |
| `POST /admin/v1/enrollments` | 依赖 `AuthStore`（否则 503）；默认 `account_id` 为 `authstore.DefaultAccount`，默认 TTL `10m`，返回 `enrollment_code`、`account_id`、`expires_at`、`hub_id`、`hub_name`（[`internal/mcphub/admin.go:126-195`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L126-L195)） |
| `GET /admin/v1/hosts` | 支持 `?account_id=` 过滤；优先读 `Registry.ListHosts`，否则回退 `AuthStore.ListDevices` 并标 `Online: false`（[`internal/mcphub/admin.go:126-195`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L126-L195)） |
| `POST /admin/v1/hosts/{host_id}/revoke` | 优先调 `Registry.RevokeHost`（或 `AuthStore.RevokeDevice`），返回 `{revoked: true, host_id}`（[`internal/mcphub/admin.go:197-246`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L197-L246)） |
| `POST /admin/v1/hosts/{host_id}/rotate` | 优先调 `Registry.RotateHost`（或 `AuthStore.RotateDevice`），返回 `{host_id, device_credential}`（[`internal/mcphub/admin.go:197-246`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L197-L246)） |
| `GET /admin/v1/tokens` | 依赖 `Tokens`（否则 503）；返回 `PublicTokenRecord` 列表（无哈希）（[`internal/mcphub/admin.go:248-319`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L248-L319)） |
| `POST /admin/v1/tokens` | 创建 `cbk_` 令牌（`ttl_seconds > 0` 时设置 `expiresAt`），仅此一次返回 `{token, record}`（[`internal/mcphub/admin.go:248-319`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L248-L319)） |
| `POST /admin/v1/tokens/{token_id}/revoke` | 调用 `Tokens.RevokeToken`，返回 `{revoked: true, token_id}`（[`internal/mcphub/admin.go:248-319`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L248-L319)） |
| `GET /admin/v1/doctor` | 返回 `DoctorReport`，含 `status`（`"ok"`）、`hub_id`、`hub_name`、`version`、`auth_mode`、`public_url`、`stateless`、`schema_profile`、`oauth_configured`、`online_hosts`、`total_hosts`、`active_tokens`、`active_sessions` 与 `connected_clients`（按 `TokenID` 从 `Tokens.ListTokens()` 回填缺失 `TokenLabel`）（[`internal/mcphub/admin.go:71-104`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L71-L104)、[`internal/mcphub/admin.go:321-382`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L321-L382)） |

## 常见陷阱与测试覆盖

- **显式 `single_user` 空白名单**：通过 Go 结构体显式传入 `AccountMode: AccountModeSingleUser` 且同时使用外部验证器（或多用户内置 AS）但未填 `AllowedSubjects` 时，`NewAuthenticator` 不会在构造期报错，而是在请求期由 `AccountResolver.Resolve` 拒绝所有用户；若传入非法非空 `AccountMode` 且未先调用 `ParseAccountMode`，同样延后到请求期报错（[`internal/mcphub/auth.go:69-102`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L69-L102)、[`internal/mcphub/auth.go:234-297`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L234-L297)）。
- **注释与实现差异**：`AuthConfig.RequiredScope` 注释称默认接受 `codebridge.mcp` / `codebridge.read`，实际 `scopeSatisfied` 在 `RequiredScope` 为空时接受任意已授 scope，仅在 `RequiredScope == "codebridge.mcp"` 时向后兼容 `"codebridge.read"`（[`internal/mcphub/auth.go:380-502`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L380-L502)）。
- **落盘权限与 `fsync`**：`OpenTokenStore` 加载时不校验既有文件权限，仅在 `persistLocked` 写入时通过临时文件与 `Chmod(0o600)` 强制权限，且 `Rename` 前未显式 `fsync`（[`internal/mcphub/tokens.go:98-154`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L98-L154)、[`internal/mcphub/tokens.go:415-449`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L415-L449)）。
- **非回环 HTTP `Origin`**：对非回环主机，`originAllowed` 仅自动放行同域 `https` `Origin`；纯 `http` `Origin` 必须显式加入带端口的 `allowedOrigins`（[`internal/mcphub/security.go:132-176`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/security.go#L132-L176)）。
- **现有单测**：[`internal/mcphub/auth_test.go:17-47`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth_test.go#L17-L47) 覆盖 `AccountResolver` fail-closed 行为（同文件还包含 `Bearer`/`OAuth`/RFC 9728 与动态隧道 URL 发现测试）；[`internal/mcphub/tokens_test.go:91-128`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens_test.go#L91-L128) 覆盖 Split 模式禁用 `local_mcp`（同文件前半部验证无明文落盘、吊销与过期）；[`internal/mcphub/security_test.go:16-78`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/security_test.go#L16-L78) 验证 `ValidateListenPolicy` 与 DNS Rebinding/CSRF 拦截（同文件后半部覆盖动态 Cloudflare 域名热生效与撤销）；[`internal/mcphub/admin_test.go:16-31`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin_test.go#L16-L31) 验证仅限回环绑定（同文件其余部分覆盖 `cba_` 鉴权、注册、主机轮换/吊销、令牌生命周期与 `DoctorReport`）。
