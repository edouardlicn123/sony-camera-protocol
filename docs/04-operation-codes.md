# 04 · 操作码、能力探测与特殊对象句柄

> 分类：控制面 / 业务操作（operation codes）
> 依据：只读枚举表（33 项操作码、6 项特殊句柄）；A7C 2.03 实机 `GetDeviceInfo` 与抓包；第三方 α6700 实测的 RemoteTransfer 四码
> 核实状态：`0x1000`/`0x9200`/`0x9800` 段为 B 级（码值可靠）；`0x923B`–`0x923E` 为 C 级（α6700 实测，A7C 待实测）
> 索引：[INDEX.md](../INDEX.md) · [CODE_MAP.md](../CODE_MAP.md)

<a id="opcodes-capability"></a>
## 1. 能力探测优先

操作码是**枚举定义**，不等于某机型支持。实现顺序应为：

1. `GetDeviceInfo (0x1001)` → `operationsSupported`（A7C 2.03 实测 31 项）；
2. `SDIO_GetExtDeviceInfo (0x9202) [300]` → 支持的属性码 / 控制码清单；
3. 只有出现在清单里的操作码才下发；未出现时降级或提示不支持。

A7C 2.03 的 31 个操作码列表尚未逐项核对 `0x923B`–`0x923E`，因此 RemoteTransfer 路径在该机型上仍属**待实测**。

<a id="opcodes-standard"></a>
## 2. 标准 PTP 操作（0x1000 段）

| 码 | 名称 | 参数 / 载荷 | 用途 |
|---|---|---|---|
| `0x1001` | GetDeviceInfo | 无 | DataIn 设备能力数据集（[07](07-liveview.md) §6） |
| `0x1002` | OpenSession | `[1]` | 标准会话打开 |
| `0x1003` | CloseSession | 无 | 关闭会话 |
| `0x1004` | GetStorageIDs | 无 | `u32 count + count × u32 StorageID` |
| `0x1005` | GetStorageInfo | `[storageId]` | 枚举定义，实测未用 |
| `0x1006` | GetNumObjects | — | 枚举定义，实测未用 |
| `0x1007` | GetObjectHandles | `[storageId, 0, assocHandle]` | `u32 count + count × u32 handle` |
| `0x1008` | GetObjectInfo | `[objectHandle]` | 标准 ObjectInfo 数据集 |
| `0x1009` | GetObject | `[objectHandle]` | DataIn 原始对象；特殊句柄见 §5 |
| `0x100A` | GetThumb | `[objectHandle]` | DataIn JPEG 缩略图 |
| `0x100D` | SendObject | `[objectHandle]` + DataOut | 整文件回传（设置文件） |
| `0x101B` | GetPartialObject | `[handle, offsetLo, size]` | 分片下载（A7C 客户端 1 MB 步长；常见 512 KB） |

> `DeleteObject (0x100B)` 在 A7C Wi-Fi 链路上是否被接受**待实测**；据官方 App 行为观察，A7C 的 MTP 传输链未暴露删除入口。

<a id="opcodes-sdio"></a>
## 3. Sony SDIO 扩展（0x9200 段，枚举表 16 项）

| 码 | 名称 | 参数 / 载荷 | 用途 |
|---|---|---|---|
| `0x9201` | SDIO_Connect | `[phase{1,2,3}, 0, 0]` | 初始化三阶段（[02](02-handshake-and-session.md)） |
| `0x9202` | SDIO_GetExtDeviceInfo | `[300]`（A7C）/ `[0x012C]`（α6700 V3）/ `[0x00C8]`（V2） | 能力清单 |
| `0x9205` | SDIO_SetExtDevicePropValue | `[devicePropCode]` + DataOut 值 | 写相机设置（[05](05-device-properties.md)） |
| `0x9207` | SDIO_ControlDevice | `[controlCode]` + DataOut 值 | 按键/变焦/触控（[06](06-controls-and-shooting.md)） |
| `0x9209` | SDIO_GetAllExtDevicePropInfo | `[0 全量 / 1 变更]` | 批量读属性数据集（[05](05-device-properties.md)） |
| `0x920A` | SDIO_GetCautionInfo | `[cautionInfoId]` | 读警告文案 |
| `0x920B` | SDIO_RequestInhibitReason | — | 枚举定义 |
| `0x920C` | SDIO_FreeObjectHandle | 无 | 释放对象句柄（[08](08-media-transfer.md)） |
| `0x920D` | SDIO_GetFocalMarkerInfo | 无 | 对焦标尺信息 |
| `0x920F` | SDIO_SetFtpSettingFilePassword | `[1]` + DataOut 密码 | FTP 设置文件密码 |
| `0x9210` | SDIO_OpenSession | `[1, functionMode]` | MTP 模式会话（`0` 遥控 / `1` 内容传输） |
| `0x9211` | SDIO_GetPartialLargeObject | `[handle, offLo, offHi, 0x300000]` | 大文件 3 MB 分片 |
| `0x9212` | SDIO_SetContentsTransferMode | `[selectType, mode, additionalInfo]` | 内容传送模式（[08](08-media-transfer.md) §2） |
| `0x9213` | SDIO_GetDeviceLog | — | 枚举定义 |
| `0x9215` | SDIO_GetDisplayStringList | `[displayStringListType]` | 显示字符串表 |
| `0x9219` | SDIO_GetPartialLargeObjectForShortVideos | `[handle, offLo, offHi, size, isLastSplit]` | 短视频分片 |

