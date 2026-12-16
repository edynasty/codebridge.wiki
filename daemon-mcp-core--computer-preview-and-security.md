# 桌面控制、WebRTC 预览与安全守卫

> 描述 codebridged 中桌面控制编排（Computer Broker 与 MCP 工具）、基于 Pion WebRTC 的实时桌面预览与 ICE/TURN 凭证签发、macOS TCC 被动守卫、受信任执行策略与项目根授权，以及 Keychain/内存密钥存储机制；修改桌面控制协议、预览信令、权限隔离或凭据存储前需阅读本条目。

## 职责与架构边界

本子模块位于 `internal/daemon` 内，承担四项边界职责：

1. **Computer Broker 与 MCP 桌面工具**：管理 `cmp_` 桌面会话标识、持久化 `ComputerSession` 投影与审计日志，将模型侧 MCP 调用编排为发往 `CodeBridge.app` 的有界 Host IPC 请求，并把 App 仲裁器的拒绝原因映射为稳定错误分类。
2. **WebRTC 实时预览传输**：通过 Pion WebRTC 承载 H.264 视频推流与 `"control"` DataChannel 事件转发，以及短时 Capability/TURN 凭证管理。
3. **运行期安全守卫与受信任执行**：执行 `DAEMON_COMPUTER_TCC_MUST_BE_NONE` 被动权限检查、持久 Desktop Access 授权锁，以及面向文件/Shell/Agent/Browser 的 Trusted Execution 策略与项目根校验。
4. **密钥存储端口（`SecretStore`）**：作为单点密钥权威，通过无弹窗的 macOS Login File Keychain 保存浏览器凭据，密文仅在短期内存中停留并尽力覆零。

Daemon 本身不采集像素、不校验焦点或受保护界面、也不直接注入输入；上述能力全部归属 `macos-desktop-app` 端引擎与仲裁器，双方仅通过签名校验后的 Host IPC 通道通信（参见 `host-ipc-protocol`）。

```mermaid
flowchart LR
    MCP["MCP 工具面 (computer_* / preview_view)"]
    Widget["预览 Widget (preview_signal / handoff / stop)"]
    Guard["TCC 边界守卫 (GuardUnsafe / cb_daemon_passive_tcc)"]
    Trust["Desktop Access 锁 (lockNativeComputerGrant)"]
    Broker["Computer Broker (start / observe / act / stop)"]
    Preview["previewBroker (Pion H.264 + control DataChannel)"]
    ICE["previewICEConfig (TURN REST HMAC-SHA1)"]
    IPC["engineConn (RoleApp + 签名校验 + CapComputer)"]
    App["CodeBridge.app 引擎与仲裁器"]
    TE["Trusted Execution (apply / revoke / allows)"]
    Store["持久化 Store (Session / Policy / Grant)"]
    Secret["SecretStore (keychainSecretStore)"]
    KC["macOS Login File Keychain (UISkip)"]

    MCP --> Guard
    MCP --> Preview
    Widget --> Preview
    Guard --> Trust
    Trust --> Broker
    Trust --> Preview
    ICE --> Preview
    Broker --> IPC
    Preview --> IPC
    IPC --> App
    Broker --> Store
    TE --> Store
    TE -. 紧急吊销级联关闭 .-> Trust
    Secret --> KC
```

## Computer Broker 与 MCP 桌面工具

### 宿主连接与持久桌面授权

