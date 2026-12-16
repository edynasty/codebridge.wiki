# 原生工作台与外部后台服务管理

> CodeBridge.app 的原生 macOS 前端与外部守护进程运维层，整合 AppKit/SwiftUI 生命周期、受限启动模式、电源断言、NSStatusItem 菜单栏、NavigationSplitView 六分区工作台、F2 拓扑的 DaemonInstaller（SecStaticCode 校验、原子替换回滚与 LaunchAgent 合并）以及面向 Host IPC 的异步监控链路；修改桌面端 UI、权限确认流、本地化或 daemon 安装与监控逻辑前应阅读本条目。

## 职责与架构总览

本模块实现 `CodeBridge.app` 进程内的原生 macOS 宿主工作台、状态栏入口、外部后台服务（`codebridged`）安装管理器及实时事件监控器。应用作为受签名的用户交互层，不替代 `modules/daemon` 的持久化权威状态，而是通过 `modules/codebridgeipc` 与 `modules/hostipc` 提供的签名 Unix Socket 通道读取状态、提交人工确认与监听通知推送；桌面控制引擎与 TCC 权限归属则通过独立 F2 拓扑与外部 daemon 物理隔离。

```mermaid
flowchart LR
    Entry["main.swift (AppLaunchMode)"] -->|normal / desktop-host| AppDel["AppDelegate"]
    Entry -->|restricted modes| ResDel["RestrictedAppDelegate"]
    AppDel --> Power["UnattendedPowerManager (IOKit)"]
    AppDel --> Menu["MenuBarController (NSStatusItem)"]
    AppDel --> Win["DesktopMainWindowController"]
    ResDel --> Menu
    Win --> VM["DesktopWorkspaceViewModel"]
    VM --> Views["DesktopWorkspaceView (NavigationSplitView)"]
    VM --> Installer["DaemonInstaller (F2 LaunchAgent)"]
    Menu --> Installer
    AppDel --> AM["ApprovalMonitor"]
    AppDel --> CM["CompletionMonitor"]
    AppDel --> DM["DotMessageMonitor"]
    AM & CM & DM --> IPC["HostIPCSession / HostIPCClient"]
    VM & Menu --> DC["DaemonClient"]
    DC --> IPC
    IPC <--> Daemon["~/Library/Application Support/CodeBridge/bin/codebridged"]
    Installer -->|SecStaticCode + rename + launchctl| Daemon
```

## 启动生命周期、受限模式与电源管理

### 进程入口与受限启动模式

