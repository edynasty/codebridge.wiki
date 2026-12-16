# 插件打包工具与 V1 候选插件包

> 覆盖基于 tools/pluginpack 的声明式插件叠加打包机制与 deploy/agent-plugin 受检入插件源包的双端清单、三条客户端发现链路、技能包约定及 verify-plugin.sh 校验流程。 在修改插件构建规则、清单字段、技能说明或发布前验证脚本时应先阅读本条目。

## 职责与边界

本模块由两部分组成：

1. **声明式打包工具（`tools/pluginpack`）**：以受检入的插件目录为单一事实来源（默认 `deploy/agent-plugin`，可通过 `-package-dir` 指向其他符合同结构的源包目录，如 `deploy/agent-plugin-v2`），仅在内存中叠加部署期差异字段（版本号、MCP 端点与可选的 ChatGPT app 映射），再输出目录或确定性排序的 `.zip` 归档（[`tools/pluginpack/main.go:1-47`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L47)、[`tools/pluginpack/main.go:49-72`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L49-L72)）。
2. **受检入插件源包（`deploy/agent-plugin`）**：维护面向 Portable Agent Plugins、Codex Desktop 与 ChatGPT Web 的双端清单、图标资源、三份模型技能文档及校验脚本。需要注意的是，尽管本目录历史上对应早期 V1 插件包路径，但当前受检入的文档、清单与技能已演进为单机统一 V2 Daemon 候选包（双清单为 `version: "2.2.0"`，使用原生 Pi 七工具而非 V1 的 device/workspace 模型），同时局部仍存在与旧 V1 校验列表未完全同步的漂移项（[`deploy/agent-plugin/README.md:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L43)、[`deploy/agent-plugin/plugin.json:1-44`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/plugin.json#L1-L44)、[`deploy/agent-plugin/scripts/verify-plugin.sh:72-120`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/scripts/verify-plugin.sh#L72-L120)）。

本模块不负责构建或运行远程 MCP 服务端本身（参见 `modules/daemon`），也不直接操作 ChatGPT/Codex 平台侧的注册或缓存刷新；变更 `deploy/agent-plugin` 目录文件不会自动更新已安装的插件或运行中的 Tunnel（[`deploy/agent-plugin/README.md:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L43)、[`deploy/agent-plugin/README.md:44-83`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L44-L83)）。

## 声明式叠加打包机制（`tools/pluginpack`）

### 打包流程与数据流

```mermaid
flowchart LR
  CLI["main() CLI Flags"] --> Val["validateMCPURL / normalizeAppID / pluginIdentity"]
  Src["PackageDir (default deploy/agent-plugin)"] --> Walk["WalkDir: copy non-manifests, skip .DS_Store"]
  Src --> ReadM["readManifest() 5 manifests"]
  Val --> Overlay["buildFiles() declarative overlay"]
  Walk --> Overlay
  ReadM --> Overlay
  Overlay --> OutDir["writeFiles() -> directory"]
  Overlay --> OutZip["writeZip() + zipOrder() -> .zip"]
  OutZip --> Web["ChatGPT Web (.codex-plugin + .app.json)"]
  OutZip --> Codex["Codex Desktop (.codex-plugin + .mcp.json)"]
  OutZip --> Port["Portable Agent Plugins (plugin.json + mcp.json)"]
```

### CLI 参数与退出码

`main` 定义 5 个 `flag` 参数（[`tools/pluginpack/main.go:49-72`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L49-L72)）：

- `-mcp-url`（必填）：公开的 CodeBridge MCP 端点（例如 `https://codebridge.example.com/mcp`）。
- `-app-id`（可选）：ChatGPT 已注册 MCP 技术 ID（支持 `plugin_asdk_app_...` 或 `asdk_app_...` 等前缀）。未提供时仅产出 Portable/Codex 包并省略 `.app.json`。
- `-out`（默认 `dist/codebridge-plugin`）：输出目录，或以 `.zip`（不区分大小写）结尾的归档文件路径。
- `-version`（默认空）：覆盖包版本；为空时自动回退读取源包 `plugin.json` 的 `version`，避免重打包时静默降级版本（[`tools/pluginpack/main.go:76-134`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L76-L134)）。
- `-package-dir`（默认 `defaultPackageDir = "deploy/agent-plugin"`）：受检入源包目录，非空必填（[`tools/pluginpack/main.go:27-47`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L27-L47)、[`tools/pluginpack/main.go:76-134`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L76-L134)）。

