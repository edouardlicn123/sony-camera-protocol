# 09 · 连接层：Wi-Fi 配网、BLE/NFC 与会话保活

> 分类：连接面 / 配网与保活（connection layer）
> 依据：A7C 2.03 本机 `adb` / `dumpsys wifi` / `dumpsys connectivity` 实测时间线；第三方 A7C 2.02/2.03 实测（ACL、ALS）；α6700 实测（SonyCompanion）；官方 App clean-room 只读枚举（`0xD296`）
> 核实状态：Android 网络绑定与掉线时间线为 **A 级（本机真机）**；BLE GATT/7790 为 C 级（A7C 2.02 第三方实测）；α6700 的 `CC08`/SSH 路径为 C 级且**A7C 不适用**
> 索引：[INDEX.md](../INDEX.md) · [CODE_MAP.md](../CODE_MAP.md)

<a id="connection-topology"></a>
## 1. 网络拓扑

```
相机 SoftAP（SSID 形如 DIRECT-xxxx:ILCE-7C）
  └─ 网关 192.168.122.1
       ├─ 15740/tcp   PTP/IP 命令 + 事件（[01](01-transport-and-discovery.md)）
       ├─ 64321/tcp   设备描述 dd.xml / DigitalImagingDesc.xml、DLNA ContentDirectory
       ├─ 60151/tcp   原厂照片服务
       ├─ 7790/tcp    机身模组侧 HTTP 管理 API（仅启用模组时）
       └─ 22/tcp      SSH 访问认证（部分机型；A7C 不需要）
```

- 相机热点是**无互联网网络**（无 `NET_CAPABILITY_INTERNET`），手机系统会倾向于回落到有互联网的家 Wi-Fi → 这是绝大多数「连不上 / 过一会掉线」的根因。
- A7C 2.03 原厂 P2P 热点已实测支持 **5 GHz**（本机 `adb` 读 `Frequency` 为 5825 MHz）；2.4 GHz 亦可用。
- 设备描述字段：`friendlyName=ILCE-7C`、`X_ModelName`、`X_FirmwareVersion`（2.02 / 2.03）、`X_Category=ILCE`、`X_ServerType=Control with Smartphone`、`X_PTP_Versions=3.00`、`X_PTP_PairingNecessity`（`Necessary` / `Unnecessary`）、`X_MacAddress`（隐私字段，脱敏）。`X_PTP_Versions` 非空表示支持 PTP/IP 遥控路径。A7C 无 `X_SSH_Support`，抓包无 22 端口 → **不需要 SSH**。

<a id="connection-android"></a>
## 2. Android 绑定无互联网热点（关键）

### 2.1 主路径 `WifiNetworkSpecifier`

```
NetworkRequest.Builder()
    .addTransportType(TRANSPORT_WIFI)
    .removeCapability(NET_CAPABILITY_INTERNET)
    .setNetworkSpecifier(WifiNetworkSpecifier.Builder()
        .setSsidPattern / setSsid(精确 SSID)
        .setWpa2Passphrase(密码)
        .build())
ConnectivityManager.requestNetwork(request, callback)   // 无 timeout 重载
→ onAvailable(network)：bindProcessToNetwork / network.socketFactory 绑定
```

- **必须用 `network.socketFactory` 创建到 `192.168.122.1` 的 Socket / HTTP 连接**，否则 Android 会把该地址路由到蜂窝数据。
- **callback 必须常驻注册**：注销 callback 即释放请求并断开相机网络。
- **必须用无 timeout 的 `requestNetwork(request, callback)` 重载**。三参重载 `requestNetwork(request, callback, timeoutMs)` 会由框架在超时后**释放请求**（即便 `onAvailable` 已触发），本机实测相机网络只存活约 10 s 就被切回家 Wi-Fi；改用无 timeout 重载 + 自管 `postDelayed` 超时（仅未 `onAvailable` 时注销并返回失败）后，存活延长到约 124 s。
- 权限：Android 12/16 上 `requestNetwork(WifiNetworkSpecifier)` 强制要求 `CHANGE_NETWORK_STATE`；漏声明会在约 12 ms 内被系统拒绝（本机第三方 App 实机日志根因）。该权限为普通权限，安装即授予。
- 系统**确认框**：`WifiNetworkSpecifier` 路径必然弹出系统「是否连接 …」确认框（本机荣耀 Android 12 亦观察到）；参考项目 SC/ALS 都接受该框，**没有「完全无框」的现成答案**。
- 失败原因分流：`hotspot_missing`（热点不可见/密码错/用户取消授权）与 `join_failed`（系统未切换）应分开诊断；`onUnavailable` 的系统原始 message 值得记录。

