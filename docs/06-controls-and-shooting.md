# 06 · 控制码、按键系统与拍摄链路

> 分类：控制面 / 遥控与拍摄（controls & shooting）
> 依据：只读枚举表（31 控制码、8 控制值）；A7C 2.02/2.03 抓包与官方 App 请求级行为观察；第三方 α6700 实测时序与合焦门控
> 核实状态：控制码/值/载荷宽度为 B 级；拍摄时序与 `0xD213` 合焦门控为 C 级（三方交叉一致，**A7C 待实测**）
> 索引：[INDEX.md](../INDEX.md) · [CODE_MAP.md](../CODE_MAP.md)

<a id="controls-protocol"></a>
## 1. `SDIO_ControlDevice (0x9207)` 协议

- `OperationRequest`：`dataPhase = 2 (DataOut)`，`params = [EnumControlCode]`。
- `DataOut` 载荷为控制值，宽度由控制码决定；按枚举 ordinal 分组：

| 载荷宽度 | 典型控制码 |
|---|---|
| `u16 LE` | S1 / S2 / AEL / AFL / MovieRec / FEL、FocusStepNear / Far 等（按钮与步进类） |
| `u8` | ProgramShift、ZoomOperation 的方向值 |
| `u32 LE` | AFAreaPosition、RemoteTouchOperation（坐标类） |
| 0 字节 | WhiteBalanceInitialization、HighResolutionSSAdjust 等无参触发类 |

> 精确「控制码 → 宽度」以枚举表 ordinal 为准；常用快门/录像/变焦控制码为 `u16 LE` 或 `u8`。

### 1.1 控制值（8 项）

| 动作 | 值 | 说明 |
|---|---|---|
| Up / Plus | `+1` | 释放、加方向 |
| Down | `+2` | 按下 |
| Minus | `-1`（`0xFFFFFFFF`） | 减方向 |
| Stop | `0` | 停止（变焦/对焦等） |
| Far | `+2` | 对焦向远 |
| Near | `-2`（`0xFFFFFFFE`） | 对焦向近 |

按下/释放通过值区分：按下发 `Down(2)` / `Near` / `Plus`，释放发 `Up(1)` / `Stop(0)`。

<a id="controls-table"></a>
## 2. 控制码表（31 项）

| 码 | 名称 | 码 | 名称 |
|---|---|---|---|
| `0xD2C1` | **S1Button**（半按快门） | `0xD2D7` | FocusStepNear |
| `0xD2C2` | **S2Button**（全按快门） | `0xD2D8` | FocusStepFar |
| `0xD2C3` | AELButton | `0xD2D9` | AWBLButton |
| `0xD2C4` | AFLButton | `0xD2DA` | ProgramShift |
| `0xD2C7` | RequestOneShooting | `0xD2DB` | WhiteBalanceInitialization |
| `0xD2C8` | **MovieRecButton** | `0xD2DC` | AFAreaPosition |
| `0xD2C9` | FELButton | `0xD2DD` | **ZoomOperation** |
| `0xD2CD..0xD2D0` | RemoteKey Up/Down/Left/Right | `0xD2E3` | HighResolutionSSAdjust |
| `0xD2D1` | **NearFar** | `0xD2E4` / `0xD2E5` | RemoteTouchOperation / Cancel |
| `0xD2D2` | AFMFHold | `0xD2E8` | WiFiPowerOff |
| `0xD2D3` / `0xD2D4` | CancelPixelShiftShooting / PixelShiftShootingMode | `0xD2F0` | HighResolutionSSAdjustInIntegralMultiples |
| `0xD2D5` / `0xD2D6` | HFRStandby / HFRRecordingCancel | `0xD2F1` | FlickerScan |

另有 `0xD308`（WifiDirectModeOff）出现在第三方断开流程中，不在 31 项枚举表内（C 级）。

<a id="controls-basics"></a>
## 3. 基本动作

- **快门**：半按 `S1Button (0xD2C1)` 发 `Down(+2)`；释放发 `Up(+1)`。全按 `S2Button (0xD2C2)` 发 `Down(+2)` 后立即 `Up(+1)`，随后释放 `S1`。
- **录像**：`MovieRecButton (0xD2C8)` 用 Down/Up 切换（第三方 80 ms 按 / 80 ms 停）；录制状态以属性 `0xD21D`（A7C：Movie Recording State，`Range 0..2`）或 `0xD21F`（α6700：Recording State）与事件为准，**机型差异见 [05](05-device-properties.md) §5**。
- **变焦**：`ZoomOperation (0xD2DD)` 发方向值，停止发 `Stop(0)`；或 `NearFar (0xD2D1)`。
- **对焦步进**：`FocusStepNear (0xD2D7)` / `FocusStepFar (0xD2D8)`。
- **触控 AF**：`RemoteTouchOperation (0xD2E4)` / `RemoteTouchCancel (0xD2E5)`；`AFAreaPosition (0xD2DC)` 为 `u32 LE` 坐标。
- `RequestOneShooting (0xD2C7)` 的发送值与 A7C 是否可用**待实测**。

