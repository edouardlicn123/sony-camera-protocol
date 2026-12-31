# 01 · 传输层、分包与设备发现

> 分类：连接面 / 控制面底层（wire & framing）
> 依据：ISO 15740（PTP/IP）公开规范；A7C 2.02 第三方抓包、A7C 2.03 实机；只读规格报告与枚举表；SonyCompanion 发现实现（α6700 实测）
> 核实状态：包头/包类型为 A+B 级；SSDP 与 `/24` 扫描策略为 C 级（α6700），A7C 走 64321 描述文件为 A 级
> 索引：[INDEX.md](../INDEX.md)

<a id="transport-topology"></a>
## 1. 连接拓扑

PTP/IP 用**两条独立 TCP 连接**到相机 `15740` 端口，两条连接都使用同一套 8 字节包头分帧：

```
客户端                                      相机 :15740
  |-- TCP #1 命令通道 -------------------------->|
  |   InitCommandRequest / InitCommandAck      |
  |   OperationRequest / StartData / Data /    |
  |   EndData / OperationResponse              |
  |-- TCP #2 事件通道 -------------------------->|
  |   InitEventRequest / InitEventAck          |
  |   Event / ProbeRequest / ProbeResponse     |
```

- 命令通道承载**全部事务**；事件通道只承载 `Event`、`ProbeRequest`、`ProbeResponse`。
- 事件通道未建立或未监听时，相机发出的事件会丢失；建立顺序见 [02](02-handshake-and-session.md)。
- 相机侧 PTP/IP **同时只允许一个活动会话**：第二个客户端发起 Init 会收到 `InitFail (type=5)`。开源实现因此用单线程 actor 独占 PTP 槽位，并按优先级排队（C 级，α6700 实测）。

<a id="transport-framing"></a>
## 2. 通用包头与分帧

```
+0  u32  length      总长度（含 8 字节头）
+4  u32  packetType  包类型（见 §3）
+8  ...  payload
```

- `length` 最小 8（`ProbeRequest` / `ProbeResponse` 为空包）。
- 接收方按 `length - 8` 读载荷。TCP 是字节流，实现必须先读满 8 字节头、再按长度拼 payload，处理拆包/粘包。
- 开源实现给单包设过 `8 B .. 64 MiB` 的合理上限，避免畸形长度导致大内存分配（C 级工程经验）。

<a id="transport-packets"></a>
## 3. 包类型表

| 值 | 名称 | 载荷（包头之后，LE） |
|---|---|---|
| 1 | InitCommandRequest | `GUID(16B) + UTF-16LE 名称 + u16 0x0000 + u32 协议版本` |
| 2 | InitCommandAck | `u32 connectionNumber + GUID(16B) + UTF-16LE 名称 + u32 版本` |
| 3 | InitEventRequest | `u32 connectionNumber` |
| 4 | InitEventAck | 空（或保留字节） |
| 5 | InitFail | `u32 reason` |
| 6 | OperationRequest | `u32 dataPhase + u16 opCode + u32 tid + u32[N] 参数` |
| 7 | OperationResponse | `u16 responseCode + u32 tid + u32[0..5] 参数` |
| 8 | Event | `u16 eventCode + u32 tid + u32[0..3] 参数` |
| 9 | StartData | `u32 tid + u64 totalDataLength` |
| 10 | Data | `u32 tid + bytes` |
| 11 | Cancel | 已定义、未观察到使用 |
| 12 | EndData | `u32 tid + bytes` |
| 13 | ProbeRequest | 空（总长 8 B） |
| 14 | ProbeResponse | 空（总长 8 B） |

- `dataPhase`（`EnumDataPhaseInfo`）：`0 Unknown` / `1 NoDataOrDataIn` / `2 DataOut`。
- 协议版本常量 `0x00010000`。
- `InitCommandRequest` 的 FriendlyName 常带 `u16 0x0000` 终止符，`InitCommandAck` 的名称通常不带 → 解析以包长为准，别按字符串终止符硬切。
- 第三方实测（α6700）见到的实际包类型是 `1/2/3/4/6/7/8/9/10/12/13/14`，恰好缺 `5`（InitFail，只在失败时出现）与 `11`（Cancel）。完整 15 项枚举见 [appendix-codes.md](appendix-codes.md) §1。

<a id="transport-encoding"></a>
## 4. 通用编码约定

