# Alive 五套参数/差异/帧序最终版（2026-11-27）

# Alive AOD 五套参数对齐表 + 触发动效帧序列 — 2026-11-27

> 线：Alive AOD 归档 · 2026-11-27 上午 · 源码树 `/media/xtom0706/LINUXDATA/onyxui`
> （SystemUI 在 `frameworks/base/packages/SystemUI`）。
> 性质：**只读整理**。未改任何源码/资源、未 build、未 adb、未提交、未操作设备。
> 产物仅本文件。行号均按当日工作树实测；`OnyxAliveAodStyle.java` 当日 sha256 =
> `b770d985050b3fcdc8c97df960ae0e3dcbdf5a0c927b0bcf84661219cd92f011`（与 20261126 夜间构建锚一致，文件未被后续改动）。

## 0. 输入与结论速览

输入：`OnyxAliveAodStyle.java`（2034 行）、`OnyxAODBackgroundController.java`（1226 行）、
`OnyxAliveAod.java`（465）、`OnyxAodTransition.java`（54）、`OnyxAod.java`（177）、
`OnyxAODBackgroundProvider.java`（75）、`reports/alive-aod-sixstyles-20261126.md`、
`research/alive-aod-fix-20261126.md`、上游参照（见 §1）。

| 项 | 结论 |
|---|---|
| 五套掩码参数（scale/rotation/blur/content、四向时间轨、电影帧率与 index()、混合时长） | 与参数级上游**逐项一致**（§3） |
| 触发动效帧序列 | 已按源码常量数值推导成表（§6），**源码推导，不是设备帧** |
| 新发现 ①：归一化被 `k = scale / restScale` 抵消 | 留光/银河的 0.44–0.58 归一化带**不改变画面尺寸**，只改 layer 位图分辨率；`rest=` 日志与实际占屏不一致（§5.1，留待主会话裁决） |
| 新发现 ②：上一份报告的 close 列口径 | 20261126 报告里"entry close"列是 `CLOSE_RUN_MS`（几何轨），实际驱动时长 `closeMs=max(几何, MASK_MS)`：山脉 **716.667**、银河 **916.667**（§5.2） |
| 已知差异状态 | §5 逐条标注：已修 / 仍差异 / 上游缺失 / 有意差异 |

## 1. 上游源码可用性（先说清楚）

| 层 | 是否在盘 | 结论 |
|---|---|---|
| **厂商 A15/A16 SystemUI 的 Alive/Onyx 源文件** | 否 | `~/onyx/upstream/a15`、`a16` 是 AOSP SystemUI 拷贝（`upstream/a15/tree` 等），`find a15 a16 -iname "*AliveAod*"` **0 命中**、无任何 Onyx 目录。**厂商上游文件缺失，以本树为准**；本报告不写厂商 commit。 |
| 参数级上游参照（OpenAlive / "Alive 壁纸"，MIT） | 是 | `/home/xtom0706/onyx/research/alive-wallpaper/_raw/alive/repo`（下称 `_raw`）。**无 .git，无 commit 号**；`THIRD_PARTY.md` 声明参考魅族 Flyme 12.6.0.0A + AliveWallPaper 13.0.5。本树常量注释里每一处 `source: OpenAlive parameters (...)` 均已对照 `_raw` 原文复核。 |
| 逐像素实测表（素材的替身） | 是 | `research/openalive-alive/OpenAlive-六套规格.md` §3.2/§4.1–4.5（下称 `规格`）。 |
| 掩码素材 `.rgbz` | 否 | `_raw` 全仓 **213 个文件无一 .rgbz**、`app/assets` 不存在（`MaskFrames.java` 读 `masks/<folder>/NNN.rgbz` 的路径在盘上拿不到任何一帧）。所有形状参数只能走 `规格` 实测值。 |

因此下文"上游值"一列 = `_raw` 参数（写 `路径:行`）＋`规格` 实测；厂商 A15/A16 比较项一律写"**上游缺失**"。
引用的 `_raw` 关键行号：
`PhotoStyle.java:22`（`index()`）、`:28-32`（五套构造参数与 durations）、`:60-77`（tr0..3 轨道）；
`FrameMotion.java:22`（anchorY=.315 默认）、`:38`（`prepare`）、`:53-54`（blend 时长与 LINEAR/EASE）；
`SceneMotion.java:38`（aodY=.205 默认）、`:55`（expandedScale 1.3/1.24）、`:79-80`（lensState）、`:175-183`（blendDuration，掩码 400ms）；
`AodRegion.java:21-22`（sceneX/sceneY）、`RenderLoop.java:109-110`（followClock 运行期覆写）、
`native/math.rs:7-8`（透镜 pivot 的 `T(0,-200)R T(0,200)` 与 1080×2400 自测）。

## 2. 总矩阵（`onyx_aod_background_style`，SystemUI 键 → 样式 id）

设置键：`onyx_aod_background_style`（0=关，10..15=Alive），映射 `STYLE_ALIVE_FIRST=10`（controller `:72`）、
`STYLE_ALIVE_LAST=15`（`:73`）；样式 id = 键值−10（`OnyxAliveAodStyle.java:44-45,76-81`）：
**10=启航(lens 场景套) 11=留光 12=星月 13=轻启 14=山脉 15=银河**。
门控：`aliveLayerWanted()`（controller `:380-389`）——10..15 在 `onyxui_alive_aod_enabled=0` 时整层不画
（`mAliveEnabled` 读取 `:337-340`，键名 `OnyxAliveAod.SETTING_ENABLED`，`OnyxAliveAod.java:80`）。
"五套"=掩码五套（11..15）；启航是第 6 个场景式样式，单独列 §4（已知差异里多处涉及它）。

共同项（五套）：锚点统一 `AOD_ANCHOR_Y=.205f`（`:108`），构图中心 `(w/2, h*(.5-.205))` = 412×502 上
**(206, 148.1)**；输出尺寸一律面板原尺寸（`Session` 构造 `:506-508`，仅 >1080 长边封顶）；
小面板守卫 `:559-567`（412×502 上五套全部不触发，最高内容 y≈38.5px，星月最紧 ≈43.3px）；
`session` 尺寸链日志 `:571-580`（源图偏小警告 `:581-585`），`rest pose` 日志 `:612`，`frame avg=` 日志 `:703`。

