# 插件打包工具与 V1 候选插件包

> 覆盖基于 tools/pluginpack 的声明式插件叠加打包机制与 deploy/agent-plugin 受检入插件源包的双端清单、三条客户端发现链路、技能包约定及 verify-plugin.sh 校验流程。 在修改插件构建规则、清单字段、技能说明或发布前验证脚本时应先阅读本条目。

## 职责与边界

本模块由两部分组成：

1. **多模式打包工具（`tools/pluginpack`）**：通过 `normalizeMode` 与 `buildFiles` 支持三种打包模式（[`tools/pluginpack/main.go:1-50`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L50)、[`tools/pluginpack/main.go:101-122`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L101-L122)）：
   - `mode=plugin`（默认）：以受检入插件目录为单一事实来源（默认 `deploy/agent-plugin`，可通过 `-package-dir` 指向其他同结构源包），仅在内存中叠加部署期差异字段（版本号、MCP 端点与可选的 ChatGPT app 映射）（[`tools/pluginpack/main.go:124-182`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L124-L182)）。
   - `mode=unified`：面向 ChatGPT/Codex 统一工作区包，默认基于 `deploy/agent-plugin-v2` 生成仅含 `.app.json` 绑定（无 `mcp.json`/`.mcp.json`）的 `codebridge-unified` 包，并合成 `README.md` 与 `scripts/verify-plugin.sh`（[`tools/pluginpack/main.go:255-325`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L255-L325)、[`tools/pluginpack/main.go:327-410`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L327-L410)）。
   - `mode=gemini-skills`：默认基于 `deploy/agent-plugin-v2` 剥离 OpenAI 专属清单，产出独立的 `codebridge-*/SKILL.md` 技能包与 Gemini 接入 `README.md`（[`tools/pluginpack/main.go:415-455`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L415-L455)、[`tools/pluginpack/main.go:555-586`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L555-L586)）。
   三种模式统一由 `writeFiles` 输出到目录、确定性排序的 `.zip` 或 `.tar.gz`/`.tgz` 归档（[`tools/pluginpack/main.go:52-99`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L52-L99)、[`tools/pluginpack/main.go:685-711`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L685-L711)）。
2. **受检入插件源包（`deploy/agent-plugin`）**：维护面向 Portable Agent Plugins、Codex Desktop 与 ChatGPT Web 的双端清单、图标资源、三份模型技能文档及校验脚本。需要注意的是，尽管本目录历史上对应早期 V1 插件包路径，但当前受检入的文档、清单与技能已演进为单机统一 V2 Daemon 候选包（双清单为 `version: "2.2.0"`，使用原生 Pi 七工具而非 V1 的 device/workspace 模型），同时局部仍存在与旧 V1 校验列表未完全同步的漂移项（[`deploy/agent-plugin/README.md:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L43)、[`deploy/agent-plugin/plugin.json:1-44`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/plugin.json#L1-L44)、[`deploy/agent-plugin/scripts/verify-plugin.sh:72-120`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/scripts/verify-plugin.sh#L72-L120)）。

本模块不负责构建或运行远程 MCP 服务端本身（参见 `modules/daemon`），也不直接操作 ChatGPT/Codex 平台侧的注册或缓存刷新；变更 `deploy/agent-plugin` 目录文件不会自动更新已安装的插件或运行中的 Tunnel（[`deploy/agent-plugin/README.md:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L43)、[`deploy/agent-plugin/README.md:44-83`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L44-L83)）。

## 多模式叠加打包机制（`tools/pluginpack`）

### 打包流程与数据流

```mermaid
flowchart LR
  CLI["main() CLI Flags"] --> Mode["normalizeMode() / buildFiles()"]
  Mode -->|"plugin (default)"| Std["buildStandardPluginFiles() (deploy/agent-plugin)"]
  Mode -->|"unified"| Uni["buildUnifiedPluginFiles() (deploy/agent-plugin-v2)"]
  Mode -->|"gemini-skills"| Gem["buildGeminiSkillsFiles() (deploy/agent-plugin-v2)"]
  Std --> Out["writeFiles() -> dir / .zip / .tar.gz"]
  Uni --> Out
  Gem --> Out
  Out --> Web["ChatGPT Web (.codex-plugin + .app.json)"]
  Out --> Codex["Codex Desktop (.codex-plugin + .mcp.json or .app.json)"]
  Out --> Port["Portable / Gemini (plugin.json + mcp.json or */SKILL.md)"]
```

