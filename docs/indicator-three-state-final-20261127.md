# 侧滑指示器三态（A15 箭头 / 阈值 apps / 取消回箭头）· 最终可执行验收文档 — 2026-11-27

> 性质：**归档文档**，只整理可照做的最终版。本代理未 build、未 adb、未 git 提交、未改源码。
> 适用代码：`frameworks/base` **commit `603f33f3`**；patch
> `~/onyx/patches/edge-capsule-indicator-603f33f3.patch`
> （sha256 `ed42f2caf20d303c7c0c222d3243acba67033c406b6f32019d884531259b9198`）。
> **行号口径**：一律为 `603f33f3` 提交快照；`reports/edge-indicator-a15-apps-20261126.md` 的行号是
> **提交前工作树快照**（例：`BackPanel.kt` apps 绘制 `:594-619` → 提交后 `:609-633`；`setOnyxHoldGlyph`
> 提交前 `:202-215` 与提交后同名同段），按函数名定位，不要按旧行号跳。
>
> 涉及文件：`BackPanel.kt`、`res/values/dimens.xml`、`res/drawable/onyx_ic_apps_material.xml`（新）、
> `OnyxEdgeHandleView.java`（休眠 overlay）、`EdgeBackGestureHandler.java`（触发链，未改箭头绘制）。

---

## 0. 一页结论

| 项 | 判定 | 一句话 |
|---|---|---|
| ① A15 箭头态 | **已验（视觉）** | 右缘圆内开放左向细 chevron；`logs/B5-arrow-state.txt` = `state=TRACK`；**4dp 粗细/镜像的放大核验未做** |
| ② 阈值停滞 apps 态 | **已验（视觉）** | 同一圆内 9 点 Material apps（22dp 档），无方块、无第二圆；`logs/B6-apps-state.txt` = `state=LATCHED` |
| ③ 取消回箭头 | **已验（视觉）** | apps 渐隐、箭头渐显回态 1，无重影无双形；`logs/B7-cancel-state.txt` = `state=TRACK` |
| 300ms M3 standard 过渡平滑度 | **部分验** | 代码为单一 300ms `PathInterpolator(0.2,0,0,1)`；**25fps 采样无法逐帧证明插值**，需 ≥60fps 录屏 |
| 单圆约束（不新增第二个指示器） | **已验** | 画面里"第二个圆"是 Settings 页**自己的账号头像按钮**；patch 无 layout XML；`OnyxEdgeHandleView` 休眠 |
| 换壁纸颜色跟随 | **未验（中断）** | 01:41 截图显示壁纸**没变**；01:44 最后两次 apply 点击后**再无任何产物**；没有换后指示器截图 |

### 三项必须记住的事实（防止误读成"通过"）

1. **设备验收在 01:44 被中断**：最后产物是 `B8-standalone-apply-ui.xml` / `B8-glimpse-sw-ui.xml` / `B8-dialog-ui.xml`，
   此后无截图、无 dump、无最终报告；`logs/probe-handler.txt` 为 **0 字节**（探针没来得及输出）。
   收尾报告原文："胶囊四项/指示器三态：设备验收代理被中断……但未出最终报告。"
2. **设备证据出自 `aa739e9d` 包**（39,709,166 B，sha256 `aa739e9d5dbc96a5cae122e74e4b1ffe62f0bc1500352f701ad72a0c9102e39b`），
   该包含本文全部改动。回机补验统一装 r25（`artifacts/SystemUI-r25.apk`，sha256 `8a4f84c0…44d3a8`）；
   不要装回 `5dc85e38`（provider 安装期必崩）。
3. **壁纸尾态未知**：01:44 最后两次"apply"点击没有跟进截图，设备当前壁纸可能是原图也可能已被改掉 → 回机 P0 先核对/恢复。

---

## 1. 三态状态机与切换条件

