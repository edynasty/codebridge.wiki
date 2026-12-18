# 内置 OAuth2 授权与设备凭据认证

> 深入说明 V1 Manager 的三套认证组件：内置 OAuth 2.1/PKCE 授权服务（authserver）、保护 /mcp 入口的 JWT/JWKS 资源校验器（oauthresource），以及面向远端 Client 入网与凭据生命周期的设备认证存储（authstore）。修改 OAuth 授权流程、CIMD/DCR 客户端校验、JWKS 缓存策略或设备注册凭据落盘逻辑前阅读。

## 职责与模块边界

V1 自托管栈（见 `legacy-v1-stack`）将“面向 AI 客户端的 OAuth 访问控制”与“面向远端执行节点的设备凭据认证”拆分为三个独立 Go 包：

- **`internal/authserver`**：内置 OAuth 2.1 授权服务（Authorization Code + PKCE S256 与机密客户端 `client_secret` 认证、Refresh Token 轮换、RS256 JWT 签发、JWKS 公钥发布、静态机密客户端管理、RFC 7591 动态客户端注册 DCR、CIMD 客户端元数据解析，以及静态/动态 HTTPS `IssuerFunc` 签发者解析），使个人部署无需外部 IdP 即可承接 ChatGPT/Gemini/Codex 等 MCP 客户端授权（[`internal/authserver/server.go:28-89`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L28-L89)）。
- **`internal/oauthresource`**：资源服务 JWT 校验器，兼容内置 AS 与外部 OIDC/OAuth2 IdP，按 JWKS 缓存校验 JWT 签名、签发者、受众与主体白名单，并产出 MCP SDK 所需的 `auth.TokenInfo`（[`internal/oauthresource/verifier.go:26-97`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L26-L97)）。
- **`internal/authstore`**：多账号设备凭据存储，管理一次性注册码（`enr_`）、设备入网签发凭据（`dev_`）、常时间比对校验、凭据轮换/吊销、账号归属查询与原子持久化（[`internal/authstore/store.go:20-63`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L20-L63)）。

```mermaid
flowchart LR
  Client["OAuth Client (ChatGPT / Gemini / Codex)"] -->|"GET /.well-known/oauth-authorization-server"| ASMeta["authserver.Server.Metadata"]
  Client -->|"POST /register (DCR)"| ASReg["authserver.Server.Register"]
  Client -->|"GET/POST /authorize (PKCE S256 / confidential)"| ASAuth["authserver.Server.Authorize"]
  ASAuth -->|"lookupClientRedirectURIs"| CIMD["fetchCIMD / staticClients / dcrClients"]
  Client -->|"POST /token (code / refresh_token)"| ASTok["authserver.Server.Token"]
  ASTok -->|"persist"| ASFiles["as-key.pem & as-store.json"]

  Client -->|"Bearer RS256 JWT -> /mcp"| Guard["mcpauth.RequireBearerToken"]
  Guard -->|"Verify()"| Ver["oauthresource.Verifier"]
  Ver -->|"GET /jwks.json (15m TTL)"| ASJWKS["authserver.Server.JWKS / External JWKS"]

  Admin["Manager Admin API"] -->|"CreateEnrollment / Rotate / Revoke"| AStore["authstore.Store"]
  Agent["Remote Client (gRPC)"] -->|"EnrollDevice / VerifyDevice / DeviceAccount"| AStore
  AStore -->|"atomic write (0600)"| AuthJSON["auth.json (v2)"]
```

## 内置 OAuth2/PKCE 授权服务（authserver）

### 初始化、配置与关键生命周期常量

