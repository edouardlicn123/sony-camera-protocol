# 07 · 实时取景、PostView 与辅助数据流

> 分类：媒体面 / 取景与预览（liveview & postview）
> 依据：只读规格报告（LiveView 两条路径、PostView、设置文件、辅助流、标准数据集）；A7C 2.03 实机取景；第三方 α6700 帧解析与差分探测方法论
> 核实状态：帧头/PostView 链路为 A+B 级；focalFrameInfo 完整布局、α6700 三档解析为 C 级（A7C 待实测）
> 索引：[INDEX.md](../INDEX.md) · [CODE_MAP.md](../CODE_MAP.md)

<a id="liveview-paths"></a>
## 1. LiveView 的两条独立路径

### 1.1 HTTP 连续流（遥控主画面）

- **URL 来源**：① 设备描述（`dd.xml` / `DigitalImagingDesc.xml`）的 LiveView 地址字段；② 属性 `0xD278 LiveView URL`（推荐会话初始化后读取）。
- **启动条件**：`LiveViewStatus (0xD221) == LiveViewSupportAndEnable` 且 URL 非空。
- **HTTP 请求**：`GET <url>`，头 `Connection: close`，须返回 `200`；请求应绑定到相机 Wi-Fi 对应的 `Network`（见 [09](09-connection-layer.md) §2）。
- **帧格式**：响应体为连续帧，每帧以 **16 字节头**（4 × `u32 LE`）开始：

```
+0   u32  offsetToLiveViewImage     JPEG 相对帧起始的偏移
+4   u32  liveViewImageSize         JPEG 字节数
+8   u32  offsetToFocalFrameInfo    对焦/人脸信息偏移
+12  u32  focalFrameInfoSize        对焦信息字节数
+16  ...  保留/填充（直至第一个偏移指向的数据）
+..       JPEG 图像
+..       focalFrameInfo
```

- 帧总长按 `min(offsetToLiveViewImage, offsetToFocalFrameInfo) - 16 + liveViewImageSize + focalFrameInfoSize` 计算。
- 客户端只保留**最新一帧**（队列长度 1），避免积压；帧率受 Wi-Fi 带宽与相机输出限制。

### 1.2 PTP/IP 命令通道单帧（`GetObject 0xFFFFC002`）

- 请求 `GetObject (0x1009)`，参数 `[0xFFFFC002]`，DataIn 返回与 §1.1 **同格式**的「16 B 帧头 + JPEG + focalFrameInfo」。
- **A7C 2.03 真机确认**（2026-12-29）：取景页经该路径连续取帧并显示；一次会话 1617 次轮询。
- 常见轮询间隔约 33 ms（≈30 fps）节流；带宽有限时按实际响应速度自适应。
- 需要 `0xD221 == LiveViewSupportAndEnable`。
- **三档解析兜底（C 级，α6700）**：① JPEG 直接在 offset 0（SOI 开头）；② 标准 `u32 jpegOffset + u32 jpegSize` 头；③ 扫描 `FF D8 FF` SOI 与 `FF D9` EOI。实现宜零拷贝切出切片，避免每帧复制约 100 KB。
- 实际帧头长度（16 B / 8 B / 原始 SOI）在 A7C 上**待抓包记录**，解析端应兼容三档。

### 1.3 focalFrameInfo 结构（摘要，A7C 待实测）

- 头部：`u16 sequence` + `u8 coordinateType` + 5 字节保留。
- 随后依次：AF Lock 状态、焦点范围框（AF range）、AF 框、人脸框、追踪框、箭头信息。
- 每个框区：`u32 图像宽` + `u32 图像高` + `u16 框数` + 框数组；每框含 `s16 类型`、4 个 `u32` 坐标（LE）。
- 坐标类型见枚举表中的 `EnumCoordinateType`；字段偏移随机型固件变化，解析宜宽松、未知类型跳过。

<a id="liveview-postview"></a>
## 2. PostView（新拍照片预览）

- 状态：`ShootingFileInfo (0xD215)` `bit15 (0x8000)` 表示有拍完待取的文件，`bits0..14` 为待取文件数（**不是文件 ID**；`0` 空闲，非 0 且无 bit15 表示相机仍在处理；RAW+JPEG 算 1 次拍摄产出 2 个文件）。
- **触发以 `0xD215` 属性变化事件为准**：官方 App 收到 `0xC203` → `0x9209 [1]` 刷新 → 仅当 `bit15` 置位才对 `0xFFFFC001` 发 `GetObjectInfo`，再用 `GetPartialObject (0x101B)` 分片下载，完成或取消后发 `SDIO_FreeObjectHandle (0x920C)`。官方不会在未置位时轮询 `GetObjectInfo`。

