# 刷机/品牌脚本检查（2026-11-27，未执行刷机）

## 来源与本地落点
| 项 | 来源/路径 | 证据 |
|---|---|---|
| 维护者脚本 | Codeberg `OnyxUI/android_vendor_lineage` commit `aa4f5fdee51244e9e009d3c9c7786d3fa87633a3` 的 `build/tools/set_onyx_maintainer.sh` | 与本地同路径文件 sha256 完全一致 `88c364c7…e048` |
| 版本脚本 | 同上 `build/tools/onyx_detailed_version.sh` | 与本地同路径 sha256 一致 `e637c200…ce69` |
| 刷机脚本 | 本地 `flash-onyxui.sh`（sha256 `28153a18…dd42`）；OnyxUI org 公开仓库未找到同名上游文件 | 已复制到 `vendor/lineage/build/tools/flash-onyxui.sh` 与 `~/onyx/tools/flash-onyxui.sh`；**不冒充上游** |

## 只读检查结论
### `set_onyx_maintainer.sh`
- 写 `vendor/lineage/config/onyx_maintainer.mk`；无参数/`-`/`none` 清空。
- 拒绝 `= # $ :` 和换行；空格转 NBSP，避免 `ADDITIONAL_BUILD_PROPERTIES` 被拆 token。
- 官方构建的加粗/Onyx 标记由平台证书判定，不由该字符串判定。

### `onyx_detailed_version.sh`
- 生成 `V1.<month-from-2026>.<day>.<daily-count><channel>`；默认 peek，`bump` 才递增。
- 日计数在 `$OUT_DIR/.onyxui_daily_builds`；跨日/clean 重置。
- **它不改品牌名**；品牌名在 `config/common.mk` 的 `ONYXUI_VERSION`。
- `ONYXUI_VERSION` 被拼进 `LINEAGE_VERSION`/`LINEAGE_DISPLAY_VERSION`/`ro.onyxui.version.name`；值必须无空格。

### `flash-onyxui.sh`
- 环境：Linux + `spd_dump` + `splloader.img` + `fdl/fdl1-sign.bin`、`fdl/fdl2-sign.bin`；设备手动进 1782:4d00 下载模式。
- 危险步骤：
  - `w splloader`：写引导加载器；
  - `e userdata`：**擦除用户数据**；
  - `w system <img>`：写 system；
  - `reset`：复位。
- 没有 `dd` 到 boot/vbmeta；没有格式化其它分区；仅 system + splloader + userdata。
- 强制要求：先备份原厂/可用镜像；确认镜像属于 W527，不能用 W377E；不要在设备未进下载模式时跑；不要拿 GSI `vbmeta.img` 乱刷（本脚本不写 vbmeta）。
- 本机路径写死 `/media/xtom0706/LINUXDATA/tools/w527`；换机需改路径或从该目录运行。

## 品牌值（已写入，未编译）
- `ONYXUI_MAINTAINER := 茶汤чай²`（`config/onyx_maintainer.mk`）。
- `ONYXUI_VERSION := 秋茶чай.осень`（`config/common.mk`）；无空格，符合 `ADDITIONAL_BUILD_PROPERTIES` 单 token 约束。
- Settings 95 个 `onyxui_version_name` 资源统一为 `秋茶чай.осень`，避免关于页回退到旧 `o1 Kira/o1 秋茶`。
- 未改 `onyx_detailed_version.sh` 的版本算法；`V1.x.x.xx` 仍由它生成。

## 执行状态
- **未执行刷机脚本、未连设备、未跑 spd_dump**。等管理员确认设备在线并明确授权后再按脚本执行。
- 未编译；品牌值只做字符串/格式检查。
