# 侧栏胶囊四项 · 最终可执行验收文档 — 2026-11-27

> 性质：**归档文档**，只把在案材料整理成"可照做"的最终版。本代理未 build、未 adb、未 git 提交、未改源码。
> 适用代码：`frameworks/base` **commit `603f33f3`**（10 文件工作树对该提交 clean）；
> 对应 patch `~/onyx/patches/edge-capsule-indicator-603f33f3.patch`
> （140,999 B / 2,720 行，sha256 `ed42f2caf20d303c7c0c222d3243acba67033c406b6f32019d884531259b9198`）。
>
> **行号口径**：本文一律为 `603f33f3` **提交快照**行号。两份 26 日源码报告
> （`reports/edge-moreapps-animation-20261126.md`、`research/edge-capsule-interaction-20261126.md`，
> 后者在 `research/` 不在 `reports/`）用的是**提交前工作树快照**，与提交后相差数百行
> （例：`closeTopLayer` 提交前 `:923` → 提交后 `:1041`；外部 DOWN 提交前 `:1152` → 提交后 `:1270`；
> 大栏高度提交前 `:661-666` → 提交后 `:740-743`）。**读旧报告时按函数名定位，不要按旧行号跳。**

---

## 0. 一页结论

| # | 项 | 判定 | 一句话 |
|---|---|---|---|
| 1 | 点击外部收回（分层：先大栏、后胶囊） | **已验** | dump 显示第 1 次外部点后 `state=CAPSULE … panel=false panelT=0.0`（胶囊保留），第 2 次后 `state=IDLE`；关闭中间帧 f280–f282、胶囊退场帧 f327/f329 齐全 |
| 2 | 打开应用后收回（先退场动画、后启动） | **部分验** | 抽帧证明点击后 ≥160ms 叠加层仍在、应用未前台；但 25fps 没拍到清晰的"收缩中间帧→动画结束→应用出现"序列，需 60fps 补证 |
| 3 | 右栏（更多应用大栏）与胶囊同长 | **已验** | dump `capsuleH=299 panelH=299`，`panelRect` 与 `cap` 同 top(102)/同 bottom(401)；截图量得同一竖直跨度 |
| 4 | Flyme：底部选中色条 + 上滑红叉 | **部分验** | hold 即出现、红叉+热区白环、松手收回、模式还原 = 已验；**底部选中条 = 存疑（四张截图 + 15.9s 视频全帧逐像素扫描均无 accent 色横条，而 dump 却 `sel=0`）** |

### 三项必须记住的事实（防止误读成"通过"）

1. **设备验收在 01:08–01:44 被中断**：01:44 之后没有任何截图/dump/报告；`logs/probe-handler.txt` 为 0 字节。
   收尾报告原文："胶囊四项/指示器三态：设备验收代理被中断……但未出最终报告。"
   **中断项一律不得写成通过**；本文的"已验/部分验"是归档代理按在案证据做的**登记级判定**，不替代回机复验。
2. **设备证据出自 `aa739e9d` 包**（`archive/20261127-edge/SystemUI-edge-indicator-aa739e9d.apk`，
   39,709,166 B，sha256 `aa739e9d5dbc96a5cae122e74e4b1ffe62f0bc1500352f701ad72a0c9102e39b`）。
   回机补验统一装 **r25** `artifacts/SystemUI-r25.apk`（sha256 `8a4f84c0…44d3a8`，含 603f33f3 全部内容）。
   装机**不要**装回 `5dc85e38`（provider 安装期必崩，已回退）。
3. **设备尾态**：交互模式已还原（`A4-mode-restored.txt` = `interaction=release`，原值备份为 `null`）；
   **壁纸状态未知**（01:44 最后两次 apply 点击后无跟进截图）→ 回机第一件事按 §6 P0 核对/恢复。

---

## 1. 通用口径（四项共用）

### 1.1 dump 命令与字段字典

```bash
adb shell dumpsys activity service com.android.systemui/.SystemUIService \
  | sed -n '/OnyxEdgeBump:/,/^$/p'
```

实测一行（2026-11-27 01:24，`logs/A1-after-outside-tap.txt`）：