## 3. 五套参数表（本树 vs 上游 vs 差异）

> 本树列格式：`OnyxAliveAodStyle.java:行`（简写 `AAS:`）。曲线写法 `(x1,y1,x2,y2)` 为 PathInterpolator 控制点。
> 每套的驱动总时长：`closeMs = max(CLOSE_RUN_MS, 最慢几何轨, MASK_MS)`（`resolveCloseDuration :636-647`），
> `durationMs = max(MASK_MS, 最慢开向轨)`（`resolveDuration :618-634`）。

### 3.0 五套共用行

| 参数项 | 本树值 | 上游值 | 差异 |
|---|---|---|---|
| 锚点 | `.205`（AAS:108），中心 y=148.1 | 默认 .315（`FrameMotion.java:22`）/.205（`SceneMotion.java:38`），**运行期被 `AodRegion.sceneY()` 覆写成同一值**（`RenderLoop.java:109-110`） | 有意差异：上游运行期跟随时钟中心（逐设备可变），本树固定 .205；六套同锚点的语义一致 |
| 归一化/缩放（静止） | `normalizeRestScale :590-611`：近方屏（aspect<1.4）把可见 bbox 夹进 .44–.58；`side=min(w,h)*restScale`（`:532`）；**但 drawMesh 缩放 `k=scale/restScale`（`:959`），静止时 `scale→PHOTO[style][0]`，k_rest=photo0/restScale** | 无此带（上游 photo scale 直出） | ⚠️ **§5.1 新发现**：对留光/银河，restScale 归一化被 k 精确抵消，画面静止尺寸仍是上游 photo0 几何；归一化只改 layer 位图边长/分辨率与 `rest=` 日志 |
| 曲线/采样（照片窗） | `drawPhoto :988-1014`：方窗 `crop=h/content` cover 像素、`k=side/window`、中心对齐；CLAMP 边界 | `FrameMotion.packet()` 的 content 矩阵等价（上游无独立实现差异） | 一致（11-25 已修后复核） |
| 混色合成 | G=照片不透明度 + 独立边光 pass（`drawMask :893-948`） | 三通道 R→B→G（`chromakey_photo_frag.glsl`） | 等价实现（有意）：未建三张权重位图；`规格` §3.2 证明 R/B 只是 G 外 1–2px 边光，唯留光是左白右纸+暖溢光，已按实测单画 |
| reveal/混合 | 掩码两线解耦：形状走电影 `maskFrame :1599-1612`，壁纸比例走 `BLEND_OPEN/CLOSE_MS :175-176`，LINEAR（`drawMask :902-906,941-948`） | `FrameMotion.java:53-54`：`max(durations[tr], blendDuration)`，tr0/1 **LINEAR**；`SceneMotion.java:175-183` 掩码 blend=400 | 一致（2026-11-26 阶段二修） |
| 输出尺寸 | `out=412x502`；`cover=412x502`；soft=cover/f（f=blur/12）：星月/启航 225×274，轻启/山脉/银河 49×60，留光 blur=0 → `soft=none`；`layer=side×side` | 上游按屏幕纹理原尺寸渲 | 一致（309×377 路径已删，`:506-508`） |
| 帧内分配 | **0 `new`**：Paint/Path/RectF/Matrix/5×BlurMaskFilter/4 渐变/星点表全在 `Mask` 构造（`:1102-1175`）与 Session 构造建好；`drawMask/drawLens/paint*` 逐行无分配；`sampleKeys` 写复用数组 `:1617-1636` | 上游 GL/Animator 框架托管 | 一致语义、且是 OnyxUI 的性能要求 |
| blur 语义 | `soften :1913-1931`：sigma 封顶 12，先降采样后高斯 | `blur.rs kernel_with_limit` | 一致 |
| 电影帧号 | `maskFrame :1599-1612` ＝ `PhotoStyle.index()`（两个哨兵＋`min(frames-1,…)` clamp） | `PhotoStyle.java:22` | 一致（留光实际只播帧 0..58、轻启 0..37，再跳 end，与上游同） |

### 3.1 留光（id 1 / 键 11）

| 参数项 | 本树值 | 上游值 | 差异 |
|---|---|---|---|
| 上游路径 | — | `PhotoStyle.java:28` + `:61-62`（case 1 轨道）；`规格` §4.1/§3.2 | 厂商 A15/A16 文件缺失 |
| photo | scale .70486、rot −5°、blur 0、content 1.0（AAS:140） | 同 | 一致 |
| 时间轨 close | scale/x/y/rot 450ms (.28,0,.33,1)；blur/content 未指派→默认 400 ACCEL_DECEL（AAS:391-394，`DEFAULT_TRACK :320`） | `PhotoStyle.java:61-62` | 一致 |
| 电影 | 61 帧@120fps、endMicros 483667（AAS:148/151/159） | `:28` | 一致（末 2 帧不播） |
| 混合 | BLEND close 530 / open 567；CLOSE_RUN 530（AAS:175/176/185） | durations {567,**530**,567,530,800,400} | 一致 |
| 总时长 | closeMs=**530**、durationMs=567 | `max(...)` 同构 | 一致 |
| 形状 | 卡片 .449×.415、圆角 .008→0（`paintLeaveLightBack/Photo :1240-1300`）；白框/纸缘 **1.6px**（rim=foot=.004·side，`:1265-1266`）；暖溢光 .042·side（`:1145` warmBlur）；帧 26–60 纵向拉满（`:1243-1249`） | `规格` §4.1：边光实测 1–2px + 30px 暖溢光 | 一致（旧 4/17px 已按实测收细；**真机判读风险**：1.6px 在 412 宽上仅 3–4 物理像素，回退一行 `.004→.010`） |
| 双图 | 用户照片仅进卡片：card 方图 min(w,h)（`:521-526`），四周与展开端仍壁纸（`drawMask :893-897`） | 上游 frame-pair 同构 | 一致（card 装载 controller `:659-694`，开关 `onyxui_alive_frame_pair` `:86-87`） |
| 归一化 | restScale **.9800**、side 404、`rest=` 日志 .4400 | 上游无带 | ⚠️ 见 §5.1：**画面静止宽 ≈130.5px（面板 31.7%）**，非日志的 44% |

