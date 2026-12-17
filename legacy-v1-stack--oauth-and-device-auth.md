# 内置 OAuth2 授权与设备凭据认证

> 深入说明 V1 Manager 的三套认证组件：内置 OAuth 2.1/PKCE 授权服务（authserver）、保护 /mcp 入口的 JWT/JWKS 资源校验器（oauthresource），以及面向远端 Client 入网与凭据生命周期的设备认证存储（authstore）。修改 OAuth 授权流程、CIMD/DCR 客户端校验、JWKS 缓存策略或设备注册凭据落盘逻辑前阅读。

## 职责与模块边界

V1 自托管栈（见 `legacy-v1-stack`）将“面向 AI 客户端的 OAuth 访问控制”与“面向远端执行节点的设备凭据认证”拆分为三个独立 Go 包：

- **`internal/authserver`**：内置 OAuth 2.1 授权服务（Authorization Code + PKCE S256、Refresh Token 轮换、RS256 JWT 签发、JWKS 公钥发布、RFC 7591 动态客户端注册 DCR 与 CIMD 客户端元数据解析），使个人部署无需外部 IdP 即可承接 ChatGPT/Codex 连接器授权（[`internal/authserver/server.go:25-66`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L25-L66)）。
- **`internal/oauthresource`**：资源服务 JWT 校验器，兼容内置 AS 与外部 OIDC/OAuth2 IdP，按 JWKS 缓存校验 JWT 签名、签发者、受众与主体白名单，并产出 MCP SDK 所需的 `auth.TokenInfo`（[`internal/oauthresource/verifier.go:26-97`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L26-L97)）。
- **`internal/authstore`**：多账号设备凭据存储，管理一次性注册码（`enr_`）、设备入网签发凭据（`dev_`）、常时间比对校验、凭据轮换/吊销、账号归属查询与原子持久化（[`internal/authstore/store.go:20-63`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L20-L63)）。

```mermaid
flowchart LR
  Client["OAuth Client (ChatGPT / Codex)"] -->|"GET /.well-known/oauth-authorization-server"| ASMeta["authserver.Server.Metadata"]
  Client -->|"POST /register (DCR)"| ASReg["authserver.Server.Register"]
  Client -->|"GET/POST /authorize + PKCE S256"| ASAuth["authserver.Server.Authorize"]
  ASAuth -->|"CIMD fetch / builtinCIMD"| CIMD["fetchCIMD / dcrClients"]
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

`authserver.New(cfg Config)` 会先对 `Issuer` 与 `Resource` 执行 `TrimSpace` 并去除尾部 `/`，再强制要求 `Issuer` 以 `https://` 开头且 `Users` 非空；若 `Resource` 为空则默认等于 `Issuer`，调用 `normalizeScopes` 清洗 `ScopesSupported`（去空白、去重，结果为空时默认 `["codebridge.mcp", "codebridge.read"]`），`BrandName` 为空或仅含空白时默认 `"CodeBridge"`，随后依次加载签名私钥与持久化状态（[`internal/authserver/server.go:103-136`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L103-L136)）。`Server` 另暴露 `Kid()`、`Issuer()`、`ScopesSupported()`（返回切片副本）与 `Usernames()`（返回排序后的登录用户名列表，不含哈希）（[`internal/authserver/server.go:140-176`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L140-L176)）。内置固定 TTL 常量为：`accessTokenTTL = 1h`、`refreshTokenTTL = 30d`、`authCodeTTL = 5m`、`sessionTTL = 24h`、`cimdFetchTimeout = 10s`（[`internal/authserver/server.go:25-31`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L25-L31)）。

在 Manager 进程中，只要配置了 `CODEBRIDGE_AS_ADMIN_PASSWORD`（启动时用 `bcrypt.DefaultCost` 哈希为 `admin` 用户）或 `CODEBRIDGE_AS_USERS`（`user:bcryptHash,...`），就会以 `CODEBRIDGE_PUBLIC_URL` 为 `Issuer`/`Resource`、状态目录下的 `as-key.pem` 和 `as-store.json` 构造 `authserver.Server`（[`cmd/manager/main.go:70-109`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L70-L109)），并自动作为 `/mcp` 默认的 `Issuer` 与 `JWKSURL`（[`cmd/manager/main.go:294-342`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L294-L342)）。