```
mode=1 holdMs=200 handleVisible=true railSide=2 effectiveSide=0 interaction=release
state=CAPSULE winState=1 trackSide=1 anchor=410,251 last=338,251
capsuleView=root=412x502 host=70x299 frame=[342,102][412,401] cap=[342,102][412,401]
morph=1.0 alpha=1.0 vis=0 panel=false panelT=0.0 panelRect=[29,102][334,401]
capsuleH=299 panelH=299 iconSize=43 icons=4 flyme=false tracking=false sel=-1
cross=false/false crossRect=[350,40][404,94] claim=[0,0][412,502]
```

| 字段 | 含义 | 判定用法 |
|---|---|---|
| `state=` | 状态机：`IDLE / TRACK / LATCHED / CAPSULE / PANEL` | 收回看 `IDLE`；胶囊在 `CAPSULE`；大栏在 `PANEL` |
| `winState=` | 窗口态：`0=IDLE / 1=CAPSULE / 2=PANEL` | 与 `state` 同步 |
| `panel=` / `panelT=` | 大栏显示位 / 归一化进度 0..1 | 打开 1.0、关到底 0.0；动画中带 `(anim)` |
| `capsuleH=` `panelH=` | 胶囊高 / 大栏高（px） | **两数必须相等**（项 3） |
| `panelRect=` / `cap=` | 两浮层的屏幕矩形 | 同 top / 同 bottom（项 3） |
| `interaction=` | `release`（默认）/ `flyme` | 项 4 前置条件 |
| `flyme=` `tracking=` `sel=` | flyme 拖动态 / 追踪中 / 选中图标序号（-1=无） | 项 4 选择态 |
| `cross=` `crossRect=` | 红叉显示/热区命中 / 红盘矩形 | 项 4 上滑红叉 |
| `claim=` | 窗口可触区域 | 胶囊稳定后应为 `[0,0][412,502]`（全窗，项 1 前提） |

来源：`OnyxEdgeBump.java:1324-1340`（state/winState/interaction/…）与
`OnyxEdgeRailView.java:551-567`（panelT/(anim)/capsuleH/panelH/flyme/tracking/sel/cross/claim）。

### 1.2 录屏与抽帧口径

```bash
adb shell screenrecord --size 720x1280 --bit-rate 8000000 --time-limit 30 /sdcard/v.mp4
adb pull /sdcard/v.mp4 .
ffmpeg -i v.mp4 -vf fps=60 frames/%04d.png   # 60fps 抽帧；25/30fps 采样不足以证明中间态
```

设备验收当时只到 25fps 抽帧，这是项 2 与"300ms 插值"卡在"部分验"的直接原因。

### 1.3 已知平台代价（不属缺陷，验收时别当 bug）

- 窗口是 `TYPE_SYSTEM_ERROR`(2010)，胶囊稳定后认领全屏触摸（`claim=[0,0][412,502]`）。
  因此**胶囊打开期间下拉状态栏，第一下会被判"点外部"先收胶囊**，第二下才拉面板。属已知代价，本轮未处理。
- 若某 build 的 WM 对 `FLAG_NOT_FOCUSABLE` 全屏 region 有额外裁剪，项 1 会退化为"点不到外部"——
  上机时优先看 `dumpsys input` 的触摸落点是否进 rail 窗口。

---

## 2. 项 1 · 点击外部收回（分层：先大栏、后胶囊）

### 2.1 改动点（文件:行 = 603f33f3 快照）

| 文件:行 | 内容 |
|---|---|
| `OnyxEdgeRailView.java:617-639` | `updateTouchableRegion()`：morph/settle 未结束时区域=正在绘制的形状；`isSettled()` 后 `TOUCHABLE_INSETS_REGION` = 整窗（412×502） |
| `OnyxEdgeRailView.java:641-645` | `isTouchableAt()` 供 `claimsEdge` 查询 |
| `OnyxEdgeBump.java:324-346` | `claimsEdge()` 直接回报窗口自身区域（A12 返回手势与 rail 不双认领） |
| `OnyxEdgeRailView.java:1270-1300` | `onTouchEvent()` DOWN：点不在 `isInCapsule()`/`isInPanel()` 内 → `closeTopLayer()` 并 consume，不等 UP |
| `OnyxEdgeRailView.java:1249-1268` | `onInterceptTouchEvent()` 同理（滑动/边缘） |
| `OnyxEdgeRailView.java:1041-1054` | `closeTopLayer()`：`mPanelShowing \|\| mPanelT>0` → 先 `closePanel()`（动画，胶囊保留）；否则 `dismissCapsule()` |
| `OnyxEdgeRailView.java:1056-1074` | `dismissAll()`：面板+胶囊一起带动画退场（启动应用/红叉仍走它） |
| `OnyxEdgeRailView.java:1189-1197` | `dismissCapsule()` 第一步清空可触区域 |
| `OnyxEdgeBump.java:741-748` | `onOpenPanel()/onPanelClosed()` 维护 `winState`（`WIN_PANEL`↔`WIN_CAPSULE`） |