### 3.2 星月（id 2 / 键 12）

| 参数项 | 本树值 | 上游值 | 差异 |
|---|---|---|---|
| 上游路径 | — | `PhotoStyle.java:29` + `:63-64`；`规格` §4.2 | 厂商上游缺失 |
| photo | .986 / 0° / blur 22 / content 2.34（AAS:141） | 同 | 一致 |
| 时间轨 close | x/y 467+176 (.32,.01,.1,1)；**scale 567+176 (.32,−.04,.1,1.01) 过冲**；blur/content 600 EASE（AAS:396-399） | `:63-64` | 一致（含过冲） |
| 电影 | 32 帧@60fps、516.667ms（AAS:148/151/159）；帧 0–6 空心弧带、≥7 实测胶囊（`paintMoon :1323-1371`，`KEYS_MOON :1051-1058`） | `:29`；`规格` §4.2 | 一致（帧表为实测值） |
| 静止形状 | 细弧 .349×.037、弧顶 .2685、等效半径 ≈.24、1px 边光 α.078（`:1328-1345`） | `规格` §4.2 同 | 一致（旧胖胶囊 .493×.081 已修） |
| 混合/总时长 | BLEND 743/533；closeMs=**743**、durationMs=533 | durations {533,**743**,…} | 一致 |
| 归一化 | restScale=.986（bbox .4861 在带内）、side 406、`rest=` .4861 | 无带 | 一致（k_rest=1，日志与画面相符） |

### 3.3 轻启（id 3 / 键 13）

| 参数项 | 本树值 | 上游值 | 差异 |
|---|---|---|---|
| 上游路径 | — | `PhotoStyle.java:30` + `:65-67`；`规格` §4.3 | 厂商上游缺失 |
| photo | .917 / 0° / blur 100 / content 2.34（AAS:142） | 同 | 一致 |
| 时间轨 close | x/y 433+200、scale 533+200 (door)；blur/content 667 EASE（AAS:401-404） | `:65-67` | 一致 |
| 电影 | 41 帧@60fps、616.667ms（AAS:148/151/159）；实际播 0..37→end（`maskFrame` clamp） | `:30` | 一致（末 3 帧不播） |
| 静止形状 | 门缝 .085 宽、门框线 x.548–.553 × y.190–.760（5px）（`:1432`）、底部漏光 x.50–.66 × y.650–.686（`:1439`）、**整体 +6° 倾角**（`:1385`）、左缘 20px 渐入 doorRamp（`:1430-1434`）、边光 α.38 五套最强（glowBlur .070） | `规格` §4.3：主体 .090、门框 x .550 y .19–.76、漏光 .50–.66、倾角 ≈5–6° | 一致（2026-11-26 阶段二按实测修） |
| 混合/总时长 | BLEND 733/717；closeMs=**733**、durationMs=717 | durations {717,**733**,…} | 一致 |
| 归一化 | restScale=.917（bbox .4512 带内）、side 378、`rest=` .4512 | 无带 | 一致（k_rest=1） |

### 3.4 山脉（id 4 / 键 14）

| 参数项 | 本树值 | 上游值 | 差异 |
|---|---|---|---|
| 上游路径 | — | `PhotoStyle.java:31` + `:68-69`；`规格` §4.4 | 厂商上游缺失 |
| photo | .833 / 0° / blur 100 / content 2.34（AAS:143） | 同 | 一致 |
| 时间轨 close | x/y 433+217 **(.14,0,.33,.95) 收不满**、scale 467+217 (.14,0,.67,1)、blur/content 667 door（AAS:406-409） | `:68-69` | 一致 |
| 电影 | 43 帧@60fps、**716.667ms**（AAS:148/151/159）——是 close 的长杆 | `:31` | 一致 |
| 静止形状 | 柔穹顶 top .457→.213→.459、硬下切 bot .574→.644→**.691**、硬脊 .27/.50/.73、穹顶径向 skyRamp 峰 .965@(.50,.556)、脊下 DST_IN α.45、无边光（`paintMountain :1460-1539`） | `规格` §4.4 | 一致（面积实测 5.5% vs 上游 6.1%，ramp 逼近误差 ≤0.6%——**上游素材缺失的声明式逼近**） |
| 混合/总时长 | BLEND 684/750；closeMs=**716.667**（几何 684 早 32ms 收完，电影多跑 32ms）、durationMs=750 | durations {750,**684**,…} | 一致；⚠️ 20261126 报告把 684 当"entry close"总时长，实际驱动到 716.667（§5.2） |
| 归一化 | restScale=.833（bbox .5165 带内）、side 343、`rest=` .5165 | 无带 | 一致（k_rest=1） |

### 3.5 银河（id 5 / 键 15）

| 参数项 | 本树值 | 上游值 | 差异 |
|---|---|---|---|
| 上游路径 | — | `PhotoStyle.java:32` + `:70-71`；`规格` §4.5 | 厂商上游缺失 |
| photo | .833 / 0° / blur 100 / content 2.34（AAS:144） | 同 | 一致 |
| 时间轨 close | x/y 433+267 (.14,0,.1,1)、scale 533+267、blur/content 600 door（AAS:411-414） | `:70-71` | 一致 |
| 电影 | 56 帧@60fps、**916.667ms**（AAS:148/151/159）——长杆 | `:32` | 一致 |
| 静止形状 | 斜带 top .619→.313、底缘含 **.715@x.27 拐点**、带轴 −33°（法线 57°，`BAND_NORMAL :1085-1086`）、沿轴 5 段细核 ramp（外 .15/轴 1.0，`GALAXY_COLORS :1079-1082`、`placeAcrossBand :1214-1224`）、1px 硬边 | `规格` §4.5 | 一致（G>.5 面积 .0442 vs 修前 .0150；细核按实测） |
| 星点 | **固定种子 0x5a17a1、46 颗、session 烘焙**（`bakeStars :1124-1143`） | 坐标烘死在 .rgbz 帧图里 | ❌ **上游素材缺失**：坐标不可复制（法律与物理两层，`_raw` 无一 .rgbz），自定种子已声明 |
| 混合/总时长 | BLEND 800/950；closeMs=**916.667**（几何 800 早 117ms 收完）、durationMs=950 | durations {950,**800**,…} | 一致；同 §5.2 口径 |
| 归一化 | restScale **.6744**、side 278、`rest=` 日志 .5800 | 无带 | ⚠️ 见 §5.1：**画面静止带宽 ≈295px（面板 71.7%）**，非日志的 58% |

