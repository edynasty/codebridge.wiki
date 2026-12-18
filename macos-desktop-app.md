# macOS 桌面应用与桌面控制引擎

> 原生 macOS 宿主应用 CodeBridge.app（SwiftUI + AppKit）、纯安全原语库 CodeBridgeComputer、诊断工具 codebridge-probe 与签名打包流水线；负责桌面工作台、外部 LaunchAgent 后台服务安装、ScreenCaptureKit 截屏/VideoToolbox 推流、CGEvent 注入与人类接管抢占安全模型。修改 macOS UI、TCC 权限边界、桌面控制状态机或发版签名流程前应先阅读本条目。

## 职责与模块组成

SwiftPM 包 `CodeBridgeMac`（macOS 13+）组织了原生 macOS 侧宿主适配层与诊断工具（[`desktop/macos/Package.swift:17-84`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L17-L84)）：

- **`CodeBridgeApp`（可执行产物 `CodeBridge`）**：菜单栏与桌面工作台应用，持有 macOS TCC 权限（Screen Recording、Accessibility、Input Monitoring），运行 `ComputerEngine` 与 `DaemonInstaller`。
- **`CodeBridgeComputer`（静态/库目标）**：无副作用纯安全状态机与输入信任模型（`InputTrustModel`、`ComputerSuspensionModel`、`ActionModel`、`HostEnvironmentModel`、`InputClassifier`），不调用抓屏或输入注入 API。
- **`CodeBridgeNativeProbe` / `codebridge-probe`**：只读权限、签名、锁屏切换与输入监听诊断工具，核心库同时被 CLI 与 `CodeBridgeApp` 复用。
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