### CLI 参数与退出码

`main` 在 `options` 上定义 9 个 `flag` 参数（[`tools/pluginpack/main.go:52-99`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L52-L99)）：

- `-mode`（默认 `plugin`）：打包模式，可选 `plugin`、`unified` 或 `gemini-skills`（`normalizeMode` 去除空白并转小写，空值回退 `plugin`；其他值返回错误，[`tools/pluginpack/main.go:101-122`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L101-L122)）。
- `-mcp-url`：`mode=plugin` 必填的公开 CodeBridge HTTPS `/mcp` 端点；`mode=unified` 与 `mode=gemini-skills` 不读取该参数。
- `-app-id`（可选）：ChatGPT 已注册 MCP 技术 ID（支持 `plugin_asdk_app_...`、`asdk_app_...`、`connector_...` 或 `templated_apps_...` 前缀）。`mode=plugin` 省略时不产出 `.app.json`；`mode=unified` 省略时回退 `defaultUnifiedAppID`（[`tools/pluginpack/main.go:255-325`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L255-L325)）。
- `-plugin-name`（默认空）：仅在 `mode=unified` 中覆盖插件身份名，默认 `defaultUnifiedName`（`codebridge-unified`）。
- `-developer-name` / `-developer-email`：仅用于 `mode=unified` 清单的开发者信息，省略或空白时回退 `defaultDeveloperName` / `defaultDeveloperEmail` 常量（[`tools/pluginpack/main.go:1-50`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L50)、[`tools/pluginpack/main.go:255-325`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L255-L325)）。
- `-out`（默认 `dist/codebridge-plugin`）：输出目录，或以 `.zip`、`.tar.gz`、`.tgz`（不区分大小写）结尾的归档文件路径。
- `-version`（默认空）：覆盖包版本；为空时，`mode=plugin` 读取源包 `plugin.json` 的 `version`（避免重打包静默降级版本，[`tools/pluginpack/main.go:124-182`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L124-L182)），`mode=unified` 与 `mode=gemini-skills` 回退 `defaultUnifiedVersion`（`1.0.23`）（[`tools/pluginpack/main.go:1-50`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L50)、[`tools/pluginpack/main.go:255-325`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L255-L325)、[`tools/pluginpack/main.go:415-455`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L415-L455)）。
- `-package-dir`（默认空）：受检入源包目录；为空时，`mode=plugin` 回退 `defaultPackageDir`（`deploy/agent-plugin`），`mode=unified` 与 `mode=gemini-skills` 回退 `defaultV2PackageDir`（`deploy/agent-plugin-v2`）（[`tools/pluginpack/main.go:124-182`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L124-L182)、[`tools/pluginpack/main.go:255-325`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L255-L325)、[`tools/pluginpack/main.go:415-455`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L415-L455)）。

`buildFiles` 校验或清单解析失败时退出码为 `2`，`writeFiles` 写入失败时退出码为 `1`；成功输出区分 `mode=unified`、`mode=gemini-skills` 以及 `mode=plugin` 是否携带 `-app-id`（[`tools/pluginpack/main.go:52-99`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L52-L99)）。

### 输入校验与身份一致性

- **`validateMCPURL`**（[`tools/pluginpack/main.go:644-683`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L644-L683)）：去除首尾空白，要求非空且经 `url.Parse` 解析后满足 `u.Scheme == "https"`、`u.Hostname() != ""`，禁止携带凭据（`u.User != nil`）、查询参数（`u.RawQuery != ""`）或片段（`u.Fragment != ""`）；去除路径末尾 `/` 后必须以 `/mcp` 结尾，并返回去尾斜杠后的规范化 URL。
- **`normalizeAppID`**（[`tools/pluginpack/main.go:644-683`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L644-L683)）：允许为空；若以 `plugin_asdk_app_` 开头则剥离 `plugin_` 前缀归一化为 `asdk_app_`；最终必须匹配正则 `appIDPattern`：`^(asdk_app_|connector_|templated_apps_)[A-Za-z0-9][A-Za-z0-9_-]*$`（[`tools/pluginpack/main.go:1-50`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L50)）。
- **`pluginIdentity`**（[`tools/pluginpack/main.go:588-642`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L588-L642)）：仅在 `mode=plugin` 中调用，读取源包内 `plugin.json` 与 `.codex-plugin/plugin.json` 的 `name` 字段，要求二者均非空且严格相等，返回值将作为 `.app.json` 中 `apps.<pluginName>` 的映射键。

