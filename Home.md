# 项目总览与快速开始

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

---

## 目录导航

- **[[系统架构与信任边界|architecture]]** — 阐述 CodeBridge V2 的三大核心域、执行通道与领域模型、双进程与零公网端口拓扑、macOS TCC 物理隔离、Apple Security.framework 实时签名校验、fail-closed 本地显式授权机制，以及从 V1 到 V2 的演进与上游复用边界；修改跨模块边界、IPC 协议、权限策略或桌面控制路径前必读。
- **[[守护进程与 MCP 核心引擎|daemon-mcp-core]]** — 解析 codebridged 守护进程启动装配、CLI 子命令、Unix Socket Streamable HTTP MCP 入口、 tunnel-client 托管机制、批量代码/原生文件/异步 Shell 工具面、projectops 安全文件系统与补丁引擎、 隔离浏览器与 WebRTC 桌面预览代理、MCP Events 双向消息以及脱敏与 TCC 守卫边界。修改守护进程生命周期、 工具鉴权或安全路径逻辑前应先阅读本条目。
  - [[桌面控制、WebRTC 预览与安全守卫|daemon-mcp-core--computer-preview-and-security]] — 描述 codebridged 中桌面控制编排（Computer Broker 与 MCP 工具）、基于 Pion WebRTC 的实时桌面预览与 ICE/TURN 凭证签发、macOS TCC 被动守卫、受信任执行策略与项目根授权，以及 Keychain/内存密钥存储机制；修改桌面控制协议、预览信令、权限隔离或凭据存储前需阅读本条目。
  - [[守护进程装配、CLI 与隧道托管|daemon-mcp-core--daemon-lifecycle-and-tunnel]] — 解析 codebridged 的 CLI 子命令分发、Config 环境变量与路径派生、Daemon 装配启动与优雅停机顺序，以及 Unix Socket Streamable HTTP MCP 鉴权入口、本地 mcp-stdio 代理过滤、SQLite Store 领域接口契约和 OpenAI tunnel-client 子进程托管与热切换机制。修改守护进程生命周期、入口鉴权、本地桥接或隧道监管前应先阅读本条目。
  - [[批量代码 MCP 工具引擎|daemon-mcp-core--fast-code-tools]] — 实现面向高吞吐代码读写与检查的 5 个批量 MCP 工具（read_batch、quick_outline、batch_search、apply_edits、run_checks），统一封装权限与审计门控、路径归一化、字节预算裁剪、噪声过滤、脱敏及并发调度；修改批量文件/搜索/编辑/检查行为、安全白名单或输出预算策略前应阅读本条目。
  - [[后台隔离浏览器引擎与安全填充|daemon-mcp-core--isolated-browser-engine]] — 描述 internal/daemon 中基于 CDP 管道的后台隔离浏览器子系统，涵盖 cdpBrowser 进程管理与 failClosed 机制、Profile/Session 生命周期与操作车道调度、Policy v2 站点准入与审批门控、输出边界拦截与敏感反射脱敏、Exact-Origin 凭据安全填充（secure_fill）以及浏览器子任务委托租约约束；修改浏览器工具、隔离策略、凭据填充或代理委托逻辑前需先阅读本条目。
  - [[MCP 路由、双向事件与审批审计|daemon-mcp-core--mcp-events-and-approval]] — 定义 CodeBridge daemon 的 /mcp 调用方分级路由（CallerClass）、工具集注册总控、 工具调用审计脱敏中间件、MCP Events（host.message）双向消息与 Webhook 投递协议， 以及工具调用审批门控（approvalGate）、本地/远程决策与 Grant 作用域校验契约。 修改 MCP 工具可见性、审计字段、事件订阅或审批流前必读。
  - [[原生文件、异步 Shell 与补丁引擎|daemon-mcp-core--projectops-files-and-shell]] — 解析 internal/projectops 的受限路径约束、敏感文件屏蔽、防符号链接/硬链接逃逸、原子发布、可回滚补丁与私有 Git 检查点引擎，以及 internal/daemon 中项目读写工具、原生文件工具和受沙箱/异步后台化（bg_N）原生 Shell 工具的授权校验、信任根限定、审计流水与输出预算控制。修改文件安全边界、补丁/检查点事务、原生文件信任授权或远程 Shell 超时与后台调度前需阅读本条目。
