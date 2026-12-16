# Runtime Store 与 Schema 迁移

> 描述 CodeBridge V2 基于单连接 SQLite WAL 与 BEGIN IMMEDIATE 串行事务的 Runtime Store 核心架构、领域实体与项目/会话持久化约束、Schema v1–v14 单向前进增量迁移与高版本拒绝保护，以及 V1 历史数据只读导入与 WAL/高频事件裁剪维护机制；在修改持久化表结构、事务边界、迁移步骤或审计留存策略前应先阅读本条目。

## 核心架构与并发事务边界

`internal/runtime` 以单个本地 SQLite 数据库作为 `codebridged` 的持久化权威状态源，统一承载项目、会话、运行实例、宿主机与浏览器会话、事件日志、制品、策略与授权台账（[`internal/runtime/store.go:26-94`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L26-L94)）。

```mermaid
flowchart TD
    Caller["Daemon / Runtime Callers"] --> Open["Open(path) -> openStore"]
    Open --> DSN["dsn(): WAL + FULL + FK + _txlock=immediate (1 Conn)"]
    Open --> Prepare["Store.prepare()"]
    Prepare --> VerCheck{"readVersion() vs SchemaVersion (14)"}
    VerCheck -->|"> 14"| Reject["ErrSchemaNewer (Refuse Before Write)"]
    VerCheck -->|"< 14 & hasTables"| Backup["backup(): O_EXCL 0600 + VACUUM INTO"]
    Backup --> Migrate["migrate(): Lock-Side Recheck + v1..v14 in 1 Tx"]
    VerCheck -->|"< 14 & empty"| Migrate
    VerCheck -->|"== 14"| Ready["Store Ready"]
    Migrate --> Ready

    Caller --> Update["Store.Update / UpdateContext"]
    Update --> Tx["Tx (BEGIN IMMEDIATE): PutProject / PutSession / AppendEvent"]
    Tx --> Commit["tx.Commit()"]
    Commit --> PostHook["handleSessionClose() -> ErrPostCommitCleanup on err"]

    Caller --> Import["ImportV1(ctx, ImportV1Spec)"]
    Import --> ReadV1["SQLite mode=ro + query_only(1) (agent_runs / events)"]
    ReadV1 --> Update

    Caller --> Maint["Maintain(ctx)"]
    Maint --> Prune["PruneHighVolumeEvents() via UpdateContext"]
    Prune --> WalCP["CheckpointWAL(): PRAGMA wal_checkpoint(TRUNCATE)"]
```