### 模式差异、清单叠加与确定性输出

`manifests` 映射固定声明 5 个可重生成清单路径：`plugin.json`、`mcp.json`、`.mcp.json`、`.app.json` 与 `.codex-plugin/plugin.json`（[`tools/pluginpack/main.go:1-50`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L50)）。

**`mode=plugin`（`buildStandardPluginFiles`）**：经 `filepath.WalkDir` 原样拷贝所有非清单、非 `.DS_Store` 文件，再通过 `readManifest`、`nestedObject` 与 2 空格缩进加尾换行的 `marshalJSON` 叠加清单（[`tools/pluginpack/main.go:124-182`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L124-L182)、[`tools/pluginpack/main.go:184-250`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L184-L250)、[`tools/pluginpack/main.go:588-642`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L588-L642)、[`tools/pluginpack/main.go:644-683`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L644-L683)）：

| 清单文件 | 注入/覆写行为 | 无 `-app-id` 时的行为 |
| --- | --- | --- |
| `plugin.json` | 覆写 `version`；经 `nestedObject` 设置 `extensions.com.openai.apps = "./.app.json"` | 覆写 `version`；删除顶层 `apps` 及 `extensions.com.openai.apps` |
| `.codex-plugin/plugin.json` | 覆写 `version`；设置顶层 `apps = "./.app.json"` | 覆写 `version`；删除顶层 `apps` |
| `mcp.json` | 仅覆写 `mcpServers.codebridge.url`；保留原有 `type` 等字段 | 同左 |
| `.mcp.json` | 仅覆写 `mcpServers.codebridge.url`；保留原有 `type` 等字段 | 同左 |
| `.app.json` | 读取源模板并设置 `apps.<pluginName>.id = appID` | 不输出该文件，避免悬空引用 |

**`mode=unified`（`buildUnifiedPluginFiles`）**：遍历源目录时跳过 `.DS_Store`、`manifests`、`README.md` 与 `scripts/verify-plugin.sh`，收集 `skills/<name>/SKILL.md` 并按字典序排序（为空则报错）；随后直接合成 `plugin.json`、`.codex-plugin/plugin.json`、`.app.json`（写入内置 `interface`、`author`、MIT 许可证、`cb.edynasty.asia` 站点与法务链接、`./assets/logo.png` 与 `extensions.com.openai.onboardingSkill = "./skills/codebridge-setup/SKILL.md"`，不输出 `mcp.json`/`.mcp.json`），并由 `buildUnifiedReadme` 与 `buildUnifiedVerifyScript` 生成 `README.md` 和纯静态校验脚本 `scripts/verify-plugin.sh`（[`tools/pluginpack/main.go:255-325`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L255-L325)、[`tools/pluginpack/main.go:327-410`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L327-L410)、[`tools/pluginpack/main.go:457-479`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L457-L479)、[`tools/pluginpack/main.go:481-553`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L481-L553)）。该生成脚本校验三份清单 JSON、插件/App 身份、无 `mcpServers`/`mcp.json`/`.mcp.json`、`onboardingSkill` 与非 `requires_local_executor`、`skills/` 集合与每项 `SKILL.md`/`agents/openai.yaml` 元数据以及版本一致性（[`tools/pluginpack/main.go:481-553`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L481-L553)）。

**`mode=gemini-skills`（`buildGeminiSkillsFiles`）**：仅读取 `<dir>/skills` 下的非隐藏子目录中的 `SKILL.md`（为空则报错），映射为 `<name>/SKILL.md`，剔除 `.app.json`、`.codex-plugin`、`agents/openai.yaml`、`mcp.json` 及技能子目录内的其他文件；若 `assets/logo.png` 存在且非空则一并拷贝，并由 `buildGeminiSkillsReadme` 生成涵盖 Built-in HTTP MCP + OAuth 2.1、`remote:all` 授权、Gemini Web/CLI 安装及 `POST /hooks/task-complete` 的 `README.md`（[`tools/pluginpack/main.go:415-455`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L415-L455)、[`tools/pluginpack/main.go:555-586`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L555-L586)）。

输出由 `writeFiles` 分派（[`tools/pluginpack/main.go:685-711`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L685-L711)）：

