# 项目成果索引

每位成果负责人维护自己的条目，协调记录维护人检查索引一致性。元信息与批准规则见根 [项目运行协议](../../../PROJECT_PROTOCOL.md)。

后续章节写作、修订和复核可结合[体例约定 A-004](A-004-体例约定草案.md)及[第 4 章人工校审与后续写作参考](work-records/t016-chapter4-manual-review-style.md)，对照本轮已经明确的读者偏好和具体改法。

当前交付主线为书稿 `book-yocto/main@1e9d98d4617f049470cc5fb6b22659588639f822` 和工程 `meta-tiger/main@75875ec9c4c9cbfc49f56f5e831e543aa27a479f`，与 [WORKSPACE](../WORKSPACE.yaml) 一致。以下阶段报告、蓝图和交接保留当时状态及旧提交作为历史依据，当前交付版本以此处和工作区声明为准。

| 成果 ID | 名称与正文链接 | 负责人 | 关联任务 | 版本 | 状态 | 批准决定 |
|---|---|---|---|---|---|---|
| A-001 | [书稿现状评估](A-001-书稿现状评估.md) | writer | T-001 | 0.1 | draft | 尚无 |
| A-002 | [书稿打磨计划](A-002-book-polishing-plan.md) | project-manager | T-002、T-016、T-017、T-019 | 0.17 | draft | §5.4 同步第 6 章 QEMU 与 TF-A 的补丁解读顺序。逐章写法见 D-018 |
| A-003 | [知识点校验清单](A-003-知识点校验清单.md) | writer | T-003 | 0.1 | draft | 尚无 |
| A-004 | [体例约定](A-004-体例约定草案.md) | writer | T-005、T-013 | 0.5 | approved | v0.5 于 2026-09-27 经用户明确批准（“批准 A-004 v0.5”）；新增硬件型号、粗体/反引号边界及等宽文本规则正式生效 |
| A-005 | [tiger 平台设计说明](A-005-tiger-platform-design.md) | architect | T-016；跨章影响供 T-017 使用 | 0.2 | approved | [D-014](../DECISIONS.md)（confirmed）；2026-10-11 用户明确“批准 v0.2”，固定获批提交 `08bdf9c08d6d8cbd8836df3771ffd28231470059`、原 blob `26c5fdca1103f37ac3e752208c429231b8191eee`；QEMU `5287e43`、Yocto `b3fbff3` 均 pass。本次仅元信息回写，技术正文不变；后续候选与未验证边界保留，实现/运行未执行 |
| A-006 | [chapter 4 章节蓝图](A-006-chapter4-blueprint.md) | writer | T-016 章节蓝图阶段；跨章影响供 T-017 使用 | 0.1 | draft | 2026-10-14 用户通读后同意继续工程实施，project-manager 已核对交接，来源见 [T-016](../TASKS.md)；本条记录实施授权，当前 draft 保留。输入为 A-005 v0.2 approved / D-014。九节教学、最少 devtool 到干净重构建/runqemu 主线、QEMU/Yocto 工程资产分工、E-01～E-10 证据及验收映射；工程实现、运行与章节定稿尚未完成 |

## 工作记录与核验证据（非独立成果）

- [目录说明](work-records/README.md)
- [T-006 E-1～E-3 修订脚本](work-records/t006-e123-fix.py)
- [T-006 统一修订脚本](work-records/t006-unified-revision.py)
- [T-008 chapter 1 环境核验记录](work-records/t008-chapter1-env-check.md)
- [T-009 chapter 1 构建与启动核验记录](work-records/t009-chapter1-build-check.md)
- [T-012 chapter 2 核验记录](work-records/t012-chapter2-env-check.md)
- [T-015 chapter 3 核验记录](work-records/t015-chapter3-env-check.md)
- [T-015 原始执行日志](work-records/t015-chapter3-raw.log)
- [T-014 chapter 3 最终 Docker 复验报告](work-records/t014-chapter3-final-revalidation/report.md)（2026-10-03 执行、2026-10-04 补证，2026-10-08 从源码历史提交 `f5d5fffd972845bb52e6f2a2e9ef36986d3667e1` 补录到 OPC；同目录保存两份原始日志与三份执行脚本）

## T-016 QEMU 工程阶段交付（qemu-engineer）

