# Computer 状态上报与安全控制契约

> 定义 macOS Swift 端 CodeBridgeIPC 面向设备控制与安全边界的 Host IPC 线协议绑定，涵盖 computer.state 确认式状态上报、daemon_to_app 的 Computer 操作与 H.264 预览流、本地凭据库单向上送、 隧道目标热切换，以及 TrustedExecution 与 Native File/Shell/Computer 信任策略客户端。修改桌面控制、 权限预检、凭据或信任授权的 Swift/Go 跨端契约前必读。

## 契约全景与通信拓扑

`CodeBridgeIPC` 在底层 Unix Socket 帧传输与对端签名核验之上（详见 `host-ipc-protocol/swift-session-and-peer-trust`），为已签名的 `CodeBridge.app`（`HostIPCRole.app`）与 `codebridged` 提供五组面向设备控制和安全边界的强类型 JSON-RPC 2.0 线协议绑定 ([`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:4-48`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L4-L48))。其中仅 `computer.*` 操作与预览流为 `daemon -> app` 反向调用，其余状态上报、凭据写入、隧道切换与信任策略控制均为 `app -> daemon` 请求。

```mermaid
flowchart LR
    subgraph App["CodeBridge.app (CodeBridgeIPC)"]
        CS["ComputerStateParams / validation()"]
        OPS["HostIPCComputerMethod (11 个方法)"]
        CRED["CredentialWire (单向写明文)"]
        TUN["TunnelWire + HostIPCPaths (0600 路径)"]
        TRUST["TrustedExecutionClient / Native*TrustClient"]
        SESS["HostIPCSession / HostIPCClient"]
    end

    subgraph Daemon["codebridged (Host IPC 服务端)"]
        D_STATE["computer.state 事务落盘与 ACK"]
        D_COMP["Computer 操作调度与附件接收"]
        D_VAULT["本地凭据库 (credential.*)"]
        D_TUN["tunnel-client 监管 (tunnel.*)"]
        D_RT["runtime.command 签名角色与策略存储"]
    end

    CS -- "App->daemon: computer.state (minor>=1)" --> SESS
    SESS -- "JSON-RPC 请求 + journal_pos ACK" --> D_STATE
    D_COMP -- "daemon->app: computer.* / preview_*" --> SESS
    SESS -- "serveRequest + 附件帧 / ComputerEngineError" --> OPS
    CRED -- "credential.create/update/delete/list" --> SESS
    SESS --> D_VAULT
    TUN -- "tunnel.status / tunnel.configure" --> SESS
    SESS --> D_TUN
    TRUST -- "runtime.command (trusted_execution_* / native_*_trust_*)" --> SESS
    SESS --> D_RT
```

主要调用方位于 `macos-desktop-app/macos-app-workbench` 对应的 `CodeBridgeApp` 目标中，包括 `HostStateReporter`、`DaemonClient`、`DesktopAccessWindowController`、`DesktopWorkspaceViewModel` 与 `MenuBarController`；对应的 Go 服务端契约见 `host-ipc-protocol`、`daemon-mcp-core/computer-preview-and-security` 与 `daemon-mcp-core/daemon-lifecycle-and-tunnel`。

## `computer.state` 确认式安全状态上报

