# 系统架构与信任边界

> 阐述 CodeBridge V2 的三大核心域、执行通道与领域模型、双进程与零公网端口拓扑、macOS TCC 物理隔离、Apple Security.framework 实时签名校验、fail-closed 本地显式授权机制，以及从 V1 到 V2 的演进与上游复用边界；修改跨模块边界、IPC 协议、权限策略或桌面控制路径前必读。

## 核心域与架构原则

CodeBridge V2 将系统划分为三个一等核心域，并确立 **Bridge-first architecture, Background-by-default execution, Desktop-on-demand** 原则（[`docs/v2/architecture.md:11-59`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L11-L59)）：

- **Bridge**：负责请求接入、调用方身份解析、能力注册表、项目授权、策略审批与密钥引用，是长期架构中心。
- **Runtime**：持有持久化工作所有权，管理 `Session`、`Run`、`ProviderSession`、事件日志、`Artifact`、崩溃恢复与通知游标。
- **Computer**：将真实桌面抽象为受控租约资源，覆盖观测、输入注入、人机独占仲裁、实时预览与人类接管。

V2 拆解了旧版混合状态与请求管线的“上帝核心”，形成单向分层架构（[`docs/v2/architecture.md:109-147`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L109-L147)、[`docs/v2/provider-contracts.md:7-55`](https://github.com/edynasty/codebridge/blob/main/docs/v2/provider-contracts.md#L7-L55)）：

1. **无状态 Bridge kernel**：执行 `ingress adapter -> caller identity -> capability registry -> policy decision -> dispatch -> result shaping + audit event`，不持有域状态、不自行裁决策略、不依赖具体 Provider。
2. **五个有状态领域服务**：`Project`（根目录/可写/敏感路径）、`Policy`（规则/审批/授权/调用方上限）、`Secret`（Keychain 引用）、`Runtime`（运行与日志）、`Computer broker`（桌面会话投影与引擎桥接）。
3. **Provider 端口与实现**：依赖方向严格为 `Bridge kernel -> domain services -> provider ports <- provider implementations`；Provider 之间绝不互相调用，组合只能发生在领域服务内或由 Agent 以 `agent_internal` 身份经 Bridge 发起。旧版 `Event Bus`、`Extension Registry`、`Skills` 与混合 `Identity/Credential` 均被移除。

**双执行通道（F18/F19）**：执行通道是能力的静态声明属性而非运行模式——`computer.*` 属于 `interactive` 通道，其余能力（宿主机 shell、受管后台浏览器、agent harness）均为 `background` 通道，在守护进程域内执行，不占可见桌面且无 Computer TCC 权限（[`docs/v2/architecture.md:226-272`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L226-L272)、[`docs/v2/architecture.md:666-733`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L666-L733)）。系统不设 AUTO 模式、不设隐式路由、也不设 per-Run 通道状态；通道记录在每条事件上（schema v3），同一 `Run` 可并发使用后台能力与 `ComputerSession`，`HUMAN_HOLD` 仅冻结桌面租约而不中断同 Run 后台任务。受管后台浏览器是守护进程内置 CDP 管道引擎，使用独立受管 profile（绝不附着或读取用户日常浏览器），受 `(profile, BrowserSite)` 策略与独立输出闸门约束，仅允许由 `local_ui` 显式触发本地 Open Login 进入有头登录（[`docs/v2/architecture.md:273-317`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L273-L317)）。

## 领域模型与事件日志

V2 领域模型包含七个核心实体，遵循“共享 ID、日志、策略与产物契约，但分离语义不同的状态机”的设计决策（F5、F6）（[`docs/v2/architecture.md:318-373`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L318-L373)、[`docs/v2/architecture.md:374-439`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L374-L439)）：

| 实体 | ID 前缀 | 职责与核心不变量 |
| --- | --- | --- |
| **Project** | `prj_…` | 文件、shell 与 agent 的授权边界，记录授权根目录、可写标志与敏感路径规则 |
| **Session** | `ses_…` | 长期工作上下文（关联 0 或 1 个 `project_id`，状态 `open \| archived`），归组多个 `Run` 与 `ComputerSession`，作为 `session` 授权作用域；无运行态与结果，单独 `session_id` 不授予权限 |
| **Run** | `run_…` | 单次执行目标（`kind: agent \| cloud`），沿用 V1 状态机（`queued -> running -> completed \| failed \| cancelled \| timeout \| interrupted`），记录进程身份（pid/启动时间/进程组）与关联链（`parent_run_id`、`continues_run_id`）；恢复或云交接一律新建 Run，绝不迁移（F11） |
| **ProviderSession** | `psn_…` | harness 原生会话绑定（OMP / Codex / OpenCode），仅存本地 locator（不导出）；每个 ProviderSession 至多一个活跃 Run，对话原文权威仍归 harness 原生存储 |
| **ComputerSession** | `cmp_…` | 单个桌面目标的租约控制（非 Run），独立状态机（`starting -> active <-> suspended -> closed \| failed`），维护 `controller`（`agent \| human \| none`）、`controller_epoch`、租约、授权动词/应用范围与 `geometry_generation` |
| **Event** | `RuntimeEvent` | 唯一事件主干：全局单调 `pos`（单游标订阅）+ 按流（`run:<id>`/`computer:<id>`/`session:<id>`/`host`/`system`）连续 `seq`（缺口检测与幂等重放）+ 可选 `channel` |
| **Artifact** | `art_…` | 持久化产物元数据（`file`/`patch`/`commit`/`branch_ref`/`report`/`test_result`/`log_bundle`/`cloud_result`/`saved_screenshot`），含摘要、敏感度与保留级别；观测帧仅驻内存，不作产物 |

`Turn` 刻意不建模为实体（仅作事件可选 `turn_ref` 与 UI 投影），通用 `*Context` 容器也被上述具名实体取代（[`docs/v2/architecture.md:318-373`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L318-L373)）。所有状态变更与对应 `RuntimeEvent` 在**同一 SQLite 事务**内提交（修复 V1 分离写入缺陷），且像素、视频、密钥、完整文件内容与隐藏推理绝不写入日志（[`docs/v2/architecture.md:374-439`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L374-L439)、[`docs/v2/provider-contracts.md:183-249`](https://github.com/edynasty/codebridge/blob/main/docs/v2/provider-contracts.md#L183-L249)）。多 Agent 编排由守护进程记录 `parent_run_id`、`ModelPolicy` 与 `BudgetPolicy` 衰减，内部规划归各 Provider；本地向云端交接采用基于 Git 私有 ref 的增量检查点，云端产出以 `Artifact` 返回并由本地显式应用，严禁静默覆盖脏工作树（[`docs/v2/architecture.md:666-733`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L666-L733)）。

## 进程拓扑与跨进程通信

V2 采用**双进程拓扑**将持久化权威与桌面特权彻底分离，并移除 V1 的公网 Manager 中继（F1、F2、F3、F9、F14）（[`docs/v2/architecture.md:148-224`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L148-L224)、[`docs/v2/architecture.md:524-584`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L524-L584)）：

```mermaid
flowchart TB
  ChatGPT["ChatGPT / Remote MCP Client"] -->|"HTTPS long-poll"| Tunnel["OpenAI Secure MCP Tunnel"]
  Tunnel --> TunnelClient["tunnel-client (supervised by codebridged)"]
  TunnelClient -->|"Streamable HTTP + Bearer"| MCPSock["mcp.sock (UDS 0600, 0 TCP)"]
  LocalMCP["Local MCP Client (opt-in)"] -->|"Peer UID only"| MCPSock

  subgraph Daemon["codebridged (Go, launchd PPID=1, external path, computer_tcc.safe=true)"]
    MCPSock --> Kernel["Bridge Kernel (stateless pipeline)"]
    Kernel --> Policy["Policy / Project / Secret (Keychain refs)"]
    Kernel --> Runtime["Runtime (Session / Run / Journal / SQLite WAL)"]
    Kernel --> Broker["Computer Broker"]
    Kernel --> Browser["Managed Background Browser (CDP pipe)"]
    Runtime --> AgentProv["AgentProvider (OMP / Codex / OpenCode)"]
  end

  Broker -->|"computer.* / approval.* / notify.post"| IPCSock["hostipc.sock (UDS 0600, UID + Security.framework)"]
  IPCSock -->|"computer.state / approval.decision / runtime.*"| Kernel

  subgraph App["CodeBridge.app (Swift, macOS TCC boundary: Screen / AX / Input)"]
    IPCSock --> Engine["ComputerEngine (SCK / CGEventInjector / InputArbiter / TapMonitor)"]
    IPCSock --> UI["Approval UI / Notifications / DaemonInstaller"]
    Engine -.->|"Phase 2 WebRTC human plane"| Widget["ChatGPT Preview Widget (optional TURN)"]
  end
```

- **`codebridged`（唯一状态与策略权威）**：Go 守护进程（对应 `modules/cmd`、`modules/daemon`、`modules/runtime`、`modules/hostipc`、`modules/agentprovider`），作为外部独立 per-user `launchd` LaunchAgent（`PPID = 1`）常驻运行，独占 `~/Library/Application Support/CodeBridge/runtime.db`（SQLite WAL）。它监管 OpenAI `tunnel-client`、托管 harness 子进程与受管后台浏览器，确保 UI 退出、崩溃或网络断开时 `Run` 持续存活；重启时非终态 `Run` 转为 `interrupted` 并清理孤儿进程组，通知交付通过 UI-only `events_wait` 与本地通知完成，避免模型轮询（[`docs/v2/architecture.md:226-272`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L226-L272)、[`docs/v2/architecture.md:374-439`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L374-L439)）。
- **`CodeBridge.app`（原生宿主适配器）**：Swift 菜单栏登录项（对应 `modules/codebridgeapp`、`modules/codebridgeipc`、`modules/codebridgecomputer`），仅存 UI 偏好而不持有域状态或策略裁决权；负责 `ComputerEngine`（`ScreenCaptureKit`、`CGEventInjector`、`InputArbiter`、`TapMonitor`）、审批/通知展示、`DaemonInstaller` 及 Phase 2 WebRTC 预览。
- **Host IPC v1.1 与 `computer.state` 反向通道（F15）**：采用语言无关冻结契约（`modules/schema`），在 UDS 上以大端 32 位长度前缀承载双向 JSON-RPC 2.0 控制帧（≤1 MiB）与二进制图像附件帧（≤16 MiB），握手协商 `major.minor` 与能力标志（`N` 与 `N-1` 兼容，主版本失配或未协商能力一律 fail-closed 返回 `unsupported`）（[`docs/v2/provider-contracts.md:183-249`](https://github.com/edynasty/codebridge/blob/main/docs/v2/provider-contracts.md#L183-L249)、[`docs/v2/evidence/phase0-ipc.md:21-89`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/phase0-ipc.md#L21-L89)）。`computer.state` 是唯一 `App -> daemon` 的 Computer 请求：由单一连接在首个合法 `reset` 上绑定所有权，携带不可复用的 `arbiter_instance`（持久化防重放账本）与连续 `sequence`，守护进程事务提交读模型/回执/日志后返回 ACK；它仅作状态对账而非授权依据，连接断开（EOF）或持久化挂起失败将触发故障锁存（`computer_state_faulted`）并立即挂起所有非终态 `ComputerSession`（`controller = none`、`human_hold = true`、环境与权限置 `unknown`）（[`docs/v2/architecture.md:226-272`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L226-L272)、[`docs/v2/provider-contracts.md:108-182`](https://github.com/edynasty/codebridge/blob/main/docs/v2/provider-contracts.md#L108-L182)）。
- **模型面与人类面隔离（F9）**：MCP 传输离散图像与动作批次，WebRTC 仅向人类 Widget 传输实时视频与远程接管输入，视频绝不进入模型上下文；信令走同隧道 UI-only 工具，直连不可达时仅需可选 TURN（优先 `turnRest` 60–600s 临时凭据）（[`docs/v2/architecture.md:524-584`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L524-L584)）。

## 安全信任边界

### 外部守护进程与 macOS TCC 隔离（`computer_tcc.safe`）

Phase 0C 实测证实 macOS TCC 的责任归属边界是物理的：位于 `CodeBridge.app` bundle 内的守护进程会被 TCC 归因至 `com.codebridge.app` 从而继承截屏等权限（[`docs/v2/architecture.md:148-224`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L148-L224)、[`docs/v2/evidence/phase0c-production-f2.md:1-60`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/phase0c-production-f2.md#L1-L60)）。为此 V2 冻结了外部守护进程拓扑（F2、F14）：

- **载荷校验与外部安装**：已签名 `codebridged` 仅作为安装载荷随 `Contents/Resources/DaemonPayload/` 分发，由 `DaemonInstaller` 使用 `SecStaticCode`/`SecCodeCheckValidity` 逐级校验载荷、暂存文件与目标文件，原子安装至 `~/Library/Application Support/CodeBridge/bin/codebridged` 并注册 `~/Library/LaunchAgents/com.codebridge.daemon.plist` 交由 `launchd` 运行；旧 bundle 内可执行文件与 daemon `SMAppService` 生命周期已移除（[`docs/v2/architecture.md:148-224`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L148-L224)、[`docs/v2/evidence/phase0c-production-f2.md:1-60`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/phase0c-production-f2.md#L1-L60)）。
- **零 Computer TCC 不变量（`DAEMON_COMPUTER_TCC_MUST_BE_NONE`）**：`codebridged` 在启动及每个执行边界执行纯被动预检（`cb_daemon_passive_tcc` / `ComputerTCCBoundaryCheck`，调用 `CGPreflightScreenCaptureAccess`、`AXIsProcessTrusted`、`CGPreflightListenEvent`，永不弹窗申请），经 `host.health` 上报 `computer_tcc.safe`；若检测到任一 Computer TCC 权限生效即 fail-closed 拒服。生产矩阵验证仅 `CodeBridge.app` 持有 Screen Recording / Accessibility / Input Monitoring，外部守护进程及其 harness 子进程在自身路径主体下全部被拒（[`docs/v2/evidence/phase0c-production-f2.md:1-60`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/phase0c-production-f2.md#L1-L60)）。针对 `~/Documents`、`~/Desktop`、`~/Downloads` 的 Files-and-Folders 授权可独立持久化于外部守护进程，项目注册须采用限时探测，无权限时返回 `permission_denied: host_permission_required`（[`docs/v2/architecture.md:585-662`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L585-L662)）。

### Unix Domain Socket 零公网端口与调用方分类

`codebridged` 仅在 `0700` 每用户运行目录内创建 `0600` 权限的 `hostipc.sock` 与 `mcp.sock`，全配置下零公网及零未认证环回 TCP/UDP 监听（F3）（[`docs/v2/architecture.md:273-317`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L273-L317)、[`docs/v2/evidence/phase0-ipc.md:21-89`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/phase0-ipc.md#L21-L89)、[`docs/v2/evidence/phase0-ipc.md:179-218`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/phase0-ipc.md#L179-L218)）。远程流量仅由守护进程监管的 `tunnel-client` 发起出站 HTTPS 长轮询接入，并凭每启动生成的 `0600` Bearer secret 转发至 `mcp.sock`。

守护进程在启动时按调用方类别分别构建长生命周期 MCP Server，避免跨请求状态丢失并隔离工具面（[`docs/v2/architecture.md:273-317`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L273-L317)、[`docs/v2/evidence/phase0-ipc.md:21-89`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/phase0-ipc.md#L21-L89)）：

- `remote_ai`：经 Bearer 认证的隧道流量（错误密钥直接 `401`）；受本地远程上限约束，模型无权审批，Widget 仅可凭模型不可见的 `_meta` 一次性 token 经 `remote_human` 通道审批。
- `local_ui`：经代码签名认证的 `CodeBridge.app` Host IPC 连接；可执行本地显式授权与审批。
- `local_mcp`：无 Bearer 的同 UID 本地接入；默认禁用 `computer.*` 且不暴露审批渲染器，防止同用户进程借 TCC 混淆代理。
- `agent_internal`：受管 `Run` 凭运行作用域令牌回调，权限不超过父 Run 授权上限。

### Apple Security.framework 双向实时进程签名校验

Host IPC 拒绝信任对端自报的 `pid`、`bundle_id`、`team_id` 或路径，建立连接即验证同 UID（`LOCAL_PEERCRED`）并在双向强制活体签名校验（[`docs/v2/evidence/phase0-ipc.md:21-89`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/phase0-ipc.md#L21-L89)、[`docs/v2/evidence/phase0-tcc.md:61-84`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/phase0-tcc.md#L61-L84)、[`docs/v2/provider-contracts.md:183-249`](https://github.com/edynasty/codebridge/blob/main/docs/v2/provider-contracts.md#L183-L249)）：

- **守护进程校验 App（强制 `CGO_ENABLED=1`）**：`host.hello` 声明 `role=app` 时重读 `LOCAL_PEERPID` 确认与 accept 时一致，调用 `SecCodeCopyGuestWithAttributes` 与 `SecCodeCheckValidity` 校验 Apple 锚定策略（`anchor apple generic and certificate leaf[subject.OU]="<team>" and identifier "<bundle>"`）。`CGO_ENABLED=0` 构建默认以 `-32010` fail-closed 拒绝 `app` 角色；`diagnostics`/`harness` 仅获得 `local_mcp` 身份，且方法分发严格按“方向/存在性 -> 角色 -> 可用性”顺序返回 `-32601 unsupported` 或 `-32011 role_forbidden`。
- **App 校验守护进程**：`modules/codebridgeipc` 通过 `LOCAL_PEERTOKEN` 提取内核审计令牌构建实时 `SecCode`，以 Apple 锚定 `SecRequirement` 执行 `SecCodeCheckValidity` 校验，并明确拒绝可执行文件位于 app bundle 内的守护进程。生产信任基准来自签名封存的 App 元数据，`role=app` 不接受任何环境变量绕过，ad-hoc 签名无法通过校验（[`docs/v2/architecture.md:585-662`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L585-L662)、[`docs/v2/evidence/phase0-tcc.md:61-84`](https://github.com/edynasty/codebridge/blob/main/docs/v2/evidence/phase0-tcc.md#L61-L84)）。

### Fail-closed 本地显式授权与人机独占

权限采用 `verb + selector` 模型，`deny > allow > ask`（未匹配默认 `ask`），最终有效权限遵循衰减公式 `local policy ∩ caller-class ceiling ∩ parent-run grants`；**不存在任何模型可见工具可创建或扩大权限**（F4）（[`docs/v2/architecture.md:585-662`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L585-L662)）。

- **独立本地授权面**：签名 `CodeBridge.app` 移除了统一策略编辑器与 Trusted Execution 窗口，各类高危能力均由独立入口授权且绝不互相隐含扩展（[`docs/v2/trusted-execution.md:1-74`](https://github.com/edynasty/codebridge/blob/main/docs/v2/trusted-execution.md#L1-L74)）：
  - **Shell Access…**：绑定认证主体的持久全用户非交互 `bash` 授权，无授权时直接以 `native_shell_grant_required` 终局拒绝（不触发自动放宽），撤销时立即终止活跃托管进程组。
  - **Files Access…**：精确根目录与动作授权。
  - **Desktop Access…**：主从绑定的持久 Computer 授权（跨会话复用直至撤销，不走逐操作审批），独立于 macOS TCC 与急停快捷键（⌘⇧Esc 仅停止输入，不撤销 Shell/Desktop 授权）。
  - **Agent / Browser**：各自走审批与独立授权；`remote_human` 仅限 `once`/`session` 作用域且绑定请求主体与 TTL，严禁授予 `project`/`always`/`secret.read`/`cloud.upload`，守护进程重启作废所有待决审批（[`docs/v2/architecture.md:585-662`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L585-L662)）。
  - **Schema 11 兼容边界**：后端仍按请求校验既有 `trusted_execution_policies`（含过期检查）及带 `sandbox-exec` 隔离的旧项目级 Shell 授权，并保留 `trusted_execution_status`/`trusted_execution_revoke` 运维查询与撤销路径（[`docs/v2/trusted-execution.md:75-126`](https://github.com/edynasty/codebridge/blob/main/docs/v2/trusted-execution.md#L75-L126)）。
- **Computer 注入与安全边界（F7、F16）**：`InputArbiter` 与序列化 `CGEventInjector` 同驻 `CodeBridge.app` 消除跨进程 TOCTOU；每个动作批次须引用 `frame_id`，且在每次低层事件注入前重检会话激活、`arbiter_instance`、`controller_epoch`、`geometry_generation`、帧新鲜度、应用作用域及受保护界面（阻止操作 CodeBridge 自身窗口、系统隐私/认证对话框与密码管理器）（[`docs/v2/architecture.md:453-523`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L453-L523)）。输入监测遵循 `TWO_CLASS_INPUT_TRUST_MODEL`：仅引擎自身 PID + 会话标记的 `selfSynthetic` 可信，其余一切事件均作 `nonSelfInput` 立即抢占释放按住键鼠并置入 `human_hold`（仅人类显式 Resume 或静默窗口后重新观测可解除）；TCC 缺失、IPC 断开、锁屏、屏保、`DISPLAY_OFF_AWAKE`、休眠或宿主状态不可用均 fail-closed 中止输入（[`docs/v2/architecture.md:453-523`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L453-L523)、[`docs/v2/architecture.md:524-584`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L524-L584)、[`docs/v2/architecture.md:585-662`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L585-L662)）。
- **密钥与浏览器凭据隔离**：密钥仅存 macOS Keychain，存储库只存引用；受管浏览器禁用所有页面权限请求（维持 F2），密码值不向调用方回显，安全填充须同时满足 `local_ui` 授予的 `secret.read`、站点浏览授权及写入边界的精确 `https` 源校验（[`docs/v2/architecture.md:273-317`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L273-L317)、[`docs/v2/architecture.md:585-662`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L585-L662)）。

## 无人值守远程桌面与息屏观测边界

针对息屏运行与锁屏宿主机场景，V2 确立了单一 Computer 媒体栈下的双路径隔离决策（[`docs/v2/unattended-remote-desktop.md:7-82`](https://github.com/edynasty/codebridge/blob/main/docs/v2/unattended-remote-desktop.md#L7-L82)）：

- **双图形会话路径隔离（非回退阶梯）**：`CodeBridge.app` 继续独占 `ScreenCaptureKit` 静帧、VideoToolbox H.264、帧/几何戳记、输入仲裁与 TCC 检查，`codebridged` 负责 MCP、`ComputerSession`、WebRTC 传输、策略与日志且永不获得 Computer TCC 权限。两条图形路径严格分离：
  1. **本地控制台路径**：仅当 `display_off_awake` 下有界单次 `SCStream` 产出带像素缓冲区的全新 `.complete` 或 `.started` 帧时才允许只读观测（不唤醒物理显示器，不启动输入事件监听且输入保持禁用）；`.blank`、`.suspended`、`.stopped`、缺失状态与超时一律报错，绝不回传历史帧。
  2. **已认证 macOS 远程图形会话路径**：`screen_locked`、`screen_saver`、`off_console`、`system_sleep` 与 `unknown` 环境下观测与输入均 fail-closed 拒绝；锁屏图形运维须由操作者自行按系统配置门禁启用并授权 Apple Screen Sharing（如 Apple 芯片 High Performance Screen Sharing，使用 UDP 5900–5902）或 Remote Management / Apple Remote Desktop 虚拟显示器，`CodeBridge.app` 仅可通过 `ScreenCaptureKit` 枚举其产生的虚拟显示器，绝不自动配置系统服务、不读写/注入锁屏密码、不修改 TCC，也不得将虚拟会话宣称为解锁原本地控制台（[`docs/v2/unattended-remote-desktop.md:150-213`](https://github.com/edynasty/codebridge/blob/main/docs/v2/unattended-remote-desktop.md#L150-L213)）。
- **采集健康状态、模型静帧交付与受限电源保持**：任何息屏/亮屏、几何变化、锁屏、休眠、控制台切换、权限丢失、链路断开或仲裁切换均作废旧帧、推进 epoch/generation、释放按住输入并丢弃排队动作（[`docs/v2/unattended-remote-desktop.md:7-82`](https://github.com/edynasty/codebridge/blob/main/docs/v2/unattended-remote-desktop.md#L7-L82)）。App 通过 Host IPC 上报脱敏采集状态（`starting` / `available` / `idle` / `blank` / `suspended` / `stopped` / `no_frames`（超过 3 秒无回调）/ `invalid`），经 `preview_status` 暴露给 Widget 且严禁记录像素、窗口文本、SDP、地址或能力密钥。`computer_observe` 与返回图像的 `computer_action` 按序返回紧凑 JSON `TextContent` 与原始 PNG/JPEG `ImageContent`（长边 ≤2048px、编码 ≤4 MiB、默认不落盘），刻意不声明 `outputSchema` 与 `structuredContent` 以防客户端隐藏图像，且从 `starting` 启动的观测须等待守护进程提交 `computer.state(active)` 后才返回（[`docs/v2/unattended-remote-desktop.md:150-213`](https://github.com/edynasty/codebridge/blob/main/docs/v2/unattended-remote-desktop.md#L150-L213)）。已从 UI 移除的本地 Remote availability 窗口若此前已武装，仅在启动时按既有未过期截止时间通过 `kIOPMAssertPreventUserIdleSystemSleep` 对账（默认关闭、不可续期、电池供电须显式开启且电量低于 30% 释放、不覆盖息屏/合盖/系统休眠，进程退出或崩溃由内核释放）。

## 应用包生命周期、发布产物与插件分发边界

- **macOS 应用包目录职责与事务式清理**：明确区分仓库内构建输出（`build-app.sh` 默认输出至 `desktop/macos` 构建目录并拒绝 `--output-dir` 指向 `/Applications`）、受保护正式应用（`/Applications/CodeBridge.app`，永不作为清理候选）、单一回滚包（`/Applications/.CodeBridge.app.previous`，默认受保护且仅在新版通过验收后凭 `--allow-rollback` 纳入清理）、受保护状态目录（`~/Library/Application Support/CodeBridge/`，含 `codebridged.previous` 与 `recovery-*` 恢复快照，应用清理不触碰），以及临时隔离批次目录（`~/Library/Caches/com.codebridge.app/app-cleanup/`）（[`docs/app-lifecycle.md:5-25`](https://github.com/edynasty/codebridge/blob/main/docs/app-lifecycle.md#L5-L25)、[`docs/app-lifecycle.md:26-87`](https://github.com/edynasty/codebridge/blob/main/docs/app-lifecycle.md#L26-L87)）。清理仅接受 `.CodeBridge-<purpose>-<short-commit>.app` 与显式授权的 `.CodeBridge.app.previous`，拒绝 `/Applications` 外部路径、嵌套路径、符号链接、运行中进程及被运营根目录引用的包；由 `modules/tools` 的 `appcleanup` 与 `cleanup-stale-apps.sh`（`make apps-status`、`make apps-cleanup APPLY=1`）按“验签与守护进程/隧道健康检查 -> 扫描运行态与引用 -> 移入含 `.codebridge-app-cleanup.json` 清单的隔离批次 -> 复检健康（失败即 `restore`）-> 仅清除该批次并复检”的事务顺序执行，全程不重启或干扰运行中的守护进程、隧道与正式应用。
- **V2 与传统 V1 发布产物划分**：推送 `v*` 标签后自动发布的 GitHub Releases 同时包含 V2 macOS 桌面与守护进程产物（配置 `Developer ID Application` 密钥时生成签名/公证 `.dmg`，否则生成带隔离属性移除提示的 `unsigned-dev.dmg` 与 `unsigned-dev.zip`——若无付费 Apple Developer 账号而需完整 macOS TCC/LaunchAgent 签名验证须使用免费 Apple Development 证书本地构建；并附带 macOS `arm64`/`amd64` 独立 CGO `codebridged` 归档及 V2 插件源码包）、V2 Windows x64 产物（Inno Setup 安装向导 `.exe` 打包原生 WebView2 桌面应用 `CodeBridge.exe`、`codebridged.exe` 与 V1 CLI 工具，以及免安装便携 `.zip`）与跨平台传统 V1 归档（`codebridge-client`、`codebridge-manager`、`codebridge-doctor`），所有归档与安装包统一附带 `SHA256SUMS` 校验（[`docs/releases.md:3-65`](https://github.com/edynasty/codebridge/blob/main/docs/releases.md#L3-L65)）。
- **ChatGPT 插件 V1/V2 权威与契约隔离**：插件源码目录（`modules/deploy` 下 V1 含 3 个工作区 Skills，V2 含 6 个原生守护进程 Skills：`codebridge-setup`、`codebridge-projects`、`codebridge-code`、`codebridge-agent`、`codebridge-browser`、`codebridge-desktop`）是维护权威，经 `modules/tools`（`pluginpack`）与 `make plugin-v2` / `make verify-plugin-v2` 生成的 ZIP 为可复现交付产物，线上发布记录是唯一上线状态权威；严禁在 V1 与 V2 之间混用 Skills、插件 ID、App ID、引导指针或版本号（[`docs/agent-plugin-maintenance.md:3-64`](https://github.com/edynasty/codebridge/blob/main/docs/agent-plugin-maintenance.md#L3-L64)）。清单策略保留根 `mcp.json`（`streamable-http`）与 `.mcp.json`（Codex `http`）的格式差异，`.app.json` 保留 `required: false`，且 V2 远程 HTTPS MCP 严禁设置 `requires_local_executor: true` 以确保 Web/桌面/移动端均可调用远程 Mac 宿主能力；同时明确区分模型可调用指令与受保护的 UI-only 回调（`preview_handoff`、`preview_signal`、`preview_status`、`preview_stop`、`approval_decide`、`approvals_pending`、`events_wait`）。

## V1 到 V2 演进策略与组件复用边界

V1 采用“公网边缘 Manager（`/mcp` + OAuth 2.1 + 租户路由）→ 双向 gRPC `AgentService.Connect` → 设备侧 Local Agent（一次性注册码 + 哈希设备凭证）”的中心化中继架构（[`docs/architecture.md:1-79`](https://github.com/edynasty/codebridge/blob/main/docs/architecture.md#L1-L79)）。V2 在不推倒重写可用 Runtime、也不沿袭 V1 安全妥协的前提下推进渐进演进（[`docs/v2/migration.md:1-54`](https://github.com/edynasty/codebridge/blob/main/docs/v2/migration.md#L1-L54)、[`docs/v2/migration.md:189-268`](https://github.com/edynasty/codebridge/blob/main/docs/v2/migration.md#L189-L268)）：

- **V1 代码处置与单向依赖**：
  - **保留并提升至 `codebridged`**：复用 `modules/agentops` 的 `RunManager` 状态机/并发/取消/超时、SQLite 存储与事件日志（迁移至 Application Support 目录并改为单事务与 `stream/seq + pos`）、CLI harness 启动与 `HarnessSessionAdapter`（OMP / Codex / OpenCode）、文件/git/LSP/补丁及敏感路径校验，以及 `modules/manager` 的 `outputSchema` 校验模式。
  - **重写或移除**：重写权限模块为带衰减与审批通道的 Policy v2；彻底移除模型可自批 `always` 规则的 `permission_grant`；用 `CodeBridge.app` 取代旧本地配置 UI。
  - **随 V1 冻结退役**：停止在主线扩展公网 Manager/gRPC 个人路径、OAuth 授权与设备注册（`modules/manager` 等）及 Docker 默认 Mac 部署，待 V2 替代路径达标后统一清理；其中设备轮换、JWT 校验与事件重放背压留作未来可选只限权 Fleet 连接器参考（[`docs/v2/architecture.md:666-733`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L666-L733)、[`docs/v2/migration.md:1-54`](https://github.com/edynasty/codebridge/blob/main/docs/v2/migration.md#L1-L54)）。
  - **原生资产与存储迁移**：仅将经验证的纯安全原语（`SuspensionModel`、`InputTrustModel`、`InputClassifier`）提升至生产模块 `modules/codebridgecomputer`，探针与自注入钩子严格保留在验收路径（`modules/codebridge-probe`）；V2 独立创建 `~/Library/Application Support/CodeBridge/runtime.db`（前向迁移不可降级，回滚须依赖备份），永不修改 V1 缓存库 `runs.db`；过渡期内只允许 V2 导入 V1 提升包，严禁 V1 反向依赖 V2（[`docs/v2/migration.md:55-117`](https://github.com/edynasty/codebridge/blob/main/docs/v2/migration.md#L55-L117)、[`docs/v2/migration.md:118-188`](https://github.com/edynasty/codebridge/blob/main/docs/v2/migration.md#L118-L188)、[`docs/v2/migration.md:189-268`](https://github.com/edynasty/codebridge/blob/main/docs/v2/migration.md#L189-L268)）。
- **上游 CodexBridge 复用边界（F13）**：`Fanch-hui/codex-bridge`（Phase 0 固定审计基线 `7844bb608a9a4e96ed09c084589b7825db77aa3e`，Apache-2.0，尚未导入源码）仅作为实现来源，绝不接管 CodeBridge 域模型、MCP 工具面或会话模型；复用严格遵循“固定版本包依赖 > 带归属复制 > 补丁队列 vendor”顺序，拒绝以插件或 fork 方式寄生于上游应用（[`docs/v2/migration.md:55-117`](https://github.com/edynasty/codebridge/blob/main/docs/v2/migration.md#L55-L117)、[`docs/v2/architecture.md:666-733`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L666-L733)）。所有上游能力必须隔离在 CodeBridge 自有协议适配层（`ApprovalPresenting`、`SecretStoring`、`Updating`、`AgentDetecting`、`ProjectPicking`）之后，双方类型互不穿越；`CodeBridge.app` 保持独立 Bundle ID 与签名身份，每次上游同步须独立提交并视作高危安全审计（因其运行于 App TCC 域内）（[`docs/v2/migration.md:118-188`](https://github.com/edynasty/codebridge/blob/main/docs/v2/migration.md#L118-L188)、[`docs/v2/architecture.md:585-662`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L585-L662)）。
- **架构门禁纪律**：所有安全与可靠性宣称均显式区分实现门禁、合入门禁与发布门禁（需真实签名身份、公证或 ChatGPT/Tunnel 线上凭据），严禁使用开发签名替代发布门禁证据（[`docs/v2/architecture.md:769-792`](https://github.com/edynasty/codebridge/blob/main/docs/v2/architecture.md#L769-L792)）。

## 传统 V1 服务边界、审计与运维诊断契约

仍在维护构建的传统 V1 自托管形态（Manager + Client + Doctor）受明确的工程不变量与运维边界约束：

- **包职责分离与部署不变量**：`modules/cmd` 下的入口仅负责启动、配置加载与依赖装配；`modules/manager` 负责设备注册表、MCP 路由、双向 gRPC `AgentService.Connect` 流、管理接口与并发限流，严禁触及本地文件系统或持久化源码/工具结果体；`modules/agentops` 独占工作区文件、搜索、git 能力与本地安全边界（显式工作区白名单、仅暴露逻辑名与相对路径、拒绝绝对路径/`..`/符号链接逃逸与敏感文件默认拦截）（[`docs/development-standards.md:18-94`](https://github.com/edynasty/codebridge/blob/main/docs/development-standards.md#L18-L94)）。推荐生产部署经单一公网 443 TLS（Caddy）入口将 `/mcp` 与 OAuth 元数据反代至内部 `:8080`、将 gRPC 经 h2c 转发至 `:8081`，对公网 `/admin/*` 返回 `404` 并仅在宿主机 `127.0.0.1:8080` 暴露管理接口（远程运维走 SSH 端口转发），同时禁止反代记录请求或响应体；OAuth 侧作为受保护资源 fail-closed 校验签名、issuer、audience/resource、有效期、subject 与 scope（[`docs/deployment.md:1-26`](https://github.com/edynasty/codebridge/blob/main/docs/deployment.md#L1-L26)、[`docs/deployment.md:84-118`](https://github.com/edynasty/codebridge/blob/main/docs/deployment.md#L84-L118)）。V1 Computer Use 设计基线同样复用现有 gRPC 控制面，并将 AI 静帧观测与 WebRTC 人类预览媒体面分离（[`docs/computer-use.md:34-104`](https://github.com/edynasty/codebridge/blob/main/docs/computer-use.md#L34-L104)）。
- **设备生命周期、多租户隔离与仅元数据审计**：设备通过随机 256-bit 一次性过期注册码完成注册（Manager 仅存 SHA-256 摘要并绑定 `account_id`），客户端须先在本地持久化设备凭证再处理常规请求，支持经管理接口即时轮换凭证或吊销并断开活跃连接；OAuth MCP 调用方严格按账号隔离设备可见性（跨账号设备 ID 表现等同于未知设备），而管理令牌属于部署级运维凭据（[`docs/device-enrollment.md:1-61`](https://github.com/edynasty/codebridge/blob/main/docs/device-enrollment.md#L1-L61)）。Manager 安全审计以 `0600` 权限 JSONL 输出（`CODEBRIDGE_AUDIT_LOG` 或 stdout），为每次 `/mcp`、`/admin` HTTP 请求与 gRPC 会话自生成 `X-Request-ID` 关联标识（不信任客户端传入值），覆盖 `mcp.tool`、`admin.enrollment.create`、`admin.device.rotate`/`revoke`、`device.enroll`/`connect`/`disconnect` 等事件，并显式禁止记录令牌、凭证、注册码、源码内容、结果体、文件路径、搜索词或原始工具参数（[`docs/audit.md:1-74`](https://github.com/edynasty/codebridge/blob/main/docs/audit.md#L1-L74)）。
- **元数据级部署诊断边界**：`codebridge-doctor` 仅执行元数据级检查，包括 `/healthz`、RFC 9728 受保护资源与授权服务器元数据（含 PKCE `S256`）、未认证 `/mcp` 的 `401` 质询、公网 `/admin/devices` 的 `404` 屏蔽、经环境变量 `CODEBRIDGE_ACCESS_TOKEN` 发起的 `list_devices` / `list_workspaces` / 根目录 `list` 往返及 `--json` 输出；它刻意不获取 OAuth 令牌、不执行交互式 ChatGPT 绑定、不调用 `read` 等源码内容工具，也不暴露设备凭证或物理工作区路径（[`docs/doctor.md:1-76`](https://github.com/edynasty/codebridge/blob/main/docs/doctor.md#L1-L76)、[`docs/doctor.md:99-143`](https://github.com/edynasty/codebridge/blob/main/docs/doctor.md#L99-L143)）。