### 2.2 旧 → 新

- **旧**：可触区域 = `union(capsule, panel)`，胶囊外的 DOWN 落到下层应用/返回手势；rail 内只有"再点胶囊"才收；
  外部/边缘点击一律 `dismissAll()`，面板与胶囊**整块一次消失**（无分层、无可见动画）。
- **新**：胶囊稳定后窗口认领全屏；一次外部点击即收，且**分层**——大栏先 200ms 缩回更多按钮（胶囊保留），
  再一次才收胶囊（200ms 退场）。

### 2.3 预期表现

大栏开着 → 点任意空白：大栏从"更多按钮"处反向缩回（`panelT` 1→0，约 200ms），胶囊仍在；
再点空白：胶囊 200ms 淡出缩小消失。全程无"整块瞬灭"。

### 2.4 设备验收步骤（照做）

1. 装包后先取基线：上表 dump 命令一次，确认 `state=IDLE`。
2. 边缘滑出胶囊（release 模式，`interaction=release`）；dump 一次，期望 `state=CAPSULE`。
3. 点"更多应用"按钮 → dump，期望 `state=PANEL winState=2 panel=true panelT=1.0`。
4. 点屏幕任意空白（避开状态栏）→ **立刻** dump（动画中）+ 动画结束后再 dump 一次。
5. 再点一次空白 → dump，期望 `state=IDLE winState=0`。
6. 全程 60fps 录屏（§1.2）。

### 2.5 应看的 dump 字段

| 时刻 | 期望 |
|---|---|
| 大栏开 | `state=PANEL winState=2`，`capsuleView=… panel=true panelT=1.0`，`claim=[0,0][412,502]` |
| 第 1 次点外部（动画中，抓得早） | `panel=false panelT=…`（带 `(anim)`） |
| 第 1 次点外部（动画后） | `state=CAPSULE winState=1`，`panel=false panelT=0.0`，**胶囊保留** |
| 第 2 次点外部后 | `state=IDLE winState=0`，`indicator=false capsule=false` |

### 2.6 截图/录屏帧要求

- 60fps 录屏；**大栏关闭 ≥3 帧中间态**（缩放 1→0.55 之间）、**胶囊退场 ≥2 帧中间态**。
- 每帧可单独出图归档（`screens/`），命名带 `frame` 序号。

### 2.7 判定与在案证据

**已验**（`aa739e9d`，2026-11-27 01:24–01:28）。

- dump：`logs/A1-capsule-state.txt`（基线）→ `logs/A1-after-outside-tap.txt`
  （`state=CAPSULE … panel=false panelT=0.0`，**胶囊保留**，分层成立）→ `logs/A1-final-state.txt`（`state=IDLE`）。
- 帧：`screens/A1-video-panel-open_f278.png`、`A1-video-panel-closing-mid1_f280 / mid2_f281 / mid3_f282`
  （f281 量得面板 ≈0.69 倍宽，收缩中间态）→ `A1-video-panel-closed-settled_f283`；
  `A1-video-capsule-full_f326 → exit-mid1_f327 → exit-mid2_f329`（f329 胶囊被裁边/变暗）
  `→ gone_f330`；另 `A1-panel-closed.png`、`A1-capsule-closing-t0.png`、`A1-capsule-gone.png`。
- 视频：`video/edge_capsule.mp4`（18.3s）。
- 缺口：无。

---

## 3. 项 2 · 打开应用后收回（先退场动画、后启动）

### 3.1 改动点