- [模型、固件与作者模型验证报告](work-records/t016-qemu-model-validation.md)及[原始证据目录](work-records/t016-qemu-model-raw/README.md)：2026-10-15 本阶段最终矩阵 16/16 通过，含冷启动、同进程两次宿主 reset、ROM/参数/BIOS 边界；保留失败和修复。正式 metadata/清理后干净构建/runqemu 系统验收待 Yocto，章节和 T-016 整体未完成。
- 工程仓库：ssh tiger:/home/oops/workspace/meta-tiger，git@github.com:yinzhongkai/meta-tiger.git；feature/t-016-chapter4-revision。模块提交 0e73cd7faacff219fa5de0a7365743ce31402d73 为 recipes-devtools/qemu/files/0001-arm-add-minimal-tiger-machine.patch；阶段交接头 b303ae6d614f067e11d4cbba57feacaf84ee7e8e 同时含 recipes-test/tiger-minboot/files/ 的 start.S/main.c/tiger-minboot.ld/COPYING.MIT 和 tests/model/ 的构建/测试工具及交接说明。来源/应用基点/顺序/hash与覆盖见报告。
- 状态：阶段开发提交已保存、模型作者自测通过；尚未推送或合入 master，不作 WORKSPACE 最终 revision。未删除任务分支或清理 devtool source；2026-10-18 project-manager 工程交接核对通过，下一阶段 Yocto 正式集成已安排待接收。

## T-016 源码目录维护（project-manager）

- [QEMU 源码迁移与长期保存记录](work-records/t016-qemu-source-retention-20261017.md)及[原始回执](work-records/t016-qemu-source-retention-20261017.json)：2026-10-17 按用户请求迁入 `tiger:/home/oops/workspace/sources/qemu-system-native`，保留 `devtool@7ed31149ac01a9d6bb3a682b9d768936c4315ed3` 及全部原 refs，增加恢复标签/bundle；devtool 与 BitBake 新路径解析通过。长期保存与后续可读提交约定见 [D-015](../DECISIONS.md)，正式交付继续位于 meta-tiger。

## T-016 工程交接核对（project-manager）

- [结构化核对回执](work-records/t016-qemu-pm-handoff-20261018.json)：2026-10-18 校验 9 个日志包及 263 份内嵌原始文本的字节数/hash、最终 16 项作者测试记录和远端工程/源码/实际二进制/固件身份，结果一致；patch 隔离重应用与持久源码保护核对通过。结论为可交接，无发现的交接阻断项；本轮未重跑模型测试，不代表独立审查、系统验收或章节批准。
- Yocto 阶段范围、精确输入版本、D-015 保留约束及出口见 [T-016 正式集成安排](../TASKS.md)。本轮提交后串行通知本人接收，正式系统集成与运行尚待执行，WORKSPACE 最终 revision 不变。

## T-016 Yocto 正式集成与系统验证（yocto-engineer）

- [本阶段报告](work-records/t016-yocto-system-validation.md)及[完整原始证据目录](work-records/t016-yocto-system-raw/README.md)：2026-10-18 正式 append、独立 tiger machine、target fixture/helper/生成/deploy 集成完成；新构建树脱离 override，真实 runqemu 冷启动/同进程两次 reset、正式二进制模型矩阵 16/16、三项部署诊断及恢复主线通过。E-01～E-10 覆盖、完整失败/告警、启动器返回码局限和未覆盖项见报告。
- 工程仓库 ssh tiger:/home/oops/workspace/meta-tiger，feature/t-016-chapter4-revision 最终 `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8`；六个普通模块提交在报告列明。实际构建 metadata 为 `cd6c348836346004e801cb13f32ad3fcb12c1dfd`，后续只修改部署测试/README；工程干净，未推送/合并。原 QEMU patch、固件源、模型工具、持久 source/全部 refs/归档 bundle 与输入不变，master 和 WORKSPACE 正式 revision 未推进。
- [归档清单](work-records/t016-yocto-system-raw/handoff-2/manifest.json)及[本地核验回执](work-records/t016-yocto-system-raw/verification.json)：9 包、291 份原始文本按字节数/SHA-256 全部通过。本人阶段记录与治理提交完成后停止，待 project-manager 核对后衔接 writer；T-016 整体、独立审校及章节批准尚未完成。