- **[[部署配置、插件打包与运维工具|deployment-and-plugins]]** — 汇总 CodeBridge 的生产部署、Agent Plugin（V1/V2）打包校验、隔离 Native Files 与 P27 资格验证、陈旧应用清理以及 GitHub Actions CI/发布流水线；在修改 LaunchAgent、Docker/Caddy/systemd 自托管配置、插件清单或 macOS 打包发布流程前应先阅读本条目。
  - [[V2 Agent 插件规范与技能体系|deployment-and-plugins--agent-plugin-v2]] — 定义面向 ChatGPT 与 Codex 的 CodeBridge V2 Agent 插件源包契约、连接身份隔离规范、 七大技能包与接口元数据、独立本地授权边界及静态/实时验证脚本。修改插件清单、MCP 传输配置、App 绑定、技能路由或远程 tools/list 契约前须先阅读本条目。
  - [[CI/CD 发布流水线与桌面运维工具|deployment-and-plugins--ci-release-and-macos-ops]] — 详解 GitHub Actions 的 CI 质量门禁（ci.yml）与标签发布流水线（release.yml）、macOS 陈旧应用安全清理工具（tools/appcleanup）以及 P27 签名资格验收脚本（deploy/p27）。在调整构建矩阵、发布签名/公证逻辑、/Applications 清理护栏或 P27 独立验收包流程前应先阅读本条目。
  - [[macOS LaunchAgent 与 Native Files 运维|deployment-and-plugins--macos-launchd-lifecycle]] — 描述 macOS 用户级 LaunchAgent 模板、只读 launchd 巡检、生产迁移评审方案（A-exit/B/P20-activation）与独立 Native Files 模式的完整生命周期及离线交接验证流程；在修改 plist 约束、执行迁移校验或运维 files-only 实例前阅读。
  - [[插件打包工具与 V1 候选插件包|deployment-and-plugins--plugin-packaging-and-v1]] — 覆盖基于 tools/pluginpack 的声明式插件叠加打包机制与 deploy/agent-plugin 受检入插件源包的双端清单、三条客户端发现链路、技能包约定及 verify-plugin.sh 校验流程。 在修改插件构建规则、清单字段、技能说明或发布前验证脚本时应先阅读本条目。
  - [[自托管部署与本地预览栈|deployment-and-plugins--self-hosted-deployment]] — 详解基于 Docker Compose、Caddy 反向代理与 Linux systemd 的 CodeBridge 自托管部署及本地端到端预览工作流，涵盖公网 TLS/HTTP2 终结、/admin 隔离与 gRPC/MCP 分流、三套 Compose 编排的环境变量与卷设计对比、容器客户端子代理凭证种子化及回环代理重写，以及一键本地预览注册和 systemd 用户级托管机制；调整自托管编排、Caddy 规则或容器启动流程前应先阅读。
- **[[Host IPC 协议与跨进程契约|host-ipc-protocol]]** — 定义 codebridged（Go 服务端）与 CodeBridge.app（Swift 客户端/本地引擎）之间基于 Unix Socket 的 Host IPC v1.1 语言无关跨进程契约，涵盖二进制长度前缀帧、JSON-RPC 2.0 双向消息、host.hello 版本与能力协商、双层 fail-closed 鉴权、角色权限矩阵、错误码及 computer.state 安全状态确认协议；在修改任一端线协议、新增方法或调整鉴权/能力门控前必读。
  - [[Go 服务端传输与双层鉴权引擎|host-ipc-protocol--go-server-and-peer-auth]] — 实现 codebridged 侧 Host IPC v1 的 Go 传输层与双层 fail-closed 对端鉴权引擎，涵盖 Unix 域套接字监听与连接生命周期、带限额的 JSON-RPC 2.0 / 二进制附件帧编解码、host.hello 握手与冻结方法表鉴权、Darwin 内核凭证与 Security.framework 实时签名核验、反向 daemon_to_app 请求与单附件帧武装、notify.post 通知推送及 OnDisconnect 状态回收。修改本地进程间通信、对端鉴权策略或 Computer 操作线协议前应先阅读本条目。
  - [[Host IPC v1.1 协议规范与 Schema|host-ipc-protocol--protocol-spec-and-schemas]] — 定义 codebridged 与 CodeBridge.app 之间语言无关的 Host IPC v1.1 契约与 JSON Schema， 涵盖 0700 Unix Domain Socket 传输、二进制长度前缀帧、双向 JSON-RPC 2.0、host.hello 版本与能力协商、 错误码/reason 体系、角色权限方向矩阵，以及 computer.state 上报、runtime.command 检查器/审批/完成事件回放与脱敏不变量； 修改 Go/Swift 绑定或新增本地宿主 RPC 方法前必读。
  - [[Computer 状态上报与安全控制契约|host-ipc-protocol--swift-computer-and-trust-ipc]] — 定义 macOS Swift 端 CodeBridgeIPC 面向设备控制与安全边界的 Host IPC 线协议绑定，涵盖 computer.state 确认式状态上报、daemon_to_app 的 Computer 操作与 H.264 预览流、本地凭据库单向上送、 隧道目标热切换，以及 TrustedExecution 与 Native File/Shell/Computer 信任策略客户端。修改桌面控制、 权限预检、凭据或信任授权的 Swift/Go 跨端契约前必读。
  - [[运行时检查、审批与完成通知客户端|host-ipc-protocol--swift-runtime-and-approval-ipc]] — 定义 macOS Swift 端 CodeBridgeIPC 围绕 runtime.command、approval.decision 与 notify.post 构建的业务客户端与本地状态机契约，涵盖 AppLaunchMode 受限启动、审批转义与精确选择器校验、 completion_events 游标回放及原子去重收件箱，以及只读运行检查器、原生历史分页、工具调用审计、Dot 消息、 浏览器委派撤销与项目管理的数据模型和错误边界。修改 macOS 审批、运行视图或 runtime.command 跨端契约前必读。
  - [[Swift 全双工会话与对端信任校验|host-ipc-protocol--swift-session-and-peer-trust]] — macOS 端 CodeBridgeIPC 的底层传输、长度前缀帧编解码、JSON-RPC 2.0 协议协商、全双工会话多路复用以及客户端侧 fail-closed 守护进程信任核验模块；在修改 Unix Socket 传输、双向帧调度、通知转发、或调整签名与外部安装拓扑校验前必读。