### 2.2 被证伪/受限的替代路径

| 路径 | 实测结论 |
|---|---|
| `WifiNetworkSuggestion` | 只是候选网络，**无强制切换能力**。本机 `dumpsys wifi` 显示 suggestion 已更新、密码已送达系统，但 `WifiClientModeImpl` 之后没有 `CMD_START_CONNECT` → 系统不愿从有互联网家 Wi-Fi 切到无互联网热点。首次需 `refreshSuggestion` 更新陈旧配置，但仍不解决切换。 |
| `Settings.ACTION_WIFI_ADD_NETWORKS` | 本机 `resolve-activity` 能解析到设置页 Activity，但 `exported=false`，`am start` 抛 `SecurityException / Permission Denial`；退回 `ACTION_WIFI_SETTINGS` 后用户仍未切到相机热点。 |
| `WifiConfiguration` + `enableNetwork` | Android 10+ 受限；仅在已有系统保存网络时可用于复用。 |
| 5 GHz 强制 `setBand(5G)` | 严格请求可能失败，需回退不限频段；A7C 热点已实测 5 GHz，但强制 5G 会误伤 2.4 GHz 场景。 |

### 2.3 5 GHz 优先 API（C 级，第三方 A7C 实测）

- API 34+：`setPreferredChannelsFrequenciesMhz` 传 5 GHz 频率列表，无 5 GHz 时系统自动回退 2.4 GHz；
- API 31–33：`setBand(ScanResult.WIFI_BAND_5_GHZ)` 严格匹配，`onUnavailable` 时回退不限频段重试（严格请求超时 15 s，普通 40 s）；
- 连接成功后读 `NetworkCapabilities.getTransportInfo()` / `WifiManager.getConnectionInfo()` 的频率用于诊断。
- 第三方吞吐自述（另一机型/场景，未复核）：5 GHz 约 4.8 MB/s、2.4 GHz 约 1 MB/s；本机 A7C Wi-Fi 实测约 1 MB/s。

<a id="connection-keepalive"></a>
## 3. 掉线与分层保活（A 级真机时间线）

| 时间 | 事件 |
|---|---|
| `02:53:48` | 注册 `NetworkRequest`（带精确 SSID specifier） |
| `02:53:52` | 连上相机热点，进入取景 |
| `02:55:56` | 系统切回有互联网家 Wi-Fi（约 **124 s**），`current SSID` 变为家网，无 15740 socket |
| 之后 | 取景黑屏、`SocketException: Connection timed out, host: 192.168.122.1, port: 15740`；拍摄各事务逐个超时表现为「一直转圈」 |

`dumpsys wifi` 显示 `WifiNetworkFactory.mActiveSpecificNetworkRequest = null` 而请求仍 `requested=true`，`mUserApprovedAccessPointMap` 保留 App↔AP 批准记录 → ROM 回收无互联网 specifier 网络后回落。实测重复 `requestNetwork` **仍会再弹** `NetworkRequestDialogActivity`（03:12:42），故「批准持久不再弹框」的假设被证伪。

**分层保活清单**：

