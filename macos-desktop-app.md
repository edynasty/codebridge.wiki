# macOS 桌面应用与桌面控制引擎

> 原生 macOS 宿主应用 CodeBridge.app（SwiftUI + AppKit）、纯安全原语库 CodeBridgeComputer、 诊断工具 codebridge-probe 与签名打包流水线；负责桌面工作台、外部 LaunchAgent 后台服务安装、 ScreenCaptureKit 截屏/VideoToolbox 推流、CGEvent 注入与人类接管抢占安全模型。修改 macOS UI、 TCC 权限边界、桌面控制状态机或发版签名流程前应先阅读本条目。

## 职责与模块组成

SwiftPM 包 `CodeBridgeMac`（macOS 13+）组织了原生 macOS 侧的宿主适配层与验证工具（[`desktop/macos/Package.swift:17-84`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L17-L84)）：

- **`CodeBridgeApp`（可执行产物 `CodeBridge`）**：面向用户的菜单栏与桌面工作台应用，持有 macOS TCC 权限（Screen Recording、Accessibility、Input Monitoring），运行本地桌面控制引擎 `ComputerEngine` 与外部后台服务安装器 `DaemonInstaller`。
- **`CodeBridgeComputer`（静态/库目标）**：无副作用的纯安全状态机与输入信任模型（`InputTrustModel`、`ComputerSuspensionModel`、`ActionModel`、`HostEnvironmentModel`、`InputClassifier`），不调用系统抓屏或输入注入 API。
- **`CodeBridgeNativeProbe` / `codebridge-probe`**：只读权限、签名归属、锁屏切换与输入监听诊断工具，核心实现以库目标形式同时被独立 CLI 与 `CodeBridgeApp` 复用。
- **`Building/`**：`CodeBridge.app` 装配、硬运行时签名校验、身份检查与旧包清理脚本。

核心交互关系如下：

```mermaid
flowchart LR
    subgraph App["CodeBridge.app (Signed TCC Holder)"]
        AD["AppDelegate"]
        MB["MenuBarController"]
        UI["DesktopWorkspaceView / ViewModel"]
        DI["DaemonInstaller / LaunchAgentMerge"]
        HR["HostStateReporter"]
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
        D["codebridged (~/Library/Application Support/CodeBridge/bin)"]
    end

    AD --> MB
    AD --> UI
    AD --> HR
    AD --> CE
    MB --> UI
    UI --> DI
    DI -- "SecStaticCode + launchctl" --> D
    HR -- "HostIPCSession (role=app, computer.*)" --> D
    HR <--> CE
    CE --> SC
    CE --> INJ
    CE --> TAP
    CE --> SM
    TAP --> IT
```

## 菜单栏与 NavigationSplitView 工作台架构

### 应用装配与生命周期