| 文件:行 | 内容 |
|---|---|
| `OnyxEdgeRailView.java:912` | 胶囊图标点击 → `launchAndDismiss(...)`（不再直线回调） |
| `OnyxEdgeRailView.java:1026` | 大栏格子点击 → `launchAndDismiss(...)` |
| `OnyxEdgeRailView.java:1075-1085` | `launchAndDismiss(ComponentName)`：记 `mPendingLaunch` 后走 `dismissAll()` |
| `OnyxEdgeRailView.java:1189-1213` | `dismissCapsule()`：200ms `alpha+scale` 退场（pivot 在贴边一侧） |
| `OnyxEdgeRailView.java:1204` | `.withEndAction()` —— **动画结束后**才 `mListener.onLaunch(pending)`（注释原话：The capsule is off screen: now the app may start） |
| `OnyxEdgeBump.java:753-757` | `onLaunch()` → `detachCapsule()` |
| `OnyxEdgeBump.java:815` / `:824` | `detachCapsule()` / `removeViewImmediate()` —— 卸窗发生在动画之后 |

### 3.2 旧 → 新

- **旧**：`onLaunch` 先 `detachCapsule()` 再启动，而 `detachCapsule()` 用 `removeViewImmediate()` →
  **退场动画永不播放**，点击 = 瞬灭。
- **新**：点击 → 先看 200ms 退场动画 → 动画结束后回调 `onLaunch` → 应用切前台，无残留。
  注意：启动应用走 `dismissAll()`（面板+胶囊一起退），不是 `closeTopLayer()`；Flyme 红叉同理。

### 3.3 预期表现

点图标/格子 → 胶囊（含大栏）先 200ms 收回 → 应用全屏出现 → 回家无残影。

### 3.4 设备验收步骤（照做）

1. 打开胶囊 → 点"更多应用"（或直接在胶囊上），dump 一次确认 `state=PANEL panelT=1.0`（或 `CAPSULE`）。
2. 60fps 起录。
3. 点任一应用格子（或图标）。
4. 点击后立刻 dump；等应用前台后再 dump；`adb logcat -s ActivityTaskManager` 另开一窗。
5. 回桌面截图确认无残影。

### 3.5 应看的 log/dump 字段

| 时刻 | 期望 |
|---|---|
| 点击前 | `state=PANEL panelT=1.0`（或 `state=CAPSULE`） |
| 点击后（动画中） | `panelT` 带 `(anim)`，`state` 已离开 `PANEL` |
| 动画结束、应用前台 | `state=IDLE winState=0`，`capsule=false` |
| logcat | 目标应用 `ActivityTaskManager` START；**无** SystemUI crash / ANR |

### 3.6 截图/帧要求

- 点击后 **≥2 帧**"叠加层仍在/正在收缩、应用未前台"；
- 其后 **≥1 帧**应用全屏；
- 帧序列必须能排出"收缩中间帧 → 动画结束 → 应用出现"的顺序（这正是本次缺的那一段）。

### 3.7 判定与在案证据

**部分验**（01:28–01:31）。

- 支持：`logs/A2-panel-state.txt`（`state=PANEL panelT=1.0`）→ `logs/A2-after-launch.txt`、
  `logs/A2-home-state.txt`（均 `state=IDLE winState=0`）；`screens/A2-video-retract-f219/f221/f223.png`
  三帧（≈160ms 跨度）里面板+胶囊仍在、**应用尚未前台**（f223 可见面板仍在收缩）；
  10fps 帧亮度时间线：t≈11.9s 叠加层在场 → t≈12.0s 单帧混合态 → t≈12.1s 应用全屏（AudioFX）；
  `A2-after-tap-t0.png`、`A2-app-launched.png`、`A2-home-no-residual.png`、`A2-capsule-before-launch.png`、
  `A2-panel-before-apptap.png`、`A2-app-retract-t0.png`；视频 `video/edge_launch3.mp4`。
- **缺口**：25fps 抽帧没有拍到清晰的"收缩中间帧→动画结束→应用出现"序列；10fps 只有 1 帧混合态，
  无法排除与应用启动转场混叠。**回机按 §6 第 2 步用 60fps 补证，方可升级为已验。**

---

## 4. 项 3 · 右栏（更多应用大栏）与胶囊同长

### 4.1 改动点

