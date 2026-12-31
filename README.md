# sony-camera-protocol

**索尼相机通信协议事实库** —— 把散落在参考实现、实测报告与官方资料里的 PTP/IP / SDIO 协议内容，按功能性质重新整理成一组可独立查阅的中文文档。

> 整理日期：2026-12-31 · 12 篇文档 / 约 1900 行 · 许可 [MIT](LICENSE)
> **入口**：[INDEX.md](INDEX.md)（文档地图 + 主题速查 + 码值速查）· [CODE_MAP.md](CODE_MAP.md)（来源与代码地图）

## 这是什么

给要实现「连上索尼相机 → 读参数 → 按快门 → 取景 → 下载照片」的人，提供**码值、字段布局、时序、错误语义**，以及一条关键信息：**这条事实到底有没有在真机上验证过**。

覆盖三层栈与三个平面：

| 层 / 平面 | 内容 | 文档 |
|---|---|---|
| 传输 + 包与事务 | PTP/IP 双 TCP、8 字节包头、15 包类型、事务与事件 | [01](docs/01-transport-and-discovery.md) · [02](docs/02-handshake-and-session.md) · [03](docs/03-transactions-and-events.md) |
| **控制面** | 操作码、设备属性、控制码与拍摄、取景单帧 | [04](docs/04-operation-codes.md) · [05](docs/05-device-properties.md) · [06](docs/06-controls-and-shooting.md) · [07](docs/07-liveview.md) |
| **媒体面** | HTTP 取景流、PostView、卡内浏览与下载、RemoteTransfer、DLNA | [07](docs/07-liveview.md) · [08](docs/08-media-transfer.md) |
| **连接面** | Wi-Fi 直连与网络绑定、BLE GATT、NFC/扫码、5 GHz、权限、保活 | [09](docs/09-connection-layer.md) |
| 元文档 | 总览、机型与验证、完整码表 | [00](docs/00-overview.md) · [10](docs/10-hardware-and-verification.md) · [appendix-codes.md](docs/appendix-codes.md) |

**完整码表**（139 属性码 / 33 操作码 / 31 控制码 / 26 事件码 / 37 响应码 / 15 包类型 / 22 数据类型 / 41 对象属性码，共 76 类 / 1139 项枚举）在 [docs/appendix-codes.md](docs/appendix-codes.md)。

## 不是什么

- 不是 Sony 官方文档、不是 SDK、不含任何 Sony 专有软件、证书、反编译源码或内部类名；
- 不是某个 App 的设计文档或实现代码；本仓库只收录**协议事实**（数值、字段布局、时序、错误语义）的重写与归类；
- 不替代真机验证。所有结论按 **A / B / C / D** 标注来源与核实状态，非 A 级一律「待实测」。

一个必须知道的事实：Sony 三套官方资料（Camera Remote SDK、Camera Remote Command、Camera Remote API beta）**没有任何一套公开 `0x92xx` / `0xD2xx` 原生码表**。原生码值来自对官方 App 的 clean-room 只读枚举表与第三方实机观察；`Camera Remote Command` 的 Command Reference 是最接近的官方出处，但需登记发放、无静态直链。

## 目录

```
README.md              本文件
INDEX.md               总索引：文档地图、主题速查、码值速查、阅读路径
CODE_MAP.md            代码地图：参考项目文件级索引、文档↔来源对照、红线
LICENSE                MIT
docs/
  00-overview.md                    总览：协议栈、资料分级、红线
  01-transport-and-discovery.md     传输层、分包与设备发现
  02-handshake-and-session.md       握手与会话初始化
  03-transactions-and-events.md     事务层、响应码与事件接收
  04-operation-codes.md             操作码、能力探测与特殊对象句柄
  05-device-properties.md           设备属性系统与数据集二进制格式
  06-controls-and-shooting.md       控制码、按键系统与拍摄链路
  07-liveview.md                    实时取景、PostView 与辅助数据流
  08-media-transfer.md              媒体传输、卡内浏览与下载
  09-connection-layer.md            连接层：配网、BLE/NFC 与会话保活
  10-hardware-and-verification.md   机型差异、实测基线与核实方法
  appendix-codes.md                 附录：完整码表（数值事实）
```

## 怎么读

