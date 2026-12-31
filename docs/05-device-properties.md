# 05 · 设备属性系统与数据集二进制格式

> 分类：控制面 / 状态与设置（device properties）
> 依据：A7C 2.03 实机 `0x9209` dump 与解码；只读枚举表（139 属性码、22 数据类型、9 值域形式）；第三方 α6700 差分探测手册（Picture Profile / Creative Look）
> 核实状态：数据集头与记录布局为 **A 级（A7C 2.03 实测）**；139 码表为 B 级；α6700 语义为 C 级且**不可外推**
> 索引：[INDEX.md](../INDEX.md) · [CODE_MAP.md](../CODE_MAP.md)

<a id="props-dataset"></a>
## 1. 读取：`SDIO_GetAllExtDevicePropInfo (0x9209)`

参数 `[0]` 全量、`[1]` 增量（`0xC203` 事件后刷新变更项）。DataIn 为**8 字节数据集头 + 顺序拼接的若干条记录**（全 LE）：

```
+0   u32   recordCount     记录条数
+4   u32   reserved        2.03 实测恒为 0
+8   ...   记录 1、记录 2 …
```

> **实测纠错**：外部只读规格报告把该数据集描述为「无总计数」，与 A7C 2.03 不符。实机：`[0]` 全量 3626 B = 头 `[97, 0]` + 97 条记录，解析完恰好耗尽；`[1]` 增量首次 2805 B = 头 `[89, 0]` + 89 条，无变化时 8 B = 头 `[0, 0]`、0 条记录。**以实机为准**。

每条记录：

```
+0   u16   EnumDevicePropCode
+2   u16   EnumDataType
+4   u8    EnumGetSet
+5   u8    EnumIsEnable
+6   DefaultValue       \ 按 DataType 读取；STR 时为 PTPString
+..  CurrentValue       /  （u8 字符数 n + 2n 字节 UTF-16LE；此时数值字段为 -1）
+..  u8    EnumFormFlag
       0 None        ：记录结束
       1 Range       ：Min, Max, StepSize（各按 DataType）
       2 Enumeration ：u16 setCount + setCount × value（可设值）
                       + u16 getSetCount + getSetCount × value（可取值）
```

- 解析按 `EnumDataType` 决定值宽度；数组类型为 `u32 count + count × 元素`；`0xFFFF (STR)` 读 PTPString。
- `Enumeration` 的列表与 `Range` 的 Min/Max/Step 都用该记录的 `EnumDataType` 编码，**不是固定 32 位**。
- 数据集是紧邻拼接的字节流，**不要**按 C 结构体 padding/对齐假设读取。
- 2.03 全量 dump 只出现 `FormFlag 0/1/2`；`DateTime`/`FixedLengthArray`/`RegularExpression`/`ByteArray`/`Undefined`/`LongString` 的附加布局**待实测**（现有实现按「仅 FormFlag 字节、无附加载荷」宽容保留）。
- 未知 FormFlag、截断记录或非法枚举值按协议格式错误处理；若真机返回额外尾部字段，按 fixture 补宽容解析。
- 客户端缓存为 `属性码 → 属性记录` 映射；收到事件只刷新变化的条目。

### 1.1 多机型容错：mode 3 次级枚举（C 级，α6700）

`FormFlag == 2` 时，较新机型会在主枚举表后追加**第二组「当前启用选项」枚举**。判定方法：peek 下一个 `u16`，若 `< 0x0200`（合法属性码为 `0x5xxx`/`0xDxxx`），则读次级列表并**优先采用**。A7C 2.03 的 97 条 dump 未触发此分支，属多机型兼容项。

<a id="props-write"></a>
## 2. 写入：`SDIO_SetExtDevicePropValue (0x9205)`

