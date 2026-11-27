# 侧滑指示器（两档）+ 交互模式（松手/Flyme）+ 大栏开合动画 · 修复与回机验收 — 2026-11-27

> 性质：**只改源码 + 单目标构建**。设备不在（无 USB，只有离线 `192.168.50.89:5555`，未尝试无线），
> **未上机、未装包、未产出任何截图/帧**，文中每一条视觉结论都标了"待设备"。未提交（本树非 git 仓库）。

## 0. 方向纠正与本轮结论

需求方已明确纠正：**Flyme 不是第三种指示器样式，而是"交互模式"**。本轮按纠正后的口径实施。

| 项 | 结论 | 证据/状态 |
|---|---|---|
| 指示器样式保持两档 | `onyxui_back_gesture_style` 仍只有 `0 / 1`，**没有**第三个值，**无需回退** | 源码核实：`OnyxLabKnobs.java:141-143`；Settings `onyx_lab.xml:266`、数组 size=2 |
| 交互模式选择器 | `onyxui_edge_interaction_mode`（Secure，`0=松手触发 / 1=Flyme`）Settings 可见可切，中英文案补齐 | `onyx_lab.xml:250`、`OnyxLabFragment.java:276`、APK 内已验证 |
| Flyme 真实状态机 | 停顿即出胶囊 → 滑动选中（底部色条）→ 松手启动 → 上滑红叉 → 滑到红叉松手收回：**代码已接线**；本轮补了色条可见性 | `OnyxEdgeBump`、`OnyxEdgeRailView`（见 §3）；视觉效果**待设备** |
| 大栏开合动画 | 调用链完整；"实测没动画"的根因是**开放曲线前载** + **首开整张网格布局吃掉首帧**，已修 | 曲线数值与归档帧证据互证（§4）；**新帧待设备** |
| 构建 | Settings exit=0、SystemUI exit=0，均经 flock 单目标，产物 sha 在 §5 | 已验 |

---

## 1. 指示器样式：两档（未动 key，无第三档）

| 值 | 常量 | 实现类 | Settings 文案（en / zh-rCN） |
|---|---|---|---|
| 0 | `BACK_GESTURE_STYLE_A13` | `NavigationBarEdgePanel`（原来的圆形箭头） | Original round arrow / 原来的圆形箭头 |
| 1（默认） | `BACK_GESTURE_STYLE_A14` | `BackPanelBackNavigationPlugin`（A15 圆形箭头，`BackPanel` 家族） | A15 round arrow / A15 圆形箭头 |

- 解析：`OnyxLabKnobs.getBackGestureStyle()`（`OnyxLabKnobs.java:230-243`）先读 `onyxui_back_gesture_style`，
  非法值才回落到旧键 `onyxui_back_gesture_new_animation` 做一次性迁移（旧 1→样式 1，旧 0→样式 0），两者都没有则默认 1。
- 选择：`EdgeBackGestureHandler.createEdgeBackPlugin()`（`EdgeBackGestureHandler.java:549-556`）按样式返回上面两个插件。
- 即时生效：`registerBackGestureStyleObserver()`（`:564-590`）同时观察新键与旧别名，行变化时
  `setEdgeBackPlugin(createEdgeBackPlugin())` 原地重建插件，下一次手势即新样式，不重启。
- 重启保持：Secure 是唯一存储，见 §2。
- **本轮没有新增 `Flyme` 值**；`OnyxLabKnobs` 的注释已写明"Flyme 不是第三个值"（`:129-143`）。

### 1.1 审计：`OnyxEdgeHandleView` 是否还在用

`OnyxEdgeBump.showIndicator(int, float)`（`OnyxEdgeBump.java:654`）在全树**零调用者**，
所以休眠 overlay 仍是休眠：唯一活体指示器是 `BackPanel`（样式 1）/ `NavigationBarEdgePanel`（样式 0）。
`OnyxEdgeRailView` 只借用它的 `WIDTH_DP` 当胶囊起点的球径（`OnyxEdgeRailView.java:201-202`），不新增窗口。

---

