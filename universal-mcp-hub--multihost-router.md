# 多机路由与工具提供者抽象

> 定义 ToolProvider、HostInfo、HostCapabilities 与四个路由哨兵错误，以 LocalProvider（Unix socket 双通道隔离与 10s 目录缓存）和 MultiHostRouter（host_list 聚合、可选 host 注入/剥离、fail-closed 路由、单机锁定与 local_mcp 本机隔离）统一封装 Embedded 与 Split 后端。修改工具目录聚合、本机拨号通道或跨机路由策略前应先阅读本文。

## 职责与统一抽象

`internal/mcphub/provider.go` 将单机 Embedded 与多机 Split（或 Embedded-with-Peers）后端统一抽象为 `ToolProvider` 接口，供上层 HTTP MCP 服务无差别调用（[`internal/mcphub/provider.go:22-56`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/provider.go#L22-L56)）：

- **哨兵错误**：`ErrHostNotFound`、`ErrHostOffline`、`ErrHostForbidden`、`ErrHostAmbiguous`，用于路由决策的 fail-closed 错误分类（[`internal/mcphub/provider.go:11-20`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/provider.go#L11-L20)）。
- **主机元数据**：`HostInfo` 承载无密钥的主机视图（`HostID`、`Name`、`OS`、`Arch`、`DaemonVersion`、`AccountID`、`Online`、`IsLocal`、`IsDefault`、`ConnectedAt`、`LastSeen`、`ToolCount` 与 `Capabilities`），不暴露任何设备凭据（[`internal/mcphub/provider.go:22-56`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/provider.go#L22-L56)）。
- **能力摘要**：`SummarizeCapabilities` 基于净化后的工具列表推导四项布尔标志（[`internal/mcphub/provider.go:58-78`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/provider.go#L58-L78)）：
  - `Files`：`read`、`write`、`edit`、`apply_edits`、`batch_search`、`read_batch`、`quick_outline`、`project_read`
  - `Shell`：`bash`、`run_checks`、`shell_wait`、`shell_status`、`shell_cancel`
  - `Browser`：`browser_start`、`browser_navigate`、`browser_status`
  - `Computer`：`computer_start`、`computer_observe`、`computer_action`
- **接口契约**：`ToolProvider` 暴露 `IsMultiHost`、`ListHosts`、`ListTools`、`CallTool`、`OnCatalogChanged` 与 `Close` 六个方法，通过 `AuthIdentity` 与可选 `fixedHostID` 统一表达租户、通道与单机锁定语义（[`internal/mcphub/provider.go:22-56`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/provider.go#L22-L56)）。

```mermaid
flowchart LR
    Srv["HTTP MCP Server"] --> Router["MultiHostRouter (ToolProvider)"]
    Router -->|"Local (isLocalHost)"| LP["LocalProvider"]
    Router -->|"Remote (非 local_mcp)"| Reg["HostRegistry"]
    LP -->|"ScopeChannelLocalMCP (无 Authorization)"| LSock["mcp.sock (localSession / localCatalog)"]
    LP -->|"ScopeChannelRemoteAI (Bearer EmbeddedHubToken)"| RSock["mcp.sock (remoteSession / remoteCatalog)"]
    Router -->|"SanitizeTool / SanitizeResult"| Compat["compat 过滤与净化"]
    LP -->|"SanitizeTool / SanitizeResult"| Compat
```

## LocalProvider：Unix Socket 双通道与目录缓存

`LocalProvider` 面向 Embedded 模式，通过 Unix socket 拨号本地 `codebridged` 并实现 `ToolProvider`（`IsMultiHost()` 恒为 `false`，`OnCatalogChanged` 为空操作）（[`internal/mcphub/local_provider.go:22-64`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L22-L64)、[`internal/mcphub/local_provider.go:122-157`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L122-L157)、[`internal/mcphub/local_provider.go:214-251`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L214-L251)）。

- **装配与默认值**：`NewLocalProvider` 校验非空 `SocketPath`，将 `ConnectTimeout` 默认为 `10s`、`CallTimeout` 默认为 `2m`、`CatalogCacheTTL` 默认为 `10s`（设为 `< 0` 可禁用缓存），解析 `SchemaProfile`；`AccountID` 缺省为 `authstore.DefaultAccount`，`HostName` 取 `os.Hostname()`（失败回退 `"local-host"`），`HostID` 经 `NormalizeHostID` 归一化为仅含 `[a-z0-9-]`、最长 48 字符且回退 `"host-local"` 的标识符（[`internal/mcphub/local_provider.go:66-120`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L66-L120)、[`internal/mcphub/local_provider.go:407-462`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L407-L462)）。底层 `http.Transport` 固定拨号 `("unix", cfg.SocketPath)`，禁用压缩，`MaxIdleConns` 与 `MaxIdleConnsPerHost` 均为 `8`。
- **双通道严格隔离**：依据 `ScopeChannelLocalMCP`（`"local_mcp"`）与 `ScopeChannelRemoteAI`（`"remote_ai"`）（[`internal/mcphub/tokens.go:25-34`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/tokens.go#L25-L34)），`LocalProvider` 维护彼此独立的 `localSession`/`remoteSession` 与 `localCatalog`/`remoteCatalog`（[`internal/mcphub/local_provider.go:22-64`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L22-L64)）。`getSession` 通过 `mcp.StreamableClientTransport` 连接 `http://localhost/mcp`（`DisableStandaloneSSE: true`、`MaxRetries: -1`），并在并发建链时关闭落选会话以保证每通道单会话（[`internal/mcphub/local_provider.go:301-368`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L301-L368)）：
  - `ScopeChannelLocalMCP`：`localIngressTransport.RoundTrip` 不设置 `Authorization` 头。
  - `ScopeChannelRemoteAI`（及非 `local_mcp` 分支）：要求非空 `EmbeddedHubToken`，否则直接报错拒绝建链；`RoundTrip` 注入 `Authorization: Bearer <EmbeddedHubToken>`。
  - 两通道均在上下文携带调用方名称时透传 `HeaderClientName`（`X-CodeBridge-Client-Name`）（[`internal/mcphub/auth.go:149-152`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L149-L152)、[`internal/mcphub/local_provider.go:370-405`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L370-L405)）。
- **工具目录缓存与分页**：`listUpstream` 按通道读取默认 10 秒 TTL 的缓存，仅当 `ttl > 0` 且工具列表非空时命中/写入（[`internal/mcphub/local_provider.go:253-299`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L253-L299)）。`collectAllTools` 最多翻页 32 次，超限报错；错误文案经 `sanitizeSocketErr` 将真实 `socketPath` 替换为 `<mcp-socket>`（[`internal/mcphub/local_provider.go:407-462`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L407-L462)）。
- **读重试与写禁重试**：`listUpstream` 在只读拉取失败且 `ctx.Err() == nil` 时调用 `resetSession`（同步清空对应通道会话与目录缓存）并重连一次（[`internal/mcphub/local_provider.go:253-299`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L253-L299)、[`internal/mcphub/local_provider.go:370-405`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L370-L405)）。`CallTool` 绝不自动重试 `tools/call`，避免重放有副作用的操作；若失败且未超时则重置会话（[`internal/mcphub/local_provider.go:159-212`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L159-L212)）。

## MultiHostRouter：聚合、注入与 Fail-Closed 路由

`MultiHostRouter` 组合可选的 `Local *LocalProvider` 与 `Registry *HostRegistry`，默认 `SchemaProfile` 为 `compat.ProfileUniversal`、`CallTimeout` 为 `2m`；`IsMultiHost()` 仅在 `Registry != nil` 时为 `true`，`Close()` 仅关闭 `Local`（`Registry` 生命周期归上层 runner/daemon 所有）（[`internal/mcphub/router.go:17-69`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L17-L69)）。

### 主机发现与 `host_list` 聚合

`ListHosts` 合并本机（若有）与远端注册表主机，按 `HostID` 去重并过滤 `id.AllowsHost(h.HostID)`（[`internal/mcphub/auth.go:105-130`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L105-L130)、[`internal/mcphub/router.go:71-128`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L71-L128)）。当未显式配置 `DefaultHostID` 且可见在线主机恰好为 1 台时自动标记 `IsDefault = true`；结果按 `IsLocal` 优先、再按 `HostID` 字典序排列。

`handleHostList` 返回经 `compat.SanitizeResult` 净化的 `StructuredContent`，字段为 `hosts`、`online_count` 与 `default_host_id`（[`internal/mcphub/router.go:285-308`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L285-L308)）。

### 并集工具 Schema、可选 `host` 注入与剥离

- **单机锁定模式（`fixedHostID != ""`）**：`ListTools` 校验 `id.AllowsHost(fixedHostID)` 后仅返回该主机净化后的工具列表，不暴露 `host_list`，也不注入 `host` 参数（[`internal/mcphub/router.go:130-206`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L130-L206)）。
- **多机并集模式（`fixedHostID == ""`）**：仅当 `injectHost := r.cfg.Registry != nil && id.ScopeChannel != ScopeChannelLocalMCP` 为真时，前置内置 `host_list` 工具定义，并通过 `injectHostParameter`（经 JSON 往返的 `cloneSchemaMap` 与 `maps.Clone(props)` 深拷贝）向各工具 `InputSchema.properties` 注入可选字符串参数 `host`（[`internal/mcphub/router.go:130-206`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L130-L206)、[`internal/mcphub/router.go:391-466`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L391-L466)）。内置 `host_list` 定义显式声明 `Annotations`：`ReadOnlyHint: true`、`DestructiveHint: false`、`IdempotentHint: true`、`OpenWorldHint: false`（只读、非破坏、幂等、封闭世界）（[`internal/mcphub/router.go:410-425`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L410-L425)）。同名工具按“先本机、后远端在线可见主机”保留首次出现的定义，最终按工具名排序。
- **转发前剥离与能力预检**：`CallTool` 读取并校验可选 `args["host"]`（非字符串直接报错），在 `resolveTargetHost` 锁定目标后调用 `stripHostArg` 删除 `"host"` 键，确保目标 `codebridged` 收到原始参数（[`internal/mcphub/router.go:208-283`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L208-L283)、[`internal/mcphub/router.go:468-491`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L468-L491)）。转发远端前先调用 `Registry.HostSupportsTool` 预检，不支持时立即报错而不转发；本机分支则通过 `Local.ListTools` 执行同样检查。

### 确定性 Fail-Closed 路由决策

`resolveTargetHost` 按以下三级优先级解析目标主机（[`internal/mcphub/router.go:310-389`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L310-L389)）：

1. **`/hosts/{host_id}/mcp` 锁定语义（`fixedHostID != ""`）**：先校验 `id.AllowsHost(fixedHostID)`，否则返回 `ErrHostForbidden`；若同时传入不匹配的 `host` 参数（大小写无关比较）返回 `ErrHostForbidden`；在 `visible` 列表中命中但离线返回 `ErrHostOffline`，未命中返回 `ErrHostNotFound`。此外 `CallTool` 禁止在单机锁定路径调用 `host_list`（[`internal/mcphub/router.go:208-283`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L208-L283)）。
2. **显式指定 `host` 参数**：先按 `HostID`（大小写无关）精确匹配，离线则返回 `ErrHostOffline`；未命中时再按显示名 `Name`（大小写无关）匹配，唯一匹配可用（离线仍报 `ErrHostOffline`），多重匹配返回 `ErrHostAmbiguous`，均未命中返回 `ErrHostNotFound`。
3. **省略 `host` 参数**：0 台在线返回 `ErrHostOffline`（含 `no_online_hosts` 提示）；恰好 1 台在线时自动路由；多台在线但 `DefaultHostID` 在线时路由到默认主机；否则返回 `ErrHostAmbiguous`，绝不猜测目标。

### `local_mcp` 仅限本机隔离不变量

当 `id.ScopeChannel == ScopeChannelLocalMCP` 时，`MultiHostRouter` 在四个入口共同强制本机隔离（[`internal/mcphub/router.go:71-128`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L71-L128)、[`internal/mcphub/router.go:130-206`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L130-L206)、[`internal/mcphub/router.go:208-283`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L208-L283)）：

- `ListHosts` 跳过 `r.cfg.Registry`，永不暴露远端主机。
- `ListTools` 在 `fixedHostID` 指向非本机时直接返回 `ErrHostForbidden`，在并集模式下将 `injectHost` 置为 `false`（隐藏 `host_list` 且不注入 `host`）。
- `CallTool` 在纯远端配置（`Registry != nil && Local == nil`）下拒绝 `host_list`（`ErrHostForbidden`），并在远端转发分支前再次拦截返回 `ErrHostForbidden`。

## 交互测试与已知边界陷阱

`TestMultiHostRouterRoutingIsolationAndFailClosedAmbiguity` 覆盖了多租户 `host_list` 隔离、并集 `host` 注入与剥离、`host_list` 显式只读/幂等/非破坏/封闭世界注解断言、双机在线省略 `host` 返回 `ErrHostAmbiguous`、按大小写无关显示名路由、跨主机不支持工具预检拦截、跨租户拒绝、`/hosts/{host_id}/mcp` 冲突拒绝与隐藏 `host_list`、掉线剩单机后自动路由，以及 `local_mcp` 零可见远端主机与禁止远端调用（[`internal/mcphub/router_test.go:93-160`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router_test.go#L93-L160)、[`internal/mcphub/router_test.go:162-214`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router_test.go#L162-L214)）。

维护与扩展本模块时需注意以下实现细节：

- **大小写匹配不一致**：`AuthIdentity.AllowsHost` 对 `AllowedHosts` 做精确字符串比较（区分大小写）（[`internal/mcphub/auth.go:105-130`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/auth.go#L105-L130)），而 `LocalProvider.checkAccess` 与 `MultiHostRouter.resolveTargetHost` 对 `fixedHostID`/`requestedHost` 使用 `strings.EqualFold`（[`internal/mcphub/local_provider.go:214-251`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L214-L251)、[`internal/mcphub/router.go:310-389`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L310-L389)）。
- **工具自有 `host` 字段冲突**：`injectHostParameter` 若发现 `props["host"]` 已存在会保留原 Schema（[`internal/mcphub/router.go:427-466`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L427-L466)），但 `CallTool` 仍会无条件将 `args["host"]` 当作目标主机参数解析并在 `stripHostArg` 中剥离（[`internal/mcphub/router.go:208-283`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L208-L283)、[`internal/mcphub/router.go:468-491`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L468-L491)）。
- **错误形态与静默降级**：
  - 未通过 `compat.IsUniversalAllowedTool` 校验时，`LocalProvider.CallTool` 返回 `IsError: true` 的 MCP 结果（`err == nil`）（[`internal/mcphub/local_provider.go:159-212`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L159-L212)），而 `MultiHostRouter.CallTool` 直接返回 Go `error`（[`internal/mcphub/router.go:208-283`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L208-L283)）。
  - `local_mcp` 调用远端 `fixedHostID` 时，`ListTools` 返回 `ErrHostForbidden`（[`internal/mcphub/router.go:130-206`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L130-L206)），而 `CallTool` 因 `resolveTargetHost` 先检索已排除远端的 `visible` 列表而返回 `ErrHostNotFound`（[`internal/mcphub/router.go:310-389`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L310-L389)）。
  - `LocalProvider.ListHosts` 忽略 `p.ListTools` 错误，本机 daemon 不可达时仍可能返回 `Online: true` 且 `ToolCount: 0`（[`internal/mcphub/local_provider.go:122-157`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/local_provider.go#L122-L157)）；`MultiHostRouter.CallTool` 在本机预检中若 `Local.ListTools` 出错也会跳过预检继续调用 `Local.CallTool`（[`internal/mcphub/router.go:208-283`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/router.go#L208-L283)）。
