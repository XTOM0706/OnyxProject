# Edge recent / Flyme / 大栏动画 APK 静态核验（2026-11-27）
- 对象：`out/target/product/w527_arm64_ab/system/system_ext/priv-app/SystemUI/SystemUI.apk`，39,741,323 B，sha256 `c77043a746439c9a75709ed411915113dae12acc80e98a7b2f99c3c393e66993`。
- 命中符号：`recentState=`、`recentSrc=`、`recentStateView`、`bar=`、`mPanelDirty`、`markedIcon`、`beginFlymeDrag`/`onFlymeMove`/`onFlymeRelease`/`onFlymeCancel`、`mFlymeTracking`。说明 recent 状态与 Flyme 色条/大栏动画代码已进包。
- Settings APK 命中：`Flyme mode`、`original round arrow`、`A15 round arrow`、`Flyme mode: hold to open, slide to pick`；两档指示器 + 两档交互文案已进资源。
- QS 宿主静态校验：`qs-host-verify` / `qs-host-order-verify` 仍通过；插件 ABI 未变。
- 未上机：无 USB 设备；截图/录屏、Flyme 四节点、大栏打开/收起四帧均待设备。
