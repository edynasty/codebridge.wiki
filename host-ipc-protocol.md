# Host IPC 协议与跨进程契约

> 定义 codebridged（Go 服务端）与 CodeBridge.app（Swift 客户端/本地引擎）之间基于 Unix Socket 的 Host IPC v1.1 语言无关跨进程契约，涵盖二进制长度前缀帧、JSON-RPC 2.0 双向消息、host.hello 版本与能力协商、双层 fail-closed 鉴权、角色权限矩阵、错误码及 computer.state 安全状态确认协议；在修改任一端线协议、新增方法或调整鉴权/能力门控前必读。

## 协议定位与稳定边界

Host IPC v1.1 是 `codebridged`（监听端）与 `CodeBridge.app`（连接端）之间的语言无关线协议，以 `schema/hostipc/v1/` 下的 JSON Schema 与规范文档作为唯一事实源；Go 绑定（`modules/hostipc`）与 Swift 绑定（`modules/codebridgeipc`）均手写对齐，不从任一语言结构体反向生成（[`schema/hostipc/v1/README.md:1-78`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L78)）。

- **版本与兼容性**：当前契约版本为 `1.1`（冻结的 JSON-RPC 2.0 封装不变）。协议支持 `1.0` 对端用于诊断与普通 UI 服务，但 Computer 控制与 `computer.state` 能力要求协商次版本 `>= 1`；所有消息忽略未知字段，未知 `capabilities` 条目被忽略（[`schema/hostipc/v1/README.md:1-78`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L78)、[`schema/hostipc/v1/README.md:79-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L79-L122)）。
- **无隐式回退**：未实现或未注册的契约方法返回 `-32601 unsupported`，服务端不伪造结果；协议、鉴权、帧长违规均 fail-closed 立即关闭连接（[`schema/hostipc/v1/README.md:123-171`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L123-L171)、[`internal/hostipc/server.go:335-376`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L335-L376)）。

## 传输层、二进制帧格式与 JSON-RPC 2.0 机制

### 传输层

- 仅使用位于 `0700` 每用户目录下的 Unix Domain Socket，任何配置下均不开启 TCP 监听（[`schema/hostipc/v1/README.md:1-78`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L78)）。
- 默认路径为 `$HOME/Library/Application Support/CodeBridge/run/hostipc.sock`，可通过环境变量 `CODEBRIDGE_HOSTIPC_SOCKET` 或 daemon 参数 `-host-socket` 覆盖；daemon 启动时先 unlink 再重建监听（[`schema/hostipc/v1/README.md:1-78`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L78)）。`Server.Serve` 拒绝任何非 `*net.UnixConn` 连接（[`internal/hostipc/server.go:24-94`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L24-L94)）。

### 二进制长度前缀帧

每条消息封装为 `u32be header || payload[header & 0x7fffffff]`（[`schema/hostipc/v1/README.md:1-78`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L78)、[`internal/hostipc/frame.go:18-65`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/frame.go#L18-L65)）：

- **JSON 控制帧（`bit 31 = 0`，`FrameJSON`）**：负载为单条 UTF-8 JSON-RPC 2.0 对象，上限 `1 MiB`（`MaxJSONFrame = 1 << 20`）。
- **二进制附件帧（`bit 31 = 1`，`FrameAttachment`）**：负载结构为 `u32be metaLen || meta JSON || raw bytes`，上限 `16 MiB`（`MaxAttachmentFrame = 16 << 20`）；`meta` 对应 `AttachmentMeta`（必需字段 `attachment_id`、`mime`、`bytes`，可选 `sha256`、`role`），且 `meta.Bytes` 必须严格等于原始字节数（[`internal/hostipc/frame.go:91-156`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/frame.go#L91-L156)、[`internal/hostipc/frame.go:158-230`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/frame.go#L158-L230)）。
- **边界强制**：长度为 `0` 或超限在读写两侧均返回 `ProtocolError`（`-32020 frame_limit`）；附件 `metaLen` 非法或 `meta` 缺失必要字段返回 `-32600 invalid_request` 并关闭连接（[`internal/hostipc/frame.go:91-156`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/frame.go#L91-L156)、[`internal/hostipc/frame.go:158-230`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/frame.go#L158-L230)、[`internal/hostipc/server.go:248-327`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L248-L327)）。

### JSON-RPC 2.0 双向消息与附件绑定

连接是全双工的，标准 JSON-RPC 2.0（`jsonrpc: "2.0"`）支持三类帧：`request`（含 `id` 与 `method`）、`response`（含 `id` 与 `result`/`error` 二选一）及单向 `notification`（仅含 `method`，无响应）（[`schema/hostipc/v1/README.md:1-78`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L78)）。

- **附件必须紧随控制消息**：二进制附件帧永远紧跟在引用其 `attachment_id` 的控制响应之后。Go 服务端在 `Conn.deliverResponse` 中检测 `result.attachment_id` 或嵌套 `result.frame.attachment_id`（`attachmentIDOf`），先暂存该响应直到读循环收到匹配的附件帧并由 `acceptAttachment` 校验 `AttachmentID` 与字节长度后再交付调用方；发起带附件反向请求必须通过 `Conn.RequestWithAttachment`，其内部以 `attachmentRequestMu` 按连接串行化，防止并发消费者争夺唯一附件槽（[`internal/hostipc/server.go:578-642`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L578-L642)、[`internal/hostipc/server.go:669-744`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L669-L744)）。未经预告的附件帧直接回 `-32600 invalid_request` 并断连（[`internal/hostipc/server.go:248-327`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L248-L327)）。
- **Swift 侧双模式客户端**：
  - `HostIPCClient` 为同步请求客户端，用于单次/顺序 `app → daemon` 调用，并提供 `receiveInbound(timeout:)` 用于空闲 EOF 监听（[`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:496-555`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L496-L555)）。
  - `HostIPCSession` 为 Phase 1 全双工会话：握手成功后启动独立读线程 `com.codebridge.ipc.session.reader`，由 `handleFrame(_:)` 将入站帧分流为 `daemon → app` 请求（交 `serve(_:handler:)` 注册的 `RequestHandler` 执行，并在 `writeLock` 保护下按序写出 JSON 响应与可选附件帧）、`app → daemon` 异步响应（唤醒 `CheckedContinuation`）以及经 `HostIPCNotificationMethod.known` 白名单过滤的守护进程通知（[`desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift:32-103`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift#L32-L103)、[`desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift:241-315`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift#L241-L315)、[`desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift:428-462`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift#L428-L462)、[`desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift:473-518`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift#L473-L518)）。

```mermaid
sequenceDiagram
    participant App as "CodeBridge.app (HostIPCSession / HostIPCClient)"
    participant Sec as "Security.framework / PeerTrustPolicy"
    participant Daemon as "codebridged (hostipc.Server / Conn)"

    App->>Daemon: connect(hostipc.sock)
    Daemon->>Daemon: PeerCredentials UID 校验 (LOCAL_PEERCRED)
    App->>Sec: UID 校验 + PeerTrustPolicy.decide + PeerIdentity.verify + DaemonLocationPolicy.isExternal
    App->>Daemon: request host.hello (protocol 1.1, role, capabilities)
    alt role == "app"
        Daemon->>Sec: 重读 LOCAL_PEERPID + VerifyPeerCodeSignature (SecCodeCheckValidity)
    end
    Daemon-->>App: response host.hello (accepted, negotiated protocol, granted capabilities)

    App->>Daemon: request computer.state (arbiter_instance, sequence, snapshot)
    Daemon-->>App: response ACK (单事务提交 SQLite 后确认)

    Daemon->>App: request computer.observe / preview_frame (id="d-N", RequestWithAttachment)
    App-->>Daemon: response JSON (attachment_id) + FrameAttachment (meta || bytes)
    Daemon--)App: notification notify.post (Server.Broadcast, 仅 RoleApp)