`computer.state`（`HostIPCMethod.computerState`）是 `app -> daemon` 的确认式状态上报方法，要求 `host.hello` 协商出协议次版本 `minor >= 1` 并授予 `computer_state` 能力 ([`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:4-48`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L4-L48), [`desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift:218-248`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift#L218-L248))。该通道仅同步主机观测状态，绝不下发输入动作、授予控制权或携带像素、帧 ID、操作者身份与审批令牌 ([`desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift:1-52`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift#L1-L52))。

### 环境、被动权限预检与状态边界

- **主机环境状态 `ComputerStateEnvironment`**：包含 `unknown`、`available`、`screen_locked`、`screen_saver`、`display_off_awake`、`system_sleep`、`off_console` 七种状态 ([`desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift:1-52`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift#L1-L52))。
  - `display_off_awake` 与 `system_sleep` 严格区分：`permitsObservation` 仅在 `available` 或 `display_off_awake` 时为 `true`（物理显示器熄屏但主机保持清醒且 ScreenCaptureKit 可证明新鲜非黑帧时仍允许观测）；`system_sleep`、`screen_locked`、`screen_saver`、`off_console`、`unknown` 均 fail-closed 拒绝观测。
  - `permitsInputControl` 仅在 `available` 时为 `true`：合成输入限定在已解锁且处于控制台前景的桌面，严禁在 `display_off_awake` 下通过注入输入唤醒显示器。
- **被动权限预检 `ComputerStatePermissions`**：记录 `screen_recording`、`accessibility`、`input_monitoring` 三项 `ComputerPermissionStatus`（`granted` / `denied` / `unknown`），默认值为全 `.unknown` ([`desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift:54-106`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift#L54-L106))。此处只做被动状态观测、永不弹窗触发权限申请；`unknown` 语义为“未证明”而非“已授予”。权限门控按用途分离：`permitsObservation` 仅要求 `screen_recording == .granted`（`controller == .none` 观测不要求辅助功能或输入监控）；`permitsInput`（别名 `allGranted`）要求三项全部为 `.granted`。
- **上报原因 `ComputerStateReason`**：覆盖 14 种触发原因（`reset`、`local_input_preemption`、`suspension`、`controller_changed`、`geometry_changed`、`permission_changed`、`screen_lock`、`screen_saver`、`display_off_awake`、`system_sleep`、`fast_user_switch`、`emergency_stop`、`session_closed`、`unknown`）([`desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift:1-52`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift#L1-L52))。

### 会话快照、单调序列、`epoch` 与 `human_hold` 约束

请求结构 `ComputerStateParams`（全 snake_case 字段：`arbiter_instance`、`sequence`、`reason`、`environment`、`permissions`、`sessions`）在发送前必须通过本地 fail-closed 校验 `validation()` ([`desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift:108-167`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift#L108-L167), [`desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift:168-233`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift#L168-L233))：

| 校验维度 | 强约束规则 |
|---|---|
| `arbiter_instance` 与 `sequence` | `arbiter_instance` 必须为合法 UUID；`sequence` 位于 `1...ComputerStateBounds.maxSafeInteger`（`9_007_199_254_740_991`）；`sequence == 1` 时 `reason` 必须为 `.reset`（可经 `ComputerStateParams.reset(...)` 构造）。 |
| 会话标识与数量上限 | `sessions.count <= 128`（`ComputerStateBounds.maxSessions`）；每条 `ComputerStateSessionSnapshot` 的 `computer_session_id` 必须由 daemon 创建，带 `cmp_` 前缀、UTF-8 长度 `5...256` 且同包内去重。 |
| `reset` 清零语义 | `reason == .reset` 时不允许任何会话处于 `state == .active` 或 `controller != .none`。 |
| 控制器、`human_hold` 与单持有者 | `controller`（`none`/`agent`/`human`）非 `.none` 时必须满足 `state == .active`，且整台主机至多 1 个输入持有者；当 `human_hold == true` 时禁止 `controller == .agent`（人类接管保持态阻断 Agent 持控）。 |
| `epoch` 与几何代次 | `controller_epoch` 与 `geometry_generation` 均须在 `0...maxSafeInteger` 范围内。 |
| 环境与权限耦合 | `state == .active` 要求 `environment.permitsObservation && permissions.permitsObservation`；`controller != .none` 要求 `environment.permitsInputControl && permissions.permitsInput`。 |

### 确认应答与持久化连接监听

`HostIPCClient.computerState(_:timeout:)` 与异步全双工入口 `HostIPCSession.computerState(_:)` 均先执行 `params.validation()`（失败即抛 `HostIPCError.invalidParams` 且不发出网络帧），收到响应后解码 `ComputerStateResult`（`arbiter_instance`、`sequence`、`journal_pos`）并校验 `result.acknowledges(params)`：要求 `journal_pos > 0` 且精确回显本次请求的 `arbiter_instance` 与 `sequence`，不匹配即作为协议违规抛出 `HostIPCError.malformedResponse` ([`desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift:235-251`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift#L235-L251), [`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:422-450`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L422-L450), [`desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift:367-386`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift#L367-L386))。使用 `HostIPCClient` 维护长连接上报时，可通过 `receiveInbound(timeout:)` 在空闲间隔检测对端 EOF 或入站帧，但必须与 `call(...)` 严格串行在同一队列 ([`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:523-555`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L523-L555))。

## `daemon_to_app` Computer 操作与实时预览流

当 daemon 在握手期间协商 `HostIPCCapabilityName.computer`（`"computer"`）后，通过全双工 `HostIPCSession` 反向调用 App 侧注册的 11 个冻结方法（`HostIPCComputerMethod`）([`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:7-52`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L7-L52), [`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:134-189`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L134-L189))：

| 分组 | 方法名 | 请求参数 | 返回结果 |
|---|---|---|---|
| 发现与目标 | `computer.describe` / `computer.targets` | 无参数或空对象 | `ComputerTargetsResult`（`targets: [ComputerDisplayTarget]` 含 `ComputerDisplayGeometry` 与 `geometry_generation`） ([`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:134-189`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L134-L189)) |
| 会话生命周期 | `computer.open_session` / `computer.control` / `computer.close_session` | `ComputerOpenSessionParams`（含 `grants: ComputerGrantWire`、`lease: ComputerLeaseWire`）/ `ComputerControlParams`（`op`、`actor?`、`frame_id?`）/ `ComputerCloseSessionParams` | `ComputerSessionStateResult`（`state`、`controller`、`controller_epoch?`、`arbiter_instance?`、`geometry_generation?`、`human_hold?`、`reason?`） ([`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:191-267`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L191-L267), [`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:467-507`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L467-L507)) |
| 静态观测与动作 | `computer.observe` / `computer.act` | `ComputerObserveParams` / `ComputerActParams`（`frame_id`、图像坐标空间 `[ComputerActionWire]`、`observe_after?`） | `ComputerObserveResult`（`frame_id`、`geometry_generation`、`controller_epoch`、`attachment_id?`、`image: ComputerImageWire?`、`cursors`、逻辑几何与 `excluded_windows`）/ `ComputerActResult`（逐项 `ComputerActionResultWire` 及可选随附 `frame`） ([`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:269-332`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L269-L332), [`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:334-407`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L334-L407), [`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:409-465`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L409-L465)) |
| Phase 2 实时预览流 | `computer.preview_start` / `computer.preview_frame` / `computer.preview_event` / `computer.preview_stop` | `ComputerPreviewStartParams`（`target_id`、`control`）/ `ComputerPreviewFrameParams`（`wait_ms`）/ `ComputerPreviewEventParams`（`op`、`action?`）/ `ComputerPreviewStopParams` | `ComputerPreviewStartResult`（`width`、`height`、`fps`、`video_codec`、`control`、`display_id?`）/ `ComputerPreviewFrameResult`（`sample?`、`key_frame?`、`timestamp_us?`、`attachment_id?`、`capture_state?`、`last_complete_age_ms?`）/ `ComputerPreviewEventResult`（`accepted`、`reason?`、`controller?`、`controller_channel?`、`controller_epoch?`）/ `ComputerPreviewStopResult`（`stopped`） ([`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:7-52`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L7-L52), [`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:54-132`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L54-L132)) |

### 二进制附件随路传输与结构化拒绝错误

- **响应加附件帧**：`HostIPCSession.serveRequest` 执行已注册的 handler 后，先写回 JSON-RPC 响应帧；若 handler 同时返回二进制附件（如 `computer.observe` 图像或 `computer.preview_frame` H.264 采样载荷），紧接着经 `FrameCodec.encodeAttachment` 发送附件帧并通过 `attachment_id` 与 JSON 响应关联 ([`desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift:473-518`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift#L473-L518))。
- **稳定拒绝原因与错误映射**：`ComputerRefusal` 冻结了 18 个拒绝码（`engine_unavailable`、`unknown_session`、`stale_frame`、`controller_changed`、`geometry_changed`、`frame_expired`、`human_hold`、`not_active`、`protected_surface`、`out_of_scope`、`focus_changed`、`unsupported_action_kind`、`invalid_params`、`input_unavailable`、`permission_denied`、`display_unavailable`、`environment_unsafe`、`session_terminal`）。引擎抛出 `ComputerEngineError`（默认 `code: -32603`，快捷构造 `invalidParams(_:)` 为 `-32602`）时，`serveRequest` 将其序列化为 JSON-RPC 错误，`message` 取 `reason`、`data` 为 `{"reason": ..., "detail": ...}`；未注册方法返回 `-32601`，其余未知异常回落为 `-32603` ([`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:134-189`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L134-L189), [`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:467-507`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L467-L507), [`desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift:473-518`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift#L473-L518))。

## 本地凭据库单向上送契约

凭据管理通过 `HostIPCCapability.credentials`（`"credentials"`）能力暴露四个 `app -> daemon` 方法：`credential.create`、`credential.update`、`credential.delete`、`credential.list` ([`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:4-48`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L4-L48), [`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:480-514`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L480-L514))。

- **明文单向写入**：仅 `CredentialCreateParams`（`label`、`origin`、`username`、`password`、`project_id?`）与 `CredentialUpdateParams`（含 `credential_id`、`expected_revision` 及上述字段）携带凭据明文；客户端代码明确禁止日志打印或本地持久化这些参数 ([`desktop/macos/Sources/CodeBridgeIPC/CredentialWire.swift:3-55`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/CredentialWire.swift#L3-L55), [`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:480-514`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L480-L514))。
- **版本并发控制与过滤**：`CredentialUpdateParams` 与 `CredentialDeleteParams` 必须携带 `expected_revision: Int64` 供 daemon 做乐观锁校验；`CredentialListParams` 支持可选 `usable_only: Bool?` ([`desktop/macos/Sources/CodeBridgeIPC/CredentialWire.swift:3-55`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/CredentialWire.swift#L3-L55))。
- **只返元数据与版本号**：写操作返回 `CredentialMetadataResult`，列表返回 `CredentialListResult`，二者均只承载 `CredentialMetadata`（`credential_id`、`label`、`origin`、`revision`、`lifecycle`、`reason?`、`created_ms`、`updated_ms`），结构上不包含 `username`/`password`。`CredentialLifecycle` 涵盖 `staged`、`ready`、`updating`、`deleting`、`deleted`、`unavailable` 六种状态 ([`desktop/macos/Sources/CodeBridgeIPC/CredentialWire.swift:57-98`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/CredentialWire.swift#L57-L98))。

## 隧道目标热切换契约

控制面隧道管理提供 `tunnel.status` 与 `tunnel.configure` 两个 `app -> daemon` 方法，仅允许 `HostIPCRole.app` 调用，且 daemon 每次重验调用进程的实时代码签名（否则拒绝为 `role_forbidden` 或 `unauthorized_peer`）([`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:4-48`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L4-L48), [`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:480-514`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L480-L514))。

- **秘密不跨 IPC 线协议**：`TunnelConfigureParams` 仅包含非秘密引用 `tunnel_id` 与 `api_key_file`。API Key 由 App 自行写入 0600 权限文件 `HostIPCPaths.tunnelAPIKeyPath`（位于 0700 目录 `~/Library/Application Support/CodeBridge/private/tunnel-api-key`），`tunnel.configure` 只传递该路径，daemon 将其原样作为 `--control-plane.api-key file:<path>` 交给 `tunnel-client` ([`desktop/macos/Sources/CodeBridgeIPC/TunnelWire.swift:3-55`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/TunnelWire.swift#L3-L55), [`desktop/macos/Sources/CodeBridgeIPC/HostIPCPaths.swift:45-67`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCPaths.swift#L45-L67))。
- **子进程热替换与读模型**：`tunnel.configure` 仅替换重启 `tunnel-client` 子进程，daemon 本体、进行中的 Runs 与当前 Host IPC 连接保持不中断；两方法均返回 `TunnelStatusResult`（`configured`、`supervised`、`state`、`pid?`、`restarts`、`last_error?`、`tunnel_id?`、`api_key_file?`、`binary?` 以及指示生效来源的 `source`：`"override"` / `"launchd"` / `"none"`）([`desktop/macos/Sources/CodeBridgeIPC/TunnelWire.swift:3-55`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/TunnelWire.swift#L3-L55), [`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:480-514`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L480-L514))。

## `TrustedExecution` 与原生信任策略控制

`TrustedExecutionClient`、`NativeFileTrustClient`、`NativeShellTrustClient` 与 `NativeComputerTrustClient` 共享同一已签名所有者短连接模式：每次调用新建 `HostIPCClient`（`role: HostIPCRole.app`，`capabilities: ["host", "runtime"]`，`timeout: 30`，默认套接字 `HostIPCPaths.socketPath`），经 `runtimeCommand(_:args:)` 发送 `runtime.command`（`{"command": name, "args": args}`），验证响应回显 `command == name`、`ok == true` 且含 `detail` 后解码目标模型，否则抛出 `ApprovalManagementError.invalid(...)` ([`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:370-388`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L370-L388), [`desktop/macos/Sources/CodeBridgeIPC/ApprovalManagement.swift:43-65`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ApprovalManagement.swift#L43-L65))。主体身份由 daemon 从已认证配置中决定，App 仅传递 `caller_class`、授权范围与显式确认标志。

### 策略模型、命令表与客户端校验规则

| 客户端类型 | `runtime.command` 命令集与确认标志 | 客户端 `validate()` 核心约束与注意事项 |
|---|---|---|
| `TrustedExecutionClient` | `trusted_execution_status`、`trusted_execution_apply`（固定 `caller_class: "remote_ai"`、`confirm_trusted_execution: true`，可选 ISO8601 `expires_at`；参数模型 `TrustedExecutionConfiguration` 覆盖项目/文件/Shell/Agent/Browser 策略）、`trusted_execution_revoke` ([`desktop/macos/Sources/CodeBridgeIPC/TrustedExecution.swift:82-157`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/TrustedExecution.swift#L82-L157)) | `TrustedExecutionStatus.validate()` 检查 `state` 属于 `disabled` / `interactive` / `trusted_unattended` / `restricted_unattended`、`principal_id` 非空且 `<= 512` 字节；`disabled` 时 `policy` 必为 `nil`；启用态要求 `policy.principal_id == principalID`、`policy.caller_class == "remote_ai"`、`policy.mode.rawValue == state`、`policy_id` 非空，并级联校验附带的 `files`、`shell`（须同 `principal_id` 与 `caller_class`）及 `computer`（`ncg_` 前缀、`principal_id` 一致、`can_observe == true`、`displays` 与 `app_selectors` 非空） ([`desktop/macos/Sources/CodeBridgeIPC/TrustedExecution.swift:3-80`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/TrustedExecution.swift#L3-L80))。 |
| `NativeFileTrustClient` | `native_files_trust_status`、`native_files_trust_grant`（`caller_class`、`roots`、`actions`、`confirm_broad`）、`native_files_trust_revoke` ([`desktop/macos/Sources/CodeBridgeIPC/NativeFileTrust.swift:3-73`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/NativeFileTrust.swift#L3-L73)) | `NativeFileTrustGrant.validate()` 要求 `grant_id` 以 `nfg_` 开头、`caller_class` 属 `remote_ai`/`local_mcp`、`principal_id` 非空 `<= 512` 字节、`roots` 为 1–64 条以 `/` 开头且 `<= 4096` 字节的路径、`actions` 非空且为 `{"read","list","write","edit"}` 子集、`created_at` 与非零 `revoked_at` 须经 `ApprovalDisplay.date` 解析为合法 ISO8601；`live` 将 `nil` 或 Go 零时间 `"0001-01-01T00:00:00Z"` 均视为有效。三个方法均在返回前校验 ([`desktop/macos/Sources/CodeBridgeIPC/NativeFileTrust.swift:3-73`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/NativeFileTrust.swift#L3-L73))。 |
| `NativeShellTrustClient` | `native_shell_trust_status`、`native_shell_trust_grant`（`caller_class`、`confirm_full_user_shell`）、`native_shell_trust_revoke` ([`desktop/macos/Sources/CodeBridgeIPC/NativeShellTrust.swift:3-82`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/NativeShellTrust.swift#L3-L82)) | `NativeShellTrustGrant.validate()` 要求 `nsg_` 前缀、`caller_class` 属 `remote_ai`/`local_mcp`、`principal_id` 非空 `<= 512` 字节、`scope` 为 `"macos_user_identity"` 或带非空 `roots` 的 `"project"`，时间格式与 `live` 零时间语义同 `NativeFileTrustGrant`；`NativeShellTrustStatus.validate()` 额外要求顶层 `scope == "macos_user_identity"`。三个方法均在返回前校验 ([`desktop/macos/Sources/CodeBridgeIPC/NativeShellTrust.swift:3-82`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/NativeShellTrust.swift#L3-L82))。 |
| `NativeComputerTrustClient` | `native_computer_trust_status`、`native_computer_trust_grant`（`can_input`、`displays` 默认 `["*"]`、`app_selectors` 默认 `["*"]`、`confirm_desktop_access: true`、`confirm_input_control: input`）、`native_computer_trust_revoke` ([`desktop/macos/Sources/CodeBridgeIPC/NativeComputerTrust.swift:3-71`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/NativeComputerTrust.swift#L3-L71)) | `NativeComputerTrustStatus.validate()` 要求 `generation < UInt64.max`、`grants.count <= 200`，且每条 `NativeComputerGrantRecord` 具 `ncg_` 前缀、`principal_id <= 512` 字节、`can_observe == true`、`displays` 与 `app_selectors` 非空。需注意两处与 File/Shell 的边界差异：`liveGrant` 仅判断 `revoked_at == nil`（未特判 `"0001-01-01T00:00:00Z"`），且客户端仅对 `NativeComputerTrustStatus` 自动调用 `validate()`，对单条 `grant`/`revoke` 返回的 `NativeComputerGrantRecord` 未二次校验 ([`desktop/macos/Sources/CodeBridgeIPC/NativeComputerTrust.swift:3-71`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/NativeComputerTrust.swift#L3-L71))。 |

## 稳定性保证与调用方约束

1. **线协议字段与方法冻结**：所有 `Codable` 结构体均采用显式 `snake_case` 属性名与 `HostIPCMethod` / `HostIPCComputerMethod` / `ComputerRefusal` 冻结字符串常量，跨端增删字段或错误码必须同步对齐 Go 侧协议定义 ([`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:4-48`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L4-L48), [`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:7-52`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L7-L52), [`desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift:134-189`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerOps.swift#L134-L189))。
2. **双端 fail-closed 校验**：App 侧绝不依赖 daemon 兜底——`computer.state` 出站前必跑 `validation()` 且入站必验 `acknowledges(_:)`；各信任策略客户端入站必验证 `command`、`ok` 与结构合法性 ([`desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift:168-233`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift#L168-L233), [`desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift:235-251`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/ComputerState.swift#L235-L251), [`desktop/macos/Sources/CodeBridgeIPC/TrustedExecution.swift:3-80`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/TrustedExecution.swift#L3-L80))。
3. **机密隔离与角色边界**：凭据明文严禁出现在返回体与日志中；隧道 API Key 严禁进入 IPC 报文；除 `diagnostics`/`harness` 诊断路径外，上述安全控制与 Computer 服务全部绑定已签名 `HostIPCRole.app` 身份 ([`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:4-48`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L4-L48), [`desktop/macos/Sources/CodeBridgeIPC/CredentialWire.swift:57-98`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/CredentialWire.swift#L57-L98), [`desktop/macos/Sources/CodeBridgeIPC/TunnelWire.swift:3-55`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/TunnelWire.swift#L3-L55))。
