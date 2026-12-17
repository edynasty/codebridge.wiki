# Host IPC v1.1 协议规范与 Schema

> 定义 codebridged 与 CodeBridge.app 之间语言无关的 Host IPC v1.1 契约与 JSON Schema， 涵盖 0700 Unix Domain Socket 传输、二进制长度前缀帧、双向 JSON-RPC 2.0、host.hello 版本与能力协商、 错误码/reason 体系、角色权限方向矩阵，以及 computer.state 上报、runtime.command 检查器/审批/完成事件回放与脱敏不变量； 修改 Go/Swift 绑定或新增本地宿主 RPC 方法前必读。

## 契约定位与通信架构

本目录是 `codebridged`（见 `modules/hostipc`、`modules/daemon`、`modules/runtime`）与 `CodeBridge.app`（见 `modules/codebridgeipc`）之间的语言无关唯一契约源，采用 JSON Schema Draft 2020-12 编写；Go 与 Swift 两侧绑定均手工对齐这些文件，从不自结构体反向生成（[`schema/hostipc/v1/README.md:1-6`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L6)）。当前契约版本为 `1.1`（architectural closure），冻结的 JSON-RPC 信封保持兼容，`1.0` 客户端仍可使用诊断与普通 UI 服务，但不具备 Computer 权限（[`schema/hostipc/v1/README.md:1-6`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L6)、[`schema/hostipc/v1/README.md:259-311`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L259-L311)）。

```mermaid
flowchart LR
    App["CodeBridge.app (role: app / local_ui, ComputerProvider)"]
    Diag["CLI / Harness (role: diagnostics / harness)"]
    UDS["0700 UDS hostipc.sock (bit31=0 1MiB JSON / bit31=1 16MiB Attachment)"]
    Auth["Handshake & Auth Gate (host.hello, UID + live SecCodeCheckValidity)"]
    Daemon["codebridged (Runtime Store / Journal / Tunnel Supervisor)"]

    App -->|"app_to_daemon: host.*, runtime.*, approval.decision, computer.state, credential.*, tunnel.*, hub.*"| UDS
    Diag -->|"app_to_daemon: host.hello / health / native_host_smoke (+ debug phase0_probe)"| UDS
    UDS --> Auth
    Auth --> Daemon
    Daemon -->|"daemon_to_app: computer.* (open/observe/act/control/close/preview_*), approval.present/cancel"| UDS
    Daemon -.->|"daemon_to_app_notification: notify.post"| UDS
    UDS --> App
```

## 传输层、帧格式与双向 JSON-RPC 2.0

### 传输约束

Host IPC 仅使用位于每用户 `0700` 目录内的 Unix Domain Socket，任何配置下均不开启 TCP 监听（[`schema/hostipc/v1/README.md:1-68`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L68)）：

- **默认路径**：`$HOME/Library/Application Support/CodeBridge/run/hostipc.sock`；
- **路径覆盖**：环境变量 `CODEBRIDGE_HOSTIPC_SOCKET` 或守护进程启动参数 `-host-socket`；
- **监听模型**：`codebridged` 在启动时 unlink 并重建 socket 监听，`CodeBridge.app` 及诊断/测试对端主动连接（[`schema/hostipc/v1/README.md:1-68`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L68)）。

### 32 位大端长度前缀帧格式

线上每一帧定义为 `u32be header || payload[header & 0x7fffffff]`，其中最高位 `bit 31` 区分帧类型，低 31 位（`bits 0..30`）为无符号大端 payload 字节长度（[`schema/hostipc/v1/README.md:1-68`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L68)）：

| 帧类型 | `bit 31` | Payload 结构 | 最大长度 | 超限处理 |
| --- | --- | --- | --- | --- |
| JSON 控制帧 | `0` | 单个完整 UTF-8 JSON-RPC 2.0 对象（无换行分隔符、JSON 内不写长度） | 1 MiB（`1048576`） | 返回 `-32020 frame_limit` 并关闭连接 |
| 二进制附件帧 | `1` | `u32be metaLen \|\| meta JSON \|\| raw bytes` | 16 MiB（`16777216`） | 返回 `-32020 frame_limit` 并关闭连接 |