`AppDelegate` 维护单一 `ComputerEngine` 实例作为本地易失控制权仲裁者，并将 `HostEnvironmentObserver.shared` 环境切换事件绑定到 `engine.applyEnvironmentTransition(_:)`。启动依次装配 `UnattendedPowerManager`、`MenuBarController`、`DesktopWorkspaceViewModel` + `DesktopMainWindowController`（绑定通知权限回调到 `approvalMonitor`）、`CompletionMonitor`、`ApprovalMonitor`、`DotMessageMonitor`、`NetworkReconnectMonitor`（防抖后调用 `DaemonClient.hubReconnect(targets: ["all"], reason:)`）与 `HostStateReporter`（[`desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift:4-141`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift#L4-L141)、[`desktop/macos/Sources/CodeBridgeApp/NetworkReconnectMonitor.swift:10-241`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/NetworkReconnectMonitor.swift#L10-L241)）。

命令行支持验收模式（`--snapshot-tunnel-window`、`--phase0b-self-synthetic`、`--phase0b-request-permission`）。非 `P27_SYSTEM_QUALIFICATION` 且 `CODEBRIDGE_DISABLE_DAEMON_AUTOSYNC != "1"` 时，启动在后台调用 `DaemonInstaller.shared.reconcileInstalledDaemonIfNeeded()` 对齐已安装守护进程并刷新视图与菜单栏状态。退出时 `applicationWillTerminate` 先停 monitor 与 `UnattendedPowerManager`，再关 `hostStateReporter` 触发 EOF，接着执行 `engine.handleConnectionLoss()` 与 `engine.stopMonitor()`，最后关闭主窗口与菜单栏（[`desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift:150-207`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift#L150-L207)）。

### 菜单栏与六分区工作台

- **菜单栏**：`MenuBarController` 创建 `NSStatusItem`（`codebridge.status`），提供人工紧急停止 `emergencyStop()` 并路由四类窗口至主工作台分区（主窗口未挂载时回退独立窗口控制器）；`probeDaemonAndRemoteChannels(inspectChannels:)` 经 `["host", HostIPCCapability.hub]` 探查隧道、Cloudflare 与 Hub 状态判定降级（[`desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift:170-270`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift#L170-L270)、[`desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift:577-667`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift#L577-L667)）。`.accessory` 模式下仍通过 `installEditingMenuIfNeeded()` 保证 `Cmd+C/V/X/A/Z` 与 `Cmd+1..6` 可用。
- **工作台骨架**：`DesktopWorkspaceView` 采用 `.balanced` `NavigationSplitView`（支持 `⌘1`–`⌘6` 切换），活动桌面会话时在工具栏显示“停止控制”按钮；`DesktopSidebarView` 分组展示六大分区、角标与 `.connections` 在线圆点，底部提供守护进程状态栏（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift:19-100`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift#L19-L100)、[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift:150-290`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift#L150-L290)）。
- **概览、活动、消息**：`.overview`（`DesktopOverviewPane`）展示通知授权横幅、离线/降级横幅与 `Reconnect Now`、健康摘要与 MCP KPI 趋势图（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift:448-510`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift#L448-L510)）；`.activity` 嵌入 `RecordsRootView`；`.messages` 以 `HSplitView` 组合 `MessagingSidebarSection` 与 `DotMessagesPane`。
- **状态协调器（`DesktopWorkspaceViewModel`）**：`@MainActor` 协调器聚合 `DaemonOverviewSnapshot`、五标签页 `ConnectionsChannelTab`（`embeddedHTTP` / `remoteHub` / `openaiTunnel` / `localService` / `pluginsSkills`）、`ClientPackageExportKind`（`geminiSkills` / `chatgptUnified` / `chatgptPlugin`）及被动探测的 `MacOSPrivacyPosture`（绝不自动弹窗授权）（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:52-94`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L52-L94)）。
  - URL 推导：优先采用运行中 Cloudflare 隧道地址作为 `embeddedMCPURL`/`embeddedSSEURL`，按 `effectiveOAuthIssuerURL` 拼装 `oauthDiscoveryURL`，并经 `healthzURL(fromBase:)` 推导 `/healthz`（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:637-721`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L637-L721)）。
  - 共享远端授权：`selectSharedAllRemotePrincipal()`、`confirmAndGrantAllRemoteFullAccess()`（弹出 `NSAlert` 确认）与 `grantAllRemoteFullAccessConfirmed()` 向 `("remote_ai", "remote:all")` 补齐 Files `["/"]` 读写编辑、Shell 与 Desktop 授权（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:1022-1095`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L1022-L1095)）。
  - 客户端插件与技能导出：`revealInFinder(_:)` 对文件使用 `activateFileViewerSelecting`；`normalizePublicURLInput(_:)` 归一化多行/缺协议头/尾部 `/mcp` 或 `/sse`；`resolvedExportMCPURL` 依次取自定义 `https://`、`activeCloudflareMCPURL` 与 `embeddedHubStatus?.public_url`；`suggestedExportFilename(for:)` 默认版本 `1.0.23`（`chatgptPlugin` 为 `1.0.16`）；`exportClientPackageWithSavePanel(kind:)` 与 `exportClientPackage(kind:outputPath:revealOnSuccess:)` 在导出 `.chatgptPlugin` 前强制要求 `resolvedExportMCPURL`，经 `DaemonClient.hubExportPackage(_:)` 生成归档（`geminiSkills` 不传 `appID`/`pluginName`）（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:1566-1734`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L1566-L1734)、[`desktop/macos/Sources/CodeBridgeApp/DaemonClient.swift:386-415`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonClient.swift#L386-L415)）。
  - Embedded Hub 与 Cloudflare 配置：`refreshEmbeddedHub(silent:)` 同步 `hookBaseURL` 及未脏表单的 OAuth 态；`applyEmbeddedHubConfiguration(fromOAuthCard:)` 归一化 `embeddedPublicURLInput`，开启 OAuth 2.1 时校验密码（除非 `oauth_has_password == true`），按 `authMode` `"both"`/`"bearer"` 下发配置（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:1738-1846`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L1738-L1846)）。`applyCloudflareTunnelConfiguration(overrideEnabled:)` 归一化 `cfPublicURLInput`、校验 `https://` 前缀与 `named` 模式 Token，并将 Token 写入本地 `0600` 文件（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:2052-2135`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L2052-L2135)）。`extractCloudflareTunnelToken(_:)` 从命令或裸值提取净 Token，`writeCloudflareTokenFile(_:targetPath:)` 原子写入 `0700` 目录内的 `0600` `HostIPCPaths.cloudflareTokenPath`，明文不经 Host IPC（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:2701-2786`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L2701-L2786)）。