- **[[传统 V1 自托管 Manager 与 Client|legacy-v1-stack]]** — 覆盖面向 Linux、Windows 与远程服务器的传统 V1 自托管双端架构：公网 HTTPS MCP 入口与 gRPC 调度中心 Manager、内置 OAuth 2.1/PKCE 授权服务与资源校验器、Protobuf/gRPC 双向流契约、远端 Client 节点注册与工具代理执行流程，以及 codebridge-doctor 端到端诊断工具。修改 V1 服务端路由、鉴权、设备协议或远端代理行为前阅读。
  - [[端到端连通性与配置诊断|legacy-v1-stack--doctor-diagnostics]] — 介绍传统 V1 自托管架构诊断工具 codebridge-doctor 的 CLI 参数、环境变量与退出码语义， 逐阶段拆解 internal/doctor/check.go 的巡检流水线（/healthz、OAuth 受保护资源与授权服务器元数据、 /mcp 401 Bearer 挑战、公网 /admin 404 阻断、携带 Access Token 的认证 MCP 冒烟与工具 OutputSchema 合规检查，以及内网 /admin/devices 在线态核验），用于排查自托管部署、反向代理与 OAuth 配置故障。
  - [[gRPC 双向流与通信协议契约|legacy-v1-stack--grpc-wire-protocol]] — 定义旧版 V1 架构中 Manager 与远端 Client 之间的 Protobuf/gRPC 双向流接口 AgentService.Connect、统一 Envelope 帧格式、工作区与工具策略声明以及断线重连后的持久化 RunEvent 增量回放契约；修改线缆消息、注册校验、工具策略过滤或重连同步逻辑前必读。
  - [[Manager 调度中心与管理控制台|legacy-v1-stack--manager-core-and-admin]] — 传统 V1 自托管架构中 Manager 控制平面的核心实现，涵盖公网 HTTPS MCP 入口与 gRPC 设备调度中心的启动装配、路由和限流鉴权中间件、多账号映射（AccountResolver）、在线设备注册表、动态工具策略过滤、结构化输出 Schema 与运行事件 Broker；同时包含管理面 Admin API、内嵌维护 Web UI、插件清单与静态资源服务，以及仅记录元数据的 JSONL 审计日志（auditlog）和基于 SQLite 的 MCP 调用历史库（mcpcallstore）。在修改 V1 路由、多租户隔离、工具裁剪或运维控制台前阅读本条目。
  - [[内置 OAuth2 授权与设备凭据认证|legacy-v1-stack--oauth-and-device-auth]] — 深入说明 V1 Manager 的三套认证组件：内置 OAuth 2.1/PKCE 授权服务（authserver）、保护 /mcp 入口的 JWT/JWKS 资源校验器（oauthresource），以及面向远端 Client 入网与凭据生命周期的设备认证存储（authstore）。修改 OAuth 授权流程、CIMD/DCR 客户端校验、JWKS 缓存策略或设备注册凭据落盘逻辑前阅读。
  - [[远端 Client 节点与本地配置 UI|legacy-v1-stack--remote-client-and-local-ui]] — 覆盖传统 V1 自托管远端节点 cmd/client 及其配套配置、凭据、工作区校验与本地 Web UI 模块：包括启动参数与配置合并、进程级 RunManager 装配、首次注册码入网与设备凭据原子持久化、gRPC 双向流指数退避重连、工具请求与子代理生命周期代理、断线后运行头同步与游标事件回放，以及默认绑定回环地址、带随机 CSRF Token 校验与环形日志缓冲的本地配置 UI。修改 V1 客户端连接、凭据存储、配置热重载、工具转发或本地控制台前阅读。