| 文件:行 | 内容 |
|---|---|
| `OnyxEdgeRailView.java:740-743` | `mPanelH = mCapsuleH; mPanelTop = mCapsuleTop;`（删掉旧 `PANEL_H_FRACTION` / `PANEL_MIN_H_DP` 独立高度公式） |
| `OnyxEdgeRailView.java:824` 起 | `onLayout()`：无论 `mPanelShowing` 与否都按 `mPanelW × mPanelH` 布局，退场动画不丢尺寸 |
| `OnyxEdgeRailView.java:169-176` | 时长统一：`MORPH_MS=320` / `CAPSULE_EXIT_MS=200` → `PANEL_ENTER_MS` / `PANEL_EXIT_MS` |
| `OnyxEdgeRailView.java:182` | `PANEL_SLIDE_FRACTION = 0.22`（取代旧 10dp 位移） |
| `OnyxEdgeRailView.java:1124-1146` | `applyPanelFrame()`：pivot=更多按钮、`scale 0.55→1`、22% 宽滑入、内容 stagger 淡入 |
| `OnyxEdgeRailView.java:1147-1188` | `animatePanel()`：单一可逆 `ValueAnimator`，重入从当前帧续跑（剩余比例缩短，下限 80ms） |
| `OnyxEdgeRailView.java:1087` / `:1104` | `showPanel()` / `closePanel()` 入口 |
| `OnyxEdgeRailView.java:392` / `:443` | 更多按钮 / 面板右上 × |

### 4.2 旧 → 新

- **旧**：`mPanelH = min(round(h*0.72), max(160dp, h-2*edge))`，`mPanelTop` 按锚点独立居中，与胶囊高完全无关联 →
  "一边长一边短"；时长 400/250ms 与胶囊 320/200ms 各自为政；动画只有 6% 缩放 + 10dp 位移，低于感知阈值。
- **新**：面板高/顶 == 胶囊高/顶（构造上不可能一长一短）；320/200ms 与胶囊同拍；打开从更多按钮位置"长出"
  （0.55→1 缩放 + 22% 宽滑入），关闭同函数反向，完成点在 `onAnimationEnd → applyPanelFrame(0) + setVisibility(GONE)`。

### 4.3 预期表现

大栏与胶囊同顶同底、等高；点"更多应用"从按钮处横向长出（约 320ms，卡片先长、内容后填一档 stagger）；
收回反向 200ms；连点 × 从当前帧反向，不闪不跳。

### 4.4 设备验收步骤（照做）

1. 打开胶囊 → 点"更多应用"。
2. dump 一次 → 取 `capsuleH` / `panelH` / `panelRect` / `cap`。
3. 全屏截图一张，量两浮层的 top/bottom（或直接看 dump 的两个矩形）。
4. 60fps 录屏，随后点外部/× 关闭，用于取中间帧。

### 4.5 应看的 dump 字段

```
capsuleH=299 panelH=299                      ← 两数必须相等（数值随图标档位可变）
panelRect=[29,102][334,401]                  ← 同 top=102
cap=[342,102][412,401]                       ← 同 bottom=401
```

### 4.6 截图/帧要求

- 大栏全开一张（能量 top/bottom）；
- 关闭中间 **≥3 帧**（与项 1 的 f280–f282 同一实现，可复用）。

### 4.7 判定与在案证据

**已验**（01:24）。

- `logs/A3-panel-state.txt`：`panelT=1.0`、`capsuleH=299 panelH=299`、`panelRect=[29,102][334,401]`、
  `cap=[342,102][412,401]`（同顶同底）。
- `screens/A3-panel-open.png`：量得大栏 y≈128–425、胶囊列 y≈128–420（同一竖直跨度）；
  `logs/A3-uiautomator.xml` 同步。
- 关闭动画中间帧已在项 1 的 f280–f282（同一 open/close 实现）。
- 缺口：无。

---

## 5. 项 4 · Flyme：底部选中色条 + 上滑红叉

### 5.1 子项状态（先看这张表，再看细节）

| 子项 | 判定 | 证据 |
|---|---|---|
| hold 即出现（不松手） | **已验** | `edge_flyme.mp4` 3.2s 半展开 / 4.2s 全展开；`logs/A4-flyme-latched.txt`（`flyme=true tracking=true sel=0`，`state=CAPSULE`） |
| 滑动选择（sel 跟随） | **已验（状态机）/ 存疑（视觉）** | dump `sel=` 有值；**但被选图标下沿没有任何可见色条** |
| **底部选中色条** | **存疑（未验）** | `A4-select-bar.png / -v2 / -icon2 / A4-sel205.png` 四图逐行亮度+逐像素扫描、5×/8× 放大、15.9s 视频全帧 → **无 accent 色横条** |
| 上滑红叉 + 热区白环 | **已验** | `screens/A4-cross-hot-v2.png`（红盘、白 ×、淡白环，胶囊上方、状态栏之下）；`A4-cross.png/-v2/cross120.png`；视频 6.2s–7.2s |
| 松手收回 | **已验** | 视频 8.2s 红叉消失、胶囊收缩、9.2–10.2s 完全回 Settings；`logs/A4-final.txt`（`state=IDLE`） |
| 模式还原 | **已验** | `logs/A4-mode-backup.txt`（原值 `null`）→ `logs/A4-mode-restored.txt`（`interaction=release`） |

