# 10 · 机型差异、实测基线与核实方法

> 分类：元文档 / 机型与验证（hardware & verification）
> 依据：A7C 2.03 本机真机取证、A7C 2.02 第三方抓包与实测、α6700 第三方实测手册、只读规格报告与枚举表
> 核实状态：A 级均为本机/明确实机；C 级为第三方或跨机型
> 索引：[INDEX.md](../INDEX.md) · [CODE_MAP.md](../CODE_MAP.md)

<a id="hw-matrix"></a>
## 1. 机型 / 固件矩阵

| 机型 | 固件 | 资料性质 | 已确认的关键事实 |
|---|---|---|---|
| **ILCE-7C（A7C）** | **2.03（用户本机）** | A 级：抓包、`adb`、`dumpsys`、属性 dump、取景/拍摄实测 | 免配对（`X_PTP_PairingNecessity=Unnecessary`）、`0x9202` 需按序、`GetDeviceInfo` 303 B、`0x9209 [0]` 96–97 项、5 GHz 5825 MHz 热点、`GetObject 0xFFFFC002` 可连续出帧、约 124 s 网络回收、约 1 MB/s 吞吐 |
| ILCE-7C（A7C） | 2.02（第三方参考机 / 抓包） | C 级 | `Necessary` 配对、随机 GUID 被拒 `InitFail reason=1`；机身模组 BLE 服务无 `CC08`；DLNA 只暴露 JPG |
| ILCE-6700（α6700） | 第三方实测 | C 级 | RemoteTransfer 四码、Picture Profile / Creative Look 全码表、BLE `CC08`/`CC09`、SSH 22 访问认证、`0x9212` 锁机身 |

**核心规则**：α6700 的码值语义**不可外推到 A7C**；已核实反例见 [05](05-device-properties.md) §5（`0xD201`、`0xD21D`、`0xD21F`、`0x500E`）。A7C 2.02 与 2.03 的配对行为也不同。

<a id="hw-baseline"></a>
## 2. A7C 2.03 实测基线（A 级）

| 项 | 实测值 |
|---|---|
| `dd.xml` / `DigitalImagingDesc.xml` | `friendlyName=ILCE-7C`、`X_PTP_Versions=3.00`、`X_PTP_PairingNecessity=Unnecessary`、固件 2.03；无 `X_SSH_Support` |
| `InitCommandRequest` → Ack | 随机 GUID 直接通过；`connectionNumber` 随机；相机名 `ILCE-7C`；无确认弹窗 |
| 会话顺序 | `OpenSession(1)` → `0x9201 [1]` → `[2]` → `0x9202 [300]` → `[3]`，各步 `0x2001`；漏 `0x9202` 返回 `0xA101` |
| `0x9202 (300)` DataIn | 260 B（另一会话 258 B）；`0x9201` 各阶段 DataIn 8 B |
| `GetDeviceInfo (0x1001)` | 303 B；31 项操作、15 项事件、标准 `devicePropertiesSupported` 为空 |
| `0x9209 [0]` 全量 | 3626 B = 8 B 头 `[97,0]` + 97 条；另一次 3105 B / 96 条；可写 30–31 项、`GetSet=1` 48 项；16 项在 139 码表外 |
| `0x9209 [1]` 增量 | 首次 2805 B = 头 `[89,0]` + 89 条；无变化 8 B = 头 `[0,0]` |
| PostView / 文件 | JPEG ≈ 0.6–0.9 MB；ARW ≈ 23.6 MB（压缩）/ 48–50 MB（未压缩） |
| 取景 | `GetObject 0xFFFFC002` 一次会话 1617 次轮询；实测可连续出帧 |
| 网络 | 相机热点 5 GHz / 5825 MHz；约 124 s 被系统回收；约 1 MB/s 吞吐 |
| 长连复测（2026-12-31 05:43） | 连接 `05:43:17` → 掉线 `05:45:20`（**123 s**）；掉线后热点仍在扫描结果、`192.168.122.1:15740` 仍可探测 → **相机未关 Wi-Fi**，是荣耀 WLAN+ 智能选网 `locally_generated=1` 切回家 Wi-Fi；`leaseDuration=86400`；3 次重抢均弹确认框后 `join timeout`（[09](09-connection-layer.md) §3.1） |

<a id="hw-conflicts"></a>
## 3. 已知矛盾与出处优先级

| 冲突 | 采用的结论 |
|---|---|
| `0x9209` 数据集「无总计数」 vs 实机 8 B 头 | **以 A7C 2.03 实机为准**：有 `u32 recordCount + u32 reserved`（[05](05-device-properties.md) §1） |
| `0xD215` 是否被置 bit15 | 此前「A7C 不置位」结论已撤回：当时相机根本没出片，`0x0000` 是正确状态；以事件 + `0x9209 [1]` 为准（[07](07-liveview.md) §2） |
| `0x920C` 释放句柄是否为不出片根因 | 真机证伪，不是根因（[06](06-controls-and-shooting.md) §4.3） |
| DLNA `SortCriteria` 空 vs `-dc:title` | 固件反汇编支持降序，但真机曾出现非空 SortCriteria 致 `Browse` 失败 → **自适应**：失败退回空值 + 尾部倒读（[08](08-media-transfer.md) §4） |
| `X_GetContentList` 是否存在 | A7C 2.03 `XPlsDesc.xml` 无此 action，取源码/实机结论，不取上游文档残留 |
| 白平衡 `0x8010/0x8011` 是 SHADE 还是 CLOUDY | 第三方文档与实现相反 → 以实机 enum 为准，不写死到 A7C |
| 蓝牙唤醒是否已移除 | 第三方 README 残留旧文字与当前源码冲突 → 取源码 |
| 官方 PDF 是否含原生码表 | 4 份 PDF 全流检索 `D296`/`0xD2E8`/`SDIO_`/`0x9207` 均无命中 → 原生码值**不来自官方公开资料** |

