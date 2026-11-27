# QS View 批次 1–7 最终对照表（2026-11-27）

## 结论
- 已提交：`frameworks/base b903b336`（批1–2）、`930f2bbb`（批3–7）；合计 125 个文件、+14,617/−3,572。
- 终包：`reports/qs-view-batch3-7-20261127/SystemUI-batch3-7.apk`，39,733,839 B，sha256 `57f374958f851c9ee16b6f7779ff0c80b4bd8135fc2eb9698bb1241c00addb03`。
- 校验：`qs-field-verify` = field-level ABI consistent；`qs-host-verify` = host path complete；`qs-host-order-verify` = INITIALIZED-only restore 正确。
- 插件 ABI：`plugins.qs.QS.VERSION=10`、`QSTile.VERSION=1`、`QSTileView.VERSION=2`，`plugin/src` 零改动。

## 闭包统计（`qs-view-port-map-20261126.md` 66 行）
| 动作 | 数量 |
|---|---:|
| COPY | 38 |
| PORT | 21 |
| BLOCKED | 4 |
| DO NOT TOUCH | 3 |

## 批次
| 批次 | 内容 | 结果 |
|---|---|---|
| 1 | 10 个零 ABI View 文件，body 逐字节 A15 r36 + provenance | 1 次构建 0 error |
| 2 | 17 COPY + 2 PORT + 16 支撑下沉（R/Flags/UserTracker/settings/tracing/QSScope/proto/coroutines） | 6 轮 55→0 |
| 3–7 | 互锁闭包；aapt2/kapt/kotlinc/javac 逐层收敛 | r5 全绿，10→1→4→0 |

## 主要上游 → 本地 → 改动
| 上游（A15 r36） | 本地 | 批次 | 改动 |
|---|---|---|---|
| `qs/QSPanel.java` | `src/com/android/systemui/qs/QSPanel.java` | 3–7 | COPY + A11 `@Inject` 构造器并委托 A15 构造器；去掉 `QSCarrierGroupController.Builder` 参数 |
| `qs/QSPanelController.java` / `Base` | 同路径 | 3–7 | COPY；A11 `QSPanel$QSTileLayout`/`TileRecord` 接缝 |
| `qs/QSFragment.java` | 同路径 | 3–7 | COPY；保留 A11 入口 |
| `qs/QSContainerImpl.java` / `Controller` | 同路径 | 3–7 | COPY；A11 View 形态 |
| `qs/PagedTileLayout.java` / `TileLayout.java` | 同路径 | 3–7 | COPY；`SideLabelTileLayout` 入包 |
| `qs/QSFooter.java` / `QSFooterView.java` | 同路径 | 3–7 | COPY + 4 个 A11 default 方法 |
| `qs/QSAnimator.java` | 同路径 | 3–7 | COPY；退役后回退路径无展开动画（登记） |
| `qs/QuickQSPanel.java` / `QuickQSPanelController.java` | 同路径 | 3–7 | COPY |
| `qs/tileimpl/QSTileViewImpl.kt` / `QSIconViewImpl.java` | 同路径 | 3–7 | COPY；`QSTileViewImplKt` 支撑 |
| `qs/PageIndicator.java` | 同路径 | 3–7 | COPY + A11 兼容重载 |
| `qs/SubtitleArrayMapping.kt` | 同路径 | 3–7 | COPY；`tile_states_*` 资源补齐 |
| `qs/QSCustomizer` / `QSSecurityFooter` | 同路径 | 3–7 | COPY/PORT；A11 签名适配 |
| `plugin/qs/QS.java` / `QSTile.java` | 本地 A11 | 不动 | 保 VERSION 10/1；不做 10↔16 桥 |

## 还缺/阻塞
1. `QSTileImpl` A15 完整版未替换：为保 54 个 A11 tile，保留 A11 实现，`QSTileViewImpl` 适配渲染；批 8 再决定。
2. `QSFactoryImpl`、`customize`、`haptics` 等 A12+/A13+ 接缝未全搬；会影响自定义/触感，不影响当前编译。
3. `ReduceBrightColorsControllerImpl` 依赖 A13 平台 API，标 BLOCKED，未写假。
4. R8 无根收缩：A15 控制器族 18 类在 core 但未进 dex；接上消费者后自动出现，当前不冒充“已生效”。
5. `qs_tile_ripple_color` 上游真值未拿到，当前就地 `#30ffffff`，待 vendor overlay 真值。
6. 未上机：所有运行时 QS 展开/滑动/亮度/音量未验。

## 一句话
七批 View 源码已按 A15 r36 整份搬入并编译成包，A11 插件 ABI 保持 10；剩余是批 8 接缝、4 个 BLOCKED 和上机验证，不是“只出 jar”。
