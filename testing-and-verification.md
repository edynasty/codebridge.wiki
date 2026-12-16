# 冒烟验证、性能基准与专项实验

> 梳理 CodeBridge 的本地与 CI 质量门禁（fmt、非缓存测试、CGO 竞态、Swift 测试、govulncheck、staticcheck、Gitleaks 与跨平台构建），以及统一守护进程、Provider/浏览器基准与安全、V2 存储、P27 外部资格校验和两项严格隔离的专项实验探针的使用方式与安全边界。变更验证流水线、新增冒烟夹具或调整安全隔离策略前请先阅读。

## 验证体系总览

仓库将质量验证划分为三层：默认无副作用的本地/CI 源码门禁、面向真实进程与 SQLite 状态的离线/显式授权冒烟工具，以及无运行时存储与授权能力的独立专项探针。工程规范要求 Go 源码最低版本为 `1.26.9`，并在单元测试、回归测试、协议集成测试与跨平台编译四层维持覆盖（[`docs/development-standards.md:269-309`](https://github.com/edynasty/codebridge/blob/main/docs/development-standards.md#L269-L309)、[`docs/development-standards.md:310-356`](https://github.com/edynasty/codebridge/blob/main/docs/development-standards.md#L310-L356)）。

```mermaid
flowchart TD
    subgraph Gates["源码与静态门禁 (Local-safe / GitHub CI)"]
        CI["make ci (fmt/test/vet/build/pluginpack)"]
        RACE["make test-race (CGO_ENABLED=1 -race)"]
        ANALYZE["make vulncheck + staticcheck"]
        SEC["make secrets (gitleaks 8.30.1)"]
        SWIFT["swift test --package-path desktop/macos"]
        XBUILD["CI cross-build (5 OS/Arch, CGO=0)"]
    end

    subgraph Smokes["专用冒烟与资格校验 (Disposable / Opt-in)"]
        US["cmd/unified-smoke (离线隔离 codebridged)"]
        RS["cmd/run-smoke (Provider 续跑 / A20 基准 / 浏览器安全)"]
        SS["cmd/store-smoke (V2 SQLite 状态机与日志回放)"]
        P27["cmd/p27qualification (darwin && p27qualification)"]
    end

    subgraph Spikes["严格隔离专项探针 (store=none, GrantCreated=false)"]
        WS["tools/widget-peer-spike (独立 Go 模块 WebRTC/TURN)"]
        AS["internal/approvalspike (Phase 0 审批与信令)"]
    end

    CI --> US
    CI --> SS
    RACE --> US
    US -.->|"不触碰生产数据/不替代签名验收"| P27
    RS -.->|"需 -authorize-real-browser"| US
```

## 自动化验证体系与质量门禁

### 本地安全 CI 与 CGO 竞态门禁

- **本地安全门禁 (`make ci`)**：按序执行 `fmt-check`（检查 `./cmd` 与 `./internal` 的 `gofmt`）、禁用缓存的 `go test ./... -count=1`、`go vet ./...`、`go build ./...`、`make build`（以 `CGO_ENABLED=0` 构建 Manager/Client/Doctor），最后在临时目录运行 `tools/pluginpack` 验证非密钥插件归档并在退出时清理（`Makefile:10-57`、`Makefile:58-108`）。
- **强制清除宿主机夹具开关**：`make ci` 与 `make test-race` 均通过 `env -u` 显式取消 `CODEBRIDGE_RUN_REAL_BROWSER_FIXTURES`、`CODEBRIDGE_A20_BRIDGE`、`CODEBRIDGE_RUN_KEYCHAIN_FIXTURES`、`CODEBRIDGE_TEST_OMP_NATIVE`、`CODEBRIDGE_RUN_P20_PHASE_C`、`CODEBRIDGE_RUN_P20_PHASE_D`、`CODEBRIDGE_RUN_P20_NATIVE`、`CODEBRIDGE_PHASE_C_NO_KEYCHAIN_TEST_MODE` 及 `CODEBRIDGE_CODEX_REAL_HOME`，确保默认门禁绝不执行真实浏览器、Keychain、OMP/Codex 宿主夹具或签名/部署动作（`Makefile:25-57`、[`docs/development-standards.md:322-328`](https://github.com/edynasty/codebridge/blob/main/docs/development-standards.md#L322-L328)）。
- **CGO 竞态测试 (`make test-race`)**：在相同环境变量净化下启用 `CGO_ENABLED=1 go test -race ./... -count=1`，并在 GitHub Actions 的独立 Linux `race` job 中运行（`Makefile:25-30`、[`.github/workflows/ci.yml:7-54`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L7-L54)）。
- **Swift 包测试与插件校验**：涉及 macOS 原生 UI 的变更还需在 macOS 运行 `swift test --package-path desktop/macos` 及隔离实面冒烟（[`docs/development-standards.md:328-331`](https://github.com/edynasty/codebridge/blob/main/docs/development-standards.md#L328-L331)）；插件包回归通过 `make verify-plugin-v1` / `make verify-plugin-v2` 串联 `go test ./tools/pluginpack` 与对应校验脚本（`Makefile:101-108`）。
- **跨平台构建矩阵**：GitHub CI 的 `cross-build` job 覆盖 `darwin/amd64`、`darwin/arm64`、`linux/amd64`、`linux/arm64` 与 `windows/amd64`，以 `CGO_ENABLED=0` 编译 Client、Manager、Doctor；而 `codebridged` 因需调用 macOS Security framework 对活体进程验签，必须通过 `make build-daemon` 以 `CGO_ENABLED=1` 构建（[`.github/workflows/ci.yml:55-88`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L55-L88)、`Makefile:58-69`）。

### 固定版本静态分析、漏洞扫描与 Gitleaks 规则

- **固定版本分析器**：`make vulncheck` 锁定 `govulncheck@v1.9.0`（检查源码可达漏洞），`make staticcheck` 锁定 `staticcheck@v0.8.2`（本机平台分析），二者仅做静态检查、不触发任何产品能力；CI 的 `analysis` job 在 Linux 上统一运行，原生 Darwin 发现不得被静默压制或冒充 Linux 覆盖（`Makefile:32-37`、[`.github/workflows/ci.yml:30-39`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L30-L39)、[`docs/development-standards.md:333-338`](https://github.com/edynasty/codebridge/blob/main/docs/development-standards.md#L333-L338)）。
- **密钥历史扫描 (`make secrets`)**：强制要求 `gitleaks` 版本为 `8.30.1`，并以 `--config .gitleaks.toml --ignore-gitleaks-allow --redact=100 --no-banner --log-opts=--all .` 扫描所有 Git 引用历史、禁用源码行内放行注释且 100% 脱敏输出；GitHub CI 的 `secrets` job 使用 `fetch-depth: 0` 拉取全历史并校验官方 Linux 压缩包的 SHA-256（`Makefile:39-41`、[`.github/workflows/ci.yml:41-53`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L41-L53)、[`docs/development-standards.md:340-346`](https://github.com/edynasty/codebridge/blob/main/docs/development-standards.md#L340-L346)）。
- **最小化白名单约束**：`.gitleaks.toml` 继承 Gitleaks 默认规则（`useDefault = true`），所有例外均须同时满足 `condition = "AND"` 的精确规则 ID、精确路径正则与精确非密钥匹配正则，仅豁免已评审的固定 TCC `msgID` 证据、公开 MCP 工具定义指纹、说明性文本/容器镜像标注、合成 TURN 测试夹具与文档占位符，禁止按文件或提交整体豁免（[`.gitleaks.toml:1-83`](https://github.com/edynasty/codebridge/blob/main/.gitleaks.toml#L1-L83)、[`docs/development-standards.md:342-346`](https://github.com/edynasty/codebridge/blob/main/docs/development-standards.md#L342-L346)）。

## 专用验证工具与冒烟测试入口

### `cmd/unified-smoke`：统一守护进程离线端到端验证

`cmd/unified-smoke` 仅在非 Windows 平台编译（`//go:build !windows`，Windows 构建由存根输出不支持提示并以退出码 `2` 退出）（[`cmd/unified-smoke/main.go:1-18`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/main.go#L1-L18)、[`cmd/unified-smoke/stub_windows.go:1-13`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/stub_windows.go#L1-L13)）。它在 `/tmp/cbu-*` 临时目录中启动一次性 `codebridged`（`-daemon-binary` 必须为绝对路径，支持 `-launchd` 与 `-compare-files-only`，默认超时 120s），全程脱离生产 App 与守护进程，退出时强制回收临时资源并将外部真机/签名门禁（`signed_app_computer_positive`、`signed_app_runtime_health_positive`、`qualified_browser_positive`、`chatgpt_live_remote`）固定标记为 `BLOCKED`（[`cmd/unified-smoke/main.go:53-118`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/main.go#L53-L118)）。

- **隔离启动与权限护栏**：`start` 将 `HOME` 置于数据目录旁侧、清空敏感功能开关（`-tunnel=false`、`-phase0-debug=false`、`-widget-spike=false`、`-browser-policy=ask`），在 `-launchd` 模式下经 `/usr/bin/env -i` 写入 `KeepAlive=false` 临时 plist 启动并校验 PPID 为 `1`；同时校验 MCP/控制 socket 与令牌文件权限均为 `0600`（[`cmd/unified-smoke/main.go:726-795`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/main.go#L726-L795)、[`cmd/unified-smoke/main.go:484-539`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/main.go#L484-L539)）。
- **双类接入、工具指纹与默认拒绝**：同时连接带 Bearer 的 `remote_ai` 与无令牌的 `local_mcp` 会话，校验 `health` 与工具注册表 SHA-256 指纹；验证 `approval_decide`/`approvals_pending`/`events_wait` 仅暴露给 `ui.visibility=["app"]` 且不对 `local_mcp` 可见；确认原生 7 工具（`read`/`write`/`edit`/`bash`/`grep`/`find`/`ls`）在两类调用方下均默认拒绝且未改动磁盘，并验证经控制 socket 直接授予 Native Files 信任会因 `signed_owner_app_required` 失败（[`cmd/unified-smoke/main.go:138-209`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/main.go#L138-L209)）。
- **Host IPC、Computer 归属隔离与审计核验**：
  - `bridge` 以 `RoleDiagnostics` 拨号 `modules/hostipc`，验证零 TCP 监听、未配置 Tunnel、读取被动 `computer_tcc` 状态，并断言调用 `MethodRuntimeHealth` 与 `MethodRuntimeCommand` 返回 `CodeRoleForbidden`（[`cmd/unified-smoke/main.go:484-539`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/main.go#L484-L539)）。
  - `computerOwnership` 在临时库中分别为 `remote_ai` 与 `local_mcp` 预置会话，证明跨调用方执行 `computer_status`/`computer_stop`/`computer_observe`/`computer_action` 一律返回 `permission_denied` / `session_not_owned` 且 SQLite 状态与事件日志零变化，而本地归属方可在无 App 授权下完成 `status -> stop -> status` 终态持久化（[`cmd/unified-smoke/main.go:569-644`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/main.go#L569-L644)）。
  - `audit` 以只读模式打开临时 SQLite，校验 `system` 流中 `native_file.*`（含 `grant.denied`）与 `native_shell.*` 的请求/拒绝元数据完整落盘（[`cmd/unified-smoke/main.go:646-714`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/main.go#L646-L714)）。
- **重启令牌轮换与 `files-only` 兼容性**：重启同目录守护进程后确认 Bearer 令牌已轮换、旧令牌被拒且默认拒绝策略保持不变；启用 `-compare-files-only` 时再启动独立 `files-only` 实例，逐项比对 `read`/`write`/`edit`/`grep`/`find`/`ls` 的输入输出 Schema 一致性（[`cmd/unified-smoke/main.go:239-304`](https://github.com/edynasty/codebridge/blob/main/cmd/unified-smoke/main.go#L239-L304)）。

### `cmd/run-smoke`：Provider 续跑、A20 基准与浏览器安全测试

`cmd/run-smoke` 构造临时隔离目录与私有 `daemon.Daemon`（禁用 Tunnel），从不打开生产数据；支持 `-provider`（`omp`/`codex`/`opencode`）、`-model`、`-thinking`、`-autonomy`、`-restart-between-runs` 与 `-launchd`，且凡启用 `-browser-binary` 或 `-browser-matched-benchmark` 时必须显式传入 `-authorize-real-browser`，否则拒绝启动任何浏览器（[`cmd/run-smoke/main.go:37-106`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/main.go#L37-L106)）。

- **真实 Provider 双轮续跑**：默认模式下对 `ses_smoke` 发起两轮 `agent_start`，遇到审批拒绝时通过真实带外令牌调用 `approval_decide`（非 Policy 旁路），循环 `events_wait` 至终态后用 `agent_result` 校验返回标记 `CODEBRIDGE_PHASE3_OK` 及第二轮保持相同 `provider_session_id` 且绑定 `continues_run_id`；开启 `-restart-between-runs` 时在两轮之间重启隔离守护进程以验证跨重启续跑（[`cmd/run-smoke/main.go:187-260`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/main.go#L187-L260)、[`cmd/run-smoke/main.go:302-355`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/main.go#L302-L355)）。
- **B15.5/A20 对齐基准 (`-browser-matched-benchmark`)**：要求明确提供合格浏览器、`-browser-shim`、`-model` 与 `omp`/`opencode` Provider（互斥 `-restart-between-runs`）。`browserBenchmark` 驱动冻结的 7 个语义目标（`O1`×2、`O3`、`O5`、`O7`、`O8`、`O11c`、`O11b`，其中合成登录准备不计入 7 分区），默认运行 `WITH_native_delegate` 臂，配合 `-browser-baseline` 运行脚本直调的 `WITHOUT_delegate_scripted_caller` 臂（单次调用仅测一臂，外部配对），并输出目标成功率、`browser_calls`、原生 `DecisionRounds` / 重复回调与精确动作计数，同时在报告中显式声明不代表模型对等、速度对比或真实登录等价（[`cmd/run-smoke/benchmark.go:28-103`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/benchmark.go#L28-L103)、[`cmd/run-smoke/benchmark.go:116-176`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/benchmark.go#L116-L176)）。
- **真实浏览器安全检查 (`-browser-safety-checks`)**：须单独调用（不可与基准或重启标志组合），且限定实时 `omp` 浏览器执行器。`browserSafetyAcceptance` 使用本地回环夹具与独立 POST 计数预言机（`browserSafetyFixture`），依次验证：（1）站内导航使旧观测失效后，用旧引用执行 `browser_act` 返回 `invalid_state`/`stale_ref` 且触发 0 次 POST；（2）新观测正向动作触发恰好 1 次 POST 并观测到确认文案；（3）撤销站点 Grant 后，`browser_observe` 与 `browser_act` 均返回 `approval_required`/`site_not_granted`、额外 POST 为 0，且无授权启动 `browser_executor` Run 返回 `permission_denied`/`browser_delegate_scope`；（4）经正常审批路径重新授权后发起 `observe-only` 委托 Run，待绑定 `provider_session_id` 后调用 `cfg.Agents.Cancel`，验证终态为 `cancelled`、存在持久取消栅栏、零写副作用事件、并通过宿主机 `observe()` 证明浏览器租约已释放（[`cmd/run-smoke/browser_safety.go:65-136`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/browser_safety.go#L65-L136)、[`cmd/run-smoke/browser_safety.go:211-290`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/browser_safety.go#L211-L290)、[`cmd/run-smoke/browser_safety.go:343-420`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/browser_safety.go#L343-L420)）。
- **单页实机验收与孤立 `launchd` 提交**：`browserAcceptance` 在一次性回环页面与原子 POST 预言机上启动真实浏览器，通过 `acceptanceApprover` 拦截 `codebridge/approval` 元数据并调用带外 `approval_decide` 授予当前会话权限后启动 `browser_executor` Run，校验 `CODEBRIDGE_PHASE3_OK`、日志中至少 2 条真实浏览器回调及 `browser_stop`/`browser_status` 终态（[`cmd/run-smoke/browser.go:21-109`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/browser.go#L21-L109)、[`cmd/run-smoke/browser.go:125-208`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/browser.go#L125-L208)）。开启 `-launchd` 时，`launchdAcceptance` 创建 `0600` 临时 Unix socket 并通过无 `KeepAlive` 的 `/bin/launchctl submit` 脱离调用方 TCC 责任执行（默认超时 `5m`，基准模式下为 `26m`），由 `connectAcceptanceReporter` 回传最多 1 MiB 的 JSON 结果（[`cmd/run-smoke/launchd.go:22-98`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/launchd.go#L22-L98)）。
- **A20 夹具、脚本基线与原生指标校验**：`a20MatchedFixture` 以 `127.0.0.1`（平台）和 `localhost`（聊天）双源 `httptest.Server` 复现来自 `modules/daemon` 的冻结 A20 负载，强制 `/checkpoint` 与 `/associate` 仅允许 POST 且 `/associate` 首次保存故意不持久化以验证恢复流程（[`cmd/run-smoke/benchmark_fixture.go:14-150`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/benchmark_fixture.go#L14-L150)）；`-browser-baseline` 调用的 `benchmarkDirect`（`directBenchmarkCaller`）在每次 `browser_act` 前强制消耗全新 `browser_observe` 并拒绝模糊或不可用目标，依次完成 `O1`/`O3`/`O5`/`O7`/`O8`/`O11c`/`O11b`（[`cmd/run-smoke/benchmark_direct.go:28-130`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/benchmark_direct.go#L28-L130)、[`cmd/run-smoke/benchmark_direct.go:135-224`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/benchmark_direct.go#L135-L224)）；`readBrowserMetrics` 以 128 KiB 读取上限、指针非负计数器（区分缺失证据与实测零值）、型号/思考模式精确匹配及 `agentprovider.BrowserTools()` 六回调计数一致性校验 `<runID>.json`（[`cmd/run-smoke/browser_metrics.go:16-84`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/browser_metrics.go#L16-L84)）。
- **包内单元测试覆盖**：单测分别校验脚本基线对 `unknown` 执行状态与模糊/无效目标的拒绝（[`cmd/run-smoke/benchmark_direct_test.go:11-69`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/benchmark_direct_test.go#L11-L69)）、缺失 `decisionRounds` 或跨型号 metrics 文件不静默归零（[`cmd/run-smoke/browser_metrics_test.go:12-48`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/browser_metrics_test.go#L12-L48)）、A20 夹具拒绝 GET 伪造且 `browserCallbackTool` 过滤重复 `native-call-*` 生命周期投影（[`cmd/run-smoke/browser_test.go:11-63`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/browser_test.go#L11-L63)），以及安全检查对矛盾拒绝载荷的 fail-closed、取消栅栏序关系和精确 `(profile, site, ses_smoke)` Grant 吊销隔离（[`cmd/run-smoke/browser_safety_test.go:17-149`](https://github.com/edynasty/codebridge/blob/main/cmd/run-smoke/browser_safety_test.go#L17-L149)）。

### `cmd/store-smoke`：V2 运行时存储与迁移状态冒烟

`cmd/store-smoke` 针对 `modules/runtime` 的 SQLite 存储做无外部依赖的端到端校验（默认创建临时目录并在退出时销毁，支持 `-path` 指定文件与 `-keep` 保留，绝不触碰 Application Support 生产库），每步输出 `ok` 行并在首个失败处非零退出（[`cmd/store-smoke/main.go:41-111`](https://github.com/edynasty/codebridge/blob/main/cmd/store-smoke/main.go#L41-L111)）。

- **建表、单事务写入与 Run 约束**：输出 `runtime.SchemaVersion` 并完成 `Open`/`Ping` 与单事务种子写入；`runConstraints` 证明同一 `ProviderSessionID` 下拒绝第二个并发活跃 Run，且已终态的 Run 尝试 `completed -> running` 必返回 `runtime.ErrIllegalTransition`（[`cmd/store-smoke/main.go:41-111`](https://github.com/edynasty/codebridge/blob/main/cmd/store-smoke/main.go#L41-L111)、[`cmd/store-smoke/main.go:187-254`](https://github.com/edynasty/codebridge/blob/main/cmd/store-smoke/main.go#L187-L254)）。
- **v2 Computer 安全状态持久化**：`computerState` 校验 `ApplyComputerState` 在单事务内原子提交宿主读模型与会话投影，重复上报按语义去重且不追加日志条目，以及 `SuspendComputerStateOnLoss` 在连接丢失时挂起宿主上报状态（[`cmd/store-smoke/main.go:341-415`](https://github.com/edynasty/codebridge/blob/main/cmd/store-smoke/main.go#L341-L415)）。
- **统计与重开连续性**：`stats` 精确断言活跃/总 Run、会话数与 `JournalHead`，关闭重开后由 `resumeAfterReopen` 验证每流 `seq` 严格递增、`ValidateContiguous` 通过及 `EventsAfter` 分页回放正常（[`cmd/store-smoke/main.go:417-475`](https://github.com/edynasty/codebridge/blob/main/cmd/store-smoke/main.go#L417-L475)）。

### `cmd/p27qualification`：外部重启与内存/Keychain 资格校验

`cmd/p27qualification` 受构建标签 `//go:build darwin && p27qualification` 隔离，是独立的外部资格验收可执行文件，不包含在产品 CLI 构建中；任何参数或校验不合法均输出固定错误并以退出码 `64` fail-closed（[`cmd/p27qualification/main.go:1-60`](https://github.com/edynasty/codebridge/blob/main/cmd/p27qualification/main.go#L1-L60)）。

- **双子命令入口**：`identity-probe`（参数 `-owned-data`、`-credential-id`、`-action` 限 `control`/`reject`/`cleanup`）委托 `modules/daemon` 的 `daemon.P27IdentityProbe`；`run` 强制要求 `-tunnel=false` 且 `-app-bundle-id=com.codebridge.app`，显式丢弃 `-log` 防止未知后端/凭据诊断落盘，并调用 `daemon.NewP27Qualification` 启动（[`cmd/p27qualification/main.go:17-55`](https://github.com/edynasty/codebridge/blob/main/cmd/p27qualification/main.go#L17-L55)）。
- **私有槽位与双后端资格门禁**：`NewP27Qualification` 仅接受 `/private/tmp/cbp27-system.*/{a,b}` 下的规范绝对路径（校验 `0700` 目录、`0600` 文件、无符号链接及当前 UID 归属）与严格反序列化的 `owner.json`（`codebridge.p27.external.v1`），仅允许 `memory` 与 `keychain` 两种后端，且不装配 Agent、Tunnel、Computer 或 Browser 执行器；当后端为 `keychain` 时，会在 `Daemon.New`/`Run` 访问保险库前强制验证 `SystemApproved`、独立 `HelperTeam` 以及自身二进制的 Developer ID `codesign` 完整性（SHA-256、`TeamIdentifier`、`Identifier=com.codebridge.daemon`、`CDHash` 与 Designated Requirement）（[`internal/daemon/p27_external_qualification.go:81-150`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/p27_external_qualification.go#L81-L150)）。

## 专项实验探针与隔离约束

### `tools/widget-peer-spike`：独立 WebRTC/TURN 哨兵探针

`tools/widget-peer-spike` 位于独立 Go 模块 `github.com/edynasty/codebridge/widget-peer-spike` 下，用于独立验证 Mac 端与宿主 Widget 间的 WebRTC DataChannel 及 TURN/STUN 连通性，**不包含运行时存储、Grant 或任何 Computer/媒体权限**（启动声明 `store=none`）（[`tools/widget-peer-spike/main.go:280-355`](https://github.com/edynasty/codebridge/blob/main/tools/widget-peer-spike/main.go#L280-L355)）。

- **传输与会话隔离**：仅监听绝对路径的 `0600` Unix socket，每次请求校验 `0600` 常规令牌文件的恒定时间 Bearer、`Host: localhost`、路径 `/mcp` 与 `96 KB` 请求体上限；`broker` 限制最多 4 个并发会话、5 分钟 TTL，仅保存能力令牌的 SHA-256 摘要，并把会话绑定到 `widget_nonce`（16–128 字节）与 `openai/widgetSessionId` 防止跨宿主串用（[`tools/widget-peer-spike/main.go:100-172`](https://github.com/edynasty/codebridge/blob/main/tools/widget-peer-spike/main.go#L100-L172)、[`tools/widget-peer-spike/main.go:280-355`](https://github.com/edynasty/codebridge/blob/main/tools/widget-peer-spike/main.go#L280-L355)）。
- **受限信令与只读安全检查模式**：暴露 `phase2_peer_probe`、`phase2_peer_exchange`、`phase2_peer_status` 与 `phase2_peer_close`（开启 `-host-security-only` 时仅渲染静态 Widget 供宿主 CSP/安全检查，不签发能力也不注册信令工具）。Offer/Answer SDP 上限 `64 KB` 且单次防重放，仅接受名为 `independent-peer` 的 DataChannel 文本哨兵互证，状态查询只返回脱敏后的 ICE/DTLS 状态与候选类型计数，绝不回传 IP 地址或 SDP（[`tools/widget-peer-spike/main.go:174-237`](https://github.com/edynasty/codebridge/blob/main/tools/widget-peer-spike/main.go#L174-L237)、[`tools/widget-peer-spike/main.go:280-355`](https://github.com/edynasty/codebridge/blob/main/tools/widget-peer-spike/main.go#L280-L355)）。
- **私有 ICE/TURN 配置防护**：`loadICEConfig` 仅从操作员提供的本地私有文件加载配置（绝不接受模型工具参数），以 `O_NOFOLLOW` 固定文件句柄校验同 inode 常规 `0600` 文件且不超过 `64 KB`，先做严格 JSON 键白名单（`urls`/`username`/`credential`/`credentialType`）再交 Pion 解码，限定策略为 `all` 或 `relay`（`relay` 必须含有效 `turn:`/`turns:` 凭据），凭据仅停留于进程内存与引导 `_meta` 中（[`tools/widget-peer-spike/ice.go:43-115`](https://github.com/edynasty/codebridge/blob/main/tools/widget-peer-spike/ice.go#L43-L115)）。

### `internal/approvalspike`：Phase 0 审批交互与信令可行性实验

`internal/approvalspike` 是必须显式调用 `Register` 才挂载的 Phase 0 可行性实验包，**绝不创建任何 Runtime Grant 或 Computer/媒体会话**（所有决策响应均固定 `GrantCreated: false`）（[`internal/approvalspike/probe.go:71-120`](https://github.com/edynasty/codebridge/blob/main/internal/approvalspike/probe.go#L71-L120)、[`internal/approvalspike/probe.go:127-166`](https://github.com/edynasty/codebridge/blob/main/internal/approvalspike/probe.go#L127-L166)）。

- **令牌鉴权与容量边界**：`Probe` 在内存中以 SHA-256 摘要索引待决审批，最多保留 64 项、5 分钟自动过期；`phase0_approval` 签发 `apr_*` 标识并通过 `_meta.approval_token` 返回令牌（显式注明 UI 可见性不是鉴权，持有 `_meta` 令牌才是鉴权依据），支持按 `openai/widgetSessionId` 绑定（[`internal/approvalspike/probe.go:71-120`](https://github.com/edynasty/codebridge/blob/main/internal/approvalspike/probe.go#L71-L120)、[`internal/approvalspike/probe.go:127-166`](https://github.com/edynasty/codebridge/blob/main/internal/approvalspike/probe.go#L127-L166)）。
- **单次消费与最小权限面**：`phase0_approval_decide` 仅允许 `allow`/`deny` 与 `once`/`session` 作用域，消费成功后立即从内存表删除以防重放；`phase0_signal` 仅做上限 `64 KB` 的 SDP 回显往返且要求有效审批令牌，静态 Widget 资源强制空 `connectDomains`/`resourceDomains` CSP（[`internal/approvalspike/probe.go:71-120`](https://github.com/edynasty/codebridge/blob/main/internal/approvalspike/probe.go#L71-L120)、[`internal/approvalspike/probe.go:127-166`](https://github.com/edynasty/codebridge/blob/main/internal/approvalspike/probe.go#L127-L166)）。
- **前端 Widget 交互与并发单测**：Widget 静态页面从 `window.openai.toolResponseMetadata` 提取 `_meta.approval_token` 并发起 `phase0_approval_decide` / `phase0_signal`，其内建 WebRTC 自测仅在无 STUN/TURN 的本地 `RTCPeerConnection({iceServers:[]})` 上验证 `phase0` DataChannel 往返（[`internal/approvalspike/widget.html:5-42`](https://github.com/edynasty/codebridge/blob/main/internal/approvalspike/widget.html#L5-L42)）；包内单测验证令牌不泄露至模型输出、拒绝无令牌/跨 Widget 审批与 `always` 提权、5 分钟过期及 `wg.Go` 并发场景下仅允许单次消费（[`internal/approvalspike/probe_test.go:12-96`](https://github.com/edynasty/codebridge/blob/main/internal/approvalspike/probe_test.go#L12-L96)）。