- **单连接池与文件权限**：`Open` / `openStore` 使用纯 Go 驱动 `modernc.org/sqlite`，将路径规范化为绝对路径并以 `0o700` 创建父目录；连接池强制设置为 `SetMaxOpenConns(1)` 与 `SetMaxIdleConns(1)`，完成 `prepare` 后以 `0o600` 收紧数据库文件权限（[`internal/runtime/store.go:26-94`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L26-L94)）。
- **连接 PRAGMA 与落盘语义**：`dsn(path)` 通过 `sqliteFileURI`（调用 `filepath.ToSlash` 并在形如 `X:` 的盘符前缀前补 `/`）构建 `file:` URI，避免路径含空格被破坏，注入 `_txlock=immediate` 使全部事务以 `BEGIN IMMEDIATE` 启动，防止读事务升级写锁引发竞态；同时启用 `busy_timeout(5000)`、`foreign_keys(1)`、`journal_mode(WAL)`、`journal_size_limit(8388608)`（8 MiB）及 `synchronous(FULL)`。代码明确以 `synchronous(FULL)` 替代 `NORMAL`，确保终结态运行转换与审批决策在确认前已完成持久落盘（[`internal/runtime/store.go:168-236`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L168-L236)）。
- **唯一写入口与事务外清理**：`Store` 不暴露绕过事务的独立写方法，所有写操作统一经 `Store.Update` / `Store.UpdateContext` 进入 `Tx`，确保状态变更与日志写入（`Tx.AppendEvent`）同提交或同回滚；读/写辅助函数通过共享 `querier` 接口复用同一套 SQL 实现（[`internal/runtime/store.go:168-236`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L168-L236)、[`internal/runtime/tx.go:10-27`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tx.go#L10-L27)）。关闭会话触发的运行清理通过 `Tx.addSessionCloseRun` 去重登记，并在 `tx.Commit()` 成功后由事务外的 `handleSessionClose`（经 `SetSessionCloseHandler` 注入）执行；若清理失败返回包装 `ErrPostCommitCleanup` 的错误，明确提示调用方持久化状态已提交而非回滚，可安全重试（[`internal/runtime/store.go:97-154`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L97-L154)、[`internal/runtime/store.go:168-236`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L168-L236)、[`internal/runtime/tx.go:10-27`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/tx.go#L10-L27)）。

## 核心实体模型与库层不变量

所有核心实体的主键均在边界通过 `checkID` 强制校验冻结前缀：`prj_`（`Project`）、`ses_`（`Session`）、`run_`（`Run`）、`psn_`（`ProviderSession`）、`cmp_`（`ComputerSession`）、`bws_`（`BrowserSession`）、`bpr_`（`BrowserProfile`）、`art_`（`Artifact`）、`sec_`（Credential），策略规则/审批/授权使用不透明 ID；时间戳统一存为 Unix 毫秒整型（`0` 为未设置），空可选外键存为 `NULL` 以配合外键与局部索引（[`internal/runtime/entities.go:13-85`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/entities.go#L13-L85)、[`schema/store/v1/schema.sql:27-108`](https://github.com/edynasty/codebridge/blob/main/schema/store/v1/schema.sql#L27-L108)）。

- **项目、会话与运行**：`Project` 作为文件、Shell 与 Agent 的授权边界，其有序 `Roots`（`ProjectRoot{Path, Writable}`）与 `SensitivePaths` 落入独立有序子表，不使用通用 JSON 字段；`Session`（`open`/`archived`）绑定 `CallerClass`（`remote_ai`/`local_ui`/`local_mcp`/`agent_internal`）、`PrincipalID` 与可选 `ProjectID`；`Run`（`agent`/`cloud`）沿用 7 态状态机（`RunStatus.Terminal()` 判定 `completed`/`failed`/`cancelled`/`timeout`/`interrupted` 为终结态），敏感/输入字段标 `json:"-"`，`runs` 表通过局部唯一索引 `idx_runs_active_provider_session` 强制每个 `ProviderSession` 至多存在一个 `queued`/`running` 运行（[`internal/runtime/entities.go:13-85`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/entities.go#L13-L85)、[`internal/runtime/entities.go:346-417`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/entities.go#L346-L417)、[`schema/store/v1/schema.sql:27-108`](https://github.com/edynasty/codebridge/blob/main/schema/store/v1/schema.sql#L27-L108)）。
- **Computer 与后台浏览器会话**：`ComputerSession` 表示桌面租约控制，记录 `Controller`/`ControllerEpoch`、租约与粘性 `HumanHold`；`BrowserSession` 属于 `ExecutionBackground` 通道，无桌面控制权与人类挂起概念，其 7 态中仅 `closed`/`failed` 为终结态（`BrowserSessionState.Terminal()`），`browser_sessions` 表上的局部唯一索引 `idx_browser_sessions_profile_owner` 在库层原子保证任一 `BrowserProfile` 同一时刻至多被一个非终结会话独占（[`internal/runtime/entities.go:128-198`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/entities.go#L128-L198)、[`internal/runtime/entities.go:434-502`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/entities.go#L434-L502)、[`schema/store/v4/schema.sql:36-102`](https://github.com/edynasty/codebridge/blob/main/schema/store/v4/schema.sql#L36-L102)）。
- **策略约束与顺序日志**：`grants` 表通过 SQL `CHECK` 直接固化三项权限不变量：`project` 范围禁止 `computer.*` 动词、`session` 范围必须绑定 `session_id`、`remote_human` 通道仅允许 `once`/`session` 且禁止 `secret.read`/`cloud.upload`。`events` 表以自增主键 `pos` 作为全局订阅游标，以 `UNIQUE(stream, seq)` 约束单流顺序，客户端回放通过 `ValidateContiguous` 检测序列缺口（[`internal/runtime/entities.go:525-598`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/entities.go#L525-L598)、[`schema/store/v1/schema.sql:163-229`](https://github.com/edynasty/codebridge/blob/main/schema/store/v1/schema.sql#L163-L229)）。

## 项目与会话持久化操作

- **项目读写（`PutProject`/`GetProject`）**：`putProject` 校验 `prj_` 前缀与状态（空值默认 `ProjectActive`），对 `projects` 执行 `ON CONFLICT(id) DO UPDATE`，并在同一事务内清空重写 `project_roots` 与 `project_sensitive_paths` 保持 `position` 顺序；`getProject` 按 `position` 顺序回读子表，不存在时返回包装 `ErrNotFound` 的错误（[`internal/runtime/entities_ops.go:36-114`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/entities_ops.go#L36-L114)）。
- **会话身份不可变与关闭回收（`PutSession`/`GetSession`）**：`putSession` 在 `ON CONFLICT(id) DO UPDATE` 中附加 `WHERE sessions.caller_class = excluded.caller_class AND sessions.principal_id = excluded.principal_id`，若 `RowsAffected() == 0` 即拒绝修改已有会话的调用者类别或主体身份；当 `Tx.PutSession` 将会话写入非 `SessionOpen` 状态时，在同一事务内联动调用 `closeApprovalManaged`（原因 `"session_closed"`）与 `closeSessionBrowseAuthority` 撤销会话级授权（[`internal/runtime/entities_ops.go:128-204`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/entities_ops.go#L128-L204)）。
- **列表查询与可逆归档**：`ListProjects` 与 `ListSessions` 均以 `LIMIT 500` 限流，后者支持按 `projectID` 与 `callerClass` 过滤归属（[`internal/runtime/project_session_ops.go:14-80`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/project_session_ops.go#L14-L80)）。`RenameProject` 仅允许活跃项目改名（1–128 字节）并向 `StreamSystem` 追加 `project.renamed`；`ArchiveSession` 与 `ArchiveProject` 先经 `activeWorkCount` 确认作用域内不存在 `queued`/`running` 的运行或 `starting`/`active`/`suspended` 的 `computer_sessions`（否则返回 `ErrRunConflict`），归档过程不删除磁盘文件或历史记录；`ArchiveProject` 在同一事务中级联归档全部 `open` 子会话并向 `StreamSystem` 记录 `project.archived`（`files_deleted: false`），`ArchiveSession` 向 `StreamSession(id)` 记录 `session.archived`（[`internal/runtime/project_session_ops.go:82-166`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/project_session_ops.go#L82-L166)、[`internal/runtime/project_session_ops.go:170-227`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/project_session_ops.go#L170-L227)）。

## Schema v1–v14 单向增量迁移与高版本保护

迁移系统由 `SchemaVersion = 14`、`schema_version` 台账表和顺序切片 `migrations`（v1–v14）驱动，严格**只向前进、无回滚迁移**，且不编辑已发布版本的历史 DDL（[`internal/runtime/store.go:26-94`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L26-L94)、[`internal/runtime/migrate.go:32-79`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L32-L79)）。

### 准备流程、一致性备份与高版本拒绝（`ErrSchemaNewer`）

1. **前置版本检查**：`Store.prepare` 调用 `readVersion()` 读取 `schema_version` 的 `MAX(version)`（无台账表记为 `0`）。一旦 `version > SchemaVersion`，立即返回包装 `ErrSchemaNewer` 的错误，在执行任何写操作前拒绝低版本二进制接触高版本数据库（[`internal/runtime/store.go:97-154`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L97-L154)、[`internal/runtime/migrate.go:375-432`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L375-L432)）。
2. **迁移前原子快照**：若版本落后且 `hasTables()` 发现库中已有非系统表（区分空新库与旧版本库），先调用 `backup(version)` 在同目录生成 `<path>.backup-v<from>-<utc>`。实现先以 `O_CREATE|O_EXCL|O_WRONLY`（`0o600`）预占目标文件防止悬空符号链接劫持，再执行 `VACUUM INTO` 生成包含已提交 WAL 帧的一致性快照，避免直接拷贝文件产生撕裂页（[`internal/runtime/store.go:97-154`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L97-L154)、[`internal/runtime/migrate.go:375-432`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L375-L432)）。
3. **写锁内二次校验与单事务提交**：`migrate` 开启 `BEGIN IMMEDIATE` 事务后，**在写锁保护下再次执行 `readVersion(tx)`**，防止多进程并发打开时前序检查失效；若此时仍大于 `SchemaVersion` 同样返回 `ErrSchemaNewer`。随后经 `pendingMigrations(current, migs)` 验证 `current+1..SchemaVersion` 连续无断层，建立 `schema_version` 表并在单一事务内逐版本执行 `m.apply(tx)` 与记账，任一步出错整体回滚（[`internal/runtime/migrate.go:436-502`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L436-L502)）。

### 版本演进与 Go 数据切换步骤

| 版本范围 | 核心变更 | 关键实现与约束 |
|---|---|---|
| **v1** | 基础核心表与事件日志 | `projects`、`sessions`、`provider_sessions`、`runs`、`computer_sessions`、`artifacts`、`policy_rules`、`approvals`、`grants`、`events`（[`schema/store/v1/schema.sql:27-108`](https://github.com/edynasty/codebridge/blob/main/schema/store/v1/schema.sql#L27-L108)、[`schema/store/v1/schema.sql:163-229`](https://github.com/edynasty/codebridge/blob/main/schema/store/v1/schema.sql#L163-L229)） |
| **v2–v3** | Computer 安全状态与执行通道 | `schemaV2` 增 host 读模型/回执及 `ComputerSession.HumanHold`；`schemaV3` 增 `events.channel` 与初版 `browser_sessions`（[`internal/runtime/migrate.go:32-79`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L32-L79)） |
| **v4** | 浏览器 Profile 生命周期与 Policy v2 | DDL 新增 `browser_profiles`/`policy_meta` 并重建 `browser_sessions`（[`schema/store/v4/schema.sql:36-102`](https://github.com/edynasty/codebridge/blob/main/schema/store/v4/schema.sql#L36-L102)）；Go 步骤 fail-closed 终止非终结旧会话、将匹配 `bws_<24位十六进制>` 的旧目录转为 `ephemeral`/`deleting` profile（未识别路径标 `legacy_profile_quarantined` 永不递归删除）、撤销空/通配符 `browser.%` 授权、过期 `pending` 浏览器审批并补写 `policy.approval.expired` 事件（[`internal/runtime/migrate.go:101-164`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L101-L164)、[`internal/runtime/migrate.go:165-212`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L165-L212)） |
| **v5** | 凭据元数据与安装身份隔离 | `schemaV5` 建凭据元数据表与 `store_meta`，经 `crypto/rand` 一次性生成 128-bit hex `install_id` 隔离 Keychain 命名空间（[`internal/runtime/migrate.go:297-345`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L297-L345)） |
| **v6–v12** | 运行边界、持久信任与工具审计 | 依次增加有界 Run 输入/结果/幂等与 raw 留存（`v6`）、Native Files 信任（`v7`）、Native Shell 信任（`v8`）、Project 归档状态（`v9`）、主体绑定 Computer 策略（`v10`）、主体绑定 Session 与无人值守策略（`v11`）、MCP 工具调用审计表 `mcp_tool_calls`（`v12`）（[`internal/runtime/migrate.go:217-287`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L217-L287)、[`internal/runtime/migrate.go:297-345`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L297-L345)） |
| **v13** | MCP 工具调用字节与 Token 统计 | `schemaV13` 新增列并在事务内遍历既有 `mcp_tool_calls` 行，通过 `EstimateTextTokens` 回填 `args_bytes`/`result_bytes`/`est_args_tokens`/`est_result_tokens`（[`internal/runtime/migrate.go:217-287`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L217-L287)） |
| **v14** | MCP Events Webhook 与消息台账 | `schemaV14` 新增 `mcp_event_subscriptions`（`sub_` 前缀及签名密钥轮换字段）与 `dot_messages`（`msg_` 前缀及 `idx_dot_messages_idempotency`）（[`internal/runtime/migrate.go:217-287`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/migrate.go#L217-L287)、[`schema/store/v14/schema.sql:5-49`](https://github.com/edynasty/codebridge/blob/main/schema/store/v14/schema.sql#L5-L49)） |

## 历史 V1 运行数据导入（`ImportV1`）

`Store.ImportV1` 是面向单个已注册项目工作区的显式本地导入动作，不作为自动升级执行，且刻意不导入 V1 权限配置与原生对话正文（[`internal/runtime/import_v1.go:20-91`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/import_v1.go#L20-L91)）。

- **输入与源库安全隔离**：校验 `CallerClass` 仅限 `local_ui`/`remote_ai`/`local_mcp`；通过 `filepath.EvalSymlinks` 解析源库真实路径，拒绝与当前库相同或非常规文件；要求 `spec.Workspace` 精确匹配目标 `Project.Roots` 之一。打开历史库时经 `sqliteFileURI` 构建只读 `file:` URI，固定使用 `mode=ro`、`query_only(1)`、`busy_timeout(5000)` 及单连接只读事务，确保源库不被修改（[`internal/runtime/import_v1.go:20-91`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/import_v1.go#L20-L91)、[`internal/runtime/import_v1.go:92-163`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/import_v1.go#L92-L163)）。
- **有界校验、状态收敛与脱敏**：读取 `agent_runs` 上限 `10000` 条（以 `LIMIT 10001` 探超限），校验 `run_` ID、状态枚举、UTF-8 编码与字段长度；所有未终结历史运行在导入时强制转为 `RunInterrupted`（`ErrorCategory = "unavailable"`），输出经可选 `spec.Redact` 脱敏并按 `MaxRunOutputBytes` 以 `BoundRunText` 截断。逐 Run 读取 `agent_run_events` 并强制校验 `seq` 从 1 严格连续、单 Run 不超过 `100000` 条且总事件不超过 `1000000` 条，仅保留 `run.*` 生命周期事件类型（其余归为 `agent.runtime`），payload 统一替换为 `{"imported":true,"content_withheld":true}`（[`internal/runtime/import_v1.go:92-163`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/import_v1.go#L92-L163)、[`internal/runtime/import_v1.go:164-249`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/import_v1.go#L164-L249)）。
- **双重幂等与原子落盘**：以 `sha256(json{Source, Workspace})` 作为 `source_key`，在只读前先查 `v1_imports(source_key, project_id)` 短路返回 `AlreadyImported: true`，并在 `UpdateContext` 写事务内二次校验防并发重复；以 `sha256(key + ":" + projectID)` 派生确定性 `ses_` ID，检查 Session 与 Run ID 均无冲突后，在单一事务内写入 `Session`、所有 `Run`、历史事件、针对未终结运行的 `run.interrupted`（`v1_import_unfinished`）、`v1_imports` 登记记录以及 `StreamSession` 上的 `runtime.v1.imported` 事件（[`internal/runtime/import_v1.go:20-91`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/import_v1.go#L20-L91)、[`internal/runtime/import_v1.go:164-249`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/import_v1.go#L164-L249)）。

## WAL Checkpoint 与高频事件裁剪维护

Runtime Store 通过 `Maintain`、`PruneHighVolumeEvents` 与 `CheckpointWAL` 控制长期运行下的事件表体积与 WAL 文件膨胀，维护逻辑在 `Store` 内部实现，由守护进程生命周期模块（参见 `daemon-mcp-core/daemon-lifecycle-and-tunnel`）按计划触发，同时 `Store.Close()` 在进程退出时自动尽力执行一次 `PRAGMA wal_checkpoint(TRUNCATE)`（[`internal/runtime/store.go:97-154`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/store.go#L97-L154)、[`internal/runtime/maintenance.go:10-56`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/maintenance.go#L10-L56)、[`internal/runtime/maintenance.go:116-174`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/maintenance.go#L116-L174)）。

- **裁剪白名单与配额**：`PruneHighVolumeEvents` 仅裁剪两类高频操作/心跳事件——`StreamSystem` 上 8 种 `native_file.{request,completed,failed,denied}` 与 `native_shell.{request,completed,failed,denied}` 审计事件（保留最新 `MaxRetainedNativeAuditEvents = 2000` 条），以及 `StreamHost` 上的 `computer.state.reported` 心跳事件（保留最新 `MaxRetainedHostReportEvents = 500` 条）。授权生命周期（`*.grant.*`）、策略、浏览器、凭据事件与所有 `run:*` 流均不在裁剪范围内（[`internal/runtime/maintenance.go:10-56`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/maintenance.go#L10-L56)、[`internal/runtime/maintenance.go:58-115`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/maintenance.go#L58-L115)、[`internal/runtime/maintenance.go:116-174`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/maintenance.go#L116-L174)）。
- **游标与状态锚点一致性保障**：`pruneHighVolumeEvents` 在单次 `UpdateContext` 串行事务内先读取全局 `maxPos = MAX(pos)`、系统流头 `maxSysSeq`、主机流头 `maxHostSeq` 以及 `host_state` 表的 `MAX(journal_pos)`，再以 `ORDER BY pos DESC LIMIT 1 OFFSET keep` 计算截断阈值。执行 `DELETE` 时显式要求 `pos < maxPos`、`seq < maxSysSeq`/`maxHostSeq`，并对 `StreamHost` 叠加 `(? = 0 OR pos < hostJournalPos)`，确保全局 `JournalHead`、任意流的 `StreamHead` 与 `host_state.journal_pos` 绝不因裁剪而回退或悬空（[`internal/runtime/maintenance.go:58-115`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/maintenance.go#L58-L115)、[`internal/runtime/maintenance.go:116-174`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/maintenance.go#L116-L174)）。
- **WAL 截断回收**：`Maintain(ctx)` 在完成 `PruneHighVolumeEvents` 提交后立即调用 `CheckpointWAL(ctx)` 执行 `PRAGMA wal_checkpoint(TRUNCATE)`，将已提交页刷回主库并截断 WAL 文件，汇总删除计数与 `WALCheckpointResult{Busy, LogFrames, Checkpointed}` 返回 `MaintenanceReport`（[`internal/runtime/maintenance.go:10-56`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/maintenance.go#L10-L56)、[`internal/runtime/maintenance.go:116-174`](https://github.com/edynasty/codebridge/blob/main/internal/runtime/maintenance.go#L116-L174)）。