| 类型 | 编码 |
|---|---|
| `PTPString` | `u8 n` + `n` 个 UTF-16LE 字符（`2n` 字节） |
| 数组 | `u32 count` + `count` 个元素（宽度按字段类型） |
| GUID | 16 字节原始字节；客户端生成并持久化，重连复用 |
| 字节序 | 全栈小端 |
| 数据集 | 紧邻拼接的字节流，**不要**按 C 结构体 padding/对齐假设读取 |

<a id="transport-discovery"></a>
## 5. 设备发现

发现分两类用途：**拿到相机地址与能力描述**（本节），以及**把手机的网络绑定到相机热点**（见 [09](09-connection-layer.md)）。

### 5.1 A7C 的 HTTP 设备描述（A 级）

A7C 在 `64321/tcp` 提供设备描述，SSDP 可发现 `DigitalImaging` 服务：

```
GET /dd.xml                 → friendlyName = ILCE-7C
                              serviceType = urn:schemas-sony-com:service:DigitalImaging:1
                              controlURL = /upnp/control/DigitalImaging
GET /DigitalImagingDesc.xml → X_ModelName = ILCE-7C
                              X_FirmwareVersion = 2.02 / 2.03
                              X_Category = ILCE
                              X_ServerType = Control with Smartphone
                              X_PTP_Versions = 3.00
                              X_PTP_PairingNecessity = Necessary | Unnecessary
                              X_MacAddress = …（隐私字段，抓包入库前脱敏）
```

- `X_PTP_Versions` 非空 → 该机支持 PTP/IP 遥控路径。
- `X_PTP_PairingNecessity` 随固件/状态变化：参考机 2.02 为 `Necessary`；**用户本机 2.03 实测为 `Unnecessary`**（2026-12-29，手机直连相机 AP 访问 `http://192.168.122.1:64321/DigitalImagingDesc.xml`）。以实际返回值为准并保留兜底。
- A7C 没有 `X_SSH_Support`，全流程无 22 端口连接 → **不需要 SSH**（该特性属于其它机型，见 §5.3）。
- `friendlyName`、`X_MacAddress` 等属隐私字段，抓包入库前脱敏。

### 5.2 SSDP 与主动扫描（C 级，α6700 实测）

开源实现的发现顺序，可作为 A7C 自动发现的参考：

1. 先直连 `192.168.122.1` 的 `15740`（PTP/IP）与 `22`（SSH）探测；
2. 再发 SSDP M-SEARCH 到 `239.255.255.250:1900`，ST 为 `urn:schemas-sony-com:service:ScalarWebAPI:1` 与 `upnp:rootdevice`；
3. 最后并发扫 `/24`（信号量 48、单主机超时 260 ms）。

工程细节：接口优先级 `ap*/swlan*` = 0、`wlan*` = 1、其它 = 2；跳过 `tun/tap/wg/tailscale/rmnet/ccmni` 等 VPN/蜂窝接口。判定「像 Sony 相机」的条件是 `15740` 通，或 `22` 通且 SSH banner 前 96 字节不含 `OpenSSH`/`dropbear`。发现阶段需要 `MulticastLock` 才能收到 SSDP 响应。

### 5.3 SSH 22 鉴权（其它机型，A7C 不适用）

某些机型的连接流程在 Wi-Fi 建立后用 SSH（端口 22）做「访问认证」，与 PTP/IP 命令通道并行。A7C 的设备描述无 `X_SSH_Support`，抓包全流程无 22 端口连接，因此本项目不依赖该路径。此项只作机型差异记录（见 [10](10-hardware-and-verification.md)）。

<a id="transport-diff"></a>
## 6. 与标准 PTP/IP 的差异（速览）

| 标准做法 | Sony 实际 |
|---|---|
| `OpenSession` 一条了事 | `OpenSession` / `SDIO_OpenSession` + `SDIO_Connect` 三阶段的多步握手（[02](02-handshake-and-session.md)） |
| 逐条 `GetDevicePropValue` | 私有批量 `SDIO_GetAllExtDevicePropInfo (0x9209)`（[05](05-device-properties.md)） |
| `InitiateCapture` 拍照 | `SDIO_ControlDevice (0x9207)` + 控制码按值按下/释放（[06](06-controls-and-shooting.md)） |
| 无特殊句柄 | PostView / LiveView / 设置文件用 `0xFFFFC001`–`0xFFFFC005`（[04](04-operation-codes.md)） |
| 单一取景机制 | HTTP 连续流与 PTP 单帧两条独立路径（[07](07-liveview.md)） |