- **[[macOS 桌面应用与桌面控制引擎|macos-desktop-app]]** — 原生 macOS 宿主应用 CodeBridge.app（SwiftUI + AppKit）、纯安全原语库 CodeBridgeComputer、诊断工具 codebridge-probe 与签名打包流水线；负责桌面工作台、外部 LaunchAgent 后台服务安装、ScreenCaptureKit 截屏/VideoToolbox 推流、CGEvent 注入与人类接管抢占安全模型。修改 macOS UI、TCC 权限边界、桌面控制状态机或发版签名流程前应先阅读本条目。
  - [[本地权限与宿主环境诊断工具|macos-desktop-app--codebridge-probe-diagnostics]] — 介绍 macOS 诊断工具 codebridge-probe 及其可复用库目标 CodeBridgeNativeProbe 的命令接口、 只读非弹窗探测机制、Host IPC 握手验证与 JSON 报告格式；排查 TCC 权限归因分歧、输入监控 fail-closed、受保护目录超时或守护进程握手失败时查阅。
  - [[桌面控制引擎与输入安全模型|macos-desktop-app--computer-engine-and-safety]] — 描述 CodeBridgeComputer 纯安全原语模块与 CodeBridgeApp 本地桌面控制执行引擎的协同架构，涵盖双类输入信任模型、挂起与代际状态机、逐事件越界与焦点校验、宿主机环境收敛、全双工 Host IPC 上报及截屏/H.264 预览/输入注入与抢占监听组件；修改 macOS 桌面控制、安全门控或远程接管逻辑前需阅读本文。
  - [[原生工作台与外部后台服务管理|macos-desktop-app--macos-app-workbench]] — CodeBridge.app 的原生 macOS 前端与外部守护进程运维层，整合 AppKit/SwiftUI 生命周期、受限启动模式、电源断言、NSStatusItem 菜单栏、NavigationSplitView 六分区工作台、F2 拓扑的 DaemonInstaller（SecStaticCode 校验、原子替换回滚与 LaunchAgent 合并）以及面向 Host IPC 的异步监控链路；修改桌面端 UI、权限确认流、本地化或 daemon 安装与监控逻辑前应阅读本条目。
  - [[应用签名、打包与本地冒烟脚本|macos-desktop-app--macos-signing-and-packaging]] — 描述 CodeBridge.app 从 SwiftPM 多目标构建、证书与 launchd gui 域预检、嵌套优先代码签名与 DaemonPayload 嵌入，到历史应用包安全隔离清理及本地只读探针/Host IPC 冒烟验证的完整流水线。 修改 macOS 打包脚本、签名校验策略、Info.plist 权限文案、应用图标或本地验收流程前应阅读本条目。