- **目录模式**：空 `--out` 报错；自动创建父目录（`0o755`），`.sh` 文件写入权限 `0o755`，其余文件 `0o644`。
- **ZIP 模式（`writeZip`）**：使用 `sortedArchiveNames` 与 `zipOrder` 排序——属于 `manifests` 的文件以 `"0" + name` 排在前面，其余文件以 `"1" + name` 按词典序紧随其后；使用 `zip.Deflate`、固定修改时间 `time.Unix(0, 0).UTC()`、`.sh` 为 `0o755` 其余为 `0o644`，写入内存缓冲后以 `0o644` 落盘（[`tools/pluginpack/main.go:713-756`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L713-L756)、[`tools/pluginpack/main.go:758-813`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L758-L813)）。
- **TAR.GZ 模式（`writeTarGz`）**：匹配 `.tar.gz` 与 `.tgz`；沿用同一 `sortedArchiveNames` 顺序、固定 `time.Unix(0, 0).UTC()` 时间戳（同时写入 gzip 与 tar 头）、`gzip.BestCompression`、`tar.TypeReg` 以及 `.sh` 为 `0o755` 其余为 `0o644` 的权限规则，在内存缓冲完成后以 `0o644` 落盘（[`tools/pluginpack/main.go:758-813`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L758-L813)）。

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

单元测试分别以 `../../deploy/agent-plugin`（`mode=plugin`）和 `../../deploy/agent-plugin-v2`（`mode=unified`、`mode=gemini-skills`）为夹具验证核心不变量（[`tools/pluginpack/main_test.go:16-103`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L16-L103)、[`tools/pluginpack/main_test.go:105-179`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L105-L179)、[`tools/pluginpack/main_test.go:181-274`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L181-L274)、[`tools/pluginpack/main_test.go:285-368`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L285-L368)、[`tools/pluginpack/main_test.go:370-413`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L370-L413)）：

