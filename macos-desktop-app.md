# macOS 桌面应用与桌面控制引擎

> 原生 macOS 宿主应用 CodeBridge.app（SwiftUI + AppKit）、纯安全原语库 CodeBridgeComputer、诊断工具 codebridge-probe 与签名打包流水线；负责桌面工作台、外部 LaunchAgent 后台服务安装、ScreenCaptureKit 截屏/VideoToolbox 推流、CGEvent 注入与人类接管抢占安全模型。修改 macOS UI、TCC 权限边界、桌面控制状态机或发版签名流程前应先阅读本条目。

## 职责与模块组成

SwiftPM 包 `CodeBridgeMac`（macOS 13+）组织了原生 macOS 宿主适配层与诊断工具（[`desktop/macos/Package.swift:17-84`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L17-L84)）：

- **`CodeBridgeApp`（产物 `CodeBridge`）**：菜单栏与桌面工作台应用，持有 macOS TCC 权限（Screen Recording、Accessibility、Input Monitoring），运行 `ComputerEngine` 与 `DaemonInstaller`。
- **`CodeBridgeComputer`**：无副作用纯安全状态机与输入信任库（`InputTrustModel`、`ComputerSuspensionModel`、`ActionModel`、`HostEnvironmentModel`、`InputClassifier`），不调用抓屏或注入 API。
- **`CodeBridgeNativeProbe` / `codebridge-probe`**：只读权限、签名、锁屏切换与输入监听诊断工具，核心库同时供 CLI 与 `CodeBridgeApp` 复用。
- **`Building/`**：`CodeBridge.app` 装配、硬运行时签名校验、身份检查与旧包清理脚本。

```mermaid
flowchart LR
    subgraph App["CodeBridge.app (Signed TCC Holder)"]
        AD["AppDelegate"]
        MB["MenuBarController"]
        UI["DesktopWorkspaceView / ViewModel"]
        DI["DaemonInstaller / LaunchAgentMerge"]
        HR["HostStateReporter"]
        NRM["NetworkReconnectMonitor"]
        CE["ComputerEngine"]
        SC["ScreenCapture / PreviewStreamer"]
        INJ["CGEventInjector"]
        TAP["TapMonitor"]
    end
    subgraph Pure["CodeBridgeComputer"]
        IT["InputTrustClassifier"]
        SM["ComputerSuspensionModel"]
    end
    subgraph Ext["External LaunchAgent (No Computer TCC)"]
        D["codebridged"]
    end
    AD --> MB
    AD --> UI
    AD --> HR
    AD --> NRM
    AD --> CE
    NRM --> MB
    NRM --> UI
    MB --> UI
    UI --> DI
    DI -- "SecStaticCode + launchctl" --> D
    HR -- "HostIPCSession (role=app)" --> D
    HR <--> CE
    CE --> SC
    CE --> INJ
    CE --> TAP
    CE --> SM
    TAP --> IT
```

## 菜单栏与 NavigationSplitView 工作台架构

### 应用装配与生命周期

