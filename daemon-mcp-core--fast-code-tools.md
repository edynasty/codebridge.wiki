# 批量代码 MCP 工具引擎

> 实现面向高吞吐代码读写与检查的 5 个批量 MCP 工具（read_batch、quick_outline、batch_search、apply_edits、run_checks），统一封装权限与审计门控、路径归一化、字节预算裁剪、噪声过滤、脱敏及并发调度；修改批量文件/搜索/编辑/检查行为、安全白名单或输出预算策略前应阅读本条目。

## 职责与注册流程

批量代码 MCP 工具引擎位于 `internal/daemon`，在单文件/单命令原生工具之上提供面向多文件与并发场景的 5 个高吞吐工具：`read_batch`、`quick_outline`、`batch_search`、`apply_edits` 与 `run_checks`。

在 MCP 服务端装配阶段，`(*Daemon).newMCPServer` 为非 `NativeFilesOnly` 模式调用 `d.registerFastTools(s, class)`（[`internal/daemon/mcpserver.go:178-223`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpserver.go#L178-L223)）；当 `d.cfg.NativeFilesOnly` 为 `true` 时，仅注册健康检查与单文件工具，不会暴露批量工具。`(*Daemon).registerFastTools` 按底层能力按需注册（[`internal/daemon/fasttools.go:268-324`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L268-L324)）：

| 工具名 | 注册前置条件 | 只读 / 破坏性注解 | 批量上限 | 默认 / 最大字节预算 |
|---|---|---|---|---|
| `read_batch` | `nativeFiles` + `audit` + `trust` 均非空 | `ReadOnlyHint: true` | 40 项（默认 200 行/项） | 32 KiB / 64 KiB |
| `quick_outline` | 同上 | `ReadOnlyHint: true` | 40 路径 | 24 KiB / 64 KiB |
| `batch_search` | 同上 | `ReadOnlyHint: true` | 20 查询（并发上限 6） | 32 KiB / 64 KiB |
| `apply_edits` | 同上（内联 `verify` 另需 Shell 授权） | `DestructiveHint: true` | 30 文件（每文件 1..100 hunk） | diff 2 KiB/文件；verify 8 KiB |
| `run_checks` | `nativeShell` + `audit` + `trust` 均非空 | `DestructiveHint: true` | 12 命令（默认并发 4，上限 8） | 24 KiB / 64 KiB |

除 `run_checks` 直接复用原生 Shell 执行路径外，其余 4 个文件类批量工具均通过 `(*Daemon).withNativeFileBatchGate` 执行统一的 fail-closed 授权与审计闭环（[`internal/daemon/fasttools.go:168-240`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L168-L240)）：

```mermaid
flowchart TD
    Req["MCP CallToolRequest"] --> Gate["withNativeFileBatchGate"]
    Gate --> Lock["nativeFiles.mu.RLock (apply_edits 额外加 writeMu.Lock)"]
    Lock --> AuditReq["record(request) 失败即 unavailable"]
    AuditReq --> Grant["校验 nativeFileClass / principal / liveGrant"]
    Grant --> Dispatch{"工具分派"}
    Dispatch --> RB["callReadBatch -> readFullNativeFileMasked"]
    Dispatch --> QO["callQuickOutline -> buildFileOutline"]
    Dispatch --> BS["callBatchSearch -> 6 并发 worker (rg / Go / git)"]
    Dispatch --> AE["callApplyEdits -> 预检 -> 提交/回滚"]
    AE -->|"释放文件锁后可选"| Verify["executeNativeBash (inline verify)"]
    Req -->|"run_checks"| RC["callRunChecks -> 1..8 并发 executeNativeBash"]
    RB & QO & BS & AE --> AuditDone["record(completed/failed, context.WithoutCancel)"]
    AuditDone --> Resp["fastToolResult (StructuredContent + TextContent)"]
    Verify & RC --> Resp
```

`withNativeFileBatchGate` 对非只读操作（即 `apply_edits`）额外获取 `g.writeMu.Lock()` 串行化写入；请求前后分别记录 `request` 与 `completed`/`failed` 审计事件，末尾审计使用 `context.WithoutCancel(ctx)`，若文件已提交但最终审计写入失败则返回 `commit_uncertain`（`file_committed_audit_failed`）（[`internal/daemon/fasttools.go:168-215`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L168-L215)）。所有批量工具统一通过 `fastToolResult` 与 `fastErrorResult` 同时返回 JSON `StructuredContent` 和文本 `TextContent`（[`internal/daemon/fasttools.go:16-64`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L16-L64)）。

## 公共基础设施：路径、预算、噪声过滤、脱敏与 read_batch

- **路径归一化**：`resolveFastPath(cwd, raw)` 去除首尾空白，拒绝空串、超过 4096 字节、含 NUL 字节或非法 UTF-8 的路径（`invalid_path`）；绝对路径直接 `filepath.Clean`，相对路径要求提供合法的绝对 `cwd`（`absolute_path_or_cwd_required`）并校验拼接后总长不超过 4096 字节（[`internal/daemon/fasttools.go:66-114`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L66-L114)）。
- **上下文预算裁剪**：`clampFastBudget(requested, fallback)` 将 `<= 0` 回退至工具默认值，低于 1024 字节钳位到 1024，高于 `fastHardMaxBytes`（64 KiB）钳位到 64 KiB；`truncateFastUTF8` 按 `utf8.RuneStart` 向前回退截断点，避免破坏多字节 UTF-8 字符（[`internal/daemon/fasttools.go:66-114`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L66-L114)）。`foldCompactOutput` 在超预算且 `maxBytes >= 256` 时保留前 40% 头部与剩余尾部（至少 64 字节），中间插入省略行数与字节数标记（[`internal/daemon/fasttools.go:116-163`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L116-L163)）。
- **噪声目录与文件过滤**：`isFastNoiseDir` 过滤 `.git`、`node_modules`、`.next`、`.nuxt`、`.svelte-kit`、`.turbo`、`.cache`、`.venv`、`venv`、`__pycache__`、`dist`、`build`、`target`、`.build`、`.swiftpm`、`DerivedData`、`vendor`、`.gradle`、`.idea` 等 19 类目录；`isFastNoiseFile` 忽略 11 种常见锁文件及 `.min.js`、`.min.css`、`.map`（[`internal/daemon/fasttools.go:144-163`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L144-L163)）。
- **脱敏与一致读取**：`(*Daemon).redactFast` 委托 `d.redactor.redact`（未配置时直通）；`readFullNativeFileMasked` 通过 `d.readNativeFile` 分页读满文件，若相邻页返回的 `Digest` 变化则立即返回 `projectops.ErrConflict`（[`internal/daemon/fasttools.go:98-103`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L98-L103)、[`internal/daemon/fasttools.go:168-240`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L168-L240)）。
- **`read_batch` 切片读取**：`callReadBatch` 为每项路径创建 `projectops.NewScopedNativeFiles` 只读句柄（校验 `read` grant），支持 `tail_lines` 或负值 `start_line`（`end_line == 0`）读取尾部行，禁止 `tail_lines` 与 `start_line`/`end_line` 同时指定；未指定范围时最多读 `fastDefaultSliceLines`（200 行）。输出时逐行 `redactFast` 并维护共享 `remaining` 预算，剩余 `<= 128` 字节时中止后续项并标记 `budget_exhausted`（[`internal/daemon/fasttools.go:356-430`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L356-L430)、[`internal/daemon/fasttools.go:431-504`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools.go#L431-L504)）。

## batch_search：并发多引擎检索与只读 Git 防护

`callBatchSearch` 为整批查询施加 20 秒超时，通过容量为 6 的信号量并发执行最多 20 条查询，单查询初始预算按 `clamp(budget/n, 1024, 16384)` 分配；汇总阶段统一对 `Pattern`/`Path`/`Output`/`Error` 执行 `redactFast`，并按剩余总预算截断或省略后续区段（[`internal/daemon/fasttools_search.go:57-107`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L57-L107)、[`internal/daemon/fasttools_search.go:108-168`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L108-L168)）。

单查询入口 `executeSingleSearchQuery` 通过 `normalizeBatchSearchType` 支持 `text`、`regex`（别名 `grep`）、`glob`（别名 `find`）、`fuzzy`、`ls`（别名 `list`/`dir`）和 `git`。路径经 `resolveFastPath` 后必须通过 `filepath.EvalSymlinks` 规范化，并按查询类型校验授权动作（`glob`/`fuzzy`/`ls` 需 `list`，其余需 `read`）；`max_results` 对 `ls` 钳位至 1..500（默认 200），其他类型钳位至 1..200（默认 40），`context_lines` 钳位至 0..5（[`internal/daemon/fasttools_search.go:178-255`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L178-L255)）。

- **文本与正则搜索（`text`/`regex`）**：`findRipgrepBinary` 依次探测 `/opt/homebrew/bin/rg`、`/usr/local/bin/rg` 与 `PATH`。命中 `rg` 时走 `runRipgrepSearch`，强制附带 `--no-heading`、`--color=never`、`--no-follow`、`--max-filesize=2M`、目录噪声排除 `--glob` 以及 `--` 参数分隔符，并将退出码 1 视作零匹配（[`internal/daemon/fasttools_search.go:308-387`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L308-L387)、[`internal/daemon/fasttools_search.go:498-570`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L498-L570)）。无 `rg` 时降级为纯 Go 实现：目录走 `modules/projectops` 的 `ScopedNativeFiles.Grep`（未指定 `glob` 时通过 `isFastNoiseFile` 跳过噪声文件并按过滤后结果计数），单文件走 `runPureGoSingleFileSearch`（`regexp.Compile` + 分页读取 + 上下文行去重）（[`internal/daemon/fasttools_search.go:308-387`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L308-L387)、[`internal/daemon/fasttools_search.go:401-478`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L401-L478)）。
- **目录列出、Glob 与 Fuzzy 匹配**：
  - `ls`（`runFastDirList`）仅做单层 `os.ReadDir`，可选 `matchGlobStar` 过滤，非符号链接目录追加 `/`，大小写不敏感排序（[`internal/daemon/fasttools_search.go:811-851`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L811-L851)）。
  - `glob` 先由 `resolveFastGlobScope` 提取最长字面目录前缀并用 `os.Lstat` 校验——前缀不存在或途经符号链接目录时直接返回空集合，无 `**`/`{}` 时计算精确 `maxDepth`（[`internal/daemon/fasttools_search.go:734-809`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L734-L809)）。存在 `rg` 且非取反模式时通过 `runRipgrepFileListScoped` 流式读取 `rg --files --hidden --no-follow` 并在达到上限后立即 `cancel()` 子进程，首轮零结果时自动以 `--no-ignore` 重试一次；无 `rg` 时退回 `filepath.WalkDir` 与支持 `**` 的 `matchGlobStar`（[`internal/daemon/fasttools_search.go:615-694`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L615-L694)、[`internal/daemon/fasttools_search.go:853-933`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L853-L933)）。
  - `fuzzy`（`runFastFuzzySearch`）最多扫描 `maxScanFiles = 30000` 个非噪声文件（优先 `rg --files` 双轮回退，其次 `WalkDir`），由 `fuzzyPathScore` 按精确文件名（1000）、文件名子串（`700 - len(base)`）、路径子串（`500 - len(path)`）及有序子序列（连击 `consecutive*3` + 路径分隔边界 `+10`）打分排序（[`internal/daemon/fasttools_search.go:1022-1101`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L1022-L1101)、[`internal/daemon/fasttools_search.go:1118-1154`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L1118-L1154)）。
- **只读 Git 子命令白名单与执行加固**：
  1. `tokenizeGitArgs` 自建词法切分，拒绝 `;`、`&`、`` ` ``、`$`、`<`、`>`；`|`/`(`/`)` 仅在 `isGitRegexOrFormatValueToken` 识别的正则/格式参数值内部放行，且拒绝孤立 `|`（[`internal/daemon/fasttools_search.go:1158-1237`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L1158-L1237)）。
  2. `validateReadOnlyGitArgs` 剥离可选前缀 `git`，禁止顶层 `-*` 标志，仅允许 15 个子命令（`status`、`diff`、`log`、`show`、`branch`、`rev-parse`、`ls-files`、`blame`、`grep`、`tag`、`stash`、`shortlog`、`describe`、`config`、`remote`），并全局禁止 `--exec-path`、`--git-dir`、`--work-tree`、`--ext-diff`、`--textconv`、`-c`、`-C`、`-o`/`--output`、`--delete`、`--force` 等危险标志（[`internal/daemon/fasttools_search.go:1272-1342`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L1272-L1342)）。
  3. 双模式子命令具备专用校验器：`branch` 经两轮标志白名单校验并禁止未带 `--list`/`-l` 时的位置参数（防止新建分支）（[`internal/daemon/fasttools_search.go:1344-1421`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L1344-L1421)）；`tag` 禁用 `-a/-s/-d/-f/-m/-u` 且默认补齐 `--list`；`stash` 仅允许 `list`/`show`；`config` 仅允许单一只读查询标志（`--get`/`--get-all`/`--get-regexp`/`--list`/`-l`）与限定位置参数个数；`remote` 仅允许 `remote`、`remote -v/--verbose` 或 `remote get-url`（[`internal/daemon/fasttools_search.go:1461-1534`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L1461-L1534)）。
  4. `runFastReadOnlyGit` 直接 `exec.CommandContext` 启动 `git`（不经 shell），强制注入 `-c core.fsmonitor=false -c core.pager=cat -c core.hooksPath=/dev/null --no-pager`，为 `diff`/`show`/`log`/`stash show` 追加 `--no-ext-diff --no-textconv`，为 `config` 强制追加 `--local`，并隔离 `cmd.Env`（`GIT_CONFIG_NOSYSTEM=1`、`GIT_TERMINAL_PROMPT=0`、`GIT_PAGER=cat`、`LC_ALL=C`）（[`internal/daemon/fasttools_search.go:1536-1616`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L1536-L1616)）。

## quick_outline：多语言 AST 与正则符号大纲

`callQuickOutline` 支持 `outline`（默认，仅符号位置/类型/名称）与 `skeleton`（保留签名、剥离函数体）两种模式，逐文件通过 `readFullNativeFileMasked` 读取并在生成结果后对路径、渲染文本及每个符号的 `Name`/`Signature` 执行 `redactFast`，按共享预算裁剪（单文件上限 `max(256, remaining-80)`，总预算 `<= 128` 字节中止）（[`internal/daemon/fasttools_outline.go:49-128`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_outline.go#L49-L128)）。

`buildFileOutline` 按小写扩展名分派解析器（[`internal/daemon/fasttools_outline.go:154-206`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_outline.go#L154-L206)）：

- **Go AST 解析与容错降级（`.go`）**：`outlineGo` 使用 `go/parser.ParseFile` 构建 AST，提取 `*ast.FuncDecl`（按 `Recv` 区分 `func`/`method` 并用 `go/format.Node` 生成无函数体签名）及 `*ast.GenDecl`（跳过 `IMPORT`，提取 `struct`/`interface`/`type` 与 `const`/`var`）；`skeleton` 模式输出 `package` 声明及带行号的 `{ ... }` 骨架，类型签名超过 500 字节时截断。若文件因编辑中存在语法错误导致解析失败，自动降级至 `outlineBraceLang` + `goFallbackPatterns`（[`internal/daemon/fasttools_outline.go:208-287`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_outline.go#L208-L287)）。
- **大括号语言正则与块边界配对**：Swift、TS/JS（`.ts/.tsx/.js/.jsx/.mjs/.cjs`）、Rust、C 系与 JVM 语言（`.java/.kt/.kts/.c/.h/.cc/.cpp/.hpp/.cs`）及未知扩展名走 `outlineBraceLang`。C 系函数正则显式过滤误匹配的 `if`/`for`/`while`/`switch`/`catch`/`return`；块结束行由 `findBraceEndLine` 向前扫描最多 2000 行计算 `{`/`}` 深度（忽略行内字符串字面量及 `//` 注释，4 行内未见 `{` 则视为单行声明）（[`internal/daemon/fasttools_outline.go:371-450`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_outline.go#L371-L450)）。
- **缩进与文档/配置格式**：Python（`.py`）由 `outlinePython` 基于缩进深度推导 `class`/`def` 结束行；Markdown（`.md/.mdx`）追踪围栏代码块并提取 `h1`–`h4`；JSON 提取 1–4 空格缩进键；YAML/TOML 提取顶层键与 `[section]`；SQL 经 `outlineRegexLines` 匹配 `CREATE TABLE/INDEX/VIEW`（[`internal/daemon/fasttools_outline.go:456-535`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_outline.go#L456-L535)）。

## apply_edits：多文件原子预检、补丁应用与内联验证

`callApplyEdits` 在 `withNativeFileBatchGate`（持 `writeMu`）内分离构造 `editFiles`（校验 `edit` grant）与 `writeFiles`（校验 `write` grant），拒绝同一批次重复规范路径，并强制每文件在 `create` 与 `hunks` 间二选一（[`internal/daemon/fasttools_edits.go:83-160`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_edits.go#L83-L160)）：

1. **全量预检与内存补丁**：`create` 模式校验 `projectops.MaxFileBytes`，文件已存在且未设 `overwrite=true` 则报冲突，文件不存在时通过 `writeFiles.ValidateCreateTarget` 预检祖先路径权限；`hunks` 模式通过 `nativePiReadAll` 读取原文及 `origDigest`，交由 `applyHunksToContent` 执行纯内存替换（支持 `target`/`replacement` 与 `old_text`/`new_text` 别名、基于 `computeLineStartOffsets` 的 `start_line`/`end_line` 行窗限定、默认唯一性检查或 `replace_all` 全量匹配、按偏移排序后的重叠冲突检测以及最终体积上限检查）（[`internal/daemon/fasttools_edits.go:385-462`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_edits.go#L385-L462)、[`internal/daemon/fasttools_edits.go:464-533`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_edits.go#L464-L533)）。
2. **原子失败保护与逆序回滚**：默认 `!best_effort` 时，预检阶段任一文件失败即把已规划文件标记为 `skipped` 并直接返回，不触碰磁盘；`dry_run=true` 同样只返回规划结果。进入提交阶段后，新建文件先经 `EnsureParentDir` 创建父目录，所有写入通过 `scoped.Write(ctx, path, updated, origDigest)` 基于预检摘要执行 CAS 落盘。若提交中途失败且 `!best_effort`，先清理当前文件新建目录，再逆序尝试 best-effort 回滚已提交文件（已存在文件写回原文，新建文件删除文件及空父目录）（[`internal/daemon/fasttools_edits.go:214-293`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_edits.go#L214-L293)）。
3. **紧凑 Diff 与释锁后内联验证**：开启 `diff=true` 时由 `buildCompactLineDiff` 裁剪首尾公共行并生成单 hunk unified diff（单文件上限 2048 字节并经 `redactFast`）（[`internal/daemon/fasttools_edits.go:464-533`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_edits.go#L464-L533)）。提交完成后门控回调返回 `nil` 哨兵，在**释放 `nativeFiles` 锁之后**才执行可选 `in.Verify`（默认超时 120 秒），经 `d.executeNativeBash` 运行并将输出通过 `foldCompactOutput` 折叠至 8192 字节，防止验证命令访问文件时与写锁死锁（[`internal/daemon/fasttools_edits.go:332-383`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_edits.go#L332-L383)）。

## run_checks：并发检查调度与输出折叠策略

`callRunChecks` 接收 1..12 条非交互检查命令，钳位并发度（默认 4，上限 8 且不超过命令数）与预算（默认 24 KiB），并在启动任何 goroutine 前通过 `resolveFastPath` 校验每条命令的非空性与绝对 `cwd`（[`internal/daemon/fasttools_checks.go:53-130`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_checks.go#L53-L130)）。

- **远端墙钟截止与 `fail_fast`**：当调用方为 `CallerRemoteAI` 且 `remoteShellMaxWallClock > 0` 时，整批任务绑定共享 `context.WithDeadline`，并将单条命令的 `TimeoutSec`（默认 120 秒）实时钳位至剩余墙钟时间；因远端截止导致的等待取消或超时统一归类为 `remote_deadline_exceeded`。各命令通过容量为 `conc` 的信号量并发调用 `d.executeNativeBash`，若配置 `fail_fast=true` 且任一命令失败，立即调用 `cancelBatch()` 中止排队及运行中的兄弟命令（[`internal/daemon/fasttools_checks.go:53-130`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_checks.go#L53-L130)、[`internal/daemon/fasttools_checks.go:136-191`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_checks.go#L136-L191)）。
- **预算倾斜与头尾折叠**：
  - `compact` 模式（默认）：通过的检查压缩为单行 `[PASS] <name> (<wall>s) — <tailHint>`（取 `lastNonEmptyLine` 末行，最长 140 字符），将全部剩余字节预算集中分配给失败项（`perFailBudget = max(1024, (budget-512)/failedCount)`）。
  - `full` 模式：按总命令数均分预算（`perFullBudget = max(512, (budget-512)/len(results))`）。
  - 所有需展开输出的检查经 `foldCompactOutput` 执行 40% 头部 + 尾部折叠，最终文本再经过外层 `truncateFastUTF8(..., budget)` 兜底；只要 `failedCount > 0`，MCP 结果即设置 `IsError: true`（[`internal/daemon/fasttools_checks.go:203-281`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_checks.go#L203-L281)）。

## 扩展点与注意事项

- **扩展新工具或语言大纲**：新增批量文件/Shell 工具需在 `registerFastTools` 声明正确 `ToolAnnotations` 并根据读写属性接入 `withNativeFileBatchGate` 或 `executeNativeBash`；扩展 `quick_outline` 仅需在 `buildFileOutline` 增补扩展名分支与对应的 `symbolPattern` 切片（[`internal/daemon/fasttools_outline.go:154-206`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_outline.go#L154-L206)）。
- **非事务性回滚边界**：`apply_edits` 的 `!best_effort` 提交回滚属于 best-effort，回滚阶段的 `Write` / `os.Remove` 错误被忽略（[`internal/daemon/fasttools_edits.go:280-299`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_edits.go#L280-L299)），与工具描述中的“Prevalidation does not imply transactional rollback”一致。
- **符号链接与噪声例外**：`batch_search` 对根目录执行 `EvalSymlinks` 后授权，但子目录遍历（`rg --no-follow`、`resolveFastGlobScope`、`WalkDir`）统一不跟随符号链接目录；当 `glob` 模式显式包含噪声目录或噪声文件名时，对应过滤规则会自动豁免（[`internal/daemon/fasttools_search.go:853-933`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_search.go#L853-L933)）。
- **内联验证与独立授权**：`apply_edits` 的 `verify` 不在文件授权门控内执行，若宿主未授予 Shell Access 或命中隧道截止时间，文件已落盘但整次调用仍会因 `verifyFailed` 返回 `IsError: true`（[`internal/daemon/fasttools_edits.go:348-383`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/fasttools_edits.go#L348-L383)）。
