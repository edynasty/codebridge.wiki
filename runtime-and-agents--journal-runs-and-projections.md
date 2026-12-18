# 事件日志、Run 状态机与只读投影

> 定义 internal/runtime 中统一事件日志（events）、局部原始记录分离（run_raw_records）、MCP 事件与工具调用留痕、 Run 准入与状态机校验、Computer 会话控制权切换，以及面向 UI/远端消费者的只读投影（Inspector、Completion、 ResolveNativeHistoryBinding）；修改状态流转、游标分页、脱敏裁剪或只读快照逻辑前阅读。

## 职责与架构总览

本子域在 `internal/runtime` 的单连接 SQLite 持久化层之上，统一承接三类核心能力：

1. **事务化状态变更与事件留痕**：所有写入必须经 `Store.Update` / `Store.UpdateContext` 在单事务内原子提交状态行与事件日志，失败整体回滚（[`internal/runtime/store.go:172-199`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L172-L199)）。
2. **领域状态机与资源边界**：管理 `Run` 准入/进程绑定/原生会话独占/终态收敛，以及 `ComputerSession` 的 broker 侧生命周期与控制权 epoch 递增。
3. **只读脱敏投影**：通过显式白名单 DTO、单快照只读事务与字节预算裁剪，向桌面端、Host IPC 及外部订阅方提供 `Inspector`、`Completion`、`ToolCalls` 与本地 `NativeHistoryBinding` 视图，不暴露凭据、文件系统路径或隐藏推理内容。

```mermaid
flowchart LR
  subgraph WritePath["事务写入路径 (Store.Update / UpdateContext)"]
    RunOps["AdmitRun / BeginRun / TransitionRun / FinishRun"]
    RawOps["RecordRunEvent"]
    CmpOps["CreateComputerSession / SetComputerController / CloseComputerSession"]
    MCPOps["UpsertMCPEventSubscription / RecordDotMessage / RecordToolCall / DeleteToolCalls"]
  end

  subgraph SQLite["SQLite 持久化表"]
    RunsTbl["runs (含 last_seq)"]
    EvTbl["events (全局 pos, 按流 seq)"]
    RawTbl["run_raw_records (本地 7d / 4096条 / 16MiB)"]
    CmpTbl["computer_sessions (controller_epoch, human_hold)"]
    PsnTbl["provider_sessions"]
    SubTbl["mcp_event_subscriptions / dot_messages"]
    ToolTbl["mcp_tool_calls (上限 5000条)"]
  end

  subgraph ReadPath["只读投影与查询 (ReadOnly Tx)"]
    JournalRead["EventsAfter / EventsForStream / Stats"]
    InspRead["InspectorRuns / InspectRun (480 KiB 封顶)"]
    CompRead["CompletionEvents (MATERIALIZED 1000行)"]
    HistRead["ResolveNativeHistoryBinding (仅本地)"]
    ToolRead["ListToolCalls / GetToolCall"]
  end

  RunOps -->|"Tx.AppendEvent"| EvTbl
  RunOps --> RunsTbl
  RunOps --> PsnTbl
  RawOps -->|"仅写元数据 + local:run_raw:id"| EvTbl
  RawOps --> RawTbl
  CmpOps --> CmpTbl
  CmpOps -->|"Tx.AppendEvent"| EvTbl
  MCPOps --> SubTbl
  MCPOps --> ToolTbl

  EvTbl --> JournalRead
  RunsTbl --> InspRead
  EvTbl --> InspRead
  RawTbl -->|"LEFT JOIN + run_id/7d 校验"| InspRead
  CmpTbl --> InspRead
  EvTbl --> CompRead
  RunsTbl --> CompRead
  RunsTbl --> HistRead
  PsnTbl --> HistRead
  ToolTbl --> ToolRead
```

## 统一事件日志 Journal 与局部原始记录分离

### 流模型与双游标分页

