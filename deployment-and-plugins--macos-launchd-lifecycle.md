# macOS LaunchAgent 与 Native Files 运维

> 描述 macOS 用户级 LaunchAgent 模板、只读 launchd 巡检、生产迁移评审方案（A-exit/B/P20-activation）与独立 Native Files 模式的完整生命周期及离线交接验证流程；在修改 plist 约束、执行迁移校验或运维 files-only 实例前阅读。

## 运维架构与流程总览

`/deploy/launchd/` 与 `/deploy/native-files/` 覆盖 macOS 用户级（`gui/<uid>`，无 root）守护进程的模板定义、生产迁移评审材料、只读状态巡检以及独立 Native Files（`files-only`）模式的隔离部署与交接验收。与 `modules/daemon`、`modules/cmd` 及 `modules/codebridgeapp` 的集成边界均通过显式 Unix socket、plist 参数与环境变量引用约定，不直接共享运行时状态。

```mermaid
flowchart TD
  subgraph LaunchdOps["LaunchAgent 模板与只读巡检"]
    T1["codebridged.plist.example (run)"]
    T2["native-files.plist.example (files-only)"]
    T3["codebridge-client.plist.example (Background)"]
    S["status.py: launchctl list + print-disabled"]
  end

  subgraph ProdReview["生产迁移评审与离线校验"]
    A["20261014 A-exit (-tunnel=false)"]
    B["20261014 B (-tunnel=true 接管 Native Tunnel)"]
    P20["20261017 P20-activation (B 前缀 + 16 个 OMP/Browser 参数)"]
    OV["plutil -lint + tunnel doctor -exec=false"]
    A --> OV
    B --> OV
    B --> P20
  end

  subgraph NativeLifecycle["lifecycle.py 隔离生命周期"]
    PREP["1. prepare (env -i / 0700 / 0600 key / 新 Tunnel 声明)"]
    INST["2. install (排他写入 LaunchAgents)"]
    RUN["3. start / foreground (bootstrap 或 foreground.pid)"]
    HLT["4. health (mcp.sock probe + 双 caller status)"]
    REV["5. stop / rollback 前置: fail-closed revoke remote_ai + local_mcp"]
    DOWN["6. bootout 或 SIGTERM -> 等待 socket/token 清除 -> rollback 删 plist"]
    PREP --> INST
    PREP --> RUN
    INST --> RUN
    RUN --> HLT
    HLT --> REV
    REV --> DOWN
  end

  subgraph Handoff["handoff_fixture.py 离线交接验证"]
    HF["absent / false / true 覆盖态闭环: 隔离旧 plist -> 撤销停旧 -> 启新查 overlap -> 精确回滚"]
  end

  S -. "只读核验 PID/override" .-> RUN
  B -. "切换前隔离与无重叠模式" .-> HF
```

## 用户级 LaunchAgent 模板与路径约束

仓库提供三份用户级 LaunchAgent 模板，均配置 `RunAtLoad: true`、`KeepAlive: {SuccessfulExit: false}`（仅异常退出时由 launchd 拉起）与 `ThrottleInterval: 10`，但职责与隔离要求各异：

| 模板 | Label | 运行模式与核心约束 | `ProcessType` |
|---|---|---|---|
| `io.github.edynasty.codebridged.plist.example` | `io.github.edynasty.codebridged` | 验收/开发用外部主守护进程（`run`）；不得与生产 `com.codebridge.daemon` 并行加载（默认 socket 冲突） | `Interactive` |
| `io.github.edynasty.codebridged.native-files.plist.example` | `io.github.edynasty.codebridged.native-files` | 独立 Native Files（`files-only`）；经 `/usr/bin/env -i` 清空继承环境，无 Host IPC，默认 `-enable-tunnel=false` | `Interactive` |
| `io.github.edynasty.codebridge-client.plist.example` | `io.github.edynasty.codebridge-client` | 客户端常驻进程，直接执行 `__CODEBRIDGE_CLIENT_PATH__` | `Background` |

