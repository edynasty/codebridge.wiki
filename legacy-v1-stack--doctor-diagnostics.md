# 端到端连通性与配置诊断

> 介绍传统 V1 自托管架构诊断工具 codebridge-doctor 的 CLI 参数、环境变量与退出码语义， 逐阶段拆解 internal/doctor/check.go 的巡检流水线（/healthz、OAuth 受保护资源与授权服务器元数据、 /mcp 401 Bearer 挑战、公网 /admin 404 阻断、携带 Access Token 的认证 MCP 冒烟与工具 OutputSchema 合规检查，以及内网 /admin/devices 在线态核验），用于排查自托管部署、反向代理与 OAuth 配置故障。

## 工具定位与命令行参数

`codebridge-doctor` 是传统 V1 自托管栈（见 `legacy-v1-stack`）的只读连通性与安全基线诊断 CLI，入口位于 [`cmd/doctor/main.go:15-69`](https://github.com/edynasty/codebridge/blob/main/cmd/doctor/main.go#L15-L69)，核心巡检逻辑位于 [`internal/doctor/check.go:16-56`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L16-L56)。部署或变更 Manager、反向代理、外部 IdP / 内置授权服务器或远端 Client 隧道后，可用该工具按固定流水线验证端到端配置。

| 参数 / 环境变量 | 对应 `doctor.Options` 字段 | 默认值 | 用途与约束 |
|---|---|---|---|
| `--url` / `CODEBRIDGE_PUBLIC_URL` | `PublicURL` | 环境变量回退 | 公网 Manager Origin（如 `https://codebridge.example.com`），不得包含路径、查询串或片段 |
| `--admin-url` | `AdminURL` | `""` | 可选，内网或回环地址 Manager Origin，用于拉取 `/admin/devices` |
| `--admin-token` / `CODEBRIDGE_ADMIN_TOKEN` | `AdminToken` | 环境变量回退 | Admin Bearer Token；设置了 `--admin-url` 时必填，CLI 提示优先使用环境变量 |
| `CODEBRIDGE_ACCESS_TOKEN`（仅环境变量） | `AccessToken` | `""` | **无对应 CLI flag**；非空时触发认证 MCP 冒烟测试与工具 OutputSchema 校验 |
| `--device-id` | `DeviceID` | `""` | 可选，校验指定已注册设备在 MCP 侧可见性及 `/admin/devices` 在线状态 |
| `--workspace` | `Workspace` | `""` | 可选，触发工作区级 MCP `list` 往返测试；必须与 `--device-id` 同时提供 |
| `--timeout` | `Timeout` | `10s` | 单次 HTTP 请求超时；`doctor.Run` 对 `<=0` 同样回退为 `10s` |
| `--no-oauth` | `ExpectOAuth`（取反） | `false` | 关闭 OAuth 元数据与 `/mcp` 401 `WWW-Authenticate` 挑战强校验，适用于本地或静态 Token 模式 |
| `--no-admin-block-check` | `ExpectAdminBlock`（取反） | `false` | 跳过公网 `/admin/devices` 必须返回 `404` 的阻断检查 |
| `--json` | — | `false` | 输出机器可读 JSON `{"ok": bool, "results": Result[]}` |
| `--version` | — | `false` | 打印构建版本 `version`（默认 `"dev"`）后立即返回，不执行任何巡检 |

**输出与退出码语义**（[`cmd/doctor/main.go:15-69`](https://github.com/edynasty/codebridge/blob/main/cmd/doctor/main.go#L15-L69)、[`internal/doctor/check.go:137-186`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L137-L186)）：

- 文本模式逐条输出 `[PASS] <name> <detail>` 或 `[FAIL] <name> <detail>`（`detail` 非空时名称按 22 列左对齐）。
- JSON 模式输出顶层 `ok` 与 `results` 数组，元素为 `doctor.Result{Name, OK, Detail}`。
- **退出码 `0`**：指定 `--version`，或 `doctor.Run` 汇总所有已执行检查项的 `Result.OK` 均为 `true`。
- **退出码 `1`**：任意一项检查 `OK == false` 时进程调用 `os.Exit(1)`（`flag.Parse()` 遇到非法参数时按 Go 标准库行为退出）。

## 端到端巡检流水线

`doctor.Run` 按固定顺序串联公网基线检查、认证 MCP 冒烟与内网管理面检查（[`internal/doctor/check.go:58-135`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L58-L135)、[`internal/doctor/check.go:137-186`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L137-L186)），除 `PublicURL` 格式非法会立即短路外，其余阶段会继续执行以一次性暴露多个故障点。

```mermaid
flowchart TD
    Start["doctor.Run(ctx, opts)"] --> Norm["normalizeBaseURL(PublicURL)"]
    Norm -- "非法 URL/含路径" --> FailFast["返回 public_url FAIL 并中止"]
    Norm -- "合法 origin" --> Health["GET /healthz -> health"]
    Health --> PRM["GET /.well-known/oauth-protected-resource -> oauth_metadata"]
    PRM -- "ExpectOAuth && 200 合法" --> AS["checkAuthorizationServerMetadata -> authorization_server"]
    PRM -- "其他情况" --> Challenge
    AS --> Challenge["GET /mcp -> mcp_auth_challenge / mcp_reachable"]
    Challenge --> AdminBlk{"ExpectAdminBlock?"}
    AdminBlk -- "是" --> PubAdmin["GET /admin/devices 期望 404 -> public_admin_blocked"]
    AdminBlk -- "否" --> TokenGate
    PubAdmin --> TokenGate{"AccessToken 非空?"}
    TokenGate -- "是" --> Smoke["authenticatedMCPSmoke: ListTools + OutputSchema + list_devices / list_workspaces / list"]
    TokenGate -- "否" --> WsGuard
    Smoke --> WsGuard["校验 Workspace 非空时必须提供 DeviceID"]
    WsGuard --> PrivGate{"AdminURL 非空?"}
    PrivGate -- "是" --> PrivAdmin["Bearer GET adminBase/admin/devices -> admin_devices & device_online"]
    PrivGate -- "否" --> Done["聚合 allOK 返回"]
    PrivAdmin --> Done
```

各阶段判定逻辑如下：

1. **公网 Origin 校验（`public_url`）**：`normalizeBaseURL` 要求必须为 `http` 或 `https`，主机名非空，不含 query/fragment，且路径为空或仅 `"/"`；传入 `https://example.com/mcp` 会直接报错 `"URL must be an origin without a path"`（[`internal/doctor/check.go:536-576`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L536-L576)、[`internal/doctor/check_test.go:14-86`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check_test.go#L14-L86)）。所有原生 HTTP 探测经 `request` 发起，响应体上限 `1 MiB`。
2. **存活探活（`health`）**：无鉴权请求 `GET <base>/healthz`，仅当 HTTP `200` 且响应体去空白后严格等于 `"ok"` 时通过（[`internal/doctor/check.go:58-135`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L58-L135)）。对应 Manager 的 `/healthz` 处理器输出 `200` 与 `"ok\n"`（[`cmd/manager/main.go:200-268`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L268)）。
3. **OAuth 受保护资源与授权服务器元数据（`oauth_metadata`、`authorization_server`）**：
   - 请求 `GET <base>/.well-known/oauth-protected-resource` 并反序列化为 `protectedResourceMetadata`（[`internal/doctor/check.go:16-56`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L16-L56)、[`internal/doctor/check.go:58-135`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L58-L135)）。返回 `200` 时必须满足 `resource != ""` 且 `authorization_servers` 非空；返回非 `200` 或网络错误时，仅在 `--no-oauth` 下记为通过。
   - 当 `ExpectOAuth == true` 且 `oauth_metadata` 通过时，对每个 `issuer` 调用 `checkAuthorizationServerMetadata`；多授权服务器时检查项命名为 `authorization_server_1`、`authorization_server_2` 等（[`internal/doctor/check.go:58-135`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L58-L135)）。
   - `authorizationMetadataCandidates` 依次构造并去重 3 个发现地址（[`internal/doctor/check.go:493-534`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L493-L534)、[`internal/doctor/check_test.go:236-285`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check_test.go#L236-L285)）：RFC 8414 路径插值形式 `/.well-known/oauth-authorization-server<issuer_path>`、`<issuer>/.well-known/oauth-authorization-server`，以及 OIDC 回退 `<issuer>/.well-known/openid-configuration`。
   - 对首个返回 `200` 且 `meta.Issuer`（去除末尾 `/`）与 `issuer` 精确匹配的元数据文档，校验必需字段与能力（[`internal/doctor/check.go:413-491`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L413-L491)）：`authorization_endpoint`、`token_endpoint`、`code_challenge_methods_supported` 包含 `"S256"`（PKCE）、支持 `authorization_code`（或 `grant_types_supported` 为空且 `response_types_supported` 含 `"code"`）、非空 `response_types_supported` 必须含 `"code"`；若授权服务器声明了非空 `scopes_supported`，则必须覆盖受保护资源元数据中的所有 scope。通过时 detail 还会汇总 `refresh`（是否支持 `refresh_token`）与 `dcr`（是否存在 `registration_endpoint`）。
4. **`/mcp` 未认证挑战或可达性（`mcp_auth_challenge` / `mcp_reachable`）**：无鉴权请求 `GET <base>/mcp`（[`internal/doctor/check.go:58-135`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L58-L135)）。开启 OAuth 检查时要求返回 `401 Unauthorized`，且响应头 `WWW-Authenticate` 同时包含 `bearer`（忽略大小写）与 `resource_metadata=`（区分大小写），对应 Manager 挂载的 `mcpauth.RequireBearerToken`（[`cmd/manager/main.go:200-268`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L268)）。指定 `--no-oauth` 时改检 `mcp_reachable`，只要状态码不是 `404` 即视为可达。
5. **公网 `/admin` 阻断校验（`public_admin_blocked`）**：未指定 `--no-admin-block-check` 时，无鉴权请求 `GET <base>/admin/devices`，**严格要求返回 `404`**（[`internal/doctor/check.go:58-135`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L58-L135)）。Manager 在同一 HTTP mux 挂载 `/admin/`（[`cmd/manager/main.go:200-268`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L268)）：仅当 `CODEBRIDGE_ADMIN_TOKEN` 为空时 `AdminHandler.ServeHTTP` 才直接返回 `404`，否则对未认证 `/admin/devices` 返回 `401` 且开放静态 `/admin/ui`（[`internal/manager/admin_handler.go:36-69`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_handler.go#L36-L69)）。因此生产部署必须由反向代理对公网 `/admin/*` 返回 `404`。
6. **参数组合守卫与认证 MCP 冒烟**：`CODEBRIDGE_ACCESS_TOKEN` 非空时调用 `authenticatedMCPSmoke`；若指定了 `--workspace` 但未指定 `--device-id`，无论是否携带 Token 都会追加失败项 `mcp_workspace`（`"--workspace requires --device-id"`）（[`internal/doctor/check.go:58-135`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L58-L135)）。
7. **内网 Admin API 与设备在线核验（`admin_url`、`admin_auth`、`admin_devices`、`device_online`）**：当 `--admin-url` 非空时，依次校验 `normalizeBaseURL(AdminURL)`、确认 `AdminToken` 非空、携带 `Authorization: Bearer <AdminToken>` 请求 `GET <adminBase>/admin/devices` 并解码 `[]adminDevice`（[`internal/doctor/check.go:137-186`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L137-L186)）。服务端 `AdminHandler.listDevices` 汇总 `authstore` 中的已注册设备并用 `Registry.List()` 填充 `online` 字段（[`internal/manager/admin_handler.go:105-128`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_handler.go#L105-L128)）。若同时指定 `--device-id`，则进一步断言该设备存在且 `online == true`（[`internal/doctor/check.go:137-186`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L137-L186)）。

## 认证 MCP 冒烟调用与 OutputSchema 合规检查

当 `CODEBRIDGE_ACCESS_TOKEN` 非空时，`authenticatedMCPSmoke` 以 `2 * timeout` 作为整段冒烟总超时、`timeout` 作为底层 HTTP 客户端单次超时，通过自定义 `bearerTransport`（克隆请求并注入 `Authorization: Bearer <token>`）与 `mcp.StreamableClientTransport` 连接 `<base>/mcp`（[`internal/doctor/check.go:206-283`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L206-L283)、[`internal/doctor/check.go:384-411`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L384-L411)）。Manager 端以 `Stateless: true` 的 `mcp.NewStreamableHTTPHandler` 提供 SSE 流式响应，并按请求中的已校验 OAuth Subject 解析账户工具面（[`cmd/manager/main.go:137-184`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L137-L184)）。

冒烟分为三层递增验证：

1. **会话、工具契约与 `list_devices`（`mcp_authenticated`）**（[`internal/doctor/check.go:206-283`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L206-L283)）：
   - 调用 `session.ListTools` 获取全量已发布工具。
   - 执行 **`checkToolOutputSchemas`**（[`internal/doctor/check.go:188-204`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L188-L204)、[`internal/doctor/check_test.go:301-318`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check_test.go#L301-L318)）：逐个检查 `tool.OutputSchema` 必须能断言为 `map[string]any` 且 `schema["type"] == "object"`。代码注释明确说明了原因：ChatGPT 构建工具命名空间时依赖输出 Schema，缺失 Schema 会退化为自由文本，而非 `object` 类型无法描述 MCP 规范要求为 JSON Object 的 `structuredContent`。
   - 断言工具列表包含 `list_devices`，随后调用 `CallTool("list_devices")`，拒绝 RPC 错误、`IsError == true` 或 JSON 解析失败（`decodeToolJSON` 要求首个内容块为 `*mcp.TextContent` 且文本为合法 JSON，[`internal/doctor/check.go:384-411`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L384-L411)）。
2. **设备归属与工作区脱敏检查（`mcp_device`）**（[`internal/doctor/check.go:280-327`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L280-L327)，需 `--device-id`）：
   - 确认 `--device-id` 出现在 `list_devices` 返回列表中。
   - 调用 `list_workspaces(device_id)` 并解码返回的工作区数组。
   - **安全不变量校验**：若任意工作区对象包含非空 `path` 字段，立即失败并报错 `"workspace response exposed a physical path"`，防止客户端宿主机绝对路径泄露给模型。
3. **端到端工作区文件列表往返（`mcp_workspace`）**（[`internal/doctor/check.go:328-382`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L328-L382)，需同时提供 `--device-id` 与 `--workspace`）：
   - 确认目标 `--workspace` 在 `list_workspaces` 列表中。
   - 调用 `list(device_id, workspace, path=".")` 穿透 Manager → gRPC Client → 目标工作区目录。
   - 校验返回的每个目录项均包含非空 `name` 与 `type`。

## 常见故障排查矩阵

| 失败项与典型症状 | 常见成因 | 诊断依据 | 修复方向 |
|---|---|---|---|
| `public_url` FAIL: `URL must be an origin without a path` | `--url` 或 `CODEBRIDGE_PUBLIC_URL` 误填了 `/mcp` 后缀或查询串 | `normalizeBaseURL` 仅接受纯 Origin（[`internal/doctor/check.go:536-576`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L536-L576)）；Manager 启动同样在 `validatePublicURL` 拒绝带路径地址（[`cmd/manager/main.go:407-448`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L407-L448)） | 改为纯 Origin（如 `https://codebridge.example.com`） |
| `health` FAIL: 非 `200` 或 `HTTP 200` 但内容不匹配 | 反向代理未转发 `/healthz`、上游 Manager 未启动、或代理返回了自定义健康页 | 要求 `GET /healthz` 返回 `200` 且正文为 `ok`（[`internal/doctor/check.go:58-135`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L58-L135)、[`cmd/manager/main.go:200-268`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L268)） | 检查代理路由与 Manager 容器监听端口 `CODEBRIDGE_ADDR`（默认 `:8080`） |
| `oauth_metadata` FAIL: `HTTP 404` | Manager 未启用 OAuth（仅静态 Token 或无鉴权模式），或代理未转发 `/.well-known/oauth-protected-resource` | Manager 仅在 `loadOAuthConfig` 返回非空时挂载该端点（[`cmd/manager/main.go:200-268`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L268)、[`cmd/manager/main.go:294-342`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L294-L342)） | 生产环境补齐 `CODEBRIDGE_PUBLIC_URL` +（内置 AS 密码/用户 或 外部 `CODEBRIDGE_OAUTH_ISSUER`/`JWKS_URL`）；开发模式对 doctor 加 `--no-oauth` |
| `authorization_server` FAIL: `issuer mismatch` 或 `missing=PKCE S256,scope:...` | 外部 IdP 发现文档中 `issuer` 与 `CODEBRIDGE_OAUTH_ISSUER` 尾斜杠外不一致、未开启 PKCE `S256`、`scopes_supported` 缺少 `CODEBRIDGE_OAUTH_SCOPE`（默认 `codebridge.read`），或内置 AS 路径未透传 | `checkAuthorizationServerMetadata` 会打印命中的元数据 URL 及 `missing=...` 列表（[`internal/doctor/check.go:413-491`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L413-L491)、[`cmd/manager/main.go:80-114`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L80-L114)） | 对齐 IdP issuer 与 scope 配置；若使用内置 AS，确保反代透传 `/.well-known/oauth-authorization-server`、`/jwks.json`、`/authorize`、`/token`、`/register` 且公网使用 HTTPS |
| `mcp_auth_challenge` FAIL: `HTTP 401;` 缺少 `resource_metadata=` 或返回 `200`/`404` | 处于静态 Token 模式（`optionalBearer` 不下发 `WWW-Authenticate`，[`cmd/manager/main.go:459-493`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L459-L493)），或反代剥离了 `WWW-Authenticate` 响应头 / 未路由 `/mcp` | 对比 `detail` 中的状态码与响应头原文（[`internal/doctor/check.go:58-135`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L58-L135)） | 确认 Manager 已进入 OAuth 模式而非 `CODEBRIDGE_MCP_TOKEN` 模式；配置反代保留上游 `WWW-Authenticate` 响应头 |
| `public_admin_blocked` FAIL: `HTTP 401` 或 `HTTP 403` | 反代将公网 `/admin/*` 透传给了开启 `CODEBRIDGE_ADMIN_TOKEN` 的 Manager（触发 `401`），或反代拦截规则返回了 `403` | `doctor.Run` 严格断言公网 `/admin/devices` 返回 `404`（[`internal/doctor/check.go:58-135`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L58-L135)、[`internal/manager/admin_handler.go:36-69`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_handler.go#L36-L69)） | 在公网反向代理显式对 `/admin/` 返回 `404`（参考 `deployment-and-plugins/self-hosted-deployment`），内网排障改用 `--admin-url http://127.0.0.1:8080` |
| `mcp_authenticated` FAIL: `does not declare an output schema` / `want object` | 自定义或新增 MCP 工具未声明 JSON Object `OutputSchema` | `checkToolOutputSchemas` 直接报告违规工具名（[`internal/doctor/check.go:188-204`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check.go#L188-L204)） | 为该工具声明 `{"type": "object", ...}` 输出 Schema，并用单元测试回归验证 |
| `mcp_authenticated` FAIL: `401`/`413`/`429` 或连接超时 | Access Token 过期/受众（`CODEBRIDGE_OAUTH_RESOURCE`）或 `CODEBRIDGE_OAUTH_ALLOWED_SUBJECTS` 不匹配；请求触发 `limitMCP` 限流（`429`）或反代缓冲 SSE 流 | 检查 Manager 日志中的 `request_id` 与 OAuth 验证/限流参数（[`cmd/manager/main.go:200-268`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L200-L268)、[`cmd/manager/main.go:459-493`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L459-L493)） | 重新签发合法 Token；核对 `CODEBRIDGE_OAUTH_RESOURCE` 与 `ALLOWED_SUBJECTS`；关闭反代对 `/mcp` 的响应缓冲 |
| `device_online` PASS 但 `mcp_device` FAIL: `device "..." is not listed by MCP` | 设备实际在线，但 Token 的 OAuth `sub` 解析出的账户与设备注册时的 `account_id` 不一致 | `admin/devices` 列出全局设备（含 `account_id`），而 MCP 工具按 `AccountFromRequest` + `CODEBRIDGE_OAUTH_ACCOUNT_MAP` 过滤账户（[`cmd/manager/main.go:137-184`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L137-L184)、[`internal/manager/admin_handler.go:105-128`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_handler.go#L105-L128)） | 通过 `CODEBRIDGE_OAUTH_ACCOUNT_MAP` 将该 `sub` 绑定到设备所属 `account_id`，或以对应账户重新注册设备 |
| `admin_devices` FAIL: `HTTP 404` 或 `401`；`device_online` FAIL: `offline` / `not found` | `404` 表示 Manager 未设置 `CODEBRIDGE_ADMIN_TOKEN`；`401` 表示 Token 不匹配；`offline` 表示 Client 未连上 Manager 的 gRPC 端口（`CODEBRIDGE_GRPC_ADDR`，默认 `:8081`） | 结合 `AdminHandler.ServeHTTP` 鉴权分支与 `listDevices` 的 `Registry.List()` 在线态来源排查（[`internal/manager/admin_handler.go:36-69`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_handler.go#L36-L69)、[`internal/manager/admin_handler.go:105-128`](https://github.com/edynasty/codebridge/blob/main/internal/manager/admin_handler.go#L105-L128)） | 核对 `--admin-token` 与 Manager 环境变量；排查 Client 凭证及反代对 HTTP/2 gRPC（h2c `:8081`）转发与保活配置 |

修改诊断逻辑后，可通过 `go test ./internal/doctor/...` 运行完整单元测试套件，覆盖生产全链路、内网 Admin 校验、路径非法 URL 拒绝、RFC 8414 路径插值、Scope 不匹配、认证 MCP 冒烟及 `OutputSchema` 异常用例（[`internal/doctor/check_test.go:14-86`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check_test.go#L14-L86)、[`internal/doctor/check_test.go:236-285`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check_test.go#L236-L285)、[`internal/doctor/check_test.go:301-318`](https://github.com/edynasty/codebridge/blob/main/internal/doctor/check_test.go#L301-L318)）。