<a id="hw-official"></a>
## 4. 官方公开资料与本项目的关系

| 官方资料 | 性质 | 用途 |
|---|---|---|
| Camera Remote SDK 2.02.00 | 高层 C++ API，面向 PC；ILCE-7C 在支持列表 | 仅作功能/属性语义对照 |
| Camera Remote Command 2.02.00 | Sony 对 ISO 15740 PTP 的专有扩展，含 `SDIO_*` 命令名与语义；2024 年起支持 PTP-IP | 最接近协议层的官方出处，但需选地区 → 同意许可 → 填登记表发放，**无静态直链** |
| Camera Remote API beta v2.40 | HTTP/JSON + SSDP，已下架，A7C 不兼容 | 不采用（与 PTP/IP 不同机制） |

原生码表（139 属性码 / 33 操作码 / 31 控制码 / 26 事件码 / 37 响应码）来自对官方 App 的 **clean-room 只读枚举表**，以及第三方开源实现在真机上的观察。

<a id="hw-legend"></a>
## 5. 核实状态图例

| 标记 | 含义 | 使用规则 |
|---|---|---|
| **A · 实机抓包 / 属性 dump** | 用户在 A7C 2.03 上的抓包、`GetDeviceInfo`/`0x9209` dump、`adb`/`dumpsys` 日志 | 可直接作实现依据，注明日期与固件 |
| **B · 只读枚举与规格报告** | 枚举表（76 类 / 1139 项）、只读规格报告 | 码值可靠；「是否支持」须用 A 级核对 |
| **C · 第三方开源实现与实测** | α6700 手册、A7C 2.02/2.03 第三方项目 | 借协议事实与工程思路；**跨机型一律「待实测」** |
| **D · 官方公开资料** | 三套官方 PDF | 仅作功能/属性语义对照；不含原生码表 |
| **待实测** | 有依据但未经 A7C 实机验证 | 不得写「真机通过」 |

<a id="hw-method"></a>
## 6. 验证方法论（`0x9209` 差分探测，C 级）

第三方在 α6700 上验证扩展属性语义的标准流程，可复用于 A7C：

1. 用 USB-C `PC Remote` 模式或 Wi-Fi PTP/IP 连上相机；
2. 抓一份基线全量 `0x9209` dump；
3. 在机身上**只改一个**设置（如 PP1 → PP2、HLG Still = On）；
4. 再 dump `0x9209`，差分比较属性码、数据类型、`getSet`、`isEnabled`（`0/1/2`）、`currentValue`、`enumValues`；
5. 用得到的实机值替换任何来自 α6700 的猜测。

配套工程注意：USB Bulk 端点缺失通常是因为机身 USB 模式不是 `PC Remote`；Android 10+ SAF 覆写需 `"wt"` 截断模式，否则残留尾部字节破坏 JSON 解析。

<a id="hw-todo"></a>
## 7. A7C 上仍待实测的清单

| 项 | 出处等级 | 待确认内容 |
|---|---|---|
| `0x923B`–`0x923E` RemoteTransfer | C | A7C 2.03 的 31 项 `operationsSupported` 是否含这 4 码；若含则按 [08](08-media-transfer.md) §3 实现 |
| `0xD213` 合焦门控 | C（三方交叉一致） | 替换固定半按延时后连拍两张是否均出片 |
| `0x9212` 机身锁 | C + A 侧证 | LCD 有无「导入中」；诊断流程结束后是否发了 `mode=0` |
| `focalFrameInfo` 完整布局 | C | A7C 帧头长度（16 B / 8 B / 原始 SOI）与坐标类型 |
| `0x9209` 其它 FormFlag | B | `DateTime`/`FixedLengthArray`/`RegularExpression`/`ByteArray`/`LongString` 的附加布局 |
| mode 3 次级枚举 | C | A7C 是否出现 `u16 < 0x0200` 的次级列表 |
| Picture Profile / Creative Look 码表 | C（α6700） | A7C 是否同码同义（**必须差分探测**） |
| 5 GHz 吞吐上限 | C（自述） | A7C 原厂 P2P 热点 5 GHz 实际吞吐 |
| ~~DHCP 租约与掉线~~ | **A 已定论** | 2026-12-31 实测 `leaseDuration=86400`（24 h），**排除** 120 s 租约假设；详见 [09](09-connection-layer.md) §3.1 |
| ~~`WifiLock` + 4 s 哨兵长连~~ | **A 已定论** | 2026-12-31 复测：123 s 节点掉线，3 次重抢均弹系统确认框、无人确认 → `join timeout`，未抢回；`WifiLock` 挡不住 ROM 智能选网。详见 [09](09-connection-layer.md) §3.1 |
| 接入点优先级 / 自动连接对掉线的影响 | **A 待复测** | 2026-12-31 12:33 排查：WLAN+ 界面已关但仍切网；相机热点优先级 1（最低）、`he` 为 2，「设置网络连接方法=自动连接」。已将相机热点优先级调到 10，待 ≥5 min 长连验证 123 s 周期是否消失（[09](09-connection-layer.md) §3.2） |

<a id="hw-excluded"></a>
## 8. 不采用的路线

- 机身模组、固件内存补丁、固件符号/偏移、第三方固件运行库（超出「纯客户端」路线且触及 clean-room 红线）；
- 任何 GPL-3.0 源码、注释、命名、资源文件；
- 官方 App 的 `DeveloperID`、鉴权常量、APK 签名证书、原生库；
- 用 AI 判断代替人的真机验证。