**唯一活体指示器 = `BackPanel` 的那个圆**（A14/A15/A16 共用）。`OnyxEdgeHandleView` 是休眠 overlay
（`showIndicator()` 在 `onyx/` 与 `EdgeBackGestureHandler` 内**均无调用者**，`OnyxEdgeBump.java:654` 仅定义）。

| 状态 | 进入条件 | 触发链（文件:行） | 视觉 |
|---|---|---|---|
| ① 箭头（未达阈值） | 边缘滑入、`state=TRACK` | `EdgeBackGestureHandler.java:916` `claimsEdge` → BackPanel 显示 | A15 细 chevron，`onyxGlyphMorph=0` |
| ② apps（阈值停滞） | 过返回阈值后**停住 `holdMs`**（armed → 超时进入 latch） | `EdgeBackGestureHandler.java:849-850` `postDelayed(mCombinedHoldTimeout, OnyxEdgeBump.getHoldMs())` → `:858-866 onCombinedHoldTimeout` → `:864 setOnyxHoldGlyph(true)` → `BackPanel.kt:202-215` morph 0→1（300ms M3） | 箭头淡出收缩、9 点 apps 长大 |
| ③ 取消回箭头 | 手指回拖到阈值内（未松手） | `EdgeBackGestureHandler.java:818-826`（先在 `:819-822` `disarmCombinedHold()`，再在 `:823-824` 若已 latch 则 `setOnyxHoldGlyph(false)`）→ morph 1→0 | apps 渐隐、箭头渐显，同一圆 |
| 复位 | 手势结束 / 窗口 GONE / cancel | `EdgeBackGestureHandler.java:964 / 1078 / 1095`；`BackPanel.kt:231-237 resetOnyxGlyph()`（不可见时瞬时归零） | 无闪烁面 |
| 防泄漏 | 窗口卸载 | `BackPanel.kt:240-243 onDetachedFromWindow` 取消 animator | — |

**`holdMs` 取值**：`OnyxLabKnobs.java:161-164`，`EDGE_HOLD_MS = "onyxui_edge_hold_ms"`，
`EDGE_HOLD_MS_DEFAULT = 500`，范围 200–1000。**默认 500ms**；
设备验收时 dump 为 `holdMs=200`（验收者把它调到了下限 200ms，所以三态切换比默认快）。
26 日两份报告里"停 ≥500ms"是按默认值写的，与实现一致；**现场以 dump 的 `holdMs=` 为准**。

---

## 2. 300ms M3 standard 过渡

- 单一 `ValueAnimator`：`BackPanel.kt:202-215` —— `duration = 300L`、
  `interpolator = PathInterpolator(0.2f, 0f, 0f, 1f)`（M3 standard）。
- **可逆无硬切**：重入先 `onyxGlyphAnimator?.cancel()`，再以当前 `onyxGlyphMorph` 为起点重新 from→to，
  中途反向即从当前帧续跑；`abs(morph-target) < 0.01f` 直接 return（防零长动画抖动）。
- 两态由同一个 `onyxGlyphMorph` 驱动：箭头 `(1-morph)` 先行淡出（`BackPanel.kt:603-607`），
  apps 在 morph∈[0.40,1] smoothstep 淡入并 `scale 0.72→1`（`:609-633`）。
- 休眠侧 `OnyxEdgeHandleView.java:102-103,174-186` 同步为同一 300ms M3 语义（不新增窗口）。
- 复位走 `resetOnyxGlyph()` 瞬时归零（窗口已不可见，无闪烁面）；`onDetachedFromWindow` 取消 animator。

---

## 3. 参数

### 3.1 A15 箭头几何（`packages/SystemUI/res/values/dimens.xml`）

