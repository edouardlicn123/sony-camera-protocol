# 00 · 总览：协议栈、资料分级与阅读方式

> 分类：总览 / 元文档
> 索引：[INDEX.md](../INDEX.md) · [CODE_MAP.md](../CODE_MAP.md)

## 1. 这份资料是什么

把散落在多个参考实现、实测报告与官方文档里的**索尼相机通信协议事实**，按功能性质重新整理成一组可独立查阅的文档。目标是让实现者拿到任意一个功能（连接、握手、读属性、按快门、取景、下载照片），都能找到对应的码值、字段布局、时序和「这条事实到底有没有在真机上验证过」。

**不是什么**：不是 Sony 官方文档，不是 SDK，不含任何 Sony 专有软件、证书、反编译源码或内部类名；也不是某个 App 的设计文档。所有内容是**协议事实**（数值、字段布局、时序、错误语义）的重写与归类。

**许可**：本仓库文档为 MIT（见根 `LICENSE`）。数值事实本身不构成受版权保护的表达；但整理时依据的若干上游项目与官方 PDF 各有许可约束，边界见 §6 与 `CODE_MAP.md`。

<a id="overview-stack"></a>
## 2. 三层栈与三个平面

Sony 相机与手机的通信不是单一协议，而是叠在一起的三层栈：

| 层 | 标准 / 扩展 | 承载 |
|---|---|---|
| 传输 | PTP/IP（ISO 15740 的 IP 承载） | TCP `15740`，双连接，8 字节包头分帧 |
| 包与事务 | 标准 PTP 容器 + 私有包类型 | 14 种包类型、TransactionID、DataIn/DataOut 相位 |
| 业务 | **Sony SDIO 扩展** | 操作码 `0x9200` 段、事件码 `0xC200` 段、设备属性 `0xD200` 段 |

从实现角度看，可以拆成三个互相独立的「平面」，本仓库文档大体按此划分：

| 平面 | 内容 | 对应文档 |
|---|---|---|
| **控制面** | PTP/IP 命令通道上的一切：握手、事务、属性、控制、取景单帧、对象操作 | 01–08 |
| **媒体面** | HTTP 取景流、PostView、卡内浏览与下载、DLNA/RemoteTransfer | 07–08 |
| **连接面** | Wi-Fi 直连与网络绑定、BLE GATT、NFC/扫码、5GHz、权限、保活 | 09 |

三个平面可以分别替换：例如控制面走 PTP/IP 而媒体面走 DLNA 64321（但二者在相机侧常互斥），或连接面用 BLE 唤醒热点而控制面仍用 `WifiNetworkSpecifier` 绑定的 TCP。

<a id="overview-constants"></a>
## 3. 关键常量速查

| 项 | 值 | 说明 |
|---|---|---|
| PTP/IP 端口 | `15740/tcp` | 命令通道 + 事件通道各一条 TCP |
| 相机 SoftAP 网关 | `192.168.122.1` | 客户端默认连网关；经路由器时以 DHCP/发现结果为准 |
| 协议版本 | `0x00010000` | `InitCommandRequest` 末字段 |
| 包头 | 8 字节（`u32 length` + `u32 packetType`，LE） | `length` 含包头自身 |
| 设备描述 HTTP | `64321/tcp` | `dd.xml` / `DigitalImagingDesc.xml` |
| LiveView 取景流 | HTTP 独立连接 / PTP 单帧 `0xFFFFC002` | 两条独立路径 |
| 字节序 | 全栈小端（LE） | 字符串为 UTF-16LE |
| 事务超时 | 30000 ms | 超时映射 `0x2017 DeviceBusy` |
| Probe 保活 | 连接后约 1 s 起，10 s 无响应断开 | 双向对称 |

完整码表（139 属性码 / 33 操作码 / 31 控制码 / 26 事件码 / 37 响应码 / 15 包类型等）见 [appendix-codes.md](appendix-codes.md)。

## 4. 约定与术语

- `u8/u16/u32/u64`：无符号整数；`s16`：有符号 16 位。未注明均为 LE。
- `PTPString`：`u8 字符数 n` + `2n` 字节 UTF-16LE。Sony 扩展字段常见「UTF-16LE + `0x0000` 结尾」变体。
- 数组：`u32 count` + `count` 个元素，元素宽度按字段类型。
- `C→H` = 客户端（手机）到相机；`H→C` = 相机到客户端。
- `tid` = TransactionID，事务号。
- `A7C` = ILCE-7C；`α6700` = ILCE-6700（多个第三方实测的机型，码值语义**不可**直接套用到 A7C）。
- 十六进制写作 `0x9201`；位范围写作 `bit15`、`bits0..14`。

