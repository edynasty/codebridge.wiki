# 通用 MCP 兼容性过滤与 Schema 归一化

> 实现通用 MCP Hub 的工具暴露过滤（桌面操控与远程 UI 专有工具）、敏感/私有 _meta 清洗、OutputSchema 裁剪、StructuredContent 回退与去重、客户端中立指令，以及 Draft 2020-12 JSON Schema 扁平化归一化。修改通用 MCP 工具面、载荷结构或客户端 Schema 兼容策略前应阅读本文。

## 职责与模块边界

`internal/mcphub/compat` 是通用 MCP Hub 的无状态兼容性处理包，仅包含 `compat.go`、`schema.go` 与 `compat_test.go` 三个文件，只依赖 Go 标准库与 `github.com/modelcontextprotocol/go-sdk/mcp`。它负责在 `universal-mcp-hub` 的各传输与路由环节统一执行三件事：隐藏远程 UI 专有或未授权的屏幕操控工具、净化工具元数据与调用结果负载、将 JSON Schema Draft 2020-12 归一化为严格校验器可接受的子集。

在 `internal/mcphub` 中，该包被 `HostRegistry`（目录同步过滤与结果净化）、`MultiHostRouter` 与 `LocalProvider`（工具过滤、Schema 净化与结果净化）、`Server`（`UniversalInstructions` 下发与结果净化）、`hub_runner` 与 `admin`（`SchemaProfile` 解析与配置传递）直接复用；相关编排细节见 `universal-mcp-hub`。

```mermaid
flowchart LR
    Tool["上游 *mcp.Tool"] --> Allow["IsUniversalAllowedTool"]
    Allow --> UI["IsRemoteUIOnlyTool"]
    Allow --> Comp["IsComputerTool"]
    Allow -->|"允许"| STool["SanitizeTool"]
    Flag["配置字符串"] --> Parse["ParseSchemaProfile"]
    Parse -->|"SchemaProfile"| STool
    STool --> Norm["NormalizeToolSchema / normalizeNode"]
    Norm --> OutTool["客户端工具定义"]

    Res["上游 *mcp.CallToolResult"] --> SRes["SanitizeResult"]
    SRes --> TextStats["totalNonEmptyTextBytes / isJSONTextContent"]
    TextStats --> OutRes["客户端调用结果"]

    Mode["multiHost 标志"] --> Inst["UniversalInstructions"]
```

## 工具暴露过滤

三组过滤函数保证通用 MCP 面（`mcp-stdio`、Embedded HTTP Hub、Split Hub）不暴露远程 UI 专有或未授权的屏幕操控工具：

| 函数 | 判定规则 | 源码位置 |
| --- | --- | --- |
| `IsComputerTool(name)` | 对 `strings.TrimSpace(name)` 匹配 `"computer"` 或前缀 `"computer_"`、`"computer."` | [`internal/mcphub/compat/compat.go:11-17`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L11-L17) |
| `IsRemoteUIOnlyTool(t)` | `t == nil` 返回 `true`；精确匹配 `approval_decide`、`approvals_pending`、`events_wait`、`preview_view`、`preview_handoff`、`preview_signal`、`preview_status`、`preview_stop`；前缀匹配 `phase0_`、`preview_`、`preview.`、`codebridge_app_`；若 `t.Meta["ui"]` 为 `map[string]any` 且 `ui["visibility"]` 为非空 `[]any` 且全部元素均为字符串 `"app"`，亦返回 `true` | [`internal/mcphub/compat/compat.go:19-52`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L19-L52) |
| `IsUniversalAllowedTool(t, allowComputer)` | `t == nil` 或去除空白后 `t.Name == ""` 时返回 `false`；`IsRemoteUIOnlyTool(t)` 为 `true` 时返回 `false`；`!allowComputer && IsComputerTool(t.Name)` 时返回 `false`；其余返回 `true` | [`internal/mcphub/compat/compat.go:54-67`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L54-L67) |

`IsRemoteUIOnlyTool` 的 `visibility` 检查要求数组内**每一项**都等于 `"app"`；只要出现非 `"app"` 字符串或非字符串项即视为非 app 专有工具（[`internal/mcphub/compat/compat.go:37-50`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L37-L50)）。

