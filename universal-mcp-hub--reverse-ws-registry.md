# 反向 WebSocket 链路与主机注册中心

> 定义 /hub/v1/connect 承载的反向 WebSocket 传输层（零外部依赖 RFC 6455 实现与 wss:// 默认约束）、 LinkMessage 多路复用 JSON 协议（含首次注册下发 DeviceCredential 契约）以及 HostRegistry 的主机注册、工具目录过滤、心跳保活、并发限流、会话顶替与 revoke/rotate 断开联动。修改设备链路握手、 消息字段、保活参数、并发上限或主机管理语义前应先阅读本文。

本文细化 `universal-mcp-hub` 中远端 `codebridged` 接入 Hub 的反向链路接口契约：零外部依赖的 RFC 6455 传输层、`/hub/v1/connect` 多路复用 JSON 协议，以及 `HostRegistry` 的会话与工具调用语义。HTTP 服务挂载、多机路由策略与 Admin API 入口见 `universal-mcp-hub`。

## 协议与组件交互

```mermaid
sequenceDiagram
    participant Peer as 远端 codebridged
    participant WS as UpgradeWebSocket / WSConn
    participant Reg as HostRegistry (/hub/v1/connect)
    participant Store as authstore.Store
    participant Compat as compat

    Peer->>WS: GET /hub/v1/connect (RFC 6455 握手)
    WS-->>Peer: 101 Switching Protocols
    Peer->>Reg: LinkMessage{type: "register", register: RegisterRequest}
    Reg->>Store: EnrollDevice 或 VerifyDevice + DeviceAccount
    Reg-->>Peer: LinkMessage{type: "register_ok", register_ok: RegisterOKResponse}
    Note over Reg,Peer: DeviceCredential 仅在 EnrollmentCode 首次注册时返回
    Peer->>Reg: LinkMessage{type: "catalog_sync", tools}
    Reg->>Compat: IsRemoteUIOnlyTool 过滤远程 UI 工具
    loop 每 20s 保活 / 45s 读超时
        Reg->>Peer: WS Ping ("cb")
        Peer-->>Reg: WS Pong / 入站帧 (刷新 lastSeen)
    end
    Reg->>Peer: LinkMessage{type: "mcp_call_tool", call_id, ...}
    Peer-->>Reg: LinkMessage{type: "mcp_call_tool_result", call_id, result/error}
    Reg->>Compat: SanitizeResult 净化返回负载
```

## 零外部依赖 RFC 6455 传输层

`WSConn` 仅依赖 Go 标准库实现有界 RFC 6455 帧收发；写端经 `writeMu` 并发安全，读端（`ReadMessage` / `ReadJSON`）须由单协程驱动，`Close` 通过 `sync.Once` 发送 close 控制帧后关闭底层 `net.Conn`（[`internal/mcphub/ws.go:23-58`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L23-L58)、[`internal/mcphub/ws.go:217-224`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L217-L224)）。核心常量与接口如下：

