# 通用多机 MCP Hub 与路由引擎

> 复用 cmd/hub 独立静态入口与 internal/mcphub 核心包支撑 Embedded 与 Split 两种通用 MCP Hub 运行模式；统一提供多传输 HTTP MCP 服务、多机路由与 local_mcp 本机隔离、反向 WebSocket 主机注册中心、Fail-Closed 鉴权、仅限回环 Admin API 与 compat 兼容性净化。修改 Hub CLI、端点装配、路由策略、设备链路或通用工具暴露边界前应先阅读本文。

## 职责与总体架构

`cmd/hub`（二进制 `codebridge-hub`，支持 `CGO_ENABLED=0` 跨平台编译并在链接期通过 `-X main.version=...` 注入版本）与 `internal/mcphub` 共同构成通用多机 MCP Hub（[`cmd/hub/main.go:1-17`](https://github.com/edynasty/codebridge/blob/main/cmd/hub/main.go#L1-L17)）。`main` 直接调用 `mcphub.RunCLI`，与 `codebridged hub` 共享同一核心包：

- **Split 模式**：由 `StartSplitHub` 启动独立服务端，强制 `EmbeddedMode: false` 且 `OpenTokenStore(..., false)` 禁用 `local_mcp`，仅通过 `HostRegistry` 管理远端 PC（[`internal/mcphub/hub_runner.go:235-280`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L235-L280)）。
- **Embedded 模式**：与本机 `codebridged` 共享 `Server`、`RouterConfig` 与 `AuthConfig` 契约，通过可选 `Local *LocalProvider`、`DynamicPublicURL`、`EventsMiddleware` 与 `EmbeddedMode` 接入本机工具目录及可选远端对等主机（[`internal/mcphub/server.go:38-55`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L38-L55)、[`internal/mcphub/router.go:21-35`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L21-L35)、[`internal/mcphub/auth.go:208-228`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L208-L228)）。

```mermaid
flowchart LR
    Client["MCP 客户端 (Streamable HTTP / SSE)"] -->|"Host/Origin 守卫 + Auth"| Server["Server (internal/mcphub/server.go)"]
    CLI["codebridge-hub CLI (RunCLI)"] -->|"Loopback + cba_ Token"| Admin["AdminHandler (127.0.0.1 / ::1)"]
    Server -->|"/.well-known/* /authorize /token"| OAuth["EmbeddedAS / ExternalVerifier"]
    Server --> Router["MultiHostRouter"]
    Router -->|"Local (非 Split)"| Local["LocalProvider (本机 codebridged)"]
    Router -->|"Remote (非 local_mcp)"| Registry["HostRegistry"]
    Registry -->|"/hub/v1/connect (反向 WS)"| Peer["远端 codebridged PC"]
    Registry -->|"过滤远程 UI 工具"| Compat["compat 包"]
    Router -->|"SanitizeTool / SanitizeResult"| Compat
    Admin --> Store["auth.json / tokens.json / hub-id"]
    Registry --> Store
```

## CLI 入口与 Split 编排

`RunCLI` 注册 `os.Interrupt` / `SIGTERM` 上下文后委托 `RunCLIWithIO`，分派 `serve`、`enroll`、`hosts`、`tokens`、`doctor`、`version`（含 `-version`、`--version`、`-v`）与 `help` 子命令；状态目录优先取环境变量 `CODEBRIDGE_HUB_STATE_DIR`，默认 `~/.codebridge-hub`，持久化 `auth.json`、`tokens.json`、`hub-id`、`admin-token` 与运行期 `admin-url`（[`internal/mcphub/hub_runner.go:29-109`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L29-L109)）。各子命令的完整参数与管理面调用细则见 `universal-mcp-hub/hub-cli-and-runner`。

`StartSplitHub` 按序执行：校验 `ServeConfig` 默认值与 `0o700` 状态目录、强制 `-tls-cert`/`-tls-key` 成对配置、调用 `ValidateListenPolicy` 与 `ValidateAdminListenAddr`、解析 `AuthMode`/`SchemaProfile`/`AccountMode`、打开 `authstore.Store` 与禁用了 `local_mcp` 的 `TokenStore`、初始化 `HostRegistry`、调用 `buildSplitOAuth`（启用内置 `authserver.Server` 时要求 `https://` `PublicURL` 并落盘 `as-key.pem`/`as-store.json`，或构造 `oauthresource.Verifier`）、装配 `Authenticator`、`MultiHostRouter` 与挂载 `/hub/v1/connect` 的 `Server`（[`internal/mcphub/hub_runner.go:182-312`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L182-L312)、[`internal/mcphub/hub_runner.go:930-990`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L930-L990)）。主监听若启用 TLS 则强制 `MinVersion: tls.VersionTLS12`；管理面监听启动前通过 `LoadOrCreateAdminToken` 生成 `0o600` 令牌并写入 `admin-url`，`RunningHub.Close` 会移除 `admin-url` 并在 3 秒超时内优雅关闭管理面、主 HTTP、订阅与主机注册表（[`internal/mcphub/hub_runner.go:355-481`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L355-L481)）。`runHubServe` 从 `CODEBRIDGE_HUB_*`、`CODEBRIDGE_OAUTH_*`、`CODEBRIDGE_AS_*` 读取默认旗标，`-admin-listen` 默认 `127.0.0.1:8091`（[`internal/mcphub/hub_runner.go:483-525`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/hub_runner.go#L483-L525)）。

## 统一 HTTP MCP 服务与传输层

`Server` 拒绝空的 `Authenticator` 或 `Provider`，默认会话空闲超时 `DefaultSessionTimeout`（2 小时）、最大并发有状态会话 `DefaultMaxSessions`（256）及请求体上限 `DefaultMaxRequestBodyBytes`（4 MiB）；为使 `HostAndOriginGuardWithDynamic` 统一覆盖直连与反代场景，关闭了 SDK 内置 localhost 保护（[`internal/mcphub/server.go:26-35`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L26-L35)、[`internal/mcphub/server.go:134-182`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L134-L182)）。

`buildHandler` 在单一 `http.ServeMux` 上装配端点并外包 `gzipMiddleware`（[`internal/mcphub/server.go:309-392`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L309-L392)）：

| 路径 | 职责与防护 |
| --- | --- |
| `/healthz` | 无鉴权 `GET`/`HEAD`，仅返回 `status`、`version`、`hub_id`、`multi_host`、`stateless`、`active_sessions` |
| `/.well-known/oauth-protected-resource`（含尾斜杠） | RFC 9728 受保护资源元数据 |
| `/.well-known/oauth-authorization-server`、`/.well-known/openid-configuration`、`/authorize`、`/token`、`/register`、`/jwks.json` | 仅在 `EmbeddedAS != nil` 时挂载内置 OAuth 2.1 AS |
| `/`（精确匹配）与 `/mcp` | 受 `HostAndOriginGuardWithDynamic` 保护的 Streamable HTTP |
| `/sse` 与 `/messages` | 受守卫保护的 Legacy SSE |
| `/hosts/{host_id}/mcp`、`/hosts/{host_id}/sse`、`/hosts/{host_id}/messages` | `handleHostScoped` 单机隔离入口 |
| `ExtraRoutes` | Split 模式在此挂载 `/hub/v1/connect` |

`handleStreamable` 执行 fail-closed 鉴权（未携带凭据但带 `Mcp-Session-Id` 的 `DELETE /mcp` 拆除探测仍返回 401，仅将日志降级为 Debug）、`id.AllowsHost(fixedHostID)`、会话归属核对（`sessionOwner{AccountID, ScopeChannel, FixedHostID}`）与 `MaxSessions` 限流（503 + `Retry-After: 5`）（[`internal/mcphub/server.go:416-548`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L416-L548)）。`ConnectedClients` 按应用与身份维度聚合去重，并将原始 `Mcp-Session-Id` 哈希脱敏为 `sess_` 指纹（[`internal/mcphub/server.go:210-289`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/server.go#L210-L289)）。gzip 与 SSE 流式响应适配细节见 `universal-mcp-hub/mcp-http-server`。

## 多机路由与隔离不变量

`MultiHostRouter` 统一封装本机与远端 `ToolProvider`（[`internal/mcphub/router.go:21-69`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L21-L69)）：

- **`local_mcp` 隔离不变量**：当 `id.ScopeChannel == ScopeChannelLocalMCP` 时，`ListHosts` 不返回任何 `Registry` 远端主机，`ListTools` 拒绝远端 `fixedHostID` 且不注入 `host` 参数，`CallTool` 阻止转发至远端（[`internal/mcphub/router.go:88-98`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L88-L98)、[`internal/mcphub/router.go:134-155`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L134-L155)、[`internal/mcphub/router.go:268-274`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L268-L274)）。
- **`host_list` 与并集 Schema**：非单机锁定且启用多机（非 `local_mcp`）时，`ListTools` 前置内置 `host_list` 并在克隆后的各工具 `InputSchema` 中通过 `injectHostParameter` 注入可选 `host` 字符串参数；单机锁定路径 `/hosts/{host_id}/mcp` 不暴露 `host_list` 也不注入 `host`（[`internal/mcphub/router.go:134-206`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L134-L206)、[`internal/mcphub/router.go:421-445`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L421-L445)）。
- **确定性 Fail-Closed 路由**：`CallTool` 拒绝 `host_list` 在单机路径调用以及未通过 `compat.IsUniversalAllowedTool` 的工具；`resolveTargetHost` 对单机锁定越权返回 `ErrHostForbidden`，按大小写无关的精确 `HostID` 优先、唯一显示名次之匹配，省略 `host` 时仅在唯一在线或 `DefaultHostID` 在线时自动路由，否则返回 `ErrHostOffline`、`ErrHostNotFound` 或 `ErrHostAmbiguous`（[`internal/mcphub/router.go:211-246`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L211-L246)、[`internal/mcphub/router.go:310-389`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L310-L389)）。转发前剥离注入的 `host` 参数并执行目标主机工具支持预检（[`internal/mcphub/router.go:247-282`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L247-L282)）。完整抽象见 `universal-mcp-hub/multihost-router`。

## 反向 WebSocket 注册中心

`HostRegistry` 持久化规范 `hub_id`（`hub_` 前缀、`0o600` 原子替换），在 `/hub/v1/connect` 通过 `UpgradeWebSocket` 承接远端 `codebridged` 连接（[`internal/mcphub/registry.go:114-130`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L114-L130)、[`internal/mcphub/registry.go:186-209`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L186-L209)、[`internal/mcphub/registry.go:645-680`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L645-L680)）。

- **注册与接管**：首帧须在 `defaultRegisterTimeout`（15 秒）内为 `MsgTypeRegister`，支持一次性 `EnrollmentCode`（仅首次在 `MsgTypeRegisterOK` 下发 `DeviceCredential`）或既有凭据验证；`account_id` 始终取自持久化 `AuthStore.DeviceAccount`，拒绝客户端自报（[`internal/mcphub/registry.go:199-263`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L199-L263)）。同一 `host_id` 新连接会关闭并替换旧会话，断开清理仅移除与当前指针匹配的条目（[`internal/mcphub/registry.go:281-294`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L281-L294)、[`internal/mcphub/registry.go:359-367`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L359-L367)）。
- **保活与目录同步**：每 `defaultPingInterval`（20 秒）发送 ping `"cb"`，任何 pong 或入站消息刷新 `defaultDeadTimeout`（45 秒）读超时；`MsgTypeCatalogSync` 过滤 `compat.IsRemoteUIOnlyTool` 后更新工具集合并广播变更（[`internal/mcphub/registry.go:24-30`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L24-L30)、[`internal/mcphub/registry.go:303-358`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L303-L358)、[`internal/mcphub/registry.go:369-388`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L369-L388)）。
- **并发限流与吊销联动**：`CallTool` 依次获取全局信号量（64）与单机信号量（16），透传 `CallerClientNameFromContext` 并在超时或取消时发送 `MsgTypeCancel`；返回结果经 `compat.SanitizeResult` 净化。`RevokeHost` 与 `RotateHost` 在更新 `authstore` 后立即断开在线连接（[`internal/mcphub/registry.go:523-643`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L523-L643)）。协议帧与零依赖 RFC 6455 实现见 `universal-mcp-hub/reverse-ws-registry`。

## 鉴权、安全边界与回环 Admin API

- **Fail-Closed 鉴权**：`AuthMode` 仅允许 `bearer`、`oauth`、`both`，不支持无鉴权监听；`NewAuthenticator` 在缺失 `TokenStore` 或同时缺失 `EmbeddedAS` 与 `ExternalVerifier` 时直接报错（[`internal/mcphub/auth.go:20-39`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L20-L39)、[`internal/mcphub/auth.go:235-256`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L235-L256)）。
- **账户隔离模式**：`AccountModeSingleUser` 仅将显式白名单 subject 映射到 `authstore.DefaultAccount` 并拒绝其余主体；`AccountModeMultiAccount` 支持 `SubjectMap` 覆盖，未映射主体回落为自身 ID 而不塌缩到 `"default"`。未显式指定时，仅当单用户内置 AS 且无外部验证器及映射时默认为 `single_user`，否则默认为 `multi_account`（[`internal/mcphub/auth.go:42-104`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L42-L104)、[`internal/mcphub/auth.go:268-289`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L268-L289)）。下游客户端显示名经 `SanitizeClientName` 清洗并限制为 128 字节后通过 `X-CodeBridge-Client-Name` 透传审计（[`internal/mcphub/auth.go:148-205`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L148-L205)）。
- **回环管理面**：`ValidateAdminListenAddr` 强制 Admin API 仅绑定回环地址（`127.0.0.1`、`::1`、`localhost`）；`LoadOrCreateAdminToken` 以 `0o600` 原子创建 `cba_` 令牌，`NewAdminHandler` 拒绝空令牌并注册 `/admin/v1/enrollments`、`/admin/v1/hosts`、`/admin/v1/hosts/{host_id}/{revoke,rotate}` 与 `/admin/v1/tokens`（另有 `DoctorReport` 结构定义）（[`internal/mcphub/admin.go:20-105`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L20-L105)、[`internal/mcphub/admin.go:107-295`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/admin.go#L107-L295)）。令牌哈希存储、监听策略、`HostAndOriginGuardWithDynamic` 与 `/doctor` 处理详见 `universal-mcp-hub/auth-tokens-and-admin`。

## 兼容性过滤与负载裁剪

`internal/mcphub/compat` 守卫通用 MCP 工具面（[`internal/mcphub/compat/compat.go:11-160`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L11-L160)）：

- **远程 UI 与桌面工具过滤**：`IsRemoteUIOnlyTool` 剔除 `approval_decide`、`approvals_pending`、`events_wait`、`preview_view`/`preview_handoff`/`preview_signal`/`preview_status`/`preview_stop`、前缀为 `phase0_`/`preview_`/`preview.`/`codebridge_app_` 以及 `_meta.ui.visibility` 仅含 `"app"` 的工具；`IsUniversalAllowedTool` 在 `!allowComputer` 时一并拒绝 `computer`、`computer_*`、`computer.*`。
- **Schema 归一化与 `_meta` 清洗**：`SanitizeTool` 按 `SchemaProfile`（默认 `ProfileUniversal`）调用 `NormalizeToolSchema`，在 `ProfileUniversal` 下清空 `OutputSchema`，并删除 `_meta` 中 `ui` 与 `openai/*` 键。
- **冗余 `StructuredContent` 裁剪**：`SanitizeResult` 移除 `codebridge/approval`、`codebridge/preview`、`codebridge/runtime_watch`、`approval_token`、`ui` 与 `openai/*`；当存在 `StructuredContent` 且无非空文本内容时补齐 JSON `TextContent` 回退；当非 JSON 格式化文本达到 512 字节且序列化后的 `StructuredContent` 达到 1024 字节时清空后者，避免双倍负载与重复 token 消耗。Schema 扁平化规则见 `universal-mcp-hub/compat-and-schema`。

## 常见变更陷阱

- 勿在 Split 模式下放宽 `OpenTokenStore(..., false)` 或绕过 `ValidateAdminListenAddr`，否则会破坏 `local_mcp` 本机边界与回环管理面假设。
- 在 `MultiHostRouter.ListTools` 或 `CallTool` 新增工具时，须同步维护 `fixedHostID` 隔离与 `stripHostArg`，避免将注入的 `host` 参数透传给目标 `codebridged`。
- `HostRegistry.servePeerConn` 的会话断开清理必须在持锁状态下比对 `r.online[hostID] == sess`，防止重连顶替后误删新会话。