- `params = [devicePropCode]`，`dataPhase = 2`，DataOut 载荷为按 `EnumDataType` 编码的 LE 值字节（字符串为 PTPString）。
- 写入前参考记录的 `EnumGetSet`（是否可写）与 `EnumIsEnable`（当前是否可用）；不可写/不可用时 UI 应禁用。
- **写入时序（C 级，α6700 实测）**：写后约 80 ms 重取 `0x9209` 让依赖属性变为可用；连续写间隔 20–25 ms；批量写（如 Creative Look 8 个滑块）按依赖顺序 + settle-poll（最多 `6 × 100 ms`）。
- 写入成功后属性可能通过 `0xC203` 异步刷新；**以事件后的 `0x9209 [1]` 结果为准**，不要仅凭请求成功改本地 UI。
- 写入被拒时按响应码分流：`0x2019`/`0x2017` 忙、`0x200F` 拒绝访问、`0x201C` 值无效、`0x201D` 参数无效、`0x200A`/`0x2005` 不支持；「返回 OK 但值未变」需 settle-poll 检出并告警。

<a id="props-enums"></a>
## 3. 相关枚举

| 枚举 | 取值 |
|---|---|
| `EnumDataType`（22 项） | `0 Undefined`；`1 INT8` `2 UINT8` `3 INT16` `4 UINT16` `5 INT32` `6 UINT32` `7 INT64` `8 UINT64` `9 INT128` `10 UINT128`；`0x4001..0x400A` 对应数组；`0xFFFF STR` |
| `EnumGetSet` | `0 Get` / `1 GetSet` / `2 Undefined` |
| `EnumIsEnable` | `0 False` / `1 True` / `2 DispOnly` / `3 Undefined` |
| `EnumControlType` | `129 Button` / `130 Notch` / `131 Lock` |
| `EnumFormFlag`（9 项） | `0 None` `1 Range` `2 Enumeration` `3 DateTime` `4 FixedLengthArray` `5 RegularExpression` `6 ByteArray` `254 Undefined` `255 LongString` |

宽度：标量 1/2/4/8/16 字节；数组元素同其标量类型；字符串 `u8 n + 2n` 字节。

<a id="props-keycodes"></a>
## 4. 关键属性码

参考表 139 项（`0xD2xx` 占 120）；**A7C 2.03 实机 `0x9209 [0]` 返回 96–97 项（随相机状态浮动）**：一次 3626 B / 97 项（可写 31、`GetSet=1` 48 项，其中 81 项在参考表内、16 项在表外如 `0xD268`/`0xD269`/`0xD26B`–`0xD270`/`0xD279`–`0xD280`），另一次 3105 B / 96 项（可写 30）；`0x0000` 未出现在真机 dump。**能力判断以相机实际上报集合与 `recordCount` 为准，不要假设固定 139 或 97 项。**

### 4.1 拍摄与曝光

| 码 | 名称 | 码 | 名称 |
|---|---|---|---|
| `0x5005` | White Balance | `0xD20D` | Shutter Speed |
| `0x5007` | F-Number | `0xD203` | Image Size |
| `0x500A` | Focus Mode | `0xD21E` | ISO Sensitivity |
| `0x500E` | Exposure Program Mode | `0xD21D` | Movie Recording State |
| `0x5010` | Exposure Bias Compensation | `0xD223` | Date/Time Setting |
| `0x5013` | Still Capture Mode | `0xD200` | Flash Compensation |
| `0xD201` | Dynamic Range Optimizer | `0xD211` | Aspect Ratio |
| `0xD24C` | FocalPosition | `0xD20E` | Battery Level Indicator |

### 4.2 取景、回放与状态

| 码 | 名称 | 说明 |
|---|---|---|
| `0xD213` | Focus Indication | 合焦指示：`2` AF-S 合焦锁定、`5` AF-C 追踪、`6` AF-C 合焦；`3`/`7` 低对比未合焦（见 [06](06-controls-and-shooting.md) §4） |
| `0xD215` | Shooting File Info | `bit15` 就绪，`bits0..14` 为待取文件数；`0` 空闲，非 0 且无 bit15 表示处理中 |
| `0xD221` | LiveView Status | 取景开关/可用状态 |
| `0xD278` | LiveView URL | HTTP 取景流地址 |
| `0xD295` | Contents Transfer Enable Status | 内容传输模式是否生效 |
| `0xD264` | Remote Control Restriction Status | 遥控受限状态 |
| `0xD296` | WiFi Power OFF Enable Status | 机身「常時接続」状态镜像（见 [09](09-connection-layer.md) §7） |
| `0xD25B..0xD260` | Zoom 系列状态 | `0xD25D` 变焦条信息：高 8 位倍率、bits16–23 整数、低 16 位小数 |
| `0xD235` | NearFarEnableStatus | 手动对焦可用状态（值 3 通常表示可用，待实测） |