`authserver.New(cfg Config)` 会先对 `Issuer` 与 `Resource` 执行 `TrimSpace` 并去除尾部 `/`，当 `Issuer` 非空时强制要求其以 `https://` 开头，否则要求提供 `IssuerFunc` 以支持动态 HTTPS 入口（如 Cloudflare Quick Tunnel）；同时校验 `Users` 非空且去除空白后至少保留一个有效用户名与哈希映射，调用 `normalizeScopes` 清洗 `ScopesSupported`（去空白、去重，结果为空时默认 `["codebridge.mcp", "codebridge.read"]`），`BrandName` 为空或仅含空白时默认 `"CodeBridge"`，随后初始化内存状态（含 `users` 与 `staticClients`）并依次加载签名私钥与持久化状态（[`internal/authserver/server.go:142-187`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L142-L187)、[`internal/authserver/server.go:520-534`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L520-L534)）。`Server` 另暴露 `Kid()`、`Issuer()`（通过 `currentIssuer()` 返回当前规范化的 `https://` 签发者，动态入口尚未就绪时返回空串，而 `currentResource()` 在 `Resource` 为空时回退到 `currentIssuer()`）、`ScopesSupported()`（返回切片副本）、`Usernames()`（返回排序后的登录用户名列表，不含哈希）以及运行时更新账号密码映射并立即清空现有登录会话的 `UpdateUsers()`（[`internal/authserver/server.go:190-253`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L190-L253)）。内置固定 TTL 常量为：`accessTokenTTL = 1h`、`refreshTokenTTL = 30d`、`authCodeTTL = 5m`、`sessionTTL = 24h`、`cimdFetchTimeout = 10s`（[`internal/authserver/server.go:28-89`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L28-L89)）。

在 Manager 进程中，只要配置了 `CODEBRIDGE_AS_ADMIN_PASSWORD`（启动时用 `bcrypt.DefaultCost` 哈希为 `admin` 用户）或 `CODEBRIDGE_AS_USERS`（`user:bcryptHash,...`），就会以 `CODEBRIDGE_PUBLIC_URL` 为 `Issuer`/`Resource`、状态目录下的 `as-key.pem` 和 `as-store.json` 构造 `authserver.Server`（[`cmd/manager/main.go:70-109`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L70-L109)），并自动作为 `/mcp` 默认的 `Issuer` 与 `JWKSURL`（[`cmd/manager/main.go:294-342`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L294-L342)）。

### 元数据发现、登录会话与授权码签发

- **元数据发现**：`Server.Metadata()` 通过 `setDiscoveryCORS` 附加通配 CORS 响应头（支持 `GET`、`HEAD`、`OPTIONS`）；若 `currentIssuer()` 为空则返回 `503 Service Unavailable`（`temporarily_unavailable`），否则在 `/.well-known/oauth-authorization-server` 基于当前动态 `issuer` 返回授权端点 `/authorize`、令牌端点 `/token`、注册端点 `/register`、公钥端点 `/jwks.json`，声明 `response_types_supported: ["code"]`、`grant_types_supported: ["authorization_code", "refresh_token"]`、`code_challenge_methods_supported: ["S256"]`、`token_endpoint_auth_methods_supported: ["none", "client_secret_basic", "client_secret_post"]`、`client_id_metadata_document_supported: true`、`authorization_response_iss_parameter_supported: true` 与 `scopes_supported`（取自 `s.ScopesSupported()`）（[`internal/authserver/server.go:540-584`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L540-L584)、[`internal/authserver/server.go:190-253`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L190-L253)）。
- **授权与登录表单**：`Server.Authorize()` 先检查 `currentIssuer()` 非空（否则返回 `503`），再分派 `GET` 与 `POST`（[`internal/authserver/server.go:590-615`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L590-L615)）。`GET` 先通过 `validateAuthorizeRequest` 校验 `response_type`（非空时仅允许 `"code"`）、`client_id`、`redirect_uri`、`resource`（缺省回退 `currentResource()`）与回调白名单，以及 PKCE：公开客户端（`!isConfidential`）必须提供 `S256` 及非空 `code_challenge`，已配置 `client_secret` 的机密客户端可在省略 PKCE 的情况下仅凭秘钥认证（但一旦携带 PKCE 参数仍须为 `S256`，且永不接受 `plain`）（[`internal/authserver/server.go:650-687`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L650-L687)）。若浏览器已携带有效 `codebridge_as_session` Cookie（由 `sessionSubject` 检查未过期），则直接签发授权码，否则通过 `renderLogin` 返回内嵌 HTML 登录页（标题与文案中的品牌名取 `htmlEscape(s.cfg.BrandName)`，默认 `CodeBridge`），并通过 `hiddenFields`（经 `htmlEscape` 转义）保留 `response_type` 及原始 OAuth 查询参数（[`internal/authserver/store.go:141-207`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L141-L207)）。
- **密码校验与会话 Cookie**：`authorizePost` 在互斥锁下从 `s.users` 读取用户哈希并使用 `bcryptCompare` 验证用户名和密码，失败时固定休眠 400ms 以缓解账号枚举并重新渲染错误页；成功后写入内存 `s.sessions` 并下发 `Secure`、`HttpOnly`、`SameSite=Lax`、有效期 24h 的 `codebridge_as_session` Cookie（[`internal/authserver/server.go:617-646`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L617-L646)）。
- **授权码签发**：`issueCode` 重新校验授权参数，将 `scope` 按空白拆分为列表（为空且 `cfg.ScopesSupported` 非空时默认取其首项），生成 32 字节 Base64URL 随机码存入 `s.codes`（5 分钟有效），顺带清理已过期授权码，最后 `302 Found` 跳转到 `redirect_uri` 并附带 `code`、可选 `state` 与取自 `s.currentIssuer()` 的 RFC 9207 `iss` 参数（[`internal/authserver/store.go:220-257`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L220-L257)）。