```

## 握手、版本与能力协商

连接建立后的首条消息必须是 `host.hello`；在未完成握手前收到任何其他请求，服务端返回 `-32002 not_initialized` 并关闭连接；重复发送 `host.hello` 返回 `-32600 invalid_request`（[`schema/hostipc/v1/README.md:79-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L79-L122)、[`internal/hostipc/server.go:335-376`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L335-L376)、[`internal/hostipc/server.go:378-452`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L378-L452)）。服务端可通过 `ServerOptions.HelloTimeout` 限制未认证连接超时，握手成功后清除读超时（[`internal/hostipc/server.go:24-94`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L24-L94)、[`internal/hostipc/server.go:248-327`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L248-L327)）。

- **版本协商**：`major` 必须为 `1`，否则回 `-32000 protocol_major_mismatch` 并关闭；客户端 `minor` 必须落在 `{daemonMinor, daemonMinor-1}`（当前 daemon 为 `1`，接受 `1` 和 `0`），否则回 `-32001 protocol_minor_unsupported` 并关闭；协商结果取 `min(client.minor, daemon.minor)`（[`schema/hostipc/v1/README.md:79-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L79-L122)、[`internal/hostipc/server.go:378-452`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L378-L452)、[`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:323-362`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L323-L362)）。
- **能力协商**：服务端将 `ServerOptions.Capabilities` 与客户端声明的能力求交集（`NegotiateCapabilities`）。对于非 `app` 角色（`diagnostics`、`harness`），服务端强制裁剪结果仅保留 `host` 与 `native_host_smoke`，永不授予 `runtime`、`computer`、`computer_state`、`credentials`、`local_ui` 或 `notify`（[`internal/hostipc/server.go:378-452`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L378-L452)）。

## 双层 Fail-Closed 鉴权与双向互信

Host IPC 在服务端与客户端两侧均实施独立的 fail-closed 认证，不信任消息体自报的 `bundle_id`、`pid` 或可执行文件路径（仅作诊断提示）（[`schema/hostipc/v1/README.md:79-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L79-L122)）。