## T-016 系统交接核对与正文修订安排（project-manager）

- [2026-10-19 结构化核对回执](work-records/t016-yocto-pm-handoff-20261019.json)：9 包/291 份原文完整性、正式构建/任务依赖、两轮 runqemu 的实际执行/reset、16 项模型结果与部署诊断记录核对通过；远端精确版本、90 份关键任务日志、正式发布资产/helper/工具 hash 及持久源码保护一致。无发现的工程交接阻断项，可供 writer 回填；未重跑运行测试，不代替独立审校或章节批准。
- 按用户明确授权衔接 writer，唯一正文对象为第 4 章；固定输入、教学校准、已知限制和阶段出口见 [T-016 writer 正文修订安排](../TASKS.md)。提交后串行通知本人接收，正文实际修订尚待执行；原专业报告、失败/告警及获批设计保持原样。

## T-016 chapter 4 历史作者候选稿（writer，截至 2026-11-02）

以下三项保留当时的交付状态；当前定稿版本见下方“第 4 章正文定稿”。

- [作者修订与自查记录](work-records/t016-chapter4-writer-revision.md)：当前为 2026-11-02 第 1 轮统一修订候选稿 v0.2 draft，整章重写并逐项回复 U-C4-01～04、PM-C4-02～07；旧 v0.1 交付及其检查按原文保留，新稿待 PM 核对和针对性复核，不作试读验证或章节批准。
- 书稿位置：本机 `D:/book-yocto`，`git@github.com:yinzhongkai/book-yocto.git`，`feature/t-016-chapter4-revision`；唯一正文 `yocto/task05-4-让QEMU长出tiger这块板.md`，当前提交 `22c428c3aa4257b0072a5ba66da59af2cfc2a12c`、blob `223b9b48569eb4355400f79d990e5408819a4b79`，842 行。旧受评稿 `003910bf2971e10702019940535c690957740431` / blob `394494f1f7cb078b197d562ff376f6ef8d76e9af` 保留；仅本章变化，未推送/合入 main，不推进 WORKSPACE 正式 revision。
- 本轮未重跑工程；首次外置提取/新开发串联的补证、UART 新解释专业核对及 PM-C4-01 获取条件仍待处理，详见记录 §5。实际回复与停止写在 [T-016 本轮作者区](../TASKS.md)，旧 pass 不自动覆盖新稿；`yocto/debug.log` 保留且未读取/暂存。

## T-016 第 1 轮正文审校历史（project-manager，截至 2026-11-02）

- 第 1 轮受评成果及本次修订起点：第 4 章候选稿 v0.1，书稿仓库 `D:/book-yocto` / `feature/t-016-chapter4-revision`，路径 `yocto/task05-4-让QEMU长出tiger这块板.md`，固定提交 `003910bf2971e10702019940535c690957740431`、blob `394494f1f7cb078b197d562ff376f6ef8d76e9af`。旧稿及作者自查按实际 Git 版本追溯，新稿待 writer 交付，不代表章节批准。
- 原串行审校已完成四位意见提交：reviewer `d2d9420af3756fcb0978d5f2b118abec502614b7`、qemu-engineer `510af0dc6eeb595f05b6967db5b6bbb766a3a209`、yocto-engineer `abb439f6efbd2b35b63a9ddb2d7d9aca4d39a907`、architect `39655def8bed654501c41927491afa91666fef18` 均为各自声明范围的 pass，署名原文保留。2026-11-01 用户及 PM 提交教学与操作衔接意见；2026-11-02 用户明确允许按所述逻辑先改写，现进入作者统一修订，见 [T-016 本轮意见及修订安排](../TASKS.md)。writer 待接收并逐项处理 U-C4-01～04、PM-C4-02～07；新稿需针对性复核，PM-C4-01 同版配套资产获取条件继续跟踪。

## 第 4 章正文定稿（2026-11-20）