- `TestBuildFilesWithChatGPTApp` / `TestBuildFilesWithoutAppOmitsChatGPTMapping`：验证带/不带 `-app-id` 时 `plugin_asdk_app_` 归一化、`.app.json` 产出及双清单 `apps` 字段的注入与清除（[`tools/pluginpack/main_test.go:16-103`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L16-L103)）。
- `TestBuildFilesCarriesCheckedInPackage` / `TestBuildFilesDefaultsToCheckedInVersion`：验证 `interface` 元数据、非清单文件（含 3 份 `SKILL.md`、`verify-plugin.sh`、`deploy/agent-plugin/README.md` 与 logo）完整继承，以及空 `Version` 回退源包版本（[`tools/pluginpack/main_test.go:105-179`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L105-L179)）。
- `TestMCPManifestsKeepTheirSpecTransports` / `TestRejectsUnsafeOrWrongMCPURL` / `TestWriteZipContainsExpectedFiles` / `TestPluginIdentityRejectsMismatchedManifestNames`：验证双传输协议保留、非法 URL 拒绝、ZIP 完整性与双清单 `name` 不一致拦截（[`tools/pluginpack/main_test.go:181-274`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L181-L274)）。
- `TestUnifiedTarGzMatchesExpectedLayoutAndPassesVerifyScript`：验证 `mode=unified` 省略 `mcp.json`/`.mcp.json`、包含 V2 关键文件、可正确写入与解包 `.tar.gz`，且解包后执行生成的 `scripts/verify-plugin.sh` 通过（[`tools/pluginpack/main_test.go:285-368`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L285-L368)）。
- `TestGeminiSkillsZipContainsCleanSkillsWithoutOpenAIMetadata`：验证 `mode=gemini-skills` 包含 `README.md`、`assets/logo.png` 与 7 份 `codebridge-*/SKILL.md`，剔除 `openai.yaml`/`.codex-plugin`/`.app.json`/`mcp.json`，且 `.zip` 条目数与内存文件表一致（[`tools/pluginpack/main_test.go:370-413`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main_test.go#L370-L413)）。

典型打包命令与校验命令（[`deploy/agent-plugin/README.md:44-83`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L44-L83)）：

- 打包：`go run ./tools/pluginpack -mcp-url "$APPROVED_MCP_URL" -app-id "$EXISTING_REGISTERED_APP_ID" -out /tmp/codebridge-unified-plugin.zip`
- 单元测试：`go test ./tools/pluginpack/...`
- 源包静态校验：`bash deploy/agent-plugin/scripts/verify-plugin.sh`

## 扩展点与常见坑点

- **扩展新插件源包**：只需提供包含 5 个清单结构且 `plugin.json` 与 `.codex-plugin/plugin.json` `name` 一致的目录，并通过 `-package-dir` 传入 `tools/pluginpack`（`mode=plugin` 默认 `deploy/agent-plugin`，`mode=unified` 与 `mode=gemini-skills` 默认 `deploy/agent-plugin-v2`），无需新增第二套打包流程（[`tools/pluginpack/main.go:52-99`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L52-L99)、[`tools/pluginpack/main.go:124-182`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L124-L182)、[`deploy/agent-plugin/README.md:44-83`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L44-L83)）。
- **源包内部版本与工具列表漂移（重要坑点）**：
  - [`deploy/agent-plugin/plugin.json:1-44`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/plugin.json#L1-L44) 与 [`deploy/agent-plugin/.codex-plugin/plugin.json:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/.codex-plugin/plugin.json#L1-L43) 当前为 `version: "2.2.0"`，而 [`deploy/agent-plugin/README.md:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L43) 标题仍标注 `候选 v2.1.0`。
  - [`deploy/agent-plugin/scripts/verify-plugin.sh:72-120`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/scripts/verify-plugin.sh#L72-L120) 在开启实时校验时仍断言 V1 工具集合（含 `list_devices`、`list_workspaces`、`permission_grant`、`agents_list`、`agent`、`agent_runs`），与同目录 V2 README 及 `skills/*/SKILL.md` 声明的“无设备/工作区与 V1 agent 工具”相冲突；对接 V2 实时 daemon 前需先核对或更新该脚本的工具断言。
  - `verify-plugin.sh` 仅接受 `.app.json` 中 `connector_` 与 `asdk_app_` 前缀（[`deploy/agent-plugin/scripts/verify-plugin.sh:1-71`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/scripts/verify-plugin.sh#L1-L71)），比 `pluginpack` 额外接受的 `templated_apps_` 前缀更窄（[`tools/pluginpack/main.go:1-50`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L50)）。
- **`mode=unified` 构建期与校验期假设差异**：`buildUnifiedPluginFiles` 仅要求存在至少一个 `skills/*/SKILL.md` 而不检查 `agents/openai.yaml` 或 `codebridge-setup`，但其生成的 `scripts/verify-plugin.sh` 会强校验 `skills/codebridge-setup/SKILL.md` 与每个技能的 `agents/openai.yaml`；同时 `mode=unified` 硬编码了 `interface` 文案、`cb.edynasty.asia` 域名以及 `defaultUnifiedAppID` / `defaultDeveloperName` / `defaultDeveloperEmail` 等默认值，复用至其他部署时需显式覆盖相关参数或修改源码（[`tools/pluginpack/main.go:1-50`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L1-L50)、[`tools/pluginpack/main.go:255-325`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L255-L325)、[`tools/pluginpack/main.go:327-410`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L327-L410)、[`tools/pluginpack/main.go:481-553`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L481-L553)）。
- **`.app.json` 检入状态与真实注册边界**：`deploy/agent-plugin/README.md` 说明本机真实 `.app.json` 绑定不应入库，但仓库当前仍检入了模板化的 [`deploy/agent-plugin/.app.json:1-7`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/.app.json#L1-L7)（且 `mode=plugin` 在指定 `-app-id` 时依赖读取源目录中的 `.app.json`，`verify-plugin.sh` 也校验其存在；而 `mode=unified` 直接合成新的 `.app.json`）；同时 `-app-id` 通过正则校验仅代表格式合法，不证明该 ID 在平台真实存在、已绑定正确 Tunnel 或已刷新平台工具 Schema 缓存（[`tools/pluginpack/main.go:184-250`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L184-L250)、[`tools/pluginpack/main.go:327-410`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L327-L410)、[`deploy/agent-plugin/README.md:1-43`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L1-L43)、[`deploy/agent-plugin/README.md:44-83`](https://github.com/edynasty/codebridge/blob/main/deploy/agent-plugin/README.md#L44-L83)）。
- **目录输出不清理残留文件**：`writeFiles` 在输出到目录时仅逐个覆盖写入文件，不会删除目标目录中已有的旧文件；若先带 `-app-id` 输出到某目录，再不带 `-app-id` 重写到同一目录，旧 `.app.json` 会残留在磁盘上（[`tools/pluginpack/main.go:685-711`](https://github.com/edynasty/codebridge/blob/main/tools/pluginpack/main.go#L685-L711)）。