| 层 | 措施 |
|---|---|
| 链路层 | `WifiLock`（`WIFI_MODE_FULL_LOW_LATENCY`，连上 acquire、解绑/引擎分离 release）+ `MulticastLock`（SSDP 发现需要） |
| 系统层 | 网络状态哨兵：约 **4 s** 断言 `currentWifiSsid()`，**仅真掉线时**用同一已批准 specifier 静默重抢（延迟约 1.5 s、最多 5 次）；健康时**绝不**重发 `requestNetwork` |
| 回调层 | `onLost` → `scheduleReacquire()`；`onAvailable` 只取消自管超时，不注销 callback |
| 应用层 | 取景轮询 fatal 后带退避自动 `reconnect()` 重建 PTP 会话；拍摄加总超时（30 s）兜底 |
| 诊断 | 输出 `lease=<dhcpInfo.leaseDuration>`、`wifiLock=`、`specifier=`、`savedEnabled`/`suggestionStatus`/`current SSID`，用于验证/排除 120 s DHCP 租约假设 |

**关键认识**：约 15–30 Hz 的 `GetObject(0xFFFFC002)` 取景流量 + MulticastLock 仍会掉线 → **数据面 ping / 流量保活不能替代网络层保活**。用户提出的「间隔 ping」直觉的合理内核是「低频状态断言 + 仅掉线时重抢」，而不是持续制造流量。Probe 保活（`ProbeRequest`/`ProbeResponse`）只作用于已建立的 PTP/IP 连接，见 [02](02-handshake-and-session.md) §5。

### 3.1 长连复测定性（2026-12-31 05:43，A 级）

> 全量 `logcat -v threadtime` + 20 s 粒度 `dumpsys` 采样；设备 GIA-AN00 / Android 12（荣耀 ROM）。原始日志 `C:\Users\edo\AppData\Local\Temp\50ni-longrun-0542.log`、采样 `50ni-longrun-samples.txt`。

| 时间 | 事件 |
|---|---|
| `05:43:11` | `requestNetwork` id=2700，specifier `DIRECT-auE1:ILCE-7C`（SSID `DI1776D531`） |
| `05:43:17` | `onAvailable`；`WifiService: acquireWifiLock uid=10244 lockMode=4 tag=50ni-image-camera`；SSID `DIRECT-auE1:ILCE-7C` @5805 MHz，IP `192.168.0.7/16`，网关 `192.168.122.1` |
| `05:43:21` | 取景 `SDIO_OpenSession(1,0)` 被拒（`OperationNotSupported`）→ 回退 ptp；`05:43:22` 起 `GetObject(0xFFFFC002)` 每 66 ms |
| `05:45:20.326` | `isWiFiProSwitchOnGoing = true`；`WifiScoreReport rawScore=67, score=0`；`updateNetworkScore for [237 WIFI] to Score(0)` |
| `05:45:20.334` | `WifiClientModeImpl[wlan0]: CMD_START_CONNECT ... nid=8`（`nid=8` = 家 Wi-Fi `he`，score 60） |
| `05:45:20.342` | `wpa_supplicant: CTRL-EVENT-DISCONNECTED bssid=76:7a:**:**:cf:81 reason=3 locally_generated=1`；`Network disconnection ssid: DI1776D531 reasonCode: 3 locallyGenerated: true` |
| `05:45:20.433` | `notifyType CALLBACK_LOST for [237 WIFI]` → 送达 `REQUEST id=2700` 与 `LISTEN id=2667` |
| `05:45:30/34/38` | 三次重抢 `REGISTER` 2711→2712→2713，**每次**都启动 `com.android.settings/.wifi.NetworkRequestDialogActivity` |
| `05:45:58` | `camera wifi: specifier join timeout ... (join_failed)` + `RELEASE` 2713 |
| `05:46:18`–`05:49:06` | 20 s 粒度采样 9 次，SSID 恒为 `"he"`，**未抢回** |

**定论（推翻此前「相机可能随后关热点」的猜测）**：

