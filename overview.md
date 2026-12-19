# 项目总览与快速开始

> CodeBridge 将通用 AI 客户端（Muse、Gemini、Claude Desktop、ChatGPT、Cursor、Codex、Antigravity 等标准 MCP 客户端）安全桥接到一台或多台真实 macOS/Windows 宿主机环境；本条目梳理项目定位、MCP 能力矩阵、Universal MCP 与多机 Hub 模式、V2 原生宿主与 V1 自托管架构对比、技术栈与顶层目录职责，以及 macOS 本地构建、签名安装、LaunchAgent 部署和 MCP/Tunnel 接入的完整快速开始指南。

## 项目定位与设计原则

CodeBridge（当前主线为 **CodeBridge V2**）用于将通用 AI 客户端——包括 **Muse、Gemini、Claude Desktop、ChatGPT、Cursor、Codex、Antigravity** 及任意标准 MCP 客户端——连接到一台或多台真实 **macOS 与 Windows** 机器；默认不暴露公网 TCP 监听端口，所有 HTTP 端点均为鉴权且显式启用（opt-in）（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)）：

- **macOS**：单用户 LaunchAgent（`codebridged`，Go）+ 原生 SwiftUI/AppKit 桌面应用与菜单栏宿主适配器（`CodeBridge.app`），提供桌面观测与控制，发布为 `.dmg` 安装包（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)）。
- **Windows 10/11 (x64)**：本地 Windows 守护进程（`codebridged.exe`，纯 Go）+ 原生 WebView2 桌面控制中心（`CodeBridge.exe`），发布为 Inno Setup `.exe` 安装向导与便携 `.zip` 包（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)）。
- **本地与远程 MCP 通道升级**：零端口 `mcp-stdio` + 内置于 `codebridged` 的可选 **Embedded HTTP MCP**（`/mcp` Streamable HTTP 与 `/sse` Legacy SSE）+ 可拆分部署的 **Split Multi-PC Hub**（`codebridge-hub`，纯 Go `CGO_ENABLED=0`），并保持对 OpenAI Secure MCP Tunnel 的完整向后兼容（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)）。

V2 围绕三个一级领域构建，并确立 **Bridge-first architecture, Background-by-default execution, Desktop-on-demand** 的演进原则（[`docs/v2/README.md:5-14`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L5-L14)）：

1. **Bridge**：负责 MCP 接入、调用方身份、能力集、项目授权、策略/审批与密钥治理。
2. **Runtime**：负责持久化会话（Session）、运行（Run）、ProviderSession、事件日志（Event）、产物（Artifact）与崩溃恢复（[`docs/v2/README.md:72-89`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L72-L89)）。
3. **Computer**：负责按需观测与控制真实桌面，强制独占仲裁与物理用户输入即时抢占。

