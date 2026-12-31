# 索引 · sony-camera-protocol

> 整理日期：2026-12-31 · 文档 12 篇（11 篇功能域 + 1 篇码表附录）· 约 1900 行
> 读法：先按「文档地图」找功能域，再用「主题速查」直达具体章节；码值一律查 [appendix-codes.md](docs/appendix-codes.md)。
> 红线与许可见 [README.md](README.md) 与 [CODE_MAP.md](CODE_MAP.md)。

---

## 1. 文档地图（按功能性质分类）

### 1.1 元文档

| 文档 | 分类 | 内容 |
|---|---|---|
| [00-overview.md](docs/00-overview.md) | 总览 | 三层栈与三个平面、关键常量、术语、资料分级（A/B/C/D）、红线、阅读方式 |
| [10-hardware-and-verification.md](docs/10-hardware-and-verification.md) | 机型与验证 | 机型/固件矩阵、A7C 2.03 实测基线、已知矛盾、官方资料定位、核实状态图例、差分探测方法论、待实测清单 |
| [CODE_MAP.md](CODE_MAP.md) | 代码地图 | 参考项目文件级索引、文档章节 ↔ 来源对应、常量落点、红线边界 |
| [appendix-codes.md](docs/appendix-codes.md) | 数值附录 | 76 类 / 1139 项枚举中的 13 组完整码表 |

### 1.2 连接面（把手机网络绑到相机）

| 文档 | 分类 | 内容 |
|---|---|---|
| [01-transport-and-discovery.md](docs/01-transport-and-discovery.md) §5 | 发现 | 64321 设备描述、SSDP、`/24` 扫描、SSH 机型差异 |
| [09-connection-layer.md](docs/09-connection-layer.md) | 配网与保活 | `WifiNetworkSpecifier` 绑定无互联网热点、掉线时间线、分层保活、扫码/NFC 凭据、BLE GATT、相机侧「常时连接」、故障速查 |

### 1.3 控制面（PTP/IP 命令通道上的一切）

| 文档 | 分类 | 内容 |
|---|---|---|
| [01-transport-and-discovery.md](docs/01-transport-and-discovery.md) | wire & framing | 双 TCP 拓扑、8 字节包头、15 种包类型、编码约定 |
| [02-handshake-and-session.md](docs/02-handshake-and-session.md) | 会话建立 | 完整握手时序、Init 包、GUID 配对与固件差异、三阶段 `SDIO_Connect`、Probe、错误重连、最小闭环 |
| [03-transactions-and-events.md](docs/03-transactions-and-events.md) | 事务与事件 | tid 模型、三种数据相位、37 响应码、超时重试、26 事件码与分发、串行 actor |
| [04-operation-codes.md](docs/04-operation-codes.md) | 业务操作 | 能力探测、`0x1000`/`0x9200`/`0x9800` 段、RemoteTransfer 四码、特殊对象句柄 |
| [05-device-properties.md](docs/05-device-properties.md) | 状态与设置 | `0x9209` 数据集二进制布局、`0x9205` 写、数据类型/值域枚举、139 属性码、机型语义冲突、α6700 扩展语义 |
| [06-controls-and-shooting.md](docs/06-controls-and-shooting.md) | 遥控与拍摄 | `0x9207` 协议、31 控制码与控制值、快门/录像/变焦、合焦门控、不出片排查、Wi-Fi 电源控制 |

### 1.4 媒体面（取景与文件）

| 文档 | 分类 | 内容 |
|---|---|---|
| [07-liveview.md](docs/07-liveview.md) | 取景与预览 | HTTP 连续流 16B 帧头、`GetObject 0xFFFFC002` 单帧、focalFrameInfo、`0xD215` PostView、设置文件、辅助流、标准数据集 |
| [08-media-transfer.md](docs/08-media-transfer.md) | 对象传输 | 标准 PTP/MTP 下载、`0x9212` 内容传送模式、RemoteTransfer 精确布局、DLNA 64321、四通道取舍 |

---

## 2. 主题速查（直达章节）