### 5.2 改动点

| 文件:行 | 内容 |
|---|---|
| `OnyxLabKnobs.java:180-192` | `EDGE_INTERACTION_MODE`（0=release 默认 / 1=flyme） |
| `OnyxEdgeBump.java:172` `:243` `:292-302` | 字段 / TunerService 注册 / 热切换 |
| `OnyxEdgeBump.java:426-436` | `onHoldLatched()` 末尾调 `attachForHold()` |
| `OnyxEdgeBump.java:443-448` | `attachForHold()`：flyme 模式 hold 成立即 `attachCapsule(mAnchorX, mAnchorY)` + `beginFlymeDrag` |
| `EdgeBackGestureHandler.java:815` | 每条 MOVE 转发（`onCombinedMove`） |
| `OnyxEdgeBump.java:462-477` | `onCombinedMove()` → rail |
| `OnyxEdgeRailView.java:1329-1339` | `onFlymeMove()` |
| `OnyxEdgeRailView.java:1395-1424` | `updateFlymeSelection()`：真实图标中心最近命中；y 越过首图标上沿 → `mSelIndex=-1` + `showCross(true)` |
| `OnyxEdgeRailView.java:323` `:351` `:236` | `mSelectBar` Paint / `setColor(accentColor(context))` / `SELECT_BAR_H_DP = 3f` |
| `OnyxEdgeRailView.java:1509-1524` | `accentColor()`：theme `colorAccent` → 回退 `system_accent1_500` |
| `OnyxEdgeRailView.java:1530-1547` | `draw()`：所有子 view 之后画条（icon 下沿+2dp、宽 56% 图标、clip 到胶囊矩形） |
| `OnyxEdgeRailView.java:756-786` | `positionCross()`：红盘在胶囊正上方，贴顶时收进顶部槽位 |
| `OnyxEdgeRailView.java:1448-1476` | `showCross()`：160ms scale+alpha 入场 |
| `OnyxEdgeRailView.java:1550-` | `CrossView`：红盘/白叉/白环 |
| `res/values/onyxui_edge_bump.xml:34` `:38-39` | 文案 "Retract the capsule" / `onyx_edge_dismiss_red`、`_on_red` |
| `EdgeBackGestureHandler.java:1009-1016` `:1084-1090` | 两个 UP 分支，均在 `cancelGesture()` **之前**提交 |
| `OnyxEdgeBump.java:480-486` | `onFlymeRelease()` → rail |
| `OnyxEdgeRailView.java:1342-1370` | `onFlymeRelease()`：红叉→收回 / 更多→开大栏 / 选中→`launchAndDismiss` / 都无→收回 |
| `OnyxEdgeRailView.java:1373-1383` | `onFlymeCancel()`：手势取消带退场动画收回 |

开关：`onyxui_edge_interaction_mode`（Secure，0/1）。Settings 侧 ListPreference 在 Settings 仓库
（`4caca14`），**不在本 patch**。

### 5.3 旧 → 新

- **旧**：只有"松手开胶囊"一条路径；无 MOVE 流、无选中、无红叉、无开关。
- **新**：hold 即出（不松手）→ 滑动选中（被选图标下沿 accent 条）→ 上滑越首图标出红叉（热区白环）→
  松手即定（红叉=收回 / 选中=先动画后启动 / 空白=收回）。release 默认路径一行未改；
  回滚一条命令：`settings put secure onyxui_edge_interaction_mode 0`。

### 5.4 预期表现

长按边缘过 hold：胶囊立即出现（手指未抬）；上下滑：被选图标下沿出现 3dp accent 圆角条（宽 56% 图标）；
上滑越过首图标：胶囊上方出现红盘白叉，进入热区时外圈出现白环；在红盘上松手：胶囊带回退动画收回。

### 5.5 设备验收步骤（照做）

