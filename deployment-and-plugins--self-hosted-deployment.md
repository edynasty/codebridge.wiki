# 自托管部署与本地预览栈

> 详解基于 Docker Compose、Caddy 反向代理与 Linux systemd 的 CodeBridge 自托管部署及本地端到端预览工作流，涵盖公网 TLS/HTTP2 终结、/admin 隔离与 gRPC/MCP 分流、三套 Compose 编排的环境变量与卷设计对比、容器客户端子代理凭证种子化及回环代理重写，以及一键本地预览注册和 systemd 用户级托管机制；调整自托管编排、Caddy 规则或容器启动流程前应先阅读。

## 架构与流量拓扑

自托管栈围绕 V1 架构中的 `codebridge-manager` 与 `codebridge-client` 构建（模块总览见 `deployment-and-plugins` 与 `legacy-v1-stack`），提供三类 Docker Compose 编排、一套生产反向代理配置、一套容器启动入口、一套本地一键预览脚本以及一套 Linux 用户级 systemd 单元：

```mermaid
flowchart LR
  subgraph Public["公网入口与生产自托管 (compose.caddy.yml)"]
    RemoteClient["远程 codebridge-client / MCP 调用方"] -->|"TLS 443 (TCP/UDP)"| Caddy["caddy:2.10-alpine (deploy/Caddyfile)"]
    Caddy -->|"@admin (/admin, /admin/*)"| Block404["直接响应 404"]
    Caddy -->|"@grpc (protocol grpc)"| MgrGrpc["manager:8081 (h2c 明文 HTTP/2)"]
    Caddy -->|"默认 (MCP / OAuth / 健康检查)"| MgrHttp["manager:8080 (HTTP)"]
    HostAdmin["宿主机本地管理员"] -->|"127.0.0.1:8080"| MgrHttp
  end

  subgraph Local["本地端到端预览栈 (local-preview.sh + compose.client.yml)"]
    Preview["local-preview.sh"] -->|"1. 启动 & /healthz"| LocalMgr["codebridge-local-manager (127.0.0.1:8180/8181)"]
    Preview -->|"2. POST /admin/enrollments"| LocalMgr
    Preview -->|"3. 注入 CODEBRIDGE_ENROLL_CODE"| Entry["client-entrypoint.sh"]
    Seeds["宿主机只读种子 (/omp-seed, /opencode-seed, /codex-seed)"] -->|"首次复制 & 重写 localhost"| Entry
    Entry -->|"exec"| LocalCli["codebridge-local-client (127.0.0.1:8190 UI)"]
    LocalCli -->|"gRPC manager:8081"| LocalMgr
    LocalCli -->|"host.docker.internal"| HostProxy["宿主机本地模型代理"]
  end
```