<a id="overview-sources"></a>
## 5. 资料来源与可信度分级

本仓库把每条事实按来源分级，正文用「核实状态」标注。分级如下（从强到弱）：

| 级别 | 来源 | 例子 | 使用规则 |
|---|---|---|---|
| **A · 实机抓包 / 属性 dump** | 用户在 A7C 2.03 上的抓包、`GetDeviceInfo` / `0x9209` dump、`adb` 日志 | `0x9209 [0]` 返回 3626 B / 97 项、2.03 `Unnecessary` 免配对 | 可直接作为实现依据，注明日期与固件 |
| **B · 只读枚举与规格报告** | `imedecode/ptpip_enums.json`（76 类 / 1139 项）、`PTP_IP_PROTOCOL.md` | 139 属性码、31 控制码、8 字节头、三阶段握手 | 码值可靠，但「是否支持」须用 A 级核对 |
| **C · 第三方开源实现与实测** | SonyCompanion（α6700 实测）、a7c_custom_lut / a7c-lut-studio（A7C 2.02/2.03 实测）、SevenSee 自述 | RemoteTransfer 四码布局、DLNA 64321 流程、BLE GATT 特征 | 借协议事实与工程思路；**跨机型一律标「待实测」** |
| **D · 官方公开资料** | Camera Remote SDK / Camera Remote Command / Camera Remote API beta 的 PDF | 高层 API 语义、配对与网络设置、错误码 | 仅作功能/属性语义对照；**不含原生码表** |

> 一个重要事实：Sony 三套官方资料里**没有任何一套公开 `0x92xx` / `0xD2xx` 原生码表**。官方 `Camera Remote Command` 的 Command Reference 是最接近的出处（含 `SDIO_*` 命令名与语义，2024 年起支持 PTP-IP，ILCE-7C 在列），但需要选地区 → 同意许可 → 填登记表发放，无静态直链。因此原生码值只能来自 B/C 级的 clean-room 观察。

<a id="overview-redlines"></a>
## 6. 红线与许可边界

- **clean-room**：本仓库只允许出现协议事实（数值、字段布局、时序、错误语义）。不得引入反编译产物、源码文本、内部类名/变量名、Sony 商标/图标、`DeveloperID`（UUID）、`getTp` 常量、APK 签名证书或 `libpmmtp.so`。
- **GPL-3.0 上游**：SonyCompanion、a7c_custom_lut、a7c-lut-studio 均为 GPL-3.0，与本项目 MIT 不兼容 → 只借事实与思路，**不复制源码、资源或注释文本**。
- **官方 PDF**：版权归 Sony Corporation，API beta 那份写明仅限个人下载/打印，SDK 那份受 LICENSE AGREEMENT 约束。其转写内容只作本地检索核对，不并入本仓库文档正文，不随公开文档站发布。
- **隐私**：不写相机序列号、MAC（`X_MacAddress`）、真实 GUID、原始 pcap、用户名路径。
- **不假称验证**：AI 不代替人做真机验证；一切非 A 级结论标注「待实测」。

## 7. 怎么读

| 你要做的事 | 先读 |
|---|---|
| 从零写一个能连上相机的客户端 | [01](01-transport-and-discovery.md) → [02](02-handshake-and-session.md) → [03](03-transactions-and-events.md) |
| 查某个操作码 / 属性码 / 控制码的值 | [appendix-codes.md](appendix-codes.md)，再回到 [04](04-operation-codes.md) / [05](05-device-properties.md) / [06](06-controls-and-shooting.md) |
| 实现拍摄与快门 | [06](06-controls-and-shooting.md) + [07](07-liveview.md) §PostView |
| 实现取景画面 | [07](07-liveview.md) |
| 实现照片浏览与下载 | [08](08-media-transfer.md) |
| 解决「连不上 / 掉线 / 弹系统询问」 | [09](09-connection-layer.md) |
| 判断某结论能否用于 A7C | [10](10-hardware-and-verification.md) |
| 找某条事实在参考项目里的出处 | [CODE_MAP.md](../CODE_MAP.md) |
| 按主题速查 | [INDEX.md](../INDEX.md) §主题速查 |
