# 附录 · 完整码表（数值事实）

> 本附录只列**协议数值事实**：码值、十进制、可读名称。来源为对官方 App 的 clean-room 只读枚举表（`imedecode/ptpip_enums.json`，76 个枚举类 / 1139 项）。数值本身不构成受版权保护的表达；名称已做通用化处理，不含任何反编译源码、内部类名或 Sony 专有实现细节。
>
> **核实状态**：表中数值是「枚举定义值」，不等于「某机型实际支持」。是否出现在相机上报的能力集里，以 `GetDeviceInfo.operationsSupported` / `eventsSupported`、`SDIO_GetExtDeviceInfo (0x9202)` 返回的属性码与控制码清单、`0x9209` 属性 dump 为准。标「推测值」的条目来自枚举表自身的 `fake` 标记，表示分析时补入的占位项，使用前须实机核对。
>
> 约定：全栈小端序（LE）；十六进制写作 `0x9201`；负数值按 32 位无符号显示。各功能域文档只内嵌本域常用项，完整表在这里。

## 目录

| 节 | 内容 | 条目数 |
|---|---|---|
| 1 | 包类型 | 15 |
| 2 | 数据相位与 InitFail 原因 | 3 + 4 |
| 3 | 操作码 | 33 |
| 4 | 响应码 | 37 |
| 5 | 事件码 | 26 |
| 6 | 设备属性码 | 139 |
| 7 | 控制码 | 31 |
| 8 | 控制值 | 8 |
| 9 | 属性值数据类型 | 22 |
| 10 | 值域形式 | 9 |
| 11 | GetSet / IsEnable / ControlType | 3 + 4 + 4 |
| 12 | 对象格式码 / 存储 ID / 特殊对象句柄 / 对象属性码 | 9 + 4 + 6 + 41 |
| 13 | 其余枚举类索引 | 76 类总览 |

---


<a id="codes-packets"></a>
## 1 · 包类型（15 项）

PTP/IP 8 字节包头中的 `packetType` 字段；SC 实测包类型表另见 `01-transport-and-discovery.md`。

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | InvalidValue |  |
| `0x0001` | 1 | InitCommandRequestPacket |  |
| `0x0002` | 2 | InitCommandAck |  |
| `0x0003` | 3 | InitEventRequestPacket |  |
| `0x0004` | 4 | InitEventAckPacket |  |
| `0x0005` | 5 | InitFailPacket |  |
| `0x0006` | 6 | OperationRequestPacket |  |
| `0x0007` | 7 | OperationResponsePacket |  |
| `0x0008` | 8 | EventPacket |  |
| `0x0009` | 9 | StartDataPacket |  |
| `0x000A` | 10 | DataPacket |  |
| `0x000B` | 11 | CancelPacket |  |
| `0x000C` | 12 | EndDataPacket |  |
| `0x000D` | 13 | ProbeRequestPacket |  |
| `0x000E` | 14 | ProbeResponsePacket |  |

## 2.1 · 数据相位（3 项）

`OperationRequest` 的首个字段，决定事务是 NoData/DataIn 还是 DataOut。

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | UnknownDataPhase |  |
| `0x0001` | 1 | NoDataOrDataInPhase |  |
| `0x0002` | 2 | DataOutPhase |  |

## 2.2 · InitFail 原因（4 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | Undefined |  |
| `0x0001` | 1 | FailRejectedInitiator |  |
| `0x0002` | 2 | FailBusy |  |
| `0x0003` | 3 | FailUnspecified |  |

<a id="codes-operations"></a>
## 3 · 操作码（33 项）

分三段：标准 PTP `0x1000`、Sony SDIO 扩展 `0x9200`、MTP 对象属性 `0x9800`。RemoteTransfer 四码 `0x923B`–`0x923E` 不在该枚举表内，见 `04-operation-codes.md`。

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | SDIO_GetDeviceLog |  |
| `0x1001` | 4097 | GetDeviceInfo |  |
| `0x1002` | 4098 | OpenSession |  |
| `0x1003` | 4099 | CloseSession |  |
| `0x1004` | 4100 | GetStorageIDs |  |
| `0x1005` | 4101 | GetStorageInfo |  |
| `0x1006` | 4102 | GetNumObjects |  |
| `0x1007` | 4103 | GetObjectHandles |  |
| `0x1008` | 4104 | GetObjectInfo |  |
| `0x1009` | 4105 | GetObject |  |
| `0x100A` | 4106 | GetThumb |  |
| `0x100D` | 4109 | SendObject |  |
| `0x101B` | 4123 | GetPartialObject |  |
| `0x9201` | 37377 | SDIO_Connect |  |
| `0x9202` | 37378 | SDIO_GetExtDeviceInfo |  |
| `0x9205` | 37381 | SDIO_SetExtDevicePropValue |  |
| `0x9207` | 37383 | SDIO_ControlDevice |  |
| `0x9209` | 37385 | SDIO_GetAllExtDevicePropInfo |  |
| `0x920A` | 37386 | SDIO_GetCautionInfo |  |
| `0x920B` | 37387 | SDIO_RequestInhibitReason |  |
| `0x920C` | 37388 | SDIO_FreeObjectHandle |  |
| `0x920D` | 37389 | SDIO_GetFocalMarkerInfo |  |
| `0x920F` | 37391 | SDIO_SetFtpSettingFilePassword |  |
| `0x9210` | 37392 | SDIO_OpenSession |  |
| `0x9211` | 37393 | SDIO_GetPartialLargeObject |  |
| `0x9212` | 37394 | SDIO_SetContentsTransferMode |  |
| `0x9213` | 37395 | SDIO_GetDeviceLog |  |
| `0x9215` | 37397 | SDIO_GetDisplayStringList |  |
| `0x9219` | 37401 | SDIO_GetPartialLargeObjectForShortVideos |  |
| `0x9801` | 38913 | GetObjectPropsSupported |  |
| `0x9802` | 38914 | GetObjectPropDesc |  |
| `0x9803` | 38915 | GetObjectPropValue |  |
| `0x9805` | 38917 | GetObjectPropList |  |