```
GetObjectInfo [0xFFFFC001]                    → 空 = 尚未生成；否则文件名/大小/格式
GetPartialObject [0xFFFFC001, offset, size]   → 分片（A7C 1 MB 步长；常见 512 KB）
SDIO_FreeObjectHandle (0x920C)
```

- 相机空闲时 `GetObjectInfo(0xFFFFC001)` 返回 `0x2001 OK` + 空数据；拍完返回真实 ObjectInfo。
- 200 ms 轮询 `GetObjectInfo` 只能作**兜底**，且判定须与 `0xD215` 一致；**不得把「控制指令 OK」当作「已拍摄」**。
- 下载可取消（丢弃当前分部并释放句柄）；写入本地后可按需要写 EXIF GPS。
- **A7C 实测体积/吞吐**：JPEG ≈ 0.6–0.9 MB；ARW ≈ 23.6 MB（压缩）/ 48–50 MB（未压缩）；Wi-Fi 实测约 1 MB/s。

<a id="liveview-settings"></a>
## 3. 设置文件

- 句柄 `0xFFFFC004` 相机设置文件、`0xFFFFC005` FTP 设置文件。
- 读：`GetObjectInfo` → `GetObject [handle]`；写：`GetObjectInfo` → `SendObject [handle]`（DataOut 整文件回传）。
- 结果通知事件 `0xC209` / `0xC20A`；结果码映射 `1→-1, 2→0, 3→1, 4→2, 5→3`。
- FTP 设置文件密码：`SDIO_SetFtpSettingFilePassword (0x920F)`，参数 `[1]` + DataOut 密码字节。

<a id="liveview-aux"></a>
## 4. 事件驱动的辅助流

| 接口 | 触发 / 流程 | 载荷摘要 |
|---|---|---|
| Caution 提示 | `0xC204` → `SDIO_GetCautionInfo (0x920A) [id]` | `u16 type, u16 layout, u16 language` + 5 个 UTF-8 字符串 |
| 显示字符串表 | `0xC20F` → `SDIO_GetDisplayStringList (0x9215) [type]`（`All=0`）；需 `operationsSupported` 含 `0x9215` | `u32 skip, u32 offset` → 跳至 offset 后 `u16 listCount`；每项 `u32 listType, u16 dataType, u16 itemCount + (value + u16 utf8Len + UTF-8)` |
| 对焦标尺 | `0xC207` → `SDIO_GetFocalMarkerInfo (0x920D)` | `u8 unitType`（`129 = "m"`）+ `u32 count` + `count × (u16 labelName, u16 position, u16 resolution)`；`labelName=65534` 表示 `∞` |

<a id="liveview-keepalive"></a>
## 5. 取景与保活的关系

- 取景轮询本身是高频 PTP 会话活动（约 15–30 Hz）；实测即便有 `GetObject(0xFFFFC002)` 与 `MulticastLock`，无互联网热点仍可能约 2 分钟被系统回收 → **流量保活不能替代网络层保活**（见 [09](09-connection-layer.md) §3）。
- 事件驱动的属性刷新可把空闲轮询降到 **3.5 s**（α6700 实测），该间隔也被用作 App 活跃时的相机侧会话活动周期；读 `0xD296` 呈现「常时连接」状态但不写它。
- 取景轮询必须与控制事务共用同一串行队列/actor，需要时用「暂停轮询后独占执行」保护拍摄序列（[03](03-transactions-and-events.md) §6）。

<a id="liveview-datasets"></a>
## 6. 标准 PTP 数据集结构（辅助解析）

**DeviceInfoDataset（`0x1001`，A7C 2.03 实测 303 B）**

```
+0   u16  StorageID
+2   u32  PTPVersion
+6   u16  Extensions
+8   PTPString Manufacturer / Model / DeviceVersion / SerialNumber
     u16  FunctionalMode
     5 × (u32 count + u16[])   // OperationsSupported, EventsSupported,
                               // DevicePropertiesSupported, CaptureFormats, ImageFormats
     PTPString Manufacturer / Model / DeviceVersion / SerialNumber
```

**ObjectInfoDataset（`0x1008`）**

```
+0   u32 storageID          +4  u16 format           +6  u16 protectionStatus
+8   u32 compressedSize     +12 u16 thumbFormat      +14 u32 thumbSize
+18  u32 thumbWidth         +22 u32 thumbHeight      +26 u32 imageWidth
+30  u32 imageHeight        +34 u32 bitDepth         +38 u32 parentObject
+42  u16 associationType    +44 u32 associationDesc  +48 u32 sequenceNumber
+52  PTPString filename / captureDate / modificationDate / keywords
```

**ObjectPropDescDataset（`0x9802`）**

```
+0   u16 objectPropCode     +2  u16 dataType        +4  u8  getSet
+5   defaultValue（按 dataType）
+..  u32 groupCode          +.. u8  formFlag
     随后按 formFlag 追加 Range / Enumeration / FixedLengthArray / RegularExpression / ByteArray
```
