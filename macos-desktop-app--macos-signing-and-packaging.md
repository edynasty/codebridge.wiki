# 应用签名、打包与本地冒烟脚本

> 描述 CodeBridge.app 从 SwiftPM 多目标构建、证书与 launchd gui 域预检、嵌套优先代码签名与 DaemonPayload 嵌入，到历史应用包安全隔离清理及本地只读探针/Host IPC 冒烟验证的完整流水线。 修改 macOS 打包脚本、签名校验策略、Info.plist 权限文案、应用图标或本地验收流程前应阅读本条目。

## 流程总览

`desktop/macos/Building/` 维护 macOS 宿主应用 `CodeBridge.app` 的完整构建、签名、图标生成、历史包清理与本地冒烟脚本，上游衔接 `desktop/macos/Package.swift` 的 SwiftPM 多目标定义，下游产出可被 `CodeBridgeApp` 内的 `DaemonInstaller` 与 `Phase0BAcceptance`（参见 `macos-desktop-app`）消费的已封签应用包或开发态应用包。

```mermaid
flowchart TD
    PRE["1. check-signing-identity.sh (证书 / 环境变量 / launchd gui 域预检)"]
    ICON["可选: generate-app-icon.swift (iconutil 生成 AppIcon.icns)"]
    SPM["2. swift build CodeBridgeMac (CodeBridge + codebridge-probe + Resource Bundle)"]
    BUILD["3. build-app.sh (Identity 试签 / 组装 .app / DaemonPayload / Info.plist 渲染)"]
    SIGN["4. 嵌套优先 codesign (probe -> daemon -> app) + subject.OU 复验"]
    CLEAN["5. cleanup-stale-apps.sh + tools/appcleanup (预检 -> 隔离 -> 复验/回滚 -> 清理)"]
    SMOKE["6. smoke-native.sh (swift test + 8 项 JSON 探针 + Host IPC 握手)"]

    PRE --> BUILD
    ICON -.-> BUILD
    SPM --> BUILD
    BUILD --> SIGN
    SIGN --> CLEAN
    SIGN --> SMOKE
```

## 步骤 1：SwiftPM 多目标构建定义

`desktop/macos/Package.swift` 定义了名为 `CodeBridgeMac` 的 Swift 5.9 包，默认本地化语言为 `en`，最低部署平台为 `.macOS(.v13)`（[`desktop/macos/Package.swift:17-68`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L17-L68)）。

- **对外产物（5 个 `products`）**：3 个库 `CodeBridgeIPC`、`CodeBridgeComputer`、`CodeBridgeComputerSpike`，以及 2 个可执行文件 `codebridge-probe` 与 `CodeBridge`（对应 `CodeBridgeApp` 目标）（[`desktop/macos/Package.swift:23-29`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L23-L29)）。
- **目标依赖分层（6 个源码 `targets`）**：
  - `CodeBridgeIPC`（`Sources/CodeBridgeIPC`）无内部依赖；`CodeBridgeComputer` 依赖 `CodeBridgeIPC`；`CodeBridgeComputerSpike` 依赖前两者（[`desktop/macos/Package.swift:31-44`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L31-L44)）。
  - `CodeBridgeNativeProbe` 编译 `Sources/codebridge-probe` 中除 `main.swift` 外的全部探针实现并依赖上述 3 个库；可执行目标 `codebridge-probe` 仅编译 `main.swift` 并链接 `CodeBridgeNativeProbe`（[`desktop/macos/Package.swift:45-62`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L45-L62)）。
  - `CodeBridgeApp` 依赖上述 4 个库目标，并通过 `resources: [.process("Resources")]` 生成资源包 `CodeBridgeMac_CodeBridgeApp.bundle`（[`desktop/macos/Package.swift:63-68`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L63-L68)）。
- **测试目标（3 个 `testTargets`）**：`CodeBridgeIPCTests`、`CodeBridgeAppTests`、`CodeBridgeComputerTests`，供 `swift test` 执行（[`desktop/macos/Package.swift:69-85`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L69-L85)）。

## 步骤 2：证书与 launchd gui 域预检