| 键 | 行 | 旧值（A14 粗版） | 新值（A15 上游） |
|---|---|---|---|
| `navigation_edge_arrow_thickness` | `:68` | 5dp | **4dp** |
| `navigation_edge_entry_arrow_length/height` | `:77-78` | 12dp / 6.5dp | **8.6dp / 5dp** |
| `navigation_edge_pre_threshold_arrow_length/height` | `:87-88` | 14dp / 8dp | **8dp / 5.6dp** |
| `navigation_edge_active_arrow_length/height` | `:97-98` | 19.2dp / 11dp | **6.4dp / 7.2dp** |

cancelled 档（12dp/0dp）与 A15 相同，未动。注释已重写为 A15 出处，并注明"不要按圆大小缩放这些值"。

**路径/cap/join 不改**：`BackPanel.kt#calculateArrowPath` = `moveTo(dx,-dy); lineTo(0,0); lineTo(dx,dy)`
开放三点头折线、`Cap.SQUARE` 平头、MITER join、`arrowOffset=(backgroundWidth-dx)/2`，与 A15 上游逐行一致。
休眠侧 `OnyxEdgeHandleView.java:79-96,143` 同步为 A15 绝对 dp + SQUARE/MITER。

**构建侧自证**（`aa739e9d` 产物 `aapt2 dump resources`）：
`active length=6.399994dp`、`height=7.199982dp`、`thickness=4.000000dp`、`entry=8.599976/5.0dp`、
`pre=8.0/5.599976dp`；`drawable/onyx_ic_apps_material` 已打包；`classes.dex` 含 `onyxAppsGlyph` 与
`setOnyxHoldGlyph` 方法。**几何值是构建物件自证，不靠源码阅读。**

### 3.2 apps 停滞态（22dp 档、内容 token）

- 新文件 `packages/SystemUI/res/drawable/onyx_ic_apps_material.xml`（50 行）：Material Symbols Rounded
  `apps` 九点阵，24dp/24 单位 viewport，pathData 与 Settings `ic_apps.xml` 字节一致；
  头注释写明"唯一许可的 apps 矢量，任何 OnyxUI 面不得自绘"。
- `BackPanel.kt:64-72`：`onyxAppsGlyph` = 同一 vector、`mutate()`、`tint = R.color.back_arrow_color`
  （**本圆已有的内容 token**，即箭头用的那条），`22dp` 档（= 胶囊更多按钮 `GLYPH_DP`，`OnyxEdgeRailView.java:212`）。
  无贴图、无第二个圆、无新窗口。
- `BackPanel.kt:609-633`：`onyxGlyphMorph > 0.001` 时绘制；apps 在 morph∈[0.40,1] smoothstep 淡入 +
  `scale 0.72→1`；箭头按 `(1-morph)` 先行淡出（`:603-607`）。旧 `drawRoundRect` 方块已删。
- 胶囊更多按钮同款引用：`OnyxEdgeRailView.java:388-391` + `:1597 appsGlyph()`。

### 3.3 单圆约束（不新增第二个指示器）

- 代码：无第二个指示器窗口/圆。live = `BackPanel`；`OnyxEdgeHandleView` 休眠（`showIndicator` 无调用者）；
  **本 patch 无任何 layout XML 改动**（10 文件中无 layout 资源）。
- 画面核对：`indicator_arrow/apps/cancel_arrow.png` 里圆下方那个"头像圆"是 **Settings 页自己的账号头像按钮**
  （`settings-baseline2.png`：无任何手势时它就在场），不是指示器；`edge_indicator.mp4` 全程只有一个手势指示圆。
- 观察（非缺陷结论）：胶囊出现时，指示器圆的左缘在胶囊外露出 2–4px 浅蓝弧（A1 f327、A4 各帧均见）——
  是**同一个圆**被胶囊覆盖后的残边，不是第二个指示器；要完全无缝需微调锚点对齐，不在本 patch 范围。

---

## 4. 颜色 token