### 服务端（Go）校验客户端

1. **第一层：对端 UID 校验**：`serveConn` 在 accept 后立即调用 `PeerCredentials(nc)`（macOS 下使用 `getpeereid`/`LOCAL_PEERCRED`），对端 UID 必须等于 `ServerOptions.UID`（默认 `os.Getuid()`），否则直接关闭 socket（[`schema/hostipc/v1/README.md:79-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L79-L122)、[`internal/hostipc/server.go:248-327`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L248-L327)）。
2. **第二层：实时进程代码签名校验（`role:"app"` 强制）**：
   - `handleHello` 再次调用 `PeerPID(c.nc)`（`LOCAL_PEERPID`），若无法读取或与 accept 时 PID 不一致，拒绝 `peer_pid_unavailable` / `peer_pid_changed` 并关闭（[`internal/hostipc/server.go:378-452`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L378-L452)）。
   - 若未配置 `ServerOptions.VerifyAppPeer`（无 Team ID / Bundle ID），无 debug 绕过，直接回 `-32010 unauthorized_peer`（reason `signing_identity_not_configured`）并关闭（[`schema/hostipc/v1/README.md:79-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L79-L122)、[`internal/hostipc/server.go:378-452`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L378-L452)）。
   - Darwin CGO 实现通过 `SecCodeCopyGuestWithAttributes({kSecGuestAttributePid})` 获取运行中进程句柄，用 `AppRequirement(teamID, bundleID)` 构造 `anchor apple generic and certificate leaf[subject.OU] = "<TEAM>" and identifier "<BUNDLE>"`，调用 `SecRequirementCreateWithString` 与 `SecCodeCheckValidity` 实时验签（不检查磁盘路径）（[`internal/hostipc/sigcheck_darwin.go:15-52`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_darwin.go#L15-L52)、[`internal/hostipc/sigcheck_darwin.go:136-206`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_darwin.go#L136-L206)）。
   - `VerifyPeerCodeSignature` 以 `(pid, startSec, startUsec, requirement)` 为键缓存通过结果 `15s`（最多 64 条），利用 `proc_pidinfo(PROC_PIDTBSDINFO)` 进程启动时间防止 PID 复用绕过（[`internal/hostipc/sigcheck_darwin.go:15-52`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_darwin.go#L15-L52)、[`internal/hostipc/sigcheck_darwin.go:136-206`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_darwin.go#L136-L206)）。
   - 对高敏感 `app` 方法（`runtime.command`、`approval.decision`、`tunnel.*`、`credential.*`），业务 handler 在每次请求时均重验实时签名（[`schema/hostipc/v1/README.md:123-171`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L123-L171)、[`schema/hostipc/v1/README.md:172-208`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L172-L208)、[`schema/hostipc/v1/README.md:312-364`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L312-L364)）。

### 客户端（Swift）反向校验服务端

`HostIPCClient.connect()` 与 `HostIPCSession.connect(arbiterInstance:)` 在发送 `host.hello` 之前强制执行双向认证（[`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:253-322`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L253-L322)、[`desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift:125-190`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift#L125-L190)）：

1. 校验对端 UID 等于 `getuid()`，否则抛 `HostIPCError.peerUIDMismatch`。
2. 调用 `PeerTrustPolicy.decide(role:expectedDaemon:allowUnverifiedPeer:)`：
   - `role == "app"` **永不**允许跳过验证（即使设置了 `allowUnverifiedPeer` 环境变量也不生效），且强制要求同时配置 `CODEBRIDGE_EXPECT_DAEMON_SIGNING_ID` 与非空 `CODEBRIDGE_EXPECT_TEAM_ID`，使用 `PeerRequirement.make` 构造 Apple 锚点签名要求并由 `PeerIdentity.verify` 实时核验（[`desktop/macos/Sources/CodeBridgeIPC/PeerTrust.swift:8-36`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/PeerTrust.swift#L8-L36)、[`desktop/macos/Sources/CodeBridgeIPC/PeerTrust.swift:65-133`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/PeerTrust.swift#L65-L133)）。
   - `diagnostics` / `harness` 角色仅在显式开启 `allowUnverifiedPeer` 且未配置签名期望时允许跳过签名预检（仍强制同 UID）（[`desktop/macos/Sources/CodeBridgeIPC/PeerTrust.swift:65-133`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/PeerTrust.swift#L65-L133)）。
3. **外部安装拓扑强制**：当期望签名标识为 `com.codebridge.daemon` 时，客户端还要求已验证进程的可执行路径可解析且满足 `DaemonLocationPolicy.isExternal`，拒绝驻留在任意 `.app` bundle 内的旧版内嵌 daemon（[`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:253-322`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L253-L322)、[`desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift:125-190`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift#L125-L190)）。

## 角色权限矩阵与错误码体系

### 角色与鉴权判定顺序

协议定义三种角色：`app`（经 Apple 签名验证的 `CodeBridge.app`，对应 `local_ui` 与 Computer 提供方）、`diagnostics`（本地诊断 CLI，无需签名）和 `harness`（daemon 启动的测试子进程，无需签名）（[`schema/hostipc/v1/README.md:79-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L79-L122)、[`schema/hostipc/v1/README.md:123-171`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L123-L171)）。

Go 服务端处理入站请求时严格按以下顺序判定（[`schema/hostipc/v1/README.md:123-171`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L123-L171)、[`internal/hostipc/methods.go:146-203`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/methods.go#L146-L203)、[`internal/hostipc/server.go:335-376`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L335-L376)）：

1. 方法不在冻结 `methodTable` 中，或方向不是 `app_to_daemon` → `-32601 unsupported`。
2. 当前连接角色不在该方法的 `Roles` 白名单中 → `-32011 role_forbidden`。
3. 服务端未通过 `Server.Handle` 注册对应 handler → `-32601 unsupported`（对未知方法调用 `Server.Handle` 会直接 `panic`）（[`internal/hostipc/server.go:24-94`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L24-L94)）。

| 方法族 / 方法 | 方向 | 允许角色 | 实现与门控要点 |
| --- | --- | --- | --- |
| `host.hello`、`host.health`、`host.native_host_smoke` | `app_to_daemon` | `app`、`diagnostics`、`harness` | 始终可用；`native_host_smoke` 仅运行 daemon 固定检查集，不接受调用方 argv（[`schema/hostipc/v1/methods.json:68-145`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L68-L145)） |
| `host.phase0_probe` | `app_to_daemon` | `app`、`diagnostics` | 需 `CODEBRIDGE_PHASE0_DEBUG=1` 与绝对路径 `CODEBRIDGE_PHASE0_PROBE` 门控，否则 `-32601`（[`schema/hostipc/v1/README.md:209-258`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L209-L258)） |
| `host.prepare_restart` | `app_to_daemon` | `app` | 冻结保留，未实现时返 `-32601`（[`schema/hostipc/v1/methods.json:68-145`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L68-L145)） |
| `runtime.health`、`runtime.events`、`runtime.command` | `app_to_daemon` | `app` | 需挂载 runtime store；`runtime.command` 需协商 `runtime` 能力 + 逐请求实时签名复验（[`schema/hostipc/v1/methods.json:68-145`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L68-L145)、[`schema/hostipc/v1/methods.json:151-230`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L151-L230)） |
| `approval.decision` | `app_to_daemon` | `app` | 需 `runtime` 能力 + 实时签名复验；由 store 事务强制原请求通道上限与 10 分钟截止时间（[`schema/hostipc/v1/methods.json:151-230`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L151-L230)） |
| `computer.state` | `app_to_daemon` | `app` | v1.1 新增；需 store + 协商 `minor >= 1` + `computer_state` 能力（[`schema/hostipc/v1/methods.json:151-230`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L151-L230)） |
| `credential.create/update/delete/list`、`browser.open_login` | `app_to_daemon` | `app` | 需实时签名复验；凭据明文仅单向写入 Keychain，响应只含元数据；注：`browser.open_login` 存在于 Go `methodTable`，未列入 `methods.json`（[`schema/hostipc/v1/methods.json:151-230`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L151-L230)、[`internal/hostipc/methods.go:83-136`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/methods.go#L83-L136)） |
| `tunnel.status`、`tunnel.configure` | `app_to_daemon` | `app` | 逐请求实时验签；仅传非密钥 `tunnel_id` 与 `0600` 密钥文件路径，不中断 daemon 与运行中 Run（[`schema/hostipc/v1/README.md:172-208`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L172-L208)、[`schema/hostipc/v1/methods.json:232-310`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L232-L310)） |
| `computer.describe/targets/open_session/observe/act/control/close_session`、`computer.preview_*` | `daemon_to_app` | `app` | 仅由 daemon 发往持有 `computer.state` 报告权且协商 `computer` 能力的连接（[`schema/hostipc/v1/README.md:172-208`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L172-L208)、[`schema/hostipc/v1/methods.json:232-310`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L232-L310)、[`schema/hostipc/v1/methods.json:335-411`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L335-L411)） |
| `approval.present`、`approval.cancel` | `daemon_to_app` | `app` | daemon 发起的审批展示/取消契约；客户端误发至 daemon 时返 `-32601`（[`schema/hostipc/v1/methods.json:335-411`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L335-L411)、[`internal/hostipc/methods.go:83-136`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/methods.go#L83-L136)） |
| `notify.post` | `daemon_to_app_notification` | `app` | 单向通知；`Server.Broadcast` 仅推送给已握手 `RoleApp` 连接（[`schema/hostipc/v1/methods.json:335-411`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L335-L411)、[`internal/hostipc/server.go:201-221`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L201-L221)） |

### 完整错误码体系

| 错误码 | 名称 (`data.reason`) | 含义与连接策略 |
| --- | --- | --- |
| `-32700` | `parse` | 帧字节不是合法 JSON；关闭连接 |
| `-32600` | `invalid_request` | 非合法 JSON-RPC 2.0 对象、重复 `host.hello` 或未预告附件帧；关闭连接（重复 hello 除外） |
| `-32601` | `unsupported` | 未知方法、方向不匹配或未注册 handler；保持连接 |
| `-32602` | `invalid_params` | 参数不符合 schema 或业务游标/参数非法；保持连接 |
| `-32603` | `internal` | daemon 内部或执行引擎失败；保持连接 |
| `-32000` | `protocol_major_mismatch` | `major != 1`；关闭连接并禁用 app 服务 |
| `-32001` | `protocol_minor_unsupported` | `minor` 不在 `{N, N-1}`；关闭连接 |
| `-32002` | `not_initialized` | 首条消息非 `host.hello`；关闭连接 |
| `-32010` | `unauthorized_peer` | 对端 UID 或实时代码签名校验失败；关闭连接 |
| `-32011` | `role_forbidden` | 当前角色无权调用该方法；保持连接 |
| `-32020` | `frame_limit` | 帧长为 `0` 或超出 1 MiB / 16 MiB 上限；关闭连接 |

来源：[`schema/hostipc/v1/README.md:209-258`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L209-L258)、[`internal/hostipc/frame.go:91-156`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/frame.go#L91-L156)、[`internal/hostipc/server.go:248-327`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L248-L327)、[`internal/hostipc/server.go:378-452`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L378-L452)。

此外，Computer 引擎反向错误在 `error.data.reason` 中携带稳定原因码（如 `engine_unavailable`、`computer_not_negotiated`、`unknown_session`、`stale_frame`、`controller_changed`、`geometry_changed`、`frame_expired`、`human_hold`、`protected_surface`、`out_of_scope`、`unsupported_action_kind`、`permission_denied`、`environment_unsafe`、`session_terminal`、`held_input_released`），供 daemon 映射为 MCP 错误分类（[`internal/hostipc/computerops.go:237-269`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/computerops.go#L237-L269)、[`desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift:473-518`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCSession.swift#L473-L518)）。

## 服务端与客户端方法族实现细节

- **`host.*` 诊断与探针**：`host.phase0_probe` 仅在 `CODEBRIDGE_PHASE0_DEBUG=1` 下启用，对外部探针固定以 `<probe> <name> --json` 无 shell 执行，忽略调用方 argv；`daemon-permissions` 与 `daemon-files-folders` 在 daemon 进程内直接调用只读 macOS API，固定超时为 ScreenCaptureKit 10s、目录读取每根 5s、只听事件 tap 3s，不回传像素、文件名或输入内容（[`schema/hostipc/v1/README.md:209-258`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L209-L258)）。
- **`runtime.*` 与 `approval.*`（1.1 增量能力）**：`runtime.command` 复用 `{command, args}` / `{command, ok, detail}` 封装提供四类受控能力，全部要求 `role:"app"`、协商 `runtime` 能力及逐请求实时验签，且错误永不伪装为空数组成功：
  - **审批管理（`approval_status` / `approval_revoke`）与 `approval.decision`**：支持签名 App 以 `--approvals-only` 模式运行（仅协商 `runtime` 与通知/主机服务）；`approval_status` 返回版本化无 token 的待审队列与活跃/近期 Once 授权（TTL 严格 300s），`approval_revoke` 校验 `grant_id + approval_id` 精确绑定并幂等撤销；远程发起的审批即便在本地 UI 批准也不得放宽为 `secret.read`/`cloud.upload`，daemon 重启前会原子失效旧 Once 授权与待审请求（[`schema/hostipc/v1/README.md:312-364`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L312-L364)、[`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:422-495`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L422-L495)）。
  - **只读 Run 检查器（`runs_list` / `run_inspect`）与原生历史（`run_history`）**：`runs_list` 按 `created_at DESC, id DESC` 键集分页（默认 50、最大 100），`run_inspect` 返回脱敏并截断至 8 KiB 的会话与活动投影（总 detail 上限 480 KiB）；`run_history` 仅接受 `{run_id, cursor?, limit?}`（limit 1–50），使用绑定 Run/Store/修订版本的 HMAC 游标，修订变化返回 `runtime_history_*` 错误要求刷新（[`schema/hostipc/v1/README.md:1-78`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L78)、[`schema/hostipc/v1/README.md:376-442`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L376-L442)）。
  - **Run 完成重放（`completion_events`）与 `notify.post`**：`completion_events` 绑定精确 `StoreInstallID` 与单事务快照头 `head_pos`，每页最多扫描 1000 条 journal 返回最多 200 条终态事件，使用确定性 `notification_id = run:<run_id>:<seq>`；daemon 仅在非 `NativeFilesOnly` 且挂载完成读取器时广播 `notify` 能力，`notify.post` 仅作为 best-effort 唤醒提示，App 必须通过 `completion_events` 确认并自管去重游标（[`schema/hostipc/v1/README.md:444-500`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L444-L500)、[`internal/hostipc/server.go:201-221`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L201-L221)）。
- **`tunnel.*` 与 `credential.*`**：`tunnel.configure` 仅持久化 `tunnel.json`（`0600`，优先于 launchd 环境变量）并仅重启 tunnel-client 子进程，daemon、运行中 Run 与 Host IPC 连接均不断开（[`schema/hostipc/v1/README.md:172-208`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L172-L208)、[`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:496-555`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L496-L555)）。`credential.create/update/delete/list` 仅返回元数据，更新支持 `expected_revision` 乐观并发，删除在提交墓碑的同一事务中吊销活跃 `secret.read` 授权（[`schema/hostipc/v1/methods.json:151-230`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L151-L230)、[`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:422-495`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L422-L495)）。
- **`computer.*` 反向操作与 Phase 2 实时预览**：daemon 仅在同时持有 `computer.state` 报告所有权且协商 `computer` 能力的唯一签名 `app` 连接上发起反向调用（[`schema/hostipc/v1/README.md:172-208`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L172-L208)）。Phase 1 本地引擎支持 `open_session`、`observe`（返回 `frame_id`、`geometry_generation`、`controller_epoch`、`arbiter_instance` 及紧随附件帧的 `attachment_id`）、`act`（daemon 仅放行 `move`/`wait`，拒绝其他动作类型 `unsupported_action_kind`）、`control`（`resume_agent` 仅允许 `actor:"human"`，模型路径被 App 拒为 `human_hold`）与 `close_session`（[`schema/hostipc/v1/README.md:123-171`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L123-L171)、[`internal/hostipc/computerops.go:45-107`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/computerops.go#L45-L107)、[`internal/hostipc/computerops.go:109-168`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/computerops.go#L109-L168)）。Phase 2 新增 `computer.preview_start`、`preview_frame`（长轮询 H.264 Annex-B 帧，负载随二进制附件帧回传）、`preview_event`（远端人工 `pause|takeover|resume_agent|stop|link_lost|input`）与 `preview_stop`（[`schema/hostipc/v1/methods.json:335-411`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/methods.json#L335-L411)、[`internal/hostipc/computerops.go:169-236`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/computerops.go#L169-L236)）。

## computer.state 安全状态确认协议

`computer.state` 是 Host IPC v1.1 引入的唯一 `app → daemon` Computer 路径，属于**确认式 JSON-RPC 请求**而非通知（若客户端误以 notification 发送，Go 服务端直接关闭连接）（[`schema/hostipc/v1/README.md:259-311`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L259-L311)、[`internal/hostipc/server.go:248-327`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L248-L327)）。

- **所有权与严格排序**：仅已验签、协商 `minor >= 1` 且拥有 `computer_state` 能力的 `app` 连接可上报。首个被接受的上报将单一活跃 socket 绑定为报告所有者，竞争 socket 被直接拒绝；首条报告必须为 `sequence = 1` 且 `reason = reset`，并携带每连接生命周期新生成的 UUID `arbiter_instance`（已退役实例不可复用）。后续 `sequence` 必须连续单调递增；仅与最新已提交快照语义完全一致的重复上报可幂等返回原 ACK，旧序号、跳号、篡改重复或错误实例均 fail-closed（[`schema/hostipc/v1/README.md:259-311`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L259-L311)）。
- **事务提交与安全边界**：daemon 只有在单个 SQLite 事务中原子提交主机投影、ComputerSession 变更及 journal 记录后才返回 ACK；App 本地先执行停止输入等安全动作，绝不等待 daemon 批准，且丢失 ACK 或任何 ACK 本身都不构成输入授权租约（[`schema/hostipc/v1/README.md:259-311`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L259-L311)）。快照只含环境/权限状态与全量原生会话元数据，不含像素、帧、授权或令牌；`human_hold` 持久化并在省略、reset、断连与 daemon 重启后保留；`display_off_awake` 与 `system_sleep` 明确区分但均会挂起会话并失效权威（[`schema/hostipc/v1/README.md:259-311`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L259-L311)）。
- **断连恢复与客户端校验**：当报告 socket 发生 EOF 时，`ServerOptions.OnDisconnect` 触发 Runtime 记账并原子挂起所有非终态 Computer 会话（controller 置 `none`、`human_hold = true`、帧与租约失效），daemon 启动恢复亦执行相同收口（[`schema/hostipc/v1/README.md:259-311`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L259-L311)、[`internal/hostipc/server.go:24-94`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L24-L94)、[`internal/hostipc/server.go:248-327`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L248-L327)）。Swift 侧 `HostIPCClient.computerState` 与 `HostIPCSession.computerState` 在发包前先执行 `params.validation()` 本地预检，并在收到响应后通过 `result.acknowledges(params)` 核对 ACK 回显的 `arbiter_instance` 与 `sequence`（[`desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift:422-495`](https://github.com/edynasty/codebridge/blob/main/desktop/macos/Sources/CodeBridgeIPC/HostIPCClient.swift#L422-L495)）。

## 主要调用方与变更约束

- **主要调用方**：服务端由 `modules/daemon`（`codebridged`）组装 `hostipc.Server` 并注册 `host.*`、`runtime.*`、`approval.*`、`tunnel.*`、`credential.*` 与 `computer.state` 处理器；客户端由 `modules/codebridgeapp` 与 `modules/codebridgecomputer` 通过 `HostIPCClient`（短生命周期 UI/审批/凭据/隧道命令）和 `HostIPCSession`（持久化全双工状态上报 + Computer 提供方）接入，诊断 CLI 与测试 harness 仅可使用受限角色。
- **跨端演进约束**：新增方法或字段时须先更新 `schema/hostipc/v1/` 下的 JSON Schema 与 `methods.json`，再同步更新 Go `internal/hostipc/methods.go` 的 `methodTable` 及 Swift `HostIPCMethod` / `HostIPCSession` 绑定；任何向后兼容扩展应通过新增 `capabilities` 与可选字段在 v1.1 内渐进门控，避免破坏 `1.0` 诊断客户端互操作（[`schema/hostipc/v1/README.md:1-78`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L1-L78)、[`schema/hostipc/v1/README.md:79-122`](https://github.com/edynasty/codebridge/blob/main/schema/hostipc/v1/README.md#L79-L122)、[`internal/hostipc/methods.go:83-136`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/methods.go#L83-L136)）。
