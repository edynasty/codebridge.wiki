# CI/CD 发布流水线与桌面运维工具

> 详解 GitHub Actions 的 CI 质量门禁（ci.yml）与标签发布流水线（release.yml）、macOS 陈旧应用安全清理工具（tools/appcleanup）以及 P27 签名资格验收脚本（deploy/p27）。在调整构建矩阵、发布签名/公证逻辑、/Applications 清理护栏或 P27 独立验收包流程前应先阅读本条目。

## 流程总览

本条目覆盖三条发布与桌面运维工作流：GitHub Actions 持续集成门禁（`ci.yml`）、`v*` 标签驱动的跨平台 V1 与 macOS/Windows V2 发布流水线（`release.yml`，[`.github/workflows/release.yml:1-33`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L1-L33)、[`.github/workflows/release.yml:91-116`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L91-L116)、[`.github/workflows/release.yml:262-283`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L262-L283)、[`.github/workflows/release.yml:368-401`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L368-L401)），以及两套面向 macOS 宿主机的独立运维工具——陈旧应用安全清理 CLI（`tools/appcleanup`）与 P27 代码签名资格验收脚本（`deploy/p27`）。

```mermaid
flowchart LR
  subgraph CI["CI 门禁 (push / pull_request)"]
    C1["test (make ci)"]
    C2["race (make test-race)"]
    C3["analysis (vulncheck + staticcheck)"]
    C4["secrets (Gitleaks 8.30.1)"]
    C5["cross-build (5 平台矩阵)"]
  end

  subgraph Release["Release 发布 (tag: v*)"]
    R1["build-v1-cross (ubuntu-latest)"] -->|"release-assets-v1"| R4["publish (SHA256SUMS + gh release create)"]
    R2["build-macos-v2 (macos-latest)"] -->|"release-assets-macos-v2"| R4
    R3["build-windows-v2 (windows-latest)"] -->|"release-assets-windows-v2"| R4
  end

  subgraph Ops["macOS 桌面运维与 P27 验收"]
    O1["appcleanup (inspect / quarantine / restore / purge)"]
    O2["build-local-qualification.sh (本地签名夹具)"]
    O3["build-system-qualification.sh (P27Qualification.app)"] --> O4["run-system-qualification.sh (preflight / run / cleanup)"]
  end
```

## GitHub Actions 持续集成流程（ci.yml）

CI 在 `push` 与 `pull_request` 时触发，全部 5 个 Job 运行于 `ubuntu-latest`，使用 `actions/setup-go@v7` 安装 Go `1.26.x` 并启用模块缓存 ([`.github/workflows/ci.yml:1-40`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L1-L40))：