| 你要做的事 | 先读 |
|---|---|
| 从零写客户端 | [00](docs/00-overview.md) → [01](docs/01-transport-and-discovery.md) → [02](docs/02-handshake-and-session.md) → [03](docs/03-transactions-and-events.md) |
| 查某个码值 | [appendix-codes.md](docs/appendix-codes.md) → 回到对应功能域文档 |
| 实现拍摄 / 取景 / 下载 | [06](docs/06-controls-and-shooting.md) · [07](docs/07-liveview.md) · [08](docs/08-media-transfer.md) |
| 解决连不上 / 掉线 / 反复弹框 | [09](docs/09-connection-layer.md) → [10 §7](docs/10-hardware-and-verification.md#hw-todo) |
| 判断结论能否用于 A7C | [10 §1](docs/10-hardware-and-verification.md#hw-matrix) · [10 §5](docs/10-hardware-and-verification.md#hw-legend) |
| 找事实出处 | [CODE_MAP.md](CODE_MAP.md) |

各文档关键章节带稳定锚点，`INDEX.md` 的「主题速查」可直接跳转。

## 核实状态

| 标记 | 含义 |
|---|---|
| **A** | 实机抓包 / 属性 dump / `adb`、`dumpsys`（A7C 2.03 本机）——可直接作依据 |
| **B** | clean-room 只读枚举表与规格报告——码值可靠，支持性需 A 级核对 |
| **C** | 第三方开源实现与实测（α6700、A7C 2.02/2.03 第三方）——跨机型一律「待实测」 |
| **D** | Sony 官方公开 PDF——仅作功能/属性语义对照，不含原生码表 |

**核心机型差异**：α6700 的属性语义（`0xD201`、`0xD21D`、`0xD21F`、`0x500E`）、BLE `CC08` 唤醒、SSH 22 访问认证**不可外推到 A7C**；A7C 2.02 与 2.03 的配对行为也不同。详见 [10](docs/10-hardware-and-verification.md)。

## 贡献者

**本仓库整理与维护**

| 角色 | 贡献者 | 贡献内容 |
|---|---|---|
| 创建者 / 整理者 | **edouardlicn123** | 协议资料的重写与功能域分类、12 篇文档与完整码表附录、`INDEX.md` 主题速查、`CODE_MAP.md` 来源对照、核实状态分级与红线（2026-12-31） |

**上游资料作者与社区**（本仓库的事实来源；名单转记自各项目 README / NOTICE，仅作来源标注与感谢）

| 来源 | 作者 / 维护者 | 该项目 README / NOTICE 中致敬或提及的贡献者 |
|---|---|---|
| `imedecode`（clean-room 只读分析项目） | edo | 本地分析项目，无公开贡献者名单 |
| [Zephyr73/SonyCompanion](https://github.com/Zephyr73/SonyCompanion)（GPL-3.0） | **Zephyr**（`Zephyr73`） | **Vereș Deni-Alex**（Sony Film Simulation）；第三方库作者见其 `THIRD_PARTY_NOTICES.md` |
| [edwardvon/a7c_custom_lut](https://github.com/edwardvon/a7c_custom_lut)（GPL-3.0） | **edwardvon** | **dino2048**（ZV-E10-Custom-LUT）、**751K**（sony-look-bridge）、**ma1co**（Sony-PMCA-RE） |
| [chanhf/a7c-lut-studio](https://github.com/chanhf/a7c-lut-studio)（GPL-3.0，索创） | **Evan**（`chanhf`） | **edwardvon**、**kalicyh**（ImagingEdge-Next，MIT）、**Zephyr73**、**nolan2628**（ZVE10-Plugin）、**HYPOXIC**（Sony Camera BLE Control Protocol）、**王总、郑星星儿、cmsang 与 a7c 交流群开发者们**；其 `NOTICE.md` 另致谢 4 个 A7C 社区项目 |
| [ProductivityToys/sevensee](https://github.com/ProductivityToys/sevensee)（SevenSee） | **Productivity Toys** | **@SummerMrX（夏天）**（README「Contributors & Acknowledgements」）；仓库无源码、无 LICENSE |
| Sony 官方公开资料 | **Sony Corporation** | 版权归 Sony，仅作语义对照 |
| `50ni-image`（Apache-2.0，本地上游整理来源） | **The 50ni-image contributors** | 7 篇脱敏规格、外部参考笔记与代码地图、`IMPLEMENTATION_PLAN.md` §11 真机取证；其协议资料已迁出至本仓库，原目录仅保留指向本仓库的入口 |

> 以上名单摘自各上游项目自己的 README / NOTICE；本仓库仅作转记与感谢，与这些项目/作者**无隶属、合作或背书关系**，不代表其认可本仓库。欢迎通过 issue / PR 补充协议事实、纠正码值或回填 A7C 实机验证结果；新增事实须同时标注来源、机型与核实状态，并同步 `INDEX.md` 与 `CODE_MAP.md`。

## 来源与致谢

整理依据均为只读参考，不在本仓库内：

- **clean-room 只读规格报告与机器可读枚举表**（`imedecode`）：`docs/PTP_IP_PROTOCOL.md`（381 行 / 12 章）、`ptpip_enums.json`（76 类 / 1139 项）、`docs/CODE_MAP.md`、`docs/CODE_DESIGN.md`。
- **Zephyr73 / SonyCompanion**（GPL-3.0）：`docs/PROTOCOLS_AND_HARDWARE.md`（α6700 实测手册）、`core/ptp/` 实现与单测。致谢作者 Zephyr 及其 README 中提到的 Vereș Deni-Alex。
- **edwardvon / a7c_custom_lut**（GPL-3.0）：`src/mods/phonelink/API.md` 等接口文档。致谢 dino2048、751K、ma1co。
- **chanhf / a7c-lut-studio**（GPL-3.0）：`CHANGELOG.md`、`NOTICE.md`。致谢作者 Evan 及 `NOTICE.md` 中列出的开发者与社区。
- **Sony 官方公开资料**：Camera Remote SDK / Camera Remote Command / Camera Remote API beta 的 4 份 PDF（版权归 Sony Corporation）。
- **上游整理来源**：`50ni-image` 的 `docs/spec/` 7 篇脱敏规格、`devdocs/design/03/04/05` 笔记与代码地图、`devdocs/IMPLEMENTATION_PLAN.md` §11 真机取证、`docs/sony-official/` 官方 PDF 转写索引（2026-12-31 已整体迁出并重写为本仓库内容，原仓库只保留指向本仓库的入口；历史流水仍留在 `devdocs/PROGRESS.md`）。
- `sevensee` 许可未核实、`phonekit` 无协议内容，均不作为事实来源。

作者与致谢信息转记自各上游仓库的 README / NOTICE，仅用于标注来源，不含其代码或资源。

## 许可与红线

本仓库文档为 **MIT**（见 [LICENSE](LICENSE)）。数值事实本身不构成受版权保护的表达，但整理时依据的上游项目与官方资料各有许可约束：

1. **clean-room**：不引入反编译产物、源码文本、实现类/变量名、Sony 专有软件/证书/鉴权常量。A 档只取只读报告与枚举数值。
2. **GPL-3.0 上游**（SC / ACL / ALS）：与 MIT 不兼容，只借协议事实与工程思路，**不复制源码、注释、资源或命名**；`CODE_MAP.md` 中的路径仅作检索索引。
3. **官方 PDF / 转写 MD**：版权归 Sony，API beta 那份仅限个人下载/打印，SDK 那份受 LICENSE AGREEMENT 约束；转写内容只作本地检索核对，不并入本仓库正文、不随公开文档站发布。
4. **隐私**：不写相机序列号、MAC、真实 GUID、原始 pcap、用户名路径、Wi-Fi 密码明文或配对密钥。
5. **不假称验证 / 不外推机型**：非 A 级标注核实状态；α6700 语义未经 A7C 实机差分不得套用。

详见 [00 §6](docs/00-overview.md#overview-redlines) 与 [CODE_MAP.md §5](CODE_MAP.md)。

## 状态

文档为**整理基线**，不包含实现代码。A7C 上仍待实测的项集中在 [10 §7](docs/10-hardware-and-verification.md#hw-todo)（RemoteTransfer 四码、`0xD213` 合焦门控、`focalFrameInfo` 布局、Picture Profile 语义、5 GHz 吞吐、DHCP 租约与长连保活等）。新增事实请同时更新对应功能域文档、`INDEX.md` 主题速查与 `CODE_MAP.md` 来源对照，并标注来源、机型与核实状态。