### 元数据发现、登录会话与授权码签发

- **元数据发现**：`Server.Metadata()` 在 `/.well-known/oauth-authorization-server` 返回授权端点 `/authorize`、令牌端点 `/token`、注册端点 `/register`、公钥端点 `/jwks.json`，声明 `response_types_supported: ["code"]`、`grant_types_supported: ["authorization_code", "refresh_token"]`、`code_challenge_methods_supported: ["S256"]`、`client_id_metadata_document_supported: true`、`authorization_response_iss_parameter_supported: true` 与 `scopes_supported`（取自 `s.ScopesSupported()`，未配置时默认为 `["codebridge.mcp", "codebridge.read"]`）（[`internal/authserver/server.go:182-200`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L182-L200)、[`internal/authserver/server.go:140-176`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L140-L176)）。
- **授权与登录表单**：`Server.Authorize()` 处理 `GET` 与 `POST`（[`internal/authserver/server.go:202-227`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L202-L227)）。`GET` 先通过 `validateAuthorizeRequest` 校验 `client_id`、`redirect_uri`、PKCE `S256` 及 `code_challenge`、`resource`（缺省回退 `cfg.Resource`）与回调白名单；若浏览器已携带有效 `codebridge_as_session` Cookie（由 `sessionSubject` 检查未过期），则直接签发授权码，否则通过 `renderLogin` 返回内嵌 HTML 登录页（标题与文案中的品牌名取 `htmlEscape(s.cfg.BrandName)`，默认 `CodeBridge`），并通过 `hiddenFields`（经 `htmlEscape` 转义）保留原始 OAuth 查询参数（[`internal/authserver/server.go:261-287`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L261-L287)、[`internal/authserver/store.go:117-188`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L117-L188)）。
- **密码校验与会话 Cookie**：`authorizePost` 使用 `bcryptCompare` 验证用户名和密码，失败时固定休眠 400ms 以缓解账号枚举并重新渲染错误页；成功后写入内存 `s.sessions` 并下发 `Secure`、`HttpOnly`、`SameSite=Lax`、有效期 24h 的 `codebridge_as_session` Cookie（[`internal/authserver/server.go:229-256`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L229-L256)）。
- **授权码签发**：`issueCode` 重新校验授权参数，将 `scope` 按空白拆分为列表（为空且 `cfg.ScopesSupported` 非空时默认取其首项），生成 32 字节 Base64URL 随机码存入 `s.codes`（5 分钟有效），顺带清理已过期授权码，最后 `302 Found` 跳转到 `redirect_uri` 并附带 `code`、可选 `state` 与 RFC 9207 的 `iss` 参数（[`internal/authserver/store.go:196-231`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L196-L231)）。

### 客户端校验：CIMD、DCR 与 Loopback 回调

- **回调解析（`allowedRedirectURIs`）**：当 `client_id` 以 `https://` 开头时走 CIMD 流程调用 `fetchCIMD`；否则查询内存/持久化中的 `s.dcrClients`，找不到则返回 `unknown client_id`（[`internal/authserver/server.go:325-345`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L325-L345)）。
- **Loopback 端口通配（`redirectAllowed`）**：除完全相等匹配外，对 `127.0.0.1`、`localhost`、`::1` 按 RFC 8252 规则仅要求主机为环回地址且 `Path` 一致，忽略临时端口差异以适配 Codex 等本地原生客户端（[`internal/authserver/server.go:289-314`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L289-L314)）。
- **CIMD 拉取与内置兜底（`fetchCIMD`）**：要求 `client_id` 是带路径的 HTTPS URL，使用 10s 超时拉取并限制响应体不超过 64 KiB，校验返回 JSON 中的 `doc.ClientID == clientID`。当网络不可达或上游返回非 `200` 状态码时，若命中 `builtinCIMD`（内置了 `https://chatgpt.com/oauth/client.json` 与 `https://chatgpt.com/oauth/codex/client.json` 的回调清单）则回退到内置副本（[`internal/authserver/token.go:281-342`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L281-L342)）。
- **动态客户端注册（`Register`）**：仅接受 `POST` 且限制请求体 16 KiB，解析 `redirect_uris` 后生成 `cb-<12字节随机>` 作为 `client_id`，写入 `s.dcrClients` 并落盘，返回 `201 Created` 及 `token_endpoint_auth_method: "none"`（[`internal/authserver/token.go:236-276`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L236-L276)）。