1. **掉线由手机 ROM 主动发起，不是相机**：荣耀 WLAN+ / WiFiPro 智能选网在连接后约 **123 s**（与既有 124 s 一致）把无互联网热点评分降到 0，主动 `locally_generated=1` 断开并切回有互联网家 Wi-Fi；`CMD_START_CONNECT nid=8` 是决定性证据。
2. **相机热点全程存在**：掉线后扫描结果仍有 `DI1776D531`（5240 MHz，−58 dBm），App 连接页仍显示「检测到的相机热点 `DIRECT-auE1:ILCE-7C`」与「发现的相机 `192.168.122.1:15740`」。→ 「相机不活跃自动关 Wi-Fi」**不是本次掉线原因**，机身菜单「常时连接」并非当前瓶颈（§7 仍是长期应做的正确引导，但优先级后移）。
3. **`WifiLock` 挡不住这一层**：`dumpsys wifi` 显示 `Locks acquired: 1 full high perf, 0 full low latency`、`Locks held` 仅系统 `P2pLinkManager type=3`；即使锁生效，它也只管射频省电，管不了 `ConnectivityService` 的网络选择。`MulticastLock{50ni-image-ssdp}` 全程持有，3.5 s PTP 保活与 66 ms 取景流量同样无效。
4. **120 s DHCP 租约假设证伪**：相机热点 `leaseDuration=86400`（24 h），家 Wi-Fi 同为 86400；掉线周期与续租无关。
5. **自动重抢在无人值守时无效**：§3 表中「静默重抢」并不静默——每次 `requestNetwork` 都弹系统确认框，无人确认 → join timeout → 留在 `he`。此前 03:12:42 的证伪在此得到完整链路复核。

**对症方向**（与「制造流量」无关）：在系统设置中关闭 WLAN+ / 智能选网 / 自动切换，或让相机热点在连接期间不被判为「无互联网」；重抢路径必须假定需要用户确认，改为前台通知引导一键回连，而不是依赖后台静默完成。

### 3.2 荣耀设置排查：真正生效的是优先级与「自动连接」（2026-12-31 12:33，A 级）

> 用户关掉「WLAN+」后仍持续自动切网，遂对设置界面、全局设置项与 ROM 服务做只读排查。设备 GIA-AN00 / Android 12。`logcat` 采集 `C:\Users\edo\AppData\Local\Temp\50ni-priority-test-1237.log`。

| 检查项 | 实测值 | 判定 |
|---|---|---|
| 设置 → WLAN → **网络加速** | 已关闭 | 无关 |
| 更多 WLAN 设置 → **WLAN+** | **已关闭**（界面开关灰色） | 用户已关对，但**不足以阻止切网** |
| `settings get global hn_wifipro_enable` | `true` | 与界面 WLAN+ 开关**不对应**；不是诊断该开关的可靠键 |
| `WiFi_PRO_WifiProStateMachine` | 每秒 `APP_SERVICE_QOE_NOTIFY Qoe info 10244,...`（uid 10244 = 本 App），`mIsAppInBlacklist=false`、`mIsWiFiNoInternet=false` | 即使 WLAN+ 关，ROM 的 QoE 评估服务仍活跃 |
| `settings get system wifi_ap_manual_connect` | `1`，界面「设置网络连接方法」= **自动连接**（另有「手动连接」「总是询问」） | **关键开关之一**：允许系统自动选择/切换网络 |
| 更多 WLAN 设置 → **接入点优先级设定** | `DIRECT-auE1:ILCE-7C` = **优先级 1（最低）**，`he` = 2，`ASUS` = 10 等；可选 1–10 | **决定性证据**：相机热点在已保存接入点里排最低，系统自动选网必然切回 `he` |
| `settings get system wifi_to_pdp` | `1` | WLAN 无互联网时切移动数据/提示，叠加放大「无互联网」判定 |
| `settings get system smart_network_switching` / `wifipro_auto_open_state` | `0` / `0` | 已关 |
| App 侧 `NetworkRequest` | `addTransportType(WIFI)` + `removeCapability(INTERNET)` + `setNetworkSpecifier`，无 timeout 重载 | **App 无错**，与 SonyCompanion 做法一致 |