- **权限与连接视图（`DesktopManagementViews`）**：
  - `.permissions`：顶部 `sharedAllRemoteQuickCard` 展示 `remote:all` 就绪态与一键授权入口（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:325-411`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L325-L411)）；下接端点选择器、三栏 TCC 隐私状态与深链，以及 Desktop Access（含 `Covered by All Remote` 继承提示与活动会话控制）和 Browser/Approvals 入口（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:690-833`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L690-L833)）。
  - `.connections`：`CBSegmentedTabBar` 切换五个标签页，仅在选中 `.embeddedHTTP` 且 Embedded Hub 或 Cloudflare 启用时每 5 秒静默轮询刷新（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:882-986`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L882-L986)）。`.embeddedHTTP` 含运行态/已连接客户端、配置、Cloudflare Tunnel、OAuth 2.1 卡片，以及位于最后的 Bearer Token/JSON 卡（底部附 `.geminiSkills` 快速下载与 `.pluginsSkills` 跳转，[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:1250-1350`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L1250-L1350)）；`.remoteHub` 管理反向 WebSocket Hub 配对；`.openaiTunnel` 管理隧道配置与本地 `0600` Runtime Key，底部附统一插件生成快捷卡；`.localService` 提供 Stdio JSON 与 Background Service 卡片（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:1681-1770`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L1681-L1770)）。
  - `.pluginsSkills`：`pluginsSkillsTabContent` 展示导出反馈、最近导出归档（路径、`mcp_url`、`app_id`、SHA-256、`Reveal`），Card 1 提供 Gemini/Muse 独立 V2 Skills ZIP 下载（含 7 个技能 `codebridge-setup`、`codebridge-projects`、`codebridge-code`、`codebridge-agent`、`codebridge-browser`、`codebridge-desktop`、`codebridge-messaging`），Card 2 提供 ChatGPT/Codex 插件生成器表单（App ID、MCP HTTPS Endpoint、插件名、版本、`.tar.gz`/`.zip` 格式切换）及 `Generate Unified Plugin` / `Generate Full V2 Plugin (.zip)` 按钮；未连接或导出中时禁用（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:1836-2029`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L1836-L2029)）。

## 外部后台服务安装器（DaemonInstaller）