`main.swift` 在创建 `NSApplication` 前先分发 CLI/诊断路径（`ProjectManagementDemo`、`SignedRuntimeCLI`、`--phase0b-probe`、`--phase0-probe`），并通过 `AppLaunchMode.parse` 解析启动模式（[`desktop/macos/Sources/CodeBridgeApp/main.swift:18-78`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/main.swift#L18-L78)）。应用通过同 Bundle ID 进程检测拒绝静默切换已运行实例的模式，非桌面宿主模式（`!launchMode.hasComputerHost`，如 `--approvals-only`、`--runtime-only`）直接进入 `.accessory` 策略并绑定 `RestrictedAppDelegate`（[`desktop/macos/Sources/CodeBridgeApp/main.swift:29-42`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/main.swift#L29-L42)）。

`RestrictedAppDelegate` 在初始化时以 `precondition(!mode.hasComputerHost)` 强制约束不构造 `ComputerEngine`、`HostStateReporter`、`DesktopMainWindowController` 或 `DotMessageMonitor`，仅装配 `MenuBarController`、`ApprovalMonitor` 以及在 `mode.hasRuntimeViews` 为真时启用的 `CompletionMonitor`；用户重新打开应用时弹出警告拒绝在运行中切换模式（[`desktop/macos/Sources/CodeBridgeApp/RestrictedAppDelegate.swift:5-52`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/RestrictedAppDelegate.swift#L5-L52)）。

### 正常模式生命周期

`AppDelegate` 在初始化阶段创建进程唯一的 `ComputerEngine`（绑定 `HostEnvironmentObserver.shared` 的环境快照与挂起回调）及 `HostStateReporter`，并在 `applicationDidFinishLaunching` 中顺序启动 `UnattendedPowerManager`、`MenuBarController`、`DesktopWorkspaceViewModel`、`DesktopMainWindowController`、三大监控器与状态上报连接（[`desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift:4-64`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift#L4-L64)）。若 `DesktopPreferences.shared.openMainWindowOnLaunch` 为真，则自动打开概览页；关闭最后窗口不退出应用（`applicationShouldTerminateAfterLastWindowClosed` 返回 `false`），退出时按序释放电源断言、停止监控器、关闭上报连接触发 daemon 挂起投影并清理引擎与菜单栏（[`desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift:122-189`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift#L122-L189)）。

### 有界无人值守电源断言

`UnattendedPowerManager` 通过 IOKit 维护一个受用户显式开启、带到期上限（仅允许 `0/1/4/8/24` 小时）的 `kIOPMAssertPreventUserIdleSystemSleep` 断言，不阻止显示器休眠、合盖休眠或低电量休眠（[`desktop/macos/Sources/CodeBridgeApp/UnattendedPowerManager.swift:29-107`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/UnattendedPowerManager.swift#L29-L107)）。其串行队列每 60 秒执行 `reconcile()`：到期后自动清理持久化键并转入 `.expired`；使用电池且未允许电池模式转 `.blockedOnBattery`；电量低于 `minimumBatteryPercent`（30%）时强制释放断言转 `.blockedLowBattery`（[`desktop/macos/Sources/CodeBridgeApp/UnattendedPowerManager.swift:125-204`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/UnattendedPowerManager.swift#L125-L204)）。

## 菜单栏与原生工作台架构

### NSStatusItem 菜单栏与审批确认流

`MenuBarController` 持有可变宽度的 `NSStatusItem`，在 `install()` 中根据 `DesktopPreferences` 应用激活策略，并调用 `installEditingMenuIfNeeded()` 安装完整应用/文件/编辑/视图顶栏菜单，确保 `.accessory` 菜单栏模式下输入框仍原生支持 `⌘C/⌘V/⌘Z` 与 `⌘1..⌘6` 分区切换（[`desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift:274-347`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift#L274-L347)）。

菜单根据 `AppLaunchMode` 动态裁剪入口：在 `hasRuntimeViews` 模式下以 `NSHostingView<MenuBarTokenStatsView>` 嵌入实时 Token 遥测卡片，并暴露 Shell/Files 信任、项目、消息、完成任务、历史日志、隧道与外部守护进程安装入口（[`desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift:391-470`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift#L391-L470)）。审批、连接状态、凭据与 Token 统计仅在 `menuWillOpen` / `menuNeedsUpdate` 展开时按需刷新（Token 统计带 2 秒节流），避免后台空转轮询（[`desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift:495-553`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift#L495-L553)）。`MenuBarController` 同时接收 `ApprovalMonitor`、`CompletionMonitor`、`DotMessageMonitor` 回调以维护未读数与角标（[`desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift:42-100`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift#L42-L100)）。

审批复核严格要求每次点击先重新拉取最新 `approval_status`，在可滚动纯文本 `NSAlert` 中展示完整上下文，并通过基于 `ContinuousClock` 的服务端单调时钟每秒倒计时；超时立即禁用所有允许按钮，且在无撤销界面的 `Approvals Only` 模式下隐藏长生命周期（非 `once`）授权选项（[`desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift:674-748`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift#L674-L748)）。

### NavigationSplitView 工作台与六大功能分区

`DesktopMainWindowController` 将 `DesktopWorkspaceView` 包装在带窗口位置持久化（`CodeBridgeDesktopMainWindow`）和统一工具栏的 `NSWindow` 中，同时托管 `⌘,` 设置窗口与经典检查器入口；窗口关闭时自动停止 `RecordsViewModel` 轮询并标记消息面板不可见（[`desktop/macos/Sources/CodeBridgeApp/DesktopMainWindowController.swift:7-86`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopMainWindowController.swift#L7-L86)）。

`DesktopWorkspaceView` 采用双栏 `NavigationSplitView`：左侧半透明侧栏区分 `Workspace` 与 `System` 分组，在 `Messages` 与 `Permissions` 行渲染未读数/待审批数胶囊，底部展示 daemon 连接状态与 TCC 守卫指示灯（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift:122-201`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift#L122-L201)）；右侧根据 `DesktopSection` 切换六个分区，工具栏在存在活跃桌面会话时暴露红色紧急停止按钮（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift:6-74`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift#L6-L74)）：

- **概览（Overview）与状态协调**：`DesktopWorkspaceViewModel` 聚合 `DaemonOverviewSnapshot`（经 `runtime.health` 与 `DaemonLaunchctl.inspect` 拉取）和 `MacOSPrivacyPosture`（仅通过 `CGPreflightScreenCaptureAccess`、`AXIsProcessTrusted`、`CGPreflightListenEventAccess` 被动探测，不自动弹窗申请权限）（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:9-54`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L9-L54)），驱动引导清单与本地 `mcp-stdio` JSON 生成。
- **活动日志与 Token 遥测（Activity）**：`RecordsRootView` 使用 `HSplitView` 展示 `All Activity`、按会话分组的 `Agent Sessions`、分页历史 `Agent Runs` 以及 `Live` 自动刷新开关（[`desktop/macos/Sources/CodeBridgeApp/RecordsView.swift:4-78`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/RecordsView.swift#L4-L78)）。`AgentTranscriptPane` 支持搜索与状态/工具/调用方筛选，并在顶部可折叠挂载 `RecordsTelemetryDrawerView`（[`desktop/macos/Sources/CodeBridgeApp/RecordsView.swift:787-845`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/RecordsView.swift#L787-L845)）。`TokenTelemetryView.swift` 中的 `RecordsTelemetryDrawerView` 与 `TelemetryTrendChartView` 提供 4 列 KPI、双曲线趋势图与 Top Tools 分布，并显式标明数值来自未截断 MCP 载荷估算而非云端账单（[`desktop/macos/Sources/CodeBridgeApp/TokenTelemetryView.swift:470-548`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/TokenTelemetryView.swift#L470-L548)）。
- **双向消息与输入法安全编辑（Messages）**：`DotMessagesPane` 组合顶部频道筛选、可展开的 `host.message` 订阅抽屉、消息流、发送提示条及删除确认弹窗（[`desktop/macos/Sources/CodeBridgeApp/DotMessagesView.swift:4-83`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DotMessagesView.swift#L4-L83)）。底部 `DotComposerView` 将输入状态独立在 `DotComposerState` 中，嵌入 `IMESafeTextEditor` 支持 `⌘↩` 发送（[`desktop/macos/Sources/CodeBridgeApp/DotMessagesView.swift:1000-1057`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DotMessagesView.swift#L1000-L1057)）。`IMESafeNSTextView` 与 `IMESafeTextEditor.Coordinator` 在 `hasMarkedText()` 为真期间跳过 placeholder 绘制、快捷键提交以及 SwiftUI 双向文本同步，避免后台刷新打断中文拼音/日文假名候选词组合（[`desktop/macos/Sources/CodeBridgeApp/IMESafeTextEditor.swift:7-77`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/IMESafeTextEditor.swift#L7-L77)、[`desktop/macos/Sources/CodeBridgeApp/IMESafeTextEditor.swift:167-221`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/IMESafeTextEditor.swift#L167-L221)）。
- **项目管理（Projects）**：通过 `ProjectManagementClient` 对注册目录与会话执行增删改查（添加目录经 `NSOpenPanel` 与重命名确认，移除注册不删除磁盘文件）（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:668-742`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L668-L742)）。
- **权限安全（Permissions）**：Files、Shell、Computer 三类持久化授权均要求显式人工 `NSAlert` 确认后再调用对应签名 Host IPC 信任客户端（Files 支持多目录选择及根目录 `/` 广域警告、只读或读写分离；Shell 撤销同步中止活跃命令；Computer 区分仅观看与观看+输入控制，并支持单会话恢复、紧急停止及跳转系统隐私设置面板）（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:488-563`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L488-L563)、[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:571-642`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L571-L642)）。
- **连接与隧道配置（Connections）**：`DesktopConnectionsPane` 呈现 OpenAI Secure MCP Tunnel 状态、本地 stdio MCP 配置与 LaunchAgent 运维操作（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:480-559`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L480-L559)）。应用变更时，`writeTunnelAPIKeyFile` 在 `0700` 私有目录下以 `0600` 权限暂存并移入 `HostIPCPaths.tunnelAPIKeyPath`（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:990-1012`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L990-L1012)），随后仅将密钥文件路径而非密钥明文经 `DaemonClient.tunnelConfigure` 传给 daemon 热替换隧道子进程（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:862-924`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L862-L924)）。

### 中英文双语本地化

`L10n` 从 `Bundle.module` 的 `Localizable` 字符串表（对应 `en.lproj` 与 `zh-Hans.lproj` 资源）解析界面文案，在 `localizationIdentifier` 中规范化语言标签并将 `zh` + `CN`/`SG` 映射为 `zh-Hans`，同时按规范保留协议字段、ID、错误码和原始 UTC 时间戳不做翻译；`languageOverride` 仅供视觉验收演示在 AppKit 启动前注入（[`desktop/macos/Sources/CodeBridgeApp/Localization.swift:6-76`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/Localization.swift#L6-L76)）。

## F2 外部后台服务安装与 LaunchAgent 生命周期

`DaemonInstaller` 实现 F2 外部后台服务安装拓扑：应用包内 `Contents/Resources/DaemonPayload/codebridged` 仅作安装载荷，生产运行二进制必须落盘到 `~/Library/Application Support/CodeBridge/bin/codebridged`，用户级配置位于 `~/Library/LaunchAgents/com.codebridge.daemon.plist`；每次安装前后均由 `DaemonLocationPolicy.isExternal` 拒绝位于 `.app` 包内的真实路径（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:46-110`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L46-L110)）。

### SecStaticCode 签名与 Team ID 校验

`verifySignature(at:)` 直接调用 macOS Security framework（不解析 `codesign` 命令行输出）：使用 `SecStaticCodeCreateWithPath` 读取静态代码对象，从当前应用 `Info.plist` 读取密封的 `CodeBridgeExpectedTeamIdentifier`，经 `PeerRequirement.make` 构造要求（签名标识固定为 `com.codebridge.daemon`、匹配预期 Team ID、Apple 锚定指定要求且拒绝 ad-hoc），并通过 `SecStaticCodeCheckValidity` 与 `SecCodeCopySigningInformation` 核验标识、非空 Team ID 并提取 `cdhash`（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:116-156`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L116-L156)）。

### 原子暂存替换、健康就绪探针与回滚

`install()` 以事务方式执行安装与升级（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:162-235`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L162-L235)）：

1. 校验载荷存在与签名，并双重校验目标路径满足外部位置策略。
2. 删除旧 `.install-staging` 后新建 `0700` 权限暂存目录，复制载荷并设 `0755`，对**暂存副本本身**再次执行 `verifySignature`，防范 TOCTOU 与符号链接劫持。
3. 备份既有二进制到 `codebridged.previous` 并读入旧 plist 字节、记录 `wasLoaded` 状态，再通过 `Darwin.rename` 同文件系统原子替换目标二进制。
4. 写入并校验 LaunchAgent plist，执行 `launchctl bootout`（若已加载）、`bootstrap gui/<uid>` 与 `kickstart -k`。
5. 在 15 秒有界窗口内循环校验 `DaemonLaunchctl.inspect` 前后 PID 一致且匹配 `HostIPCClient`（`role=diagnostics`、强制校验期望签名）返回的 `health["pid"]`、`health["status"] == "ok"` 与 `health["computer_tcc"]["safe"] == true`，最后再复验安装路径签名。

替换完成后的任一步骤失败（包括未就绪超时）都会进入回滚分支：先 `bootout`，再原子恢复旧二进制（或删除新文件）与旧 plist，若原先已加载则重新 `bootstrap`；`uninstall()` 则执行 `bootout` 并删除 plist 与外部二进制，保留用户运行时数据目录（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:236-277`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L236-L277)）。

### LaunchAgent plist 合并与严格 launchctl 封装

`writeLaunchAgentPlist()` 生成默认 `ProgramArguments` 与 `EnvironmentVariables`（注入 `CODEBRIDGE_APP_TEAM_ID`、`CODEBRIDGE_APP_BUNDLE_ID` 及可选 Phase 0 调试变量），读取既有 plist 后交由 `LaunchAgentMerge` 合并，写至暂存 plist 并调用 `/usr/bin/plutil -lint` 验证语法通过后再 `Darwin.rename` 落盘（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:281-360`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L281-L360)）。

`LaunchAgentMerge` 将安装器自有参数（`-data-dir`、`-run-dir`、`-log`、`-runtime-db`、`-mcp-socket`、`-host-socket`、`-tunnel-health-socket`、`-tunnel-token-file`、`-tunnel`）与自有环境变量（`CODEBRIDGE_APP_TEAM_ID`、`CODEBRIDGE_APP_BUNDLE_ID`、`CODEBRIDGE_PHASE0_DEBUG`、`CODEBRIDGE_PHASE0_PROBE`）强制替换为新生成值，同时按原顺序保留运维手工配置的隧道变量、代理参数或 provider 二进制路径（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:503-548`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L503-L548)）。

`launchctl(_:timeout:)` 直接以固定路径 `/bin/launchctl`、`PATH=/usr/bin:/bin` 和参数数组拉起进程（禁止经 shell 拼接），默认 15 秒超时并映射为结构化 `DaemonInstallerError.launchctlFailed`；只读探查 `DaemonLaunchctl` 仅解析无环境变量泄露风险的三列表 `launchctl list` 并结合 `ps -p <pid> -o ppid= -o comm=` 前后二次核对 PID，避免使用会暴露敏感作业配置的 `launchctl print`（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:367-438`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L367-L438)）。

## 异步监控链路与 Host IPC 交互

应用在独立后台串行队列上维护三条常驻异步监控链路，并通过 `DaemonClient` 提供按需同步 RPC（均由调用方置于工作队列执行）：

| 组件 | IPC 连接与订阅事件 | 轮询/重连与并发控制 | 状态存储与通知策略 |
|---|---|---|---|
| `ApprovalMonitor` | `HostApprovalFeed` 建立 `role=app`、`["host","runtime","notify"]` 会话，监听 `notify.post`（`kind == approval`）唤醒权威读取（[`desktop/macos/Sources/CodeBridgeApp/ApprovalMonitor.swift:13-83`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ApprovalMonitor.swift#L13-L83)） | 10 秒定时器 + 唤醒合并（`busy`/`again`）+ `generation` UUID 栅栏（[`desktop/macos/Sources/CodeBridgeApp/ApprovalMonitor.swift:169-245`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ApprovalMonitor.swift#L169-L245)） | 通知体刻意不含 selector、Session 或 token；非 `.app` 进程（如 `xctest`）降级为 `UnavailableApprovalNotificationPresenter` |
| `CompletionMonitor` | `HostCompletionFeed` 监听 `notify.post`（`kind == run`）唤醒 `CompletionReadClient` 分页拉取 | 10 秒定时器 + `busy`/`again`/`has_more` 连续续拉 + `generation` 栅栏（[`desktop/macos/Sources/CodeBridgeApp/CompletionMonitor.swift:86-164`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CompletionMonitor.swift#L86-L164)） | 以 socket 路径 SHA-256 持久化 `completion-inbox-<hash>.json`，先落盘再推通知；`store_id` 变更时重置基线避免重放历史 |
| `DotMessageMonitor` | 独立 `HostIPCSession` 监听 `host.message.received` 推送（[`desktop/macos/Sources/CodeBridgeApp/DotMessageMonitor.swift:8-86`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DotMessageMonitor.swift#L8-L86)） | 15 秒断线重连定时器 + `generation` 栅栏 | 已授权时直接投递系统通知横幅，并主线程回调更新菜单栏未读角标与 `DotMessagesViewModel` |
| `DaemonClient` | 每次调用按最小权限创建短连接 `HostIPCClient`：`runtime.health`（`host,runtime`）、`approval_*`（`host,runtime`）、凭据元数据（`local_ui,credentials`）、隧道管理（`host`）（[`desktop/macos/Sources/CodeBridgeApp/DaemonClient.swift:15-89`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonClient.swift#L15-L89)、[`desktop/macos/Sources/CodeBridgeApp/DaemonClient.swift:159-225`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonClient.swift#L159-L225)） | 同步调用，由 `MenuBarController` / `DesktopWorkspaceViewModel` 的串行 `worker` 队列隔离主线程 | 仅作只读观测或显式人工指令传输，校验与权威状态始终留在 `modules/daemon` |

## 扩展点与工程注意事项

- **依赖注入与可测性**：`DesktopWorkspaceViewModel`、`ApprovalMonitor`、`CompletionMonitor`、`RestrictedAppDelegate` 与 `UnattendedPowerManager` 均通过构造参数注入 IO 闭包、Feed 协议或时钟/系统服务，便于单元测试在无真实 `codebridged`、无 `.app` bundle 或无 IOKit 硬件条件下验证状态机。
- **新增工作台分区或 LaunchAgent 参数**：新增主窗口分区需同步更新 `DesktopSection`、`DesktopWorkspaceView` 路由分支以及 `MenuBarController` 的视图菜单快捷键；若为 `codebridged` 新增安装器接管的启动参数或环境变量，必须同步登记到 `LaunchAgentMerge.ownedArgumentFlags` 或 `ownedEnvironmentKeys`，否则升级时会与旧配置产生重复参数（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:503-548`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L503-L548)）。
- **关键安全与体验红线**：
  1. 绝不可绕过 `NSAlert` 显式确认或把 `ApprovalMonitor` / `CompletionMonitor` 的通知横幅变成带敏感参数或快捷同意动作的入口；审批确认倒计时必须以服务端时间戳 + 单调时钟计算。
  2. 隧道密钥不得通过 CLI 参数、plist 或 Host IPC JSON 明文传输，只能经 `0600` 文件路径交付。
  3. 任何直接绑定到 SwiftUI 轮询视图树的文本编辑器都可能破坏东亚输入法组合态，应复用 `IMESafeTextEditor` 并将输入状态与轮询 `ObservableObject` 隔离。
  4. `UNUserNotificationCenter.current()` 在非 `.app` bundle 进程（如 `xctest`）中会抛异常，新监控器或通知发送路径须提供类似 `ApprovalMonitor.defaultPresenter()` 的降级保护。