- **附件元数据与预置约束**：`meta JSON` 须满足 `envelope.json#/$defs/attachment`，必填 `attachment_id`、`mime`、`bytes`（`0..16777216`），可选 64 位小写十六进制 `sha256` 与 `role`（[`schema/hostipc/v1/envelope.json:7-80`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/envelope.json#L7-L80)）。附件帧必须紧随引用该 `attachment_id` 的控制消息之后；守护进程读循环仅在相应响应（如 `computer.observe`、`computer.preview_frame`）预置后接受**恰好一个**附件帧，未经请求的附件帧按 `-32600 invalid_request` 拒绝并关闭连接（[`schema/hostipc/v1/README.md:1-68`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L68)、[`schema/hostipc/v1/README.md:172-208`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L172-L208)）。
- **畸形帧 fail-closed**：长度 `0`、截断帧或不可解析字节返回 `-32700 parse` 并断开；合法 JSON 但非单个对象返回 `-32600 invalid_request` 并断开（[`schema/hostipc/v1/README.md:1-68`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L68)）。

### 双向 JSON-RPC 2.0 消息模型

协议遵循标准 JSON-RPC 2.0（`jsonrpc` 恒为 `"2.0"`），支持守护进程与已连接 App 双向收发（[`schema/hostipc/v1/README.md:69-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L69-L122)、[`schema/hostipc/v1/envelope.json:7-80`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/envelope.json#L7-L80)）：

- `request`：必填 `jsonrpc`、`id`（string 或 integer，响应端原样回显）、`method`，可选对象类型 `params`；
- `response`：必填 `jsonrpc`、`id`，且 `result` 与 `error` 互斥二选一（`oneOf`）；
- `notification`：必填 `jsonrpc`、`method`，不含 `id`，接收端绝不回包。

## 握手协商、双因素认证与错误码体系

### `host.hello` 版本与能力协商

连接建立后的第一条消息必须为 `host.hello`（`hello.json#/$defs/helloRequest`），此前发送任意其他方法一律返回 `-32002 not_initialized`（[`schema/hostipc/v1/README.md:69-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L69-L122)、[`schema/hostipc/v1/hello.json:6-51`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/hello.json#L6-L51)）：

- **主版本规则**：`protocol.major` 必须等于 `1`，否则返回 `-32000 protocol_major_mismatch` 并关闭连接（fail closed，停用服务）；
- **次版本兼容窗口**：仅接受 `{daemonMinor, daemonMinor-1}`。当前守护进程 `minor = 1`，允许客户端 `1` 或 `0`，窗口外返回 `-32001 protocol_minor_unsupported` 并关闭连接；接受时协商结果为 `min(client, daemon)`（[`schema/hostipc/v1/README.md:69-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L69-L122)）；
- **能力交集与前向兼容**：`hello.json#/$defs/capability` 定义 9 项能力：`host`、`computer`、`computer_state`、`approval`、`notify`、`runtime`、`native_host_smoke`、`credentials`、`hub`。握手响应返回协商后的能力交集，例如 `computer` 在 `1.1` 内按需增量协商，`notify` 仅在非 `NativeFilesOnly` 且接入完成事件读取器时通告；所有消息中的未知字段与未知能力项均被忽略（[`schema/hostipc/v1/hello.json:6-51`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/hello.json#L6-L51)、[`schema/hostipc/v1/README.md:172-208`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L172-L208)、[`schema/hostipc/v1/README.md:444-500`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L444-L500)）。

### 双重独立认证（Fail Closed）

守护进程在连接侧强制执行两道独立校验，任一失败返回 `-32010 unauthorized_peer` 并断开（[`schema/hostipc/v1/README.md:69-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L69-L122)）：

1. **Peer UID**：通过 `getpeereid`/`LOCAL_PEERCRED` 读取的对端 UID 必须等于守护进程有效 UID；
2. **活体代码签名（仅 `role:"app"`）**：通过 `getsockopt(SOL_LOCAL, LOCAL_PEERPID)` 获取内核真实 PID，调用 macOS Security framework（`SecCodeCopyGuestWithAttributes` + `SecRequirementCreateWithString("anchor apple generic and certificate leaf[subject.OU] = \"<TEAM>\" and identifier \"<BUNDLE>\"")` + `SecCodeCheckValidity`）验证运行中进程。未配置 `-app-team-id`/`-app-bundle-id` 时以 `reason: "signing_identity_not_configured"` 拒绝，无调试旁路。

客户端自报的 `bundle_id`、`team_id`、`pid` 以及可执行路径或离线文件 `codesign` 仅作诊断提示，绝不参与认证（[`schema/hostipc/v1/README.md:69-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L69-L122)、[`schema/hostipc/v1/hello.json:6-51`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/hello.json#L6-L51)）。`diagnostics` 与 `harness` 角色免签名校验（响应中 `signature_verified: false`），但永不获得 `local_ui` 或 Computer 权限（[`schema/hostipc/v1/hello.json:6-51`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/hello.json#L6-L51)）。

### 错误码与稳定 `reason` 体系

`envelope.json#/$defs/error` 固定包含 `code`、`message` 及可选 `data: {reason?, detail?}`；规范枚举全部 11 个错误码（[`schema/hostipc/v1/envelope.json:7-80`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/envelope.json#L7-L80)、[`schema/hostipc/v1/README.md:209-244`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L209-L244)）：

| Code | 名称 | 语义与连接行为 |
| --- | --- | --- |
| `-32700` | `parse` | 帧字节非法或非有效 JSON；关闭连接 |
| `-32600` | `invalid_request` | 非法 JSON-RPC 2.0 对象或未经请求的附件帧；关闭连接 |
| `-32601` | `unsupported` | 未知方法、反方向调用、未注册 handler、冻结未实现方法或未开 debug 门控 |
| `-32602` | `invalid_params` | 参数不匹配 Schema 或游标/参数业务校验拒绝 |
| `-32603` | `internal` | 守护进程侧内部存储/序列化/执行失败 |
| `-32000` | `protocol_major_mismatch` | `major != 1`；关闭连接 |
| `-32001` | `protocol_minor_unsupported` | `minor` 超出 `{N, N-1}`；关闭连接 |
| `-32002` | `not_initialized` | 首帧不是 `host.hello` |
| `-32010` | `unauthorized_peer` | UID 或实时代码签名校验失败；关闭连接 |
| `-32011` | `role_forbidden` | 已知 `app_to_daemon` 方法但当前角色无权调用 |
| `-32020` | `frame_limit` | 帧超出 1 MiB / 16 MiB 上限；关闭连接 |

各领域在 `error.data.reason` 中约定稳定机器可读原因码：

- **认证**：`signing_identity_not_configured`（[`schema/hostipc/v1/README.md:69-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L69-L122)）；
- **Computer 操作**：`unsupported_action_kind`（daemon 在发往 App 前拦截非 `move`/`wait` 动作）、`human_hold`（App 拒绝模型路径执行 `resume_agent`）（[`schema/hostipc/v1/README.md:123-171`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L123-L171)）；
- **审批管理**：`approval_management_failed`、`invalid_params`、`approval_expired`、`approval_not_pending`、`approval_scope_widening`、`approval_verb_forbidden`（[`schema/hostipc/v1/README.md:312-364`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L312-L364)）；
- **Runtime 检查器与原生历史**：`runtime_inspector_failed`、`runtime_inspector_refused`、类型化 `runtime_history_*`（游标失效/重放、绑定变化或源版本变更）（[`schema/hostipc/v1/README.md:1-68`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L68)、[`schema/hostipc/v1/README.md:376-441`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L376-L441)）；
- **完成事件回放**：`runtime_completion_store_mismatch`、`runtime_completion_cursor_invalid`、`runtime_completion_args_invalid`（映射 `-32602`）、`runtime_completion_unwired`（映射 `-32601`）、`runtime_completion_failed`（映射 `-32603`）（[`schema/hostipc/v1/README.md:444-500`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L444-L500)）。

## 角色权限与双向方法矩阵

入站请求严格按三步鉴权：(1) 未知方法或方向非 `app_to_daemon` 返回 `-32601 unsupported`；(2) 已知 `app_to_daemon` 方法但角色不在允许列表返回 `-32011 role_forbidden`；(3) 服务端未注册 handler 返回 `-32601 unsupported`（[`schema/hostipc/v1/README.md:123-171`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L123-L171)、[`schema/hostipc/v1/methods.json:7-66`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L7-L66)）。`diagnostics` 与 `harness` 只能调用 `host.hello`、`host.health`、`host.native_host_smoke`（及 debug 门控下 `diagnostics` 可调 `host.phase0_probe`），调用其余 `app_to_daemon` 方法触发 `-32011`，反向发送 `daemon_to_app` / 通知方法触发 `-32601`（[`schema/hostipc/v1/README.md:123-171`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L123-L171)）。

| 方法组 / 方法 | 方向 | 允许角色 | Schema 文件 | 阶段状态与门控要点 |
| --- | --- | --- | --- | --- |
| `host.hello`, `host.health`, `host.native_host_smoke` | `app_to_daemon` | `app`, `diagnostics`, `harness` | `hello.json`, `host.json` | Phase 0 已实现；`native_host_smoke` 仅支持固定检查枚举 `shell/git/docker/ssh/kubectl/env`，无调用方 argv（[`schema/hostipc/v1/methods.json:68-140`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L68-L140)、[`schema/hostipc/v1/host.json:71-148`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/host.json#L71-L148)） |
| `host.phase0_probe` | `app_to_daemon` | `app`, `diagnostics` | `host.json` | 仅当 `CODEBRIDGE_PHASE0_DEBUG=1` 注册；按 `CODEBRIDGE_PHASE0_PROBE` 固定参数执行 6 类探针（忽略调用方 `args`），另支持守护进程 PID 内只读原生探针 `daemon-permissions`/`daemon-files-folders`（固定 10s/5s/3s 超时）（[`schema/hostipc/v1/README.md:209-244`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L209-L244)、[`schema/hostipc/v1/host.json:71-148`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/host.json#L71-L148)） |
| `host.prepare_restart` | `app_to_daemon` | `app` | `host.json` | 冻结未实现（`-32601`，不伪造 `prepared=false`）（[`schema/hostipc/v1/methods.json:68-140`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L68-L140)、[`schema/hostipc/v1/host.json:6-70`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/host.json#L6-L70)） |
| `runtime.health`, `runtime.events`, `runtime.command` | `app_to_daemon` | `app` | `runtime.json` | 需接入持久化 runtime store；`runtime.command`（Phase 3 实现，34 项命令枚举）要求 `runtime` 能力 + 每次实时签名复验（[`schema/hostipc/v1/methods.json:68-140`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L68-L140)、[`schema/hostipc/v1/methods.json:141-219`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L141-L219)、[`schema/hostipc/v1/runtime.json:47-120`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/runtime.json#L47-L120)） |
| `approval.decision` | `app_to_daemon` | `app` | `approval.json` | 人工审批决定（`allow`/`deny` + `once`/`session`/`project`/`always`）；要求 `runtime` 能力 + 实时签名复验，不回传 token（[`schema/hostipc/v1/methods.json:141-219`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L141-L219)、[`schema/hostipc/v1/approval.json:6-52`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/approval.json#L6-L52)） |
| `computer.state` | `app_to_daemon` | `app` | `computer-state.json` | 1.1 新增；唯一 App → Daemon Computer 路径，需 store + `minor >= 1` + `computer_state` 能力（[`schema/hostipc/v1/methods.json:141-219`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L141-L219)） |
| `credential.create`, `update`, `delete`, `list` | `app_to_daemon` | `app` | `credential.json` | Phase 1 已实现；签名 `local_ui` + 显式人工手势，精确 HTTPS origin、`expected_revision` 乐观锁，仅返回元数据（[`schema/hostipc/v1/methods.json:141-219`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L141-L219)、[`schema/hostipc/v1/methods.json:222-254`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L222-L254)、[`schema/hostipc/v1/credential.json:7-78`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/credential.json#L7-L78)） |
| `tunnel.status`, `tunnel.configure` | `app_to_daemon` | `app` | `tunnel.json` | Phase 1 已实现；handler 复验实时签名，仅传非密钥 `tunnel_id` 与 `0600` `api_key_file` 路径，持久化至 `tunnel.json`（`0600`，`source: "override"` 覆盖 `launchd`）且仅重启 `tunnel-client` 子进程（[`schema/hostipc/v1/README.md:172-208`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L172-L208)、[`schema/hostipc/v1/methods.json:222-254`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L222-L254)、[`schema/hostipc/v1/tunnel.json:7-47`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/tunnel.json#L7-L47)） |
| `hub.status`, `hub.configure`, `hub.disconnect` | `app_to_daemon` | `app` | `hub.json` | Phase 1 已实现；`hub.json` 顶部描述列明 `hub.status`/`configure`/`disconnect`/`embedded_status`/`embedded_configure`/`token_rotate` 均要求协商 `hub` 能力（`CapHub`）及实时签名复验，且 `hub.json` 各参数/结果对象均为 `additionalProperties: false`。管理本机到 Universal Remote MCP Hub 的连接（`state` 枚举 `not_configured`/`connecting`/`connected`/`reconnecting`/`failed`/`stopped`，`source` 枚举 `override`/`config`/`none`）；`hub.configure` 必填 `hub_url`（可选 `enrollment_code`、`host_id`、`host_name`、`allow_computer`、`tls_ca_file`），设备凭据写入 `0600 hub-link-cred.json` 且不回传密钥；`hub.disconnect` 停止连接并删除 `hub-link.json` 与 `hub-link-cred.json`（[`schema/hostipc/v1/methods.json:255-288`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L255-L288)、[`schema/hostipc/v1/hub.json:1-39`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/hub.json#L1-L39)） |
| `hub.embedded_status`, `hub.embedded_configure`, `hub.token_rotate` | `app_to_daemon` | `app` | `hub.json` | Phase 1 已实现；管理守护进程内置 Embedded HTTP MCP Hub（要求 `hub` 能力与实时签名复验）。`hub.embedded_status` 返回无密钥运行态、会话/token 计数及可选 `connected_clients` 对象数组（未列入 `required`，Schema 未约束元素属性）；`hub.embedded_configure`（必填 `enabled`，支持 `listen_addr`、`public_url`、`auth_mode` 枚举 `bearer`/`oauth`/`both`、`accept_peers`、`stateless`、`behind_reverse_proxy`、`insecure_lan`、`allow_computer`、`schema_profile` 枚举 `universal`/`raw`）持久化 `embedded-hub.json` 并在线启停/重启而不重启 `codebridged`，强制 fail-closed 监听传输策略；`hub.token_rotate` 按 `scope_channel`（`local_mcp`/`remote_ai`）轮换或签发 Bearer token，并仅一次返回明文 `cbk_...` 供本地操作员复制（[`schema/hostipc/v1/methods.json:289-323`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L289-L323)、[`schema/hostipc/v1/hub.json:40-102`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/hub.json#L40-L102)） |
| `hub.cloudflare_status`, `hub.cloudflare_configure` | `app_to_daemon` | `app` | `hub.json` | Phase 1 已实现；管理守护进程托管的 `cloudflared` 隧道，将本地 Embedded HTTP MCP 回环监听暴露出去。`hub.cloudflare_status` 返回无密钥读模型（必填 `enabled`、`mode` 枚举 `quick`/`named`、`state` 枚举 `stopped`/`starting`/`running`/`waiting_for_hub`/`binary_missing`/`backoff`/`failed`、`restarts`、`binary_found`、`has_token`、`source` 枚举 `override`/`none`，及可选 `pid`、`binary`、`target_url`、`public_url`、`detected_url`、`effective_url`、`token_file`、`last_error`）；`hub.cloudflare_configure`（必填 `enabled`，可选 `mode`、`public_url`、`token_file`、`binary_path`）仅将非密钥引用持久化到 `cloudflare-tunnel.json` 并启停/重启受托管 `cloudflared` 子进程，named 隧道 token 留在 `0600` 文件且仅经子进程环境变量注入（[`schema/hostipc/v1/methods.json:324-346`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L324-L346)、[`schema/hostipc/v1/hub.json:103-136`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/hub.json#L103-L136)） |
| `computer.describe`, `computer.targets` | `daemon_to_app` | `app` | `computer.json` | Phase 0/1 均未派发（`-32601`）（[`schema/hostipc/v1/methods.json:348-365`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L348-L365)） |
| `computer.open_session`, `observe`, `act`, `control`, `close_session` | `daemon_to_app` | `app` | `computer.json` | Phase 1 LOCAL 已实现；仅经持有 `computer.state` 上报权且协商 `computer` 能力的连接下发；`act` 现阶段仅放行 `move`/`wait`；`observe` 随后带单张二进制附件帧（[`schema/hostipc/v1/methods.json:367-425`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L367-L425)、[`schema/hostipc/v1/computer.json:184-250`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/computer.json#L184-L250)、[`schema/hostipc/v1/computer.json:346-425`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/computer.json#L346-L425)、[`schema/hostipc/v1/computer.json:455-530`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/computer.json#L455-L530)） |
| `computer.preview_start`, `preview_frame`, `preview_event`, `preview_stop` | `daemon_to_app` | `app` | `computer.json` | Phase 2 实时预览；`preview_frame` 长轮询（`wait_ms` `0..1000`）并通过响应二进制附件帧传 H.264 Annex-B 采样，`preview_event` 向仲裁器透传远程人工控制/输入事件（[`schema/hostipc/v1/methods.json:427-473`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L427-L473)、[`schema/hostipc/v1/computer.json:455-530`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/computer.json#L455-L530)、[`schema/hostipc/v1/computer.json:558-634`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/computer.json#L558-L634)） |
| `approval.present`, `approval.cancel` | `daemon_to_app` | `app` | `approval.json` | 冻结未实现（`-32601`）（[`schema/hostipc/v1/methods.json:475-492`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L475-L492)、[`schema/hostipc/v1/approval.json:6-52`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/approval.json#L6-L52)） |
| `notify.post` | `daemon_to_app_notification` | `app` | `notify.json` | Phase 0 已实现单向通知；`kind:"run"` 时强制固定标题/正文、被动紧急度与确定性 `notification_id`（[`schema/hostipc/v1/methods.json:494-503`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L494-L503)、[`schema/hostipc/v1/notify.json:7-43`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/notify.json#L7-L43)） |

## 协议级安全不变量

### `computer.state` 确认式上报与围栏

- **事务确认而非授权租约**：`computer.state` 必须是 JSON-RPC **request**，响应返回 `arbiter_instance`、`sequence` 与 `journal_pos` 表示 Runtime 已在单次 SQLite 事务内提交主机投影、ComputerSession 状态与 journal。App 上报的是本地已生效的状态迁移，停止输入永不等待 daemon 同意；丢失 ACK 绝不授权输入，任何 ACK 都不是控制租约（[`schema/hostipc/v1/README.md:259-311`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L259-L311)、[`schema/hostipc/v1/computer-state.json:7-51`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/computer-state.json#L7-L51)）。
- **单上报主权与递增围栏**：首个通过校验的 `app`（`minor >= 1` + `computer_state`）上报将该连接锁定为唯一 reporting owner，竞争连接直接拒绝而非静默切换。首报必须为 `sequence = 1` 且 `reason = "reset"`；`arbiter_instance` 为每次引擎/连接生命周期生成的全新 UUID，退役实例永不复用。后续 `sequence` 在实例内严格连续且受限于安全整数 `9007199254740991`；语义一致的最新快照重传幂等返回原 ACK 且不重复写日志，旧序、跳号、篡改重传或错实例均 fail closed（[`schema/hostipc/v1/README.md:259-311`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L259-L311)、[`schema/hostipc/v1/computer-state.json:7-51`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/computer-state.json#L7-L51)）。
- **投影隔离与故障收口**：快照最多含 128 个会话元数据，绝不携带像素、帧、grant、审批令牌、输入动作或人类凭据；上报不能新建会话或放宽策略（未知 session ID 拒收，缺席的非终态会话挂起而不关闭，同实例内 `controller_epoch`/`geometry_generation` 单调不减，终态不可复活）。`human_hold` 持久化跨越缺席、reset、断连与 daemon 重启，且 `resume_agent` 仅认人类操作者，模型伪造 `actor` 元数据无效。上报连接 EOF 或守护进程启动恢复时，原子挂起全部非终态会话并置 `controller = "none"`、`human_hold = true`、帧与租约失效；`display_off_awake` 与 `system_sleep` 语义区分；权限读数仅为观测，实际捕获/输入点须重新查询 OS（[`schema/hostipc/v1/README.md:259-311`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L259-L311)、[`schema/hostipc/v1/computer-state.json:7-51`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/computer-state.json#L7-L51)）。
- **反向操作绑定与防死锁**：`computer.*` 反向操作只允许发往持有 `computer.state` 上报权的同一连接，且反向派发不得同步阻塞在接收响应的同一 socket 读循环上（[`schema/hostipc/v1/README.md:172-208`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L172-L208)、[`schema/hostipc/v1/README.md:259-311`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L259-L311)）。

### `runtime.command` 检查器、审批管理与完成事件回放

所有 `runtime.command` 沿用 `{command, args}` / `{command, ok, detail}` 信封，均要求 `role:"app"`、已协商 `runtime` 能力及每次请求实时代码签名复验，且所有错误必须显式返回 RPC 错误，绝不伪装为空数组成功（[`schema/hostipc/v1/README.md:312-364`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L312-L364)、[`schema/hostipc/v1/README.md:376-441`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L376-L441)、[`schema/hostipc/v1/runtime.json:286-347`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/runtime.json#L286-L347)）：

- **本地审批管理（`approval_status` / `approval_revoke`）**：同一签名 App 可用 `--approvals-only` 模式运行（非新身份、无权限旁路）。`approval_status` 返回 `approval_api_version: 1`、`once_ttl_seconds: 300`、全部活跃 Once 及最多 100 条近期终止 Once；`approval_revoke` 校验 `grant_id` + `approval_id` 同源绑定并原子撤回未消费授权，重复撤回幂等返回终态，`consumed` 状态不可回滚。原始 `remote_human` 请求即使经 `local_ui` 决策仍封顶于 `once`/`session` 且禁止 `secret.read`/`cloud.upload`；pending 精确 10 分钟超时，新 Once 精确 5 分钟过期；daemon 重启前统一作废旧 Once 与 pending，清理失败则中止启动（[`schema/hostipc/v1/README.md:312-364`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L312-L364)、[`schema/hostipc/v1/runtime.json:286-347`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/runtime.json#L286-L347)）。
- **只读 Run 检查器（`runs_list` / `run_inspect`）**：仅常规签名 App 可调（不含 `--approvals-only`），返回 `runtime_view_version: 1` 与单请求只读快照。`runs_list` 按 `created_at DESC, id DESC` 键集分页（limit 默认 50、上限 100，游标须匹配过滤条件）；`run_inspect` 事件按 `seq` 升序，`artifacts` 与 `computer_sessions` 各限 32 项并带截断标志，整包序列化上限 **480 KiB**（低于 512 KiB 留帧余量）（[`schema/hostipc/v1/README.md:376-441`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L376-L441)、[`schema/hostipc/v1/runtime.json:212-285`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/runtime.json#L212-L285)、[`schema/hostipc/v1/runtime.json:286-347`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/runtime.json#L286-L347)）。
- **原生历史投影（`run_history`）**：参数严格限定 `{run_id, cursor?, limit?}`（`limit` 默认 20、范围 `1..50` 表示消费的原生记录条数，绝不接受路径/provider/原生 ID）；读取前后双检 Run/ProviderSession/Session/Project 持久化绑定（支持已归档 Session）。返回恒定 `scope: "provider_session"`、`coverage: "partial"`，每页至多 200 行且 `<= 480 KiB`；HMAC 游标绑定 Run、Store 实例、完整绑定关系、源修订号与位置；`unavailable` 必含受限 `reason`、空 `entries`/`next_cursor` 与 `source_eof: false`（区别于完整空历史）（[`schema/hostipc/v1/README.md:1-68`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L68)、[`schema/hostipc/v1/runtime.json:147-211`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/runtime.json#L147-L211)）。
- **完成事件回放与唤醒解耦（`completion_events` + `notify.post`）**：仅非 `NativeFilesOnly` 且接线持久化 store 时可用。省略 `after_pos` 在当前 `head_pos` 引导且不回放旧事件；增量回放必须携带精确 32 位十六进制 `store_id`（`StoreInstallID`，不可自 socket 路径推导）。单只读事务每页最多扫描 1000 条全局 journal 行并返回至多 200 条终态记录（`completed`/`failed`/`cancelled`/`timeout`/`interrupted`），仅采信首条与持久化 Run 终态/时间/身份精确一致的 runtime 来源记录（后续 `artifact.created` 不遮蔽，重复声明不重发），确定性 `notification_id` 为 `run:<run_id>:<seq>`，即使页面过滤为空也要推进 `next_pos` 并以 `next_pos < head_pos` 判定 `has_more`。`notify.post`（`kind: "run"`）仅是启动时从 head 起步的尽力唤醒提示，App 必须以 `completion_events` 确认并自管去重与游标持久化（[`schema/hostipc/v1/README.md:444-500`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L444-L500)、[`schema/hostipc/v1/runtime.json:147-211`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/runtime.json#L147-L211)、[`schema/hostipc/v1/notify.json:7-43`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/notify.json#L7-L43)）。

### 脱敏边界与信息隔离

- **先全量脱敏、再 UTF-8 截断**：`run_inspect` 的 `task`/`output` 与 `run_history` 各展示字段必须先加载合法全量源值（`run_inspect` 上限 64 KiB，超限显式失败而非预切片），对解码后字符串（含 JSON Unicode、引号、反斜杠转义）执行已知密钥脱敏，之后才按 8192 字节（8 KiB）做 UTF-8 安全展示截断，避免跨截断边界的密钥前缀泄露；经改写记录重序列化并标记 `truncated: true`（[`schema/hostipc/v1/README.md:1-68`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L68)、[`schema/hostipc/v1/README.md:376-441`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L376-L441)、[`schema/hostipc/v1/runtime.json:147-211`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/runtime.json#L147-L211)）。
- **白名单标量与隐蔽推理拦截**：`inspectorRaw` 仅限签名本地 UI 查看且仅接受 8 个摄入标量键（`kind`、`type`、`event`、`session_id`、`thread_id`、`id`、`status`、`pid`），未知键、嵌套结构或 thinking/reasoning 类型一律拦截为 `text: "{}", truncated: true`；缺失、跨 Run 归属或超 7 天记录返回 `available: false, text: "", truncated: false`（读操作不清理也不续期，且不暴露/不接受 raw ID 作查询权威）；`thinking` 仅允许枚举力度标签，不重建自由文本推理（[`schema/hostipc/v1/README.md:376-441`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L376-L441)、[`schema/hostipc/v1/runtime.json:212-285`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/runtime.json#L212-L285)）。
- **不透明 ID fail-closed 与跨领域零密钥**：若不透明 DTO ID 会被已知密钥脱敏改写，检查器 fail closed、完成事件直接扣留，绝不静默改写为失效游标。所有存储文本均按不可信纯文本处理；审批投影无 token，`completion_events` 与 `notify.post` 不含 task/output/payload/路径/token，`credential.*` 响应不返回密码（明文单向入 Keychain，不入 SQLite/journal/日志），`tunnel.*` 仅传文件路径引用不碰密钥值，`hub.status`/`configure`/`disconnect`/`embedded_status`/`embedded_configure` 不返回密钥（`hub.configure` 将设备凭据持久化至 `0600 hub-link-cred.json`），仅 `hub.token_rotate` 例外一次性返回新轮换/签发的 `cbk_...` 明文 Bearer token 供本地操作员复制（[`schema/hostipc/v1/README.md:172-208`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L172-L208)、[`schema/hostipc/v1/README.md:312-364`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L312-L364)、[`schema/hostipc/v1/README.md:376-441`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L376-L441)、[`schema/hostipc/v1/README.md:444-500`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L444-L500)、[`schema/hostipc/v1/credential.json:7-78`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/credential.json#L7-L78)、[`schema/hostipc/v1/tunnel.json:7-47`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/tunnel.json#L7-L47)、[`schema/hostipc/v1/methods.json:255-288`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L255-L288)、[`schema/hostipc/v1/methods.json:289-323`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L289-L323)、[`schema/hostipc/v1/hub.json:40-102`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/hub.json#L40-L102)）。
- **Cloudflare Tunnel 零密钥引用**：`hub.cloudflare_status` 与 `hub.cloudflare_configure` 均不返回密钥；`hub.cloudflare_configure` 仅将非密钥引用持久化至 `cloudflare-tunnel.json`（参数限定 `enabled`、`mode`、`public_url`、`token_file`、`binary_path`），named 隧道 token 保存在 `0600` 文件中且仅经 `cloudflared` 子进程环境变量注入（[`schema/hostipc/v1/methods.json:324-346`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L324-L346)、[`schema/hostipc/v1/hub.json:103-136`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/hub.json#L103-L136)）。