在正式打包或 TCC/LaunchAgent 验收前，可运行只读脚本 `desktop/macos/Building/check-signing-identity.sh`（不写入文件、不请求权限、不触碰 TCC 数据库）（[`desktop/macos/Building/check-signing-identity.sh:7-36`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/check-signing-identity.sh#L7-L36)）：

1. 输出宿主 macOS 版本（`sw_vers`）与架构（`uname -m`），并调用 `security find-identity -v -p codesigning` 枚举有效代码签名证书；若输出包含 `0 valid identities found`，则打印 `SIGNED_TCC_BLOCKED_EXTERNAL` 阻塞提示（[`desktop/macos/Building/check-signing-identity.sh:7-18`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/check-signing-identity.sh#L7-L18)）。
2. 检查并打印 8 个签名与 Phase 0 相关环境变量：`CODEBRIDGE_TEAM_ID`、`CODEBRIDGE_SIGNING_IDENTITY`、`CODEBRIDGE_EXPECT_TEAM_ID`、`CODEBRIDGE_EXPECT_APP_SIGNING_ID`、`CODEBRIDGE_EXPECT_DAEMON_SIGNING_ID`、`CODEBRIDGE_PHASE0_DEBUG`、`CODEBRIDGE_PHASE0_PROBE`、`CODEBRIDGE_HOSTIPC_SOCKET`（[`desktop/macos/Building/check-signing-identity.sh:20-31`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/check-signing-identity.sh#L20-L31)）。
3. 通过 `launchctl print "gui/${uid}"` 校验当前用户的 `launchd gui/<uid>` 域是否存在（[`desktop/macos/Building/check-signing-identity.sh:33-36`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/check-signing-identity.sh#L33-L36)）。
4. 若命令行传入二进制或 `.app` 路径参数，则逐一运行 `codesign -dv --verbose=4`、`codesign -d -r-`、`codesign --verify --deep --strict --verbose=4`，并对非目录文件输出 `shasum -a 256` 摘要（[`desktop/macos/Building/check-signing-identity.sh:38-57`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/check-signing-identity.sh#L38-L57)）。

## 步骤 3：CodeBridge.app 签名校验、载荷组装与封签

`desktop/macos/Building/build-app.sh` 负责把 SwiftPM 产物组装并封签为 `${OUTPUT_DIR}/CodeBridge.app`（默认输出目录 `desktop/macos/build`，默认版本 `0.1.0`、构建号 `phase0`、配置 `release`、`BUNDLE_ID="com.codebridge.app"`）（[`desktop/macos/Building/build-app.sh:14-79`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L14-L79)）。

### 3.1 参数校验与签名身份试签

1. 解析选项 `--sign-identity`、`--team-id`、`--daemon`、`--embed-phase0-env`、`--display-name`、`--unsigned-dev`、`--bundle-id`、`--version`、`--build-number`、`--configuration`、`--output-dir`，并支持从 `CODEBRIDGE_SIGNING_IDENTITY` 和 `CODEBRIDGE_TEAM_ID` 读取默认值（[`desktop/macos/Building/build-app.sh:18-69`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L18-L69)）。
2. 前置强校验：`--display-name` 仅允许在带签名的 `--embed-phase0-env` 验收构建中使用；若指定 `--daemon`，目标文件必须具备可执行权限（[`desktop/macos/Building/build-app.sh:71-79`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L71-L79)）。
3. 枚举 `security find-identity -v -p codesigning`（失败或 `0 valid identities found` 时输出 `SIGNED_TCC_BLOCKED_EXTERNAL` 并以退出码 `2` 中止）。未显式传入签名身份时，按 **优先 `Apple Development:`、其次 `Developer ID Application:`** 的顺序提取 40 位十六进制指纹（[`desktop/macos/Building/build-app.sh:81-105`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L81-L105)）。
4. 签名模式下拒绝空身份、ad-hoc 身份 `-` 以及非 `com.codebridge.app` 的 `BUNDLE_ID`。随后在临时目录拷贝 `/usr/bin/true` 作为 `identity-check`，以 `com.codebridge.identity-check` 试签并校验 `--test-requirement '=anchor apple generic'`，从 `codesign -dv --verbose=4` 确认 `Authority=` 仅属于 `Apple Development:` 或 `Developer ID Application:`，再提取实测 `TeamIdentifier=`；若缺失、`not set` 或与配置的 `TEAM_ID` 不一致则拒绝继续构建（[`desktop/macos/Building/build-app.sh:106-129`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L106-L129)）。

### 3.2 SwiftPM 编译、载荷嵌入与本地化拷贝

1. 清空 `desktop/macos/.build`，执行 `swift build -c "${CONFIGURATION}" --package-path "${PACKAGE_DIR}"` 并通过 `--show-bin-path` 定位产物目录（[`desktop/macos/Building/build-app.sh:134-136`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L134-L136)）。
2. 重建 `CodeBridge.app/Contents/{MacOS,Resources}`，复制并赋权 `Contents/MacOS/CodeBridge` 与 `Contents/MacOS/codebridge-probe`（[`desktop/macos/Building/build-app.sh:138-145`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L138-L145)）。
3. 若传入 `--daemon <path>`，则创建 `Contents/Resources/DaemonPayload/` 并拷入 `codebridged`（`chmod +x`），标记 `DAEMON_EMBEDDED="true"`。该文件仅作为外部 LaunchAgent 的安装源载荷，严禁在 `Contents/MacOS` 或 `Contents/Library` 下放置守护进程或启动作业（[`desktop/macos/Building/build-app.sh:147-154`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L147-L154)）。
4. 拷贝 `CodeBridgeMac_CodeBridgeApp.bundle` 到 `Contents/Resources/`，并强制检查 `en.lproj` 与 `zh-Hans.lproj`（依次探测 `CodeBridgeMac_CodeBridgeApp.bundle/Contents/Resources/` 嵌套布局与 `CodeBridgeMac_CodeBridgeApp.bundle/` 扁平根目录）存在后一并复制到顶层 `Contents/Resources/`（任一缺失直接退出码 `2`）（[`desktop/macos/Building/build-app.sh:155-169`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L155-L169)）。

### 3.3 `--unsigned-dev` 与 `--embed-phase0-env` 验收构建差异

| 构建模式 / 选项 | `CodeBridgeBuildKind` | `CodeBridgeUnsignedDevBuild` | `CodeBridgePhase0Debug` | 签名与附加行为 |
| --- | --- | --- | --- | --- |
| 默认正式签名构建 | `signed` | `false` | `false` | 校验真实 Apple 证书与 Team ID，执行嵌套封签与严格验签 |
| `--embed-phase0-env`（签名验收） | `signed` | `false` | `true` | 写入封签调试标记供外部 LaunchAgent 验收；允许配对 `--display-name` 覆写 `CFBundleName` 并插入 `CFBundleDisplayName`（不改变路径、可执行文件名与签名 ID） |
| `--unsigned-dev`（开发组装） | `unsigned-dev` | `true` | `false`（或 `true`） | 强制清空 `TEAM_ID=""`，不执行 `codesign`（不伪造 ad-hoc 签名），写入 `Contents/Resources/UNSIGNED-DEV-BUILD.txt` 声明不可作为 TCC / LaunchAgent / 受保护目录授权证据 |

以上逻辑通过 `sed` 渲染 `Info.plist.in`、调用 `plutil` 写入 `CFBundleName`/`CFBundleDisplayName`/`CodeBridgePhase0Debug`，并在存在 `desktop/macos/Building/AppIcon.icns` 时拷贝图标并写入 `CFBundleIconFile`/`CFBundleIconName`（均为 `AppIcon`），最后以 `plutil -lint` 校验 plist 语法（[`desktop/macos/Building/build-app.sh:171-212`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L171-L212)）。

### 3.4 嵌套优先封签与签名树复验

签名模式下严格遵循**由内向外（nested first）**的顺序，以 `codesign --force --options runtime --timestamp`（启用 Hardened Runtime 与安全时间戳）封签三类目标（[`desktop/macos/Building/build-app.sh:214-227`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L214-L227)）：

1. `Contents/MacOS/codebridge-probe` → `--identifier "com.codebridge.probe"`
2. `Contents/Resources/DaemonPayload/codebridged`（仅当 `DAEMON_EMBEDDED == "true"`）→ `--identifier "com.codebridge.daemon"`
3. 外层 `CodeBridge.app` → `--identifier "${BUNDLE_ID}"`（即 `com.codebridge.app`）

封签后对上述三项依次运行 `codesign -dv --verbose=4` 与 `codesign -d -r-`（`--unsigned-dev` 模式下以 `|| [[ "${UNSIGNED_DEV}" -eq 1 ]]` 放行非零退出）；在签名模式下逐项执行 `codesign --verify --deep --strict --verbose=4 --test-requirement '=anchor apple generic and identifier "<expected_id>" and certificate leaf[subject.OU] = "<TEAM_ID>"'`，并对非目录二进制输出 `shasum -a 256`（[`desktop/macos/Building/build-app.sh:229-264`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L229-L264)）。

## Info.plist 权限模板与图标生成机制

### Info.plist.in 模板字段

`desktop/macos/Building/Info.plist.in` 包含 4 类关键配置（[`desktop/macos/Building/Info.plist.in:1-55`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/Info.plist.in#L1-L55)）：

- **基础应用属性**：`CFBundleDevelopmentRegion`（`en`）、`CFBundleLocalizations`（`en`、`zh-Hans`）、`CFBundleExecutable`（`CodeBridge`）、`CFBundlePackageType`（`APPL`）、`LSMinimumSystemVersion`（`13.0`）、`LSApplicationCategoryType`（`public.app-category.developer-tools`）。
- **进程驻留属性**：`LSUIElement`、`NSSupportsAutomaticTermination`、`NSSupportsSuddenTermination` 均为 `false`，`NSHighResolutionCapable` 为 `true`。
- **TCC 权限用途说明**：声明桌面/文稿/下载三个受保护目录访问文案（`NSDesktopFolderUsageDescription`、`NSDocumentsFolderUsageDescription`、`NSDownloadsFolderUsageDescription`）以及屏幕录制文案（`NSScreenCaptureUsageDescription`）。
- **CodeBridge 校验元数据**：占位替换键 `CodeBridgeBuildKind`（`__BUILD_KIND__`）、`CodeBridgeUnsignedDevBuild`（`__UNSIGNED_MARKER_VALUE__`）、`CodeBridgeExpectedTeamIdentifier`（`__TEAM_ID__`），以及固定声明的 `CodeBridgeExpectedDaemonSigningIdentifier`（`com.codebridge.daemon`），用于运行时对端身份核验（参见 `host-ipc-protocol/swift-session-and-peer-trust`）。

### generate-app-icon.swift 图标生成

`desktop/macos/Building/generate-app-icon.swift` 是一个基于 `AppKit`/`CoreGraphics` 的独立图标生成脚本，支持命名参数 `--source <path>`、`--out <path>`（默认 `AppIcon.icns`）、`--preview <path>` 与可重复的 `--png <size>:<path>`（为 web/Windows/plugin 资源使用紧凑 `0.025` squircle 边距），并保留位置参数 `[outIcns]` 与可选 `[previewPNG]` 作为回退覆盖（[`desktop/macos/Building/generate-app-icon.swift:355-434`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/generate-app-icon.swift#L355-L434)）：

1. `createAppleSquirclePath(in:exponent:steps:)` 按超椭圆指数 `n = 4.6`、240 段采样生成连续苹果 squircle 轮廓；`loadSourceCGImage(path:)` 负责将 `--source` 图片解码为 `CGImage`（加载失败抛 `NSError` code `2`，解码失败抛 code `3`）（[`desktop/macos/Building/generate-app-icon.swift:8-41`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/generate-app-icon.swift#L8-L41)）。
2. `renderIcon(pixelSize:sourceImage:insetFraction:)` 默认以 `insetFraction = 0.0976`（约 `9.76%` 安全边距，1024px 画布内为 824px）在 8-bit RGBA `NSBitmapImageRep` 上计算 squircle 区域，仅在 `insetFraction >= 0.05` 时绘制外阴影（避免紧凑 PNG 裁剪阴影），裁剪至 squircle 后按是否传入 `sourceImage` 走两条绘制路径：传入时将源图居中按 `max` 比例等比铺满（aspect-fill）裁剪区（[`desktop/macos/Building/generate-app-icon.swift:43-107`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/generate-app-icon.swift#L43-L107)）。
3. 省略 `--source` 时回退到程序化矢量图标：依次叠加午夜蓝纵向背景渐变、顶部天蓝径向光晕与 `pixelSize >= 64` 时才绘制的 6×6 极细网格（[`desktop/macos/Building/generate-app-icon.swift:108-162`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/generate-app-icon.swift#L108-L162)）、发光贝塞尔桥拱与下部桥面横梁（[`desktop/macos/Building/generate-app-icon.swift:164-243`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/generate-app-icon.swift#L164-L243)），以及白色 `<`/`>` 代码折角与带暗色分离环的桥顶发光信标（[`desktop/macos/Building/generate-app-icon.swift:245-310`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/generate-app-icon.swift#L245-L310)）。
4. 两条路径最后都会统一叠加苹果玻璃高光内边框，并由 `savePNG(_:to:)` 自动创建父目录后写出 PNG（[`desktop/macos/Building/generate-app-icon.swift:313-353`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/generate-app-icon.swift#L313-L353)）。
5. 主流程在系统临时目录创建 `codebridge-icon-<UUID>.iconset`（退出时 `defer` 自动清理），以 `insetFraction: 0.0976` 渲染全部 10 组 macOS 标准尺寸（`icon_16x16.png` 至 `icon_512x512@2x.png` 即 1024px）并可选导出 1024px 预览图，再按 `inset: 0.025` 生成全部 `--png` 额外资源（格式非法或尺寸非整数时忽略），最后调用 `/usr/bin/iconutil -c icns <iconset> -o <outIcns>` 编译为 `AppIcon.icns`（非零退出时以退出码 `1` 终止）（[`desktop/macos/Building/generate-app-icon.swift:355-434`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/generate-app-icon.swift#L355-L434)）。编译后的 `desktop/macos/Building/AppIcon.icns` 提交于同目录供 `build-app.sh` 自动嵌入。

## 历史应用包安全隔离与回滚清理

`desktop/macos/Building/cleanup-stale-apps.sh` 联合 Go 工具 `tools/appcleanup`（参见 `modules/tools`）清理 `/Applications` 下的历史临时应用包，强制保护正式应用 `/Applications/CodeBridge.app`（[`desktop/macos/Building/cleanup-stale-apps.sh:11-68`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/cleanup-stale-apps.sh#L11-L68)）：

- **显式候选白名单**：仅操作硬编码的 4 个经评审包名（`.CodeBridge-approvals-0689776.app`、`.CodeBridge-review-44a4fd5.app`、`.CodeBridge-pre-native-pi-80f01e8.app`、`.CodeBridge-pre-ux-e4e1026.app`），禁止使用通配符（[`desktop/macos/Building/cleanup-stale-apps.sh:16-22`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/cleanup-stale-apps.sh#L16-L22)）。
- **正式应用健康门禁（`verify_formal_app`）**：依次验证 `/Applications/CodeBridge.app` 存在、通过 `/usr/bin/codesign --verify --deep --strict`、定位可执行 `codebridged`（优先 `~/Library/Application Support/CodeBridge/bin/codebridged`，回退仓库 `bin/codebridged`）、`/usr/bin/pgrep -f` 确认正式应用进程存活，并调用 `codebridged ctl health` 断言 JSON 中 `status == "ok"` 且 `tunnel.state == "running"`（[`desktop/macos/Building/cleanup-stale-apps.sh:13-14`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/cleanup-stale-apps.sh#L13-L14)、[`desktop/macos/Building/cleanup-stale-apps.sh:47-68`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/cleanup-stale-apps.sh#L47-L68)）。
- **Go 引擎硬防护（`tools/appcleanup/main.go`）**：
  - `resolveCandidate` 与 `resolveBatch` 拒绝越界路径、非直接子项、正式应用 `CodeBridge.app`、符号链接、不符合 `.CodeBridge*.app` 的名称，以及未传 `--allow-rollback` 时的 `.CodeBridge.app.previous`；批次名须匹配 `^\d{8}T\d{6}Z-\d+$`（[`tools/appcleanup/main.go:140-204`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L140-L204)）。
  - `engine.quarantine` 在移动前检查候选无运行中进程（`ps -axo pid=,command=`）且未被 `~/Library/LaunchAgents`、`desktop/macos/Building`、`.github` 等目录引用（排除脚本自身 `--ignore-reference cleanup-stale-apps.sh`），核验正式应用存在后创建批次目录（默认位于 `~/Library/Caches/com.codebridge.app/app-cleanup`，见 [`tools/appcleanup/main.go:625-639`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L625-L639)），写入 `.codebridge-app-cleanup.json` 清单；中途任一步失败则自动逆序将已移动包迁回原位（[`tools/appcleanup/main.go:310-388`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L310-L388)）。
  - `engine.restore` 校验清单根路径与目标非覆盖约束，恢复失败时自动重新隔离已迁回项；`engine.purge` 要求批次目录内存在合法清单文件才执行彻底删除（[`tools/appcleanup/main.go:405-463`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L405-L463)）。
- **三种执行模式**：默认只读 `inspect`；`--restore <batch>` 执行恢复并调用 `verify_formal_app`；`--apply` 依次执行 `inspect` → `preflight`（`verify_formal_app`）→ `quarantine --json` → `post-quarantine verification`（若 `verify_formal_app` 失败则自动调用 `restore --batch "${BATCH}"` 并以退出码 `1` 终止）→ `purge` → `final verification`（[`desktop/macos/Building/cleanup-stale-apps.sh:70-128`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/cleanup-stale-apps.sh#L70-L128)）。

## 本地只读冒烟与 Host IPC 握手验证

`desktop/macos/Building/smoke-native.sh` 执行对宿主机完全只读的原生冒烟验证（不请求 TCC 权限、不注入输入、不锁屏/休眠、不写受保护目录），默认输出目录为 `desktop/macos/build/smoke`（可通过首参数覆盖），默认编译配置 `CONFIGURATION=release`（[`desktop/macos/Building/smoke-native.sh:10-43`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/smoke-native.sh#L10-L43)）：

1. **编译与单元测试**：记录 `sw_vers`/`uname -m`，运行 `swift build -c "${CONFIGURATION}" --package-path "${PACKAGE_DIR}"` 构建并定位 `codebridge-probe`，随后执行 `swift test --package-path "${PACKAGE_DIR}"` 运行纯模型单元测试（截取末 20 行输出）（[`desktop/macos/Building/smoke-native.sh:17-32`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/smoke-native.sh#L17-L32)）。
2. **8 项只读探针 JSON 报告**：循环执行 `codebridge-probe` 的 8 个子命令：`list`、`permissions`、`signing`、`native-host`、`harness`、`all`、`lock-state`、`input-monitor`，均以 `--json --pretty --output "${OUT_DIR}/${probe}.json"` 落盘；单个探针非零退出仅记录退出码，不中断其余探针（[`desktop/macos/Building/smoke-native.sh:34-43`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/smoke-native.sh#L34-L43)）。
3. **条件化 Host IPC 握手冒烟**：检测 `${CODEBRIDGE_HOSTIPC_SOCKET:-~/Library/Application Support/CodeBridge/run/hostipc.sock}` 是否为 Unix 域套接字（`-S`）。若存在，则临时关闭 `set -e`，默认设置 `CODEBRIDGE_HOSTIPC_ALLOW_UNVERIFIED_DAEMON_PEER=1`，分别以 `--handshake-role diagnostics` 与 `--handshake-role app` 执行握手并将报告写入 `handshake-diagnostics.json` 与 `handshake-app.json`；若套接字不存在则跳过并提示先启动 `codebridged`（[`desktop/macos/Building/smoke-native.sh:45-59`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/smoke-native.sh#L45-L59)）。
4. **报告摘要汇总**：遍历 `${OUT_DIR}/*.json`，调用 `python3` 提取含 `findings` 字段报告中 `observed`、`untested`、`blocked` 三个列表的前 6 项输出总览（[`desktop/macos/Building/smoke-native.sh:62-84`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/smoke-native.sh#L62-L84)）。

## 本地原子部署、守护进程同步与历史残留清理

`desktop/macos/Building/deploy-local.sh` 负责在本机执行幂等、零残留的 `CodeBridge.app` 与外部 LaunchAgent `codebridged` 联合构建、原子覆盖安装、健康复验及失败自动回滚（[`desktop/macos/Building/deploy-local.sh:1-44`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L1-L44)）。该脚本只替换应用包与守护进程二进制，不改动 `runtime.db`、`private/`、`secrets/`、`tunnel.json`、`embedded-hub.json`、`hub-link*.json`、`vendor/`、`browser/`、`data/`、`logs/` 等运行时数据；通过 `resolve_real_home` 借助 `dscl . -read "/Users/${user_name}" NFSHomeDirectory` 解析真实登录用户主目录（失败时回退 `$HOME`），避免在沙箱环境中误用代理配置目录（[`desktop/macos/Building/deploy-local.sh:1-44`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L1-L44)）。

### 参数、目标路径与默认值

默认 `APP_VERSION` 取 `CODEBRIDGE_APP_VERSION`（默认 `0.4.3`，帮助信息同步标注 `0.4.3`），`BUILD_REV` 未传入时取仓库短提交哈希 `git rev-parse --short HEAD`，组合为 `EXPECTED_VERSION="${APP_VERSION}-${BUILD_REV}"`；可选参数包括 `--version`、`--build-number`、`--team-id`、`--sign-identity`、`--user-home`、`--prune-history`、`--prune-only`（隐式开启 `--prune-history`）、`--dry-run`（搭配 `--prune-only` 仅打印待删路径）、`--keep-db-backups`（默认 `2`）、`--no-launch` 与 `-h`/`--help`（未知参数退出码 `2`）（[`desktop/macos/Building/deploy-local.sh:1-44`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L1-L44)、[`desktop/macos/Building/deploy-local.sh:46-89`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L46-L89)）。固定部署目标为 `/Applications/CodeBridge.app`、`~/Library/Application Support/CodeBridge/bin/codebridged` 与 `~/Library/LaunchAgents/com.codebridge.daemon.plist`（[`desktop/macos/Building/deploy-local.sh:46-89`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L46-L89)）。

### 部署事务与回滚流程

脚本在临时目录创建 `TMP_STAGE` 以及同卷暂存/回滚槽 `/Applications/.CodeBridge.app.staging.$$`、`/Applications/.CodeBridge.app.rollback.$$` 和 `${TMP_STAGE}/codebridged.rollback`，并通过 `trap cleanup_and_maybe_rollback EXIT` 统一维护提交与清理（[`desktop/macos/Building/deploy-local.sh:200-258`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L200-L258)、[`desktop/macos/Building/deploy-local.sh:260-288`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L260-L288)）：

1. **构建 `codebridged`**：在仓库根目录执行 `CGO_ENABLED=1 go build -trimpath -ldflags="-s -w -X main.version=${EXPECTED_VERSION}" -o "${TMP_STAGE}/codebridged" ./cmd/codebridged` 并打印 `version`（[`desktop/macos/Building/deploy-local.sh:290-339`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L290-L339)）。
2. **隔离目录打包签名**：调用 `build-app.sh` 并传入 `--daemon "${TMP_STAGE}/codebridged"`、`--version`、`--build-number`、`--output-dir "${TMP_STAGE}"`（以及可选 `--team-id`、`--sign-identity`），随后对暂存应用包运行 `codesign --verify --deep --strict`，并对 `Contents/Resources/DaemonPayload/codebridged` 运行 `codesign --verify --strict`（[`desktop/macos/Building/deploy-local.sh:290-339`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L290-L339)）。
3. **退出旧进程并原子覆盖 `/Applications/CodeBridge.app`**：先通过 `osascript` 请求退出 `CodeBridge`，轮询 `pgrep` 最多 15 次 × `0.25s`，未退出则发送 `pkill -TERM -f` 并等待 `0.5s`；使用 `ditto` 拷入 `APP_STAGING` 并再次通过 `--deep --strict` 验签，将旧版移至 `APP_ROLLBACK` 后将 `APP_STAGING` 移为 `/Applications/CodeBridge.app`（置 `APP_SWAPPED=1`）。随后调用 `lsregister -u` 注销临时目录与 `desktop/macos/build/` 下的重复应用包并删除后者，再以 `lsregister -f` 仅注册正式应用（[`desktop/macos/Building/deploy-local.sh:290-339`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L290-L339)）。
4. **同步外部守护进程与健康门禁**：仅在存在 `com.codebridge.daemon.plist` 或可执行 `codebridged` 时执行（否则提示打开 `CodeBridge.app` 完成首次安装）。备份旧二进制至 `DAEMON_ROLLBACK`，记录 `OLD_PID` 后调用 `launchctl bootout` 并经 `wait_for_bootout_teardown` 最多轮询 100 次 × `0.05s` 等待退出；从新应用包载荷复制到 `.codebridged.staging.$$`、`chmod 755`、验签后 `mv -f` 原子替换（置 `DAEMON_SWAPPED=1`）。若 plist 存在，经 `bootstrap_with_retry` 重新注册（对退出码 `5`/`37` 最多退避重试 8 次，延迟 `0.15s` 至 `0.5s`，首次重试执行 `launchctl enable` 并在标签仍驻留时先 `bootout`）再执行 `launchctl kickstart -k`。随后轮询 `codebridged ctl health` 最多 60 次 × `0.25s`，最终通过 Python 断言 `status == "ok"`、`daemon_version == EXPECTED_VERSION` 与 `computer_tcc.safe is True`，通过后删除遗留的 `codebridged.previous`（[`desktop/macos/Building/deploy-local.sh:200-258`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L200-L258)、[`desktop/macos/Building/deploy-local.sh:341-394`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L341-L394)）。
5. **拉起应用、上报确认与提交清理**：未指定 `--no-launch` 时调用 `open -a /Applications/CodeBridge.app`，若守护进程与 plist 均就绪则继续轮询 `ctl health` 最多 32 次 × `0.25s` 等待 `computer.reporting is True`（超时仅打印告警，不触发回滚）。至此置 `DEPLOY_COMMITTED=1`，注销并删除 `APP_ROLLBACK`，若开启 `--prune-history` 则执行残留清理（[`desktop/macos/Building/deploy-local.sh:396-439`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L396-L439)）。
6. **失败自动回滚**：任一步骤在 `DEPLOY_COMMITTED=0` 时非零退出，`cleanup_and_maybe_rollback` 会先对已替换的守护进程执行 `bootout` + 等待退出 + 临时文件原子还原 + `bootstrap_with_retry` + `kickstart -k`，再将 `APP_ROLLBACK` 还原至 `/Applications/CodeBridge.app` 并重新注册 LaunchServices；无论成败，退出时都会注销并删除 `APP_STAGING`、`APP_ROLLBACK` 与 `TMP_STAGE`（[`desktop/macos/Building/deploy-local.sh:260-288`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L260-L288)）。

### 历史残留清理（`prune_history`）

传 `--prune-history` 可在部署提交后运行 `prune_history`，传 `--prune-only` 则跳过构建与部署直接清理并退出 `0`（配合 `--dry-run` 仅预览）（[`desktop/macos/Building/deploy-local.sh:90-145`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L90-L145)、[`desktop/macos/Building/deploy-local.sh:146-198`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/deploy-local.sh#L146-L198)）。清理覆盖 6 类对象，并在非 dry-run 结束时重新注册正式应用：

- `/Applications/.CodeBridge*.app*`（跳过正式 `/Applications/CodeBridge.app`，删除前先调用 `lsregister -u` 注销）；
- `~/Library/LaunchAgents/com.codebridge.daemon.plist.rolled-away`；
- `bin/codebridged.previous`，以及未被 `com.codebridge.daemon.plist` 引用的 `bin/codebridge-probe`；
- `Application Support/CodeBridge/` 下的 `backup-*`、`recovery-*`、`rollout-*` 目录；
- 超出保留份数的 `runtime.db.backup-v*` 常规文件（跳过符号链接，使用内联 Python 按 `^runtime\.db\.backup-v(\d+)-(.+)$` 的时间戳、版本号与 `st_mtime` 降序保留最新快照；注意 `keep = max(1, int(os.environ["KEEP"]))`，传入 `0` 仍至少保留 1 份）；
- `desktop/macos/build/` 下的 `CodeBridge.app`、`codebridged`、`browser-spike` 与 `smoke`。

## 常见误区与约束

- **禁止用 `--unsigned-dev` 作为 TCC/LaunchAgent 证据**：`build-app.sh` 明确禁止为开发构建执行 ad-hoc 签名，并写入 `UNSIGNED-DEV-BUILD.txt` 与 `CodeBridgeUnsignedDevBuild=true` 供后续验收脚本阻断误用（[`desktop/macos/Building/build-app.sh:171-186`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L171-L186)、[`desktop/macos/Building/build-app.sh:257-264`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L257-L264)）。
- **签名标识与 Team ID 硬耦合**：签名模式要求外层应用 ID 恒为 `com.codebridge.app`、内嵌探针为 `com.codebridge.probe`、内嵌守护进程载荷为 `com.codebridge.daemon`，且三者证书 `leaf[subject.OU]` 必须与同一 `TeamIdentifier` 一致（[`desktop/macos/Building/build-app.sh:106-128`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L106-L128)、[`desktop/macos/Building/build-app.sh:219-246`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L219-L246)）。
- **清理脚本需正式应用与守护进程同时在线**：`cleanup-stale-apps.sh --apply` 在隔离前后均依赖 `verify_formal_app` 检查正式应用进程与 `codebridged ctl health` 的 `tunnel.state == "running"`，离线状态下会拒绝清理或触发自动回滚（[`desktop/macos/Building/cleanup-stale-apps.sh:47-68`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/cleanup-stale-apps.sh#L47-L68)、[`desktop/macos/Building/cleanup-stale-apps.sh:113-119`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/cleanup-stale-apps.sh#L113-L119)）。