<a id="codes-responses"></a>
## 4 · 响应码（37 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x2000` | 8192 | Undefined |  |
| `0x2001` | 8193 | OK |  |
| `0x2002` | 8194 | GeneralError |  |
| `0x2003` | 8195 | SessionNotOpen |  |
| `0x2004` | 8196 | InvalidTransactionID |  |
| `0x2005` | 8197 | OperationNotSupported |  |
| `0x2006` | 8198 | ParameterNotSupported |  |
| `0x2007` | 8199 | IncompleteTransfer |  |
| `0x2008` | 8200 | InvalidStorageID |  |
| `0x2009` | 8201 | InvalidObjectHandle |  |
| `0x200A` | 8202 | DevicePropNotSupported |  |
| `0x200B` | 8203 | InvalidObjectFormatCode |  |
| `0x200C` | 8204 | StoreFull |  |
| `0x200D` | 8205 | ObjectWriteProtected |  |
| `0x200E` | 8206 | StoreReadOnly |  |
| `0x200F` | 8207 | PasswordIncludesInvalidCharacter |  |
| `0x2010` | 8208 | NoThumbnailPresent |  |
| `0x2011` | 8209 | PasswordIncludesInvalidCharacter |  |
| `0x2012` | 8210 | PasswordLengthOverMax |  |
| `0x2013` | 8211 | PasswordIncludesInvalidCharacter |  |
| `0x2014` | 8212 | PasswordLengthOverMax |  |
| `0x2015` | 8213 | PasswordIncludesInvalidCharacter |  |
| `0x2016` | 8214 | PasswordLengthOverMax |  |
| `0x2017` | 8215 | PasswordIncludesInvalidCharacter |  |
| `0x2018` | 8216 | PasswordLengthOverMax |  |
| `0x2019` | 8217 | DeviceBusy |  |
| `0x201A` | 8218 | PasswordLengthOverMax |  |
| `0x201B` | 8219 | PasswordIncludesInvalidCharacter |  |
| `0x201C` | 8220 | PasswordLengthOverMax |  |
| `0x201D` | 8221 | InvalidParameter |  |
| `0x201E` | 8222 | PasswordLengthOverMax |  |
| `0x201F` | 8223 | TransactionCanceled |  |
| `0x2020` | 8224 | PasswordLengthOverMax |  |
| `0xA101` | 41217 | PasswordIncludesInvalidCharacter |  |
| `0xA102` | 41218 | PasswordLengthOverMax |  |
| `0xA103` | 41219 | PasswordIncludesInvalidCharacter |  |
| `0xA803` | 43011 | InvalidObjectPropValue |  |

<a id="codes-events"></a>
## 5 · 事件码（26 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x4000` | 16384 | Undefined |  |
| `0x4001` | 16385 | CancelTransaction |  |
| `0x4002` | 16386 | ObjectAdded |  |
| `0x4003` | 16387 | ObjectRemoved |  |
| `0x4004` | 16388 | StoreAdded |  |
| `0x4005` | 16389 | StoreRemoved |  |
| `0x4006` | 16390 | DevicePropChanged |  |
| `0x4007` | 16391 | ObjectInfoChanged |  |
| `0x4008` | 16392 | DeviceInfoChanged |  |
| `0x4009` | 16393 | RequestObjectTransfer |  |
| `0x400A` | 16394 | StoreFull |  |
| `0x400B` | 16395 | DeviceReset |  |
| `0x400C` | 16396 | StorageInfoChanged |  |
| `0x400D` | 16397 | CaptureComplete |  |
| `0x400E` | 16398 | UnreportedStatus |  |
| `0xC201` | 49665 | SDIE_DateTimeSettingResult |  |
| `0xC202` | 49666 | SDIE_ExposureStarted |  |
| `0xC203` | 49667 | SDIE_ObjectPropChanged |  |
| `0xC204` | 49668 | SDIE_Caution |  |
| `0xC205` | 49669 | SDIE_DateTimeSettingResult |  |
| `0xC206` | 49670 | SDIE_ExposureStarted |  |
| `0xC207` | 49671 | SDIE_FocalMarkerInfoChanged |  |
| `0xC209` | 49673 | SDIE_CameraSettingReadResult |  |
| `0xC20A` | 49674 | SDIE_FTPSettingReadResult |  |
| `0xC20D` | 49677 | SDIE_ContentsTransferEvent |  |
| `0xC20F` | 49679 | SDIE_DisplayListChangedEvent |  |

