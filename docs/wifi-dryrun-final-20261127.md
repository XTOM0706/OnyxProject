# WiFi overlay 一键应用/回滚 dry-run（2026-11-27）
- 脚本：`~/onyx/tools/onyx-wifi-overlay-apply.sh`、`onyx-wifi-overlay-rollback.sh`；patch `~/onyx/patches/wifi-overlay-74b0789e.patch`（sha `ff5e10b4…7e83`）。
- 语法/补丁：`bash -n` 双通过；`git apply --check` 在 detached worktree @`797f4e0c` 通过，apply 后 4 文件与 `74b0789e` 逐字节一致。
- dry-run：stub-adb 假设备 6 项冒烟通过（负路径、全流程、rollback 自动定位、`--no-reboot`、crash 注入、失败打印回滚），详见 `wifi-overlay-apply-script-20261127.md` §5；**未在真机 dry-run/未刷机**。
- 设备回来用法：确认 adb 在线 → 备份三件套 → `bash onyx-wifi-overlay-apply.sh`（可选 `--framework-jar/--systemui/--settings`）→ 重启 → 查 boot/pid/crash；失败按脚本打印的 rollback 命令恢复，不自动二次写。
- 结论：脚本机制 host 级通过；真机切换/重启/三路 logcat 仍未验。