## 2. 交互模式：key / 单一真源 / 即时生效 / 重启保持

| 项 | 值 |
|---|---|
| key | `onyxui_edge_interaction_mode`（`Settings.Secure`，per-user，`OnyxLabKnobs.java:196-200`） |
| 档位 | `0 = 松手触发（默认）`、`1 = Flyme 模式` |
| Settings 行 | `res/xml/onyx_lab.xml:250`（`ListPreference`，`entries/entryValues` 与数值一一对应） |
| Settings 注册 | `OnyxLabFragment.STYLE_KNOBS`（`OnyxLabFragment.java:276`，`NS_SECURE, def=0`） |
| 写入 | `onPreferenceChange()`（`OnyxLabFragment.java:467-490`）→ `write()`（`:559`）→ `Settings.Secure.putIntForUser(... USER_CURRENT)` |
| 回读/镜像 | 行是 `persistent="false"`，**Settings 提供方是唯一存储**；`syncFromSettings()`（`:449-465`）在建页与 `onResume` 把 Secure 值写回 `ListPreference`，界面值与 Secure 值不会分叉 |

**关于"Preferences 镜像/双写"**：本树 Settings 的既有机制就是"只写 Secure、读写都走 provider、界面每次 resume 回读"。
按"以真实机制为准、不要造第二套"的要求，**没有**再加 `SharedPreferences`/DevicePrefs 副本——
那会制造第二真源，反而出现两侧不一致。`persistent="false"` + `syncFromSettings()` 就是这里的"一致"。

- 即时生效：`OnyxEdgeBump.start()` 把该键注册进 `TunerService`（`OnyxEdgeBump.java:243-247`），
  `onTuningChanged()` 在 `:292-306` 更新 `mInteractionMode`，**下一次手势**按新模式跑；若此刻已有胶囊，
  按注释约定整块丢弃（`detachCapsule()`），不让半程手势换语义。
- 重启保持：Secure per-user，天然持久。
- 文案：`values/onyx_lab_strings.xml:103-113`、`values-zh-rCN`、`values-zh-rTW`，
  标题 `Interaction mode / 交互模式`，档位 `松手触发（默认）/ Flyme 模式`。

---

## 3. Flyme 交互：真实状态机审计（现状 → 缺口 → 修复）

两档共用**同一套**胶囊/指示器/大栏视觉：`OnyxEdgeBump.attachCapsule()` 只多传一个 `isFlyme()` 布尔
（`OnyxEdgeBump.java:777-779`），`OnyxEdgeRailView` 内部只切状态机（`mFlyme`）。没有第二套布局。

| # | 状态机节点 | 触发链（文件:行） | 现状 |
|---|---|---|---|
| 1 | 达到触发条件 → **胶囊立即出现（不等松手）** | `updateCombinedHold()`（`EdgeBackGestureHandler.java:806-856`）过阈值后静止 `holdMs` → `onCombinedHoldTimeout()`（`:858-866`）→ `OnyxEdgeBump.onHoldLatched()` → `attachForHold()`（`OnyxEdgeBump.java:443-451`）→ `attachCapsule()` + `beginFlymeDrag()` | 已实现（松手模式此路径 no-op） |
| 2 | 同一根手指**滑动选应用** | `onCombinedMove()`（`EdgeBackGestureHandler.java:815`）→ `OnyxEdgeBump.onCombinedMove()`（`:462-471`）→ `onFlymeMove()` → `updateFlymeSelection()`（`OnyxEdgeRailView.java:1451-1490`，按 y 最近命中） | 已实现 |
| 3 | 选中项**底部颜色指示条** | `draw()`（`OnyxEdgeRailView.java:1596-1620`）：`mBarIndex` → 圆角条，宽 `max(8dp, 0.56*图标宽)`、高 `3dp`（`:246`），颜色取主题 `colorAccent`，兜底 `system_accent1_500`（`:1566-1585`） | 修复：见 3.1 |
| 4 | **松手启动**该应用 | `onFlymeRelease()`（`:1391-1412`）→ `launchAndDismiss()` → `dismissAll()` → 胶囊 200ms 退场结束后才 `onLaunch()` | 已实现（先退场后启动） |
| 5 | 胶囊区域**继续上滑 → 红叉**；滑到红叉**松手收回** | `updateFlymeSelection()` 的 `above` 分支 → `showCross()`；`onFlymeRelease()` 的 `onCross = mCrossShown && mCrossHot` → `dismissAll()` | 已实现（热区 `CROSS_HOT_SLOP_DP=10dp`，热态画白环） |
| 6 | 取消/多点/回拖 | `onBackGestureFinished()` → `onFlymeCancel()`（`:1427-1437`）→ 带退场收回 | 已实现 |