<a id="codes-properties"></a>
## 6 · 设备属性码（139 项）

含 `0x0000 Undefined` 占位；`0xD2xx` 段 120 项。A7C 2.03 实机 `0x9209 [0]` 只上报 96–97 项，且含参考表外的 `0xD268`/`0xD269`/`0xD26B`–`0xD270`/`0xD279`–`0xD280`。

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | Undefined | 推测值 |
| `0x5005` | 20485 | White Balance | 推测值 |
| `0x5007` | 20487 | F-Number | 推测值 |
| `0x500A` | 20490 | Focus Mode | 推测值 |
| `0x500B` | 20491 | Exposure Metering Mode | 推测值 |
| `0x500C` | 20492 | Flash Mode | 推测值 |
| `0x500E` | 20494 | Exposure Program Mode | 推测值 |
| `0x5010` | 20496 | Exposure Bias Compensation | 推测值 |
| `0x5013` | 20499 | Still Capture Mode | 推测值 |
| `0xD200` | 53760 | Flash Compensation | 推测值 |
| `0xD201` | 53761 | Dynamic Range Optimizer | 推测值 |
| `0xD203` | 53763 | Image Size | 推测值 |
| `0xD20D` | 53773 | Shutter Speed | 推测值 |
| `0xD20E` | 53774 | Battery Level Indicator | 推测值 |
| `0xD20F` | 53775 | Color Temperature | 推测值 |
| `0xD210` | 53776 | Biaxial Fine Tuning G-M Direction | 推测值 |
| `0xD211` | 53777 | Aspect Ratio | 推测值 |
| `0xD213` | 53779 | Focus Indication | 推测值 |
| `0xD214` | 53780 | Predicted Maximum File Size | 推测值 |
| `0xD215` | 53781 | Shooting File Info | 推测值 |
| `0xD217` | 53783 | AELock Indication | 推测值 |
| `0xD218` | 53784 | Battery Remaining | 推测值 |
| `0xD219` | 53785 | APS-C Setting | 推测值 |
| `0xD21A` | 53786 | Disable Indication | 推测值 |
| `0xD21B` | 53787 | Picture Effect | 推测值 |
| `0xD21C` | 53788 | Biaxial Fine Tuning A-B Direction | 推测值 |
| `0xD21D` | 53789 | Movie Recording State | 推测值 |
| `0xD21E` | 53790 | ISO Sensitivity | 推测值 |
| `0xD21F` | 53791 | FELock Indication | 推测值 |
| `0xD221` | 53793 | LiveView Status | 推测值 |
| `0xD222` | 53794 | Still Image Save Destination | 推测值 |
| `0xD223` | 53795 | Date/Time Setting | 推测值 |
| `0xD22A` | 53802 | HFR Recording State | 推测值 |
| `0xD22C` | 53804 | Focus Area | 推测值 |
| `0xD231` | 53809 | Live View Display Effect | 推测值 |
| `0xD233` | 53811 | Focus Magnifier Button Enable Status | 推测值 |
| `0xD235` | 53813 | Near/Far Enable Status | 推测值 |
| `0xD236` | 53814 | AF/MF Hold Button Enable Status | 推测值 |
| `0xD238` | 53816 | Cancel Pixel Shift Shooting Button Enable Status | 推测值 |
| `0xD239` | 53817 | Pixel Shift Shooting Mode | 推测值 |
| `0xD23A` | 53818 | Pixel Shift Shooting Number | 推测值 |
| `0xD23B` | 53819 | Pixel Shift Shooting Interval | 推测值 |
| `0xD23C` | 53820 | Pixel Shift Shooting Status | 推测值 |
| `0xD23D` | 53821 | Progress Number of Pixel Shift Shooting | 推测值 |
| `0xD23E` | 53822 | NEAR Mode in PF | 推测值 |
| `0xD23F` | 53823 | Picture Profile | 推测值 |
| `0xD240` | 53824 | Creative Style | 推测值 |
| `0xD241` | 53825 | File Format(Movie) | 推测值 |
| `0xD242` | 53826 | Recording Setting(Movie) | 推测值 |
| `0xD243` | 53827 | HFR Recording Setting | 推测值 |
| `0xD244` | 53828 | HFR Frame Rate | 推测值 |
| `0xD245` | 53829 | HFR Priority Setting | 推测值 |
| `0xD246` | 53830 | HFR REC Timing(Trigger) | 推测值 |
| `0xD247` | 53831 | Shoot Mode for MR | 推测值 |
| `0xD248` | 53832 | Media SLOT1 Status | 推测值 |
| `0xD249` | 53833 | Media SLOT1 Remaining number shots | 推测值 |
| `0xD24A` | 53834 | Media SLOT1 Remaining shooting time | 推测值 |
| `0xD24C` | 53836 | FocalPosition | 推测值 |
| `0xD24E` | 53838 | AWBLock Indication | 推测值 |
| `0xD24F` | 53839 | Interval REC Mode | 推测值 |
| `0xD250` | 53840 | Interval REC Status | 推测值 |
| `0xD251` | 53841 | Device Overheating State | 推测值 |
| `0xD252` | 53842 | JPEG Quality | 推测值 |
| `0xD253` | 53843 | File Format(Still) | 推测值 |
| `0xD254` | 53844 | Focus Magnifier Setting | 推测值 |
| `0xD255` | 53845 | AF Tracking Sensitivity(Still) | 推测值 |
| `0xD256` | 53846 | Media SLOT2 Status | 推测值 |
| `0xD257` | 53847 | Media SLOT2 Remaining number shots | 推测值 |
| `0xD258` | 53848 | Media SLOT2 Remaining shooting time | 推测值 |
| `0xD259` | 53849 | Location Info. Link | 推测值 |
| `0xD25A` | 53850 | Position Key Setting | 推测值 |
| `0xD25B` | 53851 | Zoom Operation Enable Status | 推测值 |
| `0xD25C` | 53852 | Zoom Scale | 推测值 |
| `0xD25D` | 53853 | Zoom Bar Information | 推测值 |
| `0xD25E` | 53854 | Zoom Speed Range | 推测值 |
| `0xD25F` | 53855 | Zoom Setting | 推测值 |
| `0xD260` | 53856 | Zoom Type Status | 推测值 |
| `0xD261` | 53857 | Recording Time | 推测值 |
| `0xD262` | 53858 | Wireless Flash Setting | 推测值 |
| `0xD263` | 53859 | Red Eye Reduction | 推测值 |
| `0xD264` | 53860 | Remote Control Restriction Status | 推测值 |
| `0xD267` | 53863 | Liveview Area(x,y) | 推测值 |
| `0xD26A` | 53866 | Liveview Image Quality | 推测值 |
| `0xD271` | 53873 | Camera-Setting Save Operation Enable Status | 推测值 |
| `0xD272` | 53874 | Camera-Setting Read Operation Enable Status | 推测值 |
| `0xD273` | 53875 | Camera-Setting Save/Read State | 推测值 |
| `0xD274` | 53876 | FTP-Setting Save Operation Enable Status | 推测值 |
| `0xD275` | 53877 | FTP-Setting Read Operation Enable Status | 推测值 |
| `0xD276` | 53878 | FTP-Setting Save/Read State | 推测值 |
| `0xD278` | 53880 | LiveView URL | 推测值 |
| `0xD281` | 53889 | High Resolution Shutter Speed Setting | 推测值 |
| `0xD282` | 53890 | High Resolution Shutter Speed | 推测值 |
| `0xD283` | 53891 | Function of Touch Operation | 推测值 |
| `0xD284` | 53892 | Remote Touch Operation Enable Status | 推测值 |
| `0xD285` | 53893 | Cancel Remote Touch Operation Enable Status | 推测值 |
| `0xD286` | 53894 | Recording Frame Rate Setting(Movie) | 推测值 |
| `0xD287` | 53895 | Compression File Format(Still) | 推测值 |
| `0xD288` | 53896 | RAW File Type | 推测值 |
| `0xD295` | 53909 | Contents Transfer Enable Status | 推测值 |
| `0xD296` | 53910 | WiFi Power OFF Enable Status | 推测值 |
| `0xD2A1` | 53921 | Focus Bracket Shot Num | 推测值 |
| `0xD2A2` | 53922 | Focus Bracket Focus Range | 推测值 |
| `0xD020` | 53280 | Gain Base ISO Sensitivity | 推测值 |
| `0xD022` | 53282 | Exposure Index | 推测值 |
| `0xD03C` | 53308 | Baselook Value | 推测值 |
| `0xD04D` | 53325 | Monitor LUT Setting (All Line) | 推测值 |
| `0xD2B9` | 53945 | Short Video Length Setting | 推测值 |
| `0xD2A3` | 53923 | Step Zoom Magnification Setting | 推测值 |
| `0xD099` | 53401 | Exposure Ctrl Type Setting | 推测值 |
| `0xD001` | 53249 | Iris Mode Setting | 推测值 |
| `0xD013` | 53267 | Shutter Mode Setting | 推测值 |
| `0xD01C` | 53276 | Gain Control Setting | 推测值 |
| `0xD023` | 53283 | ISO Current Sensitivity | 推测值 |
| `0xD2A4` | 53924 | Bulb Timer Setting | 推测值 |
| `0xD2A5` | 53925 | Bulb Exposure Time Setting | 推测值 |
| `0xD2A6` | 53926 | Elapsed Bulb Exposure Time | 推测值 |
| `0xD2A7` | 53927 | Remaining Bulb Exposure Time | 推测值 |
| `0xD2A8` | 53928 | Remaining Noise Reduction Time | 推测值 |
| `0xD29C` | 53916 | Movie Rec Self Timer | 推测值 |
| `0xD29D` | 53917 | Movie Rec Self Timer Count Time | 推测值 |
| `0xD29F` | 53919 | Movie Rec Self Timer Continuous | 推测值 |
| `0xD2A0` | 53920 | Movie Rec Self Timer Status | 推测值 |
| `0x5004` | 20484 | Compression Setting | 推测值 |
| `0xD224` | 53796 | Exposure Compensation(Absolute value) | 推测值 |
| `0xD226` | 53798 | ISO Sensitivity(Absolute value) | 推测值 |
| `0xD227` | 53799 | Media Format State | 推测值 |
| `0xD228` | 53800 | Operating Mode | 推测值 |
| `0xD22B` | 53803 | External Synchronization State | 推测值 |
| `0xD22D` | 53805 | Focus Magnifier Status | 推测值 |
| `0xD22E` | 53806 | Focus Magnifier ratio(MAG1) | 推测值 |
| `0xD22F` | 53807 | Current Focus Magnifier ratio | 推测值 |
| `0xD230` | 53808 | Focus Magnifier Position(x,y) | 推测值 |
| `0xD232` | 53810 | AF Area Position(x,y) | 推测值 |
| `0xD24B` | 53835 | TC Sync state | 推测值 |
| `0xD24D` | 53837 | Date Time Setting Status | 推测值 |
| `0xD265` | 53861 | One-push AF Execution State | 推测值 |
| `0xD266` | 53862 | One-push AF Operation Enable Status | 推测值 |
| `0xD2BA` | 53946 | Flicker Scan Status | 推测值 |
| `0xD2BB` | 53947 | Flicker Scan Enable Status | 推测值 |