- **常量与消息上限**：`DefaultWSMaxMessageBytes` 为 `4 << 20`（4 MiB），`wsGUID` 为 RFC 6455 §1.3 固定 GUID，支持 continuation、text、binary、close、ping、pong 操作码（[`internal/mcphub/ws.go:23-35`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L23-L35)）。
- **服务端升级 `UpgradeWebSocket`**：校验 `GET`、`Connection: upgrade`、`Upgrade: websocket`、`Sec-WebSocket-Version: 13` 及非空 `Sec-WebSocket-Key`，通过 `http.Hijacker` 劫持连接并写出 `101 Switching Protocols` 与 `computeWSAccept`（SHA-1 + Base64）；`maxMessageBytes <= 0` 回落到 `DefaultWSMaxMessageBytes`（[`internal/mcphub/ws.go:61-109`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L61-L109)、[`internal/mcphub/ws.go:526-569`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L526-L569)）。
- **客户端拨号 `DialWebSocket` 与 `WSDialOptions`**：`parseWSURL` 将 `http`/`https` 归一化为 `ws`/`wss` 并拒绝其他 scheme；握手期间继承 `ctx.Deadline()`，完成后清空 deadline 交由调用方管理读超时；生成 16 字节随机 `Sec-WebSocket-Key` 并校验 HTTP 101 与 `Sec-WebSocket-Accept`。支持配置 `MaxMessageBytes`、`AllowInsecureLAN`、`TLSConfig`、`Headers` 与 `OnPong`（[`internal/mcphub/ws.go:38-44`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L38-L44)、[`internal/mcphub/ws.go:115-204`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L115-L204)）。
- **强制 `wss://` 安全约束**：非回环主机默认拒绝明文 `ws://`，除非显式开启 `WSDialOptions.AllowInsecureLAN`；回环判定复用 `IsLoopbackHost`，仅放行 `localhost` 及 `net.ParseIP(...).IsLoopback()`（[`internal/mcphub/ws.go:121-123`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L121-L123)、[`internal/mcphub/security.go:12-20`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/security.go#L12-L20)）。启用 TLS 时默认 `MinVersion: tls.VersionTLS12`，若 `ServerName` 为空则自动填入目标主机名（[`internal/mcphub/ws.go:450-525`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L450-L525)）。
- **代理环境变量支持**：`dialWithOptionalProxy` 将目标 scheme 临时映射为 `http`/`https` 后调用 `http.ProxyFromEnvironment`（支持 `HTTP_PROXY` / `HTTPS_PROXY` 等标准环境变量）。命中代理时先 TCP 拨号代理地址（缺省端口 `https` 取 443、其余取 80），发送 `CONNECT <targetAddr> HTTP/1.1`（若 `proxyURL.User != nil` 则附加 Basic `Proxy-Authorization`），要求响应 `200 OK` 后再执行可选的 TLS 握手（[`internal/mcphub/ws.go:450-525`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L450-L525)）。
- **帧封装与协议校验**：`WriteJSON`/`ReadJSON` 在文本/数据帧上编解码 JSON；`WritePing` 拒绝超过 125 字节的载荷；`WriteMessage` 发送前校验 `len(payload) <= maxMsgSize`；`writeRawFrame` 对客户端发送强制生成 4 字节随机掩码、服务端不掩码，并支持 7/16/64 位长度编码（[`internal/mcphub/ws.go:207-258`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L207-L258)、[`internal/mcphub/ws.go:260-324`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L260-L324)）。`ReadMessage` 自动重组分片续帧（拒绝交错数据帧与孤立续帧，累计长度受 `maxMsgSize` 限制），自动将 Ping 回复为 Pong、触发 `OnPong`、收到 Close 回发 Close 并返回 `io.EOF`（[`internal/mcphub/ws.go:328-377`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L328-L377)）。`readFrame` 拒绝 RSV 保留位非零、违反 RFC 6455 §5.1 掩码方向、64 位最高位为 1 的长度、分片或超长（>125 字节）控制帧，以及超过 `maxMsgSize` 的单帧（[`internal/mcphub/ws.go:379-448`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L379-L448)）。

## `/hub/v1/connect` 多路复用 JSON 协议

所有应用消息均以 `LinkMessage` JSON 信封承载于 RFC 6455 文本帧中（[`internal/mcphub/link_protocol.go:43-57`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/link_protocol.go#L43-L57)）。

| 常量 | 线上 `type` 值 | 方向与职责 |
| --- | --- | --- |
| `MsgTypeRegister` | `register` | Peer → Hub 首帧，携带 `RegisterRequest` |
| `MsgTypeRegisterOK` | `register_ok` | Hub → Peer，携带 `RegisterOKResponse` |
| `MsgTypeRegisterError` | `register_error` | Hub → Peer，首帧失败原因 `error` |
| `MsgTypeCatalogSync` | `catalog_sync` | Peer → Hub，上报 `tools`（`[]*mcp.Tool`） |
| `MsgTypeListTools` | `mcp_list_tools` | 协议保留常量（当前 `HostRegistry` 未主动下发） |
| `MsgTypeListToolsReply` | `mcp_list_tools_result` | Peer → Hub，按 `call_id` 唤醒 `pending` 的工具列表回复 |
| `MsgTypeCallTool` | `mcp_call_tool` | Hub → Peer，携带 `call_id`、`tool_name`、`client_name`、`arguments`、`timeout_ms` |
| `MsgTypeCallToolResult` | `mcp_call_tool_result` | Peer → Hub，按 `call_id` 回传 `result` 或 `error` |
| `MsgTypeCancel` | `mcp_cancel` | Hub → Peer，调用超时/取消时通知中止对应 `call_id` |
| `MsgTypePing` | `ping` | 应用层心跳常量（服务端实际下发 WS Ping 控制帧） |
| `MsgTypePong` | `pong` | Peer → Hub 应用层心跳回复，服务端读循环接收后刷新活跃时间 |

常量与信封字段见 [`internal/mcphub/link_protocol.go:8-20`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/link_protocol.go#L8-L20)、[`internal/mcphub/link_protocol.go:43-57`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/link_protocol.go#L43-L57)。

### 首次注册与 `DeviceCredential` 契约

- `RegisterRequest` 包含 `host_id`、`name`、`os`、`arch`、`daemon_version`、`enrollment_code` 与 `device_credential`（[`internal/mcphub/link_protocol.go:22-31`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/link_protocol.go#L22-L31)）。
- `RegisterOKResponse` 包含 `hub_id`、`hub_name`、`host_id`、`account_id` 与 `device_credential`（`omitempty`）（[`internal/mcphub/link_protocol.go:33-41`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/link_protocol.go#L33-L41)）。
- **`DeviceCredential` 仅在首次注册（携带 `enrollment_code` 完成 `AuthStore.EnrollDevice`）时填充下发**；后续携带既有 `device_credential` 重连仅通过 `AuthStore.VerifyDevice` 校验并更新显示名，`register_ok.device_credential` 保持为空（[`internal/mcphub/registry.go:221-257`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L221-L257)）。

## `HostRegistry` 契约与运行时行为

### 初始化与 canonical `hub_id` 持久化

`RegistryConfig` 强制要求非空 `AuthStore`，其余默认值为：`HubName = "CodeBridge Hub"`、`MaxInflightPerHost = 16`、`MaxInflightGlobal = 64`、`MaxMessageBytes = DefaultWSMaxMessageBytes`（4 MiB）、`PingInterval = 20s`、`DeadTimeout = 45s`、`defaultRegisterTimeout = 15s` 与丢弃日志的 `slog.Logger`（[`internal/mcphub/registry.go:24-58`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L24-L58)、[`internal/mcphub/registry.go:88-130`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L88-L130)）。

若 `cfg.HubID` 为空，`NewHostRegistry` 调用 `loadOrCreateHubID(cfg.HubIDPath)`：若路径文件存在且内容非空则复用；否则生成 `hub_` 前缀加 9 字节随机数的 Base64URL 标识，在父目录 `0o700` 下先写入 `.tmp`（`0o600`）再 `os.Rename` 原子落盘（[`internal/mcphub/registry.go:645-680`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L645-L680)）。`HubID`、`HubName` 与 `AuthStore` 提供只读访问（[`internal/mcphub/registry.go:133-139`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L133-L139)）。

### 注册校验、会话顶替与断开清理

`ConnectHandler` 完成 WebSocket 升级（失败返回 HTTP 400）后进入 `servePeerConn`（[`internal/mcphub/registry.go:186-263`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L186-L263)）：

1. 设置 15 秒读超时，首帧必须为 `MsgTypeRegister` 且 `Register != nil`。
2. `host_id` 经 `NormalizeHostID` 归一化（空值从 `name` 推导）；`name` 为空回落为 `host_id`。
3. 依次校验 `EnrollmentCode` 或 `DeviceCredential`，两者皆空或校验失败均返回 `MsgTypeRegisterError` 并关闭连接。
4. `account_id` 始终从 `AuthStore.DeviceAccount(hostID)` 读取，拒绝采信客户端自报值；绑定缺失则返回 `MsgTypeRegisterError`。
5. 发送 `MsgTypeRegisterOK` 后检查 `r.closed`；将 `r.online[hostID]` 指向新 `hostSession`，若存在旧会话则在锁外调用 `prev.close(errors.New("superseded by new host connection"))` 主动顶替，随后触发 `notifyCatalogChanged()`（[`internal/mcphub/registry.go:265-296`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L265-L296)）。
6. 读循环退出后，清理逻辑持锁核对 `r.online[hostID] == sess` 才删除条目，防止被顶替的旧连接误删新会话，并再次通知目录变更（[`internal/mcphub/registry.go:359-367`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L359-L367)）。

`hostSession.close` 幂等地置 `closed = true`、关闭 `doneCh`、向所有在途 `pending` channel 投递断开原因（空值回落为 `ErrHostOffline`）并关闭底层连接（[`internal/mcphub/registry.go:419-443`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L419-L443)）。`OnCatalogChanged` 返回退订闭包，`Close` 置 `r.closed = true` 并清空且关闭全部在线会话（[`internal/mcphub/registry.go:142-182`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L142-L182)）。

### 20 秒心跳、45 秒超时与工具目录过滤

- **心跳保活与死链判定**：`touch()` 更新 `lastSeen` 并将 `conn.SetReadDeadline` 顺延 `DeadTimeout`（默认 45 秒）。建连后立即 `touch()` 并安装 `conn.SetOnPong` 回调；后台 goroutine 每 `PingInterval`（默认 20 秒）发送 WS 控制帧 `WritePing([]byte("cb"))`，发送失败即关闭会话；读循环收到任何消息（含 `MsgTypePong`）都会再次 `touch()`（[`internal/mcphub/registry.go:298-358`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L298-L358)）。
- **`catalog_sync` 过滤**：`setTools` 跳过 `nil`、空白名称以及 `compat.IsRemoteUIOnlyTool(t)` 为真的工具，对保留工具执行浅拷贝并重建 `tools` 与 `toolSet` 后触发 `notifyCatalogChanged()`（[`internal/mcphub/registry.go:369-388`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L369-L388)）。过滤规则拒绝 `approval_decide`、`approvals_pending`、`events_wait`、`preview_view`/`preview_handoff`/`preview_signal`/`preview_status`/`preview_stop`、前缀 `phase0_`/`preview_`/`preview.`/`codebridge_app_` 以及 `_meta.ui.visibility` 仅含 `"app"` 的工具（[`internal/mcphub/compat/compat.go:21-52`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/compat/compat.go#L21-L52)）。

### 查询隔离、并发信号量限流与取消

- **账户隔离与错误语义**：`ListHosts(accountID)` 合并 `AuthStore.ListDevices()` 与在线会话（`accountID == ""` 返回全部账户），在线条目经 `SummarizeCapabilities` 生成能力摘要并按 `HostID` 排序（[`internal/mcphub/registry.go:447-484`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L447-L484)、[`internal/mcphub/provider.go:59-78`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/provider.go#L59-L78)）。`HostTools`、`HostSupportsTool` 与 `CallTool` 统一遵循：离线但属本账户（或管理面空账户）返回 `ErrHostOffline`，不存在或离线且属他账户返回 `ErrHostNotFound`，在线但跨账户返回 `ErrHostForbidden`（[`internal/mcphub/registry.go:487-536`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L487-L536)、[`internal/mcphub/provider.go:11-20`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/provider.go#L11-L20)）。
- **并发限流与取消传播**：`CallTool` 依次获取 `globalSem`（默认 64）与单机 `sess.sem`（默认 16），等待期间监听 `ctx.Done()` 与单机槽位阶段的 `sess.doneCh`。随后生成 `call_` 前缀 + 9 字节随机数的 `callID` 注册 `pending`；`timeout <= 0` 回落 `defaultLocalCallTimeout`（2 分钟）。发送 `MsgTypeCallTool`（附带 `CallerClientNameFromContext(ctx)`）失败会清理 `pending` 并关闭会话。收到结果后经 `compat.SanitizeResult` 净化；连接断开返回 `ErrHostOffline`；`callCtx` 超时或取消则清理 `pending`、发送 `MsgTypeCancel` 并返回 `callCtx.Err()`（[`internal/mcphub/registry.go:523-609`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L523-L609)）。

### `RevokeHost` 与 `RotateHost` 联动断开

- `RevokeHost(hostID)` 先调用 `AuthStore.RevokeDevice`，成功后调用 `disconnectHost(hostID, errors.New("host revoked"))` 并直接调用 `notifyCatalogChanged()`（[`internal/mcphub/registry.go:613-621`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L613-L621)）。
- `RotateHost(hostID)` 先调用 `AuthStore.RotateDevice`，成功后调用 `disconnectHost(hostID, errors.New("host credential rotated"))` 并返回新凭据；函数本身未直接调用 `notifyCatalogChanged()`，依赖在线会话关闭后读循环退出路径触发通知（[`internal/mcphub/registry.go:625-643`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L625-L643)、[`internal/mcphub/registry.go:359-367`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L359-L367)）。

## 验证用例与已知注意点

- **传输层测试**：`TestWebSocketRoundTripFragmentationPingPongAndSizeCap` 覆盖服务端分片重组、8192 字节二进制 16 位扩展长度帧、Ping/Pong 回调与超限写入拒绝（[`internal/mcphub/ws_test.go:15-113`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws_test.go#L15-L113)）；`TestWebSocketDialRejectsNonLoopbackPlaintextByDefault` 验证非回环 `ws://` 默认被拒绝（[`internal/mcphub/ws_test.go:115-121`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws_test.go#L115-L121)）。
- **注册中心集成测试**：`TestRegistryEnrollReconnectSupersedeCancelAndRevoke` 验证一次性 `enrollment_code` 首次下发 `DeviceCredential`、`catalog_sync` 生效、`CallTool` 多路复用、`mcp_cancel` 取消传播、凭据重连不重复下发 `DeviceCredential` 且保持 `hub_id` 并顶替旧连接，以及 `RevokeHost` 立即断开与拒绝后续调用（[`internal/mcphub/registry_test.go:97-210`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry_test.go#L97-L210)）。
- **实现注意点**：
  - `dialWithOptionalProxy` 在代理 URL 为 `https` 时仅将默认端口设为 443，仍以明文 `net.Dialer.DialContext("tcp", proxyAddr)` 连接代理，未在代理连接外层建立 TLS（[`internal/mcphub/ws.go:467-478`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L467-L478)）。
  - `writeControlFrame` 会静默截断超过 125 字节的控制帧载荷，调用方如需严格报错应使用 `WritePing`（[`internal/mcphub/ws.go:245-265`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L245-L265)）。
  - `SetOnPong` 未加锁写入，应在启动并发读循环之前安装；`HostRegistry` 虽在读循环支持 `MsgTypeListToolsReply`，但当前未暴露主动下发 `MsgTypeListTools` 的方法（[`internal/mcphub/ws.go:207-209`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/ws.go#L207-L209)、[`internal/mcphub/registry.go:343-351`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L343-L351)）。
  - `servePeerConn` 退出清理时必须保留 `r.online[hostID] == sess` 指针比对，避免重连顶替后误删新会话（[`internal/mcphub/registry.go:359-367`](https://github.com/edynasty/codebridge/blob/main/internal/mcphub/registry.go#L359-L367)）。