### 3.1 缺口与修复：色条"设备上从未拍到"

归档验收曾记录：dump `sel=0`（选中成立）但四张截图 + 15.9s 视频逐像素扫描都没有 accent 色条。
根因不是"没画"，而是**可见窗口为零**：

1. 旧 `draw()` 的守卫是 `icon == null || !mFlymeTracking`——**抬手那一刻就清**；
2. 手指按住时，色条正好在指尖下方被遮挡；
3. 截图/录屏要另一只手或 adb，抬手后色条已不存在。

修复：色条改挂在新的 `mBarIndex`（`OnyxEdgeRailView.java:338`）上，**跨过抬手**保留，
随胶囊 200ms 退场 `mSelectBar.setAlpha(255 * capsuleHost.alpha)` 一起淡出；只在"红叉"或"打开大栏"时清空
（`:1400-1405`），取消路径也清空（`:1433`）。dump 新增 `bar=` 字段（`:590`）可直接核对。

> 形态依据：本树**没有** Flyme 参考源码或贴图（全树相关 `grep -ri flyme` 只命中代码注释与 Settings 注释）。
> 色条与红叉都是**代码绘制**（`draw()` 的 roundRect；`CrossView` 的 canvas 圆+叉），
> 颜色全部走 token（`onyx_edge_dismiss_red` / `onyx_edge_dismiss_on_red`、主题 accent），
> 没有用位图代替 vector，也没有写死 412×502。形态按需求方给出的状态机描述实现。

---

## 4. 大栏（更多应用）开合动画：调用链、根因、修复

### 4.1 调用链（唯一路径）

| 动作 | 入口 | 落点 |
|---|---|---|
| 打开（松手模式） | 胶囊底部"更多应用"按钮点击（`OnyxEdgeRailView.java:415-420`） | `showPanel()`（`:1119-1148`）→ `animatePanel(true)`（`:1193-1236`） |
| 打开（Flyme 模式） | 松手落在该按钮上（`:1391-1412` 的 `onMore`） | 同上 `showPanel()` |
| 收起（再点按钮 / ×） | `:415-420` / `:478-484` | `closePanel()`（`:1150-1168`）→ `animatePanel(false)` |
| 收起（点外部 / 边缘返回） | `onTouchEvent` DOWN → `closeTopLayer()`（`:1069-1078`） | 同上 |
| 收起（启动应用 / 红叉） | `dismissAll()`（`:1082-1099`） | 面板 200ms 与胶囊退场并行；`GONE` 只在动画结束（`:1200-1235`） |

不变量（已核实）：**单一可逆 `ValueAnimator`**（重入先 `cancel`，从当前帧反向）；`setVisibility(VISIBLE)`
只在起播前（为了让第 0 帧可绘制），`GONE` 只在收起动画 `onAnimationEnd`；长度 `mPanelH = mCapsuleH`、
`mPanelTop = mCapsuleTop`（`computeGeometry()` `:722-770`），起播/收播都从"更多按钮"侧进出。

### 4.2 为什么用户实测"打开没有动画"

不是"没调用"、不是 `setVisibility` 直切、也不是 `mPanelT` 被重置——三处逐一排除了
（`mPanelHost` 的可见性写入只有：构造 `GONE`、`showPanel` `VISIBLE`、`animatePanel` 结束 `GONE`；
`mPanelT` 只由 `applyPanelFrame` 写入）。真正的两处原因是：