```bash
adb shell settings put secure onyxui_edge_interaction_mode 1
```

1. 边缘长按过 hold，**不松手** → dump（期望 `interaction=flyme state=CAPSULE flyme=true tracking=true sel=0`）。
2. 上下滑过图标列 → dump（`sel=` 随最近图标变化 0/1/2/3）。
3. 上滑越过首图标 → dump（`sel=-1 cross=true/false`）；继续滑入红盘热区 → dump（`cross=true/true`）。
4. 在红盘上松手 → dump（`state=IDLE winState=0`）。
5. 测毕还原：`adb shell settings delete secure onyxui_edge_interaction_mode`。
6. 全程 60fps 录屏 + 选中态截图。

### 5.6 应看的 dump 字段

| 阶段 | 期望 |
|---|---|
| hold 成立未松手 | `interaction=flyme`，`state=CAPSULE winState=1`，`flyme=true tracking=true sel=0` |
| 上下滑动 | `sel=` 随最近图标变化（0/1/2/3） |
| 上滑过首图标 | `sel=-1`，`cross=true/false`，`crossRect=[350,40][404,94]` |
| 进入红盘热区 | `cross=true/true` |
| 松手 | `state=IDLE winState=0`（红叉路径）或 `state=IDLE` + 应用启动（选中路径） |

### 5.7 截图/帧要求

① 胶囊在 hold 时刻出现（手指未抬起）1 帧；
② 选中条在所选图标下沿 ≥1 帧（与胶囊底色可辨，**这一张至今没有**）；
③ 红盘+白叉 ≥1 帧、热区白环 ≥1 帧；
④ 松手后收回 ≥2 中间帧。

### 5.8 存疑项详录 —— 底部选中条（不得写成通过）

- dump 三次给出 `sel=0 tracking=true`（`logs/A4-bar-state.txt`、`A4-flyme-latched.txt`），状态机认为有选中；
  但 `screens/A4-select-bar.png / -v2 / -icon2 / A4-sel205.png` 四张截图的胶囊区**逐行亮度扫描 + 逐像素扫描、
  5×/8× 放大 + `edge_flyme.mp4`（15.9s）全帧**，都没有任何 accent 色横条。
- 代码读出的疑点（假设，非结论）：`accentColor()`（`:1509-1524`）取 SystemUI 主题的
  `android.R.attr.colorAccent`（静态色），不是指示器圆底的 `back_background_color`（accent1 动态色）；
  若解析结果偏深，3dp 小条在深色胶囊上不可辨。
- **一行改法（不在本 patch，复验仍不可见才动）**：
  `OnyxEdgeRailView.java:351` 改为
  `mSelectBar.setColor(context.getColor(com.android.internal.R.color.system_accent1_500));`
- 回机先按 §6 第 4 步复验；仍不可见才另提 patch，且需在本文与 patch 头部注明"选中条失败→修复"。

### 5.9 判定

**部分验**。红叉链路（出现→白环→松手收回）与 hold 即出现在视频与截图上成立；
**底部选中色条在所有在案帧中不存在，状态机却报告已选中** → 列为存疑项，升级为"已验"需一张能看见条的截图。

---

## 6. 回机补验清单（只列胶囊四项；指示器三态见另一份文档）

每步 = 一步操作 + 一条命令 + 预期证据；产物统一归档到新的 `reports/edge-device-verify-<日期>/`。

**P0 尾态核对（回机第一件事）**

1. 壁纸：`adb exec-out screencap -p > p0-home.png`，与 `screens/00-baseline-home.png`（蓝黄插画）对比。
   若已变成橙色测试图 → 用 `wallpaper-backup/wallpaper.img + wallpaper_info.xml` 按原路径推回
   （AOSP 默认 `/data/system/users/0/wallpaper*`），再截图确认回到基线。
2. 模式：`adb shell settings get secure onyxui_edge_interaction_mode` → 期望 `null`；非 null 则 delete。
3. 残留窗口：dump 一条 → 期望 `state=IDLE … indicator=false capsule=false`。

**P1 装包**：`adb install -r artifacts/SystemUI-r25.apk`（sha256 `8a4f84c0…44d3a8`）。
该包会**新增** `recentState=… detail=…` 字段，属正常（recent 数据源线，与本四项无关，别拿它当证据）。