## 4. 启航（id 0 / 键 10，场景套；"五套"之外的第六个，此处单列）

| 参数项 | 本树值 | 上游值 | 差异 |
|---|---|---|---|
| 上游路径 | — | `SceneMotion.java:38,79-80`、`renderer.rs:150-158`、`lens_photo_frag.glsl`、`native/math.rs:7-8` | 厂商上游缺失 |
| 半径/静止 | `LENS_RADIUS=.29`（AAS:229），静止圆盘直径 ≈239px（面板短边 58%）；圆心 (206,148.1) | `SceneMotion.lensState(0)` aod==0 → .29 | 一致（旧 .22 已修） |
| 展开位 | expandedScale=1.24（aspect 1.22≠2.33）（`:1840-1842`） | `SceneMotion.java:55` | 一致 |
| 锚点/pivot | 锚点 .205（`:108`）；自转 pivot `LENS_PIVOT_FRAC=200/2400`×h=41.8px（`:124`，用点 `:1758`） | aodY=.205 默认；pivot 是 1080×2400 **贴图像素**的 200px（`math.rs:7-8` 自测 1080×2400） | 已修（旧 200 面板px=39.8% 屏高、4.8×） |
| 畸变/玻璃 | `LENS_DISTORTION=9`（`:230`）；饱和 1+.5·decorAlpha（`:1757`）；装饰重绘为径向+角度 ramp（`:1809-1816`） | 上游 shader + 660×640 装饰素材 | 上游素材缺失（声明式逼近） |
| 曲线 | entry：全部 650ms（COLLAPSE (.37,.04,.04,1)、blur (.17,0,.83,1)、decor/畸变 EASE、decor 角 (.37,.02,.04,1)）；open：scale/锚 950 EXPAND、畸变 800、decor 33ms、角 1000ms、photo 角 24ms SNAP（`drawLens :1671-1690`） | `SceneMotion.lens` 同构 | 一致（7 条曲线提为 static final `:329-335`，帧内零分配） |
| reveal | `:1700-1703`：entry `1−EASE(t/650)`、open `EASE(t/1000)`；`reveal≥.999` 只画壁纸并短路逐像素循环（`:1703-1710`） | `renderer.rs:150-158` u_blend，**tr0/1 LINEAR**（`FrameMotion.java:54`） | ⚠️ **仍差异（只记录未改）**：本树用 EASE，上游 tr0/1 是 LINEAR；方向语义一致 |
| 采样预算 | `LENS_BUDGET_FRACTION=1/3`（≈68,941px）+ 封顶 120,000（`:250/:256`）；静止 240×240=57.6k 恒 1:1；超预算才升步长（`:1725-1736`） | 上游 GPU 全分辨率 | 有意差异（CPU 逐像素的性能档；host 基准见 fix 报告 §1.3） |
| 恒动 | `keepsMoving=仅启航`（`:1997`）；`LENS_SPIN_DEG_PER_S=40`、窗口 3s、**速度地板 `LENS_IDLE_FLOOR=.35`**（`:233-239`）、25Hz `IDLE_FRAME_MS=40`（`:2017`）；驱动在 controller `:898-958`（Choreographer，三重门 + stop 一定摘回调 `:1123-1135`） | `AodMotionWindow.speed()` 衰减到 0 | **有意差异**：Alive 要求息屏保持活性，3s 后维持 ≈14°/s 不归零 |

## 5. 已知差异清单（状态：已修 / 仍差异 / 上游缺失 / 有意差异）

| # | 差异项 | 本树 | 上游 | 状态 | 位置 |
|---|---|---|---|---|---|
| 1 | `AOD_ANCHOR_Y=.205` 统一六套 | 固定 .205 | 两默认 .315/.205，运行期被 `AodRegion.sceneY()`（时钟中心）覆写成同一值 | **已修**（语义对齐）＋仍差异（本树不跟随时钟，固定值） | AAS:108, :559-567 |
| 2 | 启航 pivot | 200/2400×h=41.8px | 200 个 2400px 高贴图像素（1/12 屏高） | **已修** | AAS:124,:1758 |
| 3 | `normalizeRestScale` 条件 | `longSide >= shortSide*1.4` 返回上游值；.44–.58 带只作用近方屏 | 无此带 | **已修**（方向）＋⚠️ **仍差异（新发现，归一化未落到画面）**，见 §5.1 | AAS:603 |
| 4 | 309×377 缩图路径 | 已删除，仅 >1080 封顶（内存上限） | 按屏幕原尺寸 | **已修** | AAS:506-508 |
| 5 | 启航恒动速度地板 | 3s 后 14°/s 不衰减到 0 | 衰减到 0（静止） | **有意差异**（Alive 需持续动） | AAS:239,:2007-2015 |
| 6 | 留光白框 | 1.6px 线（rim=foot=.004·side），暖溢光 .042·side 保留 | 实测 1–2px 白 + 30px 暖溢光（`规格` §3.2） | **已修**（按实测）；真机观感风险留一行回退 `.004→.010` | AAS:1265-1266 |
| 7 | 银河素材（星点坐标） | 固定种子 46 颗自烘 | `.rgbz` 帧图烘死像素 | **上游缺失**（不可复制，已声明） | AAS:1124-1143 |
| 8 | 山脉/银河内部纹理 | 径向/横向 ramp 逼近 | `.rgbz` | **上游缺失**（面积误差 ≤0.6%） | AAS:1460-1539,:1542-1589 |
| 9 | 启航玻璃装饰 | ramp 重绘 | 660×640 素材 | **上游缺失**（声明式逼近） | AAS:1757,:1809-1816 |
| 10 | 启航 reveal 曲线 | EASE 两向 | tr0/1 LINEAR（tr2/3 才 EASE） | **仍差异（只记录未改）** | AAS:1700-1702 |
| 11 | 掩码电影帧号 | `PhotoStyle.index()` 全语义（哨兵+clamp） | 同 | **已修**（留光停帧 58、轻启 37 再跳 end） | AAS:1599-1612 |
| 12 | 壁纸混合解耦 | 独立 `BLEND_*_MS` + LINEAR | `max(durations[tr],400)` + LINEAR | **已修** | AAS:175-176,:902-906 |
| 13 | 三通道 R→B→G | G+独立边光（等价像素、更便宜） | 三张权重图 | **有意差异（等价实现）** | AAS:893-948 |
| 14 | x 轨道 | OPEN/CLOSE 有 x 槽（星月/轻启/山脉/银河 delay 不同）但 `drawMask` 只用 y 定锚，x 恒居中 | 上游 x/y 成对动 | **仍差异（轻微）**：上游的横向微移被固定为居中 | AAS:336-414 vs :954 |
| 15 | blur 语义 | sigma 封顶 12 + 降采样 | `kernel_with_limit` | **一致** | AAS:1913-1931 |
| 16 | 厂商 A15/A16 上游文件 | — | — | **上游缺失，以本树为准** | §1 |