### 客户端校验：CIMD、静态/动态注册与 Loopback 回调

- **回调解析与 URI 合法性校验（`lookupClientRedirectURIs` / `validateRedirectURIs`）**：`lookupClientRedirectURIs` 返回允许的回调清单及是否为机密客户端（`SecretHash != ""`）——当 `client_id` 以 `https://` 开头时走 CIMD 流程调用 `fetchCIMD`（非机密客户端）；否则依次查询内存/持久化中的 `s.staticClients` 与 `s.dcrClients`，均找不到则返回 `unknown client_id`（[`internal/authserver/server.go:725-746`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L725-L746)）。静态与 DCR 客户端注册的回调列表均须通过 `validateRedirectURIs` 校验：去重后至少保留一项，且禁止携带 URL Fragment（`#`），仅允许 `https` 或环回主机（`localhost`、`127.0.0.1`、`::1` 或 `net.IP.IsLoopback()`）上的 `http` URL（[`internal/authserver/server.go:777-809`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L777-L809)）。
- **Loopback 端口通配（`redirectAllowed`）**：除完全相等匹配外，对 `127.0.0.1`、`localhost`、`::1` 按 RFC 8252 规则仅要求主机为环回地址且 `Path` 一致，忽略临时端口差异以适配 Codex 等本地原生客户端（[`internal/authserver/server.go:689-714`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L689-L714)）。
- **CIMD 拉取与内置兜底（`fetchCIMD`）**：要求 `client_id` 是带路径的 HTTPS URL，使用 10s 超时拉取并限制响应体不超过 64 KiB，校验返回 JSON 中的 `doc.ClientID == clientID`。当网络不可达或上游返回非 `200` 状态码时，若命中 `builtinCIMD`（内置了 `https://chatgpt.com/oauth/client.json` 与 `https://chatgpt.com/oauth/codex/client.json` 的回调清单）则回退到内置副本（[`internal/authserver/token.go:399-460`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L399-L460)）。
- **动态客户端注册（`Register`）**：仅接受 `POST` 且限制请求体 16 KiB，解析 `redirect_uris`、`client_name`（截断至 80 字节）与 `token_endpoint_auth_method`（支持 `"none"`、`"client_secret_basic"`、`"client_secret_post"`，空值默认 `"none"`），校验回调 URI 后生成 `cb-<12字节随机>` 作为 `client_id`；若为机密认证方式则同时生成 `cbs_<24字节随机>` 秘钥（仅保存 SHA-256 十六进制摘要），写入 `s.dcrClients` 并落盘，返回 `201 Created` 及注册元数据（机密客户端一次性返回 `client_secret` 与 `client_secret_expires_at: 0`）（[`internal/authserver/token.go:317-394`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L317-L394)）。
- **静态与 DCR 客户端管理（`CreateStaticClient` / `CreateStaticClientWithNote` / `UpdateClient` / `ListClients` / `ClientDisplayName` / `DeleteClient`）**：`CreateStaticClient` 以空备注委托给 `CreateStaticClientWithNote`，生成 `cb-client-<12字节随机>` 与一次性 `cbs_<24字节随机>` 秘钥（仅持久化 SHA-256 摘要，适配 Google Gemini Web 等手动配置连接器），默认名称 `"OAuth Client"`；`name` 与可选操作员账号备注 `note` 均经 `sanitizeClientLabel` 清洗（控制字符转空格、折叠空白并按 rune 截断至 80 字符）。`dcrClient` 与 `staticClient` 分别以 `Note,omitempty` 和 `note,omitempty` 持久化可选备注。`UpdateClient` 要求 `client_id` 非空（否则返回 `client_id is required`），支持按 `client_id` 更新现有静态或 DCR 客户端的 `name`/`note`（传 `nil` 保持原值；传 `name` 且清洗后非空才覆盖名称；传非 `nil` 空 `note` 清空备注；未找到返回 `oauth client not found`），随后调用 `s.persist()` 并返回含最新 `Authorized` 状态的 `PublicClientRecord`（DCR 记录 `Name` 为空时返回名回退 `"DCR Client"`）。`ListClients` 返回剥离秘钥后的全部静态与 DCR 客户端列表 `PublicClientRecord`（含 `Note` 及 `Authorized` 字段，当 `s.refresh` 中存在该 `client_id` 且 `ExpiresAt` 晚于当前时间的未过期 refresh grant 时为 `true`，JSON 标签分别为 `note,omitempty` 与 `authorized,omitempty`），按创建时间倒序（同时间按 `ClientID` 字典序升序）；`ClientDisplayName` 按 `s.staticClients`、`s.dcrClients`、内置 `builtinCIMD` 的顺序查找，静态与 DCR 记录经 `formatClientDisplayName` 清洗后返回名称（两者皆非空且名称未忽略大小写包含备注时拼接 `name + " · " + note`；名称为空时返回备注；命中静态或 DCR 记录时不再回退 `builtinCIMD`，也不会发起远程 CIMD 拉取；未命中或 `clientID` 为空时返回空串）；`DeleteClient` 删除指定客户端并级联吊销关联的待兑换 `s.codes` 与已签发 `s.refresh`，随后持久化（[`internal/authserver/server.go:114-131`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L114-L131)、[`internal/authserver/server.go:259-300`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L259-L300)、[`internal/authserver/server.go:305-373`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L305-L373)、[`internal/authserver/server.go:377-423`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L377-L423)、[`internal/authserver/server.go:429-482`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L429-L482)、[`internal/authserver/server.go:486-518`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L486-L518)、[`internal/authserver/token.go:399-460`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L399-L460)）。

