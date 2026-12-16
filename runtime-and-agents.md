# 运行时存储与代理执行引擎

> 覆盖 CodeBridge V2 基于 SQLite 的持久化 Runtime Store（Schema v1–v14 迁移、主体绑定授权与审批状态机、事件日志与只读投影）、runengine 跨平台子进程调度与孤儿回收，以及 agentport/agentprovider/agentops 对本地编码代理会话、上下文索引和能力契约的抽象与编排；在修改持久化表结构、Run 状态流转、权限治理或 CLI 代理适配前应先阅读本条目。

## 职责与架构概览

本模块群构成 `codebridged` 的核心持久化状态机与本地代理执行层：

- `internal/runtime` 与 `schema/store` 拥有单一 SQLite 权威存储，负责项目、会话、Run、ProviderSession、ComputerSession、事件日志（Journal）、主体绑定授权及审批生命周期。
- `internal/runengine` 负责守护进程托管的 Run 准入、并发控制、脱敏、跨平台子进程组回收与崩溃恢复。
- `internal/agentport` 冻结 V2 v1 代理边界；`internal/agentprovider` 将本地 CLI 代理（OMP、Codex、OpenCode）适配至该边界；`internal/agentops` 提供 V1 本地子代理运行管理、原生会话历史适配器与本地符号索引；`schema/capabilities` 声明工具与 Provider 能力契约。

```mermaid
flowchart LR
  Daemon["Daemon / Caller"] -->|"Start / Cancel / Wait"| Engine["runengine.Manager"]
  Daemon -->|"Read-only Projections"| Store["runtime.Store (SQLite WAL)"]
  Engine -->|"Admit / Begin / Finish / Journal"| Store
  Engine -->|"Inspect / Stop (-PGID)"| OSProc["osProcesses (darwin/linux)"]
  Engine -->|"Start / Events / Wait"| Port["agentport.Provider"]
  Port --> Adapter["agentprovider.Provider"]
  Adapter -->|"CLI Subprocess"| CLI["OMP / Codex / OpenCode"]
  Adapter -->|"History Reuse"| SessionAdp["agentops.HarnessSessionAdapter"]
  AgentOps["agentops.RunManager + symbolIndex"] -->|"Local V1 Runs & Index"| CLI
  Store --- Schema["schema/store v1-v14"]
  Port --- Caps["schema/capabilities/v1"]
```

## SQLite Runtime Store、v1–v14 迁移与故障恢复

### 存储连接与事务模型

`runtime.Store` 以单连接池（`SetMaxOpenConns(1)`、`SetMaxIdleConns(1)`）封装 `modernc.org/sqlite`，目录权限强制 `0o700`、数据库文件权限 `0o600`，关闭时执行 `PRAGMA wal_checkpoint(TRUNCATE)`（[`internal/runtime/store.go:26-103`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L26-L103)）。`dsn` 使用 `file:` URI 并强制启用 `_txlock=immediate`、`busy_timeout(5000)`、`foreign_keys(1)`、`journal_mode(WAL)`、`journal_size_limit(8388608)` 与 `synchronous(FULL)`，确保所有写事务按 `BEGIN IMMEDIATE` 串行化并在确认前落盘（[`internal/runtime/store.go:214-229`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L214-L229)）。

所有写入必须经由 `Store.Update` / `UpdateContext` 进入单一事务，使状态变更与 `Tx.AppendEvent` 原子提交；`SetSessionCloseHandler` 注册的进程级资源清理回调仅在提交成功后于事务外执行，清理失败返回 `ErrPostCommitCleanup`（提示调用方状态已提交而非回滚，可安全重试）（[`internal/runtime/store.go:133-195`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L133-L195)）。

### Schema v1–v14 增量迁移与故障恢复

当前 `SchemaVersion = 14`，通过 `schema_version` 账本表记录已应用版本，采用只进不退的单向迁移策略：打开库时若账本版本高于当前二进制，直接返回 `ErrSchemaNewer` 拒绝写入（[`internal/runtime/store.go:26-103`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L26-L103)、[`internal/runtime/migrate.go:32-79`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L32-L79)）。

