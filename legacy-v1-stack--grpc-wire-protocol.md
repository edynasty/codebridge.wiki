# gRPC 双向流与通信协议契约

> 定义旧版 V1 架构中 Manager 与远端 Client 之间的 Protobuf/gRPC 双向流接口 AgentService.Connect、统一 Envelope 帧格式、工作区与工具策略声明以及断线重连后的持久化 RunEvent 增量回放契约；修改线缆消息、注册校验、工具策略过滤或重连同步逻辑前必读。

## 协议定位与线缆帧格式

V1 架构通过单个长连接 gRPC 双向流承载 Manager 与远端设备 Client 之间的全部控制面与执行面流量：Protobuf 服务 `codebridge.v1.AgentService` 仅暴露单一双向流 RPC `Connect(stream Envelope) returns (stream Envelope)`（[`internal/pb/codebridge.proto:1-25`](https://github.com/edynasty/codebridge/blob/main/internal/pb/codebridge.proto#L1-L25)），生成的 Go 接口包含 `AgentServiceClient`、`AgentServiceServer` 与全方法名 `/codebridge.v1.AgentService/Connect`（[`internal/pb/codebridge_grpc.pb.go:21-75`](https://github.com/edynasty/codebridge/blob/main/internal/pb/codebridge_grpc.pb.go#L21-L75)、[`internal/pb/codebridge_grpc.pb.go:77-131`](https://github.com/edynasty/codebridge/blob/main/internal/pb/codebridge_grpc.pb.go#L77-L131)）。

线缆外层统一复用单帧 `pb.Envelope`（字段 `type`、`request_id`、`device_id`、`payload`），与 `protocol.Envelope` 一一对应（[`internal/pb/codebridge.proto:1-25`](https://github.com/edynasty/codebridge/blob/main/internal/pb/codebridge.proto#L1-L25)、[`internal/protocol/protocol.go:60-101`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L60-L101)）。修改协议时必须注意三处实现边界：

- **JSON 载荷编码**：`pb.Envelope.Payload` 承载的是 `protocol` Go 结构体的 JSON 字节流，而非 `codebridge.proto` 中同构声明的 Protobuf 子消息二进制编码（[`internal/manager/grpc_agent.go:47-108`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L47-L108)、[`internal/manager/grpc_agent.go:110-171`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L110-L171)、[`cmd/client/main.go:509-574`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L509-L574)）。
- **Proto 未覆盖的新增消息**：持久化运行事件相关结构（`RunEvent`、`RunHead`、`RunHeads`、`RunReplayCursor`、`RunReplayRequest`）与 `TypeError` 仅存在于 `protocol.go`（[`internal/protocol/protocol.go:8-58`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L8-L58)、[`internal/protocol/protocol.go:103-136`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L103-L136)），未写入 `codebridge.proto`。
- **参数映射类型差异**：`CustomTool.Args` 与 `AgentRequest.Args` 在 proto 中声明为 `map<string, string>`（[`internal/pb/codebridge.proto:27-78`](https://github.com/edynasty/codebridge/blob/main/internal/pb/codebridge.proto#L27-L78)），而实际 JSON 线缆契约为 `map[string]any`（[`internal/protocol/protocol.go:8-58`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L8-L58)、[`internal/protocol/protocol.go:60-101`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L60-L101)）。

```mermaid
sequenceDiagram
    participant C as "Client (AgentServiceClient)"
    participant G as "GRPCAgentServer.Connect"
    participant R as "Registry"
    participant B as "RunEventBroker"

    C->>G: Envelope(type="register", JSON RegisterRequest)
    G->>R: Put(Device, grpcAgentAdapter)
    G-->>C: Envelope(type="registered", JSON RegisterResponse)

    opt "Client 启用持久化 RunManager"
        C->>G: Envelope(type="run_heads", JSON RunHeads)
        G->>B: Missing(account, deviceID, heads)
        G-->>C: Envelope(type="run_replay", JSON RunReplayRequest)
        C->>G: Envelope(type="run_event", JSON RunEvent) [增量回放 + 实时推送]
        G->>B: Accept(account, deviceID, event)
    end

    loop "会话期内"
        G-->>C: Envelope(type="request", request_id, JSON AgentRequest)
        C->>G: Envelope(type="progress", request_id, JSON ProgressEvent)
        C->>G: Envelope(type="response", request_id, JSON AgentResponse)
        C->>G: Envelope(type="heartbeat") [每 20s]
    end
```

## 消息类型、保活与交互契约

`protocol.go` 定义了全部 10 个 `Envelope.Type` 常量（[`internal/protocol/protocol.go:8-58`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L8-L58)、[`internal/protocol/protocol.go:60-101`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L60-L101)、[`internal/protocol/protocol.go:103-136`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L103-L136)）：

| `Type` 常量 | 方向 | `Payload` JSON 结构 | 关联 `RequestID` | 语义 |
| --- | --- | --- | --- | --- |
| `register` (`TypeRegister`) | Client → Manager | `RegisterRequest` | 否 | 建流首帧注册与凭据/注册码鉴权 |
| `registered` (`TypeRegistered`) | Manager → Client | `RegisterResponse` | 否 | 注册结果确认及首次签发的 `device_credential` |
| `heartbeat` (`TypeHeartbeat`) | Client → Manager | 空 | 否 | 应用层保活心跳（双端均支持接收忽略） |
| `request` (`TypeRequest`) | Manager → Client | `AgentRequest` | 是 | 下发单次工具调用（`tool`、`workspace`、`args`） |
| `progress` (`TypeProgress`) | Client → Manager | `ProgressEvent` | 是 | 执行中实时流式进度（如子代理日志行） |
| `response` (`TypeResponse`) | Client → Manager | `AgentResponse` | 是 | 工具执行最终结果（`ok`、`data`、`error`） |
| `run_event` (`TypeRunEvent`) | Client → Manager | `RunEvent` | 否 | 独立于请求的有序持久化运行事件（实时或回放） |
| `run_heads` (`TypeRunHeads`) | Client → Manager | `RunHeads` | 否 | 连接/重连后广播 Client 本地运行日志水位头 |
| `run_replay` (`TypeRunReplay`) | Manager → Client | `RunReplayRequest` | 否 | 指示 Client 回放缺失的 `(AfterSeq, ThroughSeq]` 后缀 |
| `error` (`TypeError`) | 预留常量 | — | — | 已在常量表声明；当前 gRPC 路径通过 `TypeRegistered` 或 gRPC status 返回错误 |

### 传输监听、TLS 选路与双层保活

- **服务端监听**：Manager 在 `CODEBRIDGE_GRPC_ADDR`（默认 `:8081`）启动明文 TCP/h2c 监听，公网 TLS 由反向代理终结（[`cmd/manager/main.go:178-195`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L178-L195)、[`internal/manager/grpc_agent.go:47-108`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L47-L108)）。
- **客户端 TLS 选路**：`isPublicGRPCHost` 对非 IP 且含 `.`、且不以 `.local`/`.internal` 结尾的目标启用系统 CA TLS 并设置 `ServerName`，否则使用 `insecure.NewCredentials()`（[`cmd/client/main.go:509-574`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L509-L574)、[`cmd/client/main.go:740-761`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L740-L761)）。
- **HTTP/2 Keepalive**：服务端配置 `Time: 20s`、`Timeout: 10s` 与强制策略 `MinTime: 10s`、`PermitWithoutStream: true`（[`internal/manager/grpc_agent.go:47-108`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L47-L108)）；客户端配置 `Time: 15s`、`Timeout: 10s`、`PermitWithoutStream: true`（[`cmd/client/main.go:509-574`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L509-L574)）。
- **应用层心跳兜底**：Client 每 `20s` 发送空载荷 `TypeHeartbeat`（[`cmd/client/main.go:646-719`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L646-L719)）；Manager 收到任意入站帧均刷新 `lastSeen` 与 `Registry.Touch`，主循环每 `10s` 检查一次，超过 `45s` 未收帧则关闭流并返回 `codes.DeadlineExceeded`（`"agent heartbeat timeout"`）（[`internal/manager/grpc_agent.go:173-242`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L173-L242)、[`internal/manager/grpc_agent.go:244-293`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L244-L293)）。

### 注册握手、工具调用与错误处理

- **注册握手（Inputs / Outputs / Errors）**：建流首帧必须为 `type == "register"`，否则服务端直接返回 `codes.InvalidArgument`（[`internal/manager/grpc_agent.go:47-108`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L47-L108)）。`sanitizeRegistration` 裁剪空白并校验：`device_id`（必填、`<= 128B`）、`device_name`（必填、`<= 256B`）、`version <= 64B`、`workspaces <= 64` 个且名称去重、长度 `1-128B`（[`internal/manager/agent_helpers.go:10-47`](https://github.com/edynasty/codebridge/blob/main/internal/manager/agent_helpers.go#L10-L47)）。鉴权优先校验 `(device_id, device_credential)`，失败则回退 `enrollment_code` 完成首次注册并签发凭据；租户 `account` 始终从服务端持久化状态查询，绝不信任客户端输入（[`internal/manager/grpc_agent.go:110-171`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L110-L171)）。鉴权或账号绑定失败时，服务端发送 `TypeRegistered`（`Accepted: false`）并结束流；成功则写入 `Registry`（发送队列容量 64）并回发 `Accepted: true`，Client 收到新 `device_credential` 后通过 `onCredential` 持久化（[`internal/manager/grpc_agent.go:110-171`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L110-L171)、[`internal/manager/grpc_agent.go:244-293`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L244-L293)、[`cmd/client/main.go:509-574`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L509-L574)）。
- **工具调用与超时**：Manager 经 `grpcAgentAdapter.WriteJSON` 将 `protocol.Envelope` 转为 `pb.Envelope` 下发（[`internal/manager/grpc_agent.go:244-293`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L244-L293)）。Client 为每条 `TypeRequest` 启动独立 goroutine 执行，默认超时 `30s`；当 `req.Tool == "agent"` 时，正数 `args.timeout_seconds` 覆盖超时，非正数则取消客户端侧截止时间（[`cmd/client/main.go:646-719`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L646-L719)）。
- **实时进度流**：执行中 Client 以 `TypeProgress` fire-and-forget 上报 `ProgressEvent{RequestID, Tool, Event}`，流写入失败不中断任务（[`internal/protocol/protocol.go:60-101`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L60-L101)、[`cmd/client/main.go:646-719`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L646-L719)）；Manager 按 `RequestId` 投递给 `registryConn.DeliverEvent`（[`internal/manager/grpc_agent.go:173-242`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L173-L242)），由 `/mcp` 的无状态 SSE Streamable HTTP 端点向调用方推送进度通知（[`cmd/manager/main.go:178-195`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L178-L195)）。
- **载荷体积上限**：Client 限制 `AgentResponse.Data` 不超过 `maxAgentResponseBytes = 768 * 1024`（768 KiB），超限时改为返回 `OK: false` 与截断提示（[`cmd/client/main.go:37-51`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L37-L51)、[`cmd/client/main.go:646-719`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L646-L719)）。Manager 对入站 `AgentResponse.Data`、`TypeRunEvent` 与 `TypeRunHeads` 统一施加 `maxAgentPayloadBytes = 1024 * 1024`（1 MiB）上限：响应超限替换为失败响应，事件或水位头超限则记录日志并丢弃（[`internal/manager/agent_helpers.go:10-47`](https://github.com/edynasty/codebridge/blob/main/internal/manager/agent_helpers.go#L10-L47)、[`internal/manager/grpc_agent.go:173-242`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L173-L242)）。

## 工作区声明与工具策略模型

`RegisterRequest` 携带 `Workspaces` 列表和可选的 `ToolPolicy`（[`internal/protocol/protocol.go:8-58`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L8-L58)、[`internal/protocol/protocol.go:60-101`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L60-L101)）：

- **`Workspace` 只读/可写声明**：结构为 `{Name, Path, Writable}`（[`internal/protocol/protocol.go:8-58`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L8-L58)）。`Writable` 仅由本地 Client 配置声明，远程 MCP 调用方不可开启；同时 Manager 在 `sanitizeRegistration` 中强制将 `Workspace.Path` 清空为 `""`，不信任也不对外暴露本地物理路径（[`internal/manager/agent_helpers.go:10-47`](https://github.com/edynasty/codebridge/blob/main/internal/manager/agent_helpers.go#L10-L47)）。
- **`ToolPolicy` 白名单与禁用策略**：包含 `EnabledTools`、`DisabledTools` 与 `CustomTools`（[`internal/protocol/protocol.go:8-58`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L8-L58)），由 Manager 在 `ServerForRequest` 构造每请求 MCP 工具列表时执行过滤（[`internal/manager/tool_policy.go:84-145`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L84-L145)）：
  - `DisabledTools` 优先级高于 `EnabledTools`，命中即隐藏（[`internal/manager/tool_policy.go:12-82`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L12-L82)）。
  - `ToolPolicy == nil` 或 `EnabledTools` 为空时，默认仅暴露 `piCoreTools` 15 个核心工具（即 `builtinToolNames` 17 个工具中排除 `apply_patch` 与 `rollback_patch`）；`EnabledTools` 包含 `"*"` 时开放全部内置工具（[`internal/manager/tool_policy.go:12-82`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L12-L82)）。
  - **多设备策略边界**：虽然 `ServerForRequest` 注释写明“账户下所有设备均禁用时才隐藏”（[`internal/manager/tool_policy.go:84-145`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L84-L145)），但 `toolDisabledForAccount` 的实际循环一旦遇到**任一在线设备**禁用或未启用该工具即返回 `true`，表现为多设备允许集合的交集（账户无在线设备时保留全部 17 个内置工具）（[`internal/manager/tool_policy.go:12-82`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L12-L82)）。
- **`CustomTool` 预设工具**：结构为 `{Name, Description, Tool, Args}`（[`internal/protocol/protocol.go:8-58`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L8-L58)）。Manager 对账户下所有设备的自定义工具取并集，按 `Name` 首次出现去重，并校验 `Name != ""` 且底层 `Tool` 属于 `builtinToolNames`（[`internal/manager/tool_policy.go:84-145`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L84-L145)）。调用执行时先填入预设 `custom.Args`，再以调用方入参覆盖其余键，但 **`device_id` 与 `workspace` 始终锁定为预设值，忽略调用方覆盖**（[`internal/manager/tool_policy.go:147-178`](https://github.com/edynasty/codebridge/blob/main/internal/manager/tool_policy.go#L147-L178)）。

## 断线重连持久化事件同步与增量回放协议

异步长任务的运行事件与同步 `RequestID` 解耦：Client 本地持久化日志为权威存储，Manager 侧 `RunEventBroker` 仅在内存中按 `(account, deviceID, runID)` 维护元数据游标与乱序缓冲（[`internal/protocol/protocol.go:103-136`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L103-L136)、[`internal/manager/run_events.go:11-38`](https://github.com/edynasty/codebridge/blob/main/internal/manager/run_events.go#L11-L38)）：

1. **连接后先订阅再广播水位头**：每次注册成功后，若 `rt.runs != nil`，Client 先调用 `SubscribeEvents("", 256)` 订阅实时事件通道，再经 `sendRunHeads` 枚举最多 `maxRunSyncHeads = 256` 条 `LastSeq > 0` 的本地水位 `{RunID, LastSeq, Status}` 并发送 `TypeRunHeads`；若序列化结果超过 `maxAgentResponseBytes` 则直接报错终止当前会话（[`cmd/client/main.go:595-645`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L595-L645)、[`cmd/client/runtime_events.go:12-65`](https://github.com/edynasty/codebridge/blob/main/cmd/client/runtime_events.go#L12-L65)）。
2. **Manager 计算缺失后缀并锁定回放上界**：收到 `TypeRunHeads` 后，`GRPCAgentServer` 调用 `RunEventBroker.Missing`（[`internal/manager/grpc_agent.go:173-242`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L173-L242)、[`internal/manager/run_events.go:98-135`](https://github.com/edynasty/codebridge/blob/main/internal/manager/run_events.go#L98-L135)），校验 `len(heads) <= 256`、`RunID` 非空且不重复、`LastSeq >= 0`；仅对 `advertised.LastSeq > managerHead` 的运行生成 `RunReplayCursor{RunID, AfterSeq: managerHead, ThroughSeq: advertised.LastSeq}` 并下发 `TypeRunReplay`（全部已同步时不回复）。`ThroughSeq` 锁定对账瞬间的上界，防止进行中的任务追加事件导致回放无限追尾（[`internal/protocol/protocol.go:103-136`](https://github.com/edynasty/codebridge/blob/main/internal/protocol/protocol.go#L103-L136)）。
3. **Client 分批回放与严格断号校验**：Client 收到 `TypeRunReplay` 后异步执行 `replayRunEvents`（[`cmd/client/main.go:595-645`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L595-L645)、[`cmd/client/runtime_events.go:67-115`](https://github.com/edynasty/codebridge/blob/main/cmd/client/runtime_events.go#L67-L115)），校验游标数 `<= 256` 且 `0 <= AfterSeq <= ThroughSeq`，按每批 `runReplayBatchSize = 200` 拉取 `(AfterSeq, ThroughSeq]` 事件逐条以 `TypeRunEvent` 发送。单条事件超过 `maxAgentResponseBytes` 时，`runtimeEventEnvelope` 将 `Payload` 替换为占位文本 `"[runtime event payload omitted: <N> bytes]"` 以维持序号连续（[`cmd/client/runtime_events.go:12-65`](https://github.com/edynasty/codebridge/blob/main/cmd/client/runtime_events.go#L12-L65)）；若拉取为空或出现 `ev.Seq != next+1` 断号，立即报错中止回放（[`cmd/client/runtime_events.go:67-115`](https://github.com/edynasty/codebridge/blob/main/cmd/client/runtime_events.go#L67-L115)）。
4. **Manager 幂等接收与乱序重组**：实时事件与回放事件统一进入 `RunEventBroker.Accept`（[`internal/manager/grpc_agent.go:173-242`](https://github.com/edynasty/codebridge/blob/main/internal/manager/grpc_agent.go#L173-L242)、[`internal/manager/run_events.go:40-96`](https://github.com/edynasty/codebridge/blob/main/internal/manager/run_events.go#L40-L96)）：校验 `account`、`deviceID`、`RunID`、`Kind` 非空且 `Seq > 0`；重复事件（`Seq <= head` 或已在 `pending`）静默忽略；`Seq == head+1` 时推进连续 `head` 并级联排空 `pending` 中相邻后续序号；超前乱序事件暂存于 `pending`，上限 `maxPendingRunEvents = 512`，超出则返回间隙过大错误（[`internal/manager/run_events.go:11-38`](https://github.com/edynasty/codebridge/blob/main/internal/manager/run_events.go#L11-L38)、[`internal/manager/run_events.go:40-96`](https://github.com/edynasty/codebridge/blob/main/internal/manager/run_events.go#L40-L96)）。

## 稳定性保障与主要调用方

- **兼容性与演进约束**：
  - `AgentServiceServer` 必须值嵌入 `pb.UnimplementedAgentServiceServer`；`RegisterAgentServiceServer` 在注册阶段通过 `testEmbeddedByValue()` 校验非指针嵌入，保障方法演进时的前向兼容（[`internal/pb/codebridge_grpc.pb.go:77-131`](https://github.com/edynasty/codebridge/blob/main/internal/pb/codebridge_grpc.pb.go#L77-L131)）。
  - 新增控制面事件可在不改动 `AgentService.Connect` Protobuf 签名的前提下扩展 `protocol.go` 的 `Type*` 常量及 JSON 结构，但需同时遵守 `maxAgentResponseBytes`（768 KiB）与 `maxAgentPayloadBytes`（1 MiB）载荷上限以及未知 `Type` 的忽略语义。
  - 修改 `RegisterRequest`、`Workspace`、`ToolPolicy`、`CustomTool` 等既有字段时，应同步检查 `codebridge.proto`（声明镜像）与 `protocol.go`（实际 JSON 线缆契约）。
- **主要调用方**：
  - 服务端：`legacy-v1-stack` 中的 `GRPCAgentServer`、`ServeGRPC`、`ToolService` 与 `RunEventBroker`，由 [`cmd/manager/main.go:178-195`](https://github.com/edynasty/codebridge/blob/main/cmd/manager/main.go#L178-L195) 装配启动。
  - 客户端：`legacy-v1-stack` 中的 `runGRPCSession`（[`cmd/client/main.go:509-574`](https://github.com/edynasty/codebridge/blob/main/cmd/client/main.go#L509-L574)）与 [`cmd/client/runtime_events.go:12-65`](https://github.com/edynasty/codebridge/blob/main/cmd/client/runtime_events.go#L12-L65)，负责建立 `pb.NewAgentServiceClient` 流并对接 `runtime-and-agents` 所属 `agentops.RunManager` 的本地持久化事件流。