### Token 交换、Refresh 轮换与 JWKS 发布

- **`authorization_code` 交换（`tokenCode`）**：先通过 `extractClientCredentials` 从 HTTP Basic Auth（支持 URL 解码，即 `client_secret_basic`）或 POST 表单（`client_secret_post`）提取并比对互斥的 `client_id`/`client_secret`（[`internal/authserver/token.go:187-207`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L187-L207)），再调用 `verifyClientSecret` 使用 SHA-256 摘要与 `subtle.ConstantTimeCompare` 校验机密客户端秘钥——秘钥校验失败返回 `401 invalid_client`（带 `WWW-Authenticate: Basic realm="CodeBridge"`）且**不消耗**授权码（[`internal/authserver/server.go:748-770`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L748-L770)、[`internal/authserver/token.go:263-276`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L263-L276)）。认证通过后再从 `s.codes` 原子取出并删除授权码（单次有效），校验未过期、`client_id` 与 `redirect_uri` 完全一致；若授权请求包含 `CodeChallenge` 则用 `subtle.ConstantTimeCompare` 比对 `pkceS256(code_verifier)`，若省略 PKCE 则要求该客户端确为已保存 `SecretHash` 的机密客户端（[`internal/authserver/token.go:111-153`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L111-L153)、[`internal/authserver/server.go:817-820`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L817-L820)）。
- **`refresh_token` 轮换（`tokenRefresh`）**：同样先执行 `extractClientCredentials` 与 `verifyClientSecret`（秘钥错误返回 `401` 且不销毁旧 refresh token），通过后再从 `s.refresh` 取出并删除旧 refresh token（强制单次轮换），校验未过期且 `client_id` 一致，随后签发新一对令牌（[`internal/authserver/token.go:155-182`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L155-L182)）。
- **RS256 Access Token 与 JWKS**：`issueTokens` 调用 `signAccessToken`（使用 `currentIssuer()` 与缺省回退 `currentResource()`）签发 RS256 JWT（Header 写入稳定 `kid`，Claims 包含 `iss`、`sub`、`aud=resource`、`iat`、`nbf`、`exp`、`jti`，非空时附带空格分隔的 `scope` 和 `client_id`），同时写入 30 天有效的新 `refreshGrant`、执行 `prune()` 并调用 `persist()`（[`internal/authserver/token.go:209-261`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L209-L261)）。`Server.JWKS()` 附加发现 CORS 响应头（支持 `OPTIONS`/`GET`/`HEAD`），发布 RSA 公钥的 `kty`/`use`/`alg`/`kid`/`n`/`e` 并设置 `Cache-Control: no-store`（[`internal/authserver/token.go:281-309`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L281-L309)）。
- **进程内 Access Token 校验（`VerifyAccessToken`）**：`Server.VerifyAccessToken(tokenString, expectedAudience)` 可在不发起 `/jwks.json` 环回请求的前提下直接校验本服务签发的 RS256 Access Token；`s`、签名密钥或 `currentIssuer()` 不可用时报错，`expectedAudience` 经 `TrimSpace` 与去尾斜杠后为空则默认校验 `currentResource()`。校验限定 `RS256`、`iss == currentIssuer()`、`aud`、`exp`（含 30s 时钟偏移与 `s.now` 时钟源）、`kid` 匹配 `s.kid` 且 `sub` 非空，返回 `*AccessTokenInfo`（`Subject`、`ClientID`、`Issuer`、`Audience`、`Scopes`、`Expiration`）（[`internal/authserver/token.go:21-85`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L21-L85)）。