### 5.1 ⚠️ 新发现：restScale 归一化在 drawMask 中被抵消（需主会话裁决，本代理未改代码）

链条（全部在 `OnyxAliveAodStyle.java`）：

1. `restScale = normalizeRestScale(...)`（`:527`，`:590-611`）→ 留光 **.9800**（photo .70486 × .44/.31648）、银河 **.6744**（.833 × .58/.71638）；星月/轻启/山脉在带内，restScale=photo0。
2. `side = min(w,h)·restScale`（`:532`）→ 404 / 406 / 378 / 343 / 278。
3. `drawMask` 静止位 `scale → PHOTO[style][0]`（`:880-883`），画布缩放 **`k = scale / restScale`（`:959`）** → k_rest = 留光 **.719**、银河 **1.235**、其余 1.000。
4. 画面静止尺寸 = `REST_BBOX · min(w,h) · photo0`，restScale 项**精确相消**：
   留光卡片可见宽 ≈ **130.5px（面板 31.7%）**、银河带可见宽 ≈ **295px（71.7%）**——即上游原几何，
   不是归一化带的 44%（181px）/58%（239px）。

后果：`rest pose style=1/5` 与 `Alive entry run rest=` 日志会打出 .44/.58，**与画面不一致**；
归一化实际改变的只有 layer 位图分辨率（留光 404→被 0.719 缩小、银河 278→被 1.235 放大变软）与小面板守卫阈值。
佐证：`run/alive-parity-render.py:22,32-36` 的主机三栏对比图按 `side` 直绘（k=1），所以 host 图显示的是 44%/58%——
**host 模拟图与源码帧在留光/银河两套不一致**，这既是"主机图不能当设备帧"的实例，也解释了 20261126 报告与源码算术的出入。
上机裁决量尺见 §7 验收 F。两条改法（改 `:959` 分母或改 scale 目标）属源码修改，留给主会话，本代理不动。

### 5.2 新发现：上一份报告"entry close"列的口径

`reports/alive-aod-sixstyles-20261126.md` §1 的"entry close"列（留光 530/星月 743/轻启 733/山脉 **684**/银河 **800**）
是 `CLOSE_RUN_MS`（几何轨最慢通道，AAS:185），**不是控制器实际驱动的总时长**。
`resolveCloseDuration :636-647` 再取 `max(..., MASK_MS)`：山脉 closeMs=**716.667**、银河 closeMs=**916.667**
（电影是长杆，几何早 32/117ms 收完）。`Alive entry run close=` 日志打的是后者。§6 帧序列表已按 closeMs 推导。

## 6. 触发动效帧序列（**源码推导，不是设备帧**）

推导方式：把 §3 的常量逐项复算——`PathInterpolator` 三次贝塞尔数值求解（与 Android 同式的 x 求根），
通道 `valueAt(t)`=曲线((t−delay)/duration)（AAS:293-300），`drawMask :876-948` / `drawLens :1660-1838` 的插值公式逐行照抄。
面板 412×502、aspect 1.22、EXPANDED_SCALE=2.35、锚点 .205。数值误差 <1%（贝塞尔求根 60 次二分）。

触发链（controller）：`onDozingStarted :251` → `onSettingsChanged :344` →（门控 `:362-371,380-389`）→ `reloadBitmap :403`
（worker 装壁纸＋留光卡片 `:422-431` → `OnyxAliveAodStyle.prepare :800-820`）→ `startAlivePlayback :766`：
第 0 帧 `requestAliveFrame(0)` ＋ `ValueAnimator 0→closeMs`（LINEAR，`startAliveTimeline :823-875`）→
每帧 worker `drawEntryFrame`（`:967-1010`，单帧在途）→ 末帧 `Alive entry done :863`。
**entry 动画按显示刷新（≈60Hz）驱动**；25Hz 只用于启航息屏恒动；掩码电影有自己的素材帧率（留光 120fps、其余 60fps）。
亮屏反向：`onDozingStopped :264` → `openPositionForExpansion`（中断续接，AAS:745-768）→ open 轨跑 `durationMs` → 末帧 `requestAliveExit :1077` → hide。

### 6.1 掩码五套：entry（熄屏）0/25/50/75/100% 时刻预期

列说明：`t` = 归一化时刻（ms）；`60Hz帧` ≈ 帧序号；通道 v = scale/y/blur/content/rot 的曲线进度（各自 delay/duration）；
mesh scale = 画面合成缩放（静止=photo0）；`k` = 画布缩放（=scale/restScale）；anchor = 锚点（中心 y=h(.5−anchor)）；
reveal = 1:1 壁纸混合比（LINEAR）；壁纸α/meshα = 交叉淡入的两层透明度；电影帧 = `maskFrame(endMicros−t·1000)`。

**留光（11）closeMs=530**

| 时刻 | t(ms) | 60Hz帧 | v(scale/y/blur/content/rot) | mesh scale | k | anchor | reveal | 壁纸α | meshα | 电影帧 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0% | 0 | 0 | 0/0/0/0/0 | 2.350 | 2.398 | 0.000 | 1.00 | 255 | 0 | 60(end) |
| 25% | 133 | 8 | .38/.38/.25/.25/.38 | 1.722 | 1.757 | 0.078 | 0.75 | 191 | 64 | 42 |
| 50% | 265 | 16 | .83/.83/.74/.74/.83 | 0.980 | 1.000 | 0.171 | 0.50 | 128 | 128 | 26 |
| 75% | 398 | 24 | .99/.99/1.0/1.0/.99 | 0.723 | 0.738 | 0.203 | 0.25 | 64 | 191 | 10 |
| 100% | 530 | 32 | 1/1/1/1/1 | **0.705** | 0.719 | **0.205** | 0 | 0 | **255** | 0(start) |

