# OnyxBuild 一页摘要（2026-11-27）

## 定位
OnyxBuild 不是构建系统、不是增量镜像工具，也不产出 system.img。它是在 **ninja 与编译器之间**加的一层“领票 shim + AF_UNIX daemon”：按内存预算决定 cc/javac 谁先跑，记录 per-edge RSS/耗时，必要时冻结；不 fork soong、不改编译规则语义。文档：`~/onyx/research/03-onyxbuild/`（README + docs/01–06 + proto）。注意 README 里的路径 `research/onyxbuild` 不存在，实际是 `research/03-onyxbuild`。

## 入口命令（原型）
```bash
R=~/onyx/research/03-onyxbuild
bash $R/proto/ctl.sh start
python3 $R/proto/onyxbuildd.py status
python3 $R/proto/onyxbuildd.py shadow|busy|frozen|off
bash $R/proto/bench.sh mem direct|sched
bash $R/proto/ctl.sh stop
```
真实接入（M1 影子，**从未在真实构建执行**）：
```bash
export CC_WRAPPER=$R/proto/onyx-cc
export ONYXBUILD_CHAIN=/usr/sbin/ccache   # 不设就丢 ccache
export ALTERNATE_JAVAC=$R/proto/onyx-javac
python3 $R/proto/onyxbuildd.py shadow
```
当前实查：`CC_WRAPPER`/`ALTERNATE_JAVAC` 未设置，daemon 未运行，socket 不存在，构建脚本未接入。

## 能加速什么
- 降低构建期峰值内存/swap/PSI，避免 OOM，让桌面在编译时仍可交互（原型合成任务峰值 2.9GB→0.55GB，代价是 wall 变长）。
- 给 ld/kotlinc/d8 之外的 cc+javac 边（按边数 93%）建立内存账本，为后续按内存调度提供数据。
- **不保证缩短 clean build wall**；ccache 命中快车道仍是设计项，未实现。

## 边界/代价
- 只覆盖 `cc` + `javac`；`ld`（22,051 边）、`kotlinc`（107）、`d8`（1,822）无钩子或未接。
- Python 原型 shim 21.1ms/次；313,666 条 cc 边约 +1.84 CPU 小时（约 11%），小 TU 吞吐实测 2.88× 慢；native ~1ms 尚未实现。
- 一开 `CC_WRAPPER` 就改命令行哈希：cc 边全失效重编，并触发一次 `out/soong/build.ninja` 重生成（实测 2151s/36min）。不能来回切。
- M1/M2/M3 判据都还没在真实构建跑过；当前只有无害压测、只读观测和最小 ninja 正确性验证。
- 不产出镜像、不处理 /data、不做 OTA；刷机/分区仍走既有 system.img 路径。

## 对 x86_64 试编的结论
**不建议第一轮 x86 试编接入 OnyxBuild。** 理由：
1. 首次 x86 是 clean build，本来就要全量 cc；此时再引入 wrapper 只会多一次 36min 图重生成 + 全量重编，收益是 0。
2. 原型 Python 开销 11%，x86 试编首要目标是尽快看到模拟器界面，不是内存调度实验。
3. OnyxBuild 不覆盖链接/kotlinc，模拟器首启最痛的依赖与 HAL 不在它的账本里。
4. 它不能替代任何镜像/产品配置工作；x86 产品可用性、HAL、kernel/GSI 仍要单独解决。

建议：x86 首轮用普通 Soong，限制 `-j`/加内存 cgroup 保护；等 x86 能启动后，再在 **arm64 增量构建**上跑 OnyxBuild shadow 做 RSS 账本。若以后要用于 x86，先做 native shim、修路径、过 M1 的 C1/C2/C3，再谈 M2。

## 缓存实测（当前树）
- `out/target/product/` 只有 `generic_arm64_ab`、`w527_arm64_ab`，尚无 x86 产品产物。
- Soong 中间产物在全局 `out/soong/.intermediates`，按模块变体分目录（如 `SystemUI-core/android_common`）；不能简单说“跨产品全不共享”，但 app/资源/板级变体不同，跨产品不能假定复用；需以实际模块变体为准。
- ccache 当前：Cacheable 81，Hits 3（3.70%），Misses 78（96.30%），缓存 0.0/30GB。ccache 只对 C/C++ 且编译器/目标架构不同基本不命中；x86 与 arm64 不可复用。x86 实际耗时/命中率本轮未跑，不能编造。


## 本地检索结果（2026-11-27，仅本地）
- `research/03-onyxbuild/` 所有文件 mtime 仍是 **2026-11-17 08:45–09:03**；`proto/onyxbuildd.py`、`proto/onyx-cc`、`proto/ctl.sh` 没有更新版本。
- `~/.cache/onyxbuild/` 只有 11-17 的 `estimates.json`、`audit.jsonl`、`daemon.pid`；`~/.onyx-build-env.sh` 只设 ccache/JAVAC_HEAP_SIZE，未设 `CC_WRAPPER`/`ONYXBUILD_CHAIN`。
- `~/onyx/tools/build-fast.sh`、`build-settings-*.sh` 仍是普通 `ccache` + `m`，未接 OnyxBuild。
- 本地 git 记录：`frameworks/base`（HEAD `603f33f3`）、`vendor/lineage`、`build/make`、`packages/apps/OnyxSota`、`packages/apps/Settings` 均无 `onyxbuild` 相关 commit；`~/onyx/OnyxProject` 本地仓也无相关 commit。
- 本地 `research`/`reports` 只有 11-17 的原型文档与 11-22 的只读取证；没有发现“新实现/新入口/修 bug 提交”。
- 结论：本地证据不足，无法确认“已改过的新 onyxbuild”。缺的是**新实现的路径或本地 commit**；在拿到之前，本摘要只代表 11-17 原型，x86 首轮仍不接 OnyxBuild。按约束，不去远端查找。