<a id="codes-controls"></a>
## 7 · 控制码（31 项）

`SDIO_ControlDevice (0x9207)` 的参数；载荷宽度与取值见 `06-controls-and-shooting.md`。

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | Undefined |  |
| `0xD2C1` | 53953 | S1Button |  |
| `0xD2C2` | 53954 | S2Button |  |
| `0xD2C3` | 53955 | AELButton |  |
| `0xD2C4` | 53956 | AFLButton |  |
| `0xD2C7` | 53959 | RequestOneShooting |  |
| `0xD2C8` | 53960 | MovieRecButton |  |
| `0xD2C9` | 53961 | FELButton |  |
| `0xD2CD` | 53965 | RemoteKeyUp |  |
| `0xD2CE` | 53966 | RemoteKeyDown |  |
| `0xD2CF` | 53967 | RemoteKeyLeft |  |
| `0xD2D0` | 53968 | RemoteKeyRight |  |
| `0xD2D1` | 53969 | NearFar |  |
| `0xD2D2` | 53970 | AFMFHold |  |
| `0xD2D3` | 53971 | CancelPixelShiftShooting |  |
| `0xD2D4` | 53972 | PixelShiftShootingMode |  |
| `0xD2D5` | 53973 | HFRStandby |  |
| `0xD2D6` | 53974 | HFRRecordingCancel |  |
| `0xD2D7` | 53975 | FocusStepNear |  |
| `0xD2D8` | 53976 | FocusStepFar |  |
| `0xD2D9` | 53977 | AWBLButton |  |
| `0xD2DA` | 53978 | ProgramShift |  |
| `0xD2DB` | 53979 | WhiteBalanceInitialization |  |
| `0xD2DC` | 53980 | AFAreaPosition |  |
| `0xD2DD` | 53981 | ZoomOperation |  |
| `0xD2E3` | 53987 | HighResolutionSSAdjust |  |
| `0xD2E4` | 53988 | RemoteTouchOperation |  |
| `0xD2E5` | 53989 | CancelRemoteTouchOperation |  |
| `0xD2E8` | 53992 | WiFiPowerOff |  |
| `0xD2F0` | 54000 | HighResolutionSSAdjustInIntegralMultiples |  |
| `0xD2F1` | 54001 | FlickerScan |  |

