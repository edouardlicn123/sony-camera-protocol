# 02 · 握手与会话初始化

> 分类：控制面 / 会话建立（handshake & session）
> 依据：ISO 15740（PTP/IP）公开规范；只读规格报告（握手时序、包类型、三阶段初始化）；A7C 2.03 实机抓包与用户本机验证；第三方 α6700 实现手册（单会话与协议版本差异）
> 核实状态：包格式与三阶段顺序为 A+B 级；2.03 免配对为 A 级；α6700 的 SSH/协议版本差异为 C 级
> 索引：[INDEX.md](../INDEX.md) · [CODE_MAP.md](../CODE_MAP.md)

<a id="handshake-timing"></a>
## 1. 完整建立时序

```
客户端                                                  相机 192.168.122.1:15740
  |-- TCP #1 命令通道 -------------------------------------->|
  |-- InitCommandRequest (type=1) ------------------------>|
  |    GUID(16B) + UTF-16LE 名称 + u16 0x0000 + u32 0x00010000
  |<-- InitCommandAck (type=2) -----------------------------|
  |    u32 connectionNumber + GUID(16B) + 名称 + u32 版本
  |                                                        |
  |-- TCP #2 事件通道 -------------------------------------->|
  |-- InitEventRequest (type=3): u32 connectionNumber ----->|
  |<-- InitEventAck (type=4) --------------------------------|
  |                                                        |
  |<-> ProbeRequest (13) / ProbeResponse (14) - - - - - - - |  双向保活
  |-- OpenSession [1] 或 SDIO_OpenSession [1, functionMode] |
  |-- SDIO_Connect [1,0,0] -------------------------------->|
  |-- SDIO_Connect [2,0,0] -------------------------------->|
  |-- SDIO_GetExtDeviceInfo [300] ------------------------->|
  |<-- DataIn：支持的属性码[] + 控制码[] -------------------|
  |-- SDIO_Connect [3,0,0] -------------------------------->|
  |== 初始化完成；此后可 GetDeviceInfo(0x1001) / 0x9209 [0] ==|
```

- 两条 TCP 是**同一会话**，靠 `connectionNumber` 配对；事件通道未建立时相机发出的事件会丢失。
- 命令连接失败重试最多 3 次、间隔 1 s；初始化连续失败超过 7 次放弃并上报可读错误。
- 相机侧 PTP/IP **同时只允许一个活动会话**：第二个客户端发起 Init 会收到 `InitFail (type=5)`。第三方实现因此用单线程 actor 独占 PTP 槽位并按优先级排队（C 级，α6700 实测）。

<a id="handshake-packets"></a>
## 2. 握手包细节

| 包 | 类型值 | 载荷（包头之后，LE） |
|---|---|---|
| InitCommandRequest | 1 | `GUID(16B)` + UTF-16LE FriendlyName + `u16 0x0000` + `u32 协议版本` |
| InitCommandAck | 2 | `u32 connectionNumber` + `GUID(16B)` + UTF-16LE 相机名 + `u32 版本` |
| InitEventRequest | 3 | `u32 connectionNumber` |
| InitEventAck | 4 | 空（8 字节包） |
| InitFail | 5 | `u32 reason` |

- **GUID**：客户端首次启动生成 16 字节并持久化，之后每次连接（含重启、断线重连）复用；仅用户主动「重置配对」或存储值长度异常时重新生成。日志只输出掩码 GUID。
- **FriendlyName**：`InitCommandRequest` 常带 `u16 0x0000` 终止符，`InitCommandAck` 的名称通常不带 → 以包长为准解析，别按字符串终止符硬切。
- **协议版本**：`0x00010000`。
- `InitFail.reason`：`0 FailRejectedInitiator` / `1 FailBusy` / `2 FailUnspecified`（枚举表 4 项，含 `3` 未指定）。

<a id="handshake-pairing"></a>
## 3. 配对（GUID 绑定）与固件差异

| 固件 / 状态 | 设备描述字段 | 随机 GUID 的结果 |
|---|---|---|
| A7C 参考机 2.02 | `X_PTP_PairingNecessity=Necessary` | 未配对 GUID 被拒，`InitFail reason=1`（连续 6 次全拒）；换相机已记住的 GUID 立即 `InitCommandAck` |
| **A7C 本机 2.03**（2026-12-29 实机） | `Unnecessary` | 随机 GUID 直接 `InitCommandAck`，`connectionNumber` 随机、相机名 `ILCE-7C`，**无确认弹窗、无配对流程** |

- 客户端应按 `dd.xml` / `DigitalImagingDesc.xml` 实际返回值决定是否进入配对引导，并**始终保留 `InitFail` 兜底**。
- 收到 `InitFail` 时**不自动更换 GUID**：`reason=1/2` 有限次重试后仍失败再提示；`reason=0` 或重试耗尽后引导用户（相机开「使用智能手机控制」→ 屏幕弹「允许/确认」选允许 → 保持连接热点 → 同一 GUID 重试）。
- 不读取、不导入官方 App 的配对数据；第三方只能通过合法路径（机身菜单确认）建立配对。

<a id="handshake-session"></a>
## 4. 会话初始化