1. **`.app` 外部路径与 TCC 隔离**：`codebridged` 的 `__CODEBRIDGED_PATH__` 必须解析在所有 `.app` bundle 之外；仅靠 `PPID 1` 或独立签名标识不足以隔离 macOS Computer TCC 责任归属（Screen Recording / Accessibility / Input Monitoring 仍须对外部守护进程保持拒绝）（[`deploy/launchd/io.github.edynasty.codebridged.plist.example:3-27`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridged.plist.example#L3-L27)）。
2. **`ProcessType` 与重启策略**：主模板设置 `ProcessType: Interactive` 以允许访问登录会话服务，而非继承 Computer TCC 权限；同时持有 `~/Library/Application Support/CodeBridge/run`（`0700`）中的 Unix socket、`runtime.db` 及 `tunnel-client` 子进程且不监听 TCP。App 角色连接需配置 `-app-team-id` 与 `-app-bundle-id`，缺一则全部以 `-32010` 拒绝（[`deploy/launchd/io.github.edynasty.codebridged.plist.example:19-27`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridged.plist.example#L19-L27)、[`deploy/launchd/io.github.edynasty.codebridged.plist.example:28-62`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridged.plist.example#L28-L62)）。
3. **Native Files 独立根模板**：`__NATIVE_ROOT__` 必须展开为 `~/Library/Application Support/CodeBridgeNativeFiles` 且不得为 symlink 或复用旧 `CodeBridge` 目录；目录 `root`/`run`/`logs` 须为 `0700`。该模板本身不授权生产安装或启动，也不配置 Tunnel 身份，注释明确要求优先使用 `lifecycle.py` 编排并在回滚停机前先通过 `files-control.sock` 撤销 `remote_ai` 与 `local_mcp`（[`deploy/launchd/io.github.edynasty.codebridged.native-files.plist.example:4-28`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridged.native-files.plist.example#L4-L28)、[`deploy/launchd/io.github.edynasty.codebridged.native-files.plist.example:29-69`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridged.native-files.plist.example#L29-L69)）。
4. **客户端模板**：仅保留最小字段（`Label`、`ProgramArguments`、`RunAtLoad`、`KeepAlive.SuccessfulExit=false`、`ProcessType: Background`、`ThrottleInterval: 10`）（[`deploy/launchd/io.github.edynasty.codebridge-client.plist.example:4-27`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridge-client.plist.example#L4-L27)）。

## 生产迁移候选方案差异与离线校验边界

`production-review-20261014/` 与 `production-review-20261017/` 均为只读评审材料而非已安装服务，三份候选 plist 均保留生产 `Label: com.codebridge.daemon`、主可执行文件与主数据/socket/日志路径、`KeepAlive: {SuccessfulExit: false}`、`RunAtLoad: true`、`ThrottleInterval: 5`（主生产 plist 不含 `ProcessType`），且彼此互斥、不可并发加载（[`deploy/launchd/production-review-20261014/redacted-diff-report.md:5-25`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/redacted-diff-report.md#L5-L25)、[`deploy/launchd/production-review-20261014/redacted-diff-report.md:26-68`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/redacted-diff-report.md#L26-L68)）。

### 候选方案差异

1. **`A-exit.plist`（20261014 退出/保底方案）**：显式传入主目录、socket 与 token 路径并设 `-tunnel=false`，保留原主 `CODEBRIDGE_TUNNEL_CONTROL_PLANE_TUNNEL_ID`、`CODEBRIDGE_TUNNEL_CONTROL_PLANE_API_KEY_FILE` 及出口代理参数 `-tunnel-extra-arg=--control-plane.http-proxy=...`；既有 Native Files 进程、权限与 Tunnel 保持原样。禁用 Tunnel 不关闭本地 MCP ingress，也不授予或撤销文件权限（[`deploy/launchd/production-review-20261014/A-exit.plist:5-62`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/A-exit.plist#L5-L62)、[`deploy/launchd/production-review-20261014/redacted-diff-report.md:5-25`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/redacted-diff-report.md#L5-L25)）。
2. **`B.plist`（20261014 统一守护进程接管 Tunnel 方案）**：在主路径与主 MCP/health socket 不变的前提下改为 `-tunnel=true`，仅将 `CODEBRIDGE_TUNNEL_CONTROL_PLANE_TUNNEL_ID` 与 `CODEBRIDGE_TUNNEL_CONTROL_PLANE_API_KEY_FILE` 切换为既有 Native Files 的 Tunnel ID 与 `CodeBridgeNativeFiles/credentials/api-key` 引用，并新增 `TUNNEL_CLIENT_CONFIG` 指向 `CodeBridgeNativeFiles/tunnel-client.yaml`，不复制 Native Files 数据库或文件授权，亦不继承 `files-only` 的 `/usr/bin/env -i` 包装器与路径参数（[`deploy/launchd/production-review-20261014/B.plist:5-64`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/B.plist#L5-L64)、[`deploy/launchd/production-review-20261014/redacted-diff-report.md:121-197`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/redacted-diff-report.md#L121-L197)）。在 bootstrap `B` 前必须先将旧 Native Files plist 持久化移出自动加载目录并确认旧服务与 Tunnel 子进程均已退出，仅 `bootout` 不足（[`deploy/launchd/production-review-20261014/redacted-diff-report.md:5-25`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/redacted-diff-report.md#L5-L25)）。
3. **`P20-activation.plist`（20261017 代理浏览器增量方案）**：以 `B.plist` 为严格前缀（通过 `base_plist_sha256` 与 `base_program_arguments_preserved_as_exact_prefix: true` 校验），保持 `status: "REVIEWED_NOT_INSTALLED"`、`production_activation_authorized: false` 与 `production_mutation: false`（[`deploy/launchd/production-review-20261017/activation-assets.json:1-62`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261017/activation-assets.json#L1-L62)、[`deploy/launchd/production-review-20261017/offline-validation.json:1-27`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261017/offline-validation.json#L1-L27)）。相对 `B.plist` 仅两处增量：
   - `EnvironmentVariables` 仅新增 `PATH=/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin` 以精确解析 `bun`（禁止自动 fallback 与环境内 ambient `omp`）。
   - `ProgramArguments` 追加 16 个标志：`-agent-browser-shim`（指向主 `codebridged`）、`-agent-browser-provider`（`omp`）、`-agent-browser-model`（`local/deepseek-v4.1-flash`）、`-agent-browser-thinking`（`medium`）、`-agent-browser-max-task-bytes`（`4096`）、`-agent-browser-max-wall-seconds`（`120`）、`-agent-omp-binary`（锁定 `@oh-my-pi/pi-coding-agent` `18.10.0` CLI）、`-browser-policy`（`ask`）、`-browser-binary`（`CodeBridge Chromium.app`）、`-browser-team-id`、`-browser-identifier`（`com.codebridge.chromium`）、`-browser-product`（`Chrome`）、`-browser-min-build`/`-browser-max-build`（`154.0.8037.92`）、`-browser-protocol`（`1.3`）、`-browser-oscrypt-mode`（`login_keychain`）（[`deploy/launchd/production-review-20261017/P20-activation.plist:25-89`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261017/P20-activation.plist#L25-L89)、[`deploy/launchd/production-review-20261017/offline-validation.json:1-27`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261017/offline-validation.json#L1-L27)）。
   - `activation-assets.json` 同时固定了 OMP/Browser 资产摘要、签名 `cdhash` 与 6 条 `stop_conditions`（资产身份或摘要漂移、`B` plist 在增量之外被改动、存在活动或未知 Run/Pending approval/Grant/BrowserSession/writer、出现 login-keychain/TCC/Local Network 弹窗、模型/thinking/传输/SDK pin 漂移、权限无法精确回收或清理无法证明）（[`deploy/launchd/production-review-20261017/activation-assets.json:1-62`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261017/activation-assets.json#L1-L62)）。

### 离线校验步骤与边界

1. **语法与配置校验**：运行 `/usr/bin/plutil -lint` 检查候选 plist，并使用外部签名候选 `codebridged` 搭配最小环境执行 `codebridged tunnel doctor -exec=false <argv[2:]>`，验证 `binary_exists`/`binary_executable`、`api_key_file_mode == "0600"`、socket/token 路径及子进程参数中仅含 `Authorization: env:CODEBRIDGE_TUNNEL_TOKEN` 与 `file:<key-path>`（[`deploy/launchd/production-review-20261014/offline-validation.json:1-59`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/offline-validation.json#L1-L59)、[`deploy/launchd/production-review-20261014/offline-validation.json:60-118`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/offline-validation.json#L60-L118)）。
2. **离线校验边界**：`doctor -exec=false` 仅执行 `os.Stat` 与参数拼接，不打开 DB、不绑定 socket、不写 bearer、不读取密钥内容，也不启动 Tunnel，因此无法证明 YAML 解析、控制面网络鉴权或 Files 权限；其 JSON 输出不含 `Tunnel.Enabled`（`A-exit` 仍会输出假设的 child args），必须独立核对 `ProgramArguments` 中的 `-tunnel=false`/`-tunnel=true`，且严禁将 `run`/`files`/`probe`/`ctl` 当作离线配置测试运行（[`deploy/launchd/production-review-20261014/redacted-diff-report.md:198-253`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/redacted-diff-report.md#L198-L253)）。
3. **安装器与审计陷阱**：`modules/codebridgeapp` 的 `DaemonInstaller` 会重建默认 `-tunnel=true` 的 plist 并立即 bootstrap，覆盖自定义 Tunnel 引用，因此不得把 `DaemonInstaller` 用作生产诊断或升级捷径，须采用受控手工原子落盘（[`deploy/launchd/io.github.edynasty.codebridged.plist.example:3-27`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridged.plist.example#L3-L27)、[`deploy/launchd/production-review-20261014/redacted-diff-report.md:198-253`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/redacted-diff-report.md#L198-L253)）。另需注意 20261014 标准目录重复 Label 扫描因某无关系统 LaunchDaemon 权限不可读而处于 **BLOCKED** 状态，不得宣称全局通过（[`deploy/launchd/production-review-20261014/redacted-diff-report.md:5-25`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/redacted-diff-report.md#L5-L25)、[`deploy/launchd/production-review-20261014/redacted-diff-report.md:198-253`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/redacted-diff-report.md#L198-L253)）。

## 只读 launchd 巡检安全规范

`deploy/launchd/status.py` 为唯一推荐的只读 launchd 状态采集工具（用法：`python3 deploy/launchd/status.py <exact-label>`），核心安全原则是**禁止调用会暴露环境变量或命令行参数的 `launchctl print <job/domain>` 与 `launchctl list <label>`**，并在任何解析或命令异常时 fail-closed（[`deploy/launchd/status.py:53-88`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/status.py#L53-L88)）。

1. **输入与子进程隔离**：`inspect(label)` 先以正则 `^[A-Za-z0-9][A-Za-z0-9._-]{0,254}$` 校验单个精确 label（拒绝域前缀、选项标志或换行符，抛 `invalid_label`）。`run_metadata()` 仅调用 `/bin/launchctl`，传入受限环境 `{'PATH': '/usr/bin:/bin', 'LC_ALL': 'C'}` 与 5 秒超时（[`deploy/launchd/status.py:53-88`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/status.py#L53-L88)）。
2. **双命令只读采集**：
   - 调用 `/bin/launchctl list`（无 label 参数，仅输出 `PID / Status / Label` 三列），由 `job_status()` 校验表头、列数、PID（`-` 或正整数）与整型退出码，区分运行中、已加载未运行（`pid: null`）与未加载（`loaded_in_current_context: false`）；重复匹配或格式不符分别抛 `ambiguous_job_metadata`、`unrecognized_job_list`、`unrecognized_job_metadata`（[`deploy/launchd/status.py:15-51`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/status.py#L15-L51)）。
   - 调用 `/bin/launchctl print-disabled gui/<uid>`，由 `override_status()` 严格校验 `disabled services = { ... }` 块结构，将 `true`/`disabled` 归一为 `disabled`、`false`/`enabled` 归一为 `enabled`，未出现条目返回 `absent`（明确区别于 `enabled`），异常或重复项抛 `unrecognized_override_metadata` / `ambiguous_override_metadata`（[`deploy/launchd/status.py:15-51`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/status.py#L15-L51)）。
3. **错误脱敏与单元测试**：捕获 `OSError`/`SubprocessError`/`UnicodeError` 或非零返回码时仅输出 `{"status": "unknown", "error": "launchctl_unavailable" | "launchctl_query_failed"}` 并返回退出码 `1`，绝不透传子进程 `stdout`/`stderr`、`argv` 或异常详情（[`deploy/launchd/status.py:53-88`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/status.py#L53-L88)）。`deploy/launchd/test_status.py` 覆盖运行/停止/缺失状态区分、`absent` 覆盖语义、畸形/重复输出 fail-closed、哨兵字符串防泄露及非法 label 拦截（[`deploy/launchd/test_status.py:15-65`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/test_status.py#L15-L65)）。

## Native Files 隔离生命周期流程

`deploy/native-files/lifecycle.py` 管理独立 `files-only` 服务的完整运维闭环（`prepare` / `install` / `start` / `foreground` / `health` / `stop` / `rollback`）。

### 前置隔离校验

每次调用先执行路径与环境校验（[`deploy/native-files/lifecycle.py:63-116`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L63-L116)）：
- `safe_path()` 拒绝目标路径及任意祖先目录为 symlink（仅将 macOS `/tmp/` 前缀规范化为 `/private/tmp/`），并设置 `os.umask(0o077)`。
- `--root` 仅允许独立生产根 `~/Library/Application Support/CodeBridgeNativeFiles` 或 `/private/tmp/codebridge-native-files.*` 临时验收目录；已存在目录必须属主为当前用户且权限严格为 `0700`。
- 生产根执行 `prepare`/`install`/`start`/`foreground` 必须显式提供 `--authorize-production`；临时验收目录禁止 `install`，并派生带路径 SHA-256 前 12 位后缀的隔离标签 `io.github.edynasty.codebridged.native-files.acceptance-<hash>`。
- 构造最小隔离环境 `{HOME, PATH=/usr/bin:/bin:/usr/sbin:/sbin, TMPDIR}`；若存在可选 `ROOT/tunnel-client.yaml`，须校验其为当前用户 `0600` 常规文件，仅向本服务注入 `TUNNEL_CLIENT_CONFIG`（出口代理写在 YAML 的 `control_plane.http_proxy`，避免全局 `http_proxy` 劫持本地 MCP Unix socket）（[`deploy/native-files/lifecycle.py:13-43`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L13-L43)、[`deploy/native-files/lifecycle.py:63-116`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L63-L116)）。

### 有序运维步骤

1. **`prepare`（生成隔离配置，不安装不启动）**：唯一接受 `--binary` 及 Tunnel 参数的操作。校验 `--binary` 为 `.app` 之外的可执行文件且 `ROOT/launchd.plist` 尚不存在（防覆盖运行中或保留的发布）。默认 `-enable-tunnel=false`；若传入 `--enable-tunnel`，必须同时满足 `--confirm-new-tunnel-identity`、`--tunnel-id` 非空且不同于 `--legacy-tunnel-id`、`--tunnel-binary` 可执行、`--api-key-file` 严格等于 `ROOT/credentials/api-key` 且为当前用户 `0600` 常规文件且 `st_nlink == 1`（禁止硬链接）。随后以 `0700` 创建 `root`/`run`/`logs`，通过 `/usr/bin/env -i` 封装 `files-only` 参数并排他写入（`open("xb")`）`ROOT/launchd.plist`（[`deploy/native-files/lifecycle.py:118-163`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L118-L163)）。
2. **配置完整性重检（所有后续操作前置）**：`install`/`start`/`foreground`/`health`/`stop`/`rollback` 均重新加载 `ROOT/launchd.plist`，校验 `Label`、`/usr/bin/env -i` 环境前缀、`files-only` 子命令、5 项路径参数（`-data-dir`/`-run-dir`/`-runtime-db`/`-mcp-socket`/`-log-file`）唯一精确匹配、参数白名单、显式 `-enable-tunnel=true|false`；启用 Tunnel 时重验 key 文件属主/`0600`/非硬链接，关闭时禁止残留任何 Tunnel 引用（[`deploy/native-files/lifecycle.py:165-208`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L165-L208)）。
3. **`install`（可选，持久化跨登录）**：以排他写入（`xb`）将 `ROOT/launchd.plist` 复制到 `~/Library/LaunchAgents/<label>.plist`，不立即启动（[`deploy/native-files/lifecycle.py:210-254`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L210-L254)）。
4. **`start` 或 `foreground`（启动并就绪检查）**：
   - `start` 执行 `/bin/launchctl bootstrap gui/<uid> <ROOT/launchd.plist>`，并在 15 秒内轮询 `files status` 与 `ROOT/run/tunnel-token`，再调用 `codebridged probe ingress -socket ROOT/run/mcp.sock -token-file ROOT/run/tunnel-token -tool health -args '{}'` 确认就绪，期间不改动任何文件授权（[`deploy/native-files/lifecycle.py:210-254`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L210-L254)）。
   - `foreground` 排他创建 `ROOT/run/foreground.pid` 后以隔离 `env` 前台拉起 `daemon_argv`，转发 `SIGTERM`/`SIGINT` 并在退出后删除 pidfile（[`deploy/native-files/lifecycle.py:210-254`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L210-L254)）。
5. **`health`（健康与双端状态检查）**：经 `mcp.sock` 探测 `health` 工具，并分别通过 `files-control.sock` 查询 `remote_ai` 与 `local_mcp` 的 `files status`（[`deploy/native-files/lifecycle.py:210-254`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L210-L254)）。
6. **`stop` 与 `rollback`（先撤销后停机，fail-closed）**：
   - 先由 `revoke()` 经 `files-control.sock` 依次执行 `files revoke -caller remote_ai` 与 `files revoke -caller local_mcp`；任一步骤失败即中止并保持服务继续运行，供运维排查，绝不跳过撤销停机（[`deploy/native-files/lifecycle.py:210-254`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L210-L254)、[`deploy/native-files/lifecycle.py:255-286`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L255-L286)）。
   - 撤销成功后，若存在 `foreground.pid`，先经 `files status` 校验 `daemon_pid == pid` 防误杀再发 `SIGTERM`；否则执行 `/bin/launchctl bootout gui/<uid>/<label>`。随后在 15 秒内等待 `files-control.sock`、`mcp.sock` 与 `tunnel-token` 全部消失。
   - 仅 `rollback` 在已安装 plist 存在且字节与 `ROOT/launchd.plist` 完全一致时删除该 LaunchAgent（若被外部修改则拒绝删除），并保留全部用户文件、runtime/audit DB、日志与已准备配置。顶层异常处理仅输出 `ValueError` 文本或异常类名，绝不打印 `argv`、子进程输出或凭据（[`deploy/native-files/lifecycle.py:255-286`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L255-L286)）。
   - **运维语义边界**：`stop` 仅为瞬态停止（`bootout` 不会持久化禁用已安装登录任务）；`rollback` 仅为独立卸载，不得用于统一守护进程 Tunnel 迁移回滚（后者须保留自动加载目录外的 plist 快照与原始 `absent`/`false`/`true` 覆盖态）（[`deploy/native-files/lifecycle.py:13-43`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L13-L43)）。

## 离线 Tunnel 交接与回滚验证流程

`deploy/native-files/handoff_fixture.py` 用于离线验证旧 `files-only` 实例向新统一 `run` 守护进程移交同一 Tunnel ID 时的**零并发重叠**与**精确回滚**。它要求外部签名且位于 `.app` 之外的 `--binary` 与尚不存在的 `--evidence` 输出路径，在 `/private/tmp/cbh-*` 中创建无网络的本地模拟 `tunnel-child`，不触碰生产路径/凭据，也不执行真实控制面连接或登录/重启（[`deploy/native-files/handoff_fixture.py:50-89`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/handoff_fixture.py#L50-L89)）。

1. **模拟子进程重叠检测**：`tunnel-child` 校验 `--control-plane.tunnel-id` 等于 `FIXTURE_ID`，通过 `fcntl.flock` 锁定 `ledger.lock` 并检查 `clients.json` 中历史 PID 是否仍存活；若发现任何并发存活实例即写入 `overlap` 标记文件（[`deploy/native-files/handoff_fixture.py:50-89`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/handoff_fixture.py#L50-L89)）。
2. **三覆盖态初始化**：针对 `absent`、`false`、`true` 三种初始 `print-disabled` 覆盖态循环执行：为每次用例生成两个唯一标签 `com.codebridge.handoff-fixture.<uuid>`，分别构造 `old`（`files-only` + `-enable-tunnel=true`）与 `new`（`run` + `-host-socket`）的 `/usr/bin/env -i` plist，将 `old` 排他安装至 `~/Library/LaunchAgents/<old>.plist` 并按目标态调用 `launchctl enable`/`disable`；对 `absent` 与 `false` 态先 bootstrap `old` 并等待 `old.child` 与 `files-control.sock` 就绪（[`deploy/native-files/handoff_fixture.py:91-158`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/handoff_fixture.py#L91-L158)）。
3. **隔离旧 plist 与确认双进程退出**：将已安装 `old` plist 原子重命名至自动加载目录外的 `rollback.plist`（保证 `absent` 态不产生多余覆盖项）；对非 `absent` 态执行 `launchctl disable`；对运行中的 `old` 先撤销 `remote_ai`/`local_mcp` 再 `bootout`，等待守护进程与 `tunnel-child` 均退出（`not alive`），断言 `launchctl print` 返回非零且非 `absent` 态重新 bootstrap 隔离 plist 失败（[`deploy/native-files/handoff_fixture.py:91-158`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/handoff_fixture.py#L91-L158)）。
4. **启动新实例与精确回滚**：bootstrap `new` 并等待 `new.child` 与 `files-control.sock` 就绪，断言不存在 `overlap`；随后撤销 `new` 双端授权、`bootout` 并等待退出。若初始态为 `false` 则 `launchctl enable` 恢复覆盖态，将 `rollback.plist` 重命名回原路径并断言覆盖态、文件字节与 `(st_mode, st_uid, st_gid)` 完全一致；对非 `true` 态再 bootstrap 一次 `old` 验证可恢复运行后 `bootout`，全程确认无 `overlap`（[`deploy/native-files/handoff_fixture.py:159-207`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/handoff_fixture.py#L159-L207)）。
5. **收尾与证据落盘**：`finally` 块统一 `bootout` 全部临时服务、删除临时安装 plist（不重置用户域覆盖表），PASS 时清理临时根目录、FAIL 时保留 `private_failure_root` 供排障，并以排他模式（`open('x')`）输出包含 `binary_sha256` 与各用例结果的 JSON 证据文件（[`deploy/native-files/handoff_fixture.py:159-207`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/handoff_fixture.py#L159-L207)）。