1. **展开曲线是"前载"的**：旧代码 `EMPHASIZED_DECELERATE = (0.05, 0.7, 0.1, 1.0)`。
   320ms 里 **22ms 就到 52%、127ms 到 92%**——屏幕上第一、二个合成帧就已经接近全开。
   收起用的是后载的 `EMPHASIZED_ACCELERATE (0.3, 0, 0.8, 0.15)`，中间态停得久，
   所以归档里**只有收起拍到中间帧**（f281 面板 ≈0.69 倍宽），打开从来没有中间帧。
2. **首次打开在点击回调里重建整张网格**：每个可启动应用两个 View，重建 + 首帧布局与动画第一拍同一次遍历，
   在这台低刷新设备上直接吃掉开头几十到上百毫秒。

### 4.3 修复

| 改动 | 位置 | 说明 |
|---|---|---|
| 展开改用 M3 **emphasized** `(0.2, 0, 0, 1.0)`，仍 320ms | `:185-190`、`:1214` | 运动摊到整段（80ms≈61%、160ms≈88%），首帧不再近全开；收起保持 200ms emphasized-accelerate（"收起稍快"） |
| 网格按需重建 | `mPanelDirty` `:293`、`showPanel` `:1123-1125`、`setApps` `:913-918`、`onSizeChanged` `:703-707` | 只在应用列表或格子几何变化后重建，重复打开不再付首帧布局税 |
| 动画器延后一帧起步 | `showPanel` `:1130-1147` | 先 `applyPanelFrame(mPanelT)` 画出收拢态，`post` 后起播；期间若已关闭则不再起播 |
| 色条/红叉与大栏同一退场 | `dismissAll()` | 面板 200ms 反向缩回，`GONE` 只在结束 |

组合无关性：指示器样式只换返回插件，大栏在 `OnyxEdgeRailView` 内，两条线解耦；
Flyme 模式下的打开/收起也走同一个 `showPanel/closePanel`。即 **2 档指示器 × 2 种交互 = 4 组合，同一路径**。

> 已知平台代价（沿用归档，不是本轮缺陷）：胶囊稳定后窗口认领全屏，胶囊开着时下拉状态栏第一下会被判"点外部"
> 先收胶囊；Keyguard/面板展开、切换交互模式/边缘时会直接卸窗（`detachCapsule`），这些系统事件路径不带动画。

---

## 5. 构建证据（单目标、flock、一次只编一个）

| 目标 | 命令 | 结果 | 产物 | 大小 | sha256 |
|---|---|---|---|---|---|
| Settings | `flock -w 7200 /home/xtom0706/onyx/run/onyx-build.lock bash /home/xtom0706/onyx/tools/build-fast.sh Settings` | **exit=0**，396s，首错无 | `out/target/product/w527_arm64_ab/system/system_ext/priv-app/Settings/Settings.apk` | 74,063,233 B | `5c800deee69a3545e645a503fd86487bcfd79a6ca3632462cfddaf3b33118912` |
| SystemUI | 同封装，target=`SystemUI` | **exit=0**，468s，首错无 | `out/target/product/w527_arm64_ab/system/system_ext/priv-app/SystemUI/SystemUI.apk` | 39,741,323 B | `c77043a746439c9a75709ed411915113dae12acc80e98a7b2f99c3c393e66993` |

产物内验证（不是只看源码）：

- Settings `aapt2 dump resources`：`array/onyx_back_gesture_style_entries` = `["Original round arrow","A15 round arrow"]`、
  zh-rCN = `["原来的圆形箭头","A15 圆形箭头"]`；`array/onyx_edge_interaction_entries` =
  `["Release to trigger (default)","Flyme mode: hold to open, slide to pick"]`、zh-rCN = `["松手触发（默认）","Flyme 模式"]`；
  `string/onyx_lab_edge_interaction_title` 含 `(zh-rCN) 交互模式`、`(zh-rTW) 互動模式`。
- SystemUI dex 字符串表含本轮新符号：`markedIcon`、`mPanelDirty`、`debugState` 的 `bar=`。