每次升级前，`prepare` 若检测到已有用户表，先通过 `Store.backup` 以 `O_CREATE|O_EXCL`（`0o600`，防符号链接劫持）预留快照文件并执行 SQLite 原生 `VACUUM INTO` 生成一致性备份；随后 `migrate` 在单一事务内加锁重读 `readVersion(tx)`，经 `pendingMigrations` 校验从当前版本到 v14 的连续路径后依次应用并写入账本，任一步失败即整事务回滚（[`internal/runtime/store.go:133-195`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L133-L195)、[`internal/runtime/migrate.go:413-481`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L413-L481)）。各阶段增量如下：

- **v1–v3**：基础运行时表（v1）、Computer 安全读模型与 `human_hold`（v2）、`events.channel` 与 `browser_sessions`（v3）（[`internal/runtime/migrate.go:32-79`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L32-L79)）。
- **v4（Browser Fail-Closed 切换）**：DDL 重建 `browser_sessions` 并新增 `browser_profiles` 与 `policy_meta` 后，Go 迁移代码将所有非终态 `starting`/`active` 浏览器会话标记为 `failed`（`reason = 'daemon_restart'`），把可识别的 `bws_`+24 位十六进制遗留目录转为 `deleting` 临时 profile（未知路径置 `legacy_profile_quarantined` 而不递归删除），吊销空或 `*` 选择器的 `browser.%` 授权，并将待决浏览器审批过期且补写 `policy.approval.expired` 日志（[`internal/runtime/migrate.go:101-170`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L101-L170)）。
- **v5–v10**：v5 引入凭证元数据表并在 `store_meta` 中通过 `crypto/rand` 一次性写入 128-bit 十六进制 `install_id` 隔离 Keychain 命名空间；v6 扩展有界 Run 输入/输出、幂等键与本地 `run_raw_records`；v7/v8/v10 分别新增 Native Files、Shell 与 Computer 持久化授权表；v9 增加可逆项目归档状态（[`internal/runtime/migrate.go:297-345`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L297-L345)）。
- **v11–v14**：v11 增加主体绑定 Session、无人值守策略与项目级 Shell 授权元数据；v12 新增 `mcp_tool_calls` 审计账本；v13 为其补充原始字节数与 `EstimateTextTokens` 估算并回填历史行；v14 新增 MCP Events Webhook 订阅表与 Dot/子代理双向消息账本（[`internal/runtime/migrate.go:217-287`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L217-L287)）。

## 主体绑定权限授予与审批状态机

### 四类主体绑定持久化授权

持久化授权均绑定 `(caller_class, principal_id)`，仅限 `CallerRemoteAI` 与 `CallerLocalMCP`，且每类授权的创建与撤销均在 `Store.Update` 中同步写入 `StreamSystem` 审计事件；读取活跃授权时统一经 `trustedGrantExpired` 校验是否失效：