完整 139 项名称表见 [appendix-codes.md](appendix-codes.md) §6；约 45 个属性取值枚举的索引见 §13。

<a id="props-modeldiff"></a>
## 5. 机型差异：属性码语义不可外推（重要）

同样的码在不同机型可能表示完全不同的设置。已核实的冲突：

| 码 | α6700（C 级） | A7C 2.03（A 级 dump） |
|---|---|---|
| `0xD201` | D-Range Optimizer（`enum=[0x1,0x1F,0x11..0x15]`）；老机型曾作曝光模式 | Dynamic Range Optimizer |
| `0xD21D` | Drive Mode | Movie Recording State（`Range 0..2`，DispOnly） |
| `0xD21F` | Recording State（`1` idle / `2` recording；老式 `0/1`） | FELock |
| `0x500E` | 曝光模式判定首选：Still `0x00020003`、Auto `0x00048000`、SCN `0x00058011..0x00058017`、Movie `0x00078051`/`0x00078054`、S&Q `0x00098059` | dump 中 enum 含 `0x78050`、`0x98059` 等，**值集合不同** |

→ **实现规则**：曝光/拍摄模式判定优先 `0x500E`，`0xD201` 只作兜底；任何 α6700 语义在 A7C 上必须实机差分核对后才能使用。

<a id="props-extended"></a>
## 6. α6700 差分探测得到的扩展语义（C 级，仅作方法论与候选）

第三方在 α6700 用「改一个机身设置 → 再 dump `0x9209` → 差分属性码/类型/GetSet/IsEnable/当前值/枚举」的方式，映射出整组扩展属性：

- **Picture Profile**：槽位 `0xD23F`（`0x00` Off、`0x01..0x06` PP1–6、`0x0A` PP10/HLG2、`0x0B` PP11/S-Cinetone、`0x41..0x44` PPLUT1–4 仅 Movie/S&Q）；用户 LUT `0xD0CC`（`0x01..0x10`）；25 个子参数 `0xD0E0`–`0xD0F8`（Black Level、Gamma、Knee、Color Mode、Saturation、Color Depth、Detail 等）；状态位 `0xD107`/`0xD108`；复制槽 `0xD0F9`。
- **Creative Look**：`0xD0FA`–`0xD102`（基础 look + 8 个滑块 Contrast/Highlights/Shadows/Fade/Saturation/Sharpness/SharpnessRange/Clarity），结构签名 `-9..9, -9..9, -9..9, 0..9, -9..9, 0..9, 1..5, 0..9`；`CustomLook` 优先 `0xD0C8`。
- **互斥与阻塞**：Picture Profile ≠ Off 时 Creative Look 锁定（`en=0`）、DRO/Auto HDR 固定 Off；HLG Still (`0xD15D=2`) 与 Log Shooting (`0xD03C`/`0xD196`) 会锁 `0xD23F`/`0xD0FA`；录制中 (`0xD21F`)、Auto/SCN 模式、PPLUT 在静态模式等均有专属检测与用户提示。
- **白平衡序列**：先写 `0x5005`（AWB `0x0002`、DAYLIGHT `0x0004`、SHADE `0x8010`、CLOUDY `0x8011`、INCANDESCENT `0x0006`、KELVIN `0x8012`/`0x8007` 等，按实机 enum 匹配）→ 80 ms 后重取让 `0xD20F ColorTemp` 可用 → 写 `0xD21C` (A-B, 0.5 步) 与 `0xD210` (G-M, 0.25 步，α6700 实测**负=洋红、正=绿**，与部分 App 领域模型相反)。

**红线**：以上码值与取值只能作为「同属 Sony SDIO 扩展、可能存在」的候选清单，A7C 是否有同码同义**必须实机差分确认**；本仓库不据此下写任何属性。

<a id="props-widths"></a>
## 7. 辅助：类型宽度解析

- `0x9209` 记录与 `0x9205` 写入共用同一 `EnumDataType` 宽度表；字符串按 PTPString 读写。
- 多字节数值按类型宽度读取并做符号扩展。
- 未知属性码回退显示 `Unknown(0x....)`，不猜测语义、不阻断解析。