`AppDelegate` 维护单一 `ComputerEngine` 作为本地易失控制权仲裁者，将 `HostEnvironmentObserver.shared` 环境切换绑定到 `engine.applyEnvironmentTransition(_:)`。启动依次装配 `UnattendedPowerManager`、`MenuBarController`、`DesktopWorkspaceViewModel` 与主窗口控制器、`CompletionMonitor`、`ApprovalMonitor`、`DotMessageMonitor`、`NetworkReconnectMonitor`（防抖后调用 `DaemonClient.hubReconnect(targets: ["all"], reason:)`）与 `HostStateReporter`（[`desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift:4-141`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift#L4-L141)、[`desktop/macos/Sources/CodeBridgeApp/NetworkReconnectMonitor.swift:10-241`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/NetworkReconnectMonitor.swift#L10-L241)）。

命令行支持 `--snapshot-tunnel-window`、`--phase0b-self-synthetic`、`--phase0b-request-permission`。非 `P27_SYSTEM_QUALIFICATION` 且 `CODEBRIDGE_DISABLE_DAEMON_AUTOSYNC != "1"` 时，启动在后台执行 `DaemonInstaller.shared.reconcileInstalledDaemonIfNeeded()`。退出时 `applicationWillTerminate` 依次停 monitor 与 `UnattendedPowerManager`、关 `hostStateReporter` 触发 EOF、调用 `engine.handleConnectionLoss()` 与 `engine.stopMonitor()`，最后关闭窗口与菜单栏（[`desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift:150-207`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift#L150-L207)）。

### 菜单栏、布局原语与六分区骨架

- **菜单栏**：`MenuBarController` 创建 `NSStatusItem`（`codebridge.status`），提供 `emergencyStop()` 并路由各窗口至主工作台分区；`probeDaemonAndRemoteChannels(inspectChannels:)` 经 `["host", HostIPCCapability.hub]` 探查隧道、Cloudflare 与 Hub 状态判定降级，`refreshConnection()` 在降级且非离线时调度 4.0s `degradedFollowupWork` 跟进轮询；`.accessory` 模式下仍通过 `installEditingMenuIfNeeded()` 保障快捷键可用（[`desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift:171-288`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift#L171-L288)）。
- **工作台与布局原语**：`DesktopWorkspaceView` 采用 `.balanced` `NavigationSplitView`（支持 `⌘1`–`⌘6`），活动桌面会话时工具栏显示“停止控制”；`DesktopSidebarView` 分组呈现六分区、角标、`.connections` 在线圆点及底部守护进程状态栏（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift:19-100`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift#L19-L100)、[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift:150-290`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift#L150-L290)）。`DesignSystem.swift` 提供 `CBWrapLayout`、`CBAdaptiveSplitRow` 及 `CBAdaptiveCanvas` / `CBAdaptiveCanvasModifier`（宽屏居中正文并保持 `ScrollView` 全宽以让滚动条贴右）（[`desktop/macos/Sources/CodeBridgeApp/DesignSystem.swift:124-215`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesignSystem.swift#L124-L215)）。`.overview` 展示通知授权/离线/降级横幅与 MCP KPI 趋势，`.activity` 嵌入 `RecordsRootView`，`.messages` 以 `HSplitView` 组合 `MessagingSidebarSection` 与 `DotMessagesPane`。

### 状态协调器（DesktopWorkspaceViewModel）

`@MainActor` 协调器定义 `ConnectionsChannelTab`（`embeddedHTTP` / `connectedApps` / `remoteHub` / `openaiTunnel` / `localService` / `pluginsSkills`）、`UnifiedConnectedApp`（`.live` / `.authorized` / `.registered`，含 `accountNote`、`displayTitleWithNote`、`liveClient`、`oauthClient`、`isOpenAITunnel`）、`ClientPackageExportKind`（`geminiSkills` / `geminiSkillsDir` / `chatgptUnified` / `chatgptPlugin`）与被动探测的 `MacOSPrivacyPosture`（绝不自动弹窗）（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:54-116`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L54-L116)）。主要状态属性含 `embeddedStatelessInput`（默认 `false`）、`cfProtocolInput`、`cfEdgeIPVersionInput`、`cfProxyURLInput` 及 `cfLatencyProbing`/`cfLatencyResult`/`cfLatencyError`（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:245-293`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L245-L293)）。

- **引导态、URL 推导与统一客户端列表**：`connectionStepDone` 计入运行中 Cloudflare 隧道与已授权 OAuth 客户端，`workspaceStepDone` 计入 `effectiveComputerGrant` 与任意 `live` 授权。`embeddedMCPURL`/`embeddedSSEURL` 优先取运行中 Cloudflare 地址，`oauthDiscoveryURL` 按 `effectiveOAuthIssuerURL` 拼接，`healthzURL(fromBase:)` 推导 `/healthz`。`deduplicatedConnectedClients` 按 `item.id` 聚合重复会话；`unifiedConnectedApps` 合并活跃 HTTP/SSE 会话、OAuth 客户端（按 `oauth_client_id` 或名称匹配，多账号按 Client ID 与 `accountNote` 独立保留；当 `embeddedASActive` 为真（`oauth_issuer` 非空或存在 OAuth 客户端）且活跃会话携带的 `oauth_client_id` 未命中 `oauthByID` 且非 `https://` 前缀时，跳过该已吊销静态/DCR 客户端的陈旧会话，避免重复幽灵条目或模糊匹配到其他客户端）及运行中 OpenAI Tunnel（`channel:openai_tunnel`），按状态与活跃时间排序（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:740-1082`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L740-L1082)）。
- **自适应轮询与跨分区同步**：`windowVisible` 期间由 `reconcileChannelStatusPolling(forceReschedule:)` 在降级或重连时按 `2.5s`、空闲查看 `.overview`/`.connections` 时按 `15.0s` 静默刷新通道，`windowDidClose()` 时停止（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:1182-1230`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L1182-L1230)）。订阅 `preferences.$connectedAppNotes` 并将 `unifiedConnectedApps` 同步为 `recordsViewModel.connectedAppSeeds`，支持按应用/账号跳转 `.activity` 筛选与备注编辑。
- **Token Scope 与插件导出**：`setEmbeddedTokenScope(_:)`/`switchEmbeddedTokenScopeToRemote()` 持久化 `preferences.embeddedTokenScope`；`shouldShowCloudflareRemoteScopeWarning` 仅在 Cloudflare 启用、当前非 `"remote_ai"` 且无 `has_remote_token`/`oauth_enabled` 时为真；`shouldShowCloudflareBICTip` 在手动关闭或已有远端/OAuth 客户端后隐藏 403 (1010) 提示（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:1407-1472`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L1407-L1472)）。导出侧经 `normalizePublicURLInput(_:)`、`resolvedExportMCPURL` 与 `resolvedGeminiSkillFolderPath(selectedDir:)` 准备目标，`.geminiSkillsDir` 用 `NSOpenPanel` 选目录，其余用 `NSSavePanel`（`.chatgptPlugin` 强制要求 `https://` endpoint），调用 `DaemonClient.hubExportPackage(_:)` 生成技能目录/归档或插件包（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:2089-2307`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L2089-L2307)）。
- **Embedded Hub 与 OAuth 管理**：`refreshEmbeddedHub(silent:)` 在 `!embeddedFormDirty` 时同步 `embeddedStatelessInput`（与 `status.stateless` 对齐）、`hookBaseURL` 与 OAuth 态；`applyEmbeddedHubConfiguration(fromOAuthCard:)` 在启用 OAuth 时校验密码（除非 `oauth_has_password == true`），按 `authMode` `"both"`/`"bearer"` 与 `stateless: embeddedStatelessInput` 下发配置，成功后回写 `embeddedStatelessInput = status.stateless`。同区间涵盖 `createOAuthStaticClient()`、OAuth/本地账号备注编辑 `updateConnectedAppNote(_:note:name:)`、一次性凭据与 Token 清理、OAuth 客户端吊销 `deleteOAuthClient(_:)` 及持久化 scope 的 `rotateEmbeddedLocalToken()`（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:2311-2653`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L2311-L2653)）。
- **Cloudflare 传输、代理与延迟测速**：`refreshCloudflareTunnel(silent:)` 在 `!cfFormDirty` 时同步 `cfProtocolInput`、`cfEdgeIPVersionInput` 与 `cfProxyURLInput`；`applyCloudflareTunnelConfiguration(overrideEnabled:)` 校验 `https://` 公网域名、named Token 与代理 URL（`isValidCloudflareProxyURL(_:)` 限 `<= 512` 字节、`http`/`socks5`/`socks5h`、端口 `1...65535`），支持经 `CFNetworkCopySystemProxySettings()` 自动探测系统代理（`detectCloudflareProxyFromSystem()`），下发 `transportProtocol`、`edgeIPVersion` 与可选 `proxyURL`，成功后清空旧测速结果并在首次开启时切换持久化 `"remote_ai"`。`probeCloudflareLatency()` 防重入调用 `DaemonClient.hubCloudflareProbe(_:)`（`samples: 3`）（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:2657-3035`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L2657-L3035)）。`setNetworkOffline(_:)`、`handleReconnectOutcome(_:targets:reason:)` 与 `clearRecoveredTransientFeedbacks()` 管理恢复后的瞬时反馈横幅清理（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:3082-3210`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L3082-L3210)）。`extractCloudflareTunnelToken(_:)` 与 `writeCloudflareTokenFile(_:targetPath:)` 将净 Token 原子写入 `0700` 目录内 `0600` 文件，明文不经 Host IPC（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:3610-3695`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L3610-L3695)）。

### 权限与连接视图

- **`.permissions`**：顶部 `sharedAllRemoteQuickCard` 提供 `remote:all` 一键全权授权，下接端点选择器、三栏 TCC 隐私状态与深链、Desktop Access（含继承提示与活动会话控制）及 Browser/Approvals 入口。
- **`.connections`**：粘性标题栏与滚动正文共享 `CBAdaptiveCanvas`；`CBSegmentedTabBar` 切换六标签页（`.connectedApps` 显示应用计数角标），选中 `.embeddedHTTP` 或 `.connectedApps` 且 Hub/Cloudflare 启用时每 5s 静默轮询（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:1038-1151`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L1038-L1151)）。
  - `.embeddedHTTP`：含端点芯片、统一已连接应用摘要行、配置表单（含绑定 `viewModel.embeddedStatelessInput` 并置位 `embeddedFormDirty = true` 的 Stateless HTTP Mode 开关 `desktop.hub.embedded.stateless`）、挂载独立组件 `CloudflareTunnelCardView(viewModel: viewModel)`、OAuth 2.1 卡片以及 Bearer Token/JSON 卡片（含 Token Scope `Picker`、一次性 Token 横幅与快捷导出栏）（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:1372-1522`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L1372-L1522)）。OAuth 2.1 卡片收口已注册客户端摘要，提供支持窄窗折行的 `oauthStaticClientCreateForm`、`embeddedTokenScopeSubtitle`、`exportQuickBarButtons` 与一次性凭据横幅 `oauthOneTimeCredentialsBanner`（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:2323-2673`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L2323-L2673)）。
  - `CloudflareTunnelCardView`（已自 `DesktopManagementViews` 拆分至 `CloudflareTunnelSectionView.swift`）：标题栏排列状态徽章、`Test Latency`、`Reconnect`、`Cloudflare Console` 与刷新按钮（[`desktop/macos/Sources/CodeBridgeApp/CloudflareTunnelSectionView.swift:7-91`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CloudflareTunnelSectionView.swift#L7-L91)）；正文明细含自动重连提示（`backoff`/`restarting`/`reconnecting`）、活跃端点芯片与 `ready_connections`/`transport_protocol`/`edge_locations`/`proxy_url` 元信息、测速结果卡片及 `remote_ai` 警告（[`desktop/macos/Sources/CodeBridgeApp/CloudflareTunnelSectionView.swift:200-335`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CloudflareTunnelSectionView.swift#L200-L335)）；表单含 `desktop.cf.bic_1010_hint` 提示、上游代理行（`Detect`/`Clear`）与传输协议/边缘 IP 分段选择器，当 `hasProxyInput` 非空时强制显示 `"http2"` 并禁用两项选择器（[`desktop/macos/Sources/CodeBridgeApp/CloudflareTunnelSectionView.swift:458-575`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CloudflareTunnelSectionView.swift#L458-L575)）；`cloudflareLatencyResultBanner(_:)` 按 `public_warm_ms ?? public_cold_ms` 分档（`<= 250ms` Fast / `<= 600ms` Moderate / `> 600ms` Slow / Unreachable）展示 RTT/Cold TLS/Local Origin/POP/Route 与诊断，`localizedCloudflareState(_:)` 将重连中状态显示为 `"Auto-reconnecting…"`（[`desktop/macos/Sources/CodeBridgeApp/CloudflareTunnelSectionView.swift:634-815`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CloudflareTunnelSectionView.swift#L634-L815)）。
  - `.connectedApps`、`UnifiedConnectedAppRow` 及其他标签页：`.connectedApps` 统一管理已连接/待授权应用，支持内联新增账号、编辑备注、按应用筛选日志、吊销 OAuth 与跳转 `.openaiTunnel`（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:2691-3099`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L2691-L3099)）。`.remoteHub` 管理反向 WebSocket 配对，`.openaiTunnel` 管理隧道与本地 `0600` Runtime Key，`.localService` 提供 Stdio JSON 与后台服务安装/卸载。
  - `.pluginsSkills`：`pluginsSkillsTabContent` 展示导出反馈、最近产物卡片（`.geminiSkillsDir` 在 Finder 选中目录本身）、Gemini/Muse 技能导出（`Export Skill Folder` / `Download ZIP`）以及 ChatGPT/Codex 插件生成器（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:2051-2266`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L2051-L2266)）。

## 外部后台服务安装器（DaemonInstaller）

遵循 F2 外部拓扑约束：App 包内 `Contents/Resources/DaemonPayload/codebridged` 仅作安装源，实际运行副本安装至 `~/Library/Application Support/CodeBridge/bin/codebridged`（由 `DaemonLocationPolicy.isExternal` 校验）并注册为用户级 LaunchAgent，确保 TCC 归属 `CodeBridge.app`：

- **自动对齐与配置合并**：`evaluateInstalledSync` 在未安装时跳过，仅当 `cdhash` 不同时由 `reconcileInstalledDaemonIfNeeded()` 升级（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:110-163`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L110-L163)）。`LaunchAgentMerge` 仅覆写 `ownedArgumentFlags` 与 `ownedEnvironmentKeys`，保留手工 `CODEBRIDGE_TUNNEL_*` 变量；只读 `DaemonLaunchctl.inspect` 不调用 `launchctl print`（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:717-784`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L717-L784)）。
- **验签**：`verifySignature(at:)` 经 `SecStaticCodeCreateWithPath` / `SecStaticCodeCheckValidity` 要求标识符 `com.codebridge.daemon`、非 ad-hoc、Apple 锚定且 Team ID 匹配 `CodeBridgeExpectedTeamIdentifier`（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:165-218`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L165-L218)）。
- **事务安装与回滚**：`install()` 经 `installLock` 互斥，在 `0700` `.install-staging` 复制并二次验签，备份旧件后经 `Darwin.rename` 原子替换并 `bootoutAndWait` / `bootstrapWithRetry` / `kickstart -k`；15s 内以 `role=diagnostics` 轮询健康检查，须同时满足 PID 一致、`status == "ok"` 且 `computer_tcc.safe == true`，否则回滚（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:224-312`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L224-L312)）。

## 桌面控制引擎（ComputerEngine）与 Host IPC 桥接

- **全双工桥接**：`HostStateReporter` 经 `modules/codebridgeipc` 建立 `HostIPCSession`（`role=app`，能力 `computer_state`、`computer`、`credentials`），建连先发 `reason=.reset` 快照并等 10s ACK；断开或超时即调用 `engine.handleConnectionLoss()`（[`desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift:116-192`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift#L116-L192)）。授予 `computer` 能力时注册 `computer.targets`、`open_session`、`observe`、`act`、`preview_*`、`control`、`close_session` 并传输二进制帧附件（[`desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift:308-380`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift#L308-L380)）。
- **串行引擎与延迟监听**：`ComputerEngine` 在单一串行队列管理会话、`arbiterInstance`、`ScreenGeometry` 与 `CGEventInjector`；仅当 `open_session` 含 `computer.input` 时才启动 `TapMonitor`，纯观察不触发 Input Monitoring（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:33-106`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L33-L106)、[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:217-295`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L217-L295)）。
- **截屏与推流**：`ScreenCapture.captureStill` 用一次性 `SCStream` 过滤自身窗口、仅收 `complete`/`started` 帧（长边 `<= 2048px`），调用 `encodeImage(_:)` 优先编码 JPEG（压缩质量 `0.82` → `0.68` → `0.50`），仅在 JPEG 失败或超 `maxImageBytes`（`4 MiB`）时回退 PNG（[`desktop/macos/Sources/CodeBridgeApp/ScreenCapture.swift:50-172`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ScreenCapture.swift#L50-L172)）。`PreviewStreamer` 以 `12fps`、`level31Shape`（`<= 3600` 宏块、宽 `<= 1280`）经 `VTCompressionSession` 编码 Annex-B H.264 并维护 30 帧队列（[`desktop/macos/Sources/CodeBridgeApp/PreviewStreamer.swift:171-236`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/PreviewStreamer.swift#L171-L236)）。
- **重校验注入、监听与仲裁**：`handleAct` 逐动作重检环境、安全输入态、帧龄（`<= 30s`）与命中/焦点应用，失败即中止并释放按键（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:417-492`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L417-L492)）。`CGEventInjector` 写入 `.eventSourceUserData = marker` 并追踪按住集合，异常或断链时调 `releaseHeldInput()`（[`desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift:155-200`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift#L155-L200)）。`TapMonitor` 在专用 `Thread` 运行 `CFRunLoopRun()`，禁用回调触发 `.permissionRevoked`，非自注入事件触发 `.localInputPreemption`（[`desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift:60-106`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift#L60-L106)）。`acquire_agent` 要求监听健康、静默期满、无其他 `.human` 会话且引用最新帧，`resume_agent` 仅限 `actor == "human"`，`link_lost` 将 `.human` 降回 `.none`（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:518-597`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L518-L597)）。

## CodeBridgeComputer 双类输入信任与抢占安全模型

- **双类输入信任**：`InputTrustModel` 仅划分 `selfSynthetic`（`sourceProcessID == engineProcessID` 且 `sourceUserData == marker.value`）与 `nonSelfInput`（其余一切），任何 `nonSelfInput` 一律返回 `.preemptNonSelf`（[`desktop/macos/Sources/CodeBridgeComputer/InputTrustModel.swift:21-90`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeComputer/InputTrustModel.swift#L21-L90)）。
- **挂起与恢复不变量**：`ComputerSuspensionModel` 维护 `controllerEpoch`、`geometryGeneration`、`FrameStamp`（校验 `arbiterInstance`、epoch、代际与非负帧龄）与 `humanHold`（[`desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift:146-225`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift#L146-L225)）。`suspend(reason:)` 清空控制者与帧缓存并递增代际；`permitsRemoteResume` 禁止在本地抢占或紧急停止后远程恢复；`resumeAfterQuietLocalInput` 仅解除 `.localInputPreemption`（[`desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift:302-380`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift#L302-L380)）。

## codebridge-probe 诊断工具与签名打包脚本

- **`codebridge-probe`**：`ProbeRunner.run(options:)` 支持 `permissions`、`screen`、`accessibility`、`signing`、`lock-state`、`input-monitor` 等探针，被动输出 `Phase0ProbeReport` 与本/父进程签名信息（[`desktop/macos/Sources/codebridge-probe/ProbeRunner.swift:43-122`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/codebridge-probe/ProbeRunner.swift#L43-L122)）。
- **`build-app.sh`**：默认要求真实 Apple 证书与匹配 Team ID，组装 `CodeBridge.app` 并按内层优先执行 `--options runtime --timestamp` 签名与 `--deep --strict` 校验；`--unsigned-dev` 写入 `UNSIGNED-DEV-BUILD.txt`，不可用于 TCC 验收（[`desktop/macos/Building/build-app.sh:90-169`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L90-L169)）。

## 扩展点与常见陷阱

- **扩展点**：新增分区同步 `DesktopSection`、`DesktopWorkspaceView`、`DesktopWorkspaceViewModel` 与 `MenuBarController`；新增 `computer.*` 操作同步 `modules/codebridgeipc`、`HostStateReporter` 与 `ComputerEngine`；新增托管 LaunchAgent 参数或环境变量加入 `LaunchAgentMerge.ownedArgumentFlags` / `ownedEnvironmentKeys`。
- **常见陷阱**：
  - `TapMonitor` 必须挂在独立线程的 `CFRunLoopRun()`，GCD 队列会静默失效。
  - `SIGKILL` 强杀不会补发 `CGEvent` 抬起事件，可能残留按住状态。
  - `ScreenGeometry` 回调内只能调 `suspendAll(.displayChange)`，不可经 `applyEnvironmentTransition` 递归。
  - `PreviewStreamer` 必须强持有 `streamOutput`，并在 `stop()` 时与 `streamQueue` 同步销毁 `VTCompressionSession`。
  - `--unsigned-dev` / ad-hoc 产物会被 `codebridged` 拒绝 `role=app` 握手，不可用于 TCC 或 `DaemonInstaller` 验证。