**修正 §3.1 的「关 WLAN+」结论**：`isWiFiProSwitchOnGoing=true` 说明 WiFiPro 参与了那次切换，但关闭界面 WLAN+ 并未消除切网；真正持续生效的是「**设置网络连接方法 = 自动连接**」叠加「**接入点优先级：相机热点最低**」。这与 05:45 `CMD_START_CONNECT nid=8`（切回 `he`）完全吻合。

**已执行的修复（可逆）**：把 `DIRECT-auE1:ILCE-7C` 优先级从 **1 调到 10**（系统 Toast「原优先级=1，新设定=10」，其余网络顺延：`he` 2→1）。这是副作用最小的单点改动，只影响该热点的选网排序。若复测仍切，再把「设置网络连接方法」改为「手动连接」（副作用：日常连家 Wi-Fi 也需手动选），并评估关闭 `wifi_to_pdp`。

**待复测**：连上相机热点后静置 ≥5 分钟，看 123 s 周期是否消失、是否还出现 `CMD_START_CONNECT` 与 `locally_generated=1`。参考项目检索（`a7c-lut-studio` / `SonyCompanion` / `a7c_custom_lut` / `sevensee` / `phonekit`）**未命中**系统「接入点优先级 / 网络连接方法」相关经验，本结论为本机 A 级实测。

<a id="connection-credentials"></a>
## 4. 凭据获取：扫码与 NFC

### 4.1 扫码载荷（C 级，SC/ALS 实测）

- Sony 自定义：`W01:S:<id>;P:<pw>;C:<model>;M:<mac>;`（缺前缀时补 `DIRECT-`，有 `C` 时拼 `DIRECT-${S}:${C}`）；
- 标准 `WIFI:S:<ssid>;T:WPA;P:<pw>;;`（处理 `\;` / `\:` 转义）；
- 其它载荷：`CAMERA:IP:...;PORT:...;NAME:...`（PORT 默认 64321）、JSON、URL、裸 `ip:port`、通用键值。
- 隐私对照：第三方 ALS 明确 **Wi-Fi 密码不写 localStorage**，扫码一次拿到 SSID+密码从源头避开密码持久化与陈旧配置；与「记住密码」需求相反，登记为风险对照。

### 4.2 NFC（C 级，A7C 第三方实测）

- A7C 标签含 2 条 NDEF：`application/x-sony-pmm`（内部 `DIRECT-xxxx:ILCE-7C` + 密码）与 `android.com:pkg`（官方 App AAR）；MIME 全集还有 `application/vnd.wfa.wsc` / `vnd.sony.cam` / `vnd.sony.camera` / `com.sony.cam`。
- WSC TLV：`0x1045` SSID、`0x1027` Key、`0x1020` MAC；Sony PMM 样例头 `00 01 00 01`、SSID `0x1010`、密码 `0x1001`。
- FeliCa（`NfcF`）标签常无 NDEF（`0 records`）→ 需 NDEF 补读，或回退 BLE / 二维码 / 手动连接。
- 系统默认 NFC 处理可能被官方 App 占用（AAR 优先），需清除默认或停用才能由第三方 App 拉起。
- 命中凭据后直接 `WifiNetworkSpecifier` 直连热点（§2.1），即可在已连家 Wi-Fi 时读取相机网络资源。

<a id="connection-ble"></a>
## 5. BLE GATT（连接面旁路，机型差异极大）

### 5.1 服务与特征

| 服务 | 特征 | 用途 |
|---|---|---|
| `8000CC00-CC00-FFFF-FFFF-FFFFFFFFFFFF` | `CC01` Notify、`CC02` Write、`CC05` Notify、`CC06` Read SSID、`CC07` Read 密码 | 触发热点 / 读凭据 |
| 同上（α6700 等新机型） | `CC03` 推送通知、`CC08` WIFI_ON 写、`CC09` CAMERA_STATUS、`CC0A` 固件版本、`CC0B` 型号、`CC0C` BSSID | BLE 唤醒与状态 |
| `8000DD00-DD00-FFFF-FFFF-FFFFFFFFFFFF` | `DD11` LOCATION_WRITE、`DD21` CONFIG、`DD30` LOCK、`DD31` ENABLE | GPS 位置联动（大端 89/95 B 载荷） |

