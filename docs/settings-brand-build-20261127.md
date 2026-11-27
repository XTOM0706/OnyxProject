# Settings 品牌值单目标构建验证报告（秋茶чай.осень）

- 日期：2026-11-27
- 范围：`packages/apps/Settings`（独立 git 仓库，HEAD=`56b77d8`，为 `6285e32` + 中途
  `dec5645`/`56b77d8` 正逆抵消，**净效果 = 6285e32**）；品牌值另涉
  `vendor/lineage`（HEAD=`4801ac7`，`7169026`/`4801ac7` 正逆抵消，**净效果 = 59ebc12**）。
  两仓库 `git status --short` 均为空（clean）。
- 结论：**单目标构建通过（exit=0，首次尝试，无任何编译错误）；APK 内
  `onyxui_version_name` 全部 89 个资源配置均为 `秋茶чай.осень`，0 例外；
  全资源表无 `o1 Kira`/`o1 秋茶` 残留。out/system 未安装 build.prop，未伪造。未上机。**

## 1. 目标与命令

单目标、经 flock 排队（未绕过）：

```
cd /media/xtom0706/LINUXDATA/onyxui && \
flock -w 7200 /home/xtom0706/onyx/run/onyx-build.lock \
  bash /home/xtom0706/onyx/tools/build-fast.sh Settings
```

- 产品：`lineage_w527_arm64_ab-userdebug`（脚本内 lunch，环境未改动）
- 源码侧待验值：
  - `vendor/lineage/config/onyx_maintainer.mk`：`ONYXUI_MAINTAINER := 茶汤чай²`
  - `vendor/lineage/config/common.mk:260`：`ONYXUI_VERSION := 秋茶чай.осень`
  - `packages/apps/Settings/res/values*/cm_strings.xml`：95 个文件
    `onyxui_version_name` 全部为 `秋茶чай.осень`（`sort | uniq -c` 实测 95 行同值）

## 2. 时间线与 exit

| 时间（+0800） | 事件 |
|---|---|
| 08:35–11:52 | QS 代理的 SystemUI 多次构建占用构建区（`buildf.log`） |
| ~11:55 | SystemUI 最后一次尝试（11:52:39 入锁）以 exit=1 让出 |
| 11:56:09 | 本任务获得锁：`=== build-fast: Settings (attempt 1)` |
| 11:56:09→12:19:19 | ninja 779/779 步（含 signapk、dexpreopt），耗时 23:10 |
| 12:19:19 | `#### build completed successfully (23:10 (mm:ss)) ####`，**exit=0**（包装层 `FAST_EXIT=0`） |

- **首错：无**。attempt 1 一次通过，`buildf.log` 无本条目的 soong 锁冲突/重试记录。
- 12:20:15 起 QS 代理的 SystemUI 构建再次启动，与本任务无关，未受影响。

## 3. APK 产物

| 项 | 值 |
|---|---|
| 路径 | `out/target/product/w527_arm64_ab/system/system_ext/priv-app/Settings/Settings.apk`（注意是 `system/system_ext`，非顶层 `system_ext/`，后者为空） |
| 大小 | 74,128,769 字节（≈70.71 MiB） |
| sha256 | `a54f2447b83537c445a354ad37a3df44f19588c1d567bbb3f3ce368ddf11dd8c` |
| mtime | 2026-11-27 04:19:16 UTC（12:19:16 +0800） |
| 同目录副产物 | `oat/arm64/Settings.vdex`、`oat/arm64/Settings.odex`（dexpreopt 已生成） |
| badging | `com.android.settings` versionCode=30 versionName='11' |

## 4. 资源值证据（aapt2，树内 `out/host/linux-x86/bin/aapt2`）

`aapt2 dump resources`：

```
resource 0x7f12138f string/onyxui_version_name
  ()  "秋茶чай.осень"          ← 默认
  (zh-rCN) "秋茶чай.осень"
  (zh-rTW) "秋茶чай.осень"
  (ru)     "秋茶чай.осень"
  … 共 89 个配置，逐条解析：all_match=89 / bad=0
```

- **89 个配置全部为 `秋茶чай.осень`，0 个例外**（含默认与 zh-rCN，脚本逐行校验）。
- **95→89 对账**（源码 95 个 values 目录 vs APK 89 个配置）：
  - 缺席的 8 个 locale：`fur-rIT`、`fy-rNL`、`kab-rDZ`、`ku`、`lb`、`lu`、`sc-rIT`、`ug`。
    它们在**整张资源表（695,009 行、全部资源）中出现 0 次**——即 Settings 的 arsc 从来
    就不含这 8 个 locale，原因是产品 locale 集
    `build/target/product/languages_default.mk`（`PRODUCT_LOCALES`）不含它们。**属既有
    locale 过滤，与本次品牌改动无关**；这 8 个源文件同样已改为新值，一旦进入 locale 集即生效。
  - 多出的 2 个：`ar-rXB`、`en-rXA`（对应 PRODUCT_LOCALES 的 ar_XB/en_XA 伪本地化，
    userdebug 特性），值同样为新值。
- **旧值残留：0**。
  - 全资源表 grep `o1 Kira` / `o1 秋茶`：0 命中；`秋茶чай.осень` 出现 89 次（恰为
    该资源的 89 个配置，无其他资源携带）。
  - `classes.dex`/`classes2.dex` strings：0 命中；`resources.arsc` strings 仅命中资源名
    `onyxui_version_name`（资源值以非 ASCII 存储不显现，以 aapt2 dump 为权威证据）。
  - 源码 `res/values/cm_strings.xml` 第 201–202 行的 XML **注释**含
    `o1 Kira → o1 Kira 闪耀` 字样——注释不参与编译，上述全表 0 命中已证实其未进产物。

## 5. build.prop 状态（未伪造）

`out/target/product/w527_arm64_ab/system/` 下无 `build.prop`（仅 `bin/etc/framework/lib/`
`lib64/product/system_ext`）；`obj/ETC` 下亦无 `build.prop` 中间产物。

> **out/system 未安装 build.prop，需完整安装后验**
> `ro.onyxui.maintainer`（vendor 提交 59ebc12 置为 `茶汤чай²`）与
> `ro.onyxui.version.name`（置为 `秋茶чай.осень`）本轮**未经产物验证**——单目标 Settings
> 构建不生成/不安装 build.prop，不得以源码 makefile 内容冒充产物证据。

## 6. 边界遵守

- 未提交 git（仅新增本报告文件）；未改任何源码；未上机/未装设备；未跑全量、未跑
  systemimage；未做全树 grep（locale 对账仅限 Settings res 与 `languages_default.mk`）。

## 7. 遗留与建议

- 若需闭环 `ro.onyxui.*`：完整安装（或单独跑生成 build.prop 的目标）后
  `grep ro.onyxui out/target/product/w527_arm64_ab/system/build.prop`。
- 本 APK 尚未上机，`秋茶чай.осень` 的界面显示效果（字体回退对中西里尔混排的渲染）
  未做真机确认，上机代理可视需要跟进。