## 8 · 控制值（8 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | Undefined |  |
| `0x0001` | 1 | Up |  |
| `0x0002` | 2 | Down |  |
| `0x0001` | 1 | Plus |  |
| `0xFFFFFFFF` | -1 | Minus |  |
| `0x0000` | 0 | Stop |  |
| `0x0002` | 2 | Far |  |
| `0xFFFFFFFE` | -2 | Near |  |

<a id="codes-datatypes"></a>
## 9 · 属性值数据类型（22 项）

枚举表内有两份同名类（`property/dataset` 与 `displaystring/dataset`），数值一致，此处取其一。

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | Undefined |  |
| `0x0001` | 1 | INT8 |  |
| `0x0002` | 2 | UINT8 |  |
| `0x0003` | 3 | INT16 |  |
| `0x0004` | 4 | UINT16 |  |
| `0x0005` | 5 | INT32 |  |
| `0x0006` | 6 | UINT32 |  |
| `0x0007` | 7 | INT64 |  |
| `0x0008` | 8 | UINT64 |  |
| `0x0009` | 9 | INT128 |  |
| `0x000A` | 10 | UINT128 |  |
| `0x4001` | 16385 | AINT8 |  |
| `0x4002` | 16386 | AUINT8 |  |
| `0x4003` | 16387 | AINT16 |  |
| `0x4004` | 16388 | AUINT16 |  |
| `0x4005` | 16389 | AINT128 |  |
| `0x4006` | 16390 | AUINT128 |  |
| `0x4007` | 16391 | AINT128 |  |
| `0x4008` | 16392 | AUINT128 |  |
| `0x4009` | 16393 | AINT128 |  |
| `0x400A` | 16394 | AUINT128 |  |
| `0xFFFF` | 65535 | STR |  |

