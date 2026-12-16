# 部署配置、插件打包与运维工具

> 汇总 CodeBridge 的生产部署、Agent Plugin（V1/V2）打包校验、隔离 Native Files 与 P27 资格验证、陈旧应用清理以及 GitHub Actions CI/发布流水线；在修改 LaunchAgent、Docker/Caddy/systemd 自托管配置、插件清单或 macOS 打包发布流程前应先阅读本条目。

## 总体分发与运维拓扑

CodeBridge 的交付覆盖三类工作流：一是面向 macOS 本地 V2 `codebridged` 与 `CodeBridge.app` 的 LaunchAgent、独立 Native Files 及 P27 签名资格验证；二是面向自托管 Manager/Client 栈的 Docker Compose、Caddy 与 systemd 配置；三是面向 ChatGPT 与 Codex 的 Agent Plugin 打包校验，以及 `tools/appcleanup` 运维清理与 GitHub Actions 自动化发布。

```mermaid
flowchart LR
  subgraph SRC["源码与部署模板"]
    PLG["deploy/agent-plugin-v2 & agent-plugin"]
    LD["deploy/launchd & native-files & p27"]
    SH["deploy/compose*.yml & Caddyfile & systemd"]
  end

  subgraph TOOLS["打包、验证与运维工具"]
    PACK["tools/pluginpack (buildFiles / writeZip)"]
    VFY["verify-plugin.sh (静态 + 可选 OAuth/MCP)"]
    BUILD["build-app.sh (Swift + codesign)"]
    CLEAN["tools/appcleanup (inspect / quarantine / restore / purge)"]
    STAT["deploy/launchd/status.py (只读巡检)"]
  end

  subgraph CI["GitHub Actions 流水线"]
    CIW[".github/workflows/ci.yml"]
    REL[".github/workflows/release.yml"]
  end

  PLG --> PACK --> VFY
  PLG --> REL
  LD --> STAT
  BUILD --> REL
  PACK --> CIW
  CIW --> REL
  CLEAN --> LD
```

## 1. macOS LaunchAgent 模板与只读状态巡检