`buildFiles` 校验或清单解析失败时退出码为 `2`，`writeFiles` 写入失败时退出码为 `1`（[`tools/pluginpack/main.go:49-72`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L49-L72)）。

### 输入校验与身份一致性

- **`validateMCPURL`**（[`tools/pluginpack/main.go:260-299`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L260-L299)）：去除首尾空白，要求非空且经 `url.Parse` 解析后满足 `u.Scheme == "https"`、`u.Hostname() != ""`，禁止携带凭据（`u.User != nil`）、查询参数（`u.RawQuery != ""`）或片段（`u.Fragment != ""`）；去除路径末尾 `/` 后必须以 `/mcp` 结尾，并返回去尾斜杠后的规范化 URL。
- **`normalizeAppID`**（[`tools/pluginpack/main.go:260-299`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L260-L299)）：允许为空；若以 `plugin_asdk_app_` 开头则剥离 `plugin_` 前缀归一化为 `asdk_app_`；最终必须匹配正则 `appIDPattern`：`^(asdk_app_|connector_|templated_apps_)[A-Za-z0-9][A-Za-z0-9_-]*$`（[`tools/pluginpack/main.go:1-47`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L47)）。
- **`pluginIdentity`**（[`tools/pluginpack/main.go:204-258`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L204-L258)）：读取源包内 `plugin.json` 与 `.codex-plugin/plugin.json` 的 `name` 字段，要求二者均非空且严格相等，返回值将作为 `.app.json` 中 `apps.<pluginName>` 的映射键。

### 清单叠加矩阵与确定性输出

`manifests` 映射固定声明 5 个会被重新生成的清单路径，其余所有非目录文件经 `filepath.WalkDir` 原样拷贝（自动跳过 `.DS_Store`），从而确保文案、品牌色、图标、技能与脚本全部以源包为单一事实来源（[`tools/pluginpack/main.go:1-47`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L47)、[`tools/pluginpack/main.go:76-134`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L76-L134)）：

| 清单文件 | 注入/覆写行为 | 无 `-app-id` 时的行为 |
| --- | --- | --- |
| `plugin.json` | 覆写 `version`；经 `nestedObject` 设置 `extensions.com.openai.apps = "./.app.json"` | 覆写 `version`；删除顶层 `apps` 及 `extensions.com.openai.apps` |
| `.codex-plugin/plugin.json` | 覆写 `version`；设置顶层 `apps = "./.app.json"` | 覆写 `version`；删除顶层 `apps` |
| `mcp.json` | 仅覆写 `mcpServers.codebridge.url`；保留原有 `type` 等字段 | 同左 |
| `.mcp.json` | 仅覆写 `mcpServers.codebridge.url`；保留原有 `type` 等字段 | 同左 |
| `.app.json` | 读取源模板并设置 `apps.<pluginName>.id = appID` | 不输出该文件，避免悬空引用 |

上述叠加均通过 `readManifest`、`nestedObject` 与 2 空格缩进加尾换行的 `marshalJSON` 完成（[`tools/pluginpack/main.go:136-202`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L136-L202)、[`tools/pluginpack/main.go:204-258`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L204-L258)、[`tools/pluginpack/main.go:260-299`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L260-L299)）。

输出由 `writeFiles` 分派（[`tools/pluginpack/main.go:301-360`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L301-L360)）：

- **目录模式**：直接创建父目录（`0o755`）并写入文件（`0o644`）。
- **ZIP 模式（`writeZip`）**：使用 `zipOrder` 排序所有条目——属于 `manifests` 的文件以 `"0" + name` 排在前面，其余文件以 `"1" + name` 按词典序紧随其后，写入内存缓冲后一次性落盘，保证归档内文件顺序确定。

## 双端清单与三条发现链路（`deploy/agent-plugin`）