| 元素 | token / 值 | 位置 |
|---|---|---|
| 圆底 | `back_background_color` = `system_accent1_600`（日）/ `system_accent1_300`（夜） | `res/values/colors.xml:359`、`res/values-night/colors.xml:156` |
| 箭头 | `back_arrow_color` = `system_accent1_100`（日）/ `system_accent1_900`（夜） | `res/values/colors.xml:360`、`res/values-night/colors.xml:157` |
| apps glyph | 同一圆的 **`back_arrow_color`**（不写死、不套用胶囊的 `qs_tile_on_surface`） | `BackPanel.kt:64-72` |

**为什么 apps 不用 `qs_tile_on_surface`**：胶囊 apps 图标用 `qs_tile_on_surface`（neutral1_50/900），
那是因为胶囊底是 `qs_tile_surface`；指示器圆底按管理员要求保持 accent1 令牌对，若字面套
`qs_tile_on_surface`，深色下 neutral1_50（近白）会画在 accent1_300（中亮）底上，对比度不足。
两者是"同一 vector + 同一尺寸档 + **各自表面的现有内容令牌**"。
若管理员仍要求字面同 token，改 `BackPanel.kt:63` 一行即可（**未改，不在本 patch**）。

**本 patch 未改 colors.xml** → 圆底/箭头/apps 全部走既有 token，理论上随壁纸 accent 重取色（见 §6 未验）。

---

## 5. 三态设备验收步骤（一步操作 + 一条命令）

```bash
adb shell dumpsys activity service com.android.systemui/.SystemUIService \
  | sed -n '/OnyxEdgeBump:/,/^$/p'
adb shell screenrecord --size 720x1280 --bit-rate 8000000 --time-limit 30 /sdcard/ind.mp4
ffmpeg -i ind.mp4 -vf fps=60 frames/%04d.png
```

1. **态 1（箭头）**：从边缘慢慢向内滑、停在返回阈值前（未到 hold）→ dump 一次，期望 `state=TRACK`；
   截图一张（整幅，不要裁窗，见 §5.1 警告）。
2. **态 2（apps）**：过阈值后手指停住 ≥ `holdMs`（默认 500ms，dump 里看 `holdMs=`）→ dump，期望 `state=LATCHED`；
   截图一张。
3. **态 3（取消回箭头）**：达到态 2 后把手指往回拖到阈值内（不松手）→ dump，期望 `state=TRACK`；
   录屏里应看到 apps→chevron 的 300ms 反向过渡。
4. **4dp 线粗核验**：对态 1 截图做放大（≥4×）检查线宽与镜像正确性——**此项从未做过**。
5. 全程 ≥60fps 录屏（25fps 不足以逐帧证明插值）。

### 5.1 截图/帧要求

- 态 1/2/3 各至少一张**整幅**截图（`indicator_arrow/apps/cancel_arrow.png` 口径）；
- 300ms 过渡要在 60fps 录屏里**逐帧可见**（态 2↔3 至少各 6 帧中间态）；
- 判据：同一圆、同一位置、同一半径；无方块、无第二圆、无黑屏/闪帧；
- **警告**：`crops/indicator_arrow_right.png` 的裁剪窗打偏（拍到的只有 Settings 页账号头像，未见 chevron），
  **不要**拿它当箭头态证据；用整幅 `indicator_arrow.png` 与视频。

### 5.2 在案证据（`reports/edge-device-verify-20261127/`）

| 态 | dump | 截图 | 视频帧 | 判定 |
|---|---|---|---|---|
| ① 箭头 | `logs/B5-arrow-state.txt`（`state=TRACK`） | `screens/indicator_arrow.png` | `edge_indicator.mp4` 0–3s、`screens/video_arrow_f0113.png` | **已验（视觉）** |
| ② apps | `logs/B6-apps-state.txt`（`state=LATCHED`） | `screens/indicator_apps.png` | 4–5s、`video_latch_morph_f0150.png`、`video_apps_f0158.png` | **已验（视觉）** |
| ③ 取消回箭头 | `logs/B7-cancel-state.txt`（`state=TRACK`） | `screens/indicator_cancel_arrow.png`、`indicator_cancel_arrow_t0.png`、`_t150.png` | 6s、`video_cancel_morph_f0206.png`、`video_cancel_arrow_f0215.png`、`video_gone_f0263.png` | **已验（视觉）** |