| 步 | 一步操作 | 预期 | 补的是 |
|---|---|---|---|
| 1 | 胶囊→"更多"→点空白→再点空白（每步 dump） | 第 1 次后 `state=CAPSULE panel=false panelT=0.0`；第 2 次后 `state=IDLE`；录屏含大栏 ≥3 收缩帧、胶囊 ≥2 退场帧 | 项 1 复现（已验，回机只做回归） |
| 2 | 大栏开→点任一应用格子；前后 dump + `adb logcat -s ActivityTaskManager` + **60fps** 录屏 | 点击后 ≥2 帧叠加层在收缩且应用未前台；应用前台晚于动画结束；`PANEL→IDLE`；无 crash/ANR；回家无残影 | **项 2 从部分验升已验（唯一缺口）** |
| 3 | 胶囊→"更多"；dump + 全屏截图 | `capsuleH == panelH`；`panelRect` 与 `cap` 同 top/bottom | 项 3 回归 |
| 4 | `settings put secure onyxui_edge_interaction_mode 1`→长按不松→上下滑→上滑过首图标→滑入红盘松手 | 见 §5.6；**选中条截图必须拿到**：条在所选图标下沿、与胶囊底可辨；仍不可见则按 §5.8 记失败并归档，测毕 `settings delete …` | **项 4 存疑子项（选中条）** |

---

## 7. 风险与不在本文范围

1. **全屏领地平台假设**（项 1）：`TYPE_SYSTEM_ERROR` + settled 后全屏 region；若 WM 有额外裁剪，退化为"点不到外部"。
   已知代价：胶囊打开时下拉状态栏第一下先收胶囊。
2. **Flyme MOVE 转发假设**（项 4）：选择依赖 `onCombinedMove`；A4 的 `tracking=true sel=0` 至少证明本 build 转发是活的。
   若某 build CANCEL 被 pilfer 的流 → 胶囊出现但滑不动（sel 冻结）。
3. **共享文件**：`EdgeBackGestureHandler.java` 含胶囊输入转发 3 hunk；返回箭头**绘制**未碰。
   若箭头线另有改动，需合并该文件（`815`、`1009-1016`、`1084-1090`、`823-824`）。
4. **共文件**：`OnyxEdgeRailView.java` / `OnyxEdgeBump.java` 的 diff 同时含"侧栏 recent 数据源"一线；
   该线**未编译未上机**（设备 dump 无 `recentState` 字段即为指纹）。不要把本文的胶囊证据当 recent 线通过证据。
5. 休眠 overlay：`OnyxEdgeHandleView` 的 `showIndicator()` 无调用者，不新增第二个指示器；删除需先迁移 `WIDTH_DP/HEIGHT_FRACTION` 引用。
6. 本文不覆盖：指示器三态、recent 数据源、QS/岛/Alive/Settings 线。

---

## 8. 引用（全部在案材料）

| 材料 | 路径 / 指纹 | 用途 |
|---|---|---|
| 大栏开/合动画 + 分层返回 | `reports/edge-moreapps-animation-20261126.md` | 项 1/3 的动画实现与旧行为分析（行号为提交前快照） |
| 胶囊交互层（收回/同长/Flyme） | `research/edge-capsule-interaction-20261126.md`（在 `research/`） | 项 1–4 的根因与初版实现（行号为提交前快照） |
| 603f33f3 可审 patch + 设备验收登记 | `reports/edge-capsule-indicator-patch-20261127.md` | 提交后行号、dump 字段、验收证据与判定（本文主要依据） |
| 代码 patch | `patches/edge-capsule-indicator-603f33f3.patch` | 10 文件 / +1558−333；sha256 `ed42f2ca…b9198`；`git apply --check -R` 通过 |
| 设备证据 | `reports/edge-device-verify-20261127/{logs,screens,video,wallpaper-backup}` | A1–A4 的 dump / 帧 / 视频 |
| 收尾报告（中断事实） | `reports/FINAL-REPORT-20261127-0600.md` | "验收代理被中断，未出最终报告"原文 |

---

## 9. 一句话结论

四项里三项已验、一项部分验：分层收回与"大栏同长"已有 dump 与逐帧证据可直接算过；"打开应用先退场"只差一段 60fps 逐帧；
Flyme 红叉链路成立但**底部选中条在所有在案帧中都不存在**（dump 却报 `sel=0`）——回机补第 2 步与第 4 步之前，
任何人不得把本轮被中断的验收读成四项通过。