`AppDelegate` 在进程内维护单一 `ComputerEngine` 实例作为本地易失控制权仲裁者，并将 `HostEnvironmentObserver.shared` 的环境切换事件（锁屏、屏保、休眠、快速切换用户、显示器变更）绑定到 `engine.applyEnvironmentTransition(_:)`（[`desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift:4-64`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift#L4-L64)）。启动时依次初始化 `UnattendedPowerManager`、`MenuBarController`、`DesktopWorkspaceViewModel` + `DesktopMainWindowController`（当 `mode.hasComputerHost` 为真）、`CompletionMonitor`、`ApprovalMonitor`、`DotMessageMonitor`（当 `mode.hasRuntimeViews` 为真）以及 `HostStateReporter`。

命令行参数支持验收专用模式（`--snapshot-tunnel-window`、`--phase0b-self-synthetic`、`--phase0b-request-permission`）；退出时 `applicationWillTerminate` 先关闭 `hostStateReporter` 使守护进程侧立即感知连接 EOF，再执行 `engine.handleConnectionLoss()` 与 `engine.stopMonitor()` 释放按键并清空会话（[`desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift:65-134`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/AppDelegate.swift#L65-L134)）。

### 菜单栏与六分区工作台

- **菜单栏与兜底窗口**：`MenuBarController` 创建系统 `NSStatusItem`（标识 `codebridge.status`），提供人工紧急停止入口 `emergencyStop()`，并将“隧道设置 / 桌面权限 / 活动日志 / 项目管理”路由到主窗口的对应分区；当主窗口未挂载时回退至独立的 `TunnelWindowController`、`DesktopAccessWindowController`、`RecordsWindowController` 与 `ProjectManagementWindowController`（[`desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift:170-248`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/MenuBarController.swift#L170-L248)）。即使运行在 `.accessory` 菜单栏模式，也会通过 `installEditingMenuIfNeeded()` 安装完整应用菜单以保证 `Cmd+C/V/X/A/Z` 与 `Cmd+1..6` 分区切换可用。
- **工作台骨架**：`DesktopWorkspaceView` 采用 `.balanced` 风格的 `NavigationSplitView`，左侧 `DesktopSidebarView` 按 `Workspace` / `System` 分组展示六大分区，并在底部实时显示守护进程在线状态、TCC 隔离告警与隧道/本地 MCP 就绪状态，以及未读消息和待审批角标；顶部工具栏在 `hasActiveComputerSessions` 时显示红色“停止控制”按钮（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift:6-74`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift#L6-L74)）。
- **概览、活动与 Token 遥测、双向消息**：
  - `.overview`（`DesktopOverviewPane`）聚合三步引导、Host/TCC/隧道健康摘要、本地授权状态、`codebridged mcp-stdio`（可选 `-allow-computer`）配置一键复制，以及近期 MCP 调用 KPI 与 `TelemetryTrendChartView` 趋势图；
  - `.activity` 嵌入 `RecordsRootView` 展示工具调用记录与 Token 遥测；
  - `.messages`（`DesktopMessagesPane`）以 `HSplitView` 组合 `MessagingSidebarSection` 与 `DotMessagesPane` 提供双向消息面板（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift:556-635`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceView.swift#L556-L635)）。
- **状态协调器**：`@MainActor DesktopWorkspaceViewModel` 通过可注入的 Host IPC 客户端（`NativeFileTrustClient`、`NativeShellTrustClient`、`NativeComputerTrustClient`、`ProjectManagementClient`、`DaemonClient`）读写守护进程状态，聚合 `DaemonOverviewSnapshot` 与被动探测的 `MacOSPrivacyPosture`（`CGPreflightScreenCaptureAccess`、`AXIsProcessTrusted`、`CGPreflightListenEventAccess`，绝不自动弹窗授权），并经 Combine 转发子 ViewModel 变更以驱动角标与统计刷新（[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:9-83`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L9-L83)、[`desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift:166-236`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopWorkspaceViewModel.swift#L166-L236)）。
- **项目管理、权限安全与隧道配置**：
  - `.projects`（`DesktopProjectsPane`）管理项目注册、重命名、归档及项目会话；
  - `.permissions`（`DesktopPermissionsPane`）分节管理 Files、Shell、Desktop Access（区分仅观察与观察+控制）及 Browser/待审批入口，展示三项 macOS TCC 状态并深链至系统设置（`Privacy_ScreenCapture`、`Privacy_Accessibility`、`Privacy_ListenEvent`），且列出活动桌面会话的“恢复 Agent / 紧急停止”控制项（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:349-428`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L349-L428)）；
  - `.connections`（`DesktopConnectionsPane`）配置 OpenAI Secure MCP Tunnel 与本地 MCP Stdio JSON；应用隧道密钥时，先写入本地 `0600` 文件（`HostIPCPaths.tunnelAPIKeyPath`），仅向守护进程传递文件路径而不重启 `codebridged` 或中断已有会话（[`desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift:501-580`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DesktopManagementViews.swift#L501-L580)）。

## 外部后台服务安装器（DaemonInstaller）

遵循 F2 外部拓扑约束：App 包内 `Contents/Resources/DaemonPayload/codebridged` 仅作安装源，实际运行副本安装在包外的 `~/Library/Application Support/CodeBridge/bin/codebridged`（由 `DaemonLocationPolicy.isExternal` 强制校验），并注册为用户级 LaunchAgent `~/Library/LaunchAgents/com.codebridge.daemon.plist`。这样 macOS TCC 权限严格归属 `CodeBridge.app`，不会误授予后台进程（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:103-156`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L103-L156)）。

- **安全框架验签**：`verifySignature(at:)` 直接调用 `SecStaticCodeCreateWithPath` 与 `SecStaticCodeCheckValidity`（不解析 `codesign` 文本输出），校验目标标识符为 `com.codebridge.daemon`、非 ad-hoc、满足 Apple 锚定 `PeerRequirement`，且 Team ID 匹配主包 `Info.plist` 中固化的 `CodeBridgeExpectedTeamIdentifier`（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:103-156`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L103-L156)）。
- **事务式安装与回滚**：`install()` 先在 `0700` 权限的 `.install-staging` 中复制并二次验签，备份旧二进制与 plist 后通过 `Darwin.rename` 原子替换，使用严格 argv（无 shell、15s 超时）执行 `launchctl bootout` / `bootstrap` / `kickstart -k`。随后在 15s 窗口内通过带签名校验的 `HostIPCClient`（`role=diagnostics`）轮询 `health`，必须同时满足 `launchctl` PID 一致、`health["status"] == "ok"` 且 `health["computer_tcc"]["safe"] == true` 才算成功，否则自动回滚二进制与 plist 并恢复旧任务（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:162-236`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L162-L236)）。
- **LaunchAgent 生成与配置合并**：`writeLaunchAgentPlist()` 先将 XML 写入暂存文件并用 `/usr/bin/plutil -lint` 校验再原子替换（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:281-351`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L281-L351)）。更新时通过 `LaunchAgentMerge` 合并已有 plist：仅覆盖安装器拥有的 `ownedArgumentFlags`（`-data-dir`、`-run-dir`、`-log`、`-runtime-db`、`-mcp-socket`、`-host-socket`、`-tunnel-health-socket`、`-tunnel-token-file`、`-tunnel`）与 `ownedEnvironmentKeys`（`CODEBRIDGE_APP_TEAM_ID`、`CODEBRIDGE_APP_BUNDLE_ID`、`CODEBRIDGE_PHASE0_DEBUG`、`CODEBRIDGE_PHASE0_PROBE`），完整保留运维手工配置的隧道参数（`CODEBRIDGE_TUNNEL_*`）、代理参数与 provider 路径；只读巡检 `DaemonLaunchctl.inspect` 仅解析三列 `launchctl list` 与 `ps -o ppid= -o comm=`，不调用可能泄露环境变量的 `launchctl print`（[`desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift:481-548`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/DaemonInstaller.swift#L481-L548)）。

## 桌面控制引擎（ComputerEngine）与 Host IPC 桥接

### 全双工状态上报与 RPC 服务

`HostStateReporter` 通过 `modules/codebridgeipc` 建立单一持久化全双工 `HostIPCSession`（`role=app`，协商能力 `computer_state`、`computer`、`credentials`）。每次建连先发送 `reason=.reset`（`sequence=1`）的全量状态快照并等待 10s ACK；连接断开或超时即调用 `engine.handleConnectionLoss()` 清空全部会话并刷新 `arbiterInstance`（[`desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift:116-192`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift#L116-L192)）。当守护进程授予 `computer` 能力时，注册 `computer.targets`、`open_session`、`observe`、`act`、`preview_start`、`preview_frame`、`preview_event`、`preview_stop`、`control`、`close_session` 处理器，并附带二进制帧附件（`image/png`、`image/jpeg`、`video/h264`）（[`desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift:308-380`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/HostStateReporter.swift#L308-L380)）。

### 会话、截屏、推流、注入与输入监听

- **串行仲裁核心**：`ComputerEngine` 在单一串行队列 `com.codebridge.app.computer-engine` 上管理会话字典、`arbiterInstance`、`ScreenGeometry`、`CGEventInjector` 与 `LocalInputQuietGate`。仅当 `open_session` 包含 `computer.input` 授权时才延迟启动 `TapMonitor`，纯观察模式不触发 Input Monitoring 权限需求（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:33-106`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L33-L106)、[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:217-295`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L217-L295)）。
- **ScreenCaptureKit 静帧截屏**：`ScreenCapture.captureStill` 先以 `CGPreflightScreenCaptureAccess()` 快速失败闭合，再用一次性 `SCStream`（过滤自身进程窗口）获取带 `SCFrameStatus` 的样本——忽略 `idle`、拒绝 `blank`/`suspended`/`stopped`，仅接受 `complete`/`started`，长边上限 `2048px`，在内存中优先编码 PNG，超 `4 MiB` 时依次降级为 `0.82/0.68/0.50` JPEG，不落盘（[`desktop/macos/Sources/CodeBridgeApp/ScreenCapture.swift:50-114`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ScreenCapture.swift#L50-L114)）。
- **VideoToolbox H.264 实时推流**：`PreviewStreamer` 使用 `SCStream`（`420YpCbCr8BiPlanarVideoRange`、`12fps`、分辨率经 `level31Shape` 约束在 `<= 3600` 宏块且宽 `<= 1280` 以匹配 WebRTC H.264 Main Level 3.1）送入 `VTCompressionSession`（`RealTime=true`、`AverageBitRate=500_000`、`MaxKeyFrameInterval=24`、`AllowFrameReordering=false`），在关键帧前拼接 SPS/PPS 转为 Annex-B，并维护上限 30 帧的内存暂存队列供守护进程 `computer.preview_frame` 长轮询消费（[`desktop/macos/Sources/CodeBridgeApp/PreviewStreamer.swift:171-236`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/PreviewStreamer.swift#L171-L236)）。
- **逐事件实时重校验与 CGEvent 注入**：`handleAct` 在批次内对每个动作实时重检环境可用性、监听健康、安全输入态（`IsSecureEventInputEnabled()`）、帧有效期（`maxFrameAge = 30s`）、指针落点命中应用（`ScopeProbe.appUnderPointer`）以及键盘前台/焦点应用（`ScopeProbe.frontmostApp`/`focusedApp`），任一失败即中止批次并释放按住状态（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:417-492`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L417-L492)）。`CGEventInjector` 在独立串行队列上将鼠标、滚轮、按键与按字形簇分片（`<= 20` UTF-16 单元）的 Unicode 文本投递到 `.cghidEventTap`，为每个事件写入 `.eventSourceUserData = marker` 并追踪 `heldButtons`/`heldKeys`/`currentFlags`；在中止、抢占、关会话或 IPC 断开时由 `releaseHeldInput()` 发送带同一标记的抬起事件清理（[`desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift:45-112`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift#L45-L112)、[`desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift:155-200`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift#L155-L200)）。
- **TapMonitor 物理输入监听**：`TapMonitor` 在验证 `CGPreflightListenEventAccess()` 后安装 `.listenOnly` 级 `CGEvent.tapCreate(.cgSessionEventTap)`，并在专用 `Thread` 中运行 `CFRunLoopRun()`（防止 GCD 线程无 RunLoop 导致事件永不送达）（[`desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift:60-106`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift#L60-L106)）。收到 `tapDisabledByTimeout` / `tapDisabledByUserInput` 时立即触发 `onDisabled`（引擎以 `.permissionRevoked` 挂起全部会话）；其余输入事件送入 `InputTrustClassifier` 判定，非自注入事件即刻触发 `preemptAll(.localInputPreemption)`（[`desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift:125-154`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift#L125-L154)）。
- **控制权与远程接管规则**：`handleControl` 的 `acquire_agent` 要求监听可用、`inputGate.isQuiet` 静默窗口已过、无其他 `.human` 会话且引用了最新帧，获权后会挂起先前持有 `.agent` 的旧会话以保证单控制者；`resume_agent` 仅允许 `actor == "human"`（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:518-597`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L518-L597)）。`handlePreviewEvent` 处理远程人类 `pause`、`takeover`（若存在需本地人工恢复的会话则拒绝）、`resume_agent`、`stop`、`link_lost`（断链将 `.human` 降回 `.none` 而绝不自动交回 `.agent`）与实时重校验后的远程 `input`（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:817-896`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L817-L896)）。

## CodeBridgeComputer 双类输入信任与抢占安全模型

- **双类输入信任模型（`InputTrustModel`）**：由于 macOS 公开 API 可证明事件发送者 PID（`kCGEventSourceUnixProcessID`）与自定义用户数据（`kCGEventSourceUserData`），但无法可靠区分真实硬件与伪装硬件源的第三方合成事件，因此只划分两类：`selfSynthetic`（同时满足 `sourceProcessID == engineProcessID` 且 `sourceUserData == marker.value`）与 `nonSelfInput`（硬件 `pid=0`、其他进程、本进程缺失或伪造标记、负 PID 等一切情况）。任何 `nonSelfInput` 均返回 `.preemptNonSelf`，未知来源绝不降级放行（[`desktop/macos/Sources/CodeBridgeComputer/InputTrustModel.swift:21-90`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeComputer/InputTrustModel.swift#L21-L90)）。
- **会话挂起与人类接管状态机（`ComputerSuspensionModel`）**：跟踪 `state`（`starting`/`active`/`suspended`/`closed`/`failed`）、`controller`（`none`/`agent`/`human`）、单调递增的 `controllerEpoch`、`geometryGeneration`、`FrameStamp` 有效性（校验 `arbiterInstance`、epoch、几何代际及非负帧龄 `<= maxFrameAge`，防御时钟回拨）以及 `humanHold`（[`desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift:146-225`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift#L146-L225)）。
- **抢占与恢复不变量**：`suspend(reason:)` 清空控制者、帧缓存与排队动作，同时递增 `controllerEpoch` 与 `geometryGeneration`；对于 `emergencyStop`、`localInputPreemption`、`remotePause`、`remoteLinkLoss` 或原控制者为 `.human` 的切换会置位 `humanHold`。`permitsRemoteResume` 禁止在本地抢占或紧急停止后经远程恢复；`resumeAfterQuietLocalInput` 仅能解除 `.localInputPreemption` 且要求静默窗口期满并附带新观测帧，绝不能解除 `emergencyStop` 或 `remotePause`（[`desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift:302-380`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeComputer/SuspensionModel.swift#L302-L380)）。

## codebridge-probe 诊断工具与签名打包脚本

- **`codebridge-probe` 诊断套件**：`ProbeRunner.run(options:)` 支持 `permissions`、`screen`、`accessibility`、`signing`、`native-host`、`harness`、`lock-state`、`input-monitor`、`files-folders`、`all`、`list` 等子探针，输出带 `observed` / `untested` / `blocked` 分段的 `Phase0ProbeReport`。其中 `permissions` 被动检测截屏、辅助功能、受保护目录只读状态及 `CGPreflightListenEventAccess` / `CGPreflightPostEventAccess` / `IsSecureEventInputEnabled`；`signing` 输出本进程与父进程签名标识符、Team ID、cdhash 与有效性（[`desktop/macos/Sources/codebridge-probe/ProbeRunner.swift:43-122`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/codebridge-probe/ProbeRunner.swift#L43-L122)）；`lock-state` 观测系统锁屏/休眠/切换并运行状态机演练，`input-monitor` 验证只读事件监听投递与抢占判定（[`desktop/macos/Sources/codebridge-probe/ProbeRunner.swift:149-205`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/codebridge-probe/ProbeRunner.swift#L149-L205)）。
- **签名与打包脚本（`build-app.sh`）**：默认要求本机存在真实 `Apple Development:` 或 `Developer ID Application:` 证书且实测 Team ID 与配置一致（拒绝 ad-hoc 伪装和偏离 `com.codebridge.app` 的标识符）；脚本执行 `swift build`，组装 `CodeBridge.app`（含 `CodeBridge`、`codebridge-probe`、可选 `Contents/Resources/DaemonPayload/codebridged`，以及同时兼容 SwiftPM 嵌套 `Contents/Resources/` 与扁平布局的 `en.lproj`/`zh-Hans.lproj` 本地化目录）（[`desktop/macos/Building/build-app.sh:90-169`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L90-L169)）；开发用 `--unsigned-dev` 会显式写入 `UNSIGNED-DEV-BUILD.txt` 标记其不可用于 TCC、LaunchAgent 或目录授权证据，随后生成并经 `plutil -lint` 校验 `Info.plist` 与图标（[`desktop/macos/Building/build-app.sh:171-212`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L171-L212)）；正式模式按“内层优先”顺序以 `--options runtime --timestamp` 签名 `com.codebridge.probe`、`com.codebridge.daemon` 与主包 `com.codebridge.app`，并以 `codesign --verify --deep --strict --test-requirement` 强校验 Apple 锚定与 `leaf[subject.OU]`（`--unsigned-dev` 构建允许 `codesign -dv`/`-d -r-` 探查失败跳过）（[`desktop/macos/Building/build-app.sh:214-249`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L214-L249)）。同目录还提供 `check-signing-identity.sh`、`smoke-native.sh`、`cleanup-stale-apps.sh` 与 `generate-app-icon.swift` 辅助验收和清理。

## 扩展点与常见陷阱

- **扩展点**：新增桌面工作台分区需同步扩展 `DesktopSection`、`DesktopWorkspaceView.detailContent`、`DesktopWorkspaceViewModel.refresh(section:)` 与 `MenuBarController` 路由；新增 `computer.*` 操作需同时更新 `modules/codebridgeipc` 协议定义、`HostStateReporter.registerEngineHandlers` 与 `ComputerEngine` 串行处理器；新增安装器托管的 LaunchAgent 参数或环境变量必须加入 `LaunchAgentMerge.ownedArgumentFlags` / `ownedEnvironmentKeys`，否则升级时会与旧值重复。
- **常见陷阱**：
  - **TapMonitor 线程模型**：事件监听源必须挂在独立线程的 `CFRunLoopRun()` 上，挂到 GCD 队列会导致 tap 静默不回调、物理接管失效（[`desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift:60-106`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/TapMonitor.swift#L60-L106)）。
  - **SIGKILL 残留按键**：若 `CodeBridge.app` 在注入中途被 `SIGKILL` 强杀，OS 不会自动补发 `CGEvent` 抬起事件，已按下的键/鼠标按钮可能保持按下直至下一次真实输入（[`desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift:155-200`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/CGEventInjector.swift#L155-L200)）。
  - **显示器重配置回调递归**：`ScreenGeometry` 的变更回调中只能调用 `suspendAll(.displayChange)`，不可经 `applyEnvironmentTransition` 再次触发几何代际通知，否则会无限递归爆栈（[`desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift:33-106`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/ComputerEngine.swift#L33-L106)）。
  - **SCStreamOutput 弱引用**：`ScreenCaptureKit` 不强持有 `SCStreamOutput`，`PreviewStreamer` 必须持久保留 `streamOutput` 强引用，并在 `stop()` 时与 `streamQueue` 同步销毁 `VTCompressionSession`（[`desktop/macos/Sources/CodeBridgeApp/PreviewStreamer.swift:171-236`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeApp/PreviewStreamer.swift#L171-L236)）。
  - **未签名构建不可做 TCC 验收**：`--unsigned-dev` 或 ad-hoc 签名产物会被 `codebridged` 拒绝 `role=app` 握手，且无法用于 TCC 权限归属或 `DaemonInstaller` 验证（[`desktop/macos/Building/build-app.sh:90-169`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L90-L169)、[`desktop/macos/Building/build-app.sh:171-212`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L171-L212)）。