### Token 交换、Refresh 轮换与 JWKS 发布

- **`authorization_code` 交换（`tokenCode`）**：从 `s.codes` 原子取出并删除授权码（单次有效），校验未过期、`client_id` 与 `redirect_uri` 完全一致，以及 `pkceS256(code_verifier) == CodeChallenge`（[`internal/authserver/token.go:83-134`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L83-L134)、[`internal/authserver/server.go:353-356`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L353-L356)）。
- **`refresh_token` 轮换（`tokenRefresh`）**：从 `s.refresh` 取出并删除旧 refresh token（强制单次轮换），校验未过期且 `client_id` 一致，随后签发新一对令牌（[`internal/authserver/token.go:136-155`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L136-L155)）。
- **RS256 Access Token 与 JWKS**：`issueTokens` 调用 `signAccessToken` 签发 RS256 JWT（Header 写入稳定 `kid`，Claims 包含 `iss`、`sub`、`aud=resource`、`iat`、`nbf`、`exp`、`jti`，非空时附带空格分隔的 `scope` 和 `client_id`），同时写入 30 天有效的新 `refreshGrant`、执行 `prune()` 并调用 `persist()`（[`internal/authserver/token.go:157-202`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L157-L202)）。`Server.JWKS()` 发布 RSA 公钥的 `kty`/`use`/`alg`/`kid`/`n`/`e` 并设置 `Cache-Control: no-store`（[`internal/authserver/token.go:214-232`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L214-L232)）。
- **进程内 Access Token 校验（`VerifyAccessToken`）**：`Server.VerifyAccessToken(tokenString, expectedAudience)` 可在不发起 `/jwks.json` 环回请求的前提下直接校验本服务签发的 RS256 Access Token；`s` 或签名密钥不可用时报错，`expectedAudience` 经 `TrimSpace` 与去尾斜杠后为空则默认校验 `cfg.Resource`。校验限定 `RS256`、`iss == cfg.Issuer`、`aud`、`exp`（含 30s 时钟偏移与 `s.now` 时钟源）、`kid` 匹配 `s.kid` 且 `sub` 非空，返回 `*AccessTokenInfo`（`Subject`、`ClientID`、`Issuer`、`Audience`、`Scopes`、`Expiration`）（[`internal/authserver/token.go:18-79`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L18-L79)）。

### 密钥、会话与状态持久化清理

- **RSA 密钥（`loadKey`）**：读取 `KeyPath` 的 PKCS#1 PEM 私钥；文件不存在时自动生成 2048 位 RSA 密钥，先按需以 `0700` 创建父目录（`os.MkdirAll`），再以 `0600` 权限落盘。`kid` 由公钥模数 `N` 的 Base64URL 编码前 10 字符加前缀 `cb-` 派生，保证重启后 JWKS 与既有未过期 JWT 的 `kid` 保持一致（[`internal/authserver/store.go:24-62`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L24-L62)）。
- **状态落盘与清理（`loadStore` / `persist` / `prune`）**：仅持久化 `dcr_clients` 与 `refresh` 到 `StorePath`（先按需以 `0700` 创建父目录并忽略错误，再写 `StorePath + ".tmp"` 权限 `0600` 后 `os.Rename` 覆盖）；启动加载和每次签发新令牌时执行 `prune()` 清除过期的 `refresh` 与 `sessions`，而过期 `codes` 在 `issueCode` 中内联清理（[`internal/authserver/store.go:64-113`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L64-L113)、[`internal/authserver/store.go:196-231`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L196-L231)）。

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

