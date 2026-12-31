# 08 · 媒体传输、卡内浏览与下载

> 分类：媒体面 / 对象传输（media transfer）
> 依据：只读规格报告（对象传输、PostView、内容传送模式）；A7C 2.03 实测吞吐与体积；第三方 α6700 RemoteTransfer 精确布局；A7C 2.03 第三方 DLNA 实测
> 核实状态：标准 PTP 路径为 A+B 级；RemoteTransfer 四码为 C 级（α6700，A7C 待实测）；DLNA 64321 为 C 级（A7C 2.03 第三方实测）
> 索引：[INDEX.md](../INDEX.md) · [CODE_MAP.md](../CODE_MAP.md)

<a id="media-ptp"></a>
## 1. 标准 PTP / MTP 路径

```
GetStorageIDs (0x1004)                     → u32 count + count × StorageID
GetObjectHandles (0x1007) [storage, 0, 0] → u32 count + count × handle
GetObjectInfo (0x1008) [handle]            → ObjectInfo 数据集（[07](07-liveview.md) §6）
下载：
  GetPartialObject (0x101B) [handle, offset, size]        分片 + 断点续传
  GetObject (0x1009) [handle]                              整文件流
  GetThumb (0x100A) [handle]                               JPEG 缩略图
  SDIO_GetPartialLargeObject (0x9211) [handle, offLo, offHi, 3 MB]
  SDIO_GetPartialLargeObjectForShortVideos (0x9219) [handle, offLo, offHi, size, isLastSplit]
SDIO_FreeObjectHandle (0x920C)             释放句柄
```

- 支持的属性通过 `GetObjectPropsSupported (0x9801)` + `GetObjectPropDesc (0x9802)` 预取。
- 卡内过滤 `All / Photo / Video` 可在客户端或协议侧完成。
- 下载支持断点续传：以分片落盘 `.part`，重连后从已下载字节数继续。
- 大文件用 `0x9211` 的 3 MB 分片；短视频用 `0x9219`（带 `isLastSplit`）。
- **格式码**：`0x3801 JPEG`、`0xB101 RAW (ARW)`、`0xB110 HEIF`、`0xB982 MP4`、`0xB301 3D`、`0x300B MPEG`、`0x3008 WAV`、`0x3001 Association`。
- **存储 ID**：`0x10001 SLOT1`、`0x20001 SLOT2`、`0xF10001 VIRTUAL1`。
- 卡内浏览前可能需要 `0x9212` 进入内容传输模式（§2）；`0x100A` 在该模式下可能失败（α6700 实测教训）。

### 1.1 工程经验（C 级，α6700）

- 不要「每次点开缩略图都开一条新 socket」：与后台缩略图循环相撞会触发 `InitFail (type=5)`（单会话限制）。
- 大文件用 4 MB 分片流式写入；RAW 的 EXIF 只需前 512 KB 头，截断 TIFF 用自定义 IFD0/ExifIFD 兜底解析。
- USB Bulk 传输时，数据容器若正好是 `512`/`1024` 的整数倍，可能先到 0 字节 ZLP 再到 Response，需重试一次读取；会话切换留约 220 ms 冷却。

<a id="media-transfermode"></a>
## 2. 内容传送模式 `SDIO_SetContentsTransferMode (0x9212)`

参数 `[selectType, mode, additionalInfo]`：

| 字段 | 取值 |
|---|---|
| `selectType` | `1 = Camera`、`2 = RemoteDevice` |
| `mode` | `0 = OFF`、`1 = ON` |
| `additionalInfo` | `0 = None`、`1 = ExecutedCancel` |

- 确认方式：事件 `0xC20D` 或属性 `0xD295 Contents Transfer Enable Status`；客户端超时约 5 s。
- **重大教训（α6700 实测，A7C 侧证）**：发 `0x9212` 会让机身进入「正在从连接的设备导入影像」，**禁用快门释放**，并导致 `0x100A` 缩略图失败/单 socket 卡住；A7C 实验侧证为 `0x9212` 被接受后枚举仍返回 `0x2013`。
- 因此若机型支持 RemoteTransfer（§3），应优先走该路径，**不引入 `0x9212`**；若必须走旧式模式，确保结束时发 `mode=0` 关闭并验证快门恢复。

<a id="media-remotetransfer"></a>
## 3. 备选通道 A：RemoteTransfer（`0x923B`–`0x923E`）

**非阻塞**：握手照常（`SDIO_Connect 1/2` → `0x9202` → `SDIO_Connect 3`），**不发 `0x9212`**，相机保持可拍摄。判定：`GetDeviceInfo.operationsSupported` 同时含四码；**A7C 2.03 的 31 项操作码列表尚未核对，待实测**。

