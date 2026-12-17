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

## V2 Hub 容器镜像与单端口反向代理

除 V1 Manager 编排外，`deploy/` 新增了面向多 PC Hub（`cmd/hub`）的容器镜像、单端口 Caddy 配置以及 `deploy/hub/` 多平台一键部署与 Compose 编排：

- **多阶段静态镜像**（[`deploy/Dockerfile.hub:1-19`](https://github.com/edynasty/codebridge/blob/main/deploy/Dockerfile.hub#L1-L19)）：构建阶段基于 `golang:1.26-alpine`，下载 `go.mod`/`go.sum` 依赖后通过 `CGO_ENABLED=0 go build -trimpath -ldflags="-s -w -X main.version=${VERSION}" -o /out/codebridge-hub ./cmd/hub` 编译（`ARG VERSION=dev`），并预建 `700` 权限的 `/out/data`。运行阶段基于 `gcr.io/distroless/static-debian12:nonroot`，将 `/data` 归属设为 `65532:65532`，注入默认环境变量 `CODEBRIDGE_HUB_STATE_DIR=/data`、`CODEBRIDGE_HUB_LISTEN=0.0.0.0:8090`、`CODEBRIDGE_HUB_ADMIN_LISTEN=127.0.0.1:8091` 及 `CODEBRIDGE_HUB_BEHIND_REVERSE_PROXY=true`，仅暴露 `8090` 端口并以 `ENTRYPOINT ["/codebridge-hub"]`、`CMD ["serve"]` 启动。
- **单端口 HTTPS 反向代理**（[`deploy/Caddyfile.hub:1-22`](https://github.com/edynasty/codebridge/blob/main/deploy/Caddyfile.hub#L1-L22)）：站点块使用 `{$CODEBRIDGE_HUB_DOMAIN}`；先以 `@admin path /admin /admin/*` 配合 `respond @admin 404` 阻断公网访问回环 Admin API；随后统一由 `reverse_proxy hub:8090` 转发并设置 `flush_interval -1` 以避免缓冲 SSE 与 WebSocket 流。按配置注释，单端口承接 Streamable HTTP MCP（`/mcp`、`/hosts/{id}/mcp`）、Legacy SSE MCP（`/sse`、`/messages`、`/hosts/{id}/sse`）、OAuth 2.1 / OIDC 与内嵌 AS（`/.well-known/*`、`/authorize`、`/token`、`/register`、`/jwks.json`）、受管 PC 反向 WebSocket 连接（`/hub/v1/connect`）及健康检查（`/healthz`）；`header` 块同样移除 `-Server` 并设置 `X-Content-Type-Options "nosniff"` 与 `Referrer-Policy "no-referrer"`。与 `deploy/Caddyfile:1-22` 不同，[`deploy/Caddyfile.hub:1-22`](https://github.com/edynasty/codebridge/blob/main/deploy/Caddyfile.hub#L1-L22) 不含 `@grpc` 分流或 `encode zstd gzip`。

### 多机 Hub Compose 编排与一键部署（`deploy/hub/`）

`deploy/hub/docker-compose.hub.yml`（项目名 `codebridge-hub`）基于 `deploy/Dockerfile.hub` 构建并加固 `hub` 容器，按可选 profile 切换公网暴露方式：

- **`hub` 主服务与加固策略**（[`deploy/hub/docker-compose.hub.yml:14-48`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/docker-compose.hub.yml#L14-L48)）：挂载命名卷 `hub_data:/data`，配置 `CODEBRIDGE_HUB_STATE_DIR=/data`、`CODEBRIDGE_HUB_LISTEN`（默认 `0.0.0.0:8090`）、`CODEBRIDGE_HUB_ADMIN_LISTEN=127.0.0.1:8091`、`CODEBRIDGE_HUB_AUTH_MODE`（默认 `bearer`）、`CODEBRIDGE_HUB_BEHIND_REVERSE_PROXY`（默认 `true`）、`CODEBRIDGE_HUB_SCHEMA_PROFILE`（默认 `universal`）、`CODEBRIDGE_HUB_ALLOW_COMPUTER`（默认 `false`）以及 `CODEBRIDGE_HUB_PUBLIC_URL`、`CODEBRIDGE_HUB_ALLOWED_HOSTS`、`CODEBRIDGE_HUB_ALLOWED_ORIGINS`、`CODEBRIDGE_AS_ADMIN_PASSWORD` 等可选变量；宿主机端口仅绑定回环 `127.0.0.1:${CODEBRIDGE_HUB_PORT:-8090}:8090`，并启用 `no-new-privileges:true` 与 `cap_drop: [ALL]`。
- **三种公网暴露 profile 与持久化卷**（[`deploy/hub/docker-compose.hub.yml:50-108`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/docker-compose.hub.yml#L50-L108)）：`cloudflare` profile 启动 `cloudflared`（依赖 `CF_TUNNEL_TOKEN`，在 Cloudflare Zero Trust 指向 `http://hub:8090`）；`cloudflare-quick` profile 启动 `cloudflared-quick`，通过 `network_mode: "service:hub"` 共享 `hub` 回环网络命名空间，并经 `--http-host-header localhost` 将 `Host` 重写为 `localhost` 以通过 `HostAndOriginGuard`；`caddy` profile 运行 `caddy:2-alpine` 暴露 `80/tcp`、`443/tcp`、`443/udp`，只读挂载 `../Caddyfile.hub:/etc/caddy/Caddyfile:ro` 并持久化 `caddy_data` 与 `caddy_config`。不启用 profile 时仅提供宿主机回环入口。
- **四类部署与运维入口**（按 [`deploy/hub/README.md:1-49`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/README.md#L1-L49)、[`deploy/hub/README.md:53-102`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/README.md#L53-L102)、[`deploy/hub/README.md:106-150`](https://github.com/edynasty/codebridge/blob/main/deploy/hub/README.md#L106-L150) 文档）：
  - **Docker（`deploy-docker.sh`）**：支持 `--cf-quick`、`--cf-token` + `--public-url`、`--domain` 与 `--local` 四种模式，重复运行保留 `hub_data` 卷；首次输出 `cbk_` 前缀的 `remote_ai` Bearer 令牌与 `cbenroll_` 前缀的 30 分钟 PC 配对码，日常运维经 `docker compose -f deploy/hub/docker-compose.hub.yml exec hub /codebridge-hub` 调用 `doctor`、`tokens create` 与 `enroll create`。
  - **Linux / Windows 一键脚本**：`install-linux.sh` 创建低权限用户 `codebridge-hub`、原子安装 `/usr/local/bin/codebridge-hub`、托管 `codebridge-hub` 与 `codebridge-hub-cf` 两个 systemd 服务（状态目录 `/var/lib/codebridge-hub`，支持 `--binary` 与 `--upgrade-only`）；`install-windows.ps1` 按管理员/普通用户分别安装至 `%ProgramData%\CodeBridgeHub` 或 `%LOCALAPPDATA%\CodeBridgeHub` 并注册自启计划任务；无 Go 环境目标机可先用 `make build-hub-all` 在 `dist/hub/` 预编译多平台二进制及 `SHA256SUMS.txt`。
  - **零部署内置 HTTP MCP 暴露**：在 `CodeBridge.app` 启用内置 HTTP MCP（`127.0.0.1:8090`）并切换为 `remote_ai` 令牌作用域（`local_mcp` 拒绝代理/Cloudflare 请求）后，经 `expose-cf.sh` 或 `expose-cf.ps1` 建立 Quick Tunnel 或 Named Tunnel。

## V2 Agent 插件源码包与校验流程

`deploy/agent-plugin-v2/` 是 v1.0.16 的 ChatGPT 插件与 Codex 兼容源码包，使用 `make plugin-v2`（由 `tools/pluginpack` 仅叠加部署 endpoint、App ID 与版本）打包为 ZIP，不直接编辑构建产物（[`deploy/agent-plugin-v2/README.md:1-75`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/README.md#L1-L75)）。

- **V1/V2 连接身份与构建约束**（[`deploy/agent-plugin-v2/README.md:1-75`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/README.md#L1-L75)）：V2 绑定现有 `asdk_app_6acecc3b5d488191912cbdf8414eacf2`（区别于历史 V1 绑定 `asdk_app_6ab63d167fbc819180d2386919fa3370`），已验证实时链路为 ChatGPT → OpenAI Secure MCP Tunnel → Mac `tunnel-client` → 已鉴权本地 Unix-domain-socket MCP 入口 → `codebridged`（`health` 返回 `caller_class=remote_ai`，daemon 不通过公网 TCP 监听暴露 MCP 入口）。兼容清单中的 `https://cb.edynasty.asia/mcp` 仅作打包兼容，不代表第三方 HTTP 客户端可直达 V2；插件不设置 `requires_local_executor: true`。Plugin Creator 仅可更新 Skills 与支持文档，不能修改既有 App binding、MCP 传输或 presentation；本地全量 ZIP 与线上增量 overlay 不可盲目互相覆盖。Mac App 按能力独立授权（`Shell Access…` 缺失时 `bash` 返回 `native_shell_grant_required`，另有 `Files Access…`、`Desktop Access…` 与 `Agent / Browser` 审批），无 Trusted Execution 窗口；历史 schema-11 策略在过期或撤销前仍由 daemon 强制执行。
- **清单与绑定结构**：

| 文件 | 作用与关键字段 |
|---|---|
| [`deploy/agent-plugin-v2/plugin.json:1-45`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/plugin.json#L1-L45) | Agent Plugins `1.0.0` 规范清单；`name` 为 `dev-6acecc3b5d488191912cbdf8414eacf2`，`version` 为 `1.0.16`；`extensions["com.openai"]` 定义 `interface`（`displayName: "CodeBridge"`、`brandColor: "#4d58c4"`、`logo: "./assets/logo.png"`、`capabilities: ["Read", "Write", "Execute"]`、`websiteURL`、`privacyPolicyURL` / `termsOfServiceURL` 指向 `/.well-known/codebridge-legal.txt`、`defaultPrompt`）、`apps: "./.app.json"` 与 `onboardingSkill: "./skills/codebridge-setup/SKILL.md"` |
| [`deploy/agent-plugin-v2/.codex-plugin/plugin.json:1-48`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/.codex-plugin/plugin.json#L1-L48) | Codex 兼容清单；保持相同 `name`/`version`/`interface`（增加 `homepage` 与 `mcp` 关键词），顶层显式绑定 `skills: "./skills/"`、`apps: "./.app.json"`、`mcpServers: "./.mcp.json"`，并在 `extensions["com.openai"].onboardingSkill` 指向 `./skills/codebridge-setup/SKILL.md` |
| [`deploy/agent-plugin-v2/mcp.json:1-9`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/mcp.json#L1-L9) | Agent Plugins 便携 MCP 清单；`mcpServers.codebridge.type` 为 `streamable-http`，`url` 为 `https://cb.edynasty.asia/mcp` |
| [`deploy/agent-plugin-v2/.mcp.json:1-8`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/.mcp.json#L1-L8) | Codex MCP 清单；`mcpServers.codebridge.type` 为 `http`，`url` 同为 `https://cb.edynasty.asia/mcp`（与 `mcp.json` 传输类型刻意保持不同） |
| [`deploy/agent-plugin-v2/.app.json:1-8`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/.app.json#L1-L8) | 可选 App 绑定；将 `dev-6acecc3b5d488191912cbdf8414eacf2` 映射到 `asdk_app_6acecc3b5d488191912cbdf8414eacf2` 且 `required: false`，使连接器未连接时随包 Skills 仍可用 |

- **Skills 集合与职责边界**：源码包包含 7 个 V2 Skills（`codebridge-setup`、`codebridge-projects`、`codebridge-code`、`codebridge-agent`、`codebridge-browser`、`codebridge-desktop`、`codebridge-messaging`），刻意剔除 V1 的 `codebridge-ops`、`codebridge-write` 与 `codebridge-subagent`（[`deploy/agent-plugin-v2/README.md:1-75`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/README.md#L1-L75)）；各目录均配套 `agents/openai.yaml` 声明展示名与简述，且 `assets/logo.png` 作为清单引用的图标资源随包分发：

| Skill（`display_name`） | 核心流程与约束 |
|---|---|
| `codebridge-setup`（`"Connect CodeBridge"`，[`deploy/agent-plugin-v2/skills/codebridge-setup/SKILL.md:1-16`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-setup/SKILL.md#L1-L16)、[`deploy/agent-plugin-v2/skills/codebridge-setup/agents/openai.yaml:1-3`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-setup/agents/openai.yaml#L1-L3)） | 核验 V2 App ID `asdk_app_6acecc3b5d488191912cbdf8414eacf2` 与 Secure MCP Tunnel 链路（提示旧 URL 不可当作已验证第三方 V2 端点）；依次执行 `health`、`project_list`、可选无像素采集的 `computer_displays` 与经用户授权精确绝对路径的 `project_add`；区分 ChatGPT 权限、CodeBridge 授权（Shell/Files/Desktop，无 Trusted Execution 窗口）与 macOS 隐私权限；第三方客户端（如 Muse）需独立验证 OAuth、`health.caller_class`、实际 `tools/list` 与主体隔离 |
| `codebridge-projects`（`"Manage Projects"`，[`deploy/agent-plugin-v2/skills/codebridge-projects/SKILL.md:1-15`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-projects/SKILL.md#L1-L15)、[`deploy/agent-plugin-v2/skills/codebridge-projects/agents/openai.yaml:1-3`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-projects/agents/openai.yaml#L1-L3)） | 经 `project_list` / `project_get` 发现项目，`project_add` 注册绝对 `root`（不自动授予 Agent/Browser/Computer/Shell 权限），`project_rename` / `project_remove`（仅注销并归档子会话，不删文件），`session_list` / `session_open` / `session_archive` 管理 CodeBridge 归属 `ses_...` 会话（Agent 续跑传 `continues_run_id`） |
| `codebridge-code`（`"Work on Project Code"`，[`deploy/agent-plugin-v2/skills/codebridge-code/SKILL.md:1-28`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-code/SKILL.md#L1-L28)、[`deploy/agent-plugin-v2/skills/codebridge-code/agents/openai.yaml:1-3`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-code/agents/openai.yaml#L1-L3)） | 强制使用批处理工具减少隧道往返：`batch_search`（最多 20 条并行查询）、`quick_outline`（`outline`/`skeleton`，最多 40 文件）、`read_batch`（最多 40 个切片）、原子 `apply_edits`（含 `dry_run`/`diff`/`best_effort`/`verify`）、`run_checks`（`CI=1` 并发折叠）与超过 30s 自动转后台的 `bash` + `shell_wait`（`bg_N`）；无 Shell Access 时返回 `native_shell_grant_required`；禁止主动委派 `agent_*` 或本地代理，但允许在用户明确要求构建/测试/验证代理或容器本身时执行 |
| `codebridge-agent`（`"Coding Agents (Paused)"`，[`deploy/agent-plugin-v2/skills/codebridge-agent/SKILL.md:1-15`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-agent/SKILL.md#L1-L15)、[`deploy/agent-plugin-v2/skills/codebridge-agent/agents/openai.yaml:1-3`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-agent/agents/openai.yaml#L1-L3)） | 声明本地代理工具 `agent_start`、`agent_status`、`agent_result`、`agent_cancel`、`runs_list`、`events_wait` 默认禁用（需 `-enable-agent-tools` 或 `CODEBRIDGE_ENABLE_AGENT_TOOLS=1` 显式开启），并禁止经 `bash` 启动 `omp`、`opencode`、`codex` 或后台代理任务，要求改用原生批处理代码工具 |
| `codebridge-browser`（`"Automate Browser"`，[`deploy/agent-plugin-v2/skills/codebridge-browser/SKILL.md:1-13`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-browser/SKILL.md#L1-L13)、[`deploy/agent-plugin-v2/skills/codebridge-browser/agents/openai.yaml:1-3`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-browser/agents/openai.yaml#L1-L3)） | 绑定自有 `session_id`，按 `browser_start` → `browser_navigate`（获取 `page_id`）→ `browser_observe`（获取 `observation_id`）→ `browser_act` 顺序执行，页面变更或已执行动作后须重新观察；登录交由 `browser_auth_required`（`reason: "caller_declared"`），`browser_credentials` 仅返回元数据，清理用 `browser_stop`；权限与 Shell/Files/Desktop 独立 |
| `codebridge-desktop`（`"View & Control Mac"`，[`deploy/agent-plugin-v2/skills/codebridge-desktop/SKILL.md:1-18`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-desktop/SKILL.md#L1-L18)、[`deploy/agent-plugin-v2/skills/codebridge-desktop/agents/openai.yaml:1-3`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-desktop/agents/openai.yaml#L1-L3)） | 经 `health` + `computer_displays` → `session_open` + `computer_start`（默认观察态 `input: false`，稳定 `idempotency_key`；按主体复用 Desktop Access，`desktop_access_not_granted` 为最终拒绝）→ `computer_observe`（元数据与原生图像并列返回，采集推进 controller epoch 需新 `frame_id`）→ 可选 `preview_view`（`control: false` 默认；成功仅代表 widget 引导而非 ICE/解码出帧）；预览能力一次性且绑定 nonce，`preview_nonce_mismatch` 禁止重放，app-only `preview_handoff` 仅切换只读观看而不转移输入权；物理接管/急停须在 Mac 端解除，结束时独立调用 `computer_stop` |
| `codebridge-messaging`（`"Host Messaging"`，[`deploy/agent-plugin-v2/skills/codebridge-messaging/SKILL.md:1-54`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-messaging/SKILL.md#L1-L54)、[`deploy/agent-plugin-v2/skills/codebridge-messaging/agents/openai.yaml:1-3`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/skills/codebridge-messaging/agents/openai.yaml#L1-L3)） | 支持 Mac 与 ChatGPT/Dot/子代理双向消息：入站 MCP 事件 `host.message`（可按 `channel`/`target` 过滤，由 App、`codebridged msg send` 或本地 `message_dispatch` 触发）；出站 `message_post`（必填 `summary`，支持 `channel`/`task_id`/`sender`/`status`/`payload`/`idempotency_key`，写入本地时间线并唤醒 `message_wait` 且不触发回环 webhook）；`message_get` 拉取 `truncated: true` 完整载荷或查历史；`message_dispatch`/`message_list`/`message_wait`/`message_subscriptions` 仅限 `local_mcp` |

- **静态与可选在线校验流程**（可通过 `make verify-plugin-v2` 或直接执行脚本）：
  1. **参数解析与解压**（[`deploy/agent-plugin-v2/scripts/verify-plugin.sh:1-41`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/scripts/verify-plugin.sh#L1-L41)）：接受 `[PLUGIN_ZIP] [MCP_BASE_URL] [ADMIN_PASSWORD]`；首个参数为 `.zip` 时解压到 `mktemp -d` 并在 `EXIT` 时清理；默认 `MCP_BASE=https://cb.edynasty.asia`，密码优先取参数，否则回退读取 `CODEBRIDGE_AS_ADMIN_PASSWORD`。
  2. **清单、身份与 Skills 静态断言**（[`deploy/agent-plugin-v2/scripts/verify-plugin.sh:1-41`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/scripts/verify-plugin.sh#L1-L41)、[`deploy/agent-plugin-v2/scripts/verify-plugin.sh:42-101`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/scripts/verify-plugin.sh#L42-L101)）：校验 5 份 JSON 可解析；断言 `mcp.json` 传输为 `streamable-http`、`.mcp.json` 为 `http`；断言 `.app.json` 的 ID 以 `connector_` 或 `asdk_app_` 开头且 `required` 为 `false`；断言两份 `plugin.json` 的 `onboardingSkill` 均指向 `./skills/codebridge-setup/SKILL.md` 且未设 `requires_local_executor: true`；断言插件名一致为 `dev-6acecc3b5d488191912cbdf8414eacf2`、Codex 绑定字段齐全、两份清单版本一致；校验 `skills/` 下目录集合严格等于上述 7 个 V2 Skills，且各含带 YAML frontmatter 与匹配 `name` 的 `SKILL.md` 以及含 `interface.display_name`、`interface.short_description` 的 `agents/openai.yaml`。
  3. **可选在线 MCP 契约验证**（[`deploy/agent-plugin-v2/scripts/verify-plugin.sh:103-179`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin-v2/scripts/verify-plugin.sh#L103-L179)）：未提供管理员密码时输出 `SKIP`；提供后依次调用 `POST /register`（DCR，回调 `http://127.0.0.1:57917/callback`）、`POST /authorize`（PKCE `S256`、`scope=codebridge.read`、`username=admin`）与 `POST /token` 换取 `access_token`，再对 `POST /mcp` 执行 `initialize`（`protocolVersion: "2025-06-18"`）与 `tools/list`，逐项断言必填工具集与 `inputSchema.required` 字段、断言 6 个本地 agent 工具和 4 个仅本地消息工具（`message_dispatch`、`message_list`、`message_wait`、`message_subscriptions`）未暴露、断言 `approval_decide` / `approvals_pending` / `preview_handoff` / `preview_signal` / `preview_status` / `preview_stop` 的 `_meta.ui.visibility` 为 `["app"]` 且 `preview_view` 为 `["model", "app"]`。最后汇总 `$PASS` 与 `$FAIL`，`$FAIL` 非零时返回退出码 `1`。

> 注：`/deploy/` 范围内另含 `deploy/agent-plugin/`（V1 插件）、`deploy/launchd/`、`deploy/native-files/` 与 `deploy/p27/` 目录，本文暂未展开其实现细节。