## 工具与结果净化

### `SanitizeTool`

`SanitizeTool(t *mcp.Tool, profile SchemaProfile)` 对 `t == nil` 返回 `nil`；`profile` 为空时默认取 `ProfileUniversal`（[`internal/mcphub/compat/compat.go:69-80`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L69-L80)）。函数先创建浅拷贝 `cp := *t`，随后执行三步变换（[`internal/mcphub/compat/compat.go:81-99`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L81-L99)）：

1. 调用 `NormalizeToolSchema(t.InputSchema, profile)` 写回 `cp.InputSchema`。
2. 仅当 `profile == ProfileUniversal` 时置 `cp.OutputSchema = nil`，避免严格 JSON Schema 校验器拒绝可空的 daemon 返回载荷。
3. 当 `len(t.Meta) > 0` 时用 `maps.Clone` 复制 `t.Meta`，删除 `"ui"` 与所有 `"openai/"` 前缀键；若删空则将 `cp.Meta` 置 `nil`，其余自定义键保持不变。

### `SanitizeResult`

`SanitizeResult(res *mcp.CallToolResult)` 对 `res == nil` 返回 `&mcp.CallToolResult{Content: []mcp.Content{}}`，否则浅拷贝结构并复制 `Content` 切片（空时初始化为非 `nil` 空切片），确保不会修改上游对象且保留 `*mcp.ImageContent` 等多模态项（[`internal/mcphub/compat/compat.go:102-114`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L102-L114)）。

- **私有 `_meta` 清理**：克隆 `res.Meta` 后删除 `"codebridge/approval"`、`"codebridge/preview"`、`"codebridge/runtime_watch"`、`"approval_token"`、`"ui"` 以及全部 `"openai/"` 前缀键；清空后置 `cp.Meta = nil`（[`internal/mcphub/compat/compat.go:116-133`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L116-L133)）。
- **回退文本注入与冗余裁剪**：通过 `totalNonEmptyTextBytes` 累计 `*mcp.TextContent` 去除首尾空白后的总字节数，通过 `isJSONTextContent` 判断所有非空 `*mcp.TextContent` 是否至少有一个且全部以 `{` 或 `[` 开头并通过 `json.Valid`（[`internal/mcphub/compat/compat.go:160-189`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L160-L189)）。当 `cp.StructuredContent != nil` 时按以下分支处理（[`internal/mcphub/compat/compat.go:135-158`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L135-L158)）：
  - `textBytes == 0`：经 `json.Marshal` 编码 `StructuredContent` 并追加为 `&mcp.TextContent{Text: string(encoded)}` 回退（即使已有 `ImageContent` 仍保留原图并追加 JSON 文本）。
  - `textBytes >= 512`（`redundantTextContentMinBytes`）且 `!isJSONTextContent(cp.Content)`：若 `json.Marshal(cp.StructuredContent)` 成功且长度 `>= 1024`（`redundantStructuredMinBytes`），则置 `cp.StructuredContent = nil`，避免 `OutputSchema` 清空后大型非 JSON 格式化文本工具产生双倍 HTTP 负载与重复 token 消耗。纯 JSON 结构化工具（如 `health`、`host_list`）及短文本/小载荷均保留 `StructuredContent`。

## Schema Profile 与归一化规则

### `SchemaProfile` 与入口

`schema.go` 定义了两种配置档与解析器（[`internal/mcphub/compat/schema.go:10-37`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L10-L37)）：

- `ProfileUniversal = "universal"`：默认值，扁平化 Draft 2020-12 语法以兼容 Gemini、Muse、Claude、ChatGPT、Cursor、Codex 等客户端。
- `ProfileRaw = "raw"`：原样保留上游 JSON Schema（仅在空/`nil` 时兜底 `{"type": "object"}`）。
- `ParseSchemaProfile(raw)`：经 `strings.ToLower(strings.TrimSpace(raw))` 规范化；空串与 `"universal"` 返回 `ProfileUniversal`，`"raw"` 返回 `ProfileRaw`，其余返回格式错误。
- `maxSchemaDepth = 24`：递归展开与节点归一化的深度上限。

