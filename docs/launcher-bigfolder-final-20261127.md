# Launcher 大文件夹最终说明（2026-11-27）
- 布局纯函数：`packages/apps/Launcher3/src/com/android/launcher3/folder/FolderSpanLayout.java`；外露=总格数−1，汇聚最后一格；1×3 竖排、3×1 横排、2×3 长轴列主序；上限取 Workspace 网格。
- 拖拽吸附：`FolderResizeMath.java` + `FolderResizeFrame.java` + `CellLayout.commitTempPlacement` + `ModelWriter.modifyFolderInDatabase`；L2b `8080f38`。
- 动画常量：`FolderSpanAnimation.java`，六场景（预览/回弹/开/收/气泡出现/消失）；Dock 另用 `onyx_dock_emphasized_*`。
- Host 测试：八跨度矩阵 + 拖拽序列 **213/213 通过**，脚本/命令见 `launcher-bigfolder-l2c-20261127.md` §7。
- 构建：`Launcher3QuickStep` exit=0，9,722,667 B，sha `eee2b4868b544af47b8a7b72d6b7634baecc914332363a9aa81f6485b6ddc61b`；Dock/L2b/L2c 符号全在。
- 未上机：四尺寸截图、拖拽两帧、开合过渡、排序对比待设备；`TODO(device)` 已在代码/报告。