## 10 · 值域形式（9 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | None |  |
| `0x0001` | 1 | Range |  |
| `0x0002` | 2 | Enumeration |  |
| `0x0003` | 3 | DateTime |  |
| `0x0004` | 4 | FixedLengthArray |  |
| `0x0005` | 5 | RegularExpression |  |
| `0x0006` | 6 | ByteArray |  |
| `0x00FE` | 254 | Undefined |  |
| `0x00FF` | 255 | LongString |  |

## 11.1 · 可读写性（3 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | Get |  |
| `0x0001` | 1 | GetSet |  |
| `0x0002` | 2 | Undefined |  |

## 11.2 · 当前可用性（4 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | False |  |
| `0x0001` | 1 | True |  |
| `0x0002` | 2 | DispOnly |  |
| `0x0003` | 3 | Undefined |  |

## 11.3 · 控件类型（4 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | Undefined |  |
| `0x0081` | 129 | Button |  |
| `0x0082` | 130 | Notch |  |
| `0x0083` | 131 | Lock |  |

## 12.1 · 对象格式码（9 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x3000` | 12288 | Undefined |  |
| `0x3001` | 12289 | Association |  |
| `0x3801` | 14337 | JPEG |  |
| `0xB301` | 45825 | 3D |  |
| `0xB101` | 45313 | RAW |  |
| `0x300B` | 12299 | PTP_OFC_MPEG |  |
| `0xB982` | 47490 | MP4 |  |
| `0x3008` | 12296 | PTP_OFC_WAV |  |
| `0xB110` | 45328 | HEIF |  |

## 12.2 · 存储 ID（4 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0xFFFF` | 65535 | UNDEFINED |  |
| `0x00010001` | 65537 | STORAGE_MEDIA_1 |  |
| `0x00020001` | 131073 | STORAGE_MEDIA_2 |  |
| `0x00F10001` | 15794177 | VIRTUAL_MEDIA_1 |  |

<a id="codes-handles"></a>
## 12.3 · 特殊对象句柄（6 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | Undefined |  |
| `0xFFFFC001` | -16383 | Still |  |
| `0xFFFFC002` | -16382 | LiveView |  |
| `0xFFFFC003` | -16381 | PostView |  |
| `0xFFFFC004` | -16380 | CameraSettingFile |  |
| `0xFFFFC005` | -16379 | FtpSettingFile |  |

## 12.4 · 对象属性码（41 项）

