# 03 · 事务层、响应码与事件接收

> 分类：控制面 / 事务与事件（transaction & event）
> 依据：ISO 15740 / MTP 公开规范；只读规格报告（事务层、包类型、响应码/事件码）；A7C 2.03 实机抓包；第三方 α6700 实现的串行 actor 与错误预算经验
> 核实状态：事务模型与标准响应码为 A+B 级；迟到 tid 处理、错误预算为自主/第三方工程结论
> 索引：[INDEX.md](../INDEX.md) · [CODE_MAP.md](../CODE_MAP.md)

<a id="transaction-model"></a>
## 1. 事务模型

- 客户端同一时刻只允许**一个在途事务**（相机侧串行处理）；事务按顺序排队执行。
- `TransactionID`（`tid`）从 `0` 或 `1` 开始自增，每个事务完成或失败后递增（**A7C 实测 fixture 中首个 SDIO 事务 tid=1**）。
- 请求包 `OperationRequest (type=6)`：`u32 dataPhase + u16 opCode + u32 tid + u32[N] params`。
- 响应包 `OperationResponse (type=7)`：`u16 responseCode + u32 tid + u32[0..5] params`。
- 必须校验响应的 `tid`；错配按 `InvalidTransactionID (0x2004)` 处理。
- `dataPhase`（枚举 3 项）：`0 Unknown` / `1 NoDataOrDataIn` / `2 DataOut`。

**工程结论（自主，参考项目无直接依据）**：一个事务超时/取消后，相机可能随后补发该事务的迟到数据帧；引擎应**忽略 `tid < 当前 tid` 的迟到帧**，否则会连锁触发 tid 失配雪崩。第三方 α6700 实现以单线程 actor + 串行队列规避重入，未记载显式「忽略旧 tid」逻辑。

<a id="transaction-phases"></a>
## 2. 三种数据相位

### 2.1 NoData / DataIn（dataPhase = 0 或 1）

```
C→H OperationRequest(dataPhase=1, op, tid, params)
H→C StartData(tid, totalDataLength)      （可选；无数据时直接到 OperationResponse）
H→C Data(tid, chunk)*
H→C EndData(tid, lastChunk)
H→C OperationResponse(0x2001 OK, tid)
```

- 收到 `StartData` 后记录 `totalDataLength`，循环接收 `Data` / `EndData`，累计字节数用于进度回调。
- `Data` / `EndData` 载荷 = `u32 tid + bytes`；总数据长度应等于 `StartData.totalDataLength`，不一致按 `IncompleteTransfer (0x2007)` 处理。
- 未收到 `StartData` 而直接收到 `OperationResponse`：`0x2001 OK` 为成功，其余为失败。
- `EndData` 后仍要等 `OperationResponse` 作为事务终态。

### 2.2 DataOut（dataPhase = 2）

```
C→H OperationRequest(dataPhase=2, op, tid, params)
C→H StartData(tid, totalDataLength)
C→H EndData(tid, 全部数据)
H→C OperationResponse(tid)
```

- 官方 App 对 DataOut 采用**单条 `EndData` 承载全部数据**（不再分 `Data` 包）；大载荷是否始终被相机接受**待实测**（`0x9205` 写属性、`0x9207` 控制、设置文件回传）。
- DataOut 事务只等待 `OperationResponse`。

### 2.3 Cancel（type=11）

- 包类型已定义，未观察到实际使用；事务取消以超时或断开重连为主。

<a id="transaction-responses"></a>
## 3. 响应码

### 3.1 标准 PTP（0x2000 段，常用项）

| 码 | 名称 | 码 | 名称 |
|---|---|---|---|
| `0x2001` | OK | `0x200C` | StoreFull |
| `0x2002` | GeneralError | `0x200D` | ObjectWriteProtected |
| `0x2003` | SessionNotOpen | `0x200E` | StoreReadOnly |
| `0x2004` | InvalidTransactionID | `0x2010` | NoThumbnailPresent |
| `0x2005` | OperationNotSupported | `0x2017` | DeviceBusy（也用于超时映射） |
| `0x2006` | ParameterNotSupported | `0x201D` | InvalidParameter |
| `0x2007` | IncompleteTransfer | `0x201F` | TransactionCanceled |
| `0x2008` | InvalidStorageID | `0x200F` | AccessDenied |
| `0x2009` | InvalidObjectHandle | `0x2019` | DeviceBusy（另一数值口径） |
| `0x200A` | DevicePropNotSupported | `0x201C` | InvalidValue |
| `0x200B` | InvalidObjectFormatCode | `0xA803` | InvalidObjectPropValue |