- **启动期不校验 bcrypt 格式**：尽管 `authserver.New` 注释提及拒绝无效哈希，实际代码仅检查 `len(cfg.Users) == 0`，畸形哈希会在登录时经 `bcryptCompare` 返回失败并附带 400ms 延迟（[`internal/authserver/server.go:103-136`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L103-L136)、[`internal/authserver/server.go:229-256`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L229-L256)）。
- **DCR 回调与注释存在差异**：`Register` 与 `allowedRedirectURIs` 的注释描述了“仅 ChatGPT 回调主机可通过授权校验/默认兜底”，但实际实现对 DCR 注册的 `RedirectURIs` 原样信任，且对未注册的非 HTTPS `client_id` 直接报错 `unknown client_id`（[`internal/authserver/server.go:325-345`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/server.go#L325-L345)、[`internal/authserver/token.go:236-276`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L236-L276)）。
- **`authserver.persist()` 锁外读写与静默失败**：`issueTokens` 与 `Register` 在 `s.mu.Unlock()` 之后调用 `s.persist()`，存在与并发请求读写 `s.dcrClients`/`s.refresh` 的竞态风险，且 `MkdirAll`/写盘错误会被忽略；另外 `codes` 与 `sessions` 仅在内存中保存，服务重启会清空登录态与未兑换授权码（[`internal/authserver/store.go:86-99`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/store.go#L86-L99)、[`internal/authserver/token.go:157-202`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L157-L202)、[`internal/authserver/token.go:236-276`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L236-L276)）。
- **授权码/Refresh Token 先销毁后校验**：`tokenCode` 和 `tokenRefresh` 在校验 `client_id`/`redirect_uri`/PKCE 之前即删除内存记录，一次参数错误即作废该凭证；且 `tokenRefresh` 失败分支不触发 `persist()`，在下次成功写盘前磁盘快照仍保留旧记录（[`internal/authserver/token.go:83-134`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L83-L134)、[`internal/authserver/token.go:136-155`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/token.go#L136-L155)）。
- **Scope 强校验不在 `oauthresource` 内**：`oauthresource.Verifier` 仅提取 `scope`/`scp` 到 `TokenInfo.Scopes`，必需 Scope 校验由调用方（如 `mcpauth.RequireBearerToken`）承担；修改调用方时切勿假设 `Verify` 返回成功即代表 Scope 满足要求（[`internal/oauthresource/verifier.go:139-148`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier.go#L139-L148)、[`cmd/manager/main.go:244-248`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L244-L248)）。
- **`authstore` 迁移落盘时机与名称更新回滚**：`Open` 的 v1→v2 迁移仅修改内存状态，需等待后续写操作才写入 v2 文件；`UpdateDeviceName` 在 `persistLocked()` 失败时不像其余写操作那样回滚内存中的 `Name`/`UpdatedAt`（[`internal/authstore/store.go:80-95`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L80-L95)、[`internal/authstore/store.go:195-212`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store.go#L195-L212)）。

## 验证与测试

三个包均配有独立单元测试，涵盖 DCR 密码登录与授权码签发（[`internal/authserver/adminpw_test.go:15-63`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/adminpw_test.go#L15-L63)）、CIMD 与 Loopback 端口回调匹配（[`internal/authserver/cimd_test.go:14-48`](https://github.com/edynasty/codebridge/blob/main/internal/authserver/cimd_test.go#L14-L48)）、RSA/EC JWK 解析与非法曲线点拦截及主体/受众校验（[`internal/oauthresource/verifier_test.go:186-248`](https://github.com/edynasty/codebridge/blob/main/internal/oauthresource/verifier_test.go#L186-L248)），以及设备注册码单次消耗、轮换吊销和 v1→v2 状态迁移（[`internal/authstore/store_test.go:109-159`](https://github.com/edynasty/codebridge/blob/main/internal/authstore/store_test.go#L109-L159)）。修改后可定向执行：

```bash
go test -race ./internal/authserver ./internal/oauthresource ./internal/authstore
```