遵循 F2 外部拓扑约束：App 包内 `Contents/Resources/DaemonPayload/codebridged` 仅作安装源，实际运行副本安装至 `~/Library/Application Support/CodeBridge/bin/codebridged`（由 `DaemonLocationPolicy.isExternal` 校验）并注册为用户级 LaunchAgent，确保 TCC 权限归属 `CodeBridge.app`（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:165-218`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L165-L218)）。

- **验签**：`verifySignature(at:)` 调用 `SecStaticCodeCreateWithPath` 与 `SecStaticCodeCheckValidity`，要求标识符 `com.codebridge.daemon`、非 ad-hoc、Apple 锚定且 Team ID 匹配 `CodeBridgeExpectedTeamIdentifier`（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:165-218`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L165-L218)）。
- **事务安装与回滚**：`install()` 经 `installLock` 互斥，在 `0700` `.install-staging` 复制并二次验签，备份旧件后经 `Darwin.rename` 原子替换并执行 `bootoutAndWait` / `bootstrapWithRetry` / `launchctl kickstart -k`；15s 内以 `role=diagnostics` 轮询 `health`，须同时满足 PID 一致、`status == "ok"` 且 `computer_tcc.safe == true`，失败则回滚旧二进制与 plist 并清理残留（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:224-312`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L224-L312)）。
- **自动对齐与配置合并**：`evaluateInstalledSync` 在缺失时返回 `.skip(reason: "not_installed")`，仅在 `cdhash` 不同时由 `reconcileInstalledDaemonIfNeeded()` 升级（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:110-163`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L110-L163)）。`LaunchAgentMerge` 仅覆盖安装器拥有的 `ownedArgumentFlags` 与 `ownedEnvironmentKeys`，保留运维手工 `CODEBRIDGE_TUNNEL_*` 等变量；只读 `DaemonLaunchctl.inspect` 不调用 `launchctl print`（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:717-784`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L717-L784)）。

## 桌面控制引擎（ComputerEngine）与 Host IPC 桥接

- **全双工桥接**：`HostStateReporter` 经 `modules/codebridgeipc` 建立 `HostIPCSession`（`role=app`，能力 `computer_state`、`computer`、`credentials`），建连先发 `reason=.reset` 快照并等 10s ACK；断开或超时即调用 `engine.handleConnectionLoss()`（[`desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift:116-192`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift#L116-L192)）。授予 `computer` 能力时注册 `computer.targets`、`open_session`、`observe`、`act`、`preview_*`、`control`、`close_session` 并传输二进制帧附件（[`desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift:308-380`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift#L308-L380)）。
- **串行引擎与延迟监听**：`ComputerEngine` 在单一串行队列管理会话、`arbiterInstance`、`ScreenGeometry` 与 `CGEventInjector`；仅当 `open_session` 含 `computer.input` 时才启动 `TapMonitor`，纯观察不触发 Input Monitoring 需求（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:33-106`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L33-L106)、[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:217-295`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L217-L295)）。
- **截屏与推流**：`ScreenCapture.captureStill` 用一次性 `SCStream` 过滤自身窗口、仅收 `complete`/`started` 帧（长边 `<= 2048px`），优先 PNG，超 `4 MiB` 降级 JPEG（[`desktop/macos/Sources/CodeBridgeApp/ScreenCapture.swift:50-114`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ScreenCapture.swift#L50-L114)）。`PreviewStreamer` 以 `12fps`、`level31Shape`（`<= 3600` 宏块、宽 `<= 1280`）经 `VTCompressionSession` 编码 Annex-B H.264，维护 30 帧队列供长轮询（[`desktop/macos/Sources/CodeBridgeApp/PreviewStreamer.swift:171-236`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/PreviewStreamer.swift#L171-L236)）。
- **重校验注入与监听**：`handleAct` 逐动作重检环境、安全输入态、帧龄（`<= 30s`）及命中/焦点应用，失败即中止并释放按键（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:417-492`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L417-L492)）。`CGEventInjector` 写入 `.eventSourceUserData = marker` 并追踪按住集合，异常或断链时经 `releaseHeldInput()` 释放（[`desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift:45-112`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift#L45-L112)、[`desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift:155-200`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift#L155-L200)）。`TapMonitor` 在专用 `Thread` 运行 `CFRunLoopRun()`，禁用回调触发 `.permissionRevoked`，非自注入事件触发 `.localInputPreemption`（[`desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift:60-106`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift#L60-L106)、[`desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift:125-154`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift#L125-L154)）。
- **控制权仲裁**：`acquire_agent` 要求监听健康、静默期满、无其他 `.human` 会话且引用最新帧；`resume_agent` 仅限 `actor == "human"`；`preview_event` 断链（`link_lost`）将 `.human` 降回 `.none` 而绝不交回 `.agent`（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:518-597`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L518-L597)、[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:817-896`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L817-L896)）。

## CodeBridgeComputer 双类输入信任与抢占安全模型