---

## 6. 设备回机验收（**全部待设备**，以下为照做步骤与判据）

### 6.0 前置

```bash
adb devices
# 安装本轮产物（按项目既有方式：remount 后替换 priv-app，再重启）
adb root && adb remount
adb push out/target/product/w527_arm64_ab/system/system_ext/priv-app/SystemUI/SystemUI.apk \
         /system/system_ext/priv-app/SystemUI/SystemUI.apk
adb push out/target/product/w527_arm64_ab/system/system_ext/priv-app/Settings/Settings.apk \
         /system/system_ext/priv-app/Settings/Settings.apk
adb reboot

# 打开边缘胶囊（默认关闭）
adb shell settings put secure onyxui_edge_gesture_combined 1
adb shell settings put secure onyxui_edge_rail_side 1        # 1 = 右侧
adb shell settings put secure onyxui_edge_hold_ms 500
adb shell settings put secure onyxui_back_gesture_style 1    # 0 = 原圆箭头，1 = A15 圆箭头
adb shell settings put secure onyxui_edge_interaction_mode 0 # 0 = 松手触发，1 = Flyme

# 状态 dump（字段字典见 capsule-four-final §1.1，本轮多一个 bar=）
adb shell dumpsys activity service com.android.systemui/.SystemUIService \
  | sed -n '/OnyxEdgeBump:/,/^$/p'
```

### 6.1 指示器：两档各一张（不是三档）

| # | 操作 | 判据 |
|---|---|---|
| S1 | `onyxui_back_gesture_style=0`，从右缘滑入并停住 | 帧里是原圆箭头（`NavigationBarEdgePanel`） |
| S2 | 改成 `=1`（**不重启**），同位置再滑 | 换成 A15 圆形箭头；logcat 无插件异常 |
| S3 | `adb reboot` 后再滑 | 仍是 A15 圆（持久化成立）；`settings get secure onyxui_back_gesture_style` = 1 |
| S4 | 设置 实验室 → 界面（UI）→ `Back gesture indicator` | 只有两项：原来的圆形箭头 / A15 圆形箭头（截图存档） |

> 指示器只在手势进行中出现，`screencap` 抓不到；用 6.3 的录屏抽帧取证。

### 6.2 交互模式：两档都能选、Flyme 状态机走通

| # | 操作 | 判据 |
|---|---|---|
| M1 | 设置同页 `Interaction mode` | 两项：松手触发（默认）/ Flyme 模式；切到 Flyme 后 `settings get secure onyxui_edge_interaction_mode` = 1 |
| M2 | Flyme：右缘滑过阈值后**停住不动** | 胶囊在**手指未抬起时**已出现（≥2 帧连续存在且指尖仍在屏） |
| M3 | 继续上下滑 | 选中图标下方出现 accent 色条；dump `tracking=true sel=<n> bar=<n>` |
| M4 | 在某个应用上松手 | 胶囊 200ms 退场后才切前台；`adb logcat -s ActivityTaskManager` 见目标应用启动；退场期间 `bar=` 仍等于选中项 |
| M5 | 再次进入，滑过第一个图标继续上滑 | 胶囊上方出现红色圆盘+白叉；dump `cross=true/…` |
| M6 | 滑到红叉上松手 | 胶囊收回、**不启动**任何应用；dump 回 `state=IDLE` |
| M7 | 切回松手触发 | 下一次手势抬手才出胶囊（M2 不再出现） |

### 6.3 大栏四节点帧判据（打开两帧 / 收起两帧，标时长）

录屏（本机 e-ink，抽帧密度宁高勿低）：

```bash
adb shell screenrecord --time-limit 40 /sdcard/rail.mp4
adb pull /sdcard/rail.mp4 .
ffmpeg -i rail.mp4 -vf fps=60 frames/%04d.png
```