- **单一受信任引擎连接**：`engineConn` 仅返回当前负责 `computer.state` 上报、角色为 `hostipc.RoleApp`、通过代码签名验证（`conn.SignatureVerified()`）且具备 `hostipc.CapComputer` 能力的连接；断连按 fail-closed 挂起持久投影（[`internal/daemon/computerbroker.go:83-134`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L83-L134)）。
- **持锁鉴权防撤销竞态**：每次桌面操作入口均经 `computerAuthorization` 依次检查 TCC 守卫、持久 Store 与引擎连接，再调用 `lockNativeComputerGrant` 获取 `d.nativeComputer.mu` 互斥锁，按 `(CallerClass, principalID)` 校验有效的 `NativeComputerGrant` 及其 `CanObserve`/`CanInput`/`Displays` 作用域；该锁在整个 Host IPC 请求期间保持不释放，确保撤销必须等待在途请求完成（[`internal/daemon/computerbroker.go:83-134`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L83-L134)、[`internal/daemon/nativecomputertrust.go:190-213`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativecomputertrust.go#L190-L213)）。
- **Desktop Access 授权与吊销**：`createNativeComputerTrust` 要求显式 `ConfirmAccess`（输入控制另需 `ConfirmInput`），规范化 `Displays`（最多 32 项，默认 `*`）与 `AppSelectors`（最多 64 项，默认 `*`），同一主体仅允许一条存活授权；`revokeNativeComputerTrust` 校验 `ncg_` 前缀、递增 `generation`，并遍历 `stopComputer` 关闭该 `CallerClass` 下全部活跃会话（[`internal/daemon/nativecomputertrust.go:104-167`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/nativecomputertrust.go#L104-L167)）。临时 MCP 审批和 Trusted Execution 策略均不授予桌面访问权限。

### 会话编排、帧观察与动作派发

- **会话启动（`startComputerSession`）**：校验 `session_id`/`idempotency_key`、父会话归属（`ownedPrincipalSession(..., true)`）与桌面授权，经 `effectiveComputerSelectors` 收敛应用白名单；若启用 `input` 则签发 60 秒输入租约（`computerLeaseDuration`）。先在 Store 创建 `cmp_` 持久记录，再调用 `MethodComputerOpenSession`；若请求失败或被取消，立即在 5 秒独立上下文中补发 `MethodComputerCloseSession` 并关闭持久记录，避免 App 侧遗留孤儿会话（[`internal/daemon/computerbroker.go:233-303`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L233-L303)）。
- **帧观察与状态对账栅栏（`observeComputer`）**：发送 `MethodComputerObserve` 获取帧结果与图像附件，强制校验附件 ID 匹配、MIME 仅为 `image/png` 或 `image/jpeg`、宽高不超过 2048（`computerMaxImageDimension`）且字节数在 `(0, 4 MiB]`（`computerMaxImageBytes`）内。返回给调用方之前，必须经 `waitForObservedSessionState`（5 秒超时 `computerStateAckTimeout`）确认持久投影的 `ControllerEpoch`、`GeometryGeneration` 与 `ArbiterInstance` 与帧权威戳一致（只读观察不解除既有 `HumanHold`），随后仅将元数据写入 `computer.observed` 日志，绝不落盘像素（[`internal/daemon/computerbroker.go:307-362`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L307-L362)、[`internal/daemon/computerbroker.go:366-423`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L366-L423)）。
- **动作批派发与自动夺控（`actComputer`）**：`computerActionKindAllowed` 将动作限制为 `move`、`click`、`double_click`、`drag`、`scroll`、`type`、`keypress`、`wait` 8 种；若批次含非 `wait` 动作且持久状态中 `ControllerKind != "agent"`，Broker 自动调用 `acquireAgentControl` 携同一 `frame_id` 发起 `op: "acquire_agent"`（模型路径永不调用 `resume_agent`）。转发 `MethodComputerAct`（`observeAfter=true` 时带附件拉取新帧）并记录 `computer.action` 元数据后，经 `awaitControllerProjection` 尽力等待状态投影收敛（[`internal/daemon/computerbroker.go:30-75`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L30-L75)、[`internal/daemon/computerbroker.go:427-506`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L427-L506)、[`internal/daemon/computerbroker.go:524-585`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L524-L585)）。
- **查询、停止与错误映射**：`statusComputer` 校验子会话与父会话归属（支持查看历史/挂起/终态会话）；`stopComputer` 先尽力通知引擎关闭再更新持久终态。所有引擎请求统一受 20 秒 `computerRequestTimeout` 限制，由 `mapEngineRequestError` 与 `mapEngineCategory` 归一化为 `unavailable`、`permission_denied`、`unsupported` 或 `invalid_state`（[`internal/daemon/computerbroker.go:524-585`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L524-L585)、[`internal/daemon/computerbroker.go:641-687`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/computerbroker.go#L641-L687)）。

### MCP 工具注册与多模态拼装

`registerComputerTools` 仅在持久 Store 已接线时注册全部工具，避免暴露空壳入口（[`internal/daemon/mcpcomputertools.go:159-208`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpcomputertools.go#L159-L208)）：

- **常规工具**：`computer_displays`（只读列举显示器与逻辑几何）、`computer_start`（缺省目标 `main`）、`computer_status`（结合内存 `suspensions` 原因给出 `local_human_resume_required`、`remote_widget_takeover_or_resume` 等 `recovery` 建议）、`computer_stop`（[`internal/daemon/mcpcomputertools.go:270-348`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpcomputertools.go#L270-L348)、[`internal/daemon/mcpcomputertools.go:396-453`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpcomputertools.go#L396-L453)）。
- **多模态输出约束**：`computer_observe` 与 `computer_action` 通过 `addMultimodalTool` 刻意清空 `StructuredContent` 并省略 `outputSchema`，将 JSON 元数据文本与 `mcp.ImageContent` 作为兄弟内容块返回，防止模型适配器优先读取结构化内容而隐藏图像；失败时 `toolErrorResult` 返回 `IsError=true` 与错误分类供模型自纠（[`internal/daemon/mcpcomputertools.go:159-208`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpcomputertools.go#L159-L208)、[`internal/daemon/mcpcomputertools.go:350-394`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpcomputertools.go#L350-L394)）。

## Pion WebRTC 实时桌面预览与 ICE/TURN 管理

### Widget 资源与工具可见性隔离

`registerPreviewTools` 注册内嵌资源 `ui://codebridge/live-desktop-v1.html`（MIME `text/html;profile=mcp-app`），CSP 的 `connectDomains` 与 `resourceDomains` 均置空，强制所有交互经 MCP Bridge 完成。模型可调用 `preview_view`（`CallerRemoteAI` 附加模板元数据），而敏感的 `preview_capability`、流元信息与 `preview_ice` 仅放入结果 `_meta`。`preview_handoff`、`preview_signal`、`preview_status`、`preview_stop` 均设置 `visibility: ["app"]` 与 `openai/widgetAccessible: true`，仅供前端 Widget 调用，且 `preview_status` 绝不输出 SDP、地址或密钥（[`internal/daemon/mcpcomputertools.go:470-528`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpcomputertools.go#L470-L528)、[`internal/daemon/mcpcomputertools.go:529-590`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/mcpcomputertools.go#L529-L590)）。

### Capability 令牌、并发预占与超时清理

- **令牌签发与容量控制**：`mintPreviewCapability` 生成 32 字节随机十六进制原始令牌（ID 为 `pv_` 加前 8 字节十六进制），服务端仅保存 SHA-256 摘要 `capHash`。`startPreview` 先核验会话归属与 `computerAuthorization`（`control=true` 要求会话 `CanInput` 且校验 `verbComputerInput`），通过 `b.ice.mint` 签发短时 ICE 凭证，并在请求引擎 `MethodComputerPreviewStart` **之前**于 `b.sessions` 预占槽位（上限 `previewMaxSessions=4`）。引擎失败时仅对传输不确定错误（`unavailable`）补发停止指令，显式拒绝不会误停已有预览流（[`internal/daemon/previewbroker.go:39-106`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L39-L106)、[`internal/daemon/previewbroker.go:143-220`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L143-L220)）。
- **鉴权绑定与动态续期**：初始引导令牌有效期为 10 分钟（`previewCapabilityTTL`），后台 `watchExpiry` 协程监听到期或关闭信号；`authorize` 通过 `capHash` 匹配会话、验证未过期/未停止，首次绑定并后续强校验 `nonce`（[`internal/daemon/previewbroker.go:240-311`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L240-L311)）。

### TURN/ICE 配置加载与 HMAC 凭证

`loadPreviewICEConfig` 对运维配置文件执行严格安全加载：要求绝对路径，先 `os.Lstat` 再通过 `readPrivatePreviewICEConfig` 调用平台抽象 `openPrivateFileNoFollow` 与 `checkPrivateFileModePerm`（Unix 下以 `O_RDONLY|O_NOFOLLOW|O_NONBLOCK|O_CLOEXEC` 打开并要求组/其他用户权限位 `Perm()&0077 == 0`，[`internal/daemon/platform_unix.go:49-59`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/platform_unix.go#L49-L59)；Windows 下经 `os.Lstat` 校验非符号链接常规文件后 `os.Open` 并跳过 POSIX 权限位检查，[`internal/daemon/platform_windows.go:50-63`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/platform_windows.go#L50-L63)），校验 `os.SameFile`、常规文件及大小不超过 64 KiB，并使用 `DisallowUnknownFields` 反序列化（[`internal/daemon/previewice.go:51-117`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewice.go#L51-L117)）。配置约束最多 8 组服务器、协议仅限 `stun:`/`stuns:`/`turn:`/`turns:`；`turnRest` 共享密钥须 16–4096 字节、TTL 限制 60–600 秒（默认 300 秒），且 `iceTransportPolicy="relay"` 时必须存在可用 TURN 配置（[`internal/daemon/previewice.go:118-173`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewice.go#L118-L173)）。`previewICEConfig.mint` 按 coturn TURN REST 协议用长期 `SharedSecret` 计算 `<expiry>:<prefix>-<rand>` 的 HMAC-SHA1 Base64 密码，长期密钥永不离开 Daemon 进程（[`internal/daemon/previewice.go:186-234`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewice.go#L186-L234)）。

### 信令交换、帧泵、控制通道与断链保护

- **单次 Offer 信令（`signalPreview`）**：限制 SDP 不超过 64 KiB 并通过 `session.used` 阻止同令牌重放 Offer。`newPreviewPeerConnection` 构造仅注册 H.264（PT 117、`profile-level-id=4d001f`、`nack`/`pli`/`fir`）与默认拦截器的 Pion `PeerConnection`，挂载 `TrackLocalStaticSample`，通过 `OnDataChannel` 接收 Widget 发起的 `"control"` 通道并拒绝其他标签（[`internal/daemon/previewbroker.go:39-106`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L39-L106)、[`internal/daemon/previewbroker.go:315-391`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L315-L391)）。完成 Answer 创建与本地设置后，阻塞等待 `webrtc.GatheringCompletePromise`（15 秒超时 `previewGatherTimeout`）收集完整 ICE 候选，经 `previewCandidateCounts` 统计 relay/udp/tcp 数量，成功后将 `linked=true` 且到期时间延至 30 分钟（`previewSessionTTL`）（[`internal/daemon/previewbroker.go:396-445`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L396-L445)）。
- **视频帧泵与控制事件转发**：连接进入 `Connected` 后由 `startFramePump` 以 200ms 轮询（`previewFramePollMS`）调用 `MethodComputerPreviewFrame` 拉取 App 编码帧附件写入 H.264 视频轨，并记录帧数、字节数、FPS 与采集状态（[`internal/daemon/previewbroker.go:561-639`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L561-L639)）。`"control"` 通道消息经 `forwardControlEvent` 校验操作白名单（`pause`/`takeover`/`resume_agent`/`stop`/`input`/`link_lost`），拦截只读预览的操控指令与非法动作类型，重新核验会话归属与 `computerAuthorization` 后转发 `MethodComputerPreviewEvent`；收到 `stop` 后关闭预览（[`internal/daemon/previewbroker.go:501-558`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L501-L558)）。
- **只读预览接管与断链安全语义**：`handoffPreview` 仅允许同 `CallerClass` 移交 `control=false` 的预览（带控制权预览直接返回 `preview_handoff_control_forbidden`），先撤销旧令牌并关闭旧 Peer/流，再调用 `startPreview(..., false)` 重新鉴权并签发新令牌（[`internal/daemon/previewbroker.go:452-483`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L452-L483)）。当 PeerConnection 转为 `Failed`/`Disconnected`/`Closed` 时，`linkLost` 停止帧泵，向引擎发送 `op="link_lost"`（按不变式将控制权置为 `none`，绝不切回 `agent`）与 `MethodComputerPreviewStop`，并释放 Peer 与会话记录（[`internal/daemon/previewbroker.go:642-709`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/previewbroker.go#L642-L709)）。

## macOS TCC 权限被动探测与边界守卫

`guard.go` 强制执行 `DAEMON_COMPUTER_TCC_MUST_BE_NONE` 不变式：Daemon 进程自身不得持有屏幕录制、辅助功能或输入监控权限。`computerTCCGuard` 缓存启动/健康检查结果，而 `ComputerTCCBoundaryCheck` 与 `GuardUnsafe` 在运行边界（Run 创建、harness 启动、ComputerSession 建立等）执行实时被动评估（仅单元测试可设 `guardAllowForTests` 跳过）；只要 `Screen`、`AXTrusted` 或 `Listen` 任一为 true，即置 `Safe=false` 并填写 `host_permission_conflict`，驱动所有桌面控制入口 fail-closed 拒绝（[`internal/daemon/guard.go:15-59`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/guard.go#L15-L59)）。

底层探测由 `passiveComputerTCCStatus` 经 cgo 调用 `cb_daemon_passive_tcc` 完成，仅使用无弹窗状态 API：`CGPreflightScreenCaptureAccess()`、`AXIsProcessTrusted()`、`CGPreflightListenEventAccess()` 及 `IsSecureEventInputEnabled()`，严禁调用任何会拉起系统授权弹窗的 Request API（[`internal/daemon/permissions_darwin.go:24-70`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/permissions_darwin.go#L24-L70)、[`internal/daemon/permissions_darwin.m:157-205`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/permissions_darwin.m#L157-L205)）。同文件中的 `runDaemonPermissionProbe` / `cb_daemon_permissions` 则用于独立诊断探针，支持带 5 秒超时的 `daemon-files-folders` 目录可读性探测及屏幕/辅助功能/只听不注入事件流诊断。

## 受信任执行策略与项目根授权

- **主体与项目根校验**：`ownedPrincipalSession` 与 `sessionPrincipal` 将调用严格绑定到 `(CallerClass, PrincipalID)`，校验父会话状态与所属项目 `ProjectActive`；`trustedProjectRoots` 要求至少存在一个活跃项目，对每个根目录执行 `filepath.EvalSymlinks`（拒绝符号链接偏差）、`os.Stat` 目录检查，若策略请求 `workspace_write` 则强制根目录标记 `Writable`，去重排序后返回授权根列表（[`internal/daemon/trustedexecution.go:82-152`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/trustedexecution.go#L82-L152)、[`internal/daemon/trustedexecution.go:392-423`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/trustedexecution.go#L392-L423)）。
- **原子替换策略（`applyTrustedExecution`）**：强制要求 `confirm_trusted_execution=true`；规范化 `BrowserSites` 并校验所选命名浏览器 Profile 处于 `ready`；接受但刻意忽略兼容字段 `LegacyComputerObserve`/`LegacyComputerInput`，保持持久化策略的桌面位恒为 false。当 `FileAccess != "none"` 时自动派生 `NativeFileGrant`（`read`/`list`，`workspace_write` 追加 `write`/`edit`）和可选 `NativeShellGrant`（`Scope="project"`）。落库前先调用 `d.nativeShell.stopActive(false)` 停掉全部在跑 Shell 子进程，并在 `d.nativeFiles.mu` 锁保护下调用 `store.ReplaceTrustedExecutionAuthority`，随后递增 `nativeFiles.generation` 与 `nativeShell.generation`（[`internal/daemon/trustedexecution.go:154-233`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/trustedexecution.go#L154-L233)）。
- **紧急吊销与细粒度准入**：`revokeTrustedExecution` 同样先停 Shell、吊销持久化策略并推进代数，随后按 `(CallerClass, PrincipalID)` 精确取消所有活跃 Agent Run、关闭关联 Browser Session，并级联吊销存活的 `NativeComputerGrant`（[`internal/daemon/trustedexecution.go:235-303`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/trustedexecution.go#L235-L303)）。运行期 `trustedAgentAllows`（禁止 `interactive` 模式与非空 `Role`，校验项目/Provider/Model/Autonomy/超时/并发上限，非 `read-only` 需 `workspace_write`）与 `trustedBrowserAllows`（校验模式/项目/临时或命名 Profile/站点白名单）执行具体放行判定（[`internal/daemon/trustedexecution.go:305-370`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/trustedexecution.go#L305-L370)）。

## Keychain 与内存密钥安全存储

- **抽象端口与内存清零**：`SecretStore` 定义 `Write`（幂等创建/更新）、`Read`、`Delete`（缺项幂等成功）、`List`（用于孤儿清扫）与 `PurgeForeignNamespaces`，所有方法均不得拉起 OS 交互弹窗，异常仅返回不含密文或系统内部文本的哨兵错误 `ErrSecretUnavailable` / `ErrSecretNotFound`；短期内存载体 `SecretMaterial.Clear()` 在使用后尽力将 `Username`/`Password` 字节切片覆零（[`internal/daemon/secretstore.go:35-88`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/secretstore.go#L35-L88)）。
- **macOS Keychain 生产后端（`keychainSecretStore`）**：在 Login File Keychain 中以 Generic Password 存盘，Service 命名空间绑定存储实例 ID `com.codebridge.codebridged.credentials.v1.<install_id>`，Account 为不透明凭证引用 `ref`，JSON 载荷上限 `16 KiB`（`List` 上限 `64 KiB`）。构造时通过 `sync.Once` 调用 `SecKeychainSetUserInteractionAllowed(false)` 做进程级兜底，且每次查询均强制附加 `kSecAttrSynchronizable=false`（禁止跨设备同步）和 `kSecUseAuthenticationUI=kSecUseAuthenticationUISkip`（[`internal/daemon/keychain_darwin.go:38-93`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/keychain_darwin.go#L38-L93)、[`internal/daemon/keychain_darwin.go:239-313`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/keychain_darwin.go#L239-L313)）。`Write`/`Read` 返回前覆零临时缓冲区，畸形 JSON 拒绝信任并报 `ErrSecretUnavailable`；`PurgeForeignNamespaces` 仅用于显式恢复维护，按属性删除非当前 `install_id` 的命名空间条目而不读取密文（[`internal/daemon/keychain_darwin.go:315-391`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/keychain_darwin.go#L315-L391)）。
- **非 macOS 与测试实现**：非 darwin 或无 cgo 构建自动选用 `keychain_other.go` 桩实现，全部操作 fail-closed 返回 `ErrSecretUnavailable`（[`internal/daemon/keychain_other.go:12-32`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/keychain_other.go#L12-L32)）；`memorySecretStore` 提供互斥保护、读写计数（`countReads` 用于证明“先鉴权再读密钥”）与故障注入钩子，仅限测试使用，代码中明确禁止在生产配置中替代 Keychain（[`internal/daemon/secretstore.go:95-170`](https://github.com/edynasty/codebridge/blob/main/internal/daemon/secretstore.go#L95-L170)）。

## 关键不变式与修改注意事项

- **禁止拓宽桌面授权边界**：不要通过 Trusted Execution 或临时审批隐式放行桌面操作；修改桌面调用路径时务必保持 `computerAuthorization` 的释放函数延迟到 Host IPC 返回之后。
- **禁止静默交回 Agent 控制权**：预览断链（`linkLost`）必须把控制权降至 `none`；模型侧路径不得触发 `resume_agent` 越过本地 `HumanHold`。
- **保持 `_meta` 与多模态隔离**：`preview_capability`、`preview_ice`、`preview_answer` 只可放进工具结果 `_meta`；`computer_observe` 与 `computer_action` 必须继续通过 `addMultimodalTool` 剥离 `StructuredContent`。
- **严格遵守无弹窗原则**：新增 macOS TCC 检查或 Keychain 查询时，必须仅使用被动/跳过认证 UI 的 API，防止 LaunchAgent 后台触发阻塞弹窗。