- **双类输入信任**：`InputTrustModel` 仅划分 `selfSynthetic`（`sourceProcessID == engineProcessID` 且 `sourceUserData == marker.value`）与 `nonSelfInput`（其余一切），任何 `nonSelfInput` 一律返回 `.preemptNonSelf`（[`desktop/macos/Sources/CodeBridgeComputer/InputTrustModel.swift:21-90`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeComputer/InputTrustModel.swift#L21-L90)）。
- **挂起与恢复不变量**：`ComputerSuspensionModel` 维护 `controllerEpoch`、`geometryGeneration`、`FrameStamp`（校验 `arbiterInstance`、epoch、代际与非负帧龄）与 `humanHold`（[`desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift:146-225`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift#L146-L225)）。`suspend(reason:)` 清空控制者与帧缓存并递增代际；`permitsRemoteResume` 禁止在本地抢占或紧急停止后远程恢复；`resumeAfterQuietLocalInput` 仅能解除 `.localInputPreemption`（[`desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift:302-380`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift#L302-L380)）。

## codebridge-probe 诊断工具与签名打包脚本

- **`codebridge-probe`**：`ProbeRunner.run(options:)` 支持 `permissions`、`screen`、`accessibility`、`signing`、`lock-state`、`input-monitor` 等探针，被动输出 `Phase0ProbeReport` 与本/父进程签名信息（[`desktop/macos/Sources/codebridge-probe/ProbeRunner.swift:43-122`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/codebridge-probe/ProbeRunner.swift#L43-L122)、[`desktop/macos/Sources/codebridge-probe/ProbeRunner.swift:149-205`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/codebridge-probe/ProbeRunner.swift#L149-L205)）。
- **`build-app.sh`**：默认要求真实 Apple 证书与匹配 Team ID，组装 `CodeBridge.app`（含 `CodeBridge`、`codebridge-probe`、可选 `DaemonPayload/codebridged` 与本地化目录）；`--unsigned-dev` 写入 `UNSIGNED-DEV-BUILD.txt` 标记不可用于 TCC 验收；正式模式按内层优先签名 `--options runtime --timestamp` 并做 `--deep --strict` 校验（[`desktop/macos/Building/build-app.sh:90-169`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L90-L169)、[`desktop/macos/Building/build-app.sh:214-249`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L214-L249)）。

## 扩展点与常见陷阱

- **扩展点**：新增分区需同步 `DesktopSection`、`DesktopWorkspaceView`、`DesktopWorkspaceViewModel` 与 `MenuBarController`；新增 `computer.*` 操作需同步 `modules/codebridgeipc`、`HostStateReporter` 与 `ComputerEngine`；新增托管 LaunchAgent 参数或环境变量须加入 `LaunchAgentMerge.ownedArgumentFlags` / `ownedEnvironmentKeys`。
- **常见陷阱**：
  - `TapMonitor` 必须挂在独立线程的 `CFRunLoopRun()`，GCD 队列会导致静默失效（[`desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift:60-106`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift#L60-L106)）。
  - `SIGKILL` 强杀不会自动补发 `CGEvent` 抬起事件，可能残留按住状态（[`desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift:155-200`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift#L155-L200)）。
  - `ScreenGeometry` 回调内只能调 `suspendAll(.displayChange)`，不可经 `applyEnvironmentTransition` 递归（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:33-106`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L33-L106)）。
  - `PreviewStreamer` 必须强持有 `streamOutput` 并在 `stop()` 时与 `streamQueue` 同步销毁 `VTCompressionSession`（[`desktop/macos/Sources/CodeBridgeApp/PreviewStreamer.swift:171-236`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/PreviewStreamer.swift#L171-L236)）。
  - `--unsigned-dev` / ad-hoc 产物会被 `codebridged` 拒绝 `role=app` 握手，不可用于 TCC 或 `DaemonInstaller` 验证（[`desktop/macos/Building/build-app.sh:90-169`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L90-L169)）。