源包同时维护 Portable Agent Plugins 与 Codex 兼容两套清单，服务三类消费端（[`deploy/agent-plugin/README.md:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L43)）：

| 消费端 | 入口与绑定链 | MCP 传输与发现来源 |
| --- | --- | --- |
| **ChatGPT Web** | `.codex-plugin/plugin.json` -> `apps: "./.app.json"` -> 已注册技术 ID | 通过平台关联的 Tunnel/connector 走 MCP `tools/list`，**不读取 `.mcp.json`** |
| **Codex Desktop** | `.codex-plugin/plugin.json` -> `mcpServers: "./.mcp.json"`（同时绑定 `skills: "./skills/"`） | `.mcp.json` 中 `mcpServers.codebridge.type = "http"`（[`deploy/agent-plugin/.mcp.json:1-8`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/.mcp.json#L1-L8)） |
| **Portable Agent Plugins** | 根目录 `plugin.json` + `mcp.json` | `mcp.json` 中 `mcpServers.codebridge.type = "streamable-http"`（[`deploy/agent-plugin/mcp.json:1-9`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/mcp.json#L1-L9)） |

关键受检入清单内容：

- [`deploy/agent-plugin/plugin.json:1-44`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/plugin.json#L1-L44)：声明 `$schema`（Agent Plugins 1.0.0）、固定插件 `name`（`dev-<hex>` 身份）、`version: "2.2.0"`，并在 `extensions.com.openai` 下承载 `interface`（`displayName`、`shortDescription`、`longDescription`、`capabilities: ["Read", "Write", "Execute"]`、`defaultPrompt`、`brandColor`、`logo: "./assets/logo.png"`）与 `apps: "./.app.json"`。
- [`deploy/agent-plugin/.codex-plugin/plugin.json:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/.codex-plugin/plugin.json#L1-L43)：保持与 `plugin.json` 相同的 `name`、`version: "2.2.0"` 与 `interface` 字段，同时在顶层绑定 `skills: "./skills/"`、`apps: "./.app.json"` 与 `mcpServers: "./.mcp.json"`。
- [`deploy/agent-plugin/.app.json:1-7`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/.app.json#L1-L7)：保存 `apps.<pluginName>.id` 映射结构，供 `pluginpack` 在传入 `-app-id` 时叠加覆写。

## 技能包约定（`skills`）

源包内置三份以 YAML front-matter（`name`、`description`）声明的技能文档，作为模型调用已发现工具的操作规范，且要求与实际工具 Schema 保持同步（[`deploy/agent-plugin/README.md:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L43)）：

- **`codebridge-ops`**（[`deploy/agent-plugin/skills/codebridge-ops/SKILL.md:1-91`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/skills/codebridge-ops/SKILL.md#L1-L91)）：通用诊断与运行边界。要求先调用 `health` 且仅使用已发现工具；明确单机 V2 原生 Pi 七工具（`read`/`write`/`edit`/`bash`/`grep`/`find`/`ls`）无设备/工作区发现流程；区分 `bash` 的 project-scoped 沙箱授权（`sandbox-exec` 限制 Project roots 与隔离 HOME/TMP，默认断网）与历史 full-user 无沙箱授权；说明 Trusted Unattended 策略上限与显式 deny 优先；界定 Managed Browser（需父 `session_id`，使用 `browser_observe` 与目标引用 `browser_act`，禁止原始 JS/选择器/cookie）以及 Computer 的持久 Desktop Access 授权（缺失返回 `desktop_access_not_granted`，不走临时审批）；禁止模型调用 UI-only 审批工具（`approval_decide`、`approvals_pending`）或读取隐藏 `_meta` token。
- **`codebridge-write`**（[`deploy/agent-plugin/skills/codebridge-write/SKILL.md:1-51`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/skills/codebridge-write/SKILL.md#L1-L51)）：原生 UTF-8 文件变更规范。要求使用绝对路径，`write {path, content}` 不自动建父目录，`edit {path, edits:[{oldText,newText}]}` 要求每个匹配唯一且区间不重叠；明确不存在 `preview`、`confirm`、`checkpoint_id`、多文件事务或删除工具；规定遇到 `mutation.committed=true` 且 `commit_uncertain` 时必须重读对账再重试；标注单文件上限 512 KiB、分页读取上限 64 KiB 以及 ACL/xattrs/hardlink 边界；要求将 Project 级补丁工具（`project_read`/`project_write`/`apply_patch`/`rollback_patch`/`checkpoint`）与原生文件授权严格隔离。
- **`codebridge-subagent`**（[`deploy/agent-plugin/skills/codebridge-subagent/SKILL.md:1-67`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/skills/codebridge-subagent/SKILL.md#L1-L67)）：持久本地 Agent Run 规范。要求仅使用已发现的 V2 工具（`agent_start`、`agent_status`、`agent_result`、`agent_cancel`、`runs_list`），明确无 V1 的 `agents_list`、同步 `agent`、`agent_runs` 或 `permission_grant`；`agent_start` 依赖已有 `project_id`、调用方持有的 `session_id`、显式 provider/autonomy 与 `idempotency_key`（断连不重复发起）；续跑通过在新的 `agent_start` 传入 `continues_run_id` 复用原生 ProviderSession；明确 `events_wait` 为 UI-only 且 P20 `browser_executor` 保持独立发布门禁。

## 清单与端到端校验（`verify-plugin.sh` 与单元测试）

### `deploy/agent-plugin/scripts/verify-plugin.sh`

脚本接受可选参数 `[MCP_BASE_URL]`（默认 `https://cb.edynasty.asia`）与 `[ADMIN_PASSWORD]`（或环境变量 `CODEBRIDGE_AS_ADMIN_PASSWORD`），分静态与实时两阶段校验，任一项失败则以非零状态退出（[`deploy/agent-plugin/scripts/verify-plugin.sh:1-71`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/scripts/verify-plugin.sh#L1-L71)、[`deploy/agent-plugin/scripts/verify-plugin.sh:72-120`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/scripts/verify-plugin.sh#L72-L120)）：

1. **静态清单一致性校验**（[`deploy/agent-plugin/scripts/verify-plugin.sh:1-71`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/scripts/verify-plugin.sh#L1-L71)）：
   - 校验 5 个 JSON 清单（`plugin.json`、`mcp.json`、`.mcp.json`、`.app.json`、`.codex-plugin/plugin.json`）存在且可解析。
   - 校验传输协议：`mcp.json` 为 `streamable-http`，`.mcp.json` 为 `http`。
   - 校验 `.app.json` 中固定插件标识对应的 `id` 以 `connector_` 或 `asdk_app_` 开头。
   - 校验 `plugin.json`、`.codex-plugin/plugin.json` 的 `name` 与 `.app.json` 的键均为固定的插件标识，且两份 `plugin.json` 的 `version` 一致。
   - 校验 `.codex-plugin/plugin.json` 正确绑定 `apps: "./.app.json"`、`skills: "./skills/"`、`mcpServers: "./.mcp.json"`。
   - 校验 `codebridge-ops`、`codebridge-write`、`codebridge-subagent` 三份 `SKILL.md` 存在且具备匹配 `name:` 的 YAML front-matter。
2. **实时 MCP 端到端校验**（提供管理员密码时执行，[`deploy/agent-plugin/scripts/verify-plugin.sh:72-120`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/scripts/verify-plugin.sh#L72-L120)）：
   - 依次完成 OAuth DCR（`POST /register`）、PKCE S256 授权（`POST /authorize`，`scope=codebridge.read`）与令牌交换（`POST /token`）。
   - 携带 Bearer Token 调用 `POST /mcp` 的 `initialize`（`protocolVersion: "2025-06-18"`）与 `tools/list`，检查工具名称暴露并解析 JSON/SSE 响应，断言遗留原生文件 `list` 别名不存在。

### 打包单元测试（`tools/pluginpack/main_test.go`）

单元测试直接以 `../../deploy/agent-plugin` 为夹具验证核心不变量（[`tools/pluginpack/main_test.go:12-99`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L12-L99)、[`tools/pluginpack/main_test.go:101-175`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L101-L175)、[`tools/pluginpack/main_test.go:177-270`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L177-L270)）：

- `TestBuildFilesWithChatGPTApp` / `TestBuildFilesWithoutAppOmitsChatGPTMapping`：验证带/不带 `-app-id` 时 `plugin_asdk_app_` 归一化、`.app.json` 产出及双清单 `apps` 字段的注入与清除。
- `TestBuildFilesCarriesCheckedInPackage` / `TestBuildFilesDefaultsToCheckedInVersion`：验证 `interface` 元数据、非清单文件（含 3 份 `SKILL.md`、`verify-plugin.sh`、`deploy/agent-plugin/README.md` 与 logo）完整继承，以及空 `Version` 回退源包版本。
- `TestMCPManifestsKeepTheirSpecTransports` / `TestRejectsUnsafeOrWrongMCPURL` / `TestWriteZipContainsExpectedFiles` / `TestPluginIdentityRejectsMismatchedManifestNames`：验证双传输协议保留、非法 URL 拒绝、ZIP 完整性与双清单 `name` 不一致拦截。

典型打包命令与校验命令（[`deploy/agent-plugin/README.md:44-83`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L44-L83)）：

- 打包：`go run ./tools/pluginpack -mcp-url "$APPROVED_MCP_URL" -app-id "$EXISTING_REGISTERED_APP_ID" -out /tmp/codebridge-unified-plugin.zip`
- 单元测试：`go test ./tools/pluginpack/...`
- 源包静态校验：`bash deploy/agent-plugin/scripts/verify-plugin.sh`

## 扩展点与常见坑点

- **扩展新插件源包**：只需提供包含 5 个清单结构且 `plugin.json` 与 `.codex-plugin/plugin.json` `name` 一致的目录，并通过 `-package-dir` 传入 `tools/pluginpack`，无需新增第二套打包流程（[`tools/pluginpack/main.go:49-72`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L49-L72)、[`deploy/agent-plugin/README.md:44-83`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L44-L83)）。
- **源包内部版本与工具列表漂移（重要坑点）**：
  - [`deploy/agent-plugin/plugin.json:1-44`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/plugin.json#L1-L44) 与 [`deploy/agent-plugin/.codex-plugin/plugin.json:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/.codex-plugin/plugin.json#L1-L43) 当前为 `version: "2.2.0"`，而 [`deploy/agent-plugin/README.md:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L43) 标题仍标注 `候选 v2.1.0`。
  - [`deploy/agent-plugin/scripts/verify-plugin.sh:72-120`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/scripts/verify-plugin.sh#L72-L120) 在开启实时校验时仍断言 V1 工具集合（含 `list_devices`、`list_workspaces`、`permission_grant`、`agents_list`、`agent`、`agent_runs`），与同目录 V2 README 及 `skills/*/SKILL.md` 声明的“无设备/工作区与 V1 agent 工具”相冲突；对接 V2 实时 daemon 前需先核对或更新该脚本的工具断言。
  - `verify-plugin.sh` 仅接受 `.app.json` 中 `connector_` 与 `asdk_app_` 前缀（[`deploy/agent-plugin/scripts/verify-plugin.sh:1-71`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/scripts/verify-plugin.sh#L1-L71)），比 `pluginpack` 额外接受的 `templated_apps_` 前缀更窄（[`tools/pluginpack/main.go:1-47`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L47)）。
- **`.app.json` 检入状态与真实注册边界**：`deploy/agent-plugin/README.md` 说明本机真实 `.app.json` 绑定不应入库，但仓库当前仍检入了模板化的 [`deploy/agent-plugin/.app.json:1-7`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/.app.json#L1-L7)（且 `pluginpack` 在指定 `-app-id` 时依赖读取源目录中的 `.app.json`，`verify-plugin.sh` 也校验其存在）；同时 `-app-id` 通过正则校验仅代表格式合法，不证明该 ID 在平台真实存在、已绑定正确 Tunnel 或已刷新平台工具 Schema 缓存（[`tools/pluginpack/main.go:136-202`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L136-L202)、[`deploy/agent-plugin/README.md:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L43)、[`deploy/agent-plugin/README.md:44-83`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L44-L83)）。
- **目录输出不清理残留文件**：`writeFiles` 在输出到目录时仅逐个覆盖写入文件，不会删除目标目录中已有的旧文件；若先带 `-app-id` 输出到某目录，再不带 `-app-id` 重写到同一目录，旧 `.app.json` 会残留在磁盘上（[`tools/pluginpack/main.go:301-360`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L301-L360)）。