1. **核心测试与构建门禁（`test`）**：执行 `go mod download` 与 `make ci` ([`.github/workflows/ci.yml:1-40`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L1-L40))。`Makefile` 的 `ci` 目标依次执行 `fmt-check`（检查 `./cmd` 与 `./internal` 的 `gofmt`）、清除 9 个真实宿主/Browser/Keychain/P20/Codex 夹具环境变量后运行 `go test ./... -count=1`、`go vet ./...`、`go build ./...`、`make build`（`CGO_ENABLED=0` 构建 manager/client/doctor），并在临时目录调用 `go run ./tools/pluginpack` 验证插件打包 (`Makefile:13-63`)。
2. **竞态检测（`race`）**：执行 `make test-race` ([`.github/workflows/ci.yml:1-40`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L1-L40))，同样清除上述 9 个宿主夹具环境变量后以 `CGO_ENABLED=1 go test -race ./... -count=1` 运行全量测试 (`Makefile:13-63`)。
3. **静态分析与漏洞检查（`analysis`）**：执行 `make vulncheck staticcheck` ([`.github/workflows/ci.yml:1-40`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L1-L40))，运行固定版本的 `govulncheck@v1.9.0` 与 `staticcheck@v0.8.2` (`Makefile:13-63`)。
4. **全历史密钥扫描（`secrets`）**：以 `fetch-depth: 0` 检出完整历史，下载 Gitleaks `v8.30.1` Linux x64 归档并通过 `sha256sum --check --strict` 校验哈希后，执行 `make secrets GITLEAKS="${{ runner.temp }}/gitleaks"` ([`.github/workflows/ci.yml:41-54`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L41-L54))；`Makefile` 校验版本精确为 `8.30.1` 后，使用 `.gitleaks.toml` 与 `--ignore-gitleaks-allow --redact=100 --log-opts=--all` 扫描全量提交 (`Makefile:13-63`)。
5. **五平台交叉编译矩阵（`cross-build`）**：配置 `fail-fast: false`，覆盖 `darwin/{amd64,arm64}`、`linux/{amd64,arm64}`、`windows/amd64` 五个目标，以 `CGO_ENABLED=0` 与 `-trimpath` 编译 `./cmd/client`、`./cmd/manager`、`./cmd/doctor`（Windows 追加 `.exe` 后缀）([`.github/workflows/ci.yml:55-88`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/ci.yml#L55-L88))。

## Tag 驱动发布流水线（release.yml）

发布流水线仅在推送 `v*` 标签时触发，工作流权限声明为 `contents: write` ([`.github/workflows/release.yml:1-33`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L1-L33))，按以下顺序执行：

1. **V1 五平台二进制归档（`build-v1-cross`，`ubuntu-latest`）**：
   - 在 `Verify cross-platform Go packages` 步骤中执行 `go mod download`、`make fmt-check`，通过 `go list ./... | grep -Ev '/(cmd/codebridged|internal/daemon|internal/hostipc)(/|$)'` 排除 macOS V2 专属包后运行 `go test ${PKGS}`，最后执行 `go vet ./...` ([`.github/workflows/release.yml:1-33`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L1-L33))。
   - 以 `LDFLAGS="-s -w -X main.version=${GITHUB_REF_NAME}"`、`CGO_ENABLED=0`、`go build -trimpath` 为五个平台编译 `codebridge-client`、`codebridge-manager`、`codebridge-doctor`，附带 README.md 与 LICENSE，按平台打包为 `codebridge_${VERSION}_${GOOS}_${GOARCH}.zip`（Windows）或 `.tar.gz`（macOS/Linux），并上传 Artifact `release-assets-v1` ([`.github/workflows/release.yml:34-90`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L34-L90))。
2. **macOS V2 产物与桌面应用打包（`build-macos-v2`，`macos-latest`）**：
   - 在 `Run macOS V2 Go tests` 步骤中执行 `go mod download`，通过 `env -u` 清除 9 个宿主/夹具环境变量（`CODEBRIDGE_RUN_REAL_BROWSER_FIXTURES`、`CODEBRIDGE_A20_BRIDGE`、`CODEBRIDGE_RUN_KEYCHAIN_FIXTURES`、`CODEBRIDGE_TEST_OMP_NATIVE`、`CODEBRIDGE_RUN_P20_PHASE_C`、`CODEBRIDGE_RUN_P20_PHASE_D`、`CODEBRIDGE_RUN_P20_NATIVE`、`CODEBRIDGE_PHASE_C_NO_KEYCHAIN_TEST_MODE`、`CODEBRIDGE_CODEX_REAL_HOME`）后，以 `CGO_ENABLED=1 go test -count=1 ./internal/hostipc/... ./cmd/codebridged/... ./internal/daemon/...` 运行 macOS V2 Go 测试 ([`.github/workflows/release.yml:91-116`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L91-L116))。
   - 运行 `swift test --package-path desktop/macos` 验证 Swift 包测试 ([`.github/workflows/release.yml:91-116`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L91-L116))。
   - 以 `CGO_ENABLED=1 GOOS=darwin` 分别构建 `arm64` 与 `amd64` 的 `./cmd/codebridged`，附带 README.md 与 LICENSE 归档为 `codebridged_${VERSION}_darwin_{arm64,amd64}.tar.gz`，并将与 Runner `uname -m` 匹配的二进制复制到 `bin/codebridged` 供打包嵌入 `CodeBridge.app` ([`.github/workflows/release.yml:117-144`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L117-L144))。
   - 提取 `APP_VER="${VERSION#v}"` 与 `BUILD_NUM="${GITHUB_SHA::7}"`，根据签名 Secrets 配置走双分支打包（`build-app.sh` 细节见 `macos-desktop-app/macos-signing-and-packaging`）([`.github/workflows/release.yml:145-163`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L145-L163))：
     - **Developer ID 签名与公证分支**：当 `MACOS_CERT_P12_BASE64`、`MACOS_CERT_PASSWORD`、`MACOS_SIGN_IDENTITY` 均非空时，在 `${RUNNER_TEMP}/codebridge-signing.keychain-db` 创建临时钥匙串（随机密码，注册 `EXIT` trap 删除钥匙串与 `.p22`），导入证书并设置 `apple-tool:,apple:,codesign:` 分区权限；执行 `build-app.sh --version ... --build-number ... --daemon bin/codebridged --sign-identity ...`（若配置 `MACOS_TEAM_ID` 则追加 `--team-id`）；通过 `ditto` 暂存 `CodeBridge.app` 与 `/Applications` 软链并用 `hdiutil create -format UDZO` 生成 `CodeBridge_${VERSION}_darwin_${ARCH_TAG}.dmg`。若同时配置 `APPLE_NOTARY_APPLE_ID`、`APPLE_NOTARY_TEAM_ID`、`APPLE_NOTARY_APP_PASSWORD`，再执行 `xcrun notarytool submit ... --wait` 与 `xcrun stapler staple` ([`.github/workflows/release.yml:164-204`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L164-L204))。
     - **未签名开发降级分支**：缺少签名 Secrets 时，以 `--unsigned-dev` 调用 `build-app.sh`，用 `ditto -c -k --sequesterRsrc --keepParent` 打包 `CodeBridge_${VERSION}_darwin_${ARCH_TAG}_unsigned-dev.zip`，随后同样通过 `${RUNNER_TEMP}/dmg-stage` 暂存 `CodeBridge.app`、`/Applications` 软链及 `INSTALL-README.txt`（说明首次启动前执行 `xattr -dr com.apple.quarantine /Applications/CodeBridge.app` 及使用免费 Apple ID 本地签名构建步骤），并用 `hdiutil create -volname "CodeBridge ${VERSION}" -ov -format UDZO` 生成 `CodeBridge_${VERSION}_darwin_${ARCH_TAG}_unsigned-dev.dmg` ([`.github/workflows/release.yml:205-244`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L205-L244))。
   - 将 V2 插件模板目录打包为 `codebridge-plugin-v2-source_${VERSION}.zip`（模板结构见 `deployment-and-plugins/agent-plugin-v2`），并上传 Artifact `release-assets-macos-v2` ([`.github/workflows/release.yml:246-260`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L246-L260))。
3. **Windows V2 产物与安装程序打包（`build-windows-v2`，`windows-latest`）**：
   - 在 `Run Windows V2 Go tests` 步骤（`shell: pwsh`）中设置 `CGO_ENABLED=0`，运行 `go mod download` 与 `go vet ./...`，执行 `go test -count=1 -timeout 3m ./internal/runtime/... ./internal/hostipc/... ./internal/projectops/... ./internal/runengine/... ./desktop/windows/... ./cmd/codebridged/...`，并对 `./internal/daemon` 同样附加 `-timeout 3m` 通过 `-run` 正则筛选执行原生工具、MCP、HostIPC、控制面与运行时健康相关测试 ([`.github/workflows/release.yml:262-283`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L262-L283))。
   - 在 `Build Windows V2 desktop app, daemon, and CLI binaries` 步骤中设置 `CGO_ENABLED=0`、`GOOS=windows`、`GOARCH=amd64`，使用 `go run github.com/tc-hib/go-winres@v0.3.3 make` 读取 `winres.json` 为 `CodeBridge.exe` 生成包含多尺寸图标、DPI 清单与版本信息的资源文件；随后以 `-trimpath` 与 `-ldflags="-s -w -X main.version=$VERSION"`（桌面端额外追加 `-H=windowsgui`）构建 `codebridged.exe`、`CodeBridge.exe`、`codebridge-client.exe`、`codebridge-manager.exe`、`codebridge-doctor.exe` 至 `dist\windows-stage\` 并复制 README.md 与 LICENSE，同时将 `codebridged.exe`、`CodeBridge.exe`、README.md 与 LICENSE 压缩为便携归档 `dist\codebridged_${VERSION}_windows_amd64.zip` ([`.github/workflows/release.yml:284-318`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L284-L318))。
   - 在 `Package Windows Inno Setup installer (.exe)` 与 `Upload Windows V2 release assets` 步骤中，将 `APP_VER` 规范化为四段版本号 `$NUMERIC_VER`（若匹配 `^\d+\.\d+\.\d+$` 则追加 `.0`，否则回退为 `0.3.0.0`），在 `PATH` 与 `ProgramFiles(x86)` / `ProgramFiles` 下查找 `ISCC.exe`（缺失时通过 `choco install innosetup -y --no-progress` 安装），传入版本与目录宏编译 `CodeBridge.iss` 生成并校验 `dist\CodeBridge_${VERSION}_windows_amd64_setup.exe`，最后通过 `actions/upload-artifact@v4` 将 `dist/*.exe` 与 `dist/*.zip` 上传为 Artifact `release-assets-windows-v2` ([`.github/workflows/release.yml:319-366`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L319-L366))。
4. **产物汇总、校验和与 Release 创建（`publish`，`ubuntu-latest`）**：
   - 等待 `build-v1-cross`、`build-macos-v2` 与 `build-windows-v2` 均成功后，下载全部 Artifact 并将 `release-assets-v1`、`release-assets-macos-v2` 与 `release-assets-windows-v2` 合并至 `release-dist/`，运行 `sha256sum * > SHA256SUMS`，最后通过 `gh release create "${GITHUB_REF_NAME}" release-dist/* --verify-tag --generate-notes --title "CodeBridge ${GITHUB_REF_NAME}"` 发布 GitHub Release ([`.github/workflows/release.yml:368-401`](https://github.com/edynasty/codebridge/blob/main/.github/workflows/release.yml#L368-L401))。

## RepoWiki 知识库同步流水线（sync-wiki.yml）

`Sync RepoWiki to GitHub Wiki` 工作流负责将仓库内已发布的 RepoWiki 条目自动渲染并同步到 GitHub Wiki，按以下流程执行：

1. **触发条件、权限与并发锁**：在推送至 `main` 或 `master` 分支且变更路径命中 .rwiki/knowledge/**、.rwiki/config.yaml 或 `.github/workflows/sync-wiki.yml` 时触发，也支持 `workflow_dispatch` 手动触发；工作流声明 `contents: write` 权限与 `concurrency` 锁（`group: sync-github-wiki`、`cancel-in-progress: false`），确保同步任务串行完成 (`.github/workflows/sync-wiki.yml:1-53`)。
2. **条目存在性检查与 Wiki 仓库浅克隆**：`sync-wiki` Job 运行于 `ubuntu-latest`，先使用 `actions/checkout@v4` 检出主仓库，再检查 .rwiki/knowledge 目录下是否存在 `.md` 文件并写入输出变量 `has_entries`；仅当 `has_entries == 'true'` 时，使用 `secrets.GITHUB_TOKEN` 将 `${GITHUB_REPOSITORY}.wiki.git` 浅克隆（`--depth 1`）至 `_wiki_repo`，克隆失败时在错误日志中通过 `sed` 对令牌脱敏并提示需先在仓库 `Settings -> Features -> Wikis` 启用 Wiki 且在 Web UI 创建至少一个初始页面 (`.github/workflows/sync-wiki.yml:1-53`)。
3. **环境变量与 Frontmatter 解析**：`Render RepoWiki entries for GitHub Wiki` 步骤运行内联 Python 脚本，读取 `REPO_SLUG`、`SERVER_URL`、`REF_NAME`、`COMMIT_SHA` 并截取 7 位 `SHORT_SHA`（缺失时回退 `local`），定义条目类型排序常量 `KIND_ORDER`（依次为 `overview`、`architecture`、`module`、`interface`、`workflow`、`invariant`、`decision`、`testing`、`troubleshooting`、`lesson`）与引号解析函数 `unquote_yaml` (`.github/workflows/sync-wiki.yml:54-104`)；随后 `parse_entry` 遍历全部 `.md` 条目提取路径衍生的 `rel_id` 及 YAML Frontmatter 中的 `id`、`kind`、`title`、`summary`（支持单/双引号与 `|`、`>`、`|-`、`>-` 多行块）和 `related`（行内 `[...]` 或缩进 `- ` 列表），缺失 `title` 时回退正文首行 H1 标题或 `rel_id` (`.github/workflows/sync-wiki.yml:105-166`)。
4. **Wiki 页面别名映射与源码引用链接化**：`page_slug` 将 `overview` 映射为 `Home`，其余条目 ID 中的 `/` 替换为 `--`；`linkify_citations` 在跳过 3 个反引号或 `~~~` 围栏代码块后，通过正则 `CITATION_RE` 匹配 `` `path:start(-end)` `` 引用，校验路径不越出 `REPO_ROOT` 且目标文件存在，仅在 `REPO_SLUG` 非空时重写为指向 `{SERVER_URL}/{REPO_SLUG}/blob/{REF_NAME}/{encoded_path}#L{start}(-L{end})` 的 Markdown 链接 (`.github/workflows/sync-wiki.yml:168-205`)。
5. **目录树排序与单页渲染**：`sort_key` 将 `overview` 与 `architecture` 置顶，其余条目按 `KIND_ORDER` 与 `id` 排序；含 `/` 的子条目归属到匹配的顶级 `parent_id` 下，无父条目者归入 `orphan_nested` 并按首段前缀加粗分组；`render_catalog_tree` 生成嵌套 Markdown 导航列表，`render_entry_page` 组装 H1 标题、`> summary` 引用块、链接化正文及 `## Related Pages` 关联页面列表（过滤自身与无效 ID）(`.github/workflows/sync-wiki.yml:207-274`)。
6. **多页面输出、过期页面清理与推送**：脚本为非 `overview` 条目生成 `{page_slug}.md`，生成整合 `overview` 与 `## Wiki Catalog` 的 `Home.md`（无 `overview` 时使用仓库名标题）、含 `### Navigation` 的 `_Sidebar.md` 及带 UTC 时间与 `SHORT_SHA` 的 `_Footer.md`；随后读取上次写入的 `.rwiki-wiki-manifest.json`，跳过含 `/` 或 `..` 的非法文件名并删除已不在 `generated_files` 中的旧页面，更新清单后由 `Commit and push to GitHub Wiki` 步骤在 `_wiki_repo` 目录检查 `git status --porcelain`，若有变更则以 `github-actions[bot]` 身份提交 `docs(wiki): sync RepoWiki (${GITHUB_SHA::7})` 并执行 `git push` (`.github/workflows/sync-wiki.yml:276-339`)。

## macOS 陈旧应用安全清理工具（tools/appcleanup）

`tools/appcleanup` 用于在不触碰正式 `/Applications/CodeBridge.app` 的前提下，检查、隔离、恢复和清除残留的临时或回滚应用包。核心 `engine` 结构体通过可注入的进程、文件、时钟与 PID 钩子驱动四类子命令，默认 `--root=/Applications`、`--quarantine-root=~/Library/Caches/com.codebridge.app/app-cleanup`、`--reference-root=~/Library/LaunchAgents` ([`tools/appcleanup/main.go:27-91`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L27-L91)、[`tools/appcleanup/main.go:625-639`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L625-L639))。

### 多重防误删护栏

- **候选路径与命名白名单（`resolveCandidate`、`allowedCandidateName`）**：必须显式传入 `--candidate`；拒绝空路径、超出 `--root` 的路径及嵌套子路径（须为 `--root` 直接子项）；硬编码拒绝 `CodeBridge.app`（`protectedAppName`）；默认拒绝回滚包 `.CodeBridge.app.previous`，仅在传入 `--allow-rollback` 时允许；其余名称须以 `.CodeBridge` 开头且以 `.app` 结尾；通过 `lstat` 拒绝任何软链接 ([`tools/appcleanup/main.go:112-181`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L112-L181))。
- **运行中进程检测（`defaultProcesses`、`runningPIDs`）**：调用 `ps -axo pid=,command=` 检查全部进程，命令行等于候选路径或以 `<path>/` 为前缀时记录 `RunningPIDs` 并拒绝隔离 ([`tools/appcleanup/main.go:112-181`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L112-L181)、[`tools/appcleanup/main.go:183-255`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L183-L255))。
- **运维配置引用扫描（`references`）**：遍历 `--reference-root` 下不超过 `maxReferenceFile`（2 MiB）的非忽略文件，检测文件内容是否包含完整候选路径或 basename，任一命中即阻断隔离；可通过 `--ignore-reference` 排除指定文件 ([`tools/appcleanup/main.go:257-308`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L257-L308))。
- **正式应用双检（`requireFormalApp`）**：`quarantine` 在移入隔离区前与全部移动完成后各校验一次 `<root>/CodeBridge.app` 目录存在，移动后若缺失立即触发回滚 ([`tools/appcleanup/main.go:310-346`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L310-L346)、[`tools/appcleanup/main.go:347-403`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L347-L403))。
- **隔离批次约束（`resolveBatch`）**：`restore` 与 `purge` 仅接受 `--quarantine-root` 下的直接子目录且名称匹配 `batchNamePattern`（`^\d{8}T\d{6}Z-\d+$`），并要求 `.codebridge-app-cleanup.json` 清单存在 ([`tools/appcleanup/main.go:27-91`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L27-L91)、[`tools/appcleanup/main.go:183-255`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L183-L255)、[`tools/appcleanup/main.go:405-463`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L405-L463))。

### 子命令执行流程与注意事项

1. **`inspect`**：逐项调用 `inspect` 解析候选；不存在时幂等返回 `Present: false`；存在时校验为目录，统计 `dirSize`，通过 `bundleMetadata` 从 `Contents/Info.plist` 正则提取 `CFBundleIdentifier`、`CFBundleShortVersionString`、`CFBundleVersion`，并报告运行 PID 与引用路径（支持 `--json`）([`tools/appcleanup/main.go:183-255`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L183-L255)、[`tools/appcleanup/main.go:465-496`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L465-L496)、[`tools/appcleanup/main.go:520-597`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L520-L597))。
2. **`quarantine`**：先对全部候选执行 `inspect`（均不存在时幂等返回）；拦截运行中、被引用或缺少正式应用的场景；支持 `--dry-run` 仅检查不移动；实际隔离时创建 `0700` 批次目录 `<YYYYMMDDTHHMMSSZ>-<pid>` 并逐个 `rename`，若任一步移动失败、二次 `requireFormalApp()` 失败或写入 `0600` 权限 `.codebridge-app-cleanup.json` 失败，则逆序 `rename` 回滚并删除空批次目录 ([`tools/appcleanup/main.go:310-346`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L310-L346)、[`tools/appcleanup/main.go:347-403`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L347-L403))。
3. **`restore`**：校验批次目录并解析清单，确认 `doc.Root == e.root`，对每条记录以 `resolveCandidate(entry.Original, true)` 复核并确认隔离源存在且目标位置为空（拒绝覆盖），全部通过后依次 `rename` 恢复；中途失败时逆序重新移回隔离区；全部成功后移除批次目录 ([`tools/appcleanup/main.go:405-463`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L405-L463))。
4. **`purge`**：校验批次路径；批次已不存在时幂等返回；存在时确认 `.codebridge-app-cleanup.json` 存在且非目录后调用 `removeAll` 删除 ([`tools/appcleanup/main.go:405-463`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L405-L463))。
5. **CLI 行为细节与测试**：`main` 在 `fs.Parse(os.Args[2:])` 之前已执行 `if len(referenceRoots) == 0` 追加 `defaultReferenceRoot()`，因此额外传入 `--reference-root` 是追加扫描根目录而非替换默认 `~/Library/LaunchAgents`；参数或 `inspect` 校验失败退出码为 `2`，`quarantine`/`restore`/`purge` 运行时失败退出码为 `1` ([`tools/appcleanup/main.go:520-597`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main.go#L520-L597))。配套单测覆盖非法路径/软链/回滚 opt-in、运行进程与引用阻断、隔离清除幂等性、移动失败回滚、缺正式应用拦截、`restore` 还原、未标记或越界批次拒绝 `purge`、忽略引用白名单、缺失候选 `inspect` 幂等返回与命名白名单校验 ([`tools/appcleanup/main_test.go:47-113`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main_test.go#L47-L113)、[`tools/appcleanup/main_test.go:115-189`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main_test.go#L115-L189)、[`tools/appcleanup/main_test.go:191-246`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main_test.go#L191-L246)、[`tools/appcleanup/main_test.go:248-273`](https://github.com/edynasty/codebridge/blob/main/tools/appcleanup/main_test.go#L248-L273))。

## P27 签名资格验收脚本（deploy/p27）

`deploy/p27` 是供操作员在真实 macOS 证书环境下手动执行的验收脚本，均开启 `set -euo pipefail` 与 `umask 077`，仅编译和签名 `/private/tmp` 下的全新独立验收产物，绝不重签或修改产品包（安全信任模型见 `host-ipc-protocol/swift-session-and-peer-trust`，总体测试分层见 `testing-and-verification`）：

1. **本地签名夹具构建（`build-local-qualification.sh`）**：
   - 校验 `--sign-identity`（非空且不得为 ad-hoc `-`）和 `--team-id`（严格匹配 `^[A-Z0-9]{10}$`，非法则退出码 `64`），在规范路径 `/private/tmp/cbp27-build.XXXXXXXX` 创建 `0700` 非软链输出目录 ([`deploy/p27/build-local-qualification.sh:1-42`](https://github.com/edynasty/codebridge/blob/main/deploy/p27/build-local-qualification.sh#L1-L42))。
   - 通过 `xcrun swiftc` 编译静态库 `libCodeBridgeIPC.a` 及夹具 `p27-signed-credentials`（由 `SignedCredentialQualificationFixture.swift` 链接 `Foundation` 与 `Security`），通过 `go test -c` 生成 `./internal/daemon` 测试二进制 `p27-daemon.test`。
   - 使用 `codesign --force --options runtime --timestamp=none` 分别以 `com.codebridge.app` 和 `com.codebridge.daemon` 签名两份产物并执行 `codesign --verify --strict`，最后打印输出目录与期望 Team ID（注明 `tests_not_run=true keychain=false`，由运行时双向对端检查强制验证 Team ID）([`deploy/p27/build-local-qualification.sh:1-42`](https://github.com/edynasty/codebridge/blob/main/deploy/p27/build-local-qualification.sh#L1-L42))。
2. **系统级验收应用包构建（`build-system-qualification.sh`）**：
   - 必选 `--sign-identity`、`--team-id`；可选 `--foreign-sign-identity` 与 `--foreign-team-id`——若传入任一项则两者须均有效且 `foreign_team != team`（否则退出码 `64`），若均省略则默认复用主签名身份与 Team ID ([`deploy/p27/build-system-qualification.sh:1-51`](https://github.com/edynasty/codebridge/blob/main/deploy/p27/build-system-qualification.sh#L1-L51))。
   - 在 `/private/tmp/cbp27-system-build.XXXXXXXX`（`0700`）创建 `P27Qualification.app`，用 `plutil` 写入 `Info.plist`：`CFBundleIdentifier=com.codebridge.app`、`CFBundleExecutable=P27Qualification`、`CFBundlePackageType=APPL`、`CFBundleVersion=1`、`CodeBridgeExpectedTeamIdentifier`、`CodeBridgeExpectedForeignTeamIdentifier`。
   - 带 `-D P27_SYSTEM_QUALIFICATION` 编译 `CodeBridgeIPC` 及驱动主程序 `P27Qualification`（源码包含 `DaemonInstaller.swift` 与 `P27SystemQualificationDriver.swift`）；用 `go build -tags p27qualification ./cmd/p27qualification` 构建 `Contents/Resources/DaemonPayload/codebridged` 并以主身份签名为 `com.codebridge.daemon`。
   - 将 `codebridged` 复制为 `Contents/Resources/p27-identity-helper`，用 `$foreign_identity` 签名为 `com.codebridge.p27.identity-helper`；最后以主身份将外层 `P27Qualification.app` 签名为 `com.codebridge.app`，并对应用包与 `DaemonPayload/codebridged` 执行 `codesign --verify --strict`。输出明确提示：`keychain` 验收要求主签名使用 Developer ID Application 且配以不同 Team ID 的 Developer ID 外部助手，Apple Development 仅能验证 `memory` 模式 ([`deploy/p27/build-system-qualification.sh:1-51`](https://github.com/edynasty/codebridge/blob/main/deploy/p27/build-system-qualification.sh#L1-L51))。
3. **受控运行与目录清理（`run-system-qualification.sh`）**：
   - 严格要求 3 个位置参数 `<app> <mode> <target>`（否则退出码 `64`），强制校验 `<app>` 位于 `/private/tmp/cbp27-system-build.*/P27Qualification.app`、为非软链目录且通过 `codesign --verify --strict` ([`deploy/p27/run-system-qualification.sh:1-17`](https://github.com/edynasty/codebridge/blob/main/deploy/p27/run-system-qualification.sh#L1-L17))。
   - 通过 `exec /usr/bin/env -i PATH=/usr/bin:/bin` 在洁净环境中执行 `P27Qualification`：
     - **受控清理**：`<mode>` 为 `--cleanup-owned-root` 时，`<target>` 必须匹配 `/private/tmp/cbp27-system.*` 且为非软链目录，防止越界删除。
     - **资格验收**：`<mode>` 仅允许 `--preflight` 或 `--run`，`<target>` 仅允许 `memory` 或 `keychain` ([`deploy/p27/run-system-qualification.sh:1-17`](https://github.com/edynasty/codebridge/blob/main/deploy/p27/run-system-qualification.sh#L1-L17))。
