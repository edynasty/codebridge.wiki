# 项目总览与快速开始

> CodeBridge 将通用 AI 客户端（Muse、Gemini、Claude Desktop、ChatGPT、Cursor、Codex、Antigravity 等标准 MCP 客户端）安全桥接到一台或多台真实 macOS/Windows 宿主机环境；本条目梳理项目定位、MCP 能力矩阵、Universal MCP 与多机 Hub 模式、V2 原生宿主与 V1 自托管架构对比、技术栈与顶层目录职责，以及 macOS 本地构建、签名安装、LaunchAgent 部署和 MCP/Tunnel 接入的完整快速开始指南。

## 项目定位与设计原则

CodeBridge（当前主线为 **CodeBridge V2**）用于将通用 AI 客户端——包括 **Muse、Gemini、Claude Desktop、ChatGPT、Cursor、Codex、Antigravity** 及任意标准 MCP 客户端——连接到一台或多台真实 **macOS 与 Windows** 机器；默认不暴露公网 TCP 监听端口，所有 HTTP 端点均为鉴权且显式启用（opt-in）（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)）：

- **macOS**：单用户 LaunchAgent（`codebridged`，Go）+ 原生 SwiftUI/AppKit 桌面应用与菜单栏宿主适配器（`CodeBridge.app`），提供桌面观测与控制，发布为 `.dmg` 安装包（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)）。
- **Windows 10/11 (x64)**：本地 Windows 守护进程（`codebridged.exe`，纯 Go）+ 原生 WebView2 桌面控制中心（`CodeBridge.exe`），发布为 Inno Setup `.exe` 安装向导与便携 `.zip` 包（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)）。
- **本地与远程 MCP 通道升级**：零端口 `mcp-stdio` + 内置于 `codebridged` 的可选 **Embedded HTTP MCP**（`/mcp` Streamable HTTP 与 `/sse` Legacy SSE）+ 可拆分部署的 **Split Multi-PC Hub**（`codebridge-hub`，纯 Go `CGO_ENABLED=0`），并保持对 OpenAI Secure MCP Tunnel 的完整向后兼容（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)）。

V2 围绕三个一级领域构建，并确立 **Bridge-first architecture, Background-by-default execution, Desktop-on-demand** 的演进原则（[`docs/v2/README.md:5-14`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L5-L14)）：

1. **Bridge**：负责 MCP 接入、调用方身份、能力集、项目授权、策略/审批与密钥治理。
2. **Runtime**：负责持久化会话（Session）、运行（Run）、ProviderSession、事件日志（Event）、产物（Artifact）与崩溃恢复（[`docs/v2/README.md:5-14`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L5-L14)，[`docs/v2/README.md:72-89`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L72-L89)）。
3. **Computer**：负责按需观测与控制真实桌面，强制独占仲裁与物理用户输入即时抢占。

