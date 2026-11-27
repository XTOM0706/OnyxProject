# system.img 性能项校验清单（只做清单，不打包）
- 校验文件：`/media/xtom0706/LINUXDATA/onyxui/tools/onyx-perf-checklist.tsv`，22 行：13 个 payload 文件 + 5 个 build.prop 键 + 4 个 sepolicy 域（onyx_perfd/onyx_zram/onyx_hall/onyx_fp）。
- 与 `tools/pack-system-img.sh` 内 `PERF_CHECKLIST`/`PERF_PROPS_REQUIRED`/`PERF_POLICY_DOMAINS` 同源；脚本生产路径仍强制门禁，缺项 exit 1，`--skip-perf-check` 仅诊断且标 `SKIPPED`。
- 当前 out/system 缺 11 个 payload、build.prop、etc/selinux；因此 **未生成生产镜像**；诊断镜像 743.3 MiB / sha `912d435e…cd4c` 已标“不可发布”。
- 结论：清单已独立落盘，打包前可直接比对；真正出镜像仍需完整安装/编译填充 out/system。