| 码值 | 十进制 | 名称 | 备注 |
|---|---|---|---|
| `0x0000` | 0 | UNDEFINED |  |
| `0xDC01` | 56321 | STORAGE_ID |  |
| `0xDC02` | 56322 | OBJECT_FORMAT |  |
| `0xDC03` | 56323 | PROTECTION_STATUS |  |
| `0xDC04` | 56324 | OBJECT_SIZE |  |
| `0xDC05` | 56325 | ASSOCIATION_TYPE |  |
| `0xDC07` | 56327 | OBJECT_FILE_NAME |  |
| `0xDC08` | 56328 | DATE_CREATED |  |
| `0xDC0B` | 56331 | PARENT_OBJECT |  |
| `0xDC0D` | 56333 | HIDDEN |  |
| `0xDC41` | 56385 | PERSISTENT_UNIQUE_OBJECT_IDENTIFIER |  |
| `0xDC44` | 56388 | NAME |  |
| `0xDC81` | 56449 | REPRESENTATIVE_SAMPLE_FORMAT |  |
| `0xDC82` | 56450 | REPRESENTATIVE_SAMPLE_SIZE |  |
| `0xDC83` | 56451 | REPRESENTATIVE_SAMPLE_HEIGHT |  |
| `0xDC84` | 56452 | REPRESENTATIVE_SAMPLE_WIDTH |  |
| `0xDC86` | 56454 | REPRESENTATIVE_SAMPLE_DATA |  |
| `0xDC87` | 56455 | WIDTH |  |
| `0xDC88` | 56456 | HEIGHT |  |
| `0xDC89` | 56457 | DURATION |  |
| `0xDCD3` | 56531 | IMAGE_BIT_DEPTH |  |
| `0xDE94` | 56980 | NUMBER_OF_CHANNELS |  |
| `0xDE97` | 56983 | SCAN_TYPE |  |
| `0xDE9B` | 56987 | VIDEO_FOURCC_CODEC |  |
| `0xD8A1` | 55457 | SONY_IS_BURSTSHOT_REPRESENTATIVE |  |
| `0xD8A2` | 55458 | SONY_IS_HIGHLIGHT_CONTENT |  |
| `0xD8A3` | 55459 | SONY_IS_3D_CONTENT |  |
| `0xD8A5` | 55461 | SONY_PRIMARY_IMAGE_COUNT |  |
| `0xD8A6` | 55462 | SONY_MPTYPE_CODE |  |
| `0xD8A7` | 55463 | SONY_REC_ORDER |  |
| `0xD8A8` | 55464 | SONY_COLOR_FORMAT |  |
| `0xD8A9` | 55465 | SONY_VIDEO_BIT_DEPTH |  |
| `0xD8AA` | 55466 | SONY_GOP_STRUCTURE |  |
| `0xD8AB` | 55467 | SONY_PROFILE_INDICATION |  |
| `0xD8AC` | 55468 | SONY_PROFILE_LEVEL |  |
| `0xD8AD` | 55469 | SONY_IS_MOVIE_PROXY |  |
| `0xD8AE` | 55470 | SONY_SCN_FORMAT |  |
| `0xD8AF` | 55471 | SONY_CAMERA_SELECTED_TRANSFER_SIZE |  |
| `0xD8B0` | 55472 | SONY_SCN_DATA |  |
| `0xD8B1` | 55473 | SONY_THUMBNAIL_DATA |  |
| `0xD8B2` | 55474 | SONY_VIDEO_SHOT_MARK |  |

<a id="codes-enumindex"></a>
## 13 · 其余枚举类索引（76 类）

枚举表共 76 个类 / 1139 项。除上面已展开的码表类外，其余多为**属性取值枚举**（如 ISO、白平衡、曝光模式、LiveView 状态、Wi-Fi 断电状态等），用于把 `0x9209` 记录里的数值翻译成语义。下表只给出**枚举类目名称、项数与用途分组**（作为检索标签），不含任何取值明细、源码、内部类名或变量名；需要某个取值时回到实机 `0x9209` dump 与该机型的属性记录核对。