系统所有能力默认失败关闭（fail-closed），且**不存在模型可见的权限授予路径**：文件、Shell、桌面与后台浏览器授权均由本机用户显式决定并绑定调用主体（[`README.md:136-140`](https://github.com/edynasty/codebridge/blob/main/README.md#L136-L140)，[`docs/v2/README.md:72-89`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L72-L89)）。跨模块信任边界与领域契约详见 `architecture`。

## 核心能力矩阵（V2 MCP 工具面）

V2 MCP 服务端内置结构化 `Instructions` 与路由优先的工具描述，引导模型优先使用低延迟批量原生工具而非频繁调用 Shell（[`README.md:136-140`](https://github.com/edynasty/codebridge/blob/main/README.md#L136-L140)）。工具面按职责划分为 9 类（[`README.md:144-156`](https://github.com/edynasty/codebridge/blob/main/README.md#L144-L156)）：

| 能力分类 | 代表 MCP 工具 | 关键行为与约束 |
| --- | --- | --- |
| 批量高速代码工具 | `batch_search`, `quick_outline`, `read_batch`, `apply_edits`, `run_checks` | 并行搜索与只读 Git 查询（优先 `rg`）、符号/骨架大纲、预算化多片段读取、预校验多文件原子编辑、并发构建/测试批次 |
| 单操作文件与异步 Shell | `read`, `write`, `edit`, `ls`, `find`, `grep`, `bash`, `shell_wait` | 输出内置密钥脱敏；长耗时 `bash` 约 30s 后自动转后台（或显式 `async=true`）生成 `bg_N` 任务，由 `shell_wait` 等待以避免约 60s 隧道超时 |
| 双向消息通道 | 远端+本地：`message_post`, `message_get`；仅本地 `local_mcp`：`message_dispatch`, `message_list`, `message_wait`, `message_subscriptions` | 基于 MCP Events（`host.message`）、App 消息窗口及 CLI `codebridged msg` 实现事件驱动双向通信与 webhook 投递 |
| 项目与会话管理 | `project_list`, `project_get`, `project_add`, `project_rename`, `project_remove`, `session_list`, `session_open`, `session_archive` | 受当前已认证调用主体的 Native Files 授权范围约束 |
| 桌面观测与控制 | `computer_displays`, `computer_start`, `computer_observe`, `computer_action`, `computer_status`, `computer_stop`, `preview_view` | 持续主体绑定桌面授权、动作绑定观测帧、物理键鼠输入立即抢占且仅人类可恢复、紧急停止，以及基于 WebRTC 的实时预览（[`docs/v2/README.md:15-70`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L15-L70)） |
| 后台独立浏览器 | `browser_start`, `browser_navigate`, `browser_observe`, `browser_act`, `browser_credentials`, `browser_auth_required`, `browser_status`, `browser_stop` | 策略门禁的独立合规 Chromium 实例，不接触用户日常 Chrome 配置 |
| 多机 Hub 路由 | `host_list`，路由工具可选 `host` 参数，`/hosts/{host_id}/mcp` 与 `/hosts/{host_id}/sse` | 通过 Split `codebridge-hub` 或 Embedded Hub（`accept_peers`）从单一 AI 客户端管理多台 macOS 与 Windows 主机 |
| 健康与诊断 | `health`, `ping` | 汇报守护进程状态、协议版本、存储/隧道健康度及 `computer_tcc.safe` |
| 本地编码代理（可选） | `agent_start`, `agent_status`, `agent_result`, `agent_cancel`, `runs_list`, `events_wait` | **默认关闭**以保证长连接稳定；需通过 `-enable-agent-tools` 或 `CODEBRIDGE_ENABLE_AGENT_TOOLS=1` 开启（Provider 细节见 `runtime-and-agents` 与 `daemon-mcp-core`） |

## Universal MCP 与多机 Hub 模式

CodeBridge V2 通过统一的 Go 内核 `internal/mcphub`（见 `universal-mcp-hub`）同时支持 **Embedded（自带）** 与 **Split（拆分）** 两种 Universal MCP Hub 模式，提供 **Streamable HTTP（`/mcp`）**、**Legacy SSE（`/sse`）**、**Bearer Token + OAuth 2.1 / RFC 9728** 以及兼容 Gemini/Muse 的 Schema 配置文件（`-schema-profile universal`）（[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）：

- **Local Stdio（零端口）**：`codebridged mcp-stdio`，macOS/Windows 桌面应用提供即拷即用的 JSON 配置（[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）。
- **Embedded HTTP MCP（内置于 `codebridged`）**：默认关闭；在 **Connections & Tunnel → Embedded HTTP MCP Server** 启用后暴露经鉴权的本地 `/mcp` + `/sse` 端点，开启 **Accept Peer PCs** 后可在单机纳管更多对端主机（[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）。
- **Split Multi-PC Hub（`codebridge-hub` / `codebridged hub`）**：通过 `codebridge-hub enroll create` 生成一次性注册码接入 macOS 与 Windows 主机，支持 `deploy/Dockerfile.hub` 与 `deploy/Caddyfile.hub` 部署，经 `host_list` + `host` 参数或 `/hosts/{host_id}/mcp` 路由（[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）。**构建差异**：[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169) 写作 `make build-hub`，但当前 `Makefile:1-68` 并无 `build-hub` 目标；本机 `bin/codebridge-hub`（`./cmd/hub`）包含在 `make build` 中以 `CGO_ENABLED=0` 构建，跨平台静态二进制（Linux/Windows/macOS，含 `SHA256SUMS.txt`）则由 `make build-hub-all` 输出至 `dist/hub/`（`Makefile:70-85`）。部署脚本与子命令细节见 `deployment-and-plugins` 和 `universal-mcp-hub`。
- **按主体隔离授权与审计**：Files、Shell 与 Desktop 授权在 macOS 和 Windows 桌面端按端点主体隔离（`tunnel:*`、`hub:*`、`hub:embedded:*`、`local_mcp`），并支持按端点过滤 Activity 日志（[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）。

完整接入步骤与各客户端 JSON 示例见 `docs/universal-mcp.md`（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）。

## 架构对比：V2 原生单机宿主 vs 传统 V1 自托管

```mermaid
flowchart TB
  subgraph V2["V2: 原生宿主 + Universal MCP（主架构，macOS / Windows）"]
    V2Clients["AI 客户端 (Muse / Gemini / Claude / ChatGPT / Cursor / Codex / Antigravity)"]
    V2Clients -->|"OpenAI Secure MCP Tunnel"| Tunnel["tunnel-client (受托管子进程)"]
    V2Clients -->|"Streamable HTTP /mcp 或 Legacy SSE /sse (Bearer / OAuth 2.1)"| Hub["codebridge-hub / codebridged hub (可选 Split Multi-PC Hub)"]
    V2Clients -->|"stdio"| Stdio["codebridged mcp-stdio (本地 Socket)"]
    V2Clients -->|"可选 Embedded /mcp & /sse (默认关闭)"| Daemon["codebridged / codebridged.exe (Go 本地守护进程)"]
    Tunnel -->|"受保护本地通道 + Per-Launch Bearer (macOS: run/mcp.sock)"| Daemon
    Hub -->|"多机路由 /hosts/{host_id}/mcp"| Daemon
    Stdio -->|"本地 MCP 通道 (local_mcp)"| Daemon
    Daemon --> Store["SQLite 持久化 Runtime Store"]
    Daemon -->|"Host IPC Unix Socket (macOS: Security.framework 活体签名校验)"| App["CodeBridge.app (macOS SwiftUI + AppKit + CodeBridgeComputer)"]
    App --> TCC["macOS TCC 边界 (仅 App 持有录屏 / 辅助功能 / 输入监控)"]
    Daemon -->|"本地宿主控制通道"| WinApp["CodeBridge.exe (Windows Go + WebView2 桌面控制中心)"]
  end

  subgraph V1["V1: 跨平台自托管中继（Legacy）"]
    V1Client["ChatGPT / MCP 客户端"] -->|"公网 HTTPS + OAuth 2.1 / PKCE"| Mgr["codebridge-manager (公网控制面)"]
    Agent["codebridge-client (Linux / Windows / 远端主机)"] -->|"出站 gRPC 双向流"| Mgr
  end
```

两种架构的适用场景与安全边界对比如下（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)，[`README.md:136-140`](https://github.com/edynasty/codebridge/blob/main/README.md#L136-L140)，[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)，[`README.md:324-353`](https://github.com/edynasty/codebridge/blob/main/README.md#L324-L353)，[`docs/v2/README.md:72-89`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L72-L89)）：

| 维度 | CodeBridge V2（主架构） | 传统 V1（Legacy 自托管） |
| --- | --- | --- |
| **适用场景** | 单机或多机 macOS（macOS 13+）与 Windows 10/11 (x64) 深度开发、通用 MCP 客户端直连/中枢路由、原生桌面控制/预览（macOS）与后台浏览器 | 非 macOS 宿主机（Linux / Windows / 远端服务器）经自建公网 HTTPS 接入 |
| **核心进程** | macOS：外部 per-user LaunchAgent `codebridged`（Go）+ 签名原生应用 `CodeBridge.app`（Swift）；Windows：本地守护进程 `codebridged.exe`（纯 Go）+ 原生 WebView2 控制中心 `CodeBridge.exe`；可选多机中枢 `codebridge-hub` / `codebridged hub` | 公网控制面 `codebridge-manager` + 受管端 `codebridge-client` + 诊断工具 `codebridge-doctor` |
| **公网暴露与传输** | 默认**零公网 TCP 端口**：`tunnel-client` 以每次启动生成的 Bearer 令牌反向连接，macOS 本地 MCP 仅监听 `0700` 目录下的 Unix Socket（`run/mcp.sock`）；可选显式启用鉴权的 **Embedded HTTP MCP**（`/mcp`、`/sse`）或独立 **Split `codebridge-hub`**（Bearer Token + OAuth 2.1 / RFC 9728） | `codebridge-manager` 暴露公网 HTTPS 入口并启用 OAuth2/PKCE，`codebridge-client` 经 gRPC 连接（详情见 `legacy-v1-stack`） |
| **身份与隔离边界** | macOS 上 `codebridged`（`CGO_ENABLED=1`）通过 `Security.framework` 活体校验 `CodeBridge.app` 的 Team ID 与 Bundle ID（`com.codebridge.app`），`DAEMON_COMPUTER_TCC_MUST_BE_NONE` 确保 TCC 权限仅归属 App；Windows 由本地 `CodeBridge.exe` 直接管控授权与项目作用域；授权与审计按调用端点主体隔离（`tunnel:*`、`hub:*`、`hub:embedded:*`、`local_mcp`） | OAuth2/PKCE 鉴权与设备注册/沙箱配置（详情见 `legacy-v1-stack`） |
| **持久化与数据面** | 基于 SQLite 的持久化 Runtime Store（详情见 `runtime-and-agents`） | 仅面向自托管中继与远端代理（详情见 `legacy-v1-stack`） |
| **桌面与交互安全** | `TWO_CLASS_INPUT_TRUST_MODEL`（仅引擎自身合成事件受信任，其他输入立即抢占）、`DISPLAY_OFF_AWAKE` 与系统休眠区分、帧绑定操作（macOS） | 无 macOS 原生桌面控制能力 |

## 技术栈与顶层目录职责

### 技术栈

- **Go `1.26.9`**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)）：核心守护进程、MCP 服务端、多机 Hub 与 V1 服务端/客户端实现。macOS V2 `codebridged` 必须开启 `CGO_ENABLED=1` 以调用 macOS `Security.framework` 校验 Host IPC 对端进程；`codebridge-manager`、`codebridge-client`、`codebridge-doctor` 与 `codebridge-hub` 使用 `CGO_ENABLED=0` 静态构建（`Makefile:1-68`，`Makefile:70-85`），Windows V2 `codebridged.exe` 与 `CodeBridge.exe` 采用纯 Go 构建（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)）。
- **Swift `5.9`（macOS 13+）**（[`desktop/macos/Package.swift:1-29`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L1-L29)）：SwiftUI + AppKit 原生桌面与菜单栏宿主应用 `CodeBridge.app`，以及独立权限/输入探针 `codebridge-probe`；视频采集与硬件编码基于 ScreenCaptureKit 与 VideoToolbox（[`docs/v2/README.md:15-70`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L15-L70)）。
- **Windows WebView2（`github.com/jchv/go-webview2`）**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)，[`go.mod:20-45`](https://github.com/edynasty/codebridge/blob/main/go.mod#L20-L45)）：为纯 Go Windows 原生桌面控制中心 `CodeBridge.exe` 提供 WebView2 绑定及加载器依赖（`github.com/jchv/go-winloader`），用于本地授权、项目作用域、会话日志、双向消息通道与隧道密钥控制（[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)）。
- **SQLite（`modernc.org/sqlite v1.59.0`）**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)）：纯 Go SQLite 驱动，支撑 `codebridged` 的持久化存储（[`docs/v2/README.md:72-89`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L72-L89)）。
- **MCP SDK（`github.com/modelcontextprotocol/go-sdk v1.8.0`）**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)）：提供 MCP 协议栈与工具 Schema 校验。
- **WebRTC（`github.com/pion/webrtc/v4 v4.2.3-securityfix`、`github.com/pion/interceptor v0.1.43`）**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)）：守护进程侧承载实况桌面预览的 RTP/H.264 媒体通道（[`docs/v2/README.md:15-70`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L15-L70)）。
- **gRPC 与 Protobuf（`google.golang.org/grpc v1.84.0`、`google.golang.org/protobuf v1.36.11`）**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)）：V1 Manager 与 Client 之间的 gRPC 通信（[`README.md:324-353`](https://github.com/edynasty/codebridge/blob/main/README.md#L324-L353)）。
- **身份与安全依赖**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)，[`go.mod:20-45`](https://github.com/edynasty/codebridge/blob/main/go.mod#L20-L45)）：`github.com/golang-jwt/jwt/v5 v5.3.1`、`golang.org/x/oauth2 v0.36.0`、`golang.org/x/crypto v0.57.0`、`golang.org/x/net v0.60.0`。

### 顶层目录与模块职责

各子模块内部契约与实现细节见 `related` 中的对应条目（如 `host-ipc-protocol` 负责 Host IPC v1.1 协议规范与双端鉴权，`daemon-mcp-core` 负责守护进程、工具引擎与隔离浏览器，`deployment-and-plugins` 负责插件源包与运维部署）：

| 顶层目录 | 对应条目 ID | 核心职责 |
| --- | --- | --- |
| `cmd/` | `daemon-mcp-core`, `universal-mcp-hub`, `legacy-v1-stack`, `testing-and-verification` | Go 可执行入口：`codebridged`（`Makefile:70-85`）、`codebridge-hub`，以及 V1 `codebridge-manager`、`codebridge-client`、`codebridge-doctor`（`Makefile:1-68`）与冒烟/验收命令 |
| `internal/` | `daemon-mcp-core`, `universal-mcp-hub`, `runtime-and-agents`, `host-ipc-protocol`, `legacy-v1-stack` | V2 守护进程内核、Universal MCP Hub 核心 `internal/mcphub`（[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）、持久化运行时与代理执行、Host IPC 服务端及 V1 Manager/Client 核心逻辑 |
| `desktop/macos/` | `macos-desktop-app`, `host-ipc-protocol` | Swift 5.9 包 `CodeBridgeMac`（[`desktop/macos/Package.swift:1-29`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L1-L29)，[`desktop/macos/Package.swift:30-85`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L30-L85)）：含 `CodeBridgeApp`、`CodeBridgeIPC`、`CodeBridgeComputer`、`CodeBridgeComputerSpike`、`codebridge-probe` 与对应测试目标，以及 `Building/` 签名打包脚本（[`README.md:64-85`](https://github.com/edynasty/codebridge/blob/main/README.md#L64-L85)） |
| `desktop/windows/` | `windows-desktop-app` | Windows 10/11 (x64) 原生 WebView2 桌面控制中心 `CodeBridge.exe` 与安装包脚本（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)） |
| `schema/` | `host-ipc-protocol`, `runtime-and-agents` | 能力清单、Host IPC v1.1 语言无关协议规范与 SQLite 存储 Schema 定义 |
| `deploy/` | `deployment-and-plugins` | Hub 容器/代理配置（`deploy/Dockerfile.hub`、`deploy/Caddyfile.hub`，[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）、插件源包 `deploy/agent-plugin/` 与 `deploy/agent-plugin-v2/`（`Makefile:107-155`）及 LaunchAgent/运维配置 |
| `tools/` | `deployment-and-plugins`, `testing-and-verification` | 插件打包工具 `tools/pluginpack`（`Makefile:1-68`，`Makefile:107-155`）、应用清理工具与独立专项实验模块 |
| `docs/` | `architecture` | V2 架构、授权模型、Provider 契约与实证报告索引（[`docs/v2/README.md:15-70`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L15-L70)）、Universal MCP 指南 `docs/universal-mcp.md`（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)）、发行说明 `docs/releases.md`（[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)）及 V1 文档索引（[`README.md:324-353`](https://github.com/edynasty/codebridge/blob/main/README.md#L324-L353)） |

## 开发者快速开始（macOS V2）

> 若仅需直接使用预编译桌面发行版，可从 GitHub Releases 下载 macOS `.dmg`（无 Developer ID 签名时为 `_unsigned-dev.dmg`）或 Windows 10/11 (x64) 安装向导 `CodeBridge_vX.Y.Z_windows_amd64_setup.exe` / 便携包 `codebridged_vX.Y.Z_windows_amd64.zip`（[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)）。

### 1. 环境准备与签名身份校验

前置条件：macOS 13+、Go `1.26.9+`（需原生 CGO 工具链）、Xcode Command Line Tools（Swift `5.9+`）、真实的 `Apple Development` 或 `Developer ID Application` 代码签名证书；可选安装 `ripgrep` 与 OpenAI `tunnel-client`（[`README.md:173-190`](https://github.com/edynasty/codebridge/blob/main/README.md#L173-L190)）。

```bash
git clone https://github.com/edynasty/codebridge.git
cd codebridge
bash desktop/macos/Building/check-signing-identity.sh
```

若本机无有效证书，需在 Xcode 的 `Settings → Accounts → Manage Certificates` 添加 `Apple Development` 证书。打包流程严格拒绝使用 ad-hoc 证书伪造签名；仅在显式接受本地非 TCC/非 LaunchAgent 开发构建时才可使用 `--unsigned-dev`（[`README.md:64-85`](https://github.com/edynasty/codebridge/blob/main/README.md#L64-L85)）。

### 2. 构建守护进程与签名打包 `CodeBridge.app`

```bash
REV="$(git rev-parse --short HEAD)"
make build-daemon VERSION="0.4.2-${REV}"
bash desktop/macos/Building/build-app.sh \
  --version 0.4.2 \
  --build-number "${REV}" \
  --daemon bin/codebridged
```

- 示例版本号 `0.4.2` 来自快速安装流程（[`README.md:64-85`](https://github.com/edynasty/codebridge/blob/main/README.md#L64-L85)）；手动安装小节仍保留 `0.1.0-${REV}` 示例（[`README.md:192-203`](https://github.com/edynasty/codebridge/blob/main/README.md#L192-L203)）。`make build-daemon` 以 `CGO_ENABLED=1` 编译 `codebridged`（`Makefile:70-85`）。
- 打包脚本支持通过 `--sign-identity` / `--team-id`（或环境变量 `CODEBRIDGE_SIGNING_IDENTITY` / `CODEBRIDGE_TEAM_ID`）指定证书与 Team ID，将 `codebridged` 嵌入 `Contents/Resources/DaemonPayload/codebridged`，按嵌套优先顺序完成签名并执行严格验签（[`README.md:192-203`](https://github.com/edynasty/codebridge/blob/main/README.md#L192-L203)）；脚本实现细节见 `macos-desktop-app`。

### 3. 安装应用与外部 LaunchAgent 服务

```bash
osascript -e 'tell application "CodeBridge" to quit' 2>/dev/null || true
rm -rf /Applications/CodeBridge.app
ditto desktop/macos/build/CodeBridge.app /Applications/CodeBridge.app
open -a /Applications/CodeBridge.app
```

随后在 `CodeBridge.app` 界面或菜单栏点击 **Settings & Diagnostics → Background Service: Install / Update…**（中文界面：**设置与诊断 → 后台服务：安装 / 更新…**）。安装器会验签内嵌负载，将 `codebridged` 原子安装到 App 包外部的 `~/Library/Application Support/CodeBridge/bin/codebridged`，生成并启动 `~/Library/LaunchAgents/com.codebridge.daemon.plist`（[`README.md:204-225`](https://github.com/edynasty/codebridge/blob/main/README.md#L204-L225)）。

验证守护进程健康度与 TCC 隔离安全：

```bash
~/Library/Application\ Support/CodeBridge/bin/codebridged ctl health
```

预期返回 `"status": "ok"` 且 `"computer_tcc": { "safe": true, ... }`（[`README.md:204-225`](https://github.com/edynasty/codebridge/blob/main/README.md#L204-L225)）。

### 4. 接入本地 MCP 客户端（`mcp-stdio`）

本地客户端无需公网服务器或隧道，直接在客户端 MCP 配置中添加 stdio 服务（[`README.md:227-243`](https://github.com/edynasty/codebridge/blob/main/README.md#L227-L243)）：

```json
{
  "mcpServers": {
    "codebridge": {
      "command": "/Users/<YOUR_USER>/Library/Application Support/CodeBridge/bin/codebridged",
      "args": ["mcp-stdio"]
    }
  }
}
```

- 按需在 `args` 中追加 `"-allow-computer"` 以向本地 stdio 客户端暴露 `computer_*` 工具；仅在使用自定义 `-run-dir` 时传入 `"-socket", "<PATH>"`（[`README.md:227-243`](https://github.com/edynasty/codebridge/blob/main/README.md#L227-L243)）。
- 也可在 `CodeBridge.app` 的 **Connections & Tunnel → Local MCP Stdio Bridge** 直接复制配置 JSON（[`README.md:96-100`](https://github.com/edynasty/codebridge/blob/main/README.md#L96-L100)）。

### 5. 配置远程 ChatGPT（OpenAI Secure MCP Tunnel，可选）

1. 将 OpenAI `tunnel-client` 放到固定绝对路径（例如 `~/Library/Application Support/CodeBridge/vendor/tunnel-client/tunnel-client`）并赋予可执行权限（[`README.md:245-273`](https://github.com/edynasty/codebridge/blob/main/README.md#L245-L273)）。
2. 在 `~/Library/LaunchAgents/com.codebridge.daemon.plist` 的 `EnvironmentVariables` 中设置 `CODEBRIDGE_TUNNEL_BINARY`（保留已有的 `CODEBRIDGE_APP_TEAM_ID` 与 `CODEBRIDGE_APP_BUNDLE_ID`）；若网络需代理，在 `ProgramArguments` 追加 `-tunnel-extra-arg=--control-plane.http-proxy=http://127.0.0.1:<PORT>`。后续通过 App 更新服务时，`LaunchAgentMerge` 会自动保留自定义参数与环境变量（[`README.md:245-273`](https://github.com/edynasty/codebridge/blob/main/README.md#L245-L273)）。
3. 校验并重载 LaunchAgent（[`README.md:245-273`](https://github.com/edynasty/codebridge/blob/main/README.md#L245-L273)）：

```bash
plutil -lint ~/Library/LaunchAgents/com.codebridge.daemon.plist
launchctl bootout "gui/$(id -u)/com.codebridge.daemon" 2>/dev/null || true
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/com.codebridge.daemon.plist
launchctl kickstart -k "gui/$(id -u)/com.codebridge.daemon"
```

4. 在 `CodeBridge.app` 打开 **Settings & Diagnostics → Tunnel / Connection Target…**（**设置与诊断 → 隧道 / 连接目标…**）录入 **Tunnel ID** 与 **Runtime Key**；密钥仅保存在 `0600` 文件中且不写入 plist 或日志，切换目标仅重启 `tunnel-client`（[`README.md:245-273`](https://github.com/edynasty/codebridge/blob/main/README.md#L245-L273)，[`README.md:324-353`](https://github.com/edynasty/codebridge/blob/main/README.md#L324-L353)）。
5. 诊断与插件打包（勿使用绑定维护者 App ID 的 `make plugin-v2`，`Makefile:107-155`，[`README.md:245-273`](https://github.com/edynasty/codebridge/blob/main/README.md#L245-L273)）：

```bash
~/Library/Application\ Support/CodeBridge/bin/codebridged tunnel doctor
~/Library/Application\ Support/CodeBridge/bin/codebridged ctl health

go run ./tools/pluginpack \
  --package-dir deploy/agent-plugin-v2 \
  --mcp-url "<YOUR_MCP_ENDPOINT_URL>" \
  --app-id "<YOUR_CHATGPT_APP_ID>" \
  --out dist/codebridge-plugin-v2.zip
```

### 6. 显式本地授权与常用 CLI / 验证命令

- **本地授权与 macOS TCC**（[`README.md:275-297`](https://github.com/edynasty/codebridge/blob/main/README.md#L275-L297)）：在 `CodeBridge.app` 中按需启用 Files Access（或 CLI `codebridged files status|grant|revoke`）、Shell Access、Projects 与 Desktop Access。在 macOS 系统设置 **隐私与安全性** 中，仅向 `CodeBridge.app` 授予录屏（用于 `computer_observe`）、辅助功能与输入监控（用于 `computer_action` 与物理抢占），**切勿**将桌面 TCC 授予 `codebridged`；仅当确需读取 `~/Library/Containers/...` 等沙箱容器时才为 `codebridged` 考虑可选的 Full Disk Access。
- **常用诊断 CLI**（[`README.md:275-297`](https://github.com/edynasty/codebridge/blob/main/README.md#L275-L297)）：`codebridged version`、`ctl health`、`tunnel doctor`、`files status`、`msg list`、`msg subs`；多机 Hub 子命令与 `mcp-stdio` 远程模式详见 `daemon-mcp-core` 与 `universal-mcp-hub`。
- **开发验证、打包与静态二进制构建**（`Makefile:1-68`，`Makefile:70-85`，`Makefile:107-155`，[`README.md:301-320`](https://github.com/edynasty/codebridge/blob/main/README.md#L301-L320)，[`README.md:324-353`](https://github.com/edynasty/codebridge/blob/main/README.md#L324-L353)）：

```bash
make ci                                  # Go 格式、单测（清除宿主 fixture 环境变量）、vet、构建与 pluginpack 校验
make test-race                           # CGO_ENABLED=1 全量竞态检测
swift test --package-path desktop/macos  # Swift 包单元测试（IPC / App / Computer）
make vulncheck && make staticcheck       # 固定版本 govulncheck (v1.9.0) 与 staticcheck (v0.8.2)
make secrets                             # gitleaks 8.30.1 全历史密钥扫描
make apps-status                         # 只读检查本地残留旧版 CodeBridge.app
make apps-cleanup APPLY=1                # 需显式 APPLY=1 才隔离并清理已审查旧版应用
make deploy-macos                        # 经 desktop/macos/Building/deploy-local.sh 零残留构建、原子覆盖与守护进程同步校验
make prune-macos-history                 # 默认 --dry-run 检查历史 macOS 构建/部署/DB 备份残留；加 APPLY=1 执行清理
make build                               # 构建静态二进制（manager / client / doctor / hub；README.md:324-353 未列出 hub）
make build-hub-all                       # 交叉编译 Linux/Windows/macOS 静态 codebridge-hub 至 dist/hub/ 并生成 SHA256SUMS.txt
make verify-plugin-v1                    # 运行 tools/pluginpack 测试与 deploy/agent-plugin 校验脚本
make verify-plugin-v2                    # 运行 tools/pluginpack 测试与 deploy/agent-plugin-v2 校验脚本
make release-packages                    # 同时构建 plugin-unified 与 gemini-skills 发行包（默认 UNIFIED_VERSION=1.0.23）
```