服务端镜像 [`Dockerfile.manager:1-13`](https://github.com/edynasty/codebridge/blob/main/Dockerfile.manager#L1-L13) 以静态编译产物在 `gcr.io/distroless/static-debian12:nonroot` 中运行 `/codebridge-manager`，预先为 UID/GID `65532` 创建 `700` 权限的 `/data` 目录；客户端镜像 [`Dockerfile.client:12-46`](https://github.com/edynasty/codebridge/blob/main/Dockerfile.client#L12-L46) 因 `omp` 原生模块依赖 glibc 而基于 `debian:bookworm-slim`，打包 `bun`、`git`、`ripgrep`、`opencode`、`codex` 与 `@oh-my-pi/pi-coding-agent`，以非 root 用户 `codebridge` 在 `/state` 目录通过 `/usr/local/bin/codebridge-entrypoint` 启动。

## Caddy 反向代理与流量隔离

生产环境通过 `deploy/Caddyfile:1-22` 统一承接 `{$CODEBRIDGE_DOMAIN}` 的公网流量，执行以下四项规则：

1. **TLS/HTTP2 终结与压缩**：以站点块 `{$CODEBRIDGE_DOMAIN}` 自动管理 TLS 与 HTTP/2，并启用 `encode zstd gzip`；配套 [`deploy/compose.caddy.yml:27-46`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.caddy.yml#L27-L46) 暴露宿主机 `80:80`、`443:443` 及 `443:443/udp`（支持 HTTP/3），将 `./Caddyfile` 只读挂载至 `/etc/caddy/Caddyfile:ro`。
2. **`/admin` 公网 404 隔离**：命名匹配器 `@admin path /admin /admin/*` 直接返回 `respond @admin 404`，阻断任何经公网域名访问管理接口的请求（`deploy/Caddyfile:1-22`）。配合 [`deploy/compose.caddy.yml:1-26`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.caddy.yml#L1-L26) 将 Manager `8080` 端口仅映射到 `127.0.0.1:8080:8080`，形成反向代理阻断与宿主机回环绑定的双重隔离。
3. **gRPC 与 MCP HTTP 同源分流**：设备端 `codebridge-client` 与 MCP/OAuth 客户端共用 443 公网来源。匹配器 `@grpc protocol grpc` 命中后经 `reverse_proxy @grpc h2c://manager:8081` 转发至 Manager 内部明文 HTTP/2 监听端口；未命中请求默认由 `reverse_proxy manager:8080` 承接 MCP、OAuth 元数据、插件资源与健康检查（`deploy/Caddyfile:1-22`）。
4. **响应头加固**：`header` 块移除 `-Server`，并固定写入 `X-Content-Type-Options "nosniff"` 与 `Referrer-Policy "no-referrer"`（`deploy/Caddyfile:1-22`）。

## Compose 拓扑对比：裸 Manager、Caddy 生产栈与本地预览栈

三套编排均基于根目录 `Dockerfile.manager`（本地预览栈另含 `Dockerfile.client`）且设置 `restart: unless-stopped`，但在鉴权、端口暴露与持久化策略上有明确分工：

| 维度 | [`deploy/compose.yml:1-28`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.yml#L1-L28)（基础模板） | [`deploy/compose.caddy.yml:1-46`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.caddy.yml#L1-L46)（生产 TLS 栈） | [`deploy/compose.client.yml:1-123`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.client.yml#L1-L123)（本地预览栈 `codebridge-local`） |
|---|---|---|---|
| **服务构成** | 仅 `manager` | `manager` + `caddy`（`caddy:2.10-alpine`，`depends_on: manager`） | `manager`（`codebridge-local-manager`）+ `client`（`codebridge-local-client`，`depends_on: manager`） |
| **MCP 鉴权模式** | 可选 OAuth 变量（默认空）或静态 `CODEBRIDGE_MCP_TOKEN` | 移除 `CODEBRIDGE_MCP_TOKEN`；`CODEBRIDGE_OAUTH_ISSUER`、`CODEBRIDGE_OAUTH_JWKS_URL` 设为必填，`CODEBRIDGE_PUBLIC_URL` 固定拼装为 `https://${CODEBRIDGE_DOMAIN}` | 省略 OAuth，使用 `CODEBRIDGE_MCP_TOKEN`（默认 `local-dev-mcp-token`）供本地冒烟测试；额外配置 `CODEBRIDGE_MCP_DB: /data/mcp-calls.db` |
| **并发与请求限制** | `CODEBRIDGE_MAX_INFLIGHT_PER_DEVICE`（8）、`CODEBRIDGE_MAX_MCP_INFLIGHT`（16）、`CODEBRIDGE_MAX_MCP_REQUEST_BYTES`（1048576） | 与基础模板一致 | 未显式覆盖（沿用 Manager 默认值），额外注入 `TZ: Asia/Shanghai` |
| **端口绑定策略** | 全网卡 `"8080:8080"` | `manager` 仅回环 `"127.0.0.1:8080:8080"`；`caddy` 暴露 `80/tcp`、`443/tcp`、`443/udp` | 全部仅回环：`manager` 绑定 `127.0.0.1:${CODEBRIDGE_MANAGER_PORT:-8180}:8080` 与 `127.0.0.1:${CODEBRIDGE_GRPC_PORT:-8181}:8081`；`client` 绑定 `127.0.0.1:${CODEBRIDGE_UI_PORT:-8190}:8190` |
| **持久化卷与挂载** | 命名卷 `codebridge-data:/data`（`auth.json`、`audit.jsonl`） | `codebridge-data:/data`、`caddy-data:/data`（证书）、`caddy-config:/config`、`./Caddyfile`（`:ro`） | `manager` 用命名卷 `codebridge-data:/data`（含 `mcp-calls.db`）；`client` 绑定 `./client-state:/state`、宿主机目录与三路 `:ro` 凭证种子 |

[`deploy/compose.client.yml:1-22`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.client.yml#L1-L22)、[`deploy/compose.client.yml:49-90`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.client.yml#L49-L90) 与 [`deploy/compose.client.yml:90-123`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.client.yml#L90-L123) 中 `client` 的关键设计包括：

- **宿主机身份透传**：YAML 锚点 `x-host-info`（`&host-info`）注入 `CODEBRIDGE_DEVICE_ID`（优先取自身，否则依次回退 `HOSTNAME_SLUG` 与 `codebridge-local`）与 `CODEBRIDGE_DEVICE_NAME`（默认 `${HOST_USER:-local}@${HOSTNAME_SHORT:-codebridge}`），避免设备以容器 ID 注册。
- **配置与权限门控**：指向持久化路径 `CODEBRIDGE_CONFIG=/state/client.json`、`CODEBRIDGE_CREDENTIAL_FILE=/state/credentials.json`、`CODEBRIDGE_STATE_DIR=/state`；默认 `CODEBRIDGE_MANAGER_HOST=manager:8081`、`CODEBRIDGE_WRITABLE_WORKSPACES` 为空（关闭写权限）、`CODEBRIDGE_ENABLE_LSP=false`；配置 UI 在容器内监听 `CODEBRIDGE_UI_ADDR=0.0.0.0:8190` 以便宿主机回环映射转发。
- **工作区与网络桥接**：读写挂载 `${HOST_HOME_DIR}:/host`（全访问模式下的 `host` 工作区，写入仍受逐工作区 `writable` 开关与敏感路径屏蔽约束）与 `${HOST_PROJECTS_DIR}:/workspaces`；通过 `extra_hosts` 注入 `host.docker.internal:host-gateway` 访问宿主机本地模型代理，并附带一条公网 Manager 域名的静态解析回退以维持 TLS/SNI 校验。
- **子代理凭证只读隔离**：分别将宿主机 OpenCode、Codex 认证文件与 `omp` 目录经环境变量 `${HOST_OPENCODE_AUTH}`、`${HOST_CODEX_AUTH}`、`${HOST_OMP_AGENT_DIR}` 只读挂载（`:ro`）到 `/opencode-seed/auth.json`、`/codex-seed/auth.json` 与 `/omp-seed`，避免容器运行被宿主机插件或大体积历史库阻塞。

## 容器客户端凭证种子化与回环代理重写

`deploy/client-entrypoint.sh`（在 [`Dockerfile.client:12-46`](https://github.com/edynasty/codebridge/blob/main/Dockerfile.client#L12-L46) 中安装为 `/usr/local/bin/codebridge-entrypoint`）以 `set -e` 按序完成三类子代理的“仅首次种子化（seed-once）”初始化，确保容器重启保留 `/state` 内的持久化修改且不污染宿主机文件：

1. **omp（oh-my-pi）初始化与回环重写**（[`deploy/client-entrypoint.sh:8-27`](https://github.com/edynasty/codebridge/blob/main/deploy/client-entrypoint.sh#L8-L27)）：当 `/omp-seed` 存在时创建目标目录 `PI_CODING_AGENT_DIR`（默认 `/state/omp`）。若种子中存在 `models.yml` 且目标缺失，使用 `sed` 将 `http://localhost:` 与 `http://127.0.0.1:` 全部替换为 `http://host.docker.internal:` 后写入目标 `models.yml`，使容器内子代理能够访问宿主机回环模型代理；随后对 `config.yml` 与 `agent.db` 执行仅缺失时复制。
2. **OpenCode 凭证种子化**（[`deploy/client-entrypoint.sh:29-51`](https://github.com/edynasty/codebridge/blob/main/deploy/client-entrypoint.sh#L29-L51)）：创建 `${CODEBRIDGE_OPENCODE_DATA_HOME:-/state/opencode-data}/opencode`，仅在 `/opencode-seed/auth.json` 存在且目标 `auth.json` 缺失时复制并执行 `chmod 600`，不导入宿主机 SQLite 会话库或用户插件。
3. **Codex 凭证种子化**（[`deploy/client-entrypoint.sh:29-51`](https://github.com/edynasty/codebridge/blob/main/deploy/client-entrypoint.sh#L29-L51)）：创建 `${CODEX_HOME:-/state/codex}`，仅在 `/codex-seed/auth.json` 存在且目标 `auth.json` 缺失时复制并 `chmod 600`，刻意不复制 `config.toml` 以隔绝宿主机专属插件、MCP 服务、notify hook 与 Computer Use 配置。
4. **移交进程控制权**（[`deploy/client-entrypoint.sh:29-51`](https://github.com/edynasty/codebridge/blob/main/deploy/client-entrypoint.sh#L29-L51)）：通过 `exec codebridge-client "$@"` 替换当前 shell 进程运行主程序。

## 本地端到端预览与自动注册流程

`deploy/local-preview.sh` 提供幂等的一键本地编排与自动注册脚本，支持 `bash deploy/local-preview.sh [up|down|status|logs]`，其中 `down`/`status`/`logs [service]` 直接透传 `docker compose -f compose.client.yml`（[`deploy/local-preview.sh:86-135`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L86-L135)）。默认 `up` 流程严格按序执行：

1. **采集宿主机身份**（[`deploy/local-preview.sh:1-25`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L1-L25)）：切入脚本所在目录，默认使用端口 `8180`（`CODEBRIDGE_MANAGER_PORT`）与 `8190`（`CODEBRIDGE_UI_PORT`），通过 `hostname -s` 生成小写 slug 化的 `HOSTNAME_SLUG` 并通过 `id -un` 导出 `HOST_USER`。
2. **首次生成安全令牌环境**（[`deploy/local-preview.sh:26-84`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L26-L84)）：`ensure_env` 检查 `ENV_FILE`（即 `.env`，已被 `.gitignore` 忽略）；若不存在，调用 `random_token`（`openssl rand -hex 24`）生成 `CODEBRIDGE_ADMIN_TOKEN` 与 `CODEBRIDGE_MCP_TOKEN`，写入默认 `CODEBRIDGE_DEVICE_ID=codebridge-local`、`CODEBRIDGE_DEVICE_NAME=CodeBridge Docker Local` 及空 `CODEBRIDGE_ENROLL_CODE=`，并设置权限 `chmod 600`。
3. **同步宿主机元数据与种子配置**（[`deploy/local-preview.sh:26-84`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L26-L84)）：`sync_host_env` 将 `HOSTNAME_SHORT`、`HOSTNAME_SLUG`、`HOST_USER`、`HOST_PROJECTS_DIR`、`HOST_HOME_DIR` 写入/更新至 `.env`；`seed_client_config` 在 `STATE_DIR`（`client-state`）缺少 `client.json` 时自动生成初始配置，设定 `"manager_host": "manager:8081"`，注册 `"host": "/host"`，并遍历 `PROJECTS_DIR` 下一级子目录写入 `"/workspaces/<name>"`。
4. **先启 Manager 并等待就绪**（[`deploy/local-preview.sh:86-135`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L86-L135)、[`deploy/local-preview.sh:137-186`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L137-L186)）：先执行 `docker compose -f compose.client.yml up -d --build manager`，随后 `wait_manager` 最多轮询 60 秒探测 `http://127.0.0.1:${MANAGER_PORT}/healthz`。
5. **条件签发一次性注册码（enrollment）**（[`deploy/local-preview.sh:86-135`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L86-L135)、[`deploy/local-preview.sh:137-186`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L137-L186)）：检查 `STATE_DIR` 下是否存在 `credentials.json`。若缺失，`manager_admin` 读取 `.env` 中的 `CODEBRIDGE_ADMIN_TOKEN` 作为 Bearer 凭据，调用 `POST /admin/enrollments`（载荷 `{"ttl_seconds":600,"account_id":"default"}`），解析返回的 `enrollment_code` 并由 `set_enroll_code` 写入 `CODEBRIDGE_ENROLL_CODE`（单次有效、10 分钟过期）；若已有凭证则清空 `CODEBRIDGE_ENROLL_CODE` 跳过注册。
6. **启动 Client 并验证在线状态**（[`deploy/local-preview.sh:137-186`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L137-L186)）：执行 `docker compose -f compose.client.yml up -d --build client`，等待 2 秒后最多轮询 20 次 `GET /admin/devices`，检测到 `"online":true` 后输出回环访问地址（Manager、`/mcp` 与 Client UI）并退出 `0`；超时则输出 client 最近 30 行日志并返回退出码 `1`。

**从本地预览切换至公网 Manager**（[`deploy/compose.client.yml:1-22`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.client.yml#L1-L22)）：在本地 `.env` 中将 `CODEBRIDGE_MANAGER_HOST` 改为 `<your-server>:443`，填入远端 Manager 管理 API 新签发的 `CODEBRIDGE_ENROLL_CODE`，并清空本地客户端状态目录（本地 Manager 颁发的凭证无法通过公网 Manager 校验），随后执行 `docker compose -f compose.client.yml up -d client`（本地 `manager` 服务可停止）。

## Linux systemd 用户级托管

在无 Docker 容器的 Linux 宿主机上，[`deploy/systemd/codebridge-client.service:1-15`](https://github.com/edynasty/codebridge/blob/main/deploy/systemd/codebridge-client.service#L1-L15) 定义了用户级（`systemd --user`）常驻服务模板：

- **网络就绪顺序**：`[Unit]` 同时声明 `After=network-online.target` 与 `Wants=network-online.target`，避免在网络接口就绪前触发首次 gRPC 拨号失败。
- **用户态二进制执行与故障自愈**：`[Service]` 使用 `Type=simple`，以 `%h/.local/bin/codebridge-client`（`%h` 展开为当前用户家目录）启动，配置 `Restart=on-failure` 与 `RestartSec=5`，并归属 `[Install]` 的 `WantedBy=default.target`。
- **进程权限收紧**：启用 `NoNewPrivileges=true`（禁止子进程通过 setuid 或文件 capabilities 提权）与 `PrivateTmp=true`（挂载独立私有 `/tmp` 命名空间）。

## 关键约束与排查要点

- **macOS `sed` 原地替换语法**：[`deploy/local-preview.sh:26-84`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L26-L84) 中的 `sync_host_env` 与 [`deploy/local-preview.sh:86-135`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L86-L135) 中的 `set_enroll_code` 均调用 BSD 风格的 `sed -i ''`，在 GNU `sed`（Linux）下直接执行会报错。
- **环境变量优先级与宿主机默认路径**：`ensure_env` 首次写入了非空的 `CODEBRIDGE_DEVICE_ID=codebridge-local` 与 `CODEBRIDGE_DEVICE_NAME=CodeBridge Docker Local`（[`deploy/local-preview.sh:26-84`](https://github.com/edynasty/codebridge/blob/main/deploy/local-preview.sh#L26-L84)），而在 [`deploy/compose.client.yml:1-22`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.client.yml#L1-L22) 中这两项优先于 `HOSTNAME_SLUG` / `HOST_USER`；此外 [`deploy/compose.client.yml:90-123`](https://github.com/edynasty/codebridge/blob/main/deploy/compose.client.yml#L90-L123) 中宿主机挂载变量的回退默认值包含开发者本机绝对路径，跨机器使用时需在 `.env` 中显式覆盖 `HOST_HOME_DIR`、`HOST_PROJECTS_DIR`、`HOST_OPENCODE_AUTH`、`HOST_CODEX_AUTH` 与 `HOST_OMP_AGENT_DIR`。
- **种子文件变更不自动覆盖**：[`deploy/client-entrypoint.sh:8-27`](https://github.com/edynasty/codebridge/blob/main/deploy/client-entrypoint.sh#L8-L27) 与 [`deploy/client-entrypoint.sh:29-51`](https://github.com/edynasty/codebridge/blob/main/deploy/client-entrypoint.sh#L29-L51) 仅在容器 `/state` 目标文件不存在时复制种子；若宿主机更新了 `models.yml` 或认证凭据，需手动清理容器状态目录内对应目标文件再重启容器，才会重新触发种子化与回环地址重写。