- ② 的视频帧显示 chevron 与 9 点**同位同径互换**（f0150 中间态、f0158 定态），无方块、无第二个圆。
- ③ 的视频 6s 处 apps→chevron，**窗口同帧出现 back-preview 缩放**，说明手势退回继续为 stock 返回。
- 单圆：`screens/settings-baseline2.png` + 三张 `indicator_*.png` + 全程视频。
- **300ms 平滑度：部分验**——25fps 采样无法逐帧证明插值，回机 §7 第 5 步补 ≥60fps。
- **4dp 粗细/镜像放大核验：未做**（200dpi 表上 4dp≈5px 的观感只有整幅截图，没有放大图）。

---

## 6. 换壁纸颜色跟随 —— **未验（中断，不得写成通过）**

### 6.1 预期（代码读出的机制，非设备结论）

圆底/箭头/apps 全部走既有 token（`back_background_color` / `back_arrow_color`，本 patch 未改 colors.xml），
理论上随壁纸 accent 重取色。验收判据：换一张强调色明显不同的壁纸后，态 1/态 2 各截一张，
圆底与 glyph 颜色随 accent1 重取；**若前后对比不变，即证明"颜色没写死"**（两种结果都要记录）。

### 6.2 B8 实际发生（中断时间线）

| 时刻 | 产物 |
|---|---|
| 01:40 | Photos 列表/选择器（`B8-photos-ui.xml`、`B8-picker-ui.xml`、`B8-photos-list.png`、`B8-picker.png`） |
| 01:41 | 预览/设壁纸 UI（`B8-preview-ui.xml`、`B8-setwall-ui.xml`、`B8-preview.png`、`B8-setwallpaper-ui.png`） |
| 01:42 | 返回（`B8-preview-back-ui.xml`、`B8-preview-back.png`） |
| 01:43 | `B8-after-apply-tap.png` |
| 01:44 | `B8-glimpse-setwall.png`、`B8-standalone-apply-tap.png` —— **此后再无任何产物** |

### 6.3 关键事实

- `screens/00-baseline-home.png`（01:08 基线）与 `B8-new-wallpaper-home.png`（01:41）经视觉比对是
  **同一张蓝黄插画壁纸**；橙色测试图 `onyx_test_orange.jpg` 从未在画面上生效；
  **没有**换壁纸后的指示器截图。
- 备份在 `wallpaper-backup/`：`wallpaper.img` + `wallpaper_info.xml`（原壁纸 id=58、824×502、2 色）
  + 测试图 `onyx_test_orange.jpg`。
- **结论：颜色跟随 = 未验。且 01:44 最后两次"apply"点击后没有跟进截图，设备当前壁纸状态未知**
  （可能仍是原壁纸，也可能已被最后一次点击改掉）→ 回机 P0 先核对。

### 6.4 回机补验（把 B8 走完）

1. P0 先核对壁纸（§8 P0），确认回到基线蓝黄插画。
2. 态 1 截图 → 态 2 截图（换壁纸前）。
3. 用 `wallpaper-backup/onyx_test_orange.jpg` 设壁纸，确认主屏确实变成橙色（`adb exec-out screencap -p` 自检）。
4. 态 1 截图 → 态 2 截图（换壁纸后），四图并排对比圆底/glyph 颜色。
5. 完成即用 `wallpaper.img + wallpaper_info.xml` 恢复原壁纸并截图确认。

---

## 7. 状态总表与中断事实