### 4.1 两条开会话路径

| 路径 | 首条会话请求 | 说明 |
|---|---|---|
| 标准 PTP | `OpenSession (0x1002)`，参数 `[1]` | 非 MTP / 通用遥控路径 |
| MTP 扩展 | `SDIO_OpenSession (0x9210)`，参数 `[1, functionMode]` | `0 = REMOTE_CONTROL_MODE`（遥控拍摄）、`1 = CONTENTS_TRANSFER_MODE`（内容传输）；两模式互斥、能力不同 |

A7C 2.03 实测的顺序：`OpenSession(1)` → `SDIO_Connect 1` → `SDIO_Connect 2` → `SDIO_GetExtDeviceInfo(300)` → `SDIO_Connect 3`，各步响应 `0x2001 OK`。

### 4.2 SDIO_Connect 三阶段（0x9201）

| 步骤 | 参数 | 说明 |
|---|---|---|
| 1 | `[1, 0, 0]` | 阶段 1，响应带 8 字节 DataIn |
| 2 | `[2, 0, 0]` | 阶段 2，响应带 8 字节 DataIn |
| 2.5 | `SDIO_GetExtDeviceInfo (0x9202) [300]` | DataIn 返回支持的属性码与控制码清单；A7C 2.03 实测 260 B（另一会话 258 B） |
| 3 | `[3, 0, 0]` | 阶段 3，之后初始化完成 |

- **顺序是硬约束**：跳过 `0x9202 (300)` 直接发 `SDIO_Connect(3,0,0)` 会返回私有码 **`0xA101`**（顺序不满足）；按序调用则返回 `0x2001`。
- 第三方 α6700 实现用 `0x012C`（SDIO 协议 V3）或 `0x00C8`（V2）作为 `0x9202` 参数，与 A7C 的 `300` 不同 → 该参数**随机型/协议版本变化**，不可写死（C 级）。
- 初始化期间事件通道即收到 `0xC203`（`tid=0xFFFFFFFF`、`params=[0]`）。

### 4.3 初始化后

- `GetDeviceInfo (0x1001)`：A7C 2.03 实测 303 字节，解码出 `manufacturer=Sony Corporation`、`model=ILCE-7C`、`deviceVersion=2.03`、31 项操作、15 项事件、标准 `devicePropertiesSupported` 为空；`operationsSupported` 含 `0x9215` 才启用显示字符串表。
- `SDIO_GetAllExtDevicePropInfo (0x9209) [0]`：拉全量属性初值（见 [05](05-device-properties.md)）。
- 能力判断以 `GetDeviceInfo.operationsSupported` / `eventsSupported`、`0x9202` 返回清单、`0x9209` 实际属性集合为准，**不要用枚举表定义值推断某机型支持**。

<a id="handshake-probe"></a>
## 5. Probe 保活与会话结束

- `ProbeRequest (13)` / `ProbeResponse (14)` 均为 8 字节空包，双向对称：连接后约 1 s 起，10 s 无响应断开重连；相机可能主动发 `ProbeRequest`，客户端**必须**应答。
- 结束：发 `CloseSession (0x1003)` → 关闭事件通道与命令通道 TCP。
- 某些机型的断开流程还会用 `0x9207` 发 `0xD308 WifiDirectModeOff` 与 `0xD2E8 WifiPowerOff`（载荷 `[0x01, 0x00]`）并配合 BLE `CC08=[00]` 关闭热点（C 级，α6700）；**A7C 上不应主动发 `0xD2E8`**（见 [06](06-controls-and-shooting.md) §6）。

<a id="handshake-errors"></a>
## 6. 错误与重连策略

| 情况 | 处理 |
|---|---|
| 命令连接失败 | 最多 3 次，间隔 1 s |
| 初始化失败 > 7 次 | 终止流程，向 UI 报可读错误 |
| `0x201F TransactionCanceled` | 终止当前会话，重新发起握手（重建两条连接） |
| `0xA102`（Sony 私有，可重试） | 第 n 次重试延迟 `n × 1000 ms` |
| `0xA101` | 检查是否漏了 `0x9202` 或阶段顺序错误 |
| 事务超时（30 s） | 见 [03](03-transactions-and-events.md) §4 |
| Probe 10 s 无响应 | 断开两条连接并按重连流程处理 |

<a id="handshake-minimal"></a>
## 7. 最小闭环（伪代码）

```
1. 连 TCP 192.168.122.1:15740 两条（命令 + 事件）
2. InitCommandRequest(GUID, 名称, 0x00010000) → InitCommandAck 得 connectionNumber
3. InitEventRequest(connectionNumber) → InitEventAck
4. 事务（串行，tid++）：
   a. OpenSession[1] 或 SDIO_OpenSession[1,0]
   b. SDIO_Connect[1,0,0] → [2,0,0]
   c. SDIO_GetExtDeviceInfo[300] → 解析能力清单
   d. SDIO_Connect[3,0,0]
   e. SDIO_GetAllExtDevicePropInfo[0] → 全部属性初值
5. 周期响应 ProbeRequest
6. 事件通道 0xC203 → 重发 0x9209[1] 刷新属性
```