### 密钥、会话与状态持久化清理

- **RSA 密钥（`loadKey`）**：读取 `KeyPath` 的 PKCS#1 PEM 私钥；文件不存在时自动生成 2048 位 RSA 密钥，先按需以 `0700` 创建父目录（`os.MkdirAll`），再以 `0600` 权限落盘。`kid` 由公钥模数 `N` 的 Base64URL 编码前 10 字符加前缀 `cb-` 派生，保证重启后 JWKS 与既有未过期 JWT 的 `kid` 保持一致（[`internal/authserver/store.go:24-62`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L24-L62)）。
- **状态落盘与清理（`loadStore` / `persist` / `prune`）**：当 `StorePath` 非空时持久化 `dcr_clients`、`static_clients`（仅含 `secret_hash`，不落盘明文秘钥）与 `refresh`（`StorePath` 为空时直接跳过）；`persist()` 先在 `s.mu.Lock()` 下复制三张映射再解锁序列化，按需以 `0700` 创建父目录并忽略错误，随后写入 `StorePath + ".tmp"`（权限 `0600`）并 `os.Rename` 覆盖；启动加载与每次签发新令牌时执行 `prune()` 清除过期的 `refresh` 与 `sessions`，而过期 `codes` 在 `issueCode` 中内联清理（[`internal/authserver/store.go:64-137`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L64-L137)、[`internal/authserver/store.go:220-257`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L220-L257)）。

## 资源服务 JWT 校验器与 /mcp 保护（oauthresource）

### 构造约束与校验流程

`oauthresource.New(cfg Config)` 校验 `Issuer`、`Audience`、`JWKSURL` 非空，并对 `Issuer` 与 `JWKSURL` 强制执行 `requireHTTPSOrLoopback`（仅允许 `https`，或主机为 `localhost`/环回 IP 的 `http` 用于本地开发），初始化 10s 超时 HTTP 客户端、可选 `AllowedSubjects` 集合与 `cacheTTL = 15m`（[`internal/oauthresource/verifier.go:67-97`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L67-L97)、[`internal/oauthresource/verifier.go:317-335`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L317-L335)）。