（rotation 0→−5°；blur 恒 0 → soft=none；content→1.0。静止画面宽 ≈130.5px，见 §5.1。）

**星月（12）closeMs=743**

| 时刻 | t(ms) | 60Hz帧 | v(scale/y/blur/content) | mesh scale | k | anchor | reveal | 壁纸α | meshα | 电影帧 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0% | 0 | 0 | 0/0/0/0 | 2.350 | 2.383 | 0.000 | 1.00 | 255 | 0 | 31(end) |
| 25% | 186 | 11 | −.00/0/.23/.23 | 2.353 | 2.386 | 0.000 | 0.75 | 191 | 64 | 20 |
| 50% | 372 | 22 | .63/.75/.67/.67 | 1.493 | 1.514 | 0.154 | 0.50 | 128 | 128 | 9 |
| 75% | 557 | 33 | .94/.98/.99/.99 | 1.063 | 1.078 | 0.202 | 0.25 | 64 | 191 | 0 |
| 100% | 743 | 45 | 1/1/1/1 | **0.986** | 1.000 | **0.205** | 0 | 0 | **255** | 0 |

（scale 曲线 (.32,−.04,.1,1.01) 有下冲：t≈180–200ms 间 scale 略高于 2.35（<0.3%），即上游"undershoot"语义；电影在 516.7ms 处已到帧 0，后 226ms 是纯几何收尾。）

**轻启（13）closeMs=733**

| 时刻 | t(ms) | 60Hz帧 | v(scale/y/blur/content) | mesh scale | k | anchor | reveal | 壁纸α | meshα | 电影帧 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0% | 0 | 0 | 0/0/0/0 | 2.350 | 2.563 | 0.000 | 1.00 | 255 | 0 | 40(end) |
| 25% | 183 | 11 | 0/0/.19/.19 | 2.350 | 2.563 | 0.000 | 0.75 | 191 | 64 | 26 |
| 50% | 366 | 22 | .50/.63/.57/.57 | 1.634 | 1.782 | 0.129 | 0.50 | 128 | 128 | 15 |
| 75% | 550 | 33 | .91/.98/.92/.92 | 1.044 | 1.139 | 0.200 | 0.25 | 64 | 191 | 4 |
| 100% | 733 | 44 | 1/1/1/1 | **0.917** | 1.000 | **0.205** | 0 | 0 | **255** | 0 |

（x/y/scale delay 200ms：前 200ms 画面只有壁纸淡出＋blur 上升，几何未动。）

**山脉（14）closeMs=716.667（几何 684）**

| 时刻 | t(ms) | 60Hz帧 | v(scale/y/blur/content) | mesh scale | k | anchor | reveal | 壁纸α | meshα | 电影帧 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0% | 0 | 0 | 0/0/0/0 | 2.350 | 2.821 | 0.000 | 1.00 | 255 | 0 | 42(end) |
| 25% | 179 | 11 | 0/0/.41/.41 | 2.350 | 2.821 | 0.000 | 0.74 | 188 | 67 | 32 |
| 50% | 358 | 22 | .33/.52/.82/.82 | 1.846 | 2.216 | 0.107 | 0.48 | 121 | 134 | 22 |
| 75% | 538 | 32 | .81/.93/.97/.97 | 1.127 | 1.353 | 0.190 | 0.21 | 55 | 200 | 11 |
| 100% | 717 | 43 | 1/1/1/1 | **0.833** | 1.000 | **0.205** | 0 | 0 | **255** | 0 |

（几何 684ms 收完、电影 716.7ms 收完：末 32ms 只是电影帧 4→0；blend 684 先行结束。）

**银河（15）closeMs=916.667（几何 800）**

| 时刻 | t(ms) | 60Hz帧 | v(scale/y/blur/content) | mesh scale | k | anchor | reveal | 壁纸α | meshα | 电影帧 |
|---|---|---|---|---|---|---|---|---|---|---|
| 0% | 0 | 0 | 0/0/0/0 | 2.350 | 3.484 | 0.000 | 1.00 | 255 | 0 | 55(end) |
| 25% | 229 | 14 | 0/0/.63/.63 | 2.350 | 3.484 | 0.000 | 0.71 | 182 | 73 | 41 |
| 50% | 458 | 28 | .73/.81/.96/.96 | 1.249 | 1.851 | 0.166 | 0.43 | 109 | 146 | 28 |
| 75% | 688 | 41 | .98/1.0/1.0/1.0 | 0.864 | 1.282 | 0.205 | 0.14 | 36 | 219 | 14 |
| 100% | 917 | 55 | 1/1/1/1 | **0.833** | **1.235** | **0.205** | 0 | 0 | **255** | 0 |

（x/y/scale delay 267ms；blend 800 结束后电影还跑 117ms；静止 k=1.235 是 §5.1 的抵消点——**画面带宽 ≈295px（71.7%），日志 rest=0.58**。）

### 6.2 启航（10）：entry + 恒动 25Hz

entry（closeMs=650，COLLAPSE (.37,.04,.04,1)、EASE (.33,0,.67,1)、BLUR (.17,0,.83,1)）：

| 时刻 | t(ms) | 60Hz帧 | 圆盘 scale | 直径(px) | anchor | 畸变 | decorα | blurF | reveal | 壁纸α |
|---|---|---|---|---|---|---|---|---|---|---|
| 0% | 0 | 0 | 1.240 | 1021.8（=整屏，被壁纸盖住直接 drawBitmap） | 0.000 | 0 | 0 | 0 | 1.00 | 255 |
| 25% | 163 | 10 | 0.839 | 691 | 0.087 | 1.4 | 0.16 | 0.21 | 0.84 | 215 |
| 50% | 325 | 20 | 0.426 | 351 | 0.176 | 4.5 | 0.50 | 0.50 | 0.50 | 128 |
| 75% | 488 | 29 | 0.315 | 260 | 0.200 | 7.6 | 0.84 | 0.79 | 0.16 | 40 |
| 100% | 650 | 39 | **0.290** | **239** | **0.205** | 9.0 | 1.0 | 1.0 | 0 | 0 |