系统所有能力默认失败关闭（fail-closed），且**不存在模型可见的权限授予路径**：文件、Shell、桌面与后台浏览器授权均由本机用户显式决定并绑定调用主体（[`README.md:136-140`](https://github.com/edynasty/codebridge/blob/main/README.md#L136-L140)，[`docs/v2/README.md:72-89`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L72-L89)）。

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
| 本地编码代理（可选） | `agent_start`, `agent_status`, `agent_result`, `agent_cancel`, `runs_list`, `events_wait` | **默认关闭**以保证长连接稳定；需通过 `-enable-agent-tools` 或 `CODEBRIDGE_ENABLE_AGENT_TOOLS=1` 开启，支持 `omp`、`codex`、`opencode` provider（[`cmd/codebridged/main.go:165-193`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L165-L193)） |

## Universal MCP 与多机 Hub 模式

CodeBridge V2 通过统一的 Go 内核 `internal/mcphub`（见 `modules/mcphub`）同时支持 **Embedded（自带）** 与 **Split（拆分）** 两种 Universal MCP Hub 模式，提供 **Streamable HTTP（`/mcp`）**、**Legacy SSE（`/sse`）**、**Bearer Token + OAuth 2.1 / RFC 9728** 以及兼容 Gemini/Muse 的 Schema 配置文件（`-schema-profile universal`）（[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）：

- **Local Stdio（零端口）**：`codebridged mcp-stdio`，macOS/Windows 桌面应用提供即拷即用的 JSON 配置；传入 `-hub-url`（及令牌参数）时可切换为远程多机 Hub 模式（[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)，[`cmd/codebridged/main.go:536-605`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L536-L605)）。
- **Embedded HTTP MCP（内置于 `codebridged`）**：默认关闭；在 **Connections & Tunnel → Embedded HTTP MCP Server** 启用后暴露经鉴权的本地 `/mcp` + `/sse` 端点，开启 **Accept Peer PCs** 后可在单机纳管更多对端主机（[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）。
- **Split Multi-PC Hub（`codebridge-hub` / `codebridged hub`）**：通过 `codebridge-hub enroll create` 生成一次性注册码接入 macOS 与 Windows 主机，支持 `deploy/Dockerfile.hub` 与 `deploy/Caddyfile.hub` 部署，经 `host_list` + `host` 参数或 `/hosts/{host_id}/mcp` 路由（[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）。**构建差异**：[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169) 写作 `make build-hub`，但当前 `Makefile:1-69` 并无 `build-hub` 目标；本机 `bin/codebridge-hub`（`./cmd/hub`）包含在 `make build` 中以 `CGO_ENABLED=0` 构建，跨平台静态二进制（Linux/Windows/macOS，含 `SHA256SUMS.txt`）则由新增目标 `make build-hub-all` 输出至 `dist/hub/`（`Makefile:71-142`）。
- **一键部署与 Cloudflare Tunnel 暴露**：`deploy/hub/README.md` 提供四种免公网 IP / 免端口映射的接入方式，均支持免账号 Quick Tunnel（`--cf-quick`）与永久域名 Named Tunnel（`--cf-token` + `--public-url`）（[`deploy/hub/README.md:1-73`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/README.md#L1-L73)，[`deploy/hub/README.md:85-150`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/README.md#L85-L150)）：Docker（`./deploy/hub/deploy-docker.sh`，保留持久化卷 `hub_data` 与 `deploy/hub/docker-compose.hub.yml`，支持 `--domain` 与 `--local`）、Linux `systemd`（`sudo ./deploy/hub/install-linux.sh`，低权限用户 `codebridge-hub`，支持 `--binary` 与 `--upgrade-only`）、Windows 计划任务（`deploy/hub/install-windows.ps1`，支持 `-BinaryPath`），以及将本机内置 HTTP MCP（`http://127.0.0.1:8090`）直接反代出去的零部署脚本 `./deploy/hub/expose-cf.sh` 与 `.\deploy\hub\expose-cf.ps1`（须将令牌作用域切为 `remote_ai`，`local_mcp` 令牌会拒绝经代理/Cloudflare 的请求）；多台 PC 通过 `enroll create` 生成的 `cbenroll_...` 一次性配对码反向接入 `/hub/v1/connect`。
- **按主体隔离授权与审计**：Files、Shell 与 Desktop 授权在 macOS 和 Windows 桌面端按端点主体隔离（`tunnel:*`、`hub:*`、`hub:embedded:*`、`local_mcp`），并支持按端点过滤 Activity 日志（[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）。

完整接入步骤与各客户端 JSON 示例见 `docs/universal-mcp.md`（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）。

## 架构对比：V2 原生单机宿主 vs 传统 V1 自托管

```mermaid
flowchart TB
  subgraph V2["V2: 原生宿主 + Universal MCP（主架构，macOS / Windows）"]
    V2Clients["AI 客户端 (Muse / Gemini / Claude / ChatGPT / Cursor / Codex / Antigravity)"]
    V2Clients -->|"OpenAI Secure MCP Tunnel"| Tunnel["tunnel-client (受托管子进程)"]
    V2Clients -->|"Streamable HTTP /mcp 或 Legacy SSE /sse (Bearer / OAuth 2.1)"| Hub["codebridge-hub / codebridged hub (可选 Split Multi-PC Hub)"]
    V2Clients -->|"stdio"| Stdio["codebridged mcp-stdio (本地 Socket 或 -hub-url)"]
    V2Clients -->|"可选 Embedded /mcp & /sse (默认关闭)"| Daemon["codebridged / codebridged.exe (Go 本地守护进程)"]
    Tunnel -->|"受保护本地通道 + Per-Launch Bearer (macOS: run/mcp.sock)"| Daemon
    Hub -->|"多机路由 /hosts/{host_id}/mcp"| Daemon
    Stdio -->|"本地 MCP 通道 (local_mcp)"| Daemon
    Daemon --> Store["SQLite runtime.db + AgentRuntime"]
    Daemon -->|"Host IPC Unix Socket (macOS: Security.framework 活体签名校验)"| App["CodeBridge.app (macOS SwiftUI + AppKit + CodeBridgeComputer)"]
    App --> TCC["macOS TCC 边界 (仅 App 持有录屏 / 辅助功能 / 输入监控)"]
    Daemon -->|"本地宿主控制通道"| WinApp["CodeBridge.exe (Windows Go + WebView2 桌面控制中心)"]
  end

  subgraph V1["V1: 跨平台自托管中继（Legacy）"]
    V1Client["ChatGPT / MCP 客户端"] -->|"公网 HTTPS + OAuth 2.1 / PKCE"| Mgr["codebridge-manager (公网控制面)"]
    Agent["codebridge-client (Linux / Windows / 远端主机)"] -->|"出站 gRPC AgentService.Connect 双向流"| Mgr
    Agent --> WS["白名单工作区目录 (受限沙箱)"]
  end
```

两种架构的适用场景与安全边界对比如下（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)，[`README.md:136-140`](https://github.com/edynasty/codebridge/blob/main/README.md#L136-L140)，[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)，[`README.md:324-353`](https://github.com/edynasty/codebridge/blob/main/README.md#L324-L353)，[`docs/v2/README.md:72-89`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L72-L89)，[`docs/architecture.md:3-110`](https://github.com/edynasty/codebridge/blob/main/docs/architecture.md#L3-L110)）：

| 维度 | CodeBridge V2（主架构） | 传统 V1（Legacy 自托管） |
| --- | --- | --- |
| **适用场景** | 单机或多机 macOS（macOS 13+）与 Windows 10/11 (x64) 深度开发、通用 MCP 客户端直连/中枢路由、原生桌面控制/预览（macOS）与后台浏览器 | 非 macOS 宿主机（Linux / Windows / 远端服务器）经自建公网 HTTPS 接入 |
| **核心进程** | macOS：外部 per-user LaunchAgent `codebridged`（Go）+ 签名原生应用 `CodeBridge.app`（Swift）；Windows：本地守护进程 `codebridged.exe`（纯 Go）+ 原生 WebView2 控制中心 `CodeBridge.exe`；可选多机中枢 `codebridge-hub` / `codebridged hub` | 公网控制面 `codebridge-manager` + 受管端 `codebridge-client` + 诊断工具 `codebridge-doctor` |
| **公网暴露与传输** | 默认**零公网 TCP 端口**：`tunnel-client` 以每次启动生成的 Bearer 令牌反向连接，macOS 本地 MCP 仅监听 `0700` 目录下的 Unix Socket（`run/mcp.sock`）；可选显式启用鉴权的 **Embedded HTTP MCP**（`/mcp`、`/sse`）或独立 **Split `codebridge-hub`**（Bearer Token + OAuth 2.1 / RFC 9728） | `codebridge-manager` 暴露公网 HTTPS `/mcp`，`codebridge-client` 发起出站 gRPC/HTTP2 `AgentService.Connect` 双向流 |
| **身份与隔离边界** | macOS 上 `codebridged`（`CGO_ENABLED=1`）通过 `Security.framework` 活体校验 `CodeBridge.app` 的 Team ID 与 Bundle ID（`com.codebridge.app`），`DAEMON_COMPUTER_TCC_MUST_BE_NONE` 确保 TCC 权限仅归属 App；Windows 由本地 `CodeBridge.exe` 直接管控授权与项目作用域；授权与审计按调用端点主体隔离（`tunnel:*`、`hub:*`、`hub:embedded:*`、`local_mcp`） | OAuth 2.1/PKCE 将 `sub` 经 `CODEBRIDGE_OAUTH_ACCOUNT_MAP` 映射到 `account_id`；设备凭据经一次性注册码签发，服务端仅存 SHA-256 哈希，客户端以 `0600` 本地保存 |
| **持久化与数据面** | SQLite `runtime.db` 持久化授权、项目、会话、事件日志与审计 | Manager 不落盘源码载荷，仅存设备/账号/凭据哈希；工具结果按 JSON Schema `outputSchema` 校验后返回 `structuredContent` |
| **桌面与交互安全** | `TWO_CLASS_INPUT_TRUST_MODEL`（仅引擎自身合成事件受信任，其他输入立即抢占）、`DISPLAY_OFF_AWAKE` 与系统休眠区分、帧绑定操作（macOS） | 仅面向受限工作区代码读写/搜索与受控代理运行，无 macOS 桌面控制能力 |

## 技术栈与顶层目录职责

### 技术栈

- **Go `1.26.9`**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)）：核心守护进程、MCP 服务端、多机 Hub 与 V1 服务端/客户端实现。macOS V2 `codebridged` 必须开启 `CGO_ENABLED=1` 以调用 macOS `Security.framework` 校验 Host IPC 对端进程；`codebridge-manager`、`codebridge-client`、`codebridge-doctor` 与 `codebridge-hub` 使用 `CGO_ENABLED=0` 静态构建（`Makefile:1-69`），Windows V2 `codebridged.exe` 与 `CodeBridge.exe` 采用纯 Go 构建（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)）。
- **独立 Spike 子模块（`tools/widget-peer-spike/go.mod`）**：模块名 `github.com/edynasty/codebridge/widget-peer-spike`（`go 1.26.0`），与主模块解耦，仅直接依赖 `github.com/modelcontextprotocol/go-sdk v1.8.0` 与 `github.com/pion/webrtc/v4 v4.2.3-securityfix`（[`tools/widget-peer-spike/go.mod:1-38`](https://github.com/edynasty/codebridge/blob/main/tools/widget-peer-spike/go.mod#L1-L38)）。
- **Swift `5.9`（macOS 13+）**（[`desktop/macos/Package.swift:1-29`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L1-L29)）：SwiftUI + AppKit 原生桌面与菜单栏宿主应用 `CodeBridge.app`，以及独立权限/输入探针 `codebridge-probe`；视频采集与硬件编码基于 ScreenCaptureKit 与 VideoToolbox（[`docs/v2/README.md:15-70`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L15-L70)）。
- **Windows WebView2（`github.com/jchv/go-webview2`）**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)，[`go.mod:20-45`](https://github.com/edynasty/codebridge/blob/main/go.mod#L20-L45)）：为纯 Go Windows 原生桌面控制中心 `CodeBridge.exe` 提供 WebView2 绑定及加载器依赖（`github.com/jchv/go-winloader`），用于本地授权、项目作用域、会话日志、双向消息通道与隧道密钥控制（[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)）。
- **SQLite（`modernc.org/sqlite v1.59.0`）**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)）：纯 Go SQLite 驱动，支撑 `codebridged` 的持久化 Runtime Store（`runtime.db`）（[`cmd/codebridged/main.go:165-193`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L165-L193)）。
- **MCP SDK（`github.com/modelcontextprotocol/go-sdk v1.8.0`）**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)）：提供 MCP Streamable HTTP 与 stdio 协议栈及工具 Schema 校验。
- **WebRTC（`github.com/pion/webrtc/v4 v4.2.3-securityfix`、`github.com/pion/interceptor v0.1.43`）**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)，[`go.mod:20-45`](https://github.com/edynasty/codebridge/blob/main/go.mod#L20-L45)）：守护进程侧承载实况桌面预览的 RTP/H.264 媒体通道（[`docs/v2/README.md:15-70`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L15-L70)）。
- **gRPC 与 Protobuf（`google.golang.org/grpc v1.84.0`、`google.golang.org/protobuf v1.36.11`）**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)）：V1 Manager 与 Local Agent 之间的出站双向流通信（[`docs/architecture.md:3-110`](https://github.com/edynasty/codebridge/blob/main/docs/architecture.md#L3-L110)）。
- **身份与安全依赖**（[`go.mod:1-17`](https://github.com/edynasty/codebridge/blob/main/go.mod#L1-L17)，[`go.mod:20-45`](https://github.com/edynasty/codebridge/blob/main/go.mod#L20-L45)）：`github.com/golang-jwt/jwt/v5 v5.3.1`、`golang.org/x/oauth2 v0.36.0`、`golang.org/x/crypto v0.57.0`。

### 顶层目录与模块职责

更多模块内部实现与设计细节见 `architecture` 及各 `modules/*` 条目：

| 顶层目录 | 对应模块条目 | 核心职责 |
| --- | --- | --- |
| `cmd/` | `modules/cmd` | Go 可执行入口：V2 守护进程 `codebridged`（[`cmd/codebridged/main.go:34-104`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L34-L104)），`codebridge-hub` 以及 V1 `codebridge-manager`、`codebridge-client`、`codebridge-doctor` 等（`Makefile:1-69`，`Makefile:71-142`） |
| `internal/` | `modules/daemon`, `modules/mcphub`, `modules/runtime`, `modules/hostipc`, `modules/agentops`, `modules/agentprovider`, `modules/projectops`, `modules/manager` | V2 守护进程内核、Universal MCP Hub 核心（`internal/mcphub`）、SQLite 运行时存储、Host IPC 服务端与签名鉴权、本地 Agent Provider（OMP/Codex/OpenCode）、项目管理与 V1 Manager/Client 核心逻辑 |
| `desktop/macos/` | `modules/codebridgeapp`, `modules/codebridgeipc`, `modules/codebridgecomputer`, `modules/codebridge-probe` | Swift 5.9 包 `CodeBridgeMac`（[`desktop/macos/Package.swift:17-85`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Package.swift#L17-L85)）：含 `CodeBridgeApp` 菜单栏与桌面界面、`CodeBridgeIPC` 协议客户端、`CodeBridgeComputer` 仲裁与安全原语、`codebridge-probe` 探针，以及 `Building` 签名打包脚本 |
| `desktop/windows/` | `modules/windows` | Windows 10/11 (x64) 原生 WebView2 桌面控制中心 `CodeBridge.exe` 与安装包相关实现（[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)） |
| `schema/` | `modules/schema` | 能力清单、Host IPC v1.1 语言无关协议规范（[`schema/hostipc/v1/README.md:1-67`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L67)）及 SQLite 存储 Schema 定义 |
| `deploy/` | `modules/deploy` | LaunchAgent 模板、Hub 部署文件与一键 Cloudflare Tunnel 脚本（[`deploy/hub/README.md:1-73`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/README.md#L1-L73)）、插件源包目录（`deploy/agent-plugin/`、`deploy/agent-plugin-v2/`）及运维脚本（`Makefile:71-142`，[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)） |
| `tools/` | `modules/tools` | 插件打包工具 `pluginpack`、旧应用清理工具、独立 Go 子模块 `widget-peer-spike`（[`tools/widget-peer-spike/go.mod:1-38`](https://github.com/edynasty/codebridge/blob/main/tools/widget-peer-spike/go.mod#L1-L38)）及验收辅助脚本（`Makefile:71-142`） |
| `docs/` | — | V2 架构、授权模型、Provider 契约、阶段验收与实证报告（[`docs/v2/README.md:15-70`](https://github.com/edynasty/codebridge/blob/main/docs/v2/README.md#L15-L70)，[`docs/v2/evidence/browser-spike-20261006/README.md:1-42`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/browser-spike-20261006/README.md#L1-L42)）、Universal MCP 指南 `docs/universal-mcp.md`（[`README.md:1-11`](https://github.com/edynasty/codebridge/blob/main/README.md#L1-L11)，[`README.md:160-169`](https://github.com/edynasty/codebridge/blob/main/README.md#L160-L169)）及 V1 部署/OAuth/架构文档（[`README.md:324-353`](https://github.com/edynasty/codebridge/blob/main/README.md#L324-L353)） |

## 关键契约与扩展边界（Scope 新增覆盖）

### Host IPC v1.1 协议契约

`schema/hostipc/v1/README.md` 是 `codebridged` ↔ `CodeBridge.app` 线协议的语言无关唯一真相源（Go 与 Swift 绑定均据此手写，不从结构体生成），当前契约版本为 `1.1`（`1.0` 仅保留诊断/UI 兼容，不含 Computer 授权）（[`schema/hostipc/v1/README.md:1-67`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L67)）：

- **传输与帧格式**：仅监听 `0700` 目录下的 Unix Socket（默认 `$HOME/Library/Application Support/CodeBridge/run/hostipc.sock`，支持 `CODEBRIDGE_HOSTIPC_SOCKET` / `-host-socket` 覆盖），任何配置均不暴露 TCP。帧头为 `u32be header`，bit 31=`0` 为 JSON 控制帧（上限 1 MiB），bit 31=`1` 为二进制附件帧（上限 16 MiB），越界返回 `-32020 frame_limit` 并断连（[`schema/hostipc/v1/README.md:1-67`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L67)）。
- **握手与双向活体鉴权**：首包必须为 `host.hello`（`major` 必须为 `1`，`minor` 须在 `{daemonMinor, daemonMinor-1}` 范围内）；`role:"app"` 同时执行两道 fail-closed 校验——Peer UID 一致性（`getpeereid`/`LOCAL_PEERCRED`）与通过 `LOCAL_PEERPID` 调用 `Security.framework`（`SecCodeCopyGuestWithAttributes` + `SecRequirementCreateWithString` + `SecCodeCheckValidity`）校验运行中进程签名；未配置签名身份时直接拒绝（`signing_identity_not_configured`）（[`schema/hostipc/v1/README.md:79-121`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L79-L121)）。
- **方法方向与 Tunnel 管理**：`methods.json` 定义 `app_to_daemon`、`daemon_to_app`、`daemon_to_app_notification` 三向路由；`tunnel.status`/`tunnel.configure` 仅限签名 App 调用且每次复验签名，API Key 只以 `0600` 文件路径（`api_key_file`）传递并持久化至 `tunnel.json`，切换目标仅重启 `tunnel-client` 子进程。`computer.open_session`/`observe`/`act`（守护进程仅放行 `move`、`wait`）/`control`（`resume_agent` 仅限人类）/`close_session` 标记为 Phase 1 LOCAL 已实现；`computer.describe`/`targets`、`host.prepare_restart` 与 `approval.present`/`cancel` 仍返回 `-32601 unsupported`（[`schema/hostipc/v1/README.md:123-193`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L123-L193)）。
- **桌面安全状态上报（1.1）**：`computer.state` 为 App → daemon 的 JSON-RPC 请求（非通知），由唯一上报连接独占，每次连接生命周期分配新 `arbiter_instance` UUID 并保持连续序号；`display_off_awake` 与 `system_sleep` 严格区分，human hold 持久化且在断连/重启后保留，EOF 与启动阶段会原子挂起所有非终态 ComputerSession（[`schema/hostipc/v1/README.md:259-310`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L259-L310)）。
- **审批管理、只读检视器与完成回放（1.1 增量）**：签名 App 可用 `--approvals-only` 调用 `runtime.command` 的 `approval_status`/`approval_revoke`（`approval_api_version:1`，Once 有效期 `300s`，待审批 10 分钟截止，daemon 重启会使旧 Once 与待审批失效）（[`schema/hostipc/v1/README.md:312-355`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L312-L355)）；普通签名 App 可调用只读 `runs_list`/`run_inspect`（`runtime_view_version:1`，单页默认 50 / 上限 100）及 `run_history`（[`schema/hostipc/v1/README.md:1-67`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L67)，[`schema/hostipc/v1/README.md:376-400`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L376-L400)），以及基于 `StoreInstallID` 与 `after_pos` 的 `completion_events` 终态回放（单页最多扫描 1000 条日志、返回 200 条），配合仅作 best-effort 唤醒提示的 `notify.post`（`kind:"run"`）（[`schema/hostipc/v1/README.md:444-499`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L444-L499)）。

### 插件源包差异（`deploy/agent-plugin` vs `deploy/agent-plugin-v2`）

- **`deploy/agent-plugin-v2`（当前 V2 包源，v1.0.16）**：面向 ChatGPT 插件与 Codex，绑定已注册 V2 App ID，走 ChatGPT → OpenAI Secure MCP Tunnel → Mac `tunnel-client` → 本地 UDS → `codebridged`（`caller_class=remote_ai`）；`https://cb.edynasty.asia/mcp` 仅作为兼容清单占位，不证明第三方 HTTP 客户端能直达 V2。内含 7 个 V2 Skill（`codebridge-setup`、`codebridge-projects`、`codebridge-code`、`codebridge-agent`、`codebridge-browser`、`codebridge-desktop`、`codebridge-messaging`），明确剔除 V1 专属的 `codebridge-ops`/`codebridge-write`/`codebridge-subagent`；根 `mcp.json` 使用 `streamable-http` 而 `.mcp.json` 使用 `http`。文档同时明确当前 Mac App 界面不再新建 Trusted Execution 窗口（历史 schema-11 策略仅在过期或撤销前继续生效），各能力独立授权，且默认禁用 `agent_*`/`runs_list`/`events_wait`（[`deploy/agent-plugin-v2/README.md:1-75`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/README.md#L1-L75)）。
- **`deploy/agent-plugin`（文档标为候选 v2.1.0，未安装）**：注意与 `Makefile` 的口径差异——`Makefile:1-69` 与 `Makefile:71-142` 中 `plugin-v1`（输出 `dist/codebridge-plugin-v1-1.0.5.zip`）与 `verify-plugin-v1` 仍指向 `--package-dir deploy/agent-plugin` 及已注册 V1 App ID，但该目录当前 `README.md` 已重写为「候选 v2.1.0（未安装）」，描述统一 `run` 入口下的 Pi 七工具（`read/write/edit/bash/grep/find/ls`，不含 `list` 别名）、ChatGPT Web / Codex Desktop / Portable Agent Plugins 三种发现链路及 `tools/pluginpack` 打包验收流程（警告不要安装到 V1 endpoint），且仍包含「可信执行」预授权与 `sandbox-exec` 项目作用域 Bash 授权表述（[`deploy/agent-plugin/README.md:1-80`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L80)）。

### 托管浏览器生产策略实证结论

`docs/v2/evidence/browser-spike-20261006/README.md`（基线 `dbb22b7`，属**实证 Spike 而非生产验收**）记录了受管浏览器选型与 macOS TCC/Keychain 实测结论（[`docs/v2/evidence/browser-spike-20261006/README.md:1-42`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/browser-spike-20261006/README.md#L1-L42)）：

- **生产路线（B2 模式）**：采用 CodeBridge 自有、用生产签名身份整体重签名的专用 Chromium 构建，否决复用用户日常 Chrome（后者共享 `Chrome Safe Storage` 与 LaunchServices/TCC 身份且自动更新破坏构建确定性）。
- **已验证约束与缺陷**：同 profile 下 headless ↔ headed 的 cookie/localStorage 双向连续（v10、真实钥匙串密钥）；嵌套库必须完整一致重签（部分重签首次启动即崩溃）；`Chromium Safe Storage` 需按构建身份完成一次性本地人工授权（首次两问：条目密钥读取 action 24 与 XARA 团队 ID 校验 action 65538，均选 `Always Allow` 后跨 daemon 重启免提示，签名更新后需重新授权一次）；CDP 拒绝 `display-capture` 无法阻止 `getDisplayMedia` 挂起（Chrome 以 ~1 Hz 轮询 `kTCCServiceScreenCapture`），必须在引擎层面拒绝屏幕采集。
- **熔断验证与未证项**：实测期间 daemon 路径意外获得 `kTCCServiceScreenCapture` 后 `DAEMON_COMPUTER_TCC_MUST_BE_NONE` 按设计熔断（probe 拒绝、health 降级）；真实账号登录/OAuth、新主体 Local Network 提示、锁定钥匙串及运行中自动更新仍未实证。

## 开发者快速开始（macOS V2）

> 若仅需直接使用预编译桌面发行版，可从 GitHub Releases 下载 macOS `.dmg`（无 Developer ID 签名时为 `_unsigned-dev.dmg`）或 Windows 10/11 (x64) 安装向导 `CodeBridge_vX.Y.Z_windows_amd64_setup.exe` / 便携包 `codebridged_vX.Y.Z_windows_amd64.zip`（[`README.md:19-28`](https://github.com/edynasty/codebridge/blob/main/README.md#L19-L28)）。

### 1. 环境准备与签名身份校验

前置条件：macOS 13+、Go `1.26.9+`（需原生 CGO 工具链）、Xcode Command Line Tools（Swift `5.9+`）、真实的 `Apple Development` 或 `Developer ID Application` 代码签名证书；可选安装 `ripgrep` 与 OpenAI `tunnel-client`（[`README.md:173-190`](https://github.com/edynasty/codebridge/blob/main/README.md#L173-L190)）。

```bash
git clone https://github.com/edynasty/codebridge.git
cd codebridge
bash desktop/macos/Building/check-signing-identity.sh
```

若本机无有效证书，需在 Xcode 的 `Settings → Accounts → Manage Certificates` 添加 `Apple Development` 证书。打包脚本严格拒绝使用 ad-hoc 身份伪造 TCC 签名；仅在显式接受非 TCC/非 LaunchAgent 开发构建时才可使用 `--unsigned-dev`（[`desktop/macos/Building/build-app.sh:1-47`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L1-L47)，[`desktop/macos/Building/build-app.sh:83-132`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L83-L132)）。

### 2. 构建守护进程与签名打包 `CodeBridge.app`

```bash
REV="$(git rev-parse --short HEAD)"
make build-daemon VERSION="0.4.1-${REV}"
bash desktop/macos/Building/build-app.sh \
  --version 0.4.1 \
  --build-number "${REV}" \
  --daemon bin/codebridged
```

- 示例版本号 `0.4.1` 与一键安装指引一致（[`README.md:74-76`](https://github.com/edynasty/codebridge/blob/main/README.md#L74-L76)）；`make build-daemon` 以 `CGO_ENABLED=1` 编译 `codebridged`（`Makefile:69-73`）。
- `build-app.sh` 自动探测或通过 `--sign-identity` / `--team-id`（或环境变量 `CODEBRIDGE_SIGNING_IDENTITY` / `CODEBRIDGE_TEAM_ID`）验证真实苹果证书与 Team ID，执行 `swift build -c release`，将 `codebridged` 嵌入包内 `Contents/Resources/DaemonPayload/codebridged`，打包 `en.lproj` / `zh-Hans.lproj`，并按嵌套优先顺序以 `--options runtime --timestamp` 签名 `com.codebridge.probe`、`com.codebridge.daemon`、`com.codebridge.app`，最后执行 `codesign --verify --deep --strict`（[`desktop/macos/Building/build-app.sh:134-169`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L134-L169)，[`desktop/macos/Building/build-app.sh:214-249`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L214-L249)）。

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
5. 诊断与插件打包（勿使用绑定维护者 App ID 的 `make plugin-v2`，`Makefile:71-142`，[`README.md:245-273`](https://github.com/edynasty/codebridge/blob/main/README.md#L245-L273)）：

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

- **本地授权与 macOS TCC**（[`README.md:275-297`](https://github.com/edynasty/codebridge/blob/main/README.md#L275-L297)）：在 `CodeBridge.app` 中按需启用 Files Access（或 CLI `codebridged files status|grant|revoke`）、Shell Access、Projects 与 Desktop Access。在 macOS 系统设置 **隐私与安全性** 中，仅向 `CodeBridge.app` 授予录屏（用于 `computer_observe`）、辅助功能与输入监控（用于 `computer_action` 与物理抢占），**切勿**将桌面 TCC 授予 `codebridged`。
- **常用诊断 CLI**（[`README.md:275-297`](https://github.com/edynasty/codebridge/blob/main/README.md#L275-L297)，[`cmd/codebridged/main.go:34-104`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L34-L104)）：`codebridged version`、`ctl health`、`tunnel doctor`、`files status`、`msg list`、`msg subs`；另提供 `codebridged hub <cmd>`（`serve|enroll|hosts|tokens|doctor`）用于运行或管理 Universal Multi-PC MCP Hub（委托 `modules/mcphub`），且 `mcp-stdio` 支持通过 `-hub-url`（`CODEBRIDGE_HUB_URL`）、`-hub-token-file`（`CODEBRIDGE_HUB_TOKEN_FILE`）或 `CODEBRIDGE_HUB_TOKEN`、`-hub-host`（`CODEBRIDGE_HUB_HOST`）与 `-schema-profile`（`universal|raw`）切换到远程 Hub 模式（[`cmd/codebridged/main.go:536-605`](https://github.com/edynasty/codebridge/blob/main/cmd/codebridged/main.go#L536-L605)）。
- **开发验证与静态二进制构建**（`Makefile:1-69`，`Makefile:71-142`，[`README.md:301-320`](https://github.com/edynasty/codebridge/blob/main/README.md#L301-L320)，[`README.md:324-353`](https://github.com/edynasty/codebridge/blob/main/README.md#L324-L353)）：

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
make build                               # 构建静态二进制（manager / client / doctor / hub；README.md:338 未列出 hub）
make build-hub-all                       # 交叉编译 Linux/Windows/macOS 静态 codebridge-hub 至 dist/hub/ 并生成 SHA256SUMS.txt
make verify-plugin-v1                    # 运行 tools/pluginpack 测试与 deploy/agent-plugin 校验脚本
make verify-plugin-v2                    # 运行 tools/pluginpack 测试与 deploy/agent-plugin-v2 校验脚本
```