- BLE 广播按 Sony 厂商 ID **`0x012D`** 过滤；6 字节厂商头 `03 00 <proto> 00 <model2bytes>` 后为 TLV（两种格式 `[tag, 0x00, value]` 与 `[tag, len, bytes...]`）；tag `0x21` 的 `bit0x40` 开机、`bit0x20` 支持 Wi-Fi 交接、`bit0x10` Wi-Fi 活动；tag `0x22` 的 `bit0x40` 表示相机停在配对画面。
- `CC09` 的 tag `0x0001` = Wi-Fi 模块状态：`0` Terminated / `1` Launching / `2` Launched / `3` Terminating。
- `CC08` 写 `[0x01]` 唤醒 AP、`[0x00]` 关闭；若机身从未批准过智能手机/PC 遥控连接，读写会返回 ATT `0x9D`。
- `CC06`/`CC07` 等字符串特征带 3 字节二进制前缀（`[01, 00, len, ...]` 或 `[len, 0, 0, ...]`），需剥离后按 UTF-8 ASCII + NUL padding 解析。

### 5.2 A7C 2.02 的实测差异（ACL / ALS，C 级）

- A7C 的 `8000CC00` **没有 `CC08`/`CC09`**（部分记录还称只有 `CC01/CC02/CC05/CC06/CC07`）→ **不可**用 BLE `CC08` 唤醒 A7C 热点。
- 触发入口：写 `CC02 = 00`（写 `status=0` 或 `144` 均视为触发到达）；随后**保持 GATT 连接**约 500 ms 轮询读 `CC06`/`CC07`（一次只发一个 GATT 操作），相机进入热点后约 3–4 s 才写入凭据；最长等 10–15 s，读到 `02 00 00` 应继续等待。
- 凭据格式：`[len+2, 0x00, 0x00, <len 字节 ASCII>]`，总长 `len+3`，`raw[0] == raw.size - 1`；SSID 上限 32 B、密码 64 B（NUL 结尾 C 串）。
- GATT 状态：`133` 内部错误 → 断开重连重试一次；`19` 链路断开；CCCD 订阅不是必需前置。
- 模组侧会话：`7790/tcp` HTTP 管理服务（`X-Cam-Token` 6 位口令、5 次失败锁 10 s、请求头 ≤ 4 KiB、PUT 体 ≤ 64 KiB、空闲 15 s、10 分钟无 7790 活动自动停止、启动 25 s 超时）；`64321`/`60151` 原厂 DLNA/照片接收；会话停止后热点关闭，相机需数十秒重新接入原保存 Wi-Fi。
- **红线**：以上 7790 / 模组细节属于机身模组侧能力，超出「纯客户端」路线；此处仅作连接面协议事实记录，不作为实现依据。

### 5.3 与 PTP/IP 的关系

BLE 只负责「唤醒热点 / 取凭据」，**不承载 PTP 业务**；拿到凭据后仍走 §2.1 的网络绑定，再走 [01](01-transport-and-discovery.md) 的 TCP 15740。α6700 的 SSH 22 访问认证（TOFU host-key pinning + 本地端口转发到 15740）也属连接面差异，**A7C 无此路径**。

<a id="connection-discovery"></a>
## 6. 发现与扫描策略（补充 [01](01-transport-and-discovery.md) §5）