`Verifier.Verify(ctx, tokenString, _)` 使用 `jwt/v5` 解析并验证 Bearer JWT（[`internal/oauthresource/verifier.go:99-149`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L99-L149)）：
1. 限定签名算法白名单：`RS256/384/512`、`PS256/384/512`、`ES256/384/512`。
2. 强校验 `iss == v.issuer`、`aud` 包含 `v.audience`（即 Resource URI）、存在 `exp` 且允许 30s 时钟偏移（`WithLeeway`）。
3. 要求 JWT Header 含非空 `kid`；取回 JWK 后若 JWK 声明了 `alg`，必须与 Token 实际签名算法一致。
4. 要求 `sub` 非空；若配置了 `AllowedSubjects`，则 `sub` 必须在白名单内。
5. 通过 `extractScopes` 合并并去重 `scope` 与 `scp` Claim（兼容空格分隔字符串、`[]string` 与 `[]any`），返回 `*mcpauth.TokenInfo`（`UserID=sub`、`Scopes`、`Expiration`、`Extra`）；所有失败统一包装 `mcpauth.ErrInvalidToken`（[`internal/oauthresource/verifier.go:122-149`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L122-L149)、[`internal/oauthresource/verifier.go:288-315`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L288-L315)）。

### JWKS 缓存、防放大与 Fail-Closed 刷新

`Verifier.key(ctx, kid)` 通过 `sync.RWMutex` 读取本地公钥缓存（[`internal/oauthresource/verifier.go:151-177`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L151-L177)）：
- **命中且未过期（`age <= 15m`）**：直接返回缓存密钥。
- **未知 `kid` 节流（`!ok && age <= 30s`）**：缓存尚新鲜时不回源拉取 JWKS，直接拒绝，防止外部伪造随机 `kid` 触发上游请求放大。
- **过期或允许刷新**：调用 `refresh(ctx)` 请求 `jwksURL`（响应限制 1 MiB），跳过无 `kid` 或 `use` 非空且非 `"sig"` 的条目，用 `parseJWK` 解析密钥；若上游不可达或返回 0 个可用密钥则返回错误，**采取 fail-closed 策略**，拒绝继续信任过期密钥集（[`internal/oauthresource/verifier.go:165-219`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L165-L219)）。

`parseJWK` 支持两类公钥（[`internal/oauthresource/verifier.go:221-286`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L221-L286)）：
- **RSA**：解码 `n`/`e`，要求指数长度不超过 4 字节且 `e >= 3`。
- **EC**：支持 `P-256`、`P-384`、`P-521`，去除多余前导零并按曲线字节长度左补零组装为 SEC 1 非压缩格式，交由 `ecdsa.ParseUncompressedPublicKey` 完成曲线点合法性校验。

### /mcp 入口挂载与 Scope 强校验

在 Manager 中（见 `legacy-v1-stack`），`oauthCfg` 启用后执行三项接线（[`cmd/manager/main.go:200-259`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L259)、[`cmd/manager/main.go:294-342`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L294-L342)）：
- 将 `oauthCfg.Resource`（缺省为 `CODEBRIDGE_PUBLIC_URL`）作为 `Audience` 构造 `oauthresource.Verifier`。
- 在 `/.well-known/oauth-protected-resource` 与 `/.well-known/oauth-protected-resource/mcp` 发布 RFC 9728 受保护资源元数据（`AuthorizationServers`、`ScopesSupported`、`BearerMethodsSupported: ["header"]`）。
- 用 `mcpauth.RequireBearerToken(verifier.Verify, ...)` 包裹 `/mcp` 处理器，强制校验单个必需 Scope（`CODEBRIDGE_OAUTH_SCOPE`，默认 `codebridge.read`）及 30s 时钟偏移，并在认证失败时返回指向 `ResourceMetadataURL` 的 `WWW-Authenticate` 挑战。

## 设备注册与凭据存储（authstore）