| # | 项 | 判定 | 缺口 / 补证 |
|---|---|---|---|
| B5 | 箭头态（A15） | **已验（视觉）** | 4dp 粗细放大核验（§5 第 4 步） |
| B6 | 阈值停滞 apps 态 | **已验（视觉）** | 无 |
| B7 | 取消回箭头 | **已验（视觉）** | 300ms 插值逐帧（≥60fps） |
| — | 300ms M3 平滑度 | **部分验** | ≥60fps 录屏 |
| — | 单圆约束 | **已验** | 无 |
| B8 | 换壁纸颜色跟随 | **未验（中断）** | 全部（壁纸未换成功即中断） |

**中断事实**：01:44 之后无截图/无 dump/无最终报告；`logs/probe-handler.txt` 0 字节。
本文的"已验/部分验"是归档代理按在案证据（逐帧、dump、逐像素扫描）做的**登记级判定**，
不替代装机代理回机后的正式验收；**中断项不得写成通过**。

---

## 8. 回机补验清单（只列指示器三态）

**P0（回机第一件事）**

1. 壁纸：`adb exec-out screencap -p > p0-home.png` 对比 `screens/00-baseline-home.png`；
   若已变橙 → 推回 `wallpaper-backup/wallpaper.img` + `wallpaper_info.xml`（AOSP 默认 `/data/system/users/0/wallpaper*`）再确认。
2. 模式：`adb shell settings get secure onyxui_edge_interaction_mode` → 期望 `null`；非 null 则 delete。
3. 残留窗口：dump → 期望 `state=IDLE … indicator=false capsule=false`。

| 步 | 一步操作 | 预期证据 | 补的是 |
|---|---|---|---|
| 5 | 边缘慢滑停住（过 holdMs）→回拖（不松手过阈值） | dump ×3（TRACK/LATCHED/TRACK）+ **≥60fps** 录屏；同一圆内 chevron→9 点→chevron，无第二圆、无硬切；逐帧能看到 300ms 过渡；**200dpi 下 4dp 线粗放大图一张** | B5 放大核验、300ms 平滑度 |
| 6 | 用橙色测试壁纸走完 B8：换前/换后各截态 1 + 态 2 | `adb exec-out screencap -p > b8-<阶段>.png` ×4；前后对比成立（或明确记录"不变=未写死"） | **B8 颜色跟随（当前完全空缺）** |
| 7 | 收尾：P0 三条命令再跑一遍 | 模式 `null`、壁纸回基线、`state=IDLE` | 尾态干净 |

---

## 9. 引用（全部在案材料）

| 材料 | 路径 / 指纹 | 用途 |
|---|---|---|
| A15 源码箭头 + apps 三态实现 | `reports/edge-indicator-a15-apps-20261126.md` | A15 上游 sha256、旧值→新值、构建自证、四图验收判据 |
| 603f33f3 可审 patch + 设备验收登记 | `reports/edge-capsule-indicator-patch-20261127.md` §3、§4、§5 | 提交后行号、状态机、B5–B8 判定与中断说明（本文主要依据） |
| 代码 patch | `patches/edge-capsule-indicator-603f33f3.patch` | `onyx_ic_apps_material.xml`、`dimens.xml`、`BackPanel.kt`、`OnyxEdgeHandleView.java` 的 hunk |
| 设备证据 | `reports/edge-device-verify-20261127/{logs/B5..B8-*,screens/indicator_*,video/edge_indicator.mp4,wallpaper-backup}` | 三态截图/视频/dump、B8 中断产物 |
| 收尾报告 | `reports/FINAL-REPORT-20261127-0600.md` | "验收代理被中断，未出最终报告"原文、包指纹 |

---

## 10. 一句话结论

三态本身在同一圆内已按视觉验收通过（chevron→9 点→chevron，无方块无第二圆），A15 几何（4dp/6.4×7.2dp/22dp 单圆）
有构建产物自证；但 300ms 插值只有 25fps 采样（部分验）、换壁纸取色因验收中断**完全未验**——
补 ≥60fps 与 B8 四图之前，只能宣称"三态可见且为单圆"，**不可宣称"颜色跟随壁纸"**。
