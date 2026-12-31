# CODE_MAP · 代码地图与来源对照

> 用途：回答「某条事实出自哪个参考项目的哪个文件、对应本仓库哪篇文档、能不能用」。
> 整理日期：2026-12-31 · 参考项目本地根目录 `G:\git\`（只读参考，不在本仓库内）。
> 索引：[INDEX.md](INDEX.md) · [README.md](README.md)

---

## 1. 参考项目总览

| 档 | 项目 | 性质 / 许可 | 可取内容 | 不可取内容 |
|---|---|---|---|---|
| **A** | `G:\git\imedecode` | 对官方 App 的 **clean-room 只读分析报告 + 机器可读枚举表** | `docs/` 报告、`ptpip_enums.json` 数值 | 反编译源码树、APK、原生库、鉴权常量、内部类名/变量名 |
| **B** | `G:\git\SonyCompanion` | GPL-3.0 开源客户端 + α6700 实测手册 | `docs/PROTOCOLS_AND_HARDWARE.md` 等文档、`core/ptp/` 的文件级索引与协议事实 | 源码、注释、资源、命名（只借事实与思路） |
| **C** | `G:\git\a7c_custom_lut` | GPL-3.0，A7C 2.02 机身模组项目 | `src/mods/phonelink/API.md` 等接口文档中的连接层实测 | 模组/固件补丁细节、源码 |
| **C** | `G:\git\a7c-lut-studio` | GPL-3.0，A7C 2.03 配套 App | `CHANGELOG.md`、`NOTICE.md` 中的连接层与 DLNA 实测 | 源码、资源 |
| **C** | `G:\git\sevensee` | 无源码 / 无 LICENSE，仅公开文档 | 仅作思路检索 | **不引用其协议事实或代码**（许可未核实） |
| — | `G:\git\phonekit` | UI 基座 | 无 | 全库关键词无命中，**无协议内容** |
| **D** | `G:\git\50ni-image\docs\sony-official\`（**历史来源，2026-12-31 已清理**） | Sony 官方 PDF（4 份）与转写 MD | 仅作功能/属性语义对照 | 原生码表（全流检索无命中）、不并入本仓库正文 |
| **—** | `G:\git\50ni-image`（**上游整理来源，协议资料已迁出至本仓库**） | Apache-2.0 系，本仓库的上游整理来源 | 历史：`docs/spec/` 7 篇脱敏规格、`devdocs/design/03/04/05` 笔记与代码地图；现状仅 `devdocs/PROGRESS.md` 流水与指向本仓库的入口 | 其实现代码不属本仓库范围 |

---

## 2. 文件级索引

### 2.1 A 档：规格与完整码表（`imedecode`）

| 文件 | 规模 | 协议内容 | 对应本文档 |
|---|---|---|---|
| `docs/PTP_IP_PROTOCOL.md` | 381 行 / 12 章 | 8 B 包头、握手时序、15 包类型、事务层、操作码全表、`0x9209` 数据集格式、`0x9207` 控制协议 + 31 控制码、LiveView 两路径、PostView、完整拍照链、最小闭环伪代码 | [01](docs/01-transport-and-discovery.md) · [02](docs/02-handshake-and-session.md) · [03](docs/03-transactions-and-events.md) · [04](docs/04-operation-codes.md) · [05](docs/05-device-properties.md) · [06](docs/06-controls-and-shooting.md) · [07](docs/07-liveview.md) |
| `ptpip_enums.json` | 153 KB / **76 类 / 1139 项** | 139 属性码、33 操作码、31 控制码、26 事件码、37 响应码、15 包类型、22 数据类型、41 对象属性码、6 特殊句柄、约 45 个属性取值枚举 | [appendix-codes.md](docs/appendix-codes.md)（全 13 组表 + §13 类目索引） |
| `docs/CODE_MAP.md` | 282 行 | 包级地图、§7「按问题找代码」索引 | 本文件 §3 的方法参照 |
| `docs/CODE_DESIGN.md` | 472 行 | §4 PTP/IP 栈分层、§12 端到端数据流 | [00 §2](docs/00-overview.md#overview-stack) |
| `docs/WEBAPI_TRANSFER_MTP.md` | 352 行 | WebAPI 传输与 MTP 路线（背景，不采用） | [08 §4](docs/08-media-transfer.md#media-dlna) 背景 |
| `docs/LIBPMMTP_TOKEN.md` / `PROJECT_INDEX.md` | 93 / ≈130 行 | 鉴权常量（**红线，不采用**）；枚举产出说明 | [10 §8](docs/10-hardware-and-verification.md#hw-excluded) |

> **A 档红线**：只取上表 `docs/` 报告与 `ptpip_enums.json` 数值。反编译产物目录（`decompiled*`、`extracted`、`smali_patches`）、`*.apk`、原生库、证书、`DeveloperID`、`getTp` 常量一律**不索引、不引用**。

### 2.2 B 档：可运行实现与实测手册（`SonyCompanion`）

| 文件 | 规模 | 协议内容 | 对应本文档 |
|---|---|---|---|
| `docs/PROTOCOLS_AND_HARDWARE.md` | 264 行 / 7 章 | BLE GATT 两服务、Wi-Fi 三模式与 SSH 22、Media Transfer Engine（`0x9212` 锁机、RemoteTransfer 4 码精确布局）、`0x9209` 扩展属性与写入时序、Creative Look / Picture Profile 全码表、PC Remote LiveView 三档解析、3.5 s 空闲轮询、α6700 差分探测方法论 | [05 §6](docs/05-device-properties.md#props-extended) · [06 §4](docs/06-controls-and-shooting.md#controls-shutter) · [08 §3](docs/08-media-transfer.md#media-remotetransfer) · [09 §5](docs/09-connection-layer.md#connection-ble) · [10 §6](docs/10-hardware-and-verification.md#hw-method) |
| `docs/ARCHITECTURE.md` / `TESTING_AND_DEBUGGING.md` | 123 / 78 行 | 单会话 PTP 限制、三级优先级 actor、诊断与差分 dump 流程 | [03 §6](docs/03-transactions-and-events.md#transaction-concurrency) |
| `core/ptp/` | 25 主源 + 15 单测 | 常量表、SDIO 握手、RemoteTransfer 解析（`0x90` 头 / 68 B 条目 / UMID / handle 合成）、LiveView 解析、扩展属性解析（mode3 次级枚举）、PTP/IP 会话（包类型表、64 MiB 上限）、发现 | [04 §4](docs/04-operation-codes.md#opcodes-remotetransfer) · [05 §1.1](docs/05-device-properties.md#props-dataset) · [07 §1](docs/07-liveview.md#liveview-paths) |
| `core/ble/`、`app/` 相关文件 | — | BLE 厂商广播 `0x012D`、TLV `0x21`/`0x22`、GATT 生命周期、QR 解析、网络绑定、取景控制器 | [09 §2](docs/09-connection-layer.md#connection-android) · [09 §4](docs/09-connection-layer.md#connection-credentials) · [09 §5](docs/09-connection-layer.md#connection-ble) |

### 2.3 C 档：A7C 连接层旁路（`a7c_custom_lut` / `a7c-lut-studio`）

| 文件 | 协议内容 | 对应本文档 |
|---|---|---|
| `a7c_custom_lut/src/mods/phonelink/API.md` | BLE `8000CC00` 的 `CC02` 触发、`CC06`/`CC07` 凭据格式、7790 HTTP 管理 API、`64321`/`60151` DLNA、10 分钟空闲停止；A7C 2.02 无 `CC08`/`CC09` | [09 §5.2](docs/09-connection-layer.md#connection-ble) |
| `phonelink/{IMPLEMENTATION,PATCH_PATH,BT_TRIGGER_PLAN}.md` | 原厂 DLNA 只暴露 JPG、`/ORG_*.ARW` 404、运行时补丁后 200 | [08 §4](docs/08-media-transfer.md#media-dlna) |
| `a7c-lut-studio/CHANGELOG.md`（182 行） | DLNA 原厂流程 `DmsDescPush.xml → X_TransferStart → X_GetPushRoot → Browse`、`SortCriteria` 冲突与尾部倒读、5 GHz 优先 API、`CHANGE_NETWORK_STATE` 权限坑、NFC WSC/PMM、BLE 唤醒 | [08 §4](docs/08-media-transfer.md#media-dlna) · [09 §2](docs/09-connection-layer.md#connection-android) · [09 §4](docs/09-connection-layer.md#connection-credentials) |
| `a7c-lut-studio/NOTICE.md` | 上游 MIT 项目参考声明、致谢 | [README §来源与致谢](README.md) |
| `sevensee/docs/INSTALL_GUIDE.md` | 机内服务/配网自述、吞吐自述 | **不引用协议事实**（许可未核实），仅 [10 §8](docs/10-hardware-and-verification.md#hw-excluded) 记为不采用路线 |

### 2.4 上游整理来源（`50ni-image`，历史出处）

> 2026-12-31 协议资料已整体重写迁入本仓库，`50ni-image` 侧对应文件已清理；下表保留**历史出处**用于回溯事实来源，当前可用入口以本仓库 `docs/` 为准。

| 文件（历史路径） | 内容 | 对应本文档 |
|---|---|---|
| `docs/spec/01..07`（7 篇 / 844 行） | A 档规格的脱敏改写；本仓库 11 篇功能域文档的**重写底稿** | 全部 `docs/*.md` |
| `devdocs/design/03-external-reference-notes.md` | 29 条事实条目的来源与核实状态；定向检索结论（D31 合焦、Wi-Fi 无框、`0xD296` 出处链） | [06 §4](docs/06-controls-and-shooting.md#controls-shutter) · [09 §7](docs/09-connection-layer.md#connection-cameraside) · [10 §3](docs/10-hardware-and-verification.md#hw-conflicts) |
| `devdocs/design/04-reference-code-map.md` | B/C 档代码地图与行号、源码核对中的矛盾 | 本文件 §3 |
| `devdocs/design/05-reference-protocol-inventory.md` | 三档资料全景、码表覆盖率、7 项可补清单 | [10 §7](docs/10-hardware-and-verification.md#hw-todo) |
| `devdocs/IMPLEMENTATION_PLAN.md` §11.3–11.6 | 真机取证时间线：suggestion 证伪、10 s / 124 s 掉线、分层保活 | [09 §2](docs/09-connection-layer.md#connection-android) · [09 §3](docs/09-connection-layer.md#connection-keepalive) |
| `docs/sony-official/INDEX.md` + `md/*.md` | 4 份官方 PDF 的转写与主题速查 | [10 §4](docs/10-hardware-and-verification.md#hw-official) |

---

## 3. 关键常量与事实的落点

| 事实 | 允许来源中的落点 | 本仓库落点 |
|---|---|---|
| 139 属性码 / 33 操作码 / 31 控制码 / 26 事件码 / 37 响应码 | `ptpip_enums.json` 对应枚举类 | [appendix-codes.md](docs/appendix-codes.md) §3–§7 |
| `0xD296 WiFi Power OFF Enable Status = 53910` | `ptpip_enums.json` 设备属性码条目（53910） | [附录 §6](docs/appendix-codes.md#codes-properties) · [05 §4](docs/05-device-properties.md#props-keycodes) · [06 §6](docs/06-controls-and-shooting.md#controls-wifi) |
| `0xD2E8 WiFiPowerOff = 53992` | `ptpip_enums.json` 控制码条目（53992） | [附录 §7](docs/appendix-codes.md#codes-controls) · [06 §6](docs/06-controls-and-shooting.md#controls-wifi) |
| 8 B 包头 / 15 包类型 / `0x00010000` | `PTP_IP_PROTOCOL.md` §2.1–§2.3 | [01 §2](docs/01-transport-and-discovery.md#transport-framing) · [01 §3](docs/01-transport-and-discovery.md#transport-packets) |
| `0x9209` 记录布局（报告称「无总计数」） | `PTP_IP_PROTOCOL.md` §6.1 | 被 [05 §1](docs/05-device-properties.md#props-dataset) 以 A 级实机纠正（有 8 B 头） |
| 完整拍照调用链 / `0xD213` 合焦枚举 | `PTP_IP_PROTOCOL.md` §10.1、§7；`03-external-reference-notes.md` 定向检索 | [06 §4](docs/06-controls-and-shooting.md#controls-shutter) |
| `0x923B`–`0x923E` 精确布局 | `PROTOCOLS_AND_HARDWARE.md` §3；`03` 事实条目 1 / 26 | [08 §3](docs/08-media-transfer.md#media-remotetransfer) |
| `WifiNetworkSpecifier` 必须绑定 `socketFactory` | `03` 事实条目 11；`PROTOCOLS_AND_HARDWARE.md` §2 | [09 §2.1](docs/09-connection-layer.md#connection-android) |
| 约 124 s 网络回收时间线 | `IMPLEMENTATION_PLAN.md` §11.5 | [09 §3](docs/09-connection-layer.md#connection-keepalive) |
| A7C 2.02 无 BLE `CC08`/`CC09` | `CHANGELOG.md`；`phonelink/API.md` §1.2 | [09 §5.2](docs/09-connection-layer.md#connection-ble) |
| 官方 PDF 无原生码表 | `docs/sony-official/README.md`、`03` 出处链节 | [10 §4](docs/10-hardware-and-verification.md#hw-official) |

> 本表只给「允许来源 → 本仓库」的定位；**不转录源码行号、内部类名或变量名**。需要更细的行号时查上游 `04-reference-code-map.md`（不并入本仓库）。

---

## 4. 文档 ↔ 来源对照（按功能域）

| 功能域文档 | 主来源 | 补充来源 | 最高核实级别 |
|---|---|---|---|
| [00](docs/00-overview.md) | A 档报告 + 枚举表 | D 档官方资料定位 | B |
| [01](docs/01-transport-and-discovery.md) | A 档 §2 | A7C 2.03 实机描述文件、B 档发现实现 | A（描述文件） |
| [02](docs/02-handshake-and-session.md) | A 档 §2/§11 | A7C 2.03 抓包、B 档协议版本差异 | A |
| [03](docs/03-transactions-and-events.md) | A 档 §3/§5 | B 档串行 actor、上游自主结论 | A+B |
| [04](docs/04-operation-codes.md) | A 档 §4 + 枚举表 | B 档 RemoteTransfer | B（四码 C） |
| [05](docs/05-device-properties.md) | A 档 §6 | **A7C 2.03 dump（优先）**、B 档 α6700 差分 | A |
| [06](docs/06-controls-and-shooting.md) | A 档 §7/§10 | 官方 App 请求级观察、`03` 定向检索 | B（时序 C） |
| [07](docs/07-liveview.md) | A 档 §8/§9 | A7C 2.03 取景实测、B 档三档解析 | A |
| [08](docs/08-media-transfer.md) | A 档 §9 | B 档 RemoteTransfer、C 档 DLNA | A+B（备选 C） |
| [09](docs/09-connection-layer.md) | 上游 `IMPLEMENTATION_PLAN` §11 | C 档 ACL/ALS、B 档 SC、`03` 定向检索 | **A**（网络时间线） |
| [10](docs/10-hardware-and-verification.md) | 全部上述 | 官方资料核查结论 | A |
| [appendix-codes.md](docs/appendix-codes.md) | `ptpip_enums.json` | — | B |

---

## 5. 红线与许可边界

1. **clean-room**：本仓库只出现协议事实（数值、字段布局、时序、错误语义）。不得引入反编译产物、源码文本、实现类/变量名、Sony 商标/图标、`DeveloperID`、鉴权常量、APK 签名证书或原生库。
2. **GPL-3.0 上游**（SC / ACL / ALS）与本项目 MIT 不兼容 → 只借事实与工程思路，不复制源码、注释、资源或命名；此处的文件级路径仅作检索索引。
3. **官方 PDF / 转写 MD**：版权归 Sony，API beta 那份仅限个人下载/打印，SDK 那份受 LICENSE AGREEMENT 约束；其转写内容只作本地检索核对，不并入本仓库正文、不随公开文档站发布。
4. **七不写**：不写相机序列号、MAC、真实 GUID、原始 pcap、用户名路径、Wi-Fi 密码明文、配对密钥。
5. **不假称验证**：AI 不代替人做真机验证；一切非 A 级结论标注核实状态与机型/固件。
6. **机型外推禁令**：α6700 的属性语义、BLE 能力、SSH 路径不得直接套用 A7C（反例见 [05 §5](docs/05-device-properties.md#props-modeldiff)、[10 §1](docs/10-hardware-and-verification.md#hw-matrix)）。

---

## 6. 检索留痕

- 检索范围：`G:\git\` 下 `imedecode` / `SonyCompanion` / `a7c-lut-studio` / `a7c_custom_lut` / `sevensee` / `phonekit` / `50ni-image`，排除 `.git`、`build`、`decompiled*`、`extracted`、`smali_patches`、`*.apk`。
- 关键词：`0x92[0-9A-Fa-f]{2}`、`0xD2[0-9A-Fa-f]{2}`、`PTP.?IP`、`SDIO`、`15740`、`GetDeviceInfo`、`OpenSession`、`DevicePropCode`、`OperationCode`、`WifiNetworkSpecifier`、`0x9209`、`0xD296`。
- 定量核对：`ptpip_enums.json` 76 枚举类 / 1139 项；A7C 2.03 `0x9209 [0]` 96–97 项（16 项在 139 码表外）；`GetDeviceInfo` 303 B / 31 操作 / 15 事件；4 份官方 PDF 全流检索 `D296`/`0xD2E8`/`SDIO_`/`0x9207` 均无命中。
- 结论：原生码表**不来自官方公开资料**，来自 clean-room 只读枚举表与第三方实机观察；官方三套资料仅作高层语义对照。