`authstore.Store` 维护版本化持久化状态 `persistedState`（`stateVersion = 2`），包含 `Devices` 与 `Enrollments` 两个映射，使用单一 `sync.Mutex` 串行化访问（[`internal/authstore/store.go:20-63`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L20-L63)）。

- **加载与 v1→v2 迁移（`Open`）**：`path == ""` 时退化为纯内存存储；文件不存在时初始化空 v2 状态；若文件版本既非 1 也非 2 则拒绝打开。读取 v1 状态时会自动把既有设备与待用注册码的 `AccountID` 填充为 `DefaultAccount`（`"default"`）并将内存版本号升级为 2（[`internal/authstore/store.go:65-103`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L65-L103)）。
- **一次性注册码生成（`CreateEnrollment`）**：校验 `accountID` 非空且不超过 128 字节；TTL 默认 10 分钟、上限 24 小时；生成 `enr_` 前缀 + 32 字节随机 Base64URL 密钥，仅将 SHA-256 十六进制摘要存入 `state.Enrollments`（附带清理过期注册码），落盘失败时回滚内存条目（[`internal/authstore/store.go:105-143`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L105-L143)）。
- **设备入网校验（`EnrollDevice`）**：对传入注册码求 SHA-256 摘要，清理过期项后查找有效注册码；若 `deviceID` 已存在则拒绝覆盖（要求先用原凭据认证或先吊销）。校验通过后生成 `dev_` 前缀 + 32 字节随机凭据，删除已消耗注册码、写入继承自注册码的 `AccountID` 与 `CredentialHash`；若落盘失败则同时回滚设备插入与注册码恢复，确保注册码不被误吞（[`internal/authstore/store.go:145-179`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L145-L179)）。
- **凭据校验、轮换、吊销与账号查询**：
  - `VerifyDevice` 对明文凭据计算 SHA-256 后使用 `subtle.ConstantTimeCompare` 比对摘要（[`internal/authstore/store.go:181-193`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L181-L193)）。
  - `RotateDevice` 为已注册设备生成新 `dev_` 凭据并替换哈希，落盘失败回滚旧记录；`RevokeDevice` 删除设备并在落盘失败时恢复；`UpdateDeviceName` 仅在名称变化时更新并落盘（[`internal/authstore/store.go:195-249`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L195-L249)）。
  - `ListDevices` 返回按 `ID` 排序的 `PublicDevice`（剥离 `CredentialHash`）；`DeviceAccount` 供 Manager gRPC 注册流程查询设备所属租户账号（[`internal/authstore/store.go:251-276`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L251-L276)）。
- **原子持久化（`persistLocked`）**：以 `0700` 创建父目录，序列化缩进 JSON 到 `<path>.tmp`（`0600` + 显式 `os.Chmod(0600)` 抵消 umask 影响），再 `os.Rename` 原子替换目标文件（[`internal/authstore/store.go:278-318`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L278-L318)）。

## 扩展点、已知约束与易错点