| 步骤 | 请求 | 返回 |
|---|---|---|
| 日期列表 | `0x923B [slot]` | `i32 count + count × i64 UTC ms`；双卡 slot 1/2，slot 2 无卡时优雅回退 |
| 内容列表 | `0x923C [afterLo, afterHi, 100, slot, 0]` | `0x90` 字节头 + `u32 contentCount` + 条目元数据 |
| 压缩预览 | `0x923E [contentId, (slot<<24)\|fileId, type]` | `type=1` 缩略图、`type=2` 约 1616×1080 大图 |
| 文件流 | `0x923D [contentId, fileParam, offLo, offHi, sizeOrEndBit]` | 4 MB 分片；**末片** `size \| (1<<31)` |

`0x923C` 布局细节：`0x90` 头 + 每条 content 68 B 头 + `shotMarkCount` / `fileCount` + 每 file（`fileId u16`、文件路径、format、`sizeBytes u64`、32 B UMID、可选图像/视频 `0x4C` B / 音频 `0x10` B 参数），跳过 `0xBA82` XML 边车；合成 handle = `((slot&3)<<29) ^ ((fileId&0x1F)<<24) ^ (contentId&0xFFFFFF)`。日期分组按「最新优先的 8 日期窗口」翻页，每页 100 条。

用途：全分辨率 JPEG 查看升级、512 KB RAW 头 EXIF 切片、整文件直接流写入相册。

<a id="media-dlna"></a>
## 4. 备选通道 B：DLNA 64321 只读浏览（A7C 2.03 第三方实测）

需相机处于「发送到智能手机 / 手机浏览」模式，与 PTP/IP 遥控模式**互斥**。

- 流程：`DmsDescPush.xml` → `X_TransferStart` → `X_GetPushRoot`（解析 `<ObjectID>`）→ `ContentDirectory Browse` 递归日期目录（`YYYY-MM-DD`）→ 取图；结束 `X_TransferEnd`。
- A7C 2.03 的 `XPlsDesc.xml` 只有 `X_TransferStart / X_TransferEnd / X_GetPushRoot / X_TransferProgress`，**没有 `X_GetContentList`**（旧代码/上游项目残留的调用无效）。
- `Browse` 的 `SortCriteria` 为空时按升序返回；`-dc:title` 降序由机身 `SORT_ORDER=1` 实现（固件反汇编佐证），但 v0.3.2 真机出现「非空 SortCriteria 导致 Browse 失败」→ 结论有冲突，**必须按实机返回值自适应**（失败自动退回空值 + 从 `TotalMatches - 单页条数` 倒读尾部最新 50 条）。单页约 50 条（请求 200 也被截断）。
- 资源命名：同一 objectId 查询串下 `TN_` 缩略图、`SM_`、`LRG_`、`ORG_` 原图；`/ORG_<name>.ARW` 原厂返回 404（除非机身侧打了运行时补丁），只能取 JPG/视频；`rawDerived=true` 不等于有 RAW，404 属预期。
- `X_*` 是 SOAP action 名而非 HTTP 头；UA 可用 `ImagingEdge4Linux`；发现顺序 `DmsDescPush.xml → dd.xml → DmsDesc.xml`。
- 相关旁路端口：`60151` 原厂照片服务；`7790` 为机身模组侧 HTTP 管理服务（见 [09](09-connection-layer.md) §5）。

<a id="media-compare"></a>
## 5. 三条通道的取舍

| 通道 | 相机状态 | 能否同时拍摄 | RAW | 依据等级 |
|---|---|---|---|---|
| 标准 PTP/MTP（`0x1004`…`0x101B`） | 遥控模式 | 是（模式未切） | 走 `GetObject`/`0x9211` | A+B |
| `0x9212` 旧式内容传送 | 机身「导入中」 | **否**（快门被禁） | 视实现 | A 侧证 + C 教训 |
| RemoteTransfer `0x923B`–`0x923E` | 遥控模式 | **是** | 是（4 MB 分片） | C（α6700），A7C 待实测 |
| DLNA 64321 | 发送到智能手机 | 不适用（互斥） | 否（原厂） | C（A7C 2.03 第三方） |

<a id="media-postview"></a>
## 6. 特例：PostView 与最新一张

新拍照片的预览走 `0xFFFFC001` + `0xD215` 事件，属于**最新一张**而非卡内浏览，完整链路见 [07](07-liveview.md) §2。完成或取消后必须 `SDIO_FreeObjectHandle (0x920C)` 释放句柄；实测已证明「不释放句柄」不是快门不出片的根因，但仍是协议规定的收尾动作。