日志流按命名空间前缀划分为 `run:<id>`、`computer:<id>`、`browser:<id>`、`session:<id>` 与全局 `system`（`StreamRun`、`StreamComputer`、`StreamBrowser`、`StreamSession`、`StreamSystem`，[`internal/runtime/entities.go:315-342`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/entities.go#L315-L342)）。每条 `Event` 同时记录全局递增位点 `Pos`、流内连续序号 `Seq`、事件来源 `EventSource` 与能力执行通道 `ExecutionChannel`；客户端可用 `ValidateContiguous` 检测单流 `Seq` 缺口（[`internal/runtime/entities.go:568-598`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/entities.go#L568-L598)）。

- **原子写入与头指针镜像**：`(*Tx).AppendEvent` 要求 `Stream` 和 `Kind` 非空（默认 `SourceRuntime` 与当前时间），在事务内按 `COALESCE(MAX(seq), 0) + 1` 分配单流连续 `Seq`，通过 `LastInsertId` 获取全局 `Pos`；若流名经 `runIDFromStream` 解析为 Run 流，则同事务更新 `runs.last_seq` 以便 UI 免查日志渲染（[`internal/runtime/events.go:13-62`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/events.go#L13-L62)）。
- **有界游标拉取**：`EventsAfter(pos, limit)` 按全局 `pos > ? ORDER BY pos` 推进，`EventsForStream(stream, afterSeq, limit)` 按单流 `seq > ? ORDER BY seq` 重放；二者通过 `eventPageLimit` 强制收敛分页上限（默认 `defaultEventPage = 200`，最大 `maxEventPage = 500`）。`JournalHead` 与 `StreamHead` 读取最新水位（[`internal/runtime/events.go:87-141`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/events.go#L87-L141)）。
- **运行态快照统计**：`Stats` / `StatsContext` 在单条 SQL 中聚合活跃 Run、总 Run、打开的 Session、未终态 `computer_sessions`、待处理 `approvals` 与 `JournalPos`；`Ping` 检测连接可用性（[`internal/runtime/events.go:145-188`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/events.go#L145-L188)）。

### 元数据日志与本地原始记录分离

`RecordRunEvent` 将 Provider 事件的规范化元数据与原始记录分离存储（[`internal/runtime/run_core.go:323-392`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L323-L392)）：

- **隐藏推理零落盘**：当 `hidden == true` 时直接返回 `nil`，既不追加 Journal 也不写入本地原始记录。
- **状态前置校验**：仅允许处于 `RunRunning` 的 Run 记录事件，否则返回 `ErrIllegalTransition`。
- **局部原始记录表 `run_raw_records`**：若 `raw` 非空，按 `MaxRunRawBytes`（64 KiB）截断后写入 `run_raw_records`，在 `events.raw_ref` 仅记录引用指针 `local:run_raw:<id>`；`events.payload` 只保存 `kind`（限 64B）、`content_bytes` 与 `tool`（限 128B），不存任务正文、输出或思考文本。
- **三重本地留存裁剪**：每次插入 raw 记录后同事务调用 `pruneRunRaw`（也可外部触发 `PruneRunRaw`），清理超过 7 天的记录、超出 `maxRawStoreRecords = 4096` 条的旧记录，并用窗口函数按最新后缀累计字节数剔除超出 `maxRawStoreBytes = 16 MiB` 的旧行（[`internal/runtime/run_core.go:13-17`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L13-L17)、[`internal/runtime/run_core.go:371-382`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L371-L382)）。
- **本地隔离读取**：`ReadRunRaw` 仅限本地调用，不通过 daemon/MCP replay 端点暴露（[`internal/runtime/run_core.go:385-392`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L385-L392)）。

## MCP 事件订阅、Dot 消息与工具调用留痕

除通用 `events` 表外，模块维护三张专用留痕/投递表，服务于 `daemon-mcp-core/mcp-events-and-approval` 与桌面端遥测视图：

- **MCP Webhook 订阅（`mcp_event_subscriptions`）**：`MCPEventSubscription` 保存回调地址与签名密钥，外部展示必须经 `View` 转为脱敏的 `MCPEventSubscriptionView`（剔除 `SigningSecret` 与 `PrevSigningSecret`，[`internal/runtime/mcp_events.go:16-93`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/mcp_events.go#L16-L93)）。`UpsertMCPEventSubscription` 强制 `sub_` 前缀；刷新订阅且密钥变更时，将旧密钥保留至 `prev_secret_until_ms`（默认 `secretRotationWindow = 10m`）以支持在途双签轮换（[`internal/runtime/mcp_events.go:149-234`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/mcp_events.go#L149-L234)）。`DeleteMCPEventSubscription` 在传入非空 `principalID` 时按主体严格隔离删除；`ListMCPEventSubscriptions` 支持按 `eventName` 与未过期过滤；`RecordMCPEventDelivery` 记录最后投递状态与截断错误（上限 1 KiB），仅 2xx 累加 `delivery_count`（[`internal/runtime/mcp_events.go:238-343`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/mcp_events.go#L238-L343)）。
- **Dot/Subagent 消息账本（`dot_messages`）**：`RecordDotMessage` 仅接受 `outbound`/`inbound`，按 UTF-8 安全字节截断各字段（空 `channel` 归一为 `"default"`，`summary`/`payload_json` 上限 64 KiB，超限 payload 置为 `"{}"`），按 `(direction, idempotency_key)` 幂等去重返回 `duplicate = true`，并在每次写入后裁剪保留最新 `MaxRetainedDotMessages = 2000` 条（[`internal/runtime/mcp_events.go:372-464`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/mcp_events.go#L372-L464)）。配套 `UpdateDotMessageDelivery`、`GetDotMessage`、`ListDotMessages`（默认按 `id DESC` 限 20–100 条；指定 `AfterSeq > 0` 时改为 `id > ? ORDER BY id ASC` 正向增量读取）和 `ClearDotMessagesByChannel`（清理 `"default"` 时同步清除空 `channel` 行，[`internal/runtime/mcp_events.go:467-595`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/mcp_events.go#L467-L595)）。
- **MCP 工具调用留痕（`mcp_tool_calls`）**：`RecordToolCall` 校验/生成 `call_` 前缀 ID，按 UTF-8 边界截断 `principal_id`（上限 `maxToolCallPrincipalBytes = 300`B）、`args_json`/`result_summary`（各上限 16 KiB 并标记截断标志），通过无依赖启发式函数 `EstimateTextTokens` 估算输入/输出 token（ASCII 字母数字空格 ~0.25 tok/char、标点换行 ~0.45 tok/char、非 ASCII/CJK ~1.0 tok/rune；截图常量 `EstimateImagePayloadTokens = 1100`），写入 `mcp_tool_calls`（含 `principal_id` 列）并每 50 次插入按 `MaxRetainedToolCalls = 5000` 裁剪一次尾部（[`internal/runtime/tool_calls.go:15-92`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L15-L92)、[`internal/runtime/tool_calls.go:280-348`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L280-L348)、[`internal/runtime/tool_calls.go:350-385`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L350-L385)）。
- **工具调用只读查询与遥测**：`ListToolCalls` 在只读事务内校验分页与筛选参数（包括 `len(in.PrincipalID) > maxToolCallPrincipalBytes` 返回 `ErrInspectorCursor`），先查 `MAX(id)`，若与 `IfChangedAfterID` 相等直接返回 `Unchanged: true` 跳过聚合与扫描；非 `SkipStats` 时汇总状态计数、token/字节总量、Top-10 `ToolBreakdown`、近 20 条正序 `RecentSeries`、`DistinctTools`（限 200）、非空脱敏的 `DistinctPrincipals`（限 100）及非空脱敏的 `DistinctClients`（限 100）（[`internal/runtime/tool_calls.go:95-152`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L95-L152)、[`internal/runtime/tool_calls.go:188-209`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L188-L209)、[`internal/runtime/tool_calls.go:389-467`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L389-L467)、[`internal/runtime/tool_calls.go:469-539`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L469-L539)、[`internal/runtime/tool_calls.go:541-594`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L541-L594)）。列表主体按 `BeforeID` 键集倒序分页（`id < ? ORDER BY id DESC`），支持按 `principal_id`、`client_name` 精确过滤及含 `client_name`、`principal_id` 的转义 `LIKE` 搜索，输出经 `inspectorText` 脱敏（含 `PrincipalID`、`ClientName`）并生成单行 `ArgsPreview`/`ResultPreview`；`GetToolCall` 按 `call_id` 返回含 `PrincipalID`、`ClientName` 且经 `redact` 脱敏的 `ToolCallDetailView`（[`internal/runtime/tool_calls.go:596-634`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L596-L634)、[`internal/runtime/tool_calls.go:636-685`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L636-L685)、[`internal/runtime/tool_calls.go:688-740`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L688-L740)）。
- **工具调用记录删除**：`DeleteToolCalls`（`ToolCallsDeleteArgs` -> `ToolCallsDeleteDetail`）支持按显式 `call_ids`（最多 500 个，忽略空串并去重，每项须以 `call_` 开头且长度 ≤ 128）、非负 `before_id`、合法 `caller_class`、`principal_id`、`client_name` 或 `delete_all` 删除 `mcp_tool_calls` 行；校验遵循 fail-closed，未设置 `delete_all` 且无有效筛选条件（或任一受校验参数非法）时返回 `ErrInspectorCursor`（[`internal/runtime/tool_calls.go:745-782`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L745-L782)）。写入经 `Store.UpdateContext` 执行：仅当 `DeleteAll && !hasFilter` 时清空全表，否则以 `AND` 组合 `call_id IN (...)`、`id < ?`、`caller_class = ?`、`principal_id = ?`、`client_name = ?`（即使同时置位 `DeleteAll`，存在筛选条件时仍按条件限定删除），并在同事务内返回 `DeletedCount` 与 `SELECT COUNT(*)` 统计的 `RemainingCount`（[`internal/runtime/tool_calls.go:784-836`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tool_calls.go#L784-L836)）。

## Run 准入、进程绑定与状态机流转

### 准入、执行绑定与终态收敛

`internal/runtime/run_core.go` 负责 Run 的完整持久化生命周期：

- **幂等查重与准入（`LookupRun`、`AdmitRun`）**：`LookupRun` 按 `(session_id, idempotency_key)` 查询（键本身不代表授权，[`internal/runtime/run_core.go:13-41`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L13-L41)）。`AdmitRun` 在单事务内依次执行：（1）同键幂等重放检测，若 `RequestFingerprint` 不匹配返回 `ErrIdempotencyConflict`，匹配则原样返回且 `replay = true` 不写事件；（2）`Role == "browser_executor"` 时调用 `checkDelegateRunAdmission` 校验委派权限；（3）校验所属 `Session` 处于 `SessionOpen` 且 `ProjectID` 一致；（4）若指定 `ContinuesRunID`，校验前置 Run 已终态且同 Session/Project/Provider/AuthorityDescriptor/Root、对应 `ProviderSession` 可恢复（`CanResume` 且 `NativeID != ""`）且无其他 `queued`/`running` Run 占用同一 `provider_session_id`；（5）要求初始状态为 `RunQueued`（否则 `ErrIllegalTransition`），落库并写入 `run.queued`（[`internal/runtime/run_core.go:45-106`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L45-L106)）。
- **启动、进程与原生会话绑定**：`ListRuns`（上限 500）与 `ActiveRuns`（返回全部 `queued`/`running` 候选供重启恢复）用于调度检索；`BeginRun` 推进至 `RunRunning` 并写入 `StartedAt`/`Deadline` 与 `run.running`；`SetRunProcess` 仅在 `RunRunning` 时持久化 `ProcessPID`/`ProcessStartedAt`/`ProcessGroupID` 并写 `run.process_bound`（[`internal/runtime/run_core.go:108-187`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L108-L187)）。`BindRunProviderSession` 要求 `RunRunning`、Provider/Project 一致且 `NativeID` ≤ 1024B、`Locator` ≤ 4096B，禁止已存在原生会话跨 Project/Session 迁移或被其他活跃 Run 并发占用（违者 `ErrRunConflict`），提交 `run.provider_session_bound`（[`internal/runtime/run_core.go:191-239`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L191-L239)）。
- **取消请求与终态写入**：`RequestRunCancel` 通过包内 `requestRunCancel` 对非终态且尚未取消的 Run 幂等记录 `CancelRequestedAt` 与 `run.cancel_requested`（不在事务内发信号）。`FinishRun` 对已终态 Run 幂等返回；当 `browser_executor` 存在已提交的 `CancelRequestedAt` 且目标状态非 `RunInterrupted` 时，强制收敛为 `RunCancelled` 以保证操作者撤销在竞态中胜出；除显式恢复/关停路径允许 `interruptQueued && RunQueued -> RunInterrupted` 外，均须满足 `canTransition` 且目标为终态；输出与 `ErrorCategory` 经 `BoundRunText` 按有效 UTF-8 截断（输出上限 `MaxRunOutputBytes = 64 KiB`），原子落库并写 `run.<status>`（[`internal/runtime/run_core.go:241-319`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L241-L319)）。

### 通用状态机校验

`RunStatus` 沿用 V1 的 7 状态集合，其中 `completed`、`failed`、`cancelled`、`timeout`、`interrupted` 为终态（[`internal/runtime/entities.go:55-85`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/entities.go#L55-L85)）。`runTransitions` 仅允许 `RunQueued -> {RunRunning, RunCancelled}` 与 `RunRunning -> {RunCompleted, RunFailed, RunCancelled, RunTimeout, RunInterrupted}`，终态无后继（[`internal/runtime/transitions.go:12-40`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/transitions.go#L12-L40)）。`TransitionRun` 校验 `run_` 前缀、合法状态与非零时间戳，在单事务中以 `canTransition` 校验，非法流转返回包装的 `ErrIllegalTransition`（消费方映射为 `invalid_state`，[`internal/runtime/store.go:31-42`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L31-L42)）且零写入；合法流转同步维护 `StartedAt`/`FinishedAt`/`ErrorCategory`/`OutputRef` 并追加 `run.<status>` 事件（[`internal/runtime/transitions.go:46-108`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/transitions.go#L46-L108)）。

## Computer 会话生命周期与控制权切换

`computer_broker.go` 与 `transitions.go` 实现 daemon 侧持久态管理，与 `CodeBridge.app` 内的易失仲裁器（通过 `ApplyComputerState` 回报）职责分离：

- **Broker 创建与事件留痕**：`ResolveSession` 幂等获取或创建 `SessionOpen`（默认 `CallerLocalMCP`，[`internal/runtime/computer_broker.go:22-74`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/computer_broker.go#L22-L74)）。`CreateComputerSession` 校验 `cmp_`/`ses_`/可选 `run_` ID 与非空 `Target`，拒绝复用已有 ID（`ErrComputerSessionExists`），以保守初始值 `ComputerStarting`、`ControllerNone`、`ControllerEpoch: 0`、`HumanHold: false` 落库，同事务追加 `ExecutionInteractive` 通道的 `computer.session.opened` 事件（[`internal/runtime/computer_broker.go:79-138`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/computer_broker.go#L79-L138)）。`RecordComputerSessionEvent` 仅向 `computer:<id>` 流写入 5 类 `ComputerSessionEventKind` 留痕，不改写会话表状态（[`internal/runtime/computer_broker.go:142-178`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/computer_broker.go#L142-L178)）。
- **保守终止**：`CloseComputerSession` 对已 `closed`/`failed` 会话幂等返回；其余会话置为 `ComputerClosed`、`ControllerNone`、`ControllerEpoch++`、`HumanHold = true`（确保不可复活），调用 `clearComputerAuthority` 清除帧/租约投影，并追加 `computer.session.closed`；`computerBrokerPayload` 仅输出元数据且封顶 512B，不含像素帧（[`internal/runtime/computer_broker.go:183-241`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/computer_broker.go#L183-L241)）。
- **控制权切换与形状校验**：`SetComputerController` 校验 `cmp_` ID、非零时间戳及 `validateController` 冻结规则（`ControllerHuman` 必须带 `ChannelLocal` 或 `ChannelRemote`；`ControllerAgent`/`ControllerNone` 只能带 `ChannelNone`），在单事务内更新 `Controller`、严格执行 `ControllerEpoch++` 并追加 `computer.controller.changed` 事件（[`internal/runtime/transitions.go:114-188`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/transitions.go#L114-L188)）。

## 只读投影：Inspector、Completion 与原生历史绑定

### Inspector 只读视图与历史 Run 删除（`InspectorRuns` / `InspectRun` / `DeleteRuns`）

`internal/runtime/inspector.go` 的全部 DTO 均为显式白名单，不包含权限对象、文件路径、原生 locator 或屏幕数据（[`internal/runtime/inspector.go:14-129`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L14-L129)）。通用护栏包括：分页上限 `inspectorLimit`（默认 50、最大 100，越界返回 `ErrInspectorCursor`）、标识符长度 ≤ 256B 且经过 `redact` 后须保持不变（`inspectorIDSafe`），以及 SQL 侧 64 KiB BLOB 长度保护（[`internal/runtime/inspector.go:131-196`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L131-L196)）。

- **`InspectorRuns`**：在只读事务内校验游标 `BeforeRunID` 存在且符合 `SessionID` 过滤，按 `(created_at DESC, id DESC)` 键集查询 `limit+1` 条计算 `HasMore`/`NextCursor`；序列化超过 `InspectorMaxDetailBytes`（480 KiB）时逐条裁剪尾部 Run 并更新游标（[`internal/runtime/inspector.go:217-285`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L217-L285)）。
- **`InspectRun`**：在单个只读事务内装配完整快照：
  - Run 详情的 `Task`/`Output` 经 `redact` 后封顶 8192B 并维护截断标记；`Thinking` 仅放行努力级别枚举（`""`/`off`/`none`/`minimal`/`low`/`medium`/`high`/`xhigh`/`max`），其余清空；若 `AfterSeq > r.LastSeq` 返回 `ErrInspectorCursor`。
  - 事件页按 `seq > after_seq` 查询并 `LEFT JOIN run_raw_records`（同时匹配 `e.raw_ref = 'local:run_raw:' || rr.id`、`rr.run_id = in.RunID` 且 `rr.at_ms >= now - 7d`；过期表现为 `Available: false`，不在读路径删除数据）。事件 `Payload` 经 `inspectorMetadata` 仅保留 8 个标量键（`kind`/`content_bytes`/`output_bytes`/`truncated`/`error_category`/`imported`/`content_withheld`/`reason`），Raw 文本经 `inspectorRawText` 仅保留 8 个元数据键（`kind`/`type`/`event`/`session_id`/`thread_id`/`id`/`status`/`pid`）且封顶 8192B；二者均拦截含 `think`/`reason` 字样的类别值（[`internal/runtime/inspector.go:156-194`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L156-L194)、[`internal/runtime/inspector.go:289-430`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L289-L430)）。
  - 关联加载最多 32 条 `Artifacts`（归属该 Run 或其 `computer_sessions`）和最多 32 条 `ComputerSessions`；整体 JSON 若超 480 KiB，按序裁剪尾部 `Events`（联动剔除高 `seq` 的 `Raw` 并回退 `NextSeq`）、`Artifacts`、`ComputerSessions`（[`internal/runtime/inspector.go:431-517`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L431-L517)）。
  - 对 `browser_executor` Run 附加 `inspectorDelegateAuthority`：解析 `authority_descriptor` 并核对快照字段（不符报 `snapshot_mismatch`），调用 `checkDelegateAuthority` 评估实时可用性，收集受影响 Run（限 100）计算 `CanRevoke`；若任意字段被 `redact` 或截断改写，降级为 `State: "unknown", Reason: "redacted_scope", CanRevoke: false`（[`internal/runtime/inspector.go:519-585`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L519-L585)）。
- **`DeleteRuns`（写事务）**：`DeleteRuns`（`RunsDeleteArgs` -> `RunsDeleteDetail`，[`internal/runtime/inspector.go:19-30`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L19-L30)、[`internal/runtime/inspector.go:587-674`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L587-L674)、[`internal/runtime/inspector.go:676-723`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/inspector.go#L676-L723)）删除匹配 `run_ids`、`session_id` 或 `delete_all` 的终态历史 Run，不删除活跃 Run（`queued`/`running`）。校验遵循 fail-closed：`session_id` 经 `TrimSpace` 后若非空须长度 ≤ 256 且通过 `checkID(..., idSession)`；`run_ids` 最多 500 项，逐项 `TrimSpace`、跳过空串并去重，每项须长度 ≤ 256 且通过 `checkID(..., idRun)`；未置位 `delete_all` 且无有效筛选条件（或任一校验失败）时返回 `ErrInspectorCursor`。写入经 `Store.UpdateContext` 执行：将提供的 `run_ids`（`id IN (...)`）与 `session_id`（`session_id = ?`）以 `AND` 组合查询匹配行（即使同时置位 `delete_all`，存在筛选条件时仍按条件限定），按 `RunStatus(status).Terminal()` 划分可删集合与 `skippedActive`；当 `!in.DeleteAll && len(runIDs) > 0 && len(deletableIDs) == 0 && skippedActive > 0` 时返回 `ErrRunConflict`。可删 ID 按每批 `chunkSize = 200` 分块依次删除 `events`（`stream = StreamRun(id)`）、`artifacts`（`producer_kind = 'run'`）、`run_raw_records`（按 `run_id`）和 `runs`（附带 `AND status NOT IN ('queued', 'running')` 兜底），不删除 `computer_sessions` 或 `computer_session` 产出的 artifact，最后同事务返回 `RuntimeViewVersion: 1`、`ServerTime`、`DeletedCount`、`SkippedActiveCount` 与 `SELECT COUNT(*) FROM runs` 统计的 `RemainingCount`。

### Completion 完成事件流投影与瞬态 SQLite 错误处理

`CompletionEvents` 提供极简终态通知流，`CompletionEvent` 排除一切 task、output、provider、payload 和 token 字段（[`internal/runtime/completion.go:16-41`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/completion.go#L16-L41)）：

- **Bootstrap 与存储身份护栏**：单次只读事务内读取 `store_meta.install_id`（必须为 32 位十六进制即 16 字节且通过 `redact`）与 `HeadPos`；`StoreID` 不匹配或携带 `AfterPos` 却缺 `StoreID` 返回 `ErrCompletionStore`。`AfterPos == nil` 时仅返回 `NextPos = HeadPos` 引导位点不回溯历史；`*AfterPos > HeadPos` 或 `Limit` 超出 `1..CompletionMaxEvents(200)` 返回 `ErrCompletionCursor`（[`internal/runtime/completion.go:70-126`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/completion.go#L70-L126)）。
- **有界扫描与权威终态去重**：查询使用 `WITH page AS MATERIALIZED (... WHERE pos > ? AND pos <= ? ORDER BY pos LIMIT 1000)`（`completionScanRows = 1000`）先界定扫描页，确保即使页内全是无关事件仍能推进 `NextPos`；再关联 `runs` 并通过子查询找到该流首个匹配的 `terminalSeq`，保证后续 artifact 事件不遮蔽完成态且重复终态只发一次（`NotificationID = <stream>:<seq>`），Go 侧再次校验 `SourceRuntime`、`Terminal()`、`seq == terminalSeq`、`atMS == finishedMS`、`completionID` 字符集与 `inspectorIDSafe`（[`internal/runtime/completion.go:127-188`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/completion.go#L127-L188)）。
- **瞬态 SQLite 错误分类**：`isTransientCompletionSQLiteErr` 捕获 `context.DeadlineExceeded` 以及 `database is locked`、`sqlite_busy`、`database table is locked`；`completionReadErr` 将其包装为 `ErrCompletionRead + ErrCompletionBusy`（其余错误统一返回 `ErrCompletionRead`）。任何读取或提交失败都会丢弃整份快照，调用方不得推进游标（[`internal/runtime/completion.go:43-68`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/completion.go#L43-L68)）。

### 原生代理会话历史绑定解析

`ResolveNativeHistoryBinding` 在单个只读事务内解析本地历史访问权威，绝不创建、修复或迁移持久化数据；返回的 `NativeHistoryBinding` 中 `NativeID` 和 `Locator` 严禁序列化给客户端（[`internal/runtime/nativehistory.go:12-91`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/nativehistory.go#L12-L91)）。解析流程依次校验：`run_` ID 合法并存在（否则 `ErrNotFound`）→ `sessions JOIN projects` 存在唯一一致归属 → 若无 `ProviderSessionID` 直接返回 → 若已绑定则校验 `provider_sessions` 的布尔标志（0/1）、`provider`/`project_id` 一致性及字段长度上限 → **全绑定跨 Run 一致性检查**（核验所有共享同一 `provider_session_id` 的 `runs` 均归属相同 `session_id`、`project_id` 和 `provider`）→ 读取并验证 32 位 hex `install_id` 作为 `StoreID`；任一不变量失败均返回 `ErrNativeHistoryBinding`。

## 模块协作与修改注意事项

- **上游与下游关系**：`runtime-and-agents/runengine-process-lifecycle` 驱动 `AdmitRun`/`BeginRun`/`SetRunProcess`/`BindRunProviderSession`/`RecordRunEvent`/`FinishRun`；`daemon-mcp-core/mcp-events-and-approval` 与 `daemon-mcp-core/computer-preview-and-security` 调用 MCP 订阅、工具调用留痕与 `computer_broker`；`host-ipc-protocol/swift-runtime-and-approval-ipc` 与 `host-ipc-protocol/swift-computer-and-trust-ipc` 消费 `Inspector`、`Completion`、`ToolCalls` 与控制权状态。
- **单事务不变量**：新增任何状态变更必须经 `Store.Update` 在同一事务中调用 `Tx.AppendEvent`，不可拆分提交；对 `run:<id>` 流写事件会自动同步 `runs.last_seq`，避免在调用方重复手写 SQL 覆盖。
- **严防读路径副作用与数据泄漏**：`InspectorRuns`、`InspectRun`、`CompletionEvents`、`ListToolCalls`、`ResolveNativeHistoryBinding` 均须保持 `ReadOnly: true` 事务，不得在读路径触发裁剪或修复；扩展 `InspectorEvent` 或 `InspectorRaw` 字段时必须同步审查 `inspectorMetadata`/`inspectorRawText` 白名单及 `redact` 逻辑，禁止引入原始 payload、思考文本或本地路径。
- **状态机特例**：`FinishRun` 中的 `interruptQueued` 仅用于显式崩溃恢复/关停路径，不应把 `RunQueued -> RunInterrupted` 放宽到通用 `runTransitions` 表中（[`internal/runtime/run_core.go:270-290`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/run_core.go#L270-L290)、[`internal/runtime/transitions.go:27-30`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/transitions.go#L27-L30)）。