> `0x920E` 在部分参考机初始化序列中出现，名称与语义**待实测**。
> 未实现的辅助操作码（`0x920A`/`0x920B`/`0x920D`/`0x920F`/`0x9211`/`0x9213`/`0x9215`/`0x9219`）均为「有依据、未落地」，字段布局见 [07](07-liveview.md) §6 与 [08](08-media-transfer.md)。

<a id="opcodes-remotetransfer"></a>
## 4. Sony RemoteTransfer 四码（0x923B–0x923E，C 级）

**非阻塞传输路径**：握手照常 `SDIO_Connect 1/2` → `0x9202` → `SDIO_Connect 3`，**不发 `0x9212`**，相机保持可拍摄。判定条件是 `GetDeviceInfo.operationsSupported` 同时含这四个码。

| 码 | 名称 | 参数 | 返回 |
|---|---|---|---|
| `0x923B` | GetCapturedDateList | `[slot]`（双卡 1/2，slot 2 不存在时优雅回退） | `i32 count + count × i64 UTC ms` 时间戳列表 |
| `0x923C` | GetContentsInfoList | `[afterLo, afterHi, 100, slot, 0]` | `0x90` 字节头 + `u32 contentCount` + 条目元数据 |
| `0x923D` | GetContentsData | `[contentId, fileParam, offLo, offHi, sizeOrEndBit]` | 4 MB 分片流；**末片** `size | (1<<31)` |
| `0x923E` | GetContentsCompressedData | `[contentId, (slot<<24)\|fileId, type]` | `type=1` 网格缩略图；`type=2` 约 1616×1080 大图 |

`0x923C` 精确布局（α6700 实测）：`0x90` 字节头（偏移处 `contentCount`）+ 每条 content 68 B 头 + `shotMarkCount` / `fileCount` + 每 file（`fileId u16`、路径、format、`size u64`、32 B UMID、可选图像/视频 `0x4C` B / 音频 `0x10` B 参数），跳过 `0xBA82` XML 边车；合成 handle = `((slot&3)<<29) ^ ((fileId&0x1F)<<24) ^ (contentId&0xFFFFFF)`。详见 [08](08-media-transfer.md) §3。

<a id="opcodes-objectprops"></a>
## 5. 对象属性操作（0x9800 段，MTP）

| 码 | 名称 | 参数 / 返回 |
|---|---|---|
| `0x9801` | GetObjectPropsSupported | `[objectFormatCode]` → `u32 count + u16[]` |
| `0x9802` | GetObjectPropDesc | `[objectPropCode, objectFormatCode]` → ObjectPropDesc 数据集 |
| `0x9803` | GetObjectPropValue | `[objectHandle, objectPropCode]` |
| `0x9805` | GetObjectPropList | 批量属性列表 |

<a id="opcodes-handles"></a>
## 6. 特殊对象句柄（6 项）

| 句柄 | 十进制 | 名称 | 用途 |
|---|---|---|---|
| `0xFFFFC001` | -16383 | Still / PostView | 新拍照片预览（`GetObjectInfo` / `GetPartialObject`），内容随最新拍摄变化 |
| `0xFFFFC002` | -16382 | LiveView | PTP 通道单帧取景（`GetObject [0xFFFFC002]`，[07](07-liveview.md)） |
| `0xFFFFC003` | -16381 | PostView | 枚举保留 |
| `0xFFFFC004` | -16380 | CameraSettingFile | 相机设置文件读写 |
| `0xFFFFC005` | -16379 | FtpSettingFile | FTP 设置文件读写 |

<a id="opcodes-hints"></a>
## 7. 使用提示

- 写属性与按键属于**控制类事务**，失败不自动重试。
- `SDIO_GetAllExtDevicePropInfo [1]` 通常在收到 `0xC203` 事件后调用。
- `GetPartialObject` 的 offset 入参天然支持断点续传：记录已下载字节数，重连后从该 offset 继续。
- 完整 33 项操作码、9 项格式码、4 项存储 ID、41 项对象属性码见 [appendix-codes.md](appendix-codes.md) §3 / §12。