<a id="controls-shutter"></a>
## 4. 拍摄链路与合焦门控

### 4.1 官方 App 的完整调用链（A7C 请求级事实）

```
UI 快门触摸
  ActionDown   → pressButton(S1)   [0xD2C1, Down=2]     按住式半按
  ActionUp     → pressButton(S2) [0xD2C2, Down]
                 releaseButton(S2) [0xD2C2, Up]
                 releaseButton(S1) [0xD2C1, Up]
  ActionCancel → releaseButton(S1)  （cancelAutoFocus 即释放 S1）
  每条经 SDIO_ControlDevice(0x9207, DataOut, params=[controlCode], payload)
  → 事件 0xC203 → SDIO_GetAllExtDevicePropInfo [1]
  → ShootingFileInfo(0xD215) 变化 → PostView 拉预览图
  → 拍摄模式状态机按属性链切换
```

拍摄模式判定优先级链（官方）：`HFRRecordingState → MovieRecordingState → ExposureProgramMode → StillCaptureMode → RemainingNoiseReductionTime → BulbTimer+ShutterSpeed → StillShoot`。

### 4.2 合焦门控（三方交叉一致，A7C 待实测）

固定半按延时容易「返回 OK 但不出片」。更可靠的做法是**按 `focusIndication (0xD213)` 等合焦再抬 S1**：

- 官方枚举取值：`2 = [AF-S] Focussed, AF Locked`、`5 = [AF-C] Tracking`、`6 = [AF-C] Focussed`；`3`/`7` 为低对比未合焦。
- 第三方 α6700 时序：S1 Down 后先等 220 ms，再每 110 ms 读 `0x9209` 全量属性，命中 `currentValue ∈ {2,5,6}` 才进入 S2，最多 650 ms；异常路径必须总释放 S1。
- 对照：某些客户端用固定 `halfPressHold=900 ms` 盲等 → 属待改进项（P1）。
- 第三方快门脉冲参考：S1↓ → 160 ms → S2↓ → 80 ms → S2↑ → 40 ms → S1↑ → 60 ms。

### 4.3 排查「不出片」的协议侧检查项

1. 相机 LCD 是否显示「正在从连接的设备导入影像」→ `0x9212` 让机身进入 ContentsTransferMode 并**禁用快门释放**（[08](08-media-transfer.md) §2）；
2. `0xD215` 是否真的置 `bit15`（须与事件判定一致，不得把「控制指令 OK」当作「已拍摄」）；
3. `tid` 迟到帧是否连锁导致事务失配（[03](03-transactions-and-events.md) §1）；
4. 取景轮询是否与控制事务争用同一串行队列；
5. `0x920C FreeObjectHandle` 释放句柄**不是**不出片的根因（A7C 真机已证伪该假设）。

<a id="controls-chain"></a>
## 5. 典型控制链路（含失败语义）

```
SDIO_ControlDevice(0x9207, [0xD2C2], u16(2)) → OperationResponse 0x2001
  → 事件 0xC203 → SDIO_GetAllExtDevicePropInfo [1]
  → 0xD215 bit15 就绪 → GetObjectInfo/GetPartialObject(0xFFFFC001)
  → 曝光参数随属性刷新更新 UI
```

- 控制类事务失败**不自动重试**，避免重复触发快门/录像。
- `0xC203` 刷新过于频繁时按 UI 可见项节流（A7C Wi-Fi 带宽有限）。
- 拍摄整体应有**总超时兜底**（如 30 s），避免链路掉线后各事务逐个超时导致「一直转圈」。

<a id="controls-wifi"></a>
## 6. Wi-Fi 电源控制（相机侧）

| 项 | 值 | 说明 |
|---|---|---|
| `0xD296` | WiFi Power OFF Enable Status（属性） | `DISABLE=0` / `ENABLE=1` / `UNDEFINED=255`；**语义是反的**：`ENABLE=1` = 允许断电 = 机身「常時接続」**关** |
| `0xD2E8` | WiFiPowerOff（控制码） | 按下/释放该按钮以关闭相机 Wi-Fi |

官方 App 的断电逻辑：**只读** `0xD296` 的 `currentValue` 与 `isEnable`，`!= ENABLE` 时提示「常時接続がONです。」并**拒绝**下发 `0xD2E8`；`== ENABLE` 才按/放该按钮。官方**从不写** `0xD296`。能力判断用 `0x9202` 返回的控制码清单是否含 `0xD2E8`。

→ **结论**：`0xD296` 是机身菜单「常时连接」的**状态镜像**，不是 App 可用来「阻止相机关 Wi-Fi」的开关。客户端应只读并呈现状态、OFF 时引导用户去机身菜单开启；**绝不主动发 `0xD2E8`**。保活做法见 [09](09-connection-layer.md) §7。
