# Windows 桌面应用与安装器

> 封装 Windows 桌面宿主 CodeBridge.exe（go-webview2 窗口、单实例激活、DWM 深色标题栏与浏览器回退）、 codebridged.exe 进程托管（winHostActions 与 HKCU Run 自启）、127.0.0.1:0 令牌鉴权 HTTP 桥接与内嵌 UI，以及 Inno Setup 6 安装脚本 CodeBridge.iss。修改 Windows 客户端、本地桥接 API 或安装打包流程前阅读。

## 职责与架构总览

`desktop/windows/` 负责 Windows 平台桌面控制中心 `CodeBridge.exe` 及其安装包。它本身不持有特权逻辑：本地进程与系统操作经 `winHostActions` 委托操作系统，守护状态、运行时命令、隧道与 Hub 控制统一通过 `internal/hostipc`（Host IPC v1）转发至本地 `codebridged.exe`（[`desktop/windows/bridge/bridge.go:1-4`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L1-L4)）。在非 Windows 平台上，[`desktop/windows/cmd/codebridge-desktop/stub_other.go:1-13`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/cmd/codebridge-desktop/stub_other.go#L1-L13) 提供编译占位并在启动时返回退出码 `1`。

```mermaid
flowchart LR
  subgraph Exe["CodeBridge.exe (cmd/codebridge-desktop)"]
    Main["main_windows.go\n(go-webview2 / browser fallback)"]
    Win32["win32_windows.go\n(Mutex / DWM / MessageBoxW)"]
    Sup["supervisor_windows.go\n(winHostActions)"]
  end
  subgraph Bridge["desktop/windows/bridge"]
    HTTP["Server (127.0.0.1:0)\n?t= & X-CodeBridge-Token"]
    UI["embed.FS ui/*\n(index.html / app.js / app.css)"]
  end
  Daemon["codebridged.exe\n(Host IPC Socket)"]
  Reg["HKCU Run & Explorer"]

  Main --> Win32
  Main --> Sup
  Main --> HTTP
  HTTP --> UI
  HTTP -- "bridge.HostActions" --> Sup
  HTTP -- "hostipc.RoleApp" --> Daemon
  Sup -- "probe (RoleDiagnostics) / spawn" --> Daemon
  Sup --> Reg
```

## 桌面宿主、单实例与 WebView2 回退

入口 `main()`（[`desktop/windows/cmd/codebridge-desktop/main_windows.go:22-96`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/cmd/codebridge-desktop/main_windows.go#L22-L96)）先调用 `runtime.LockOSThread()`，再按以下顺序初始化与退出：

- **单实例激活**：`acquireSingleInstance("CodeBridge")` 创建命名互斥体 `Local\CodeBridgeDesktopSingleton`；若返回 `windows.ERROR_ALREADY_EXISTS`，则调用 `FindWindowW` 查找标题 `"CodeBridge"` 的既有窗口，并以 `ShowWindow(hwnd, swRestore)`（`swRestore = 9`）与 `SetForegroundWindow` 恢复置前，当前进程随即退出（[`desktop/windows/cmd/codebridge-desktop/win32_windows.go:12-54`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/cmd/codebridge-desktop/win32_windows.go#L12-L54)）。
- **窗口宿主与资源清单**：加载 `daemon.DefaultConfig()` 与 `cfg.ApplyEnv()`，创建 `DataDir` 和 `RunDir` 后启动托管守护进程（超时 `5s`）与本地桥接服务，随后以 `webview2.NewWithOptions` 打开 `1220x800` 居中窗口（`IconId: 1`、`DataPath: <DataDir>\webview2`、`CODEBRIDGE_DESKTOP_DEBUG=1` 开启调试，最小尺寸 `920x620`）（`desktop/windows/cmd/codebridge-desktop/main_windows.go:31-70,87-96`）。可执行文件资源由 [`desktop/windows/cmd/codebridge-desktop/winres/winres.json:1-53`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/cmd/codebridge-desktop/winres/winres.json#L1-L53) 声明：绑定 `CodeBridge.ico` 为图标组 `1`、`minimum-os: win10`、`execution-level: as invoker`、`dpi-awareness: system`、`long-path-aware: true`、`use-common-controls-v6: true` 及版本元数据 `0.4.4`（固定文件/产品版本 `0.4.4.0`）。
- **DWM 深色标题栏**：`enableDarkTitleBar` 调用 `dwmapi.dll` 的 `DwmSetWindowAttribute`，优先尝试 `dwmwaUseImmersiveDarkMode = 20`，返回非零时回退到旧版 Windows 10 属性 `19`（[`desktop/windows/cmd/codebridge-desktop/win32_windows.go:55-81`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/cmd/codebridge-desktop/win32_windows.go#L55-L81)）。
- **无 WebView2 Runtime 回退**：若 `webview2.NewWithOptions` 返回 `nil`，通过 `rundll32 url.dll,FileProtocolHandler <srv.URL()>` 在默认浏览器打开界面，并调用 `showInfoMessageBox`（`MessageBoxW`）阻塞提示用户保持对话框打开；点击确定或正常关闭 WebView 窗口后，均带 `3s` 超时调用 `actions.StopDaemon`，再由 `defer srv.Close()` 与 `defer releaseInstance()` 清理（[`desktop/windows/cmd/codebridge-desktop/main_windows.go:71-96`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/cmd/codebridge-desktop/main_windows.go#L71-L96)）。

## 守护进程托管与注册表集成

`winHostActions` 实现 `bridge.HostActions` 接口（[`desktop/windows/bridge/bridge.go:44-52`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L44-L52)），集中封装 Windows 侧生命周期与系统集成：

- **二进制解析与探活**：`resolveCodebridgedBinary` 按“与 `CodeBridge.exe` 同目录的 `codebridged.exe` → `exec.LookPath("codebridged.exe")` → 字面量 `codebridged.exe`”顺序定位；`probeRunning` 使用 `hostipc.RoleDiagnostics` 与 `hostipc.CapHost` 在 `500ms` 超时内拨号 `HostSocket` 后立即关闭。`DaemonState` 若未持有子进程句柄，会额外执行 `350ms` 探活，因此外部进程也可报告 `running: true, managed: false`（[`desktop/windows/cmd/codebridge-desktop/supervisor_windows.go:24-91`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/cmd/codebridge-desktop/supervisor_windows.go#L24-L91)）。
- **启停与重启**：`StartDaemon` 先检查内部句柄和外部探活；若发现外部 daemon 则标记 `managed = false` 并直接复用。否则以 `codebridged.exe run` 拉起子进程，附加 `CODEBRIDGE_WIN_APP_PATH=<selfExe>` 环境变量，设置 `CREATE_NEW_PROCESS_GROUP` 与 `HideWindow: true` 隐藏控制台窗口，起协程 `c.Wait()` 回收状态与 `lastErr`，再以 `120ms` 间隔最多等待 `3s` 探测 Host IPC 就绪（超时仍返回 `nil`）。`StopDaemon` 仅对托管进程执行 `cmd.Process.Kill()`；`RestartDaemon` 先停后等 `250ms` 再启动（[`desktop/windows/cmd/codebridge-desktop/supervisor_windows.go:92-184`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/cmd/codebridge-desktop/supervisor_windows.go#L92-L184)）。
- **开机自启与打开目录**：`AutostartEnabled` / `SetAutostart` 读写 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 下的 `CodeBridge` 字符串值（写入带双引号的 `selfExe`）；`OpenFolder` 创建目录后启动 `explorer.exe`（[`desktop/windows/cmd/codebridge-desktop/supervisor_windows.go:185-229`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/cmd/codebridge-desktop/supervisor_windows.go#L185-L229)）。

## Bridge 回环服务、鉴权与 API 路由

`bridge.New` 在 `127.0.0.1:0` 临时端口启动 `http.Server`（`ReadHeaderTimeout: 10s`），用 `crypto/rand` 生成 32 字节随机令牌（64 位十六进制）（[`desktop/windows/bridge/bridge.go:30-181`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L30-L181)）。

- **令牌鉴权与防缓存**：`handleRoot` 要求 `/` 请求带查询参数 `?t=<token>`（以 `subtle.ConstantTimeCompare` 校验，不匹配返回 `403`），通过后将 `ui/index.html` 中的 `__CODEBRIDGE_TOKEN__` 和 `__CODEBRIDGE_VERSION__` 替换为实际值；全部 `/api/*` 路由经 `withAuth` 校验请求头 `X-CodeBridge-Token`（不匹配返回 `401`），并统一写入 `Cache-Control: no-store`。静态资源 `/assets/` 拦截包含 `..` 或 `/` 的路径，从 `embed.FS` 返回 `.css`/`.js`/`.png`/`.svg`（[`desktop/windows/bridge/bridge.go:283-357`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L283-L357)）。
- **Host IPC 连接复用**：`dialHostIPC` 以 `hostipc.RoleApp` 及能力集 `CapHost`、`CapRuntime`、`CapHub`、`CapNativeHostSmoke`、`CapNotify` 连接 `HostSocket`（超时 `8s`）。`callIPC` 加互斥锁复用单个 `IPCClient`，遇到非业务协议错误（或 `hostipc.CodeInternal`）时关闭并重连重试 1 次；`runtimeCommand` 将请求统一封装为 `hostipc.MethodRuntimeCommand`，`decodeBody` 限制请求体不超过 `1 MiB`（`desktop/windows/bridge/bridge.go:183-281,353-357`）。

| 路由组 | 端点 | 关键行为 / 下游 IPC 或动作 | 源码 |
|---|---|---|---|
| 总览 | `GET /api/overview` | 汇总 `daemon`、`autostart`、`health`、`tunnel`、`hub_link`、`embedded_hub`、`principals`、`projects`、`files_trust`、`shell_trust`、`activity_summary`（limit 20）与 `subscriptions`；IPC 失败仍返回 `200` 及 `connected: false`、`ipc_error` | [`desktop/windows/bridge/bridge.go:359-429`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L359-L429) |
| 活动日志 | `GET /api/activity`、`/api/activity/detail` | 转发 `tool_calls_list`（`limit` 1–100，支持 `query`/`tool`/`status`/`principal_id`/`before_id`）与 `tool_call_detail` | [`desktop/windows/bridge/bridge.go:431-481`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L431-L481) |
| 消息通道 | `GET /api/messages`、`POST .../send`、`.../clear`、`.../subscription/delete` | 转发 `message_list`（limit 120）、`message_subscriptions`、`message_dispatch`（15s 超时）、`message_channel_clear`、`message_subscription_delete` | [`desktop/windows/bridge/bridge.go:483-584`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L483-L584) |
| 项目管理 | `GET /api/projects`、`POST .../register`、`.../rename`、`.../archive` | 转发 `project_list`（不含归档）、`project_register`、`project_update`、`project_archive` | [`desktop/windows/bridge/bridge.go:586-683`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L586-L683) |
| 权限授权 | `GET /api/permissions`、`POST .../files/grant`、`.../files/revoke`、`.../shell/grant`、`.../shell/revoke` | 按 `caller_class`（默认 `remote_ai`）与可选 `principal_id` 查询或变更 Native Files / Shell 授权；文件授权默认 `actions` 为 `["read","list","write","edit"]` | [`desktop/windows/bridge/bridge.go:685-830`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L685-L830) |
| 远端隧道 | `GET /api/tunnel`、`POST /api/tunnel/configure` | 调用 `MethodTunnelStatus` / `MethodTunnelConfigure`；若仅提供 `api_key_text`，以 `0600` 权限写入 `<DataDir>\tunnel-api-key` 后传递路径 | [`desktop/windows/bridge/bridge.go:832-889`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L832-L889) |
| Hub 与内置 HTTP | `GET /api/hub`、`POST .../configure`、`.../disconnect`、`.../embedded/configure`、`.../token/rotate` | 聚合与配置外部 Hub 出站配对/断开、内置 HTTP MCP 服务启停及 Bearer 令牌轮换 | [`desktop/windows/bridge/bridge.go:891-1031`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L891-L1031) |
| 守护控制 | `POST /api/daemon/start`、`.../stop`、`.../restart` | 委托 `HostActions`；`stop`/`restart` 先调用 `resetIPC()`，`start` 成功后调用 `resetIPC()` 以强制后续重建 IPC | [`desktop/windows/bridge/bridge.go:1033-1082`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L1033-L1082) |
| 设置与日志 | `GET/POST /api/settings/autostart`、`POST .../open-folder`、`GET /api/logs` | 读写开机自启、`target: "logs"` 打开日志目录（默认 `DataDir`）；`/api/logs` 仅截取日志末尾 `32 KiB` | [`desktop/windows/bridge/bridge.go:1084-1160`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L1084-L1160) |

`bridge` 包的测试通过注入 `Options.DialIPC` 与 `Options.Actions`（`fakeIPC` / `fakeActions`）可在任意操作系统运行，覆盖 `/` 无令牌 `403`、`/api/*` 无头 `401`、`/api/overview`、自启开关、日志尾部及 Hub 接口契约（[`desktop/windows/bridge/bridge_test.go:115-249`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge_test.go#L115-L249)）。

## 内嵌 UI 与前端交互

- [`desktop/windows/bridge/ui/index.html:1-69`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/index.html#L1-L69) 在 `<meta>` 中承接服务端注入的令牌与版本占位符，并用内联脚本根据 `localStorage` 的 `cb_theme` 与系统 `prefers-color-scheme` 初始化 `data-theme` / `color-scheme`；侧边栏包含 `btn-toggle-sidebar` 按钮、`Quick Jump` 命令面板入口（`Ctrl+K`）以及 `overview`、`activity`、`messages`、`projects`、`permissions`、`connections` 六个导航项；权限页说明专用 macOS TCC 桌面控制与钥匙串浏览器委托保持 macOS-only 并在 Windows 上 fail closed（[`desktop/windows/bridge/ui/index.html:253-306`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/index.html#L253-L306)），设置弹窗控制语言、主题与开机自启（[`desktop/windows/bridge/ui/index.html:453-492`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/index.html#L453-L492)）。
- [`desktop/windows/bridge/ui/app.js:230-257`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/app.js#L230-L257) 初始化状态并从 `localStorage` 读取 `cb_lang`、`cb_theme`、`cb_channels`、`cb_sidebar_collapsed`，内置 `I18N` 由 `t()` 按 `state.lang` 取词；`api()` 统一附加 `X-CodeBridge-Token` 头、序列化 JSON 请求体，并在非 2xx 时以 `data.error` 或 `HTTP <status>` 抛错（[`desktop/windows/bridge/ui/app.js:297-309`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/app.js#L297-L309)），语言与主题切换写回 `cb_lang` / `cb_theme`（[`desktop/windows/bridge/ui/app.js:1390-1399`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/app.js#L1390-L1399)）。`updateMCPSnippet` 使用 `daemon.binary_path`（兜底 `C:\Program Files\CodeBridge\codebridged.exe`）生成 `mcp-stdio` 配置片段（[`desktop/windows/bridge/ui/app.js:884-896`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/app.js#L884-L896)）；文件授权在根路径 `/` 或 Windows 盘符根（如 `C:\`）时自动置 `confirm_broad: true`（[`desktop/windows/bridge/ui/app.js:1210-1226`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/app.js#L1210-L1226)）；定时轮询每 `3000ms` 刷新当前激活的 `overview` / `activity` / `messages` 视图（[`desktop/windows/bridge/ui/app.js:1459-1465`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/app.js#L1459-L1465)）。
- [`desktop/windows/bridge/ui/app.css:1-50`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/app.css#L1-L50) 定义 `:root` 深色主题变量；[`desktop/windows/bridge/ui/app.css:53-126`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/app.css#L53-L126) 提供 `@media (prefers-color-scheme: light)` 与显式 `html[data-theme="light"]` / `html[data-theme="dark"]` 的浅/深色变量覆盖；[`desktop/windows/bridge/ui/app.css:180-200`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/app.css#L180-L200) 与 [`desktop/windows/bridge/ui/app.css:307-338`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/ui/app.css#L307-L338) 定义 `244px` 默认侧边栏、折叠为 `60px` 的 `.sidebar.collapsed` 以及弹性主舞台布局。

## Inno Setup 6 安装与卸载脚本

[`desktop/windows/installer/CodeBridge.iss:25-86`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/installer/CodeBridge.iss#L25-L86) 定义了仅面向 `x64compatible` 的现代向导安装包（支持构建参数 `MyAppVersion`、`MyAppVersionNumeric`、`StageDir`、`OutputDir`、`OutputBaseName`），采用 `PrivilegesRequired=lowest`（可弹窗提权）、`lzma2/ultra64` 固实压缩、`ChangesEnvironment=yes` 与 `CloseApplications=yes`（`*.exe`）：

- **打包清单与任务**：复制 `CodeBridge.exe`、`codebridged.exe`、`codebridge-client.exe`、`codebridge-manager.exe`、`codebridge-doctor.exe`、`README.md` 与 `LICENSE` 至 `{app}`。可选任务含桌面图标 `desktopicon`、默认不勾选的 `autostart`（写入 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\CodeBridge`，带 `uninsdeletevalue`）及 `addtopath`。
- **进程清理与环境维护**：`PrepareToInstall` 与 `InitializeUninstall` 调用 `StopCodeBridgeProcesses`，以 `taskkill.exe /F /IM` 强杀 `CodeBridge.exe` 与 `codebridged.exe`。安装后（`ssPostInstall`）若勾选 `addtopath`，以大小写不敏感匹配去重并经 `RegWriteExpandStringValue` 写入 `HKCU\Environment\Path`；卸载后（`usPostUninstall`）移除 `{app}` 并删除 `Run` 键下的 `CodeBridge`（[`desktop/windows/installer/CodeBridge.iss:87-187`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/installer/CodeBridge.iss#L87-L187)）。

## 易错点与注意事项

- **外部守护进程不受 `StopDaemon` 控制**：若启动前本机已运行 `codebridged.exe`，`winHostActions` 会以 `managed = false` 复用它，关闭桌面窗口或点击停止均不会终止该外部进程（[`desktop/windows/cmd/codebridge-desktop/supervisor_windows.go:92-184`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/cmd/codebridge-desktop/supervisor_windows.go#L92-L184)）。
- **启动轮询超时静默返回**：`StartDaemon` 在 `3s` 轮询到期后仍返回 `nil`，真正连通性由 `/api/overview` 的 `connected` 与 `ipc_error` 字段呈现（[`desktop/windows/cmd/codebridge-desktop/supervisor_windows.go:92-163`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/cmd/codebridge-desktop/supervisor_windows.go#L92-L163)、[`desktop/windows/bridge/bridge.go:359-429`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L359-L429)）。
- **安装脚本仅强杀两个主进程**：`StopCodeBridgeProcesses` 只针对 `CodeBridge.exe` 与 `codebridged.exe`；其余三个 CLI 二进制依赖 `CloseApplications=yes`（`*.exe`）在安装期间处理（`desktop/windows/installer/CodeBridge.iss:25-86,87-187`）。
- **隧道密钥明文落盘**：`/api/tunnel/configure` 接受 `api_key_text` 后会将其直接写入 `<DataDir>\tunnel-api-key`（传入模式 `0o600`）再交给 `codebridged`（[`desktop/windows/bridge/bridge.go:832-889`](https://github.com/edynasty/codebridge/blob/main/desktop/windows/bridge/bridge.go#L832-L889)）。