- **[[项目总览与快速开始|overview]]** — CodeBridge 将通用 AI 客户端（Muse、Gemini、Claude Desktop、ChatGPT、Cursor、Codex、Antigravity 等标准 MCP 客户端）安全桥接到一台或多台真实 macOS/Windows 宿主机环境；本条目梳理项目定位、MCP 能力矩阵、Universal MCP 与多机 Hub 模式、V2 原生宿主与 V1 自托管架构对比、技术栈与顶层目录职责，以及 macOS 本地构建、签名安装、LaunchAgent 部署和 MCP/Tunnel 接入的完整快速开始指南。
- **[[运行时存储与代理执行引擎|runtime-and-agents]]** — 覆盖 CodeBridge V2 基于 SQLite 的持久化 Runtime Store（Schema v1–v15 迁移、主体绑定授权与审批状态机、事件日志与只读投影）、runengine 跨平台子进程调度与孤儿回收，以及 agentport/agentprovider/agentops 对本地编码代理会话、上下文索引和能力契约的抽象与编排；在修改持久化表结构、Run 状态流转、权限治理或 CLI 代理适配前应先阅读本条目。
  - [[代理契约、能力规范与 Provider 适配|runtime-and-agents--agent-contracts-and-providers]] — 定义 CodeBridge V2 v1 冻结的本地代理端口抽象（agentport）、显式能力与计算机控制工具 Schema（schema/capabilities/v1），以及面向 OMP、Codex 与 OpenCode 的 Provider 适配层 （agentprovider）。修改代理接口、CLI 启动参数、事件背压、进程组回收、历史快照或受限浏览器模式前应先阅读本条目。
  - [[AgentOps 代码上下文与本地会话编排|runtime-and-agents--agentops-tools-and-sessions]] — 实现本地工作区路径隔离、敏感路径过滤与权限规则持久化，承载文件/Git 读取、符号索引、LSP 引用、依赖图、带检查点的受控写入与 Bash 执行，并管理长生命周期 RunManager 状态机、子代理调度及 OMP/Codex/OpenCode 原生会话分页与一致性快照读取；改动本地工具、权限门控、运行持久化或会话适配器前应阅读。
  - [[主体权限授予与审批策略状态机|runtime-and-agents--grants-approvals-and-policy]] — 解析 internal/runtime 中主体绑定的 Files/Shell/Desktop/Browser 四类权限授予、审批请求与受管 Grant 生命周期、TrustedExecutionPolicy 与委托授权准入边界、Browser 会话状态机及重启恢复、以及网站凭证元数据与 Keychain 的两阶段持久化流程。修改策略准入、撤销清理或重启恢复逻辑前应阅读此条目。
  - [[事件日志、Run 状态机与只读投影|runtime-and-agents--journal-runs-and-projections]] — 定义 internal/runtime 中统一事件日志（events）、局部原始记录分离（run_raw_records）、MCP 事件与工具调用留痕、 Run 准入与状态机校验、Computer 会话控制权切换，以及面向 UI/远端消费者的只读投影（Inspector、Completion、 ResolveNativeHistoryBinding）；修改状态流转、游标分页、脱敏裁剪或只读快照逻辑前阅读。
  - [[RunEngine 跨平台进程调度与恢复|runtime-and-agents--runengine-process-lifecycle]] — 剖析 internal/runengine 如何衔接 runtime.Store 与 agentport.Provider 实现守护进程托管的持久化 Run 准入校验、并发限流、超时截止控制、PrepareExecution 执行前授权挂载、Redact 脱敏、跨平台 ProcessControl 进程组身份校验，以及守护进程重启后的 D10 孤儿进程清理与故障恢复机制；在修改 Run 状态流转、子进程回收、取消语义或恢复不变量前应先阅读本条目。
  - [[Runtime Store 与 Schema 迁移|runtime-and-agents--runtime-store-and-migrations]] — 描述 CodeBridge V2 基于单连接 SQLite WAL 与 BEGIN IMMEDIATE 串行事务的 Runtime Store 核心架构、领域实体与项目/会话持久化约束、Schema v1–v15 单向前进增量迁移与高版本拒绝保护，以及 V1 历史数据只读导入与 WAL/高频事件裁剪维护机制；在修改持久化表结构、事务边界、迁移步骤或审计留存策略前应先阅读本条目。
- **[[冒烟验证、性能基准与专项实验|testing-and-verification]]** — 梳理 CodeBridge 的本地与 CI 质量门禁（fmt、非缓存测试、CGO 竞态、Swift 测试、govulncheck、staticcheck、Gitleaks 与跨平台构建），以及统一守护进程、Provider/浏览器基准与安全、V2 存储、P27 外部资格校验和两项严格隔离的专项实验探针的使用方式与安全边界。变更验证流水线、新增冒烟夹具或调整安全隔离策略前请先阅读。
- **modules**
  - [[cmd|modules--cmd]] — 汇聚 CodeBridge 的全部可执行程序入口：V1 远程设备代理客户端（client）、中心服务端（manager）、V2 本机守护进程与多功能 CLI（codebridged）、独立多机 Hub（hub）、运维自检（doctor）以及隔离验收与冒烟测试工具（run-smoke、store-smoke、unified-smoke、p27qualification）。修改命令行参数、环境变量优先级、启动装配或进程级隔离边界时需查阅本模块。
