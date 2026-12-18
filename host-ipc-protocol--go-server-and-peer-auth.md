# Go 服务端传输与双层鉴权引擎

> 实现 codebridged 侧 Host IPC v1 的 Go 传输层与双层 fail-closed 对端鉴权引擎，涵盖 Unix 域套接字监听与连接生命周期、带限额的 JSON-RPC 2.0 / 二进制附件帧编解码、host.hello 握手与冻结方法表鉴权、Darwin 内核凭证与 Security.framework 实时签名核验、反向 daemon_to_app 请求与单附件帧武装、notify.post 通知推送及 OnDisconnect 状态回收。修改本地进程间通信、对端鉴权策略或 Computer 操作线协议前应先阅读本条目。

## 职责与模块边界

`internal/hostipc` 是 `codebridged`（监听端）与 `CodeBridge.app` 及本地诊断/测试 CLI（连接端）之间 Host IPC v1 协议的 Go 绑定实现，线协议规范由 `modules/schema` 定义，Swift 对端位于 `modules/codebridgeipc` 与 `modules/codebridgecomputer`。该包负责：

- **传输与帧编解码**：基于 per-user Unix 域套接字收发长度前缀 JSON-RPC 2.0 控制帧及二进制附件帧，双端对称校验帧限额与元信息格式。
- **双层 fail-closed 对端鉴权**：accept 阶段按平台校验同用户身份与对端 PID（Darwin 读取内核 `LOCAL_PEERCRED`/`LOCAL_PEERPID` 校验同 UID；Windows 通过 `SIO_AF_UNIX_GETPEERPID` 与令牌用户 SID 校验同用户，见 [`internal/hostipc/peer_windows.go:14-70`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/peer_windows.go#L14-L70)）；`host.hello` 阶段针对 `app` 角色复检实时 PID，在 Darwin 调用 `Security.framework` 校验运行中进程的代码签名，在 Windows 核验同用户 SID 与兄弟 `CodeBridge.exe` 可执行文件路径（[`internal/hostipc/sigcheck_windows.go:64-108`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_windows.go#L64-L108)），其余平台或无 CGO 构建一律拒止（[`internal/hostipc/peer_other.go:1-34`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/peer_other.go#L1-L34)、[`internal/hostipc/sigcheck_other.go:1-38`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_other.go#L1-L38)）。
- **会话状态与双向派发**：执行协议版本协商、非 `app` 角色能力裁剪、冻结方法表方向与角色鉴权、面向已签名 `app` 的 `daemon_to_app` 反向请求与单附件帧接收武装、`notify.post` 通知广播及断连 `OnDisconnect` 回收。

上层守护进程（`modules/daemon`）通过 `ServerOptions` 注入签名校验器、业务处理器和 `OnDisconnect` 回调；本包不持有持久化存储或 Computer 引擎实现。

## 架构与运行时控制流

```mermaid
flowchart TD
    L["ListenUnix (非 Windows: 0700 目录 / 0600 socket)"] --> S["Server.Serve -> serveConn"]
    S --> P1["第一层: PeerCredentials (Darwin LOCAL_PEERCRED+PID / Windows SIO_AF_UNIX_GETPEERPID+SID)"]
    P1 -->|其他平台 / 读取失败 / 身份不匹配| X1["立即关闭 socket (fail-closed)"]
    P1 -->|身份通过| D["SetReadDeadline(HelloTimeout) 并进入 ReadFrame 循环"]
    D --> F["ReadFrame + DecodeMessage / acceptAttachment"]
    F -->|FrameJSON Request: host.hello| H["handleHello: Negotiate(Major/Minor)"]
    H -->|role == app| P2["第二层: PeerPID 复检 + VerifyAppPeer (Darwin SecCode / Windows 同 SID+CodeBridge.exe)"]
    P2 -->|PID 变更 / 未配置校验器 / 校验失败| X2["返回 -32010 并关闭连接"]
    P2 -->|校验通过| C1["NegotiateCapabilities + 清除 ReadDeadline"]
    H -->|role == diagnostics / harness| C2["能力裁剪至 host / native_host_smoke"]
    C1 --> R["已握手连接: handleRequest -> Authorize -> HandlerFunc"]
    C2 --> R
    C1 --> REV["反向派发: Conn.RequestWithAttachment / Server.Broadcast(notify.post)"]
    REV --> HOLD["deliverResponse 检测 attachment_id -> 武装 heldResponse"]
    HOLD --> ATT["FrameAttachment -> acceptAttachment 核销并唤醒调用方"]
    D -->|EOF / 协议错 / 未确认 computer.state / Close| DISC["defer: Conn.Close -> OnDisconnect -> removeConn"]
```

## Unix Socket 监听与 Server/Client 生命周期

### 监听创建（`ListenUnix`）

`ListenUnix(path)`（[`internal/hostipc/client.go:20-54`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/client.go#L20-L54)）负责创建属主隔离的 Unix 域监听器：

1. 预先校验 `len(path) <= 100`，避免触发 Darwin/Linux `bind` 路径长度限制。
2. 以 `0700` 创建父目录，并在非 Windows 平台（`runtime.GOOS != "windows"`）强制 `chmod` 为 `0700`。
3. 使用 `os.Lstat` 检查目标路径：若已存在但非 `os.ModeSocket` 直接报错拒绝覆盖；若为残留 socket 文件则先删除。
4. 执行 `net.Listen("unix", path)` 后，在非 Windows 平台将套接字文件 `chmod` 为 `0600`（Windows 跳过 `os.Chmod`）。

### 服务端生命周期（`Server` 与 `Conn`）

- **初始化与处理器注册**：`NewServer(opt ServerOptions)`（[`internal/hostipc/server.go:17-95`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L17-L95)）为未设置的字段填充默认值（discard `slog.Logger`、`UID = uint32(os.Getuid())`、`Protocol = 1.1`）。`Server.Handle(method, h)` 在注册前通过 `LookupMethod` 检查方法名，注册未知方法会直接 `panic`（[`internal/hostipc/server.go:100-185`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L100-L185)）。
- **连接接入与读循环**：`Server.Serve` 仅接收 `*net.UnixConn`，忽略临时超时错误，关闭时通过 `s.wg.Wait()` 等待在途连接退出（[`internal/hostipc/server.go:100-185`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L100-L185)）。每个连接在独立 goroutine 中运行 `serveConn`（[`internal/hostipc/server.go:249-340`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L249-L340)）：先做同 UID 鉴权，加入 `s.conns` 并触发可选观测回调 `OnConnAccepted`，随后若配置了 `HelloTimeout` 则施加初始读超时，并循环读取帧与路由消息。其中对端提前断开或超时（`PeerCredentials` 遇 `syscall.ENOTCONN`/`net.ErrClosed`、`ReadFrame` 遇 `os.ErrDeadlineExceeded`/`syscall.ECONNRESET`/`syscall.EPIPE`，以及 `handleRequest` 中 `c.respond` 遇 `syscall.EPIPE`/`syscall.ECONNRESET`/`net.ErrClosed`）仅按 `Debug` 级别记录日志，仍照常关闭或终止连接（[`internal/hostipc/server.go:249-340`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L249-L340)、[`internal/hostipc/server.go:344-387`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L344-L387)）。
- **连接与服务关闭**：`Conn`（[`internal/hostipc/server.go:487-587`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L487-L587)）维护幂等关闭的 `done` channel；`Conn.Close()` 会立刻关闭 `done` 与底层套接字，确保正在等待的反向 `Request` 不必等到整个 `Server.Close()` 才退出。`Server.Close()` 通过 `sync.Once` 关闭 `s.closed`、取消根 `context`、关闭 listener 与全部活跃连接并等待 `s.wg.Wait()` 完成（[`internal/hostipc/server.go:100-185`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L100-L185)）。

### 客户端生命周期（`Client`）

`Client` 面向 daemon 侧探针、测试及 CLI 控制面（[`internal/hostipc/client.go:58-118`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/client.go#L58-L118)）：

- `Dial(ctx, opt)` 默认采用 5 秒超时连接 Unix 套接字，先启动后台 `readLoop`，再同步发送 `host.hello`；握手被拒时关闭连接并原样返回协议 `*Error`（便于调用方按错误码分支）。
- `Call(ctx, method, params, out)` 生成 `"c-<seq>"` 请求 ID，在 `wmu` 保护下写帧，并通过 `select` 同时响应 `ctx.Done()`、单次调用超时、`c.done` 及结果 channel；`Client.Handle` 同样校验冻结方法表，供测试/模拟 App 侧应答 `daemon_to_app` 请求（[`internal/hostipc/client.go:135-214`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/client.go#L135-L214)）。
- `Client.readLoop` 仅接受 `FrameJSON`（遇到附件帧立即调用 `failAll` 终止连接并唤醒全部挂起请求）；分发响应到 `pending`、分发通知到 `OnNotification`，对 `KindRequest` 异步调用已注册 `ClientHandler` 并在响应写出后执行 `takeAfterResponse` 钩子以紧跟写出附件帧（[`internal/hostipc/client.go:253-326`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/client.go#L253-L326)）。

## 帧协议、限额校验与 JSON-RPC 2.0 编解码

### 二进制帧与限额（`frame.go`）

每帧由 4 字节大端无符号整数头部加 payload 构成（[`internal/hostipc/frame.go:18-98`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/frame.go#L18-L98)）：

- `bit 31`（`attachmentFlag = 1 << 31`）为帧类型标志：`0` 为 `FrameJSON`，`1` 为 `FrameAttachment`；低 31 位为 payload 长度 `n`。
- 默认限额为 `MaxJSONFrame = 1 MiB`、`MaxAttachmentFrame = 16 MiB`，通过 `Limits.WithDefaults()` 自动补齐零值。
- `ReadFrame` 与 `WriteFrame` 执行对称校验：空帧（`n <= 0`）或超限（`n > max`）均返回 `*ProtocolError{Code: CodeFrameLimit (-32020), Reason: "frame_limit"}`；`ReadFrame` 在帧边界 EOF 返回 `io.EOF`，帧内截断返回 `io.ErrUnexpectedEOF`（[`internal/hostipc/frame.go:109-184`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/frame.go#L109-L184)）。服务端读循环收到 `*ProtocolError` 时回发错误帧并立即关闭连接（[`internal/hostipc/server.go:249-340`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L249-L340)）。

### 附件帧与元信息编解码

`FrameAttachment` 的 payload 布局为 `[4 字节大端 metaLen][meta JSON][raw bytes]`：

- `ReadFrame` 校验 `n >= 4` 且 `0 < metaLen <= n-4`，非法时返回 `-32600` (`invalid_request`)（[`internal/hostipc/frame.go:109-184`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/frame.go#L109-L184)）。
- `WriteAttachmentFrame` 强制要求 `meta.Bytes == len(data)`，随后序列化 `AttachmentMeta`（`attachment_id`、`mime`、`bytes`、`sha256`、`role`）并与二进制数据拼装写入（[`internal/hostipc/frame.go:195-230`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/frame.go#L195-L230)）。
- `DecodeAttachmentMeta` 调用 `unmarshalStrict` 解码，拒绝非 JSON 对象、未知字段和尾随数据，并校验 `AttachmentID` 与 `MIME` 非空（[`internal/hostipc/frame.go:195-230`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/frame.go#L195-L230)、[`internal/hostipc/jsonrpc.go:109-186`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/jsonrpc.go#L109-L186)）。

### JSON-RPC 2.0 消息与错误码（`jsonrpc.go`、`errors.go`）

- `Message` 要求 `jsonrpc == "2.0"`，通过 `Kind()` 划分为 `KindRequest`（有 `Method` 且有 `ID`）、`KindNotification`（仅有 `Method`）、`KindResponse`（有 `ID` 且有 `Result` 或 `Error`）与 `KindUnknown`（[`internal/hostipc/jsonrpc.go:11-63`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/jsonrpc.go#L11-L63)）。
- `DecodeMessage` 明确区分 `-32700`（`CodeParse`：非合法 JSON 或空输入）与 `-32600`（`CodeInvalidRequest`：非 JSON 对象、字段畸形、版本非 `"2.0"` 或同时缺少 `method` 与 `id`）；`DecodeParams` 允许空/`null` 参数并有意忽略未知字段以保持 minor 版本前向兼容，同时使用 `UseNumber()` 并拒绝尾随数据（[`internal/hostipc/jsonrpc.go:109-186`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/jsonrpc.go#L109-L186)）。
- `Error` 携带 `Code`、`Message` 及结构化 `Data *ErrData{Reason, Detail}`，覆盖标准 JSON-RPC 错误码（`-32700` 至 `-32603`）与 Host IPC 专用码：`-32000` (`protocol_major_mismatch`)、`-32001` (`protocol_minor_unsupported`)、`-32002` (`not_initialized`)、`-32010` (`unauthorized_peer` 系列具体原因)、`-32011` (`role_forbidden`)、`-32020` (`frame_limit`)（[`internal/hostipc/errors.go:6-90`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/errors.go#L6-L90)）。

## host.hello 握手、能力裁剪与冻结方法表鉴权

### 握手超时与版本/角色协商（`hello.go`、`server.go`）

- **强制首包与超时**：建连时若 `HelloTimeout > 0` 则设置套接字读超时；未完成握手前收到任何非 `host.hello` 请求返回 `-32002` (`not_initialized`) 并关闭连接；握手完成后再重复发送 `host.hello` 则返回 `-32600` 且不断连（[`internal/hostipc/server.go:344-387`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L344-L387)、[`internal/hostipc/server.go:389-484`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L389-L484)）。
- **版本窗口**：协议常量固定为 `ProtocolMajor = 1`、`DefaultProtocolMinor = 1`（[`internal/hostipc/hello.go:5-84`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/hello.go#L5-L84)）。`Negotiate` 要求 `Major` 精确匹配（否则 `-32000`），`Minor` 必须落在 `SupportedClientMinors(daemon.Minor)` 即 `[N, N-1]` 内（否则 `-32001`），协商结果取客户端 `Minor`（[`internal/hostipc/hello.go:86-142`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/hello.go#L86-L142)）。
- **角色与能力裁剪**：仅定义三个合法角色：`RoleApp` (`app`，映射 `CallerClass() = "local_ui"`)、`RoleDiagnostics` (`diagnostics`) 与 `RoleHarness` (`harness`，后两者均映射 `"local_mcp"`)，未知角色触发 `unknown_role` 并断连（[`internal/hostipc/hello.go:5-84`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/hello.go#L5-L84)、[`internal/hostipc/server.go:389-484`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L389-L484)）。`NegotiateCapabilities` 先计算服务端与客户端能力（`host`、`computer`、`approval`、`notify`、`runtime`、`native_host_smoke`、`computer_state`、`credentials`、`hub`）的去重交集；随后 `handleHello` 对所有非 `RoleApp` 连接执行硬裁剪，仅保留 `CapHost` 与 `CapNativeHostSmoke`，并在握手成功后清除 `HelloTimeout` 读超时，返回包含 `signature_verified` 与 `peer_uid` 的 `HelloResult`（[`internal/hostipc/server.go:389-484`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L389-L484)）。

### 冻结方法表与请求鉴权（`methods.go`、`p27_qualification.go`）

`methodTable` 与 `methodIndex` 是方法存在性、方向和角色授权的单一事实源（[`internal/hostipc/methods.go:8-100`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/methods.go#L8-L100)、[`internal/hostipc/methods.go:113-180`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/methods.go#L113-L180)）：

| 方向 (`Direction`) | 代表方法 | 允许角色 (`Roles`) | 服务端处理行为 |
| --- | --- | --- | --- |
| `app_to_daemon` | `host.hello`、`host.health`、`host.native_host_smoke` | `app`、`diagnostics`、`harness` | `Authorize` 放行后查 `s.handlers` |
| `app_to_daemon` | `host.phase0_probe` | `app`、`diagnostics` | 需显式注册 handler 才可用 |
| `app_to_daemon` | `host.prepare_restart`、`runtime.*`、`approval.decision`、`computer.state`、`credential.*`、`browser.open_login`、`tunnel.*`、`hub.*` | 仅 `app` | 非 `app` 返回 `-32011` (`role_forbidden`) |
| `daemon_to_app` | `computer.*`（含 `preview_*`）、`approval.present`、`approval.cancel` | 仅 `app`（作为应答方） | 若对端主动发往 daemon，`Authorize` 统一返回 `-32601` (`unsupported`) |
| `daemon_to_app_notification` | `notify.post` | 仅 `app` | 仅由服务端推送 |

`Authorize(method, role)`（[`internal/hostipc/methods.go:182-239`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/methods.go#L182-L239)）依次验证方法存在、方向为 `AppToDaemon` 及角色匹配。通过 `Authorize` 后，服务端以 `s.handlers` 注册表作为实际可用性权威——未注册处理器的方法即使在冻结表中存在也返回 `-32601` (`unsupported`)（[`internal/hostipc/server.go:344-387`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L344-L387)）。`hub.*` 组包含 Universal MCP Hub 控制方法 `hub.status`、`hub.configure`、`hub.disconnect`、`hub.embedded_status`、`hub.embedded_configure`、`hub.token_rotate`、`hub.cloudflare_status`、`hub.cloudflare_configure`、`hub.cloudflare_probe`、`hub.oauth_client_create`、`hub.oauth_client_update`、`hub.oauth_client_delete`、`hub.reconnect`、`hub.export_package`，在冻结表中均标记为 `Implemented: true` 且仅限 `RoleApp`；注释约定需持有 `CapHub` 并在各 handler 内复验实时签名，状态响应不携带密钥，仅 `hub.token_rotate` 单次返回新签发的 Bearer token 供本地操作者复制（[`internal/hostipc/methods.go:8-100`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/methods.go#L8-L100)、[`internal/hostipc/methods.go:113-180`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/methods.go#L113-L180)）。此外，在 `darwin && p27qualification` 构建标签下，`p27_qualification.go` 的 `init()` 会向 `methodIndex` 注入验收方法 `p27.qualify`（`AppToDaemon`、`RoleApp`），常规构建中不存在（[`internal/hostipc/p27_qualification.go:1-8`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/p27_qualification.go#L1-L8)）。

## 双层 fail-closed 对端鉴权与跨平台策略

本包对 `RoleApp` 实施双层 fail-closed 鉴权，不存在无校验降级或免验旁路：Darwin 核验内核凭证与实时代码签名，Windows 核验同用户 SID 与兄弟可执行文件路径，其余平台或无 CGO 构建一律拒止。

### 第一层：同 UID 与实时 PID 核验（`peer_darwin.go`）

- 在 Darwin 上，`PeerCredentials(nc)` 通过 `UnixConn.SyscallConn().Control` 对底层 fd 调用 `unix.GetsockoptXucred(..., SOL_LOCAL, LOCAL_PEERCRED)` 获取内核确认的有效 UID，并调用 `unix.GetsockoptInt(..., SOL_LOCAL, LOCAL_PEERPID)` 获取对端实时 PID（[`internal/hostipc/peer_darwin.go:13-84`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/peer_darwin.go#L13-L84)）。
- `serveConn` 在 accept 后立即校验 `cred.UID == s.opt.UID`，失败则直接断开连接（[`internal/hostipc/server.go:249-340`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L249-L340)）。
- `handleHello` 处理 `RoleApp` 时完全不信任 `HelloParams` 里的 `pid`/`bundle_id`/`team_id`（仅作日志提示），而是再次调用 `PeerPID(c.nc)` 重读 `LOCAL_PEERPID`；若读取失败返回 `-32010` (`peer_pid_unavailable`)，若与 accept 时记录的 `c.cred.PID` 不一致则返回 `-32010` (`peer_pid_changed`) 并关闭连接，防止 accept 与 hello 之间通过 Unix fd 传递替换进程（[`internal/hostipc/server.go:389-484`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L389-L484)）。

### 第二层：Darwin Security.framework 实时代码签名验签与 15 秒缓存（`sigcheck_darwin.go`）

- `handleHello` 要求 `ServerOptions.VerifyAppPeer` 非空，否则直接返回 `-32010` (`signing_identity_not_configured`) 并关闭连接，绝不把 `app` 降级为 CLI 角色；调用 `VerifyAppPeer(c.cred.PID)` 失败时提取 `*SignatureError.Reason`（缺省为 `app_signature_invalid`）并以 `-32010` 拒止断连（[`internal/hostipc/server.go:389-484`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L389-L484)）。
- 在 `darwin && cgo` 构建下，`AppRequirement(teamID, bundleID)` 构造 Apple 锚定代码签名要求串：`anchor apple generic and certificate leaf[subject.OU] = "<teamID>" and identifier "<bundleID>"`（[`internal/hostipc/sigcheck_darwin.go:96-142`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_darwin.go#L96-L142)）。
- `VerifyPeerCodeSignature(pid, requirement)` 通过 CGO 函数 `cb_verify_pid` 调用 `SecCodeCopyGuestWithAttributes`（以 `kSecGuestAttributePid` 定位存活进程，不检查磁盘路径）、`SecRequirementCreateWithString` 与 `SecCodeCheckValidity` 实时核验进程签名；辅助函数 `PeerSignatureInfo` 调用 `SecCodeCopySigningInformation` 读取 `team=<OU>;identifier=<id>` 仅供诊断，不参与授权（[`internal/hostipc/sigcheck_darwin.go:15-85`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_darwin.go#L15-L85)、[`internal/hostipc/sigcheck_darwin.go:143-217`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_darwin.go#L143-L217)）。
- **防 PID 复用的 15 秒缓存**：验签前通过 `libproc` 的 `proc_pidinfo(pid, PROC_PIDTBSDINFO, ...)` 读取进程启动时间 `(pbi_start_tvsec, pbi_start_tvusec)`，以 `{pid, startSec, startUsec, requirement}` 为键查询 `peerSigCache`（TTL `15s`、上限 `64` 条，满时先清理过期条目，仍满则整表重置）。仅缓存验签通过结果，且无法获取启动时间时自动绕过缓存强制实时验签（[`internal/hostipc/sigcheck_darwin.go:15-85`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_darwin.go#L15-L85)、[`internal/hostipc/sigcheck_darwin.go:96-142`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_darwin.go#L96-L142)、[`internal/hostipc/sigcheck_darwin.go:143-217`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_darwin.go#L143-L217)）。

### Windows 同用户 SID 与兄弟可执行文件校验（`peer_windows.go`、`sigcheck_windows.go`）

- **第一层（`peer_windows.go`）**：`//go:build windows` 下，`PeerCredentials`、`PeerPID` 与 `SocketPeerCredentials` 调用 `socketPeerPIDWindows`，经 `WSAIoctl` 发送 `sioAFUnixGetPeerPID`（`0x58000100`，`SIO_AF_UNIX_GETPEERPID`）先尝试向 `uint32` 缓冲区读取对端 PID（只要 `err == nil && pid32 != 0` 即放行，不因 `afunix.sys` 返回 `bytesReturned == 0` 而拒止），未获取到非零 PID 时再回退到指针宽度的 `uintptr` 缓冲区重试，两次均失败或返回空 PID 即报错（[`internal/hostipc/peer_windows.go:14-70`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/peer_windows.go#L14-L70)、[`internal/hostipc/peer_windows.go:72-115`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/peer_windows.go#L72-L115)）。`PeerCredentials` 与 `SocketPeerCredentials` 随后调用 `verifyWindowsSameUser(pid)`（拒绝 `pid <= 0`），分别对 `windows.CurrentProcess()` 与 `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, ...)` 打开的对端句柄经 `processUserSID`（`OpenProcessToken`/`GetTokenUser`）提取用户 SID 并校验 `selfSID.Equals(peerSID)`，匹配后返回 `PeerCred{UID: uint32(os.Getuid()), PID: pid}`（[`internal/hostipc/peer_windows.go:14-70`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/peer_windows.go#L14-L70)、[`internal/hostipc/peer_windows.go:117-154`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/peer_windows.go#L117-L154)）。
- **第二层（`sigcheck_windows.go`）**：`VerifyPeerCodeSignature(pid, _)` 先复核 `verifyWindowsSameUser(pid)`，再通过 `queryProcessImagePath`（`QueryFullProcessImageName`）获取对端进程镜像路径并与 `os.Executable()`（经 `EvalSymlinks`、`Abs`、`Clean` 与 `strings.ToLower` 规范化）比对：仅放行同目录兄弟 `CodeBridge.exe`、守护进程自身路径，或设为绝对路径的环境变量 `CODEBRIDGE_WIN_APP_PATH`，否则返回 `&SignatureError{Reason: "app_signature_invalid"}`（无法获取自身路径时返回 `"app_signature_unavailable"`）；`PeerSignatureInfo` 同样校验同用户 SID 后返回对端镜像路径，`AppRequirement("", "")` 返回 `"windows-same-user-sibling-app"`（[`internal/hostipc/sigcheck_windows.go:26-62`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_windows.go#L26-L62)、[`internal/hostipc/sigcheck_windows.go:64-108`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_windows.go#L64-L108)）。

### 其余平台与无 CGO 构建的降级拒止（`peer_other.go`、`sigcheck_other.go`）

- `//go:build !darwin && !windows` 下，`PeerCredentials`、`PeerPID` 与 `SocketPeerCredentials` 统一返回 `ErrPeerCredUnsupported`，在 `serveConn` 阶段即阻断所有连接（[`internal/hostipc/peer_other.go:1-34`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/peer_other.go#L1-L34)）。
- `//go:build (!darwin || !cgo) && !windows` 下，`VerifyPeerCodeSignature` 与 `PeerSignatureInfo` 始终返回 `&SignatureError{Reason: "app_signature_unavailable"}`，确保非 Darwin/非 Windows 平台以及 macOS 禁用 CGO 的构建在缺少 `Security.framework` 时严格拒绝 `RoleApp`（[`internal/hostipc/sigcheck_other.go:1-38`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_other.go#L1-L38)）。

## 反向请求派发、单附件帧武装、通知推送与断连回收

### 反向 `daemon_to_app` 派发与 `computerops.go` 契约绑定

服务端通过 `Conn.Request(ctx, method, params, out)` 向已签名 `app` 连接发起反向请求：递增 `pendSeq` 分配 `"d-<seq>"` ID，经 `c.wmu` 互斥写帧，在 `select` 中监听 `ctx.Done()`、`c.srv.closed`、`c.done` 及应答 channel（[`internal/hostipc/server.go:590-653`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L590-L653)）。

`computerops.go` 为 daemon 派发的 Computer 控制与预览流操作提供 Go 线协议结构体：

- **显示与会话管理**：`ComputerDisplayGeometry`、`ComputerDisplayTarget`、`ComputerTargetsResult`、`ComputerGrant`、`ComputerLease`、`ComputerOpenSessionParams`、`ComputerSessionStateResult`（承载 `controller`、`controller_epoch`、`arbiter_instance`、`geometry_generation`、`human_hold`）及 `ComputerCloseSessionParams`（[`internal/hostipc/computerops.go:12-107`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/computerops.go#L12-L107)、[`internal/hostipc/computerops.go:109-167`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/computerops.go#L109-L167)）。
- **观测与动作执行**：`ComputerObserveParams`/`ComputerObserveResult`（含 `frame_id`、`attachment_id`、`image`、`cursors`、`excluded_windows`）；`ComputerActParams`/`ComputerActResult`（`observe_after: true` 时在 `Frame` 嵌套返回 `ComputerObserveResult`）；`ComputerControlParams`（区分 `agent` 与 `human` 执行 `acquire_agent`/`resume_agent`）（[`internal/hostipc/computerops.go:12-107`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/computerops.go#L12-L107)、[`internal/hostipc/computerops.go:109-167`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/computerops.go#L109-L167)）。
- **实时 H.264 预览流与稳定错误原因**：`ComputerPreviewStartParams`/`Result`、`ComputerPreviewFrameParams`（`wait_ms` 长轮询）/`Result`（`sample`、`key_frame`、`timestamp_us`、`attachment_id`、`capture_state`、`last_complete_age_ms`，Annex-B 码流随后续附件帧传输）、`ComputerPreviewEventParams`/`Result`（`pause | takeover | resume_agent | stop | link_lost | input`）及 `ComputerPreviewStopParams`/`Result`；同时冻结了 `engine_unavailable`、`stale_frame`、`controller_changed`、`geometry_changed`、`human_hold`、`protected_surface`、`held_input_released` 等 21 个 `ComputerReason*` 常量及 `ErrorReason(*Error)` 提取函数（[`internal/hostipc/computerops.go:169-269`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/computerops.go#L169-L269)）。

### 响应后单附件帧接收武装与串行化

按协议约定，二进制附件帧必须紧跟引用其 `attachment_id` 的 JSON 响应帧发送。为防止调用方在附件到达前提前读到响应或并发请求互相窃取附件，服务端在 `Conn` 上实现了单槽位截留武装机制：

1. **连接级串行化**：所有预期带附件的反向请求必须调用 `Conn.RequestWithAttachment`，通过 `c.attachmentRequestMu` 保证同一连接上同一时刻只有一个附件请求在途（[`internal/hostipc/server.go:590-653`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L590-L653)）。
2. **响应截留武装**：读循环收到 `KindResponse` 后调用 `deliverResponse`；`attachmentIDOf` 探测顶层 `attachment_id`（`computer.observe`/`computer.preview_frame`）或嵌套 `frame.attachment_id`（`computer.act` 带 `observe_after`）。若非空且当前 `c.heldResponse == nil`，则不立即投递响应，而是武装 `expectedAttachment`/`heldResponse`/`heldCh` 等待下一帧；若上层 `Request` 在此期间超时或取消，`defer` 会清理匹配的武装槽位避免永久阻塞（[`internal/hostipc/server.go:590-653`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L590-L653)、[`internal/hostipc/server.go:680-764`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L680-L764)）。
3. **附件核销与异常拒止**：紧随其后的 `FrameAttachment` 进入 `acceptAttachment`，先严格解码 `AttachmentMeta` 并验证 `meta.Bytes == len(data)`；若与 `expectedAttachment` 匹配，则写入 `c.attachment`、清空武装槽位并投递被截留的 JSON 响应，`RequestWithAttachment` 随即调用 `takeLatestAttachment()` 取走附件。若当前处于武装状态但 `attachment_id` 不匹配（或元信息非法），`acceptAttachment` 返回 `false`，读循环回发 `-32600` (`unsolicited attachment frame`) 并关闭连接（[`internal/hostipc/server.go:249-340`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L249-L340)、[`internal/hostipc/server.go:680-764`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L680-L764)、[`internal/hostipc/server.go:766-801`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L766-L801)）。
4. **响应后附件发送钩子**：`Conn.SendAfterResponse`/`SendAttachment`（以及 `Client` 侧同名方法）确保先刷新 JSON 响应帧、再立即写出二进制附件帧（[`internal/hostipc/server.go:344-387`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L344-L387)、[`internal/hostipc/server.go:766-801`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L766-L801)、[`internal/hostipc/client.go:135-214`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/client.go#L135-L214)）。

### `notify.post` 通知推送与 `OnDisconnect` 投影回收

- **通知推送**：`MethodNotifyPost` (`notify.post`) 在冻结表中限定为 `DaemonToAppNotification` 且仅面向 `RoleApp`（[`internal/hostipc/methods.go:113-180`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/methods.go#L113-L180)）。`Server.Broadcast(method, params)` 在锁内筛选所有 `c.handshaken() && c.Role() == RoleApp` 的连接快照后解锁发送（单连接写失败仅记 warn 日志），定向推送则通过 `Conn.Notify` 经 `c.wmu` 写出（[`internal/hostipc/server.go:202-222`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L202-L222)、[`internal/hostipc/server.go:590-653`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L590-L653)）。
- **`OnDisconnect` 回收持久化 Computer 投影**：`ServerOptions.OnDisconnect` 约定用于撤销该连接持有的持久化 Computer 投影（[`internal/hostipc/server.go:17-95`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L17-L95)）。`serveConn` 的 `defer` 严格按 `c.Close()` → `s.opt.OnDisconnect(c)` → `s.removeConn(c)` 顺序同步执行（[`internal/hostipc/server.go:249-340`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L249-L340)），配合 `Server.Close()` 的 `s.wg.Wait()` 保证无论异常断连还是守护进程停机都能完成回收。同时，读循环拒绝将 `computer.state` 作为无确认 `KindNotification` 接收，一旦收到即直接断开连接触发 `OnDisconnect`，防止安全状态报告静默丢失导致持久化控制器投影陈旧（[`internal/hostipc/server.go:249-340`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L249-L340)）。

## 关键不变式与扩展注意事项

- **冻结方法表先行**：新增任何 Host IPC 方法必须同步更新 `modules/schema` 与 `methods.go` 中的 `methodTable`（明确 `Direction` 与 `Roles`），否则调用 `Server.Handle`/`Client.Handle` 会触发 `panic`（[`internal/hostipc/server.go:100-185`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L100-L185)）。
- **CGO 构建依赖**：在 macOS 上以 `CGO_ENABLED=0` 构建会切入 `sigcheck_other.go`，导致所有 `RoleApp` 握手被 `app_signature_unavailable` 拒绝（[`internal/hostipc/sigcheck_other.go:1-38`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_other.go#L1-L38)）。
- **Windows App 路径与 SID 约束**：Windows 侧 `VerifyPeerCodeSignature` 校验同用户 SID 与规范化对端镜像路径（同目录 `CodeBridge.exe`、守护进程自身或绝对路径 `CODEBRIDGE_WIN_APP_PATH`），不依赖 CGO 也不会在路径不匹配时降级放行（[`internal/hostipc/sigcheck_windows.go:64-108`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/sigcheck_windows.go#L64-L108)）。
- **附件槽位不可绕过串行锁**：`Conn` 仅有一个武装槽位和一个 `c.attachment` 字段；任何期待附件帧的 `daemon_to_app` 请求必须经 `Conn.RequestWithAttachment` 串行发起，且若新增带嵌套附件字段的响应类型需同步扩展 `attachmentIDOf`（[`internal/hostipc/server.go:680-764`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L680-L764)）。
- **元信息严格解码 vs 参数宽松解码**：扩展 `AttachmentMeta` 字段时必须双端同步升级，因为 `DecodeAttachmentMeta` 启用了 `DisallowUnknownFields()`；而普通 RPC `params` 使用 `DecodeParams` 允许忽略未知字段（[`internal/hostipc/jsonrpc.go:109-186`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/jsonrpc.go#L109-L186)）。
- **非 root 进程下 `ServerOptions.UID == 0` 语义**：`NewServer` 将 `opt.UID == 0` 解释为自动取 `os.Getuid()`，而非显式指定 UID 0（[`internal/hostipc/server.go:17-95`](https://github.com/edynasty/codebridge/blob/main/internal/hostipc/server.go#L17-L95)）。