稳定 AOD（entry done 后）：`Alive idle spin start` → Choreographer 25Hz（40ms/帧）：

| 息屏经过 | 速度系数 | 角速度 | 每帧转角(40ms) |
|---|---|---|---|
| 0–3s | 1−t/3（线性衰减） | 40 → 14°/s | 1.60 → 0.56° |
| ≥3s | **地板 .35** | **14°/s** | **0.56°** |

（`idleSpeed :2007-2015`、`advanceLens :719-721`；亮屏/换样式/新 AOD → `Alive idle spin stop :920`，无任何定时器/唤醒锁残留。）
采样预算：静止圆盘 bbox 240×240=57.6k px ≤ 预算 68,941px → **恒 1:1**；熄屏起始位姿（≈1021px 方）超过预算走粗步长，但那几帧 `reveal≥.999` 被 1:1 壁纸短路（`:1703-1710`）。

### 6.3 反向（亮屏，简述）

AOD→锁屏跑 OPEN 表（各套 durationMs=567/533/717/750/950、启航 1000ms）：
锚点 .205→0、mesh k →2.35/rest、reveal 0→1（LINEAR）、电影正放至 FRAMES−1；中断续接由 `openPositionForExpansion :745-768` 二分保证无跳变。上机判据见 §7-C。

## 7. 设备验收表（本代理不执行；留上机线。命令与判据都以源码日志为准）

前置：装好 20261126 夜间构建的 SystemUI.apk（sixstyles 报告 §5：34,994,481 B，sha256 `898b842d…d18c`）。

```
adb -s 33303023934805 shell settings put secure onyxui_alive_aod_enabled 1
adb -s 33303023934805 shell settings put secure onyx_aod_background_style 10..15 逐套；0=关
adb -s 33303023934805 logcat -s OnyxAliveAod:V OnyxAODBackgroundController:V |
  grep -E 'session style=|rest pose|Alive entry run|Alive entry done|Alive idle spin|frame avg=|exit run|below the panel'
```

### A. 六套 × 两轮熄屏（0→10..15，每套快速灭屏两轮）

| 套 | 两轮各应恰好一条 `Alive entry run style=N close=<A>ms open=<B>ms rest=<R> panel=412x502` | close/open 预期（A/B） | rest 预期（R，日志值） |
|---|---|---|---|
| 10 启航 | close=650 open=1000 | 650 / 1000 | —（lens 无 rest 项） |
| 11 留光 | close=**530** open=**567** | 530 / 567 | **0.4400**（画面实测见 F） |
| 12 星月 | close=**743** open=533 | 743 / 533 | 0.4861 |
| 13 轻启 | close=**733** open=717 | 733 / 717 | 0.4512 |
| 14 山脉 | close=**716.667**（非 684，§5.2） open=750 | 716.667 / 750 | 0.5165 |
| 15 银河 | close=**916.667**（非 800，§5.2） open=950 | 916.667 / 950 | **0.5800**（画面实测见 F） |

每轮还应有：一条 `session style=N src=WxH cover=412x502 soft=… layer=…x… out=412x502 anchor=0.205 rest=R`、
末尾 `Alive entry done style=N t=<close>ms`；**无** 第二条 entry run（无双层）、**无** `dropped stale load`。

### B. `enabled=0` 门控

`onyxui_alive_aod_enabled 0` 后任一 10..15 灭屏：**无** `Alive entry run`、纯黑 AOD；旧样式 1/2 行为不变；
`AOD background off style=N alive=0` 日志一条（controller `:367-370`）。恢复 enabled=1 不重启 SystemUI 即生效（观察者常驻，`:355-360` 注释语义）。

### C. 快速熄亮（两轮每套）

灭屏后 <closeMs 内亮屏：`Alive exit run from=<中断位置> to=<B>ms`（`from` 非零＝续接成功，无跳变帧）；
再灭屏重新走 A。快速两连不做时验证 `Alive exit dropped: a new AOD owns the run` 只在真有新 AOD 时出现。
启航额外：`Alive idle spin stop` 必须与亮屏同拍（无残留 25Hz 帧，`onAliveIdleFrame :923-938` 三重门）。

### D. 0→10 快切（开→关→开）

AOD 期间 `onyx_aod_background_style` 0→10（或 10→13）：新 run 接管、旧 session 关闭
（`dropped stale load`/`Alive frame dropped run=` 属正常交接日志）、无双层叠加、SystemUI 不重启。

### E. 帧耗时（`frame avg=`，每 10 帧一条，AAS:703）

掩码五套 collapse 期：显著 < 40ms（目标个位数）；星月/轻启/山脉/银河后半段 blurF=1 时应明显回落（锐利遍被 `:888-895` 跳过）。
启航 AOD 恒动期：25Hz 预算 40ms，静止圆盘 1:1（host 基准 ≈1.7ms/帧，四倍慢 SoC 假设下 ≈6.6ms）。

### F. 尺寸链与静止画面量尺（裁决 §5.1/§5.2）

1. `session` 行全链：`src=`（壁纸服务给的原图）≥412x502 → **不出现** `wallpaper … below the panel` 警告（出现即源图偏小，是壁纸侧问题）；
   `cover=412x502`；`soft=` 留光 none、星月/启航 225x274@1.833、其余 49x60@8.333；`layer=404/406/378/343/278`；`out=412x502`；`anchor≈0.205`。
2. **量尺判据（截图上直接量，裁决 §5.1）**：留光静止卡片宽 —— 若 ≈130px（面板 31.7%）→ 归一化确被抵消（源码算术成立）；
   若 ≈181px（44%）→ host 渲染器那套公式成立、源码 `:959` 需要主会话处理。银河静止带全宽 —— ≈295px（71.7%）vs ≈239px（58%）同判。
3. `rest pose style=1`/`style=5` 两条日志应出现（归一化带在 412x502 上被走到）；`rest=` 应为 0.44/0.58——但注意它与画面尺寸的关系受 §5.1 裁决影响。

## 8. 文件:行索引