- 直连 `192.168.122.1` 的 `15740` / `22` 探测 → SSDP M-SEARCH（`239.255.255.250:1900`，ST 为 `urn:schemas-sony-com:service:ScalarWebAPI:1` 与 `upnp:rootdevice`）→ 并发扫 `/24`（信号量 48、单主机超时 260 ms）。
- 接口优先级 `ap*/swlan*` = 0、`wlan*` = 1、其它 = 2；跳过 `tun/tap/wg/tailscale/rmnet/ccmni` 等 VPN/蜂窝接口；需要 `MulticastLock` 才能收 SSDP 响应。
- 判定「像 Sony 相机」：`15740` 通，或 `64321` 通，或 `22` 通且 banner 前 96 B 不含 `OpenSSH`/`dropbear`。
- 相机作为 STA 接入路由器/手机热点时，被动 BLE 凭据广播**不得**覆盖用户选择的「自动发现主机」模式。

<a id="connection-cameraside"></a>
## 7. 相机侧「不活跃自动关闭 Wi-Fi」

| 事实 | 值 / 结论 |
|---|---|
| `0xD296 WiFi Power OFF Enable Status` | `DISABLE=0` / `ENABLE=1` / `UNDEFINED=255`；`ENABLE=1` = 允许断电 = 机身「常時接続」**关**（语义反的） |
| 官方 App 行为 | **只读**该属性，`!= ENABLE` 时提示「常時接続がONです。」并拒绝下发 `0xD2E8`；**从不写** `0xD296` |
| `0xD2E8 WiFiPowerOff` | 控制码，按下/释放以关闭相机 Wi-Fi；客户端**绝不主动发** |
| BLE 唤醒 | α6700 可用 `CC08`；**A7C 无 `CC08`，不可用** |

**App 活跃时可落地的做法**（与参考项目一致）：

1. 周期性 PTP 会话活动（第三方 idle polling **3.5 s** / 官方取景流），让机身不判「无操作」；
2. 读 `0xD296` 把「常时连接 ON/OFF」呈现给用户，OFF 时引导去机身菜单开启；**不写**该属性；
3. 手机侧 `WifiLock` + 4 s 网络状态哨兵 + `onLost` 重抢（§3）属另一层，与相机侧策略互补；
4. 绝不发 `0xD2E8`，也不依赖 BLE 唤醒 A7C。

**优先级修正（2026-12-31 长连复测，见 §3.1 / §3.2）**：掉线后相机热点仍在扫描结果、App 仍能探测到 `192.168.122.1:15740`，说明实测掉线是**手机 ROM 智能选网切走**而非相机关热点。因此「相机侧不活跃关闭 Wi-Fi」应作为长期引导项保留，但**不是当前 2 分钟掉线的瓶颈**；先解决手机侧选网（接入点优先级 / 自动连接，§3.2）与重抢确认框问题（§3.1）。

<a id="connection-troubleshoot"></a>
## 8. 连接层故障速查

| 现象 | 优先检查 |
|---|---|
| 输密码后连不上、提示「确认热点已开启」 | 是否用了 suggestion 静默路径（无强制切换）；改回 `WifiNetworkSpecifier`；查 `CHANGE_NETWORK_STATE` 权限、SSID 精确匹配 |
| 连上约 10 s 就掉 | 是否用了三参 `requestNetwork(..., timeoutMs)`；改无 timeout 重载、callback 常驻 |
| 约 2 分钟掉线、取景失败 | **荣耀按「接入点优先级 + 自动连接」选网**：相机热点无互联网被降分，切回优先级更高的家 Wi-Fi（§3.1 的 123 s 周期、`locally_generated=1`）；**关 WLAN+ 不够**，优先把相机热点在「更多 WLAN 设置 → 接入点优先级设定」调到最高、或把「设置网络连接方法」改「手动连接」（§3.2）；`lease=86400` 与租约无关，WifiLock 挡不住这一层 |
| 系统确认框反复弹出 | 健康时是否重复 `requestNetwork`；批准记录按 App+AP 持久但**重抢同样会弹框**，无人确认必然 `join timeout`（§3.1） |
| 拍摄一直转圈 | 网络已掉；查 `/proc/net/tcp` 无 15740 socket；拍摄加总超时并与 `0xD215` 判定对齐 |
| 无互联网热点地址走蜂窝 | Socket / HTTP 是否用 `network.socketFactory` 或绑定到 `Network` |