> 完整 37 项响应码见 [appendix-codes.md](appendix-codes.md) §4。不同来源对 `0x2017`/`0x2019` 的 DeviceBusy 命名存在口径差异，实现按数值优先、名称作提示。

### 3.2 Sony 私有响应码

| 码 | 含义 | 处理 |
|---|---|---|
| `0xA101` | SDIO 连接阶段顺序不满足 | 检查 `0x9202` 与三阶段顺序（[02](02-handshake-and-session.md) §4.2） |
| `0xA102` | 可重试 | 递增延迟 `n × 1000 ms` |
| `0xA103` | 语义待实测 | 记录诊断，不猜测 |

<a id="transaction-timeout"></a>
## 4. 超时与重试

| 项 | 值 / 规则 |
|---|---|
| 事务超时 | 30000 ms；超时按失败处理，对外映射 `DeviceBusy (0x2017)` |
| 超时后是否断开 | `OpenSession` / `CloseSession` / `SDIO_Connect` 之外的事务超时，主动终止会话并重连，避免状态机悬挂 |
| 事务取消 | `0x201F` → 终止并重开握手 |
| 重试 | 仅对幂等/探测类事务重试；写属性、按键等控制类**不自动重试**（避免重复触发快门/录像） |
| 错误预算（C 级，α6700） | `MAX_CONSECUTIVE_ERRORS=15`、`MAX_TRANSPORT_ERRORS=2`；取景帧 `withTimeout 5s`；空闲属性同步 3500 ms |

<a id="transaction-events"></a>
## 5. 事件通道与事件码

- 仅事件通道接收 `Event (type=8)`：`u16 eventCode + u32 transactionId + u32[0..3] params`。
- 事件**不是**事务响应，可与任意在途事务交错到达，必须在独立读循环解析投递，不能阻塞命令通道。
- 事件通道读循环只处理 `Event`；`ProbeRequest` 要回 `ProbeResponse`，`ProbeResponse` 用于保活确认。
- A7C 2.03 主动事件（如初始化阶段的 `0xC203`）`transactionId=0xFFFFFFFF`、`params=[0]`。

### 5.1 事件 → 客户端动作

| 码 | 名称 | 客户端动作 |
|---|---|---|
| `0x4004` / `0x4005` | StoreAdded / StoreRemoved | 刷新存储列表 |
| `0x4006` | DevicePropChanged（标准） | 触发属性刷新（C 级实现使用） |
| `0x4008` | DeviceInfoChanged | 重读 `GetDeviceInfo` |
| `0x400D` | CaptureComplete | 定义存在，官方未注册监听；实际靠属性变化感知 |
| `0xC203` | SDIE_ObjectPropChanged | 发 `SDIO_GetAllExtDevicePropInfo [1]` 增量刷新 |
| `0xC204` | SDIE_Caution | `SDIO_GetCautionInfo [params[1]]` 取文案 |
| `0xC207` | SDIE_FocalMarkerInfoChanged | `SDIO_GetFocalMarkerInfo` |
| `0xC209` / `0xC20A` | 设置文件读取结果 | 结果码映射 `1→-1, 2→0, 3→1, 4→2, 5→3` |
| `0xC20D` | SDIE_ContentsTransferEvent | 内容传送模式切换完成 |
| `0xC20F` | SDIE_DisplayListChangedEvent | `SDIO_GetDisplayStringList`（需 `0x9215` 支持） |

完整 26 项事件码见 [appendix-codes.md](appendix-codes.md) §5。高频刷新的属性事件应按 UI 可见项节流（A7C Wi-Fi 带宽有限）。

<a id="transaction-concurrency"></a>
## 6. 并发模型（工程经验）

- 相机只有 1 个 PTP 会话槽位 → 客户端用**单线程 actor / 串行事务队列**，取景轮询、按键、属性写全部入队串行；对 UI 暴露「暂停轮询后独占执行」的能力（用于拍摄等敏感序列）。
- 事件驱动的属性刷新可把空闲轮询降到 3.5 s（见 [07](07-liveview.md) §5、[09](09-connection-layer.md) §7），但**事件驱动的刷新与周期轮询要共用同一队列**，不能并发开第二条命令通道。