- **启动期不校验 bcrypt 格式**：尽管 `authserver.New` 注释提及拒绝无效哈希，实际 `New` 与 `UpdateUsers` 仅检查映射非空且键值去除空白后非空，畸形哈希会在登录时经 `bcryptCompare` 返回失败并附带 400ms 延迟（[`internal/authserver/server.go:142-187`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L142-L187)、[`internal/authserver/server.go:190-253`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L190-L253)、[`internal/authserver/server.go:617-646`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L617-L646)）。
- **动态 `IssuerFunc` 未就绪与客户端白名单约束**：仅配置 `IssuerFunc` 时，若返回值不以 `https://` 开头，`Metadata()` 与 `Authorize()` 会返回 `503`，`signAccessToken` 与 `VerifyAccessToken` 会报错；非 HTTPS `client_id` 必须预先通过 `CreateStaticClient`、`CreateStaticClientWithNote` 或 `POST /register` 注册且 `redirect_uris` 通过 `validateRedirectURIs`（仅 `https` 或环回 `http`、无 `#` 片段），否则授权阶段直接报错 `unknown client_id`（[`internal/authserver/server.go:190-253`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L190-L253)、[`internal/authserver/server.go:540-584`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L540-L584)、[`internal/authserver/server.go:725-746`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L725-L746)、[`internal/authserver/server.go:777-809`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L777-L809)）。
- **`authserver.persist()` 静默失败与会话/授权码仅存内存**：`persist()` 已改为在互斥锁内复制状态快照后再落盘，但 `StorePath` 为空时直接跳过且写盘期间的 `Marshal`/`MkdirAll`/`WriteFile`/`Rename` 错误会被静默忽略；此外 `codes` 与 `sessions` 仅保存在内存中，服务重启会清空登录态与未兑换授权码，调用 `UpdateUsers` 也会主动清空全部登录会话（[`internal/authserver/store.go:64-137`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L64-L137)、[`internal/authserver/server.go:190-253`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L190-L253)）。
- **授权码/Refresh Token 客户端认证后先销毁后校验参数**：`tokenCode` 和 `tokenRefresh` 会先校验 `client_secret`（秘钥错误返回 `401` 且不消耗凭证），但在通过秘钥检查后即删除内存中的 `s.codes` / `s.refresh` 记录再校验过期时间、`client_id`/`redirect_uri` 匹配或 PKCE `code_verifier`，这些参数不匹配仍会立即作废该凭证；且 `tokenRefresh` 失败分支不触发 `persist()`，在下次成功写盘前磁盘快照仍保留旧记录（[`internal/authserver/token.go:111-153`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L111-L153)、[`internal/authserver/token.go:155-182`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L155-L182)）。
- **Scope 强校验不在 `oauthresource` 内**：`oauthresource.Verifier` 仅提取 `scope`/`scp` 到 `TokenInfo.Scopes`，必需 Scope 校验由调用方（如 `mcpauth.RequireBearerToken`）承担；修改调用方时切勿假设 `Verify` 返回成功即代表 Scope 满足要求（[`internal/oauthresource/verifier.go:139-148`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L139-L148)、[`cmd/manager/main.go:244-248`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L244-L248)）。
- **`authstore` 迁移落盘时机与名称更新回滚**：`Open` 的 v1→v2 迁移仅修改内存状态，需等待后续写操作才写入 v2 文件；`UpdateDeviceName` 在 `persistLocked()` 失败时不像其余写操作那样回滚内存中的 `Name`/`UpdatedAt`（[`internal/authstore/store.go:80-95`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L80-L95)、[`internal/authstore/store.go:195-212`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L195-L212)）。

## 验证与测试

三个包均配有独立单元测试，涵盖 DCR 密码登录与授权码签发（[`internal/authserver/adminpw_test.go:15-63`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/adminpw_test.go#L15-L63)）、CIMD 与 Loopback 端口回调匹配（[`internal/authserver/cimd_test.go:14-48`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/cimd_test.go#L14-L48)）、RSA/EC JWK 解析与非法曲线点拦截及主体/受众校验（[`internal/oauthresource/verifier_test.go:186-248`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier_test.go#L186-L248)），以及设备注册码单次消耗、轮换吊销和 v1→v2 状态迁移（[`internal/authstore/store_test.go:109-159`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store_test.go#L109-L159)）。修改后可定向执行：

新增测试文件还覆盖动态 `IssuerFunc` 就绪前 `503` 与就绪后切换、静态机密客户端落盘不泄露明文秘钥且兑换令牌前 `ListClients` 的 `Authorized` 为 `false`（[`internal/authserver/server_test.go:166-237`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server_test.go#L166-L237)）、错误 `client_secret` 返回 `401` 且不消耗授权码、兑换令牌并重启加载后 `ListClients` 的 `Authorized` 为 `true` 与 `DeleteClient` 级联吊销（[`internal/authserver/server_test.go:261-334`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server_test.go#L261-L334)）以及机密模式 DCR 注册与 `ClientDisplayName` 对 DCR、静态客户端、内置 CIMD 及未知 `client_id` 的解析（[`internal/authserver/server_test.go:336-382`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server_test.go#L336-L382)）。

```bash
go test -race ./internal/authserver ./internal/oauthresource ./internal/authstore
```