- 用户校验完成并确认正文可以定稿，批准依据见 [D-016](../DECISIONS.md)。正文位于 `book-manuscript` 仓库的 `yocto/task05-4-让QEMU长出tiger这块板.md`，获确认工作区 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`，基于 `feature/t-016-chapter4-revision@22c428c3aa4257b0072a5ba66da59af2cfc2a12c`。
- 当前工程已统一为 minboot 命名并移除 `tests/`，[工程与构建回执](work-records/remove-tests-minboot-result.json)和[监控器原始输出](work-records/manual-monitor-minboot-20261120.log)保存文件摘要、正常构建以及冷启动/两次复位证据。此前阶段报告按原执行时点保留。
- 正文已固化为书稿提交 `4e101658e25204255be6bac5424eac9e9ac41eff`，含跨章引用修正的书稿开发头为 `f6b45b536158570813442841bcff27da052d1c93`，工程开发头为 `3a775412328b2e046ac327c5af161978d6f8e25a`。两个开发分支已推送并核对远程头。
- 工程已按 3 个单行说明功能提交快进合入并推送 `main@79d9696c1d37fcbf65724eb05a253b3168d2eab7`，最终文件树与原开发头 `3a775412328b2e046ac327c5af161978d6f8e25a` 完全一致，WORKSPACE 工程 revision 已回写；模型 patch 接入、minboot 固件部署、机器与启动镜像分别提交。原工程开发分支与 `master` 已按用户要求清理，旧历史由本机恢复引用和 bundle 保留，详见 [T-016 功能整理与合入记录](../TASKS.md)。
- 书稿已按 2 个单行说明功能提交快进合入并推送 `main@619c4efcd57a08818572f360b61b97abe2462ed0`，WORKSPACE 书稿 revision 已回写：`3ebfb8073cc3dce555f6aff5a45328d52b9d0936` 固化第 4 章定稿，`619c4efcd57a08818572f360b61b97abe2462ed0` 整理跨章及工程版本引用。第 4 章批准 blob 保持不变；相对原开发头仅在第 3 章补注当前工程 main 版本，历史构建输出保留。原书稿开发分支已清理，旧历史由本机恢复点保留，详见 [T-016 书稿整理与合入记录](../TASKS.md)。
- OPC 原治理资料已按 5 个功能提交合入 `project/book-yocto`。配套工程注释标签 [`chapter4`](https://github.com/yinzhongkai/meta-tiger/tree/chapter4) 已发布，标签对象 `8f3da6ea761049c2fe83e87a4a25bbe0c99d8940`，指向 `79d9696c1d37fcbf65724eb05a253b3168d2eab7`；书稿获取命令及工程对应核对通过，PM-C4-01 closed。见[发布记录](work-records/t016-chapter4-release-20261120.md)及[核对回执](work-records/t016-chapter4-release-20261120.json)。H-002/H-003 均已关闭，[T-016](../TASKS.md) 于 2026-11-20 经用户明确确认及最终核对 completed；原成果状态和历史评审范围保留，T-017 尚未启动。

## 人工校审与后续写作参考

- [第 4 章人工校审记录](work-records/t016-chapter4-manual-review-style.md)：按用户 2026-11-20 要求整理写作习惯、代码与注释排版、读者实验组织和书稿工程同步做法；第 4 章专属取舍及“踩坑实录”后续评估单列。与 A-004 一起作为后续逐章修订输入。

## 第 5 章书稿与配套工程

- [T-018](../TASKS.md) 的当前书稿位于 `book-manuscript` 的 `main@7eee7220c20b23a2c4cb9785051d6681a7a9ef1a`，路径 `yocto/task06-5-写第一份MACHINE配置.md`。其 blob `330e1696244f064991c01a0b2b8ada08d6d7d8fd` 与 D-019 一致。配套工程位于 `tiger:/home/oops/workspace/meta-tiger` 的 `main@cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`，可通过已发布的 [`chapter5` 标签](https://github.com/yinzhongkai/meta-tiger/tree/chapter5) 获取，机型配置路径为 `conf/machine/tiger-aarch64.conf`。

### 试行版本（2026-11-22）

- [T-018](../TASKS.md) 的新版书稿位于 `book-manuscript` 本地 `feature/t-018-chapter5-revision@e9c425b64b92994d065cb494691057b45ffffecd`，路径 `yocto/task06-5-写第一份MACHINE配置.md`，blob `b2e12bb9a1e294bfccc20c3423015a47b1d15e35`。本次试行从配套工程讲解配置，待差异复核和最终确认。

- 本章候选配套工程位于 `tiger:/home/oops/workspace/meta-tiger` 的本地 `feature/t-018-chapter5-revision@5b7959372407848867b33a5d9e76733c0e197cbb`，包含 `conf/machine/tiger-aarch64.conf`，blob `253af93d338c56301e858d7405612c628a2583fd`。服务器本地标签 `chapter5` 待发布。
- [Yocto 实测报告](work-records/t018-chapter5-yocto-validation-20261121.md)、[配置与签名原始归档](work-records/t018-chapter5-config-raw-20261121.tar.gz) 和 [minboot 构建及启动原始归档](work-records/t018-chapter5-minboot-raw-20261121.tar.gz) 对应初始实测稿 `96d127f0bc51478c9e2c3067a36afd3c4a749b5e`。后续书稿回填和证据适用范围见任务内署名记录。

## 第 6 章书稿与配套工程

- 当前通读稿位于 `D:/book-yocto/yocto/task07-6-集成TF-A：让芯片_上电_.md`，已纳入 `book-manuscript` 的 `main@1e9d98d4617f049470cc5fb6b22659588639f822`，本地和 GitHub 主线版本一致。审校时工作树文件 SHA-256 为 `845ddc5eb4d4ad04629f317ecbdc5db047f57b7205aacc6bfdf9ed5e11075b84`。用户于 2026-12-11 完成该版本的书稿审校。该修订同步四份补丁、分阶段源码、构建输出和由 tfa-image 生成的 runqemu 启动配置。 [T-019 通读记录](../TASKS.md) · [当前远端书稿](https://github.com/yinzhongkai/book-yocto/tree/1e9d98d4617f049470cc5fb6b22659588639f822)
- 当前工程为 `tiger:/home/oops/workspace/meta-tiger` 的 `main@75875ec9c4c9cbfc49f56f5e831e543aa27a479f`，含已通过构建和启动核验的 `tfa-image.bb`。主线及附注标签 `chapter6` 已推送 GitHub。整理后的文件树与开发版本一致，BitBake 补丁应用和构建通过，`runqemu` 启动到 BL31 并正常退出。 [chapter6 配套工程](https://github.com/yinzhongkai/meta-tiger/tree/chapter6) · [T-019 正式复验及原始记录位置](../TASKS.md)
- 显式依赖实测候选为 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-019-chapter6-tfa@088da20243af61d24016c86a25262f56394cd826`。同一隔离构建目录的暖缓存构建、BL31 早期停驻和 minboot 回归通过。公开 `chapter6` 标签及干净检出取件留待发行核验。 [新版实测报告](work-records/t019-chapter6-explicit-layer-20261201.md) · [新版原始归档](work-records/t019-chapter6-explicit-layer-raw-20261201.tar.gz) · [远端工程](https://github.com/yinzhongkai/meta-tiger/tree/088da20243af61d24016c86a25262f56394cd826)
- 工程 `feature/t-019-chapter6-tfa@d5c573d67cb007d026e7feed293fb84fa5939b75` 将 TF-A 平台补丁文件名中的板名统一为小写，配方展开与 `do_patch` 复验通过。通读稿已同步文件名。 [T-019 复验和通读记录](../TASKS.md) · [远端工程更名提交](https://github.com/yinzhongkai/meta-tiger/tree/d5c573d67cb007d026e7feed293fb84fa5939b75)
- 上一工程版本 `feature/t-019-chapter6-tfa@e3625901c1ebeba233aa946a589b3fd8508eb259` 同步了 QEMU 只读 FIP 补丁的代码格式。重应用所得 `hw/arm/tiger.c` 与持久源码逐字节一致。 [T-019 源码与补丁核对](../TASKS.md) · [上一版远端工程](https://github.com/yinzhongkai/meta-tiger/tree/e3625901c1ebeba233aa946a589b3fd8508eb259)
- 上一轮构建、读者路径和模型用例各有固定版本及独立归档。R6-001～004 的复核见 T-019 署名记录。 [系统实测](work-records/t019-chapter6-tfa-system-20261201.md) · [同构建目录的读者流程](work-records/t019-chapter6-a6-001-reader-20261201.md) · [QEMU 介质及回归原始归档](work-records/t019-chapter6-qemu-fip-raw-20261201.tar.gz)

## 第 7 章书稿与配套工程

- 当前[第 7 章修订稿及独立复验](../TASKS.md#第-7-章同步-u-boot-预留内存2026-12-26)。书稿 `D:/book-yocto/yocto/task08-7-集成U-Boot：让板子_会启动_.md` 由提交 `049c1f52fcd61f904fcf45cd7741040e43cdd9aa` 合入，正文 blob 为 `dbf833cb4ed8811f6ad0f429fb98c205b903dbc1`。已在书稿 `main@f4818dc90b49de6c8d3b62e8f2398c70fcbb6bf5` 核对。
- 配套工程 `tiger:/home/oops/workspace/meta-tiger` 的 [chapter7](https://github.com/yinzhongkai/meta-tiger/tree/chapter7) 指向 `30093396272818c2ecf3a670db68ee2973296b15`。与下列独立验证快照的 U-Boot 相同，另含早期 Linux 配方、机型设置、defconfig 和设备树补丁。见 [D-031](../DECISIONS.md#d-031第-7-章与第-8-章配套标签与版本基线)。
- 2026-12-26 独立工程快照为 `tiger:/home/oops/workspace/build/t020-d029-1226/meta-tiger/`。同级 `candidate.tar` 的 SHA-256 为 `5a6e795b51b1fc90ba94f63bb8df3fbf9a6b4e5e404d4f1e440e397a4a72a1b1`。相对 `f8c33620276366db018e0e69cc383b613e10bb25` 更新 U-Boot 追加文件，增加 `0003-arm-tiger-preserve-linux-memory-node.patch`。重跑步骤、清单和启动记录见同级 `records/REPLAY.txt`、`records/candidate.sha256`、`records/lesson.txt` 及 `records/trace.gdb.log`。
- 历史版本。2026-12-16 修订稿位于 `D:/book-yocto/yocto/task08-7-集成U-Boot：让板子_会启动_.md`，已合入 `main` 的第 7 章提交为 `827a8de6287e1c34999200dc94d4853b69a2844f`，正文 blob 为 `603a9e244f486acb12bd24eb2fb57cf6bde7948b`。[用户审校已确认](../DECISIONS.md#d-025第-7-章用户审校确认)，待专业复核。见 [T-020](../TASKS.md#t-020第-7-章集成-u-boot配套工程实测与审校) 和 [D-023](../DECISIONS.md#d-023第-7-章由-tf-a-加载并启动-u-boot)。
- 2026-12-16 的配套工程为 `tiger:/home/oops/workspace/meta-tiger` 的 `main` 分支上的提交 `f8c33620276366db018e0e69cc383b613e10bb25`。当时虎机本地标签 `chapter7` 指向此处，远程未查到同名标签。沿用第 6 章的 BL1 启动入口、只读 FIP 和标准 `runqemu`。BL2 装入 BL31 和 BL33，BL31 交给 U-Boot，串口到达 `=>`。含缓存的普通构建和保留第 4 章开发覆盖时的构建均通过。公开取件和空缓存首建尚未验证。[启动、调试及第 6 章回归记录](work-records/t020-chapter7-bl33-raw-20261213.tar.gz)
- 2026-12-15 已在 `tiger:/home/oops/workspace/sources/u-boot`（`devtool@9b3865d` 加工作树修改）和配套补丁中改用 `ARCH_TIGER`，板名保留 `tiger`。重新构建后 U-Boot、BL1 和 FIP 摘要不变。见[补丁、配置、构建及串口记录](work-records/t020-chapter7-arch-tiger-raw-20261215.tar.gz)。

## 第 8 章书稿与内核实验

- 当前通读稿位于 `D:/book-yocto/yocto/task09-8-集成LinuxKernel：让板子_活过来_.md`，书稿 `main@f4818dc90b49de6c8d3b62e8f2398c70fcbb6bf5`，正文 blob `11931febadb8b52b2af68b6e5c753fe45dec8991`。按 [D-030](../DECISIONS.md#d-030第-8-章本轮审校通过第-9-章暂缓) 通过本轮用户审校。相对[接通 GIC 与架构定时器的受评稿](../TASKS.md#第-8-章接通-gic-和架构定时器2026-12-22) `92f4b97` 删去 §8.1.2 末尾重复核对步骤、§8.2.1 阅读提示、§8.3.1 模块定义句和 §8.3.3 重复的部署文件名说明，将 §8.2.3 摘要核对说明和 §8.3.1 驱动选项说明移入对应代码注释。§8.3.1 和 §8.3.2 已按代码块顺序逐项说明配置。§8.1.2 列出相对第 7 章独立复验快照的六个增量文件。§8.3.4 沿用 §7.3.2 的内存布局，§8.5.6 对照控制树与工作树。已删去原 §8.3.6 及回指。§8.3.5 按代码顺序逐项说明 GIC 初始化，对照 QEMU 模型和 Linux 设备树，§8.5.8 展示中断、串口与 VFS 日志。
- 配套工程 `tiger:/home/oops/workspace/meta-tiger` 的 [chapter8](https://github.com/yinzhongkai/meta-tiger/tree/chapter8) 和 `main` 均指向 `cd5b9aec2f90cb08def313fe0edf9358538ae80c`。相对已发布的 `chapter7` 仅有三处差异，涉及 QEMU 的追加文件、第三份补丁和 Linux 的设备树补丁。完整核对见 [T-021](../TASKS.md#第-7-章与第-8-章合入与标签核对2026-12-27)。
- [12 月 27 日 QEMU 设备初始化重构和镜像头注释对齐](../TASKS.md#第-8-章整理-qemu-设备初始化和镜像头示例2026-12-27)。§8.3.5 对照 `tiger:/home/oops/workspace/sources/qemu-system-native/hw/arm/tiger.c` 本地提交 `0ce02cfc0fe0b347ddf1844bddba091b0c036ab6`。已发布工程中，`recipes-devtools/qemu/files/0003-arm-tiger-wire-gicv2-and-timers.patch` 的 SHA-256 为 `5faa648649b7dfacaf6381d259a6149d5eef1dbbdce4a8223f5c459ccd033ee1`。§8.4.2 仅对齐 10 行汇编。模型证据在 `tiger:/home/oops/workspace/build/t021-init.Kb6GZd/`，正式配方构建、五次启动和中断跟踪见 `tiger:/home/oops/workspace/build/t021-init-system-1227/` 的 `REPLAY.txt`、`records.sha256` 和 `log/verification.log`。
- [12 月 26 日控制树与 Linux 设备树验证](../TASKS.md#第-8-章统一两份设备树的内存描述2026-12-26)。第 8 章 U-Boot 第三份补丁已更新，SHA-256 `2a5cad9d54651c2cf91c5e522a54f08a2973865c6eda794970a88544ccf43461`。证据在 `tiger:/home/oops/workspace/build/t021-control-1226/log/`，包括 `normal.serial.log`、`board2.gdb.log`、`mmu-check.log`、`edges.log`、`final.entry.dtb` 和 `pages-check.log`。两份树均描述完整 1 GiB 和低端 16 MiB 保留区，U-Boot 可用范围从 `0x41000000` 开始。
- [12 月 26 日 Linux 内存预留与启动验证（控制树更新前）](../TASKS.md#第-8-章为-tf-a-保留内存2026-12-26)。`tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-021-chapter8-review@f8c33620276366db018e0e69cc383b613e10bb25` 加本轮在途修改。Linux 补丁、U-Boot 追加文件和第三份补丁的版本见任务内 SHA-256。新 DTB 为 1336 字节，内核入口最终 FDT 为 4096 字节。实际交给页分配器的 235792 页均在 TF-A 预留区之外。
- 记录原地保存在 `tiger:/home/oops/workspace/build/t021-reserved-1226/log/`。对照见 `before.entry.dts`、`final.entry.dts`，启动与分配见 `normal.serial.log`、`final.gdb.log`、`pages-check.log` 和 `check-irq.log`。同机归档 `/home/oops/workspace/build/t021-reserved-1226/t021-chapter8-reserved-memory-raw-20261226.tar.gz`，SHA-256 `1b974c2e368dcc95c7b92e8f827e4d706f5aa5f383131417e11d650f67f27cd4`。
- [Linux 持久源码](../TASKS.md#第-8-章-linux-持久源码2026-12-26) 位于 `tiger:/home/oops/workspace/sources/linux-tiger`，本地分支 `feature/t-021-chapter8-review`，官方 Linux 6.6 快照 `8ada130ddc55bfa178335faccdce3ec3d7cc316b`，应用设备树补丁后为 `85fa6f8a394b12dbaa9e8642433cfa918ab23551`。已在该提交之上同步本轮预留区改动，未接管 BitBake 构建。12 月 26 日引入预留区前核对时 `meta-tiger` 同名分支 HEAD 为 `f8c3362`，未跟踪的内核配方与配置匹配 main，设备树补丁匹配 12 月 22 日实验归档。
- 12 月 22 日实验时，配套工程在 `tiger:/home/oops/workspace/meta-tiger` 的同名分支，基于 `e056d4b039c1ffb43f636168dec682e7a4ca0323` 加三处未提交改动。QEMU 第三份补丁对应虎机 `/home/oops/workspace/sources/qemu-system-native` 提交 `8a83fcc527cd37d2247332202d41152cc241541a`。模型级证据位于 `tiger:/home/oops/workspace/build/t021-gic.DbZwxA/`。[12 月 22 日工程与 Linux 实验归档](work-records/t021-chapter8-gic-timer-raw-20261222.tar.gz)（SHA-256 `f928652546b1e585005a3534031567c4770e273ff766732703d7bad7598d2d1e`）含工程文件摘要、构建步骤、串口、入口和两轮中断追踪。Linux 通过时间初始化，普通控制台接管，最终因没有根文件系统停在 VFS 挂载阶段。
- [12 月 17 日首轮修订稿](../TASKS.md#第-8-章首轮统一修订与复核2026-12-17)的工作树 blob 为 `ea2f5359c243e364cc1b3b66a661c7c54ca6e5d3`。以下记录仅说明改动前的版本。
- 2026-12-15 通读稿位于 `D:/book-yocto/yocto/task09-8-集成LinuxKernel：让板子_活过来_.md`，2026-12-16 合入 `main@beab19cf7c19823e1c0500893898ff6cf37c0df0`，正文 blob `0b7744ad9e718e770f78ab534abb3a8a85f5ea93`。见 [T-021](../TASKS.md#t-021第-8-章集成-linux-kernel通读稿) 和 [D-024](../DECISIONS.md#d-024第-8-章用独立配方构建官方-linux-66)。
- 12 月 16 日的工程已合入 `main@e056d4b039c1ffb43f636168dec682e7a4ca0323`。独立配方 `recipes-kernel/linux/linux-tiger_6.6.bb` 使用官方 Linux 6.6，四个文件的摘要见 [12 月 15 日构建与启动归档](work-records/t021-chapter8-linux-tiger-6.6-raw-20261215.tar.gz) 中的 `final.sha256`。当时启动 Linux 6.6.0 停在 `time_init()`。

### 早期 linux-yocto 隔离实验

- 2026-12-14 通读稿位于 `D:/book-yocto/yocto/task09-8-集成LinuxKernel：让板子_活过来_.md`，书稿 `feature/t-020-chapter7-review` 工作树 blob 为 `fe6e8c7bdd9be10382ea29c59f225dc4ddac84f8`，未提交。见 [T-021](../TASKS.md#t-021第-8-章集成-linux-kernel通读稿)。
- 使用 `tiger:/home/oops/workspace/meta-tiger@0263eb2bce797aadda88712dfe9253a00aa033b2` 的副本，四文件补丁位于 `tiger:/home/oops/workspace/build/t021-kernel-1214/t021-kernel.patch`，SHA-256 为 `6eb0bbfd1824a12d3a379ad33322a977525abbdc7cc7aa5855400dfb21700aab`。补丁已在独立副本重放，未写入第 7 章工程或发布。复用已有缓存，`booti` 进入 Linux 后停在 `time_init()`。[内核、设备树、RPM 及串口原始记录](work-records/t021-chapter8-kernel-raw-20261214.tar.gz)

## 正文元信息样式（不是真实成果）

```text
项目：<project-id>
成果 ID：A-001
负责人：<member-id>
关联任务：<T-编号>
版本：0.1
更新日期：<实际日期>
状态：draft
适用范围：<本成果覆盖的内容和边界>
来源及输入版本：<授权来源、所依赖成果及版本>
批准依据：尚无
版本记录：<日期、版本、主要变化和替代关系>
```

任务完成不自动批准成果。重要交接或批准须引用实际版本及可用的 Git 提交或内容摘要；修改批准内容时更新版本并重新说明评审状态。