| 文件 | 内容 | 行 |
|---|---|---|
| `frameworks/base/packages/SystemUI/src/com/android/systemui/statusbar/phone/OnyxAliveAodStyle.java`（2034 行；sixstyles 记录 sha256 `b770d985…f011`，本报告只读未动） | TAG/样式 id | 74, 76-82 |
| 同上 | `AOD_ANCHOR_Y=.205`（含上游依据注释） | 108 |
| 同上 | `LENS_PIVOT_FRAC=200/2400` | 124 |
| 同上 | `PAPER_COLOR=0xff264552` | 130 |
| 同上 | `PHOTO`（五套 photo 参数） | 138-146 |
| 同上 | `MASK_MS`/`FRAMES`/`MASK_FPS` | 148, 151, 159 |
| 同上 | `BLEND_OPEN_MS`/`BLEND_CLOSE_MS`/`CLOSE_RUN_MS` | 175, 176, 185 |
| 同上 | `TOP_IN_SQUARE`/`REST_BBOX_W`/`REST_BBOX_H` | 188-199, 201, 202 |
| 同上 | `REST_MIN/MAX_FRACTION=.44/.58`、`SQUARE_PANEL_ASPECT=1.4` | 213-215 |
| 同上 | 启航 LENS_*（radius/distortion/blur/spin/window/floor/budget×2/transition/close） | 229-264 |
| 同上 | `EXPANDED_SCALE=2.35` | 264 |
| 同上 | OPEN/CLOSE 时间轨填充 | 337-414 |
| 同上 | Session 构造（shrink 只封 1080、card、restScale/side、guard、session/rest 日志） | 497-580 |
| 同上 | `normalizeRestScale`（`>=` 条件＋rest pose 日志） | 590-615 |
| 同上 | `resolveDuration`/`resolveCloseDuration`（closeMs 口径） | 618-647 |
| 同上 | `advanceLens`/`expansionAt`/`openPositionForExpansion` | 716-721, 726-744, 747-768 |
| 同上 | `draw`＋`frame avg=` 日志 | 693-706 |
| 同上 | `drawMask`（scale/anchor/movie/reveal/meshα/k） | 876-970 |
| 同上 | `drawPhoto`（采样窗公式） | 988-1014 |
| 同上 | `KEYS_MOON`/`KEYS_DOOR`/渐变表/银河带常量 | 1051, 1061, 1069-1086 |
| 同上 | `class Mask`（预建全部 Paint/滤镜/渐变；`bakeStars` 固定种子） | 1102-1175, 1124-1143 |
| 同上 | 五套形状：留光/星月/轻启/山脉/银河 | 1240-1300, 1323-1371, 1378-1459, 1460-1539, 1542-1589 |
| 同上 | `maskFrame`（=PhotoStyle.index） | 1599-1612 |
| 同上 | `drawLens`（entry/open 曲线、reveal 短路、预算步长、decor ramp、pivot 用点） | 1660-1838, 1670-1710, 1721-1736, 1757-1816, 1758 |
| 同上 | `expandedScale`（1.30/1.24） | 1840-1842 |
| 同上 | `cover/soften/gaussian`（sigma 12） | 1894-1995 |
| 同上 | `keepsMoving`/`idleSpeed`/`IDLE_FRAME_MS=40` | 1997-2017 |
| `…/statusbar/phone/OnyxAODBackgroundController.java`（1226 行） | `STYLE_OFF/FIRST/LAST`、frame-pair 键 | 68, 72-73, 86-87 |
| 同上 | 常量（loop/guard/exit fallback、BURN_IN_ZOOM=1.04） | 117-118, 163-165, 92 |
| 同上 | `mAliveEnabled` 读取 | 337-340 |
| 同上 | `onDozingStarted/Stopped`、burn-in arm | 251-317 |
| 同上 | `aliveLayerWanted` 门控 | 380-389 |
| 同上 | `reloadBitmap`（session prepare＋card 装载） | 403-460, 659-694 |
| 同上 | `startAlivePlayback`/`startAliveTimeline`（entry run 日志 815） | 766-875 |
| 同上 | idle 25Hz 驱动与三重门 | 898-958 |
| 同上 | `requestAliveFrame`/`onAliveFramePosted`/exit | 967-1120 |
| 同上 | `stopAlivePlayback` | 1123-1135 |
| `…/doze/OnyxAliveAod.java`（465 行） | `SETTING_ENABLED=onyxui_alive_aod_enabled` | 56-80 |
| 同上 | 旧模糊层 BLUR_SRC_MAX=320/BLUR_RADIUS=18（style 0 且 enabled=1 才出现，未动） | 87-89, 369-373 |
| `…/onyx/OnyxAodTransition.java`（54 行） | `onyxui_aod_transition` 锁屏↔AOD 过渡开关（与时钟动画相关，与 Alive 层无冲突） | 33-52 |
| `…/doze/OnyxAod.java`（177 行） | `onyxui_aod_timeout_ms`（默认 10s）、`onyxui_raise_to_ambient` | 35-41 |
| `…/statusbar/phone/OnyxAODBackgroundProvider.java`（75 行） | 自定义 AOD 图 content provider | 12-24 |
| 上游参照 `_raw` | `PhotoStyle.java:22,28-32,60-77`；`FrameMotion.java:22,38,53-54`；`SceneMotion.java:38,55,79-80,175-183`；`AodRegion.java:21-22`；`RenderLoop.java:109-110`；`native/math.rs:7-8` | — |
| 佐证（主机模拟，**非设备帧**） | `run/alive-parity-1..5-*.png`（k=1 直绘）、`run/alive-aod-fix-20261126/offset-*.png`、`LensBench.java` | §5.1/§6.2 引用 |

## 9. 未做与边界声明

- 只读：未改任何源码/资源，未 build、未 adb、未上机、未提交。
- §6 全部数字为**源码常量推导**（贝塞尔数值求解），**不是设备帧**；§7 的 F-2 量尺是唯一能把 §5.1 争点一锤定音的设备侧动作。
- `run/alive-parity-*.png`、`offset-*.png` 均为主机模拟图，本报告只作佐证引用，不冒充设备截图；且 §5.1 指出其中留光/银河两栏与源码帧公式不一致。
- 两处源码修改建议（`:959` 分母、启航 reveal 曲线）只登记不执行，留主会话拆线。
