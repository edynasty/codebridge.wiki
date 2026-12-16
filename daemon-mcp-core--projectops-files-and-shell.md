# 原生文件、异步 Shell 与补丁引擎

> 解析 internal/projectops 的受限路径约束、敏感文件屏蔽、防符号链接/硬链接逃逸、原子发布、可回滚补丁与私有 Git 检查点引擎，以及 internal/daemon 中项目读写工具、原生文件工具和受沙箱/异步后台化（bg_N）原生 Shell 工具的授权校验、信任根限定、审计流水与输出预算控制。修改文件安全边界、补丁/检查点事务、原生文件信任授权或远程 Shell 超时与后台调度前需阅读本条目。

## 职责与架构边界

本模块横跨 `internal/projectops` 与 `internal/daemon`，承担两类受控宿主机执行面：面向已注册项目的相对路径读写/补丁/私有检查点（`projectops.Service`），以及面向绝对路径信任根的原生文件（`projectops.NativeFiles`）与受沙箱/异步后台化原生 Shell（`bash`、`shell_wait`）。`internal/projectops` 本身不授予权限，仅强制文件系统边界与原子持久化，依赖调用方先完成身份、策略与信任授权校验（[`internal/projectops/service.go:27-119`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/service.go#L27-L119)、[`internal/projectops/native_files.go:32-172`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L32-L172)）。

```mermaid
flowchart LR
    MCP["MCP 工具调用"] --> PT["project_* (projectTool)"]
    MCP --> NF["read/write/edit/ls/find/grep (nativeFileCallAs)"]
    MCP --> NS["bash / shell_wait"]

    PT --> AP["authorizeProject 两阶段预检与消费"]
    AP --> PS["projectops.Service (固定根FD + 敏感屏蔽)"]
    PS --> PF["files.go (O_NOFOLLOW + Nlink==1 + 原子发布)"]
    PS --> PP["ApplyPatch / RollbackPatch / Checkpoint"]
    PP --> RT["runtime.Store 工件与事件 (modules/runtime)"]

    NF --> NG["NativeFileGrant 信任根 + 强制双阶段审计"]
    NG --> PNF["projectops.NativeFiles (Scoped + ACL检测 + CAS发布)"]

    NS --> SG["NativeShellGrant + 进程组取消门控"]
    SG --> SB["startNativeBash (sandbox-exec / Setpgid)"]
    SG --> JM["shellJobManager (bg_N 30s自动后台 + 25s阻塞等待)"]
    JM --> OB["密钥脱敏 + 头尾折叠输出预算"]
```

## 安全路径约束、敏感文件屏蔽与防逃逸机制

### 项目根目录绑定与敏感路径屏蔽

`projectops.New` 将 `authorizedRoot` 经 `filepath.EvalSymlinks` 与 `filepath.Abs` 规范化后，要求其精确匹配 `project.Roots` 中已注册根目录并提取 `writable` 标志，校验根目录名不命中敏感规则及所有 `project.SensitivePaths` 为合法 glob，再分别以 `openDir` 持有 `root` 与 `0700` 权限的 `artifacts` 目录文件描述符（[`internal/projectops/service.go:27-119`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/service.go#L27-L119)）。单次操作限额固定为 `MaxFileBytes = 512 KiB`、`MaxReadBytes = 64 KiB`、`MaxPatchBytes = 2 MiB`、`MaxPatchFiles = 20`、`maxArtifactBytes = 6 MiB`（[`internal/projectops/service.go:27-119`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/service.go#L27-L119)）。

每次路径进入 `Service.allowed` 前须通过两道校验（[`internal/projectops/service.go:123-198`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/service.go#L123-L198)）：
- **相对路径清洗（`cleanPath`）**：拒绝空路径、绝对路径、NUL 字节、任意位置的 `..` 路径段（即使规范化后仍在根内）以及 `.`。
- **敏感路径屏蔽（`sensitive`）**：统一转小写，拦截任意层级的敏感目录（`.git`、`.ssh`、`.gnupg`、`.aws`、`.azure`、`.kube`、`.docker`、`.secrets`）、敏感文件名（`.env`、`.envrc`、`.npmrc`、`.pypirc`、`.netrc`、`.git-credentials`、`id_rsa`/`id_dsa`/`id_ecdsa`/`id_ed25519` 以及除 `.env.example`/`.sample`/`.template`/`.dist` 外的 `.env.*`）、Terraform 状态/变量文件（`.tfstate`/`.tfvars`）与私钥扩展名（`.pem`/`.key`/`.p12`/`.pfx`/`.jks`/`.keystore`），并叠加项目级 `SensitivePaths`（向上逐级匹配祖先目录且支持 `/**` 递归目录 glob）。

### 防符号链接与硬链接逃逸

- **项目态（`files.go`）**：`openDir` 与 `parent` 复制已固定的根目录 FD，逐段执行 `unix.Openat(..., O_RDONLY|O_DIRECTORY|O_NOFOLLOW|O_CLOEXEC)`（写路径允许 `unix.Mkdirat(..., 0700)`），杜绝路径解析期的目录替换与符号链接逃逸；`readFile` 以 `O_RDONLY|O_NOFOLLOW|O_NONBLOCK|O_CLOEXEC` 打开目标后立即对 FD 执行 `unix.Fstat`，强制 `stat.Nlink == 1`（否则返回 `projectops: hard-linked file forbidden`），防止攻击者借硬链接将项目外或敏感 inode 引入授权路径名，随后由 `readBounded` 校验常规文件与字节上限（[`internal/projectops/files.go:15-84`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/files.go#L15-L84)、[`internal/projectops/service.go:209-282`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/service.go#L209-L282)）。
- **原生文件态（`NativeFiles`）**：`NewScopedNativeFiles` 接受 `authorize(canonicalPath) bool` 回调；`nativePath` 与 `resolveCreateTarget` 在拒绝悬空末级符号链接并经 `EvalSymlinks` 解析规范路径后执行 `authorize`（新建文件时校验所有待建祖先目录与最终目标），防止根内符号链接逃逸出信任根（[`internal/projectops/native_files.go:32-172`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L32-L172)、[`internal/projectops/native_files.go:177-280`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L177-L280)）。`EnsureParentDir`、`nativeOpenDir` 与 `nativeParent` 均从 `/` 逐段 `O_NOFOLLOW` 打开目录 FD；`nativeSnapshotAt` 通过 `Fstatat(AT_SYMLINK_NOFOLLOW)` 与 `O_NONBLOCK|O_NOFOLLOW` 避免 FIFO 挂起，并拒绝写模式绕过显式只读文件位（`mode & 0222 == 0` 返回 `ErrPermission`）（[`internal/projectops/native_files.go:177-280`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L177-L280)、[`internal/projectops/native_files.go:287-390`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L287-L390)）。在 macOS 上，写前还会调用 `nativeReplacementMetadata` 经 `SYS_FGETATTRLIST` 查询 `ATTR_CMN_EXTENDED_SECURITY`，若文件存在非空 ACL（`ACLBytes != 0`）则 fail-closed 返回 `ErrPermission`，避免原子替换静默抹除 ACL（[`internal/projectops/native_metadata_darwin.go:15-33`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_metadata_darwin.go#L15-L33)）。

## 原子写入发布、可回滚补丁与私有检查点

### 原子发布协议

- **`replaceFile`（项目态）**：在固定父目录 FD 下通过 `O_WRONLY|O_CREAT|O_EXCL|O_NOFOLLOW|O_CLOEXEC`（`0600`）创建 `.codebridge-<id>` 临时文件，完成写入、`Chmod`、`Sync` 与 `Close` 后，新建走 `unix.Linkat`（遇 `EEXIST` 返回 `ErrConflict`）加 `Unlinkat(temp)` 实现原子不覆盖创建，覆盖走 `unix.Renameat` 实现原子目录项替换（不截断硬链接的其他路径名），最后 `dir.Sync()` 确保目录项持久化（[`internal/projectops/files.go:88-162`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/files.go#L88-L162)）。
- **`NativeFiles.mutate` / `publish`（原生文件态）**：受实例锁 `mu` 串行化，要求新建传空 `expectedDigest`、修改传精确 64 位 SHA-256 摘要；`Edit` 使用重叠敏感检测禁止歧义匹配（如 `"aa"` 命中 `"aaa"` 返回 `ErrConflict`）。`publish` 额外保留原文件 `Uid`/`Gid`（`f.Chown`）及特殊权限位，在 `Linkat`/`Renameat` 前二次执行 `check()` 比对 `os.SameFile`、权限位与内容摘要；若目录项已替换但后续临时文件清理或 `dir.Sync()` 失败，返回 `Committed: true` 与 `ErrCommitUncertain`（[`internal/projectops/native_files.go:287-390`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L287-L390)、[`internal/projectops/native_files.go:400-580`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L400-L580)）。

### 可回滚补丁与私有 Git 检查点

- **`ApplyPatch` 与 `Write`**：均要求 `s.writable` 且通过 `validateScope`（验证 `Run` 归属对应 `Session`/`Project` 且 `Session.Status == SessionOpen`）（[`internal/projectops/service.go:284-343`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/service.go#L284-L343)）。`ApplyPatch` 支持最多 20 个去重文件，按空 `OldText` 新建、空 `NewText` 全文匹配删除、双非空精确单次替换（`strings.Count == 1`）计算目标状态，禁止二进制/NUL 数据，`preview=true` 仅返回 `Change` 摘要（[`internal/projectops/patch.go:79-178`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/patch.go#L79-L178)）。
- **工件持久化与冲突安全补偿**：`Service.apply` 先复检所有文件前置状态，再调用 `persistArtifact` 将包含全部文件 `Before`/`After` 内容与权限的 `patchRecord` 原子写入 `artifacts/<art_xxx>.json`（`0600`），并在 `runtime.Store`（`modules/runtime`）事务中记录 `Artifact` 与仅含元数据的 `artifact.created` 事件；随后逐文件复检并调用 `install`，任一步失败则逆序补偿——仅当文件当前状态仍精确等于 `previous.After` 时才回写，绝不静默覆盖并发外部修改。`PatchPaths` 供调用方预授权回滚路径；`RollbackPatch` 经 `loadArtifact` 校验 ID 格式、引用路径与 SHA-256 完整性，验证同 `SessionID` 后构造反转 `patchFile` 列表并复用 `s.apply`（[`internal/projectops/service.go:284-343`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/service.go#L284-L343)、[`internal/projectops/patch.go:187-311`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/patch.go#L187-L311)）。
- **`Checkpoint` 私有检查点**：清除进程继承的所有 `GIT_*` 环境变量，在临时目录构造私有 `GIT_INDEX_FILE` 并禁用 `core.hooksPath`、`core.fsmonitor` 与 `commit.gpgsign`，保证不触碰用户的 `.git/index`、工作区与分支；校验 `s.rootPath` 与绑定句柄同 inode 且等于 `--show-toplevel`，从 `HEAD^{commit}` 载入基线树并强制移除敏感路径、符号链接（`120000`）和 gitlink（`160000`），仅将显式 `Paths`（已追踪）与 `Untracked`（未追踪）白名单经 `hash-object -w --stdin` 与 `update-index -z --index-info` 写入新树，生成提交后以全零旧值原子创建 `refs/codebridge/checkpoints/<id>` 并落盘 `ArtifactCommit`（持久化失败时执行 `update-ref -d` 回滚引用）（[`internal/projectops/checkpoint.go:55-137`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/checkpoint.go#L55-L137)、[`internal/projectops/checkpoint.go:138-257`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/checkpoint.go#L138-L257)）。

## 项目与原生文件 MCP 工具：授权、信任根与审计

### 项目 MCP 工具（`mcpprojecttools.go`）

`registerProjectTools` 仅在配置了 `d.cfg.Agents` 且存储为 `*runtimeStoreAdapter` 时注册 `project_read`、`project_write`、`apply_patch`、`rollback_patch`、`project_checkpoint` 五个工具（[`internal/daemon/mcpprojecttools.go:198-373`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpprojecttools.go#L198-L373)）。`projectTool` 在 `d.agentAdmission` 锁下按序校验：调用方 `ownedAgentSession`、`agentRead` 绑定关系、宿主机 `computerTCCGuard().Safe`（防止权限状态冲突），并对 `rollback_patch` 先执行 `store.ProjectArtifactOwned` 归属校验再展开 `PatchPaths`；`project_checkpoint` 需同时对逻辑根 `.` 具备 `filesystem.read`/`filesystem.write` 及对全部白名单路径具备 `filesystem.read`（[`internal/daemon/mcpprojecttools.go:198-373`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpprojecttools.go#L198-L373)）。

`authorizeProject` 采用**两阶段预检与消费**模型：以 `projectSelector`（`v=1, project_id, path`）遍历全部受影响路径，先检查 `AgentPolicyEffect`（`deny` 立即拒绝、`allow` 跳过）与 `LiveProjectGrant`，任一缺失立即通过 `d.approvals.requestApproval` 返回审批提示而不消耗前置路径的一次性授权；全量预检通过后再逐一 `ConsumeAgentGrant`（若期间撤销或过期则 fail-closed 返回 `grant_no_longer_live`）。`projectRead` 通过 `service.ReadText` 读取完整受限文本后，先经 `d.redactor.redact` 全文脱敏再按 UTF-8 rune 边界分页，防止密钥跨分页边界泄漏，同时保留原文 `Digest` 作为条件写令牌（[`internal/daemon/mcpprojecttools.go:113-196`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpprojecttools.go#L113-L196)）。

### 原生文件 MCP 工具与信任根授权（`nativefiletools.go`、`nativefiletrust.go`）

`registerNativeFileTools` 注册 `read`、`write`、`edit`、`ls`（动作 `list`，默认限额 500、上限 1000，目录追加 `/` 后排序）、`find`（动作 `list`，上限 10000，委托 `files.Find`）与 `grep`（动作 `read`，上限 10000，委托 `files.Grep`）。`nativePiWrite` 先探测当前摘要再调用 `files.Write`；`nativePiEdit` 允许最多 100 个编辑块，先通过 `nativePiReadAll` 摘要一致地读取全文，校验每块唯一且排序后不重叠再一次原子写回；`readNativeFile` 通过 `ReadFiltered` 对命中的密钥区间执行等长 `*` 掩码，使原文偏移与 `Digest` 在脱敏后仍保持精确对应（[`internal/daemon/nativefiletools.go:251-434`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefiletools.go#L251-L434)）。

信任根生命周期由 `createNativeFileTrust` 与 `revokeNativeFileTrust` 管理（供 `modules/hostipc` 宿主机控制面调用）：`canonicalNativeFileRoots` 规范化并校验 1~64 个真实目录（若授予 `/` 宽范围必须显式设置 `ConfirmBroad: true`），`canonicalNativeFileActions` 限定 `read`/`list`/`write`/`edit`，同一 `(CallerClass, PrincipalID)` 仅允许一个活跃 `NativeFileGrant`，创建或撤销（`nfg_` 前缀）均持有 `d.nativeFiles.mu.Lock()` 并递增 `generation`（[`internal/daemon/nativefiletrust.go:32-144`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefiletrust.go#L32-L144)）。

所有工具入口汇聚于 `nativeFileCallAs`（[`internal/daemon/nativefiletools.go:63-223`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefiletools.go#L63-L223)）：
- **锁与排空**：全程持 `g.mu.RLock()`，确保撤销/关闭持 `Lock()` 时能排空在途 IO；写/编辑操作额外获取 `g.writeMu.Lock()`，既串行化修改又避免长耗时 `read`/`find` 与写入互相饿死。
- **信任根二次约束**：校验 `nativeFilePrincipal`、活跃 `NativeFileGrant` 与 `<= 4096` 字节绝对路径后，通过 `NewScopedNativeFiles` 在规范化路径层回调 `nativeFileGrantPermits` 核验动作与根前缀。
- **强制双阶段审计与持锁序列化**：执行前写入 `request` 审计记录，拒绝/失败写入 `denied`/`failed`，执行完成后用 `context.WithoutCancel(ctx)` 写入包含 `principalID`、`grantID`、`digest`、`committed` 的终止审计记录；若审计不可用则直接阻断返回（若变更已落盘返回 `commit_uncertain: file_committed_audit_failed`，否则返回 `unavailable: audit_unavailable`），输出在持锁期间完成 `redactor` 脱敏并编码为不可变 JSON（`nativeFileResult`）。

## 原生 Shell：进程组沙箱、受控环境与异步任务生命周期

### 授权门控、受控环境与进程组沙箱

`registerNativeShellTool` 同时注册 `bash` 与 `shell_wait`（[`internal/daemon/nativeshelltool.go:441-580`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L441-L580)）。调用先经 `beginNativeShellCallWithParent` 在 `g.mu` 锁下记录含命令 SHA-256 摘要的 `request` 审计，校验调用类、主身份与 `LiveNativeShellGrant`，分配 `gateID` 并将对应 `cancel` 注册到 `g.active`（支持撤销/停机时即刻终结全部活跃进程组），同时快照 `g.generation`（[`internal/daemon/nativeshelltool.go:441-580`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L441-L580)）。

- **受控环境变量**：`nativeShellEnvironment` 构建最小确定性环境（`HOME`、`USER`、`LOGNAME`、`SHELL`、`PATH`、`TERM=dumb`、`PAGER=cat`、`GIT_PAGER=cat`、`CI=1`、`TMPDIR`、`XDG_CONFIG_HOME`/`XDG_CACHE_HOME`，按需透传 `LANG`/`LC_ALL`/`LC_CTYPE`）；仅在非沙箱或 `allowNetwork=true` 时透传代理变量。沙箱模式下使用固定系统/Homebrew `PATH`，非沙箱模式下由 `buildLegacyNativeShellPATH` 按系统目录、常见用户/语言工具链目录（Go、Cargo、Bun、pnpm、Python 等）及宿主机 `PATH` 去重拼接（[`internal/daemon/nativeshelltool.go:22-139`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L22-L139)、[`internal/daemon/nativeshelltool.go:141-202`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L141-L202)）。
- **进程组隔离与 Seatbelt 沙箱**：`startNativeBash` 总是设置 `Setpgid: true` 与 `WaitDelay: 2s`，通过 stdin 注入 `command + "\n"`，stdout/stderr 合并写入 `tailBuffer` 环形尾部缓冲（上限 `nativeShellMaxOutput = 1 MiB`）。当 `grant.Scope == "project"` 时，校验规范化 `cwd` 位于 `grant.Roots` 内，创建 `0700` 隔离临时目录 `codebridge-shell-*` 充当 `HOME`/`TMPDIR`，以 `/usr/bin/sandbox-exec -p <profile> /bin/bash --noprofile --norc` 启动；`nativeShellSandboxProfile` 采用 `(deny default)`，仅放行必要系统只读路径、授权 `roots` 与 `scratch` 的读写，并按 `grant.AllowNetwork` 决定是否放行 `(allow network*)`。非沙箱授权直接使用 `/bin/bash --noprofile --norc`（或 `/bin/sh`）。`runningNativeBash.wait` 在取消或超时时调用 `terminateNativeProcessGroup` 向 `-pid` 发送 `SIGTERM`、等待 750ms 后升级 `SIGKILL`，退出后一律调用 `cleanupNativeProcessGroup` 扫尾并删除 `scratch`（[`internal/daemon/nativeshelltool.go:240-299`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L240-L299)、[`internal/daemon/nativeshelltool.go:311-426`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L311-L426)）。

### 自动转后台（`bg_N`）与 `shell_wait` 输出预算

纯同步路径 `executeNativeBash` 对 `CallerRemoteAI` 施加 `remoteShellMaxWallClock = 105s` 硬上限，防止触及 120s 隧道超时（[`internal/daemon/nativeshelltool.go:22-139`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L22-L139)、[`internal/daemon/nativeshelltool.go:441-580`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L441-L580)）。实际工具入口 `callNativeBash` 调用 `executeNativeBashMaybeAsync` 实现自动转后台与显式异步执行（[`internal/daemon/nativeshelljobs.go:17-135`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L17-L135)、[`internal/daemon/nativeshelljobs.go:363-517`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L363-L517)）：
- **自动提升判定（`autoBackgroundEligible`）**：面向 `CallerRemoteAI`，当未指定超时或超时大于 `threshold + guard`（默认 `remoteShellAutoBackgroundThreshold = 30s`）且后台运行数未达 `shellJobMaxRunning = 8` 时，以 `context.Background()` 为父上下文启动命令并先注册为 `foreground: true` 的 `managedShellJob`（序号 `bg_N`）。若 30s 内完成则删除条目并内联返回；若提升前客户端取消则终止进程组；若 30s 定时器触发，则经 `promoteOrRelease` 原子置 `foreground = false` 并返回 `Backgrounded: true`、`JobID` 与最多 `4096 B` 的脱敏实时预览（[`internal/daemon/nativeshelljobs.go:157-361`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L157-L361)、[`internal/daemon/nativeshelljobs.go:363-517`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L363-L517)）。
- **显式异步与超时上限**：传入 `async=true` 时若已满容量直接返回 `shell_jobs_at_capacity`，否则立即后台返回；后台任务默认超时 `remoteShellAsyncDefaultTimeout = 300s`，对远端调用封顶于 `remoteShellAsyncMaxTimeout = 1800s`（[`internal/daemon/nativeshelljobs.go:17-135`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L17-L135)、[`internal/daemon/nativeshelljobs.go:363-517`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L363-L517)）。
- **隔离与淘汰**：`shellJobManager` 按 `(callerClass, principalID, grantGeneration)` 严格过滤任务可见性（`visibleJobsLocked`）；`evictExpiredLocked` 对已结束任务执行 5 分钟过期清理（`shellJobConsumedRetention`/`shellJobUnconsumedRetention`）并维持最多 `shellJobMaxRetainedFinished = 32` 条记录（优先淘汰最早已投递任务）（[`internal/daemon/nativeshelljobs.go:17-135`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L17-L135)、[`internal/daemon/nativeshelljobs.go:157-361`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L157-L361)）。
- **`shell_wait` 控制与阻塞语义**：支持 `wait`（默认）、`list`、`status`、`cancel`（单 `job_id` 或 `"all"`，取消后最多等待 3s 回收进程组）四种动作（[`internal/daemon/nativeshelljobs.go:698-844`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L698-L844)）。`wait` 单次阻塞上限 `shellJobMaxWait = 25s`（默认 25s，留足 60s 隧道余量），通过 `m.notifyCh` 通道事件驱动唤醒，每轮循环重检 `verifyNativeShellGrant`（授权撤销或 `generation` 变化即 fail-closed）；支持指定 `job_id`、任意完成即投递（`wait_all=false`）或全量完成投递（`wait_all=true`）；客户端断开仅返回 `status: "interrupted"` 而**不会**终止后台任务（[`internal/daemon/nativeshelljobs.go:556-696`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L556-L696)、[`internal/daemon/nativeshelljobs.go:845-1020`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L845-L1020)）。
- **输出预算控制**：`resolveNativeShellOutputBudget` 将显式 `max_output_bytes` 钳制于 `[1024 B, 1 MiB]`，未指定时对 `CallerRemoteAI` 默认应用 `remoteShellDefaultOutputBytes = 32 KiB`（本地不折叠）；`resolveShellWaitBudget` 在多任务批量投递时均分总预算且保底 `shellJobPreviewMaxBytes = 4096 B`；最终由 `formatShellOutputBudget` 先执行 `d.redactor.redact` 再经 `foldCompactOutput` 做头尾折叠并置 `Truncated: true`，辅以 `formatShellWaitText` 生成结构化摘要（[`internal/daemon/nativeshelltool.go:441-580`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelltool.go#L441-L580)、[`internal/daemon/nativeshelljobs.go:157-361`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L157-L361)、[`internal/daemon/nativeshelljobs.go:556-696`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L556-L696)）。

## 关键约束与变更注意事项

- **摘要与分页坐标**：`project_read` 按脱敏后文本计算分页偏移与 `Size`，但 `Digest` 始终对应磁盘原文（[`internal/daemon/mcpprojecttools.go:113-196`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpprojecttools.go#L113-L196)）；原生 `read` 使用等长 `*` 掩码保持原文偏移与 `Digest` 一致，修改过滤逻辑须维持字节等长（[`internal/projectops/native_files.go:287-390`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L287-L390)、[`internal/daemon/nativefiletools.go:251-434`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefiletools.go#L251-L434)）。
- **`ErrCommitUncertain` 与审计阻断**：原生文件发布在目录项已生效后若 `dir.Sync()` 或终止审计写入失败，会显式返回 `Committed: true` / `commit_uncertain`，调用方不应将其视作无副作用失败而盲目重试（[`internal/projectops/native_files.go:400-580`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_files.go#L400-L580)、[`internal/daemon/nativefiletools.go:63-223`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativefiletools.go#L63-L223)）。
- **硬链接与 macOS ACL 拒绝**：项目态 `readFile` 拒绝所有 `Nlink != 1` 文件，原生文件写路径在 macOS 上拒绝带非空 ACL 的目标文件，均属刻意的 fail-closed 安全边界，不可为兼容性放宽（[`internal/projectops/files.go:15-84`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/files.go#L15-L84)、[`internal/projectops/native_metadata_darwin.go:15-33`](https://github.com/edynasty/codebridge/blob/main/internal/projectops/native_metadata_darwin.go#L15-L33)）。
- **Shell 中断与撤销语义差异**：`bash` 提升为 `bg_N` 之前断连会终止进程组，提升之后 `shell_wait` 断连仅中断等待而保留后台任务，但 Shell 授权撤销或 Daemon 关闭会通过 `g.active` 立即终结所有运行中进程组并使旧 `generation` 任务不可见（[`internal/daemon/nativeshelljobs.go:363-517`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L363-L517)、[`internal/daemon/nativeshelljobs.go:845-1020`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativeshelljobs.go#L845-L1020)）。
