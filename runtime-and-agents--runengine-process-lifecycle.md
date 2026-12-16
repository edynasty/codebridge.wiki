# RunEngine 跨平台进程调度与恢复

> 剖析 internal/runengine 如何衔接 runtime.Store 与 agentport.Provider 实现守护进程托管的持久化 Run 准入校验、并发限流、超时截止控制、PrepareExecution 执行前授权挂载、Redact 脱敏、跨平台 ProcessControl 进程组身份校验，以及守护进程重启后的 D10 孤儿进程清理与故障恢复机制；在修改 Run 状态流转、子进程回收、取消语义或恢复不变量前应先阅读本条目。

## 职责与核心文件

`internal/runengine` 是 `codebridged` 中守护进程持有（daemon-owned）的持久化 Run 调度引擎，位于持久化状态库 `runtime.Store` 与冻结代理端口 `agentport.Provider` 之间（[`internal/runengine/manager.go:22-90`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L22-L90)）。它负责将一次 Run 请求转化为可恢复、可取消、具备并发与超时边界的子进程执行，并在任何持久化、脱敏、清理或进程回收异常时以 fail-closed 方式保护底层原生会话所有权不被提前释放。

核心文件与职责划分如下：

- [`internal/runengine/manager.go:22-90`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L22-L90)：定义 `ProcessControl`、`PrepareExecution`、`Config`、`StartSpec`、`Manager` 与哨兵错误 `ErrClosed`、`ErrUnavailable`。
- [`internal/runengine/metadata.go:10-51`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/metadata.go#L10-L51)：实现 `safeLocalMetadata`，对落库事件附加元数据执行严格白名单与脱敏截断。
- [`internal/runengine/process_unix.go:11-61`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_unix.go#L11-L61)：实现默认 `ProcessControl`（`osProcesses`），封装 Unix 隔离进程组校验、单次 `SIGKILL` 投递与退出轮询。
- [`internal/runengine/process_darwin.go:14-35`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_darwin.go#L14-L35)：Darwin 平台 `inspectNative`，通过 `kern.proc.pid` 读取进程组 ID 与内核启动时间。
- [`internal/runengine/process_linux.go:18-72`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_linux.go#L18-L72)：Linux 平台 `inspectNative`，通过 `/proc/<pid>/stat`、`/proc/stat` 与 `getconf CLK_TCK` 推导进程启动时间。

## 准入校验、并发调度与生命周期流转

### 初始化与前置钩子注册

`New(c Config)` 要求必须提供非空 `Store`，并为可选依赖补齐默认值：`MaxConcurrent <= 0` 时默认 `2`、`Processes == nil` 时使用 `osProcesses{}`、`Redact == nil` 时使用恒等函数；过滤掉 `nil` provider 后，立即在返回前同步执行 `m.recover()`（[`internal/runengine/manager.go:92-145`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L92-L145)）。

`SetPrepareExecution` 与 `SetRedact` 允许组合根在首次准入前注册操作者级钩子；一旦 `m.started || m.closed` 成立即返回 `ErrClosed`，且 `SetRedact(nil)` 会直接报错（[`internal/runengine/manager.go:92-145`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L92-L145)）。

### 规范化、幂等指纹与多维度校验

`Start(ctx, spec)` 接收的 `ctx` 仅门控准入阶段，被接受的工作归属 `Manager.root`；入口会对 `Environment` 与 `Tools` 执行浅拷贝以隔离调用方切片，并先做 `normalize(spec)`（裁剪 `Provider`、`filepath.Clean(Root)`、将 `Deadline` 归一化为 UTC 毫秒精度）（[`internal/runengine/manager.go:193-265`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L193-L265)、[`internal/runengine/manager.go:342-418`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L342-L418)）。

- **幂等去重**：`fingerprint(spec)` 清空 `IdempotencyKey` 后对 `{Spec, AuthorityDescriptor}`（`AuthorityDescriptor` 在 `StartSpec` 上标记 `json:"-"`）做 JSON 序列化并计算 SHA-256（[`internal/runengine/manager.go:193-265`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L193-L265)）。若携带 `IdempotencyKey`，`Start` 先经 `Lookup` + `ValidateReplay` 比对 `SessionID` 与指纹，不匹配返回 `runtime.ErrIdempotencyConflict`，随后在锁内由 `store.AdmitRun` 完成原子入库或重放返回（[`internal/runengine/manager.go:266-340`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L266-L340)、[`internal/runengine/manager.go:342-418`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L342-L418)）。
- **准入校验（`Validate`）**：检查必填项、各字段字节上限/合法 UTF-8/禁止 NUL、合法 `Role`（仅允许 `""` 或 `"browser_executor"`）、`Deadline` 年份与 `TimeoutSeconds` 范围（`0` 至 `365*24*60*60`）、Provider 存在性及 `Autonomy`/`Model` 支持列表（[`internal/runengine/manager.go:193-265`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L193-L265)、[`internal/runengine/manager.go:266-340`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L266-L340)）。
- **目录与隔离浏览器委托校验**：普通 Run 会通过 `filepath.EvalSymlinks` 验证 `Root` 确实属于 `Project.Roots` 且 `Session.Status == SessionOpen`；`browser_executor` 角色则必须满足 `Autonomy == "browser-only"`、`Root == ""`、无 `ContinuesRunID`，并通过 `runtime.ParseDelegateAuthority` 校验委托快照中的 `Deadline`/`Provider`/`Model`/`Thinking`、`MaxTaskBytes` 与 `MaxWallSeconds` 完全一致（[`internal/runengine/manager.go:193-265`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L193-L265)、[`internal/runengine/manager.go:266-340`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L266-L340)）。
- **会话续跑（`ContinuesRunID`）**：要求 Provider 声明 `Capabilities.Resume`，前序 Run 已达终态且与当前 `SessionID`/`ProjectID`/`Provider`/`AuthorityDescriptor`/`Root` 一致，且关联 `ProviderSession` 满足 `CanResume && NativeID != ""`（[`internal/runengine/manager.go:266-340`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L266-L340)）。

```mermaid
flowchart TD
    New["New(Config)"] --> Recover["recover() D10 启动回收"]
    Recover --> Admit["Start(ctx, spec) 准入与 AdmitRun"]
    Admit --> RoleCheck{"Role == browser_executor?"}
    RoleCheck -- "是" --> PreDeadline["execCtx 绑定 Deadline 后排队"]
    RoleCheck -- "否" --> Sem["获取 m.sem 并发槽位"]
    PreDeadline --> Sem
    Sem --> PostDeadline["普通 Run 合并 TimeoutSeconds 与 Deadline"]
    PostDeadline --> Begin["store.BeginRun 提交运行态"]
    Begin --> Prep["PrepareExecution 钩子挂载权限/环境"]
    Prep --> Launch["provider.Start 与 beginWait"]
    Launch --> ProcID["safeProcess + store.SetRunProcess"]
    ProcID --> Loop["事件循环: ex.Events / ex.Wait / stopCh"]
    Loop --> Cleanup["defer: safeCleanup / safeRedact / 进程兜底回收"]
    Cleanup --> Finish["store.FinishRun 提交终态"]
```

### 并发限流与超时截止控制

每个被接受的 Run 会启动独立 goroutine 运行 `execute(rs)`，并通过容量为 `MaxConcurrent` 的缓冲通道 `m.sem` 控制并发槽位（[`internal/runengine/manager.go:686-755`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L686-L755)）：

- **`browser_executor` 角色**：在等待 `m.sem` 之前即将 `execCtx` 绑定为 `context.WithDeadline(rs.ctx, rs.run.Deadline)`，并在调用 `store.BeginRun` 前再次校验当前时间未超过 `deadline`。若排队期间截止时间已到，`queuedStopStatus` 会将其映射为 `runtime.RunCancelled` 与类别 `"deadline_before_execution"`，因为持久化状态机刻意不支持 `queued -> timeout` 迁移（[`internal/runengine/manager.go:484-538`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L484-L538)、[`internal/runengine/manager.go:686-755`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L686-L755)）。
- **普通 Run（`Role == ""`）**：先获取 `m.sem` 槽位，再以 `started := time.Now()` 计算实际截止时间——若 `TimeoutSeconds > 0`，取 `started + TimeoutSeconds` 与 `spec.Deadline` 中更早者作为 `execCtx` 截止时间（[`internal/runengine/manager.go:686-755`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L686-L755)）。
- **外部取消同步**：`store.BeginRun(rs.run.ID, deadline, started)` 返回的最新记录包含由管理器外部提交的 `CancelRequestedAt`；若非零则立即调用 `rs.stop()`（[`internal/runengine/manager.go:686-755`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L686-L755)）。

## PrepareExecution 钩子、Redact 脱敏与事件记录

### PrepareExecution 执行前准备与清理隔离

在 `store.BeginRun` 成功且按需加载续跑 `ProviderSession` 引用后，`execute` 在 `provider.Start` 之前调用 `rs.prepare(prepareRun, &spec)`（[`internal/runengine/manager.go:756-825`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L756-L825)）。该钩子可向 `agentport.StartSpec` 注入操作者侧凭据、环境变量或隔离浏览器会话租约，并返回 `cleanup func()`。

- 若 `prepare` 返回错误，Run 以 `RunFailed`（类别 `"authority_prepare_failed"`）终止；若此时 `execCtx` 已取消/超时，则按 `stopStatus` 归因（[`internal/runengine/manager.go:756-825`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L756-L825)）。
- 退出阶段的 `defer` 通过 `safeCleanup` 捕获 `cleanup` panic；一旦清理失败，立即记录 `disposeErr`、调用 `m.fail(err)` 关闭后续准入，并跳过 `store.FinishRun`，使 Run 保持非终态且不发布任何输出，防止未释放的权限租约与原生会话被错误复核（[`internal/runengine/manager.go:540-597`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L540-L597)、[`internal/runengine/manager.go:612-685`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L612-L685)、[`internal/runengine/cleanup_failure_test.go:12-48`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/cleanup_failure_test.go#L12-L48)）。

### Redact 已知密钥脱敏与安全元数据过滤

`Manager.redact` 均经由 panic 隔离的 `safeRedact` 调用（[`internal/runengine/manager.go:540-597`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L540-L597)），覆盖三个持久化边界：

1. **任务入库前**：`Start` 对待持久化的 `r.Task` 执行 `safeRedact` 并以 `runtime.MaxRunTaskBytes` 截断，而内存中的 `rs.spec.Task` 原样交给 `provider.Start`；脱敏器 panic 会调用 `m.failLocked` 并拒绝准入（[`internal/runengine/manager.go:342-418`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L342-L418)、[`internal/runengine/manager.go:686-755`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L686-L755)）。
2. **事件流落库**：`record` 在收到 `event.Session` 时生成 `psn_` ID 并调用 `store.BindRunProviderSession`；将 `thinking`/`reasoning`/`hidden_thinking` 标记为 `hidden=true`，未知类型归入 `"runtime"`；随后对 `TurnRef`、`ToolName` 执行 `safeRedact`，并调用 `safeLocalMetadata` 过滤 `event.Raw` 后写入 `store.RecordRunEvent`（[`internal/runengine/manager.go:872-937`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L872-L937)）。
3. **结果输出落库**：`execute` 退出前先统计原始 `OutputBytes`，对 `result.outcome.Output` 执行 `safeRedact` 并按 `runtime.MaxRunOutputBytes` 截断；脱敏器 panic 会触发 `m.fail`，将状态强制置为 `RunInterrupted`（类别 `"redaction_failure"`）且输出置空（[`internal/runengine/manager.go:612-685`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L612-L685)）。

`safeLocalMetadata` 明确不保留完整原生对话记录：仅当 `kind == "runtime"` 且 `raw` 为非空、未超 `runtime.MaxRunRawBytes` 的扁平 JSON 对象，且所有键均属于 `{kind, type, event, session_id, thread_id, id, status, pid}`、值为标量（`string`/`float64`/`bool`/`nil`）时才允许落库；若 `kind`/`type`/`event` 字符串值包含 `think` 或 `reason`（大小写不敏感）则整条丢弃，其余字符串均经 `safeRedact` 并限制为 1024 字节（[`internal/runengine/metadata.go:10-51`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/metadata.go#L10-L51)）。

## 取消信号投递、Provider 隔离与终态裁决

### 非阻塞取消请求与同步确认

- `RequestCancel(id)` 在持锁状态下先调用 `store.RequestRunCancel(id, now)` 持久化取消意图，再对非终态活跃 Run 写入 `rs.run.CancelRequestedAt` 并调用 `rs.stop()`，**不等待**子进程或回调结束，因此生命周期通知回调可安全调用而避免死锁（[`internal/runengine/manager.go:420-482`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L420-L482)）。
- `Cancel(id)` 先执行 `RequestCancel(id)`，随后等待 `<-rs.done` 才返回，确保进程回收、权限清理与 `FinishRun` 提交全部完成后再确认；`Wait(ctx, id)` 在等待 `rs.done` 或 `ctx.Done()` 后从 `store.GetRun` 读取终态（[`internal/runengine/manager.go:420-482`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L420-L482)）。
- `Close()` 幂等地置位 `m.closed`、取消 `m.root` 并等待 `m.wg.Wait()`，随后关闭 `closeDone` 并返回锁存的 `m.failure`（[`internal/runengine/manager.go:484-538`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L484-L538)）。

### 执行循环中的信号投递与收割保障

`provider.Start` 返回后，`execute` 立即启动 `beginWait(ex)`（带 panic 捕获的 `ex.Wait()` 协程），经 `safeProcess(ex)` 获取进程身份并调用 `store.SetRunProcess` 落库；若获取身份或持久化失败，立即 `safeCancel(ex)` 并等待 `<-waited` 收割退出后以 `RunInterrupted` 结束（[`internal/runengine/manager.go:540-597`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L540-L597)、[`internal/runengine/manager.go:756-825`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L756-L825)）。

在事件循环中（[`internal/runengine/manager.go:756-825`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L756-L825)、[`internal/runengine/manager.go:825-870`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L825-L870)）：

- **取消信号投递（`<-stopCh`）**：先调用 `safeCancel(ex)`。若适配器取消报错或 panic，触发 `m.fail(err)` 并在 `process.PID > 0` 时直接调用 `m.processes.Stop(process)` 兜底终止 OS 进程组；随后置 `stopCh = nil`，继续等待 `<-waited` 完成进程收割，避免仅凭 context 取消就误报完成。
- **事件冲突阻断**：若 `m.record` 返回错误（如 `runtime.ErrRunConflict` 触发 `"native_binding_conflict"`，或其他存储错误触发 `"persistence_failure"`），立即置 `withholdOutput = true` 清除输出，取消并等待收割（[`internal/runengine/manager.go:756-825`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L756-L825)、[`internal/runengine/manager.go:825-870`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L825-L870)）。
- **正常退出与终态裁决**：收到 `<-waited` 后排空缓冲的剩余 `events`；按优先级决定终态状态与错误类别（`outcomeStatus` 仅允许 `[a-z0-9_]` 且 `<= 128` 字节的符号类别，否则归一化为 `"provider_error"`）（[`internal/runengine/manager.go:825-870`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L825-L870)、[`internal/runengine/manager.go:872-937`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L872-L937)）。
- **最终落库守门**：在 `defer` 中若 `process.PID > 0`，再次执行 `processes.Inspect` / `Stop` 兜底清理残留进程组；提交前若 `rs.run.CancelRequestedAt` 非零，取消状态覆盖 Provider 成功结果；若 `disposeErr != nil` 则跳过 `FinishRun` 并通过 `rs.err` 与 `m.failLocked` 暴露失败（[`internal/runengine/manager.go:612-685`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L612-L685)）。

## 跨平台 ProcessControl 与内核启动时间身份校验

`ProcessControl` 将“只向经过身份核验的隔离进程组发信号”抽象为 `Inspect(agentport.ProcessIdentity) (bool, error)` 与 `Stop(agentport.ProcessIdentity) error`（[`internal/runengine/manager.go:22-90`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L22-L90)）。默认实现 `osProcesses` 在 Unix 上执行严格防误杀校验（[`internal/runengine/process_unix.go:11-61`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_unix.go#L11-L61)）：

1. **记录前置合法性**：拒绝 `PID <= 1`、`GroupID != PID`（要求必须是独立进程组 leader）或 `StartedAt.IsZero()`，直接返回错误而不发任何信号。
2. **内核身份比对**：调用平台 `inspectNative(expected.PID)` 获取当前内核中的 `GroupID` 与 `StartedAt`，并将双方 `StartedAt` 统一转为 UTC 截断到毫秒进行比较。
3. **Leader 退出/PID 复用时的残留组探测**：若 leader 不存在、PGID 不符或启动时间不符，`Inspect` 并不直接判定安全退出，而是执行零信号探测 `syscall.Kill(-expected.GroupID, 0)`：
   - 返回 `ESRCH`：确认整个进程组已彻底消失，返回 `(false, nil)`。
   - 返回 `nil`：说明旧进程组仍有派生子进程存活，但已无法依靠 leader 身份安全归因，返回人工核对错误（fail-closed，拒绝盲目发信号，也拒绝释放原生会话所有权）（[`internal/runengine/process_unix.go:11-61`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_unix.go#L11-L61)、[`internal/runengine/process_regression_test.go:12-58`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_regression_test.go#L12-L58)）。
4. **单次投递与退出确认（`Stop`）**：先重新 `Inspect`，确认存活后仅发送**一次** `syscall.Kill(-expected.GroupID, syscall.SIGKILL)`（不重试信号，防止 PID 复用竞争），随后以 20ms 间隔轮询 `syscall.Kill(-expected.GroupID, 0)` 最长 5 秒直至返回 `ESRCH`（[`internal/runengine/process_unix.go:11-61`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_unix.go#L11-L61)）。

平台内核采集实现（当前仅提供 `darwin` 与 `linux` 构建标签）：

| 平台 | 实现文件 | 内核信息来源 | 特殊边界处理 |
| --- | --- | --- | --- |
| Darwin | [`internal/runengine/process_darwin.go:14-35`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_darwin.go#L14-L35) | `unix.SysctlKinfoProc("kern.proc.pid", pid)` 读取 `Proc.P_starttime`（秒+微秒）与 `Eproc.Pgid` | `ESRCH`/`ENOENT`/`P_pid == 0` 视为不存在；对已回收进程可能返回的 `EIO`，通过非发信号调用 `syscall.Getpgid(pid)` 返回 `ESRCH` 二次确认不存在（见 [`internal/runengine/process_darwin_test.go:12-25`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_darwin_test.go#L12-L25)） |
| Linux | [`internal/runengine/process_linux.go:18-72`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_linux.go#L18-L72) | `/proc/<pid>/stat` 最后一个 `')'` 之后的 `fields[2]`（PGID）与 `fields[19]`（starttime ticks），结合 `/proc/stat` 的 `btime` 与 `getconf CLK_TCK`（2 秒超时）换算 UTC 时间 | `os.ErrNotExist` 视为不存在；stat 截断/缺 `btime`/非法 `hz` 均报错阻断，不误判为已退出 |

## 守护进程重启后的孤儿清理与 D10 恢复机制

`Manager.New` 注释记录了 D10 约束：初始 CLI Provider 在守护进程重启后**绝不重新附着（never reattach）**，即便适配器声明支持附着，也会在打开准入前完成全部历史活跃 Run 的孤儿处置（[`internal/runengine/manager.go:92-145`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L92-L145)）。

`recover()` 遍历 `store.ActiveRuns()` 中的全部未终态 Run，按以下顺序逐条处理（[`internal/runengine/manager.go:147-183`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L147-L183)）：

1. **启动窗口缺失身份阻断**：若 `r.Status == runtime.RunRunning && r.ProcessPID == 0`，说明上次崩溃可能发生在 `provider.Start` 已拉起子进程但 `store.SetRunProcess` 尚未落库的窗口内；因无法证明进程不存在，启动立即失败并返回需人工核对错误，保留原有非终态记录与原生会话所有权（[`internal/runengine/manager.go:147-183`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L147-L183)、[`internal/runengine/launch_recovery_test.go:11-33`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/launch_recovery_test.go#L11-L33)）。
2. **核验并处置孤儿进程组**：若 `ProcessPID != 0`，调用 `processes.Inspect(identity)`：
   - `Inspect` 报错（如启动时间/组不匹配且组仍存活）则中止启动，不向无关进程发信号（[`internal/runengine/recovery_test.go:87-135`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/recovery_test.go#L87-L135)）。
   - `live == true` 时调用 `processes.Stop(identity)`，随后**再次调用 `Inspect`** 确认彻底退出；若 `Stop` 失败或二次检查仍存活（`"confirmed orphan remains live"`），中止启动并保持 `RunRunning`，拒绝释放原生绑定（[`internal/runengine/manager.go:147-183`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L147-L183)、[`internal/runengine/recovery_test.go:32-85`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/recovery_test.go#L32-L85)）。
   - `live == false`（已退出或 PID 复用且原组无残留）时跳过 `Stop`，零信号直接进入终态提交（[`internal/runengine/recovery_test.go:87-135`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/recovery_test.go#L87-L135)）。
3. **显式恢复终态与日志清理**：调用 `store.FinishRun(r.ID, runtime.RunInterrupted, runtime.RunResult{}, "daemon_restart", time.Now(), true)`（其中最后一个参数 `true` 仅用于恢复路径放行 `queued/running -> interrupted`，普通路径仍禁止 `queued -> interrupted`），全部完成后调用 `store.PruneRunRaw(time.Now())` 清理过期原始元数据（[`internal/runengine/manager.go:147-183`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L147-L183)、[`internal/runengine/recovery_test.go:32-85`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/recovery_test.go#L32-L85)）。

## 协作边界与常见陷阱

- **与周边模块的协作**：`internal/runengine` 消费 `runtime-and-agents` 的 `runtime.Store` 与 `runtime-and-agents/agent-contracts-and-providers` 的 `agentport.Provider`/`Execution` 契约；由守护进程组合根（参见 `daemon-mcp-core/daemon-lifecycle-and-tunnel` 与 `daemon-mcp-core/isolated-browser-engine`）装配 `PrepareExecution` 与 `Redact` 并在退出时调用 `Manager.Close()`（`runtime.Store` 所有权仍留在组合根，`Close()` 不关闭 Store，[`internal/runengine/manager.go:484-538`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L484-L538)）。
- **Fail-Closed 不可逆锁存**：任何持久化失败、脱敏器 panic、清理 panic 或进程处置错误都会通过 `failLocked` 锁存首个 `m.failure` 并取消 `m.root`，后续 `Start` 返回 `ErrUnavailable`，需由上层重建/恢复守护进程（[`internal/runengine/manager.go:342-418`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L342-L418)、[`internal/runengine/manager.go:484-538`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L484-L538)）。
- **切勿在未验证清理/进程处置前调用 `FinishRun`**：`execute` 与 `recover` 均以“先确认进程组与权限租约彻底处置，再释放 SQLite 中的活跃原生会话绑定”为核心不变量；破坏该顺序会导致并发续跑争用同一原生会话或遗留孤儿进程（[`internal/runengine/manager.go:147-183`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L147-L183)、[`internal/runengine/manager.go:612-685`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/manager.go#L612-L685)）。
- **Provider 必须以独立进程组启动子进程**：`osProcesses.Inspect` 强制 `GroupID == PID && PID > 1`；若适配器未设置 `Setpgid: true` 使子进程成为独立进程组 leader，恢复与兜底回收阶段将一律以不安全身份报错拒绝发信号（[`internal/runengine/process_unix.go:11-61`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/process_unix.go#L11-L61)、[`internal/runengine/recovery_test.go:87-135`](https://github.com/edynasty/codebridge/blob/main/internal/runengine/recovery_test.go#L87-L135)）。