| 节点 | 相对起播 | 期望 `panelT`（曲线理论值） | 期望形态 | 长度 |
|---|---|---|---|---|
| O1 起播后 | **+80ms** | 0.61 | 宽 ≈ **0.82×** 终值（scale 0.55→1 的 61%），已完全显影 | 打开总长 320ms |
| O2 起播后 | **+160ms** | 0.88 | 宽 ≈ **0.95×**，仍在轻微外扩 | 打开总长 320ms |
| C1 起播后 | **+100ms** | 0.15（1→0 走了 85%） | 宽 ≈ **0.93×** | 收起总长 200ms |
| C2 起播后 | **+150ms** | 0.59（1→0 走了 41%） | 宽 ≈ **0.73×** | 收起总长 200ms |

> 这些数值由两条曲线直接算得（`EMPHASIZED (0.2,0,0,1)` / `EMPHASIZED_ACCELERATE (0.3,0,0.8,0.15)`），
> 只作抽帧定位用；e-ink 合帧可能跳帧，判据是"**至少一帧明显小于终值**"，而不是每一帧都对上。
> 旧曲线的对照：打开 **+22ms 就 0.52**（≈0.78×），这就是"看起来瞬间展开"的量化解释。

dump 同步核对：打开中 `panel=true` 且 `panelT` 带 `(anim)`、结束 `panelT=1.0`；
收起中 `panel=false` 且 `panelT` 带 `(anim)`、结束 `0.0` 且 `capsule` 仍在（分层）；
整个大栏 `capsuleH == panelH`、`panelRect` 与 `cap` 同 top/bottom。

### 6.4 4 组合各验一次（每组合至少上面 4 个节点各 1 帧）

| 组合 | 指示器样式 | 交互模式 | 判据 |
|---|---|---|---|
| A | 0 原箭头 | 松手触发 | 打开/收起各 2 帧 |
| B | 1 A15 圆 | 松手触发 | 同上 |
| C | 0 原箭头 | Flyme | 打开（松手落在"更多"）与收起各 2 帧 |
| D | 1 A15 圆 | Flyme | 同上 |

### 6.5 未上机 / 未验清单（不要读成"通过"）

- 6.1–6.4 的全部截图、帧、时长：**本轮一条都没有产出**（设备无 USB）。
- A15 圆/原箭头在真机的实际形态与颜色：**待设备**。
- Flyme 色条在真机的可见宽度、accent 取色（主题是否定义了 `colorAccent`）：**待设备**。
- 曲线改成 emphasized 后的"可感知度"在 e-ink 上的实际帧数：**待设备**（本轮只保证代码层面不再是前载曲线 + 首帧不再被布局吃掉）。

---

## 7. 本轮改动文件（file:line）

| 文件 | 改动 |
|---|---|
| `frameworks/base/packages/SystemUI/src/com/android/systemui/onyx/OnyxEdgeRailView.java` | `EMPHASIZED` 曲线（:185-190）；展开插值器（:1214）；`mPanelDirty` + 按需重建（:293、:1123、:913-918、:703-707）；延后一帧起播（:1130-1147）；`mBarIndex` 色条跨抬手（:338、:1400-1405、:1596-1620）；`bar=` dump（:590）；`markedIcon()`（:1499） |
| `frameworks/base/packages/SystemUI/src/com/android/systemui/onyx/OnyxLabKnobs.java` | 注释纠正：两档且 Flyme 不是第三档（:129-143）；交互模式状态机说明（:196-200 附近） |
| `packages/apps/Settings/res/xml/onyx_lab.xml` | 两行注释对齐新口径（交互 :250 附近、指示器 :266 附近） |
| `packages/apps/Settings/src/com/android/settings/onyx/OnyxLabFragment.java` | `STYLE_KNOBS` 注释（:256-277） |
| `packages/apps/Settings/res/values/onyx_lab_strings.xml` | 两档命名 + 交互模式文案（:103-113、:162-172） |
| `packages/apps/Settings/res/values-zh-rCN/onyx_lab_strings.xml` | 中文档位/文案 |
| `packages/apps/Settings/res/values-zh-rTW/onyx_lab_strings.xml` | 繁中档位/文案 |

未触碰：QS / Launcher3 / ThemePicker / vendor；未提交；未装设备；未做全树 grep（仅按目录定点检索）。
