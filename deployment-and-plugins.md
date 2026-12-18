# 部署配置、插件打包与运维工具

> 汇总 CodeBridge 的生产部署、Agent Plugin（V1/V2）打包校验、隔离 Native Files 与 P27 资格验证、陈旧应用清理以及 GitHub Actions CI/发布流水线；在修改 LaunchAgent、Docker/Caddy/systemd 自托管配置、插件清单或 macOS 打包发布流程前应先阅读本条目。

## 总体分发与运维拓扑

CodeBridge 的交付覆盖三类工作流：一是面向 macOS 本地 V2 `codebridged` 与 `CodeBridge.app` 的 LaunchAgent、独立 Native Files 及 P27 签名资格验证；二是面向自托管 Manager/Client 栈与通用多机 Hub 的 Docker Compose、Caddy、systemd、Windows 计划任务及 Cloudflare Tunnel 配置；三是面向 ChatGPT、Codex 与 Gemini/Muse 的 Agent Plugin/Skills 打包校验、`tools/appcleanup` 清理与 GitHub Actions 发布流水线。

```mermaid
flowchart LR
  subgraph SRC["源码与部署模板"]
    PLG["deploy/agent-plugin-v2 (embed.FS) & agent-plugin"]
    LD["deploy/launchd & native-files & p27"]
    SH["Compose / Caddyfile / systemd"]
    HUB["deploy/hub (Compose / Linux / Windows / CF)"]
  end

  subgraph TOOLS["打包、验证与运维工具"]
    PACK["tools/pluginpack -> internal/pluginpkg"]
    VFY["verify-plugin.sh (静态 + 可选 OAuth/MCP)"]
    BUILD["build-app.sh (desktop/macos/Building)"]
    CLEAN["tools/appcleanup"]
    STAT["status.py & handoff_fixture.py"]
  end

  subgraph CI["GitHub Actions"]
    CIW["ci.yml"]
    REL["release.yml"]
  end

  PLG --> PACK --> VFY
  PLG --> REL
  LD --> STAT
  BUILD --> REL
  PACK --> CIW
  CIW --> REL
  CLEAN --> LD
  HUB --> SH
```

## 1. macOS LaunchAgent 模板与只读状态巡检