- **Files（`NativeFileGrant`，前缀 `nfg_`）**：规范化去重并排序最多 64 个绝对路径 `Roots` 及 `read|list|write|edit` 动作；仅当唯一根为 `/` 时标记 `Broad = true`，记录 `native_file.grant.created` / `revoked`；不代表也不修改 macOS TCC（[`internal/runtime/native_file_grants.go:39-107`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/native_file_grants.go#L39-L107)）。
- **Shell（`NativeShellGrant`，前缀 `nsg_`）**：支持宽范围的遗留 `macos_user_identity`（默认，允许网络）与受限的 `project` 作用域（必填规范绝对 `Roots` 并显式声明 `AllowNetwork`），记录 `native_shell.grant.created` / `revoked`（[`internal/runtime/native_shell_grants.go:40-102`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/native_shell_grants.go#L40-L102)）。
- **Desktop（`NativeComputerGrant`，前缀 `ncg_`）**：声明主体对真实桌面的 `CanObserve`/`CanInput` 权限以及规范化 `Displays` 与 `AppSelectors`（独立于 macOS TCC）（[`internal/runtime/native_computer_grants.go:18-58`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/native_computer_grants.go#L18-L58)）。同时 `SetComputerController` 变更控制权时在单事务内递增 `ControllerEpoch`、写入 `computer.controller.changed` 并经 `validateController` 强制人类控制携带 `local`/`remote` 通道、代理或无控制携带 `none`（[`internal/runtime/transitions.go:125-188`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/transitions.go#L125-L188)）。
- **Browser（`BrowseGrantTarget` / `BrowseGrantStatus`）**：以不可变精确标识（`GrantID`、`ProfileID`、`Site`、`Scope`、原始 `SessionID`/`ProjectID`）和受影响 Run 列表支撑分页精确回收（[`internal/runtime/browse_grant_management.go:10-37`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/browse_grant_management.go#L10-L37)）。

### 审批生命周期与防提权状态机

- **启动 Fail-Closed 清理**：`InitializeApprovalLifecycle` 在启动阶段于单事务中将所有 `pending` 审批标记为 `expired`（原因 `daemon_restart`），并调用 `closeApprovalManaged` 终止所有已超期、无界遗留、重启失效（`ScopeOnce`）或关联 Session 已关闭的 `once`/`session` 审批授权（[`internal/runtime/approval_lifecycle.go:143-219`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/approval_lifecycle.go#L143-L219)）。
- **决策与发证（`DecideApproval`）**：在写事务内回读持久化原始请求，禁止调用方篡改 `Session`、`Verb`、`Selector` 或路由；依次校验状态为 `pending`、未超出 `pendingTTL`、Session 处于 `open`、通道合规（禁止 `local_ui` 请求由 `remote_human` 审批）。当涉及远端通道时，禁止 `secret.read` 与 `cloud.upload`，且禁止扩展为 `ScopeProject`/`ScopeAlways`——唯一例外是本地决策批准满足 `persistentApprovalBrowserSelector`（标准 v1 `bpr_` profile + 显式 `http/https` `host:port`，禁止 `site:null` 与 `*`）的 `browser.browse`。批准时原子签发 `Grant`（`ScopeOnce` 固定 TTL `ApprovalOnceTTL = 5m`，`ScopeSession` 为 `1h`）并记录 `policy.approval.decided`（[`internal/runtime/approval_lifecycle.go:236-315`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/approval_lifecycle.go#L236-L315)）。

## 事件日志、Run 状态机与只读投影

### Event Journal 与 Run 状态流转

- **事件日志**：`Tx.AppendEvent` 在调用方事务中为每个 `stream` 分配严格连续的 `seq` 以及全局单调递增的 `pos`；若 `stream` 属于 `run:*`，同步更新 `runs.last_seq` 供快速读取。查询接口 `EventsAfter` 与 `EventsForStream` 强制分页上限（默认 200、上限 500）（[`internal/runtime/events.go:22-100`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/events.go#L22-L100)）。
- **状态机与准入**：`runTransitions` 沿用 V1 规则：`queued -> running | cancelled`，`running -> completed | failed | cancelled | timeout | interrupted`，终态不可逆转，`TransitionRun` 在单事务内落库并写入 `run.<status>`（[`internal/runtime/transitions.go:27-103`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/transitions.go#L27-L103)）。`AdmitRun` 校验 `(session_id, idempotency_key)` 与 `RequestFingerprint` 实现幂等重放（指纹冲突返回 `ErrIdempotencyConflict`）；校验 `browser_executor` 委托准入及 `ContinuesRunID` 续跑边界（同 Session/Project/Provider/Authority 且同一 `provider_session_id` 无其他活跃 Run）（[`internal/runtime/run_core.go:45-106`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L45-L106)）。
- **会话绑定、取消与原始元数据**：`BindRunProviderSession` 禁止同一个原生会话跨 Project/Session 迁移或并发绑定；`RequestRunCancel` 与 `FinishRun` 保证 `browser_executor` 撤销与完成竞态时以取消为准，且 `FinishRun` 仅在显式恢复/关停（`interruptQueued = true`）时允许 `queued -> interrupted`。`RecordRunEvent` 直接丢弃 `hidden` 推理事件，非空原始元数据截断至 `MaxRunRawBytes`（64 KiB）写入本地 `run_raw_records` 并按 16 MiB / 4096 条上限裁剪，日志仅保存 `local:run_raw:<id>` 引用（[`internal/runtime/run_core.go:191-268`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L191-L268)、[`internal/runtime/run_core.go:272-350`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L272-L350)）。

### 只读投影与原生历史解析

- **Inspector 投影**：`RunSummary`、`InspectorRun`、`RunInspectDetail` 与 `InspectorDelegateAuthority` 均为严格白名单 DTO，不包含授权凭证、文件系统引用或原生会话 `Locator`（[`internal/runtime/inspector.go:24-98`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L24-L98)）。响应受 `InspectorMaxDetailBytes`（480 KiB）与 `inspectorLimit`（默认 50、上限 100）约束；`inspectorRawText` 仅放行 8 个元数据键（`kind`/`type`/`event`/`session_id`/`thread_id`/`id`/`status`/`pid`），拒绝含 `think`/`reason` 字样的事件并截断至 8192 字节（[`internal/runtime/inspector.go:121-182`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L121-L182)）。
- **Completion 投影**：`Store.CompletionEvents` 在单个只读事务中校验 `store_meta.install_id`（`StoreID`）与游标范围；`AfterPos == nil` 时直接定位到当前 `HeadPos` 而不回放历史。增量拉取通过 `WITH page AS MATERIALIZED` 扫描最多 1000 条全局日志并与 `runs` 关联，不读取 `payload`，仅输出与 `runs.finished_at` 精确匹配的首条规范终态 `run.<status>` 事件（[`internal/runtime/completion.go:92-171`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/completion.go#L92-L171)）。
- **原生会话历史绑定**：`ResolveNativeHistoryBinding` 在单一只读快照事务中验证目标 Run 及其共享绑定对应的 Session、Project 一致性，返回仅供本机适配器使用的 `NativeHistoryBinding`（`NativeID` 与 `Locator` 严禁序列化给客户端）（[`internal/runtime/nativehistory.go:12-58`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/nativehistory.go#L12-L58)）。

## runengine 跨平台子进程生命周期管理

`runengine.Manager` 建立在 `runtime.Store` 与 `agentport.Provider` 之上，管理守护进程拥有的耐用 Run 生命周期：

- **启动恢复与 Fail-Closed 回收**：`New` 默认并发上限为 2 并装配 `osProcesses`，在开放任何请求前调用 `recover()` 扫描 `Store.ActiveRuns()`。若存在 `running` 但缺失 `ProcessPID` 的记录则拒绝启动；对记录有 PID 的进程先核验身份再强杀并二次确认退出，确认释放后才调用 `FinishRun(..., RunInterrupted, ..., "daemon_restart", ..., true)` 并清理过期 raw 记录（初期 CLI Provider 永不 reattach）（[`internal/runengine/manager.go:107-183`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L107-L183)）。
- **准入与执行循环**：`Start` 先查幂等键并经 `Validate` 校验（含 `browser_executor` 的 `DelegateAuthority` 快照一致性、Provider/Autonomy/Model、项目注册根 `EvalSymlinks` 匹配及 `ContinuesRunID`），对任务文本执行 `safeRedact` 与字节截断后经 `Store.AdmitRun` 落库并异步进入 `execute`（[`internal/runengine/manager.go:343-407`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L343-L407)）。`execute` 获取并发信号量、提交 `BeginRun`、调用可选 `PrepareExecution` 钩子并启动 `provider.Start`，随后立即落库 `SetRunProcess` 并消费 `Events()`（自动过滤 `thinking`/`reasoning`/`hidden_thinking`、绑定 `ProviderSession`、写入 `RecordRunEvent`）；当上下文取消、超时或 Provider 异常时通过 `safeCancel` 及 `osProcesses.Stop` 兜底处置进程组，最后执行 `cleanup`、脱敏输出并提交 `FinishRun`（[`internal/runengine/manager.go:773-852`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L773-L852)）。
- **跨平台进程身份核验与组清理**：`osProcesses.Inspect` 要求 `PID > 1`、`GroupID == PID` 且存在 `StartedAt`，通过平台原生探针比对内核实际 `GroupID` 与毫秒级启动时间；若领头进程已退出或 PID 被复用但进程组仍存活（`kill(-pgid, 0)` 非 `ESRCH`），返回错误要求人工介入而不盲杀。核验通过后 `Stop` 向 `-GroupID` 发送单次 `SIGKILL` 并在 5 秒内轮询确认组消亡（[`internal/runengine/process_unix.go:14-61`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_unix.go#L14-L61)）。
  - **macOS**：`inspectNative` 调用 `unix.SysctlKinfoProc("kern.proc.pid", pid)` 获取 `P_starttime` 与 `Pgid`，遇到 `EIO` 时再用 `syscall.Getpgid` 二次确认进程不存在（[`internal/runengine/process_darwin.go:14-35`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_darwin.go#L14-L35)）。
  - **Linux**：`inspectNative` 解析 `/proc/<pid>/stat` 中的进程组与启动 ticks，并结合 `/proc/stat` 的 `btime` 与 `getconf CLK_TCK` 还原启动时间（[`internal/runengine/process_linux.go:18-69`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_linux.go#L18-L69)）。

## 代理抽象、会话编排与能力契约

- **冻结代理端口（`internal/agentport`）**：定义 `Provider`（`Describe`/`Health`/`Start`）、`Execution`（`Events`/`Wait`/`Cancel`/`Process`）及可选 `Reattacher`、`History`（`ListSessions`/`ReadSession`）接口；`SessionRef.Locator` 与 `Event.Raw` 均标记 `json:"-"`，并以 `SourcePosition{Sequence, Index}` 与 `SessionPage` 统一历史分页投影（[`internal/agentport/agent.go:52-126`](https://github.com/edynasty/codebridge/blob/main/internal/agentport/agent.go#L52-L126)）。
- **CLI Provider 适配（`internal/agentprovider`）**：`NewOMP`、`NewCodex`、`NewOpenCode` 分别封装三种本地编码代理，按 Provider 声明自治上限（Codex 支持 `read-only`/`workspace-write`/`host-full`，OMP 与 OpenCode 支持 `host-full` 及独立 `browser-only` 受限模式），并以 `--version` 实现 3 秒超时 `Health` 探测（[`internal/agentprovider/provider.go:36-113`](https://github.com/edynasty/codebridge/blob/main/internal/agentprovider/provider.go#L36-L113)）。`Start` 将 `StateDir` 映射至 `PI_CODING_AGENT_DIR` / `CODEX_HOME` / `XDG_DATA_HOME`，在合并所有环境变量后调用 `sanitizedEnvironment` 强制剔除 `CODEBRIDGE_TUNNEL_TOKEN` 与 `DeniedEnvironment`；历史查询 `ListSessions`/`ReadSession` 复用 `agentops.HarnessSessionAdapter` 并经 `projectSessionPage` 转为 `agentport.Event`（[`internal/agentprovider/provider.go:178-257`](https://github.com/edynasty/codebridge/blob/main/internal/agentprovider/provider.go#L178-L257)）。
- **V1 子代理管理与本地索引（`internal/agentops`）**：`RunManager` 为 V1 客户端维护内存事件环（默认 200 条）与可选本地 SQLite `runStore`，提供 `WithMaxConcurrent`/`WithPreflight`/`WithStore` 等选项与同步兼容路径 `RunSubagentSync`，重启加载时将未终结历史行转为 `RunInterrupted`（[`internal/agentops/run_manager.go:241-320`](https://github.com/edynasty/codebridge/blob/main/internal/agentops/run_manager.go#L241-L320)）。`HarnessSessionRef`（`Locator` 不序列化）与 `SessionEntry` 构成 OMP/Codex/OpenCode 共享的历史投影契约（[`internal/agentops/harness_session.go:10-49`](https://github.com/edynasty/codebridge/blob/main/internal/agentops/harness_session.go#L10-L49)）；`symbolIndex` 在本地缓存 Go/Java/TypeScript/JavaScript 文件的 `(mtime_ns, size)` 解析符号（上限 16 MiB），永不上传至 Manager（[`internal/agentops/index.go:33-68`](https://github.com/edynasty/codebridge/blob/main/internal/agentops/index.go#L33-L68)）。
- **能力契约（`schema/capabilities/v1`）**：`provider.schema.json`（`urn:codebridge:capabilities:v1`）声明 `contract_version`、`agent`（`resume`/`history`/`cancel`/`live_events`/`reattach`/`approval_routing`）与 `computer`（`computer.observe`/`computer.input`/`computer.preview`/`input_monitor`/`ax_tree`）布尔能力矩阵（[`schema/capabilities/v1/provider.schema.json:24-91`](https://github.com/edynasty/codebridge/blob/main/schema/capabilities/v1/provider.schema.json#L24-L91)）。`tools.json` 定义工具输入/输出 schema、9 类标准错误枚举（`unavailable`/`permission_denied`/`approval_required`/`unsupported`/`invalid_state`/`conflict`/`transient`/`terminal`/`cancelled`）、权限动词与选择器提取规则、风险等级、`allowed_caller_classes`、模型与仅组件可见字段分离（`result_visibility`）以及 `local_mcp` 默认禁用需显式开启的约束（[`schema/capabilities/v1/tools.json:122-189`](https://github.com/edynasty/codebridge/blob/main/schema/capabilities/v1/tools.json#L122-L189)）。

## 扩展点与注意事项

- **新增 Schema 版本**：禁止修改已发布的 `schema/store/v1`–`v14` DDL；必须在 `internal/runtime/migrate.go` 追加新版本步骤、同步递增 `SchemaVersion`，并对无法仅用 DDL 表达的数据切换提供幂等事务逻辑（[`internal/runtime/store.go:26-103`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L26-L103)、[`internal/runtime/migrate.go:32-79`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L32-L79)）。
- **状态与日志一致性**：不要绕过 `Store.Update` 直接操作 `s.db`；任何需要审计或驱动投影的状态变化必须与 `Tx.AppendEvent` 落在同一事务内，避免 `CompletionEvents` 或审批读模型与事件日志漂移（[`internal/runtime/store.go:133-195`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L133-L195)、[`internal/runtime/completion.go:92-171`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/completion.go#L92-L171)）。
- **敏感边界隔离**：`NativeID`、`Locator`、`Event.Raw` 与隐藏推理内容（`thinking`/`reasoning`/`hidden_thinking`）均属于本机边界，禁止暴露给远端客户端或写入公开日志载荷；新增 Provider 环境变量覆盖必须经过 `sanitizedEnvironment` 后置过滤（[`internal/runtime/nativehistory.go:12-58`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/nativehistory.go#L12-L58)、[`internal/runtime/inspector.go:121-182`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L121-L182)、[`internal/agentprovider/provider.go:178-257`](https://github.com/edynasty/codebridge/blob/main/internal/agentprovider/provider.go#L178-L257)）。
- **新增 Provider 适配**：须实现 `agentport.Provider` 并保持 `Describe().Capabilities` 与实际接口（如 `History`/`Reattacher`）及 `schema/capabilities/v1/provider.schema.json` 一致；子进程必须以独立进程组（`GroupID == PID`）启动并准确返回 `ProcessIdentity`，否则 `runengine` 重启恢复将触发 Fail-Closed 拒绝启动（[`internal/runengine/manager.go:107-183`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L107-L183)、[`internal/runengine/process_unix.go:14-61`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_unix.go#L14-L61)）。