| 枚举类（末段名） | 项数 | 分组 |
|---|---|---|
| `EnumBulbTimerSetting` | 3 | PTP 属性取值 |
| `EnumCompressionFileFormat` | 4 | PTP 属性取值 |
| `EnumContentsTransferEnableStatus` | 3 | PTP 属性取值 |
| `EnumExposureCtrlType` | 3 | PTP 属性取值 |
| `EnumExposureMeteringMode` | 10 | PTP 属性取值 |
| `EnumExposureProgramMode` | 15 | PTP 属性取值 |
| `EnumFlickerScanEnableStatus` | 2 | PTP 属性取值 |
| `EnumFlickerScanStatus` | 3 | PTP 属性取值 |
| `EnumFocusMode` | 9 | PTP 属性取值 |
| `EnumFunctionOfTouchOperation` | 5 | PTP 属性取值 |
| `EnumGainBaseISOSensitivity` | 3 | PTP 属性取值 |
| `EnumGainControlSetting` | 3 | PTP 属性取值 |
| `EnumHFRRECTiming` | 5 | PTP 属性取值 |
| `EnumHighResolutionSSSetting` | 3 | PTP 属性取值 |
| `EnumISOSensitivity` | 262 | PTP 属性取值 |
| `EnumIrisModeSetting` | 3 | PTP 属性取值 |
| `EnumLiveViewStatus` | 4 | PTP 属性取值 |
| `EnumMonitorLUTSetting` | 3 | PTP 属性取值 |
| `EnumMovieRecSelfTimer` | 3 | PTP 属性取值 |
| `EnumMovieRecSelfTimerContinuous` | 3 | PTP 属性取值 |
| `EnumMovieRecSelfTimerStatus` | 3 | PTP 属性取值 |
| `EnumRawFileType` | 6 | PTP 属性取值 |
| `EnumRecordingFrameRateSetting` | 8 | PTP 属性取值 |
| `EnumShutterModeSetting` | 3 | PTP 属性取值 |
| `EnumStillCaptureModeCategory` | 11 | PTP 属性取值 |
| `EnumWiFiPowerOffEnableStatus` | 3 | PTP 属性取值 |
| `EnumControlType` | 4 | 数据集结构 |
| `EnumDataType` | 22 | 数据集结构 |
| `EnumFormFlag` | 9 | 数据集结构 |
| `EnumGetSet` | 3 | 数据集结构 |
| `EnumIsEnable` | 4 | 数据集结构 |
| `EnumDataPhaseInfo` | 3 | 包/码表 |
| `EnumEventCode` | 26 | 包/码表 |
| `EnumOperationCode` | 33 | 包/码表 |
| `EnumPacketType` | 15 | 包/码表 |
| `EnumReason` | 4 | 包/码表 |
| `EnumResponseCode` | 37 | 包/码表 |
| `EnumAdditionalInformation` | 3 | 事务/码表 |
| `EnumCameraSelectedTransferSize` | 3 | 事务/码表 |
| `EnumContentsSelectType` | 4 | 事务/码表 |
| `EnumContentsTransferEventId` | 4 | 事务/码表 |
| `EnumContentsTransferMode` | 3 | 事务/码表 |
| `EnumControlCode` | 31 | 事务/码表 |
| `EnumControlValue` | 8 | 事务/码表 |
| `EnumDevicePropCode` | 139 | 事务/码表 |
| `EnumDisplayStringListType` | 16 | 事务/码表 |
| `EnumFourCcCodec` | 6 | 事务/码表 |
| `EnumFunctionMode` | 3 | 事务/码表 |
| `EnumIsMovieProxy` | 3 | 事务/码表 |
| `EnumObjectFormatCode` | 9 | 事务/码表 |
| `EnumObjectHandle` | 6 | 事务/码表 |
| `EnumObjectPropCode` | 41 | 事务/码表 |
| `EnumProtectionStatus` | 5 | 事务/码表 |
| `EnumStorageID` | 4 | 事务/码表 |
| `EnumVideoShotMark` | 3 | 事务/码表 |
| `EnumAspectRatioMode` | 5 | PTP 属性取值 |
| `EnumDynamicRangeOptimizerMode` | 17 | PTP 属性取值 |
| `EnumFileFormatMovieMode` | 16 | PTP 属性取值 |
| `EnumFileFormatStillMode` | 6 | PTP 属性取值 |
| `EnumFlashMode` | 17 | PTP 属性取值 |
| `EnumJPEGlQualityMode` | 5 | PTP 属性取值 |
| `EnumLiveviewImageQuality` | 3 | PTP 属性取值 |
| `EnumLocationInfoLinkMode` | 3 | PTP 属性取值 |
| `EnumNEARModeInPF` | 3 | PTP 属性取值 |
| `EnumRecordingSettingMovieMode` | 70 | PTP 属性取值 |
| `EnumRedEyeReductionMode` | 3 | PTP 属性取值 |
| `EnumStillImageSize` | 26 | PTP 属性取值 |
| `EnumWhiteBalanceMode` | 20 | PTP 属性取值 |
| `EnumWirelessFlashSettingMode` | 3 | PTP 属性取值 |
| `EnumZoomSettingMode` | 5 | PTP 属性取值 |
| `EnumDataType` | 22 | 显示字符串 |
| `EnumCautionLanguage` | 35 | 提示信息 |
| `EnumCautionLayoutType` | 31 | 提示信息 |
| `EnumCautionType` | 5 | 提示信息 |
| `EnumAfLockStatus` | 7 | 取景数据 |
| `EnumCoordinateType` | 3 | 取景数据 |

---

<a id="codes-redlines"></a>
## 使用与红线

- 码值可与 `docs/` 各功能域文档互相印证；若两者冲突，以**实机抓包/属性 dump** 为准，并在对应文档标注机型与固件版本。
- 不要把枚举表的「有定义」当成「相机支持」；`0x9202` 返回的清单与 `GetDeviceInfo` 能力集才是判据。
- 本附录不含任何反编译源码文本、实现类/变量名、证书、`DeveloperID` 或 `getTp` 常量；§13 的 `EnumXxx` 仅为枚举类目检索标签。官方 PDF 转写内容也不作为码值来源。
- 版权与许可边界见根目录 `README.md` 与 `CODE_MAP.md`。
