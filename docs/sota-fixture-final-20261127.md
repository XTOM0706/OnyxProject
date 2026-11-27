# SOTA 本地 fixture 三链路最终验证（2026-11-27）
- 来源：`packages/apps/OnyxSota`，HEAD 含 `92b7dfc`、`aeb5e20`、`6b3fd39`；fixture `tools/hosttest/fixture/release-links.json`。
- 命令：`cd packages/apps/OnyxSota && bash tools/hosttest/run.sh`。
- 结果：**214 passed / 0 failed，exit=0**；日志 `/tmp/sota-final-hosttest.log`、仓库内 `tools/hosttest/hosttest-20261127.log`/`-bareurl.log`。
- 清单加载：`[5.5]` 直连 loopback fixture 拉取+解析通过；`ManifestPhase` 代码审读 + 真机 UNCONFIGURED 已验，host 状态机未做执行级断言。
- Markdown 链接：官网链接/徽章/显式括号链接/表格/代码块/图片全过，无 `](` 残留；真机跳转未验。
- 裸 URL 尾括号：`[4.6]` 13 条断言通过，配对括号保留、多余 `)` 归正文、显式链接不变。
- 结论：三条 host 级全过；**本地 fixture，不是线上**；真机链接跳转/状态卡显示仍未验。