`NormalizeToolSchema(raw any, profile SchemaProfile)` 先通过 `toJSONObjectMap` 执行 `json.Marshal` + `json.Unmarshal` 生成独立的 `map[string]any`（不原地修改输入；`raw == nil` 或编解码失败得到 `nil`），并在 `collectDefs` 中收集顶层 `$defs` 与 `definitions` 下的对象定义，索引为 `"#/$defs/<name>"` 与 `"#/definitions/<name>"`（[`internal/mcphub/compat/schema.go:39-106`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L39-L106)）。`ProfileUniversal` 对空/`nil` schema 返回 `{"type": "object", "properties": {}}`，并在归一化结束后强制根节点具备非空 `type`（默认 `"object"`），且当 `type == "object"` 时确保存在 `properties` map（[`internal/mcphub/compat/schema.go:52-74`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L52-L74)）。

### `normalizeNode` 转换顺序

`normalizeNode` 按固定顺序递归改写每个节点（[`internal/mcphub/compat/schema.go:108-282`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L108-L282)）：

1. **空节点与深度截断**：`node == nil` 或 `depth > maxSchemaDepth`（超过 24 层）时返回 `{"type": "object", "properties": {}}`；超深截断时若原节点含 `description` 则保留（[`internal/mcphub/compat/schema.go:108-118`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L108-L118)）。
2. **`$ref` 扁平化与环检测**：优先解析非空 `$ref`，使后续规则统一作用于目标定义。若目标不存在于 `defs` 或已存在于当前路径的 `visiting` 集合中（检测到环），回退为无 `$ref` 的 `{"type": "object", "properties": {}}`；否则克隆 `visiting` 并标记当前 `ref` 后以 `depth+1` 递归展开，同时将引用节点上除 `$ref`、`$schema`、`$id`、`$defs`、`definitions`、`$comment` 外的同级注解（如 `description`、`default`）补入缺失键（[`internal/mcphub/compat/schema.go:120-147`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L120-L147)）。
3. **剔除不兼容关键字**：从节点移除 `$schema`、`$id`、`$defs`、`definitions`、`$comment`、`propertyNames`、`patternProperties`（[`internal/mcphub/compat/schema.go:149-157`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L149-L157)）。
4. **可空 `anyOf` / `oneOf` 扁平化**：过滤非对象分支与 `isNullSchema`（仅判定 `type == "null"`）分支，对剩余分支以 `depth+1` 递归归一化。剩 0 个分支时删除联合关键字并在缺 `type` 时兜底 `"string"`；剩 1 个分支时删除联合关键字，以该分支为基底合并外层独有字段（如 `description`、`default`）；剩 2 个及以上分支时写回清理后的切片（[`internal/mcphub/compat/schema.go:159-200`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L159-L200)、[`internal/mcphub/compat/schema.go:279-282`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L279-L282)）。
5. **`type` 数组扁平化**：选取首个非空且非 `"null"` 的字符串元素；若无有效类型则兜底 `"string"`（[`internal/mcphub/compat/schema.go:202-215`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L202-L215)）。
6. **`additionalProperties` 处理**：布尔值与其他非对象值一律删除；若为 `map[string]any` 则以 `depth+1` 递归归一化（[`internal/mcphub/compat/schema.go:217-229`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L217-L229)）。
7. **对象 `properties` 与空 `required`**：`properties` 为对象 map 时逐字段递归归一化并在缺失 `type` 时补 `"object"`；否则若 `type == "object"` 则补齐空 `properties: {}`。若 `required` 为空 `[]any` 则删除该键（[`internal/mcphub/compat/schema.go:231-252`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L231-L252)）。
8. **数组 `items` 归一化与兜底**：`items` 为对象 map 时递归归一化；为 `[]any`（元组）时仅归一化第 0 个对象元素，空数组或非对象首项回退为 `{"type": "string"}`；为其他类型或 `type == "array"` 且缺失 `items` 时统一补齐 `{"type": "string"}`（[`internal/mcphub/compat/schema.go:254-277`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/schema.go#L254-L277)）。

## 客户端中立指令

`UniversalInstructions(multiHost bool)` 生成客户端中立与 OS 中立的 MCP `instructions` 文本（[`internal/mcphub/compat/compat.go:191-199`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L191-L199)）：基础文案描述 CodeBridge 提供受每台机器用户授权与审批约束的工作区工具（files、shell、projects、browser、agents 与可选 screen observation），以及遇到 `approval_required` 时需提示用户在目标机器桌面端审批后重试；当 `multiHost == true` 时追加多机引导，要求先调用 `host_list` 发现已连接机器及其 OS、状态与能力，再在工具调用中通过可选 `host` 参数（`host_id` 或 `host_name`）指定目标电脑。

## 测试覆盖与常见陷阱

`internal/mcphub/compat/compat_test.go` 覆盖以下行为：

- `TestNormalizeToolSchemaUniversalForGeminiAndMuse`：验证 `$schema`/`$defs`/布尔 `additionalProperties` 移除、`$ref` 内联与自环终结、可空 `type` 数组与 `anyOf` 扁平化（保留外层 `description`）、空对象与 `nil` schema 补齐 `properties: {}`（[`internal/mcphub/compat/compat_test.go:11-53`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat_test.go#L11-L53)、[`internal/mcphub/compat/compat_test.go:55-115`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat_test.go#L55-L115)）。
- `TestNormalizeToolSchemaRawPreservesOriginal`：验证 `ProfileRaw` 保留 `$schema` 与 `additionalProperties: false`（[`internal/mcphub/compat/compat_test.go:117-130`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat_test.go#L117-L130)）。
- `TestSanitizeToolAndFiltering`：验证 7 类远程 UI 工具被拦截、`allowComputer` 开关控制 `computer_observe`、`SanitizeTool` 移除 `ui` 与 `openai/*` 并保留 `custom/keep`（[`internal/mcphub/compat/compat_test.go:132-173`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat_test.go#L132-L173)）。
- `TestSanitizeResultTextFallbackAndImagePreservation`：验证私有 `_meta` 清除、纯 `StructuredContent` 注入 JSON `TextContent` 回退，以及 `ImageContent` 与回退文本并存（[`internal/mcphub/compat/compat_test.go:175-216`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat_test.go#L175-L216)）。
- `TestSanitizeResultStripsLargeRedundantStructuredContent`：验证大非 JSON 文本下冗余 `StructuredContent` 被移除，而小载荷与纯 JSON 工具结果被保留（[`internal/mcphub/compat/compat_test.go:218-259`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat_test.go#L218-L259)）。
- `TestUniversalInstructionsNeutral` 与 `TestParseSchemaProfileAndArrayItemsFallback`：验证指令不含 `"chatgpt"` / `"real macos host"` 且多机模式提及 `host_list` 与 `host`，以及 `ParseSchemaProfile` 大小写/空串/非法值处理、空 `required` 移除与缺失数组 `items` 兜底（[`internal/mcphub/compat/compat_test.go:261-305`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat_test.go#L261-L305)）。

**常见陷阱**：

- 按工具名调用 `IsUniversalAllowedTool(&mcp.Tool{Name: name}, allowComputer)` 时无法读取 `_meta.ui.visibility`，因此工具目录同步或列表阶段必须传入完整 `*mcp.Tool` 执行 `IsRemoteUIOnlyTool`。
- `$ref` 展开仅支持单层 `#/$defs/<name>` 与 `#/definitions/<name>`；嵌套指针或外部 `$ref` 会静默退化为通用空对象。
- `type` 数组含多个非 `null` 类型或元组 `items` 含多元素时，均只取首项，属于有损兼容扁平化。
- `isJSONTextContent` 要求所有非空 `TextContent` 均为合法 JSON 对象或数组；只要混入任意非 JSON 文本且满足 `512` / `1024` 字节阈值，`StructuredContent` 就会被清空；若 `json.Marshal` 失败则静默跳过注入或裁剪。
- 现有单测尚未覆盖 `depth > 24` 截断、混合 `ui.visibility`（如含 `"model"` 与 `"app"`）、对象型 `additionalProperties` 与元组 `items` 分支，改动相关逻辑时需补齐测试。
