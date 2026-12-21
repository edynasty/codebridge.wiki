# Hub 命令行入口与双模启动编排

> 描述 cmd/hub（codebridge-hub）与 codebridged hub 如何共同调用 internal/mcphub.RunCLI/RunCLIWithIO，详述 StartSplitHub 的启动校验与优雅关闭流程、ServeConfig 选项与环境变量映射、状态目录持久化文件、以及各管理子命令的在线 Admin API 自动发现与离线回退机制。

## 统一入口与双模复用

独立静态二进制 `cmd/hub`（`codebridge-hub`，支持 `CGO_ENABLED=0` 面向 Linux、macOS 与 Windows 编译）将 `version` 变量默认设为 `"dev"`（链接期通过 `-X main.version=...` 覆盖），并在 `main` 中直接退出于 `mcphub.RunCLI(os.Args[1:], version)`（[`cmd/hub/main.go:1-17`](https://github.com/edynasty/codebridge/blob/main/cmd/hub/main.go#L1-L17)）。`codebridged` 的 `hub` 子命令同样直接转发至 `mcphub.RunCLI(args, version)`，与独立二进制共用同一 CLI 入口（[`cmd/codebridged/main.go:58-60`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L58-L60)）。

需要区分两个层面：
- **CLI 入口层**：`codebridge-hub` 与 `codebridged hub` 共享 `RunCLI`，其中 `serve` 子命令均调用 `StartSplitHub`，强制 Split 模式隔离（`OpenTokenStore(..., false)` 禁用 `local_mcp`、`AuthConfig.EmbeddedMode: false`）（[`internal/mcphub/hub_runner.go:237-278`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L237-L278)）。
- **核心包复用层**：Embedded 模式（本机 `codebridged` 直接托管本机工具与可选远端节点）复用 `internal/mcphub` 下的 `Server`、`MultiHostRouter` 与 `Authenticator` 组件，具体契约见 `universal-mcp-hub`。

`RunCLI` 通过 `signal.NotifyContext` 捕获 `os.Interrupt` 与 `syscall.SIGTERM` 后委托可测入口 `RunCLIWithIO(ctx, args, version, stdout, stderr)`（[`internal/mcphub/hub_runner.go:29-80`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L29-L80)）。`RunCLIWithIO` 将空 `stdout`/`stderr` 回退为 `io.Discard`，无参数或未知子命令向 `stderr` 打印用法并返回 `2`，`version`（含 `-version`、`--version`、`-v`）输出 `version` 并返回 `0`，`help`（含 `-h`、`--help`）输出用法并返回 `0`，其余分派 `serve`、`enroll`、`hosts`、`tokens`、`doctor`。

```mermaid
flowchart TD
    HubBin["codebridge-hub (cmd/hub)"] --> RunCLI["mcphub.RunCLI / RunCLIWithIO"]
    DaemonBin["codebridged hub"] --> RunCLI
    RunCLI -->|"serve"| Start["StartSplitHub (Split 模式)"]
    Start --> Policy["TLS 配对 / ValidateListenPolicy / ValidateAdminListenAddr"]
    Policy --> Stores["auth.json / tokens.json (allowLocalMCP=false) / hub-id"]
    Stores --> Wire["HostRegistry + OAuth + Authenticator + MultiHostRouter + Server"]
    Wire --> MainHTTP["Main HTTP/TLS (/mcp, /sse, /hub/v1/connect)"]
    Wire --> AdminHTTP["Loopback Admin API (admin-token + 写入 admin-url)"]
    RunCLI -->|"enroll / hosts / tokens / doctor"| Resolve["resolveAdminEndpoint (admin-url + admin-token)"]
    Resolve -->|"命中运行中实例"| AdminHTTP
    Resolve -->|"未发现或未显式指定 -admin-url"| Offline["回退读写本地状态文件"]
```

## 状态目录与持久化文件

`defaultHubStateDir` 按以下优先级解析状态目录（[`internal/mcphub/hub_runner.go:101-109`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L101-L109)）：
1. 环境变量 `CODEBRIDGE_HUB_STATE_DIR`（去除首尾空白后非空）。
2. `<UserHomeDir>/.codebridge-hub`。
3. 相对路径 `codebridge-hub-data`。

`StartSplitHub` 以 `0o700` 权限创建状态目录，并管理下列持久化与运行期文件（[`internal/mcphub/hub_runner.go:29-35`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L29-L35)、[`internal/mcphub/hub_runner.go:180-235`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L180-L235)）：

| 文件名 | 用途 | 创建与权限行为 |
| --- | --- | --- |
| `auth.json` | `authstore.Store` 设备注册与注册码存储 | `authstore.Open` 打开或初始化（[`internal/mcphub/hub_runner.go:237-240`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L237-L240)） |
| `tokens.json` | `TokenStore` AI 客户端 Bearer Token | Split 模式固定以 `allowLocalMCP=false` 打开（[`internal/mcphub/hub_runner.go:241-245`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L241-L245)） |
| `hub-id` | Hub 唯一标识（`hub_` 前缀 + 9 字节随机 RawURLEncoding） | `loadOrCreateHubID` 经 `.tmp` 原子写入并 `0o600` 赋权（[`internal/mcphub/registry.go:645-680`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L645-L680)） |
| `admin-token` | 回环 Admin API 鉴权令牌（`cba_` 前缀） | `LoadOrCreateAdminToken` 若文件存在但为空则报错；新建时经 `.tmp` 原子写入并 `0o600` 赋权（[`internal/mcphub/admin.go:35-68`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L35-L68)） |
| `admin-url` | 当前运行中 Admin API 的 `http://<addr>` | 仅在启用管理监听时写入（`0o600`，忽略写入错误），`RunningHub.Close` 时删除（[`internal/mcphub/hub_runner.go:399-405`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L399-L405)、[`internal/mcphub/hub_runner.go:451-458`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L451-L458)） |
| `as-key.pem`、`as-store.json` | 内置 OAuth AS 密钥与存储 | 仅在 `auth-mode` 为 `oauth`/`both` 且配置了 `ASUsers` 或 `ASAdminPassword` 时传给 `authserver.New`（[`internal/mcphub/hub_runner.go:930-972`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L930-L972)） |

## `StartSplitHub` 启动与关闭编排

`StartSplitHub(cfg ServeConfig)` 返回 `*RunningHub`（暴露 `HubID`、`MainAddr`、`AdminAddr`、`AdminToken`、`Registry`、`Tokens`、`Server` 及内部 HTTP 服务与监听句柄）（[`internal/mcphub/hub_runner.go:162-178`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L162-L178)），按固定顺序执行：

1. **默认值与目录初始化**：`Logger` 为空时使用丢弃输出的 `slog.TextHandler`；`ListenAddr` 默认 `"127.0.0.1:8090"`，`HubName` 默认 `"CodeBridge Hub"`，`AuthMode` 默认 `"bearer"`，`SchemaProfile` 默认 `"universal"`；创建 `0o700` 状态目录（[`internal/mcphub/hub_runner.go:180-205`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L180-L205)）。
2. **传输与监听策略校验（Fail-Closed）**（[`internal/mcphub/hub_runner.go:207-218`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L207-L218)）：
   - `TLSCertFile` 与 `TLSKeyFile` 必须成对提供，否则报错。
   - `ValidateListenPolicy` 拒绝空地址或非法 `host:port`；`IsLoopbackListenAddr` 仅认可 `localhost` 与回环 IP（空主机如 `:8090` 视为非回环）；非回环监听必须满足配置 TLS、开启 `InsecureLAN`，或开启 `BehindReverseProxy` 且 `PublicURL` 以 `https://` 开头（[`internal/mcphub/security.go:22-66`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/security.go#L22-L66)）。
   - `AdminListenAddr` 非空时，`ValidateAdminListenAddr` 强制仅允许 `127.0.0.1`、`::1` 或 `localhost`（[`internal/mcphub/admin.go:20-31`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L20-L31)）。
3. **参数解析**：依次执行 `ParseAuthMode`、`compat.ParseSchemaProfile`、`ParseAccountMode` 与 `parseAccountMapFlag`（逗号分隔的 `subject=account` 映射）（[`internal/mcphub/hub_runner.go:220-235`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L220-L235)、[`internal/mcphub/hub_runner.go:992-1039`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L992-L1039)）。
4. **存储与注册中心**：打开 `auth.json` 与禁用 `local_mcp` 的 `tokens.json`，初始化 `HostRegistry`（[`internal/mcphub/hub_runner.go:237-255`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L237-L255)）。
5. **OAuth 装配**：`buildSplitOAuth` 仅在 `oauth` 或 `both` 模式下生效。若设置 `ASAdminPassword` 且 `ASUsers` 为空，则以 `bcrypt.DefaultCost` 生成 `admin:<hash>`；解析 `user:bcryptHash` 列表后强制 `PublicURL` 为 `https://` 前缀，`OAuthResource` 默认取 `<PublicURL>/mcp`。若同时配置 `OAuthIssuer` 与 `OAuthJWKSURL`，则额外构造 `oauthresource.New` 校验器（`Audience` 默认 `OAuthResource`，再回退 `PublicURL`）（[`internal/mcphub/hub_runner.go:930-990`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L930-L990)）。
6. **核心服务装配**：构造 `Authenticator`（`EmbeddedMode: false`）、`MultiHostRouter` 与 `Server`，并通过 `ExtraRoutes` 挂载 `/hub/v1/connect` 反向 WebSocket 入口；任一步失败会清理已创建的 `router` 和 `reg`（[`internal/mcphub/hub_runner.go:263-312`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L263-L312)）。更多端点与路由细节见 `universal-mcp-hub/mcp-http-server`、`universal-mcp-hub/multihost-router` 与 `universal-mcp-hub/reverse-ws-registry`。
7. **主监听与管理监听启动**：启用 TLS 时加载 X.509 密钥对并强制 `MinVersion: tls.VersionTLS12`；主 HTTP 服务设置 `ReadHeaderTimeout: 10s`、`IdleTimeout: 120s`。管理监听启用时加载或生成 `admin-token`、装配 `NewAdminHandler`（`ReadHeaderTimeout: 10s`、`IdleTimeout: 60s`）并写入 `admin-url`（[`internal/mcphub/hub_runner.go:314-405`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L314-L405)）。
8. **服务协程与优雅关闭**：主服务退出时会向容量为 2 的 `doneCh` 发送错误或 `nil`；管理服务仅在非 `http.ErrServerClosed` 错误时发送。`Close` 删除 `admin-url`、取消 `srvCtx`，在基于 `context.WithoutCancel(ctx)` 的 3 秒超时内依次关闭 `adminSrv`、`mainSrv`（失败时强关）、`Server` 与 `Registry`，恒返回 `nil`（[`internal/mcphub/hub_runner.go:407-481`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L407-L481)）。

## `ServeConfig` 选项、旗标与环境变量

`runHubServe` 使用 `flag.NewFlagSet("hub serve", flag.ContinueOnError)` 绑定全部 `ServeConfig` 配置项（解析失败返回 `2`），并构造输出到 `stderr` 的 `LevelInfo` 文本日志器；启动后阻塞等待 `ctx.Done()`（返回 `0`）或 `hub.doneCh`（非空错误返回 `1`）（[`internal/mcphub/hub_runner.go:130-160`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L130-L160)、[`internal/mcphub/hub_runner.go:483-547`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L483-L547)）。布尔环境变量经 `envBool` 解析（大小写不敏感 `1/true/yes/on` 与 `0/false/no/off`）（[`internal/mcphub/hub_runner.go:118-128`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L118-L128)）。

| `ServeConfig` 字段 | CLI 旗标 | 环境变量 | 默认值 |
| --- | --- | --- | --- |
| `ListenAddr` | `-listen` | `CODEBRIDGE_HUB_LISTEN` | `"127.0.0.1:8090"` |
| `AdminListenAddr` | `-admin-listen` | `CODEBRIDGE_HUB_ADMIN_LISTEN` | `"127.0.0.1:8091"`（空字符串禁用） |
| `AdminTokenFile` | `-admin-token-file` | `CODEBRIDGE_HUB_ADMIN_TOKEN_FILE` | `<state-dir>/admin-token` |
| `StateDir` | `-state-dir` | `CODEBRIDGE_HUB_STATE_DIR` | `~/.codebridge-hub` 或 `codebridge-hub-data` |
| `HubName` | `-hub-name` | `CODEBRIDGE_HUB_NAME` | `"CodeBridge Hub"` |
| `PublicURL` | `-public-url` | `CODEBRIDGE_HUB_PUBLIC_URL` | `""` |
| `AuthMode` | `-auth-mode` | `CODEBRIDGE_HUB_AUTH_MODE` | `"bearer"`（`bearer\|oauth\|both`） |
| `Stateless` | `-stateless` | `CODEBRIDGE_HUB_STATELESS` | `false` |
| `BehindReverseProxy` | `-behind-reverse-proxy` | `CODEBRIDGE_HUB_BEHIND_REVERSE_PROXY` | `false` |
| `InsecureLAN` | `-insecure-lan` | `CODEBRIDGE_HUB_INSECURE_LAN` | `false` |
| `TLSCertFile` / `TLSKeyFile` | `-tls-cert` / `-tls-key` | `CODEBRIDGE_HUB_TLS_CERT` / `CODEBRIDGE_HUB_TLS_KEY` | `""`（须成对设置） |
| `DefaultHostID` | `-default-host` | `CODEBRIDGE_HUB_DEFAULT_HOST` | `""` |
| `SchemaProfile` | `-schema-profile` | `CODEBRIDGE_HUB_SCHEMA_PROFILE` | `"universal"`（`universal\|raw`） |
| `AllowComputer` | `-allow-computer` | `CODEBRIDGE_HUB_ALLOW_COMPUTER` | `false` |
| `AllowedHosts` / `AllowedOrigins` | `-allowed-hosts` / `-allowed-origins` | `CODEBRIDGE_HUB_ALLOWED_HOSTS` / `CODEBRIDGE_HUB_ALLOWED_ORIGINS` | `""`（逗号分隔） |
| `OAuthIssuer` / `OAuthJWKSURL` | `-oauth-issuer` / `-oauth-jwks-url` | `CODEBRIDGE_OAUTH_ISSUER` / `CODEBRIDGE_OAUTH_JWKS_URL` | `""` |
| `OAuthResource` / `OAuthScope` | `-oauth-resource` / `-oauth-scope` | `CODEBRIDGE_OAUTH_RESOURCE` / `CODEBRIDGE_OAUTH_SCOPE` | `""` |
| `OAuthAccountMode` | `-oauth-account-mode` | `CODEBRIDGE_OAUTH_ACCOUNT_MODE` | `"single_user"`（`single_user\|multi_account`） |
| `OAuthAllowedSubjects` / `OAuthAccountMap` | `-oauth-allowed-subjects` / `-oauth-account-map` | `CODEBRIDGE_OAUTH_ALLOWED_SUBJECTS` / `CODEBRIDGE_OAUTH_ACCOUNT_MAP` | `""` |
| `ASUsers` / `ASAdminPassword` | `-as-users` / `-as-admin-password` | `CODEBRIDGE_AS_USERS` / `CODEBRIDGE_AS_ADMIN_PASSWORD` | `""` |

`Version` 由调用方参数传入，`Logger` 由 `runHubServe` 注入（无独立旗标或环境变量）。

## 管理子命令与在线/离线调度

`enroll`、`hosts`、`tokens`、`doctor` 均注册共用管理参数 `-state-dir`、`-admin-url`（`CODEBRIDGE_HUB_ADMIN_URL`）与 `-admin-token-file`（`CODEBRIDGE_HUB_ADMIN_TOKEN_FILE`）（[`internal/mcphub/hub_runner.go:549-560`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L549-L560)）。

`resolveAdminEndpoint` 先读 `-admin-url`（否则读取 `<state-dir>/admin-url`），再读取令牌文件（默认 `<state-dir>/admin-token`）；两者均非空时通过 `callAdminAPI` 发起请求，携带 `X-Admin-Token` 头、10 秒超时和 4 MiB（`4<<20`）响应上限，非 2xx 状态返回错误（[`internal/mcphub/hub_runner.go:561-620`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L561-L620)）。

**关键回退规则**：当且仅当未显式传入 `-admin-url` 且在线调用失败（例如残留过期 `admin-url`）或未解析到运行期端点时，各子命令会回退直接读写本地状态文件；若用户显式指定 `-admin-url` 而调用失败，则立即报错退出 `1`，避免误改本地文件。所有成功结果均由 `writePrettyJSON` 按 2 空格缩进输出到 `stdout`（[`internal/mcphub/hub_runner.go:920-928`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L920-L928)）。

| 子命令 | 专有旗标 | 在线 Admin API | 离线回退行为 |
| --- | --- | --- | --- |
| `enroll create` | `-account`（默认 `authstore.DefaultAccount`）、`-ttl`（默认 `10m`） | `POST /admin/v1/enrollments`（`ttl_seconds`） | 调 `authstore.CreateEnrollment`，并调用 `loadOrCreateHubID`（忽略错误）（[`internal/mcphub/hub_runner.go:622-668`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L622-L668)） |
| `hosts list` | `-account`（可选过滤） | `GET /admin/v1/hosts[?account_id=...]` | 读取 `auth.json`，所有主机固定输出 `Online: false`（[`internal/mcphub/hub_runner.go:670-720`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L670-L720)） |
| `hosts revoke\|rotate` | `-host`（必填，缺省退出 `2`） | `POST /admin/v1/hosts/<id>/revoke\|rotate` | 直接更新 `auth.json`，无法断开已建立的 WebSocket（[`internal/mcphub/hub_runner.go:721-760`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L721-L760)） |
| `tokens create` | `-label`（`"ai-client"`）、`-account`、`-scope`（`"remote_ai"`）、`-allow-computer`、`-allowed-hosts`、`-ttl`（`0`） | `POST /admin/v1/tokens` | 以 `allowLocalMCP=false` 写入 `tokens.json`，运行中实例的内存存储不会感知（[`internal/mcphub/hub_runner.go:762-825`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L762-L825)） |
| `tokens list\|revoke` | `revoke` 需 `-id`（缺省退出 `2`） | `GET /admin/v1/tokens`、`POST /admin/v1/tokens/<id>/revoke` | 读/改 `tokens.json`（[`internal/mcphub/hub_runner.go:826-876`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L826-L876)） |
| `doctor` | 仅共用管理参数 | `GET /admin/v1/doctor` | 仅只读打开 `auth.json`/`tokens.json`/`hub-id`，返回 `Status: "offline"` 且 `SchemaProfile` 固定 `"universal"`（[`internal/mcphub/hub_runner.go:878-918`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L878-L918)） |

实现中需注意的细节：
- `hosts` 与 `tokens` 的路径/查询参数拼接（`?account_id=`、`/hosts/<id>/...`、`/tokens/<id>/revoke`）未做 URL 转义（[`internal/mcphub/hub_runner.go:692-694`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L692-L694)、[`internal/mcphub/hub_runner.go:728`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L728)、[`internal/mcphub/hub_runner.go:851`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L851)）。
- `enroll create` 与 `tokens create` 走 Admin API 时以 `int(ttl.Seconds())` 传递 TTL，小于 1 秒的部分会被截断。
- Admin API 的服务端鉴权与接口契约详见 `universal-mcp-hub/auth-tokens-and-admin`。

## 验证覆盖

`TestStartSplitHubAndCLICommands` 验证了以下端到端路径（[`internal/mcphub/hub_runner_test.go:11-106`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner_test.go#L11-L106)）：
- `StartSplitHub` 拒绝无保护的 `0.0.0.0:8090` 主监听及非回环 `0.0.0.0:8091` 管理监听。
- 启动后 `RunCLIWithIO` 可经 `<state-dir>/admin-url` 与 `admin-token` 自动发现运行中实例。
- `enroll create` 返回 `enr_` 前缀注册码与匹配 `HubID`；`tokens create` 返回 `cbk_` 令牌且立即被运行中实例的 `hub.Tokens.VerifyToken` 认可。
- `doctor` 在线返回 `status="ok"` 与 `active_tokens=1`；`tokens revoke` 后内存态校验立即失效。