1. **外部守护进程验收模板**：[`deploy/launchd/io.github.edynasty.codebridged.plist.example:3-62`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridged.plist.example#L3-L62) 定义仅用于验收/开发的独立 `io.github.edynasty.codebridged` LaunchAgent（生产使用独立评审的 `com.codebridge.daemon` 配置，且不可与本示例同时加载以免 Unix socket 冲突）。`__CODEBRIDGED_PATH__` 必须位于所有 `.app` 包外部，以 `codebridged run` 启动，配置 `RunAtLoad=true`、`KeepAlive.SuccessfulExit=false`、`ProcessType=Interactive` 与 `ThrottleInterval=10`；守护进程仅监听本地 Unix socket（无 TCP 监听），且要求同时配置 `-app-team-id` 与 `-app-bundle-id`，否则 app 角色连接会被以 `-32010` 拒绝。
2. **独立 Native Files 与 V1 Client 模板**：
   - [`deploy/launchd/io.github.edynasty.codebridged.native-files.plist.example:3-69`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridged.native-files.plist.example#L3-L69) 定义无 Host IPC 监听的独立 `files-only` 模板（标签 `io.github.edynasty.codebridged.native-files`），通过 `/usr/bin/env -i` 清洗继承环境，显式绑定 `~/Library/Application Support/CodeBridgeNativeFiles` 下的 `data-dir`、`run-dir`、`runtime.db`、`mcp.sock` 与日志路径，并默认 `-enable-tunnel=false`。
   - [`deploy/launchd/io.github.edynasty.codebridge-client.plist.example:3-28`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridge-client.plist.example#L3-L28) 为历史 V1 客户端 LaunchAgent 模板（标签 `io.github.edynasty.codebridge-client`，`ProcessType=Background`）。
3. **只读状态巡检（防凭据泄露）**：[`deploy/launchd/status.py:15-88`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/status.py#L15-L88) 提供无副作用的 `launchd` 查询脚本 `inspect(label)`。流程为：校验标签正则后，通过 `run_metadata(['list'])` 调用 `/bin/launchctl list` 并由 `job_status` 解析 `PID / Status / Label`；再通过 `run_metadata(['print-disabled', 'gui/<uid>'])` 由 `override_status` 解析启用/禁用覆盖项，输出 JSON。脚本明确禁止调用 `launchctl list <label>` 或 `launchctl print <job/domain>`，并屏蔽子进程 `stdout/stderr`，防止泄露继承环境变量中的凭据；异常统一映射为 `invalid_label`、`launchctl_unavailable`、`launchctl_query_failed`、`unrecognized_job_list`、`ambiguous_job_metadata`、`unrecognized_override_metadata` 等错误码。

## 2. 自托管部署（Docker Compose / Caddy / systemd）

1. **独立 Manager 容器**：[`deploy/compose.yml:1-28`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.yml#L1-L28) 使用 Manager Dockerfile 构建 `manager` 服务，监听 `:8080`，将状态与审计日志持久化到 `codebridge-data` 卷（`/data/auth.json`、`/data/audit.jsonl`），通过环境变量配置 `CODEBRIDGE_ADMIN_TOKEN`、并发/请求体限额（`CODEBRIDGE_MAX_INFLIGHT_PER_DEVICE`、`CODEBRIDGE_MAX_MCP_INFLIGHT`、`CODEBRIDGE_MAX_MCP_REQUEST_BYTES`）以及 OAuth/MCP 参数。
2. **Caddy 反向代理与 TLS/gRPC 分流**：[`deploy/compose.caddy.yml:1-46`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.caddy.yml#L1-L46) 组合 `manager` 与 `caddy:2.10-alpine`，将 `manager` 的 `8080` 仅绑定宿主机回环 `127.0.0.1:8080:8080`，公网流量统一走 Caddy 的 `80`/`443`（含 UDP）。`deploy/Caddyfile:1-22` 执行三步路由与加固：
   - 对 `/admin` 与 `/admin/*` 直接返回 `404`，防止管理接口暴露到公网；
   - 匹配 `@grpc protocol grpc` 的设备代理流，终止 TLS/HTTP2 后反代至 `h2c://manager:8081`；
   - 其余 MCP、OAuth 元数据、插件资源与健康检查流量反代至 `manager:8080`，同时移除 `Server` 响应头并附加 `X-Content-Type-Options: nosniff` 与 `Referrer-Policy: no-referrer`。
3. **本地端到端预览与容器入口种子化**：[`deploy/compose.client.yml:49-121`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.client.yml#L49-L121) 在同一 Compose 网络中编排本地 `manager` 与 `client`（含 `CODEBRIDGE_MCP_DB`、`CODEBRIDGE_UI_ADDR` 仅回环暴露及 `extra_hosts` 的 `host.docker.internal:host-gateway`）。[`deploy/client-entrypoint.sh:10-51`](https://github.com/edynasty/codebridge/blob/main/deploy/client-entrypoint.sh#L10-L51) 在启动 `codebridge-client` 前执行一次性隔离种子化：
   - 从只读挂载 `/omp-seed` 复制 `models.yml`、`config.yml`、`agent.db` 到 `PI_CODING_AGENT_DIR`（默认 `/state/omp`），并将 `models.yml` 中的 `localhost`/`127.0.0.1` 重写为 `host.docker.internal`；
   - 仅从 `/opencode-seed/auth.json` 与 `/codex-seed/auth.json` 复制 `auth.json`（权限 `0600`）到 `CODEBRIDGE_OPENCODE_DATA_HOME/opencode` 与 `CODEX_HOME`，不导入宿主机插件、数据库或 `config.toml`；
   - 最后执行 `exec codebridge-client "$@"`。
4. **Linux systemd 用户服务**：[`deploy/systemd/codebridge-client.service:1-15`](https://github.com/edynasty/codebridge/blob/main/deploy/systemd/codebridge-client.service#L1-L15) 在 `network-online.target` 后以 `Type=simple` 启动 `%h/.local/bin/codebridge-client`，配置 `Restart=on-failure`、`RestartSec=5`，并启用 `NoNewPrivileges=true` 与 `PrivateTmp=true`。

## 3. Native Files 隔离发布与 P27 资格脚本

### 独立 Native Files 生命周期（`deploy/native-files/lifecycle.py`）

1. **前置校验与配置准备（`prepare`）**：[`deploy/native-files/lifecycle.py:85-163`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L85-L163) 通过 `safe_path` 拒绝任何符号链接，限制 `--root` 只能是独立生产目录 `~/Library/Application Support/CodeBridgeNativeFiles`（需显式 `--authorize-production`）或 `/private/tmp/codebridge-native-files.*` 临时验收目录（禁止 `install`），且目录属主必须为当前用户、权限 `0700`。`prepare` 要求 `--binary` 位于所有 `.app` 外部；Tunnel 默认关闭，仅当显式提供 `--enable-tunnel`、`--confirm-new-tunnel-identity`、互异的 `--tunnel-id`/`--legacy-tunnel-id`、`--tunnel-binary` 以及属主当前用户、`0600` 且非硬链接的 `ROOT/credentials/api-key` 时启用（若存在 `0600` 的 `ROOT/tunnel-client.yaml`，仅向该服务注入 `TUNNEL_CLIENT_CONFIG`）。最终以 `env -i` 写出不可覆写的 `ROOT/launchd.plist`。
2. **安装、启动、巡检与失败关闭回滚**：[`deploy/native-files/lifecycle.py:213-278`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L213-L278) 在每次非 `prepare` 操作前重新校验已生成的 `launchd.plist` 标志与权限，再按操作执行：
   - `install` 复制配置到 `~/Library/LaunchAgents/<label>.plist`（不自动启动）；`start` 执行 `launchctl bootstrap` 并在 15 秒内轮询 `files status` 与 `probe ingress`（`health` 工具）；`foreground` 前台拉起并记录 `run/foreground.pid`；`health` 同时探活 `mcp.sock` 与 `remote_ai`/`local_mcp` 两个 caller 状态；
   - `stop` 与 `rollback` 采用 fail-closed 顺序：先通过 `files-control.sock` 同时撤销 `remote_ai` 与 `local_mcp` 授权（撤销失败则保留进程运行供排查），再终止前台进程（核对 `daemon_pid`）或 `launchctl bootout`，等待 socket 与 `tunnel-token` 清理完毕；`rollback` 仅在已安装 plist 字节与 `ROOT/launchd.plist` 完全一致时才删除 LaunchAgent，保留用户数据与数据库。

### P27 签名资格验证脚本（`deploy/p27/`）

1. **本地内存/凭据资格构建**：[`deploy/p27/build-local-qualification.sh:1-42`](https://github.com/edynasty/codebridge/blob/main/deploy/p27/build-local-qualification.sh#L1-L42) 在 `umask 077` 下创建 `/private/tmp/cbp27-build.*`（`0700`），用 `xcrun swiftc` 编译 `CodeBridgeIPC` 与 `SignedCredentialQualificationFixture.swift` 为 `p27-signed-credentials`，用 `go test -c` 生成 `p27-daemon.test`，分别以 `com.codebridge.app` 与 `com.codebridge.daemon` 执行 hardened runtime 签名并严格验证。
2. **系统资格包构建与执行**：[`deploy/p27/build-system-qualification.sh:1-51`](https://github.com/edynasty/codebridge/blob/main/deploy/p27/build-system-qualification.sh#L1-L51) 在 `/private/tmp/cbp27-system-build.*` 组装验收专用 `P27Qualification.app`（启用 `-D P27_SYSTEM_QUALIFICATION` 与 `-tags p27qualification` 构建 `./cmd/p27qualification`，可选独立 `--foreign-sign-identity`/`--foreign-team-id` 签发 `com.codebridge.p27.identity-helper` 以验证跨 Team Keychain 隔离）。[`deploy/p27/run-system-qualification.sh:1-17`](https://github.com/edynasty/codebridge/blob/main/deploy/p27/run-system-qualification.sh#L1-L17) 仅接受 `/private/tmp/cbp27-system-build.*/P27Qualification.app` 路径，经 `codesign --verify --strict` 校验后在 `env -i PATH=/usr/bin:/bin` 洁净环境下运行 `--preflight`、`--run`（`memory` 或 `keychain`）或 `--cleanup-owned-root`。

## 4. V1/V2 Agent Plugin 清单、多技能包与打包校验

### V1 与 V2 插件结构及多客户端发现链

1. **身份与链路区分**：[`deploy/agent-plugin-v2/README.md:6-75`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/README.md#L6-L75) 明确区分历史 V1 绑定（`asdk_app_6ab63d167fbc819180d2386919fa3370`）与当前已安装的 V2 绑定（`asdk_app_6acecc3b5d488191912cbdf8414eacf2`，目标版本 `1.0.16`）。已验证的 V2 线上路由为 `ChatGPT -> OpenAI Secure MCP Tunnel -> tunnel-client -> 本地认证 UDS -> codebridged`（`health` 报告 `caller_class=remote_ai`）；清单中的 `https://cb.edynasty.asia/mcp` 仅用于兼容打包，不代表第三方直连可抵达 V2。另 [`deploy/agent-plugin/README.md:1-61`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L61) 与 [`deploy/agent-plugin/plugin.json:1-44`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/plugin.json#L1-L44) 记录原目录（`dev-6ab63d167fbc819180d2386919fa3370`，仅含 V1 时代三技能 `codebridge-ops`/`codebridge-write`/`codebridge-subagent`）的 V2 统一候选说明与 ChatGPT/Codex/Portable 三路发现差异。
2. **五份核心清单职责**（均以目录内源文件为单一真相源）：
   - [`deploy/agent-plugin-v2/plugin.json:1-45`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/plugin.json#L1-L45)：Portable Agent Plugins 主清单，定义 `name`、`version`、`extensions.com.openai.interface`、`apps: "./.app.json"` 与 `onboardingSkill: "./skills/codebridge-setup/SKILL.md"`（不设置 `requires_local_executor: true`，以支持 Web/Desktop/Mobile）；
   - [`deploy/agent-plugin-v2/.codex-plugin/plugin.json:1-48`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/.codex-plugin/plugin.json#L1-L48)：Codex 兼容清单，显式绑定 `skills: "./skills/"`、`apps: "./.app.json"`、`mcpServers: "./.mcp.json"`；
   - [`deploy/agent-plugin-v2/mcp.json:1-9`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/mcp.json#L1-L9) 与 [`deploy/agent-plugin-v2/.mcp.json:1-8`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/.mcp.json#L1-L8)：分别保留 `type: "streamable-http"`（Portable 规范）与 `type: "http"`（Codex 规范）；
   - [`deploy/agent-plugin-v2/.app.json:1-8`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/.app.json#L1-L8)：映射 `apps.<pluginName>.id` 并保持 `required: false`，使无连接器时技能仍可用。
3. **V2 七技能包**：[`deploy/agent-plugin-v2/README.md:6-75`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/README.md#L6-L75) 与 [`deploy/agent-plugin-v2/scripts/verify-plugin.sh:27-102`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/scripts/verify-plugin.sh#L27-L102) 规定 V2 精确包含 7 个技能（每个含 `SKILL.md` 与 `agents/openai.yaml`）：`codebridge-setup`（健康检查与项目发现）、`codebridge-projects`（项目注册与会话）、`codebridge-code`（`batch_search`/`quick_outline`/`read_batch`/`apply_edits`/`run_checks` 批处理代码读写检查）、`codebridge-agent`（策略声明：默认禁用本地长耗时代理工具，需 `-enable-agent-tools` 或 `CODEBRIDGE_ENABLE_AGENT_TOOLS=1` 显式开启）、`codebridge-browser`（托管浏览器）、`codebridge-desktop`（显示器发现、Computer 会话与预览）及 `codebridge-messaging`（`host.message` 与 `message_post`/`message_get`）。

### `tools/pluginpack` 打包与 `verify-plugin.sh` 校验流程

1. **参数解析与校验**：[`tools/pluginpack/main.go:49-107`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L49-L107) 接收 `--mcp-url`、`--app-id`、`--out`、`--version`（缺省继承源 `plugin.json` 版本）与 `--package-dir`（默认 `deploy/agent-plugin`）。[`tools/pluginpack/main.go:260-291`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L260-L291) 中 `validateMCPURL` 强制 `https` 且以 `/mcp` 结尾、禁止凭据/查询串/片段；`normalizeAppID` 自动剥离 `plugin_asdk_app_` 前缀并按 `appIDPattern` 校验 `asdk_app_`、`connector_` 或 `templated_apps_` 前缀；`pluginIdentity` 强制 `plugin.json` 与 `.codex-plugin/plugin.json` 的 `name` 一致。
2. **增量覆写与确定性输出**：[`tools/pluginpack/main.go:139-202`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L139-L202) 仅重写 5 个 `manifests` 文件，其余资源与技能原样拷贝（跳过 `.DS_Store`）：仅替换两个 MCP 清单的 `mcpServers.codebridge.url`（保持各自 `type` 不变），同步两个 `plugin.json` 的 `version`；若未传 `--app-id`，删除 `apps` 引用且不写出 `.app.json`。[`tools/pluginpack/main.go:301-360`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L301-L360) 的 `writeFiles`/`writeZip` 按 `zipOrder` 将 5 份清单排在归档最前，其余文件按字典序写入，生成确定性 ZIP 或目录。`Makefile:45-118` 封装 `make plugin`、`plugin-web`、`plugin-v1`、`plugin-v2`（其中 `plugin-v1`/`plugin-v2` 会校验 `APP_ID` 必须匹配对应环境的注册 ID）。
3. **静态与可选在线验收**：`make verify-plugin-v2`（`Makefile:45-118`）先运行 `go test ./tools/pluginpack`，再调用 `deploy/agent-plugin-v2/scripts/verify-plugin.sh`:
   - 静态阶段（[`deploy/agent-plugin-v2/scripts/verify-plugin.sh:27-102`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/scripts/verify-plugin.sh#L27-L102)）：支持直接校验源码目录或解压 `.zip`，验证 5 份 JSON 语法、双传输协议、非占位符连接器 ID、`required=false`、`onboardingSkill` 与无 `requires_local_executor=true`、精确 7 个技能及 `openai.yaml` 接口元数据、双清单版本号一致。
   - 在线阶段（[`deploy/agent-plugin-v2/scripts/verify-plugin.sh:104-179`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/scripts/verify-plugin.sh#L104-L179)）：仅在提供管理员密码（参数或 `CODEBRIDGE_AS_ADMIN_PASSWORD`）时执行，跑通 OAuth DCR (`/register`) -> `/authorize` -> PKCE `/token` -> MCP `initialize` -> `tools/list`，断言全部 V2 工具必填入参、默认禁用的 6 个 agent 工具未暴露、4 个本机消息工具未暴露、6 个审批/预览回调工具 `_meta.ui.visibility` 仅为 `["app"]` 而 `preview_view` 为 `["model", "app"]`。

## 5. `tools/appcleanup` 陈旧应用安全清理工作流

`tools/appcleanup` 用于在绝不触碰正式 `/Applications/CodeBridge.app` 的前提下安全隔离、恢复或彻底删除陈旧临时 `.app` 包，提供 `inspect`、`quarantine`、`restore`、`purge` 四个子命令（[`tools/appcleanup/main.go:511-590`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L511-L590)），并通过 `Makefile:45-118` 的 `apps-status`（只读）与 `apps-cleanup APPLY=1` 触发。

1. **候选路径与批次名白名单校验**：[`tools/appcleanup/main.go:140-204`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L140-L204) 的 `resolveCandidate` 与 `allowedCandidateName` 强制每个 `--candidate` 必须是 `--root`（默认 `/Applications`）的直接子项、非符号链接、非受保护的 `CodeBridge.app`，且文件名必须匹配 `.CodeBridge*.app` 或 `.CodeBridge.app.previous`（后者须显式加 `--allow-rollback`）；`resolveBatch` 要求批次目录位于 `--quarantine-root`（默认 `~/Library/Caches/com.codebridge.app/app-cleanup`）下一级且匹配 `YYYYMMDDTHHMMSSZ-<pid>`。
2. **只读探查（进程与引用扫描）**：[`tools/appcleanup/main.go:206-255`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L206-L255) 的 `inspect` 读取目录体积与 `Info.plist` 的 `CFBundleIdentifier`/`CFBundleShortVersionString`/`CFBundleVersion`，调用 `runningPIDs`（执行 `ps -axo pid=,command=`）检查是否有进程从候选包路径运行；[`tools/appcleanup/main.go:257-308`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L257-L308) 的 `references` 递归扫描 `--reference-root`（默认 `~/Library/LaunchAgents`，跳过大于 `2 MiB` 的文件与 `--ignore-reference`）中是否包含候选完整路径或基名。
3. **事务式隔离与自动回滚（`quarantine`）**：[`tools/appcleanup/main.go:310-390`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L310-L390) 在移动前逐一检查所有现存候选包均未运行、无外部引用，且通过 `requireFormalApp` 确认正式 `CodeBridge.app` 完好；`--dry-run` 仅输出检查结果。正式执行时创建 `0700` 批次目录并逐个 `rename`，再次复核 `requireFormalApp` 后写入 `0600` 权限的 `.codebridge-app-cleanup.json` 清单；任意一步失败立即按逆序将已移动包 `rename` 回原位。
4. **恢复与彻底清除（`restore` / `purge`）**：[`tools/appcleanup/main.go:405-463`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L405-L463) 中 `restore` 读取批次清单，核对 `Root`、逐项重新校验目标名与源文件存在且目标不存在（拒绝覆盖），再迁回并清理空批次目录（中途失败会尝试将已恢复项重新移回隔离区）；`purge` 强制要求批次内存在非目录的 `.codebridge-app-cleanup.json` 清单，否则拒绝删除。

## 6. macOS 应用构建、CI 门禁与发布流水线

### macOS 应用装配与代码签名（`desktop/macos/Building/build-app.sh`）

1. **签名身份预检与构建**：[`desktop/macos/Building/build-app.sh:90-166`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L90-L166) 调用 `security find-identity -v -p codesigning` 检查证书；正式签名模式拒绝 ad-hoc (`-`) 与非 `com.codebridge.app` 的 Bundle ID，先对 `/usr/bin/true` 副本试签并用 `codesign --verify --strict --test-requirement '=anchor apple generic'` 提取实际 `TeamIdentifier`（与 `--team-id` 不一致即中止）。随后执行 `swift build` 组装 `CodeBridge` 与 `codebridge-probe`，按 `--daemon` 参数将 `codebridged` 放入 `Contents/Resources/DaemonPayload/codebridged`（作为安装源而非包内 launch job），并复制 `en.lproj` / `zh-Hans.lproj` 本地化资源。
2. **元数据注入与由内向外签名**：[`desktop/macos/Building/build-app.sh:185-246`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Building/build-app.sh#L185-L246) 渲染 `Info.plist.in`、写入 `CodeBridgePhase0Debug` 与可选图标后执行 `plutil -lint`。签名模式下依次对 `codebridge-probe`（`com.codebridge.probe`）、嵌入式 `codebridged`（`com.codebridge.daemon`）和主应用（`com.codebridge.app`）执行 `codesign --force --options runtime --timestamp`，再逐项通过 `--verify --deep --strict` 验证 Apple 锚点、标识与 `subject.OU`；使用 `--unsigned-dev` 时写入 `UNSIGNED-DEV-BUILD.txt` 警示文件并跳过签名，不可作为 TCC 或 LaunchAgent 证据。

### GitHub Actions 持续集成（`.github/workflows/ci.yml`）

在每次 `push` 与 `pull_request` 上并行运行 5 个 `ubuntu-latest`（Go `1.26.x`）作业：
1. **核心门禁、竞态、静态分析与密钥扫描**（[`.github/workflows/ci.yml:8-54`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L8-L54)）：
   - `test`：执行 `make ci`（`Makefile:45-118`：依次运行 `fmt-check`、清除全部宿主机 fixture 环境变量后的 `go test ./... -count=1`、`go vet`、`go build ./...`、`make build` 及 `tools/pluginpack` 冒烟打包）；
   - `race`：执行 `make test-race`（`CGO_ENABLED=1 go test -race ./... -count=1`，同样剥离宿主机 fixture 环境变量）；
   - `analysis`：运行固定版本的 `govulncheck@v1.9.0` 与 `staticcheck@v0.8.2`；
   - `secrets`：全量拉取历史后下载经 SHA-256 校验的 Gitleaks `8.30.1`，运行 `make secrets`（`--ignore-gitleaks-allow --redact=100`）。
2. **跨平台构建验证**（[`.github/workflows/ci.yml:55-88`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L55-L88)）：`cross-build` 以 `CGO_ENABLED=0` 在 `darwin`/`linux`（`amd64`/`arm64`）与 `windows/amd64` 矩阵上交叉编译 `codebridge-client`、`codebridge-manager` 与 `codebridge-doctor`。

### GitHub Actions 发布流水线（`.github/workflows/release.yml`）

推送 `v*` 标签后触发三阶段发布（需 `contents: write` 权限）：
1. **V1 跨平台归档（`build-v1-cross`）**：[`.github/workflows/release.yml:12-87`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L12-L87) 在 `ubuntu-latest` 运行 `make fmt-check`、`go test`、`go vet`，注入 `-ldflags="-s -w -X main.version=${GITHUB_REF_NAME}"` 编译 5 个平台的 `client`/`manager`/`doctor`，打包为 `.tar.gz`（Windows 为 `.zip`）并上传制品 `release-assets-v1`。
2. **macOS V2 守护进程、应用与插件源包（`build-macos-v2`）**：
   - [`.github/workflows/release.yml:88-167`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L88-L167) 在 `macos-latest` 执行 `swift test --package-path desktop/macos`，以 `CGO_ENABLED=1` 编译 `darwin/arm64` 与 `darwin/amd64` 两个 `codebridged` 归档，并将宿主机架构版本拷贝至 `bin/codebridged`。若配置了 `MACOS_CERT_P12_BASE64`、`MACOS_CERT_PASSWORD` 与 `MACOS_SIGN_IDENTITY`，则创建临时 Keychain 导入证书（带 `EXIT` 清理 trap）并调用 `build-app.sh` 正式签名。
   - [`.github/workflows/release.yml:168-218`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L168-L218) 签名路径下使用 `hdiutil` 生成 `CodeBridge_${VERSION}_darwin_${ARCH_TAG}.dmg`，若同时配置了 `APPLE_NOTARY_*` 密钥则提交 `xcrun notarytool submit --wait` 并执行 `xcrun stapler staple`；未配置签名密钥时回退为 `build-app.sh --unsigned-dev` 并打成 `_unsigned-dev.zip`。最后将 `deploy/agent-plugin-v2` 打包为 `codebridge-plugin-v2-source_${VERSION}.zip` 并上传 `release-assets-macos-v2`。
3. **聚合校验与发布（`publish`）**：[`.github/workflows/release.yml:219-251`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L219-L251) 在 `ubuntu-latest` 汇聚 V1 与 macOS V2 全部制品，生成 `SHA256SUMS`，并执行 `gh release create "${GITHUB_REF_NAME}" release-dist/* --verify-tag --generate-notes` 创建 GitHub Release。