1. **外部守护进程验收模板**：[`deploy/launchd/io.github.edynasty.codebridged.plist.example:3-62`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridged.plist.example#L3-L62) 定义仅用于验收/开发的独立 `io.github.edynasty.codebridged` LaunchAgent（不可与生产 `com.codebridge.daemon` 同时加载以免 Unix socket 冲突）。`__CODEBRIDGED_PATH__` 须位于 `.app` 包外部，以 `codebridged run` 启动，配置 `RunAtLoad=true`、`KeepAlive.SuccessfulExit=false`、`ProcessType=Interactive` 与 `ThrottleInterval=10`，仅监听本地 Unix socket，且须同时设置 `-app-team-id` 与 `-app-bundle-id`（否则 app 角色连接会被以 `-32010` 拒绝）。
2. **独立 Native Files 与 V1 Client 模板**：[`deploy/launchd/io.github.edynasty.codebridged.native-files.plist.example:3-69`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/io.github.edynasty.codebridged.native-files.plist.example#L3-L69) 定义无 Host IPC 监听的 `files-only` 模板（`io.github.edynasty.codebridged.native-files`），通过 `/usr/bin/env -i` 清洗环境，绑定 `~/Library/Application Support/CodeBridgeNativeFiles` 下的 `data-dir`/`run-dir`/`runtime.db`/`mcp.sock` 与日志，默认 `-enable-tunnel=false`；另有历史 V1 客户端模板 `io.github.edynasty.codebridge-client.plist.example`（`ProcessType=Background`）。
3. **只读状态巡检（防凭据泄露）**：[`deploy/launchd/status.py:15-88`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/status.py#L15-L88) 提供无副作用查询 `inspect(label)`：校验标签正则后，仅调用 `/bin/launchctl list`（解析 `PID / Status / Label`）与 `print-disabled gui/<uid>`（解析覆盖项）并输出 JSON，禁止调用 `launchctl list <label>` 或 `launchctl print <job/domain>` 且屏蔽子进程 `stdout/stderr`；异常映射为 `invalid_label`、`launchctl_unavailable`、`launchctl_query_failed`、`unrecognized_job_list`、`ambiguous_job_metadata`、`unrecognized_override_metadata`（由 `test_status.py` 校验三态、精确匹配、失败关闭、不回显子进程输出与非法标签拒绝）。
4. **生产评审配置（未安装）**：
   - [`deploy/launchd/production-review-20261014/A-exit.plist:4-62`](https://github.com/edynasty/codebridge/blob/main/deploy/launchd/production-review-20261014/A-exit.plist#L4-L62) 定义 `com.codebridge.daemon`（`ThrottleInterval=5`），注入 `CODEBRIDGE_APP_BUNDLE_ID`/`TEAM_ID`、隧道二进制、控制面 API Key 文件、Tunnel ID 与 Token 配置，默认 `-tunnel=false` 并传 `--control-plane.http-proxy`。同目录 `B.plist` 为互斥候选（`-tunnel=true`，切至 Native Files 隧道标识与 `TUNNEL_CLIENT_CONFIG`）；`offline-validation.json` 记录两者经 `plutil -lint` 与 `codebridged tunnel doctor -exec=false` 校验通过及 `0600` key 文件检查；`redacted-diff-report.md` 提示 `DaemonInstaller.swift` 会覆盖自定义 plist 且默认开隧道，启用 `B` 前须先持久移除旧 Native Files plist，并记录 `com.sangfor.eaio.service.plist` 因权限标记为 `BLOCKED`。
   - 2026-10-17 P20 激活评审（`REVIEWED_NOT_INSTALLED`，`production_activation_authorized: false`）：`P20-activation.plist` 在 `B.plist` 基线上仅新增 `PATH`（供定位 `bun`）和 16 个受控浏览器/代理参数（`-agent-browser-*`、`-agent-omp-binary`、`-browser-*`）；`activation-assets.json` 锁定 `@oh-my-pi/pi-coding-agent` `18.10.0`、`bun` `1.3.14` 与 `CodeBridge Chromium.app`（`fallback: false`）及 6 项停机条件；`offline-validation.json` 核验 `production_mutation: false`。

## 2. 自托管部署（Docker Compose / Caddy / systemd / Hub）

1. **Manager 与 Caddy 反代**：`compose.yml` 单独运行监听 `:8080` 的 `manager`（持久化 `codebridge-data` 卷至 `/data/auth.json`、`/data/audit.jsonl`，配置 `CODEBRIDGE_ADMIN_TOKEN`、并发/请求体限额与 OAuth/MCP 参数）。[`deploy/compose.caddy.yml:1-46`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.caddy.yml#L1-L46) 组合 `manager`（`127.0.0.1:8080:8080` 仅回环暴露）与 `caddy:2.10-alpine`（公网 `80`/`443` 含 UDP）；`deploy/Caddyfile:1-22` 对 `/admin` 与 `/admin/*` 返回 `404`，将 `@grpc protocol grpc` 反代至 `h2c://manager:8081`，其余流量反代至 `manager:8080` 并移除 `Server` 头、附加 `X-Content-Type-Options: nosniff` 与 `Referrer-Policy: no-referrer`。
2. **本地预览栈与容器种子化**：`compose.client.yml` 与 [`deploy/local-preview.sh:1-186`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L1-L186) 支持 `up`/`down`/`status`/`logs`（默认端口 `8180`/`8190`）：`ensure_env` 生成 `0600` `.env`（随机 `CODEBRIDGE_ADMIN_TOKEN`/`MCP_TOKEN`），`sync_host_env` 写入宿主机元信息，`seed_client_config` 在缺少 `client.json` 时写入 `manager_host: "manager:8081"` 与挂载路径，等 Manager `/healthz` 就绪后在缺少 `credentials.json` 时调 `POST /admin/enrollments`（`ttl_seconds: 600`）注入一次性 `CODEBRIDGE_ENROLL_CODE`，最后轮询 `GET /admin/devices` 至 `"online":true`。[`deploy/client-entrypoint.sh:10-51`](https://github.com/edynasty/codebridge/blob/main/deploy/client-entrypoint.sh#L10-L51) 启动前从只读 `/omp-seed` 拷贝 `models.yml`（将 `localhost`/`127.0.0.1` 重写为 `host.docker.internal`）、`config.yml`、`agent.db` 到 `PI_CODING_AGENT_DIR`，并仅拷贝 `0600` `auth.json`（不导入宿主机插件/数据库/`config.toml`），再 `exec codebridge-client "$@"`。
3. **Linux systemd 用户服务**：[`deploy/systemd/codebridge-client.service:1-15`](https://github.com/edynasty/codebridge/blob/main/deploy/systemd/codebridge-client.service#L1-L15) 在 `network-online.target` 后启动 `%h/.local/bin/codebridge-client`，配置 `Restart=on-failure`、`RestartSec=5`、`NoNewPrivileges=true` 与 `PrivateTmp=true`。
4. **独立 Hub 容器与反代**：`Dockerfile.hub` 以 `golang:1.26-alpine` 静态编译 `./cmd/hub`（`CGO_ENABLED=0 -trimpath`），运行镜像基于 `distroless/static-debian12:nonroot`（属主 `65532:65532` 的 `/data`），监听 `0.0.0.0:8090` 与回环 Admin `127.0.0.1:8091`（`CODEBRIDGE_HUB_BEHIND_REVERSE_PROXY=true`）。[`deploy/Caddyfile.hub:1-22`](https://github.com/edynasty/codebridge/blob/main/deploy/Caddyfile.hub#L1-L22) 对 `/admin` 与 `/admin/*` 返回 `404`，将 `/mcp`、`/hosts/{id}/mcp`、`/sse`、`/messages`、`/hosts/{id}/sse`、OAuth 2.1/OIDC 端点（`/.well-known/*`、`/authorize`、`/token`、`/register`、`/jwks.json`）、`/hub/v1/connect` 与 `/healthz` 统一反代至 `hub:8090`，并设 `flush_interval -1` 避免缓冲 SSE/WebSocket。
5. **通用多机 Hub 一键套件（`deploy/hub/`）**：支持 Docker、Linux systemd、Windows 计划任务与本机内置 HTTP MCP 四类接入（详见 `deploy/hub` 的 `README.md`，支持 `make build-hub-all` 与 `enroll create` 生成 `cbenroll_...` 配对码）。
   - [`deploy/hub/docker-compose.hub.yml:1-108`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/docker-compose.hub.yml#L1-L108)：定义 `codebridge-hub`，`hub` 仅绑定 `127.0.0.1:${CODEBRIDGE_HUB_PORT:-8090}:8090`，启用 `no-new-privileges:true`、`cap_drop: [ALL]` 与 `CODEBRIDGE_HUB_SCHEMA_PROFILE=universal`；按 profile 启用 `cloudflare`（Named Tunnel）、`cloudflare-quick`（`network_mode: "service:hub"`，以 `--http-host-header localhost` 转发 `127.0.0.1:8090` 通过 `HostAndOriginGuard`）或 `caddy`。
   - [`deploy/hub/deploy-docker.sh:1-295`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/deploy-docker.sh#L1-L295)：支持 `--cf-quick`（首次默认）、`--cf-token`（须配 `--public-url https://...`）、`--domain`（Caddy）、`--local`（`CODEBRIDGE_HUB_INSECURE_LAN=true`）与 `--uninstall`（可选 `--purge-data`）；原子写 `0600` `.env`，轮询 `doctor` 最长 30s 至 `"status": "ok"`，`active_tokens: 0` 时自动签发初始 `remote_ai` 令牌与 30 分钟配对码。
   - [`deploy/hub/install-linux.sh:1-396`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/install-linux.sh#L1-L396)：要求 root，原子安装 `/usr/local/bin/codebridge-hub`（`--binary` 或本地静态编译），创建系统用户 `codebridge-hub`、`0700` `/var/lib/codebridge-hub`、`0750` `/etc/codebridge-hub` 与 `0640` `hub.env`（`--upgrade-only` 保留）；单元启用 `ProtectSystem=strict`、`ProtectHome=true`、`PrivateTmp=true`、`NoNewPrivileges=true`、`LimitNOFILE=65536`；伴生 `codebridge-hub-cf.service` 通过 `ensure_cloudflared` 自动复用/下载官方二进制（`--cf-token` 写 `0600` `cf.env`、`--cf-quick`、`--disable-cf`）。
   - [`deploy/hub/install-windows.ps1:1-358`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/install-windows.ps1#L1-L358)：兼容管理员（`%ProgramData%\CodeBridgeHub`、`AtStartup`、`SYSTEM`）与普通用户（`%LOCALAPPDATA%\CodeBridgeHub`、`AtLogOn`），先停止既有任务/进程再替换二进制并注册 `CodeBridgeHub` 计划任务（`RestartCount 999`）；可选 `CodeBridgeHubCF`（`-CfToken` 与 `-CfQuick` 互斥，`-DisableCf` 清理），注意当前 `PROCESSOR_ARCHITECTURE -eq "ARM64"` 两个分支均下载 `cloudflared-windows-amd64.exe`。轮询 `doctor` 最长 25s，首次自动签发令牌与配对码。
   - 本机隧道辅助脚本 `expose-cf.sh` / `expose-cf.ps1`：对 `${LOCAL_URL}/healthz`（默认 `http://127.0.0.1:8090`）做 3s 预检，按是否提供 `--token`/`CF_TUNNEL_TOKEN` 启动 Named 或 Quick Tunnel，并提示须用 `remote_ai` Bearer 令牌（`local_mcp` 拒绝代理请求）。

## 3. Native Files 隔离发布与 P27 资格脚本

1. **独立 Native Files 生命周期**：[`deploy/native-files/lifecycle.py:85-278`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/lifecycle.py#L85-L278) 通过 `safe_path` 拒绝符号链接，限制 `--root` 为 `~/Library/Application Support/CodeBridgeNativeFiles`（须 `--authorize-production`）或 `/private/tmp/codebridge-native-files.*`（禁 `install`），目录属主须当前用户且 `0700`。`prepare` 要求 `--binary` 位于 `.app` 外部，Tunnel 默认关闭，仅在显式 `--enable-tunnel`、`--confirm-new-tunnel-identity`、互异隧道 ID、0600 非硬链接 `ROOT/credentials/api-key` 时启用并写出 `env -i` 的 `launchd.plist`。`install` 拷贝至 `~/Library/LaunchAgents/`（不自动启动）；`start` 调 `launchctl bootstrap` 并在 15s 内轮询 `files status` 与 `probe ingress`；`stop`/`rollback` 按 fail-closed 顺序先经 `files-control.sock` 撤销 `remote_ai` 与 `local_mcp`（失败则保留进程），再停服务并等待 socket 与 `tunnel-token` 清理，`rollback` 仅在已安装 plist 字节完全一致时移除之。
2. **离线 `launchd` 交接验收夹具**：[`deploy/native-files/handoff_fixture.py:1-211`](https://github.com/edynasty/codebridge/blob/main/deploy/native-files/handoff_fixture.py#L1-L211) 在 `umask 0o077` 与 `/private/tmp/cbh-*` 下用模拟 `tunnel-child`（`fcntl.flock` 维护 `clients.json`，双子进程并存即报 `overlap`）和随机标签 `com.codebridge.handoff-fixture.<uuid>`，遍历 `absent`/`false`/`true` 三种 `print-disabled` 初始态，演练从旧 `files-only` 到新 `run` 的先撤权再 `bootout` 等待退出后 `bootstrap` 交接及原字节/覆盖态恢复；不触碰生产路径/凭据，写出含 `retained_override_labels`、`binary_sha256`、`private_resources_removed` 的 JSON 报告。
3. **P27 签名资格验证脚本**：[`deploy/p27/build-local-qualification.sh:1-42`](https://github.com/edynasty/codebridge/blob/main/deploy/p27/build-local-qualification.sh#L1-L42) 在 `/private/tmp/cbp27-build.*` 编译 `p27-signed-credentials`（Swift）与 `p27-daemon.test`（Go）并以 hardened runtime 签名；[`deploy/p27/build-system-qualification.sh:1-51`](https://github.com/edynasty/codebridge/blob/main/deploy/p27/build-system-qualification.sh#L1-L51) 在 `/private/tmp/cbp27-system-build.*` 组装 `P27Qualification.app`（`-D P27_SYSTEM_QUALIFICATION`、`-tags p27qualification`，可选独立 `--foreign-sign-identity` 验证跨 Team Keychain 隔离）；`run-system-qualification.sh` 仅接受 `/private/tmp/cbp27-system-build.*/P27Qualification.app`，验签后在 `env -i PATH=/usr/bin:/bin` 下执行 `--preflight`/`--run`/`--cleanup-owned-root`。

## 4. V1/V2 Agent Plugin、打包与校验

### V1/V2 清单与七技能结构

1. **身份与嵌入源树**：[`deploy/agent-plugin-v2/README.md:6-75`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/README.md#L6-L75) 区分历史 V1 绑定（`asdk_app_6ab63d167fbc819180d2386919fa3370`）与 V2 绑定（`asdk_app_6acecc3b5d488191912cbdf8414eacf2`，目标 `1.0.16`），已验证线上路由为 `ChatGPT -> OpenAI Secure MCP Tunnel -> tunnel-client -> 本地认证 UDS -> codebridged`（`caller_class=remote_ai`）。[`deploy/agent-plugin-v2/embed.go:1-10`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/embed.go#L1-L10)（`package pluginv2`）通过 `//go:embed` 将 `all:skills`、`assets/logo.png`、`plugin.json`、`mcp.json`、`.mcp.json`、`.app.json`、`.codex-plugin/plugin.json`、`README.md`、`scripts/verify-plugin.sh` 导出为 `var FS embed.FS`，供 `codebridged` 与桌面端离线打包复用。历史 `deploy/agent-plugin`（`dev-6ab63d167fbc819180d2386919fa3370`）仅含 `codebridge-ops`/`codebridge-write`/`codebridge-subagent` 三技能及配套 `verify-plugin.sh`。
2. **五份核心清单**：[`deploy/agent-plugin-v2/plugin.json:1-45`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/plugin.json#L1-L45)（Portable 主清单，含 `extensions.com.openai.interface`、`apps: "./.app.json"` 与 `onboardingSkill: "./skills/codebridge-setup/SKILL.md"`，不设 `requires_local_executor: true`）；`.codex-plugin/plugin.json`（Codex 兼容清单）；`mcp.json`（`streamable-http`）与 `.mcp.json`（`http`）；`.app.json`（保持 `required: false`）。
3. **V2 七技能契约**：`codebridge-setup`（按 `health`/`ping`/`project_list`/`computer_displays` 诊断，权限不足时指引 `Permissions & Security` 单主体或 `remote:all` 授权）、`codebridge-projects`（`project_*` 与 `ses_...` 自有会话管理）、`codebridge-code`（`batch_search`/`quick_outline`/`read_batch`/`apply_edits`/`run_checks` 批处理，超 30s 的 `bash` 转托管后台 `bg_N` 配合 `shell_wait`）、`codebridge-agent`（默认禁用 `agent_*`/`runs_list`/`events_wait`，需 `-enable-agent-tools` 或 `CODEBRIDGE_ENABLE_AGENT_TOOLS=1` 重开）、`codebridge-browser`（`browser_start` -> `navigate` -> `observe` -> `act` -> `stop` 与 `browser_auth_required`）、`codebridge-desktop`（`session_list`/`open` -> `computer_start`/`observe` -> nonce 绑定 `preview_view` -> `computer_stop`）、`codebridge-messaging`（出站 `host.message` MCP 事件/Webhook 与入站 `message_post`、需认证的 `POST /hooks/task-complete`/`POST /hooks/message`、`codebridged msg hook`；`message_dispatch`/`list`/`wait`/`subscriptions` 仍仅限 `local_mcp`）。

### `tools/pluginpack`、`internal/pluginpkg` 与 `verify-plugin.sh`

1. **轻量 CLI 封装**：[`tools/pluginpack/main.go:1-93`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L93) 仅保留参数解析与结果输出，核心打包校验已抽离至 `internal/pluginpkg`。`main` 接收 `-mode`（`plugin` 默认 / `unified` / `gemini-skills`）、`-mcp-url`、`-app-id`、`-plugin-name`、`-developer-name`/`-developer-email`（默认取 `pluginpkg.DefaultDeveloperName`/`DefaultDeveloperEmail`）、`-out`（默认 `dist/codebridge-plugin`，支持目录、`.zip`、`.tar.gz`/`.tgz`）、`-version`、`-package-dir`；`buildFiles` 失败退出码 `2`，`writeFiles` 失败退出码 `1`，并保留 `validateMCPURL` 与 `pluginIdentity` 转发封装。
2. **三模式构建与内嵌回退**：[`internal/pluginpkg/pluginpkg.go:30-267`](https://github.com/edynasty/codebridge/blob/main/internal/pluginpkg/pluginpkg.go#L30-L267) 定义 `Options`（在 CLI 字段外新增 `WebsiteURL` 与 `SourceFS`）、`EmbeddedV2FS()`、`NormalizeMode`、`BuildFiles`、`resolveSourceFS` 与 `isIgnoredSourceFile`（跳过 `.DS_Store` 与 `*.go`，防止 `embed.go` 进入产物）：
   - `buildStandardPluginFiles`（`ModePlugin`）：缺省源目录 `DefaultPackageDir`（`deploy/agent-plugin`）；`version` 缺省继承源 `plugin.json`（为空报 `version is required`）；`opts.PluginName` 非空时覆盖双清单 `name`，否则调 `PluginIdentityFS`；重写 5 个 `manifests` 并保留 `mcp.json`/`.mcp.json` 各自传输 `type`；未传 `appID` 时移除 `apps` 与 `extensions.com.openai.apps` 且不写 `.app.json`，传入且覆盖了 `pluginName` 时会将 `apps[origName]` 迁至新键以保留 `required: false` 等字段。
   - `buildUnifiedPluginFiles`（`ModeUnified`）：[`internal/pluginpkg/pluginpkg.go:272-479`](https://github.com/edynasty/codebridge/blob/main/internal/pluginpkg/pluginpkg.go#L272-L479) 中未传 `SourceFS`/`PackageDir` 时回退至内嵌 `pluginv2.FS`，默认名称 `codebridge-unified`、版本 `1.0.23`、App ID `DefaultUnifiedAppID`，`websiteURL` 经 `normalizeWebsiteURL`（`opts.WebsiteURL` -> `opts.MCPURL` 站点 -> `DefaultWebsiteURL` `https://cb.edynasty.asia`，拒绝非 `https` 或含 userinfo 的 URL）推导；跳过忽略文件、`manifests`、源 `README.md` 与 `scripts/verify-plugin.sh`，要求至少存在一个 `skills/*/SKILL.md`；省略 `mcp.json`/`.mcp.json`，重生成 `plugin.json`、`.codex-plugin/plugin.json`、`.app.json`（法务 URL 指向 `<websiteURL>/.well-known/codebridge-legal.txt`）、`README.md` 与 `scripts/verify-plugin.sh`。
   - `buildGeminiSkillsFiles`（`ModeGeminiSkills`）：[`internal/pluginpkg/pluginpkg.go:272-479`](https://github.com/edynasty/codebridge/blob/main/internal/pluginpkg/pluginpkg.go#L272-L479) 默认回退至内嵌 `pluginv2.FS` 与版本 `1.0.23`，仅收集 `<skill>/SKILL.md`、可选 `assets/logo.png` 与生成的 `README.md`（接收 `opts.MCPURL`），排除 `.app.json`、`.codex-plugin` 与 `agents/openai.yaml`。
3. **身份与参数校验**：[`internal/pluginpkg/pluginpkg.go:620-717`](https://github.com/edynasty/codebridge/blob/main/internal/pluginpkg/pluginpkg.go#L620-L717) 中 `PluginIdentity`/`PluginIdentityFS` 强制双清单 `name` 非空且一致；`ValidateMCPURL` 强制绝对 `https` 且以 `/mcp` 结尾、禁凭据/查询串/片段；`NormalizeAppID` 允许空值，剥离 `plugin_asdk_app_` 的 `plugin_` 前缀并校验 `asdk_app_`、`connector_` 或 `templated_apps_` 前缀。
4. **确定性原子归档**：[`internal/pluginpkg/pluginpkg.go:728-879`](https://github.com/edynasty/codebridge/blob/main/internal/pluginpkg/pluginpkg.go#L728-L879) 中 `WriteFiles` 拒绝空 `--out`，按扩展名分发 `writeZip`、`writeTarGz`（`gzip.BestCompression`）或目录写出；`SortedArchiveNames`/`zipOrder` 将 5 份清单置顶（前缀 `"0"`）、其余字典序（`"1"`），归档时间戳固定 UTC 零点，`.sh` 赋予 `0o755`（其余 `0o644`），压缩包经 `atomicWriteFile`（同目录 `.codebridge-pkg-*`、`Chmod(0o644)`、`os.Rename`）原子落盘。`main_test.go` 覆盖标准/unified `.tar.gz`/gemini-skills `.zip` 三模式，且 `internal/pluginpkg` 亦被 `codebridged` 的离线打包出口（`hub.export_package`）复用。
5. **静态与在线校验**：`make verify-plugin-v2` 运行 `go test ./tools/pluginpack` 后执行 [`deploy/agent-plugin-v2/scripts/verify-plugin.sh:27-179`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/scripts/verify-plugin.sh#L27-L179)：静态阶段验证 5 份 JSON、双传输协议、非占位连接器 ID、`required=false`、`onboardingSkill`、无 `requires_local_executor=true`、精确 7 个技能及 `openai.yaml`；提供管理员密码（参数或 `CODEBRIDGE_AS_ADMIN_PASSWORD`）时跑通 DCR `/register` -> `/authorize` -> PKCE `/token` -> MCP `initialize` -> `tools/list`，校验必填入参、6 个默认禁用 agent 工具与 4 个本机消息工具未暴露，以及 6 个回调工具 `_meta.ui.visibility` 为 `["app"]`、`preview_view` 为 `["model", "app"]`。

## 5. `tools/appcleanup` 陈旧应用安全清理工作流

[`tools/appcleanup/main.go:27-590`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L27-L590) 提供 `inspect`、`quarantine`、`restore`、`purge` 四子命令（由 `make apps-status` 与 `apps-cleanup APPLY=1` 调用），严禁触碰正式 `/Applications/CodeBridge.app`：

- `resolveCandidate`/`allowedCandidateName`：要求 `--candidate` 为 `--root`（默认 `/Applications`）直接子项、非符号链接、非正式 `CodeBridge.app`，仅放行 `.CodeBridge*.app` 或需显式 `--allow-rollback` 的 `.CodeBridge.app.previous`；批次名须匹配 `YYYYMMDDTHHMMSSZ-<pid>`。
- `inspect`：读取体积与 `Info.plist`，经 `ps -axo pid=,command=` 检测运行 PID，并递归扫描 `--reference-root`（默认 `~/Library/LaunchAgents`，跳过 >2 MiB 文件及 `--ignore-reference`）。
- `quarantine`：要求候选包均未运行、无引用且 `requireFormalApp` 通过；`--dry-run` 仅检查。执行时创建 `0700` 批次目录逐个 `rename`，复核正式包后写 `0600` `.codebridge-app-cleanup.json`，任意失败按逆序回滚。
- `restore`/`purge`：`restore` 校验清单 `Root`、拒绝覆盖已有目标，迁回后删空批次目录；`purge` 强制要求存在 `.codebridge-app-cleanup.json`。核心安全契约由同目录 `main_test.go` 的 10 项测试覆盖。

## 6. macOS 应用构建、CI 门禁与发布流水线

macOS 应用装配、签名预检与 `--unsigned-dev` 打包由 `desktop/macos` 内的 `build-app.sh` 负责，以下聚焦 CI 与发布编排：

1. **持续集成（[`.github/workflows/ci.yml:3-88`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L3-L88)）**：在 `push`/`pull_request` 上并行 5 个 `ubuntu-latest`（Go `1.26.x`）作业：`test`（`make ci` 含 `fmt-check`、剥离宿主机 fixture env 后的 `go test`、`vet`、`build` 与 `pluginpack` 冒烟）、`race`（`make test-race`）、`analysis`（`govulncheck@v1.9.0` 与 `staticcheck@v0.8.2`）、`secrets`（SHA-256 校验的 Gitleaks `8.30.1`、`make secrets`）与 `cross-build`（`CGO_ENABLED=0` 交叉编译 5 平台 `client`/`manager`/`doctor`）。
2. **发布流水线（[`.github/workflows/release.yml:1-401`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L1-L401)）**：推送 `v*` 标签触发（`contents: write`）：
   - `build-v1-cross`（`ubuntu-latest`）：排除 `cmd/codebridged`、`internal/daemon`、`internal/hostipc` 执行测试与 `go vet`，注入 `-X main.version=${GITHUB_REF_NAME}` 编译 5 平台 V1 归档上传 `release-assets-v1`。
   - `build-macos-v2`（`macos-latest`）：`env -u` 剥离 9 个 `CODEBRIDGE_*` env 后跑 V2 Go 测试与 `swift test --package-path desktop/macos`，编译双架构 `codebridged`；若配置 `MACOS_CERT_*`/`MACOS_SIGN_IDENTITY` 则临时 Keychain 导入后正式签名并产 `.dmg`（有 `APPLE_NOTARY_*` 时公证装订），否则回退 `build-app.sh --unsigned-dev` 产 `_unsigned-dev.zip` 与含隔离解除说明的 `_unsigned-dev.dmg`；同时打包 `codebridge-plugin-v2-source_${VERSION}.zip` 上传 `release-assets-macos-v2`。
   - `build-windows-v2`（`windows-latest`，`CGO_ENABLED=0`）：运行 `go vet`、核心包测试及 `internal/daemon` 22 组筛选用例；用 `go-winres@v0.3.3` 注入资源后编译 `codebridged.exe`、`CodeBridge.exe`（`-H=windowsgui`）及三项 CLI，产便携 `.zip` 并以 Inno Setup 6 编译 `CodeBridge.iss` 生成 `_setup.exe` 上传 `release-assets-windows-v2`。
   - `publish`（`ubuntu-latest`）：聚合三组制品，生成 `SHA256SUMS` 并执行 `gh release create "${GITHUB_REF_NAME}" --verify-tag --generate-notes`。