| 我要找 | 直达 |
|---|---|
| 协议栈分层 / 资料可信度 / 红线 | [00 §2](docs/00-overview.md#overview-stack) · [00 §5](docs/00-overview.md#overview-sources) · [00 §6](docs/00-overview.md#overview-redlines) |
| 8 字节包头、包类型表、编码约定 | [01 §2](docs/01-transport-and-discovery.md#transport-framing) · [01 §3](docs/01-transport-and-discovery.md#transport-packets) · [01 §4](docs/01-transport-and-discovery.md#transport-encoding) |
| 设备描述 `dd.xml` / SSDP / 扫描策略 | [01 §5](docs/01-transport-and-discovery.md#transport-discovery) · [09 §6](docs/09-connection-layer.md#connection-discovery) |
| 从零连上相机的最小闭环 | [02 §1](docs/02-handshake-and-session.md#handshake-timing) · [02 §7](docs/02-handshake-and-session.md#handshake-minimal) |
| GUID 配对 / `InitFail` / 2.02 与 2.03 差异 | [02 §3](docs/02-handshake-and-session.md#handshake-pairing) |
| 三阶段 `SDIO_Connect` 与 `0xA101` | [02 §4](docs/02-handshake-and-session.md#handshake-session) |
| Probe 保活 / 会话结束 / 错误重连 | [02 §5](docs/02-handshake-and-session.md#handshake-probe) · [02 §6](docs/02-handshake-and-session.md#handshake-errors) |
| 事务 tid、DataIn/DataOut 相位 | [03 §1](docs/03-transactions-and-events.md#transaction-model) · [03 §2](docs/03-transactions-and-events.md#transaction-phases) |
| 响应码 / Sony 私有码 `0xA101`/`0xA102` | [03 §3](docs/03-transactions-and-events.md#transaction-responses) · [附录 §4](docs/appendix-codes.md#codes-responses) |
| 事务超时、重试、迟到 tid | [03 §1](docs/03-transactions-and-events.md#transaction-model) · [03 §4](docs/03-transactions-and-events.md#transaction-timeout) |
| 事件 `0xC203` → 属性刷新 | [03 §5](docs/03-transactions-and-events.md#transaction-events) |
| 能力探测 `operationsSupported` | [04 §1](docs/04-operation-codes.md#opcodes-capability) |
| `0x9200` 扩展 16 项操作码 | [04 §3](docs/04-operation-codes.md#opcodes-sdio) · [附录 §3](docs/appendix-codes.md#codes-operations) |
| RemoteTransfer `0x923B`–`0x923E` | [04 §4](docs/04-operation-codes.md#opcodes-remotetransfer) · [08 §3](docs/08-media-transfer.md#media-remotetransfer) |
| 特殊句柄 `0xFFFFC001`–`0xFFFFC005` | [04 §6](docs/04-operation-codes.md#opcodes-handles) · [附录 §12.3](docs/appendix-codes.md#codes-handles) |
| `0x9209` 数据集二进制布局 | [05 §1](docs/05-device-properties.md#props-dataset) |
| 写属性 `0x9205` 与写入时序 | [05 §2](docs/05-device-properties.md#props-write) |
| 数据类型 / FormFlag / GetSet 枚举 | [05 §3](docs/05-device-properties.md#props-enums) · [附录 §9](docs/appendix-codes.md#codes-datatypes) |
| 关键属性码（`0xD215`/`0xD221`/`0xD213`/`0xD296`） | [05 §4](docs/05-device-properties.md#props-keycodes) · [附录 §6](docs/appendix-codes.md#codes-properties) |
| 属性码跨机型语义冲突 | [05 §5](docs/05-device-properties.md#props-modeldiff) · [10 §3](docs/10-hardware-and-verification.md#hw-conflicts) |
| Picture Profile / Creative Look 候选语义 | [05 §6](docs/05-device-properties.md#props-extended) |
| `0x9207` 载荷宽度、控制值 | [06 §1](docs/06-controls-and-shooting.md#controls-protocol) · [附录 §7](docs/appendix-codes.md#codes-controls) |
| 31 项控制码全表 | [06 §2](docs/06-controls-and-shooting.md#controls-table) |
| 快门 / 合焦门控 `0xD213` / 不出片排查 | [06 §4](docs/06-controls-and-shooting.md#controls-shutter) · [06 §5](docs/06-controls-and-shooting.md#controls-chain) |
| `0xD296` / `0xD2E8` 与「常时连接」 | [06 §6](docs/06-controls-and-shooting.md#controls-wifi) · [09 §7](docs/09-connection-layer.md#connection-cameraside) |
| HTTP 取景流 16B 帧头 / `focalFrameInfo` | [07 §1](docs/07-liveview.md#liveview-paths) |
| PTP 单帧取景 `0xFFFFC002` / 三档解析 | [07 §1](docs/07-liveview.md#liveview-paths) |
| PostView `0xD215` 与 `0x920C` | [07 §2](docs/07-liveview.md#liveview-postview) · [08 §6](docs/08-media-transfer.md#media-postview) |
| 设备/对象/属性描述标准数据集 | [07 §6](docs/07-liveview.md#liveview-datasets) |
| 取景与保活的关系 | [07 §5](docs/07-liveview.md#liveview-keepalive) |
| 卡内枚举与分片下载 | [08 §1](docs/08-media-transfer.md#media-ptp) |
| `0x9212` 锁机身（禁快门） | [08 §2](docs/08-media-transfer.md#media-transfermode) |
| DLNA 64321 原厂流程 | [08 §4](docs/08-media-transfer.md#media-dlna) |
| 四条传输通道怎么选 | [08 §5](docs/08-media-transfer.md#media-compare) |
| `WifiNetworkSpecifier` 绑定 / callback 常驻 | [09 §2](docs/09-connection-layer.md#connection-android) |
| 约 124 s 掉线时间线与分层保活 | [09 §3](docs/09-connection-layer.md#connection-keepalive) |
| 扫码 `W01:`/`WIFI:`、NFC PMM/WSC | [09 §4](docs/09-connection-layer.md#connection-credentials) |
| BLE `8000CC00` 特征、A7C 无 `CC08` | [09 §5](docs/09-connection-layer.md#connection-ble) |
| 连不上 / 转圈 / 反复弹框排查 | [09 §8](docs/09-connection-layer.md#connection-troubleshoot) |
| 机型矩阵与 A7C 2.03 实测基线 | [10 §1](docs/10-hardware-and-verification.md#hw-matrix) · [10 §2](docs/10-hardware-and-verification.md#hw-baseline) |
| 核实状态图例 / 差分探测方法 | [10 §5](docs/10-hardware-and-verification.md#hw-legend) · [10 §6](docs/10-hardware-and-verification.md#hw-method) |
| 仍待实测的清单 | [10 §7](docs/10-hardware-and-verification.md#hw-todo) |
| 完整码表 / 76 类枚举索引 | [appendix-codes.md](docs/appendix-codes.md) · [附录 §13](docs/appendix-codes.md#codes-enumindex) |

---

## 3. 码值速查

| 类别 | 数量 | 完整表 | 功能域文档 |
|---|---|---|---|
| 包类型 | 15 | [附录 §1](docs/appendix-codes.md#codes-packets) | [01 §3](docs/01-transport-and-discovery.md#transport-packets) |
| 数据相位 / InitFail 原因 | 3 / 4 | 附录 §2 | [02 §2](docs/02-handshake-and-session.md#handshake-packets) |
| 操作码 | 33（+ RemoteTransfer 4） | [附录 §3](docs/appendix-codes.md#codes-operations) | [04](docs/04-operation-codes.md) |
| 响应码 | 37 | [附录 §4](docs/appendix-codes.md#codes-responses) | [03 §3](docs/03-transactions-and-events.md#transaction-responses) |
| 事件码 | 26 | [附录 §5](docs/appendix-codes.md#codes-events) | [03 §5](docs/03-transactions-and-events.md#transaction-events) |
| 设备属性码 | 139（`0xD2xx` 120） | [附录 §6](docs/appendix-codes.md#codes-properties) | [05](docs/05-device-properties.md) |
| 控制码 | 31 | [附录 §7](docs/appendix-codes.md#codes-controls) | [06](docs/06-controls-and-shooting.md) |
| 控制值 | 8 | 附录 §8 | [06 §1](docs/06-controls-and-shooting.md#controls-protocol) |
| 属性值数据类型 | 22 | [附录 §9](docs/appendix-codes.md#codes-datatypes) | [05 §3](docs/05-device-properties.md#props-enums) |
| 值域形式 / GetSet / IsEnable / ControlType | 9 / 3 / 4 / 4 | 附录 §10–11 | [05 §3](docs/05-device-properties.md#props-enums) |
| 对象格式码 / 存储 ID / 特殊句柄 / 对象属性码 | 9 / 4 / 6 / 41 | 附录 §12 | [04 §6](docs/04-operation-codes.md#opcodes-handles) · [08 §1](docs/08-media-transfer.md#media-ptp) |
| 其余枚举类目 | 76 类 / 1139 项 | [附录 §13](docs/appendix-codes.md#codes-enumindex) | [05 §6](docs/05-device-properties.md#props-extended) |

**速记常量**：`15740/tcp` PTP/IP · `192.168.122.1` 网关 · `64321/tcp` 设备描述与 DLNA · `7790/tcp` 模组侧管理 · `60151/tcp` 原厂照片 · `0x00010000` 协议版本 · `0xFFFFC002` 单帧取景 · `0xFFFFC001` PostView · `0xD215` 待取文件状态 · `0xC203` 属性变化事件 · `0x9209` 属性批读 · `0x9207` 按键控制。

---

## 4. 阅读路径

| 目标 | 顺序 |
|---|---|
| 从零写客户端 | [00](docs/00-overview.md) → [01](docs/01-transport-and-discovery.md) → [02](docs/02-handshake-and-session.md) → [03](docs/03-transactions-and-events.md) → [04](docs/04-operation-codes.md) |
| 实现取景 | [05 §4](docs/05-device-properties.md#props-keycodes) → [07](docs/07-liveview.md) → [09 §2](docs/09-connection-layer.md#connection-android) |
| 实现拍摄 | [06](docs/06-controls-and-shooting.md) → [07 §2](docs/07-liveview.md#liveview-postview) → [03 §6](docs/03-transactions-and-events.md#transaction-concurrency) |
| 实现照片下载 | [08](docs/08-media-transfer.md) → [04 §6](docs/04-operation-codes.md#opcodes-handles) |
| 解决连不上 / 掉线 | [09](docs/09-connection-layer.md) → [10 §7](docs/10-hardware-and-verification.md#hw-todo) |
| 判断某结论能否用于 A7C | [10 §1](docs/10-hardware-and-verification.md#hw-matrix) → [10 §5](docs/10-hardware-and-verification.md#hw-legend) |
| 找事实出处 | [CODE_MAP.md](CODE_MAP.md) |

---

## 5. 核实状态图例

| 标记 | 含义 |
|---|---|
| **A** | 实机抓包 / 属性 dump / `adb`、`dumpsys` 日志（A7C 2.03 本机），可直接作依据 |
| **B** | 只读枚举表（76 类 / 1139 项）与规格报告，码值可靠，支持性需 A 级核对 |
| **C** | 第三方开源实现与实测（α6700、A7C 2.02/2.03 第三方），跨机型一律「待实测」 |
| **D** | Sony 官方公开 PDF，仅作功能/属性语义对照，**不含原生码表** |
| **待实测** | 有依据但未经 A7C 实机验证，不得写成「真机通过」 |

---

## 6. 一句话红线

只收**协议事实**（数值、字段布局、时序、错误语义）；不含反编译源码文本、实现类/变量名、Sony 专有软件/证书/鉴权常量；GPL-3.0 上游只借事实不拷代码；官方 PDF 转写内容不并入正文；非 A 级一律标注核实状态。详见 [00 §6](docs/00-overview.md#overview-redlines) 与 [CODE_MAP.md](CODE_MAP.md) §5。
