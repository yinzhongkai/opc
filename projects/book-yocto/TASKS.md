# 项目任务

状态与登记权限见根 [项目运行协议](../../PROJECT_PROTOCOL.md)。

> 2026-09-28 工作区迁移说明：本文件中的历史路径 `workspace/yocto/<path>` 迁移后对应独立 `book-yocto` 仓库的 `yocto/<path>`；修订脚本和核验证据已迁到 OPC 的 `artifacts/work-records/`。保留正文中的旧路径用于还原任务发生时的上下文，后续任务使用 [WORKSPACE.yaml](WORKSPACE.yaml) 当前 revision。

## T-001：书稿现状评估（结构、术语与技术准确性风险清单）
- 负责人：writer
- 状态：completed
- 授权来源与日期：2026-09-12 用户在本会话（writer 初始化后）直接指派："通读 yocto/ 全部 22 章草稿并产出书稿现状评估（结构、术语、技术准确性风险清单）"，用户回复"开始吧"确认。
- 目标与范围：通读 `yocto/` 目录前言、task01–task21 共 22 个章节草稿及 index.md，评估全书结构、章节蓝图完备度、术语与体例一致性，识别技术准确性风险点，形成评估报告成果；不修改草稿正文。
- 输入与依赖：`yocto/` 目录当前草稿；无已登记决定或前置任务。
- 优先级：未设定
- 完成条件与确认方式：产出评估报告（含结构、术语、技术准确性风险三部分清单）并登记成果索引；是否需评审未明确，报告默认 draft，最终确认人为建项用户。
- 进展：2026-09-12 任务登记并完成草稿通读与评估：框架文档（前言/序章/尾声/附录 A/B/C/index.md）全文逐行通读，chapter 1–16 按完整大纲 + 开头段 + 全部 85 处待验证注记 + 定向一致性抽查评估；产出评估报告。
- 成果与验证证据：[A-001 书稿现状评估 v0.1](artifacts/A-001-书稿现状评估.md)（draft）；评估覆盖范围与未覆盖项在报告第 1、7 节如实标注。
- 阻塞与下一位行动人：无；报告中的 D-001 候选（tiger 组实测回填路径）需用户决定，待用户指示是否登记 DECISIONS。
- 更新日期：2026-09-12

## T-003：按章节抽取待校验知识点清单
- 负责人：writer
- 状态：completed
- 授权来源与日期：2026-09-12 用户在本会话直接指派："你按章节把待校验的内容列一个清单"（背景：用户计划自己通读草稿并校验每个知识点）。
- 目标与范围：从 yocto/ 草稿逐章抽取全部待验证注记（HTML 注释台账）与正文可见的待实测标记，整理为按章排序、可逐条勾选的校验清单成果；不修改草稿正文。
- 输入与依赖：yocto/ 当前草稿；A-001 评估结论。
- 优先级：未设定
- 完成条件与确认方式：产出按章组织的校验清单（每条含位置、阻塞级别、待验内容、校验方法）并登记成果索引；报告默认 draft。
- 进展：2026-09-12 任务登记；完成全部 86 处 HTML 注记与正文可见标记的逐条抽取，按章整理为可勾选清单（含级别、位置、校验方法、跨章 X 系列与校验环境提示）。2026-09-12 提交前核对发现与 project-manager 会话存在编号冲突（见下），本任务原编号 T-002 修正为 T-003。
- 成果与验证证据：[A-003 知识点校验清单 v0.1](artifacts/A-003-知识点校验清单.md)（draft；原编号 A-002，2026-09-12 因与 A-002《书稿打磨计划（草案）》重号修正）。
- 阻塞与下一位行动人：无；下一位行动人为用户（持清单通读校验）。
- 更新日期：2026-09-12

## T-002：起草全书打磨计划（阶段、章节安排与范围确认清单）
- 负责人：project-manager
- 状态：completed
- 授权来源与日期：2026-09-12 用户在本会话（project-manager 初始化后）直接指派：项目经理提出盘点书稿并起草打磨计划，用户回复"开始吧"确认。
- 目标与范围：基于 `yocto/` 草稿结构盘点起草《书稿打磨计划》草案，包含阶段划分、章节级修订安排建议、交叉评审与独立审校组织方式建议、里程碑建议，以及需用户确认的范围/验收问题清单；不代替 writer 的书稿现状评估，不修改草稿正文。
- 输入与依赖：`yocto/` 目录草稿结构；T-001 书稿现状评估报告（进行中，产出后用于校准计划）；PROJECT.md 待确认范围与交付要求。
- 优先级：未设定
- 完成条件与确认方式：形成计划草案成果（draft）并登记成果索引；计划批准与范围确认由用户另行决定，不属于本任务完成条件。
- 进展：2026-09-12 完成任务登记、全书结构盘点（22 章标题结构、index.md 引用核查、待验证注记扫描）；T-001 评估报告产出后已将其结论并入草案校准（85 处注记 / 48 处阻塞级、glossary.md 缺失、2 处跨章出入等）；范围问题清单登记为 D-001–D-006（proposed）。
- 成果与验证证据：[A-002 书稿打磨计划（草案）v0.1](artifacts/A-002-book-polishing-plan.md)（draft），已登记成果索引。
- 阻塞与下一位行动人：无；下一步由用户确认 D-001–D-006，随后 project-manager 更新计划 v0.2 并登记 P1/P2 任务。
- 更新日期：2026-09-12

## T-004：修复 workspace/yocto/index.md（补全章节表、修正文件名、处理悬空引用）
- 负责人：writer
- 状态：completed
- 授权来源与日期：2026-09-13 用户在 project-manager 会话确认：项目经理提议将 A-003 X-3 项作为 P1 确定性修复并行安排，用户回复"可以"。
- 目标与范围：修复 `workspace/yocto/index.md`（A-003 X-3 项）：章节表补齐 task16–task21 共 6 行（chapter 15、16、尾声、附录 A/B/C）；修正 task07–11 表内文件名与实际文件的弯引号/下划线失配；处理 `configs/numbering.md`、`outline/yocto/index.md`、`state/yocto/progress.md` 三个悬空引用（移除或替换为仓库内实际资料，处理方式由 writer 提出、用户复核）。仅修改 index.md，不碰章节正文。
- 输入与依赖：A-003 知识点校验清单 X-3 项；书稿当前位于 `projects/book-yocto/workspace/yocto/`（2026-09-16 自 `projects/book-yocto/yocto/` 迁入，内容与行号未变）。与用户通读校验并行，无冲突（用户通读对象为章节正文）。
- 优先级：未设定
- 完成条件与确认方式：index.md 修复完成、表中文件名与实际文件逐一核对一致、无悬空引用；完成后由 project-manager 复核登记，是否需用户确认修复口径（悬空引用的处理选择）视 writer 提案而定。
- 进展：2026-09-13 任务登记，待 writer 会话接收执行。2026-09-19 writer 会话接收并完成修复：章节表补齐 task16–task21 共 6 行；修正 task07–task10 共 4 个失配文件名（表内弯引号 → 实际文件的下划线占位；此前台账与评估写"5 个/task07–11"，逐一核对实为 4 个，task11 文件名本无引号）；`configs/numbering.md` 引用改为内联说明双轨编号约定，`outline/`、`state/` 进度行整行移除（写作工作流资料不在本仓库，目录页不保留悬空指引）；全部 22 个表内文件名与磁盘文件逐一核对一致，无残留悬空引用。
- 成果与验证证据：修复后的 [index.md](https://github.com/yinzhongkai/book-yocto/blob/4bc485e940bce6c8bf8978d57ae40d8d26c031a4/yocto/index.md)（书稿正文，非 artifacts 成果）；核对证据见 2026-09-19 会话的逐文件存在性检查输出。
- 阻塞与下一位行动人：无；下一位行动人 project-manager（按完成条件复核登记）；悬空引用的处理口径（移除而非重建）已在修复中采用，用户复核有异议可回退（Git 可追溯）。
- 更新日期：2026-09-19

## T-005：起草全书体例约定草案
- 负责人：writer
- 状态：completed
- 授权来源与日期：D-005（2026-09-18 用户确认）：由 writer 在 P1 提出体例约定草案，用户确认后作为全书统稿依据。
- 目标与范围：起草《体例约定》草案，覆盖章节标题层级（边界章 H1 与技术章 H2 不一致）、节编号风格（`1.` 带点与 `1` 不带点、附录 `A.1`）、中英文术语书写约定（BitBake 变量、命令、文件路径格式），并处理 A-001 §3.2 已列待统一项（含 2 处"第 N 章"旧式引用、前言 preface tag 缺失的处理建议）；产出为 draft 成果，不直接改章节正文。
- 输入与依赖：A-001 §3.2；A-003；书稿 workspace/yocto/ 当前版本。
- 优先级：未设定
- 完成条件与确认方式：草案登记为成果（draft）并提交用户确认；用户确认后记为统稿依据（更新成果状态）。
- 进展：2026-09-18 任务登记。2026-09-19 writer 会话执行完成：先采集全稿体例事实（标题层级逐章核对、773 个代码块语言标记分布、提示框三级计数、术语变体频次、"第 N 章"逐处核对——真正旧式引用实为 1 处而非 2 处、前言无 tag 标注确认），再起草草案；10 节约定每条含现状与建议，2 处分歧项（章标题层级方案、preface tag 补法）标【请裁决】。
- 成果与验证证据：[A-004 体例约定（草案）v0.1](artifacts/A-004-体例约定草案.md)（draft），已登记成果索引。
- 阻塞与下一位行动人：无。2026-09-19 用户确认草案（章标题层级按方案 A；章节 git tag 事宜由用户自行决定、移出约定），A-004 更新至 v0.2 并转 approved，记为统稿依据（D-005 完成条件满足）。
- 更新日期：2026-09-19

## T-006：chapter 1 试点闭环（修订→交叉评审→复核→试读版）
- 负责人：writer
- 状态：**completed（2026-09-25 用户确认定稿："我看了下原稿也确认OK"；定稿版本 Git 92ede7e，816 行）**
- 授权来源与日期：2026-09-18 project-manager 按 A-002 v0.2（P2 阶段，范围依据 D-001~D-006）在授权范围内安排；计划依据用户当日确认。
- 目标与范围：以 chapter 1《把 Yocto 跑起来》（workspace/yocto/task02-1-把Yocto跑起来.md）走完整章节闭环流程：作者自查与修订 → 任务内交叉评审（reviewer 技术审校；project-manager 项目管理意见）→ 作者统一修订 → 复核 → 试读版。目的是验证书稿生产协作流程本身，为 P3 全面铺开定型节奏与记录方式。
- 输入与依赖：书稿当前版本；A-001、A-003；体例约定草案（T-005）若已确认则作为修订依据，未确认时章节修订暂不涉及体例改动。
- 优先级：未设定
- 完成条件与确认方式：本轮评审意见全部处理并复核通过，产出试读版；按 D-003 书稿维度，章节定稿需用户确认。chapter 1 无 C-W 挂账，不依赖 P0.5。
- 进展：2026-09-18 任务登记。2026-09-19 writer 会话执行作者自查与修订：通读全章（801 行），自查发现 3 类问题并处理——① 标题层级按 A-004 方案 A 整体升一级（章 `##`→`#` 1 处、节 `###`→`##` 8 处、小节 `####`→`###` 20 处，sed 占位符批量替换后 grep 逐行核对，代码块内单 `#` 注释零误伤）；② 417 行旧式引用"那是第三章的事"改为"那是 chapter 3 的事"（全书唯一一处，A-004 §3 已定）；③ 术语与体例逐项核对（poky/Poky、bitbake/BitBake 分工、输出块标题、提示框三级、文件路径注释）均符合 A-004 v0.2，无需改动。修订说明：48 行 🔥 框内 `Do not use Bitbake as root` 为程序输出引用，按约定不改写，但本人未验证真实报错原文，出版前需与真实输出逐字核对（评审时可请 reviewer 留意）。本章零待验证注记，属已实测干净区。修订稿提交评审。2026-09-23 writer 会话完成统一修订：R-1~R-5、U-1~U-16、D-008 本章 24 处改名全部处理（逐条处理回复见下方评审记录）；正文弯引号替换 64 个字符（reviewer 所计 66 处中 2 个在行内代码 `http_proxy = "http://..."` 内，按口径保持 ASCII）；U-3 按"删除 1.1.3、1.6.2 自包含改写"方案执行，待用户随定稿确认；A-004 同步出 v0.3（§7 现状修正 + §4 两条补充条款草案，draft 待确认）。机械改动由脚本 projects/book-yocto/workspace/t006-unified-revision.py 执行（逐规则命中校验 + 残留断言，已随版本入库可追溯）。2026-09-23 writer 会话执行定稿前修订（project-manager 按 T-008 复核结论安排）：按 T-008 核查记录实测证据修复 3 个不符项——E-1：1.2.3 `ls meta-yocto-bsp/` 输出块移除实际不存在的 `recipes-core`，改为实测完整清单（conf、lib、README.hardware.md、recipes-bsp、recipes-graphics、recipes-kernel、wic）；E-2：1.3.3 `show-layers` 输出块按实测原文改写（层名 core/yocto/yoctobsp、104 字符分隔线，字节级取自核查记录），并在输出块后补层集合名与目录名对应说明（`core`=`meta`、`yocto`=`meta-poky`、`yoctobsp`=`meta-yocto-bsp`）；E-3：1.3.1 `ls $BUILDDIR/conf/` 输出块列全实测 5 个文件（补 conf-notes.txt、conf-summary.txt）。逐条处理见下方"T-008 不符项处理"小节。
2026-09-25 writer 会话执行定稿修订（用户在 writer 会话指示"执行 T-006 定稿修订"触发），输入 U-17~U-20、T-009 不符项 N-1/N-2 与观察项 O-1 加注全部处理——U-17：删除 1.2.1 节 git:// 备选写法 💡 整行（本章 git:// 零出现）；U-18：L7 达哥台词"Scarthgap 分支"改为"`scarthgap` 分支"（分支名按代码标识符口径，全章其余 6 处大小写各归其位无需动），分支名规则同步增补为 A-004 v0.3 第三条补充条款草案；U-19：1.3.2 💡 末句改写，拆开"反方向的边界"压缩比喻，补齐"每个并行任务各占内存（C++ 单任务峰值 1~2 GB 量级）→ 任务数×单任务内存超物理内存 → swap/OOM → 整机卡死"因果链，点明"设小"的对象（单任务内存量级口径请 reviewer 复核确认）；U-20：1.4.3 💡 关键文件顺序与文件名形态对齐上方输出示例（`Image` → `.ext4` 全名 → `.qemuboot.conf` 全名）；N-1：登录横幅按用户"以最新版本为准"口径回填实测值 5.0.18→5.0.20，块后补通用漂移 💡（版本号随点版本更新，以本地输出为准）；N-2：1.5.2 `ls -1 $BUILDDIR` 输出块移除 `bitbake.lock`（仅构建运行期存在），清单与 T-009 构建后实测 6 项逐字一致；O-1：任务汇总行同口径回填 4059→4073（断点续跑形态差异"0 didn't need to be rerun"为首次从零形态，保留不变），块后补通用漂移 💡（`all succeeded` 为成功标志）；O-2 为证据边界记录，不涉及书稿改动。修订后全章 816 行，grep 校验 git://、"反方向"、4059、5.0.18 零残留。
- 成果与验证证据：chapter 1 定稿修订版（workspace/yocto/task02-1-把Yocto跑起来.md，816 行，Git 提交见历史；此前版本：统一修订版 9772f9c、定稿前修订版 89ccb72、编辑器格式化版 ff9c794）；修订依据 A-004 v0.2 + v0.3 待确认条款；事实核查来源：T-008 容器实测、T-009 远程实测（workspace/t009-chapter1-build-check.md）、GitHub API（2026-09-23）。
- 阻塞与下一位行动人：无。2026-09-25 闭环：reviewer 有界复核通过（见"定稿微调复核"小节）后，用户通读定稿修订版原稿确认 OK，chapter 1 定稿。随定稿一并闭环：①U-3 删节方案（删除 1.1.3、代理并入 1.6.2 自包含）——原稿即含该方案，确认原稿即确认方案；②reviewer 不阻断观察（L483/L532 两条新增 💡 的 scarthgap 大小写口径不齐）——用户接受现状，留待下次触及该章时顺手统一。**遗留两项开口口径**（不阻塞本章定稿，随 P3 启动前确认）：①A-004 v0.3——**已闭环，2026-09-25 用户批准**（"批准的是 A-004 体例约定 v0.3"），P3 统稿依据生效；②全书列表风格归一——**已闭环，D-009（2026-09-25 用户确认样式一）**：全书统一 `-` 紧凑，约定入 A-004 v0.4，task02 归一由 T-010 执行。
- 更新日期：2026-09-25

### 本轮评审：chapter 1 修订稿（workspace/yocto/task02-1-把Yocto跑起来.md，Git b83a631，第 1 轮）
- 受评正文：workspace/yocto/task02-1-把Yocto跑起来.md（801 行；评审时点工作区干净，即 b83a631 提交内容）
- 安排来源与日期：2026-09-18 project-manager 按 A-002 v0.2（P2 阶段）在授权范围内安排（见 T-006 任务记录）
- 参与成员、各自范围与完成条件：reviewer 技术审校（事实依据、技术陈述、跨章一致性、教学视角，命令/配置/代码准确性核查）；project-manager 项目管理意见；用户通读意见（D-007：建议与疑问，经 project-manager 汇集）。意见齐后 writer 统一修订并复核
- 本轮进度与下一位行动人：reviewer 意见已提交（2026-09-19，结论 revise，R-1~R-5）；project-manager 项目管理意见已提交（2026-09-19，pass，流程维度）。统一修订输入追加：D-008 改名（本章 24 处）；用户通读意见 U-1、U-3~U-15（2026-09-22 起陆续登记；U-15 已闭环 R-5 口径=移除章末打 tag 动作）。chapter 1 通读已于 2026-09-23 完毕（用户在本会话声明"第1章我已经读完了"，通读意见以已登记的 U-1~U-16 为准，不再追加）。R-3 引号口径已确认（2026-09-23 用户在 project-manager 会话确认："代码块应该需要直引号，但是中文应该使用弯引号"——即正文与对话用弯引号“”，代码块/命令/配置内保持 ASCII 直引号不动；A-004 §7 约定维持弯引号不变，其"现状基本已如此"描述由 writer 在统一修订时一并修正；本章 66 处随本轮统一修订替换，全书其余章节随 P3 各章修订轮逐章统一，不做一次性全书批量替换）。U-2/U-11 口径已闭环（2026-09-23 用户提供 Dockerfile 并指示"放到 workspace 合适位置、提交进仓库"：存放于 projects/book-yocto/workspace/docker/dockerfile（2026-09-23 用户指定：workspace 是项目工作目录，yocto/ 仅存书稿，项目资料放 yocto 同级目录），环境事实为用户名 oops、家目录 /home/oops、容器主机名 tiger、Ubuntu 24.04 + 清华镜像源；全章 `<your-username>` 占位与 `/home/akai/...` 字面路径按该环境真实值回填，全书其余章节同口径随 P3 覆盖；writer 统一修订时同步核对 1.1.1 依赖清单与 Dockerfile 包集合的一致性）。统一修订输入已全部到齐。下一位行动人：**writer**（用户进入 writer 会话触发统一修订：R-1~R-5 + U-1~U-16 + D-008 本章改名 24 处）→ reviewer 复核 → 用户确认定稿。2026-09-23 writer 统一修订完成并提交复核（受评正文：workspace/yocto/task02-1-把Yocto跑起来.md，Git 9772f9c，792 行，工作区干净）：R-1~R-5、U-1~U-16、D-008 本章改名 24 处全部处理，逐条处理回复见下；同步产出 A-004 v0.3（§7 现状修正 + §4 补充条款草案，draft 待用户确认）。下一位行动人：**reviewer**（复核本轮统一修订）→ 用户确认定稿（含 U-3 删节方案、A-004 v0.3 两项待确认）。2026-09-23 reviewer 复核完成：R-1~R-5、U-1~U-16 逐项复核通过（证据见两处复核小节，含 T-008 容器实测与 GitHub/源码核查）；T-008 实测另发现 3 个本章不符项 E-1/E-2/E-3（show-layers 层名、meta-yocto-bsp 的 recipes-core、conf/ 清单省略标记），不属本轮评审意见范围，待 project-manager 复核 T-008 记录后转 writer 处理。2026-09-23 project-manager 复核 T-008 核查记录通过并安排：E-1~E-3 由 writer 在定稿确认前修订（T-006 范围内、依据 T-008 实测证据），reviewer 对三处修复做有界复核。下一位行动人：**writer**（修订 E-1~E-3）→ reviewer 有界复核 → **用户**确认定稿（含 U-3 删节方案、A-004 v0.3 两项待确认）。2026-09-23 writer 完成 E-1~E-3 定稿前修订并提交有界复核（受评正文：workspace/yocto/task02-1-把Yocto跑起来.md，Git 89ccb72，798 行，工作区干净；处理明细见下方"T-008 不符项处理"小节）。下一位行动人：**reviewer**（对 E-1~E-3 三处修复做有界复核）→ **用户**确认定稿（含 U-3 删节方案、A-004 v0.3 两项待确认）。2026-09-23 reviewer 有界复核通过：E-1~E-3 与当日容器重跑实测逐字一致，新增说明句事实正确，未引入新问题（明细见"T-008 不符项处理"复核小节）；chapter 1 全部评审问题闭环。下一位行动人：**用户**确认定稿（含 U-3 删节方案、A-004 v0.3 两项待确认）。2026-09-25 用户定稿通读中提出新意见 U-17（1.2.1 节 git:// 备选 💡 提示删除建议，详见用户意见小节）；下一位行动人：用户继续定稿通读，意见到齐后 writer 微调 → reviewer 有界复核 → 用户确认定稿。2026-09-25 用户定稿通读完毕：复查意见共 U-17~U-20 四条（删 git:// 提示、L7 大小写、内存边界句改写、产物提示对齐示例），另有 U-18/U-20 两项疑问已随登记作答；同日用户指示 T-009 由 reviewer 执行（实测结果回填完善书稿），故定稿顺序调整为：reviewer 执行 T-009 → PM 复核核查记录 → writer 一次处理（T-009 不符项 + U-17~U-20 + U-3 删节方案与 A-004 v0.3 确认项）→ reviewer 有界复核 → 用户确认定稿。另：2026-09-25 用户编辑器对 task02 自动格式化（4 处列表 `-`→`*` 松散风格、1.8 节 URL 加 `<>` 包裹；渲染效果不变、正文内容零改动），经用户指示提交，定稿候选版本随之更新；全书列表记号主流为 `-`（336 处）而 task02 现为 `*`（21 处），风格归一口径留待定稿微调时请用户确认。2026-09-25 用户口径："以最新版本为准"——书稿与实测存在版本漂移处，定稿修订时直接回填最新实测值：N-1 登录横幅 Poky 5.0.18→5.0.20、O-1 任务汇总行 4059→4073（T-009 实测，远程服务器 tiger，poky HEAD 77d1feb37e）；uname 行原有"以本地输出为准"注释保留不变，downloads 三个版本号（U-14 回填）经 T-009 实测相符无需动。2026-09-25 writer 定稿修订完成（U-17~U-20 四条复查意见、N-1/O-1 按"以最新版本为准"口径回填 5.0.20 与 4073、N-2 移除 bitbake.lock，A-004 v0.3 增补第三条款"git 分支名属代码标识符"；逐条明细见任务进展），提交复核。下一位行动人：**reviewer**（有界复核本次七处改动，重点确认 U-19 单任务内存量级口径）→ **用户**确认定稿（拍板三项：U-3 删节方案、A-004 v0.3 三条补充条款、全书列表风格归一口径）

#### reviewer 的意见
- 日期、评审依据与未覆盖项：2026-09-19。依据：A-004 体例约定 v0.2（approved）、D-001~D-006、T-006 修订说明；官方来源核查（poky scarthgap 分支 GitHub API 与源码、Yocto 5.0 参考手册变量术语表，2026-09-19）。未覆盖项：①未实机运行任何命令（本会话无 Linux 构建环境），所有来源核查均为静态/资料核查；②输出块中的实测数值（4059 任务数、Poky 5.0.18、内核 6.6.127、磁盘/内存数值等）未复核，属用户通读校验范围；③跨章一致性仅抽查 task04/task05 对本章的 5 处引用，未通读其他章节；④前言/序章未读。
- 结论：revise（R-1/R-2/R-3 需修订，其中 R-3 需先确认口径；R-4/R-5 为低severity项）
- 问题：
  - R-1（中，事实）｜位置：1.2.1 节 L148-160 `ls -1` 输出块｜依据与影响：poky scarthgap 实际顶层还有 `documentation/`、`contrib/`、`README.md`、`README.poky.md`、`README.hardware.md`、`MAINTAINERS.md`、`MEMORIAM`、`SECURITY.md`、`LICENSE*` 等条目（GitHub yoctoproject/poky scarthgap 分支，2026-09-19 核查），该输出块无 `# ... (省略)` 标记，读者照做会看到明显更多的条目，"Poky 顶层目录"认知不完整（`documentation/` 尤其值得一提）｜建议：补省略标记或列全；若只想列目录可改用 `ls -d */`｜原稿责任人：writer
  - R-2（中，技术因果）｜位置：1.6.2 节 L740-753（踩坑 2）｜依据与影响：叙事称"export 代理在 `source oe-init-build-env` 之后，导致环境变量没被 BitBake 继承"。但 `oe-init-build-env` 经 `scripts/oe-buildenv-internal` 末尾段无条件把 `http_proxy`、`https_proxy`、`no_proxy` 等并入 `BB_ENV_PASSTHROUGH_ADDITIONS` 并 export；BitBake 每次启动时按该白名单从当前 Shell 环境过滤（`bitbake/lib/bb/utils.py` `approved_variables()`，poky scarthgap，2026-09-19 核查）。同一 Shell 内先 source 后 export 代理变量，随后运行的 `bitbake` 同样可以拿到代理——先后顺序不构成该故障的机制。按错误模型讲解会误导读者排查真实代理问题｜建议：改写故障成因（例如：代理只设在浏览器/系统图形界面、在另一个终端 export、或写入 `~/.bashrc` 但当前 Shell 未 source），保留"先 export 再构建"的建议；或提供可复现的反例证据推翻本判断｜原稿责任人：writer
  - R-3（中，体例）｜位置：全章正文对话与行文引号（直引号 `"`，共 66 处）｜依据与影响：A-004 §7 约定"对话与正文引号用弯引号"，本章全部为直引号；抽查 task00、task03 同样全为直引号，即 A-004 §7"现状基本已如此"与全稿实际不符——这不是本章独有问题，而是约定的事实基础与执行时点问题｜建议：writer 提请用户确认口径——本章按约定机械替换为弯引号（并入本轮修订），或修订 A-004 §7 的现状描述并明确全书统一执行时点；本章评审结论在口径确认前维持 revise 中的本项｜原稿责任人：writer
  - R-4（低，数字）｜位置：1.5.1 节 L564 💡 提示｜依据与影响：提示称 procps-ng 的 `free -h` 会显示 `234Mi`，但与所引 busybox 输出 232996 KiB 不符（232996 KiB ≈ 227.5 Mi，`free -h` 应显示约 227/228Mi）｜建议：改为与 232996 KiB 一致的数值表述｜原稿责任人：writer
  - R-5（低，待确认）｜位置：1.7 节 L784-792 章末 `git tag chapter1` 指引｜依据与影响：A-004 v0.2 按用户指示移除了"章末 git tag 约定"（该事宜用户自行决定），正文仍教读者打 tag 并用 `git checkout chapter1` 回退，需确认是有意保留（作为读者操作建议）还是随约定移除｜建议：writer 提请用户确认后处理｜原稿责任人：writer
  - 改进建议（不阻断，供 writer 斟酌）：①L337"MACHINE 变量（MACHINE）""Machine 配置（Machine）"首释括号与中文名重复；②L581"tmpfs 容量约为 guest 物理内存的一半"与数值（约可用内存 227Mi 的一半）的表述可更精确；③L99 与 L748 的 `no_proxy` 取值不一致（含/不含 `.local`），建议统一。
- 已核查通过项（结论支撑）：标题层级 1×H1 + 8×H2 + 16×H3 + 0×H4，符合 A-004 §1 方案 A；L417 已改"那是 chapter 3 的事"，无残留旧式"第 N 章"引用；index.md 条目与本章一致；全章零 HTML 待验证注记，与 A-003"已实测干净区"记录一致；71 个代码块全部带语言标记（bash 38 / text 31 / bitbake 2），符合 A-004 §5；输出块标题与括号限定形式符合 §5，提示框三级符合 §6，耗时表述带依据符合 §8；L48 引用的 `Do not use Bitbake as root` 与 scarthgap `meta/classes-global/sanity.bbclass` 原文一致（来源核查通过，实机逐字核对留待 D-001 实测阶段）；`qemuarm64` 机器配置确由 OE-Core `meta/conf/machine/qemuarm64.conf` 提供（GitHub API 核查）；task04/task05 对本章的 5 处引用（show-layers、首次构建任务数、Native recipe、qemu-system-native、downloads 缓存）与本章内容一致。
- 作者处理回复（writer，2026-09-23；统一修订版本 Git 9772f9c）：
  - R-1：已处理。`ls -1` 输出块改为 poky scarthgap 顶层完整清单（21 项，含 `contrib/`、`documentation/`、各 README、LICENSE、MAINTAINERS.md、MEMORIAM、SECURITY.md，2026-09-23 GitHub API 逐名核对，按本章 en_US.UTF-8 locale 排序）；阿凯汇报台词补一句"`documentation/` 是官方文档的源码，其余顶层文件主要是许可和说明"。
  - R-2：已处理。采纳 reviewer 机制结论：故障成因改写为"代理在另一个终端窗口 export，运行 bitbake 的当前 Shell 里没有 `http_proxy`"（reviewer 建议成因之一）；删除"须在 `source oe-init-build-env` 之前 export"的错误模型，白名单段改为如实说明——`oe-init-build-env` 已将 `http_proxy`/`https_proxy`/`no_proxy` 并入 `BB_ENV_PASSTHROUGH_ADDITIONS`，BitBake 每次启动按白名单从当前 Shell 环境读取，与 source 先后无关；"先 export 再构建"的建议保留（同一 Shell 内）。改写后 1.6.2 自包含，吸收原 1.1.3 的代理内容（见 U-3）。
  - R-3：已处理（引号口径 2026-09-23 用户确认）。全章正文与对话直引号机械替换为弯引号，共 64 个字符（reviewer 所计 66 处中其余 2 个在行内代码 `http_proxy = "http://..."` 内，按口径保持 ASCII 不动）；脚本按行配对替换并做奇偶校验与残留断言，代码块/行内代码零改动。A-004 §7"现状基本已如此"描述已在 v0.3 中修正并写明执行时点口径（其余章节随 P3 逐章统一）。
  - R-4：已处理。`234Mi` 改为"约 `228Mi`"（232996 KiB ≈ 227.5 MiB）。
  - R-5：已处理（口径经 U-15 闭环=移除）。章末打 tag 叙事句、`git tag chapter1` 命令块与 💡 checkout 提示整段移除。
  - 改进建议：①L337 `MACHINE` 冗余首释已随 U-8 同族修正（变量不再给重复括号首释）；②L581 tmpfs 表述已精确化为"guest 内核可用内存的一半"；③L99 与 L748 的 `no_proxy` 不一致随 1.1.3 删除（U-3）自然消除，全章仅余 1.6.2 一处。
- 复核：reviewer，2026-09-23，复核版本 Git 9772f9c（792 行，工作区干净；HEAD 5e876db 与该文件 diff 为空）：
  - R-1：解决。输出块 21 项与 GitHub API（2026-09-23，全量 23 项含隐藏 .gitignore/.templateconf，`ls -1` 不显示）集合一致；T-008 容器实测（en_US.UTF-8）输出与书稿逐字一致、顺序一致；L271 汇报台词已补 `documentation/` 说明。
  - R-2：解决。1.6.2 故障成因已改写为"另一个终端窗口 export、当前 Shell 无 `http_proxy`"（L749）；L768 白名单机制说明与 scarthgap `scripts/oe-buildenv-internal` L110-114 源码一致（含 HTTP_PROXY http_proxy HTTPS_PROXY https_proxy NO_PROXY no_proxy）；"先 export 再构建"建议保留于同一 Shell 语境，错误先后顺序模型已删除。
  - R-3：解决。脚本化复核：代码块与行内代码之外正文直引号 0 处；弯引号 32 开 32 闭配对平衡共 64 字符；行内代码 `http_proxy = "http://..."`（L770）保留 ASCII 2 字符，代码块内 ASCII 不动，符合 2026-09-23 用户确认口径。
  - R-4：解决。L571 已改"约 `228Mi`"，232996 KiB ≈ 227.5 MiB 换算正确。
  - R-5：解决。章末打 tag 叙事句、`git tag chapter1` 命令块与 checkout 💡 整段移除，全章 grep "git tag" 零残留。
  - 三条改进建议：①冗余首释已消除（现 L345）；②tmpfs 表述已精确化为"guest 内核可用内存的一半"（L588）；③`no_proxy` 全章仅余 L755 一处，取值不一致已随 1.1.3 删除消除。
  - 结论：R-1~R-5 全部解决，复核通过；R-1/R-2 有 2026-09-23 GitHub API、源码与容器实测三重证据。U 系列复核见用户意见小节；T-008 容器实测新发现的 E-1/E-2/E-3 不属本轮评审意见范围，登记于 T-008。

#### project-manager 的意见
- 日期、评审依据与未覆盖项：2026-09-19。依据：T-006 任务记录与修订说明、A-002 v0.2、A-004 v0.2（approved）、D-001~D-006；核对 b83a631 提交 diff——改动为标题层级 1+8+20 处升级与 L417 旧式引用修正，与修订说明一致，改动未超出声明范围。未覆盖项：未逐行通读 chapter 1 正文，技术事实判断以 reviewer 意见为准；本意见限项目管理视角。
- 结论：pass（流程与记录维度；不覆盖 reviewer 的技术结论 revise，本轮综合结论以问题处理结果为准）
- 问题：无（项目管理维度无新增问题）。意见与安排：
  - 流程合规：作者自查修订→提交明确版本（b83a631，工作区干净）→评审者各自署名记录，符合 PROJECT_PROTOCOL 第 4.1 节；意见到齐前 writer 不动受评正文。
  - R-3（引号口径）与 R-5（章末 git tag 指引去留）属需用户确认的口径问题，按 2026-09-13 通读期协作约定由 project-manager 汇集转达用户；writer 在统一修订前取得口径再动笔。
  - 覆盖核对：reviewer 意见覆盖事实、技术因果、体例、数字四类；其未覆盖项②（输出块实测数值）属用户通读校验范围（D-003 学习维度），不构成评审缺口；R-2 涉及机制结论反转风险，writer 处理回复中需给出改写依据或反例证据。
  - 下一位行动人：用户确认 R-3/R-5 口径 → writer 统一修订 → reviewer 复核。
- 作者处理回复：暂无（PM 意见无需逐条处理，口径项随 R-3/R-5 处理）
- 复核：随 R-3/R-5 一并在复核阶段确认

#### 用户的通读意见（D-007）
- 日期与方式：2026-09-22 起，用户通读受评版本 b83a631，意见经 project-manager 会话汇集登记
- 意见：
  - U-1｜位置：1.1.1 节 L27-30 系统依赖安装命令块｜内容：多行续行（`\`）的单条 `sudo apt install` 格式不喜欢，要求改为每包一行的独立命令（`sudo apt install -y gawk` / `sudo apt install -y wget` / …），且各行按包名字母顺序排序；包集合不变｜处理：待 writer 统一修订时执行
  - U-2｜位置：1.1.1 节 L39-46 `whoami` 输出示例（连带 L296、L307 的 `/home/akai/...`）｜内容：用户疑问——示例输出中的用户名 `akai` 写法是否合适；project-manager 核查：全书无 "oops" 字样；本章存在体例并存——L45/L296/L307 用字面 `akai`，L388 起改用 `<your-username>` 占位（L415 有提示说明），两种体例宜统一｜处理：已闭环（2026-09-23 随 U-11 Dockerfile 口径）：示例用户名以 Docker 环境真实用户 `oops` 为准，字面 `akai` 路径与 `<your-username>` 占位统一替换；writer 统一修订时执行
  - U-3｜位置：1.1.3 节"网络代理配置（按需）"（L91-112）｜内容：用户感觉这一小节不太需要｜project-manager 核查：1.1.3 被本章 1.6.2 踩坑 2（代理未传入 BitBake，L725-769）回指依赖，reviewer R-2 又指出 1.6.2 的故障机制讲解有误需改写——两者同涉"代理"主线｜处理：writer 统一修订时一并提出处置方案（删除 1.1.3 并改写/精简 1.6.2，或保留最小提示），方案随试读版请用户确认
  - U-4｜位置：1.2.1 节 L124 clone 命令｜内容：`git clone -b scarthgap git://git.yoctoproject.org/poky.git` 的协议改为直接使用 https 开头（`https://git.yoctoproject.org/poky.git`）｜project-manager 核查：L127 💡 提示现以 https 为 git:// 的备选写法，主命令改 https 后该提示需同步翻转口径（https 为默认、git:// 为可选）｜处理：待 writer 统一修订时执行
  - U-5｜位置：1.2.3 节 L265 达哥（原老周，随 D-008 改名）台词｜内容：用户感觉"你把 `meta/`、`meta-poky/`、`meta-yocto-bsp/` 这三个都叫 **层（Layer）**……"不通顺｜project-manager 核查：别脚点在"你把……都叫"的主语错位——术语是达哥在定义，并非阿凯先这么称呼；且破折号后同位语"组织元数据的目录结构，可以叠加复用"与前句衔接生硬｜处理：writer 统一修订时润色该句（如改为"这三个都叫……"句式），保持术语首释功能不变
  - U-6｜位置：1.3 节 L284 🔥 提示（`source` vs `./` 执行 oe-init-build-env）｜内容：用户感觉"用子进程执行的话这些改动不会传回来"讲得不清楚｜project-manager 核查：技术要点本身正确（子进程修改的环境变量不影响父 Shell），但"传回来"的对象不明——没说清是"不会反映到当前 Shell"，也缺少可观察后果（`./` 执行后当前 Shell 的 `PATH` 里没有 bitbake，后续命令直接找不到）｜处理：writer 统一修订时改写该句，点明影响对象与可观察后果
  - U-7｜位置：1.3.2 节 L327 叙事句｜内容：用户感觉"阿凯打开 `local.conf`，发现默认的 `MACHINE` 是 `qemux86-64`。他想起 tiger 是 ARM 的，但本章目标是 `qemuarm64`，于是跑来问老周"不清楚｜project-manager 核查：逻辑关系混乱——"但"字前后并非对立（qemuarm64 本身也是 ARM64），阿凯真正的纠结（该不该直接设成 tiger-aarch64）要靠下一句台词才补上；"想起 tiger 是 ARM 的"与决策的关系也没说透｜处理：writer 统一修订时改写，让阿凯的疑问在叙事里直接可见（默认 x86 不对→想到自家 tiger→但本章先用官方 qemuarm64 练手，拿不准来问），与后续对话衔接
  - U-8｜位置：1.3.2 节 L341-347 变量释义列表（通病，需全章排查同类）｜内容：用户发现格式不统一的通病——同一段列表里有的用粗体中文名首释（**下载目录（DL_DIR）**），有的只用行内代码块（`BB_NUMBER_THREADS`）；且括号内英文与实际变量对不上（**Sstate 缓存（Sstate）** 的括号既不是中文对照也不是真实变量 `SSTATE_DIR`，大小写也对不上）｜project-manager 核查：违反 A-004 §4（approved）两条规则——①首释应"中文（English）"且后文用中文名，本条列表两种格式混用；②变量名应英文原样加反引号、不改大小写，"（Sstate）"四不像。A-004 未明确"变量是否给中文名首释"的细则，存在约定空白；reviewer 改进建议①（L337"MACHINE 变量（MACHINE）"重复）属同一家族｜处理：writer 统一修订时按 A-004 §4 统一该列表及全章同类处，并就"变量首释格式"提出 A-004 补充条款草案，请用户确认后生效
  - U-9｜位置：1.3.2 节 L339 叙事句（连带 L351 代码注释同一句式）｜内容：用户感觉"老周让他在原有 `local.conf` 末尾追加或修改以下几项"中"追加或修改"很怪｜project-manager 核查：别脚点在两个动作被揉在一起且与位置矛盾——"追加"才发生在末尾，"修改"发生在变量已存在的原行（如 MACHINE 默认行在文件中部且被注释）；L352 注释其实已把两种情况说对（MACHINE 行改默认值，其余已存在则取消注释并修改），L339/L351 的表述却含糊｜处理：writer 统一修订时拆开两种情况表述（已存在的行原地修改/取消注释，不存在的在末尾追加），L339 与 L351 同步
  - U-10｜位置：1.3.2 节 L377 💡 提示（BB_NUMBER_THREADS / PARALLEL_MAKE 取值建议）｜内容：用户没看懂"设成你 CPU 物理核心数或稍多一点"，疑问是否应为"稍少一点"｜project-manager 核查："稍多一点"是常见经验口径（编译含大量 I/O 等待，任务数略多于核心数可填满 CPU 空隙），原文方向大概率有意为之，但**缺少理由**，读者无法判断方向；后半句"内存不足宁可设小"是另一方向的边界，两者并存更需解释｜处理：writer 统一修订时保留"稍多一点"方向并补上理由；如 writer 认为口径本身需复核，交 reviewer 确认后定稿
  - U-11｜位置：1.4 节 L386-392 bblayers.conf 示例块（连带全章 `<your-username>` 占位写法与 U-2）｜内容：用户指示——示例中的 `<your-username>` 占位替换为实际环境目录；用户计划通过 Dockerfile 固化环境｜project-manager 核查：这同时解决了 U-2 的体例并存疑问——Docker 固化环境后，示例写具体路径即为读者真实所见，占位写法失去存在必要；全书其余章节的 `<your-username>` 同类占位应同口径处理（P3 各章修订时覆盖）。待明确项：Dockerfile 的用户名与路径取值（建议与叙事一致用 `/home/akai/workspace`）、Dockerfile 由谁编写及存放位置（建议作为随书资料纳入仓库）｜处理：已闭环（2026-09-23 用户提供 Dockerfile，存 projects/book-yocto/workspace/docker/dockerfile 并入库（位置为用户指定：项目资料放 yocto/ 同级））：用户名 oops、家目录 /home/oops、主机名 tiger；writer 统一修订时本章按真实环境值执行，全书其余章节同口径随 P3 覆盖，全书口径记入 A-004 补充或后续决定
  - U-12｜位置：1.3.3 节 L417 达哥台词｜内容：用户感觉"本章先不讲层优先级和冲突"中"优先级和冲突"出现得唐突｜project-manager 核查：两个概念此前全章未曾出现，读者没有附着点；但紧邻的 show-layers 输出（L410-412）每行末尾的数字列正是层优先级——台词若锚住这个可见细节（如"每行最后那个数字就是优先级"）再预告 chapter 3，就不唐突反而成伏笔｜处理：writer 统一修订时改写该句，锚定输出中的优先级数字列
  - U-13｜位置：全章"Sstate"概念名大小写（L342、L362、L454、L668 共 4 处；通病与 U-8 同族）｜内容：用户感觉"Sstate 缓存"这种名称大小写有问题、看着怪｜project-manager 核查：Yocto 官方写法为 shared state（sstate），概念名约定俗成小写"sstate"；`SSTATE_DIR`、`sstate-cache`、`sstate.bbclass` 等变量/目录/类名按 A-004 §4 原样保留反引号写法没有问题——要改的是行文中的概念名"Sstate"｜处理：writer 统一修订时概念名统一为"sstate 缓存"（首释"共享状态缓存（sstate）"），并纳入 U-8 的 A-004 补充条款（概念名大小写遵循官方写法）
  - U-14｜位置：1.5.2 节 L637-641 downloads 目录输出示例（全章同类 `<版本号>` 占位一并排查）｜内容：用户认为 `busybox-<版本号>.tar.bz2` 这类版本号占位符不好，要求直接使用真实环境的版本号｜project-manager 核查：与 U-11（Dockerfile 固化环境）同向——环境固化后示例即可写真实版本；注意 scarthgap 分支会移动，要版本号稳定需 Dockerfile 固定 poky 的具体提交（pin commit），取值随 D-001 实测回填时从固化环境抄录｜处理：writer 统一修订时先将本节改为真实版本号（若 Dockerfile 尚未就绪则标记随 U-11 环境就位后回填），全书同类占位同口径
  - U-15｜位置：1.7 节 L784-792 章末打 tag 动作（叙事句 + `git tag chapter1` 命令块 + 💡 checkout 提示）｜内容：用户指示——把打 tag 的动作去掉｜**此条同时闭环 reviewer R-5 的口径问题（移除）**；与 A-004 v0.2"章节 git tag 事宜不纳入约定"一致｜全书联动影响（待用户确认范围）：前言"每章末尾都有 git tag"的读法承诺、附录 B/C 的 tag 归属总表、其余各章章末的 git tag 动作——若全书统一去除需一并修订；当前先按本章范围登记｜处理：writer 统一修订时移除本章 L784-792 相关内容；全书范围待用户确认后由 project-manager 登记批量任务
  - U-16｜位置：1.8 节 L798-801 延伸阅读四条官方链接｜内容：用户要求对 Yocto 官方链接做实际检查｜project-manager 核查：2026-09-22 以 `curl -L` 实测四条链接 HTTP 状态与页面 `<title>`，全部 200 且标题与文中描述相符——①`docs.yoctoproject.org/5.0/brief-yoctoprojectqs/index.html` → "Yocto Project Quick Build — The Yocto Project 5.0 documentation"；②`/5.0/ref-manual/variables.html` → "12 Variables Glossary"；③`/5.0/ref-manual/structure.html` → "4 Source Directory Structure"；④`/bitbake/2.8/` → "BitBake User Manual — Bitbake 2.8 documentation"。URL 中版本号（5.0 / 2.8）与本书目标版本（scarthgap 5.0、BitBake 2.8）一致｜处理：本章无需修订；全书其余章节的延伸阅读链接未逐个实测，建议 P3 各章修订时按同法（curl 状态码 + 标题核对）逐章核查，由 project-manager 在相应任务中登记要求
  - U-17｜位置：1.2.1 节 L124 💡 提示（git:// 备选写法；定稿候选版 Git 89ccb72 的复查通读意见，2026-09-25）｜内容：用户感觉"如果公司网络只允许 `git://` 协议出口，可以把地址换回 `git://git.yoctoproject.org/poky.git`。两种协议最终拿到的代码完全一致"这条提示没必要加｜project-manager 核查：该提示是 U-4 口径翻转的残留——受评版主命令用 git://、https 为备选；U-4 后主命令已改 https，提示翻转为 git:// 备选。但其前提"公司网络只允许 git:// 出口"现实中几乎不存在：git:// 走未加密的 9418 端口，恰是企业防火墙最常封禁的，https（443）才是普遍放行的——真实的高频故障（git:// 被封）已由"https 作默认主命令"无声覆盖，无须行文；T-008 容器实测 https 克隆成功（1m48s）亦佐证默认路径可用。删除后本章 git:// 零出现，无回指依赖，"两种协议代码一致"这一事实随提示一并消失无损失。用户直觉成立，建议删除整行｜全书联动（非本章范围）：task07 L111、task14 L638-662 的 CI 脚本仍以 git:// clone poky/meta-arm，与 U-4 口径不一，随各章 P3 修订轮统一为 https，由 project-manager 在相应任务登记｜处理：待 writer 定稿微调时删除 L124 整行提示（用户定稿意见如仅此一条，微调 + reviewer 有界复核后即定稿）
  - U-18｜位置：全章 scarthgap 大小写（本章 7 处：L7、L24、L118、L121、L137、L542、L790；定稿候选版 Git 89ccb72 复查通读意见，2026-09-25）｜内容：用户疑问——git clone 的分支是 `scarthgap`，但文中某些地方写 Scarthgap，大小写混用有关系吗｜project-manager 核查：**技术上无影响**——命令与输出中的 `scarthgap` 小写就是分支本名（L121 命令、L137 `git branch` 输出均正确），不会因大小写出错。**体例上可理顺**，规则与 A-004 已有约定同族：指 git 分支（代码标识符）→ 反引号+小写 `scarthgap`（§4 原样大小写）；指发行版/版本名（概念名）→ Scarthgap 大写（官方写法，docs.yoctoproject.org 作 "Yocto Project 5.0 Scarthgap"；与 U-13 的"概念名大小写遵循官方写法"补充条款同族）。本章逐处核对：L121/L137/L118（分支）与 L24/L542/L790（发行版）均各归其位 ✅；**唯一口径不齐的是 L7 达哥台词"Scarthgap 分支"——指分支却用了发行版大写**，建议改为"`scarthgap` 分支"｜全书为面级现象：Scarthgap 54 处（15 文件）+ scarthgap 31 处，随各章 P3 修订轮按同规则逐章统一；建议 A-004 v0.3 §4 补充条款增列"git 分支名属代码标识符，行文引用用反引号+原样大小写"｜处理：writer 定稿微调时改 L7 一处；A-004 条款增补随 v0.3 一并请用户确认
  - U-19｜位置：1.3.2 节 L397 💡 提示末句（"反方向的边界是内存……"；U-10 改写后的文本；定稿候选版 Git 89ccb72 复查通读意见，2026-09-25）｜内容：用户读"反方向的边界是内存：内存不足时宁可设小一点，否则并行编译会把机器卡死"有疑惑，判断读者也会有｜project-manager 核查：三处疙瘩——①"反方向的边界是内存"比喻压缩过度："反方向"需读者回溯"设多一点"的方向，"边界是内存"把方向比喻与约束条件揉在一起（内存不是边界，内存不足才是触发条件）；②因果链断环：没说清任务数与内存的关系——关键是**每个并行编译任务都占内存**（C++ 单文件编译峰值可达 1~2 GB 量级），任务数 × 单任务内存超过物理内存时系统 swap 甚至 OOM，外在表现才是"卡死"，缺了这环"否则卡死"只是断言；③"宁可设小一点"对象不明（设小哪个/相对于什么——相对于按核心数设的值）｜处理：writer 定稿微调时改写末句，把"任务数上限由内存决定"的因果链补出（每个并行任务吃内存→超额→swap/OOM→整机卡死），拆开压缩比喻、点明"设小"的对象；技术口径（单任务内存量级、经验法则）如有不确定交 reviewer 确认
  - U-20｜位置：1.4 节 L503 💡 提示（deploy 产物关键文件）与 L494-501 输出示例（定稿候选版 Git 89ccb72 复查通读意见，2026-09-25）｜内容：用户指示——此处需与前面输出示例在内容与先后顺序上保持一致｜project-manager 核查：两处不一致——①顺序：示例按 `Image` → `ext4` → `qemuboot.conf` → `manifest` 列出，提示却以 ext4 → `Image` → qemuboot 为序；②文件名形态：示例中 qemuboot.conf 为全名 `core-image-minimal-qemuarm64.rootfs-<时间戳>.qemuboot.conf`，提示只写后缀 `.qemuboot.conf`，而同句 ext4 又带 `<时间戳>` 全名，两种形态混用｜处理：writer 定稿微调时按示例统一——关键文件顺序改为 `Image`（内核镜像）→ `core-image-minimal-qemuarm64.rootfs-<时间戳>.ext4`（根文件系统镜像）→ `core-image-minimal-qemuarm64.rootfs-<时间戳>.qemuboot.conf`（runqemu 启动配置），文件名形态与示例逐字一致
- （受评版 b83a631 通读 2026-09-23 已完毕；U-17 起为定稿候选版 Git 89ccb72 的复查意见，随用户定稿通读追加）
- 作者处理回复（writer，2026-09-23；统一修订版本 Git 9772f9c）：
  - U-1：已处理。改为 `sudo apt update` + 每包一行独立 `sudo apt install -y <包名>`，24 个包按包名字母序排列，包集合不变；配套叙事"一口气装上"改为"照着清单逐个装上"。
  - U-2：已处理（随 U-11 口径）。`whoami` 输出 `akai`→`oops`，L296/L307 两处 `/home/akai/...`→`/home/oops/...`；全章字面 `akai` 与 `<your-username>` 占位清零（脚本残留断言通过），统一为固化环境真实值。
  - U-3：已处理（处置方案：删除 1.1.3，代理内容并入 1.6.2 自包含改写——随 R-2 一并完成）。1.1.3 为 1.1 最后一节，删除后无节号变动；全书 grep 无其他章节引用 1.1.3，本章末尾指向"踩坑 2"的 ⚠️ 随节一并移除。方案按约定随试读版请你确认。
  - U-4：已处理。clone 主命令改为 `https://git.yoctoproject.org/poky.git`；💡 提示口径同步翻转（`git://` 为备选写法）。
  - U-5：已处理。改为"`meta/`、`meta-poky/`、`meta-yocto-bsp/` 这三个都是 **层（Layer）**：组织元数据的目录结构，可以叠加复用"，主语错位与破折号衔接问题解决，术语首释功能保留。
  - U-6：已处理。🔥 改写点明影响对象与可观察后果：子进程对环境变量的改动不会反映回当前 Shell，结果是当前 Shell 的 `PATH` 里没有 `bitbake`，下一条命令直接提示找不到。
  - U-7：已处理。叙事改写为"默认 `qemux86-64`（x86）跟 tiger 的 ARM 对不上→想改 tiger 机器名→但本章说好先用官方 `qemuarm64`→拿不准来问"，疑问在叙事里直接可见，与后续台词衔接。
  - U-8：已处理。变量释义列表统一为 **中文名（`变量`）** 格式；全章同族一并修正：L337 `MACHINE` 冗余首释、`local.conf`/`bblayers.conf` 冗余括号、`（BBLAYERS）`、`（bitbake-layers）`、`（core-image-minimal）`、`（oe-init-build-env）` 括号内补反引号。"变量首释格式"补充条款草案已写入 A-004 v0.3 §4，待你确认后生效。
  - U-9：已处理。叙事句与 local.conf 注释同步改为"已存在的变量在原行修改/取消注释，没有的追加到文件末尾"，追加与修改两个动作拆开，与 L360 注释的实际情况一致。
  - U-10：已处理。保留"稍多一点"方向并补理由（编译大量时间等磁盘/网络 I/O，任务数略多于核心数可填满 CPU 空隙），内存不足设小作为反方向边界单独说明。
  - U-11：已处理。`bblayers.conf` 示例与 show-layers 输出全部回填 `/home/oops` 真实路径（输出块按真实列宽重新对齐）；原占位 💡 改写为"示例取自配套固化构建环境（用户 `oops`、家目录 `/home/oops`、主机名 `tiger`）"。同步核对：1.1.1 依赖清单与 Dockerfile 包集合无冲突——Dockerfile 提供基础环境（build-essential/git/wget/locales/python3 等），本章清单为 Yocto 构建必需超集（gawk、diffstat、texinfo、chrpath 等由其补充），pip 经 Dockerfile get-pip 与本章 `python3-pip` 并存不矛盾。全书其余章节同口径随 P3 覆盖。
  - U-12：已处理。台词锚定 show-layers 输出每行末尾的数字列——"注意每行最后那列数字——那就是层的优先级"，再预告 chapter 3。
  - U-13：已处理。4 处概念名"Sstate"统一为"sstate"（首释"共享状态缓存（sstate）"于 1.3.2 变量列表，1.5.2 处改为引用"1.3.2 说过的 sstate 缓存"）；`SSTATE_DIR`、`sstate-cache` 等代码写法不动。概念名大小写规则已纳入 A-004 v0.3 §4 补充条款草案。
  - U-14：已处理。downloads 示例改为真实版本号 `busybox-1.36.1.tar.bz2`、`curl-8.7.1.tar.xz`、`gcc-13.4.0.tar.xz`（2026-09-23 poky scarthgap 配方核查：busybox_1.36.1.bb、curl_8.7.1.bb、gcc-13.4.inc PV=13.4.0）；保留"版本号随上游更新而变化"的说明，D-001 实测回填时再从固化环境逐字核对。`<时间戳>` 为每次构建必然不同的值，非版本号占位，保留原占位及其 💡 说明。
  - U-15：已处理。章末打 tag 叙事句、命令块、checkout 💡 整段移除（同 R-5）。全书联动项（前言读法承诺、附录 B/C tag 归属表、其余各章章末动作）待你确认范围后由 project-manager 登记批量任务。
  - U-16：无需修订（project-manager 2026-09-22 实测四条链接 HTTP 200 且标题相符）。其余章节链接的逐章核查建议请 project-manager 在 P3 任务中登记。
- 复核：reviewer，2026-09-23，复核版本 Git 9772f9c（792 行）。逐项结果：
  - U-1：解决。24 包逐条独立命令、按包名字母序（程序化核验 sorted 通过）；包集合与受评版 b83a631 完全一致（24/24 无增删）；T-008 容器内逐条安装全部 rc=0。
  - U-2：解决。`whoami` 输出 akai→oops，全章字面 akai 由 4 处清零（grep 复核）；T-008 实测 whoami=oops、HOME=/home/oops、hostname=tiger，三者一致。
  - U-3：解决（删节方案按约定待用户随定稿确认）。1.1.3 已删除，全仓 grep "1.1.3" 零残留；1.6.2 自包含改写完成（机制正确性见 R-2 复核）。
  - U-4：解决。clone 主命令已改 https（L121），💡 口径翻转为 git:// 备选（L124）；T-008 实测该 https 地址克隆成功（1m48s）。
  - U-5：解决。L273 改为"这三个都是 **层（Layer）**：组织元数据的目录结构，可以叠加复用"，主语错位与衔接问题消除，术语首释功能保留。
  - U-6：解决。L292 已点明影响对象（当前 Shell）与可观察后果（`PATH` 里没有 `bitbake`，命令找不到）。
  - U-7：解决。L335 叙事改为"默认 `qemux86-64` 与 tiger 的 ARM 对不上→想改 tiger 机器名→本章先用官方 `qemuarm64`→拿不准来问"，疑问在叙事内可见，与后续台词衔接。
  - U-8：解决。L349-354 变量列表统一为 **中文名（`变量`）**；全章 grep 无（MACHINE）（BBLAYERS）（Sstate）等旧式冗余/失配括号残留；A-004 v0.3 §4"首释中代码性标识加反引号"补充条款草案已就位（待用户确认）。
  - U-9：解决。L347 叙事与 L359-360 注释已拆分"原行修改/取消注释"与"末尾追加"两种情况。
  - U-10：解决。L385 保留"稍多一点"并补磁盘/网络 I/O 理由，内存反向边界单独说明。
  - U-11：占位回填部分解决。bblayers.conf 示例与 show-layers 路径已回填 `/home/oops`（T-008 实测 bblayers.conf 逐字一致）；但"输出块按真实列宽重新对齐"的声明经 T-008 实测不成立——show-layers 真实输出层名为 `core/yocto/yoctobsp`、列宽亦不同，已登记为 T-008 不符项 E-2 待 writer 处理。U-11 本项（`<your-username>` 占位清零，grep 复核 8→0）复核通过。
  - U-12：解决。L424 台词已锚定"每行最后那列数字"；T-008 实测优先级列均为 5，锚点成立。
  - U-13：解决。全章"Sstate"零残留（grep 复核）；首释"共享状态缓存（sstate）"在 L350，L675 改为引用 1.3.2；`SSTATE_DIR` 等代码写法未动；A-004 v0.3 §4 概念名大小写条款草案已就位（待用户确认）。
  - U-14：解决。busybox-1.36.1 / curl-8.7.1 / gcc-13.4.0 与 poky scarthgap 配方逐一相符（2026-09-23 GitHub 核查：busybox_1.36.1.bb、curl_8.7.1.bb、gcc-13.4.inc PV="13.4.0"）。
  - U-15：解决。章末 tag 动作整段移除（证据同 R-5 复核）。
  - U-16：无需修订，复核确认。2026-09-23 reviewer 复测四条链接均 HTTP 200，页面 `<title>` 与文中描述相符（Quick Build / Variables Glossary / Source Directory Structure / BitBake User Manual 2.8）。
  - 结论：U-1~U-16 全部按处理回复落实，复核通过；U-3 删节方案与 A-004 v0.3 两项补充条款按约定留待用户定稿时确认；U-11 附 T-008 E-2 遗留（不属 U-11 本身）。

#### T-008 不符项处理（E-1~E-3，定稿前修订）
- 安排来源与日期：2026-09-23 project-manager 复核 T-008 核查记录通过后安排——E-1~E-3 由 writer 在定稿确认前修订（T-006 范围内、依据 T-008 实测证据），reviewer 对三处修复做有界复核
- 修订版本：Git 89ccb72（798 行，工作区干净）；证据来源：[T-008 核查记录](artifacts/work-records/t008-chapter1-env-check.md) 第二节实测原文
- 逐条处理（writer，2026-09-23）：
  - E-1：已修复。1.2.3 节 `ls meta-yocto-bsp/` 输出块移除实际不存在的 `recipes-core`，按实测改为完整清单 7 项（conf、lib、README.hardware.md、recipes-bsp、recipes-graphics、recipes-kernel、wic），列全后不再需要省略标记。
  - E-2：已修复。1.3.3 节 `show-layers` 输出块按核查记录实测原文逐字改写（层名 `core`/`yocto`/`yoctobsp`，104 字符分隔线与列宽，脚本字节级取自记录）；输出块后新增一句层集合名与目录名对应说明（`core` 即 `meta`，`yocto` 即 `meta-poky`，`yoctobsp` 即 `meta-yocto-bsp`）。U-12 台词锚点（每行末尾数字列=优先级）与 U-11 路径回填均不受影响（优先级均为 5、路径不变）。
  - E-3：已修复。1.3.1 节 `ls $BUILDDIR/conf/` 输出块列全实测 5 个文件（补 conf-notes.txt、conf-summary.txt），按字母序，不再缺项亦无需省略标记。
- 复核：reviewer，2026-09-23，复核版本 Git 89ccb72（798 行，工作区干净；HEAD 53640a9 与该文件 diff 为空）。范围限 E-1~E-3 三处输出块及新增对应说明：
  - E-1：落实。书稿块与当日容器重跑 `ls meta-yocto-bsp/` 输出逐字一致（conf、lib、README.hardware.md、recipes-bsp、recipes-graphics、recipes-kernel、wic，7 项完整、为 en_US.UTF-8 实测序）；列全后移除省略标记正确。
  - E-2：落实。书稿块与当日容器重跑 `bitbake-layers show-layers` 输出逐行等长且逐字一致（102/104/95/95/95 字符）；新增说明句事实正确——层名取自各层 `conf/layer.conf` 的 BBFILE_COLLECTIONS（实测 meta→"core"、meta-poky→"yocto"、meta-yocto-bsp→"yoctobsp"）；U-12 优先级锚点（末列数字均为 5）与 U-11 路径回填不受影响，确认成立。
  - E-3：落实。书稿块与当日容器 `ls $BUILDDIR/conf/` 输出逐字一致（bblayers.conf、conf-notes.txt、conf-summary.txt、local.conf、templateconf.cfg 共 5 项完整），无省略标记正确。
  - 新问题排查：89ccb72 书稿 diff 仅触及上述三处（13 增 7 删）；全章引号复查正文直引号 0 处、弯引号 32 开 32 闭平衡；1.2.3 其余输出块省略标记保留完好；未引入新问题。
  - 结论：E-1~E-3 修复全部落实，有界复核通过。chapter 1 第 1 轮评审全部问题（R-1~R-5、U-1~U-16、E-1~E-3）均已处理并复核闭环，可提交用户确认定稿（U-3 删节方案与 A-004 v0.3 两项补充条款按约定随定稿确认）。

#### 定稿微调复核（U-17~U-20、N-1/N-2、O-1，reviewer 有界复核）
- 复核人与日期：reviewer，2026-09-25。复核版本：Git 92ede7e（816 行，工作区干净；chapter 1 相对 89ccb72 的内容改动即本次定稿微调，ff9c794 为编辑器格式化、渲染不变）。
- 复核范围与依据：限 U-17~U-20、N-1/N-2、O-1 七处改动；依据 T-006 登记的处理口径、T-009 核查记录实测值、2026-09-25 用户口径（版本漂移以最新实测值为准）。
- 逐项结果：
  - U-17：落实。git:// 备选提示整行删除，全章 grep `git://` 零残留。
  - U-18：落实。L7 已改 `` `scarthgap` 分支 ``；全章 8 处复查：分支语境（L7/L118/L121/L135）小写、发行版语境（L24/L532/L544/L791）Scarthgap，各归其位。
  - U-19：落实，技术口径确认通过。改写后因果链完整（每个并行任务各占内存→任务数×单任务内存超物理内存→swap/OOM→整机卡死），"设小"对象已点明（比核心数还小）；"编译大型 C++ 文件单任务峰值 1~2 GB 量级"的表述为带"可达/量级"上限的保守口径，与 GCC 编译大型 C++ 翻译单元的实际内存行为相符，可作为经验法则成立。
  - U-20：落实。💡 关键文件顺序与文件名形态与上方输出示例逐字对齐（`Image` → `.ext4` 全名 → `.qemuboot.conf` 全名）。
  - N-1：落实。横幅回填实测值 5.0.20（与 T-009 实测逐字一致），块后新增漂移 💡，与同页 uname 行注记口径一致。
  - N-2：落实。`bitbake.lock` 已移除，输出块 6 项与 T-009 构建完成后实测清单逐字一致。
  - O-1：落实。任务汇总行回填 4073（与 T-009/T-008 两处实测互证），保留首次从零形态 `0 didn't need to be rerun`（与本章首次构建叙事一致），块后新增漂移 💡 并点明 `all succeeded` 为成功标志；与 1.4.1"4000 多个任务"表述不冲突。
- 新问题排查：全章正文（剔除代码块与行内代码）直引号 0 处、弯引号 32 开 32 闭配对平衡；`git://`、`4059`、`5.0.18`、"反方向"零残留；两条新增 💡 的级别用法符合 A-004 §6。
- 改进观察（不阻断，不本轮处理）：1.4.3 新增漂移 💡（L483）行文用 bare 小写 `scarthgap`，而 1.5.1 新增 💡（L532）用 Scarthgap——同批新增的两处注记口径不齐（按 U-18 规则，"点版本更新"指发行版系列时宜用 Scarthgap），建议下次触及该章时顺手统一。
- 结论：七处改动全部落实，复核通过，未引入新问题。chapter 1 评审与实测核查问题至此全部闭环。下一位行动人：**用户**确认定稿，定稿时三项一并拍板：①U-3 删节方案；②A-004 v0.3（§7 修正 + §4 三条补充条款）；③全书列表风格归一口径。

## T-007：全书人物"老周"更名"达哥"（chapter 1 以外章节）
- 负责人：writer
- 状态：completed（2026-09-25 project-manager 复核通过）
- 授权来源与日期：D-008（2026-09-21 用户确认）：全书人物"老周"更名"达哥"。
- 目标与范围：workspace/yocto/ 中除 task02（chapter 1，并入 T-006 本轮统一修订）外的 18 个文件共 381 处"老周"更名为"达哥"（登记时 grep 计数，执行时以实际为准）；只改称呼，不改人物关系、语气与叙事语义；台账与历史成果中的"老周"不改。
- 输入与依赖：D-008；书稿当前版本。与 T-006 评审轮不冲突（不动 chapter 1 受评正文）；与其他章节的用户通读校验并行时，按文件逐个提交以便追溯。
- 优先级：未设定
- 完成条件与确认方式：18 个文件全部处理，全仓 grep "老周" 在书稿目录零残留（证据写入任务）；改动语义中性由 writer 自查，project-manager 复核 grep 证据与抽查上下文；如需逐章过审，随各章 P3 评审轮覆盖。
- 进展：2026-09-21 任务登记。2026-09-25 writer 会话执行完毕：替换前按出现次数统计共 381 处，与登记一致；上下文抽查确认全部为人物称呼（对话署名与叙事指代），无语义风险；逐文件 sed 替换并逐文件提交（8679147 之后 18 个提交，ae9052c 起至 bc6fa78，每提交信息含该文件实际处数）；首轮曾把行数误作处数写入 3 个提交信息，已 reset 重做修正。task02（chapter 1）未被触及，与 T-006 受评正文隔离成立。
- 成果与验证证据：18 个文件更名完成，合计 381 处（逐文件：14/36/24/26/27/34/28/19/34/18/22/10/13/15/17/26/17/1）；`grep -ro "老周" workspace/yocto` 残留为 0；Git 提交 ae9052c…bc6fa78 共 18 个可逐文件追溯。语义中性自查通过（纯称呼替换）。
- 阻塞与下一位行动人：无。2026-09-25 project-manager 复核通过：①grep 按出现次数复核——书稿目录 `老周` 零残留；`达哥` 合计 405 处 = T-007 十八文件 381 处（逐文件与提交信息处数全部一致）+ task02 24 处（T-006 改名结果），与原登记总数 405 吻合；②上下文抽查（task10 开场对白、task15 L336、task16 L751、task17 L546 等）称呼自然、语义中性，一行两处均为"……达哥。达哥……"式自然对话；③task02 未被 T-007 提交触及（提交区间 ae9052c…bc6fa78 不含 task02），与 T-006 隔离成立。逐章过审随各章 P3 评审轮覆盖。
- 更新日期：2026-09-25

## T-008：真实环境运行核查 chapter 1 环境信息（Docker 容器实测）
- 负责人：reviewer
- 状态：completed
- 授权来源与日期：2026-09-23 用户在 project-manager 会话指示："我想找个成员在真实的环境上运行一下，看看书稿中的环境信息是否能和真实环境对的上"；项目经理按 reviewer 岗位 scope（核查命令、配置与实验步骤准确性）安排。同日用户确认 Docker 环境可用并解除阻塞。
- 目标与范围：以入库的 projects/book-yocto/workspace/docker/dockerfile 构建镜像并启动容器，在容器内按 chapter 1（workspace/yocto/task02-1-把Yocto跑起来.md，统一修订后的最新版本）逐步实际运行命令，核对书稿环境信息与真实环境是否一致：系统依赖包清单与安装结果（1.1.1）、用户名/家目录/主机名提示符（oops、/home/oops、tiger）、`source oe-init-build-env` 行为、目录结构与版本号输出等；如实记录每条一致/不符及证据。只核查与记录，不修改书稿正文。
- 输入与依赖：workspace/docker/dockerfile；chapter 1 最新版本（建议在 T-006 统一修订完成后执行，使核对对象为回填后的真实值；若提前执行则按当前版本核对并标注）；本机可用的 Docker 环境。
- 优先级：未设定
- 完成条件与确认方式：产出逐条核查记录（一致/不符 + 命令与输出证据），不符项按评审问题格式登记位置、依据与影响；记录经 project-manager 复核后，不符项转 writer 处理（随 T-006 修订或另开任务）。
- 进展：2026-09-23 任务登记。环境核查：本机 Git Bash 与 Windows PATH 均无 docker 命令（CLI 实际位于 C:\Users\YinZh\AppData\Local\Programs\DockerDesktop\resources\bin\docker.exe）。2026-09-23 用户确认环境可用，实测 Docker Client/Server 29.8.0 正常；镜像 embedded:dev 已由该 dockerfile 构建，容器 books 存在（Exited 2 天，`docker start books` 后按用户给出的 `docker exec -it books /bin/bash` 进入）。阻塞解除，转 todo。2026-09-23 reviewer 会话执行完毕：`docker start books` 恢复容器后以 `docker exec` 逐条执行 chapter 1 统一修订版（Git 9772f9c）环境相关命令——24 个依赖包逐条 `sudo apt install -y` 全部 rc=0；whoami/HOME/hostname=oops、/home/oops、tiger 与书稿一致；locale 全项 en_US.UTF-8；`git clone -b scarthgap https://...` 成功（1m48s）、`git branch` 为 `* scarthgap`；`ls -1` 顶层 21 项与书稿逐字一致（兼作 T-006 R-1 实测证据）；`source oe-init-build-env` 后 PWD/BUILDDIR/which bitbake 三项与书稿一致；bblayers.conf 逐字一致；默认 `MACHINE ??= "qemux86-64"` 与"保留 debug-tweaks 默认"确认；BitBake 2.8.1。发现 3 个不符项（E-1/E-2/E-3）与 2 个观察项（O-1/O-2），逐条登记于核查记录。未修改书稿正文。
- 成果与验证证据：[T-008 chapter 1 环境核查记录](artifacts/work-records/t008-chapter1-env-check.md)——14 项一致（含实测输出证据）、3 项不符（E-1：1.2.3 输出块列出实际不存在的 meta-yocto-bsp/recipes-core；E-2：1.3.3 show-layers 输出层名实为 core/yocto/yoctobsp 且列宽不同；E-3：1.3.1 conf/ 清单漏 conf-notes.txt/conf-summary.txt 且无省略标记）、2 项观察、未执行项（首次构建与 runqemu）已注明理由。
- 阻塞与下一位行动人：无。2026-09-23 project-manager 复核核查记录通过：14 项一致均有实测证据、3 个不符项定位/实测/影响/建议齐全、观察项与未执行项如实标注，符合完成条件；不符项 E-1~E-3 已按项目经理安排转入 T-006，由 writer 在定稿确认前修订（改动小、事实明确，依据本记录实测证据），reviewer 对三处修复做有界复核。任务完成。
- 更新日期：2026-09-23

## T-009：真实环境首次构建与启动核查 chapter 1 主线（2026-09-25 起改在远程服务器 tiger 实测）
- 负责人：reviewer（2026-09-25 用户明确由 reviewer 执行，不再另等专人）
- 状态：completed（2026-09-25 project-manager 复核核查记录通过）
- 授权来源与日期：2026-09-23 用户在 reviewer 会话指示："我是希望你真正在docker中跑一次"；同日用户决定"先把任务记下来，后面找专人来执行吧"——执行暂缓，任务登记待专人执行。2026-09-25 用户在 project-manager 会话明确解除暂缓并指定 reviewer 执行："不是让审校在实际环境上跑一遍吗，把跑过的结果记下来，然后再完善书稿"。2026-09-25 用户在 reviewer 会话指示改在远程服务器执行："使用ssh tiger登录到远程的服务器，然后执行下T-009"（执行环境由本机 Docker 容器 books 变更为远程服务器 tiger，192.168.3.120）。
- 目标与范围：在容器 books（镜像 embedded:dev）内按 chapter 1（Git 89ccb72，798 行）书稿步骤实际执行：按 1.3.2 配置 local.conf → `bitbake core-image-minimal` 首次全量构建 → 核对 1.4.3 任务数汇总行与 deploy 产物清单 → `runqemu qemuarm64 nographic slirp` 启动并核对 1.5.1 guest 登录、uname/cpuinfo/free/df/ls /bin 输出 → 1.5.2 构建后 build/ 目录结构。逐条登记一致/不符与实测证据，补 T-008 记录的未执行项；只核查与记录，不修改书稿正文。
- 输入与依赖：容器 books（环境已就位，见进展）；chapter 1 定稿前修订版（Git 89ccb72）；T-008 核查记录（workspace/t008-chapter1-env-check.md）。
- 优先级：未设定
- 完成条件与确认方式：产出逐条核查记录（一致/不符 + 命令与输出证据），不符项按评审问题格式登记；记录经 project-manager 复核后不符项转 writer 处理。
- 进展：2026-09-23 任务登记。同日 reviewer 会话已完成执行前准备并试起跑：①按书稿 1.3.2 配置 local.conf（MACHINE 原行改 qemuarm64；DL_DIR/SSTATE_DIR/TMPDIR 取消注释按书稿取值；BB_NUMBER_THREADS="8"、PARALLEL_MAKE="-j 8" 末尾追加；EXTRA_IMAGE_FEATURES 保留默认 debug-tweaks），`bitbake-getvar` 逐项验证生效值与书稿一致；②15:40:32 启动 `bitbake core-image-minimal`（容器内后台执行，日志 ~/t009-build.log），实际总任务数 4073（书稿示例 4059，点版本漂移属预期）；起跑即出现 `WARNING: You are running bitbake under WSLv2`（Docker Desktop WSL2 后端提示，不影响构建，应记入核查记录）；15:45 用户决定暂缓执行、改由专人执行，构建经 SIGINT 干净停止于任务 164/4073。**容器现状（专人接手直接可用）**：poky scarthgap 已克隆于 ~/workspace/poky（HEAD cbd62bb2a9，yocto-5.0.20-106）；24 个依赖包已装齐；local.conf 已按书稿配置；已保留 downloads 149M / sstate-cache 4.3M / tmp 579M 断点进度。续跑命令：`docker start books` 后 `docker exec -d books bash -c 'cd ~/workspace/poky && source oe-init-build-env ~/workspace/build/ && bitbake core-image-minimal > ~/t009-build.log 2>&1'`，bitbake 自动从断点续跑；构建完成后按目标与范围逐项核对（任务汇总行、tmp/deploy/images/qemuarm64/ 产物、runqemu 启动与 guest 内命令、build/ 目录结构）。注意宿主机构建负载较高（8 线程，1-3 小时）。2026-09-25 reviewer 会话按用户当日指示改在远程服务器 tiger 执行（环境勘察：Ubuntu 24.04.4 裸机、8 核 / 30Gi、home 可用 647G；用户 9-19 已在该机完成过一次全量构建，deploy 产物时间戳 20260919012616，无控制台留档）。执行：①local.conf 按书稿 1.3.2 落盘（MACHINE `?=`→`=`、DL_DIR/SSTATE_DIR/TMPDIR 取消注释、追加 BB_NUMBER_THREADS="8"/PARALLEL_MAKE="-j 8"；原件备份 local.conf.t009-bak），bitbake-getvar 七项生效值与书稿逐项一致；②断点续跑 `bitbake core-image-minimal` 成功，任务汇总行实测 `Attempted 4073 tasks of which 4073 didn't need to be rerun and all succeeded`（sstate 全命中约 90 秒；首次从零形态未复测，证据边界已标注）；③`runqemu qemuarm64 nographic slirp` 启动成功，guest 内 root 空密码登录、uname/cpuinfo/free/df/ls /bin、poweroff 逐项实测；④build 目录结构三类清单核对。发现 2 个不符项（N-1 登录横幅版本号 5.0.18 vs 实测 5.0.20 且无免责标注；N-2 1.5.2 清单含构建结束后不存在的 bitbake.lock）与 2 个观察项（O-1 任务数 4059 vs 4073 漂移；O-2 首建耗时未复测），逐条登记于核查记录。未修改书稿正文。
- 成果与验证证据：[T-009 chapter 1 首次构建与启动核查记录](artifacts/work-records/t009-chapter1-build-check.md)（含逐项命令与实测输出证据）；远程原始日志 ~/t009-build-rerun.log、~/t009-runqemu.log（服务器 tiger 上留存供复核）；容器试起跑日志 ~/t009-build.log（容器内，至任务 164/4073，已被远程实测取代）。
- 阻塞与下一位行动人：无。2026-09-25 project-manager 复核核查记录通过：①范围覆盖完整——local.conf 七项、构建与任务汇总、deploy 产物、runqemu 启动与 guest 六项、build 目录结构、T-008 未执行项全部补齐，无漏项；②证据质量合格——逐项实测值/日志原文、执行方式与远程留痕声明、证据边界（断点续跑非首次从零、O-2 耗时未复测）如实标注；③不符项 N-1/N-2 按评审问题格式登记且定性正确（bitbake.lock 仅 BitBake 运行期存在；横幅无注释与同页 uname 行有注释的内部矛盾成立）；④观察项 O-1 与 T-008 试起跑 4073 互证；⑤核对对象 ff9c794 与仓库实况一致，执行期间书稿正文零改动。下一位行动人=writer（定稿修订：不符项 N-1/N-2 + 观察项 O-1 加注 + U-17~U-20 + U-3 删节方案与 A-004 v0.3 确认项，用户确认口径后进入 writer 会话触发）→ reviewer 有界复核 → 用户确认定稿。
- 更新日期：2026-09-25

## T-010：task02 列表记号归一与顺手修订（D-009）
- 负责人：writer
- 状态：completed（2026-09-26 project-manager 复核通过）
- 授权来源与日期：D-009（2026-09-25 用户确认样式一）：全书列表统一 `-` 紧凑风格，task02 的 21 处 `*` 松散列表归一。
- 目标与范围：①chapter 1（workspace/yocto/task02-1-把Yocto跑起来.md，定稿版 92ede7e，816 行）的 `*` + 项间空行松散列表全部改回 `-` 紧凑风格（2026-09-25 排查为 21 处 `*` 项，分布于 4 个列表）；只动列表记号与项间空行，正文内容零改动、渲染结构不变。②顺手处理 T-006 reviewer 不阻断观察：L483/L532 两条 💡 中 bare 小写 `scarthgap` 统一为 Scarthgap（"点版本更新"指发行版，按 A-004 v0.3 §4 条款三）。
- 输入与依赖：D-009；A-004 v0.4 §7 列表记号条款；chapter 1 定稿版。
- 优先级：未设定
- 完成条件与确认方式：task02 全文件 `*` 列表记号零残留（grep 校验），diff 仅限列表记号/空行与两处 💡 单词；project-manager 复核 diff 与 grep 证据。改动为格式归一，不需要评审轮。
- 进展：2026-09-25 任务登记。2026-09-26 writer 会话执行完毕：①4 个 `*` 松散列表（1.2.2 术语 3 项、1.3.2 local.conf 变量 7 项、1.7 小结 6 项、1.8 延伸阅读 4 项，共 20 项）归一为 `-` 紧凑风格，项间空行全部移除；L135 `* scarthgap` 为 `git branch` 输出块内容（当前分支标记），属程序输出原样保留，不在归一范围——登记口径"21 处"实为 20 处列表项 + 1 处代码块输出，执行以实际为准。②顺手项：L483 💡 的 bare 小写 `scarthgap` 改为 Scarthgap；L532 💡 在定稿修订时已写为 Scarthgap，无需再改（登记时两条均为小写，定稿修订先行带过了 L532）。diff 统计 21 增 37 删，逐行校验仅限列表记号、项间空行与一处单词，正文零改动。
- 成果与验证证据：task02 归一版（workspace/yocto/task02-1-把Yocto跑起来.md，800 行）；grep `^\* ` 残留仅 L135 代码块输出一处（保留正确）；diff 过滤校验输出仅含记号/空行/一处单词改动（证据随提交可查）。
- 阻塞与下一位行动人：无。2026-09-26 project-manager 复核通过（提交 0a10c01）：①diff 逐对核对——4 个列表 20 项全部 `-` 紧凑化，每项文字与改前逐字一致（含 1.8 节 `<url>` 包裹保留），项间空行移除，正文零改动；②grep `^\* ` 全文件仅 L135 一处，系 `git branch` 输出块内的当前分支标记（程序输出），保留正确，登记口径 21 处 = 20 列表项 + 1 代码块输出的差异解释成立；③L483 💡 `scarthgap`→`Scarthgap` 已改，L532 复核确认定稿修订时已为 Scarthgap；④全章行数 816→800（空行移除所致），无新增问题。chapter 1 至此与 D-009/A-004 v0.4 完全一致。
- 更新日期：2026-09-26

## T-011：chapter 2《读懂这个项目》修订与第 1 轮评审（P3 首章）
- 负责人：writer（自查修订与统一修订）；reviewer（技术审校与复核）；用户（通读意见与定稿确认）
- 状态：**completed（2026-09-27 用户第三次通读后确认“这次看起来是 OK 的了”；定稿正文 Git `cf9a71c`，631 行）**
- 授权来源与日期：2026-09-26 用户在 project-manager 会话确认启动 P3（"登记吧"）；依据 A-002 v0.3 P3 阶段定义（按依赖序逐章推进，chapter 2→16）与 T-006 定型节奏。
- 目标与范围：以 chapter 2《读懂这个项目》（workspace/yocto/task03-2-读懂这个项目.md，583 行）走 T-006 定型并由 D-010 补充的完整章节闭环：writer 自查与修订 → 任务内交叉评审（reviewer 技术审校；project-manager 项目管理意见；用户通读意见 D-007 经 project-manager 汇集）+ T-012 真实环境核验 → writer 统一修订 → reviewer 复核 → 用户确认定稿。修订与审校依据：A-004 v0.4 全部条款（含 v0.3 §4 三条款、v0.4 §7 列表记号）+ T-006 口径族——①正文/对话弯引号（R-3 口径，逐章统一）；②`/home/<your-username>` 占位回填固化环境真实值（U-11 口径，本章 8 处含 1 处 💡，回填 `/home/oops` 并移除替换提示）；③概念名大小写（sstate 等）；④scarthgap 分支名/发行版分工（本章 2 处 Scarthgap）；⑤列表记号 `-` 紧凑（D-009）；⑥延伸阅读链接实测核查（U-16 建议，curl 状态码+标题核对）；⑦读者正文不暴露内部 `task NN`，并移除章末 Git tag 流程（D-011）。
- 输入与依赖：书稿当前版本；A-004 v0.4（approved）；A-003；T-006 全套评审记录（口径族出处）；D-010/T-012；D-011。chapter 2 无既有 C-W/V 挂账且不依赖 P0.5，但这不构成跳过真实环境核验的依据；受评稿现有 4 处读者可见 `task NN` 和 1 组章末 `git tag chapter2` 流程，均已纳入本轮统一修订。
- 优先级：未设定
- 完成条件与确认方式：本轮评审意见全部处理并复核通过；T-012 逐项核验完成，实测不符项已由 writer 处理并经 reviewer 复核；D-011 的内部流程清理已完成；定稿确认前新增的 U-9~U-18 完成修订及相应针对性复核；Fig-2-1~Fig-2-4 全部使用 `text` 代码块 ASCII 图，chapter 2 不再保留本地图片引用或 SVG；按 D-003/D-010，章节定稿需用户确认。
- 进展：2026-09-26 任务登记（P3 首章）。同日 writer 会话按用户指示"执行 T-011"完成作者自查修订并提交第 1 轮受评稿（Git `0f2c44c`，583 行）：①标题层级由 H2/H3/H4 升为 1×H1 + 7×H2 + 2×H3，符合 A-004 v0.4；②正文/对话 86 对 ASCII 直引号改为弯引号，代码块与行内代码保持原样；③`<your-username>` 实际共 10 处（登记时写 8 处，经逐处核对为 9 处路径 + 1 处替换提示）全部回填 `/home/oops`，替换提示改为固化环境说明；④全章原已无 `*` 列表，继续保持 `-` 紧凑风格；2 处 Scarthgap 均指发行版/版本语境，保持官方大写；全章无外部 URL，故本章没有延伸阅读链接可执行状态码/标题核查；⑤按官方 Yocto Project 5.0 / BitBake 2.8 资料修正技术表述：`MACHINE_FEATURES` / `DISTRO_FEATURES` 分别生效且 `COMBINED_FEATURES` 取相关交集、同名 recipe 由 `BBFILE_PRIORITY` 主导而非依赖 `BBLAYERS` 顺序、`IMAGE_INSTALL` 只管 rootfs 软件包而非 TF-A/U-Boot/内核 provider；同时修正增量重构、独立交付合规、QEMU 启动链产物、`core-image` 类继承等表述。未代写 reviewer、project-manager 或用户意见。2026-09-26 本轮全部输入到齐后，writer 按用户指示执行统一修订并提交新稳定版 Git `bc33817`（558 行）：逐项处理 U-1~U-8、R-1~R-6，R 问题引用 T-012 N-1~N-5/O-1 实测证据；新增 4 个本地 SVG，将旧表格/字符图统一为 4 个真实图片与 3 个正式表格；落实 D-010/D-011。逐项回复见本轮评审末尾。project-manager 与 reviewer 随后分别复核通过。用户在定稿确认前查看实际渲染图，新增 U-9：Fig-2-1 硬件域把互联关系画成了不合理的父子层级；用户进一步确认该图直接改用 ASCII 图。随后用户新增 U-10：同一段中的 `**PL011**`/PL011 排版不一致，要求制定全书通用准则；project-manager 核查 A-004 v0.4 后确认硬件型号加粗规则尚为空白，已登记 T-013 补充。用户继而新增 U-11：四仓库开发形式和目标启动路径已经确定，不应写成由未来仓库实现决定是否采用 BL1；核查后续 chapter 6/7 草稿确认目标路径明确包含 BL1，须同步修正 chapter 2 正文、Fig-2-1、Fig-2-2 与 Table-2-2。用户随后新增 U-12：`bitbake-layers show-layers` 的终端表格列未对齐，要求同类 ASCII 输出统一等宽对齐；chapter 2 定向检查仅发现该处表格型输出，规则并入 T-013 的 A-004 v0.5 补充范围。用户继续完成第二次通读并补充 U-13~U-16 后，writer 同轮完成 U-9~U-16 与 T-013，提交定稿前稳定版 Git `fe72b37`（570 行）：Fig-2-1 改为 ASCII 并列分组，启动路径固定为 Boot ROM → BL1 → BL2 → BL31 → BL33 → Linux → UBI rootfs，重写 feature/layer 选择关系与 systemd/udev 失败链，删除章末路线和提示；逐项回复见追加意见后的作者回复。
- 成果与验证证据：①第 1 轮受评稿：`workspace/yocto/task03-2-读懂这个项目.md`，Git `0f2c44c`（583 行，94 增/94 删）；②统一修订稳定版：同一正文，Git `bc33817`（558 行），并新增 4 个 SVG；③定稿前统一修订主体版本：同一正文，Git `fe72b37`（570 行），Fig-2-1 改为 `text` ASCII 图，删除失去引用的 `chapter2-hardware-startup-map.svg`，保留并修订其余 3 个 SVG；④U-17 前呈现复核稳定版：Git `5babfb7`（569 行），Fig-2-1 启动链合并为无换行的单行顺序。验证：Fig-2-1 硬件表格 7 行均为 74 字符，启动链精确为单行 `Boot ROM -> TF-A BL1 -> TF-A BL2 -> TF-A BL31 -> U-Boot BL33 -> Linux Kernel -> UBI rootfs`，代码块不含 Tab/行尾空格；chapter 2 的 `show-layers` 五行与 chapter 1 已验证块逐字一致（行长 102/104/95/95/95）；Fig-2-2 SVG 通过 XML 解析并以 1200×650 渲染检查；正文 68 个代码围栏标记成对，4 个 Fig 中 1 个 ASCII/3 个图片且图片引用全部存在，3 个 Table 连续；分行歧义箭头、可选 BL1/直达 BL2、`**PL011**`、章末阅读路线及失效图片引用均为 0；`git diff --check` 与提交检查通过。技术说明沿用 T-012 和 U-15 已登记源码核查证据，本轮未冒充新的远程实测。
  - U-17 进展补充：2026-09-27 writer 按用户确认口径将 Fig-2-2~Fig-2-4 改为紧邻图题的 `text` ASCII 图，删除三份已无正文引用的 SVG，并提交 Git `4713576`。Fig-2-2 分开 tiger 目标链与 qemuarm64 实测路径；Fig-2-3 分开 `meta-tiger` 内外边界及 MACHINE/DISTRO 职责；Fig-2-4 分开 Poky 参考输入、四仓库经 `meta-tiger` 集成的目标输入、BitBake 的两条 MACHINE 分支和独立 Application。
  - U-17 成果与验证补充：U-17 稳定版 Git `4713576`，chapter 2 共 631 行；Fig-2-1~Fig-2-4 均为 `text` ASCII 图，正文图片引用为 0，`chapter2-boot-flow.svg`、`chapter2-software-stack-boundary.svg`、`chapter2-project-overview.svg` 均已删除。三张新图的边框/内容行统一为 96 字符；全章 Tab 与行尾空格均为 0，74 个代码围栏标记成对，`git diff --check` 与提交检查通过。图内未新增平台文件名、产品名或交付承诺。
  - U-18 进展补充：2026-09-27 writer 严格按登记建议文本替换 Fig-2-1 后第一段，正文仅 1 行删除、1 行新增，提交 Git `cf9a71c`；Fig-2-1、其余正文、图片目录及既有技术结论均未改动。
  - U-18 成果与验证补充：当前稳定版 Git `cf9a71c`，chapter 2 仍为 631 行；建议文本精确出现 1 次，“不用树形连线”“不存在的从属关系”均为 0，目标启动链原文仍精确出现 1 次。全章 Tab 与行尾空格均为 0，74 个代码围栏标记成对，`git diff --check` 与提交检查通过。
- 定稿前一致性与呈现补充：提交 `fe72b37` 后的全图扫描发现 Fig-2-3 仍有旧字样“BL1 可选”；writer 将其改为固定阶段“BL1、BL2、BL31”，完成 1200×620 渲染检查并提交 Git `d9745b0`。project-manager 随后指出 Fig-2-1 分成两行的启动链可能被读成 Boot ROM 的两条分支；writer 按反馈合并为单行顺序并提交 Git `5babfb7`。该版本为 U-17 前的稳定基线；U-17 稳定版本为 `4713576`，U-18 单段净化后的当前稳定版本为 `cf9a71c`。
- 阻塞与下一位行动人：无。2026-09-27 用户第三次通读后确认 chapter 2 当前内容 OK，定稿版本为 Git `cf9a71c`；U-1~U-18、R-1~R-6、T-012 N-1~N-5/O-1、四图 ASCII 呈现、真实环境核验及全部复核闭环。A-004 v0.5 属独立成果，用户本次只确认 chapter 2 内容，继续在 T-013 保持 `in_review`。P3 可在 A-004 v0.5 口径确认后进入 chapter 3。
- 更新日期：2026-09-27

### 本轮评审：chapter 2 作者修订稿（Git `0f2c44c`，第 1 轮）
- 安排来源与日期：T-011 登记（2026-09-26，用户确认启动 P3），评审流程与参与方按任务目标和 D-007 执行。
- 受评成果与稳定版本：`workspace/yocto/task03-2-读懂这个项目.md`，Git `0f2c44c`，583 行。用户保证本轮全部意见提交前正文版本不变；writer 待意见到齐后统一修订。
- 参与成员、范围与完成条件：reviewer——技术事实、命令/变量/输出、跨章一致性与教学可执行性，重点复核 writer 本轮修正的 feature 关系、layer/recipe 优先级、image/provider 边界；project-manager——任务范围、章节结构、P3 流程与跨章联动，重点核对 D-011 的内部流程清理范围；用户——按 D-007 通读并提交建议/疑问，经 project-manager 汇集。每方须记录实际范围、依据、未覆盖项与结论；本轮意见全部提交后 writer 才统一修订。
- 作者提交说明：writer，2026-09-26。作者自查结论为可提交评审；本结论不替代独立技术审校、项目管理意见或用户定稿确认。
- 本轮进度与下一位行动人：2026-09-26 用户完成整章通读，U-1~U-8 为本轮完整意见集；reviewer 完成技术审校（结论 revise，R-1~R-6）与 T-012 实测（N-1~N-5/O-1）；project-manager 完成 T-012 复核及项目管理意见。全部输入到齐后 writer 已完成统一修订并提交稳定版 Git `bc33817`；project-manager 对统一修订的流程、用户意见、图表交付及 D-010/D-011 复核通过，reviewer 对技术与实测处理及 4 个 SVG 的技术映射复核通过。下一位行动人用户确认 chapter 2 定稿。

#### 用户的通读意见（D-007）
- 日期、评审依据与未覆盖项：2026-09-26；受评版本 Git `0f2c44c`。用户已完成整章通读，U-1~U-8 为本轮完整意见集；用户通读范围无未覆盖项。上述意见是统一修订输入，不代表当前受评稿已经定稿。
- U-1｜位置：开篇 L3、L13、L15，2.1 节 L25，以及 L121 `Fig-2-1 tiger 硬件框图（Yocto 项目映射版）`｜内容：开篇写“达哥从内网 wiki 上拉了一张图”，后文又多次以“这张图”“架构图”承接，但书稿中没有实际图片；项目内也没有任何图片资产或 Markdown 图片引用，所谓 Fig-2-1 实际只有一个表格标题和后续映射表，读者看不到叙事所依赖的硬件架构图｜影响：开场的观察对象缺失，2.1 的硬件映射过程和 2.2 对启动链的回看都失去视觉依据；`Fig-2-1` 名称与实际内容形态不符｜建议：由 writer 在统一修订时补入一张可随 Markdown 交付的本地 tiger 硬件/启动链架构图，并在正文中使用明确图片引用；图至少覆盖 Cortex-A53、DDR、NAND、SPI NOR、UART、RTC、Watchdog、I2C EEPROM 及 BL1/BL2/BL31/BL33/Linux/UBI rootfs 的关系。现有映射表可保留为图后的查阅表，不以虚构的内网 wiki 资源代替交付内容。
- U-2｜范围：chapter 2 及后续各章的技术内容｜内容：用户要求 chapter 2 中的部分信息在真实环境中检验，后续每个章节都执行同类核验｜处理口径：已登记 D-010；chapter 2 新建 T-012，由 reviewer 对受评版本的命令、配置、路径、输出和环境相关技术结论逐项实测，结果成为本章统一修订与定稿输入。后续章节任务登记时必须包含同类核验范围和证据要求，不能因原稿没有 C-W/V 注记而省略。
- U-3｜位置：2.2 节 L160，达哥解释 `qemuarm64` 与 tiger 启动链差异的对话｜内容：用户认为“但 tiger 按本书设定必须走完整启动链”表达生硬｜分析：该短语突然跳出人物对话，以作者口吻说明创作设定，却没有从技术目标解释为什么 tiger 需要完整启动链；同段“没有单独构建 tiger 所需的……”也容易把 `qemuarm64` 与 tiger 的产物关系绕在一起｜建议：改为技术因果自然落在人物对话中，例如：“`qemuarm64` 的 `runqemu` 配置让 QEMU 直接加载内核，不需要单独构建板级固件和 bootloader。tiger 的目标是复现真实开发板的完整启动流程，需要依次经过 TF-A、U-Boot 和 Linux 内核。你现在要关心的是：Yocto 项目怎么为这些阶段选择对应的 provider。”最终技术措辞须结合 T-012 实测与 reviewer 意见确定。
- U-4｜位置：2.2 节 L185~L196，`Fig-2-2 启动链与 Yocto 项目构建产物对照`｜内容：用户指出此处也应让图题与实际图对应；当前只有 `Fig-2-2` 图题及一张启动阶段对照表，没有实际启动链图｜影响：正文称“画了第二张表”，图题却标 `Fig-2-2`，读者既看不到启动链的流程关系，也无法判断该编号指表格还是缺失图片｜建议：补一张与图题直接对应的启动链流程图，按 BL1/Boot ROM → BL2/TF-A → BL31/TF-A → BL33/U-Boot → Linux Kernel → UBI rootfs 展示加载次序，并在各节点标出 Yocto 项目产物与 `qemuarm64` 对照；现有表格保留为图后的详细对照表。统一修订时一并审计 Fig-2-1~Fig-2-5：Fig-2-1/2/4 当前实际是表格，Fig-2-3/5 是文本框图；所有 `Fig` 编号必须紧邻并明确对应真实图片或可渲染图，纯表格则使用表格编号，正文中的“图/表”称谓同步统一。
- U-5｜位置：2.3 节 L214，达哥解释应用改动不应进入 BSP 层的对话｜内容：用户认为“应用团队只是想改一个 API 响应”承接突兀｜分析：前句罗列重新构建 rootfs、验证和 license 清单的成本，后句却只陈述应用团队的意图，没有明确说出“小改动不应牵动整套固件流程”这一对比结论，因果链在落点前断开｜建议：把对比关系直接写进人物话语，例如：“重新 `bitbake` 会重跑受影响的任务、重新生成 rootfs 镜像，后面还跟着验证和 license 清单更新。应用团队改一个 API 的返回内容，不该牵动整套固件流程。”达哥顿了顿，“所以，`meta-tiger` 只放 BSP 层的东西——让板子能启动、能跑内核、有基础文件系统。应用程序是另一回事。”涉及构建与 license 清单的技术范围由 T-012/reviewer 核实。
- U-6｜位置：2.3 节 L231~L244，`Fig-2-3 软件栈三层归属图`｜内容：用户指出此处存在与前两幅图相同的问题｜现状与影响：图题下虽然有一个 `text` 代码块绘制的三层字符框图，但它不是正式图片资产，显示效果依赖等宽字体和渲染器；作为 `Fig-2-3` 交付时仍缺少明确的图片引用，且与计划补充的 Fig-2-1/2 呈现方式不一致｜建议：将字符框图转换为本地可交付的矢量图，并以 Markdown 图片引用紧邻 `Fig-2-3` 图题；图中保持 Application、OS/BSP、Firmware/Bootloader 三层及“进/不进 `meta-tiger`”边界，文字与紧随其后的章节解释逐项一致。原字符框图可在矢量图确认后移除，避免同一信息重复。
- U-7｜位置：2.4 节 L248“task 02 里……”及章末 L569~L573“后续任务清单”｜内容：用户指出正文不应出现 task 04/05/06 等编号｜现状与影响：受评稿共有 4 处读者可见的 `task NN`，它们是文件和写作工作流标识，却与 chapter 编号并排呈现，迫使读者理解一套无教学意义的内部双编号；“后续任务清单”也更像项目台账而非章节衔接｜建议：L248 改为按 chapter 1 或自然上下文回指；章末改成“接下来的路线”等读者导向表述，只保留 chapter 3/4/5 及相应内容。内部文件名、index 映射与项目台账继续保留 task 编号。该口径已上升为 D-011，后续各章自动检查。
- U-8｜位置：章末 L575~L580，`git tag chapter2` 叙事与命令块｜内容：用户确认 tag 不需要再打，并要求后续每章自动处理｜处理口径：移除本章为书稿章节设置 tag 的叙事、注释与命令块；后续各章按 D-011 自动移除同类章末 tag 流程，无需逐章重复确认。实际工程或上游版本识别所必需的 tag 仍按教学语义保留。
- 处理状态：待 writer 在本轮意见到齐后统一修订；U-1/U-4/U-6 的图片形式、文件路径、图表编号与正文引用，U-2 的实测不符项，U-3/U-5 的最终技术措辞，以及 U-7/U-8 的内部流程清理均须在处理回复中说明，随后由用户与相关评审者复核。

#### reviewer 的意见
- 日期、评审依据与未覆盖项：2026-09-26。受评版本 Git `0f2c44c`（583 行，当前正文相对该提交无差异）；依据 A-004 v0.4、D-010、T-012 在远程 `tiger` 的 Poky Scarthgap 实测、Poky/BitBake/Linux 6.6.151 源码，以及 BitBake/Yocto Project/TF-A 官方资料。已逐项覆盖本章全部 shell 命令、配置片段、输出块和 writer 本轮重点修正的 feature、layer/recipe 优先级、image/provider 边界。未覆盖项：①四个开发态仓库和 `meta-tiger` 尚未创建，因此 tiger 专属 provider、设备模型和最终产物名只能检查设计边界，不能冒充实测；②U-1/U-4/U-6 所需图片尚不存在，本意见只检查图中技术映射要求，不评价未交付图片的视觉质量；③本章没有重新构建镜像的命令，本次仅检查既有产物，不把 T-009 既有构建冒充本次从零构建。
- 结论：**revise**。大部分查询命令和 writer 修正后的 feature、layer 优先级、`IMAGE_INSTALL`/provider 机制成立；但 R-1/R-3/R-4/R-5 是可见技术错误，R-2 会造成 layer 职责误解，需与用户 U-1~U-8 及 T-012 结果一起统一修订。
- 问题：
  - R-1（中，技术名词）｜位置：2.1 节 L91-117、L128｜事实与依据：Linux 6.6.151 实物中 PL011/PL031/at24 分别有 `amba-pl011.c`、`rtc-pl031.c`、`at24.c`，SPI NOR 当前实现位于 `drivers/mtd/spi-nor/`；不存在正文所称的独立 `m25p80` 驱动文件，`m25p80` 只作为芯片名/兼容标识保留｜影响：读者会按错误驱动名查源码和设备树｜建议：改为 SPI NOR 子系统并注明具体兼容串取决于最终器件/模型；若 tiger 确用 M25P80，只把它写成器件或兼容标识｜原稿责任人：writer。
  - R-2（中，layer 职责）｜位置：2.4 节 L262、L343-348｜事实与依据：`qemuarm64.conf` 与 `core-image-minimal.bb` 都来自 OE-Core `meta`；`meta-poky` 提供 Poky DISTRO；`meta-yocto-bsp` 虽在默认 `bblayers.conf` 启用，却不提供 qemuarm64 MACHINE｜影响：“三者叠加才凑出 qemuarm64”会把默认启用误写成功能依赖｜建议：按实际提供者分别说明三层职责，明确 `meta-yocto-bsp` 是可参考的其他 BSP，不是当前 qemuarm64 构建的必需 MACHINE 来源｜原稿责任人：writer。
  - R-3（中，源码准确性）｜位置：2.5 节 L377、L416-418、L429-430｜事实与依据：远程 `cat` 的真实 recipe 使用普通双引号；Markdown 代码围栏内的 `\"` 会直接显示反斜杠｜影响：标为源码输出的文本不可逐字复制｜建议：删除双引号前的多余反斜杠，只保留 BitBake 续行本身的反斜杠｜原稿责任人：writer。
  - R-4（中，可执行反例）｜位置：2.6.2 节 L471-530，重点 L503-507｜事实与依据：按正文在 `qemuarm64.conf` 追加 `DISTRO_FEATURES += "systemd"` 后执行原命令，`bitbake -e core-image-minimal` 返回 rc=1，实际报 `Nothing RPROVIDES 'udev'` 及目标无可构建 provider；测试后配置已恢复且 Poky 工作树干净｜影响：“BitBake 不会报错”与固定基线的真实行为相反，读者照做会直接失败｜建议：按实测展示越界配置造成 provider 不一致并失败，或重新设计并实测一个无冲突反例；不得保留假定成功输出｜原稿责任人：writer。
  - R-5（中，启动链模型）｜位置：2.2 节 L141、L189-196 与小结 L540｜事实与依据：正文把 Boot ROM 与 TF-A BL1 合并成一项并称其不由 Yocto 构建；TF-A 官方构建说明则列出平台可能产生的 `bl1.bin`、`bl2.bin`、`bl31.bin`，通用 FIP 名为 `fip.bin`，`flash.bin` 属平台集成命名；小结“每个阶段都会物化为 deploy 文件”还与表中 Boot ROM 无产物、自身 qemuarm64 实测无 TF-A/U-Boot 相矛盾｜影响：混淆不可变 Boot ROM、可选 TF-A BL1 与平台打包物，并把条件性产物说成必然｜建议：先确定 tiger 是 Boot ROM 直入 BL2 还是使用 TF-A BL1，再分项画图；将 FIP/flash 等名称标为平台相关、待四仓库实测定名；收窄小结为构建系统负责的阶段按 MACHINE/provider 与打包规则部署相应产物｜原稿责任人：writer。
  - R-6（低，实测输出）｜位置：2.4 节 L315-320｜事实与依据：固定基线实测 `MACHINE_FEATURES="alsa bluetooth usbgadget screen vfat rtc qemu-usermode"`，正文示例少 `rtc qemu-usermode`；`DISTRO_FEATURES` 与正文一致，`COMBINED_FEATURES` 实测为两者交集中的 `alsa bluetooth usbgadget vfat`｜影响：已有“具体值因版本略有不同”提示，故不阻断机制理解，但与本项目固化环境仍有出入｜建议：回填当前实测值并可顺带展示 `COMBINED_FEATURES`，让本节的交集说明有直接证据｜原稿责任人：writer。
- 与用户意见的关系：U-3 建议中的 qemuarm64 直接加载内核、无独立 TF-A/U-Boot 产物已由 V-4 实测支持，但 tiger 完整链措辞须同时按 R-5 收窄；U-5 的“应用小改动不应牵动整套固件流程”作为项目分层原则成立；U-1/U-4/U-6 补图时必须同步落实 R-1/R-2/R-5，避免把当前错误映射固化进图片。
- 核验记录：[T-012 chapter 2 真实环境核验记录](artifacts/work-records/t012-chapter2-env-check.md)。

#### project-manager 的意见与 T-012 复核
- 日期、评审依据与未覆盖项：2026-09-26。依据 T-011 受评版本 Git `0f2c44c`、reviewer 提交 `db6b272`、[T-012 核验记录](artifacts/work-records/t012-chapter2-env-check.md)、A-004 v0.4 及 D-007/D-010/D-011，核对任务范围、版本稳定性、覆盖清单、证据边界、问题流转、跨章影响和下一步依赖。未重新承担 reviewer 的专业技术审校，也未把本次复核写成对全部命令的第二次独立实测。
- 结论：**pass（项目管理范围）**。受评正文相对 Git `0f2c44c` 无差异；用户、reviewer 与 project-manager 三方意见均已提交，T-012 记录满足任务约定的结构与覆盖要求。T-011 的总体结论仍为 **revise**，须完成统一修订、复核和用户确认后才能定稿。
- T-012 复核结果：①执行者、日期、正文版本、远程环境、Poky/BitBake 基线、前置状态和证据边界齐全；②V-1~V-11 覆盖本章可执行命令、配置、输出、provider/layer/feature 查询及 D-011 已判定不适用的章末 tag，失败和未执行项未伪装为通过；③N-1~N-5 均有位置、事实/实测、影响和建议，O-1 明确为非阻断观察；④关键解析失败原文已摘录进仓库内记录，远程完整日志位置为 `tiger:/tmp/t012-machine-policy.log`，执行后工作树干净状态已记录；⑤四个开发态仓库和 `meta-tiger` 缺失导致的 tiger 专属未覆盖范围已显式声明，没有越界声称完成 D-001 的后续实测。
- 问题去重与流转：reviewer R-1~R-5 分别对应 T-012 N-1~N-5，R-6 对应 O-1，是“审校问题”与“实测证据”的两种视图，不按 12 个独立问题重复处理。writer 统一修订时以 R 编号回复，并引用对应 N/O 证据；图片 U-1/U-4/U-6 同时吸收 R-1/R-2/R-5，D-011 的 U-7/U-8 一并处理。
- 证据留存观察：project-manager 复核时尝试读取远程完整日志，SSH 当前返回连接拒绝，未能对该外部文件做二次读取；仓库内核验记录已保存关键错误原文、命令、环境和状态，因此不阻断本次复核。后续逐章核验应优先把关键原始日志保存到本项目 `workspace/`，避免远程临时路径成为单点依赖。
- 项目管理意见：章节结构、P3 流程和跨章规则没有新增问题；D-010 的逐章实测门槛和 D-011 的内部流程清理已正确进入修订输入。下一位行动人 writer，待统一修订后按影响范围安排 reviewer 与 project-manager 复核。

#### writer 的统一修订处理回复
- 日期、修订版本与范围：2026-09-26；作者 writer；统一修订稳定版 Git `bc33817`，正文 `workspace/yocto/task03-2-读懂这个项目.md`（558 行）及 4 个本地 SVG。以下回复逐项对应 U-1~U-8、R-1~R-6；R-1~R-5 分别引用 T-012 N-1~N-5，R-6 引用 O-1，不把同一事实重复计算为两组独立问题。作者自查结论为已处理，实际解决状态待 reviewer/project-manager 按范围复核。
- U-1｜**已修订，待复核**：删除虚构的“内网 wiki”资源依赖，开篇改为打开本章随项目交付的 Fig-2-1；新增 `images/chapter2-hardware-startup-map.svg` 并以 Markdown 引用，覆盖 Cortex-A53、DDR、NAND、SPI NOR、UART、RTC、Watchdog、I2C EEPROM，以及拆分后的 Boot ROM/可选 BL1/BL2/BL31/BL33/Linux/UBI rootfs。原映射表保留并改编号为 Table-2-1；图内 SPI NOR 与启动链表述同时落实 R-1/N-1、R-5/N-5。
- U-2｜**已纳入本章，跨章规则已确认**：本章没有另造作者实测，直接以 T-012 的 V-1~V-11、N-1~N-5/O-1 为证据修订正文；失败案例和固化环境变量均按实测回填。后续章节继续由 D-010 约束逐章真实环境核验，本次不越权改动后续任务登记。
- U-3｜**已修订，待复核**：将“按本书设定必须走完整启动链”改成技术因果：`qemuarm64` 的 `runqemu` 路径直接加载内核，tiger 的目标是复现真实板卡的 TF-A/U-Boot/Linux 流程；同时吸收 R-5/N-5，明确 Boot ROM 之后是否采用 TF-A BL1 由平台方案和后续实测决定，并将关注点落到 provider 与部署规则。
- U-4｜**已修订，待复核**：新增 `images/chapter2-boot-flow.svg`，并以 tiger 完整目标路径、可选 BL1 旁路、候选产物、qemuarm64 实测路径两条泳道呈现；详细内容保留为 Table-2-2。全章图表完成重审：现为 Fig-2-1~Fig-2-4 四个真实本地 SVG，原三个纯表格改为 Table-2-1~Table-2-3，原 Fig-2-5 项目全景字符图转为 SVG 并顺延为 Fig-2-4。图内同步落实 R-5/N-5，未把候选 tiger 文件名冒充实测。
- U-5｜**已修订，待复核**：对话补全“小型 API 改动不应被迫重跑受影响任务、重建 rootfs、重做固件验证并更新相应 license 清单”的因果落点，再引出 BSP 与应用独立维护和交付。
- U-6｜**已修订，待复核**：将原 Fig-2-3 字符框替换为 `images/chapter2-software-stack-boundary.svg`，明确 Application、OS/BSP、Firmware/Bootloader 三层和“进/不进 `meta-tiger`”边界；原 ASCII 图已移除，并在图下注明 MACHINE 与 DISTRO 的职责边界。
- U-7｜**已修订，待复核**：2.4 节回指改为“第一章”，章末改为“接下来的阅读路线”和第 3/4/5 章；正文及 4 个 SVG 中读者可见 `task NN` 为 0，落实 D-011。
- U-8｜**已修订，待复核**：删除章末打 tag 的叙事、注释和 `git tag chapter2` 命令块；正文中该流程为 0，落实 D-011。T-012 V-11 已按决定标为不适用，本次没有执行或补造 tag。
- R-1（对应 N-1）｜**已修订，待 reviewer 复核**：搜索注释、正文和 Table-2-1 统一改为 PL011=`amba-pl011.c`、PL031=`rtc-pl031.c`、EEPROM=`at24.c`、SPI NOR=`drivers/mtd/spi-nor/` 子系统；明确 M25P80 只能作为候选芯片或 `compatible` 标识，不再称独立驱动。Fig-2-1 只写“SPI NOR / 具体芯片待定”。
- R-2（对应 N-2）｜**已修订，待 reviewer 复核**：2.4 节和 Table-2-3 明确 `meta` 提供 `qemuarm64` MACHINE 与 `core-image-minimal`，`meta-poky` 提供 Poky DISTRO，`meta-yocto-bsp` 提供其他参考板 BSP；删除“三者叠加才凑出 qemuarm64”的依赖误述，并在 Fig-2-4 中标明 qemuarm64 MACHINE 来自 `meta`。
- R-3（对应 N-3）｜**已修订，待 reviewer 复核**：2.5 节 recipe 输出块删除双引号前多余的反斜杠，只保留 BitBake 行续接反斜杠；全章 `\"` 残留扫描为 0。
- R-4（对应 N-4）｜**已修订，待 reviewer 复核**：2.6.2 改为 T-012 的实际失败路径：先备份并追加 `DISTRO_FEATURES += "systemd"`，`bitbake -e core-image-minimal` 返回码 1，展示 `Nothing RPROVIDES 'udev'` 和目标无可构建 provider 两条关键错误；解释 init/device-manager 策略不一致，随后用备份恢复并以空的 `git status --short` 收尾。删除假定成功输出和“BitBake 不会报错”。
- R-5（对应 N-5）｜**已修订，待 reviewer 复核**：正文、Fig-2-1、Fig-2-2、Table-2-2 与小结均将 Boot ROM 和可选 TF-A BL1 分开；tiger 采用哪条路径明确标为待四仓库实现与实测定稿；`bl1.bin`/`bl2.bin`/`bl31.bin`/U-Boot/DTB/UBI 均改为按平台规则“可能部署”，`fip.bin` 标为常见 TF-A 打包产物，`flash.bin` 标为平台约定；小结收窄为构建系统控制的阶段由 MACHINE/provider/recipe/平台打包规则决定是否及如何部署。
- R-6（对应 O-1）｜**已修订，待 reviewer 复核**：2.4 节命令新增 `COMBINED_FEATURES` 查询，输出回填固定基线实测值：`MACHINE_FEATURES="alsa bluetooth usbgadget screen vfat rtc qemu-usermode"`、`COMBINED_FEATURES="alsa bluetooth usbgadget vfat"`；`DISTRO_FEATURES` 保留实测完整值，并用交集结果直接解释机制。
- 作者验证与待复核项：4 个 SVG 均通过 XML 解析及 1200px 原始尺寸渲染检查；正文图片链接全部存在，图/表编号连续且形态一致，66 个代码围栏标记成对，`task NN`、章末 tag 流程、`\"` 均无残留，`git diff --check` 通过。待 reviewer 复核 R-1~R-6/N-1~N-5/O-1 与图片技术映射，待 project-manager 复核 U-1~U-8、D-010/D-011 和流程证据；复核到齐后仍需用户确认定稿。

#### project-manager 对统一修订的复核
- 日期、复核版本与范围：2026-09-26；复核稳定版 Git `bc33817` 及 writer 处理回复提交 `87f5ab5`。范围为 U-1~U-8 的交付处理、D-010/D-011 落实、图表编号与本地资产、评审证据和后续依赖；不替代 reviewer 对 R-1~R-6/N-1~N-5/O-1 和图片技术映射的专业复核。
- 结论：**pass（项目管理与用户意见处理范围）**，未发现新增问题。chapter 2 仍处于 `in_review`，须等 reviewer 技术/实测复核通过并由用户确认后才能定稿。
- U-1/U-4/U-6 与图表交付：正文已删除虚构的内网 wiki 依赖；Fig-2-1~Fig-2-4 均紧邻真实本地 SVG 引用，Table-2-1~Table-2-3 独立编号。4 个 SVG 均可解析并按 1200px 宽度实际渲染查看，文字、连线、边框和说明未见截断或重叠；图片链接全部存在。Fig-2-1 覆盖用户指定硬件和启动阶段，Fig-2-2 明确 tiger/qemuarm64 两条路径，Fig-2-3 呈现三层归属，Fig-2-4 呈现仓库到部署产物的项目全景。
- U-2/U-3/U-5：T-012 已执行并经 project-manager 复核，writer 明确以其证据修订而未冒充新实测；“按本书设定”和突兀的 API 句均已替换为完整技术因果，处理回复能追溯至对应用户意见。最终技术措辞随 reviewer 复核确认。
- U-7/U-8 与 D-011：读者正文和 4 个 SVG 中不再出现 `task NN`；章末已改成按第 3/4/5 章组织的阅读路线，`git tag chapter2` 叙事、注释和命令块均已移除。内部文件名继续保留 task 标识，符合 D-011 边界。
- D-010 与证据闭环：R-1~R-5 分别引用 T-012 N-1~N-5，R-6 引用 O-1；writer 逐项回复未把同一事实重复计数。正文和图片稳定在 Git `bc33817`，当前版本相对该提交无差异；XML、图片链接、66 个代码围栏、图表数量和 `git diff --check` 的静态检查均复核通过。
- 下一位行动人：reviewer 对 Git `bc33817` 复核 R-1~R-6/N-1~N-5/O-1 及 4 个 SVG 的技术映射；通过后转用户确认 chapter 2 定稿。

#### reviewer 对统一修订的复核
- 日期、复核版本与范围：2026-09-26；复核稳定版 Git `bc33817`，当前正文与 4 个 SVG 相对该提交无差异。依据 reviewer 第 1 轮 R-1~R-6、T-012 N-1~N-5/O-1、T-012 固化环境记录、相关官方资料及项目四仓库/集成层边界，逐项核对正文、表格和 SVG 中的技术修订。本次未重新执行远程实验；R-4/R-6 的数值与错误原文按已完成并经 project-manager 复核的 T-012 证据核对。受本地浏览器 `file://` 安全策略和图像查看器不支持 SVG 的限制，本次未独立复查视觉渲染质量；已检查 4 个 SVG 的 XML、画布、全部技术标签、连线/旁路路径及正文引用，视觉布局沿用 project-manager 已完成的渲染复核。
- 结论：**pass（技术与实测处理范围）**。R-1~R-6 对应的 N-1~N-5/O-1 均已正确处理，未发现阻断 chapter 2 定稿的新技术问题；T-011 下一位行动人为用户，按 D-003/D-010 确认 chapter 2 定稿。
- R-1/N-1：**通过**。正文搜索说明、解释段和 Table-2-1 均将 PL011、PL031、at24 与 SPI NOR 映射到实际源码/子系统；`m25p80` 仅作为候选芯片或 `compatible` 标识。Fig-2-1 使用“SPI NOR / 具体芯片待定”，没有固化未验证器件。
- R-2/N-2：**通过**。正文和 Table-2-3 分别说明 `meta` 提供 `qemuarm64` MACHINE 与 `core-image-minimal`、`meta-poky` 提供 DISTRO 策略、`meta-yocto-bsp` 提供其他参考 BSP；已明确 `qemuarm64` 不依赖 `meta-yocto-bsp`。Fig-2-4 在 BitBake 区内分别标注 `qemuarm64` 的 MACHINE 来自 `meta`、`tiger-aarch64` 由 `meta-tiger` 提供，未把默认启用层误写成 MACHINE 来源。
- R-3/N-3：**通过**。两个 recipe 输出块已恢复普通双引号，只保留 BitBake 行续接反斜杠；全章字面量 `\"` 扫描为 0。
- R-4/N-4：**通过**。2.6.2 采用 T-012 的可恢复实验与实际 rc=1 结果，保留 `Nothing RPROVIDES 'udev'` 和目标无可构建 provider 两条关键错误；正文解释了仅追加 `systemd` 而未同步 init/device-manager 策略造成的 provider 不一致，并记录恢复后空的 `git status --short`，不再声称 BitBake 成功解析。
- R-5/N-5：**通过**。正文、Table-2-2、Fig-2-1 和 Fig-2-2 均拆分 SoC Boot ROM 与可选 TF-A BL1；Fig-2-2 还给出 Boot ROM 直达 BL2 的旁路。`bl1.bin`/`bl2.bin`/`bl31.bin`、U-Boot、DTB 和 UBI 文件均标为平台规则下的候选产物，`fip.bin` 与平台约定的 `flash.bin` 已分开，小结也收窄为按 MACHINE/provider/recipe/平台打包规则决定是否及如何部署。
- R-6/O-1：**通过**。查询命令已加入 `COMBINED_FEATURES`；正文逐字回填固化环境的 `MACHINE_FEATURES="alsa bluetooth usbgadget screen vfat rtc qemu-usermode"` 与 `COMBINED_FEATURES="alsa bluetooth usbgadget vfat"`，并按交集用途解释，没有写成简单拼接。
- 4 个 SVG 技术映射：**通过**。Fig-2-1 覆盖用户指定的八类硬件、设备树/MACHINE/provider 边界及带不确定性说明的启动链；Fig-2-2 将 tiger 目标链与 qemuarm64 实测路径分泳道，并明确可选 BL1 旁路和候选产物边界；Fig-2-3 的 Application/OS-BSP/Firmware 分层及 MACHINE/DISTRO 职责与正文一致；Fig-2-4 保留四个开发态源码仓库与 `meta-tiger` 集成态的区分，并按 MACHINE 分开 qemuarm64 参考产物与 tiger 完整链目标。共同 deploy 框表示各 MACHINE 实际适用的产物集合，结合分支框内的 `Image + ext4`/“完整启动链目标”标签，不构成 qemuarm64 必有固件或 bootloader 的承诺。
- 静态验证：4 个 SVG 引用一一对应且文件存在，4 个 XML 均可解析，画布/viewBox 均为 1200px 宽；66 个代码围栏标记成对；`task NN`、`git tag chapter2`、多余 `\"` 均为 0；`git diff --check` 通过。
- 非阻断跨章联动：后续 chapter 5 草稿 `workspace/yocto/task06-5-写第一份MACHINE配置.md` 仍有“BitBake 不拦你，系统策略被悄悄改了”的旧表述，与本次 R-4 的固定环境 rc=1 结果不一致。该文件不属于 Git `bc33817` 的 T-011 受评成果，不阻断 chapter 2；chapter 5 进入 P3 修订与逐章实测时须按本次证据同步更正。

### 用户定稿确认前追加意见（Git `bc33817`）
- 日期、来源与范围：2026-09-26；用户查看 Fig-2-1 的实际渲染图后提出硬件域层级问题，并进一步建议直接采用 ASCII 图；project-manager 评估后采纳。范围为 Fig-2-1 的呈现形式、硬件域分组、启动链在同一图中的表达及必要的相邻说明；正文其他内容和另外 3 个 SVG 不因本意见自动扩大修改范围。
- U-9｜位置：`Fig-2-1 tiger 硬件与启动链映射`｜内容：当前 SVG 以 `Cortex-A53 × 4` 为顶层节点向 DDR、NAND、SPI NOR 分叉，又从 NAND 所在一行下方引出 UART、RTC、Watchdog、I2C EEPROM，视觉上形成“存储和内存从属于 CPU、外设从属于 NAND”的父子层级；用户认为该层级关系不自然，并建议直接使用 ASCII 图。｜分析：图中本想表达板级部件的功能分组和互联，却使用了树形层级连线，导致连接关系被读成组成或归属关系，且与正文“CPU、内存、Flash、外设”的并列分类不一致。该图强调结构与顺序，ASCII 图可以更直接地表达并列分组和启动链，也便于随 tiger 平台实现细节修改及在 Git 中审查。｜确认的修订方案：保留 `Fig-2-1` 图题，用 `text` 代码块中的 ASCII 图替换当前 SVG。硬件部分以“tiger board hardware”为总入口，将“Compute（Cortex-A53 × 4）”“Memory / Storage（DDR、NAND、SPI NOR）”“Peripherals（UART、RTC、Watchdog、I2C EEPROM）”作为并列功能组，不画 CPU→内存/存储或 NAND→外设的父子连线；启动链按 U-11 明确的 Boot ROM → TF-A BL1 → TF-A BL2 → TF-A BL31 → U-Boot BL33 → Linux Kernel → UBI rootfs 展开，不保留 Boot ROM 直达 BL2 的待定分支。图内优先使用 `+`、`-`、`|`、`->` 和短标签，中文解释放在图下正文，降低不同 Markdown 渲染器的 CJK 等宽对齐风险。不得新增未经实现或实测确认的产物名和打包细节；当前 SVG 在确认无其他引用后删除。
- U-10｜位置：2.1 节解释 `SERIAL_CONSOLES` 的对话，Git `bc33817` L77｜内容：同一段第一次写 `**PL011**`，第二次写 PL011，用户指出加粗不一致并要求确定一般准则。｜核查：A-004 v0.4 已规定术语首释、代码性标识反引号及概念名大小写，但没有规定 PL011、PL031、Cortex-A53 等硬件型号的粗体用法；全稿定向搜索显示这类型号在普通叙述中多数使用正文体，粗体主要出现在开篇并列强调或概念首释，现状缺少可复用边界。｜确认的执行口径：①粗体只用于首次正式定义的完整概念短语（如确需定义，可写 `**PL011 串口控制器**`）以及成组、结构化强调，不因字符串是硬件型号就单独加粗；②PL011、PL031、Cortex-A53、M25P80 等型号在普通叙述中使用正文体，后续引用同样用正文体；③变量、配置符号、设备节点、驱动文件、路径、命令和 `compatible` 字面值属于代码性标识，继续按 A-004 用反引号并保持原样，例如 `CONFIG_SERIAL_AMBA_PL011`、`ttyAMA0`、`amba-pl011.c`、`arm,pl011`；④代码块和程序输出保持原文，不套用正文粗体。按此口径，本段两处 PL011 均改为正文体。
- U-11｜位置：2.2 节 Git `bc33817` L145、L164，及 Fig-2-1、Fig-2-2、Table-2-2｜内容：原文称 Boot ROM 直达 BL2 或先经过 BL1 “要等四个开发仓库的实现和实测定稿”，用户指出开发形式已经确定，该说法模糊；用户随后指出 L164 “Boot ROM 之后是否采用 BL1，由平台方案决定”存在同样问题。｜核查与影响：D-001 已确认创建 `qemu-tiger`、`tf-a-tiger`、`u-boot-tiger`、`linux-tiger` 四个开发态仓库并经 `meta-tiger` 集成；后续 chapter 6 草稿进一步明确一次 TF-A 构建产出 `bl1.bin`/`bl2.bin`/`bl31.bin`，真实 SoC 由 Boot ROM 加载 BL1，QEMU 用 `-bios bl1.bin` 等效进入 BL1，chapter 7 也以该产物继续集成。因此待完成的是实现、验证和产物细节回填，不是开发形式或是否采用 BL1 的再次选择。现有 Fig-2-1/2 的可选 BL1、Boot ROM 直达 BL2 旁路和 Table-2-2 的“平台可选”会与后续既定设计冲突；L164 的“怎么选择 provider”还容易被理解成每个阶段都通过虚包仲裁。｜确认的修订方案：目标启动路径统一为 Boot ROM → TF-A BL1 → TF-A BL2 → TF-A BL31 → U-Boot BL33 → Linux Kernel → UBI rootfs。L145 建议改为：“tiger 的目标启动路径已经确定为 Boot ROM → TF-A BL1 → TF-A BL2 → TF-A BL31 → U-Boot BL33 → Linux Kernel → UBI rootfs。后续四个开发仓库的实现和全链实测，用于验证这条路径并回填具体产物与打包方式。”L164 建议改为：“`qemuarm64` 的 `runqemu` 配置让 QEMU 直接加载内核，没有单独构建板级 TF-A 和 U-Boot。tiger 的目标启动链已经确定：Boot ROM 加载 TF-A BL1，随后依次进入 BL2、BL31、U-Boot BL33 和 Linux。你现在要关心的是：Yocto 项目怎样为对应阶段接入配方、选择需要仲裁的 provider，并按平台规则部署产物。”Table-2-2 删除“平台可选/采用时”，Fig-2-1 ASCII 图和 Fig-2-2 SVG 删除直达 BL2 旁路。仍须明确这是目标设计，不能在 P0.5 尚未完成时写成已经实测通过。
- U-12｜位置：2.4 节 `bitbake-layers show-layers` 的 `text` 输出块，Git `bc33817` L250~L256｜内容：用户指出 `layer`、`path`、`priority` 三列的 ASCII 输出没有对齐，并要求同类格式统一。｜核查：chapter 2 当前表头的 `path`/`priority` 分别位于零基索引 21/92，三条数据行的 priority 值却位于 83/82/82，列边界确实不一致。chapter 1 已保存同一固化环境、同一命令的 T-008 实测原文并经 T-006 E-2 逐字复核：表头 `path`/`priority` 位于零基索引 22/94，三条数据行的值均位于索引 94；表头、分隔线、数据行长度分别为 102/104/95 字符。chapter 2 其余 `text` 块为普通输出或错误摘要，没有第二处同类表格。｜确认的执行口径：本处直接逐字复用 chapter 1 已验证的五行输出，不重新设计列宽或分隔线。全书规则区分两类内容：①真实命令输出的内容、顺序、列间空格和分隔线按实际输出保留；同一环境、同一命令的输出重复出现时复制已验证块，不手工重排；②作者绘制的 ASCII 图表使用带 `text` 标记的等宽代码块，按固定列宽用空格对齐，不使用 Tab，也不依赖行尾空格。这样既满足列对齐，也不把排版整理冒充实测原文。
- U-13｜位置：2.5 节 `DISTRO_FEATURES`、`MACHINE_FEATURES` 与 `COMBINED_FEATURES` 实测输出后的解释段，Git `bc33817` L323｜内容：用户认为现有表述不够清晰。｜分析：原段以两份列表的长度差开场，却没有说明长度本身不构成判断依据；随后把变量职责、recipe/class 的检查方式、当前实测交集和“不是简单拼接”压在一起，读者不容易看出三者关系。｜确认的修订文本：“先别比较列表长短，先看两份变量各自回答什么。”达哥指着输出，“`MACHINE_FEATURES` 描述机器具备的硬件能力，`DISTRO_FEATURES` 描述发行版准备启用的软件功能。大多数 recipe 和 class 会按自己的需要检查其中一份；只有同时依赖硬件能力和发行版策略的特性，才通过 `COMBINED_FEATURES` 判断两边是否都已声明。这个环境里，两边共同出现的是 `alsa`、`bluetooth`、`usbgadget` 和 `vfat`，所以 `COMBINED_FEATURES` 只有这四项。它不是把前两份列表拼起来，而是给需要同时满足两边条件的构建逻辑使用。”实测输出值保持不变。
- U-14｜位置：紧接 U-13 的同名 recipe 与 layer 优先级解释段，Git `bc33817` L327｜内容：用户认为该段也存在同样的不清晰问题。｜分析：原段先讲 `BBFILE_PRIORITY`，随后连续引入 `BBLAYERS`、版本、provider、普通变量和 `.bbappend`，其中“需要覆盖时”的对象不明确，也容易让读者误以为这些配置共同决定同一种选择。｜确认的修订文本：“先分清‘启用了哪些层’和‘同名 recipe 选哪一个’。”达哥打开 `bblayers.conf`，“`BBLAYERS` 只列出参与构建的 layer，它们在文件中的先后顺序不用于决定同名 recipe 的选择。两个 layer 都提供同一个 recipe 时，BitBake 比较各 layer 的 `BBFILE_PRIORITY`，数值较大的优先；这个优先级高于 recipe 版本号。若需要在多个版本或多个 provider 之间选择，再分别使用 `PREFERRED_VERSION` 或 `PREFERRED_PROVIDER`。普通变量和 `.bbappend` 的合并另有规则，不能套用这里的结论。”
- U-15｜位置：2.6.2 节实验报错后的解释段，Git `bc33817` L504｜内容：用户看完现有说明后仍不清楚错误原因，要求把示例的因果链进一步说明。｜源码核查：本章固化环境使用 Poky Scarthgap `77d1feb37e`，默认 `INIT_MANAGER` 为 `sysvinit`；`packagegroup-core-boot` 的 `VIRTUAL-RUNTIME_dev_manager` 默认是 `udev`。`default-providers.inc` 在 `DISTRO_FEATURES` 含 `systemd` 时把 `PREFERRED_PROVIDER_udev` 改为 systemd，而 systemd recipe 通过 `features_check` 同时要求 `systemd` 和 `usrmerge`。实验只追加 `systemd`，没有像 `init-manager-systemd.inc` 那样同时加入 `usrmerge`、停止回填 `sysvinit` 并统一 init/device-manager 等 runtime provider，因此 systemd recipe 因缺少 `usrmerge` 被跳过，原 eudev 又不再是 `udev` 的首选 recipe；包组保留的 `udev` 运行时依赖最终没有可构建 provider。｜确认的修订方案：保留实测报错，在其后用四步因果链明确说明：①当前仍是 SysVinit 配置，包组仍依赖 `udev`；②追加 `systemd` 使 `PREFERRED_PROVIDER_udev` 改选 systemd；③systemd recipe 因缺少同时必需的 `usrmerge` 而不可构建；④旧 provider 不再被选、新 provider 又不可构建，故出现 `Nothing RPROVIDES 'udev'`。随后明确正确做法是在 Distro 配置设置 `INIT_MANAGER = "systemd"`，由 Poky 加载 `init-manager-systemd.inc` 完成整套一致配置，而不是手工追加单个 feature。建议替换为：

  “这条语句的语法没有问题，错在它只添加了一个 feature，却没有完成 init 系统的整套切换。”达哥把变量关系列了出来：

  - Poky 当前仍按 `INIT_MANAGER = "sysvinit"` 加载 SysVinit 配置，`packagegroup-core-boot` 仍通过 `VIRTUAL-RUNTIME_dev_manager` 依赖 `udev`。
  - `DISTRO_FEATURES` 出现 `systemd` 后，`PREFERRED_PROVIDER_udev` 会改选 systemd recipe。
  - systemd recipe 同时要求 `systemd` 和 `usrmerge`；实验只追加了 `systemd`，所以 systemd recipe 因缺少 `usrmerge` 被判定为不可构建。
  - 原来的 eudev 不再是首选 provider，新的 systemd recipe 又不能构建，最终没有 provider 能满足包组对 `udev` 的依赖，`core-image-minimal` 因而在 provider 解析阶段失败。

  “所以，错误不在 `+=` 语法，而在于只拨动了 `systemd` 这个标志，留下了一组互相矛盾的策略。”达哥说，“切换 init manager 应在 Distro 配置里设置 `INIT_MANAGER = "systemd"`。Poky 随后加载 `init-manager-systemd.inc`，同时加入 `systemd` 和 `usrmerge`，停止回填 `sysvinit`，并把相关 runtime provider 一起切换。”
- U-16｜位置：2.7 节结尾“接下来的阅读路线”及其提示框，Git `bc33817` L552~L558｜内容：用户请 project-manager 判断该部分是否需要保留。｜判断：不需要，整体删除。其前一句“地图有了。下一步就是动手搭 `meta-tiger` 这个 layer”已经完成本章到 chapter 3 的过渡；再列 chapter 3~5 的内容与目录和各章开头重复，后续修订时还会增加章节预告漂移的维护点。提示框也不够准确：本章 2.6.2 已执行修改配置并恢复的验证实验，不能笼统说本章只“看”和“理解”；“所有动手创建工作”又容易被理解为全书此前没有动手操作。｜确认的修订方案：删除“接下来的阅读路线：”标题、三项列表及整个提示框，不另加替代段落，以达哥的“地图有了。下一步就是动手搭 `meta-tiger` 这个 layer。”作为本章收束句。
- 用户再次通读状态：2026-09-26 用户声明已经再次读完第 2 章；截至该声明，本轮定稿前追加意见为 U-9~U-16，已全部登记并形成处理口径。该声明表示本轮阅读输入已经到齐，不等同于批准当前 Git `bc33817`，因为上述意见尚未写入正文。
- 处理与复核安排：**U-9~U-16 均待 writer 修订，用户本轮阅读输入已到齐**。writer 须提交新的 chapter 2 稳定版本和逐项回复；U-10/U-12 的全书规则由 T-013 写入 A-004 新版本，既有后续章节不做脱离 P3 的一次性批量替换，随各章修订逐章执行。project-manager 复核 Markdown 呈现、ASCII 对齐、排版规则、结尾删减、跨章一致性和意见闭环，reviewer 针对 Fig-2-1/2、Table-2-2、U-13 的 feature 关系、U-14 的选择规则及 U-15 的 systemd/udev 失败链做技术复核。Git `bc33817` 上的既有 pass 不自动覆盖修订后的图表和正文；相应复核通过后再交用户确认 chapter 2 定稿及 A-004 新版本。

#### writer 对 U-9~U-16 的定稿前统一修订回复
- 日期、修订版本与边界：2026-09-26；作者 writer；chapter 2 与 A-004 v0.5 最终稳定版 Git `5babfb7`（主体修订 `fe72b37`，Fig-2-3 一致性补充 `d9745b0`，Fig-2-1 单行启动链补充 `5babfb7`）。以下均为作者处理回复，状态为已修订、待对应成员按既定范围复核；不沿用 Git `bc33817` 的旧复核结论，也不代写 project-manager/reviewer 或用户确认。
- U-9｜**已修订，待 project-manager 复核**：保留 Fig-2-1 图题，以 `text` 代码块 ASCII 图替换 SVG。硬件区将 Compute、Memory / Storage、Peripherals 作为三列并列功能组；7 条边框/数据行均为 74 字符，不含 Tab 或行尾空格。启动链使用短英文标签和 `->`，并在呈现复核反馈后合并为不换行的单行顺序，避免把 Boot ROM 误读成两条分支。原 `images/chapter2-hardware-startup-map.svg` 全项目仅有正文一处有效引用，替换后已删除；历史任务记录中的文件名作为旧版本事实保留。
- U-10｜**已修订，待 project-manager 复核**：2.1 节所指句两处 PL011 均改为正文体。T-013 同步将硬件型号正文体、完整概念/结构化强调的粗体边界、代码性硬件标识反引号及代码块/输出例外写入 A-004 v0.5，并给出正反例；未对后续草稿做脱离 P3 的批量替换。
- U-11｜**已修订，待 reviewer 复核**：正文两处、Fig-2-1、Fig-2-2 和 Table-2-2 统一为 Boot ROM → TF-A BL1 → TF-A BL2 → TF-A BL31 → U-Boot BL33 → Linux Kernel → UBI rootfs；删除“平台可选”、Boot ROM 直达 BL2 旁路及“是否采用 BL1 待定”表述。Table-2-2 将 `bl1.bin` 等写为目标产物并保留“实际部署形式待实测”，Fig-2-2 也明确具体交付文件与打包方式待四仓库实测，未把目标设计写成已验证结果。全图扫描还将 Fig-2-3 的“BL1 可选”同步改为“BL1、BL2、BL31”；Fig-2-1 的同一路径已用单行表达，消除分行造成的分叉歧义。
- U-12｜**已修订，待 project-manager 复核**：chapter 2 的 `bitbake-layers show-layers` 输出逐字复用 chapter 1 经 T-008/T-006 E-2 验证的五行块；脚本比较结果为完全相同，五行长度依次为 102/104/95/95/95。T-013 同步将真实输出空白保真、同环境同命令复用已验证块，以及作者 ASCII 图使用空格固定列宽、不用 Tab/行尾空格的规则写入 A-004 v0.5。
- U-13｜**已修订，待 reviewer 复核**：按登记文本重写 feature 解释，先区分 `MACHINE_FEATURES` 与 `DISTRO_FEATURES` 各自回答的问题，再说明只有同时依赖两侧条件的逻辑才使用 `COMBINED_FEATURES`，最后用实测四项交集解释其用途；原实测输出值未改。
- U-14｜**已修订，待 reviewer 复核**：按登记文本拆分选择规则：`BBLAYERS` 只决定启用哪些层，`BBFILE_PRIORITY` 决定不同层的同名 recipe 优先级，`PREFERRED_VERSION`/`PREFERRED_PROVIDER` 分别处理多版本/多 provider 选择；明确普通变量和 `.bbappend` 另有合并规则。
- U-15｜**已修订，待 reviewer 复核**：保留 T-012 实测错误原文，在其后补全四步因果链：当前 SysVinit 配置仍依赖 `udev` → 追加 `systemd` 使 `PREFERRED_PROVIDER_udev` 改选 systemd → systemd recipe 缺少同时必需的 `usrmerge` 而不可构建 → eudev 不再首选且新 provider 不可构建，最终触发 `Nothing RPROVIDES 'udev'`。随后明确正确做法是在 Distro 配置中设置 `INIT_MANAGER = "systemd"`，由 `init-manager-systemd.inc` 完成 feature 和 runtime provider 的一致切换。
- U-16｜**已修订，待 project-manager 复核**：删除“接下来的阅读路线”、第 3~5 章三项列表及整个提示框，不新增替代段落；章节以“地图有了。下一步就是动手搭 `meta-tiger` 这个 layer。”收束。
- 作者验证：chapter 2 共 569 行，1×H1 / 7×H2 / 2×H3，68 个代码围栏标记成对；4 个 Fig（1 个 ASCII、3 个本地 SVG）与 3 个 Table 编号连续，3 个图片引用均存在；Fig-2-1 启动链目标单行恰好出现 1 次，相关代码块无 Tab/行尾空格，分行歧义箭头为 0；Fig-2-2 SVG XML 与 1200×650 渲染检查通过；U-9/U-11/U-16 旧措辞及失效图片引用零残留；A-004 v0.5 元信息、版本记录、in_review 状态和成果索引一致；`git diff --check` 与 Git 提交检查通过。

#### project-manager 对 U-9~U-16 与 T-013 的复核
- 日期、版本与范围：2026-09-27；复核最终稳定版 Git `5babfb7` 及记录提交 `a270784`。范围为 U-9/U-10/U-12/U-16 的呈现与意见闭环、Fig-2-1 ASCII 排版、A-004 v0.5 与成果索引的一致性；U-11/U-13/U-14/U-15 的技术关系留给 reviewer。
- 结论：**pass（project-manager 范围）**。首次检查 Git `d9745b0` 时发现 Fig-2-1 启动链换行后，第二行箭头与 Boot ROM 后的第一条箭头同列，可能被读成 Boot ROM 分叉到 BL1 和 U-Boot；已退回 writer，并在 Git `5babfb7` 改成唯一的单行顺序，歧义消除。
- U-9：**通过**。Fig-2-1 保留原图题；硬件域以 Compute、Memory / Storage、Peripherals 三列并列，7 条表格线均为 74 字符；启动链单行精确为 `Boot ROM -> TF-A BL1 -> TF-A BL2 -> TF-A BL31 -> U-Boot BL33 -> Linux Kernel -> UBI rootfs`。代码块无 Tab、无行尾空格，旧 SVG 引用为零且文件已删除。
- U-10/T-013 硬件型号规则：**通过**。所指段两处 PL011 均为正文体；A-004 v0.5 已区分硬件型号正文体、完整概念/结构化强调的粗体与代码性硬件标识反引号，包含正反例，并明确 v0.4 为已批准基线、v0.5 为 in_review。
- U-12/T-013 等宽文本规则：**通过**。chapter 2 的 `show-layers` 五行与 chapter 1 已验证块逐字一致，行长为 102/104/95/95/95；A-004 v0.5 已写入真实输出空白保真、同环境同命令逐字复用、作者 ASCII 图固定列宽及禁用 Tab/行尾空格的规则。成果索引同步为 A-004 v0.5/in_review。
- U-16：**通过**。“接下来的阅读路线”、三项列表与提示框均已删除，无替代段落；章节以“地图有了。下一步就是动手搭 `meta-tiger` 这个 layer。”收束。
- 静态检查：chapter 2 共 569 行，68 个代码围栏标记成对；3 个图片引用均存在，3 个 SVG 均可解析；可选 BL1、Boot ROM 直达 BL2、旧 Fig-2-1 引用及章末路线均无正文残留；Git `5babfb7`、`a270784` 通过提交检查，工作区干净。

#### 用户对全章图片形式的补充意见
- 日期、基线与范围：2026-09-27；基线为 Git `5babfb7`。用户指出“图片没改全”，明确要求 chapter 2 所有图片都改为 ASCII，并授权修改完成后由 project-manager 直接安排对应成员 review。该意见扩展 U-9 的图片形式范围，不改变已经确认的启动链、分层边界和项目映射语义。
- U-17｜位置：Fig-2-1~Fig-2-4｜内容：当前只有 Fig-2-1 为 ASCII，Fig-2-2、Fig-2-3、Fig-2-4 仍引用 `chapter2-boot-flow.svg`、`chapter2-software-stack-boundary.svg`、`chapter2-project-overview.svg`，与“直接使用 ASCII 图片”的全章口径不一致。｜确认的修订方案：保留四个图题；Fig-2-2~Fig-2-4 均改为紧邻图题的 `text` 代码块 ASCII 图，确认项目内没有其他有效引用后删除三份 SVG。ASCII 图使用空格和固定列宽，不使用 Tab 或行尾空格，优先采用短英文标签避免 CJK 等宽差异；中文解释放在图外正文。Fig-2-2 必须分别呈现 tiger 已确定的完整目标启动链与 qemuarm64 已实测的直接加载内核路径，并区分目标产物和已经验证的产物；Fig-2-3 必须清楚表示 Application 在 `meta-tiger` 之外、OS/BSP 与 Firmware/Bootloader 在其范围内，同时保留 MACHINE/DISTRO 职责边界；Fig-2-4 必须区分四个开发态仓库、`meta-tiger` 集成、BitBake 按 MACHINE 解析与部署，以及独立交付的 Application。不得因改图新增未经实现或实测确认的产品名、文件名或打包承诺。
- 复核安排：writer 提交新的稳定版本和 U-17 处理回复；project-manager 先检查四图对齐、Markdown 呈现、图片引用清零、SVG 删除及意见闭环；通过后无需再次询问用户，直接通知 reviewer 复核四图技术映射，并连同 U-11/U-13/U-14/U-15 一并给出结论。Git `5babfb7` 上针对 Fig-2-1 的局部呈现通过不等于 U-17 全章图片范围已经通过。

#### writer 对 U-17 的处理回复
- 日期、版本与边界：2026-09-27；作者 writer；正文稳定版 Git `4713576`。本节只记录作者修订和自查证据，不代写 project-manager、reviewer 或用户结论；A-004 v0.5 继续保持 `in_review`。
- U-17｜**已修订，待 project-manager 与 reviewer 按既定顺序复核**：保留 Fig-2-1~Fig-2-4 图题和 Fig-2-1 现有 ASCII；将 Fig-2-2~Fig-2-4 的 SVG 引用替换为紧邻图题的 `text` ASCII 图。Fig-2-2 用两个独立框区分 tiger 已确定但尚待全链实测的目标链与 qemuarm64 已实测的 `runqemu / QEMU -> Image -> ext4 rootfs` 路径，并把平台交付文件/打包方式继续标为待实现和实测。Fig-2-3 将 Application 放在 `meta-tiger` 外，将 OS/BSP 与 Firmware/Bootloader 放在边界内，并单列 MACHINE 只描述硬件能力、DISTRO 决定发行版策略。Fig-2-4 分开 qemuarm64 的 Poky `meta` 参考输入与四个开发态仓库经 `meta-tiger` 集成的 tiger 目标输入，再由 BitBake 按 MACHINE 分成 qemuarm64 实测结果与 tiger-aarch64 目标；Application 作为独立交付项与 BSP 构建链分离。
- 文件处理：项目内定向搜索确认三份 SVG 的有效引用各仅有正文一处；替换后删除 `workspace/yocto/images/chapter2-boot-flow.svg`、`chapter2-software-stack-boundary.svg`、`chapter2-project-overview.svg`。TASKS 中保留的文件名只记录旧版本历史，不构成有效图片引用。
- 作者验证：chapter 2 共 631 行；Fig-2-1~Fig-2-4 四个图题均保留并紧邻 `text` 代码块，正文 Markdown 图片引用为 0，三份 SVG 均不存在。三张新图的边框/内容行均为 96 字符，仅使用 ASCII 字符和空格对齐；全章 Tab 为 0、行尾空格为 0，74 个代码围栏标记成对。目标/实测、`meta-tiger` 内外、MACHINE/DISTRO、两条 MACHINE 分支和 Application 独立交付标签均存在；未新增未经实现或实测确认的文件名、产品名或交付承诺。`git diff --check` 与 Git `4713576` 提交检查通过。

#### project-manager 对 U-17 的呈现复核
- 日期、版本与范围：2026-09-27；复核正文稳定版 Git `4713576` 及 writer 记录提交 `a6845cc`。范围为 Fig-2-1~Fig-2-4 的 ASCII 呈现、层级与连线可读性、图题和相邻正文承接、图片引用与 SVG 清理、U-17 意见闭环；图内技术事实与 U-11/U-13/U-14/U-15 留给 reviewer。
- 结论：**pass（project-manager 范围）**。四个图题均紧邻 `text` 图块，图内非 ASCII 字符为 0；Fig-2-1 保持硬件三组并列与单行启动链，Fig-2-2 以独立框分开 tiger 目标链和 qemuarm64 实测路径，Fig-2-3 清楚区分 `meta-tiger` 外的 Application、边界内的 OS/BSP 与 Firmware/Bootloader，并单列 MACHINE/DISTRO 职责，Fig-2-4 将 Poky 参考输入和 tiger 集成输入分开后再汇入 BitBake，并按 MACHINE 分成实测与目标两支，不产生 `qemuarm64` 依赖 `meta-tiger` 的视觉误读。
- 静态检查：chapter 2 共 631 行，74 个代码围栏标记成对；Markdown 图片引用、Tab、行尾空格均为 0；三份 `chapter2-*.svg` 不存在。Fig-2-1 表格行 74 字符，三张新增图的边框/内容行 96 字符，Fig-2-4 两组连接线各为 48 字符并居中；四图正文承接与图中标签一致。`git diff 5babfb7..4713576` 只涉及三处图形替换、三段相邻解释和三份失去引用的 SVG 删除，工作区干净。
- 下一步：按用户授权直接交 reviewer 复核四图技术映射，并连同 U-11/U-13/U-14/U-15 给出结论；本结论不替代 reviewer 技术结论或用户定稿确认。
- 待复核范围：project-manager 先复核四图对齐、Markdown 呈现、图片引用清零、SVG 删除和 U-17 闭环；通过后按用户授权直接通知 reviewer 复核四图技术映射及 U-11/U-13/U-14/U-15。writer 不将本次自查记作上述复核通过。

#### reviewer 对 U-11/U-13/U-14/U-15 与 U-17 四图的最终技术复核
- 日期、版本、实际范围与依据：2026-09-27；受评正文稳定版 Git `4713576`，writer 记录 `a6845cc`，project-manager 呈现复核记录 `34f49df`。已完整读取 T-011、STATUS、T-012 核验记录和 631 行正文；以 reviewer 第 1 轮 R-1~R-6、T-012 N-1~N-5/O-1、后续 chapter 6/7 已登记的 tiger 启动设计、Yocto Project Scarthgap 变量文档、BitBake 2.8 变量文档及 Poky 固定提交 `77d1feb37e` 的 `init-manager-systemd.inc` 为依据。逐项检查 Fig-2-1~Fig-2-4 的图题、图内标签、连线、相邻说明、Table-2-2 和相关正文；用 `git diff 5babfb7..4713576` 核对三张 SVG 转 ASCII 的语义迁移，并确认受评正文及图片目录从 Git `4713576` 至当前复核前 HEAD 无差异。当前稳定版已无 SVG，故本项检查对象是四张 ASCII 图及其从原四图映射延续的技术语义。
- 总评：**pass（最终针对性技术复核范围）**。U-11/U-13/U-14/U-15 与 U-17 四图均处理正确，R-1~R-6 对应 N-1~N-5/O-1 的既有修订未因后续改图和改文发生回退；未发现需退回 writer 的新问题。
- U-11 与 Fig-2-1/Fig-2-2/Table-2-2：**通过**。tiger 目标链在正文、Fig-2-1、Fig-2-2 和 Table-2-2 中统一为 `Boot ROM -> TF-A BL1 -> TF-A BL2 -> TF-A BL31 -> U-Boot BL33 -> Linux Kernel -> UBI rootfs`，旧版“BL1 可选”和 Boot ROM 直达 BL2 旁路已清除。正文明确该链为已经确定、尚待四仓库实现和全链实测验证的目标设计；`bl1.bin`、`bl2.bin`、`bl31.bin`、U-Boot、内核/设备树与 UBI 等仍以目标候选产物或待回填部署形式表述，没有冒充已验证产物。Fig-2-2 将 tiger 目标框与 qemuarm64 实测框完全分开；后者仅呈现 `runqemu / QEMU -> Image -> ext4 rootfs`，并明确没有独立板级 TF-A/U-Boot 构建，符合 T-012 实测边界。
- Fig-2-3：**通过**。Application 位于 `meta-tiger` 外并独立交付，OS/BSP 与 Firmware/Bootloader 位于 `meta-tiger` 的集成职责范围内；MACHINE 描述硬件能力与启动/部署约束，DISTRO 描述发行版策略。这里的“内外”表达逻辑集成归属，不表示 TF-A、U-Boot、Linux 等开发源码仓库物理包含于 `meta-tiger`；Fig-2-4 对四个外部开发态仓库到 `meta-tiger` 集成的关系补足了该边界，三层归属没有技术歧义。
- Fig-2-4：**通过**。图中先分开 Poky `meta` 的 qemuarm64 参考元数据与 `qemu-tiger`/`tf-a-tiger`/`u-boot-tiger`/`linux-tiger` 四个开发态仓库，再由 `meta-tiger` 集成 tiger 目标输入，随后汇入 BitBake 并按 MACHINE 分成 qemuarm64 实测支路和 tiger-aarch64 目标支路；Application 保持独立交付。图形没有暗示 qemuarm64 依赖 `meta-tiger`。共同的 `tmp/deploy/images/<MACHINE>/` 只表示按所选 MACHINE 部署到各自目录，分支框已分别限定实际 `Image + ext4` 与目标完整链，不构成每个 MACHINE 都具有所有产物的承诺。
- U-13/R-6/O-1：**通过**。正文分别说明 `MACHINE_FEATURES` 的机器硬件能力和 `DISTRO_FEATURES` 的发行版软件策略，并把 `COMBINED_FEATURES` 限定为需要两侧共同成立的受控特征交集；固定环境的四项交集仍与 T-012 记录一致，没有写成两个变量的简单拼接，也没有误称所有 recipe 都必须通过交集判断。
- U-14：**通过**。`BBLAYERS` 只界定参与解析的 layer；不同 layer 的同名 recipe 由 `BBFILE_PRIORITY` 决定优先级且该优先级高于版本比较；`PREFERRED_VERSION` 和 `PREFERRED_PROVIDER` 分别处理版本与 provider 选择。正文同时明确普通变量和 `.bbappend` 的合并另有覆盖/解析规则，没有把 layer 列表顺序扩张成通用选择规则。
- U-15/R-4/N-4：**通过**。正文保留 T-012 的实际失败路径并完整说明：当前 SysVinit 配置使包组仍依赖 `udev`；仅追加 `systemd` 后 `PREFERRED_PROVIDER_udev` 改选 systemd；systemd recipe 因缺少同时要求的 `usrmerge` 被跳过；eudev 不再首选而 systemd 又不可构建，最终出现 `Nothing RPROVIDES 'udev'`。正确做法是从 Distro 设置 `INIT_MANAGER = "systemd"`，由 `init-manager-systemd.inc` 同时加入 `systemd usrmerge`、停止回填 `sysvinit` 并切换 init/device-manager 等运行时 provider，与固定提交源码一致。
- R-1~R-5/N-1~N-5 回归检查：**通过**。R-1/N-1 的 PL011/PL031/at24/SPI NOR 源码与器件边界、R-2/N-2 的 `meta`/`meta-poky`/`meta-yocto-bsp` 职责、R-3/N-3 的 recipe 输出引号、R-4/N-4 的真实失败结果均保持原复核结论；R-5/N-5 的“BL1 可选”旧结论已由用户 U-11 明确更新为固定 BL1 目标链，本次按更新后的设计复核通过。R-6/O-1 见 U-13 结论。ASCII 转换未恢复已修正的错误，也未引入新的平台事实。
- 静态证据：四个图题位置为正文第 23/203/268/599 行并各自紧邻 `text` 图块；Markdown 图片引用、现存 SVG、Tab、行尾空格、旧“BL1 可选”措辞和多余 `\"` 均为 0，74 个代码围栏标记成对；Fig-2-1 框线为 74 字符，Fig-2-2~Fig-2-4 框线/内容行为 96 字符。`git diff --check` 通过。
- 未覆盖项：本轮没有重新连接 tiger 服务器执行 T-012，也没有执行尚未实现的 tiger 四仓库全链构建或板级启动；qemuarm64 数值、错误原文和环境输出沿用已完成并经 project-manager 复核的 T-012 证据。A-004 v0.5 的排版规范批准、chapter 2 的读者体验与最终定稿决定不属于 reviewer 技术复核权限，仍由 project-manager 汇总后交用户确认。
- 下一位行动人：**project-manager** 汇总本次技术 pass 与既有呈现 pass，随后交用户确认 chapter 2 与 A-004 v0.5。

#### project-manager 对 U-17 修订与最终技术复核的汇总
- 日期与版本：2026-09-27；正文稳定版 Git `4713576`，writer 记录 `a6845cc`，project-manager 呈现复核 `34f49df`，reviewer 最终技术复核 `480400b`。
- 汇总结论：**可提交用户确认**。U-17 已将 Fig-2-1~Fig-2-4 全部统一为 ASCII，chapter 2 图片引用清零并删除三份 SVG；project-manager 对呈现、层级、连线、空白与意见闭环复核通过，reviewer 对四图技术映射及 U-11/U-13/U-14/U-15 复核通过。T-012 的既有实测与证据边界保持不变，尚未实现的 tiger 四仓库全链仍明确标为目标，不冒充实测。
- 待用户确认：chapter 2 是否以 Git `4713576` 定稿，以及与本章一并提交的 A-004 v0.5 是否批准。用户确认前 T-011 与 T-013 保持 `in_review`。

#### 用户对 Fig-2-1 相邻说明的定稿意见
- 日期、基线与范围：2026-09-27；基线为正文稳定版 Git `4713576`。用户指出 Fig-2-1 后“硬件部分把……列为三个并列功能组，不用树形连线表达不存在的从属关系”把此前修改图形的原因混进了正文。该句属于面向编辑者的修订说明，不应由读者承担。
- U-18｜位置：Fig-2-1 后第一段｜确认的修订方案：删除“不用树形连线表达不存在的从属关系”等修订过程语言，只说明图中实际呈现的硬件分组、目标启动链及尚待实现和实测确认的产物边界。建议改为：“图上方按功能列出 tiger 的计算、内存与存储、外设；下方给出从 Boot ROM 到 UBI rootfs 的目标启动链。具体产物和打包方式仍以后续四个开发仓库的实现与全链实测为准。”不得改动 Fig-2-1、目标启动链或目标/实测边界。
- 处理与复核安排：writer 做单段有界修订并提交处理回复；project-manager 核对过程语言已清除、技术含义未变化、正文无其他改动。该调整不改变 reviewer 已通过的技术映射，不另启技术复核；通过后重新交用户确认 chapter 2 与 A-004 v0.5。

#### writer 对 U-18 的处理回复
- 日期、版本与边界：2026-09-27；作者 writer；正文稳定版 Git `cf9a71c`。本次严格限定为 Fig-2-1 后第一段，不改 Fig-2-1、其他正文、既有技术映射或 A-004 v0.5 状态；不代写 project-manager 或用户结论。
- U-18｜**已修订，待 project-manager 有界复核**：将原段整段替换为登记建议文本：“图上方按功能列出 tiger 的计算、内存与存储、外设；下方给出从 Boot ROM 到 UBI rootfs 的目标启动链。具体产物和打包方式仍以后续四个开发仓库的实现与全链实测为准。”新文本只描述读者实际看到的硬件分组、目标启动链和待实现/实测边界，不再解释此前为什么改图。
- 作者验证：正文相对 Git `4713576` 仅 1 行删除、1 行新增；建议文本精确出现 1 次，“不用树形连线”“不存在的从属关系”均为 0。Fig-2-1 ASCII、目标启动链原文、其他三图和图片目录均与基线一致；chapter 2 仍为 631 行，Tab 为 0、行尾空格为 0，74 个代码围栏标记成对。`git diff --check` 与 Git `cf9a71c` 提交检查通过。

#### project-manager 对 U-18 的有界复核
- 日期、版本与范围：2026-09-27；复核正文稳定版 Git `cf9a71c` 及 writer 记录 `40e7e29`。范围只包括 Fig-2-1 后第一段是否清除修订过程语言、是否保持原技术含义，以及实际差异是否严格限定为该段。
- 结论：**pass**。新段只向读者说明图上方的三类硬件、图下方从 Boot ROM 到 UBI rootfs 的目标启动链，以及具体产物和打包方式仍待四仓库实现与全链实测确认；“不用树形连线”“不存在的从属关系”等编辑过程语言均已清除。
- 差异与回归：`git diff 4713576..cf9a71c` 只有该段 1 行删除、1 行新增；Fig-2-1、其他三图、图片目录及其他正文均未变化，目标启动链原文仍保留。U-17 的呈现 pass 和 reviewer 最终技术 pass 继续有效，无需另启技术复核。
- 下一位行动人：用户确认 chapter 2 是否以 Git `cf9a71c` 定稿，并确认 A-004 v0.5。

#### 用户对 chapter 2 的定稿确认
- 日期与确认对象：2026-09-27；用户再次完整阅读 chapter 2 后确认“这次看起来是 OK 的了”。确认对象为经过 U-18 修订和 project-manager 有界复核的正文 Git `cf9a71c`。
- 结论：chapter 2 定稿，T-011 `completed`。此前 U-17 四图呈现 pass、reviewer 最终技术 pass 及 U-18 有界复核继续作为定稿证据；后续若再次修改正文，须按影响范围重新打开任务和复核。
- 边界：本次表述明确指向“第 2 章的内容”，不自动批准独立成果 A-004 v0.5；T-013 继续 `in_review`，等待用户单独确认。
- 待复核范围：project-manager 只需核对上述单段、过程语言清零和正文差异边界；该修订不改变 reviewer 已通过的技术映射，按登记安排无需另启技术复核。复核通过后重新交用户确认 chapter 2 与 A-004 v0.5。

## T-012：真实环境核验 chapter 2 命令、配置与输出
- 负责人：reviewer
- 状态：completed（2026-09-26 project-manager 复核通过；不符项已转入 T-011，验证门槛随 T-011 修订与复核闭环）
- 授权来源与日期：2026-09-26 用户在 project-manager 会话明确要求 chapter 2 的信息在真实环境检验，并要求后续各章执行同类操作；项目经理据此登记 D-010 与本任务。
- 目标与范围：以 T-011 第 1 轮稳定受评版本 Git `0f2c44c` 为对象，盘点并执行 chapter 2 中可在真实环境核验的命令、配置、路径、变量/provider 解析、layer/recipe 查询和输出示例；逐项核对正文预期与实际结果。机制性结论同时核对对应版本官方文档或源码，但不以资料核查代替可执行项目的实测。reviewer 只提交核验记录与问题，不直接修改受评正文。
- 输入与依赖：T-011 受评稿 Git `0f2c44c`；D-010；A-004 v0.4；T-008/T-009 已使用的 Scarthgap 环境与证据格式。优先复用远程服务器 `tiger` 上既有 Poky Scarthgap 工作区，执行时须重新记录实际主机、系统、Poky/BitBake 提交或版本及构建目录状态；环境不可用时如实标 blocked，不沿用旧结果冒充本次执行。
- 优先级：未设定
- 完成条件与确认方式：形成逐项核验记录，至少包含执行者、日期、正文版本、环境基线、前置条件、命令/操作、预期、实际输出摘要、通过/失败/阻塞/未执行状态及原始证据位置；覆盖本章全部可执行命令与输出块，未执行/不适用项逐项说明。记录经 project-manager 复核；不符项转入 T-011，由 writer 统一修订并由 reviewer 复核后才可关闭 chapter 2 验证门槛。
- 进展：2026-09-26 任务登记。同日 reviewer 执行完毕：在远程 `tiger`（Ubuntu 24.04，Poky scarthgap `77d1feb37e`，BitBake 2.8.1，`MACHINE=qemuarm64`，`DISTRO=poky`）逐项执行本章全部查询命令并核对配置、路径、变量/provider、layer/recipe、镜像与包组源码、deploy 输出；对纯机制结论补查 Poky/BitBake/Linux 6.6.151 源码和官方资料。共登记 N-1~N-5 五个不符项与 O-1 一个非阻断观察。2.6.2 的原文反例按可恢复方式实测：追加 `DISTRO_FEATURES += "systemd"` 后，`bitbake -e core-image-minimal` 实际 rc=1（`udev` 无可构建 provider），与正文“不会报错”相反；测试结束自动恢复，Poky 工作树复核干净。章末 `git tag chapter2` 因 D-011 已确认移除，明确列为不适用而未执行。未修改受评正文。2026-09-26 project-manager 复核通过：版本稳定、范围覆盖、记录字段、证据边界和问题流转符合完成条件；远程完整日志在复核时因 SSH 连接拒绝未能二次读取，关键原文已保存在仓库内记录，此项作为后续证据留存改进，不阻断本任务完成。
- 成果与验证证据：[T-012 chapter 2 命令、配置与输出真实环境核验记录](artifacts/work-records/t012-chapter2-env-check.md)；记录内含执行者、日期、正文版本、环境基线、逐项命令/预期/实际/状态、问题位置与建议。远程原始解析错误留存于 `tiger:/tmp/t012-machine-policy.log`；关键输出已摘录进核验记录，Poky 最终 `git status --short` 为空。
- 阻塞与下一位行动人：无。T-012 完成，不符项已在 T-011 定稿版 Git `cf9a71c` 中处理并由 reviewer 最终复核通过；2026-09-27 用户确认 chapter 2 定稿，验证门槛闭环。
- 更新日期：2026-09-26

## T-013：补充硬件型号与等宽文本排版规则（A-004 v0.5）
- 负责人：writer
- 状态：**completed（2026-09-27 用户明确批准 A-004 v0.5；批准状态回写 Git `36c5e35`，project-manager 复核通过）**
- 授权来源与日期：2026-09-26 用户在 project-manager 会话指出 chapter 2 同段 `**PL011**`/PL011 加粗不一致，要求确定一般准则；project-manager 依据 A-004 v0.4 和全稿定向搜索登记规则边界与实施任务。
- 目标与范围：将 T-011 U-10/U-12 的确认口径写入 A-004 新版本：硬件型号在普通叙述中使用正文体；粗体仅用于首次正式定义的完整概念短语或成组结构化强调；代码性标识使用反引号；真实命令输出保持内容与空白原文，同一已验证输出重复出现时逐字复用；作者绘制的 ASCII 图表在 `text` 代码块内使用固定列宽和空格对齐。同步在 chapter 2 落实两处 PL011 正文体，并以 chapter 1 已验证原文修复 `bitbake-layers show-layers` 三列表格。规则适用于全书后续 P3 修订，不在本任务中脱离逐章流程批量改写所有草稿。
- 输入与依赖：A-004 v0.4（approved）；T-011 U-10/U-12；chapter 2 当前稳定版 Git `bc33817`；全稿 PL011/PL031/Cortex-A53 等型号的定向搜索结果；chapter 2 等宽文本块定向检查结果。
- 优先级：未设定
- 完成条件与确认方式：A-004 更新版本、日期、来源、批准状态和版本记录，新增可执行的硬件型号/粗体/反引号边界、真实命令输出空白保真规则、作者 ASCII 图表等宽对齐规则及正反例；chapter 2 所指段和三列表格按规则修订；project-manager 核对规则与 U-10/U-12 一致，chapter 2 五行 `show-layers` 输出与 chapter 1 已验证块逐字一致，未误改实测内容、代码和输出值；A-004 新版本与 chapter 2 一并交用户确认。
- 进展：2026-09-26 任务登记。现状核查确认 A-004 v0.4 未覆盖硬件型号的粗体边界；chapter 2 L77 同段 `**PL011**`/PL011 混用，全稿同类型号以正文体为主。随后按 U-12 扩围：A-004 v0.4 也未明确等宽文本表格的列对齐规则，chapter 2 `show-layers` 输出的表头与数据列不一致；chapter 1 的同一命令输出已有 T-008 实测和 T-006 E-2 逐字复核，可作为直接修复基线。两项规则内容已在 T-011 U-10/U-12 固化。writer 同轮完成规则写入与 chapter 2 应用，提交 Git `fe72b37`：A-004 版本升至 0.5，当前状态改为 in_review，保留 v0.4 已批准基线并明确 v0.5 不继承批准；§4 新增硬件型号/粗体/代码性标识边界及正反例，§5 新增真实输出空白保真、已验证输出逐字复用和作者 ASCII 图表固定列宽规则及正反例；成果索引同步更新为 v0.5/in_review。chapter 2 两处 PL011 与 `show-layers` 输出已按规则修订。
  - writer 批准状态回写（2026-09-27）：用户明确表示“批准 A-004 v0.5”。writer 在不改动五项 v0.5 规则实质的前提下，将 A-004 元信息状态改为 approved，补入批准原话、日期及生效版本记录，移除当前状态中的待确认表述，并把 §4/§5 五项新增规则的标签改为“2026-09-27 用户批准”；成果索引同步为 v0.5/approved。回写提交为 Git `36c5e35`。
- 成果与验证证据：[A-004 体例约定 v0.5](artifacts/A-004-体例约定草案.md)，规则内容提交 Git `fe72b37`，批准状态回写 Git `36c5e35`；[成果索引](artifacts/README.md) 已同步为 T-005/T-013、v0.5、approved，并记录用户批准原话与日期。writer 回写验证：A-004 元信息、批准依据、版本记录、正文生效说明和五项 v0.5 条款标签均指向 2026-09-27 用户批准；定向检查 `待确认|in_review|尚待用户确认|正在复核` 在 A-004 内为 0；回写 diff 只涉及批准状态及标签，不改变已核对的规则实质；`git diff --check` 与 Git `36c5e35` 提交检查通过。chapter 2 的既有应用与验证证据继续有效。
- 阻塞与下一位行动人：无。project-manager 复核确认 A-004 元信息、批准依据、版本记录、五项 v0.5 条款标签与成果索引均一致指向 2026-09-27 用户批准；`36c5e35` 只回写批准状态与标签，未改变规则实质。T-013 关闭，A-004 v0.5 自此作为后续 P3 逐章修订基线；chapter 3 工作转入 T-014/T-015。
- 更新日期：2026-09-27

## T-014：chapter 3《搭起 meta-tiger 的骨架》修订与第 1 轮评审（P3 第二章）
- 负责人：writer（自查修订与统一修订）；reviewer（技术审校与复核）；project-manager（流程、呈现与意见闭环）；yocto-engineer（Docker 复验与补证）；用户（通读意见与定稿确认）
- 状态：completed（2026-10-08 用户最终确认；同日补录 OPC 收尾记录）
- 授权来源与日期：2026-09-27 用户批准 A-004 v0.5；project-manager 在批准前已明确“随后关闭 T-013，并登记、启动第 3 章的修订与真实环境核验流程”，用户批准构成按该次序继续执行的授权。依据 A-002 v0.5 P3、D-007、D-010、D-011。
- 目标与范围：以 `workspace/yocto/task04-3-搭起meta-tiger的骨架.md` 当前草稿（676 行）为对象，按 chapter 1/2 已定型流程完成 writer 自查修订、T-015 真实环境核验、reviewer 技术审校、project-manager 呈现/流程复核、用户通读意见、writer 统一修订、reviewer 针对性复核及用户定稿确认。内容覆盖 `meta-tiger` 目录骨架、`layer.conf`、README/COPYING.MIT/MAINTAINERS、layer 注册、`yocto-check-layer`、Git 初始化及两组错误实验。
- 输入与依赖：A-004 v0.5（approved，Git `36c5e35`）；A-002 v0.5；A-003（chapter 1~5 无挂账注记，但不免除 D-010 逐章实测）；D-007/D-010/D-011；T-008~T-012 的实测证据格式；chapter 2 定稿 Git `cf9a71c`。本章不依赖 P0.5 四个 tiger 开发仓库，但会在真实环境创建并验证 `meta-tiger` 集成仓库。
- 优先级：未设定
- 完成条件与确认方式：①writer 全文自查并按 A-004 v0.5 修订标题层级、正文/对话引号、术语、代码性标识、列表、输出空白和作者 ASCII 图表；②25 处 `<your-username>` 按固化环境回填 `/home/oops`；③按 D-011 清除读者可见 `task NN` 和章末 `git tag chapter3` 教学流程；④重新判定 Fig-3-1/2 的实际形态——目录结构图须符合 ASCII 固定列宽规则，变量速查内容若本质为表格则使用 Table 编号，不以 Fig 标题包裹 Markdown 表格；⑤T-015 覆盖本章可执行命令、配置、路径、输出、失败/回滚行为和构建副作用；⑥评审与实测不符项经统一修订和复核闭环；⑦用户确认定稿。
- 进展：2026-09-27 任务登记。基线盘点：草稿 676 行，章标题当前为 H2、7 个节标题为 H3、2 个小节标题为 H4；82 个代码围栏标记；2 个 Fig 标题，其中 Fig-3-1 为含 Unicode 树线和中文标注的字符目录树，Fig-3-2 实际为 Markdown 表格；25 处 `<your-username>`、3 处读者可见 `task NN`、1 处 `git tag chapter3`，无 `*` 列表项。上述计数只用于锁定首轮修订输入，不替代 writer 全文自查。
  - writer 作者自查修订（2026-09-27）：按 SESSION_PROTOCOL 刷新身份与当前任务，完整读取 T-014/T-015、A-004 v0.5、A-003 chapter 1~5 适用范围、D-007/D-010/D-011、T-012 核验记录及 chapter 3 全文；以 Git `79417b6` 为基线修订，稳定受评正文提交为 Git `37116d9`（656 行）。标题归一为 1 个 H1、7 个 H2、2 个 H3；正文和对话中的 ASCII 直引号清零，代码、配置和输出内直引号保持不变；25 处 `<your-username>` 全部回填 `/home/oops`，不再保留读者替换提示。
  - D-011 与图表处理：3 处读者可见 `task NN` 和 `git tag chapter3` 及相邻标签教学全部移除，保留独立仓库的 `git init`、暂存、提交、状态和日志检查。Fig-3-1 改为 13 行、每行 74 字符的纯 ASCII 固定列宽目录图，中文说明移到图外；原 Fig-3-2 按实际形态改为 Table-3-1。图内非 ASCII、制表符和行尾空白均为 0。
  - 技术自查：收紧 `BBFILE_PRIORITY` 解释，明确它用于同名 recipe 选择，不能推导为普通变量或 `.bbappend` 的全局覆盖；官方三层 `show-layers` 两处文本逐字复用 chapter 1 已验证五行基线；构建比较基线沿用已确认的 Poky 5.0.20/4073 任务并明确仅作比较。chapter 3 新增 layer 行、官方目录与 `layer.conf` 内容、`add-layer`/`show-recipes`/构建/`yocto-check-layer`/Git 输出及两组错误实验均显式标为待本章实测，未冒充本轮执行结果。
  - T-012 N-1~N-5/O-1 证据应用：N-2 用于避免把 layer 优先级和职责写成全局覆盖；N-3 用于保持代码/输出的原始引号与空白；N-4 用于把错误注入、返回码、自动恢复和最终工作区状态列为一组验证链；O-1 用于给环境相关输出保留漂移边界。N-1 的 Linux 驱动归属与 N-5 的启动阶段映射不直接进入本章技术范围，未外推为 chapter 3 事实。六项历史证据均不替代 T-015 的本章实测。
  - 作者检查结果：`git diff --check` 通过；代码围栏 76 个、成对闭合；正文标题计数符合 A-004；正文剔除行内代码后的 ASCII 直引号 0；`<your-username>`、读者可见 `task NN`、`git tag`、`Fig-3-2`、Unicode 树线、5.0.18 与 4059 均为 0；两个 `show-layers` 块的官方三层五行均与 chapter 1 已验证文本逐字一致。未决项仅为 T-015 范围内的真实命令输出、失败/回滚、构建副作用和清理状态，不阻塞提交稳定受评稿。
  - reviewer 技术审校与 T-015 实测（2026-09-27）：以 Git `37116d9` 为不变受评基线，完成全文技术审校及 12 组真实环境核验；9 组通过、3 组局部不符，构建与两次 `yocto-check-layer` 均成功，大小写兼容值错误按预期失败并自动回滚，探针配方清理后两个远程 Git 工作树均干净。提交 R-1～R-6；结论为 `revise`，不直接修改受评正文。
  - 2026-10-03 至 2026-10-04 Docker 复验与补证：`yocto-engineer` 在容器 `books`、Poky 5.0.20 / BitBake 2.8.1 环境中完成 9 项必测范围及补证。实测确认 collection ID 为 `tiger`，`show-recipes` provider 为目录层名 `meta-tiger`；空 layer 查询会输出 `BBFILE_PATTERN_tiger` 警告但 rc=0；完整 `yocto-check-layer` 运行 8 项测试、跳过 2 类检查、出现 1 项 `unexpected success`，最终 `OK` / `PASS` / rc=0；错误 `Scarthgap` 被拒绝且 `bblayers.conf` 自动回滚；正文使用的 `recipes-bsp` 错误/正确层级对照成立；隔离副本完成首次 Git 初始化与 root commit。原始报告、日志和脚本于 2026-10-08 从源码历史提交 `f5d5fffd972845bb52e6f2a2e9ef36986d3667e1` 补录到 OPC 工作记录，未重新放入书稿仓库。
  - 2026-10-03 至 2026-10-08 统一修订与逐项审校：用户围绕命名与机制边界、验证输出呈现、Git 教程顺序、失败路径说明、LTS/点版本表述及冗余旁注持续逐项审校；writer 只修改 chapter 3，并在每轮修改前后执行差异检查；reviewer 对每轮实际 diff 做针对性复核，`yocto-engineer` 对涉及 Yocto 机制与验证证据的条目补充核对。所有必须修正项均已处理，最终审校结论为 `pass`。
  - 用户定稿确认与源码集成（2026-10-08）：用户再次通读后明确表示“这次没有问题了”，完成 D-007/D-003 所需最终确认。短期分支过程提交随后被整理为精简功能提交 `9c74596591728c0f2d614e357059034551a42dca`，并以 `--no-ff` 合入 `main` 形成 merge commit `f444790f352b46f699fd3d46198f8b9b9f089a62`；父提交为 `4bc485e940bce6c8bf8978d57ae40d8d26c031a4` 与 `9c74596591728c0f2d614e357059034551a42dca`。最终净差异仅 `yocto/task04-3-搭起meta-tiger的骨架.md`，215 insertions / 123 deletions；验证材料未进入 `main` 可达文件树。`origin/main` 已实时核对为 `f444790f...`。
  - OPC 补录说明（2026-10-08）：上述 2026-10-03 至 2026-10-08 的工作此前未形成 OPC 阶段提交；本次按真实发生日期与源码证据补录并收尾，不声称期间已经存在 OPC 提交。
- 成果与验证证据：[chapter 3 最终定稿](https://github.com/yinzhongkai/book-yocto/blob/f444790f352b46f699fd3d46198f8b9b9f089a62/yocto/task04-3-%E6%90%AD%E8%B5%B7meta-tiger%E7%9A%84%E9%AA%A8%E6%9E%B6.md)，源码 merge Git `f444790f352b46f699fd3d46198f8b9b9f089a62`；[T-014 最终 Docker 复验报告](artifacts/work-records/t014-chapter3-final-revalidation/report.md)及同目录原始/补充日志与脚本；[T-015 核验记录](artifacts/work-records/t015-chapter3-env-check.md)；[T-015 原始日志](artifacts/work-records/t015-chapter3-raw.log)。
- 阻塞与下一位行动人：无；T-014 已完成。chapter 3 后续仅在发现新的已证实问题时另行登记任务；当前可由 project-manager 按既定 P3 节奏安排 chapter 4。

### 本轮评审：chapter 3 第 1 轮稳定受评稿，Git `37116d9`

- 受评正文：`workspace/yocto/task04-3-搭起meta-tiger的骨架.md`
- 安排来源与日期：T-014 已登记 reviewer 技术审校职责；2026-09-27 用户明确指示“你叫 review 执行吧”，同时授权 T-015 远程实测。
- 参与成员、各自范围与完成条件：writer 负责稳定受评稿与统一修订；reviewer 负责技术审校、T-015 实测及修订后针对性复核；project-manager 负责呈现、流程与意见闭环；用户负责通读意见和定稿确认。
- 本轮进度与下一位行动人：本轮已完成。reviewer、project-manager 与用户意见均已提交并经 writer 统一修订；Docker 复验及补证完成，reviewer 最终复核 `pass`，用户于 2026-10-08 确认定稿，源码已合并并推送。

#### reviewer 的意见

- 日期、评审依据与未覆盖项：2026-09-27；完整读取 A-004 v0.5、D-007/D-010/D-011、T-012 与 chapter 3 全文，并以远程 Poky `77d1feb37e`、BitBake 2.8.1 的 T-015 实测及固定版本源码为依据。未覆盖 project-manager 的呈现/流程复核、用户通读及后续章节才引入的真实 BSP 配方与 MACHINE 配置。
- 结论：`revise`。
- R-1（L60-66，原稿责任人 writer，中）：把所有 layer 名、大小写/连字符和 `recipes-*` 类别写成“雷打不动”或既定封闭规则，超出实际机制。Poky 文档明确 `meta-` 前缀并非严格要求，类别目录也主要是社区组织约定。建议改成“本项目采用、社区常见”，保留 `conf/layer.conf` 才是可加载 layer 的硬要求。
- R-2（L151-166，原稿责任人 writer，中）：正文称“接下来是三个带 `_meta-tiger` 后缀的变量”，但列出的 `BBFILE_COLLECTIONS` 本身没有该后缀。建议改为：共享变量 `BBFILE_COLLECTIONS` 声明集合名；`BBFILE_PATTERN_meta-tiger`、`BBFILE_PRIORITY_meta-tiger`、`LAYERDEPENDS_meta-tiger`、`LAYERSERIES_COMPAT_meta-tiger` 用集合名作覆盖后缀，并据此重写“互相覆盖”的解释。
- R-3（L149、L598-620，原稿责任人 writer，中）：`recipes-*/*/*.bb` 的两级目录要求来自本章写入 `BBFILES` 的通配模式，不是 BitBake 对所有 layer 的普遍目录机制。建议把“不是风格建议，是机制约定”限定为“按本层当前模式会被这样匹配”，并与 L620 的正确因果表述统一。
- R-4（L395-402、L587-596，原稿责任人 writer，高）：空 layer 和错误 recipe 层级查询都会打印 `WARNING: No bb files in default matched BBFILE_PATTERN_meta-tiger ...`；`show-recipes | grep -i tiger` 还会因警告含 `tiger` 而返回成功，不是“标准输出为空”。建议按 T-015 N-1 选择记录警告或配置 `BBFILE_PATTERN_IGNORE_EMPTY_meta-tiger`，随后重跑并同步完整配置、Table-3-1、验证命令和解释。
- R-5（L442-464，原稿责任人 writer，中）：`yocto-check-layer` 的实际测试集合和输出格式与预期块不同；固定环境运行 8 项测试，`test_patches_upstream_status` 为 `unexpected success`，但最终 rc=0、`PASS`。建议按 T-015 N-2 回填关键输出，并把版本相关测试项留作可解释省略。
- R-6（L471，原稿责任人 writer，低）：`yocto-check-layer` 是兼容性检查工具，但通过脚本不是取得 “Yocto Project Compatible” 认定的完整流程。建议改成“可用于兼容计划申请前的技术自检”，并说明认定还受计划申请条件和审核流程约束，避免读者把本地 PASS 等同于获得徽标。
- 通过项：目录骨架与 Fig-3-1 映射、完整 `layer.conf` 实体和 Table-3-1 映射、priority/依赖/兼容系列语义、文档三件套、layer 注册、4073 任务构建、Git 独立仓库、兼容值失败与自动回滚、正确 recipe 层级和最终清理均有实测或源码证据支持。
- 更新日期：2026-09-27

#### project-manager 的意见

- 日期、评审依据与范围：2026-09-27；完整读取 Git `37116d9` 的 chapter 3 正文、reviewer R-1～R-6、T-015 核验记录与原始日志，并复核标题层级、图表形态、输出呈现、内部流程清理和首轮意见流转。本评审不替代 reviewer 的技术结论，也不代替用户通读。
- 结论：`revise（project-manager 范围）`。
- PM-1（中，状态与呈现，原稿责任人 writer）：T-015 已完成 12 组真实环境核验，但正文从 3.1 到 3.7 仍保留“预期目录项，待本章实测核对”“实际结果由本章实测确认”“准确输出待真实环境复验”等验证前措辞，章末也仍把整章描述为等待复验。这会让读者误以为当前稿没有真实证据，并可能使统一修订只处理 N-1/N-2 的不符输出而遗漏 V-1～V-12 已通过项。建议 writer 以 T-015 为唯一实测依据，将全章验证前标记统一改成已实测口径；真实输出按 N-1/N-2/O-1 与 R-4/R-5 修订，已经相符的输出去掉“待核对”而不扩大结论。
- 通过项：1 个章标题、7 个节标题、2 个小节标题的层级清楚；Fig-3-1 为纯 ASCII 固定列宽目录图且图题紧邻图块，原变量图已按实际形态改为 Table-3-1；四列 `show-layers` 输出保持等宽对齐；正文无 `<your-username>`、读者可见 `task NN` 或章末 `git tag` 流程；列表、对话引号、代码标识和文件路径呈现符合 A-004 v0.5。未另登记与 reviewer R-1～R-6 重复的问题。
- 下一步：用户继续通读同一 Git `37116d9` 并提交意见；用户确认本轮意见到齐后，writer 一次处理 R-1～R-6、T-015 N-1/N-2/O-1 与 PM-1，避免评审期间反复改动受评正文。
- 更新日期：2026-09-27

#### 用户的意见

- U-1（L17，语气与人物塑造）：原句“但你这种人，多半要踩一两个坑”把调侃直接指向阿凯本人，语气不够尊重，也不符合达哥作为指导者的表达。修订时把焦点转回第一次搭建 layer 的客观过程；建议改为：“顺利的话一上午。”达哥顿了顿，“不过第一次搭 layer，踩上一两个坑也很正常。”
- U-2（L33、L50 等全章同类位置，读者可见的内部注记）：用户指出“输出（预期关键行，待本章实测核对）”中的“待本章实测核对”像编辑注释。判断成立：A-004 v0.5 要求示意输出标注保留至实测回填完成，而 T-015 已完成，因此这些验证前标记已经到达移除时点。writer 统一修订时与 PM-1 合并处理：完整实测输出使用“输出：”，节选使用“输出（关键行）：”；只有确实仍未执行或随环境变化的内容才保留明确边界，不能继续笼统写“待本章实测核对”。
- U-3（L72，指代与逻辑关系）：原句“按你那张地图，哪一格将来归哪个目录”中的“格”指代不够明确，而且容易读成图中方框从属于目录。修订时直接说明组件落入对应目录，再承接项目全景图；建议整句改为：“对，但别贪多。”达哥说，“你现在只需要 `recipes-bsp`、`recipes-core`、`recipes-kernel` 三个。TF-A 和 U-Boot 后续放进 `recipes-bsp`，linux-tiger 放进 `recipes-kernel`，镜像配方和包组放进 `recipes-core`。这样就能和昨天那张项目全景图对应上。”
- U-4（L181-L195、Table-3-1 及相关输出，collection 命名）：用户提出 `BBFILE_COLLECTIONS += "meta-tiger"` 是否直接使用 `tiger` 更好，并点名请 `yocto-engineer` 确认。`yocto-engineer` 对固定 Poky `77d1feb37e` 的创建工具、模板、BitBake 解析与查询实现以及公开仓库做了只读核查，结论为保留 `meta-tiger`：两种名称在 BitBake 中均合法，collection 是可独立于目录名的逻辑标识；Scarthgap 的 `bitbake-layers create-layer meta-tiger` 默认使用目录基名，只有显式指定 `--layerid tiger` 才会改成短名。公开仓库 `https://github.com/yinzhongkai/meta-tiger` 的 HEAD `0e3da48` 与 T-015 实测配置均已使用 `meta-tiger`。改名没有功能收益，却必须同步重命名 `BBFILE_PATTERN_*`、`BBFILE_PRIORITY_*`、`LAYERDEPENDS_*`、`LAYERSERIES_COMPAT_*` 等变量，更新 `show-layers`、警告文本和未来依赖声明，并重跑相关实测。处理结论：不改 collection ID；writer 随 R-2 修订时可补充“collection 是逻辑标识，不要求与目录名相同；本项目选择同名以减少映射负担”。
- 当前状态：该条是 Git `37116d9` 中间稿的历史意见。2026-10-03 复验与最终修订改用 collection `tiger`，并明确 `show-recipes` provider 仍显示目录层名 `meta-tiger`；两者含义不同。最终稿已通过 reviewer 复核并由用户确认，条目关闭。
- 更新日期：2026-10-08

#### 统一修订、复核与定稿（2026-10-03 至 2026-10-08）

- 用户逐项审校：用户围绕教程叙事、目录与 collection/provider 命名、真实输出、Git 初始化流程、错误实验、LTS 基线表述和验证报告式旁注连续提出具体意见，并在每轮作者修改后继续通读；这些意见均由 project-manager 分流给 writer、reviewer 或 `yocto-engineer`，未由项目经理代替专业成员直接改稿。
- writer 统一修订：writer 仅修改 `yocto/task04-3-搭起meta-tiger的骨架.md`，把 R-1～R-6、T-015 N-1/N-2/O-1、PM-1、U-1～U-4 及后续逐项意见落实到正文；内部验证材料与审计旁注从书稿中清除，真实输出、机制边界和读者所需提示保留。
- reviewer 与 Yocto 复核：reviewer 对每轮实际差异执行针对性复核，最终结论为 `pass`；`yocto-engineer` 在 Docker 中完成最终复验与补证，关键裁决及可审计证据见本任务进展和工作记录。
- 用户最终确认：2026-10-08 用户再次通读 chapter 3 后明确表示“这次没有问题了”，满足本任务完成条件中的用户定稿确认。
- 源码收口：最终内容整理为 `9c74596591728c0f2d614e357059034551a42dca`，再以 merge commit `f444790f352b46f699fd3d46198f8b9b9f089a62` 合入并推送 `main`；最终净差异仅 chapter 3 正文。过程验证资料没有进入书稿主线，按 D-012 保存于 OPC 工作记录。
- 记录边界：本节于 2026-10-08 事后补录真实过程与证据；不伪造 2026-10-03 至 2026-10-07 的 OPC 提交。

## T-015：真实环境核验 chapter 3 命令、配置与输出
- 负责人：reviewer
- 状态：completed（2026-09-27 project-manager 复核通过）
- 授权来源与日期：D-010 要求 chapter 2 及后续各章逐章执行真实环境核验；2026-09-27 用户批准 A-004 v0.5 并授权启动 chapter 3 流程。
- 目标与范围：以 T-014 第 1 轮稳定受评版本为对象，在与正文固化环境一致的真实 Poky Scarthgap 环境中逐项执行或核对 chapter 3 的命令、配置、路径、输出和失败/回滚行为。至少覆盖官方 layer 目录与 `layer.conf`、`meta-tiger` 目录和文件创建、`bitbake-layers add-layer/show-layers/show-recipes`、`bitbake core-image-minimal`、`yocto-check-layer`、Git 初始化/提交/日志、错误 `LAYERSERIES_COMPAT` 的拒绝与 `bblayers.conf` 回滚、错误 recipe 目录层级的不可见性及修复后的可见性、实验清理与工作区状态。
- 输入与依赖：T-014 第 1 轮稳定受评提交 Git `37116d9`；A-004 v0.5 approved；D-010/D-011；T-012 核验记录格式；远程 `tiger` 上 Poky Scarthgap 固化环境。执行前须记录主机、系统、Poky/BitBake 提交或版本、构建目录及既有 `meta-tiger` 状态；不得把历史输出冒充本次执行。
- 优先级：未设定
- 完成条件与确认方式：形成仓库内核验记录，逐项包含正文位置、前置条件、命令/操作、预期、实际输出摘要、状态、证据位置和恢复结果；真实输出按 A-004 v0.5 保留原始空白；破坏性示例必须可恢复并确认 Poky 与 `meta-tiger` 最终状态；不符项登记到 T-014，由 writer 统一修订并由 reviewer 复核。project-manager 复核记录范围、证据和问题流转。
- 进展：2026-09-27 writer 锁定输入基线 Git `37116d9`；正文中所有 chapter 3 特有输出、失败/回滚行为、构建副作用和清理结果均保留可见待实测边界。reviewer 随后完成只读盘点：远程 `tiger` 为 Ubuntu 24.04.4，Poky `77d1feb37e`，BitBake 2.8.1；Poky 工作树干净，`/home/oops/workspace/meta-tiger` 不存在，`bblayers.conf` 仅含三个官方 layer，盘点前后配置哈希一致；固定版本源码确认 `add-layer` 解析失败会恢复 `bblayers.conf`，并核对 `yocto-check-layer` 的 layer 类型与 README 检查机制。自动审批曾因共享环境持久副作用拒绝完整实验；同日用户在知悉具体操作后明确指示“你叫 review 执行吧”，批准创建并提交 `meta-tiger`、备份后修改 `bblayers.conf`、运行构建与 `yocto-check-layer`、临时注入两组错误并恢复。
  - 完整执行结果（2026-09-27）：12 组核验中 9 组通过、3 组局部不符、0 阻塞、0 未执行。`bitbake core-image-minimal` rc=0，4073/4073 任务均无需重跑且全部成功；`yocto-check-layer` 在 Git 初始化前后两次均 rc=0、PASS；错误 `LAYERSERIES_COMPAT = "Scarthgap"` 的 `add-layer` rc=1，配置哈希证明自动回滚；错误 recipe 深度不收录配方，修正后显示 `tiger-probe` 0.1；探针随后删除。
  - 不符项与观察项：N-1，空 layer 与错误 recipe 层级实际打印 `No bb files ...` 警告，正文“标准输出为空”和管道验证不成立；N-2，`yocto-check-layer` 实际测试集合、分行格式及 `unexpected success` 与预期块不同，但最终 PASS；O-1，正文先构建后初始化 Git，Build Configuration 中新层版本显示 `<unknown>:<unknown>`，不影响构建成功。三项均已流转至 T-014 的 R-4/R-5 及统一修订范围。
  - 最终状态：远程 `/home/oops/workspace/meta-tiger` 已建立独立 `main` 仓库，提交 `0e3da48 Initial meta-tiger layer skeleton`；该 layer 正确注册且 priority 为 6。Poky 与 `meta-tiger` 工作树均干净，`local.conf` 哈希保持 `c4628c9a913df0cf0f3d2f891e0f34af3852664855e28700f42ca57e140f6d20`，未残留探针配方。
  - project-manager 复核（2026-09-27）：通过。核验记录覆盖 T-015 的全部完成条件；12 组结果均包含正文位置、前置、操作、预期、实际、状态与恢复信息。原始日志实测为 545 行，SHA-256 与记录值 `89097abc9c4f9199fd6a634ecb5edfe209bec852020fc7a3e3dfbf52cb8266b7` 一致；Git `37116d9..62116ba` 未修改受评正文。N-1/N-2/O-1 已流转到 T-014，远端干净终态有日志 L497-L545 支撑。成功执行完成后的附加 SSH 复查被拒绝，不覆盖或冒充已经保存的终态证据，不阻断任务关闭。
- 成果与验证证据：[T-015 真实环境核验记录](artifacts/work-records/t015-chapter3-env-check.md)；[545 行原始执行日志](artifacts/work-records/t015-chapter3-raw.log)，SHA-256 `89097abc9c4f9199fd6a634ecb5edfe209bec852020fc7a3e3dfbf52cb8266b7`；远程 `meta-tiger` 提交 `0e3da48`。
- 阻塞与下一位行动人：无；T-015 已关闭。N-1/N-2/O-1 已在 T-014 最终修订、复核与用户确认中闭环；2026-10-08 补录时不再存在后续行动。
- 更新日期：2026-09-27

## T-016：chapter 4《让 QEMU 长出 tiger 这块板》修订与第 1 轮评审（P3 第三章）
- 负责人：architect（平台设计前置阶段、接口契约及设计问题修订）；writer（章节蓝图、作者自查与统一修订）；qemu-engineer（设计可实现性核对、tiger QEMU 模型代码、正确性、模型测试与 patch 交付）；yocto-engineer（设计集成约束核对、patch 与 metadata 集成、BitBake 构建、逐章真实环境核验和系统验证）；reviewer（独立技术审校与复核）；project-manager（计划、评审安排与意见闭环）；用户（平台设计基线与章节定稿确认）
- 状态：completed（2026-11-20 用户明确“可以打上完成的标记吧”；第 4 章正文确认、工程验证、合入推送、WORKSPACE 回写、chapter4 标签及交接收尾均已核对，见 D-016 及本任务最终结案记录）
- 授权来源与日期：2026-10-08 用户在 project-manager 会话要求创建 feature 分支；2026-10-09 用户确认 D-013 的“上游源码 + 临时 devtool workspace + `meta-tiger` patch”模型，并明确指示按该方案执行。授权覆盖 T-016 范围调整、作者修订、QEMU 实际实现与验证、评审和跨章影响登记；不将尚未发生的正文修订、工程实现、评审或核验写成进展。
  - 2026-10-11 分工刷新依据：用户明确要求新增 QEMU 工程师，已由超级管理员登记到 TEAM 并细化两个工程成员的 scope（PROJECT 成员配置记录、H-002）；同日用户在 project-manager 会话报告创建完成并询问下一步。project-manager 在既有 T-016 授权范围内安排模型开发与集成验证的职责和串行次序，不改变 D-013 或章节验收标准。
  - 2026-10-11 平台设计前置安排依据：用户采纳优先新增 tiger 系统架构师的建议并明确要求建员，配置已提交为 `737d1d78fdc858c60e81b8eace9f8c1ede59a804`；随后用户报告架构师会话已经创建。project-manager 接收 H-003，在既有范围内将平台设计、必要的专业核对与用户确认置于章节蓝图和模型实施之前；会话创建不等于初始化或设计完成。
  - 2026-10-11 用户对 A-005 v0.1 提交两条意见，并明确本轮仅这两条：NAND 走 SPI 接入；chapter 4 只实现最小可启动 machine，功能随书目章节演进补充。具体内容见本任务第 1 轮设计核对的 U-A005-01/U-A005-02；建议提交完毕不等于设计版本已批准。
  - 2026-10-11 用户明确回复“批准 v0.2”，确认固定于 `08bdf9c08d6d8cbd8836df3771ffd28231470059` 的 A-005 v0.2 为本章最小设计基线，见 D-014；用户既有直接协调授权继续用于按依赖串行衔接成员，不新增会话或扩大各成员 scope。
- 变更类型：feature
- OPC 开发分支与目标：`feature/book-yocto/t-016-chapter4-revision` → `project/book-yocto`
- OPC 合入前目标提交：本轮功能整理实际核对的 `project/book-yocto` 头为 `23f0970b354877626660f9459221038496a4ef56`，亦为原范围首笔 `44b272d92735b38474bf943fae21c042070265d8` 的父提交。旧框架基线记录 `b60e166229d2e6b8461ec4fe663e541c2e9ad969` 和原任务创建头 `f3d8c2ff882e0542f86650829d99feb0dc523729` 保留为历史依据。
- 成果物仓库及开发分支：`git@github.com:yinzhongkai/book-yocto.git`，`feature/t-016-chapter4-revision` → `main`
- 工程成果物仓库及基线：`ssh tiger:/home/oops/workspace/meta-tiger`，`git@github.com:yinzhongkai/meta-tiger.git`，启动 revision `0e3da48b34ef772532535a730a21878cc30ccf67`；2026-11-20 按用户指定新建目标分支 `main`，合入并推送 `79d9696c1d37fcbf65724eb05a253b3168d2eab7`。随后按用户要求清理原 `master` 和 `feature/t-016-chapter4-revision` 的本机及 GitHub 分支引用，原开发头 `3a775412328b2e046ac327c5af161978d6f8e25a` 仍由本机恢复引用和 bundle 保留。本轮核对本机同级工程副本及 GitHub 引用，服务器 checkout 未重新核对；早期阶段的交接头、构建 metadata 及原始证据按执行时点保留。
- 成果物仓库合入后的最终提交：书稿为 `main@619c4efcd57a08818572f360b61b97abe2462ed0`，meta-tiger 为 `main@79d9696c1d37fcbf65724eb05a253b3168d2eab7`，两者均已推送、核对并回写 WORKSPACE。原书稿开发头 `f6b45b536158570813442841bcff27da052d1c93` 由本机恢复点保留，原书稿开发分支已按用户要求清理。
- 目标与范围：以 `yocto/task05-4-让QEMU长出tiger这块板.md` 为本轮唯一正文对象，按 P3 流程完成作者自查与修订、逐章真实环境核验、专业评审、用户通读、统一修订、复核和定稿。正文不再假设或克隆 `qemu-tiger` 仓库：只用最少量 `devtool` 命令取得可修改的 QEMU 上游源码工作区并完成真实 tiger machine 修改，不在本章系统讲解 workspace 内部机制或把 `devtool finish` 作为主线；重点展示真实 QEMU patch 的可读内容、`meta-tiger` 中 `.bbappend`/`SRC_URI` 集成、清理临时 workspace 后的干净重构建，以及 `runqemu` 启动验证。同步处理 D-011 与 A-004 v0.5；后续 19 个受影响书稿文件的统一改写由 T-017 跟踪，本任务只登记必要的前后章衔接要求。
  - 本章实现边界（2026-10-11 用户明确）：交付最小可启动 machine，CPU 实际执行选定的最小测试固件并产生可核对的启动证据；具体最小设备、固件和启动命令经本轮核对确定。NAND/SPI 存储、完整 TF-A/U-Boot/Linux 启动链、watchdog 等功能按后续章节逐步补充，不作为 chapter 4 必须提前完成的能力。D-013 的真实 patch、正式集成、清理 workspace 后干净构建和 `runqemu` 验证继续保留；全书最终完整平台与实测目标不因此取消。
- 输入与依赖：A-002 v0.8（draft，任务安排以本条为准）、A-003 v0.1、A-004 v0.5（approved）、D-001、D-007、D-010、D-011、D-013、H-002/H-003、architect 与两个工程成员的当前 scope、chapter 3 最终 merge commit `f444790f352b46f699fd3d46198f8b9b9f089a62`。architect 先从已有书稿整理平台约定、来源和冲突，形成版本化设计候选稿；qemu-engineer 与 yocto-engineer 在各自专业范围核对实际配方、上游版本、模型能力及构建和启动约束，用户确认本章实施所需契约后，writer 再形成章节蓝图、可验证对象与教学边界。平台设计与运行证据分别记录，NAND、内核启动、watchdog 等后续能力分阶段说明；关键缺口交 project-manager/用户协调，不把假设或已批准的教学叙述自动当作已实现硬件事实。书稿修改使用现有配对 feature 分支；远程 `meta-tiger` 实际访问或写入前须核对相应授权和 checkout。
- 优先级：未设定
- 完成条件与确认方式：①architect 提交版本化平台设计，明确 chapter 4 的 CPU、地址布局、设备/中断、启动/复位及接口契约；专业核对和用户确认覆盖本章实施所需部分，影响主线的设计缺口已解决，后续能力和未验证项明确；writer 据此提交章节蓝图及经真实工程证据校准的稳定受评稿，正确区分 chapter 4 的 `devtool` 最少使用和 chapter 15 的系统讲解；②qemu-engineer 基于 Poky/Scarthgap 配方锁定的上游版本与已确认平台契约实现本章 tiger QEMU 修改，交付真实 patch、应用顺序、模型接口、测试命令、实际结果、日志和未覆盖项，长期 patch 保存于 `meta-tiger`；③yocto-engineer 在同一任务分支完成 `.bbappend`、`SRC_URI` 和配置集成，清理/reset 临时 devtool workspace 后，仅依靠 Poky + `meta-tiger` 从干净状态重新构建，并以 `runqemu` 验证正文主线，按 D-010 保存命令、配置、路径、输出和原始证据；模型测试与系统验证分别记录，作者自测不冒充独立审查；④reviewer、project-manager 与用户意见按稳定版本汇集后由 writer 统一修订，architect 负责设计契约一致性核对与设计问题修订，工程成员按各自 scope 提供技术核对和问题修复，相关成员完成针对性复核，用户确认定稿；⑤按各成果物仓库实际配置分别同步目标分支并记录合入前目标提交，整理和验证功能提交，以 `--ff-only` 合入长期分支，再回写各仓库合入后的最终提交、任务证据和工作区精确版本；⑥全部最终验证通过后才安全删除开发分支。
- 进展：2026-10-08 从最新书稿 `main`（`f444790f...`）创建并推送 `feature/t-016-chapter4-revision`；从最新 OPC `project/book-yocto`（`f3d8c2ff...`）创建并推送 `feature/book-yocto/t-016-chapter4-revision`。2026-10-09 用户确认 D-013，项目经理已将 chapter 4 改为“最少 devtool → 真实 QEMU patch → `meta-tiger` 集成 → 清理 workspace → 干净重构建 → `runqemu`”主线，并登记 T-017 处理全书一致性。2026-10-09 超级管理员完成 H-001：将书稿与 `tiger` 上的 `meta-tiger` 声明为两个独立、精确锁定的 Git 成果物；尚无正文、QEMU patch 或验证材料改动。
  - 2026-10-11 project-manager 接收 H-002，实际读取新 QEMU 成员、更新后的 Yocto 成员、角色和相关技能，完成模型开发与集成验证分工，更新 A-002 v0.7、STATUS 和成果索引。协调更新前两个本机仓库均处于本任务的配对 feature 分支、工作树无未提交项；书稿 HEAD 仍为上述基线，两个本机目标分支均为当前 HEAD 的祖先。此记录仅表示协调准备已完成，未执行 SSH、模型实现、构建、正文修订或评审。
  - 2026-10-11 project-manager 接收 H-003，依据用户采用增员建议及报告架构师会话创建的事实，登记本任务内的平台设计前置阶段，更新 A-002 v0.8、STATUS、PROJECT 当前阶段与成果索引。初始化回执尚未核对，设计稿、设计专业核对、用户设计确认及工程操作均尚未开始；本轮只完成协调安排，不创建或唤醒其他会话。
  - 2026-10-11 architect 完成只读初始化并在收到项目经理的本阶段指派后刷新协议、身份、角色、有效技能及关联记录。核对本机 OPC 与书稿的分支、HEAD、目标分支祖先及洁净状态后，读取书稿 `f444790f352b46f699fd3d46198f8b9b9f089a62` 的 chapter 2、4、6–10、15 相关区间，形成 [A-005 v0.1](artifacts/A-005-tiger-platform-design.md)（draft）。候选稿覆盖最小地址/中断/时钟/启动/复位契约、跨组件接口、NAND/镜像/卷布局、watchdog 约束及分阶段验证；列出 Q-01～Q-10 待核项，实际覆盖限于本机版本、文档依据和静态算术。未修改书稿或工程代码，未 SSH、联网、构建、运行 QEMU 或安排评审；候选稿提交后停止改稿，等待后续按稳定版本组织意见。
  - 2026-10-11 architect 按 `869929b5d4b5e0ff39f10c2fe1ddf6853f9a0445` 的统一修订安排刷新身份/角色/scope/有效技能、WORKSPACE、相关记录，读取固定 v0.1、全部 13 项 U/Y/QE 意见、两份报告及选定原始摘录，交付 [A-005 v0.2 draft](artifacts/A-005-tiger-platform-design.md)。第 4 章收敛为 CPU0/A53/TCG、ROM/RAM、轮询 PL011，固定 raw/EL3/rvbar/ARM loader 纯 firmware reset 注册及独立 fixture 部署/qemuboot/runqemu 契约；回填精确 Poky/包 hash/31 OE patches，删除独立并行 NAND 窗口/IRQ，登记 SPI master/真实 CS/芯片及首次读 BL2/FIP 门槛，撤回已有 SP805 模型假设。本机书稿与固定受评 blob 已核对，远端来源区分工程师只读实查与本轮证据读取；逐项作者回复见下文。原意见/结论/报告保留，运行与实施未执行，提交稳定版本后停止改稿。
- 成果与验证证据：书稿与 OPC 两条 feature 分支、D-013/H-001、[WORKSPACE.yaml](WORKSPACE.yaml)；[A-005 v0.2 draft](artifacts/A-005-tiger-platform-design.md) 固定于 `08bdf9c08d6d8cbd8836df3771ffd28231470059`，13 项作者回复见本任务；原 v0.1 固定于 `69ce591cd9e4ee310b80cff4663c20c776364cfd`。初轮 Yocto/QEMU revise 及来源报告分别见 `dd15379ebea54b36dab7b5cc2638fd345e71553f` 的 [Yocto 证据](artifacts/work-records/t016-a005-yocto-review.md) 与 `1c8304446f8bf82fd46a56413a5fa5787e271ae6` 的 [QEMU 证据](artifacts/work-records/t016-a005-qemu-review.md)，均引用原始日志。新版本针对性复核 pass 分别提交 `5287e43f824dfe63d6a3e3371b5882a4944d9c48`（QEMU）、`b3fbff33ee4ee7332cd123d3eef008879e3c3ac1`（Yocto），见下文；均限设计问题处理，书稿正文修订、meta-tiger 工程提交及新 tiger 构建/运行证据尚未产生。
  - 本轮作者交付：[A-005 v0.2 draft](artifacts/A-005-tiger-platform-design.md)、下文 13 项作者处理回复及成果索引。校验通过：3 个最小窗口与 7 个预留窗口、测试固件/后续 RAM 分阶段占用、条件性 NAND/UBI/watchdog/UART 分频算术、8 份来源区间、13 项唯一作者回复；原评审内容及其他任务一致。`python -B scripts/validate_framework.py` 返回 0（482 处本地链接），差异空白检查通过。未代写工程复核或运行结果；v0.1 按上述固定提交追溯，当前路径为 v0.2。
- 合并与清理状态：章节正文已按 D-016 定稿，书稿 main@619c4efcd57a08818572f360b61b97abe2462ed0、工程 main@79d9696c1d37fcbf65724eb05a253b3168d2eab7 及 OPC 项目线已合入、推送。原开发分支已清理，原历史由恢复引用和 bundle 保存；配套发布提交 c95f7a5 保留，交接与任务结案按本轮功能整理合为一笔，原临时治理分支已安全清理。chapter4 标签已发布，WORKSPACE 两份 revision 不变；持久源码继续遵循 D-015。原完成标记的治理分支为 feature/book-yocto/t-016-completion，原执行与本轮历史整理分别见下方记录。
- 阻塞与下一位行动人：T-016 无未完成事项或未结交接，按用户确认结案。T-017 的 T-016 前置依赖已解除，保持 todo，后续由 project-manager 按既定范围衔接，本轮未启动。
- 更新日期：2026-11-20（最终完成条件核对及用户明确确认后标记 completed）

### T-016 前置阶段：tiger 平台设计
- 主责与授权：architect；由 project-manager 根据 2026-10-11 用户采纳增员建议、PROJECT 配置记录及 H-003 在本任务内安排，不新增一轮 feature 或扩大正文修订范围。
- 当前状态：completed（本人平台设计及批准回写完成）；A-005 v0.2 approved，依据 D-014 及两名工程师 pass 复核；v0.1 原 revise 记录保留，工程验收尚未进行，T-016 整体尚未完成。
- 首次行动：完成或刷新自身成员初始化，读取本任务、D-001/D-010/D-013、A-003 v0.1，以及书稿 chapter 2、4、6–10、15 中的平台约定；按实际可访问资料核对源码和配方依据，缺失或尚未取得的基线明确待核实，不自动 SSH 或切换远程仓库。
- 本阶段交付：[A-005《tiger 平台设计说明》v0.2](artifacts/A-005-tiger-platform-design.md)，状态 approved（D-014），2026-10-11 由 architect 统一修订并据实回写批准元信息/索引。本章仅单核/ROM/RAM/轮询串口和宿主 reset；SRAM/GIC/timer IRQ/四核/guest reset/其他设备及完整链在首次使用前扩充。已引用两位工程师的锁定来源/源码证据，明确固件/部署/任务图/运行判据、后续 SPI NAND/CS/几何/镜像与 watchdog 门槛，13 项作者回复见下文。尚无模型/固件/metadata 实现、构建或运行证据，未改书稿/工程代码。
- 批准回写记录（architect，2026-10-11）：按 `b849259ebd3473fda6bec00cb358321105f18d08` 的安排完成 v0.2 approved 元信息与本人索引回写，引用 D-014、QEMU `5287e43f824dfe63d6a3e3371b5882a4944d9c48` 和 Yocto `b3fbff33ee4ee7332cd123d3eef008879e3c3ac1` 的 pass。获批版本为 `08bdf9c08d6d8cbd8836df3771ffd28231470059`、原 blob `26c5fdca1103f37ac3e752208c429231b8191eee`；元信息块之后技术正文保持一致，仅状态/批准依据与本阶段事实更新，不升技术版本，不代改意见/复核或 PM 整体状态。校验及本地提交后停止，后续由 project-manager 核验衔接。
- 设计阶段出口：提交明确版本的候选稿后停止改稿；project-manager 再按实际受评版本登记 qemu-engineer 的模型能力/接口核对和 yocto-engineer 的配方/集成/启动约束核对，用户同期提出意见。意见到齐后由 architect 统一修订，必要的专业复核及用户确认形成 chapter 4 实施基线；候选稿不能自行标 approved，后续未验证能力保持明确。
- 当前下一步：project-manager 核验本次批准回写完成后按既定安排串行衔接 writer 蓝图；architect 提交后停止，不启动下一成员或工程。

### T-016 章节蓝图阶段：基于 A-005 v0.2 的 chapter 4 教学与工程交接
- 主责与安排：writer；2026-10-11 project-manager 依据用户直接协调授权、T-016 既定章节流程及 D-014 安排。architect 批准回写完成并停止、project-manager 核验后才开始；不新增 feature 分支或启动 T-017。
- 当前状态：completed（writer 本人蓝图编制及静态自查完成，A-006 v0.1 draft；writer 本地提交后已停止；2026-10-14 project-manager 核对交接完成，用户同意继续执行。本阶段不代表蓝图已批准或 T-016 整体完成）；project-manager 已核验 architect 在 `28bdc2bd0aea4c575dd286f7c71f3a5793dd5f0c` 完成批准回写与停止，技术正文与被批准 `08bdf9c` 相同。本阶段输入为已批准 A-005 v0.2、D-014、A-002 v0.8、A-003 v0.1、A-004 v0.5、D-010/D-011/D-013 及书稿基线 `f444790f352b46f699fd3d46198f8b9b9f089a62` 的 chapter 3/4 和必要衔接章节。
- 交付与完成条件：在 OPC artifacts 内形成版本化 chapter 4 蓝图并维护自己的索引/本阶段交付记录；明确读者前置、学习目标、章节结构、最少 devtool→真实 patch→meta-tiger→清理 workspace→干净重构建→runqemu 主线，列出交给 QEMU/Yocto 工程成员的实施资产、证据需求、待实施命令与输出回填位置、验收映射和后续功能衔接。本章以 CPU 实际执行最小固件及串口/宿主 reset 证据为目标，枚举/-S/宿主打印不能替代启动；SPI NAND、完整链与 watchdog 留后续门槛。
- 本阶段边界：只编制蓝图，不提前制作或声称已有稳定受评正文、真实 patch、工程产物或运行结果；工程事实形成后再校准正文。治理资料落 OPC，不把产品代码或中间工程资产写入 OPC。本地校验与提交完成后停止，由 project-manager 核对交接完整性再衔接工程成员；发现与批准设计冲突先列明并协调，writer 不自行修改架构契约或代写专业结论。
- 本阶段实际交付（writer，2026-10-11）：[A-006《chapter 4 章节蓝图》v0.1 draft](artifacts/A-006-chapter4-blueprint.md) 及本人索引；起始 OPC `2fcec08417fbfb2362b6649dfd78c98571b46cbf`、书稿 `f444790f352b46f699fd3d46198f8b9b9f089a62`，配对分支与本机工作树已核对。刷新身份/角色/scope/四项有效技能/WORKSPACE，完整读取 A-005 v0.2 与相关安排，复用未变 chapter 3/4 和 A-003/A-004，补读必要前后章，工程资料引用已有报告/选定原始摘录，未重新远端访问。蓝图覆盖读者前提/目标、4.1–4.9 教学、最少 devtool→真实 patch→bbappend/SRC_URI→清理 workspace→干净重构建→runqemu/宿主 reset；列明模型/固件源与编译部署/fixture/helper/参数分工、P-01～P-09 命令回填、E-01～E-10 对 A-005 验收映射和后续首次使用门槛。明确本章测试 MACHINE=tiger 与后续完整 tiger-aarch64 的衔接，不静默改名；没有需要 writer 自行改动获批设计的冲突，实施命令/路径/flags/状态读取等留工程核定。
- 本阶段校验（writer，2026-10-11）：`python -B scripts/validate_framework.py` 返回 0（21 个角色、36 份技能、1 个实际项目、1 套项目模板、495 处本地链接）；差异空白检查通过。只读自查确认九节/P-01～P-09/E-01～E-10 唯一且完整、draft/批准边界与引用版本一致，本地 Git 对象按所属仓库核对、远端基线与 hash 仅与已有证据比对；T-016 本人蓝图段外、原成果索引条目及 A-005 保持一致，A-005 技术正文仍与获批 `08bdf9c` 一致。书稿 HEAD/工作树未变；这些是文档静态检查，不是工程验收。
- 本阶段下一步：本地校验与提交完成后 writer 停止；project-manager 核对 A-006 稳定版本和交接完整性，再按既定次序衔接 qemu-engineer。本次不改书稿、工程资产、A-005、原意见/复核或其他任务/PM 状态，不发送跨会话消息、不新建分支、不启动 T-017。

- 用户确认（project-manager 记录，2026-10-14）：用户在本会话明确“我大致看了下A-006可以继续执行”，同意以当前 A-006 v0.1 继续 T-016 工程实施。固定交付为 OPC `16467c0a8c667d3eabd59f026ceee5bc72a6584d`，文件 blob `39b27c85411e93af0bd1fe02cc48b45cb6b7ce63`；该源文件与协调开始时 HEAD 一致。此处记录继续实施授权，A-006 正文仍为 draft，工程事实形成后校准；不将本次确认写成章节定稿或工程验收。
- 项目经理交接核对（2026-10-14）：完整读取 A-006 v0.1，核对九节教学、模型/固件源与 fixture/metadata 的职责、P-01～P-09、E-01～E-10、A-005 v0.2 的最小范围与后续首次使用门槛，未发现工程衔接所需的计划缺项。来源版本、现有/待实施证据和阶段出口区分明确；参数/编译 flags/状态读取方法/真实 patch 名称及 devtool 目标仍由工程实际核定。本次是协调交接检查，不替代模型或系统专业验证。书稿新旧 tree 完全相同，WORKSPACE 当前 revision 已对齐实际 main；历史输入 SHA 保留。

### T-016 QEMU 实施阶段：最小 machine、固件源与模型测试
- 主责与状态：qemu-engineer；completed（2026-10-15 本阶段模型/固件源、作者模型测试和工程交接完成；2026-10-16 治理提交后停止，待 project-manager 核对衔接 Yocto。T-016 整体仍在进行，不代表系统验收或章节完成）。授权为既有用户直接协调/实施范围及 2026-10-14 同意按 A-006 继续执行，不启动 T-017。
- 输入：A-005 v0.2 approved / D-014；A-006 v0.1 上述固定提交/blob；D-013；两份 A-005 工程来源报告及原始证据；当前 WORKSPACE/成员 scope/分支策略。Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`、QEMU 8.2.7 tar+已有 31 OE patches 是已保存基线，执行前重新解析/核对；发生差异先记录并协调。
- 工作区与访问：按本次继续执行授权，使用 SSH `tiger` 上已声明的 `/home/oops/workspace/meta-tiger` 及 D-013 的临时 devtool/BitBake 开发工作区进行本阶段源码修改、编译和模型验证。先核对 repository、工作树、目标 `master@0e3da48b34ef772532535a730a21878cc30ccf67`、工具与资源；基线匹配且洁净后从该目标建立 `feature/t-016-chapter4-revision`。复用 OPC `feature/book-yocto/t-016-chapter4-revision`；不另建 OPC/书稿分支或长期 QEMU fork，原有工作和下载内容按协议保留。
- 本轮交付：实现 TCG 单核 Cortex-A53 CPU0、ROM/RAM、轮询 PL011/24 MHz clock、严格 raw BIOS 装载及单次 ARM loader/reset 契约；交付 A-006 §4 的 tiger 新增 patch/应用基点/顺序/hash，以及最小固件 `start.S/main.c/tiger-minboot.ld`、许可和可追溯标记/暖 reset 哨兵。工程文件及工程测试脚本进入 meta-tiger/授权临时 workspace；OPC 仅保存模型测试报告、原始日志、任务和索引，引用主机/仓库/路径/精确工程提交。
- 模型验证：实际编译运行并保存 E-02/E-03/E-04/E-09/E-10 中本成员负责的证据，覆盖真实 CPU/EL/guest UART、ROM/参数/BIOS 边界及同进程宿主 system_reset；原始成功与失败、命令/执行文件/hash/返回码或受控退出终态、覆盖缺口均据实记录。`-machine help`、`-S` 或宿主输出不能替代 CPU 执行。若受环境阻断，保留可复核阻塞及已完成交付，不宣称通过。
- 责任边界与后续：fixture/helper/测试 machine 的正式配方和 metadata、SRC_URI/provider 展开、workspace 清理后的干净 BitBake 重构建及 runqemu 系统复验由 yocto-engineer 下一阶段主责。本章不提前实现 SPI NAND、完整 TF-A/U-Boot/Linux 链、SMP/IRQ 或 watchdog。发现与获批设计冲突须记录来源并交 project-manager/architect 协调。
- 本轮协调校验（project-manager，2026-10-14）：框架结构与 504 处本地链接检查、差异空白检查通过；A-005/A-006 文件 blob、全部原始设计评审/复核区、其他任务及 meta-tiger 配置与协调前一致。书稿新旧 Git tree 相同，仅修正当前 revision。该结果仅验证本轮治理更新，不是工程验收。
- 接收与开始（qemu-engineer，2026-10-14）：OPC 起始 HEAD 0eede3b58c6f5a972b35c59eb5d329d5e55d5179，任务 feature 干净；书稿对应 feature/main 为 9c74596591728c0f2d614e357059034551a42dca。已只读重核 tiger/oops、meta-tiger master@0e3da48b34ef772532535a730a21878cc30ccf67 及 Poky scarthgap@77d1feb37e280733684ae8a9449fb031d5d7ff40，均干净，工程 feature 不存在；QEMU 包及 31 项已应用补丁序列 hash 与输入一致。接下来建立本任务工程分支，重核实际 recipe/开发路线并实施；工具/编译/运行尚待执行，正式系统集成由下一阶段负责。
- 实际工程交付（qemu-engineer，2026-10-15）：ssh tiger:/home/oops/workspace/meta-tiger 的 feature/t-016-chapter4-revision 已形成两个普通模块提交：0e73cd7faacff219fa5de0a7365743ce31402d73（唯一 QEMU 增量 patch）、b303ae6d614f067e11d4cbba57feacaf84ee7e8e（最小固件源/许可和模型工具，阶段交接头）。源码来自 devtool modify qemu-system-native，31 OE patches 后临时基点 3a261f929a6154bdc315aabf4cb6c79c57f73652；模型提交 7ed31149ac01a9d6bb3a682b9d768936c4315ed3。patch SHA-256 为 5437db1b7a95d656840d3ef0e590b84c889a891aed378b0813e1d4b989b94797，干净基点文件应用/内容比对通过，checkpatch 0 errors/0 warnings。工程 feature 及临时 source 已提交且干净，尚未推送/合入 master，未推进 WORKSPACE 最终 revision。
- 实际模型验证（qemu-engineer，2026-10-15）：devtool native 构建实际执行 configure/compile/install/sysroot，修复后再次 compile/install/sysroot 成功。752 字节最小固件由既有 AArch64 GCC 13.4.0 独立编译；入口/link/data-LMA/RAM-BSS/栈与 ELF/map/raw 对账通过。最终 model-run-3 为 16/16 pass、测试脚本返回 0：同一 QEMU PID 80887 冷启动及两次宿主 system_reset，PC/EL/UART reset、GDB main 入口初值/栈、RAM 哨兵保留再初始化、24 MHz trace、guest ROM 写无效和三条可追溯标记均有证据，QMP quit 返回 0；恰好 1 MiB fixture 实际启动；14 项参数/BIOS 预期拒绝均为对应诊断/退出 1/无 CPU 执行。E-02/E-03/E-04/E-09/E-10 只按本人阶段覆盖记录，完整脱离 override、正式配方/部署/系统复验仍待 Yocto。
- 报告、失败与未覆盖：[模型验证交接报告](artifacts/work-records/t016-qemu-model-validation.md)及[完整原始证据目录](artifacts/work-records/t016-qemu-model-raw/README.md)保存本轮基线/编译/控制/运行/失败与 hash。首轮误选旧 B 被注册预检挡住；新增 ROM 的 MachineState owner 类型错误按锁定 API 改为 NULL owner并重构建；旧负向脚本的三个崩溃误判已撤销，最终要求退出 1/对应诊断；run-2 的 trace 落点检查修正后重跑通过。旧失败原文保留，不冒充上游 bug。尚未做正式 bbappend/metadata、fixture/helper/tiger.conf、清理 devtool workspace 后的干净构建、runqemu 或正文回填；未来 SPI NAND/完整启动链/SMP/IRQ/watchdog 不提前实施。workspace 与任务分支保留，未启动其他成员或 T-017；本人治理校验及本地提交后停止，由 project-manager 核对并串行衔接 Yocto。
- 阶段出口：提交模型/固件源/模型测试与工程交接，更新本人任务进展及成果索引，完成所需校验与本地提交后停止；由 project-manager 核对后再通知 yocto-engineer。接收方在本次 project-manager 停止后开始写入，不同时启动其他成员、不自行合并或删除任务分支。

### T-016 持久源码目录维护（2026-10-17）
- 请求及依据：用户明确指定 `/home/oops/workspace/sources/qemu-system-native` 并要求长期保存、查看后续修改；D-015 confirmed。执行人为 project-manager，本轮只维护目录、devtool 位置引用与协调记录，模型源码及原专业验收结论不变。
- 状态与交付：completed；SSH `tiger` 上原 devtool 源码完整迁入该目录，HEAD/branch/全部原 refs 及源 tree 保留，工作树干净；原路径为兼容链接，指向同一份源码。新增归档标签 `archive/t016-minimal-model-20261017` 和全 refs Git 恢复 bundle，迁移回执与原元数据备份保存在新目录 `.git/opc-retention/20261017/`。
- 验证：Git 对象连通性、bundle verify、原 refs 对账和 Git 内容状态检查通过；devtool status 与 BitBake 的 EXTERNALSRC/S/FILESPATH 均使用新目录。同步更新生成的 workspace append 三处路径及其 devtool MD5 登记，B 仍为既有构建目录；本次校验使用的 BitBake 服务已停止。第一次严格 shell 初始化失败及修正后的记录一并保留；未重跑模型或宣称新的系统验收。
- 后续约束：未来源码修改保留可读 Git 提交/阶段版本及 meta-tiger patch 映射；正式系统集成仍需解除 externalsrc、从正式 layer 干净重构建，清理时保留持久源码。历史模型报告按原时点保留旧路径，当前使用 D-015 的新路径。
- 证据：[源码迁移与长期保存记录](artifacts/work-records/t016-qemu-source-retention-20261017.md)及[远端原始迁移回执](artifacts/work-records/t016-qemu-source-retention-20261017.json)。WORKSPACE、A-005/A-006、meta-tiger 工程提交及原始模型报告不变；本轮不启动其他成员或下一轮任务。

### T-016 项目经理工程交接核对（2026-10-18）
- 来源与结论：用户在本会话指示“核对吧”；project-manager 按既有直接协调授权完成交接检查，结论为 **可交接 Yocto，无发现的交接阻断项**。本次核对报告完整性、证据一致性及远端实物版本，不代替模型独立审查、正式系统验收或章节批准；未重新构建/运行模型测试，T-016 仍为 in_progress。
- 固定输入：OPC `4fd1f2e712192a6e059ddc89bda4896d0f4a6705`，含 QEMU 治理交付 `d46643c8f5a257e06076224eb7a504be077b2649`、原模型报告/证据和 D-015 源码保留记录；A-005 v0.2 approved / D-014 与 A-006 v0.1 draft 的正文/blob 未变。
- 本地证据：逐项校验 manifest 所列 9 个日志包、263 份内嵌原始文本的字节数和 SHA-256，全部一致；最终 identity/results 原文与汇总一致。16 项作者模型结果均 pass：2 项成功场景退出 0，14 项预期拒绝均有相应诊断、退出 1、指令 trace 字节数 0；冷启动和两次宿主 reset 的记录为同一 PID 80887、6 份快照、3 次 GDB 记录和 3 条固件成功标记。原失败、修正及未覆盖项继续保留。
- 远端核对：实际 SSH `tiger` 的 meta-tiger feature 为 `b303ae6d614f067e11d4cbba57feacaf84ee7e8e`，master 仍为 `0e3da48b34ef772532535a730a21878cc30ccf67`；Poky 为 `77d1feb37e280733684ae8a9449fb031d5d7ff40`，均干净。8 份工程交付文件 hash 与报告一致；在隔离临时目录从记录的基点应用唯一新增 patch，三个输出文件与源码提交逐字节一致，随后移除该临时目录。实际 native QEMU、固件、固件 manifest 和 6 项输出 hash/字节数与证据一致；这些仍是 devtool 开发构建，正式干净重构建尚待完成。
- 源码与接收条件：持久源码 `tiger:/home/oops/workspace/sources/qemu-system-native` 的 `devtool@7ed31149ac01a9d6bb3a682b9d768936c4315ed3` 干净，保留标记、恢复 bundle、旧路径兼容链接及 devtool append 指向均通过核对；未发现运行中的构建/QEMU，磁盘空余约 641.9 GiB。[结构化核对回执](artifacts/work-records/t016-qemu-pm-handoff-20261018.json)保存本次核验摘要。下一位为 yocto-engineer；本轮 PM 完成记录/校验/提交后再发送通知并停止，接收及实际开始由接收方登记。

### T-016 Yocto 正式集成与系统验证阶段
- 主责与状态：yocto-engineer；completed（2026-10-18 本人正式集成、系统验证和交接记录完成，治理校验与本地提交后停止，待 project-manager 核对；不代表 T-016 整体完成或正文批准）。依据既有 T-016 实施与直接协调授权、A-005 v0.2 / D-014、A-006 v0.1 的继续实施授权、D-010/D-013/D-015 及上述 QEMU 交接；不新增会话、分支或下一轮任务。
- 工作区与启动：刷新本人身份/scope/有效技能及关联资料，重核每个 checkout。复用 OPC `feature/book-yocto/t-016-chapter4-revision`，SSH `tiger:/home/oops/workspace/meta-tiger` 的现有 `feature/t-016-chapter4-revision@b303ae6d614f067e11d4cbba57feacaf84ee7e8e`（master 基线 `0e3da48b34ef772532535a730a21878cc30ccf67`；该工程 feature 尚未推送），以及已授权 Poky/BitBake 工作区。书稿当前 feature/main 均为 `9c74596591728c0f2d614e357059034551a42dca`，本阶段只提供工程事实，不代写正文。基线或未提交工作有冲突先记录并协调，不覆盖用户修改。
- 正式集成：在 meta-tiger 补齐匹配实际 recipe 的 bbappend/SRC_URI，保留既有 31 项 OE patches 并接入唯一 tiger patch；实现本章测试 `MACHINE=tiger`、target 最小固件 fixture 配方/许可/编译、生成与 deploy/qemuboot，以及 helper sysroot 任务依赖和路径。依 A-005 §5.3/§5.4 和 A-006 核对 provider、最终变量、任务图、签名依赖、无 kernel/rootfs 的 none 字段及无多余设备的参数；不得只临时手写部署配置或借宿主 PATH/旧二进制通过。
- 干净构建与保留：备份并解除 qemu-system-native 的 workspace/externalsrc 覆盖，只依赖锁定 Poky 与正式 meta-tiger 重建、重生成和部署；记录实际执行的 patch/configure/compile/install/sysroot/deploy 等任务及 helper/native 工具身份，排除旧 work、sstate 或旧 helper 假通过。仅清理本任务所需生成物，保留下载和无关用户工作。D-015 的 `/home/oops/workspace/sources/qemu-system-native`、全部 Git 历史及归档 tag/bundle 长期保留，解除 override 或 devtool reset 不授权删除/覆盖此目录；后续源码变更保留可读提交与 patch 映射。
- 系统复验与证据：使用正式重建的 QEMU/fixture/qemuboot，经实际 runqemu 冷启动并在同进程执行宿主 system_reset，保存 CPU/EL、guest UART、ROM/RAM 初始化和 reset 的可核验证据；用该二进制复验相关模型边界矩阵，模型问题交回 QEMU 主责。覆盖 A-006 E-01/E-05/E-06/E-07/E-08 及 E-02/E-03/E-04/E-09/E-10 的集成对应部分，逐项说明实际覆盖和缺口；保留命令、工具/源/配置/产物 hash、完整成功与失败日志、返回码或受控终态，区别模型作者自测与本次系统验证。枚举、-S、宿主打印及旧 qemuarm64 产物不能作启动通过依据。
- 范围与问题流转：仅实现 chapter 4 最小 machine 的正式集成；SPI NAND、完整 TF-A/U-Boot/Linux 链、SMP/IRQ/watchdog 按后续章节门槛处理。metadata/依赖/部署/系统集成问题由本成员处理；模型代码与正确性问题列明固定版本、最小复现和证据，交 project-manager 串行衔接 qemu-engineer；与获批契约冲突交 project-manager/architect 协调，不静默降低设计或验收条件。
- 阶段出口：按工程模块保存普通提交，工程资产留 meta-tiger，OPC 保存本阶段报告/完整原始证据并更新本人接收、进展及成果索引；给出精确版本、覆盖、失败与终态、可供 writer 回填的命令/真实输出和剩余项。校验与本地提交后停止，由 project-manager 核对后衔接 writer；本阶段不自行合并长期分支、删除任务分支、启动 T-017 或唤醒其他成员，WORKSPACE 正式 revision 仍待最终合并与验证后更新。
- 接收与开始（yocto-engineer，2026-10-18）：已刷新登记/角色/scope/三项有效技能及新分支规则，读取本阶段安排、D-014/D-015、获批设计、A-006 及 QEMU/PM 交接证据。OPC 起始 ab33063b73e8147c1d1847f4538695a796accf6d，任务 feature 干净；书稿 feature/main 为 9c74596591728c0f2d614e357059034551a42dca 且干净。实际只读重核 tiger/oops：meta-tiger 任务 feature 为 b303ae6d614f067e11d4cbba57feacaf84ee7e8e，master 基线与 Poky 77d1feb37e280733684ae8a9449fb031d5d7ff40 一致，均干净；持久 source devtool@7ed31149ac01a9d6bb3a682b9d768936c4315ed3、归档标签/bundle 在位。计划使用独立构建目录及本任务 QEMU/helper/fixture 空缓存排除旧产物，保留原 build 的下载/其他工作；备份后仅解除原 workspace 的覆盖，不删除源码。当前约 642 GiB 空余、8 CPU/30 GiB RAM，无发现的输入冲突；正式构建/运行结果随后据实登记。

- 实际工程交付（yocto-engineer，2026-10-18）：meta-tiger 任务 feature 最终为 `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8`，以六个普通模块提交保存精确版本 system-native append、独立 tiger machine、target fixture 编译/生成/deploy 与系统测试。实际构建 metadata 为 `cd6c348836346004e801cb13f32ad3fcb12c1dfd`，之后只修正部署测试/README；原 QEMU patch、四份固件源和模型工具未变。原 31 OE patches 后追加唯一 tiger patch，正式应用源与交接源逐字节相同；变量、三条任务依赖边及实际签名通过。新建 build-t016-yocto/关键空缓存后构建，已解除旧 override，D-015 source HEAD/全部 refs/归档 bundle 及兼容链接完整保留，Poky/master/书稿未改，工程 feature 干净且未推送/合并。
- 实际系统验证（yocto-engineer，2026-10-18）：正式 QEMU/helper/fixture 的关键任务链实际执行，build-2 返回 0；target GCC 13.4.0、raw 760 字节，ELF/map/raw/源/工具 hash 对账通过。真实 runqemu-2 使用本轮 helper（SHA-256 `1f05c31da60eb777e59b07f5075a143a07281b0d5b5473fac2b763a93bfdb002`），PID 997465 冷启动及两次同进程 system_reset，PC/EL3/UART reset、GDB data/BSS/栈、RAM 哨兵保留再初始化、ROM/guest MMIO/三条标记通过，QMP quit/launcher=0。正式二进制模型矩阵 16/16 通过；部署三项预期诊断通过后 PID 997810 主线恢复复验再次通过并受控退出，system-3 返回 0。
- 证据与失败（yocto-engineer，2026-10-18）：[本阶段报告](artifacts/work-records/t016-yocto-system-validation.md)、[原始证据目录](artifacts/work-records/t016-yocto-system-raw/README.md)及[本地核验回执](artifacts/work-records/t016-yocto-system-raw/verification.json)保存 E-01～E-10、精确提交/命令/路径/hash/终态及未覆盖项；9 包 291 份文本字节数/hash 全部一致。保留 nounset 解析失败、首轮为去除图形依赖的受控中断、部署测试隔离修正、uninative 两项告警；锁定 runqemu 在子 QEMU 拒绝 kernel 时仍可能返回 0，已单独记录/验证，不能当启动成功。没有修改 Poky/runqemu/QEMU 模型、书稿或旧评审，不扩大到 SPI NAND/全链/SMP/IRQ/watchdog。完成治理校验与本地提交后本人停止，交 project-manager 核对并按既定安排衔接 writer。

- 本地治理校验（yocto-engineer，2026-10-18）：框架结构与 574 处本地链接检查通过（22 个角色、37 份技能、1 个实际项目、1 套项目模板），差异空白检查通过。范围回执确认仅变更本人正式集成区段、本人新增索引及本报告/证据；A-005/A-006/WORKSPACE/STATUS/PROJECT/DECISIONS、旧评审和书稿 HEAD/main/工作树与起始状态一致。原始文本逐包/逐份及进入 Git 索引后的字节/hash 复核通过后保存本地治理提交；不唤醒其他会话，按阶段出口停止。

### T-016 项目经理系统交接核对（2026-10-19）

- 来源与结论：用户明确“核对吧，通过后直接交给writer继续修订第4章。”project-manager 已核对 Yocto 交付，**通过，可交接 writer，未发现正文修订所需的工程交接阻断项**。固定输入为 OPC `d7983c3f0ee9f21e3a36e8990eaf8b59dddc4acc` 的阶段报告、原始证据及本人记录；A-005 v0.2 approved / D-014、A-006 v0.1 draft 继续作为稳定输入。本次是协调交接核对，未重跑构建/运行测试，不替代独立审校或整章批准。
- 证据核对：9 个日志包和 291 份内嵌原始文本的字节数/SHA-256 全部一致；两轮 runqemu 原文各有 2 个 RESET event、3 条完整 guest 标记及非空指令 trace，与同进程 PID 997465 / 997810、6 份快照/3 次 GDB 记录对应。正式二进制模型矩阵 16/16、14 项退出 1/零指令 trace 的拒绝、3 项部署诊断和失败后的恢复均与报告一致；旧失败、uninative 禁用告警及启动器返回码局限保留，未改记为正常启动成功。
- 远端实物：只读重核 SSH tiger/oops，meta-tiger feature 为 `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8`，master 仍为 `0e3da48b34ef772532535a730a21878cc30ccf67`；Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`，均干净。实际构建 metadata `cd6c348836346004e801cb13f32ad3fcb12c1dfd` 至当前头只变更部署测试/README；原模型 patch/固件源/模型工具未变。7 项发布输出、manifest/conf、helper、5 项交叉工具及 90 份关键任务 run/log 的 hash 与原始证据一致，正式应用的 32 项 patch 序列和三份模型文件对账通过。新构建层不含旧 workspace，原 append override 已解除；持久 source HEAD/全部 refs/归档 bundle/保护标记及兼容链接完整保留，记录中的 QEMU PID 已退出且无活动构建/QEMU。书稿仍为干净的 `9c74596591728c0f2d614e357059034551a42dca`。见[结构化核对回执](artifacts/work-records/t016-yocto-pm-handoff-20261019.json)。
- 已知边界与下一位：本轮最小范围的系统验证证据可供正文回填；未验证 uninative 正常/跨宿主缓存、跨构建树搬移、未来 SPI NAND/完整启动链/SMP/IRQ/watchdog。锁定 runqemu 可能在子 QEMU 拒绝参数后仍返回 0，必须联合诊断和真实 guest 执行判断。PM 完成记录/校验/提交后通知 writer 并停止，writer 在本轮停止后接收开始；尚未开始正文修订或独立评审，不推进 WORKSPACE 正式 revision。

### T-016 writer 正文修订阶段：按真实工程结果修订 chapter 4

- 主责与状态：writer；completed（2026-10-19 本人候选稿修订及静态自查交付，书稿 `003910bf2971e10702019940535c690957740431`；待 PM 核对后组织后续审校及用户通读）。目标是在已有 A-006 教学蓝图基础上形成可稳定评审的第 4 章，工程事实由两位工程成员的报告/原始证据及上述核对支撑；T-016 整体仍为 in_progress，不自行定稿或批准。
- 工作区与固定输入：刷新本人身份/角色/scope/有效技能、任务和 D-010/D-011/D-013/D-014/D-015。复用 OPC `feature/book-yocto/t-016-chapter4-revision` 与 `D:/book-yocto` 的 `feature/t-016-chapter4-revision`，唯一正文目标为 `yocto/task05-4-让QEMU长出tiger这块板.md`，书稿 feature/main 起点均为 `9c74596591728c0f2d614e357059034551a42dca`；改前重核 checkout/目标分支/洁净状态。输入为 A-005 v0.2 approved、A-006 v0.1、A-004 v0.5 approved、两份模型/系统报告及原始证据、PM 两次工程核对；SSH 工程仓库固定读取 `feature/t-016-chapter4-revision@4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8`，实际构建 metadata 为上述 cd6c348。工程文件可在已授权 tiger 工作区只读核对，工程 feature 尚未推送；不要假设远端 GitHub 能取得该头。
- 教学主线：按 A-006 九节和 P-01～P-09/E-01～E-10 校准为可连续照做的正文，讲清最少 devtool 获取配方源码→最小 tiger machine/固件→唯一真实 patch→正式 bbappend/SRC_URI→独立 machine/fixture/helper/qemuboot→解除覆盖后干净重构建→实际 runqemu 启动/宿主复位→有恢复步骤的排障。展示真实 `hw/arm/tiger.c`、Kconfig/meson.build 和固件启动/初始化的关键修改及其作用，解释 CPU0、ROM/RAM、轮询 PL011/24 MHz、BIOS/入口/EL3/reset 契约；本章保留最少 devtool 教学，系统讲解留 chapter 15。
- 工程事实校准：删除旧正文中独立 qemu-tiger 克隆、虚构三项 tiger patch/提交、错误目录/宽泛匹配及“只到枚举/-S、runqemu 还不能启动”的主线。准确使用 `recipes-devtools/qemu/qemu-system-native_8.2.7.bbappend`、原 31 OE patches 后的唯一 tiger patch、`conf/machine/tiger.conf` 和 `recipes-test/tiger-minboot/` 资产；明确本章测试 `MACHINE=tiger` 与后续完整 BSP `tiger-aarch64` 的衔接。解释无 kernel/rootfs 的 fixture、compile→generate→deploy、helper 依赖/相对路径/none 字段，直接使用正式版本化 conf 启动，避免额外 stdio/virtio/KVM 等旧参数。最终正式 raw 为 760 字节，旧模型独立构建为 752 字节，不能混用产物 hash 或将 source-build-id 当唯一二进制身份。
- 实测与可复现边界：以报告 §7 和包内完整命令/输出回填真实步骤，区分开发阶段与正式验证的工具/路径/产物。本次正式验证是在附加 QMP/GDB/trace 的真实 runqemu 上完成，暂停后实际 cont 执行；不把无调试交互入口写成另一次已独立实测。reset 为同进程宿主 system_reset，须说明 RAM 哨兵保留后由固件重新初始化；不声称 guest reset/IRQ/完整启动链已测。首轮中断、最终构建续跑和 uninative 告警按读者复现实验所需说明，不把续跑描述为第二套全新空树。runqemu 返回 0 不单独证明启动，排障联看诊断、CPU 执行和 guest 标记。新增未经实测的命令/错误演示不得伪造输出，需补跑时列出固定版本/操作与问题交 PM 串行协调工程成员。
- 长期源码与范围：按 D-015 告知 `/home/oops/workspace/sources/qemu-system-native` 的开发/学习用途及与正式 meta-tiger patch 的关系；清理/reset 的教学保留用户源码、Git 历史与归档，采用实际验证的 `devtool reset -n qemu-system-native` 和独立构建方案。writer 本阶段不修改工程代码、构建配置、持久 source、A-005/A-006 稳定输入或专业原记录；模型/集成/设计冲突记录后交 PM 分流。未来 SPI NAND/完整 TF-A/U-Boot/Linux/SMP/IRQ/watchdog 按首次使用门槛说明，不提前实现；跨章 19 文件改写继续由 T-017 等待，chapter 1–3 及其他章节不在本轮修改。
- 呈现与自查：遵循 A-004 v0.5、D-011，保持阿凯/达哥叙事、首次解释与尊重语气、图表和真实输出的等宽空白/节选标识。正文只保留读者学习与操作所需信息，评审编号、证据清单、哈希审计、内部任务状态和大段过程日志留 OPC；不得把治理报告直接改写成书稿。清除旧读者可见 task/tag 收口流程、内部仓库和占位内容，核对章节结构、术语、代码/命令/路径及链接，保留必要的后续功能边界。
- 交付与停止：保存可评审的唯一当前正文及精确书稿提交，OPC 仅更新本人接收/进展、自查结论、重要教学取舍、需工程补证项和对应索引，引用主机/仓库/路径/版本，不复制产品代码到 OPC。完成适当文档/链接/差异和范围校验，按模块普通提交后停止，由 PM 核对稳定版本并组织后续独立审校、专业核对与用户通读。不得自行开始评审轮、唤醒其他成员、合并长期分支、更新 WORKSPACE 正式 revision、删分支或启动 T-017。
- 接收与开始（writer，2026-10-19）：已读取本阶段安排、PM 2026-10-18/19 两次交接记录及回执、模型/系统报告与原始证据目录，刷新身份/role/scope 和 writing、book-production、reader-feedback、book-planning 四项有效技能及现行快进合并规则。起始 OPC `27dceb8631de2db5756f8b0690f4da6da04af1c4`，书稿 feature/main `9c74596591728c0f2d614e357059034551a42dca`，两仓库干净且目标分支为祖先；A-005/A-006/A-004 正文经 Git 比较未变。已只读重核 SSH tiger 的 meta-tiger 任务 feature `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8`、master 声明基线及洁净状态；随后按固定版本读取工程文件、定位完整原始证据并重写唯一 chapter 4 正文，不修改工程或重跑构建/模型。
- 实际交付（writer，2026-10-19）：书稿唯一 chapter 4 候选稿 v0.1 draft，普通提交 `003910bf2971e10702019940535c690957740431`，正文 blob `394494f1f7cb078b197d562ff376f6ef8d76e9af`，792 行，仅该文件变化。九节覆盖最少 devtool、真实最小模型/固件、唯一 patch/精确 append、MACHINE=tiger/fixture/helper/qemuboot、保留源码与干净重构建、真实调试 runqemu/宿主两次 reset/私有部署诊断及恢复；删除旧 fork/三 patch/错误路径/暂停即成功和章末 tag 叙事。完整取舍、证据映射与范围见[作者修订与自查记录](artifacts/work-records/t016-chapter4-writer-revision.md)，本人索引已维护；原设计/蓝图/工程及他人意见保持不变。
- 自查与后续（writer，2026-10-19）：九节/44 个代码块与图表、九组关键源码节选、六组真实输出空白原文、原始包 9/263 与 9/291 的字节/hash、自身范围及书稿差异检查通过；`python -B scripts/validate_framework.py` 返回 0（22 个角色、37 份技能、580 处本地链接），其他任务/原索引/冻结资料范围检查通过。本轮只读工程且未重跑构建/模型，不把静态检查代替 D-010 或独立审校。正文要求同版完整配套工程及新输出目录，工程尚未推送的获取/发布条件和跨章引用留 PM 后续协调；无新设计冲突，未来能力不扩展。OPC 校验/普通提交完成后停止，由 PM 核对精确书稿版本并组织后续审校和用户通读；不启动评审轮/其他成员、合并、推送、改 WORKSPACE 或清理分支。

### T-016 作者交付核对与审校入口（project-manager，2026-10-19）

- 授权与结论：用户明确“你来协调执行吧”，授权按既定方案组织第 4 章第 1 轮审校。PM 已完整读取作者交付与自查记录并核对版本/范围，结论为 **交接完整，可进入正文审校**；本次不是逐句技术审查、独立实测或章节批准。作者在 OPC `3d57b6c3e3570b5a61804415ddcf85f5c6d5e128` 交付本人记录并停止，书稿候选稿为下述固定版本。
- 实际核对：`D:/book-yocto` 的任务 feature 干净，HEAD `003910bf2971e10702019940535c690957740431`、正文 blob `394494f1f7cb078b197d562ff376f6ef8d76e9af` 与报告一致；792 行、1 个章标题、9 节、44 个成对代码块，提交相对 main 仅变更第 4 章，差异空白检查通过。main 仍为 WORKSPACE 的 `9c74596591728c0f2d614e357059034551a42dca`；OPC 作者提交只改其正文阶段/本人索引/作者记录，其他任务、设计、专业报告/证据及配置未变。作者记录有 E-01～E-10 映射、实际自查范围、未重跑工程声明和待协调项；不得把这些作者自查当成本轮成员已评审。
- 待协调事项：配套工程获取/发布条件与跨章旧叙事已明确登记。前者见本轮 PM-C4-01，后者由 T-017 跟踪；均不伪称已关闭。本轮只组织固定版本审校，不修改正文、工程资产、原始证据或 WORKSPACE revision。
- 本轮治理校验：框架结构及 582 处本地链接检查、差异空白检查通过；作者阶段、旧专业意见/报告/原始证据、其他任务、原成果索引及全部冻结配置与协调前一致，仅四份 PM 治理文件更新。该检查不验证技术业务结论或代替成员审校。

### 本轮评审：chapter 4 候选稿 v0.1，第 1 轮正文审校

- 安排人、来源与日期：project-manager，2026-10-19；依据用户本轮“你来协调执行吧”、T-016 完成条件、D-010/D-011/D-013/D-014/D-015 及上述作者交接。状态为 in_review；本轮安排不批准正文或设计新功能，不新建任务/成员/会话/分支。
- 唯一受评正文：本机 `D:/book-yocto`，`feature/t-016-chapter4-revision`，`yocto/task05-4-让QEMU长出tiger这块板.md`，候选稿 v0.1；固定提交 `003910bf2971e10702019940535c690957740431`，blob `394494f1f7cb078b197d562ff376f6ef8d76e9af`，792 行。作者交付、自查与 E-01～E-10 对应见[记录](artifacts/work-records/t016-chapter4-writer-revision.md)（OPC `3d57b6c3e3570b5a61804415ddcf85f5c6d5e128`）。本轮成员及用户意见提交完毕前，writer 保持该正文不变；各评审者执行前核对 commit/blob，不以其他副本代替。
- 共同依据：A-004 v0.5 approved、A-005 v0.2 approved / D-014、A-006 v0.1 的继续实施授权、chapter 3 既定读者前提、两位工程成员的模型/正式系统报告与完整原始证据、PM 两次工程交接核对。工程固定版本为 `tiger:/home/oops/workspace/meta-tiger` 的任务 feature `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8`，实际构建 metadata 为 `cd6c348836346004e801cb13f32ad3fcb12c1dfd`；QEMU 持久 source `7ed31149ac01a9d6bb3a682b9d768936c4315ed3`。WORKSPACE 的正式主线基线保留；固定工程尚未推送不妨碍本轮已授权 SSH 只读审校，不假设 GitHub 已有该头。
- 串行安排：**reviewer → qemu-engineer → yocto-engineer → architect**，仅启动当前一位。PM 在取得前一成员的署名结果、提交与停止回执并确认受评正文未变后，再衔接下一位；本轮先通知 reviewer。其他已安排成员等待自己的通知，不因看到安排自行同时开始；各成员完成后停止，不自行转发或唤醒下一成员。用户可同时通读同版正文，将意见交 PM 汇集。

| 成员 | 本轮范围与需要回答的问题 | 完成条件与当前状态 |
|---|---|---|
| reviewer | 独立全文技术/教学审校：九节是否可连续跟做；源码节选、命令/配置、真实输出与现有实测证据是否对应；首次讲解、前置依赖、排障恢复、语气/术语/ASCII 图表是否符合体例。特别指出新增步骤或实测缺口，区分本章问题与 T-017 的跨章旧叙事；不以作者/工程师自测代替独立判断 | 署名问题/未覆盖项及 pass/revise/blocked，建议编号 R-C4-01 起；completed；2026-10-20 pass，提交 d2d9420，限本人已声明的范围 |
| qemu-engineer | 针对正文 4.1～4.4/4.7～4.8 的专业核对：8.2.7+31 OE 基线、真实唯一 patch/可读代码、ROM/RAM/CPU/PL011/时钟、raw/ELF/启动初始化、EL3/入口、once-only loader/reset、ROM 与 RAM 哨兵及负向判据；不将旧 752 字节独立产物与正式 760 字节结果混用，不重复做全面模型开发 | 正文主张与固定源码/模型证据的专业意见、覆盖边界及结论，编号 QE-C4-01 起；completed；2026-10-21 pass，提交 510af0d，限本人已声明的范围 |
| yocto-engineer | 针对正文 4.1/4.4～4.8 的专业核对：实际 devtool/导出/保留/reset-n 路线，精确 append/31+1/SRC_URI、MACHINE=tiger/fixture/helper/任务图/签名/deploy/none/相对路径，独立构建来源与续跑、原始命令/配置/产物身份、真实 runqemu/私有错误注入与恢复；核查正文新增操作是否有逐章证据，明确 uninative/launcher=0/路径与全配套资产前提 | 事实/步骤/证据覆盖、需补实测项与结论，编号 Y-C4-01 起；completed；2026-10-21 pass，提交 abb439f，限本人已声明的范围 |
| architect | 有界核对正文与获批 A-005 的一致性：最小资源/CPU/EL/启动复位契约、本章 tiger 与后续 tiger-aarch64、SPI/CS/芯片/完整链等首次使用门槛，是否把预留/未来能力说成已实现；核对必要前后章接口指向，不重做工程自测或全部历史设计评审 | 契约一致性、跨章影响与结论，编号 AR-C4-01 起；completed；2026-10-21 pass，提交 39655de，限本人已声明的范围 |

- 方法与权限：按会话协议刷新本人身份/有效技能及关联资料，先全文读取受评稿，再按职责读取固定源码/配置和证据；可在已授权 tiger 工程/持久源码/构建证据目录只读核对，访问前重核 checkout。当前轮先对照已有真实证据审校；确需新增实测时登记明确缺口、固定版本、建议操作和负责人，交 PM 串行分流，不自行重建/reset、注入故障或改写任何固定工程/原日志。作者静态检查、工程作者验证、本次独立/专业审校和用户批准分别表述。
- 记录与出口：默认在下方本人意见区记录，不另建重复报告或审校任务。每个问题包含本轮唯一编号、受评正文行号/小节、依据、影响、修改建议与原稿责任人（通常 writer；设计/工程问题交 PM 分流）；即便无问题也给出明确结论、实际范围、未覆盖项和版本。每人只修改本人意见区及必要原始核对证据，不改他人意见、作者原报告、总体安排或正文；完成适当校验与普通本地提交后停止，回执放本人会话和正式记录，由 PM 读取。
- 本轮收口条件：四位成员均提交本轮意见、PM 协调检查完成、用户明确本轮通读意见到齐后，才由 PM 汇总交 writer 统一修订并逐项回复。revise/blocked 如实记录，不要求本轮全部 pass 才算意见已提交；若有缺口先分流补证/协调。新稿按变更影响组织原评审者复核，旧 pass 不自动覆盖新稿；最终定稿仍由用户确认。未合并、不清理分支、不启动 T-017。
- 当前进度（2026-10-21 PM 核对）：reviewer `d2d9420af3756fcb0978d5f2b118abec502614b7`、QEMU `510af0dc6eeb595f05b6967db5b6bbb766a3a209`、Yocto `abb439f6efbd2b35b63a9ddb2d7d9aca4d39a907` 均已交付并停止，结论均为已声明范围内的 pass。PM 已完整读取 Yocto 署名的依据/实际覆盖/未覆盖和停止回执，核对提交只变更本人意见、受评 commit/blob/main 与工作树未变，接受交接。本轮 Yocto 是正文与固定 metadata/既有证据的专业核对，未重跑实验、未重新独立验收本人集成，不外推为架构通过、读者可获取条件满足或章节批准。下一位 architect，按原有界范围通知；用户通读意见尚未声明到齐，writer 保持原稿不变。

- 本次衔接：沿用用户此前“你来协调执行吧”的授权，PM 2026-10-21 完成记录/校验/提交后只通知 qemu-engineer 并停止；其本人收到通知后登记接收/开始，其他成员不同时启动。reviewer 原文及所有旧记录保留。

- 本次 Yocto 衔接（2026-10-21）：继续依据用户“你来协调执行吧”的授权及原串行安排；PM 完成本轮记录/校验/提交后只通知 yocto-engineer 并停止，由其本人登记接收/开始。原 reviewer/QEMU 署名意见及所有固定输入保留；不同时唤醒 architect 或 writer。

- 本次架构衔接（2026-10-21）：沿用用户“你来协调执行吧”的授权和原串行安排，PM 完成记录/校验/提交后只通知 architect 并停止；其本人收到通知后登记接收/开始，不同时唤醒其他成员。前三位署名意见、固定正文/工程及 PM-C4-01 待协调状态保留。

#### project-manager 的交接与协调意见

- 日期与结论：2026-10-19；交接完整性核对 pass，范围限上述作者版本/交付/职责与流程检查，非全文技术通过。PM-C4-01（待协调、配套交付条件；责任人 project-manager）：本章依赖同版完整 patch/固件/metadata/测试脚本，目前只能从已授权 SSH 固定工程头取读，工程 feature 尚未推送。正式试读/发布前须确保读者有完整可获得的同版工程及正确获取说明，必要正文说明由 writer 在统一修订时处理；不阻断本轮内部审校，不等于读者获取条件已经满足。跨章旧 fork/三 patch/旧节义引用继续登记 T-017，不在本轮提前改写其他章节。

- PM-C4-01 闭环（project-manager，2026-11-20）：用户了解配套获取目的后明确“执行下吧”，授权落实 chapter4 标签、核对书稿获取说明及工程对应关系。GitHub 注释标签 chapter4 已发布，标签对象为 8f3da6ea761049c2fe83e87a4a25bbe0c99d8940，指向已合入工程提交 79d9696c1d37fcbf65724eb05a253b3168d2eab7；远端引用与按 tag 获取均已核对。已批准书稿的 fetch origin tag chapter4 / switch --detach chapter4 命令、工程路径、代码片段及构建启动名称与该版本一致，正文无需改动。最终工程按用户前序要求移除 tests/，当前正文采用手工监控器步骤；本条早期列出的测试脚本按原时点保留，不作为本次取件要求。状态：closed；[发布记录](artifacts/work-records/t016-chapter4-release-20261120.md)及[核对回执](artifacts/work-records/t016-chapter4-release-20261120.json)保存证据与未重跑运行的边界。

##### project-manager 补充全文通读（2026-11-01）

- 授权、署名与范围：用户要求“把第4章写检查一次”；book-yocto / project-manager 按统稿协调与读者视角检查全文，重点覆盖此前用户指出的含糊台词、注释式正文、概念顺序和操作衔接。结论为 **revise（教学叙述与可跟随性）**，新增 PM-C4-02～07；不改写四位专业成员的原结论，不将本次检查当作模型或系统重新实测。
- 固定对象与实际阅读：`D:/book-yocto` 的 `yocto/task05-4-让QEMU长出tiger这块板.md`，提交 `003910bf2971e10702019940535c690957740431`、blob `394494f1f7cb078b197d562ff376f6ef8d76e9af`，已逐段读取全部 792 行；复核 A-004 v0.5、本任务教学范围及 U-C4-01～04。定向检索 chapter 1～3 的相关术语，确认 native 已有前置解释，不能把新机制的讲解缺口误报为所有基础概念都未介绍。另读取 architect 本轮署名意见，四位专业意见已经齐备，用户通读仍未声明结束。
- 证据核对与边界：针对 PM-C4-07，读取已有 [runqemu-2 原始证据包](artifacts/work-records/t016-yocto-system-raw/handoff-2/runqemu-2.log) 内的 `test-script.py`、`runqemu.log` 和 `state.json`，三份内嵌文本的字节数及 SHA-256 均与包内记录一致；核对脚本输出去向与三条真实标记。未执行 SSH、构建、QEMU 或独立读者实验；书稿工作文件仍与固定 blob 一致，另有未跟踪 `yocto/debug.log`，本轮未读取或处理。

**PM-C4-02：源码路径变化没有形成可跟随的步骤（高；原稿责任人 writer）。**

位置：4.1.2/L59～71、4.6.1/L515～527。第一次执行 `devtool modify` 后，正文给出 `build/workspace/sources/qemu-system-native`，随后用“源码后来迁入长期学习目录”切换到 `sources/qemu-system-native`，没有交代新读者怎样获得后一状态；后文 `reset -n` 又明确以“源码已外置”为使用前提。作者机器的迁移历史不能直接充当读者已经完成的操作。

修订要求：选定一条贯穿本章、可复核的首次操作路线，说明实际源码目录、工作区引用及解除引用前应满足的状态；已有完整配套环境的读者如何识别自己的状态，应简洁分流。需要新增或调整命令时，由 Yocto 成员核对后采用。D-015 对现有长期源码和历史的保留要求继续有效；本条不主张搬动、覆盖或删除用户源码。

**PM-C4-03：从代码讲解跳到了“开发已构建联测”的状态（高；原稿责任人 writer）。**

位置：L15、4.1.2/L73、4.2/L146、4.3/L208～215、4.4.1/L326～336。开篇承诺可从上一章 layer 骨架按顺序加入文件，但主体以现成 patch 和固件节选为主；`devtool build` 仅被提及，随后便要求“开发阶段完成模型构建和固件联测后”整理提交。完整文件如何进入当前目录、首次开发构建和联测怎样完成、满足什么观察结果才能导出 patch，缺少连续交代。

修订要求：明确本章主要带读者实际开发，还是借完整工程跟读并复验；为所承诺的路线补齐文件来源、修改位置、必要动作和阶段结果，消除“尚未做”到“已完成”的跳跃。不要求把所有完整源文件塞入正文，但节选必须能追到同版完整文件，首次开发路线不能靠“当前已交付工程”替代操作。本条关联 PM-C4-01 的配套获取条件；不另算一份发布问题，也不把尚未补证的开发联测命令写成已通过。

**PM-C4-04：新机制缺少总览，接口细节进入过快（中；原稿责任人 writer）。**

位置：4.2.2～4.2.4/L142～200、4.5.2～4.5.3/L431～505。模型讲解在少量节选之间集中放入 QOM、machine class/init、owner、realize、迁移、EL3/PSCI 和 reset 生命周期，却没有先把“注册板型—创建 machine—组装 CPU/内存/UART—装入固件”的关系讲清。固件配方部分又很快进入 helper、recipe sysroot、任务签名、`vardeps` 和部署目录等新机制，读者容易只看到若干必须照写的配置。

修订要求：先用短调用链或对象关系说明本段解决什么问题，再随代码解释必要接口及先后次序；先交代 helper 如何让 runqemu 使用本次构建的 QEMU，再展开相应任务依赖。区分理解最小板所必需的概念与工程核对细节，后者按实际用途出现。已有 native 概念不必重复上课，ROM owner 等真实约束也不能仅为简化文字而删除。

**PM-C4-05：UART 初始化代码仍像一组需要背下来的常数（中；原稿责任人 writer）。**

位置：4.3.3/L286～314。发送函数至少解释了 UARTFR/TXFF 与 UARTDR，初始化却连续给出 `REG(0x30)`、`REG(0x38)`、`REG(0x44)`、分频和 `0x60`/`0x101` 等数值，只有汇总句说明操作顺序。读者难以逐行对应寄存器用途、所写字段和检查目的。

修订要求：给必要的寄存器名称/偏移/用途对照，或使用有含义的常量配合逐步讲解；说明时钟、分频、帧格式与发送使能怎样落实到这段代码，再解释读回检查。表格和注释服务于理解，不扩展成本章尚未验证的 IRQ/线速教程；技术含义与既有模型及固件保持一致。

**PM-C4-06：作者的实施历史和验收口径反复进入教学主线（中；原稿责任人 writer）。**

位置：4.6.3/L576～606、4.8.1～4.8.2/L716～755、4.9/L778～790，亦呼应 U-C4-02。LLVM 中断/同树续跑、9 分 11 秒与任务数、旧 752 字节和新 760 字节、私有 kernel 测试修正等过程逐一展开，许多句子围绕“本次没有把某事说成已验证”。小结又集中列出整条工具链、产物身份判定和未来 SPI NAND 等接口门槛，读者的最小板学习目标被过程记录分散。

修订要求：以读者当前要做的动作和应理解的结果推进；作者实施历史仅保留影响复现或确有排障教学价值的部分，其余详见既有证据报告。排障段按现象、定位依据、原因、处理与恢复组织。小结先收束本章如何添加 machine、保存 patch、构建启动及解释复位，未来能力在对应首次使用章节展开。保留真实输出、会影响判断的告警及未验证边界；不把续跑改称首次全量构建、不隐去 uninative 问题、不撤销 A-005/A-006 的后续实施门槛。

**PM-C4-07：验证命令到读者实际看到的输出之间缺少最后一步（高；原稿责任人 writer）。**

位置：4.7.1/L619～638、4.7.3/L658～676。正文先列交互入口，再说明实际使用配套脚本，随后展示 GDB 和三条串口标记，却未说明脚本执行后到哪里读取这些内容。已有脚本将 runqemu 的 stdout/stderr 写入 `--out/runqemu.log`，结束时在终端打印状态 JSON；GDB 输出另存 `cold-gdb.log` 等文件。按书执行者未必能在终端看到所展示的串口行。

修订要求：在验证命令后直接交代脚本会自动暂停、执行、两次宿主复位及受控退出；给出所用输出目录中的日志位置、终端状态与正文摘录的对应关系，并说明应观察哪些结果。保留已验证脚本作为可复验入口；若要把普通交互命令另设为独立实测主线，应先补证，不能把目前仅说明结构的命令改写成已独立验证。

- 统一处理建议：联合 U-C4-01～04，按“取得可修改源码→读懂最小板与固件→完成开发构建联测→把增量保存到 layer→正式构建→观察启动及复位结果”检查全文因果与步骤衔接；每个新动作前说明目的，每段命令后说明结果及下一步。ROM→RAM 数据图、4.4 的 bbappend 解释、4.7 的复位时点表可以保留；已核对图 4-2 对应边框的显示列一致，不将主观读感当作格式故障。
- 闭环与下一步：六项是本轮新增的 PM 通读意见，均未关闭；用户 U-C4-01～04 和 PM-C4-01 保持原记录。用户明确通读意见收齐后，再由 writer 统一修订并逐条回复；涉及新增操作或改变工程行为的内容，由对应工程成员补核。当前不通知 writer 改冻结稿，不变更 WORKSPACE、平台设计、工程及原始证据，不启动 T-017。

#### reviewer 的正文审校意见

- 接收、署名与日期：book-yocto / reviewer；2026-10-19 接收，2026-10-20 完成本轮独立全文技术/教学审校（Asia/Shanghai）。接收起点为 OPC `3413664cace6b270ec241abde292d25845921699`；已重新读取实际 TEAM 登记、自身配置、active reviewer 角色/scope、全部五项有效技能及当前规则/工作区/关联记录。两本机仓库均在本任务配对 feature 且开始干净，目标长期分支为祖先；未启动其他成员。
- 唯一受评版本：`D:/book-yocto` 的 `feature/t-016-chapter4-revision`，`yocto/task05-4-让QEMU长出tiger这块板.md`，v0.1，固定提交 `003910bf2971e10702019940535c690957740431`、blob `394494f1f7cb078b197d562ff376f6ef8d76e9af`，全文 792 行。开始时同时核对工作文件 hash 与该 blob，结束时再次核对；书稿 main 仍为 WORKSPACE 的 `9c74596591728c0f2d614e357059034551a42dca`，本轮未改正文。
- 结论：**pass，限本轮固定版本的正文技术/教学审校及与已有实测证据的对应范围；未发现新增必须修订项，无需新增 R-C4 问题编号。** 这不是本成员重新运行整章实验、后续三位专业成员已完成核对、配套工程已对外可取或章节已获批准的结论。PM-C4-01、用户通读及其余专业意见继续按原安排处理。
- 依据与阅读范围：完整读取受评章、chapter 3 前置正文、A-004 v0.5 approved、[A-005 v0.2](artifacts/A-005-tiger-platform-design.md) approved / D-014、[A-006 v0.1](artifacts/A-006-chapter4-blueprint.md) 及其继续实施授权、D-001～D-015、T-016 本轮及相关阶段、两份[模型报告](artifacts/work-records/t016-qemu-model-validation.md)/[系统报告](artifacts/work-records/t016-yocto-system-validation.md)、[作者交付记录](artifacts/work-records/t016-chapter4-writer-revision.md)；解析两次 PM 工程交接回执，核对其版本、证据范围和限制；刷新 A-002 v0.8、A-003 的本章/跨章相关区间、T-017 及必要前后章衔接。已关闭的其他章节评审正文和无关历史未遍读。
- 固定工程实查：只读重核 SSH tiger 的 `meta-tiger` 任务 feature `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8`、master `0e3da48b34ef772532535a730a21878cc30ccf67`、Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40` 和持久 source `7ed31149ac01a9d6bb3a682b9d768936c4315ed3`，均干净。直接读取完整 `tiger.c`、固件启动/C/链接文件、精确 append、machine、fixture 配方/生成器及两个集成测试脚本，并补核锁定 ARM loader/reset、ROM owner、PL011 reset、devtool reset 源码区间；不只采纳作者或工程师报告的结论。
- 源码/配置对应：正文 13 组 Kconfig/Meson/C/汇编/链接/BitBake 节选与固定源按行序逐行比对通过（仅忽略节选的行首缩进/行尾空白及空行）；只读 `format-patch -1 --stdout HEAD` 与既有正式 patch 逐字节相同，SHA-256 `5437db1b7a95d656840d3ef0e590b84c889a891aed378b0813e1d4b989b94797`。正式源码确为 31+1 项应用，三个模型文件与持久源逐字节相同；实际构建 metadata `cd6c348836346004e801cb13f32ad3fcb12c1dfd` 到交接头只改变部署测试/README，不把该交接头说成另一次构建来源。
- 原始证据对应：重新校验模型 9 包/263 份内嵌原文和系统 9 包/291 份内嵌原文的字节数及 SHA-256，全部一致。人工重点读取实际开发/构建/控制脚本、最终变量、任务图/签名、正式发布身份、两轮 runqemu 的 QMP/GDB/state/串口和指令/PL011 trace、最终模型矩阵、部署失败/修正/恢复记录；机器完整性检查不冒充逐行人工审查全部编译输出。正文六组真实输出/配置节选均能在原始文本找到保持空白和空行的逐字原文。
- 主线核对结果：system-native 与 user-mode 目标、三窗口/单核 TCG、raw/ELF 和 data-LMA/RAM-VMA、一次性 firmware loader/reset、轮询 PL011/24 MHz、精确 append/32 项应用、fixture compile→generate→deploy/helper 依赖、none 字段和最终相对路径相互对应。真实任务图三条关键依赖边及实际 sigdata 均有原文；正式 raw 为 760 字节，当前 raw/ELF/map/conf/manifest/helper 的 hash 与原始证据一致，未混用旧 752 字节模型固件或把 source-build-id 当 binary 唯一身份。
- 启动与排障判据：逐项核对 PID 997465 与恢复轮 997810 的原始记录；各自同进程两次 RESET event、六份状态、三次 GDB 初始化观察、三条完整 guest 标记及非空指令/PL011 trace 对应。PC/EL/UART reset、RAM 哨兵保留后由固件再初始化、ROM 保持和 QMP quit 终态有明确证据；正式模型 16 项及三项部署诊断/恢复与正文对应。unexpected-kernel 的 launcher=0 明确伴随拒绝/零执行，不是启动成功；uninative 禁用、首轮中断和同树续跑、非 TCG 仅以 qtest 拒绝及后续未实现能力的限制均已保留。
- 教学与体例：九节主线、第一次开发/已取得完整工程的路线说明、前置工具/TUN 条件、代码节选而非完整文件、源码与正式配套资产的职责、输出目录不得覆盖及排障后恢复的说明可衔接。H1/H2/H3、44 个成对带语言围栏、引号/列表及三个作者图的列位置已静态核对；图 4-2 对应边框在 CJK 双列宽计算下均为 71 列，无 Tab，不声称已测试所有字体/渲染器。未发现新增的内部 task/tag 收口流程或把预留设备写成已实现的表述。
- 新步骤与 D-010 边界：本轮未重跑 devtool/BitBake/QEMU、未 reset 或注入故障；对 mkdir/导出重定向等读者串联动作只做静态核对，patch 导出只比对 stdout，未写远端文件。无调试 runqemu 入口在正文 L624 已明确没有另作一次独立实测，正式主线由已留证的调试脚本实现；换新输出目录/构建树属于复现条件，不冒充新一轮运行。当前未发现必须先新增实测才能判断的新增主线行为；本结论不授权免除修订后受影响步骤的复验。
- 未覆盖及继续事项：未重新构建/运行、未进行独立读者学习效果测试，未验收其他宿主/跨树搬移、uninative 正常与跨宿主缓存、物理线速/IRQ/SMP/guest reset/SPI NAND/完整启动链/watchdog。配套工程同版可获取条件仍为 PM-C4-01；chapter 5 旧暂停/tag 开场及旧 4.6 节义等跨章旧叙事继续由 T-017 跟踪，不在本轮修改或启动。其余专业成员及用户按原稳定版本提交意见后再由 PM 汇总，writer 统一修订；本成员完成本地文档校验和普通提交后停止，不转发或唤醒下一成员。
- 工具边界记录：自动审批曾拒绝一项将本地未发布书稿节选发送到 tiger 的自动比对，理由为未授权向该目的地导出书稿内容；该命令未执行。已改为只读接收远端既有工程文件，在本机内存比对，未外传书稿、未生成工程副本，所需比对均完成，无因此遗留的审校阻塞。

#### qemu-engineer 的正文专业意见

- 接收、署名与日期：book-yocto / qemu-engineer，2026-10-21（Asia/Shanghai）接收并完成；起点为 OPC `ec39f0b0f8928e058f4ac16349293643c4856321`。已刷新实际 TEAM 登记、自身配置、active 角色/scope、software-engineering / qemu-engineering / technical-book-validation 全部有效技能、WORKSPACE 及本轮完整安排和 reviewer 署名意见；未启动其他成员。
- 唯一受评版本：`D:/book-yocto` 的 `feature/t-016-chapter4-revision`，`yocto/task05-4-让QEMU长出tiger这块板.md`，候选稿 v0.1；固定提交 `003910bf2971e10702019940535c690957740431`、blob `394494f1f7cb078b197d562ff376f6ef8d76e9af`，全文 792 行。开始与结束均核对工作文件/blob、HEAD/main 和工作树；main 保持 WORKSPACE 的 `9c74596591728c0f2d614e357059034551a42dca`，未改正文。
- 结论：**pass，限固定候选稿的 QEMU 正文专业核对；未发现新增必须修订项，无需新增 QE-C4 问题编号。** 本轮核对 writer 的正文主张与固定源码、已有模型/系统证据的对应，不是重新独立验证本人编写的模型，也不把原作者自测、reviewer 的 pass 或本次意见当作其他成员通过、读者获取条件满足或章节批准。
- 依据与阅读范围：全文读取本章，重点 §4.1～4.4、§4.7～4.8，兼核 §4.5～4.6 的 QEMU/固件接口和 §4.9 的范围边界。对照已读且技术正文未变的 [A-005 v0.2](artifacts/A-005-tiger-platform-design.md) §3～5/§7/§10、[A-006 v0.1](artifacts/A-006-chapter4-blueprint.md) 的最小契约及 E-01～E-10、A-004 v0.5，D-010/D-013/D-014/D-015；读取[作者交付记录](artifacts/work-records/t016-chapter4-writer-revision.md)、原[模型报告](artifacts/work-records/t016-qemu-model-validation.md)、[正式系统报告](artifacts/work-records/t016-yocto-system-validation.md)及两次 PM 工程交接回执。设计中的旧时点措辞按批准元信息解释，无关已闭历史未遍读。
- 固定工程与源码：只读重核 SSH tiger 的 meta-tiger 任务 feature `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8`、master `0e3da48b34ef772532535a730a21878cc30ccf67`、Poky `scarthgap@77d1feb37e280733684ae8a9449fb031d5d7ff40`、持久 source `devtool@7ed31149ac01a9d6bb3a682b9d768936c4315ed3`，均干净。接收固定 tiger.c、真实 patch/append、完整启动汇编/C/链接脚本、正式固件生成器、machine/fixture 配方和集成脚本在本机核对；复核锁定 ARM loader/reset、CPU rvbar、PL011 MMIO/clk/reset、ROM owner 和 image loader 关键区间。模型脚本 hash 与原交接一致，并重读负向判据。未向 tiger 发送书稿或本地证据清单，未写远端文件。
- 基线与节选（正文 L35～49、L116～200、L222～310、L326～393）：源码最后一个模型提交只读导出的 format-patch 与正式唯一 patch 逐字节相同，SHA-256 `5437db1b7a95d656840d3ef0e590b84c889a891aed378b0813e1d4b989b94797`；正式源码实际应用 32 项，前 31 项序列 SHA-256 `3b7c0560451d78d8eae6512a4c21d77129eb3b0e1106512949709e8ef0eb8430`，最后为 tiger patch，三个模型文件与持久源逐字节相同。正文 13 组 Kconfig/Meson/C/汇编/链接/BitBake 节选按行序对照固定源通过，仅忽略空行及行首/行尾空白；六组真实输出/配置节选能在原文找到，除统一 CRLF/LF 比较外未重排空白。实际构建 metadata 为 `cd6c348836346004e801cb13f32ad3fcb12c1dfd`，到交接头仅改部署测试和集成 README，不冒充另一次构建来源。
- 模型机制（L104～202）：三窗口/半开区间、单核 A53/TCG、1 GiB RAM、EL2/EL3、rvbar=0、secure EL3h/CurrentEL=12、普通/安全共用内存、PSCI disabled 与实现相符。PL011 只有一个实际 clk 输入，24 MHz 在 realize 前连接，serial_hd(0) 对应第一个后端，cntfrq 独立配置；没有 IRQ/GIC 接线。ROM owner=NULL、非空及容量检查、machine 持有 bootinfo、初始化时一次性 arm_load_kernel、env->boot_info 保持 NULL 后不覆盖 rvbar 的解释成立；loader_start 是 RAM 布局信息，不作为 CPU 入口。源码和观测均不支持把字符输出外推为串口线速/IRQ 已验收。
- 固件与身份（L218～316、L604～606）：链接脚本/ASSERT、objcopy 的 LMA、每次启动复制 data/清 BSS、SP_EL3、guest store 探测只读 ROM、输出前 DADA/B0 哨兵与固定源相符。正式 raw 实查 760 字节、SHA-256 `092517d50dfac35b0697f3ec4819e3a3cac351d433a6e537ca4ffea52e7210cb`，ELF 入口 0、main=0xc0、data LMA=0x2f0，RAM data/BSS 和栈范围与 readelf/nm/map 对应；没有混用旧独立 752 字节/LMA=0x2e8 产物。正式 manifest/ELF/map/conf/helper 身份与保存证据一致，helper QEMU SHA-256 `1f05c31da60eb777e59b07f5075a143a07281b0d5b5473fac2b763a93bfdb002`。source-build-id 的生成只含四份源与声明 flags，未包含全部真实 CC 参数，正文明确不把它当 binary 唯一身份。
- 启动与复位（L624～710）：人工交叉核对两轮原始 state/QMP/GDB/串口/trace；PID 997465 和恢复轮 997810 各自保持同进程、两个 system_reset 和两个 RESET event、三次 cont、六份状态及三份 main 前 GDB 观察。暂停初态 PC=0/EL3h、UART FR=0x90/CR=0x300 等 reset 值，reset 后 RAM 哨兵保留，启动汇编执行后 data/BSS 再初始化，再输出三条完整标记，与表格一致。每轮指令/PL011 trace 非空且有入口 0、24 MHz 和寄存器写记录；ROM 全段比较判据与三次记录 hash 一致，未读 UARTDR 干扰 FIFO。QMP quit 后 launcher=0 是受控终态；正文没有把已 cont 的流程写成仅暂停，也未把循环中的固件说成自行退出。
- 负向与排障（L716～768）：对照原 owner abort/旧二进制路径失败及正式 16 项矩阵、部署失败/修正/恢复。14 项直接 QEMU 拒绝均有对应诊断、exit=1、无执行/guest 输出；提前拒绝可能不创建 trace/UART 文件，按原脚本“不存在或空”的判据核对，不把缺文件误判为模型失败。CPU/SMP/单独 initrd 的框架提前拒绝与板级拒绝分别理解；非 TCG 仅 qtest、恰好 1 MiB 仅该有效镜像等限制已保留。部署 unexpected-kernel 的 launcher=0 伴随 QEMU unsupported/零执行，正文没有记成成功；三项私有配置诊断后有正式主线恢复证据。
- 原始证据覆盖方式：重新校验[模型归档](artifacts/work-records/t016-qemu-model-raw/README.md) 9 包/263 份内嵌原文及[系统归档](artifacts/work-records/t016-yocto-system-raw/README.md) 9 包/291 份内嵌原文的长度/SHA-256，全部一致；两份 manifest SHA-256 分别为 `3e6c34ac78157dd9ae3eb90caa1970e11a55e41c5e280b1e15594e36e7c51acc`、`5f3e6190d3193963c3a676f945fd3f7b39998b7e45d7d4b95c8e832ddc270708`。人工重点读上述源码和对应状态、命令、诊断、原始输出，完整性机器检查不冒充逐行人工审查全部编译日志。未另建重复报告或改写任何原始证据。
- 未覆盖与继续事项：本轮没有重新开发/构建/执行模型、reset 或注入故障；未重新独立验证本人模型，未作其他宿主、跨树搬移、uninative 正常性、物理线速/性能、UART/timer IRQ、SMP、guest reset、SPI NAND、TF-A/U-Boot/Linux 完整链或 watchdog 验收。§4.5～4.6 的全部 Yocto 依赖/签名与操作复现仍由下一位按范围判断；PM-C4-01 配套资产可获取条件继续待 PM 处理。未来 SPI/真实 CS/芯片/驱动及 BL2/FIP 首读门槛（L788～792）未被当前最小启动替代；D-015 持久源码和历史保留，T-017 未启动。
- 收口与停止：仅更新本轮本人意见区，正文、他人意见、总体安排、设计/蓝图、工程、旧报告/原日志及 WORKSPACE 未变。框架结构/本地链接校验通过（22 个角色、37 份技能、1 个实际项目、1 套模板、594 处本地链接），差异空白及固定正文版本校验通过；意见区外按 Git 规范化内容逐字节核对，避免把 Windows 工作文件 CRLF 与 Git blob LF 的差别当成内容修改。完成范围校验后作普通本地提交并停止，结果/提交回执留本会话和本记录，由 PM 读取后衔接 Yocto；不自行转发、唤醒、推送、合并、删分支或推进工作区 revision。

#### yocto-engineer 的正文专业意见

- 接收、署名与日期：book-yocto / yocto-engineer，2026-10-21（Asia/Shanghai）接收并完成；起点 OPC `cbacfdf0dae935120827567d383c345518ad7fe5`。已刷新实际 TEAM 登记、成员配置、active 角色/scope、software-engineering / yocto-engineering / technical-book-validation 三项有效技能、WORKSPACE、关联规则/决定、本轮完整安排、reviewer/QEMU 署名意见及 PM Yocto 衔接；依串行通知接续，未启动其他成员。
- 唯一受评版本：本机 `D:/book-yocto`，`feature/t-016-chapter4-revision`，`yocto/task05-4-让QEMU长出tiger这块板.md`，候选稿 v0.1；固定提交 `003910bf2971e10702019940535c690957740431`、blob `394494f1f7cb078b197d562ff376f6ef8d76e9af`，全文 792 行。开始核对 HEAD/blob、工作文件与 main，结束再次核对；main 保持 WORKSPACE 的 `9c74596591728c0f2d614e357059034551a42dca`，书稿干净，未改正文。
- 结论：**pass，限该固定候选稿的 Yocto 正文专业核对；未发现新增必须修订项，无需新增 Y-C4 问题编号。** 本轮对照 writer 的新正文、固定源码/metadata 和已有真实证据作出判断，不是重新独立验收本人编写的集成；原系统验证、reviewer/QEMU 的 pass 均不自动构成本轮结论，也不代表其他专业成员通过、读者获取条件满足或章节批准。
- 依据与阅读范围：全文读取本章，重点 §4.1/§4.4～4.8，兼核固件资产及 §4.9 的交接边界；读取 A-004 v0.5、D-010/D-011/D-013/D-014/D-015、[作者修订自查](artifacts/work-records/t016-chapter4-writer-revision.md)及两次 PM 工程核对回执。经 Git 内容核对，[A-005 v0.2](artifacts/A-005-tiger-platform-design.md)、[A-006 v0.1](artifacts/A-006-chapter4-blueprint.md)、原[模型报告](artifacts/work-records/t016-qemu-model-validation.md)/[正式系统报告](artifacts/work-records/t016-yocto-system-validation.md)与本人此前已读版本未变，复用并补读 A-005 §5、A-006 fixture/P/E 契约及本轮所需原文。无关已结历史未遍读；没有把扫描、完整性计算说成人工逐行读完全部编译输出。
- 固定工程实查：只读重核 SSH tiger 的 meta-tiger 任务 feature `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8`、master `0e3da48b34ef772532535a730a21878cc30ccf67`、Poky scarthgap `77d1feb37e280733684ae8a9449fb031d5d7ff40`、持久 source devtool `7ed31149ac01a9d6bb3a682b9d768936c4315ed3`，均干净。接收完整精确 append、machine、fixture 配方/生成器、固件源、patch 和集成脚本在本机比较；读取锁定 qemuboot 类、两份 QEMU native 配方、devtool reset/_reset/选项与 runqemu 的输入/路径/serial/TUN/退出相关区间。未把书稿或本地证据清单发往 tiger，未写远端文件、执行构建/reset 或运行 QEMU。
- devtool 与 patch（L27～73、L326～393、L515～527）：正文区分首次从空 layer 开发与已有完整工程，不重复提取/覆盖现有源码；原记录支持 native 目标 modify/build，正式阶段解除 override 与开发构建分开。已只读核对 reset 实现：-n 仅免 clean，外置源码且不传 -r 才符合本次保留路径；持久 HEAD/refs、归档标签/bundle 与兼容链接仍一致。源码 HEAD 的 format-patch stdout SHA-256 为 `5437db1b7a95d656840d3ef0e590b84c889a891aed378b0813e1d4b989b94797`，与正式唯一 patch 一致；新正式源码实际 32 项，前 31 项序列 SHA-256 `3b7c0560451d78d8eae6512a4c21d77129eb3b0e1106512949709e8ef0eb8430`，最后追加 tiger，三个模型文件与持久源逐字节相同。精确 8.2.7 append、FILESEXTRAPATHS/即时 THISDIR、SRC_URI 前导空格及保留旧列表的解释成立，未用 layer priority 或 patch 文件编号替代实际顺序。
- fixture/任务/配置（L403～505）：四组 metadata 节选分别与固定 append/machine/recipe 按行序相符；连同模型/固件来源共 13 组代码节选核对通过，仅忽略空行及行首/行尾空白，模型代码文字对应不替代模型独立正确性审查。实际 tuning 源选择 Cortex-A53 的 aarch64/crc 特征，fixture 为 target recipe，交叉 GCC 13.4.0/声明工具和 ELF/map/raw 检查与 manifest 对应；不继承依赖 image/rootfs 的 qemuboot 类。既有任务图确认 generate→compile、generate→helper:addto_recipe_sysroot、deploy→generate，并有 helper→qemu-system-native:populate_sysroot 的链；读取实际 sigdata，所用 QB 字段及 MACHINE/TUNE_ARCH/BASE_WORKDIR/BUILD_SYS/RECIPE_SYSROOT/DEPLOY_DIR_IMAGE 等在依赖和值中。ConfigParser、版本化 deploy、三项 none、同目录 BIOS basename、最终 conf 起算的相对 sysroot 路径和额外设备清空与实物配置相符，不把源码里的依赖声明等同于本轮重新解析通过。
- 干净来源与续跑（L529～606）：核对原配置、两轮构建/系统控制脚本、最终 env、关键任务与生成身份。新 TMPDIR、无 workspace layer、关键配方初始空缓存/禁用 mirrors 和共享普通依赖/下载的边界成立；正式 patch/fixture 任务在首轮执行，去除无关图形/KVM 后同树续跑，未声称第二轮又是空树。23:21:49～23:31:00 的 9 分 11 秒、1021/1007 任务摘要和 uninative 两项告警均有原文，不是首次全量耗时或 uninative/跨宿主缓存通过。实际构建 metadata `cd6c348836346004e801cb13f32ad3fcb12c1dfd` 到固定头只改变部署测试/README，不能当作另一轮构建来源。
- 资产身份与真实启动（L588～710）：当前远端 10 份正式发布资产及 helper 的字节数/hash 与保存证据一致；正式 raw 760 字节、SHA-256 `092517d50dfac35b0697f3ec4819e3a3cac351d433a6e537ca4ffea52e7210cb`，helper SHA-256 `1f05c31da60eb777e59b07f5075a143a07281b0d5b5473fac2b763a93bfdb002`，没有混用旧 752 字节独立产物。source-build-id 仅含四份源/声明 flags，真实 CC 参数/工具和 binary 身份另存；入口/data-LMA/栈等与正式 manifest、readelf/map 相符。实际启动器经显式 conf 解析最终 helper/BIOS，/proc 执行身份、完整 argv、none/无额外设备、mon:stdio/null/nographic 的解释成立；锁定源码先查 TUN 后处理 nonetwork，与可见宿主前提一致。人工交叉读取两轮 state/QMP/GDB/串口/指令与 PL011 trace：PID 997465 和恢复轮 997810 各自在同进程内两次 RESET、三次初始化/完整标记，PC/EL/UART 初态、RAM 哨兵保留后再初始化、ROM 保持及 QMP quit 终态与正文对应。
- 私有诊断与恢复（L728～768）：完整读取当前部署脚本及原失败/修正结果，missing BIOS/kernel 两例 launcher=1，unexpected-kernel 伴 QEMU unsupported/零执行/无标记但 launcher=0；锁定 runqemu 只记录子进程错误而未传播返回码的源码与正文警示相符，不记作启动成功。原 deployment-2 第二例 pass=false/整轮失败保留，最终三例隔离和正式 conf 恢复轮有据；模型 16 项/14 项直接拒绝的结果、诊断/退出 1/零执行判据与限制相符。正文没有把测试隔离修正说成上游修复，也没有要求破坏公共 deploy 资产。
- 原始证据及新增步骤边界：重新逐包/逐份校验模型 9 包/263 原文和系统 9 包/291 原文，字节数/SHA-256 全部一致；人工重点读取上述实际变量、图/签名、脚本、资产、状态和失败/恢复。六组标为实测的输出/配置（L388、L498、L580、L660、L670、L747 的围栏）均有保持空白/空行的原文。正文目录创建/导出重定向等串联动作只作静态核对，导出比对只用 stdout；L624 明确无调试入口没有另算独立实测，L533/638/737/768 明确复现换未用过的构建/输出目录，搬树须重新生成与核对路径/身份，不冒充已经多跑了一轮。依当前固定主张和已有证据，未发现必须先新增实测才能判断的新增主线行为；后续正文/工程变更仍按 D-010 的影响范围补证，不免除复验。
- 未覆盖与继续事项：本轮未重跑 devtool/BitBake/QEMU、未重置或故障注入，未重新独立验收本人集成；未验证其他宿主、跨树搬移/缓存、uninative 正常、物理线速/性能、IRQ/SMP/guest reset、SPI NAND/完整 TF-A/U-Boot/Linux 链或 watchdog。L15/146/446 的完整配套资产前提明确，但公开可获取条件仍为 PM-C4-01 待协调，不能因内部可读或本轮 pass 标成已满足；跨章旧叙事留 T-017。其后 architect 和用户仍按同版提交意见，PM 汇集后由 writer 统一修订，本人不向后转发或唤醒成员。
- 收口与停止：仅更新本轮本人意见区，不改总体安排/状态、其他署名意见、正文、设计/蓝图、工程、旧报告/原日志或 WORKSPACE。框架结构/本地链接校验通过（22 个角色、37 份技能、1 个实际项目、1 套模板、599 处本地链接），差异空白及范围校验通过；本人区段外按 Git 规范化内容逐字节一致，避免把 CRLF/LF 差别当作正文变化。结束再次核对固定书稿 HEAD/blob/792 行/main 和干净状态，OPC/书稿目标长期分支均为当前任务分支祖先；工程只读核对的固定版本/资产/持久 refs/bundle 一致。完成普通本地提交后停止，回执留本会话与本记录，由 PM 读取；不合并、推送、转发/唤醒、删分支或推进 revision。

#### architect 的正文契约核对意见

- 接收、署名与日期：book-yocto / architect，2026-10-21（Asia/Shanghai）接收并完成；依本轮串行通知接续，起点 OPC `df845373d4052f080fd1700758dee1aee07cc38a`。已刷新实际 TEAM 登记、成员配置、active architect 角色/scope、system-design / qemu-engineering / yocto-engineering / technical-book-validation 全部有效技能、WORKSPACE、当前规则/决定及本轮完整安排、前三位署名意见和 PM 架构衔接。两本机仓库均在任务配对 feature，开始工作树干净，目标长期分支为祖先；未启动其他成员。
- 唯一受评版本：`D:/book-yocto`，`feature/t-016-chapter4-revision`，`yocto/task05-4-让QEMU长出tiger这块板.md`，候选稿 v0.1；固定提交 `003910bf2971e10702019940535c690957740431`、blob `394494f1f7cb078b197d562ff376f6ef8d76e9af`，792 行。开始核对 HEAD、工作文件与固定 blob 一致；main 保持 WORKSPACE 正式基线 `9c74596591728c0f2d614e357059034551a42dca`，结束再次核对。
- 结论：**pass，限本轮固定正文与获批最小平台契约的一致性及后续能力边界；未发现新增必须修订项，无需新增 AR-C4 问题编号。** 这是对 writer 正文的有界核对，不重开本人 A-005 设计评审，不以前三位 pass 代替本次判断，也不构成模型/系统重新实测、配套资产可获取或整章批准。
- 依据与实际阅读：全文读取 792 行受评章、[A-005 v0.2](artifacts/A-005-tiger-platform-design.md) approved / D-014、[A-006 v0.1](artifacts/A-006-chapter4-blueprint.md)及继续实施授权、A-004 v0.5、[作者修订记录](artifacts/work-records/t016-chapter4-writer-revision.md)、两份[模型报告](artifacts/work-records/t016-qemu-model-validation.md)/[系统报告](artifacts/work-records/t016-yocto-system-validation.md)和原始证据目录说明；读取 T-016 相关阶段/本轮、D-001～D-015、T-017 范围及 PM 两次交接回执中的版本/观察/覆盖/限制。A-005 技术正文与获批 `08bdf9c08d6d8cbd8836df3771ffd28231470059`（原 blob `26c5fdca1103f37ac3e752208c429231b8191eee`）经本机 Git 比较一致，批准元信息后的历史 draft/未实施措辞按 D-014 解释；A-006 仍为固定 blob `39b27c85411e93af0bd1fe02cc48b45cb6b7ce63`。未遍读无关已结任务/评审历史。
- 最小资源与时钟（正文 L13、L104～112、L142～181；A-005 §3/§4/§5.1）：CPU0/单核 A53/AArch64/TCG、三个半开窗口 ROM `[0,0x100000)`、UART0 `[0x09000000,0x09001000)`、RAM `[0x40000000,0x80000000)` 一致；1 GiB 明确为后续布局选择。轮询 PL011 使用对齐 32 位访问、第一 serial backend 和单个 24 MHz clk，realize 前接线；cntfrq 与 UART 时钟/IRQ 分开。EL2/EL3 保留、secure EL3h/PC=0、普通/安全共用内存而不承诺隔离、PSCI disabled 表述忠实；未把预留设备、generic timer 或串口字符扩展为 GIC/PPI/线速已验证。
- 装载、入口与启动初始化（L148～200、L218～316、L604～606；A-005 §4.2/§5）：raw BIOS 经实际 ROM 装载，非空及 1 MiB 边界与内容有效性分开；ELF/链接脚本/objcopy 的 ROM LMA、RAM VMA、入口 0 和栈范围有明确关系。`bootinfo.loader_start=TIGER_RAM_BASE` 表示 RAM 布局信息，正文没有把它当 CPU 入口；CPU 入口由 ROM 偏移 0/rvbar 决定。纯 firmware ARM loader 在初始化时只调用一次、machine 持有 bootinfo，不叠加改 PC handler 或每次 reset 重注册。每次进入启动汇编建立 SP_EL3、复制 data/清 BSS，再进入 C；正式 760 字节/LMA=0x2f0 与旧 752 字节分开，source-build-id 不充当 binary 唯一身份。
- 宿主 reset 与 RAM 语义（L624～710；A-005 §4.4/§5.2/V-06R）：正文区分系统 reset 链的 CPU/PL011 状态、ROM 保持与固件再初始化自身 RAM。先暂停→宿主 QMP system_reset→RESET event→读取 PC/EL/UART 与保留哨兵→恢复到 C 入口→下一标记的顺序一致；没有要求系统 reset 清空全部 RAM，也没有把 guest 再打印、-S 暂停、循环固件或 launcher=0 作为充分成功判据。guest 请求 reset 及其 PSCI/板级接口前提留待首次使用，未混同本次宿主复位。
- 测试 machine 与后续 BSP（L403～505、L788；A-005 §5.4、A-006 §2/§8）：本章 `MACHINE=tiger` 与 QEMU `-machine tiger` 各有用途，后续完整 BSP `tiger-aarch64` 显式区分，无静默改名或声称完整 BSP 已交付。fixture 无 kernel/rootfs，独立 tuning、none 字段、helper/正式 conf 和去除额外设备的启动接口与最小契约相符；全部 metadata API、任务签名和构建操作正确性按 Yocto 已署名范围及其证据处理，本次不重复其全面专业核对。
- 后续首次使用门槛（L112、L788～792；A-005 §3/§6/§7.1/§8、A-006 §8）：正文要求 SPI 主控→真实 CS→SPI NAND 芯片/驱动读取路径、镜像/坏块/ECC 条件必须在首次 SPI NAND 读取 BL2/FIP 前就绪，没有拖到存储章节才补；没有用 SPI NOR/并行 NAND 或 cs 编号代替真实片选/芯片。全文未把候选几何、SRAM/GIC/timer IRQ/SMP、TF-A/U-Boot/Linux 完整链或 watchdog 说成本章已有能力；首次使用前须补契约与实测的要求保留，未提前选芯片、认可 SP805 兼容或取消全书完整实测目标。
- 原始证据核对范围：本机机器校验系统 9 包/291 份内嵌文本的长度/SHA-256，以及模型 9 包 hash 均一致。人工重点读取原模型 model-run-3 的最终 state（PID 80887、六快照/三次 GDB/三标记）及正式 runqemu-2/recovery-3 的 state、mtree、GDB、串口、QMP 控制/RESET 事件和入口/24 MHz trace 相关区间；两轮 PID 997465/997810 各有两次 `guest=false / host-qmp-system-reset` 事件，恢复前 PC=0/EL3h、UART reset 值及 DADA/B0 保留值，C 入口 data/BSS 初值与正文一致。正式 manifest/readelf/conf 的入口、data LMA/VMA、栈和最小参数另作交叉核对；机器完整性校验不称为人工逐行审查全部日志。工程固定头 `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8`、实际构建 metadata `cd6c348836346004e801cb13f32ad3fcb12c1dfd`、持久 source `7ed31149ac01a9d6bb3a682b9d768936c4315ed3` 的现物/源码 API 正确性引用前三位专业意见、原报告及 PM 已保存核对，本次未重新 SSH 或取得工程副本。
- 跨章定位与未覆盖：只读核对当前书稿 chapter 2 L68～139、chapter 5 L1～16/L330～361、chapter 6 L1～32、chapter 10 L1～26、chapter 15 L1～30。chapter 5 的旧暂停/tag 开场、旧 4.6 节义和完整 BSP 四核参数，以及其他章节的旧 fork/完整设备叙述，仍按已登记 T-017 跨章迁移和首次使用前扩充处理；不作为本章暗示四核/完整链已可运行的依据。本轮未修改其他章节、重跑构建/模型/reset/故障注入，未重新审查全部 QEMU API/Yocto metadata 或验收未来设备、其他宿主/跨树搬移、uninative 正常性、线速/IRQ/SMP/guest reset。PM-C4-01 同版完整配套资产获取条件继续由 PM 跟踪，内部证据可读不等于读者已可获取。
- 本地校验与停止：框架结构及 604 处本地链接检查通过（22 个角色、37 份技能、1 个实际项目、1 套模板），差异空白检查通过；范围脚本确认只更新本轮本人意见区，区段外按 Git 规范化内容逐字节一致，正文 commit/blob/792 行/main 与干净状态在结束重核一致。首次范围脚本的书稿 Git 子进程因 ownership 检查退出 128，改用仅限这两个授权仓库的单命令 safe.directory 后通过，未改全局配置。A-005/A-006、工程、原日志、他人意见及 PM 总体安排/状态保持不变。普通本地提交后停止，回执留本会话及本记录供 PM 读取；用户意见仍须明确收齐，PM 核对及配套条件处理后再按原流程协调，不自行通知 writer 修订、推送/合并、更新 WORKSPACE、删分支或启动 T-017。

#### 用户的正文通读意见

- 接收来源与状态：2026-11-01，用户在 project-manager 会话针对固定候选稿 `003910bf2971e10702019940535c690957740431` 提交通读意见；当前仍在收集，未声明本轮意见到齐或正文批准。收齐本轮成员及用户意见后再由 writer 统一修订。
- U-C4-01（L7，开场术语与教学顺序；原稿责任人 writer）：用户指出“最后撤掉开发工作区的覆盖，只靠 Poky 和 `meta-tiger` 重新构建，再启动一次。”感觉莫名其妙。PM 判断：开篇尚未解释 devtool、开发工作区及临时源码覆盖，就先提出撤掉覆盖，读者不清楚对象、原因和前后关系，呈现出内部工程安排的语气。修订应先让开场目标清楚，再逐步解释操作与验证目的；保留 D-013 正式 patch/metadata 脱离临时源码后独立重构建的技术要求。
- PM 供作者参考的处理建议（非用户已批准改文）：开场可删去该句预告，让本段收在“让 QEMU 创建 CPU、内存和串口，再让 CPU 真正执行一段固件。”；在 4.1 引入 devtool 后，于 4.6 用读者已理解的概念说明为何取消临时源码引用、再从正式 layer 重构建。具体措辞由 writer 在统一修订时处理并回复 U-C4-01；此刻不改固定正文。
- U-C4-02（L13～17，开篇三段说明的正文语气与信息位置；原稿责任人 writer）：2026-11-01，用户引用“本章使用最小 tiger……”至“这些是实测条件，不是最低配置承诺”三段，指出“上面的话有点像注释呢”。PM 判断：硬件范围、验收判据、两种操作分支、配套资产要求、路径/工具/宿主规格和实测边界集中预告，尤其“结束时应当/并证明/只是中间检查/本次环境/不是最低配置承诺”等语气，接在师徒对话后像实验说明或作者验收注记，打断正文推进，且提前抛出尚未讲解的概念。
- PM 供 U-C4-02 的处理建议（待 writer 统一修订，非已批准改文）：开篇保留与上一章衔接及本章直观目标，尽快进入实际操作；CPU/ROM/RAM/PL011 等选型在 4.2 随设计讲解，实际执行/复位与中间检查的区别在 4.7 随观测解释。配套文件、工具和路径的必要前提在首次使用前交代来源、准备方法与约定，避免连续“本次实测”旁注和提前展开多条路线；宿主规格/资源及未验证边界按读者复现需要集中、简洁说明。保留必要前置条件、真实结果与技术边界，不将用户对呈现方式的意见解释为取消验证或隐藏依赖。与 U-C4-01 一并处理开篇教学节奏；本轮意见继续收集，固定正文暂不改动。

- U-C4-03（L25，源码来源说明的具体性；原稿责任人 writer）：2026-11-01，用户指出“配方已经知道去哪里取。我们先用它选好的源码，不另养一份上游副本。”说得比较模糊。PM 判断：“知道”“它选好的源码”“养一份副本”没有明确交代配方记录了哪些来源信息、开发源码如何准备，以及为什么与后续构建基线对应；“副本”也容易混淆可编辑源码目录和独立长期 fork 的维护分工。
- PM 供 U-C4-03 的候选措辞（待 writer 统一修订，非用户已批准改文）：“Poky 的 QEMU 配方里已经写好了源码包的下载地址、版本和要应用的补丁。我们按这些信息准备好源码，再在上面添加 tiger 支持。”随后在 4.1.2 用实际 devtool 命令解释如何准备开发目录，保留原 31 项补丁与 tiger 增量的来源关系；长期 patch 由 meta-tiger 维护的取舍在相应位置具体说明，避免用比喻替代机制或让读者误以为不会生成本地可编辑源码。D-013 载体与版本基线不变，本轮继续收集意见，固定正文不改动。

- U-C4-04（§4.1.1/L21～49，整节的教学目标与讲解顺序；原稿责任人 writer）：2026-11-01，用户进一步指出“4.1.1小节写的莫名其妙呢”。本条扩大到整个小节的结构与可理解性，关联 U-C4-03；不能仅替换 L25 台词就视为本条解决。PM 判断：起问是源码从哪里取得，随即跳到配方目标、完整变量展开/历史、六个变量、版本/包/31 项补丁和 native 分工；先执行 qemu-system-native 命令，后解释为什么选它，devtool status 也出现在工具用途尚未交代之处。动作与目的脱节，读者难以判断本小节要完成什么。
- PM 供 U-C4-04 的结构建议（待 writer 统一修订，非用户已批准稿）：将本小节收束为一个具体问题，例如“找到 runqemu 使用的 QEMU 配方”；先从已用过的整机模拟器说明为什么修改 qemu-system-native，简明解释 native 工具在构建主机运行，再用必要查询确认目标配方/版本。下一小节实际用 devtool 准备源码时，再结合取得的目录和已有补丁说明开发基线；原 31 项补丁与新增 tiger patch 的关系须在模型修改前讲清。PN/BPN/PV/SRC_URI/S/B、展开历史与工作区状态按实际用途逐步引入，避免用环境/版本表替代操作过程和因果解释。writer 应整体重排该小节并与 4.1.2 衔接，联合回复 U-C4-03/04，保留必要基线核对与 D-013 工程要求；正文继续冻结，等本轮意见收齐后统一修订。

### T-016 第 1 轮意见统一修订安排（project-manager，2026-11-02）

- 授权与当前入口：用户在 PM 给出全文检查结果后明确“可以按这个逻辑先改写一下吧”，同意按“要做什么→为什么→怎么操作→观察什么结果”推进本章改写。四位专业成员意见已齐；本次指令允许以当前已登记意见开始统一修订，更新此前等待用户收齐确认的执行状态，不推定全书通读结束或正文已经获批。此前带日期的冻结安排及原意见保留作为历史记录，以本安排作为本次作者执行入口。
- 主责与唯一产品对象：writer；在既有 `D:/book-yocto` 的 `feature/t-016-chapter4-revision` 上修订 `yocto/task05-4-让QEMU长出tiger这块板.md`，形成下一版可评审候选稿。沿用 OPC `feature/book-yocto/t-016-chapter4-revision`，不另开分支或并行任务。用户、PM 及专业成员的旧意见区不由作者改写；作者在本安排后追加本人接收、处理回复和交付记录。
- 输入与版本：书稿起点 `003910bf2971e10702019940535c690957740431` / blob `394494f1f7cb078b197d562ff376f6ef8d76e9af` / 792 行；用户 U-C4-01～04、PM-C4-02～07 共 10 条为本次逐项回复对象，PM-C4-01 的正文获取说明由作者配合、发布依赖由 PM 跟踪。共同依据沿用 A-004 v0.5、A-005 v0.2 / D-014、A-006 的现有实施授权及 D-010/D-013/D-015；两份工程报告、原始证据、长期源码保存记录与旧作者记录均可供核对。固定工程交接头 `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8`、构建 metadata `cd6c348836346004e801cb13f32ad3fcb12c1dfd`、持久 source `7ed31149ac01a9d6bb3a682b9d768936c4315ed3` 不因文字改写而改变。
- 教学主线：从 chapter 3 已有 layer 和 runqemu 使用经验接入，依次讲清源码来源与实际目录、最小 machine 的对象/调用关系、固件与 UART 初始化、开发构建联测的动作及结果、唯一 patch 与 layer 集成、正式构建、启动和同进程宿主复位。明确首次操作路线，已有完整工程的路线简洁分流；必要术语在使用处解释，代码先交代用途，再展开接口和关键数值。保留章节标识和全书约定；必要的章内内容重排及跨章引用影响记入作者说明/T-017，不修改其他章。
- 必须处理的衔接：重写开篇及整个 4.1.1，避免用模糊台词承载机制；源码默认目录到长期外置目录必须有可核对的状态衔接，不能把作者的迁移历史当成读者已执行的步骤。补足“代码已准备→开发已构建联测→可以导出 patch”的交代。说明验证脚本终端 JSON、输出目录内 `runqemu.log`/GDB 日志、三条标记以及自动复位/退出的关系，使读者知道执行后去哪里观察结果。
- 正文语气与取舍：用连续讲解组织“目的、原因、动作、结果”，将作者实施历史、内部验收/协调措辞从教学主线收束到有用的排障解释或既有报告。对话推动实际问题，避免大量预告、括号、注释及“不能据此声称”式清单；保留能帮助理解的 ROM→RAM 图、bbappend 解释和复位时点表，具体措辞由作者统稿。
- 事实与补证边界：保留最小 A53/TCG、ROM/RAM/轮询 PL011、真实 raw 执行及宿主 reset 契约，不扩大为完整 BSP、IRQ/线速或后续存储已经实现。真实输出及重要告警保持原意与原文；不把续跑改写成首次全量构建，不混用 752/760 字节资产或将交互入口说成已独立实测。路径、命令或行为有新增/变化时先对照已存证据；证据不足的步骤和同版工程获取条件明确列入治理交接，交 PM 串行分流专业补核，不编造操作/输出、隐藏已知主线缺口或把候选稿称为可照做试读版。
- 工作区与权限核对：PM 已重核本机任务分支、目标祖先、书稿 HEAD/blob 与 main 声明基线；OPC 无未提交项，书稿仅有既存未跟踪 `yocto/debug.log`，与本次目标不冲突。该文件保持原状，不读取、清理或暂存；writer 开始前重核，若出现其他变动则先协调。本阶段完成正文及作者治理记录；不修改工程、长期源码、原始证据、批准设计、成员配置或 WORKSPACE，不重跑构建/reset，不从目录声明推导新的 SSH 或工程写入授权。
- 交付与出口：writer 在本安排下逐项回复 10 条意见，说明采纳位置或未采纳理由，交付唯一当前正文、新版本及精确书稿 commit/blob、实际自查范围和未解决补证项，更新本人修订记录及索引。新稿须便于 PM 对照 10 条意见复核；作者静态自查不替代工程实测、独立复核或用户批准。按实际变更做必要的文档/链接/差异和范围校验，分别普通本地提交后停止，在本人会话和本任务留下回执，由 PM 后续读取；不自行通知其他成员、开启评审、推送/合并、删除分支或启动 T-017。
- 本次串行衔接：PM 已核对在册 writer 的 scope、原有效会话身份与已停止回执；本轮记录、校验及提交完成后只向 writer 发送本安排并立即停止。接收/实际开始由 writer 本人登记；不提前记为改写完成，也不同时唤醒工程成员或 reviewer。

#### writer 接收与第 1 轮统一修订（2026-11-02）

- 接收/开始：writer；in_progress。已按本次授权刷新实际身份、角色、scope、writing/book-production/reader-feedback/book-planning 四项有效技能、WORKSPACE 与相关安排/意见；以本安排为当前入口，不再等待历史冻结记录中的额外收齐确认。OPC 起点 `7c4bec625606a68cec89f6a8f332adce389929aa`；书稿 HEAD/blob 为 `003910bf2971e10702019940535c690957740431` / `394494f1f7cb078b197d562ff376f6ef8d76e9af`，配对任务分支和长期目标祖先已核对。书稿仅既存未跟踪 `yocto/debug.log`，保留、不读取、不暂存；无其他冲突。沿用未变的协议/设计/报告输入，读取当前 10 条意见及原专业核对，按整章重写后逐项回复；本轮不新增 SSH 或工程操作、不改原意见。
- 当前交付：writer 本次改写与作者回复 completed；候选稿 v0.2 draft，固定书稿提交 `22c428c3aa4257b0072a5ba66da59af2cfc2a12c` / blob `223b9b48569eb4355400f79d990e5408819a4b79`，842 行、48 个代码块，相对旧稿仅本章 336 insertions / 286 deletions。补证、针对性复核与整章批准尚未完成；T-016 整体状态不由本条改写。本人修订记录 §5 与索引已更新，旧版本/意见/通过范围保留。

| 作者回复对象 | 采纳位置及处理 | 剩余边界 |
|---|---|---|
| U-C4-01 | 采纳。开篇只说明直观目标，开发引用在 4.1.2 解释，取消引用的目的放到 4.6 | 待复核 |
| U-C4-02 | 采纳。重写开篇，范围/配套/路径/工具和结果随 4.1～4.7 的实际动作分布，不再三段集中预告 | 必要前提/限制仍可见 |
| U-C4-03 | 采纳。4.1.1 用地址、版本、校验值、已有补丁解释源码准备依据 | 待复核 |
| U-C4-04 | 采纳。整节 4.1.1 按目标→原因→查询→观察重写；先选 system-native，再看 PN/PV，目录/状态/31 项基线在 4.1.2 | 非仅换台词，待整段复核 |
| PM-C4-02 | 采纳。4.1.2 明确首次外置目录方案和已有环境分流，4.6 以引用状态和源码保留为前提 | 显式 srctree 首次写法待 C4-WV-01 补证，未关闭 |
| PM-C4-03 | 采纳。4.3.4 补文件/patch 准备、开发构建、交叉固件与模型脚本/结果；4.4 衔接三文件提交/导出 | 新连续路线及工具路径待 C4-WV-02；配套获取仍为 PM-C4-01 |
| PM-C4-04 | 采纳。4.2 对象/组装图先于接口；4.5 helper 的用途先于依赖/签名 | 技术约束保留，待复核 |
| PM-C4-05 | 采纳。4.3.3 加偏移/寄存器/字段表和分频、8N1/使能/读回解释 | 新解释待 C4-WV-03 专业核对，不扩展 IRQ/线速 |
| PM-C4-06 | 采纳。压缩实施历史和内部验收口径，4.8 按现象/原因/处理/恢复，小结收束学习所得 | 续跑、uninative、752/760 及后续门槛保留真实边界 |
| PM-C4-07 | 采纳。4.7/4.8 直接说明终端 JSON、runqemu.log、三份 GDB 日志与自动 reset×2/quit 的对应 | 原始输出保持，普通交互入口不计独立实测 |

- 补证与检查：C4-WV-01（首次显式外置源码提取及保留状态）、C4-WV-02（新开发串联/工具前提）和 C4-WV-03（UART 新解释静态专业核对）的固定输入、建议操作、未执行状态见[作者记录 §5](artifacts/work-records/t016-chapter4-writer-revision.md)。作者未运行工程或分派/唤醒成员；PM-C4-01 仍由 PM 跟踪。结构、原有代码块、六组输出原文、差异与范围自查通过；这些不能代替新步骤实测或复核，作者不代替评审者关闭意见。
- 跨日校验（2026-11-03）：11 月 2 日接收/改写并保存书稿，11 月 3 日完成治理收口；框架校验返回 0（22 个角色、37 份技能、606 处链接），差异与最终范围核对通过，10 条回复唯一。原专业意见/批准输入、旧作者记录和其他任务保留，书稿仅既存 debug.log 未跟踪；具体检查范围和脚本空行比较修正见作者记录。
- 停止与下一步：本轮 OPC 校验与普通本地提交后 writer 停止；由 PM 读取当前 commit/blob、10 条回复与补证项，再安排针对性核对。保留 `yocto/debug.log`、冻结输入和他人原意见，不自行通知、推送/合并、清理分支、推进 WORKSPACE 或启动 T-017。

### T-016 候选稿 v0.2 用户通读意见（2026-11-12）

- 受评版本为书稿 v0.2 `22c428c3aa4257b0072a5ba66da59af2cfc2a12c`，正文 blob `223b9b48569eb4355400f79d990e5408819a4b79`，文件 `yocto/task05-4-让QEMU长出tiger这块板.md`。
- **U-C4-05（§4.1.1/L19，配方说明的位置，责任人 writer）**。用户在 project-manager 会话指出，以“在本章的 Poky 中，这个配方叫”开头的一段“感觉不适合放在正文，更像是注释说明”。上一段已交代为何要找整机模拟器配方，紧接的术语释义和近名配方辨析打断了从目标到查询操作的衔接。
- PM 处理建议：在查询过渡句使用完整配方名 `qemu-system-native`。将 `native` 的含义及 `qemu-native` 与 `qemu-system-native` 的区别收为命令旁的提示。查询命令及其上下文与 U-C4-06 一并处理。

- **U-C4-06（§4.1.1/L21～34，查找配方的命令、结果说明和节尾衔接，责任人 writer）**。2026-11-12，用户指出 `bitbake -e qemu-system-native` 输出过长，建议用 `devtool find-recipe qemu-system-native` 或 `devtool search qemu-system-native`，并同步修改命令下方的说明。用户另指出节尾把目标简称为 `system-native`，应使用完整配方名 `qemu-system-native`。
- PM 处理建议：本节标题要求定位一个已知名称的配方文件，主线采用 `devtool find-recipe qemu-system-native`，简要介绍首次出现的 `devtool`。用实际返回的 `.bb` 路径说明配方在哪一层，配方文件名中的 `8.2.7` 表示什么。将原来讲解 `PN`、`PV` 赋值和赋值历史的文字替换为与新输出对应的说明。`devtool search` 可作为按关键字找配方名的旁注。参考 [Yocto Scarthgap devtool 手册](https://docs.yoctoproject.org/scarthgap/ref-manual/devtool-reference.html#search-for-available-target-recipes)。
- 同步改写下方对话及节尾。把“源码包的地址也在里面？”改成从已找到的配方及其包含文件追溯 `SRC_URI` 的提问，再衔接 4.1.2，例如“接下来用 `devtool modify` 按这份配方准备源码，再看看它已经应用了哪些补丁。”首次工具介绍移到 4.1.1 后，相应精简 4.1.2 的开头。后文核对 `S`、`B`、`EXTERNALSRC` 等展开值仍有独立用途。本条待汇总后由 writer 统一处理，替换命令及输出按 D-010 在本章锁定环境核验。

- **U-C4-07（§4.1.2/L38，删减提前说明，责任人 writer）**。2026-11-12，用户指出“workspace 的登记与源码目录是两件事：以后可以取消引用，同时把源码和 Git 历史留下。”有些多余。
- PM 处理建议：删去 4.1.2 的这句预告，开头集中说明 `devtool modify` 如何准备可编辑源码并登记临时引用。解除引用及保留外置源码和 Git 历史的说明放在 4.6.1 执行 reset 时，沿用 D-015 的保存要求。4.1.2 开头与 U-C4-06 涉及的工具介绍一并统稿。本条待汇总后由 writer 统一处理。

- **U-C4-08（§4.1.2/L40，精简练习流程预告，责任人 writer）**。用户指出“本章首次练习按以下顺序组织”这一整段读起来像说明性文字，询问能否删去。下一段已交代配套文件及加入时机，4.3.4、4.4.2、4.5 也按实际操作逐项展开。
- PM 处理建议：删去这一段流程预告，把 chapter 3 的 layer 骨架作为下一段准备同版文件的起点。保留一条贴近放置文件操作的提示，例如“先按原路径放入 patch、固件源码和测试脚本，QEMU 的 `.bbappend` 到 4.4.2 再加入，避免同一 tiger patch 被应用两次。”已有完整 layer 的读者沿用 4.1.2 分流，4.3.4 继续在 `git apply` 前核对源码是否已经包含 tiger 修改。与 U-C4-07 一并精简 4.1.2 开头，待汇总后由 writer 统一处理。

- PM 补充建议（§4.1.2/L42～44，接 U-C4-08）：用户贴出配套文件和源码目录两段供通读。把配套文件清单改为取得同版文件、按路径放入上一章 layer 骨架的操作说明；同版获取入口和固定版本由 PM-C4-01 核对后填入，项目内部进度留在任务记录。把外置目录选择简化为引导 `devtool status` 的一句话，在 `devtool modify` 前交代首次提取和已有检出的分流。首次显式外置提取及后续开发串联按 C4-WV-01/02 核验。

- **U-C4-09（第 4 章关键命令的执行结果，责任人 writer）**。2026-11-12，用户指出部分命令后没有展示执行结果。正文要让读者知道应看到哪一行、生成哪个文件，以及怎样判断可以继续。
- PM 核对位置与处理建议：4.1.1 的查找配方命令随 U-C4-06 补实际 `.bb` 路径；4.1.2 补 `devtool status` 的登记状态，以及 `devtool modify` 后配方与源码目录的对应关系；4.3.4 补 patch 检查与应用后的三文件变化、开发构建成功摘要、固件脚本生成的关键文件；4.4.1 补暂存区 `--stat` 的三文件结果和导出后的 patch 文件位置；4.6.1 补 reset 前后配方登记及外部源码引用的对照，并确认源码保留。对成功时无终端输出的命令，写清退出状态或可检查的文件变化。
- 取证与回填：已有 [QEMU 模型验证报告](artifacts/work-records/t016-qemu-model-validation.md)、[源码保存记录](artifacts/work-records/t016-qemu-source-retention-20261017.md)和 [Yocto 系统验证报告](artifacts/work-records/t016-yocto-system-validation.md)及相应日志可供核对。逐项选取与正文命令及环境匹配的真实结果，长日志摘关键行并说明观察点。首次显式外置提取及连续开发路线的输出随 C4-WV-01/02 实测补齐。已有模型矩阵 16/16、正式构建、启动和诊断结果继续作为相应步骤的依据。本条待汇总后由 writer 统一处理。

- **U-C4-10（§4.1.2/L56，精简已有配套环境的分流，责任人 writer）**。2026-11-12，用户指出“如果使用的是本书已经准备好的环境”开头的一段也像说明文字。读者在首次提取命令前只需判断已有材料是否齐全，以及从哪里接着做。
- PM 处理建议：把分流压成首次 `devtool modify` 命令前的短提示，例如“如果已有本章的配套源码和完整 layer，可以直接对照源码阅读。复验正式构建时，从 4.6 开始。”以同版配套源码和已加入正式 patch、append、machine、fixture 的完整 layer 为前提。旧目录兼容链接留在源码保存记录，重新关联 workspace 的细节留在相应操作处，保留源码和 Git 历史的要求在 4.6.1 落实。与 U-C4-07/08 的 4.1.2 精简一并处理。

- **U-C4-11（§4.1.2/L58～60，源码检查与变量说明的位置，责任人 writer）**。2026-11-12，用户指出“首次路线继续前，应核对三件事”和“后面需要查询源码和构建目录时”两段也像说明文字。两段集中预告了几个不同操作才会用到的检查。
- PM 处理建议：在 `devtool modify` 后接实际状态和目录核对，确认 `qemu-system-native` 指向选定目录，并检查源码及 Git 历史。需要查 `S`、`EXTERNALSRC` 时就在这里展示匹配的结果关键行。原 31 项 OE 补丁（29 项通用和 2 项 native）及其顺序移到 4.3.4 的 `git apply --check` 前，核对与 tiger patch 匹配的源码基线。`B` 在开发构建后第一次定位 `qemu-system-aarch64` 时解释，4.6.1 在 reset 后核对外部源码引用。与 U-C4-09 的结果回填及 C4-WV-01/02 实测一并处理。

### T-016 第 4 章文风修订草稿（2026-11-12）

- 用户在 project-manager 会话要求对照前几章风格直接修订第 4 章。以第 1～3 章定稿为体例参照，按对话引出操作、命令后就地读结果的写法处理 U-C4-05～11，正文覆盖 4.1～4.9。
- 当前草稿保存在书稿任务分支的工作区，基于 v0.2 `22c428c3aa4257b0072a5ba66da59af2cfc2a12c`，文件为 `yocto/task05-4-让QEMU长出tiger这块板.md`，按 Git 路径规则计算的工作区 blob 为 `21e40046a13ec1a46877c80c7694dc340aa664c0`。已核对九节编号、原代码和配置片段，以及从原始记录摘入的九处结果。
- 本轮为文风和呈现修订。`devtool find-recipe` 的现场输出、首次外置提取及串联路线仍需在锁定环境核验，UART 解释及配套获取条件沿用 C4-WV-03、PM-C4-01 的待办。现稿供用户继续通读。

### T-016 第 4 章配方查找和首次外置提取实测（2026-11-12）

- project-manager 按用户要求在 `tiger` 的锁定 Poky 上使用新的构建目录和外置源码目录，加载 chapter 3 的 `meta-tiger` 骨架。`devtool find-recipe` 返回原配方路径；首次 `devtool modify`、workspace 登记和 `S`/`EXTERNALSRC` 路径检查通过。新源码有 31 个配方补丁提交，锁定 tiger patch 的 `git apply --check` 通过。
- C4-WV-01 通过。独立 workspace 的 `devtool reset -n` 解除引用后，新外置目录的 Git `HEAD`、tree 和 refs 对账通过，原有持久源码及兼容链接核对通过。
- 实测关键行已回填 §4.1.1、§4.1.2 和 §4.3.4，当前书稿工作区 blob `c50faac3306949ea40f7977807bd168e715cee74`。详见[实测记录](artifacts/work-records/t016-wv01-external-source-20261112.md)和[日志摘录](artifacts/work-records/t016-wv01-external-source-20261112.log)。开发构建及固件联测的连续复跑仍由 C4-WV-02 跟踪。
- 按用户要求去掉第 4 章正文的“实测”措辞。逐一对照 67 个代码和输出块，内容一致；当前书稿工作区 blob `55e356650e8d0e24879b22958a000ab12c8b4455`。
- 按用户通读意见，§4.1.2 聚焦首次提取和源码路径检查。固件和脚本移到各自使用处，§4.2 先读模型代码，tiger patch 在 §4.3.4 应用前引入。§4.1.2 输出统一用正文示例路径，原始路径见同轮日志。当前书稿工作区 blob `95751abeff9bbcde5dced374ac2944d60efd0e66`。
- 按用户意见润色 §4.2.1 的 RAM 说明，明确板型配置与串口固件实际使用的范围。当前书稿工作区 blob `04eb8f23b6c97d3cf096a2d6ee3dc2beb1f28ef1`。
- 2026-11-13 按用户意见润色 §4.2.3 的 ROM 加载检查与固件联测说明。当前书稿工作区 blob `89f6cd39d58bd3fa980e55235b9366967dd527f9`。
- 2026-11-13 按用户意见补齐 §4.2.3 的 CPU 创建代码，取自锁定工程 `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8` 中的 tiger patch（SHA-256 `5437db1b7a95d656840d3ef0e590b84c889a891aed378b0813e1d4b989b94797`）。按语句整理本章示例的折行，核对了命令参数、配置项和链接脚本内容。当前书稿工作区 blob `535781efe3612dc15276a553d8b8486224c82787`。

### T-016 工程 patch 排版与第 4 章同步（2026-11-13）

- 按用户要求，合并 `hw/arm/tiger.c` 中 ROM 加载和 CPU 初始化的 7 条折行语句。工程成果在 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-016-chapter4-revision`，从 `4dd7dfda8f2af2d59bdcfe6585418cf43eaa73e8` 快进到 `d99bbeb4264ce49b64cf1f10fac8002c4bc677c0`。唯一变更为 `recipes-devtools/qemu/files/0001-arm-add-minimal-tiger-machine.patch`，SHA-256 `3a8e54c53f71ba908ad3df72dc9730eda96fef1ceb13a66d553e834314e99ffa`。持久 QEMU 源码追加 `56cca1395ef631f2b8300f708e9aaa56555429ef`，原提交及其他 refs 保留。
- 在 Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40` 已应用 31 项配方补丁的 QEMU 源码 `2352b8748797a8a05332acd40af326138be6014b` 上，`git apply --check --index --whitespace=error-all` 和实际应用均通过，应用后的 tree 与持久源码一致。C 语句和字符串内容对账通过。以现有锁定构建的编译参数加 `-g0` 复编修改前后的 `tiger.c`，两个目标文件 SHA-256 均为 `bc9762182c1a9462974627e4591ce95dba04b41f1840c32755c0c9141a63225f`。
- 两次编译均出现原有 `error_report` 隐式声明告警。`checkpatch.pl` 对按要求保留的长行报告 2 项行长错误和 5 项警告。原始应用、编译、行长检查和安装结果保存在 `tiger:/home/oops/workspace/t016-patch-format-20261113.JD4Cyf/` 的 `result.log`、`compile.log`、`checkpatch.log`、`installed.log` 和 `tiger-format.diff`。
- 书稿 §4.2.3 重组 CPU 初始化和复位说明，§4.2.4 按代码顺序说明 PL011 的连接、地址映射与复位回调，§4.4.1 同步新 patch 的提交统计。核对两节的 C 示例与工程源码。当前书稿工作区 blob `513ada6366f0cef3ffe0828738cbd1375fbdc0c5`。
- 2026-11-13 按用户意见，在 §4.2.3 对照代码解释八个 CPU 属性，并用二进制说明 `CurrentEL` 的 EL3 编码。§4.2.4 明确 CPU 的 `cntfrq` 与 PL011 的 `uartclk` 分别使用同一个 24 MHz 常量。当前书稿工作区 blob `52cffac397822cbca992f4d2723b0a9d54f68464`。
- 2026-11-13 按用户意见，§4.2.4 参照 §4.2.3 增补 PL011 配置和五个 `bootinfo` 字段的对照表。两段 C 示例逐字核对。当前书稿工作区 blob `9bac4cce7ee783a29d224629247fe0a1e40a6465`。
- 2026-11-13 补充 §4.2.3 的 RVBAR 全称和复位时设置 `PC` 的说明，已对照锁定的 QEMU 复位代码。当前书稿工作区 blob `e9c4887ea6fe68aff4b0cfa9b298c523e22c3378`。[Arm Cortex-A53 技术参考手册 §4.3.75](https://documentation-service.arm.com/static/6040c321ee937942ba301626)
- 2026-11-13 按用户要求，将 RVBAR 全称、`RVBAR_EL3` 与复位取指说明整理成 §4.2.3 末尾的提示框。当前书稿工作区 blob `7115af1b61d3d05ec16aa1ef76fdb7d514c322f7`。
- 2026-11-13 用户确认“4.2节审核完成”。审核范围为《让 QEMU 组装最小 tiger》§4.2.1～§4.2.4。对应 `D:/book-yocto` 的 `feature/t-016-chapter4-revision` 工作稿 `yocto/task05-4-让QEMU长出tiger这块板.md`，blob `9bac4cce7ee783a29d224629247fe0a1e40a6465`。
- 2026-11-13 按用户要求参照已审核的 §4.2 改写 §4.3～§4.9。固件、配方和构建配置在示例后就地对照，启动和排障按输出及日志说明，背景和复跑说明放在相应小节末尾。核对 §4.3 之前正文及 68 个原有代码、图和输出块逐字一致。当前书稿工作区 blob `c93eb8298a2c06e7b437fdb064f786ea82003264`，供继续通读。
- 2026-11-13 按用户要求给 §4.3.1 链接脚本示例加行尾注释，统一从第 52 列开始，并删除脚本下的重复说明表。逐行核对脚本语句，图 4-2 保留。当前书稿工作区 blob `2ed1d3021ad89e8ad3e0006126ed65d47c50f81f`。
- 2026-11-13 按用户要求给 §4.3.2 的 `start.S` 示例补充第 52 列对齐的行尾注释，去掉重复指令表和循环说明。逐行核对汇编指令与标签，当前书稿工作区 blob `e7006d590339109a81fb820846238b80af3b3772`。
- 2026-11-14 按用户要求对齐 §4.3.1 图 4-2 的 ROM/RAM 边框，复制箭头指向 RAM 中的 data。按用户澄清，框内统一使用 ASCII，逐行核对每条竖线与边角在同一列。当前书稿工作区 blob `ab21fc6fe96c1ee6a163689531dc97229fba56a4`。
- 2026-11-14 用户指出 §4.3.1 中的 `build-minboot.py` 尚不清楚用途，该条审核待定，待读到 §4.3.4 的固件编译步骤后再确认。
- 2026-11-14 按用户要求合并实际工程 `recipes-test/tiger-minboot/files/tiger-minboot.ld` 的 `.data` 与 `.bss` 两处折行。变更保存在 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-016-chapter4-revision` 工作区，基于 `d99bbeb4264ce49b64cf1f10fac8002c4bc677c0`，文件 blob `279daca47b6ae5721aa98fb7b2b58456170e77bd`。该工作区仅此文件有变动。
- 使用锁定环境的 AArch64 GCC 13.4.0 / GNU ld 2.42，在同一组 `start.o` 和 `main.o` 上分别用排版前后的脚本链接。两个 ELF 的入口均为 `0x0`，ELF 及 `objcopy` 生成的 raw 逐字节相同。验证日志在 `tiger:/home/oops/workspace/t016-ld-format-20261114.1wx3vc/verification-relink.log`。此比较固定了 `TIGER_BUILD_ID`，完整生成脚本会把链接脚本内容纳入来源标识。
- 2026-11-14 按用户要求统一固件 C 入口为 `int main(void)`，`start.S` 改用 `bl main`，CPU 复位入口和 ELF 入口仍为地址 `0` 的 `_start`。模型和集成测试均优先从 manifest 读取 `main`，保留已生成固件的旧符号兼容。工程变更位于 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-016-chapter4-revision` 工作区，基于 `d99bbeb4264ce49b64cf1f10fac8002c4bc677c0`。
- 在 `tiger:/home/oops/workspace/t016-firmware-main-20261114.VROaUD/` 用锁定交叉工具分别生成独立固件和配方生成器固件，运行模型测试及真实 `runqemu`。新固件模型检查 16/16，冷启动和两次复位均断在 `main=0xc0`。用旧固件复跑两套脚本也均返回 `0`。验证复用了锁定的 QEMU 工具，正式启动使用隔离目录的新固件和同版配置，未重新执行完整 BitBake 构建。
- §4.3.4 调整为在开发源码中加入板型改动、`devtool build`、固件联测，随后在 §4.4 导出并通过 `.bbappend` 接回正式配方。锁定版 `devtool --help` 已核对。§4.7.3 使用此次运行的新 `main` 断点及串口输出。
- 按用户要求把 §4.5.2 和工程配方 `recipes-test/tiger-minboot/tiger-minboot_0.1.bb` 的 `SRC_URI` 改为每个文件单独一行。独立构建目录中两次 `bitbake -e tiger-minboot` 对照确认五个条目的内容和顺序一致。工程配方工作区 blob `c5a7a11d2deb7270842279fee6a2c913da098a42`，当前书稿工作区 blob `b7d46ab69a817d1cf060088b94be698316a2e7c6`。
- 2026-11-15 按用户意见修正 §4.3.2 书稿中 `.bss` 清零循环的折行注释和 `b 3.b` 笔误，对齐第 52 列。当前书稿工作区 blob `9620c6a098870fed0d140feedde45ba224b29fa8`。
- 2026-11-15 按用户要求在 §4.3.2 依源码顺序分七段解释完整的 `main.c`，§4.3.3 保留 UART 寄存器和分频说明。七段拼接后与 `tiger:/home/oops/workspace/meta-tiger` 当前工作区的 `recipes-test/tiger-minboot/files/main.c`（blob `c3876c112a612d2fb74e08d80a732ff582519859`）逐字节一致。当前书稿工作区 blob `d7f734f16b177a4b2a2d61d64760fcbf556ce95e`。
- 2026-11-15 按用户纠正，完整 `main.c` 的七段代码及解释放在 §4.3.3，UART 寄存器表接在 PL011 配置代码后。核对 §4.3.2 的汇编和全部代码块逐字一致。按用户意见微调 §4.3.3 的开头，删去 PL011 配置后的角色对话。当前书稿工作区 blob `88b71481fc88073751037e3b84eb5aefa67dc6dd`。
- 2026-11-15 按用户要求将 §4.3.3 和 tiger 工程 `main.c` 的成功标记 `puts` 调用合并为一行。使用同一个 `TIGER_BUILD_ID` 交叉编译，改前改后的目标文件逐字节相同。七段书稿代码拼接后与工程 `main.c` 的 blob `1a1a32db13581a3074932ea3e998f02329c18bb4` 一致。当前书稿工作区 blob `5c119574301feb04e5346a4a1f01dbe82dcfc5ae`。
- 2026-11-15 按用户要求将 §4.3.4 的配方查询改为筛选 `B=`，示例输出已与已有配方展开日志核对。当前书稿工作区 blob `75fa6af48b7494d138f6a453584f9bcb17cbea83`。
- 2026-11-15 按用户要求新增 `recipes-test/tiger-minboot/files/Makefile`，由 GCC 和 objcopy 构建独立固件，现有 Python 辅助脚本提供编译选项并生成联测清单，原 CLI 仍可运行。工程 Makefile blob `4ef282bc5002d76dca101d1a3e8d8538864d2b94`。独立目录 `tiger:/home/oops/workspace/t016-make-minboot.PTC7tb/` 的 `make.log`、`legacy.log` 和 `model/results.json` 记录构建及联测。相同输入下两种命令生成的裸镜像逐字节一致，构建标识和符号相同，模型检查 16/16。§4.3.4 改用 make，§4.3.1 的产物说明同步。当前书稿工作区 blob `1c98d0c61ee27a48b9377698b0c1096e5957496d`。
- 2026-11-15 按用户要求删除工程中的 `tests/model/build-minboot.py`。§4.3.4 的 Makefile 用 Bash、`sha256sum`、GCC 和交叉 binutils 生成固件，`awk` 写出仅含构建标识和全局符号地址的联测清单。工程 Makefile blob `a6e01a75d2b337f16071cee307dbdde20350d6c0`。在 `tiger:/home/oops/workspace/t016-make-shell.UGGdkF/` 屏蔽 Python 后验证构建，两次构建的固件与旧版裸镜像逐字节一致，构建标识和全局符号一致。用现有模型脚本验证 16/16。同步工程说明和书稿，当前书稿工作区 blob `8e67022fc1c5f32c4fb9a42433ec009e3fe0e4cd`。
- 2026-11-15 按用户要求简化 `tiger-minboot`，移除 `TIGER_BUILD_ID`、固件和联测的指纹与哈希清单，删除配方的 `build-fixture.py`。独立构建和 BitBake 配方共用 Makefile，生成 ELF、map 和裸镜像。BitBake 另外部署启动配置。联测直接读 ELF 符号，按字节比较 ROM 内容。BitBake 的 MIT 许可证校验继续使用 `LIC_FILES_CHKSUM`。书稿 §4.3～§4.8 同步，`main.c` 和 Makefile 示例与工程逐字节一致。工程 blob 为 Makefile `23134f1828916b8fcd8d8e77927f24612e62a7c1`、`main.c` `b3a44545fd77ec294779bfcfd00d5e3a3e485142`、配方 `670feb780f458c596d9e374b307a21db3d7aacfa`。在 `tiger:/home/oops/workspace/t016-minboot-simple.1xX3uq/` 验证独立 make 和正式 `bitbake tiger-minboot`，构建产物各为 3 个和 4 个文件。BitBake 983 项任务成功，3 条警告来自 sstate 镜像使用本地 hash equivalence 服务、uninative 安装返回 127 及其提示。独立和正式固件的模型检查均为 16/16，正式 runqemu 冷启动及两次复位通过，部署异常检查 3/3，恢复启动通过。当前书稿工作区 blob `68d4a9fb09ec0c34d6919ebae4b0d8ec56f514c4`。
- 2026-11-15 按用户要求将 `main.c` 简化为 PL011 配置、轮询发送和串口问候语，移除启动状态自检、ROM 写探测和测试变量。由原有 `start.S` 在 `main` 返回后等待事件。书稿 §4.3.3 的三段 C 示例与工程 `main.c` blob `cf302b124782ccf777038050f3b2146e474f01ce` 逐字节一致。同步 4.7 的启动和复位说明以及配套脚本，宿主继续核对入口、栈、UART 配置、ROM 镜像与复位行为。验证记录位于 `tiger:/home/oops/workspace/t016-minboot-uart.b88qmv/`。独立 make 和 BitBake 构建成功，模型检查 16/16，正式 runqemu 冷启动及两次复位均打印 `TIGER-CH4: Hello from UART0!`，部署异常 3/3。当前书稿工作区 blob `6280dc9fa97605f71fc95a7975ab45b13f27af86`。
- 2026-11-15 按用户确认的读者路线重排第 4 章。读者使用同版完整 `meta-tiger`，在 §4.3.4 通过 BitBake 部署和 runqemu 首次启动，在 §4.3.5 修改问候语并复验。§4.6 在只启用 Poky 的独立构建目录练习 devtool 提取、应用已有补丁、构建和导出。§4.7～§4.8 回到主实验构建目录。源码示例与工程一致。通过 `tiger:/home/oops/workspace/t016-reader-flow.TO6elk/` 的隔离副本验证主实验原串口输出、修改输出、恢复输出和两次复位。共享 sstate 命中部署缓存时实测须补齐 helper sysroot，已把可用命令写入 §4.3.4。进阶实验完成外置提取、补丁检查和应用、devtool 构建、UART 输出、独立导出及解除引用。公开配套工程的固定版本和获取方式继续归 PM-C4-01。当前书稿工作区 blob `339199ee4ff2ffbc0370a3cfdc2a264517a344b4`。
- 2026-11-15 按用户意见将章首的实验路线说明移入提示框。当前书稿工作区 blob `fb8c25e2a217e161313614376ac3a24e2c7c849b`。
- 2026-11-15 按用户意见将本章实验入口改为同一 `meta-tiger` 仓库的 `chapter4` 标签，主实验沿用读者已有的构建目录。核对 tiger 上的 feature 工作区尚有配套改动待提交，当前本地标签列表无 `chapter4`。标签待对应配套提交固定后创建和发布，继续登记在 PM-C4-01。当前书稿工作区 blob `a3f237dd7ae2f5ac696979966d4b842e910a6a6d`。
- 2026-11-15 按用户意见移除书稿中的 `workspace` 和 `tiger_build_dir` 变量，相关命令直接使用教材环境的绝对路径。当前书稿工作区 blob `77d2f2c77d779af14313c4e6129567bd51ca77a8`。
- 2026-11-15 按用户意见给 §4.1.2 文件清单的四条说明加上 `#` 并纵向对齐。当前书稿工作区 blob `1b6e1f757bdc5c228a832ba24b0d8411acc49b85`。
- 2026-11-15 按用户意见为 §4.3.1 的固件清单添加对齐的 `#` 注释，并在 §4.3.2 说明 CPU 从 ROM 地址 0 执行启动汇编 `_start`，再由 `bl main` 调用 `main`。同步固件清单和后续引用的说法。当前书稿工作区 blob `b41c4ffa60e210d13b6d206ad728c1dfaf77a2af`。
- 2026-11-15 按用户意见统一第 4 章的代码块首尾空行。核对 57 个代码块，清理其中 2 处代码块的边缘空行。当前书稿工作区 blob `5a826c1c3741db6e3b23a4f8e9beef85d93f8963`。
- 2026-11-15 核对用户构建错误与 tiger 上的 cooker 日志，确认原构建目录 `/home/oops/workspace/build` 的 `conf/local.conf` 选择 `qemuarm64`，而 `tiger-minboot` 仅兼容 `tiger`。在书稿 §4.3.4 补上明确的文件路径，以及构建前用 `bitbake-getvar --value MACHINE` 检查的步骤和预期输出。独立 tiger 构建目录已验证查询输出。当前书稿工作区 blob `393b07ce126b8dd77fd3f269a8284a93e0e0470e`。
- 2026-11-15 按用户意见重写 §4.5，只保留裸固件配方调用 Makefile、生成启动配置、部署产物和 runqemu 加载 BIOS 的流程。MACHINE 的详细讲解归第 5 章。更新第 5～8、10、13 章指向旧 §4.6 的引用，核对配方节选和启动配置示例。当前第 4 章书稿工作区 blob `16d3d5330c2e46db8bc594dce0e7e2f2c1b54898`，第 5 章 blob `0d30ae615a326f91d72c591ff21abe6236de6c70`。
- 2026-11-15 按用户意见润色 §4.2.3 的启动验证过渡句，指向 §4.3.4 的串口问候语。当前书稿工作区 blob `d097fef0df031e20d034b51cabc64c326f75f719`。
- 2026-11-15 按用户意见删去 §4.2.3 的 `CurrentEL` 位域说明，与 §4.3.3 的串口固件示例一致。当前书稿工作区 blob `8ef19cc00b69ef243d6fc100caf44b3370ecc457`。
- 2026-11-15 按用户意见整理第 4 章，删去 §4.3.2 串口固件跳过数据初始化循环的说明及独立 MMU 和编译选项提示，删去 §4.3.4 重复登记 layer 的步骤。精简内存、复位状态、构建和诊断的旁注。核对保留的 57 个代码块与改前一致。当前书稿工作区 blob `7f21d1c299f595b0742764d435363219de8ab04d`。
- 2026-11-15 按用户意见将第 4 章四处目录清单统一为 `tree` 风格，保留文件说明并对齐行尾 `#` 注释。当前书稿工作区 blob `c18e48c7b9e4301cd921111fdea4a56da685f3ef`。
- 2026-11-15 按用户要求复核书稿围栏前后空行。补齐第 7、8 章共 7 处缺少的围栏前空行，核对 `yocto/` 全部 766 个代码块围栏外各留一行、围栏内首尾紧贴内容。第 7 章当前工作区 blob `68d95511d546abec915530e66c81c68bd00de34c`，第 8 章 `07d6b2b811bb4efd90ca01513de742c8e7275dc8`。
- 2026-11-15 按用户意见将 §4.4.3 的命令改为 `bitbake-layers show-appends qemu-system-native`。在 tiger 独立构建目录验证仅列出该配方和对应的追加文件。逐行复核 §4.3.4 Makefile 代码块，围栏前后各一行空白，首末内容紧贴围栏。当前第 4 章书稿工作区 blob `f5c1bd024d11cbfab78bf8423183a5cd265f2061`。
- 2026-11-17 按用户意见补写 `tiger-minboot_0.1.bb` 的首次介绍。在 §4.3.1 显示配方和 `files/` 的目录关系，在 §4.3.4 说明构建命令使用配方名，§4.5.1 明确用配方文件名回指已有代码说明。此轮以书稿工作区 blob `1487eb53161f071640e238584e4a44edb5931e02` 为起点，更新后 blob `4b8238a0d50e9264b6bfc4abf91566fc747763c9`。
- 2026-11-17 按用户要求参考 `core-image-minimal.bb`，新增 `recipes-test/images/tiger-minboot-image.bb`，依赖固件部署并复用 `qemuboot.bbclass` 生成 `tiger-minboot-image-tiger.qemuboot.conf`。联测取配置的 `qb_default_bios` 定位固件和 ELF，兼容两种配置。新配方 blob `08cfc09cf3edf5c1a824f8d91260ecad6a7927bf`，联测脚本 blob `09332f54d5f8979e68e3aadb73952b85a519d7e5`。验证记录位于 `tiger:/home/oops/workspace/t016-qemuboot-image.OPtkof/`。构建 742 项任务成功，两种配置的冷启动和两次复位通过，新配置部署诊断 3/3。§4.5.3 补上构建与启动命令，书稿工作区 blob `7b714de1f9d81f461d8d3c529763ac0d6b61f155`。
- 2026-11-17 按用户要求清理两处旧测试的生成目录。删除 `tiger:/home/oops/workspace/t016-minboot-simple.1xX3uq/yocto/tmp/work/x86_64-linux/qemu-system-native/8.2.7/build` 和 `tiger:/home/oops/workspace/t016-reader-flow.TO6elk/build-tiger-dev/tmp/work/x86_64-linux/qemu-system-native/8.2.7/qemu-8.2.7`，清理前合计占用 2649452544 字节。删除前核对绝对路径、构建标记及进程使用情况，删除后核对任务引用的原始日志、状态及补丁仍可读取。
- 2026-11-17 按用户意见从 `tiger-minboot_0.1.bb` 删除 `do_generate_qemuboot` 及启动配置的部署行。镜像配方移到与 Poky 一致的 `recipes-core/images/tiger-minboot-image.bb`，继续由标准 `do_write_qemuboot_conf` 生成 `tiger-minboot-image-tiger.qemuboot.conf`。固件配方 blob `04c944e2450e8e62d22fcd851d9e6507f153dde5`，镜像配方 blob `08cfc09cf3edf5c1a824f8d91260ecad6a7927bf`，集成说明 blob `6a1a1ff202166a3c5296bc41564881dd9fd9df5b`。复查第 4 章的命令、文件名、任务图和节号，§4.6 与 §4.7 继续使用 `tests/integration/` 脚本。隔离验证位于 `tiger:/home/oops/workspace/t016-qemuboot-standard.pFxguO/`。单独构建固件 777 项任务通过，确认只部署三种固件文件。镜像构建 741 项任务通过，确认标准配置生成、冷启动、两次复位、部署诊断 3/3 和问候语修改及恢复。配方移动后再通过 741 项增量构建与串口启动。当前第 4 章书稿工作区 blob `17c9d4160893d1d12221302ceb4d18c5b8f00c9d`。
- 2026-11-15 按用户意见移除第 4 章原 §4.6 的 devtool 进阶实验，完整工作流引向第 15 章。启动复位、排障与小结依次调整为 §4.6、§4.7、§4.8，更新本章引用及第 15 章废止的补丁排障回指。第 4 章工作区 blob `1487eb53161f071640e238584e4a44edb5931e02`，第 15 章 `b58d571e04cbb77bfe273aeeae6d19f130c34bef`。
- 2026-11-19 按用户意见删除章首完整提示框，实验入口由 §4.1 的标签切换与环境命令说明。以当前工作区 blob `17c9d4160893d1d12221302ceb4d18c5b8f00c9d` 为起点，更新后第 4 章 blob `8656d9a83ca6864bffdf1c2ee2f5fcc395aadec7`。
- 2026-11-19 按用户意见删去 §4.2.3 中预告 §4.3.4 串口输出及 §4.7.1 参数排障的两句话。当前第 4 章工作区 blob `a337b1e7b09e23cceab21e2a256e0ab6e1dfc210`。
- 2026-11-19 按用户意见删去 §4.2.4 中预告 §4.6.4 复位日志检查的句子。当前第 4 章工作区 blob `468a18985430a09fcd17d83ddba596ba7ec6f8e2`。
- 2026-11-19 按用户要求判断 §4.3.5 的必要性。§4.3.4 已完成固件构建及 UART 输出，改问候语与恢复原文对本章新增教学价值有限，因此删除 §4.3.5 并同步小结。当前第 4 章工作区 blob `f27d7653db4458e9472fd8b9917981661073f5c4`。
- 2026-11-19 按用户意见扩充 §4.4.2 的提示，介绍 `.bbappend` 的作用及其与 `.bb` 的配方名和版本号对应关系，依据 Yocto 5.0 文档 §3.5 核对。当前第 4 章工作区 blob `e84c1698d1080fe645d97cc1de4345533fec713e`。
- 2026-11-19 按用户意见和本章单一机型范围，去掉固件前缀 TIGER_ASSET 的 MACHINE 后缀，同步 tiger.conf 的 QB_DEFAULT_BIOS 和书稿中的部署清单、配方及启动配置示例。固件配方 blob `a0e156dbb6fa2b146b7212381c71c2bba8bf34f3`，machine 配置 blob `680767d23099a8fd815a28252fda63fdd98c65ad`。隔离验证位于 `tiger:/home/oops/workspace/t016-minboot-name.NRmGZ8/`，镜像构建 741 项任务成功，确认部署三种简化文件名的固件、启动配置的 BIOS 名称正确，冷启动及两次复位通过，部署异常 3/3。
- 2026-11-19 按用户意见扩充 §4.5.2，结合锁定 Poky 的 qemuboot.bbclass 源码说明 do_write_qemuboot_conf 读取的参数、INI 输出及其临时位置，并解释生成配置、部署和 do_build 的依赖顺序。配方示例补齐 IMGDEPLOYDIR 和实际 do_deploy。当前第 4 章书稿工作区 blob `8e4605cfe128d4a2660cf09f8102417537ea2980`。
- 2026-11-20 按用户意见将镜像配方的 IMAGE_NAME 简化为 PN，对应配置为 `tiger-minboot-image.qemuboot.conf`，同步书稿及集成说明。镜像配方 blob `bb7fb8bdead45d426e65232ab46cac8bfb4ee41c`，集成说明 blob `b26f4ff681807f451b3cb686b21cc253da13c31c`。隔离镜像构建 741 项任务通过，配置的 BIOS 文件名与部署固件一致，冷启动和两次复位通过，部署异常 3/3。
- 2026-11-20 按用户连续意见在 §4.5.2 标明 QB_* 来自 `meta-tiger/conf/machine/tiger.conf`，将第 4 章相关代码解释调整到对应代码块之后，保留文件位置及操作前提。删去 §4.5.3 末尾对 §4.6.2 和第 5 章的预告。核对 46 个代码块的内容、shell 语法、围栏间距及节号引用。当前第 4 章工作区 blob `da7b92f5f260b390abf17f1f19a654652bc17e23`。
- 2026-11-20 按用户连续意见恢复固件及启动配置中的 MACHINE 后缀，将两个配方和相关目录、链接脚本及构建产物统一为 minboot 命名，同步第 4 章。隔离验证位于 `tiger:/home/oops/workspace/build/minboot-rename.f74PPW/`，741 项构建任务、16 项模型检查、冷启动和两次复位及 3 项部署异常检查通过。核对现场工程的新配方、依赖、Makefile 和启动配置命名均与验证副本一致，保留现场描述文字和测试目录删除的现有改动。
- 2026-11-20 按用户意见删除本章“踩坑实录”，小结调整为 §4.7。后续统稿待评估事项：其他章节是否统一去掉“踩坑实录”栏目。本项先登记，待后续各章通读时统一判断。核对时第 4 章工作区 blob `f85d36fa6ab6794eb69d3087b689ad46d25543d4`。
- 2026-11-20 按用户意见合并 §4.1.1 的配方路径和版本说明。当前第 4 章工作区 blob `ee462c0483d037a4b56aa0c0535c355fa0df63fa`。
- 2026-11-20 按用户意见将 §4.6.1 的 runqemu 命令改为与 §4.3.4 相同的直接路径写法，保留暂停 CPU 所需的 qemuparams=-S。当前第 4 章工作区 blob `a70db95532898ed96a66fef20b11ff39d2a2fdcf`。
- 2026-11-20 按用户意见删去 §4.6.3 末尾重复的串口与监控器切换说明。当前第 4 章工作区 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`。

- 2026-11-20 按用户明确要求清理 `tiger:/home/oops/workspace` 的 T-015/T-016 测试目录，共 17 处，包含补查发现的 `t016-image-name.m9hnwe`。先归档并逐文件核验日志、配置、脚本、补丁和结果，随后删除目标，磁盘可用空间增加 33,560,137,728 字节，约 31.3 GiB。归档位于 `tiger:/home/oops/workspace/archives/book-yocto/cleanup-20261119/evidence.tar.gz`，共 1,742 个文件及链接，8,640,943 字节。正常构建、工程和 D-015 持久源码的内容及引用已核对，仅同步调整集成 README 的旧实验路径说明。历史任务所记的已删除实验路径通过[清理记录和归档位置](artifacts/work-records/server-workspace-cleanup-20261120.md)追溯。

- 2026-11-20 按用户进一步清理要求核对并删除 `tiger:/home/oops/workspace/build/t016-qemu`，释放 20,156,416 字节，约 19.2 MiB。删除前完整归档全部 279 个文件至同一归档目录的 `t016-qemu-evidence.tar.gz`，逐文件校验通过。模型测试 README 的三处示例路径同步改为 `build/model-tests/`，其余受保护内容核对一致。详见[补充清理记录](artifacts/work-records/server-workspace-cleanup-20261120.md)。

- 2026-11-20 按用户要求完整归档并删除 `meta-tiger/tests`，第 4 章目录树移除该目录，4.6 改为通过 runqemu 与 QEMU 监控器手工观察启动、UART 状态和两次复位。按用户明确选择，将工程目录、固件及镜像配方、链接脚本和产物统一为书稿现有的 minboot 命名。`bitbake minboot-image` 的 740 项任务成功，新配置的冷启动和两次复位通过，出现三条问候语并正常退出。书稿工作区 blob `f85d36fa6ab6794eb69d3087b689ad46d25543d4`，八个 shell 块本地语法、49 个代码块间距及工程 Makefile 对照通过。归档、精确文件版本和原始输出见[清理与命名同步记录](artifacts/work-records/server-workspace-cleanup-20261120.md)。

### 第 4 章正文定稿确认（2026-11-20）

- 用户明确“我校验完成了，感觉这一章的内容可以了”，据此记录 [D-016](DECISIONS.md)。获确认正文为书稿工作区 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`，路径 `yocto/task05-4-让QEMU长出tiger这块板.md`，基于 feature HEAD `22c428c3aa4257b0072a5ba66da59af2cfc2a12c`。
- 配套工程沿用当前 minboot 命名和 QEMU 监控器操作，`tests/` 已归档移除。当前配方及 machine 的精确摘要、740 项构建成功和冷启动/两次复位原始证据见 [D-016](DECISIONS.md) 及其引用。
- 本次完成批准记录及状态回写，正文保持用户确认的内容。T-016 余项为工程与书稿版本固化、合并、配套标签发布及 WORKSPACE 最终 revision 回写。

### 人工校审经验整理（2026-11-20）

- 用户要求记录本轮改动点和写作风格，方便后续章节修订；已整理[第 4 章人工校审与写作参考](artifacts/work-records/t016-chapter4-manual-review-style.md)，并从 PROJECT、成果索引和工作记录索引引用。
- 记录通用的语言、代码排版、命令输出及实验组织偏好，并保留 minboot 简化、MACHINE 后缀和章节拆分等具体取舍的适用范围。其他章节是否去掉“踩坑实录”继续列为逐章通读时的待评估事项。
- 本次仅保存经验与引用，第 4 章正文保持 D-016 获确认版本。

### 本轮仓库远程同步（2026-11-20）

- 用户明确要求“将所有仓库的代码同步到远程”，本轮同步范围为 OPC 项目仓库、book-yocto 书稿仓库与 tiger 上的 meta-tiger 工程仓库，推送各自当前的 T-016 开发分支。
- 书稿正文固化提交为 `4e101658e25204255be6bac5424eac9e9ac41eff`，随后将七份章节的引用及围栏修正保存为 `f6b45b536158570813442841bcff27da052d1c93`。远程 `origin/feature/t-016-chapter4-revision` 已核对与该头一致，正文 blob 仍为 D-016 获确认值。
- meta-tiger 的 minboot 简化、标准 qemuboot 部署和 tests 移除固化为 `3a775412328b2e046ac327c5af161978d6f8e25a`。远程 `github/feature/t-016-chapter4-revision` 已核对与该头一致，工作树干净。
- OPC 同期保存定稿、人工校审参考、验证和清理记录，推送 `origin/feature/book-yocto/t-016-chapter4-revision`。书稿原有 `yocto/debug.log` 留作本地调试文件，持久学习源码按 D-015 保存。
- 发布收尾继续由本任务跟踪，包括目标分支合并、chapter4 配套标签及 WORKSPACE 最终 revision 回写。

### meta-tiger 功能提交整理与 main 合入（2026-11-20）

- 授权：用户在超级管理员会话明确要求将 `0e73cd7` 至 `3a77541` 的提交按功能压缩后提交到 `main`，commit message 只保留一行。本轮只整理工程历史及记录实际 Git 结果，书稿合并、章节配套标签和 T-016 整体收尾继续按各自条件处理。
- 来源与目标：原范围包含 10 个提交，父基线为 `0e3da48b34ef772532535a730a21878cc30ccf67`。仓库原先只有 `master`，依用户指定从该基线建立 `main`，以 `--ff-only` 合入下列 3 个普通功能提交，并普通推送到 GitHub；无新增 merge commit，合入时原 `master` 和开发分支均未改写，后续分支清理见下文。
  - `5b7d06f61ecd1a13d71f5cefbb240c88bb7498a9`：`feat(T-016): add the minimal tiger machine to native QEMU`，包含 QEMU tiger 模型 patch 与 native QEMU 配方接入。
  - `9e7d44ec696eb40e1f8501bd0b28c2cc42320981`：`feat(T-016): add minboot firmware sources and deployment recipe`，包含固件源、链接脚本、Makefile、许可和构建部署配方。
  - `79d9696c1d37fcbf65724eb05a253b3168d2eab7`：`feat(T-016): configure tiger and the minboot boot image`，包含 tiger 机器配置和 qemuboot 启动镜像配方。
- 验证：逐笔核对功能文件边界和提交说明，三条 message 均仅一行；最终 Git tree `4d41c859b9ba3c167fdb4f0ab51e7291d04ff929` 与原开发头 `3a775412328b2e046ac327c5af161978d6f8e25a` 完全一致，文件内容及模式未变。7 份固件、配方、机器配置 blob 与[既有工程和构建回执](artifacts/work-records/remove-tests-minboot-result.json)一致，MIT checksum、QEMU patch 解析和新旧树差异检查通过。沿用已记录的 740 项构建成功及冷启动/两次复位证据，本轮未重跑 BitBake、模型或服务器运行测试。
- 恢复与引用：原开发历史的 10 个提交由本机工程副本的 `.git/history-backups/20261120-t016/before-consolidation.bundle`、提交分组清单和 `refs/archive/t016/20261120-before-consolidation` 保留。WORKSPACE 仅将工程目标分支和 revision 更新为上述 `main` 最终提交，`host: tiger`、`checkout: /home/oops/workspace/meta-tiger`、书稿配置与历史批准/交付 SHA 保持原义。
- 分支清理：用户随后提出“feature/t-016-chapter4-revision和master分支都可以删除吧”。已核对 GitHub 默认分支为 `main`、`master` 为其祖先、原开发分支文件树与 `main` 相同及恢复点完整，随后使用 `git branch -d` 和带旧 SHA 保护的远端原子删除清理这两个工程分支；`origin/HEAD` 已对齐 `origin/main`。main 最终提交和工作树内容保持不变，书稿与 OPC 的开发分支、服务器 checkout 均未删除或切换；T-016 其余收尾事项继续跟踪。

### book-yocto 功能提交整理、工程引用与 main 合入（2026-11-20）

- 授权：用户在超级管理员会话要求将书稿 `003910b` 至 `f6b45b5` 按功能压缩后提交到 `main`，commit message 只保留一行，并更新对 meta-tiger 提交的引用。本轮由框架超级管理员记录 Git 收尾事实，章节批准仍以 D-016 的实际确认及正文摘要为准。
- 来源与结果：原范围共 4 个提交，合入前 main 为 `9c74596591728c0f2d614e357059034551a42dca`；整理为以下两个普通功能提交，以 `--ff-only` 合入并普通推送 `main@619c4efcd57a08818572f360b61b97abe2462ed0`，无新增 merge commit，原开发分支未改写。
  - `3ebfb8073cc3dce555f6aff5a45328d52b9d0936`：`docs(T-016): finalize the verified chapter 4 tiger boot walkthrough`，固化已批准的第 4 章定稿。
  - `619c4efcd57a08818572f360b61b97abe2462ed0`：`docs(T-016): align chapter and meta-tiger revision references`，整理原有七章引用修正，并在第 3 章补注当前配套工程 `main@79d9696c1d37fcbf65724eb05a253b3168d2eab7`。
- 工程引用：全文扫描未发现被压缩的 10 个 meta-tiger 提交引用。第 3 章构建输出中的 `main:586f0d7b507e782ca54e8e3ef0685c4a14333c98` 和原说明按当时实测记录保留，仅补充其与当前配套工程主线的区别；未改写原始输出、上游 SRCREV 或历史评审/批准 SHA。
- 验证：两个 commit message 均仅一行；第 4 章 blob 仍为 D-016 的 `b1311b25af54c4b0f03b5bdada1b193de67b487e`。除第 3 章新增两行工程版本说明外，最终书稿内容与原开发头 `f6b45b536158570813442841bcff27da052d1c93` 逐字节一致；9 个变更 Markdown 文件的普通代码围栏闭合，49 个第 4 章代码块及 8 个 shell 块语法检查通过，工程 main 远端引用核对一致。
- 恢复与后续：原书稿开发历史由本机副本的 `.git/history-backups/20261120-t016/before-consolidation.bundle`、分组清单和 `refs/archive/t016/20261120-before-consolidation` 保留，恢复头为 `f6b45b536158570813442841bcff27da052d1c93`。WORKSPACE 仅推进书稿 revision，工程 `host: tiger` 与服务器路径保持不变；OPC 项目合入、配套 chapter4 标签和其余发布事项继续由 T-016 跟踪，不开始 T-017。
- 分支清理：用户随后提出“feature/t-016-chapter4-revision 这个分支可以删除了吧”。已核对默认分支和当前 checkout 为 main、原开发内容全部保留且 main 仅额外补充第 3 章工程引用说明、恢复点完整，随后使用 `git branch -d` 和带旧 SHA 保护的远端删除清理书稿本机及 GitHub 开发分支；main 仍为上述最终提交，工作树干净。OPC 开发分支和其他仓库引用未随之删除。

### OPC 功能提交整理与项目分支合入（2026-11-20）

- 授权与生效边界：用户在超级管理员会话要求将 `44b272d` 至 `fa0c5dc` 按功能压缩后提交到 `project/book-yocto`，commit message 仅一行，并核对更新 meta-tiger 与书稿提交引用；用户所写 `boot-yocto` 按本项目实际书稿仓库 `book-yocto` 解析。本节及摘要中的 OPC 收口状态随五笔候选提交通过验证、以 `--ff-only` 合入并核对远端后生效，发布前属于待生效记录。
- 来源与分组：原开发头为 `fa0c5dc0e6e74c3f4dfc270a0c49d1d0657faf1a`，相对上述合入前项目头共 54 个线性提交、65 个项目文件。按团队和工作区、平台设计与蓝图、QEMU 验证和持久源码、Yocto 集成和系统验证、章节定稿及交付引用重建为 5 个普通功能提交；各条说明均仅一行，不新增 merge commit，不改动公共框架或其他项目。
- 跨仓库当前版本：书稿为 `main@619c4efcd57a08818572f360b61b97abe2462ed0`，meta-tiger 为 `main@79d9696c1d37fcbf65724eb05a253b3168d2eab7`，均与各自 GitHub main 实时引用核对一致，WORKSPACE 与当前成果索引继续引用这两个已合入版本。历史报告、原始日志、交接和批准记录内的旧 SHA 按当时版本保留，不批量替换；本轮不修改成果物代码或工程主机/路径。
- 内容与验证：团队配置、设计和蓝图正文、原始证据、阶段报告及 WORKSPACE 与原开发头保持逐字节一致，仅更新本轮合入前基线、当前收口状态和交付引用说明。验证包含五笔提交的文件边界、单行说明、项目目录边界、保留原始文件摘要、配置和本地链接，以及 60 项框架测试；原专业评审与运行证据保留其原执行者、版本和范围，不记为本轮重新执行。
- 恢复与后续：原开发分支保留，完整历史另存本克隆 `.git/history-backups/20261120-t016/before-consolidation.bundle`、功能分组清单和 `refs/archive/book-yocto/20261120-before-consolidation`。最终项目提交通过合入前项目头、本轮五笔功能提交和 `project/book-yocto` Git 头定位，不在提交内容中写自身哈希。配套 chapter4 标签、H-002/H-003 收尾继续跟踪，T-016 不因此自动 completed，T-017 不启动。

### 第 4 章配套版本发布与 PM-C4-01 闭环（2026-11-20）

- 授权与执行人：用户在 project-manager 会话确认配套获取条目的预期后要求“执行下吧”；project-manager 执行本任务内的标签发布、书稿与工程对应核对及治理记录维护，未开始 T-017。
- 固定版本：书稿 main@619c4efcd57a08818572f360b61b97abe2462ed0，第 4 章 blob b1311b25af54c4b0f03b5bdada1b193de67b487e；工程 main@79d9696c1d37fcbf65724eb05a253b3168d2eab7，tree 4d41c859b9ba3c167fdb4f0ab51e7291d04ff929。本次不改书稿或工程文件，不新增成果物提交，WORKSPACE revision 不变。
- 发布结果：在 git@github.com:yinzhongkai/meta-tiger.git 新增注释标签 chapter4，标签对象 8f3da6ea761049c2fe83e87a4a25bbe0c99d8940，解引用提交为上述工程 main；发布前本机和远端均无同名标签，未覆盖已有引用。远端 main/标签对象/解引用提交及实际 fetch tag 结果一致。
- 核对与结论：50 项静态核对通过，包含两个本机副本及 GitHub main 基线、批准正文 blob、完整工程文件、patch 三文件、书稿代码片段、49 个围栏、8 个 shell 块语法、固件许可校验和 7 份既有构建回执 blob；获取说明与最终 minboot 命名对应。PM-C4-01 closed；未重跑 BitBake、QEMU 或复位，历史专业结论仍限原版本与范围。
- 工作区边界：SSH tiger 连接被拒绝，未核验或改变服务器 checkout。本次使用同级既有工程副本管理已核对的 GitHub 发布引用，未创建工程副本或改正式工作区声明；host:tiger、/home/oops/workspace/meta-tiger 和 D-015 保留约束不变。本次标签发布不依赖服务器运行状态。
- OPC 分支与收口：feature/book-yocto/t-016-chapter4-release → project/book-yocto，合入前目标为 a7f47470dcd761a3f120b39a046f66d057935ea8；原开发分支不重建。成果物开发分支及新增提交不适用，仅新增上述标签。治理记录验证通过后按 --ff-only 合入、普通推送并安全清理本次分支，最终结果通过本节来源分支、合入前目标和 Git 历史定位。
- 证据：[发布记录](artifacts/work-records/t016-chapter4-release-20261120.md)、[结构化核对及远端回执](artifacts/work-records/t016-chapter4-release-20261120.json)。H-002/H-003 状态不变，T-016 仍为 in_progress。

### H-002/H-003 交接结案（2026-11-20）

- 授权与确认来源：用户在 project-manager 会话明确“已经新增加了，可以直接close了”，直接确认两项增员及分工衔接交接可以关闭；project-manager 按本次用户指令记录，不将其写成框架超级管理员本人确认。
- 核对与结果：qemu-engineer、architect 已在 TEAM 登记，成员配置存在；两个工程成员 scope 区分模型正确性与集成验证，T-016 已记录模型/集成分工及平台设计前置安排，A-002 v0.7/v0.8 的计划调整和原交接处理结果有据。H-002、H-003 均由 accepted 转为 closed，原创建、接收和处理记录保留，详见 [HANDOFFS](HANDOFFS.md)。
- 范围与后续：本次仅记录交接结案并同步当前摘要，不变更成员、工作区、成果版本、历轮专业意见或 T-016 整体状态，不启动 T-017。T-016 保持 in_progress，后续由 project-manager 核对最终完成条件。
- 验证：框架结构及 726 处本地链接检查、git diff --check 和六份治理文件的范围核对通过；H-001、两条交接的原创建/接收/处理证据、T-016 之外任务、配置及既有发布回执保持不变。
- Git 记录：治理分支 feature/book-yocto/t-016-handoff-closure → project/book-yocto，合入前目标为 c95f7a522c1e8ac915e6a5c1e6f711370e17c7f2；成果物分支及提交不适用。配置/链接、差异和范围核对通过后，以 --ff-only 合入、普通推送并安全清理本次分支；最终提交由本节来源分支、目标基线和 Git 历史定位。

### T-016 最终结案（2026-11-20）

- 确认人与来源：用户在 project-manager 说明最终台账核对范围后明确“可以打上完成的标记吧”；project-manager 依据本次确认及以下证据将 T-016 标记 completed。

| 完成条件 | 结案依据与对应范围 |
|---|---|
| 设计与蓝图输入 | A-005 v0.2 按 D-014 approved；A-006 v0.1 的继续实施授权及设计/蓝图交接均已记录，draft 状态按原范围保留 |
| QEMU 模型与 patch | 本任务模型阶段及模型报告保存真实 patch、来源和 16 项作者模型测试；最终工程提交包含相应模型及配方接入，后续排版与固件简化按原修订和核验记录追溯 |
| 正式集成与逐章核验 | Yocto 系统报告保存解除 workspace 覆盖后的正式重构建及 runqemu 证据；最终 minboot 构建回执记录 740 项任务成功、冷启动和两次复位，七份文件 blob 已在配套发布核对中对应到最终工程提交 |
| 章节审校、修订及确认 | 本任务保留历轮署名意见、作者处理及复核范围；后续用户逐项校验见 11 月 12–20 日记录，正文最终按 D-016 确认，blob b1311b25af54c4b0f03b5bdada1b193de67b487e；本次用户进一步确认任务可标完成 |
| 版本、合入及配套获取 | 书稿 main@619c4efcd57a08818572f360b61b97abe2462ed0、工程 main@79d9696c1d37fcbf65724eb05a253b3168d2eab7 与 WORKSPACE 一致；chapter4 标签对象 8f3da6ea761049c2fe83e87a4a25bbe0c99d8940 指向工程最终提交，PM-C4-01 closed |
| 清理与交接 | 本轮重新查询三个仓库远端，原开发分支及发布/交接临时分支引用均已清理；H-001/H-002/H-003 均为 closed，原历史恢复引用和 bundle 保留 |

- 最终核对：两个本机成果物副本仍为干净的 main，GitHub main 和工程标签与上述版本一致；本轮只作台账结案，未重跑构建/模型/复位、未生成新的专业 pass，服务器 checkout 不作已更新推断。书稿、工程、WORKSPACE、原始证据和历轮结论保持原义；最终正文采用经用户确认的完整配套工程阅读/构建及手工监控器路线，devtool 完整练习移至后续章节的取舍保留在人工校审记录中。
- 相关证据：[配套发布记录](artifacts/work-records/t016-chapter4-release-20261120.md)、[发布核对回执](artifacts/work-records/t016-chapter4-release-20261120.json)、[最终工程构建回执](artifacts/work-records/remove-tests-minboot-result.json)、[交接记录](HANDOFFS.md)。本次不批准 A-002/A-006 的新版本，不启动 T-017。
- 治理校验：框架结构及 735 处本地链接、git diff --check、六份治理文件的范围核对通过；既有任务阶段与评审正文逐字保留，交接、配置和原始证据不变，T-017 的原范围和完成条件保留、仅解除 T-016 等待依赖。
- Git 记录：feature/book-yocto/t-016-completion → project/book-yocto，合入前目标 b3d6168ff53e5de08ad519eef244b428aeeed172；成果物分支及新增提交不适用。本次完成标记经治理校验、--ff-only 合入及远端引用核对后生效，随后安全清理本次分支；最终提交由任务、来源分支、目标基线及 Git 历史定位。

### OPC 收尾提交按功能整理（2026-11-20）

- 授权与范围：用户在框架超级管理员会话要求将新增三笔提交按此前方式整理。范围为项目基线 a7f47470dcd761a3f120b39a046f66d057935ea8 之后的配套发布、交接关闭与任务完成记录，不重新打开 T-016，不启动 T-017。
- 功能分组：保留独立的配套发布提交 c95f7a522c1e8ac915e6a5c1e6f711370e17c7f2；将 H-002/H-003 关闭与 T-016 完成标记合为一个结案提交。两笔 commit message 均为单行，来源分支为 bugfix/book-yocto/t-016-closure-consolidation，目标为 project/book-yocto。
- 内容与引用：保留整理前最终文件内容，仅更新本任务和 STATUS 中的当前提交引用并记录本次整理。前述交接、完成记录中的合入前目标 SHA 继续表示原执行时点，不改写为本轮提交；原始发布回执、用户确认、专业结论及成果物版本不变。
- 恢复点：整理前项目头 0f0221ebe6d2246f242c8a35b5c21cd00dccf273 及三笔完整历史保存在 refs/archive/book-yocto/20261120-before-closure-consolidation 和本克隆 .git/history-backups/20261120-t016-closure/before-consolidation.bundle，功能映射另存同目录 consolidation.json。原历史中的 c95f7a5、b3d6168 及 0f0221e 均可据此追溯。
- 验证与生效：以功能边界、逐文件内容及版本引用核对、配置和本地链接、60 项框架测试通过为条件；在明确旧远端头保护下更新项目线，重新核对远端并安全清理本轮分支后收口。最终提交通过上述基线、两笔功能提交与 Git 历史定位，不在正文写入自身哈希。WORKSPACE、两个成果物 main、chapter4 标签及 tiger 主机路径保持原义。

### 本轮评审：A-005 v0.1 平台设计候选稿，第 1 轮设计专业核对
- 受评正文：[A-005 v0.1](artifacts/A-005-tiger-platform-design.md)，固定读取 Git `69ce591cd9e4ee310b80cff4663c20c776364cfd` 中的正文。本轮全部意见提交前 architect 保持候选稿不变；后续任务意见提交不改变受评正文版本。
- 安排来源与日期：2026-10-11 project-manager 依据 T-016 已授权的平台设计前置阶段、PROJECT 的协调职责及用户对 A-005 的两条意见登记。用户在本会话明确“针对A-005，我就提上面的两条建议”；本轮用户意见到齐，不代表批准候选稿。
- 参与成员、各自范围与完成条件：yocto-engineer 先核对 Q-01/Q-04 的实际配方、源码与已有 patch 基线、最小固件部署输入及 `runqemu` 路线，并检查 SPI NAND 对后续固件/驱动/镜像集成的影响；qemu-engineer 随后基于实际取得的准确源码版本核对 Q-02/Q-03 的最小模型、CPU/内存/串口及启动/复位接口，并检查 SPI 主控与 SPI NAND 芯片模型的后续可用性和接口约束。Q-05～Q-10 区分本章兼容约束与后续功能，不要求本轮实现或验证全平台。两名成员各自记录有来源的意见、未覆盖项及 pass/revise/blocked 结论；未取得资料如实说明，不以草稿版本号或最新上游代替锁定基线。
- 本轮进度与下一位行动人：用户 U-A005-01/U-A005-02 已提交完毕；yocto-engineer 已完成核对，提交 `dd15379ebea54b36dab7b5cc2638fd345e71553f`，结论 revise，意见及证据见下文。qemu-engineer 已提交 `1c8304446f8bf82fd46a56413a5fa5787e271ae6`，结论 revise，意见及证据见下文。project-manager 已核验双方提交、受评稿未变、工作树干净和两位成员完成停止；本轮全部意见齐备；architect 已完成统一修订并提交 v0.2，下一步见本任务的针对性复核安排。2026-10-11 用户直接授权 project-manager 协调各成员开始工作，通知顺序为 yocto-engineer → qemu-engineer → architect，每次等待前一成员完成并停止后再继续；执行成员工作期间协调方仅观察，不写仓库或启动第二个成员。本轮全部意见提交后 architect 统一修订并回复问题，必要的专业复核及用户确认形成 chapter 4 最小实施基线。本次实际发送仍须逐一核对身份、有效会话和平台权限，不扩大访问权限、创建工程分支或启动实现。
- 作者统一修订安排：2026-10-11 project-manager 依用户的直接协调授权衔接 architect。保持两名工程成员原意见及证据，通过作者处理回复记录 U/Y/QE 的采纳、变更位置或理由；收敛 chapter 4 最小资源、测试固件加载/部署/runqemu/模型复位契约，回填准确源码及补丁来源，将 SPI NAND/CS、watchdog 等未实现依赖放在首次使用前的后续门槛。交付明确新版本及稳定提交后停止改稿，必要复核前不标 approved，不开始蓝图、工程实现或新增分支。
- 作者统一修订交付：2026-10-11 architect 已交付 A-005 v0.2 draft，稳定提交 `08bdf9c08d6d8cbd8836df3771ffd28231470059`，project-manager 已核验实际正文、13 项作者回复、提交与停止状态；本轮 13 项均采纳并逐项说明变更位置，见各意见下的作者回复。修改后待新版本针对性复核，保留 v0.1 原评审结论及未覆盖项，不代写通过。

#### 用户的意见
- 日期与依据：2026-10-11，本 project-manager 会话，针对 A-005 v0.1；用户意见已提交完毕，专业评审与成果批准尚未发生。
- U-A005-01（SPI NAND 接入；A-005 §4.1/§7.1/Q-07）：用户原话“NAND直接走spi吧，应该不需要控制器啊”。修订方向为 SPI NAND，通过 SPI 主控的片选接入，不另建专用并行 NAND 控制器。SPI 主控仍需存在；[Linux SPI 文档](https://www.kernel.org/doc/html/latest/spi/spi-summary.html) 和 [Linux v6.6 SPI NAND 核心](https://github.com/torvalds/linux/blob/v6.6/drivers/mtd/nand/spi/core.c)说明通用接口关系，不能证明项目 QEMU 或固件已支持所选组合。请工程成员核对具体主控/芯片模型、CS、驱动、TF-A 读取路径、几何/ECC/OOB/坏块及后端格式；architect 统一修订时调整独立 NAND 控制器窗口及相关契约，不把 SPI NAND 与 SPI NOR 当作同一设备。原稿责任人：architect。
- U-A005-02（第 4 章最小启动与章节演进；A-005 §1/§3/§5/§10）：用户原话“针对第4章，只需要最小的能启动的machine就可以，不需要实现全部功能，功能随着书目章节的演进再进行补充”。请 architect 明确本章最小可启动资源、固件/入口与启动证据，将 SPI NAND、完整固件/内核启动链、watchdog 等安排到对应章节；将预留布局与本章实际实现分开。两名工程成员核对最小路线，不把 machine 枚举、`-S` 暂停或仅创建对象作为 CPU 已启动的证据，也不要求本章先完成全平台功能。D-013 的真实 patch、正式集成、干净复验及本章启动证据保留。原稿责任人：architect。
- 作者处理回复（architect，2026-10-11，A-005 v0.2 draft）：
  - U-A005-01：采纳；§4.1a/§4.3 删除独立并行 NAND MMIO/IRQ，§6/§7.1 统一为 SPI master→实际 CS→SPI NAND。具体主控/芯片/CS 由工程成员在首次读取 BL2/FIP 前核对或补充实现；几何/OOB/ECC/坏块/后端仍候选，不要求本章批准未知型号。
  - U-A005-02：采纳；§1/§3/§4.1/§5/§10 收敛 CPU0/A53/TCG、ROM/RAM、轮询 PL011 与最小固件实际执行。四核/SRAM/GIC/timer IRQ/guest reset/RTC/SPI/NAND/watchdog/完整链在首次使用前扩充；本章保留正式 patch/干净构建/runqemu 与宿主模型 reset，未声称已运行。
- 复核与批准：两条建议已由 architect 在 v0.2 采纳，接入方向/章节边界经 QEMU 与 Yocto 针对性复核；用户批准尚未发生，提交建议和专业 pass 均不代替用户确认。

#### yocto-engineer 的意见
- 日期、评审依据与实际覆盖：2026-10-11；固定受评正文为 OPC `69ce591cd9e4ee310b80cff4663c20c776364cfd` 的 A-005 v0.1，依据本轮安排、U-A005-01/U-A005-02、D-010/D-013 及本人当前 scope。完成已授权 `ssh tiger` 环境的只读核对：meta-tiger `master@0e3da48b34ef772532535a730a21878cc30ccf67` 与 WORKSPACE 一致且干净；Poky `scarthgap@77d1feb37e280733684ae8a9449fb031d5d7ff40` 干净；取得 QEMU 8.2.7 配方/源码包 hash、已有 31 项 patch 顺序、runqemu/qemuboot 源码及已有 Linux SPI 接口依据。详见 [核对报告](artifacts/work-records/t016-a005-yocto-review.md) 与 [完整只读命令/输出](artifacts/work-records/t016-a005-yocto-review-raw.log)。
- 结论：**revise**。候选 A 的无 Linux kernel/无 rootfs 测试固件路线有锁定源码依据，可继续细化；准确基线、部署契约、最小验收范围和 SPI NAND 阶段依赖仍须回填设计。本结论不表示路线已运行、模型通过或设计获批。
- Y-A005-01（§2/§6/Q-01/V-04，来源锁定）：补入实际 Poky 全 SHA、`qemu-system-native_8.2.7.bb → qemu-native.inc → qemu.inc` 选择链、源码包 SHA-256 `1f0604f296ab9acb4854c054764a1ba408643fc299bd54a6500cccfaaca65b55` 和已有 31 项 patch 顺序；新增 tiger patch 以带 OE 补丁的基线为对象。当前启用层没有 meta-arm/TF-A，build 的 MACHINE 仍为 qemuarm64，meta-tiger 只有骨架；区分已取得配方/历史产物与尚未展开的 tiger 选择，不将草稿组件版本当成已选事实。后续 TF-A/U-Boot/Linux 来源和配置在首次使用前锁定，不单独阻塞本章测试固件。原稿责任人：architect。
- Y-A005-02（§5.2/§6/Q-04，固件部署）：候选 A 须明确最小固件的源/入口/链接及版本化 raw binary、deploy 任务、生成 `[config_bsp]` qemuboot 文件和 qemu-helper-native sysroot 依赖；使用部署配置作为 runqemu 显式输入。`qemuboot.bbclass` 依赖 image/do_rootfs/do_image 上下文，独立固件配方不能只继承它就假定部署成立；`runqemu` 会把位置参数 `.bin` 当 kernel。建议独立测试资产配方按锁定源码的格式和路径规则生成配置，具体任务图待实施验证，不能临时手写 INI 充作正式集成。原稿责任人：architect。
- Y-A005-03（§5.2/Q-04，启动参数与工具）：设计同时列明 `QB_DEFAULT_KERNEL=none`、`QB_DEFAULT_FSTYPE=none`、`QB_ROOTFS=none`；固件由 deploy 目录中的 `QB_DEFAULT_BIOS` 经 `-bios` 传入。去除 qemuarm64/类默认的 virtio、PCI、USB、网络、磁盘和 virtio serial 参数，明确 UART0 与 nographic chardev 接线。记录最终实际 native QEMU 路径/hash，不能接受宿主 PATH 回退。此版 nonetwork 仍先检查 TUN，现有主机静态条件满足，应说明该宿主约束；本轮未运行 runqemu。原稿责任人：architect；模型接线由 qemu-engineer 核对。
- Y-A005-04（§4.1/§4.3/§4.4/§6/§7/Q-07，SPI NAND）：落实 U-A005-01，移除专用并行 NAND 控制器窗口/IRQ，保留 SPI 主控→CS→SPI NAND 的接口。锁定源码有 PL022、SPI NOR m25p80 和并行 nand 接口；在 hw/include/hw 范围未检索到 SPI NAND，不可将前两种芯片模型混用。明确主控/芯片/CS、guest SPI master 与 SPI_MEM/MTD_SPI_NAND、TF-A BL2/FIP 读取、几何/OOB/ECC/坏块及后端格式的后续依赖。若 chapter 6 首次采用 SPI NAND 读固件，相关最小读取门槛应前移到该读取前；采用其他阶段测试介质则注明有限覆盖。完整存储/UBI/A/B 保留后续阶段，候选 512MiB/LEB/总装参数待芯片确定后重核。原稿责任人：architect；芯片模型可用性和实现量由 qemu-engineer 核对。
- Y-A005-05（§3/§5/§10 V-06/V-07，最小启动验收）：落实 U-A005-02，明确本章必须观察 CPU0 执行选定固件并输出可追溯 UART 标记，关联固件/hash、真实 tiger 参数、正式 patch 集成及清理 workspace 后构建证据。将四核上线、timer IRQ、guest 请求 reset 的测试前提与最低启动门槛分别说明；如保留本章 guest reset，须明确实际触发接口及测试固件增量，固件模式不能仅假定已有 BL31/PSCI。模型 reset 正确性仍由 QEMU 核对，后续完整启动链/存储/watchdog 不提前实施；枚举 machine、`-S` 或对象创建不算 CPU 启动。原稿责任人：architect。
- 未覆盖：未执行 BitBake 解析/构建、patch 重应用、固件或 qemuboot 生成、QEMU/runqemu、CPU/IRQ/reset、SPI NAND/UBI/镜像或全链实测；Q-02/Q-03 模型 API 与正确性由下一位 qemu-engineer 核对。旧 work 源码未做全树差异核验，历史 do_patch 和现有二进制不冒充本轮重构建；具体芯片/数据手册、TF-A 及 tiger 的 U-Boot/Linux 配置仍待后续阶段取得。
- 作者处理回复（architect，2026-10-11，A-005 v0.2 draft；均采纳，待必要复核）：
  - Y-A005-01：§2.1/§2.3/§6 回填 Poky 完整 SHA、配方链、QEMU 包 SHA-256、31 项已有 patch 顺序证据与来源边界；区分工程师远端只读实查/本轮读取报告，新 tiger provider/override 未展开，未来组件在首次使用前另锁。
  - Y-A005-02：§5.3/§5.4 给出 raw 固件源/入口/link/ELF/map、独立 target fixture 配方、deploy 与生成任务、[config_bsp]/vardeps 和 helper sysroot 依赖；不继承 image qemuboot、不临时手写 INI，实施核对实际任务图。
  - Y-A005-03：§5.4 明确三项 none、同目录 BIOS basename/-bios、helper native 路径/hash要求、清理默认 virt/virtio/PCI/USB/网络/磁盘/多余串口、UART0 对应 nographic 第一 backend；宿主 PATH 回退不通过，保留 TUN 宿主前置条件，未运行。
  - Y-A005-04：§4.1a/§4.3/§6/§7.1/§9 将 SPI master/实际 CS/芯片、SPI_MASTER/SPI_MEM/MTD_SPI_NAND、TF-A IO/驱动/镜像/OOB/ECC/坏块门槛放到首次 SPI NAND 读 BL2/FIP 前，完整存储后续分阶段；不把 NOR/并行 NAND 当 SPI NAND。
  - Y-A005-05：§3/§5.2/§5.3/§10 分离真实 CPU0/UART 标记、宿主 system_reset、后续 guest reset/timer IRQ/多核；入口/EL和资产/patch/工具/conf hash与干净 runqemu关联，枚举/-S/对象创建不能作启动证据。
- 复核：尚未进行；本人成果已提交后停止，等待 project-manager 串行衔接 QEMU 专业核对及后续统一修订，不代写他人结论或批准。

#### qemu-engineer 的意见
- 日期、评审依据与实际覆盖：2026-10-11；固定受评正文为 OPC `69ce591cd9e4ee310b80cff4663c20c776364cfd` 的 A-005 v0.1，依据本轮安排、U-A005-01/U-A005-02、Y-A005-01～05、D-010/D-013 及本人当前 scope。只读核对已授权 `ssh tiger`：meta-tiger `master@0e3da48b34ef772532535a730a21878cc30ccf67` 与 WORKSPACE 一致，Poky `scarthgap@77d1feb37e280733684ae8a9449fb031d5d7ff40`，均干净；复核 QEMU 8.2.7 源码包 hash/31 项 OE patches，将 22 个选定 CPU/boot/UART/SSI/loader/clock/watchdog 等源码/API 文件与锁定包逐字节比较，均相同。详见 [核对报告](artifacts/work-records/t016-a005-qemu-review.md) 与 [只读命令/完整输出](artifacts/work-records/t016-a005-qemu-review-raw.log)。
- 结论：**revise**。单核 A53、ROM/RAM、轮询 PL011 的测试固件路线有准确源码依据；须收敛第 4 章范围并补足加载、reset、串口证据和后续 SPI NAND 门槛。不表示模型已运行、设计获批或实施已开始。
- QE-A005-01（§3/§4/§10/Q-02，最小资源）：建议第 4 章只实现 TCG AArch64 CPU0、ROM `[0,0x100000)`、DDR `[0x40000000,0x80000000)` 和 UART0 `[0x09000000,0x09001000)`，`-smp 1` 与实际允许 CPU 数一致；1 GiB 为布局兼容选择，不是技术最低量。轮询 PL011 的 IRQ 可以不接 GIC；SRAM/GIC/RTC、四核上线、timer IRQ、SPI/NAND/watchdog 依章节演进，预留地址与已实现设备分开。A53 自带 generic timer/EL2/EL3 不等于板级中断或 PSCI 服务已成立。原稿责任人：architect。
- QE-A005-02（§5.1/§5.2/Q-03，无 kernel 固件加载）：`-bios` 不自动映射新 machine 的 ROM；选定 MachineState.firmware→路径解析→实际 ROM MemoryRegion→load_image_mr 的路线，明确 raw 入口 0、ELF/map/链接脚本与 binary 对应、RAM 内栈/data/BSS。loader 拒绝超长但接受空文件，tiger 应明确要求 `0 < 长度 ≤ 1 MiB`，缺失/不可读/空/超长在 CPU 运行前报错。ARM 属性名为 `rvbar`，保留 A53 has_el3 时 reset 进入 EL3h、PC=rvbar=0；realize 前核对 memory/secure-memory/EL 属性，不直接复制 virt 关闭 EL3 的代码。standalone U-Boot/direct-linux 留待后续，不假定 BL31/PSCI。原稿责任人：architect。
- QE-A005-03（§4.4/§5.1/§10 V-06/Q-03/Q-06，reset 与阶段拆分）：锁定 boot.c 明确 CPU 不会仅因创建对象就自动参加系统 reset，须选择 arm_load_kernel 的纯 firmware reset 注册路线或等效显式 handler。本章可由宿主 QMP/HMP system_reset 验证回到同一入口/EL、UART 状态复位及固件再次执行；不默认 RAM 全部清零。guest 请求 reset、timer IRQ 与四核唤醒各有独立前提，不合并进最小启动。EL3 firmware 会禁用 SMC emulated PSCI，secondary 自动 start-powered-off 只在该 PSCI 启用时设置；若保留四核，须显式规定/测试停车、affinity、reset 与后续唤醒责任，不能假定 CPU_ON 已可用。原稿责任人：architect。
- QE-A005-04（§4.4/§5.2/§10 V-06/V-07，UART/证据）：UART0 绑定 serial_hd(0)，与 runqemu nographic 的实际第一 serial backend 对齐，清除继承/重复 stdio 参数；固件采用对齐 32 位 PL011 访问及轮询。模型只有一个 clk 输入，若保留 24 MHz 须在 realize 前接实际时钟源，不能将 DTS uartclk/apb_pclk 当成两个模型输入或自动推得 cntfrq。DR 输出路径未强制检查 TX enable，字符输出不证明波特率/控制位/IRQ。验收关联固件源/ELF/map/raw hash、tiger patch/metadata、native QEMU 路径/hash、最终参数、CPU 入口/EL及 guest MMIO 产生的确定标记、日志/终态，并保留 D-013 干净重构建；枚举、-S、对象创建或宿主打印均不算 CPU 启动。原稿责任人：architect。
- QE-A005-05（§4.1/§4.3/§6/§7/Q-07，SPI NAND）：采用 SPI master→实际 CS→SPI NAND，移除独立并行 NAND 控制器窗口/IRQ。PL022 有 SSI bus/MMIO/IRQ，但全文件没有 CS 输出；SSI 的 cs 属性只编号，须另定 guest 可控片选来源及 reset 未选中电平，或核对另一 master。未识别可直接使用的 SPI NAND 模型；m25p80 是 NOR，nand_setpins 是并行 NAND，仅能评估其基础设施/后端复用，不能改名替代芯片协议。后续需补芯片实现或审查外部实现，锁定型号/ID/命令/缓存/busy/reset/OOB/ECC/坏块及后端布局；主控、CS、最小读取模型、TF-A IO 与镜像一致性门槛在首次 SPI NAND 读 BL2/FIP 前满足，可能早于 chapter 9/10。完整 program/erase/UBI/A/B/持久化仍分阶段，不阻塞本章无 NAND 固件。原稿责任人：architect。
- QE-A005-06（§6/§8/§9 Q-05～Q-10，后续兼容边界）：锁定 virt/bsa 源码支持 GICv2 与 timer INTID 26/27/29/30 的接线参考，后续须区分 SPI INTID/GPIO 下标、每核 PPI、安全分组、cntfrq、handler 与 PSCI provider；未作完整 GIC 审核。SP805 检索仅命中 vexpress 注释（含 not modelled），未找到可直接实例化的 SP805 模型；现有 CMSDK/SBSA watchdog 须另审兼容或适配，不能假定 LOAD=0 停止或制造上游 bug 结论。TF-A/U-Boot/Linux 入口/驱动、存储几何/UBI/A/B、SPI NOR/EEPROM 和 guest 网卡留在首次使用前锁定/验证，slirp 不替代网卡模型。原稿责任人：architect。
- 未覆盖：全源码树一致性、BitBake 选择展开、模型/固件/metadata/qemuboot 实现与构建、QEMU/runqemu 或 CPU/UART/reset/IRQ/SMP 实测；具体 SPI NAND 型号/数据手册与模型、TF-A/U-Boot/Linux 虎板驱动/全链、存储/watchdog 运行核验。静态来源和旧 work 产物不能代替新 tiger 结果；后续 gate 不因本次范围收敛而取消。
- 作者处理回复（architect，2026-10-11，A-005 v0.2 draft；均采纳，待必要复核）：
  - QE-A005-01：§1/§3/§4.1 收敛单核 A53/TCG、三段 ROM/UART/RAM，默认/最大 CPU 为 1，1 GiB 为布局选择；轮询不接 GIC/IRQ，§4.1a/§4.3 的后续预留不实例化，按首次使用扩充。
  - QE-A005-02：§5.1/§5.3 选 MachineState.firmware→路径解析→实际 ROM→load_image_mr，0<raw≤1MiB，缺失/不可读/空/超长在执行前报错；入口/link=0、rvbar/EL3、memory/secure-memory 和 RAM 栈/data/BSS 明确，保留 ELF/map/raw 对账。
  - QE-A005-03：§5.2 选定 arm_load_kernel 纯 firmware reset 注册，machine 持有 boot_info且仅初始化调用一次，不另注册 handler；明确输入拒绝、PSCI disabled、生命周期/不重复注册、宿主暂停→system_reset→状态→cont→再次标记；RAM 不全清零、guest reset/四核另设前提。
  - QE-A005-04：§4.4/§5.3/§5.4/§10 固定 PL011 单 clk 24MHz、realize前连接，cntfrq独立；UART0=serial_hd(0)，32位轮询初始化/读回与字符输出分开验收，原生工具/资产/hash/最终参数/入口/EL/guest MMIO证据完整，未宣称波特率或IRQ实测。
  - QE-A005-05：§7.1 明确 PL022 无 CS输出、SSI cs编号不等于电平，后续选实际GPIO/片选或另一master及reset未选中；芯片实现/外部审查、TF-A读取、ECC/OOB/坏块/镜像门槛前移首次读BL2/FIP；不阻塞无NAND本章。
  - QE-A005-06：§2.3/§4.3/§6/§8.1/§9 保留后续GIC/PPI/安全分组/cntfrq/PSCI约束但不扩大本章；撤回已有SP805假设，CMSDK/SBSA仅候选，手册/模型/driver/教学实验另核；未来组件/存储/其他设备首次使用前锁定和实测，slirp不代网卡。
- 复核：尚未进行；本人成果提交后停止，等待 project-manager 串行衔接 architect 统一修订及必要复核，不代写批准。

### 针对性复核：A-005 v0.2，第 1 轮设计意见处理
- 安排人、来源与日期：2026-10-11 project-manager，依据 T-016 原设计出口、用户直接协调授权及 architect 本轮实际交付；不增加实现范围或批准权。
- 固定受评版本：[A-005 v0.2 draft](artifacts/A-005-tiger-platform-design.md)，OPC `08bdf9c08d6d8cbd8836df3771ffd28231470059`。两名工程成员全部提交复核结果前保持该稿不变；原 v0.1 意见/证据与作者处理回复保留。
- 串行次序与范围：qemu-engineer 先复核 QE-A005-01～06，重点 §3～5 的最小 CPU/ROM/RAM/UART、加载/入口/EL、已选 ARM loader reset 注册与生命周期、执行及 reset 验收；仅检查 §7/8 的 SPI NAND/CS/watchdog 缺口是否正确设为后续门槛。yocto-engineer 随后复核 Y-A005-01～05，重点准确来源、§5.3/5.4 的 fixture 编译/生成/部署任务、helper 依赖/路径、none 字段、参数和正式干净 runqemu 判据。共同确认 U-A005-01/02 的范围与接入方向；不要求提前选定/实现未来芯片，不重做与修订无关的全面源码核对或运行测试。
- 完成条件：各自对原问题记录已解决/未解决、依据、实际覆盖、未覆盖及 pass/revise/blocked 结论，只写自己的复核区；pass 仅表示设计问题处理通过，不代表模型实现/运行或用户批准。发现新实质问题给出具体位置与证据；全部结果齐备后再由 architect 集中修订，或由 project-manager 交用户确认。
- 当前进度与下一位：本轮两项针对性复核已完成：QEMU `5287e43f824dfe63d6a3e3371b5882a4944d9c48`、Yocto `b3fbff33ee4ee7332cd123d3eef008879e3c3ac1` 均为 pass，原问题在设计或阶段依赖层面解决，无新增实质阻断。project-manager 已核验双方记录、提交与停止，v0.2 正文/blob 未变；2026-10-11 用户明确“批准 v0.2”，批准记录为 D-014。后续仅回写批准元信息并推进章节蓝图，复核原记录保留。

#### qemu-engineer 的针对性复核
- 日期、固定版本与依据：2026-10-11；按本轮针对性安排复核 A-005 v0.2 draft，OPC `08bdf9c08d6d8cbd8836df3771ffd28231470059`，正文 Git blob `26c5fdca1103f37ac3e752208c429231b8191eee`；当前文件与固定稿一致。身份仍为 book-yocto / qemu-engineer，scope 及有效技能未变；依据 U-A005-01/02、QE-A005-01～06 的作者回复、D-010/D-013 和本人已提交的 [锁定源码核对报告](artifacts/work-records/t016-a005-qemu-review.md)及[原始证据](artifacts/work-records/t016-a005-qemu-review-raw.log)（`1c8304446f8bf82fd46a56413a5fa5787e271ae6`，本轮核对未变）。来源仍为 QEMU 8.2.7 包加 31 项 OE patches；本轮按需重读保存的 C2/E/F 中 CPU/loader/reset/PL011/clock 摘录，未重新 SSH 或扩展源码检索。
- QE-A005-01：**已解决（设计层面）**。§1/§3/§4.1 限 CPU0/A53/TCG、ROM/UART/RAM 三段，默认/最大 CPU=1，输入 CPU/SMP/RAM/加速器与实际固定布局一致；§4.1a/§4.3 的后续设备仅预留，轮询 UART 不接 GIC/IRQ。与报告 §2 的 A53 能力和空 IRQ 接法一致；四核/GIC/timer/RTC 等按首次使用演进，落实 U-A005-02。
- QE-A005-02：**已解决（设计层面）**。§5.1 选择 MachineState.firmware→解析→实际 ROM→load_image_mr，明确缺失/不可读/空/超长/装载失败先报错，`0 < raw ≤ 1 MiB`，合法长度与启动成功分开；§4.2/§5.3 的 ROM LMA、RAM data/BSS、独立对齐栈和 ELF/map/raw 对账补齐入口契约。§5.1 的 has_el2/has_el3、rvbar=0、memory/secure-memory 同一视图与 EL3 入口对应保存的 loader.c:143–163、cpu.c:302–313/1572–1589；同一视图未宣称安全隔离，未假定 BL31/PSCI。
- QE-A005-03：**已解决（设计层面）**。§5.2 选定 arm_load_kernel 纯 firmware 路线，machine 持有零初始化 boot_info；CPU/ROM/UART 和 BIOS 成功后初始化调用一次，firmware_loaded=true、is_linux=false、PSCI disabled，无 DTB/secondary hook，并在调用前拒绝 MachineState 的 kernel/initrd/DTB。与保存的 boot.c:1150–1202/1204–1239/1260–1317 一致：注册 do_cpu_reset，纯 firmware 保持 env->boot_info=NULL，reset 由 cpu_reset/rvbar 确定入口；未另注册 handler，也不在每次 reset 重调 loader。对象/boot_info/clock 全程有效及不支持运行中重建/热插拔消除了本轮生命周期歧义。§5.2/§10 V-06R 的暂停→宿主 system_reset→入口/EL/UART 状态→cont→第二标记及 data/BSS 再初始化可检验模型 reset；RAM 不全清零，guest reset/timer IRQ/四核各留真实接口前提。
- QE-A005-04：**已解决（设计层面）**。§4.4 固定单 clk 24 MHz 并在 realize 前连接，cntfrq 独立配置；§5.3/§5.4 的 UART0=serial_hd(0)、唯一第一 serial backend、32 位轮询配置/读回与字符输出分别验收，符合保存的 pl011.c:36–48/254–270/381–387/479–517 和 qdev-clock.h:69–79。§5.3/§10 用入口/CurrentEL、ELF/map/raw/版本、guest MMIO trace/调试与确定标记证明执行，并关联 native 工具/hash/最终参数和正式干净复验；不将枚举/-S/宿主打印或 DR 输出当作控制位/线速/IRQ 证明。具体 deploy/任务图/路径与 runqemu 集成由随后 Yocto 复核及实施验证。
- QE-A005-05：**已解决（阶段依赖处理）**。§4.1a/§4.3/§6/§7.1 删除独立并行 NAND MMIO/IRQ，统一 SPI master→实际 CS→SPI NAND，落实 U-A005-01。明确 PL022 无 CS 输出、SSI cs 编号不等于电平，后续选真实片选来源或另一 master，且每次 reset 恢复未选中；没有把 NOR/并行 NAND 当现成 SPI NAND。缺失芯片实现/外部审查、TF-A IO、ECC/坏块/后端和读取字节一致性已置于首次 SPI NAND 读 BL2/FIP 前；本章无需选定或实现未知芯片。与既存 D1/D2、报告 §5 一致；后续功能尚未提供不构成本章新增阻断。
- QE-A005-06：**已解决（阶段依赖处理）**。§4.3/§6/§8/§9 保留后续 GIC 输入/INTID/每核 PPI/安全分组/cntfrq 与 PSCI provider 约束；§8.1 撤回“已有可复用 SP805”假设，CMSDK/SBSA 只作待审候选，型号/手册/模型/driver/LOAD=0/正常行为与教学实验在首次使用前确认。未来组件、存储和其他设备仍待锁定/实测，slirp 不代替 guest 网卡；与既存 F/G 和报告 §6 的覆盖边界一致，无须本轮选定未来模型。
- 实际覆盖与结论：已读取固定新稿、原六项及作者回复、针对性安排和相关保存证据，逐项检查本章契约及后续门槛；**pass**。QE-A005-01～06 的设计问题处理均已解决，此次范围内未发现新增实质阻断或矛盾；无新增问题。仅表示本人针对性设计复核通过，原 v0.1 revise 记录保留，不代表工程验收或用户批准。
- 未覆盖：新 tiger patch/固件/metadata 实现，BitBake 最终选择/任务图/部署与 native 路径实际展开，构建、runqemu、CPU/UART/reset/IRQ/SMP 运行测试；未来 SPI NAND 型号/数据手册/CS/芯片、TF-A/U-Boot/Linux、存储/watchdog 实现与全链实测。本轮没有新远端事实、书稿修改或工程操作，既有证据不冒充本轮运行结果。
- 后续：本次仅写本节；校验并提交后停止，由 project-manager 串行衔接 yocto-engineer 的针对性复核，再按全部结果协调修订或用户确认。

#### yocto-engineer 的针对性复核
- 日期、固定版本与依据：2026-10-11；按本轮正式安排复核 A-005 v0.2 draft，OPC `08bdf9c08d6d8cbd8836df3771ffd28231470059`，正文 Git blob `26c5fdca1103f37ac3e752208c429231b8191eee`；当前文件与冻结稿一致。已刷新 book-yocto / yocto-engineer 登记、角色、scope 和 software-engineering/yocto-engineering/technical-book-validation 三项有效技能，均未变；规则、决定及交接经 Git 内容比较确认未变后复用。读取原五项、architect 回复、U-A005-01/02、本轮安排及 QEMU 已提交的针对性复核；依据 D-010/D-013 和本人 `dd15379ebea54b36dab7b5cc2638fd345e71553f` 的 [核对报告](artifacts/work-records/t016-a005-yocto-review.md)及[原始证据](artifacts/work-records/t016-a005-yocto-review-raw.log)（本轮核对未变）。按需重读既存 A/C 配方、patch、qemuboot/runqemu 摘录，并复用同日已核 hash 的原有只读回执中 validate_paths/完整 setup_serial 分支；未重新 SSH 或扩展网页/源码查询。
- Y-A005-01：**已解决（设计层面）**。§2.1/§2.3/§6 正确回填 Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`、qemu-helper-native_1.0.bb→qemu-system-native_8.2.7.bb→qemu-native.inc→qemu.inc、QEMU 包 SHA-256 和 31 项已有 patch 顺序/来源证据，新增 patch 接在既有序列之后并保留 native 追加。与报告 §1/§2、日志 A/C 一致；区分已存在 qemuarm64 配置/历史产物与尚未展开的新 tiger provider/override，未来 meta-arm/TF-A/U-Boot/Linux 在首次使用前另锁，没有把草稿版本或旧 work 当成新构建。
- Y-A005-02：**已解决（设计层面）**。§5.3/§5.4 给出版本化 freestanding 源/许可、链接/ELF/map/raw/manifest，明确 ROM LMA 与 RAM VMA、长度检查及避免 raw 巨大空洞；build-id 来源于版本化输入，不递归嵌入 raw 自身 hash。独立 target fixture inherit deploy、自行生成配置，计划顺序为 compile→generate→deploy→build，generate 显式依赖 qemu-helper-native:do_addto_recipe_sysroot；字段、生成器输入和源/配方纳入 vardeps/签名，并要求实施时用 -e/-g/任务日志核对。与日志 C 的 helper DEPENDS/任务及 qemuboot image 上下文限制一致，没有误用 RDEPENDS 或只继承 image 类；任务图仍是待实施计划。
- Y-A005-03：**已解决（设计层面）**。§5.4 先写 DEPLOYDIR，再由 deploy/sstate 发布整套资产到 DEPLOY_DIR_IMAGE；从最终 conf 位置编码 helper/target sysroot 路径，"../"/"." 与 runqemu:934–953 规则一致，BIOS 用同目录 basename。三项字面 none 对应无 kernel/rootfs 的分支，显式 conf 避免 .bin 位置参数被当 kernel；空值清除 virt/virtio/PCI/USB/磁盘/网络和额外 stdio，UART0 对齐 nographic 第一 backend。锁定 setup_serial:1511–1513 仍会补第二个 -serial null；这是脚本的空后端，不是第二个板级 UART 或重复 stdio，不构成设计阻断。helper 持久 sysroot 依赖、路径存在/可执行/hash、最终进程参数、TUN 前置和拒绝宿主 PATH/隐式 BitBake 回退的验收要求均明确；实际路径/字段/部署完整性留实施核验，不宣称已经生成或运行。
- Y-A005-04：**已解决（阶段依赖处理）**。§4.1a/§4.3/§6/§7.1/§9 删除独立并行 NAND 窗口/IRQ，统一 SPI master→真实 CS→SPI NAND，落实 U-A005-01。master/片选/芯片、guest SPI_MASTER/SPI_MEM/MTD_SPI_NAND、TF-A IO、镜像/ECC/OOB/坏块/后端与字节一致性门槛在首次读取 BL2/FIP 前满足；其他测试介质须声明有限覆盖，完整写擦/UBI/A-B 仍后续分阶段。未把 NOR/并行 NAND 当现成 SPI NAND，未知型号及几何/布局仍条件性；与报告 §4 和 QEMU 已完成的模型/CS 复核边界一致，本轮无需提前选型或实现。
- Y-A005-05：**已解决（设计层面）**。§1/§3/§5.2–5.4/§10 收敛 CPU0/ROM/RAM/轮询 UART，区分冷启动确定标记与宿主 system_reset，guest reset/timer IRQ/多核及完整链留首次使用前补齐，落实 U-A005-02。V-06/V-06R/V-07 将入口/EL、guest MMIO、源/ELF/map/raw/配置 hash、真实 tiger 参数/native 工具身份与正式 patch 集成、清理 devtool workspace 后重构建/重生成/helper/runqemu 关联；枚举、-S、对象、宿主打印或 qemuarm64 旧产物不能通过。模型入口/reset 正确性沿用 QEMU 针对性结论，本人不重新代行其审查。
- 实际覆盖与结论：已读取冻结新稿并将原五项作者处理与锁定一手证据逐项静态比对；**pass**。Y-A005-01～05 均在设计或阶段依赖层面解决，此次范围内无未解决项或新增实质阻断；无新增问题。原 v0.1 revise 意见及作者回复保留；本结论只表示针对性设计复核通过，不代表 metadata 实现、工程实测或用户批准。
- 未覆盖：fixture/模型/metadata 实现，BitBake provider/override/vardeps/实际任务图和 deploy/sstate/相对路径/字段展开，patch 重应用/干净构建、helper 新二进制身份、runqemu 或 CPU/UART/reset 执行；未来芯片/数据手册、SPI NAND/TF-A/U-Boot/Linux/存储/watchdog 全链实测。未取得本轮新远端事实，未修改书稿、工程仓库、冻结设计或他人记录；既存证据不冒充本轮运行结果。
- 后续：本次仅写本节；校验并提交后停止，由 project-manager 根据全部复核结果推进用户确认或必要的集中修订，不代写批准或启动下一位成员。


## T-017：全书四仓库叙事迁移为 `meta-tiger` patch-only 模型
- 负责人：writer（跨章改写与统稿）；reviewer（技术与首次讲解次序复核）；project-manager（范围、依赖和意见闭环）；architect（平台设计与跨组件契约一致性核对）；qemu-engineer（QEMU 模型接口与下游依赖事实核对）；yocto-engineer（metadata、构建与系统验证事实复核）；用户（通读意见与最终确认）
- 状态：todo（T-016 已于 2026-11-20 completed，相关前置依赖已解除；本任务分支尚未创建，修订与评审尚未启动）
- 授权来源与日期：2026-10-09 用户确认 D-013 并指示按方案执行；project-manager 根据实际全文检索登记跨章一致性任务。
- 变更类型：feature
- OPC 开发分支与目标：计划使用 `feature/book-yocto/t-017-patch-only-alignment` → `project/book-yocto`；尚未创建，不与 T-016 并行启动。
- OPC 合入前目标提交：尚未创建本任务分支；启动和正式合入前须从最新 `project/book-yocto` 读取并记录实际目标头，不推测未来提交。
- 成果物仓库及开发分支：`git@github.com:yinzhongkai/book-yocto.git`，计划使用 `feature/t-017-patch-only-alignment` → `main`；尚未创建。
- 成果物仓库合入后的最终提交：尚未产生；实际启动基线以 T-016 最终合并并写入 WORKSPACE 的 revision 为准。
- 目标与范围：不改变章节编号和阅读顺序，把全书长期工程资产模型统一为“Poky 配方锁定并获取上游源码 → devtool/BitBake 临时开发工作区 → 生成可审阅 patch → `meta-tiger` 通过 `.bbappend`/`SRC_URI` 集成 → 清理 workspace 后干净重构建与运行验证”。2026-10-09 全文检索确认 19 个 Markdown 文件含四仓库相关口径：前言、chapter 2–16、尾声、附录 B/C；重点重写 chapter 2 架构图与仓库边界、chapter 6/7 的 TF-A/U-Boot 来源和集成、chapter 8 的 `linux-tiger` 独立配方模型、chapter 14/15 的 `devtool` 首次讲解与完整讲解关系、chapter 16 的源码交付及附录 B/C 的终态结构。保留真实平台代码和全链实测目标，不把 patch-only 降级为概念示意。
- 输入与依赖：D-013；T-016 最终章节、经确认的平台设计与 QEMU 工程证据；各组件后续实际 patch、配方和验证记录；A-003 待 writer 按新模型修订的验证清单；A-004 v0.5；[第 4 章人工校审与写作参考](artifacts/work-records/t016-chapter4-manual-review-style.md)（2026-11-20 用户要求保存的后续修订参考）。
- 优先级：未设定
- 完成条件与确认方式：①19 个命中文件逐一判定并修订所有错误的长期 fork、内部仓库地址、虚构提交和交付结构，不要求删除作为历史解释或明确反例出现的词；②chapter 4/15 的 `devtool` 渐进教学边界清楚，chapter 14 的 eSDK 使用场景不被破坏；③chapter 6/7/8 及其下游章节的 recipe、patch、构建和源代码交付描述与真实 `meta-tiger` 实现及经确认的平台契约一致；④全文检索、链接与体例检查通过；⑤reviewer、architect、qemu-engineer、yocto-engineer、project-manager 和用户按各自范围及稳定版本完成意见、统一修订、复核与确认；⑥按分支策略合并并更新工作区 revision 后清理分支。
- 进展：2026-10-09 完成只读影响扫描，确认 19 个书稿文件含 `qemu-tiger`、`tf-a-tiger`、`u-boot-tiger`、`linux-tiger`、“四个开发态仓库”或“4+1”相关表述；尚未创建分支或修改正文。
  - 2026-10-11 依据 PROJECT 的用户建员授权与 H-002，补入 QEMU 模型接口和下游依赖事实的专业核对分工；不改变 19 文件范围，不提前启动本任务。
  - 2026-10-11 接收 H-003 后补充 architect 的平台设计与跨组件契约核对分工；继续等待 T-016 收口，设计阶段发现的跨章影响只登记，不提前改写 19 个文件。
- 成果与验证证据：D-013；2026-10-09 全文影响扫描结论。后续正文提交、复核和实测证据尚未产生。
- 合并与清理状态：未创建开发分支、未合并；T-016 已结案，本轮未启动 T-017。
- 阻塞与下一位行动人：T-016 已提供最终章节、工程版本和配套标签，该前置依赖已解除。后续由 project-manager 按最新长期分支及原定范围衔接；各组件后续实际 patch/配方/验证依赖仍按原完成条件核对，本轮不创建 T-017 分支或启动成员执行。
- 更新日期：2026-11-20（仅同步 T-016 已完成及前置依赖解除；T-017 仍为 todo）

## T-018：chapter 5《读懂 tiger 的 MACHINE 配置》修订与评审
- 负责人：writer（正文修订）；project-manager（任务准备、评审协调与闭环）；reviewer（技术审校与真实环境核验）；architect、qemu-engineer、yocto-engineer（各自专业范围见本轮安排）；用户（通读意见与最终确认）。
- 状态：in_review（用户已认可当前正文，书稿与工程主线版本已回写。按 [D-020](DECISIONS.md) 暂缓两项剩余核对。）
- 授权来源与日期：2026-11-20 用户在确认第 4 章结案后询问是否可推进第 5 章，随后明确指示“先创建一个feature分支吧”；先完成分支与任务准备。同日用户追加指示：“你调度下各个成员review一下吧，要求成员review完需要给你回消息，然后你在接着进行调度”。据此安排现有成员依次审查并向 project-manager 回报，由 project-manager 接续调度。
- 变更类型：feature
- OPC 开发分支与目标：原开发分支为 `feature/book-yocto/t-018-chapter5-revision`，目标为 `project/book-yocto`。原开发分支内容已整理纳入项目分支，原提交链存于本地 `refs/archive/book-yocto/t-018-chapter5-revision`。 [框架升级记录](PROJECT.md)
- OPC 版本回写：使用 `feature/book-yocto/t-018-workspace-baselines`，合入前项目分支头为 `a5d62c7154d35dc19d37a27a86286e113fb01003`。
- 成果物仓库及开发分支：`git@github.com:yinzhongkai/book-yocto.git`，`feature/t-018-chapter5-revision` → `main`。首轮评审使用 `C:/Users/YinZh/Documents/workspace/book-yocto` 的本地分支。本轮在 WORKSPACE 声明的 `D:/book-yocto` 从同一基线 `619c4efcd57a08818572f360b61b97abe2462ed0` 建立同名分支。11 月 30 日将用户通读稿和本轮跨章修改提交为 `186501de58bdfe9b08a2baea0c2d5d54eef9cc0e`，已推送并核对远端分支头。
- 配套工程仓库及开发分支：`tiger:/home/oops/workspace/meta-tiger`，`feature/t-018-chapter5-revision` → `main`。11 月 30 日已将现有提交 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a` 推送至 `git@github.com:yinzhongkai/meta-tiger.git` 的开发分支并核对远端分支头。同日已发布并核对指向该提交的 `chapter5` 注释标签，标签对象为 `255ce7f604f24dfc40757a88c6a51300b6e9bf05`。
- 成果物仓库合入后的最终提交为书稿 `main@7eee7220c20b23a2c4cb9785051d6681a7a9ef1a` 和工程 `main@cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`，均已写入 [WORKSPACE](WORKSPACE.yaml)。第 5 章正文 Git blob 与 [D-019](DECISIONS.md) 一致。11 月 22 日试行稿固定于 `e9c425b64b92994d065cb494691057b45ffffecd`。
- 目标与范围：修订书稿 `yocto/task06-5-写第一份MACHINE配置.md`，衔接第 4 章最终工程和叙事，明确当前最小 tiger 平台与后续完整 BSP 配置的边界；按既定要求完成真实环境核验、稳定版本评审、用户通读、统一修订和复核。首轮评审所用正文在原提交中保留。用户追加授权先修订章节衔接，并在本轮增补 [D-017](DECISIONS.md) 的全书结构与路径清理，详见本任务通读记录。
- 输入与依赖：T-016 / D-016 的最终章节及配套 `chapter4` 工程标签；D-007、D-010、D-011、D-013；A-003、A-004 v0.5、A-005 v0.2；[第 4 章人工校审与写作参考](artifacts/work-records/t016-chapter4-manual-review-style.md)。第 5 章涉及的 patch-only 一致性在本任务处理并向 T-017 回传实际版本；T-017 的其余全书范围继续保留，不并行启动。
- 优先级：未设定（本轮按用户指示先准备第 5 章分支）
- 完成条件与确认方式：①作者完成本章修订并与第 4 章及平台约束衔接；②本章命令、配置、路径与输出按 D-010 完成真实环境核验并保留证据；③冻结受评版本，按范围汇集成员及用户意见后统一修订、复核；④用户确认最终章节；⑤成果物与 OPC 按分支策略依次合入，回写精确版本、完成最终验证并清理开发分支。
- 进展：2026-11-20 核对两个仓库均位于最新长期分支、与远端一致且工作树干净，无遗留 feature/bugfix 分支；随后从上述基线创建并切换到配对分支。当时正文修订、构建运行和正式评审均未执行。
  - 同日用户追加成员串行评审及回传要求；project-manager 核对五位成员的实际配置、当前有效会话初始化回执与空闲状态，固定现稿版本并登记下述首轮安排。writer 为首位，其余成员等待 project-manager 逐一通知；尚未收到本轮任何成员结论。
  - 同日 writer 已完成作者自查并按授权回报：revise，W5-001～W5-008 共 8 项，正式记录提交 `2477e0edd28a8ff20fc3745ecad1e51ae0184009`。project-manager 已核对提交只修改 writer 小节、成员会话已停止、两个工作树干净，受评正文提交、blob 与 SHA-256 均未变；下一位 architect。
  - 同日 architect 已回报 revise、A5-001～A5-005 共 5 项，正式记录提交 `cdefa7b0c99488efebd385c6c212113479872231`。project-manager 已核对该提交只修改 architect 小节，冻结正文与两个工作树状态不变、成员会话已停止；下一位 qemu-engineer。
  - 同日 qemu-engineer 已回报 revise、Q5-001～Q5-005 共 5 项，正式记录提交 `3501adca025472e32d660087ac833eb3f5fe2631`。project-manager 已核对该提交只修改 QEMU 小节，冻结正文与两个工作树状态不变、成员会话已停止；服务器直接源码核对因 SSH 连接失败未完成，未重跑模型或本章实验。下一位 yocto-engineer。
  - 同日 yocto-engineer 已回报 revise、Y5-001～Y5-009 共 9 项，正式记录提交 `f4c2faddb488eae4352233527c8cc0af2a4ba2f4`；另列 VY5-01～09 九组未执行的 D-010 实测计划。project-manager 已核对仅本人小节变化、版本和工作树干净、成员已停止；下一位 reviewer，需独立核对 Y5-006 的目标自身无 provider 与依赖不完整查询状态区分。
  - 同日 reviewer 已回报 revise、R5-001～R5-012 共 12 项，正式记录提交 `18091d614fa1177061c2ad0997e8e1526d51265f`。project-manager 核对仅本人小节变化、冻结正文不变、工作树干净、成员已停止；五位均按用户要求回报后，完成本轮协调核对及 7 组事项归并。39 条署名意见包含重叠，不计为 39 个独立缺陷；用户意见尚待提交，未启动统一修订或实测。
  - 同日用户要求“把评审内容先提交下，然后推送到远程”。project-manager 核对评审内容均已本地提交、工作树干净，新增范围仅 TASKS / STATUS / PROJECT 且无 merge commit；已将包含五位署名意见及 PM 汇总的 `23f02924b35f20898bf61c2b602809e40cb4e7d8` 推送至 origin 的本任务 feature 分支，并读取远端引用确认一致。正文、工程及 WORKSPACE revision 不变；本次不合入长期分支。
- 成果与验证证据：首轮共 39 条署名意见（含重叠）。后续统一修订、[Yocto 实测及原始归档](artifacts/work-records/t018-chapter5-yocto-validation-20261121.md)和最终独立复核见下方。VY5-01～08 已取得适用证据，执行范围以各组记录为准；VY5-09 留对应后续平台阶段。
- 合并与清理状态：2026-12-01 已核对成果物的 GitHub 主线与本地检出。旧 OPC 和书稿开发分支已转存至本地归档引用，工程临时分支已清理。书稿原开发头 `186501de58bdfe9b08a2baea0c2d5d54eef9cc0e` 的文件树与现主线一致，原历史存于书稿仓库的本地 `refs/archive/t-018-chapter5-revision`。
- 阻塞与下一位行动人：按 [D-020](DECISIONS.md) 暂缓。恢复时由项目经理按 D-019 组织核对新版取件、共享构建目录、配置查询及实测覆盖，并核对第 4 章书稿与 `chapter4` 固件串口输出的差异。已有实测按原范围引用。
- 更新日期：2026-12-01

### 第 1 轮：第 5 章现稿自查与专业交叉评审（2026-11-20）
- 安排来源：用户同日明确授权 project-manager 调度各成员 review，要求成员完成后回消息，再由 project-manager 接续调度；原文见本任务授权来源。此授权同时覆盖 project-manager 向下列同项目当前有效成员会话逐一发送安排，以及各成员完成后向 project-manager 当前有效会话回报；不授权成员自行唤醒下一位。
- 受评正文：`git@github.com:yinzhongkai/book-yocto.git` 的 `yocto/task06-5-写第一份MACHINE配置.md`；本机 `C:/Users/YinZh/Documents/workspace/book-yocto`，分支 `feature/t-018-chapter5-revision`，提交 `619c4efcd57a08818572f360b61b97abe2462ed0`，正文 Git blob `0d30ae615a326f91d72c591ff21abe6236de6c70`，文件 SHA-256 `0ae8d4adabc05f0a87f7fa260bcb9f9cb3efe07712e48217fac22dfae57d7f15`。
- 关联基线：同一书稿提交的第 4 章 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`；WORKSPACE 锁定工程 `79d9696c1d37fcbf65724eb05a253b3168d2eab7` / `chapter4`；A-005 v0.2 approved、A-004 v0.5 approved、D-007/D-010/D-011/D-013/D-014/D-016，以及本任务的人工校审参考。
- 版本与工作边界：本轮按用户要求直接审查现有草稿，writer 先作作者自查并确认输入，自查不计为独立评审。选定成员及用户意见到齐前保持上述正文不变；本轮各成员只写自己的任务内意见，不改正文、工程、配置或他人记录，不切换分支、不合并、不推送，不启动构建或平台实现。可以在实际授权与基线核对后读取匹配源码、既有日志及官方一手资料；未执行、不可读取或证据不足的事实明确列为未覆盖或 blocked，不推测通过。后续实测与修订另按具体范围衔接，D-010 定稿门槛保持不变。
- 串行机制：一次只通知一位；project-manager 发送前保存本轮写入，发送成功即停止仓库工作，接收成员在发送方停止后开始。成员完成自己的记录和必要本地提交、确认无遗留修改后向 project-manager 回报并停止；project-manager 恢复后核对版本、实际记录和提交范围，再通知下一位。成员不向其他成员、超级管理员发送消息，不创建新会话或子代理。
- 回报格式：任务/轮次、成员 ID、受评提交及 blob、结论（pass / revise / blocked，作者注明“自查”）、问题编号与数量、实际覆盖及未覆盖项、证据与本地提交、是否修改正文或存在遗留工作树修改。工具消息不代替本任务正式记录；回报本轮工作后停止，不自行开始修订或下一轮。

| 顺序 | 成员 | 范围与完成条件 | 问题编号 | 调度状态 |
|---|---|---|---|---|
| 1 | writer | 作者自查：章节目标、教学顺序、叙事与第 4 章衔接、体例、D-011 清理项及预期修订清单；核对正文版本并提交自查意见，保留现稿 | W5-001 起 | 已完成并回报：revise，8 项；PM 已核对 |
| 2 | architect | 最小 tiger 平台与后续 BSP、MACHINE 身份、CPU/内存/串口/启动链契约和跨章前置条件；区分已批准能力、未来设计与缺口 | A5-001 起 | 已完成并回报：revise，5 项；PM 已核对 |
| 3 | qemu-engineer | `QB_*` 与实际 machine 能力、CPU/SMP/RAM/串口/内核装载及启动假设；依据锁定模型及既有证据，标出尚未实现的模型依赖 | Q5-001 起 | 已完成并回报：revise，5 项；PM 已核对 |
| 4 | yocto-engineer | MACHINE/DISTRO/IMAGE、BBPATH、include/require、tune/features、provider/version、qemuboot 与配方集成；逐项列可验证对象、已有证据与 D-010 待实测项 | Y5-001 起 | 已完成并回报：revise，9 项；PM 已核对 |
| 5 | reviewer | 独立通读全章，检查事实依据、机制、命令与输出、首次讲解次序及跨章/体例一致性；独立形成结论，区分静态审校与实测覆盖 | R5-001 起 | 已完成并回报：revise，12 项；PM 已核对 |
| 6 | project-manager | 核对意见覆盖、版本、证据、跨任务依赖、修订前置条件及争议，汇总成员结果与下一步；不替专业成员签署技术结论 | 无新增独立问题；归并见下 | 协调核对与本轮汇总已完成 |
| 同期通读 | 用户 | 依 D-007 提交通读意见；与成员意见一并交 writer 统一处理 | U5-001～U5-003 | 已收到章首意见，待通读结束 |

- 当前进度：5 位成员均已完成并回报，PM 核对及汇总完成；作者自查 8 条、架构 5 条、QEMU 5 条、Yocto 9 条、独立审校 12 条，共 39 条署名意见（含重叠），另有 9 组未执行的实测计划。当前待用户通读意见，正文继续冻结；本轮成员评审完成不表示通过、定稿或 T-018 整体完成。

#### writer 的作者自查
- 自查人及日期：writer，2026-11-20。结论：**revise（作者自查）**；已完成本轮指定的全章阅读和写作检查，登记 W5-001～W5-008 共 8 项。不计作独立评审，不表示本章真实环境核验通过或章节获批。
- 受评版本与输入确认：书稿仓库 `git@github.com:yinzhongkai/book-yocto.git`，本机 `C:/Users/YinZh/Documents/workspace/book-yocto`，当前为干净的 `feature/t-018-chapter5-revision@619c4efcd57a08818572f360b61b97abe2462ed0`；第 5 章路径、blob `0d30ae615a326f91d72c591ff21abe6236de6c70` 及 SHA-256 与本轮冻结值逐一相同。完整读取本章 L1～784，以及同提交第 4 章 L1～777（blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`）。以下行号均指该冻结第 5 章。
- 刷新与依据：重读 TEAM、自身成员配置、WORKSPACE、writer 角色、T-017/T-018 及本轮全部安排、当前 STATUS、PROJECT 变更和 project-manager 成员配置；以 Git 内容比较确认根协议、项目入口、有效技能 `writing / book-production / reader-feedback / book-planning`、DECISIONS、HANDOFFS、成果索引、A-003、A-004 v0.5、A-005 v0.2 和[第 4 章人工校审参考](artifacts/work-records/t016-chapter4-manual-review-style.md)均未较本会话初始化时变化，复用已完整读取的正文。按 D-007/D-010/D-011/D-013/D-014/D-016 判断写作与阶段边界，保留 A-005 原批准范围及历史叙述的时点，不将其旧计划覆盖第 4 章最终实现。
- 调度与回传授权核验：实际读取 project-manager 当前有效会话 `01a1f78e-4379-74c1-b196-e69bf9874f60`，确认人类用户消息 `01a1f7e0-6b8a-7711-b804-f2e9aa4519b0` 要求成员 review 完回消息再接续调度；该轮已 completed、会话 idle 后执行。本记录只保存实际授权依据，不改变共享成员配置中的运行时映射边界。

| 编号 | 位置、问题与影响 | 依据及建议（原稿责任人均为 writer） |
|---|---|---|
| W5-001 | L3～9、L54、L129～134：开篇仍接“直接执行 QEMU、仅冒烟暂停”，称 Yocto 尚不认识 tiger，并说当前一直是 `qemuarm64`。但第 4 章已用 `MACHINE=tiger` 构建和启动 minboot，读者按顺序做完时的配置和仓库状态并非本章假定的起点，照抄“替换 qemuarm64”会失去定位。 | 第 4 章 §4.1、§4.3.4、§4.5、末句已分别给出 chapter4 配套检出、`tiger.conf`、裸固件构建和下一章 `tiger-aarch64` 的方向。改为从现有最小 MACHINE 过渡到完整 BSP 配置教学，明确两个 MACHINE 文件的用途和保留关系；如先回到 qemuarm64 作对照，给出切换及恢复步骤。沿用实际 helper sysroot/启动路线，不把已删除的旧直接冒烟过程续写为昨天经历；补齐 chapter4 detached 检出之后本章新增配置的版本保存安排，具体工程操作待专业意见汇总后确定。 |
| W5-002 | §5.4.2～5.4.3、完整配置 L512～528：RTC、四核及加载内核 Image 与当前可用资源混写，`QB_SMP=-smp 4`、`QB_DEFAULT_KERNEL=Image` 被写成对上章 machine 的直接接通。未说明这些是未来 BSP 输入，读者容易把配置可解析误当成模型已经支持。 | 第 4 章 §4.2、§4.6.2 仅单核 Cortex-A53/TCG、ROM/RAM、PL011、raw BIOS；A-005 §1/§3/§6 将 RTC、SMP、内核装载及完整启动链放在后续首次使用门槛。分别标出本章解析实验、未来配置草案和实际运行能力；当前配置取值与演进办法请 PM 汇总 architect/QEMU/Yocto 的专业意见后落实，不用增写配置变量替代模型实现和实测。 |
| W5-003 | L473～535、L593～600、L774：把未来必有 `linux-tiger.bb`、固定 6.6 系及“配方到位后无需再动本文件”写成既定交付；本章未说明该名称是暂定 PN，还是已锁定的真实内核集成方案。会把旧叙事的依赖承诺继续带往 chapter 8。 | D-013、A-005 §2.3/§6 和 T-017 要求基于配方锁定上游、以 meta-tiger 的真实 patch/metadata 集成，后续内核方案尚须锁定。机制示例可以保留明确标注的占位名；`linux-tiger` 字样本身不等于长期 fork，不能机械删除。最终提供者、PN/PV、追加文件及版本选择须对应后续真实方案，再校准本章和回传 T-017；删去“到位后无需再动”的无条件承诺。 |
| W5-004 | L483、L492～493、L534～535：把 `PREFERRED_VERSION` 解释成“锁定”，并按配方文件名描述 `6.6%` 的匹配对象，混淆首选版本、实际 PV 与强制版本约束。 | [Yocto 5.0 官方变量说明](https://docs.yoctoproject.org/5.0/ref-manual/variables.html#term-PREFERRED_VERSION)说明它按 PV 选择首选版本，PV 不一定等于文件名版本段；首选版本不可得时为告警，强制要求另有 REQUIRED_VERSION。正文改为准确的首选语义并给匹配示例，不在本轮自行把配置升级为强制策略；具体工程选择交 Yocto 专业核对。 |
| W5-005 | L3、L758～776：残留章末 `git tag chapter5`、tag 归属及收尾对话；L773～774 展示内部 task 07/08/09；L769 仍将 `qemu-tiger` 当作独立仓库列项。 | D-011、D-013 已确认。移除“为完成一章而打 tag”的叙事、命令和内部任务编号，改用 chapter 6/7/8 的自然衔接；清理旧独立 QEMU 仓库列项。第 4 章真实配套发布的 chapter4 标签用于取得同版工程，应保留其实际技术意义，不以此意见删除正常工程标签。普通成果提交与本章输出说明可按最终教学路线保留。 |
| W5-006 | L1 及各级标题、全章对话、L31～48/L93～106、L180/L462、L312：章标题仍 H2、节 H3、小节 H4，正文用直引号，图表混合框线/中英文宽度需校准，路径仍为 `<your-username>`，另新增“📖 深入阅读”提示等级。 | A-004 v0.5 和人工校审参考要求全章 H1/H2/H3、正文弯引号、真实命令输出原文保真及约定的三类提示。统一标题和正文标点，命令/源码里的 ASCII 引号保持原样；按实际 `/home/oops/workspace` 环境回填经核验的路径，自绘图按等宽显示宽度重排，不手改真实输出；并入已有提示类别。L50 的 `*` 列表标记一并按 D-009 处理。 |
| W5-007 | L577～602、L712～716：在“没有任何可用 virtual/kernel 提供者”的终态之后，把先执行 `bitbake -e virtual/kernel` 取 PN 写成固定诊断三步，未给该目标本身无法解析时的分支。读者可能拿不到 PN，就无法接着走下去。 | 本章 §5.5.3 自己已声明缺内核会截断目标查询；当前缺少不同实验状态的查询适用条件。按“全局配置值→候选/配方是否可用→可解析时再查目标 PN”写成有条件的诊断顺序，列出预期失败及退出状态；保留本来用于对照的 linux-dummy 查询，不能承诺任意缺内核状态都有 PN 输出。确切报错/命令行为待 Yocto/reviewer 对锁定环境验证。 |
| W5-008 | §5.1.2～5.6 的所有输出及 L75、L218～228、L648～672：目前本轮未取得与冻结正文对应的逐章实验回执，却用了“真踩过”“所有 target 配方签名全变”“只能从头重编”“几小时”等经历或无条件量化表述；现有变量对比也不足以独自证明完整重建范围。 | D-010、A-004 §8 和 writing 要求区分事实、教学演示与推断。将待证实验明确列入核验清单：起始 MACHINE/文件缺失、逐段配置输出、provider 两态及错误集、tune 更改和恢复、命令与退出码、任务/缓存实际影响。以真实结果回填或收窄绝对措辞；未取得经历来源前称对照实验，不当作亲历实录。此项是证据/表述待补，不声称已经复现失败，也不判定旧输出全错。 |

- 预期修订顺序：先校准第 4→5 章入口和两个 MACHINE 的职责，确定“本章验证配置、后续补能力”的可观察目标；再按查找链→调优→当前配置/未来输入→有条件的 provider 对照实验组织正文；合并重复的路线预告、逐变量长对话和“报错/说谎”比喻，将必要代码和判断结果放在相邻位置；最后处理 D-011、体例和跨章引用。是否保留/合并本章“踩坑实录”由实际教学目标及用户通读意见判断，不据第 4 章的取舍自动全书删除。
- 已做的有界检查：官网只读核对上述 PREFERRED_VERSION 条目及 [BitBake 2.8 的默认/弱默认赋值与 include/require 说明](https://docs.yoctoproject.org/bitbake/2.8/bitbake-user-manual/bitbake-user-manual-metadata.html)；从冻结正文提取 L682/L724 两条 sed 表达式，用本机 GNU sed 4.9 对内存中的单行示例做注释/恢复检查，两次均退出 0、结果正确。未使用 `-i`、未触碰真实配置，这两条命令未登记为错误；该小检查不等于整段实验已核验。
- 未覆盖及阶段阻塞：未 SSH、未读取当前工程 checkout 或 Poky 源码树、未重新审读全部历史原始日志，未运行 BitBake、QEMU、runqemu、故障注入或真实配置修改；MACHINE 查找/调优链、赋值顺序、features、provider 候选与错误行集、qemuboot 生效条件等完整技术判断留给已安排的专业成员与 reviewer。工程 WORKSPACE 仍是 `host: tiger`、`/home/oops/workspace/meta-tiger`，声明不作已核验 checkout。上述不阻止交付本次作者自查，但 W5-001/002 的入口与平台边界、W5-008 的 D-010 缺口未闭环前不得把现稿作为可照做终稿；用户意见尚待提交，亦不得开始统一修订。
- 记录校验：框架只读校验通过（24 角色、50 技能、1 实际项目、739 处本地链接），`git diff --check` 通过；按本小节前后边界逐字比较，确认 TASKS 只有 writer 小节变化、其他记录未改，8 个问题行编号唯一，冻结正文 SHA-256 未变。OPC 目标长期分支为当前任务分支的祖先；未将这些治理检查记作本章技术验证。
- 交付边界：本轮仅更新本小节，不改正文、工程、配置、他人意见、调度表或任务整体状态；必要的本地提交和检查完成后按已核验授权向 project-manager 回报并立即停止，由其核对并调度 architect。

#### architect 的意见
- 评审人及日期：book-yocto / architect，2026-11-20（Asia/Shanghai）。结论：**revise**，登记 A5-001～A5-005 共 5 项。覆盖本轮固定现稿的平台契约、阶段边界及跨章依赖；不表示模型、系统或本章实验已经通过验证，不批准设计变更。
- 固定版本及实际核对：起点 OPC 为干净的 `feature/book-yocto/t-018-chapter5-revision@a98af5ed9fe8ee402e4094d0219d1f7da1f106a5`，`project/book-yocto` 为其祖先。书稿仓库 `git@github.com:yinzhongkai/book-yocto.git`、本机 `C:/Users/YinZh/Documents/workspace/book-yocto` 为干净的 `feature/t-018-chapter5-revision`，HEAD 与 main 均为 `619c4efcd57a08818572f360b61b97abe2462ed0`；冻结第 5 章 blob `0d30ae615a326f91d72c591ff21abe6236de6c70`、SHA-256 `0ae8d4adabc05f0a87f7fa260bcb9f9cb3efe07712e48217fac22dfae57d7f15`，第 4 章 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`，均实际核对相同。普通权限 Git 访问书稿目录失败后，通过获准的只读权限完成上述核对，未修改检出或 Git 配置。
- 刷新与读取依据：重读根入口、会话/消息协议、TEAM、本人及 project-manager 配置、WORKSPACE、完整 T-018 安排和 writer 意见；读取 PROJECT/STATUS 当前变更。以 Git 内容比较确认其余根协议、architect 角色、有效技能 `system-design / qemu-engineering / yocto-engineering / technical-book-validation`、项目入口、DECISIONS/HANDOFFS、成果索引、A-003、A-004 v0.5、A-005 v0.2、人工校审参考及 T-017 均未较本会话初始化时改变，复用已完整读取正文。完整读取固定第 5 章 L1～784 与第 4 章 L1～777，另读取[最终 minboot 回执](artifacts/work-records/remove-tests-minboot-result.json)、[监控器原始日志](artifacts/work-records/manual-monitor-minboot-20261120.log)，核对[发布回执](artifacts/work-records/t016-chapter4-release-20261120.json)中的版本、文件对应、原证据范围与标签字段。最后两类为本轮读取的既有证据，不改写为本人重新构建或运行。
- 授权与串行核验：实际读取 project-manager 当前有效会话，看到人类用户消息 `01a1f7e0-6b8a-7711-b804-f2e9aa4519b0` 要求成员 review 完回报再继续调度；项目经理对应轮次已 completed、会话 idle 后执行。正式工作与回报依据为本任务安排和该直接用户授权。

以下位置均指冻结第 5 章；原稿责任人均为 writer。与 W5 重叠处保留其作者意见，本人独立给出契约依据和修订要求。

| 编号 | 位置、问题与影响 | 依据与修订建议 |
|---|---|---|
| A5-001 | L3～9、L54、L129～134、L755～769：入口继续假定 `MACHINE=qemuarm64` 和仅暂停的 QEMU，而把 `tiger-aarch64` 写成 Yocto 首次认识 tiger。读者完成上一章后的实际状态是 `MACHINE=tiger`、已有 minboot 构建/运行、工程处于 chapter4 的 detached 检出；本章没有交代现有 `tiger.conf` 与新增配置的关系、对照实验起点及修改保存位置，顺读时无法据同一状态执行。 | 第 4 章 L9～14、L416～460、L777 及最终回执直接给出上述终态；`tiger`/`tiger-aarch64` 是两个 Yocto MACHINE 身份，均可映射同名 QEMU 板型，新增名字本身不增加板型能力。与 W5-001 重叠。保留上一章裸固件路线，明确本章建立的是面向后续完整 BSP 的配置及解析实验；逐项说明切换前后 MACHINE、目标配方、配置文件和部署目录，明确 chapter4 检出之后在哪里保存本章增量及怎样返回裸固件验证。具体仓库操作由汇总后的教学方案确定，不在本轮切换或建分支。 |
| A5-002 | L345～356、L522～525：将 `QB_SMP ?= "-smp 4"` 作为当前 `-machine tiger` 的资源参数，且称可由本地覆盖。四核产品目标与当前允许的核数混为一谈；变量能读出，不证明该模型接受四核或具有 secondary 启动服务。 | 第 4 章 L99、L695 和既有实际命令均为单核 TCG/A53/1 GiB；A-005 §1/§3 明确最小 machine 的默认/最大 CPU 数为 1，四核为后续目标。与 W5-002 重叠。本章应把四核值标为后续设计输入，或在经协调的本章可执行路线中使用当前已支持值；不能单改 `-smp` 就宣布完成演进。首次使用四核前须形成 CPU 拓扑、secondary 入口/停车与唤醒、PSCI provider/conduit、每核中断及 reset 契约并实测。弱赋值只说明配置覆盖方式，不授予模型额外核数或任意 RAM 的支持。 |
| A5-003 | L264～277、L336～354、L473～535、L593～600、L774：把 `QB_DEFAULT_KERNEL=Image`、控制台字符串和未来内核提供者串成“只缺 chapter 8 配方、到位后无需再动”的交付承诺。当前启动接口是 ROM/raw BIOS/secure EL3h，不是已具备的 Linux Image 启动接口；只有内核文件和两个串口变量仍不足以形成 Linux 控制台或完整启动链。 | 第 4 章 L140～175、L208～225、L652～662 明确纯固件路线、PSCI disabled、kernel/rootfs 为 none；A-005 §3/§5/§6 将 kernel/DTB 装载、GIC/timer、入口/EL、PSCI 及 U-Boot/Linux 交接留待首次使用前确认。与 W5-002/003 重叠。[SERIAL_CONSOLES 官方定义](https://docs.yoctoproject.org/5.0/ref-manual/variables.html#term-SERIAL_CONSOLES)是 getty 的 TTY 配置，不替代内核驱动/设备描述。将当前值限定为待实施接口意图，说明后续须在固件链或明确的 direct-Linux 路线中选定实际契约，补齐 Image/DTB/启动参数/阶段内存/中断与 PL011 驱动，按需补 PSCI；不强制两条路线同时实现。内核来源、PN/PV 和 patch 集成按 Poky 及真实 meta-tiger 方案锁定，`linux-tiger` 名称可作明确的暂定 PN，但不代表已有 fork、配方或获批基线。成功判据限定为经实测的配置/依赖诊断，不称平台只剩一个运行依赖。 |
| A5-004 | L298、L305～307、L326、L387、L512～514：将 PL031/`rtc` 列为当前“硬件事实”，未区分预留地址和已实例化外设。这样会让完整 BSP 的能力声明超过第 4 章交付。 | 第 4 章 §4.2 的实际资源为 ROM/RAM/PL011；A-005 §1/§4.1a/§9 将 RTC 留在后续，预留窗口不建立设备。[Yocto 5.0 Machine Features](https://docs.yoctoproject.org/5.0/ref-manual/features.html#machine-features)中 `rtc` 表示该机具有实时时钟。与 W5-002 重叠。按本章选定阶段移除当前能力声明，或明确将其放在后续候选配置中，且不可把该候选表同时称为已具备外设。若后续确要启用，先核对模型实例化、时钟/IRQ/reset、设备描述及驱动，再记录实际验证；不因加一项 feature 就记为实现。 |
| A5-005 | L298～312、L354、L514～516：把 `ext2` 解释成“具备 ext2 系文件系统能力”，又以未来 FAT 启动分区支撑 `vfat`，容易把镜像格式、可连接的存储设备和已确认启动介质合并为一个事实。当前最小模型没有已交付的块设备/存储路径，本章也未给出 FAT 启动分区的设计来源，产生 ext4 文件不能证明 tiger 已能挂载或启动它。 | [Yocto 5.0 Machine Features](https://docs.yoctoproject.org/5.0/ref-manual/features.html#machine-features)对 `ext2` 的约定是 HDD/Microdrive 能力；[IMAGE_FSTYPES](https://docs.yoctoproject.org/5.0/ref-manual/variables.html#term-IMAGE_FSTYPES)选择构建根文件系统的产物格式，两者不等价。A-005 §6/§7 的后续主线为 SPI master→真实 CS→SPI NAND/MTD/UBI，未批准一条现成 FAT/块设备启动路线。将 tar/ext4 限定为本章选定的产物/解析示例，不据此宣布模型存储已可用；FAT/块设备若仅候选须显式标注并交后续设计确认。未来第一次从 SPI NAND 读取 BL2/FIP 前就须补齐主控/CS/读取模型、IO 与镜像布局，不能用“chapter 9 再加 UBI 参数”代替这一更早的读取门槛。无需在本轮提前实现 NAND 或全部存储功能。 |

- 覆盖与未新增问题的部分：单核 Cortex-A53/AArch64、1 GiB RAM、PL011 UART0 的命名方向与最小平台一致；`SERIAL_CONSOLES` 和 `console=ttyAMA0` 的字符串方向可衔接，但 Linux 设备枚举、24 MHz 时钟/驱动、中断和真实控制台仍须后续契约及运行证据。本章配置解析教学可以独立成立，以上意见要求其阶段、输入和成功判据准确，不要求先完成四核、RTC、TF-A/U-Boot/Linux 或 NAND。本轮未因 A-005 早期的 fixture/生成任务计划，要求撤回第 4 章已定稿的 minboot/minboot-image、标准 qemuboot 类和手工监控器路线；D-016 及最终工程证据优先定位当前交付。
- 未覆盖与后续：未 SSH、未访问或核验 `tiger:/home/oops/workspace/meta-tiger` 当前 checkout，未取得当前工程源树或完整 Poky 树；工程提交 `79d9696c1d37fcbf65724eb05a253b3168d2eab7` / chapter4 的对应关系依据既有发布回执，服务器状态不作本轮已验证推断。未运行 BitBake、QEMU、runqemu、模型测试或修改真实配置；MACHINE 查找、赋值/override、provider 错误行集、qemuboot 生效与完整配置实验留给本轮 QEMU/Yocto/reviewer 各自核对及后续 D-010 实测。A-003 的旧四仓库说法按 D-013 解释；本轮不恢复 T-016 或启动 T-017，不修改或批准 A-005，也不将本次静态意见记为独立运行验收。
- 记录校验：范围核对通过，TASKS 的本小节之外逐字一致，仅本小节变化，5 个问题编号唯一；第 5 章 SHA-256 和第 4 章批准 blob 未变。框架只读校验通过（24 角色、50 技能、1 实际项目、742 处本地链接），`git diff --check` 通过。这些是治理与冻结内容检查，不记为正文实验或模型/系统测试。
- 交付与停止：仅维护本小节，保留全部 writer/其他成员意见、调度表及整体任务状态。完成范围、冻结内容和治理校验及必要本地提交后，按已核验的人类授权向 project-manager 回报本轮版本、revise/5 项和未覆盖范围，随后停止；等待全部成员及用户意见到齐后再由项目经理组织统一修订，不自行通知下一成员或开始修稿。

#### qemu-engineer 的意见
- 评审人及日期：book-yocto / qemu-engineer，2026-11-20（Asia/Shanghai）。结论：**revise**，Q5-001～Q5-005 共 5 项。已完成本轮 QEMU 专业范围的静态审查及既有证据核对；不表示本章解析实验、当前服务器模型或系统启动已通过本轮验证。
- 冻结版本与实际核对：起点 OPC 为干净的 `feature/book-yocto/t-018-chapter5-revision@d8380a7b9b429048be42a5f77ec0b7064e83e677`。书稿仓库地址与 WORKSPACE 一致，实际为干净的 `feature/t-018-chapter5-revision`，HEAD/main 均为 `619c4efcd57a08818572f360b61b97abe2462ed0`；第 5 章 blob `0d30ae615a326f91d72c591ff21abe6236de6c70`、SHA-256 `0ae8d4adabc05f0a87f7fa260bcb9f9cb3efe07712e48217fac22dfae57d7f15`，第 4 章 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`，均已实际核对。普通权限访问书稿目录失败后，以获准的只读权限完成版本核对和正文读取，未改变检出或 Git 配置。
- 刷新及授权：重读根入口、TEAM、自身及 project-manager 配置、WORKSPACE、active QEMU 角色和 `software-engineering / qemu-engineering / technical-book-validation` 三项技能；读取 PROJECT/STATUS 当前变更、完整 T-018 安排及 W5/A5 意见。Git 内容比较确认其余根协议、项目入口、DECISIONS/HANDOFFS、成果索引、A-003、A-004 v0.5、A-005 v0.2 和人工校审参考未较本会话完整初始化时变化，复用其正文。实际读取 project-manager 当前有效会话，核验原始人类消息 `01a1f7e0-6b8a-7711-b804-f2e9aa4519b0` 对评审及回报的直接授权；确认调度轮已 completed、会话 idle 后执行。
- 实际读取与证据：完整读取固定第 5 章 L1～784、第 4 章 L1～777，以及[模型阶段报告](artifacts/work-records/t016-qemu-model-validation.md)、[最终 minboot 回执](artifacts/work-records/remove-tests-minboot-result.json)、[监控器原始日志](artifacts/work-records/manual-monitor-minboot-20261120.log)和[发布回执](artifacts/work-records/t016-chapter4-release-20261120.json)。从[模型 run-3 原始归档](artifacts/work-records/t016-qemu-model-raw/model-run-3.log)完整读取 wrong-smp、wrong-ram、kernel-input、initrd-input、dtb-input、missing-bios-option 六组的 argv.json/output.log，12 份内嵌原文按各自字节数及 SHA-256 核对一致；未将该检查说成重跑模型。另按需读取 controller.log 的 boards.h/ARM loader API 摘录。发布回执把最终章节、工程 `79d9696c1d37fcbf65724eb05a253b3168d2eab7`、tree `4d41c859b9ba3c167fdb4f0ab51e7291d04ff929`、chapter4 标签及代码对应检查连起来，属于原执行者的保存证据。

以下行号均指冻结第 5 章，原稿责任人均为 writer。与前两位重叠处保留各自意见，以下判断独立依据模型契约、正文代码和已保存诊断形成。

| 编号 | 位置、问题与影响 | 模型依据及修订建议 |
|---|---|---|
| Q5-001 | L3～9、L54、L129～134、L755：仍把仅 `-S` 暂停和 `MACHINE=qemuarm64` 作为上一章终态，称本章才让 Yocto 认识 tiger。读者实际已有 `MACHINE=tiger` 的裸固件构建与运行；改成 `tiger-aarch64` 不会自动继承前者的 BIOS、部署目录及启动配置，也不会新增 QEMU 板型能力。 | 第 4 章 L416～460、L629～662、L777 和最终监控器日志给出实际 MACHINE、conf、BIOS 与 helper 路线；两个 Yocto 名称可指向同一个 `-machine tiger`，须分别交代用途。与 W5-001/A5-001 重叠。将本章明确为从现有最小 MACHINE 到后续 BSP 配置及解析实验的过渡，写清起点、切换/恢复及配置文件关系；保留现有裸固件验证路线，不续写已被定稿替换的暂停冒烟经历。 |
| Q5-002 | L345～356、L522～525：`QB_SMP ?= "-smp 4"` 超出当前单核模型契约；又把 `QB_MEM ?=` 的可覆盖语法写成资源可自由调整，未说明模型只接受 1024 MiB 且不支持 RAM 热插拔。仅查询 QB_MACHINE/CPU/MEM 的输出也没有检查 SMP 或模型是否接受参数。 | A-005 §3、第 4 章 L99/L695 和既有实际命令均为 TCG/A53/单核/1 GiB；旧 run-3 的 `-smp 2` 诊断明确 machine 最大 CPU 数为 1，`-m 512` 诊断要求恰好 1024 MiB、无 hotplug。这些是旧二进制诊断，不声称本轮执行了 `-smp 4`。与 W5-002/A5-002 重叠，并补充 RAM 的严格限制。可执行示例沿用当前资源值；四核配置若保留，明确只是后续输入。首次使用前补齐 CPU 对象/拓扑、secondary 入口和唤醒、PSCI 或实际替代协议、中断与 reset 契约并实测；配置弱赋值不扩大模型能力。 |
| Q5-003 | L264～277、L336～354、L473～535、L593～600、L774：把 `QB_DEFAULT_KERNEL=Image`、串口变量和未来内核配方写成对现有 machine 的接通，承诺只缺配方、到位后无需再动配置。当前 raw BIOS/ROM/secure EL3h 路线与 Linux Image/DTB 的装载及入口协议不同；只存在 Image 或给出 `console=ttyAMA0` 不能完成交接。 | 第 4 章 L140～175、L208～229、L652～662 只支持已描述的纯固件入口；旧 run-3 对 kernel/DTB 输入记录板级 unsupported，对单独 initrd 记录 QEMU 提前拒绝，对缺 BIOS 记录必须提供非空 raw BIOS。[QEMU v8.2.7 的 arm_load_kernel](https://raw.githubusercontent.com/qemu/qemu/v8.2.7/hw/arm/boot.c)按输入和 firmware_loaded 区分固件与 direct-kernel 路径；函数名本身不证明 tiger 支持后者。[Linux 6.6 AArch64 启动协议](https://www.kernel.org/doc/html/v6.6/arch/arm64/booting.html)要求 x0 提供 DTB、从非安全 EL2/EL1 进入内核，与当前 EL3h 固件入口有别。与 W5-002/003、A5-003 重叠。将 Image 配置限定为待实现意图，撤掉“只差配方”的运行承诺；首次使用前确定固件链或 direct-Linux 的实际路线，补齐装载/入口/DTB/内存、时钟中断、PL011 驱动及所需 PSCI。不能仅改为 `-bios Image` 绕过接口差异。当前宿主 system_reset 证据也不能代替 guest reboot/PSCI 或未来启动链验证。 |
| Q5-004 | L298、L305～307、L326、L387、L512～514：把 PL031/rtc 声明为当前已有硬件，超过最小 machine 的实际交付范围。`MACHINE_FEATURES` 的字符串不能实例化 RTC，也不能把预留地址变成设备。 | 第 4 章 L91～111/L183～202 的资源与装配只有 ROM、RAM、PL011；A-005 §1/§4.1a 将 RTC 留待后续，模型阶段报告亦明确未新增 RTC。与 W5-002/A5-004 重叠。当前能力表只列已交付设备；若保留完整 BSP 候选表，与当前配置明确分开。以后启用 RTC 前再确认模型实例、时钟/IRQ/reset、设备描述及 guest 驱动和运行证据，本轮无需实现 RTC。 |
| Q5-005 | L298～312、L354、L514～516：从将来 FAT 启动分区及 ext4 产物推到板上存储已具备，把输出格式、设备接线和启动介质混在一条现成路线中。当前模型未交付块设备或 SPI NAND；生成文件并不等于 QEMU 能把它呈现给 guest，也不等于能从中读固件或挂载 rootfs。 | 第 4 章三窗口/最小装配与 A-005 §6/§7 没有已批准的 FAT/块设备路线；后续存储方向是 SPI master→真实 CS→SPI NAND。与 A5-005、W5-002/003 重叠，限模型及介质依赖，不代替 Yocto 对 feature 消费者的核查。将 tar/ext4 限定为本章解析或产物示例；未确认的 FAT/块设备表述明确为候选或删除。首次从 SPI NAND 读 BL2/FIP 前就须具备主控/真实片选、芯片最小读取、后端格式、TF-A IO、镜像边界及字节一致性证据，不能统称 chapter 9 再补；本轮不要求实现这些设备。 |

- 覆盖边界与分歧：本章以 `bitbake -e` 学习配置、以缺 provider 的预期错误验证解析链可以独立成立，不以必须先实现四核、Linux、RTC 或 NAND 为修订条件。A53/AArch64、1 GiB RAM、PL011/24 MHz 的方向与最小交付一致；ttyAMA0 仍依赖未来 Linux 设备描述及驱动，UART 轮询输出不外推为 IRQ/线速已验收。W5/A5 中上述模型边界判断未发现实质分歧；本人的新增限定是 RAM 严格值、原始拒绝诊断、EL3 raw 与 Linux 入口/DTB 的差异，以及宿主 reset 与 guest reset 的区分。PREFERRED_VERSION、provider 错误行集、tune 签名影响、qemuboot 生成/展开和完整解析实验留给对应专业核对；未把这些未核内容作为本人的通过结论。
- 未覆盖及阻塞：按只读范围尝试核对声明工作区 `tiger:/home/oops/workspace/meta-tiger`，SSH 在 banner exchange 阶段 connection refused，尚未取得服务器 HEAD/分支/工作树或当前 patched source；未读取同级本机工程副本代替正式工作区。未重新核验 Poky/31 OE patches 的当前展开、持久源码 `56cca1395ef631f2b8300f708e9aaa56555429ef` 或当前 QEMU 二进制，未逐行读取全部历史日志，未执行 BitBake、QEMU、runqemu、模型测试、故障注入或配置修改。旧模型矩阵的源/工具/752 字节固件只按其当时版本使用，不冒充最终 minboot 或当前模型复验；最终版本映射依赖上述发布及收尾回执。服务器源码直接核对受阻、本章 D-010 实测仍未覆盖，但不阻止提交有明确依据的本轮 revise；不能据此声称现稿可直接运行或批准定稿。
- 交付边界：只维护本小节，保留正文、工程、配置、设计、原始证据、其他成员意见、调度表和任务整体状态。持久源码继续遵守 D-015，不清理或移动；不恢复 T-016、不启动 T-017。完成治理范围/冻结版本检查及本地提交后，按已核验的直接用户授权向 project-manager 回报，并立即停止，由其核对并调度下一位。

#### yocto-engineer 的意见
- 评审人及日期：book-yocto / yocto-engineer，2026-11-20（Asia/Shanghai）。结论：**revise**，Y5-001～Y5-009 共 9 项。完成本轮 Yocto 专业范围的正文、固定源码及既有证据核对；以下源码判断与待实测计划不表示本章真实环境实验、构建或系统启动已通过。
- 冻结版本与实际核对：起点 OPC 为干净的 `feature/book-yocto/t-018-chapter5-revision@c27d0842cd475f2d5c78d1c405428ee546abea44`，`project/book-yocto` 为其祖先。书稿实际为干净的 `feature/t-018-chapter5-revision`，HEAD/main 均为 `619c4efcd57a08818572f360b61b97abe2462ed0`，仓库地址与 WORKSPACE 一致；第 5 章 blob `0d30ae615a326f91d72c591ff21abe6236de6c70`、SHA-256 `0ae8d4adabc05f0a87f7fa260bcb9f9cb3efe07712e48217fac22dfae57d7f15`，第 4 章 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`，均实际核对相同。普通权限读取书稿目录被拒后，通过获准的只读访问完成核对与阅读，未改检出、配置或正文。
- 刷新与授权：重读根入口、会话/消息协议、TEAM、自身和 project-manager 成员配置、WORKSPACE、active Yocto 角色及 `software-engineering / yocto-engineering / technical-book-validation` 三项完整技能；读取 PROJECT/STATUS 当前变更、完整 T-018 及本轮安排、W5/A5/Q5 意见。Git 内容比较确认其余根协议、项目入口、成员说明、DECISIONS/HANDOFFS、成果索引、A-003、A-004 v0.5、A-005 v0.2、人工校审参考与 T-017 未较本人初始化时改变，复用已完整读取正文。实际读取 project-manager 当前有效会话，核验原始人类消息 `01a1f7e0-6b8a-7711-b804-f2e9aa4519b0`（turn `01a1f7e0-6ad5-79d3-af13-29f7dcbaca53`）要求成员完成 review 后回报；确认最新调度轮 completed、会话 idle 后执行。回传依据为该直接授权及本任务正式安排。
- 实际读取与证据边界：完整读取冻结第 5 章 L1～784、第 4 章 L1～777及[最终 minboot 回执](artifacts/work-records/remove-tests-minboot-result.json)；按需读取[监控器日志](artifacts/work-records/manual-monitor-minboot-20261120.log)的启动参数、PC/EL3、UART 和复位相关行，以及[发布回执](artifacts/work-records/t016-chapter4-release-20261120.json)的版本、正式工作区、发布和未新增运行测试字段。已有 740 项任务、冷启动/两次复位仍归原执行记录，不改写成本轮结果。
- 匹配源码：本轮只读获取 Poky 历史锁定提交 `77d1feb37e280733684ae8a9449fb031d5d7ff40` 的相关官方源码到内存，读取下述函数/片段；这是固定公开源码核查，不是服务器当前树核验。另完整读取工程固定提交 `79d9696c1d37fcbf65724eb05a253b3168d2eab7` 的 [tiger.conf](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/79d9696c1d37fcbf65724eb05a253b3168d2eab7/conf/machine/tiger.conf)、[minboot-image.bb](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/79d9696c1d37fcbf65724eb05a253b3168d2eab7/recipes-core/images/minboot-image.bb)、[minboot_0.1.bb](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/79d9696c1d37fcbf65724eb05a253b3168d2eab7/recipes-test/minboot/minboot_0.1.bb)，计算 Git blob 分别为 `c6c09464ba59ff7519e2e48aced41d8502d5ee30`、`e8fb510246b94c58042c22deec06f98a9857ca4b`、`9fa34e6826bf245516e66f25ab285a47060d6500`，与最终回执一致。未读取本机工程管理副本替代声明工作区。

以下行号均指冻结第 5 章，原稿责任人均为 writer。重叠处保留前三位原意见；本表给出本人独立的 metadata 依据与建议，不改写他人结论。

| 编号 | 位置、问题与影响 | 依据、建议及重叠关系 |
|---|---|---|
| Y5-001 | L3～9、L54、L129～134、L755～769：本章以仍为 qemuarm64/仅暂停冒烟作为起点，未交代从已运行的 `MACHINE=tiger` 转到 `tiger-aarch64` 后的配置、目标、部署路径和恢复关系。换 MACHINE 名字不会继承旧文件，也不能直接继续构建上章的 minboot 目标。 | 第 4 章 L416～460/L612～662 已完成 tiger 的 minboot-image 路线；本轮读到的固定工程两份 minboot 配方均限定 `COMPATIBLE_MACHINE = "^tiger$"`，且资产名含 MACHINE。与 W5-001/A5-001/Q5-001 重叠，新增配方兼容性依据。明确本章为完整 BSP 的配置解析教学，列出对照状态、增量保存及回到裸固件的方法；不要未经设计就扩大原配方兼容范围或覆盖旧 tiger.conf。具体工程操作留汇总后安排。 |
| Y5-002 | L89～108、L119、L158、L747：把查找约定写成文件的“唯一合法位置”，遗漏搜索路径优先顺序；又把 sanity invalid 解释成“找不到就没有解析资格”，混淆可选机器文件包含与随后体检，妨碍定位同名文件遮蔽。 | 固定 [bitbake.conf L824～845](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/conf/bitbake.conf)先包含 local.conf，再 `include conf/machine/${MACHINE}.conf`；[ConfHandler.py L57～101](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/bitbake/lib/bb/parse/parse_py/ConfHandler.py)对相对包含先查当前文件目录，再查 BBPATH，取首个命中；[sanity.bbclass L839～849](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/classes-global/sanity.bbclass)另查机器配置存在性。保留 `conf/machine/<MACHINE>.conf` 的框架约定，说明其可位于不同搜索根、同名文件先命中者生效。include 的静默规则仅针对缺文件，不包容已找到文件的语法错误；现稿 require 缺文件报错的方向正确。本项为对 W5-008 的机制补充。 |
| Y5-003 | L194～208、L260、L332、L356、L481、L748：把 require tune 文件等同于“点名/锁定调优链”，未给 DEFAULTTUNE 已赋值或 override 生效的前提；将三档赋值只按强弱概括，容易误认为 ?= 到解析末尾才判断，或任何后来的弱默认都无效。 | 固定 [tune-cortexa53.inc L1～16](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/conf/machine/include/arm/armv8a/tune-cortexa53.inc)使用 ?=，bitbake.conf 的 TUNE_FEATURES 默认再引用 DEFAULTTUNE 对应定义。[BitBake 2.8 赋值规则](https://docs.yoctoproject.org/bitbake/2.8/bitbake-user-manual/bitbake-user-manual-metadata.html#setting-a-weak-default-value)区分解析时的首个 ?=、可被后来 ??= 替换的弱默认及展开时 override 操作。写明当前无更早 DEFAULTTUNE 设置，并查最终 DEFAULTTUNE/特性/flags/包架构及赋值来源。L332 的 += 排除稍后 tar.gz 默认，在本文所示无先前赋值、machine 先于该 ?= 的条件下有源码依据，不能推广到任意已有配置；勿误改为 IMAGE_FSTYPES:append。与 W5-008 的前提/证据问题重叠，补充精确语义。 |
| Y5-004 | L25～50、L67～73、L298～312、L326、L514～516：职责分层被写成从三个最终值即可证明“每项只有自己桌子写入”；`ext2` 又被当作 ext4 产物所需能力，RTC/FAT 仍混作当前事实。最终值不能证明赋值来源，feature 字符串不自动实现设备或启用全部内核支持。 | [官方 Machine Features](https://docs.yoctoproject.org/5.0/ref-manual/features.html#machine-features)的 ext2 约定为 HDD/Microdrive，特性由实际消费者处理；[IMAGE_FSTYPES](https://docs.yoctoproject.org/5.0/ref-manual/variables.html#term-IMAGE_FSTYPES)选择输出格式，两者无此直接等号。固定 core-image 默认将 CORE_IMAGE_EXTRA_INSTALL 设为空，data.py 的 emit_var 展开后输出，故 L70 的未展开占位串也不能直接标为本环境最终输出。保留职责分层作为维护约定，用变量历史追来源；分别说明当前硬件、候选 feature、镜像格式及消费者，逐项复核输出。与 W5-002/008、A5-004/005、Q5-004/005 重叠；不要求本轮实现 RTC 或存储。 |
| Y5-005 | L483、L492～493、L534～535：把 `PREFERRED_VERSION_linux-tiger ??= "6.6%"` 称为“锁定”，按配方文件名解释匹配对象，超出首选语义；也不足以锁定源码提交。 | [PREFERRED_VERSION 官方定义](https://docs.yoctoproject.org/5.0/ref-manual/variables.html#term-PREFERRED_VERSION)按 PN 的 PV 匹配末尾通配，偏好不可得时告警；REQUIRED_VERSION 才是要求不可得即失败，采用哪种策略须另确认，不能由评审擅改。本轮读到 linux-yocto_6.6.bb 的 PV 实为由 LINUX_VERSION 组成的 git 版本，文件名不是唯一依据。与 W5-004 重叠，支持其修订方向。把 linux-tiger 标为暂定 PN，未来按真实配方的 PN/PV、上游 SRCREV、patch/append 及版本约束核对；删除“到位后无需再动”的承诺，保留 D-013 patch 模型。 |
| Y5-006 | L577～584、L602、L712～716：一面规定虚拟内核无可用提供者，一面把查其 PN 写成通用第一步；又断言只要缺内核，带 core-image-minimal 的 -e 就完全不可用，未区分目标自身不可提供与依赖不完整。 | 固定 [cooker.py 的 showEnvironment L492～558/buildTaskData L569～682](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/bitbake/lib/bb/cooker.py)对 recipe 环境使用 allowincomplete=True；[taskdata.py L327～368/L507～530](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/bitbake/lib/bb/taskdata.py)仍须先找到查询目标，而依赖缺失有另行处理。无 provider 的 virtual/kernel 不能承诺 PN；但镜像配方存在时，不能仅凭构建缺内核就推断 -e 必然无输出。与 W5-007 同向，并补充后一个限定。按全局配置→候选及跳过原因→目标可提供时的 PN 查询组织分支；逐态实测，分别保存 stdout/stderr、BitBake 与 grep 退出状态，不以管道尾端状态作成功证明。 |
| Y5-007 | L465、L554～600、L710～718：将 linux-dummy 写成永远不跳过、PN 出现即证明没人显式认领，并把固定六条 skipped 等同于“只差一个配方”。配方存在也不保证可选，候选提示本身亦不证明构建必然停止。 | 固定 [linux-dummy.bb](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/recipes-kernel/linux/linux-dummy.bb)用于外部构建内核等场景，亦可被明确首选；[base.bbclass L311～327/L551～568](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/classes-global/base.bbclass)按虚拟首选和兼容条件跳过配方，COMPATIBLE_MACHINE 比较的是 MACHINEOVERRIDES，不仅是文件名。providers.py 的筛选和 taskdata.py 的多候选事件另有首选/排序路径。把本章输出限定为固定 layer、版本、override 和候选集合下的预期诊断；“仅差配方”只能是有界解析实验出口，不是平台完成证明。诊断还查 BBMASK、兼容性、实际 PROVIDES/PN/PV 与选择结果；不把“文件存在”直接归成环境问题。与 W5-007/008、A5-003、Q5-003 部分重叠。 |
| Y5-008 | L336～378、L389、L519～528：QB 值可读被当成已接通 runqemu，未说明对 core-image-minimal 启用配置生成、部署、helper 与模型输入的条件；仅新建 tiger-aarch64.conf 不自动得到上一章的启动配置。 | 固定 [qemuboot.bbclass L92～178](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/classes-recipe/qemuboot.bbclass)通过继承及 do_write_qemuboot_conf 收集 QB/构建字段；image.bbclass 按 IMAGE_CLASSES 引入附加类，[runqemu](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/scripts/runqemu)再读取配置和产物。若未启用相应类，查询成功仍不会为镜像生成该配置；类还带 RNG/网络等默认设备参数，不能只改 QB_MACHINE 就套到最小 tiger。补充生成/消费链的适用条件，验证命名、完整字段、任务依赖、helper 实际路径及 argv。当前四核/Image/RTC 的能力问题支持 W5-002、A5-002/003、Q5-002/003；未来参数标为候选。保留第 4 章现行 minboot-image 的标准 qemuboot 路线，不用 A-005 早期独立生成器计划替换它。 |
| Y5-009 | L218～228、L378、L648～672、L748～751：以三个变量变化推出所有 target 任务签名全变、工具链从头重编和几小时代价，再由两个值恢复推出全部缓存复原，论据不足；“文件存在所以不报错/查证只有一个办法”也过于绝对。 | [Yocto 5.0 签名机制](https://docs.yoctoproject.org/5.0/overview-manual/concepts.html#checksums-signatures)以任务输入及依赖决定 hash，重新执行、命中已有 sstate 与真正编译需分别观察；[签名调试](https://docs.yoctoproject.org/5.0/dev-manual/debugging.html#debugging-signature-construction-and-unexpected-task-executions)提供 dumpsig/diffsigs 和不执行任务的签名生成方法。与 W5-008 重叠。收窄为可能影响大量目标任务和缓存复用，核对 DEFAULTTUNE、override、实际任务签名、已有缓存与最终计划后再描述范围和耗时；完整输入恢复才支持对应签名恢复，不能据两行值承诺全部状态。错误 tune 组合也可能被体检/构建拒绝，需按实际阶段记录。 |

**D-010 可验证对象与后续计划（本轮全部未执行）**：以下为逐章实测输入与判据，不是模拟结果。开始前由实际执行者核对服务器授权、工作树/分支、Poky/layer/BitBake 精确版本和可用空间；备份带摘要的 local.conf、试验 MACHINE 文件及初始查询结果，使用获准的隔离增量，保留 D-015 持久源码与历史。所有错误实验都在获准范围内恢复原字节并核对工作树；不删除缓存作为默认恢复。

| 对象/位置 | 现有证据与缺口 | 后续输入、观察判据及恢复 |
|---|---|---|
| VY5-01：入口、三层变量与来源（§5.1、章末） | 第 4 章最终回执和三份固定工程文件支持 tiger/minboot 起点；没有本章 qemuarm64/tiger-aarch64 对照实测。 | 固定三种状态的配置/目标/路径，分别保存全局与 recipe 环境、变量历史；核对 IMAGE_INSTALL 的真实展开而非照抄占位。切回初始 MACHINE，确认旧裸固件配置和文件摘要不变；本轮不另跑裸固件。 |
| VY5-02：BBPATH 与不存在的 MACHINE（§5.2） | 固定 ConfHandler/bitbake.conf/sanity 支持搜索及体检机制，尚无本章命令完整回执。 | 记录 BBLAYERS/BBPATH、实际首个命中文件、受控缺文件状态及完整错误/退出码；区分配置解析与 sanity。恢复测试文件和 local.conf，确认不再遮蔽原配置。 |
| VY5-03：include/require、默认和 override（§5.2.2、5.3、5.5.2） | 官方规则及固定 tune 定义支持静态语义；未实测本环境的全部赋值历史。 | 在获准试验输入中分别核对缺文件、已有 DEFAULTTUNE、重复 ?=/??= 和 override 的结果/诊断；读取 DEFAULTTUNE、TUNE_FEATURES、TUNE_CCARGS、TUNE_ARCH、PACKAGE_ARCH。已找到文件的语法错不得记为静默忽略；完成后恢复原文件摘要。 |
| VY5-04：features、镜像格式和串口（§5.4.1～2） | 当前模型与既有证据仅支持最小 UART 路线；官方消费者/格式定义不构成 RTC、ext4 运行或 Linux 控制台证据。 | 逐项找实际 feature 消费者，核对 MACHINE_FEATURES/IMAGE_FSTYPES/KERNEL_IMAGETYPE/SERIAL_CONSOLES 的最终值与来源；分别观察 += 前有无旧值。原样恢复变量；getty、驱动、文件系统运行待相应未来契约，不把解析成功当运行通过。 |
| VY5-05：provider 和三种环境查询（§5.5、5.6.2） | cooker/taskdata/base 源码支持状态区分；3415 任务数、六条候选和当前选择尚未实测。 | 固定候选/BBMASK/COMPATIBLE_MACHINE/MACHINEOVERRIDES，在无首选及暂定首选不可得两态，逐一保存 `bitbake -e`、`bitbake -e core-image-minimal`、`bitbake -e virtual/kernel` 和 dry-run 的独立返回码、原始输出；目标不可提供时不得期待 PN。对照实验恢复首选行和 MACHINE；不生成虚假内核来冒充平台实现。 |
| VY5-06：PN/PV 和首选版本（§5.5.2） | 官方 PV/首选规则及固定 linux-yocto PV 来源可读；真实 tiger 内核方案与 PN/PV/SRCREV/patch 尚未锁定。 | 在后续真实候选或明确隔离的机制实验中，记录可匹配/不可匹配版本及告警、实际选择；REQUIRED_VERSION 的强制实验仅在另获安排时进行。恢复首选值；输出不能代替源码版本和 patch 可复现锁定。 |
| VY5-07：tune 变化、签名与缓存（§5.6.1） | 固定 tune 文件及签名机制支持可能影响任务；无本章签名/缓存命中/耗时数据。 | 在批准范围内比较 A53→A57→恢复的完整变量与 glibc/工具链代表任务 sigdata，用 dumpsig/diffsigs 确认直接/间接依赖；将计划、setscene 复用与真实编译分开。签名生成虽不编译仍需后续执行授权；不清理 sstate，恢复字节及最终值后再核对对应签名。 |
| VY5-08：QB 生成、部署与消费（§5.4.3） | 已读最终 minboot 文件与旧运行相关行，qemuboot/runqemu 源码 hash 与历史保存值相同；未生成本章 tiger-aarch64 启动配置。 | 先确定解析教学和可运行对象的边界；核对 IMAGE_CLASSES/继承、生成/部署任务依赖、QB 完整值、实际 conf、helper 路径/hash 及实际 argv，排除缺省 virtio/网络/宿主 QEMU 回退。生成和启动另行获准后执行；保留原 tiger 配方和可用配置，撤回测试增量并受控退出。 |
| VY5-09：后续内核、存储与启动接口（§5.5、后续衔接） | A-005/D-013 只给出后续门槛；固定配方和当前模型不证明 Linux/SMP/RTC/存储已交付。 | 按首次使用阶段锁定真实上游、PN/PV/append/patch、Image/DTB/入口和所需驱动/中断/启动链，再更新候选配置与测试。SPI NAND 的最小读取/IO 门槛早于首次读 BL2/FIP，不能全部延期为 chapter 9；本轮不实现这些依赖，失败恢复由对应工程任务记录。 |

- 源码可复核信息：上述源码路径/行号均指固定 Poky 提交。cooker.py SHA-256 `2396bca873f2dbe680a455fc77cb4194086383060464c965f395a50d5e2e8c24`；taskdata.py `7b44e47752848fb655ff9471aa6047b423cb06c6c44d5fbafb3211b92d4cdf7a`；qemuboot.bbclass `87d8cc1bcb8db862ae9a80f53c685e61b750867060fb563804a92bf1dedde01f`；runqemu `d644b4763b968414649f948151d51ff84b1663218ffd4abae3b58d19e4ba7861`，后二者与既有 Yocto 审查记录保存值一致。另读取 providers.py 的 filterProviders/findBestProvider、core-image/core-image-minimal 和 data.py 的默认值/emit_var 相关片段；未把选定片段称为完整源码树已读。
- 重叠、分歧与覆盖：支持 W5/A5/Q5 的第 4→5 章衔接、当前单核裸固件与后续完整 BSP 的边界，以及版本首选和实测缺口意见。补充 Y5-002/003/006/007/008 的源码条件，尤其“带目标的 -e 必因缺内核失败”须收窄，不能沿用绝对说法；这属于对正文及 W5-007 待核项的技术补充，未改写其原意见。配置解析、受控缺 provider 的教学可以独立成立，不要求先实现完整平台。D-011 的 task/tag 及体例清理支持 writer 自查；真实 chapter4 工程发布标签保留其获取同版资产的意义。
- 未覆盖及阻塞：本轮未 SSH，也未核验或更改声明的 `tiger:/home/oops/workspace/meta-tiger` 当前 HEAD/分支/工作树、Poky checkout、持久源码或已展开 QEMU 二进制；QEMU 前一轮 connection refused 属其实际记录，不写成本人重试。公开固定提交的三个文件不代替服务器 checkout 核验。未运行 BitBake、QEMU、runqemu、模型/构建测试、真实配置修改、故障注入或本章模拟实验，未完整重读历史原始日志。本章 D-010 回执、稳定修订稿及用户意见仍待后续；有界 revise 可交付，不构成可直接照做或章节批准。
- 记录校验：框架只读结构及链接检查通过（24 个角色、50 份技能、1 个实际项目、750 处本地链接），`git diff --check` 通过；仅本小节变化，前后内容逐字保留，9 个问题编号唯一连续、9 组计划均标为未执行。结束时书稿工作树干净，第 5 章提交/blob/SHA-256 与第 4 章批准 blob 均未变。上述为治理与冻结内容检查，不记为本章 BitBake 实验或工程测试。
- 交付边界：仅维护本小节，保留正文、工程、配置、设计、他人意见、调度状态和整体任务状态；不恢复 T-016、不启动 T-017。完成小节边界、冻结内容、配置/链接及差异检查和必要本地治理提交后，按已核验的直接用户授权向 project-manager 回报，并立即停止；不唤醒下一位、不开始修订。

#### reviewer 的意见
- 评审人及日期：book-yocto / reviewer，2026-11-20（Asia/Shanghai）。结论：**revise**，R5-001～R5-012 共 12 项。已独立通读冻结全章并核查下列固定源码、官方资料和既有证据；不把其他成员的结论或作者自查当作本人审校，也不把本轮静态审校写成逐章实测通过。
- 固定版本与实际核对：起点 OPC 为干净的 `feature/book-yocto/t-018-chapter5-revision@26e1a3400cc0a3cc32b24ff109ba492447c376bb`，`project/book-yocto` 为其祖先。经获准的只读访问核对书稿仓库地址与 WORKSPACE 一致，本机 `C:/Users/YinZh/Documents/workspace/book-yocto` 为干净的 `feature/t-018-chapter5-revision`，HEAD/main 均为 `619c4efcd57a08818572f360b61b97abe2462ed0`；第 5 章 blob `0d30ae615a326f91d72c591ff21abe6236de6c70`、文件 SHA-256 `0ae8d4adabc05f0a87f7fa260bcb9f9cb3efe07712e48217fac22dfae57d7f15`，第 4 章 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`，均与冻结值一致。完整读取第 5 章 L1～784、第 4 章 L1～777，以下问题行号均指该冻结第 5 章。
- 刷新与授权：重读根入口、会话协议、TEAM、自身及 project-manager 成员配置、active reviewer 角色、WORKSPACE、完整 T-018 与本轮 W5/A5/Q5/Y5 意见及 VY5-01～09 计划、STATUS 和 PROJECT 当前变更。以 Git 内容比较确认其余根协议、项目入口、五项有效技能 `critical-review / book-production / book-review / reader-feedback / technical-book-validation`、DECISIONS/HANDOFFS、成果索引、A-003、A-004 v0.5、A-005 v0.2、人工校审参考及 T-017 未较本会话初始化时变化，复用此前完整读取正文。实际读取 project-manager 当前有效会话，核验原始人类 userMessage `01a1f7e0-6b8a-7711-b804-f2e9aa4519b0`（turn `01a1f7e0-6ad5-79d3-af13-29f7dcbaca53`）的成员审校及回传授权，并确认最新调度轮 completed、会话 idle 后执行。
- 实际证据范围：完整读取[最终 minboot 回执](artifacts/work-records/remove-tests-minboot-result.json)及[发布回执](artifacts/work-records/t016-chapter4-release-20261120.json)，读取[监控器原始日志](artifacts/work-records/manual-monitor-minboot-20261120.log)的启动、PC/EL3、UART 和两次复位相关内容。另以 HTTP 只读获取工程固定提交 `79d9696c1d37fcbf65724eb05a253b3168d2eab7` 的三份完整文件：`tiger.conf`、`minboot_0.1.bb`、`minboot-image.bb`，计算 Git blob 分别为 `c6c09464ba59ff7519e2e48aced41d8502d5ee30`、`9fa34e6826bf245516e66f25ab285a47060d6500`、`e8fb510246b94c58042c22deec06f98a9857ca4b`，与最终回执一致。下列 Poky 源码均固定于历史环境提交 `77d1feb37e280733684ae8a9449fb031d5d7ff40`；选定函数/片段的公开源码核查不等于取得或验证服务器当前树。

以下均由 writer 负责原稿修订；涉及实际工程选择或补证时由 project-manager 按成员 scope 协调。重叠编号供统一处理，不重复计算为互相独立的工程缺陷。

| 编号 | 位置、问题与影响 | 独立依据、建议及重叠关系 |
|---|---|---|
| R5-001 | L3～9、L54、L129～134、L755～769：入口仍是暂停冒烟和 qemuarm64，缺少从上一章 tiger/minboot 终态转入新 MACHINE 的保存、切换和恢复步骤。读者既找不到所称“原来的 qemuarm64 行”，也不能假定换名后旧目标仍可用。 | 第 4 章 L9～14、L416～460/L612～662 已给出 chapter4 detached 检出、MACHINE=tiger、minboot-image 及独立部署路径；固定工程的 [minboot 配方](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/79d9696c1d37fcbf65724eb05a253b3168d2eab7/recipes-test/minboot/minboot_0.1.bb)和[启动配置配方](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/79d9696c1d37fcbf65724eb05a253b3168d2eab7/recipes-core/images/minboot-image.bb)均限定 `^tiger$`。明确两个 MACHINE 的职责、各状态的目标/配置/产物路径、本章增量保存点及返回方法，不直接覆盖 tiger.conf 或扩大旧配方兼容性。支持 W5-001/A5-001/Q5-001/Y5-001。 |
| R5-002 | L264～277、L336～389、L512～528、L593～600：将四核、RTC、Image 和 QB 变量可读串成对现有板型的直接接通，把有界配置实验写成“平台只差内核配方”。 | 第 4 章代码、A-005 和固定 [tiger.conf](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/79d9696c1d37fcbf65724eb05a253b3168d2eab7/conf/machine/tiger.conf)只交付单核 TCG/A53、1024 MiB、ROM/raw BIOS/EL3、轮询 PL011。固定 [image.bbclass L7～25](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/classes-recipe/image.bbclass)按 IMAGE_CLASSES 引入附加类，[qemuboot L92～178](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/classes-recipe/qemuboot.bbclass)另负责生成启动配置，并有 RNG/网卡等默认参数；新 conf 中的 QB 值不会自动生成可用配套。明确本章只验证解析/依赖诊断，未来运行参数为候选；实际使用前补模型、装载/入口/DTB、所需驱动中断及完整配置/部署/helper/argv 证据。保留第 4 章现行标准 qemuboot 路线。与 W5-002/003、A5-002～004、Q5-002～004、Y5-008 重叠；不要求先实现完整 BSP 才能教配置。 |
| R5-003 | L89～108、L158、L747：查找图把 meta-yocto-bsp 的 machine 目录标成“没有”，又把常规相对路径说成唯一物理位置，把 sanity invalid 解释成尚未解析。会误导读者排查实际目录及同名文件遮蔽。 | 固定树已有 [genericarm64.conf](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta-yocto-bsp/conf/machine/genericarm64.conf)，因此该目录并非空；若本意是“没有 tiger-aarch64.conf”须明确写出。固定 [bitbake.conf L824～845](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/conf/bitbake.conf)可选 include machine 文件，[ConfHandler L70～101](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/bitbake/lib/bb/parse/parse_py/ConfHandler.py)先查包含者目录再按 BBPATH 首次命中，[sanity L840～846](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/classes-global/sanity.bbclass)另行体检。图区分搜索根、已有其他机型和目标文件命中，按实际阶段解释缺文件；include 的可缺省不等于忽略语法错误。补充 Y5-002 的实目录反例。 |
| R5-004 | L194～208、L244～260、L332、L356、L481、L748：把包含 tune 文件等同选定调优，并断言 require 链只有“两层”；默认/弱默认又只用强弱顺序解释，隐藏已有赋值和 override 的条件。 | 固定 [tune-cortexa53.inc](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/conf/machine/include/arm/armv8a/tune-cortexa53.inc)以 ?= 设置 DEFAULTTUNE；其所含 [arch-armv8a.inc L7～9](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/conf/machine/include/arm/arch-armv8a.inc)还 require arch-arm64、crc、crypto 文件，链并未到此结束。按 [BitBake 2.8 默认/弱默认与 override 规则](https://docs.yoctoproject.org/bitbake/2.8/bitbake-user-manual/bitbake-user-manual-metadata.html#setting-a-default-value)区分首个有效 ?=、可替换的 ??=、普通赋值和展开期操作；补 DEFAULTTUNE/来源及最终 flags 检查。L332 的 += 解释仅在无先前取值且早于后续 ?= 时成立，固定 bitbake.conf 支持这个条件，不应一概改错。与 Y5-003 重叠，新增“两层”反例；不用实际未执行的 override 示例冒充验证。 |
| R5-005 | L25～50、L67～73、L298～312、L326：把三个最终值当成赋值来源证明，把 ext2 当 ext4 所需能力，并让未展开的 IMAGE_INSTALL 字面串充当最终环境输出。 | [官方 features 定义](https://docs.yoctoproject.org/5.0/ref-manual/features.html#machine-features)区分硬件特性及消费者；ext2 条目指 HDD/Microdrive，不能据镜像格式推断存储已接通。固定 [core-image L75～86](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/classes-recipe/core-image.bbclass)给 CORE_IMAGE_EXTRA_INSTALL 空默认，[data.py L111～133](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/bitbake/lib/bb/data.py)输出展开值及历史；不能把配方赋值原句直接当本环境最终输出。三层分工作为维护约定保留，用变量历史追来源；硬件事实、未来 FAT/存储候选与 tar/ext4 产物选择分别说明，逐项实测回填输出。支持 Y5-004、A5-005/Q5-005/W5-008，不要求本轮交付存储。 |
| R5-006 | L479～493、L530～535、L774：把 PREFERRED_VERSION 称强制“锁定”，按文件名而非 PV 解释匹配，并承诺未来 linux-tiger 配方到位就无需再改配置。 | [PREFERRED_VERSION 官方说明](https://docs.yoctoproject.org/5.0/ref-manual/variables.html#term-PREFERRED_VERSION)按 PN/PV 匹配末尾通配，首选不可得告警；固定 [linux-yocto_6.6.bb L47～49](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/recipes-kernel/linux/linux-yocto_6.6.bb)的 PV 为 LINUX_VERSION 加 git 后缀，文件名不决定全部 PV。明确暂定 PN、首选与可复现源码版本的差别，后续按真实上游/SRCREV/patch/append/PN/PV 校准，不擅自改为 REQUIRED_VERSION 或恢复长期 fork。支持 W5-003/004、Y5-005。 |
| R5-007 | L577～584、L602、L712～716：在无可用 virtual/kernel 的状态仍要求先查该目标 PN；又断言 core-image-minimal 缺内核时 -e 必然“什么都查不出来”。两种目标/依赖状态被混为一谈。 | 独立读取固定 [cooker.py L492～558/L612～682](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/bitbake/lib/bb/cooker.py)及 [taskdata.py L327～368/L507～530](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/bitbake/lib/bb/taskdata.py)：recipe 环境路径传 allowincomplete=True，但仍须先解析出请求目标本身；后续缺依赖另有容忍分支。因此不能保证无 provider 的 virtual/kernel 有 PN，也不能仅由镜像构建缺内核推出其环境必无输出。按全局配置→实际候选/跳过原因→目标可提供时的 PN 查询分支重写；输出、诊断和 BitBake/grep 各自退出码仍需逐态实测。支持 Y5-006 及 W5-007 的条件化诊断方向；下文另说明限定。 |
| R5-008 | L465～469、L554～600、L710～718：linux-dummy 被说成永不跳过、出现就证明无人认领，固定六条 skipped 又被用作唯一缺项证明；“文件存在就是环境问题”的二分会漏掉实际可选性。 | 固定 [linux-dummy.bb](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/recipes-kernel/linux/linux-dummy.bb)可用于外部构建内核并可被显式首选，自身有 COMPATIBLE_HOST；[base.bbclass L311～327/L551～568](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/classes-global/base.bbclass)还有首选及 MACHINEOVERRIDES/host 筛选，[providers.py L218～321](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/bitbake/lib/bb/providers.py)有排序/首选路径。保留本实验中的 dummy 对照，撤去普遍“说谎”判据；诊断检查 BBMASK、可用候选、PN/PV/PROVIDES、兼容及首选来源。报错行集、任务数及多候选表现只按匹配环境实测，不强制所有版本显示六行。与 Y5-007/W5-007/008 重叠。 |
| R5-009 | L218～228、L378、L648～672、L748～751：由三个变量改变推出所有 target 任务签名全变、几小时全部重编，再由两个变量恢复保证全部缓存复原；验证范围不足以支撑结论。 | [官方签名机制](https://docs.yoctoproject.org/5.0/overview-manual/concepts.html#checksums-signatures)按任务输入及依赖决定签名，任务变化、重新执行、sstate 复用与真实编译不是一个结果。改为可能影响大量目标任务，按代表任务签名及依赖、完整配置与缓存状态说明实际范围；耗时须有对应运行依据。保留恢复错误 tune 的教学步骤，但不把两行环境值当完整签名/缓存证明。支持 W5-008/Y5-009，本轮不生成 sigdata、不删缓存或重编。 |
| R5-010 | L3、L758～776：章末 tag 收口、内部 task 07/08/09 和旧 qemu-tiger 独立仓库叙事仍在。 | D-011/D-013 已明确。移除为“完成章节”而打 tag 的步骤和对话、内部 task 编号、旧长期 fork 归属，改为自然 chapter 引用及本轮实际保存安排。正常工程提交及第 4 章真实 chapter4 发布标签用于取得同版资产，保留其技术意义。支持 W5-005，不把 D-011 扩成删除所有发布标签。 |
| R5-011 | L1/各级标题、L31～48/L93～106、L50、全章对话及 L180/L462/L312：体例与阅读组织未随已批准基线统一，新增提示等级、占位家目录和大量重复预告/长对话影响顺读。 | A-004 v0.5、D-009 和人工校审参考。统一 H1/H2/H3、正文弯引号、紧凑 - 列表及既有三级提示；代码/命令引号和真实输出空白保真。按实际环境回填路径，自绘框图检查等宽列位置，不以重排真实输出来凑齐。把每段目的、代码、观察和结论相邻组织，避免在 5.5/5.6 重复一套不带适用条件的诊断口诀。是否保留“踩坑实录”按本章目标及用户意见决定，不由第 4 章取舍自动推及全书。支持 W5-006。 |
| R5-012 | §5.1.2～5.6 的环境/错误/干跑输出，以及“真踩过”“十秒钟”“几小时”等经历和量化措辞：当前没有与冻结章、精确配置和各实验状态匹配的 D-010 原始回执，不能以静态源码和第 4 章运行证据补成已实测。 | 本轮审查与 VY5-01～09 均明确未执行。逐组保存实际执行者、正文/源码/配置版本、前提、stdout/stderr/独立退出码、预期与实际及恢复摘要；优先补入口/切回、三种 -e 查询、provider 两态、逐段变量和 tune 恢复。静态已证实错误先修订，未实测输出先标示意/待核，不反过来按现稿预写结果。用户意见及成员本轮意见汇齐后统一修订，再按影响复核；现稿不能作为已完成逐章验证的终稿。与 W5-008/Y5 的证据计划重叠，不新增提前实现完整平台的条件。 |

- **Y5-006 独立核查与分歧判断**：cooker.showEnvironment 在单目标分支调用 `buildTaskData(..., allowincomplete=True)`；后者先 `add_provider` 找请求目标并建立 runlist，再解析依赖。taskdata.add_provider 对请求目标缺 provider 仍有异常路径；add_unresolved 对后续 build 依赖缺失则检查 allowincomplete，不能等同于普通构建的递归失败传播。在配置可解析、core-image-minimal 自身可提供且没有其他导致环境生成中止的错误时，缺 virtual/kernel 本身不足以推出该镜像的环境必不输出。反之 allowincomplete 不承诺任何有错的 recipe 均能查询成功，也不保证无诊断或退出 0；源码已有事件/错误路径，具体结果须在固定环境实测并分别保留 stdout、stderr 和退出码。本轮未执行三种 bitbake -e 或管道。**Y5-006 与 W5-007 要求提供查询分支的修订方向无实质分歧；W5 引用正文“缺内核会截断目标查询”的依据须限定目标和阶段，正文 L577/L583/L715 的绝对断言应修订。** 不以本结论代写 writer 接受或专业成员复核。
- 源码身份与限制：本轮取得的 cooker.py SHA-256 为 `2396bca873f2dbe680a455fc77cb4194086383060464c965f395a50d5e2e8c24`，taskdata.py 为 `7b44e47752848fb655ff9471aa6047b423cb06c6c44d5fbafb3211b92d4cdf7a`，qemuboot.bbclass 为 `87d8cc1bcb8db862ae9a80f53c685e61b750867060fb563804a92bf1dedde01f`，与前一专业记录一致；直接读取的是上述函数及关联片段，并非完整源码树。另核对 linux-yocto_6.6.bb 的 devupstream 派生及 PN/PV，正文关于派生变体来源的方向有据，不因此把六条诊断原文或实际候选集合记为本轮已验证。
- 覆盖与未覆盖：已覆盖独立全章技术/教学/体例审校、第 4→5 章前置、固定文件的配方兼容与 qemuboot 链、搜索/包含/赋值、features/版本/provider/查询控制流及证据边界。未 SSH、未重试前一 QEMU 成员的连接，未核验声明的 `tiger:/home/oops/workspace/meta-tiger` 当前 HEAD/分支/工作树、Poky checkout、持久源码或二进制；公开提交和历史回执不替代该核验。未运行 BitBake、QEMU、runqemu、构建/模型测试、故障或模拟配置实验，未重审全部历史日志，未验证全部字体/渲染器或真实读者学习效果。D-010 实测、修订稿与用户通读仍待后续；以上缺口限制本轮结论，不阻止交付有据的 revise。
- 记录校验：框架只读校验通过（24 个角色、50 份技能、1 个实际项目、753 处本地链接），`git diff --check` 通过；按 T-018 本人小节前后边界比较，其余内容逐字相同，12 个问题行编号唯一连续，仅 TASKS 变化。结束时书稿工作树干净，HEAD、第 5 章 blob/SHA-256 与第 4 章批准 blob 均保持冻结值。这些是治理及版本检查，不是本章 BitBake 实验或工程运行验证。
- 交付边界：只更新本小节，保留冻结正文、工程、配置、设计、其他成员意见、PM 协调及整体状态；不恢复 T-016、不启动 T-017。完成本小节边界、编号、冻结版本和治理检查及必要本地提交后，按已核验的人类授权向 project-manager 回报并立即停止，不通知其他成员或开始统一修订。

#### project-manager 的协调核对
- 2026-11-20：收到并核对 writer 自查回报。提交 `2477e0e` 仅修改本人小节，与报告的 8 项及未覆盖范围一致；OPC/书稿工作树干净，冻结正文提交、blob、SHA-256 未变，writer 会话已 idle。此项仅确认自查交付与范围，不替专业成员复核技术结论；下一步调度 architect。用户意见尚待提交，未开始统一修订。
- 同日：收到并核对 architect 回报。提交 `cdefa7b` 仅修改本人小节，5 项问题、依据与未覆盖范围已署名；冻结正文与工作树检查一致，architect 会话已 idle。架构意见保留已批准最小平台及后续首次使用门槛，未要求本轮提前实现完整平台；下一步调度 qemu-engineer。此项不代表 PM 复核模型实现或实测，正文继续冻结。
- 同日：收到并核对 qemu-engineer 回报。提交 `3501adc` 仅修改本人小节，5 项及其保存证据/官方资料依据已署名；正文版本与两个工作树检查通过，成员会话已 idle。模型边界与 W5/A5 未报告实质分歧，补充严格 1024 MiB、输入拒绝及 raw/EL3 与 Linux 入口差异；这些是专业成员对既有证据的审查，不是本轮运行结论。SSH 受阻及 D-010 未覆盖项继续保留，下一步调度 yocto-engineer。
- 同日：收到并核对 yocto-engineer 回报。提交 `f4c2fad` 仅修改本人小节，9 项问题及 9 组待实测计划已署名，冻结正文和工作树检查通过，成员会话已 idle。公开固定提交的文件核对未冒充服务器当前 checkout；Y5-006 对 `-e` 目标可提供性、依赖不完整及 allowincomplete 的源码限定，交 reviewer 独立核查后统一整理，不把源码推断记为命令实测。下一步调度 reviewer，正文继续冻结。
- 同日：收到并核对 reviewer 回报。提交 `18091d6` 仅修改本人小节，12 项及实际依据、未覆盖范围已署名；冻结第 5 章提交/blob/SHA-256 和第 4 章批准 blob 均未变，工作树干净，reviewer 会话已 idle。R5-007 已独立核查 Y5-006 并解释 W5-007 的限定，未报告修订方向的实质分歧；R5-003/004 另补目录已有 genericarm64.conf、tune 包含链超过“两层”的具体依据。此核对不代作者接受意见，不替专业成员执行实测。

##### 本轮协调汇总与后续条件（project-manager，2026-11-20）
- 协调结论：本轮五位成员已依次交付正式记录并回消息，PM 已逐一核对身份、受评版本、提交范围和停止状态，完成意见覆盖及依赖检查。全部专业/独立评审及作者自查均为 revise；未新增 PM 独立技术问题，不把协调检查签作技术通过。原署名结论和问题编号全部保留，后续可合并处理同类问题，但须按原编号逐项回复、由实际评审者复核。

| 归并事项 | 原意见映射 | 统一处理方向与边界 |
|---|---|---|
| 第 4→5 章起点与两个 MACHINE | W5-001、A5-001、Q5-001、Y5-001、R5-001 | 说明 tiger/minboot 终态、新 BSP MACHINE 的职责与配方兼容性、切换/恢复及增量保存位置，保留上一章可用路线。 |
| 当前平台与未来 BSP、QB 生成和消费 | W5-002、A5-002～005、Q5-002～005、Y5-008、R5-002 | 将当前单核/严格 1 GiB/raw BIOS/EL3/轮询 UART 与未来四核、RTC、Image/DTB、存储及启动链分开；QB 查询不代替生成/部署/helper/模型支持。配置解析教学可独立成立，本轮不要求先实现完整平台。 |
| 查找、包含、调优与赋值前提 | Y5-002/003、R5-003/004 | 修正搜索根和同名首命中、include/sanity 时序、目录已有其他 machine、tune 包含层次、DEFAULTTUNE 与 ?=/??=/override 条件，保留有条件成立的 += 解释。 |
| 职责分层、feature、格式和输出来源 | W5-002/008、A5-004/005、Q5-004/005、Y5-004、R5-005 | 将维护职责与赋值来源区分，硬件事实/候选 feature/产物格式分别说明，以真实展开和变量历史回填输出，不用 ext4 产物证明板级存储已具备。 |
| 首选版本、provider 及查询状态 | W5-003/004/007、Y5-005～007、R5-006～008 | 说明暂定 PN/PV、首选与源码锁定、候选可选性及 dummy 的适用条件；按 Y5-006/R5-007 区分目标自身不可提供与依赖不完整，实际输出及独立退出码待实测，不保证带目标查询必成功或必失败。 |
| 签名/缓存断言与 D-010 证据 | W5-008、Y5-009、R5-009/012、VY5-01～09 | 收窄“全部从头重编/全部恢复/亲历耗时”等断言；九组计划全部未执行。先校准教学输入与预期，再在匹配的获准环境逐项保存命令、原始输出、退出码及恢复证据，不按旧稿预写结果。 |
| 体例、内部工作流与跨章仓库口径 | W5-005/006、R5-010/011 | 按 A-004/D-009/D-011/D-013 统一标题、引号、列表、路径和提示，移除内部 task/章末 tag/旧独立 fork 叙事；保留实际 chapter4 配套标签的技术意义，自绘图与真实输出分别处理。 |

- 专业限定：采用 Y5-006 与 R5-007 已记录的条件化修订方向；W5-007 要求补充查询分支的方向保留，其援引旧正文的“缺内核截断目标查询”须限定目标和阶段。PM 只归集实际专业意见，不独立裁定未执行实验的结果；后续若实测不同，按证据补问题及复核，不覆盖本轮历史。
- 当前下一位：用户按 D-007 提交通读意见或明确本轮无新增意见。在此之前不派 writer 改稿；正文保持本轮冻结值。用户反馈齐备后，由 PM 衔接 writer 统一处理上述原编号并形成稳定修订稿，再落实 VY5 真实环境核验和各专业成员按影响复核，最后等待用户定稿确认。
- 环境与范围条件：QEMU 成员本轮 SSH 连接被拒，其他成员未冒充重试或服务器核验；后续实测前须取得可访问、获准且版本匹配的声明工作区。公开固定源码及历史回执可支持本轮有界审查，不能填作新构建/运行结果。正文和工程均未修改，WORKSPACE revision 不变；T-017 的全书统稿范围继续保留，第 5 章未来实际修订提交再回传，不并行启动其分支。
- 汇总校验：五位原署名小节、T-018 之前的历史任务及记录模板逐字保留；实际问题行编号唯一连续，8+5+5+9+12=39，VY5 计划 9 组；五个成员会话最终均 idle / completed。框架只读校验通过（24 角色、50 技能、1 实际项目、753 处本地链接），差异空白检查通过，本轮新增范围无 merge commit；以上均为治理与版本检查，不是章节实验。
- 完成范围：用户本次要求的成员串行 review、每位回报及 PM 接续调度/汇总已完成；本章修订、D-010 实测、意见复核、最终批准及合入清理均未完成，T-018 保持 in_progress。本轮不继续唤醒其他成员或自行启动下一阶段。

#### 用户通读意见（2026-11-20）

- 来源为用户在 project-manager 会话提交的第 5 章通读意见，按冻结正文 Git `619c4efcd57a08818572f360b61b97abe2462ed0` 定位。project-manager 核对第 4 章定稿文本，以下交 writer 随本轮意见统一处理。

| 编号 | 位置与用户意见 | 核对依据与修订方向 |
|---|---|---|
| U5-001 | L3，章首回顾。用户指出 `qemu-system-aarch64 -machine tiger -display none -S` 似乎不是上一章实际运行的命令。 | 第 4 章 §4.3.4 已用 `MACHINE=tiger` 构建 `minboot-image`，通过 `runqemu "$PWD/tmp/deploy/images/tiger/minboot-image-tiger.qemuboot.conf" nographic nonetwork` 启动裸固件并看到 UART 输出。§4.6.1 才通过 `qemuparams=-S` 暂停 CPU 以观察启动。第 5 章回顾应承接实际启动结果，命令可回指上一章。关联 W5-001、A5-001、Q5-001、Y5-001、R5-001。 |
| U5-002 | L3，用户明确指出“chapter 4 的 tag 也打完了”这半句没必要提。 | 删去章首这句流程描述。第 4 章用于取得配套工程的 `chapter4` 标签仍按实际用途引用。关联 W5-005、R5-010 与 D-011。 |
| U5-003 | L5，达哥开场说“QEMU 准备好了，但 Yocto 还不知道我们要给谁构建”，用户指出这句与上一章接不起来。 | 上一章的 Yocto 已经使用 `MACHINE=tiger` 构建并启动最小裸固件，结尾明确下一章转向完整 BSP 的 `MACHINE=tiger-aarch64`。开场先交代旧配置的用途，再说明为何另写 `tiger-aarch64.conf`，与 U5-001 一并处理。关联 W5-001、A5-001、Q5-001、Y5-001、R5-001。 |

- 同日用户明确要求先结合第 4 章优化并保存第 5 章衔接。project-manager 据此在 `D:/book-yocto` 的 `feature/t-018-chapter5-revision` 保存局部草稿，落实 U5-001～U5-003。同步校准 `tiger` → `qemuarm64` 对照 → `tiger-aarch64` 的操作顺序、当前单核裸固件与后续 BSP 的参数边界，以及新增配置的保存和恢复方式，并移除章末打标流程。
- 根据用户后续通读意见，删去第 5 章开头重复预告机型对照、切换和裸固件复跑的说明段。操作说明放在各自步骤处。
- 根据用户后续通读意见，第 5 章标题统一为 H1/H2/H3。5.1.1 改为直接说明机型、发行版与镜像配方的职责，Fig-5-1 重排为固定列宽的等宽框图。原 5.1.3 的必要内容并入 5.1.2，相关后续章节已同步回指。
- 随本轮落实 D-017，书稿中移除 15 个独立“踩坑实录”小节、17 处章末“延伸阅读”及尾声的推荐书目。已调整小结节号并清理回指。本机示例的 51 处构建初始化改成第 4 章的一行写法，统一具体主机文件位置与路径标签。CI 示例使用其工作区变量计算脚本与构建目录路径。
- 验证：第 4 章与获批正文一致，首轮受评第 5 章仍可用原提交与 blob 定位。当前第 5 章草稿 SHA-256 `fb70028b6af03c12536e9a303c9eb3a21be764d3d237863eb591425c782a2231`。已检查 23 份书稿 Markdown 的围栏、废弃小节回指与文件路径标签，并核对 Fig-5-1 的列位置。第 5 章及包含新初始化命令的 61 个 Bash 代码块通过语法检查。草稿尚未提交或推送，未运行 BitBake 或 QEMU，后续通读、实测和复核继续按任务安排。

### 统一修订、实测与复核安排（2026-11-21）

- 授权：用户要求 project-manager 接续调度成员、逐位收取执行回报，要求复用第 4 章修改经验，明确实验可在 `ssh tiger` 上执行，并确认由当前项目经理会话接管、原会话保持停止。本轮以已登记的用户通读意见及五份首轮成员意见为修订输入，最终版本仍由用户确认。
- 接续基线：OPC `feature/book-yocto/t-018-chapter5-revision@abad81514bcb55904849a1723a00340d091f5617`；书稿 `D:/book-yocto` 的 `feature/t-018-chapter5-revision@619c4efcd57a08818572f360b61b97abe2462ed0`。保留已保存的第 5 章草稿（SHA-256 `fb70028b6af03c12536e9a303c9eb3a21be764d3d237863eb591425c782a2231`）及其他章节已登记的 D-017 改动。正式受评版本在作者交付后固定。项目经理只读核对 `tiger:/home/oops/workspace/meta-tiger` 为干净的 `main@79d9696c1d37fcbf65724eb05a253b3168d2eab7`，Poky 为 `77d1feb37e280733684ae8a9449fb031d5d7ff40`，实测阶段由执行者复核。
- 写作与实测要求：依据 [第 4 章人工校审经验](artifacts/work-records/t016-chapter4-manual-review-style.md)、A-004 v0.5、D-017。按读者实际操作顺序组织正文，将配置或命令、解释、观察对象及结果放在同一处，使用可取得的工程资产、统一的一行初始化命令和实际绝对路径。清理重复预告，检查围栏、等宽图表和跨章回指；真实输出保留原文。保持第 4 章 minboot 路线可复现，说明两个 MACHINE 的用途与切换恢复。实测按 D-010 和 VY5-01～09 保存环境、命令、输出、独立退出码和恢复证据，遵循 D-015。
- 串行顺序：① writer 接续草稿，处理已登记意见并以原编号记录处理与待证项，交付稳定修订稿；② architect 核对平台契约及阶段边界；③ qemu-engineer 核对模型参数、最小启动和运行前提；④ yocto-engineer 在 `tiger` 上执行适用试验并交付证据，标识未执行或受阻项；⑤如需回填或纠正，writer 汇集本轮专业结果统一更新；⑥ reviewer 对固定版本连同实测证据独立复核。按实际变更安排必要复核，再交用户确认定稿。
- 调度与回报：项目经理一次只通知一位。成员完成本阶段后回报项目、任务、成员 ID、受理版本、交付版本或文件位置、处理的问题编号、结论、证据与未覆盖项，随后停止。项目经理核对回执、版本和停止状态后再通知下一位。

### writer 统一修订回执（2026-11-21）

- 作者与任务：`book-yocto / writer`，T-018 统一修订。已交付固定修订稿，供平台、模型及实际环境核对。T-018 继续为 `in_progress`，后续以实测、复核和用户定稿闭环。
- 接续草稿：书稿仓库 `git@github.com:yinzhongkai/book-yocto.git`，本机 `D:/book-yocto`，分支 `feature/t-018-chapter5-revision`。从 `619c4efcd57a08818572f360b61b97abe2462ed0` 接续，按路径逐项核对 20 份已登记 Markdown 的增删、删除的小节或相关路径/初始化改动及 SHA-256；第 5 章接续 SHA-256 为 `fb70028b6af03c12536e9a303c9eb3a21be764d3d237863eb591425c782a2231`。接续草稿独立保存于本地提交 `caacc12602ca4ccdfb196db45808985f0f2e687c`。
- 固定修订：提交 `96d127f0bc51478c9e2c3067a36afd3c4a749b5e`，路径 `yocto/task06-5-写第一份MACHINE配置.md`，Git blob `0180983dd2fd062e1b12b36e2488d24288d19757`，本机文件 SHA-256 `27b9d7661b6568682ce872b86c6411cfc3a1b7d1b10563927aaec187cd9130ba`，306 行。该提交只改第 5 章。其余 19 份接续变更仍与基准提交一致，第 4 章批准 blob 仍为 `b1311b25af54c4b0f03b5bdada1b193de67b487e`。未跟踪的 `yocto/debug.log` 仍在工作树，未读或暂存。两笔书稿提交留在本地 feature 分支。
- 自查证据：`git diff --check` 通过。正文 22 个标题、24 组围栏及内部节号回指通过静态检查；15 个 Bash 块通过 `bash -n`，两幅等宽图的边框、竖线和汇合点已核对。文件路径注记均为绝对路径，全章只保留一处构建环境初始化命令。对照第 4 章定稿核对串口标记逐字一致。本轮未 SSH、运行 BitBake/QEMU、验证真实构建配置或取得第 5 章新输出。
- 处理依据：D-007/D-010/D-011/D-013/D-014/D-016/D-017、A-003、A-004 v0.5、A-005 v0.2、第 4 章人工校审参考及固定配套版本。机制说明采用首轮已核对的锁定源码依据；本轮另核对 [BitBake 2.8 赋值说明](https://docs.yoctoproject.org/bitbake/2.8/bitbake-user-manual/bitbake-user-manual-metadata.html)、[Yocto 5.0 机型特性表](https://docs.yoctoproject.org/5.0/ref-manual/features.html#machine-features)、固定 [bitbake.conf](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/conf/bitbake.conf) 与 [linux-dummy 配方](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/recipes-kernel/linux/linux-dummy.bb)。
- 作者取舍：把首选提供者和版本移为临时对照输入，实验后撤回，再提交机型文件。保留第 4 章真实配套标签的取件入口及第 5 章实验文件的普通 Git 提交。正文保留对后续 BSP 的配置和接口说明，当前可执行判据限定为配置与依赖诊断。各章的范围和后续工程选择按已有安排交专业成员核对。

| 原编号 | 本稿处理及待证项 |
|---|---|
| U5-001 | 章首承接第 4 章真实的 `minboot-image` 和 `runqemu` 裸固件启动。§5.6.1 回指第 4 章 §4.3.4，复跑待 VY5-01。 |
| U5-002 | 删去章首“打完标签”和本章章末打标流程。§5.1.2 保留工程取件用途。 |
| U5-003 | 章首交代 Yocto 已使用 `tiger`，再引出后续 BSP 机型 `tiger-aarch64`。 |
| W5-001 | §5.1.2、§5.2.3、§5.3.2、§5.6.1 明确 `tiger` → `qemuarm64` → `tiger-aarch64` 的起点、实验分支和恢复，待 VY5-01。 |
| W5-002 | §5.4 把串口裸固件、QEMU 参数、未来 Linux/RTC/存储分别交代，待 VY5-04/08/09。 |
| W5-003 | §5.5.2 把 `linux-tiger` 限为临时 PN，后续按真实上游与 patch 确认，待 VY5-06/09。 |
| W5-004 | §5.5.2 改用首选 PV、末尾通配及源码锁定的表述，待 VY5-06。 |
| W5-005 | 清理内部编号、旧长期 QEMU fork 及章末打标，保留有技术用途的 chapter4 配套资源和普通提交。 |
| W5-006 | 保留用户已确认的 H1/H2/H3 和职责分图，落实弯引号、紧凑列表、绝对路径、等宽列和原有提示体例。 |
| W5-007 | §5.5.3 按全局、候选、目标可提供性分步诊断，保存三种环境查询和干跑各自结果，待 VY5-05。 |
| W5-008 | 去除未经验证的亲历、任务数、候选行集和耗时。§5.3.2、§5.5.3 显式列出签名、查询及结果待核。 |
| A5-001 | 明确两种 MACHINE 的身份、对照目标和保存点。原配置及部署路线复跑待 VY5-01。 |
| A5-002 | §5.4.3 使用当前单核 Cortex-A53 和固定 1024 MiB，四核与唤醒归后续契约，待 VY5-08/09。 |
| A5-003 | §5.4.1/5.4.3 区分 EL3 raw BIOS 路线和未来 Linux Image/DTB/PL011 驱动，后续接入待 VY5-09。 |
| A5-004 | §5.4.2 只声明本配置的 `serial`，RTC 留至对应实现与验证，待 VY5-04/09。 |
| A5-005 | 区分 ext4/tar 产物与存储接口，保留 SPI NAND 首次读取 BL2/FIP 的前置门槛，待 VY5-04/09。 |
| Q5-001 | 校准从 chapter4 配套检出、`tiger` 部署目录和 minboot 到新配置的步骤；原路线恢复待 VY5-01。 |
| Q5-002 | §5.4.3 写明实际模型的单核和 RAM 约束，保留 TCG，查询待 VY5-08。 |
| Q5-003 | 区分 raw BIOS、安全 EL3、宿主复位与未来 Linux 入口、DTB 和客户机复位，待 VY5-08/09。 |
| Q5-004 | 当前配置未声明 RTC，未来启用依实际模型和驱动，待 VY5-04/09。 |
| Q5-005 | §5.4.2/5.4.3 区分产物格式和存储能力；把控制器、实际 CS 与固件读取列为后续前置，待 VY5-09。 |
| Y5-001 | 保留 `tiger.conf` 与 minboot 配方兼容边界，交代三机型和恢复路线，待 VY5-01。 |
| Y5-002 | §5.2 区分先查包含者目录、随后查 BBPATH、首命中、缺文件和 sanity；实际命中及退出码待 VY5-02。 |
| Y5-003 | §5.3/5.4.2/5.5.2 补齐 DEFAULTTUNE、普通/默认/弱默认、覆盖项与条件化 `+=`，待 VY5-03/04。 |
| Y5-004 | §5.1.2 查变量来源与真实展开，§5.4 区分 feature、驱动、产物格式，待 VY5-01/04。 |
| Y5-005 | §5.5.2 按 PN/PV 解释首选版本与暂定实验，实际版本和选择待 VY5-06。 |
| Y5-006 | §5.5.3 区分目标自身不可提供与配方可选但下游依赖缺失，分别留 stderr/stdout 与退出码，待 VY5-05。 |
| Y5-007 | §5.5.1/5.5.3 按 BBMASK、MACHINEOVERRIDES、PROVIDES、兼容和首选原因诊断；不预填候选与任务数，待 VY5-05。 |
| Y5-008 | §5.4.3 交代 qemuboot 生成/部署、helper 与实际 argv 的前提，保留上一章标准类路线，待 VY5-08。 |
| Y5-009 | §5.3.2 分开讨论任务签名、缓存复用和真实重编。覆盖范围及变化待 VY5-07。 |
| R5-001 | §5.1.2/5.6.1 交代起点、保存和切回；原配方只适用 `tiger`，实际恢复待 VY5-01。 |
| R5-002 | §5.4.3 限定为配置查询和依赖实验，写出今后启动所需生成、部署、模型和二进制条件，待 VY5-08/09。 |
| R5-003 | §5.2 补 `genericarm64.conf` 反例、BBPATH 优先级及机型体检，待 VY5-02。 |
| R5-004 | §5.3.1 补包含链，校准调优默认和值覆盖，保留 `+=` 的有条件解释，待 VY5-03/04。 |
| R5-005 | §5.1.2 明确 IMAGE_INSTALL 用展开值，§5.4.2 不用 ext2 声明解释 ext4 产物，待 VY5-01/04。 |
| R5-006 | §5.5.2 用 PV 解释首选，后续用真实配方校准 PN/PV 与源码，待 VY5-06。 |
| R5-007 | §5.5.3 采用 Y5-006/R5-007 的条件化诊断，保存各查询和计划的独立结果，待 VY5-05。 |
| R5-008 | §5.5.1/5.5.3 区分解析、屏蔽、跳过和选中，保留 dummy 用途和宿主兼容条件，待 VY5-05。 |
| R5-009 | §5.3.2 去掉“全部重编/全部恢复”和耗时承诺，改用代表任务签名与 sstate 证据，待 VY5-07。 |
| R5-010 | 删除旧独立仓库、对读者无用的内部编号和章末标签流程。 |
| R5-011 | 标题、引号、等宽图、路径、代码块位置按批准体例和第 4 章经验调整，沿用接续稿对已确认专栏的删除。 |
| R5-012 | 只引用第 4 章已核验的一行串口输出；本章未取得的结果保留待核，见所有 VY5 项。 |

- 跨章回指待协调：书稿 `yocto/task17-16-发布与合规交付.md:193` 仍引用“15.8 章末”，现有第 15 章小结编号为 15.7。该句在接续草稿前已存在，保留现状，由项目经理按 D-017 衔接核对。

#### 交给 Yocto 实测的命令与状态

所有 VY5 项本阶段均未执行。后续用授权的 `tiger` 环境复核声明工程版本、锁定 Poky/BitBake/layer、可用空间和构建路径。保存初始 `local.conf`、实验机型文件及原 `tiger.conf`/minboot 配方摘要，按状态记录命令、stdout、stderr、独立退出码、前提和恢复。按 D-015 保留持久 QEMU 源码和 Git 历史。

| 编号 | 后续输入、命令与判据 |
|---|---|
| VY5-01 | §5.1.2/5.6.1。按 `tiger` → `qemuarm64` → `tiger-aarch64` → `tiger` 记录 `bitbake-getvar --value MACHINE`、`bitbake -e` 和 `bitbake -e core-image-minimal`；对照三类变量来源和根目录。逐字恢复 `local.conf` 并核对旧配方/配置摘要；在已获准恢复验证的执行范围内复跑 `bitbake minboot-image` 和 chapter4 已发布启动命令，记录 UART 和实际退出。 |
| VY5-02 | §5.2。用 `bitbake-layers show-layers`、可解析状态的 `bitbake -e` 记录 BBLAYERS、BBPATH 及首个命中；新文件缺失时执行 `bitbake -n core-image-minimal`，记录诊断原文与退出码。恢复受控同名/缺文件实验，确认实际来源。 |
| VY5-03 | §5.3.1/5.3.2/5.5.2。在隔离增量中核对 `include`/`require` 的缺文件与语法错误，比较已有 DEFAULTTUNE、重复默认与覆盖项，使用 `bitbake -e` 及目标配方环境记录 DEFAULTTUNE、TUNE_FEATURES、TUNE_CCARGS、TUNE_ARCH、PACKAGE_ARCH、OVERRIDES 和赋值历史，恢复原输入。 |
| VY5-04 | §5.4.1/5.4.2。查询 MACHINE_FEATURES、IMAGE_FSTYPES、KERNEL_IMAGETYPE、SERIAL_CONSOLES 的最终值。用 `git grep` 和实际配方环境核对特性消费者，分别验证已有/未有普通值时的 `+=`、前导空白及后续默认。Linux 登录和存储运行需等相应接口。 |
| VY5-05 | §5.5.1～5.5.3。保留无临时首选和追加暂定 `linux-tiger` 两态，记录实际全局偏好、BBMASK、兼容候选及跳过原因。分别执行 `bitbake -e`、`bitbake -e core-image-minimal`、`bitbake -e virtual/kernel`、`bitbake -n core-image-minimal`；筛选输出时另记 `grep` 状态。撤回两行后重查原值。 |
| VY5-06 | §5.5.2。用 `bitbake-layers show-recipes` 和可提供配方的 `bitbake -e` 核对实际 PN/PV。等真实候选或获准的隔离机制用例具备后，比较可匹配／不可匹配的首选版本、告警及实际选择；同步核对上游提交或校验和与 patch。 |
| VY5-07 | §5.3.2。获准后用 `bitbake -S none` 对代表任务保存 A53/A57/恢复三态签名，并用 `bitbake-dumpsig`、`bitbake-diffsigs` 核对依赖。真实任务、setscene 和编译另取证；保留缓存并核对恢复字节及签名。 |
| VY5-08 | §5.4.3。读 QB 变量、IMAGE_CLASSES 与实际继承。现稿的新机型只做解析；具体运行对象获准后，再核对 do_write_qemuboot_conf／do_deploy、实际 `.qemuboot.conf`、产物、helper 路径及摘要、完整 argv，排除宿主 QEMU 回退或未支持的默认设备。 |
| VY5-09 | §5.4.3/5.5.2。等待真实内核提供者与后续平台契约，锁定 PN/PV/配方上游/补丁，按首次使用阶段验证 Image/DTB/入口、串口所需驱动及 SPI NAND/TF-A 读取接口。当前配置解析可先独立验证。 |

下一位按已登记顺序为 `architect`，输入为上述固定书稿及 A-005 v0.2 / D-014、D-016 的 chapter4 正文和配套工程边界。随后由项目经理衔接 QEMU 专业核对与 Yocto 实测；原编号的复核结果留给实际核对人记录。

### architect 的统一修订稿复核（2026-11-21）

- 复核人：`book-yocto / architect`。结论：**revise**。A5-002、A5-003、A5-004 的正文问题已解决。A5-001 的首次阅读路径已对齐，第 5 章续做时对同名机型配置的处理仍需补足。A5-005 已修正存储能力表述，首次读取 SPI NAND 的验收输入仍需明确。两处文稿修订可在后续专业核对和实测安排中汇集处理。
- 固定版本：书稿 `D:/book-yocto`、`feature/t-018-chapter5-revision@96d127f0bc51478c9e2c3067a36afd3c4a749b5e`，`yocto/task06-5-写第一份MACHINE配置.md`，Git blob `0180983dd2fd062e1b12b36e2488d24288d19757`，工作树 SHA-256 `27b9d7661b6568682ce872b86c6411cfc3a1b7d1b10563927aaec187cd9130ba`，306 行。已核对书稿远端地址、分支、HEAD、main 祖先及正文摘要。第 4 章仍为 D-016 批准的 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`。OPC 起点 `84cb94de1e906d187359da004d88060766d5f5a3`，`project/book-yocto` 为其祖先。书稿已跟踪文件干净，既有未跟踪 `yocto/debug.log` 未读、未暂存。
- 核对依据：刷新 TEAM、本人及项目经理配置、WORKSPACE、角色和技能引用，以 Git 内容比较确认根规则、角色及四项技能正文未变。读取 T-018 最新安排、作者交付和原 A5 意见，完整读取固定第 5 章，核对固定第 4 章 §4.1、§4.2、§4.3.4、§4.5、§4.6 和结尾。依据 [A-005 v0.2](artifacts/A-005-tiger-platform-design.md) 与 D-014 的最小平台边界，以及 D-016 的最终实现。按[第 4 章人工校审参考](artifacts/work-records/t016-chapter4-manual-review-style.md)核对取件、初始化、操作顺序、配置与观察点。本轮采用[配套发布回执](artifacts/work-records/t016-chapter4-release-20261120.json)固定 `chapter4 → 79d9696c1d37fcbf65724eb05a253b3168d2eab7`，以[既有构建和复位回执](artifacts/work-records/remove-tests-minboot-result.json)界定已证实的 minboot 行为。

| 原编号 | 修订稿位置与结果 | 剩余输入和处理人 |
|---|---|---|
| A5-001 | **部分解决。** L3–7、L37–59、L125–136、L265–300 已按第 4 章 §4.1、§4.3.4 和章末接续。从 `chapter4` 的 `tiger` 和 minboot 出发，经 `qemuarm64` 对照转入 `tiger-aarch64`；新配置有本地保存点，复跑回到 `tiger` 的部署目录。L94–106 遇到已有同名配置时只要求保留原内容，随后仍走“机型文件缺失”演示。已有文件命中时将观察到另一种状态，而且 L125–136 允许复用已有分支。 | writer 明确只在所有搜索根均无匹配时执行缺失演示。续做时跳过该演示，确认命中的是预期文件后接续；确认恢复备份对应本次开场的 `tiger` 配置。yocto-engineer 在 VY5-01/02 保留实际命中、切换和恢复证据，并按 chapter4 的原目标、配置路径和 UART 标记复跑。 |
| A5-002 | **已解决（正文）。** L178–185、L192–194 的 TCG、单核 Cortex-A53 和固定 1024 MiB 对齐第 4 章 L91–99、L693–698 与 A-005 §3。`?=` 说的是配置默认值，模型仍检查核数和 RAM。四核只列为后续首次使用前需确认的能力。 | qemu-engineer 核对固定模型的实际参数、允许的核数和内存；后续如启用四核，先确认拓扑、次核入口和唤醒、适用的 PSCI 通道、每核中断及复位。新机型的变量与启动器实际消费按 VY5-08 的适用范围取证。 |
| A5-003 | **已解决（正文）。** L154–160、L192–194、L209–221、L304–306 区分安全 EL3 的 ROM/raw BIOS、轮询 PL011 和宿主复位，与未来 Linux Image、DTB、登录设备及客户机复位。当前配置没有 `QB_DEFAULT_KERNEL=Image` 的启动承诺，`linux-tiger` 明示为临时 PN，旧 `minboot-image` 沿用已发布的标准 `qemuboot` 路线。 | 首次实际启动 Linux 前，由对应工程成员按 VY5-09 提供真实 PN/PV、上游和 patch、选定启动路径、Image/DTB 的装载地址与入口/异常级、串口描述和驱动。后续以实际 `.qemuboot.conf`、helper 二进制、完整 argv 和运行证据确认接通。 |
| A5-004 | **已解决（正文）。** L164–170、L192–194 只声明当前有依据的 `serial`，RTC 留到后续。第 4 章 §4.2 的三个实际地址窗口及 A-005 §4.1a 的 RTC 预留支持这一边界。 | VY5-04 核对 `serial` 在锁定层中的消费者。若后续启用 RTC，由工程成员先落实模型、时钟、中断、复位、设备描述和驱动，再验证运行。 |
| A5-005 | **部分解决。** L164–170 已将 tar/ext4 解释为产物格式，删除 ext2/FAT 能力暗示。L194 正确把前置条件放在首次读取 BL2/FIP 之前，但只列控制器、片选和固件读取路径。遗漏 A-005 §6/§7.1 明确要求的芯片最小读模型、后端镜像布局及读出字节的对账判据。 | writer 在 L194 补明首次使用门槛。qemu-engineer 与 yocto-engineer 在采用 SPI NAND 的章节分别给出主控/实际片选/芯片读模型与 TF-A IO/后端镜像布局，并保留读出数据和输入镜像一致的证据，按选型核对 ECC 与坏块处理。若初次 TF-A 实验用其他介质，注明该实验覆盖的介质。第 5 章解析实验可独立验证。 |

- 覆盖边界：此次为固定书稿与既有证据的静态架构核对。未 SSH、未核验服务器当前检出、未执行 BitBake、QEMU、runqemu 或 VY5-01～09，未改书稿、设计、工程或其他成员记录。第 4 章冷启动、两次宿主复位与 UART 结果来自既有证据。调度和回报依据为当前项目经理会话中核对过的用户原始授权，后续由项目经理衔接。

### qemu-engineer 的统一修订稿复核（2026-11-21）

- 复核人 `book-yocto / qemu-engineer`，结论 **revise**。Q5-003、Q5-004 的正文问题已解决。Q5-001 的首次阅读路径已对齐，续做路径仍需补明；Q5-002 的 CPU/加速器和固定内存已校准，仍需补 RAM 热插拔边界；Q5-005 的产物与存储表述已修订，首次读取的验收条件仍需补齐。
- 固定版本为 `D:/book-yocto` 的 `feature/t-018-chapter5-revision@96d127f0bc51478c9e2c3067a36afd3c4a749b5e`，路径 `yocto/task06-5-写第一份MACHINE配置.md`，blob `0180983dd2fd062e1b12b36e2488d24288d19757`，工作树 SHA-256 `27b9d7661b6568682ce872b86c6411cfc3a1b7d1b10563927aaec187cd9130ba`，306 行。第 4 章仍为 D-016 批准的 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`。已核对书稿远端地址、分支、HEAD、main 祖先及正文摘要，已跟踪文件无改动，既有未跟踪 `yocto/debug.log` 未读、未暂存。OPC 起点 `19be2e2499483e1ca141d47caf9dde3a39dc116a`，`project/book-yocto` 为其祖先。
- 已刷新 TEAM、本人及项目经理配置、WORKSPACE、任务安排与相关决定，以 Git 内容对比核对根规则、角色、三项有效技能及相关成果。已从当前项目经理会话 `01a1f978-4a24-7453-ad19-baaf25561235` 核验用户原始调度与逐人回报授权 `01a1f9aa-0c3c-7e61-9bd6-00857fe28dba`、本轮接管确认和 `tiger` 实测地点授权，并核对项目经理已交出仓库执行。
- 实际读取固定第 5 章全文、第 4 章 §4.1、§4.3.4、§4.5.2～4.5.3、§4.6.2～4.7，及作者交付、架构复核、A-005 v0.2 最小平台及首次使用契约和[第 4 章人工校审参考](artifacts/work-records/t016-chapter4-manual-review-style.md)。在 `tiger` 只读核对干净的工程 `main@79d9696c1d37fcbf65724eb05a253b3168d2eab7`、本地 `chapter4` 解引用为同一提交、Poky HEAD `77d1feb37e280733684ae8a9449fb031d5d7ff40`。以 `git show` 完整读取该工程提交的 `conf/machine/tiger.conf`、`recipes-test/minboot/minboot_0.1.bb`、`recipes-core/images/minboot-image.bb` 及 `recipes-devtools/qemu/files/0001-arm-add-minimal-tiger-machine.patch`。前三份 blob 与[最终构建回执](artifacts/work-records/remove-tests-minboot-result.json)一致，补丁 blob 为 `b9a2c06c74f9b90c4f8762c1bb35a488ebf548de`，直接核对其中 `tiger_init`、机型类及 Kconfig/Meson 注册。执行证据引用[配套发布回执](artifacts/work-records/t016-chapter4-release-20261120.json)、[最终监控器日志](artifacts/work-records/manual-monitor-minboot-20261120.log)及[早期模型验证报告](artifacts/work-records/t016-qemu-model-validation.md)各自的固定版本。

| 原编号 | 修订稿位置与结果 | 剩余输入与责任 |
|---|---|---|
| Q5-001 | **部分解决。** L3–7、L37–59、L265–300 从已发布的 `chapter4`、`MACHINE=tiger` 与 minboot 接续，经 `qemuarm64` 对照转入 `tiger-aarch64` 的配置解析。固定工程两份 minboot 配方均限定 `^tiger$`，切回后用原 `tiger` 部署目录、`minboot-image-tiger.qemuboot.conf` 与 UART 观察点复跑，符合第 4 章。L94–106、L125–132 对续做时已有同名配置仍缺明确分支，L44–48 的既有备份也需判定是否属于本次恢复点。 | writer 补明所有搜索根均无匹配时才走缺失演示。已有同名文件时保留内容，核对实际首命中是否为预期的 `meta-tiger` 文件，再续做；创建分支命令仅供首次使用。恢复前确认 `local.conf.before` 保存的是本次实验前的 `tiger` 配置。Yocto 在 VY5-01/02 留存实际命中、切换、恢复字节与原 minboot 路线的证据。 |
| Q5-002 | **部分解决。** L178–194 已使用 `-machine tiger -accel tcg -cpu cortex-a53 -smp 1 -m 1024`，并查询 `QB_SMP` 和 `QB_MEM`。固定补丁限定 TCG、A53、当前及最大核数均为 1、RAM 恰好 1024 MiB，且要求最大 RAM 与初始 RAM 一致。原问题中的 RAM 热插拔限制尚未写明。 | writer 在 L185 的固定内存说明旁补一句当前模型不支持 RAM 热插拔。VY5-08 核对新机型实际展开的参数；四核能力及核数、内存拒绝路径的重跑留给对应模型验证安排。 |
| Q5-003 | **已解决（正文）。** L154–160、L192–194、L209–221 把 `KERNEL_IMAGETYPE`、`SERIAL_CONSOLES` 和临时 PN 限定在各自用途。固定补丁拒绝 kernel、initrd、DTB 输入，需要可读、非空且不超过 1 MiB 的 raw BIOS。ROM 从地址 0 映射，CPU 经 `rvbar=0` 从安全 EL3h 启动，PSCI 关闭。固定 minboot 配置把 kernel、fstype、rootfs 设为 `none`，既有监控器记录覆盖宿主复位。 | VY5-08 对新机型保留配置解析范围。首次实际运行 Linux 前，按 VY5-09 锁定固件链或直通启动路线、Image/DTB 装载及入口/异常级、PL011 设备描述/时钟/中断/驱动，检查实际部署配置和 argv。客户机复位需按选定接口另取运行证据。 |
| Q5-004 | **已解决（正文）。** L164–170、L192–194 只把 `serial` 用于当前串口说明，RTC 留到后续。固定补丁的设备装配为轮询 PL011 UART0，接第一个串口后端，时钟为 24 MHz，UART IRQ 未接，未实例化 RTC。 | VY5-04 核对声明的 `serial` 消费者及变量展开。RTC 的模型、时钟、中断、复位及 guest 证据随其首次实际使用补齐。 |
| Q5-005 | **部分解决。** L164–170 已把 tar/ext4 限定为镜像产物格式，固定模型的 ROM、RAM、PL011 装配没有块设备或 SPI NAND。L194 的阶段正确，仍需写明芯片最小读模型、后端镜像布局及字节一致性判据。 | writer 按 A-005 §6／§7.1 补条件。在首次通过 SPI NAND 读取 BL2/FIP 的阶段，QEMU 侧须有主控、实际 CS 及芯片 reset/status/最小读行为；与 Yocto 对齐 TF-A SPI 初始化和读取路径、后端格式、区间与长度，并按选型核对所需 ECC/坏块条件。验收以实际读出的 BL2/FIP 字节与输入镜像对应区间一致为准。使用其他测试介质时记录其覆盖范围，本章先独立验证配置解析。 |

- 给 Yocto 的运行判据。VY5-01 使用 `MACHINE=tiger`、已发布 `chapter4` 资产和 §5.6.1 的绝对部署路径，按第 4 章 §4.3.4 核对宿主 `/dev/net/tun` 前提、实际 helper/argv、串口 `TIGER-CH4: Hello from UART0!` 以及退出结果。VY5-08 在当前 `tiger-aarch64` 先保存 QB 变量及赋值来源，生成/部署与启动证据只对应实际选定并具备条件的可运行对象。按 D-010 记录每个状态、命令、原始 stdout/stderr、独立退出码和恢复证据，按 D-015 保留持久 QEMU 源码及 Git 历史。
- 覆盖边界。完成固定正文、对应工程源码和既有证据的静态复核。未重跑 BitBake、QEMU、runqemu、模型矩阵或 VY5-01～09，也未核验服务器当前展开的 31 项补丁、持久源码及 QEMU 二进制。第 4 章监控器和早期模型矩阵结论沿用各自证据版本。书稿、模型、构建和服务器配置均未修改，保留 T-018 原评审及任务状态。

### yocto-engineer 的实测与统一修订稿复核（2026-11-21）

- 结论 **revise**。已核验当前项目经理会话中用户的串行执行及回报授权、本轮接管确认和 `ssh tiger` 实测授权。OPC 起点 `d8708b8871389ca1085f2f94322fa949f46f0e6b`。固定书稿 `96d127f0bc51478c9e2c3067a36afd3c4a749b5e`，第 5 章 blob `0180983dd2fd062e1b12b36e2488d24288d19757`，SHA-256 `27b9d7661b6568682ce872b86c6411cfc3a1b7d1b10563927aaec187cd9130ba`。
- VY5-01～04 / Y5-001～004。三机型的配置与镜像查询均退出 0，恢复后读回 `tiger`。验证机型缺失的 sanity 报错及退出 1、`BBPATH` 首命中、`include`/`require`、默认和 override、镜像格式与串口变量。固定稿须补上续做/备份条件和 `MACHINE_FEATURES` 实际回填。仅声明 `serial` 时得到 `serial rtc qemu-usermode`，补测排除 `rtc` 后得到 `serial qemu-usermode`。
- VY5-05～06 / Y5-005～007。按全局 `-e`、镜像 `-e`、内核 `-e`、dry-run 的次序，无临时首选的退出码为 `0/0/0/0`，选中 `linux-dummy 1.0`，完整 dry-run 3415 项。追加暂定首选的退出码为 `0/1/1/1`。内核目标缺 `virtual/kernel`，镜像 `-e` 另报 `kernel-module-loop` 运行依赖链。`qemuarm64` 用实际 `linux-yocto` 验证 `6.6%` 匹配 `6.6.151+git`，`999.0%` 告警后回退。
- VY5-07～09 / Y5-008～009。`zlib:do_compile` 的 A53/A57 签名不同，恢复 A53 后回到原签名。本轮改用 A57 的 sigdata 验证选项，独立目标环境查询曾超时。`tiger-aarch64` 实测 QB 展开且 `core-image-minimal` 无 qemuboot 生成任务。隔离发布版 `minboot-image` 实际构建 741 项成功，匹配配置与 helper/argv，观察到 UART 标记，`Ctrl+a`、`x` 后退出 0。VY5-09 待真实内核与平台接口。调优后的实际编译、缓存命中、新机型启动和后续平台运行仍缺证据。
- 证据与终态。详见 [D-010 实测报告与 Y5 回填说明](artifacts/work-records/t018-chapter5-yocto-validation-20261121.md)，原始 argv、stdout、stderr、退出码、配置输入和签名随报告归档。共享机上的既有 QEMU `externalsrc` 覆盖被保留，发布态从单独的临时构建目录复跑。共享配置、部署文件摘要和 Poky、`meta-tiger`、持久 QEMU 源码的分支、HEAD 与工作树核对一致。书稿和正式工程基线保留，本轮申请由项目经理衔接作者回填及独立复核。

### writer 实测回填与第二次统一修订（2026-11-21）

- 作者与任务：`book-yocto / writer`，T-018。依据 2026-11-21 的串行调度，读取三份最新专业意见和 [Yocto 实测报告](artifacts/work-records/t018-chapter5-yocto-validation-20261121.md)，以原始记录回填并交付独立评审候选稿。任务保持 `in_progress`。
- 接续版本：OPC 起点 `4a44768b49f4cd19f6fa19a0c25e85e66e352df5`。书稿 `D:/book-yocto` 的 `feature/t-018-chapter5-revision@96d127f0bc51478c9e2c3067a36afd3c4a749b5e`，第 5 章 blob `0180983dd2fd062e1b12b36e2488d24288d19757`，文件 SHA-256 `27b9d7661b6568682ce872b86c6411cfc3a1b7d1b10563927aaec187cd9130ba`。
- 固定评审稿：书稿同一分支 `a6784577136504f8b72867999331a22849a39b90`，路径 `yocto/task06-5-写第一份MACHINE配置.md`，blob `222c7cc1239795deec09a0c1faa7f41a5627b64a`，文件 SHA-256 `edca6999099ac48c78ed020be96adf45b9dfe47073ca96333ef7b5ecdbf13cd0`，530 行。第 5 章的证据从上一固定稿的实际输入取得，正文中的隔离目录与读者示例路径有别；主配置的 BitBake 设置及顺序与实测相同，可选 RTC 排除行单独注明。
- D-017 跨章回指：独立书稿提交 `36535140d8ee559a91e99fc85e023057a49164f0` 仅修改 `yocto/task17-16-发布与合规交付.md:193`。第 15 章 15.7 节仍有 `bitbake tiger-image`、`bash /home/oops/workspace/meta-tiger/scripts/mknandimg.sh` 和启动命令，因此改指 15.7 的 dev 态总装步骤，保留第 16 章使用 prod 构建实际核验产物的判断。第 15 章正文无改动。
- 原始证据：本机重新核对 [配置、诊断和签名归档](artifacts/work-records/t018-chapter5-config-raw-20261121.tar.gz) 的 SHA-256 `23e6ce5929651b8bad78a640a89e61ca350cda7760231d83b174423b8b64ddde`、[发布版 minboot 归档](artifacts/work-records/t018-chapter5-minboot-raw-20261121.tar.gz) 的 SHA-256 `f4984548fbe605ccb647688f19dcbbd5c22247e9b2f359d7855a4ebc2b2d460f`。在归档内对照输入状态、命令及退出码、stdout/stderr、配置搜索、签名 dump、部署资产和 helper/argv；原始归档和报告原样保留。

| 编号 | 第二次作者处理及证据范围 |
|---|---|
| A5-001、Q5-001、Y5-001～002、W5-001、R5-001/003、VY5-01～02 | §5.1.2、§5.2.3、§5.3.2、§5.6.1 增补本次实验备份来源、同名时跳过缺失演示、首命中核对及续做分支。核对 `01-*-global/image`、`01-recovered-machine` 与 `02-*` 的三机型查询、恢复后读回 `tiger`、缺失时退出 1 和 build/layer 首命中。保留 qemuarm64 展开行及 `IMAGE_INSTALL` 引号内 的原始尾随空格。 |
| Y5-003、R5-004、VY5-03 | §5.2.2、§5.3.2、§5.5.2 回填缺失与有语法错的 `include/require`、预设 DEFAULTTUNE、实际 A53 调优、`?=`、`??=` 和机型覆盖结果；出处 `03-*`。预设 A57 但只包含 A53 时，保留默认名且 A57 对应定义未展开。 |
| A5-004、Q5-004、Y5-004、R5-005、VY5-04 | §5.4.1～2 回填 `Image`、串口变量和两种 `+=` 结果，说明默认回填的 `rtc` 不支持板级能力判断。补测的可选 `MACHINE_FEATURES_BACKFILL_CONSIDERED += "rtc"` 与其输出单列，做完撤回，未把它混入后面的 provider 和签名主配置。证据为 `04-*` 和 `04-rtc-optout`。 |
| Q5-002、A5-002、Y5-008、R5-002、VY5-08 | §5.4.3 补固定 RAM 热插拔限制，五项 QB 值逐项与实际查询一致。新机型镜像在所测配置的任务表没有 `do_write_qemuboot_conf`。§5.6.1 引用隔离发布态的真实 `bitbake minboot-image`（741 项统计、721 项无需重跑、退出 0）和 `runqemu`（UART、受控退出 0）。实际启动使用隔离路径，其参数和主配置对应，启动配置及 raw BIOS 与共享目录的对应文件摘要一致。覆盖冷启动与退出；第 4 章原有复位证据属其原执行。 |
| W5-007、Y5-006～007、R5-007～008、VY5-05 | §5.5.3 回填 `0/0/0/0` 与 `0/1/1/1`，前态实际选中 `linux-dummy 1.0`。3415 项来自使用已有下载目录并禁网后的完整 dry-run；两次超时仍按原回执注明。分别对照内核 `virtual/kernel`、镜像 `kernel-module-loop` 运行依赖链和 dry-run 的 `virtual/kernel` 构建依赖链，候选原文、独立退出码及撤回前后状态取自 `05-*`。 |
| W5-003～004、Y5-005、R5-006、VY5-06 | §5.5.4 用实际的 qemuarm64/`linux-yocto` 对照。回填 `6.6%` 选中值、`999.0%` 告警与退出 0 后回退，以及 `SRCREV_machine`。出处 `06-*`；暂定 `linux-tiger` 的真实选择仍待工程阶段。 |
| W5-008、Y5-009、R5-009/012、VY5-07 | §5.4.4 回填 A53/A57/恢复 A53 时同一代表任务 `zlib 1.3.1:do_compile` 的签名。A57 的配方环境查询超时，编译参数取自对应签名 dump；恢复后签名与起点一致。证据为 `07-*`；此组不提供 sstate 命中、实际编译、全量签名或耗时结论。 |
| A5-005、Q5-005、A5-003、Q5-003、VY5-09 | §5.4.3 补 SPI NAND 首次读 BL2/FIP 的芯片最小读模型、后端布局和实际读取字节对账，以及所需 ECC/坏块条件和其他介质的覆盖范围。真实内核配方与 patch、Image/DTB 装载和入口、串口驱动、SPI NAND/TF-A IO、Linux 或新机型启动仍是后续输入。 |

- 自查：`git diff --check`、框架结构与本地链接校验通过；第 5 章 24 个标题、52 组围栏、两幅等宽图、本章节号回指及 23 个 Bash 代码块语法检查通过。20 处正文输出节选逐行、按原顺序在相应原始文件核对，包括空白。实测退出码矩阵、首命中和主配置值已同归档交叉核对。本轮作者操作均为文稿编辑与静态检查。
- 范围与下一位：两个书稿提交均保存在本地 feature 分支，其余章节、原 D-017 接续成果、第 4 章批准 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e` 和发布证据保持不变。既有未跟踪 `yocto/debug.log` 保留。由项目经理核对并衔接 reviewer 独立复核固定稿及上述证据，之后按登记流程由用户确认定稿。

### reviewer 的独立复核（2026-11-21）

- `book-yocto / reviewer`。结论 **revise**。关键输出与归档相符，正文的工作区准备、发布态复跑和 dry-run 输入仍需补齐。可作为带问题清单的审阅稿呈用户，达到可照做的定稿状态前须处理 R5-013、R5-014 并按改动范围复核。
- 本次锁定书稿 `D:/book-yocto` 的 `feature/t-018-chapter5-revision@a6784577136504f8b72867999331a22849a39b90`，`yocto/task06-5-写第一份MACHINE配置.md` 共 530 行，blob `222c7cc1239795deec09a0c1faa7f41a5627b64a`，工作区文件 SHA-256 `edca6999099ac48c78ed020be96adf45b9dfe47073ca96333ef7b5ecdbf13cd0`。第 4 章 blob 与 D-016 批准值 `b1311b25af54c4b0f03b5bdada1b193de67b487e` 一致，书稿已跟踪文件干净。OPC 起点 `e71b7ac4ad2e56a511f26b1faf444a26b39e4226`，两边的目标长期分支均为当前 feature 的祖先。依据当前项目经理会话内用户直接授权逐位调度及回报，以及用户确认该会话接管本轮；项目经理交出仓库后开始复核。
- 完整通读固定第 5 章，核对第 4 章 §4.1、§4.3.4、§4.5～4.7，读取作者两次回执、三份专业意见、相关决定、[第 4 章人工校审参考](artifacts/work-records/t016-chapter4-manual-review-style.md)和 [Yocto 实测报告](artifacts/work-records/t018-chapter5-yocto-validation-20261121.md)。直接核对[配置归档](artifacts/work-records/t018-chapter5-config-raw-20261121.tar.gz)和 [minboot 归档](artifacts/work-records/t018-chapter5-minboot-raw-20261121.tar.gz)的输入、命令、返回码、原始输出和恢复记录。两包 SHA-256 分别为 `23e6ce5929651b8bad78a640a89e61ca350cda7760231d83b174423b8b64ddde`、`f4984548fbe605ccb647688f19dcbbd5c22247e9b2f359d7855a4ebc2b2d460f`，与原记录一致。实测归原执行者，实测稿为 `96d127f0bc51478c9e2c3067a36afd3c4a749b5e`。本次通过原始输入与后续正文对照判断证据适用范围。

| 原编号 | 结论 | 固定稿位置与证据 |
|---|---|---|
| R5-001 | 部分解决 | L3–7、L35–72、L110–182、L468–524 已把第 4 章的 `tiger` 裸固件接到两个 MACHINE 的用途、同名文件续做、备份和恢复；VY5-01 确认三机型查询及恢复为 `tiger`。L37–44、L499–517 仍缺与实际隔离输入相符的读者步骤，见 R5-013。 |
| R5-002 | 已解决（能力与配置边界） | L200–208、L260–304 核对单核 A53/TCG、1024 MiB、无 RAM 热插拔、raw BIOS/EL3/轮询 UART。`08-new-image-vars` 和 `08-new-image-tasks` 支持 `IMAGE_CLASSES` 与当前任务表无 qemuboot 生成任务；`08-minboot-tasks` 有该任务。SPI NAND 首次读取的芯片、后端、TF-A 和实际字节对账条件已写明。 |
| R5-003 | 已解决 | L76–142 写明可选包含、首命中以及随后 sanity 检查。`02-layer-only`、`02-shadow` 的 marker 和实际 includes 行均能区分层内和构建目录的命中；`02-missing` 在确实缺失时退出 1。正文给出已有机型文件时跳过缺失演示的分支，并补 `genericarm64.conf`。 |
| R5-004 | 已解决 | L101–108、L146–192、L354–356 对照 VY5-03 的缺失/语法错四态、A53 实际变量、已在 `local.conf` 预设 A57 只含 A53 定义、两类默认值及机型 override。包含链按 `arch-armv8a.inc` 的下游多级展开，L258 的 `+=` 前提与两个实测输入一致。 |
| R5-005 | 已解决 | L33、L63–70、L222–258 区分赋值来源、最终变量、机型能力和镜像格式。VY5-01/04 核对 `IMAGE_INSTALL` 引号内尾随空格、`IMAGE_FSTYPES` 前导空格与预设 cpio 的结果。只写 `serial` 时 OE-Core 回填得到 `serial rtc qemu-usermode`，临时排除 `rtc` 得 `serial qemu-usermode`；归档的后续 provider 与签名输入恢复了主配置。 |
| R5-006 | 核心问题已解决 | L344–356、L439–464 用 VY5-06 的 `06-match`、`06-miss` 核对 `6.6%` 匹配 `6.6.151+git`、`999.0%` 告警且返回 0，`SRCREV_machine` 对应机器源码。暂定 PN、PV 首选和源码基线已区分；告警展示见 R5-015。 |
| R5-007 | 已解决（查询与诊断） | L358–437 逐条保存 BitBake 退出码再筛选，两态分别为 `0/0/0/0` 与 `0/1/1/1`。核对 `05-preferred-kernel.stderr` 的 `virtual/kernel`、镜像查询额外的 `kernel-module-loop` 运行依赖链和 dry-run 的 `virtual/kernel` 构建依赖链。两条失败的目标查询确无 PN/PV；限定为本次现场输入。计划的复现输入见 R5-014。 |
| R5-008 | 已解决 | L333–342、L394–437 以两态候选和实际首选解释兼容性、`BBMASK` 与 `linux-dummy`。归档前态选中 `linux-dummy 1.0`，后态因首选 `linux-tiger` 被跳过，其余五个候选按机型兼容性被跳过。正文把缺少虎板实用内核与能排出计划分开。 |
| R5-009 | 已解决 | L306–329 对照 `07-*-signature-source.txt`、签名 dump 和 `07-diff-a53-restored`。三次签名生成退出 0，A53 与恢复为 `511f04b1…`，A57 为 `31616821…`，恢复对比退出 0 且无差异。A57 独立 `-e zlib` 超时 124，参数来自对应 sigdata。结论限定于 `zlib 1.3.1:do_compile` 的签名。 |
| R5-010 | 已解决 | 第 5 章已移除内部 task 编号、章末交付 tag 和旧独立 fork 叙事，保留第 4 章配套工程 `chapter4` 的真实获取用途。D-017 的旧回指核对见下。 |
| R5-011 | 已解决（体例） | 核对 H1/H2/H3、章首对话、紧凑列表、单行绝对路径初始化、配置和解释相邻、两幅等宽图的列及 52 对围栏，23 个 Bash 块通过本机 `bash -n`。真实摘录保留关键空格。读者环境衔接仍见 R5-013、R5-014。 |
| R5-012 | 部分解决 | 关键输出可追溯。3415 来自缓存下载、禁网后的 `-n` 日志；741 来自独立发布树 `bitbake minboot-image`，其中 721 项无需重跑。`08-release-runqemu` 原始记录核实 helper sysroot 的 QEMU 8.2.7、raw BIOS 与实际 argv、UART 标记、`Ctrl+a` 后 `x` 和退出 0。主线的原始输入还未完整接入正文步骤，见 R5-013、R5-014。 |

| 新编号 | 严重度与位置 | 可验证问题和修订验收（原稿责任人 `writer`） |
|---|---|---|
| R5-013 | **P1，阻断按正文复现**。第 5 章 L37–58、L161–182、L499–517 | 入口实际指向共享 `build` 和当前工程，实测用的是从 `chapter4` 导出的层及排除了共享 devtool workspace 的隔离树。`00-layer-isolated.stdout`、minboot 的 `build-input.json` 与 `commands.jsonl` 明示两套树、各自的层配置及命令 cwd。共享配置实测前确有 QEMU `externalsrc`；L499 虽提醒另建发布态目录，但只示范原目录的 `runqemu` 路径，也没有给出从新目录得到 `MACHINE=tiger`、登记发布层和核对 `EXTERNALSRC` 的完整步骤。照抄可能继续使用旧部署产物或开发中的 QEMU，无法对应本章宣称的发布版复跑。请给出可操作的发布态分支，用绝对路径明确新构建目录、已恢复的 `local.conf`、正常 layer 和版本、发布前检查，以及指向同一构建树新产物的启动命令。入口也要明确共享目录可沿用的前提及启用覆盖时的安全隔离办法。若引用 741/721，注明实测使用既有下载目录并配置了本地 sstate 镜像，不从计数推断缓存命中项。验收以有效机型、配方来源、部署配置、helper/argv、UART 与退出码匹配为准。 |
| R5-014 | **P2，影响 dry-run 对照的可复现性**。第 5 章 L360–391 | 退出码表将 0 列为无首选态的观测值，但当前操作顺序只在结果段提到下载目录和禁网，未交代何时在隔离配置中设 `DL_DIR`、`BB_NO_NETWORK`、校验本地 uninative 已备齐并给足等待时间。完整退出 0 的 `05-offline-before-complete` 输入包含两行显式设置，普通首次尝试与禁网短时限均记录 124。把准备或故障分支移到执行前，限定退出码 0 和 3415 项只对应归档输入，对照结束后说明恢复哪些设置。保留超时与候选缺失的区别。 |
| R5-015 | **P3，影响读者观察告警**。第 5 章 L443–461 | 将原始 `06-miss.stdout` 按正文 L446 的正则筛选，只显示 FILE、PN/PV、首选和 SRCREV，正文随后讲解的 `WARNING` 不在终端筛选结果中。告警确实保存在 `kernel-version.env`。补一条读该文件中首选告警的筛选或明确打开文件核对，保留这次查询退出 0 的事实。 |

- D-017 的 `36535140d8ee559a91e99fc85e023057a49164f0` 只更正 chapter 16 L193。chapter 15 的 §15.7 L927–935 仍包含 dev 态的 `bitbake tiger-image`、绝对路径的 `mknandimg.sh` 和启动，改指 §15.7 准确，chapter 16 的 prod 重新总装条件仍适用。亦检查第 5 章专栏标题、初始化和主机路径，旧 `15.8` 及被清理专栏的标题检索无命中。
- 本次独立复核覆盖 VY5-01～08 保存的适用观测及对应正文。VY5-09、`tiger-aarch64` 的实际启动、真实内核/DTB、Linux 串口、SPI NAND/TF-A 及完整启动链仍按首次使用阶段取证。签名试验没有实际编译、全量任务、缓存命中或耗时对照。minboot 本次运行覆盖冷启动和退出，第 4 章宿主复位使用其原证据。本轮未连接 SSH、重跑 BitBake/QEMU 或核验服务器现时状态；未跟踪的 `yocto/debug.log` 未读取、未暂存。书稿、工程、他人结论和任务状态由原责任人继续维护。

### writer 针对性修订回复（2026-11-21）

- `book-yocto / writer` 完成 T-018 的 R5-013～015 针对性修订，待 reviewer 复核。OPC 输入为 `814cf108bf7a364fe4e7937112a6e6484568b5ab`，书稿输入为 `a6784577136504f8b72867999331a22849a39b90`、第 5 章 blob `222c7cc1239795deec09a0c1faa7f41a5627b64a`。
- 固定修订稿位于 `D:/book-yocto` 的 `feature/t-018-chapter5-revision@134b944a5048bc748ff29f3d8305946250b4e986`，路径 `yocto/task06-5-写第一份MACHINE配置.md`，Git blob `2ded3c850f53d30bd8724679072281df394eface`，工作区文件 SHA-256 `b134273719a099426ddd1623b5db9458c58b409f1dcb22c797f94fc57e3f92a6`，664 行。
- 依据 [Yocto 实测报告](artifacts/work-records/t018-chapter5-yocto-validation-20261121.md) 和两份原始归档。配置包 SHA-256 `23e6ce5929651b8bad78a640a89e61ca350cda7760231d83b174423b8b64ddde`，minboot 包 SHA-256 `f4984548fbe605ccb647688f19dcbbd5c22247e9b2f359d7855a4ebc2b2d460f`，均重新核对一致。原始运行归 Yocto 执行轮，本轮只编辑并静态检查。

| 编号 | 作者处理 | 实际依据与覆盖边界 |
|---|---|---|
| R5-013 | §5.1.2 补取 `chapter4`、核对工程及 Poky 提交、判断共享层和 QEMU `externalsrc` 的具体检查。配置实验的命令、备份和机型文件统一指向读者自己的 `build-chapter5` 和独立工程副本。§5.6.1 从 `chapter4` 导出发布层、复制已恢复的 `tiger` 配置，四层登记、版本、有效机型、QEMU 配方及 patch 来源、`TMPDIR` 下的新部署目录、构建和启动始终使用 `/home/oops/workspace/build-chapter5-release`。 | 配置包 `00-layer-original.stdout`、`00-active-workspace-append.stdout`、`00-layer-isolated.stdout`；minboot 包 `build-input.json`、`commands.jsonl`、`01-release-machine`、`08-release-qemu-env`、`01-release-build`、`08-assets.json` 和 `08-release-runqemu`。归档使用两套临时隔离树，正文用固定目录复述。741/721 保留为使用已有下载、禁网和配置本地 sstate 镜像的实际摘要，不推断镜像命中项。读者目录下的整套步骤本轮未实跑。 |
| R5-014 | §5.5.3 在命令前列出现有下载目录、锁定主机的完整 uninative 归档 SHA-256 校验、临时 `DL_DIR`／`BB_NO_NETWORK`、等待及备份。完成后撤回两行临时首选，用备份恢复实验 `local.conf`，保留日志。将超时与依赖缺失分开，3415 只对应归档输入下完整结束的计划。 | 配置包 `05-before-plan` 记录 180.006 秒及退出 124，日志含实际 uninative 文件和期望摘要。`05-offline-before` 为 210.012 秒和退出 124，`05-offline-before-complete` 用时 499.287 秒、退出 0。禁网的首选态依赖诊断退出 1。三种 `-e` 退出码仍按主配置的独立查询。正文中的归档校验、备份和恢复命令通过静态检查，未在新目录复跑。 |
| R5-015 | §5.5.4 在 `999.0%` 对照下增加对保存的 `kernel-version.env` 的精确告警筛选，保留查询退出 0 并回退到已存在版本的事实。 | 对照 `06-miss` 的 `commands.jsonl` 与原始 stdout，确认新增筛选词与保存的实际告警逐字一致。该处无需新增 BitBake 运行证据。 |

- 自查结果：`git diff --check`、框架配置及链接校验通过。24 个标题、65 组围栏、32 个 Bash 代码块的语法、两幅图和内部节号检查通过，20 处正文输出从原始记录逐行核对。检查了临时设置先于 dry-run、备份恢复、两套构建树路径以及发布态三处工作目录检查。新增读者步骤的端到端执行仍未验证。
- 本轮只提交第 5 章与本作者回复，提交均为本地。第 4 章批准正文及其发布证据保持冻结，既有 `yocto/debug.log` 保留。VY5-09、新机型启动、实际全量编译与缓存命中仍待后续取证。下一位为 reviewer，针对本固定版本复核三项修改。

### reviewer 的针对性复核（2026-11-21）

- `book-yocto / reviewer`，结论 **revise**。隔离建树、同树构建与启动、首选告警均有对应步骤。归档中两次成功操作都在 uninative 安装失败、BitBake 自动禁用 uninative 后完成，正文仍需注明该实测条件。当前可作为带说明的审阅稿，补清 R5-016 后再交用户最终通读确认。
- 固定书稿 `D:/book-yocto`，`feature/t-018-chapter5-revision@134b944a5048bc748ff29f3d8305946250b4e986`，`yocto/task06-5-写第一份MACHINE配置.md`，664 行，blob `2ded3c850f53d30bd8724679072281df394eface`，工作区文件 SHA-256 `b134273719a099426ddd1623b5db9458c58b409f1dcb22c797f94fc57e3f92a6`。与上一受评提交 `a6784577136504f8b72867999331a22849a39b90` 相比只修改该章，第 4 章仍为 D-016 的获批 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e`。OPC 起点 `21c08b1cc35445fdca06655386499ba61280e343`，两个目标分支均为对应 feature 的祖先。已刷新在册身份、任务与工作区，核对当前项目经理会话内用户直接授权的串行调度与回报。
- 读取原 R5-013～015、作者回复和本次完整差异，按 [第 4 章人工校审参考](artifacts/work-records/t016-chapter4-manual-review-style.md)及 [Yocto 实测报告](artifacts/work-records/t018-chapter5-yocto-validation-20261121.md)对照[配置归档](artifacts/work-records/t018-chapter5-config-raw-20261121.tar.gz)和 [minboot 归档](artifacts/work-records/t018-chapter5-minboot-raw-20261121.tar.gz)。两包重新核对 SHA-256，分别为 `23e6ce5929651b8bad78a640a89e61ca350cda7760231d83b174423b8b64ddde` 和 `f4984548fbe605ccb647688f19dcbbd5c22247e9b2f359d7855a4ebc2b2d460f`。32 个 Bash 块通过本机 `bash -n`，并在归档 stdout 上执行了相关筛选。

| 原编号 | 结果 | 依据与剩余边界 |
|---|---|---|
| R5-013 | **已解决（隔离与路径）** | L35–94 固定 Poky 和 `chapter4`，从工程副本和四层 `BBLAYERS` 开始，保留共享 devtool 与持久源码。L568–648 先恢复实验 `tiger`，再导出 `chapter4`，在独立发布树依次核对机型、配方和部署路径、构建及启动。`00-layer-isolated.stdout` 与 `build-input.json` 支持四层和隔离输入，原始 `08-release-qemu-env.stdout` 可筛到固定配方及 tiger 补丁，最终环境无 `EXTERNALSRC` 两项。实际 `bitbake minboot-image` 和 `runqemu` 使用同一个归档临时构建目录和该目录的 `.qemuboot.conf`，UART 与退出 0 有据。正文的读者目录、Git 克隆、复制和新增的构建前检查未经端到端运行。741/721 统计的 uninative 条件仍见 R5-016。 |
| R5-014 | **部分解决** | L402–515 把 `DL_DIR`、`BB_NO_NETWORK`、配置备份和等待条件提到命令前，结束后恢复原值。`05-before-plan`、`05-offline-before` 分别于 180.006 秒、210.012 秒退出 124，无首选的完整禁网试验于 499.287 秒退出 0，3415 项；有首选的禁网 dry-run 退出 1，并记录 `virtual/kernel` 依赖链。三条 `-e` 的 `0/0/0`、`0/1/1` 来自主配置，正文已分别注明。现在的命令块会在禁网设置下同时执行三条 `-e`，该组合未实跑。归档未证实正文 SHA-256 检查后的启用态，见 R5-016。 |
| R5-015 | **已解决** | L519–545 对 `kernel-version.env` 新增 `grep -F`。将同一模式应用到 `06-miss.stdout`，退出 0 并匹配一行 `999.0%` 首选告警。原 `bitbake -e virtual/kernel` 退出 0，最终 `PV` 是 `6.6.151+git`。 |

- **R5-016（P2，证据适用范围）**。第 5 章 L404–429、L459–462、L608–640。首轮 `05-before-plan.stdout` 给出的 SHA-256 是 Poky 请求的期望值。归档没有保存完整 tar.xz 通过该校验的回执。`05-offline-before-complete.stdout` 第 22 行和 `01-release-build.stdout` 第 22 行均记录 `Disabling uninative as unable to install uninative tarball`，安装命令链返回 127，随后两个外层 BitBake 命令均退出 0。原始日志无法将 127 唯一归因于解包或重定位这一步。完整归档校验是可保留的读者准备步骤；3415 和 741/721 目前只由自动禁用后的运行支持。请在两处摘要附近注明该现场条件及可能的环境差异。若要确认 uninative 正常启用时的任务统计、缓存和发布运行，需对应输入的新证据。这项补充可直接依据已保存日志修订。
- 本轮通过固定正文和归档完成静态复核，未 SSH、运行新增读者流程、核验服务器现时文件，或重新运行 BitBake、QEMU。VY5-09、新机型真实启动及后续启动链仍在原覆盖范围之外。书稿、工程、原证据和其他成员记录没有写入；既有 `yocto/debug.log` 未读取、未暂存。

### writer 对 R5-016 的处理回复（2026-11-21）

- 固定稿位于 `D:/book-yocto` 的 `feature/t-018-chapter5-revision@68ed2d671aac062ae0e2cb5aaa040f544ad6f264`，路径 `yocto/task06-5-写第一份MACHINE配置.md`，blob `36e47d6d83aa5edc769343de334b86f74e9da3b5`，工作区文件 SHA-256 `79464d4b42024183d581e601c1cd453f5fd190b1a5774afde9a4a707ba516939`。接续书稿 `134b944a5048bc748ff29f3d8305946250b4e986`，OPC 起点 `79f9168c1437022253858476113b6dd20b07664a`。
- R5-016 已按作者范围处理，待复核。第 5 章 §5.5.3 L459 和 §5.6.1 L637 分别注明 3415 项 dry-run 计划与 741/721 项实际发布版构建统计只覆盖各自归档现场。两次运行的 uninative 安装命令链均返回 127，BitBake 自动禁用后继续，外层命令均退出 0。uninative 正常启用时的任务统计尚无对应实测。
- 证据为 [配置归档](artifacts/work-records/t018-chapter5-config-raw-20261121.tar.gz) 的 `t018-yocto-2syawj9m/evidence/05-offline-before-complete.stdout:22` 和 [minboot 归档](artifacts/work-records/t018-chapter5-minboot-raw-20261121.tar.gz) 的 `t018-minboot-2pi8qc_l/evidence/01-release-build.stdout:22`。同目录 `commands.jsonl` 分别记录 `bitbake -n core-image-minimal` 与 `bitbake minboot-image` 的外层退出码 0。两份归档的 SHA-256 与原记录一致。
- 局部差异检查通过：仅替换两段说明，逆替换后与输入稿逐字节一致，两条摘要原文、命令和其余正文均保留。`git diff --check` 及框架结构与本地链接校验通过。本轮以既有证据限定统计范围，未重跑实验。书稿与本回复均保存为本地提交。

### reviewer 的最后一次局部复核（2026-11-21）

- `book-yocto / reviewer`，结论 **pass**。R5-016 和 R5-014 的剩余问题均已解决，可将本固定稿交用户最终通读确认。书稿位于 `D:/book-yocto`，`feature/t-018-chapter5-revision@68ed2d671aac062ae0e2cb5aaa040f544ad6f264`，路径 `yocto/task06-5-写第一份MACHINE配置.md`，blob `36e47d6d83aa5edc769343de334b86f74e9da3b5`，文件 SHA-256 `79464d4b42024183d581e601c1cd453f5fd190b1a5774afde9a4a707ba516939`。OPC 起点 `e3b4997420224867c6f7bf61a28d6e2007c02835`。已核对 R5-016、作者回复、用户串行调度与回报授权。上一受评稿与固定稿的差异仅为第 5 章 L459、L637 两段替换，命令和统计原文无变化。
- **R5-016 已解决。** 对照[配置归档](artifacts/work-records/t018-chapter5-config-raw-20261121.tar.gz)的 `05-offline-before-complete.stdout:22` 和 [minboot 归档](artifacts/work-records/t018-chapter5-minboot-raw-20261121.tar.gz)的 `01-release-build.stdout:22`。两个日志均记录 uninative 安装命令链返回 127，BitBake 自动禁用后继续。各自 `commands.jsonl` 记录外层 `bitbake -n core-image-minimal` 和 `bitbake minboot-image` 均退出 0。L459 将 3415 限定为该次禁网 dry-run 的计划数，L637 将 741 项、其中 721 项无需重跑限定为该次实际构建，并保留 721 的计数边界。两处均明确 uninative 正常启用时尚无对应任务统计。两份归档 SHA-256 与原记录一致。
- **R5-014 已解决。** 本轮补齐的是归档运行条件和退出码与统计的对应关系，前置下载目录、禁网、等待和恢复步骤沿用上一轮核对。复核范围限两处改动，已有证据支持原执行环境和上述结果。未经 SSH 重跑，未覆盖 uninative 正常启用时的运行与统计、读者路径的端到端执行，也未新增 VY5-09 或后续平台启动证据。

### project-manager 串行交付核对（2026-11-21）

- 用户指定的作者、架构师、QEMU 工程师、Yocto 工程师和独立评审者均已依次交付并向项目经理回报，各轮均在成员停止后衔接下一位。固定书稿提交 `68ed2d671aac062ae0e2cb5aaa040f544ad6f264`、第 5 章 blob `36e47d6d83aa5edc769343de334b86f74e9da3b5` 和工作树 SHA-256 `79464d4b42024183d581e601c1cd453f5fd190b1a5774afde9a4a707ba516939` 已核对一致；第 4 章批准 blob 仍为 `b1311b25af54c4b0f03b5bdada1b193de67b487e`。
- 复核记录 `2aabab8c924dd3fa2fd79b0bbde8d0b6a3a35d2b` 为 `pass`，R5-013～016 已逐项闭环。两份 Yocto 原始归档的本地 SHA-256 与实测报告一致。实测覆盖 BitBake 2.8.1 下的机型切换/恢复、配置及提供者诊断、代表任务签名与发布版 minboot 构建和启动。新书稿的隔离目录步骤经静态复核，整套读者步骤尚未端到端运行；uninative 正常启用时的相同统计、新机型完整启动与 VY5-09 均无本轮实测结论。
- T-018 进入 `in_review`，将固定稿交用户最终通读确认。第 16 章 D-017 的旧节号回指已独立修订并核对，T-017 继续排队。

### 用户通读后的标签表述修订（2026-11-21）

- 用户指出 §5.1.2 在正文列出完整提交号不易读，建议改用标签。项目经理按其意见将配套工程写成 `chapter4`，将 Poky 写成基于 `yocto-5.0.20` 的 Scarthgap 版本，并用 `git describe` 输出和工作树检查供读者核对。
- 在 `tiger` 核对 `chapter4` 解引用为 `79d9696c1d37fcbf65724eb05a253b3168d2eab7`。实测 Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40` 位于 `yocto-5.0.20` 之后，书稿新增的 `git describe` 命令实际输出 `yocto-5.0.20-82-g77d1feb37e`，`git status --short` 无输出。差异检查通过。
- 更新后的待确认提交为 `6d5c17d1f3faeb4c1a996e471e885abeab71147f`，第 5 章 blob `88e1aed1697e2f9b3a94cb53abb72216e56338e9`，工作树 SHA-256 `ddd2e5f44f938c44113d36caa8d6547e8362cb6738ad2c8231d7154f42056cfe`。独立复核 `pass` 对应其父提交 `68ed2d671aac062ae0e2cb5aaa040f544ad6f264`，本次版本说明由项目经理按用户通读意见核对。T-018 待用户最终确认。

### 第 5 章试行配套工程叙事（2026-11-22）

- 用户要求先修订第 5 章。按 [D-018](DECISIONS.md) 先行试用第 4 章的实验组织顺序。§5.1.2 检出本章配套版本，§5.2.3 确认实际包含路径，§5.3.2 对照 `chapter4` 到 `chapter5` 的增量，§5.4～5.5 解读配置及做可撤回的对照，§5.6 恢复并衔接第 4 章裸固件。书稿同时更新目录标题；第 4 章批准 blob `b1311b25af54c4b0f03b5bdada1b193de67b487e` 已核对。
- 工程候选提交 `5b7959372407848867b33a5d9e76733c0e197cbb` 的父提交为 `79d9696c1d37fcbf65724eb05a253b3168d2eab7`，只增加 `conf/machine/tiger-aarch64.conf`，blob `253af93d338c56301e858d7405612c628a2583fd`、SHA-256 `86006e52196ac7263e68f669a9d324b7d948755efeecfa435cb1bc190a215297`。文件与配置归档 `input-states.jsonl` 中实测的完整配置逐字节一致。服务器本地注释标签 `chapter5` 对象 `2c44a101597a79cb7aae78d6908355ec2f43052f`，解引用到该候选提交。GitHub 尚无该标签，正文面向读者的远端取件仍待配套发布。
- 在 `tiger` 隔离构建目录用原归档对应的 Poky 和 BitBake 2.8.1 检查四层配置。BitBake 实际读取工程层的预置文件，A53、镜像格式、串口与 `QB_*` 的展开符合既有实测；默认内核查询返回 0 选中 `linux-dummy`，临时选择 `linux-tiger` 时查询返回 1，诊断为 `Nothing PROVIDES 'virtual/kernel'`。恢复两份配置后字节对账通过，机型重新读到 `tiger`。随后用 `git clone --branch chapter5 --single-branch` 核对标签检出和文件摘要，服务器共享工程及 Poky 工作树干净。
- 书稿输入为 `6d5c17d1f3faeb4c1a996e471e885abeab71147f`，新版为 `e9c425b64b92994d065cb494691057b45ffffecd`，第 5 章 blob `b2e12bb9a1e294bfccc20c3423015a47b1d15e35`、本机文件 SHA-256 `353e26ff5cc5394791d9f13e652e471fb924e3b7ac0422aef187253db4442693`。本轮检查了 31 个 Bash 块语法、配套文件的 10 行设置与目录标题。整套读者步骤、裸固件构建启动和 VY5-09 未重跑，先前回执及归档按各自版本适用。T-018 仍为 `in_review`，本轮仅处理第 5 章；书稿、配套工程及记录本轮均保留在本地开发分支。

### 全书图题排版（2026-11-26）

- 用户确认图题采用图下居中，并要求在全书统一。逐章核对现有 12 个带编号图题，以第 5 章两处为样式，将第 2、3、4、6、8 章的 10 处图题移到对应图块后并居中。Markdown 解析检查确认图题紧邻原图块，图题编号和图块内容一致。修改保存在书稿工作区。

### 第 5 章重排与第 4、5 章串口问候语修订（2026-11-27）

- 用户要求按目录、完整配置、字段含义重排第 5 章。新版沿用前四章的 `build`、Poky 与已登记的工程层。§5.2.1 先放图，§5.2.2 使用实际的包含语句，§5.5.1 使用 `bitbake-layers show-recipes` 和 `bitbake -e virtual/kernel`，§5.6 复用第 4 章的构建与启动步骤。书稿草稿保存在工作区，旧固定稿及旧实测分别引用其原版本。
- 配置查询在 `tiger` 临时树复用共享构建的配置，验证了 `qemuarm64` 展开的四项设置、`tiger-aarch64.conf` 的实际包含路径、`DEFAULTTUNE="cortexa53"`、Yocto 配方查询选中的 `linux-dummy 1.0` 和恢复后的 `tiger`。共享配置 SHA-256 前后相同。
- 用户确认将固件串口行改为 `TIGER: Hello from UART0!`。第 4 章配套 `bugfix/t-018-minboot-uart-greeting@8d656011f6d5ff296d206a8939a45df9cd971bb7` 与第 5 章配套 `feature/t-018-chapter5-revision@cdf0add3bac20883ec4dd30495b5ab3db8c1f45a` 均修改 `recipes-test/minboot/files/main.c`，两候选版本之间只差本章的机型配置。书稿两章的源码、串口示例和取件命令已对应更新。
- `tiger` 在独立发布态使用原下载和本地 sstate 镜像，实际构建并部署新 minboot，执行 `runqemu` 看到新串口行，按 `Ctrl+a`、`x` 后退出 0。证据在 `/tmp/book-yocto-t018-uart-Qnhku9nl` 的 `build.log` 与 `runqemu.log`。本轮只实测冷启动，原监控器复位证据保留在旧版。新版候选标签 `chapter4.1`、`chapter5.1` 已在 `tiger` 本地创建，远端取件待发布。

- 用户明确每章只用一个标签，稿中恢复 `chapter4`、`chapter5`，第 5 章统一采用 `MACHINE` 术语。查询 GitHub 确认只有已发布的 `chapter4` 对应旧提交 `79d9696c1d37fcbf65724eb05a253b3168d2eab7`。删除本轮生成且未发布的两个小数后缀标签，将服务器本地未发布的 `chapter5` 指向 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`，标签对象为 `255ce7f604f24dfc40757a88c6a51300b6e9bf05`，并核对其源码已含新版问候语。第 4 章新版问候语仍由修订分支提供，现有发布标签取到的是旧版源码。

- 用户指出日常使用的 `meta-tiger` 目录看不到 `tiger-aarch64.conf`。核对后将 `tiger:/home/oops/workspace/meta-tiger` 的干净工作树从第 4 章 `main` 切到第 5 章开发分支。文件摘要与已实测的 `chapter5` 配置一致，现有 `build/conf/bblayers.conf` 引用此工程目录。GitHub 的 `main` 仍为第 4 章版本，尚未有第 5 章标签。

### 按配套成品讲解新增代码（2026-11-27）

- 用户确认 `chapter5` 按现有成品展示。§5.1.2 的完整代码块与标签内 `conf/machine/tiger-aarch64.conf` 逐字节一致。§5.2～5.4 讲解本章配套设置，§5.5 用原配置查看默认内核提供者。移除临时改动配置的 RTC 与首选项对照步骤，历史试验继续由原始归档定位。
- 更新第 6、8 章对已移除小节的直接回指。两章现稿中的旧占位设置、后续构建诊断及源码版本关系，在各章按实际配套版本改写和核验时对账。[D-018](DECISIONS.md) 已记录用户认可的全书体例。

### 对话引入与按功能分组（2026-11-29）

- 按用户明确的第 5 章写法，用阿凯与达哥的对话承接裸固件并引出后续 BSP。§5.1 先展示目录、文件路径和完整的配套配置，后续按配置读取、Cortex-A53 调优、内核与串口、硬件特性与镜像、QEMU 参数讲解，并以当前内核提供者查询收束。构建环境初始化随首次选择本章配置放在 §5.2.3。
- 核对完整配置的 SHA-256 与配套文件一致，两处图题位置和 Bash 语法通过静态检查，第 11、12 章的受影响回指已更新。

### 用户通读确认当前正文（2026-11-30）

- 用户表示“第5章我读完了，看着是可以的”。已按 [D-019](DECISIONS.md) 记录当前工作树正文的 Git blob 摘要及文件 SHA-256，本轮用户通读完成，无新增正文修改意见。
- 后续核对以这一版正文为对象。既有独立复核通过稿 `68ed2d671aac062ae0e2cb5aaa040f544ad6f264` 使用的隔离构建流程，与当前稿的 `chapter5` 取件、共享 `build` 及 `bitbake-getvar` 查询步骤有差异。收尾前对受影响部分复核和补证，并核对正文引用的配套标签是否已可由读者取得。VY5-09 继续留在对应平台阶段。

### 配套工程标签推送（2026-11-30）

- 按用户明确要求，从 `tiger:/home/oops/workspace/meta-tiger` 将现有 `refs/tags/chapter5` 推送至 GitHub。通过 `git ls-remote` 核对远端注释标签对象及其解引用提交与本地一致，书稿引用的标签已在 GitHub 可见。T-018 仍待新版差异复核、主线合入及最终版本回写。

### 主线核对与工作区版本回写（2026-12-01）

- GitHub 书稿 `main` 与本机一致，正文 `yocto/task06-5-写第一份MACHINE配置.md` 的 Git blob 为 `330e1696244f064991c01a0b2b8ada08d6d7d8fd`，与 D-019 的通读确认一致。
- `tiger:/home/oops/workspace/meta-tiger` 的 `main` 从 `79d9696c1d37fcbf65724eb05a253b3168d2eab7` 快进到 T-018 功能分支头并推送。GitHub `main` 和 `chapter5` 均解析到 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`。BitBake 检查了 `MACHINE`、`DEFAULTTUNE`、`KERNEL_IMAGETYPE` 和 `SERIAL_CONSOLES` 的实际解析，minboot 源码通过 C 编译语法检查。原临时 bugfix 提交 `8d65601` 由工程仓库本地的 `refs/archive/t-018-minboot-uart-greeting` 保存。
- `chapter4` 标签中的固件输出为 `TIGER-CH4: Hello from UART0!`，当前第 4 章书稿采用 `TIGER: Hello from UART0!`。后一行与工程 `main` 及 `chapter5` 中的实现一致。

## T-019：第 6 章《集成 TF-A》配套工程、书稿修订与评审

- 主要负责人：project-manager（章节计划、推动交付及验收）。architect 负责启动阶段与接口契约，yocto-engineer 负责上游配方、平台 patch 集成及构建运行取证，qemu-engineer 负责本章确需的模型改动及模型测试，writer 负责章节蓝图与正文，reviewer 负责独立审校，用户负责最终通读确认。
- 状态：in_review（用户已完成第 6 章书稿审校，待发行核验）。
- 授权来源与日期：2026-12-01，用户明确要求先暂缓 T-018 两项核对，直接启动下一章并创建 feature 分支。见 [D-020](DECISIONS.md)。
- 变更类型：feature。
- OPC 开发分支与目标：`feature/book-yocto/t-019-chapter6-tfa` → `project/book-yocto`，启动基线 `a92807084a1b6603c139e4a2d77e7b89731ba4df`。
- OPC 合入前目标提交：合入前实录，以届时核对的项目长期分支为准。
- 成果物仓库及开发分支：
  - 书稿 `git@github.com:yinzhongkai/book-yocto.git`，`D:/book-yocto`，`feature/t-019-chapter6-tfa` → `main`，启动基线 `7eee7220c20b23a2c4cb9785051d6681a7a9ef1a`。当前通读稿位于 `D:/book-yocto/yocto/task07-6-集成TF-A：让芯片_上电_.md`，已整理到本地 `main@1e9d98d4617f049470cc5fb6b22659588639f822`，审校时工作树文件 SHA-256 为 `845ddc5eb4d4ad04629f317ecbdc5db047f57b7205aacc6bfdf9ed5e11075b84`。
  - 配套工程 `git@github.com:yinzhongkai/meta-tiger.git` 本轮按用户明确指定在 `tiger:/home/oops/workspace/meta-tiger` 操作，`feature/t-019-chapter6-tfa` → `main`，启动基线 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`（与 `chapter5` 标签同一提交）。整理前的开发分支提交为 `d2a32cc5acca17a8749653ac52b4271381600071`，整理后本地 `main@75875ec9c4c9cbfc49f56f5e831e543aa27a479f` 包含 `tfa-image.bb`。四份 TF-A 补丁按序应用，结果与常用开发检出的源码提交 `7764393687c60ef486af3b53dd4a370e77f66076` 逐文件相同。
- 成果物仓库合入后的最终提交：配套工程 `main@75875ec9c4c9cbfc49f56f5e831e543aa27a479f`，标签为 `chapter6`，均已推送 GitHub。书稿本地 `main@1e9d98d4617f049470cc5fb6b22659588639f822`。
- 目标与范围：承接第 5 章的 `tiger-aarch64` 配置，交付可取得、可复验的 TF-A 集成工程及第 6 章正文。用 `meta-arm` 实际上游配方与 `meta-tiger` 的追加文件、补丁和必要配置实现 tiger 差异。以已准备的配套工程讲解依赖、配方匹配、平台参数、构建和部署产物。T-017 中与本章直接相关的源码和交付表述在本任务处理。
- 输入与依赖：[D-010、D-013、D-017、D-018](DECISIONS.md)、[A-002 第 5 节](artifacts/A-002-book-polishing-plan.md#5-逐章叙事建议从配套工程出发)、[A-005 v0.2](artifacts/A-005-tiger-platform-design.md) 的已批准最小平台及后续接口约束、第 5 章已确认正文和 `chapter5` 工程。待锁定实际 Poky、`meta-arm` 与 TF-A 的兼容版本和层依赖，待确认本章使用的装载方式、介质、产物和可运行到的阶段。
- 优先级：未设定。按用户指示作为当前推进章节。
- 完成条件与确认方式：
  1. 固定上游版本、层依赖、启动契约和本章验收终点，完成所需技术核对及设计确认。若本章采用 SPI NAND 读取 BL2 或 FIP，按 A-005 先验证介质、模型、实际片选和 TF-A IO，保留读回字节与输入镜像的比对证据。
  2. 在清理临时 workspace 覆盖后实测配方选择、`MACHINE`、平台与构建参数、部署文件及其内容，并按所选启动终点保留启动命令、介质输入和实际日志。分别记录成功构建、产物验证和实际运行覆盖。用精确提交及可取得的工程引用交付。
  3. 章节开头承接第 5 章已完成的机型配置。正文从实际工程取件和读代码开始，替换现稿的内部 fork、占位 `SRCREV`、假定产物和启动日志。按既定体例说明实际步骤、预期输出与适用范围。
  4. 固定稿件及配套版本，完成独立审校、问题复核和用户通读确认，合入各主线、回写精确版本并按策略清理分支。
- 进展：上一轮作者修订 R6-005～010，独立复核六项均通过，R6-001～004 沿用已闭环记录。本轮 Yocto 工程完成 TF-A 按阶段拆分及正式复验，项目经理按新源码和实测记录同步第 6 章正文。
- 成果与验证证据：本轮覆盖 TF-A 2.10.4 追加文件匹配、四份补丁应用、同一隔离构建目录的暖缓存构建、QEMU 启动至 BL31 早期停驻及四类 FIP 拒绝，详见下方 yocto-engineer 署名记录。上一轮的显式层依赖和 minboot 回归另有固定证据。 [显式层依赖实测](artifacts/work-records/t019-chapter6-explicit-layer-20261201.md) · [对应原始归档](artifacts/work-records/t019-chapter6-explicit-layer-raw-20261201.tar.gz)
- 合并与清理状态：2026-12-04 上一轮书稿 `92b03deea4a780d38995c528d42592ccf41f8d55` 及工程 QEMU 格式更新 `e3625901c1ebeba233aa946a589b3fd8508eb259` 已推送各自的 feature 分支。本轮配套工程 `main` 和 `chapter6` 标签已推送 GitHub，整理提交用的本地临时分支已删除。书稿已整理为一条提交并快进合入本地 `main`，书稿远端更新和读者取件复核留待发行阶段。
- 阻塞与下一位行动人：project-manager 在发行阶段核对公开 `chapter6` 的干净取件，以及从第 5 章 `build` 接续构建和启动的读者流程。
- 更新日期：2026-12-11。

### 第 6 章代码准备与事先审校（2026-12-01）

- 授权与分工：用户指示“你先通知对应的成员准备第6章所需要的代码”，并确认“另外第6章事先的审校也可以开展起来”。先安排 architect 核定现有模型与候选启动路线，交付分阶段装载表、所需代码与依赖、验证判据和待确认设计项。初稿独立预审排在架构阶段之后，由 reviewer 执行。按确认的契约由 yocto-engineer 负责上游依赖锁版、`.bbappend`、平台 patch、部署与证据。涉及模型改动时，由 qemu-engineer 先交付相关模型与测试。共用仓库按串行约定切换。
- 固定受评稿：`D:/book-yocto` 的 `feature/t-019-chapter6-tfa@7eee7220c20b23a2c4cb9785051d6681a7a9ef1a`，第 6 章 Git blob `b3c1bb4396218065e7bf49eb5f4e844fe16c1402`，工作树文件 SHA-256 `98d1b42056eaf2e142ebfb6f3c8faa5ca8eead23e6fba473c998f5c33cb062fe`。工程事实以 `meta-tiger@cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`、A-005 v0.2 和对应证据为起点。评审完成前保持受评正文稳定。尚待工程交付的命令、产物和输出登记为待实测。
- reviewer 的预审交付：按 D-010、D-013、D-017、D-018 与 A-004 v0.5 检查衔接、源码来源、配套取件、构建与启动示例、章节层次和读者路径。使用 `R6-001` 起的编号，记录位置、依据、影响和需修改或实测的判据，给出署名结论与未覆盖项。按第 6 章最终代码版本再安排对应复核。

项目经理已完成首轮稿件差异核对，作为独立预审输入。

| 位置 | 初步发现及核对项 |
|---|---|
| 章首、第 3～9 行 | 用旧稿的 `bitbake -e`、`linux-tiger` 报错和标签完成情况承接上一章。已确认的第 5 章结尾停在 `tiger-aarch64` 配置与变量查询。预审核对新章的实际前置及成功判据。 |
| §6.3～6.6 | §6.5 使用内部 `tf-a-tiger` fork 和占位 `SRCREV`。按 D-013、D-018 改用真实上游配方和准备好的配套补丁。层依赖、配方版本、构建参数和部署清单随工程版本核验。 |
| §6.1～6.2、§6.7 | 现稿将三级构建产物与单条 `-bios bl1.bin` 的运行范围连在一起。按架构交付和实测分别核对 BL1 入口、BL2/FIP 的介质和加载路径、实际部署文件及可观察的终点。 |
| 全章标题层次 | 章标题使用二级标题，节标题使用三级标题。按第 5 章已确认体例复核层级及受影响引用。 |

### architect 启动契约与工程输入交接（2026-12-01）

- 记录人：`book-yocto / architect`。设计准备与基线静态核对已完成。候选方案提交用户确认，代码、产物与运行验收待工程交付。依据 [A-005 v0.2](artifacts/A-005-tiger-platform-design.md) §3、§4、§6、§7.1、D-010、D-013、D-014、D-018～D-020 及已确认的第 5 章。
- 版本核对：OPC 起点为 `feature/book-yocto/t-019-chapter6-tfa@c0fcd5e368d8b5755e1c1ee3c43329ede9fd99fa`，目标 `project/book-yocto@a92807084a1b6603c139e4a2d77e7b89731ba4df` 是其祖先。书稿远端匹配声明，`D:/book-yocto` 的 `feature/t-019-chapter6-tfa` 与本地 `main` 均为 `7eee7220c20b23a2c4cb9785051d6681a7a9ef1a`。第 6 章 blob `b3c1bb4396218065e7bf49eb5f4e844fe16c1402`，工作树 SHA-256 `98d1b42056eaf2e142ebfb6f3c8faa5ca8eead23e6fba473c998f5c33cb062fe`。第 5 章 blob `330e1696244f064991c01a0b2b8ada08d6d7d8fd` 与 D-019 一致。书稿跟踪文件干净，保留原未跟踪 `yocto/debug.log`。
- 通过已获准的一次只读 SSH 核对 `tiger:/home/oops/workspace/meta-tiger`，远端地址匹配声明，当前 `feature/t-019-chapter6-tfa` 干净，HEAD、服务器本地 `main` 与 `chapter5` 解引用均为 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`。Poky 检出为干净的 `scarthgap@77d1feb37e280733684ae8a9449fb031d5d7ff40`。预期位置 `/home/oops/workspace/meta-arm` 不存在，未核实其他位置、有效 `BBLAYERS`、本章配方解析或编译器实际选择。
- 已有能力：第 5 章 `tiger-aarch64` 提供单核 A53/TCG、1024 MiB 的构建配置和 QEMU 参数。固定模型已有地址 `0x0` 的 1 MiB ROM、从 `0x40000000` 开始的 1 GiB RAM、`0x09000000` 的 24 MHz 轮询 PL011。QEMU 按 raw 字节将 BIOS 装入 ROM，CPU0 从 `PC=0`、安全 EL3h 执行。现有 RAM 由 QEMU 直接提供。本基线没有 TF-A append、tiger 平台补丁、FIP 介质，也没有已接线的 GIC、SPI NAND 或独立启动 SRAM。原 `minboot-image` 只匹配 `tiger`，它的日志及宿主复位证据属于裸固件阶段。[机型配置](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/cdf0add3bac20883ec4dd30495b5ab3db8c1f45a/conf/machine/tiger-aarch64.conf) · [固定 QEMU patch](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/cdf0add3bac20883ec4dd30495b5ab3db8c1f45a/recipes-devtools/qemu/files/0001-arm-add-minimal-tiger-machine.patch) · [minboot 配方](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/cdf0add3bac20883ec4dd30495b5ab3db8c1f45a/recipes-core/images/minboot-image.bb)

#### 推荐启动路线与分阶段验收

建议本章采用**显式的内存映射只读测试介质装载独立 FIP**，以 BL31 早期入口处的受控停机为运行验收终点。QEMU 放置的是供固件读取的 FIP 字节，BL2 和 BL31 的运行区由 TF-A 逐级装载。该方案保留真实镜像读取和控制权交接，将 SPI NAND 接入留到实际采用该介质的章节。

| 阶段 | 候选契约与待补输入 | 可复验判据 |
|---|---|---|
| QEMU → BL1 | `-bios` 指向本轮部署的 raw `bl1.bin`，复用 ROM 起始地址 `0x0` 和安全 EL3h。平台 patch 须核对 BL1 链接入口、映像大小及 ROM 内载荷，另给可写的栈/data/BSS、向量和 PL011 早期控制台。只读介质须有明确 FIP 输入、物理基址、长度、可见性与失败诊断。 | 保存最终 argv、QEMU 和 BL1/FIP 摘要、BL1 ELF/链接 map。确认 CPU0 复位入口对应本轮 BL1 符号，并实际执行到 BL1 的可观察点。单独提供 `-bios bl1.bin` 只能提供 BL1 输入。 |
| BL1 → BL2 | 推荐上游常规 AArch64 BL1 启动路径，BL1 按 `BL2_IMAGE_ID` 从同一 FIP 的 `tb-fw` 条目读取 BL2，再进入安全 EL1。候选优先评估已映射 RAM 内的专用可写区。若选择 A-005 的启动 SRAM 预留，须先由 QEMU 实例化并核对区间。TF-A 平台内存表、链接、IO 映射和 CPU 的实际物理地址须一致。 | 保存 FIP 条目、源偏移、读取长度、目标地址及入口。将读取字节与构建出的 BL2 对账，用 BL2 入口或独有阶段日志证明实际执行。对缺失或坏 FIP 留下可判定的失败位置和输出。[BL1 加载路径](https://raw.githubusercontent.com/TrustedFirmware-A/trusted-firmware-a/569e16caad976a0684147da1ecc6333fd9b7f813/bl1/bl1_main.c) · [AArch64 入口上下文](https://raw.githubusercontent.com/TrustedFirmware-A/trusted-firmware-a/569e16caad976a0684147da1ecc6333fd9b7f813/bl1/aarch64/bl1_context_mgmt.c) |
| BL2 → BL31 | BL2 从同一介质读 FIP 的 `soc-fw`，装入已核对的 BL31 常驻区并传递入口、异常级及参数。默认 BL2 非 EL3 的路线通过 SMC 由 BL1 转交 BL31。核对 BL1 可写段、BL2、BL31、FIP 窗口、参数及页表的区间和生命周期，禁用未经验证的配置与认证能力声明。FIP 至少含本路线所需的 BL2、BL31 及实际启用的配置条目，独立 raw BL1 另交付。[TF-A 打包规则](https://raw.githubusercontent.com/TrustedFirmware-A/trusted-firmware-a/569e16caad976a0684147da1ecc6333fd9b7f813/Makefile) · [BL2 交接路径](https://raw.githubusercontent.com/TrustedFirmware-A/trusted-firmware-a/569e16caad976a0684147da1ecc6333fd9b7f813/bl2/bl2_main.c) | 将 `fiptool info` 和解包摘要与同一构建的 BL2/BL31 核对，保存装载地址、长度、PC/EL 和参数依据。用实际 BL31 入口证据及本构建独有的串口终点或匹配 ELF 的调试断点确认执行。 |
| 无 BL33 的终点 | `NEED_BL33=no` 只控制构建和打包侧对 BL33 的要求。还要让本章平台的 BL2 装载/交接描述与无 BL33 一致，并在 BL31 明确进入受控终点，早于正常世界交接及模型尚未提供的初始化依赖。若拟宣称运行时服务就绪，另核对 GIC、平台电源/PSCI 等实现与证据。上游常规 BL31 会取下一镜像入口，不能用静默、超时、异常或“准备移交”文案判定成功。[上游镜像描述示例](https://raw.githubusercontent.com/TrustedFirmware-A/trusted-firmware-a/569e16caad976a0684147da1ecc6333fd9b7f813/plat/qemu/common/qemu_bl2_mem_params_desc.c) · [BL31 下一镜像处理](https://raw.githubusercontent.com/TrustedFirmware-A/trusted-firmware-a/569e16caad976a0684147da1ecc6333fd9b7f813/bl31/bl31_main.c) | 启动日志按顺序覆盖 BL1、BL2 和 BL31，观察点与当次产物地址及 EL 匹配，并观察到明确的章内终点。记录宿主退出方式；本章覆盖止于已验证的 BL31 早期入口和终点。 |

若用户选择在本章接入 **SPI NAND**，最小读取链必须先打通。QEMU 交付实际 SPI 主控、可由 guest 驱动的片选及其复位未选中状态、匹配芯片的 reset/status、页读到缓存及缓存读取行为。平台输入固定芯片几何、后端格式、镜像摘要和逻辑偏移，按实际芯片/控制器明确 OOB、ECC 与坏块处理。TF-A 交付 BL1/BL2 所用的 SPI 初始化、IO 与 FIP 解析；若改走独立 raw BL2 区，须明确 BL1 的唯一实际来源和 FIP 的对应布局。分别对账固件从介质读回的字节与输入镜像，记录一次越界、错误或缺失输入的可判定行为。A-005 内的窗口、几何和分区值仍是候选。该门槛只需支撑首次读取，写擦、UBI 与 A/B 不在本章验收内。

#### 工程交付与正文范围

- **qemu-engineer** 提交介质与地址映射的功能 patch 和模型验证记录，表明主机输入、guest 可读范围和复位后的行为。若采用只读窗口，核对映射不重叠、客体读取字节、写入不会改变介质及缺失/非法输入的诊断。若须新增 SRAM 或中断设备，列出实际地址、必要性和测试覆盖。保留第 4 章普通 minboot 的构建启动回归，并区分模型测试与 TF-A 系统证据。
- **yocto-engineer** 锁定可取得的 Poky、`meta-arm` 精确提交、对应层依赖与实际启用配方。上游 Scarthgap 候选为 `trusted-firmware-a_2.10.4.bb`，该配方公开的 `SRCREV_tfa` 为 `569e16caad976a0684147da1ecc6333fd9b7f813`，`meta-arm` 依赖 `core`、`arm-toolchain`。本地 `meta-arm` 尚未锁定，上述候选供工程核对。保留上游来源，通过 `meta-tiger` 内的机型适配、`.bbappend` 和追加到 `SRC_URI` 的平台 patch 集成。记录配方选择、兼容范围、实际 `PLAT`、编译和安装目标、部署依赖及补丁应用顺序。解除临时 workspace 覆盖后，以真实 TF-A 目标构建并保存退出码、实际文件和软链接、大小、SHA-256、FIP 条目、ELF/map 和启动回执。[Scarthgap 配方索引](https://layers.openembedded.org/layerindex/recipe/405677/) · [配方源](https://raw.githubusercontent.com/jonmason/meta-arm/scarthgap/meta-arm/recipes-bsp/trusted-firmware-a/trusted-firmware-a_2.10.4.bb) · [层依赖](https://raw.githubusercontent.com/jonmason/meta-arm/scarthgap/meta-arm/conf/layer.conf) · [构建和部署规则](https://raw.githubusercontent.com/jonmason/meta-arm/scarthgap/meta-arm/recipes-bsp/trusted-firmware-a/trusted-firmware-a.inc)
- **reviewer / writer**：现稿 §6.1～6.2 需按模拟平台改写 BL1 的 ROM 入口及 BL2 的内存准备，现有 QEMU RAM 不支持“完成 DDR 训练”的结论。§6.3～6.6 替换内部 fork 和占位 `SRCREV`，讲最终配套工程的增量。§6.7 改用实交付的 TF-A 构建目标和实际介质输入。按 D-018 从固定配套工程取件，先验配方构建，再验 BL1/BL2/BL31 与 FIP 产物，最后按运行证据描述实际到达的阶段。整镜内核诊断、BL33/U-Boot、Linux 启动、PSCI 功能及可信启动认证各有独立验证条件。若 BL31 终点尚未取得证据，正文只承诺已验证的产物和实际到达的阶段，余项继续挂账。
- **请用户确认的设计选择**：是否采用本章的只读 FIP 测试介质并把 SPI NAND 留给首次使用对应章节，以及是否以“实际执行到 BL31 早期入口并受控停机”作为无 BL33 的验收终点。若要求 SPI NAND 或标准 BL31 运行时服务纳入本章，应先落实相应前置。BL2/BL31 链接区间、介质容量和实际构建选项由工程成员在确认路线后提交可核对的版本。
- 本轮只读核对书稿和工程，写入本署名记录。无新 BitBake、QEMU、FIP 解包或固件执行结果。第 6 章正文和工程源码保持固定版本。下一位按既有安排由项目经理衔接 `reviewer` 做独立预审，随后安排模型与 Yocto 工程交付。

### TF-A 源码开发及补丁交付（2026-12-01）

- 按 [D-021](DECISIONS.md) 调整 T-019。yocto-engineer 先核对可取得的 Scarthgap `meta-arm` 精确提交、锁版 TF-A 配方及有效机型匹配，在本章构建配置中依次注册 `meta-arm-toolchain` 和 `meta-arm`。按第 4 章的实际源码目录布局，首次导出示例采用 `devtool modify trusted-firmware-a /home/oops/workspace/sources/trusted-firmware-a`。执行前核对开发配置、目的目录和已有检出，保持共享构建配置可恢复。
- 在导出的 Git 检出中将 tiger 源码变更整理为可审阅提交。以 `devtool finish trusted-firmware-a /home/oops/workspace/meta-tiger` 为交付入口，核对生成的 `.bbappend` 和补丁，补齐适用机型、平台参数、层依赖、构建目标与部署配置。正式文件从声明的工程 feature 分支交付。本地源码和 Git 历史保留。
- 退出临时 `devtool` 覆盖后，以锁定的层版本和配套工程重建，核对配方解析、补丁应用、部署文件及按已确认启动终点取得的证据。qemu-engineer 继续沿用 QEMU 的现有持久检出处理本章确需的模型增量。writer 和 reviewer 按这个开发与交付边界核对叙事，读者主线按 D-018 使用准备好的配套工程。
- 2026-12-01 用户追加“先把功能开发好，再对着功能进行书上编写”。工程准备和实测优先。先做与启动介质无关的上游版本锁定、层注册、配方检查和源码导出。已登记的预审问题作为后续核对输入。功能、配套提交、构建产物和运行证据齐备后，再安排 writer 修订和 reviewer 依据实际版本复核。

### 用户确认第 6 章启动路线（2026-12-01）

- 按 [D-022](DECISIONS.md) 采用 architect 建议的独立只读 FIP 介质。单独加载 raw BL1，TF-A 从 FIP 实际读取并逐级运行 BL2、BL31，本章以进入 BL31 早期入口后受控停止为验收终点。固件和模型以架构交接中列出的入口、存储映射和字节对账判据为依据。
- 先由 yocto-engineer 锁定上游、导出 TF-A 源码并固定配方和产物输入，再由 qemu-engineer 实现与验证只读窗口、失败诊断和 minboot 回归。yocto-engineer 据实交付平台补丁、`.bbappend` 和配套产物，在解除开发覆盖后构建并取证。架构师核对约定的介质、地址和控制权交接。设计确认记录与实际运行结果分别追踪。
- 2026-12-01 用户授权 project-manager 在用户休息期间代为协调第 6 章成员工作直至完成。由项目经理按串行约定逐个通知、核对交付、安排修复与复核，并据实维护任务记录。

### yocto-engineer 的 TF-A 取件与 FIP 工程准备（2026-12-01）

- 本阶段准备完成。按 D-021、D-022 刷新身份与授权。OPC 起点 `e88114beaca2a359ae2686e4d2f1e7186df8b08c`，第 6 章固定在书稿 `7eee7220c20b23a2c4cb9785051d6681a7a9ef1a`、blob `b3c1bb4396218065e7bf49eb5f4e844fe16c1402`。虎机工程为 `feature/t-019-chapter6-tfa@cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`。Poky 为 `scarthgap@77d1feb37e280733684ae8a9449fb031d5d7ff40`，BitBake 2.8.1。
- 在 `tiger:/home/oops/workspace/build-t019-tfa` 注册同一官方 `meta-arm` 检出 `scarthgap@0a4b911d9fd63ab29c4532a907fae3282dbdcfe4` 中的 `meta-arm-toolchain` 和 `meta-arm`。上游配方默认跳过 `tiger-aarch64`。仅在隔离配置加入机型匹配及候选 `PLAT=tiger`、`NEED_BL33=no`，实测选中 `trusted-firmware-a 2.10.4`，锁定 `lts-v2.10@569e16caad976a0684147da1ecc6333fd9b7f813`，候选构建和安装目标为 `bl1 bl2 bl31 fip`。
- 原配方 Git 地址超时后，用指向同一锁定提交的 TrustedFirmware-A 官方镜像补取。`devtool modify trusted-firmware-a /home/oops/workspace/sources/trusted-firmware-a` 退出 0，`EXTERNALSRC` 对应持久检出。`devtool-base` 为上述上游版本，`devtool` 和 `devtool-patched` 为 `847f6afbe6c993fe16d8f104ec612a73db10a025`。实际机型生效的原有补丁已用稳定 `patch-id` 对账，源码工作树干净。
- `bitbake fiptool-native` 退出 0。用实际工具生成、解析并解包 `build-t019-tfa/t019-fip-fixture/transport-only.fip`，两份载荷均逐字节比对通过。FIP 共 `0x2188` 字节，BL2、BL31 的文件偏移分别为 `0x88`、`0x1088`。给 QEMU 的候选窗口为 `[0x0A000000, 0x0B000000)`。下一阶段先核对实际映射、只读性、边界/无效输入、宿主复位与 `minboot` 回归，真实 TF-A 固件由后续平台集成交付。
- 署名证据见 [TF-A 工程准备与 FIP 交接报告](artifacts/work-records/t019-chapter6-tfa-preparation-20261201.md) 和[原始输出归档](artifacts/work-records/t019-chapter6-tfa-prep-raw-20261201.tar.gz)。本轮 BitBake 服务已停止，保留隔离构建、TF-A 持久历史和模型样本。共享配置、QEMU 持久源码、书稿及工程版本核对一致。正式平台补丁、`.bbappend`、解除开发覆盖后的目标固件构建及 BL31 运行验证留待模型交接后接续。

### qemu-engineer 的只读 FIP 模型交付（2026-12-01）

- 执行人 `book-yocto / qemu-engineer`。按 D-021、D-022、架构交接和 Yocto 准备回执完成 QEMU 模型实现与验证。OPC 起点 `3411cfbf0cfa7e099bae3104adfd5fee43fb47c1`。固定书稿为本地 `feature/t-019-chapter6-tfa@7eee7220c20b23a2c4cb9785051d6681a7a9ef1a`，第 6 章 blob `b3c1bb4396218065e7bf49eb5f4e844fe16c1402`。Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`，工程起点 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`。
- **工程交付。** `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-019-chapter6-tfa@ba75dba41567cfe25b5b44f51b56bd9bfcdadbfd` 干净。新增 `recipes-devtools/qemu/files/0002-arm-tiger-add-read-only-fip.patch`，SHA-256 `4fb113cf18c6eb2bcacdafcd8a1de8d7bdf3ec717b4dfd90d7d36245397b6ad1`；`recipes-devtools/qemu/qemu-system-native_8.2.7.bbappend` 在既有 `0001` 之后追加该补丁，SHA-256 `e534ec84988e263c7c1b6116fe6639425022540dddd5ce143676376f5b7eb59f`。QEMU 源码提交 `77e4e217d1e9444fdef89f16402486535104806d` 基于 `56cca1395ef631f2b8300f708e9aaa56555429ef`，由持久 Git 检出的同名 feature 分支保留，链接工作树位于 `tiger:/home/oops/workspace/build-t019-qemu/qemu-source`。补丁对应该提交，`hw/arm/tiger.c` blob 为 `a59abea28c65331972945958feb6868bd3538419`。工程提交留在该 feature，待 Yocto 接续。
- **FIP 输入契约。** QEMU 启动时用 `-machine tiger,fip=<文件>` 接收独立 FIP。接受长度 `1..16777216` 字节的可读普通文件，按实际长度将文件的字节快照映射到 `[0x0A000000, 0x0A000000 + L)` 的只读 ROM。其容量上限为 `[0x0A000000, 0x0B000000)`，与启动 ROM、PL011、DDR 和 A-005 预留区无交叠。未提供 `fip` 时该窗口保持未映射。raw BL1 仍单独通过 `-bios` 加载到地址 0，从安全 EL3h 入口启动。FIP 条目、ToC、认证及平台 IO 由固件处理；TF-A 的 BL1/BL2 应对照物理基址、实际 FIP 长度及条目边界配置读取。
- **正式配方验证。** 在隔离的 `tiger:/home/oops/workspace/build-t019-qemu` 使用 `MACHINE=tiger`，排除 workspace/externalsrc 层，并使用现有下载缓存和 sstate 镜像。运行 `bitbake -c patch qemu-system-native` 与 `bitbake minboot-image` 均退出 0。实际补丁应用顺序、两处 `tiger.c` 的逐字节对账及编译记录已归档。最终构建 741 项任务成功，其中 728 项无需重跑。最终补丁 `checkpatch` 为 0 错误、0 警告，最终编译日志无 `tiger.c` 警告。复验使用隔离构建的 `tmp/work/x86_64-linux/qemu-helper-native/1.0/recipe-sysroot-native/usr/bin/qemu-system-aarch64`（QEMU 8.2.7），SHA-256 `94e8390b0c8cabe03d5f4ffefbe5527bc8759bd8ed75e3be8d0ecd93225b3760`。
- **最终实测 13 项全部通过。** `transport-only.fip`（8584 字节，SHA-256 `3ede04bb687a5a450c147e0aeb1415c57d34009c5b2d49f0f915407e06eba08a`）实测只读映射为 `[0x0A000000, 0x0A002188)`。宿主读回和 guest 复制到 DDR 的数据均与输入逐字节一致，覆盖两个 4 KiB 页边界。guest 在偏移 `0`、`0xfff`、`0x1000` 写入后 ROM 内容无变化，同一 QEMU 进程经宿主复位后重复读写结果一致。1 字节与恰好 16 MiB 输入及其末字节均可读。空参数、路径缺失、零长、超大、目录、FIFO、权限拒绝以及仅给 FIP 未给 BIOS 的 8 个用例均按预期退出 1 并给出相应诊断。
- **未传 FIP 的 minboot 回归。** 以 `chapter4@79d9696c1d37fcbf65724eb05a253b3168d2eab7` 的发布源码独立重编 raw minboot，在最终 QEMU 上直接启动。以当前配套工程的 minboot 通过隔离构建的 `runqemu` 和实际 `minboot-image-tiger.qemuboot.conf` 启动。两者都确认 FIP 窗口未映射，EL3h/PC=0 和 UART 复位值符合第 4 章契约，分别输出三次各自的 `TIGER-CH4: Hello from UART0!`、`TIGER: Hello from UART0!`（冷启动及两次同进程宿主复位），并受控退出 0。重编的第 4 章 raw 固件与共享构建中留存的历史二进制摘要不同，复验依据发布源码和观察到的执行行为。
- **接续及证据。** Yocto 可使用上面的最终 helper 路径，以真实 `bl1.bin` 和 `fip.bin` 分别替换下方命令的变量，按本契约接入平台 IO。启动试验的完整 argv、QMP 记录、CPU 指令探针及原始读回文件位于 `tiger:/home/oops/workspace/build-t019-qemu/t019-qemu-evidence/final-run` 及其父目录。OPC [原始证据归档](artifacts/work-records/t019-chapter6-qemu-fip-raw-20261201.tar.gz) 已与服务器摘要核对，SHA-256 为 `64fc5f7d14676e30f801f4a8fef42f37ef787747d68bc4af38736f542507fc95`。隔离 BitBake 已停止，QEMU 运行已退出。共享构建和 TF-A 隔离配置、两个开发覆盖、FIP 样本及原有 QEMU refs 已复核，书稿仍在上述固定版本。本轮证据覆盖模型传输及 minboot。真实 TF-A 的 BL1 → BL2 → BL31 和章内受控终点留给下一阶段实测，T-019 整体保持 `in_progress`。

```bash
QEMU=/home/oops/workspace/build-t019-qemu/tmp/work/x86_64-linux/qemu-helper-native/1.0/recipe-sysroot-native/usr/bin/qemu-system-aarch64
"$QEMU" -machine "tiger,fip=$FIP" -accel tcg -cpu cortex-a53 -smp 1 -m 1024 -bios "$BL1" -nic none -display none -serial stdio -monitor none
```

### yocto-engineer 的 TF-A 平台、正式配方与启动验收（2026-12-01）

- 执行人 `book-yocto / yocto-engineer`。D-021、D-022 的本轮工程实现和实测完成，供架构复核。OPC 起点 `1c02cd160096cb7b29732b32c305c659d86c3c15`，固定书稿 `7eee7220c20b23a2c4cb9785051d6681a7a9ef1a`，第 6 章 blob `b3c1bb4396218065e7bf49eb5f4e844fe16c1402`。Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`，BitBake 2.8.1，meta-arm `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`，TF-A 配方 2.10.4 的上游 `SRCREV_tfa=569e16caad976a0684147da1ecc6333fd9b7f813`。
- **工程交付。** TF-A 持久源码 `tiger:/home/oops/workspace/sources/trusted-firmware-a` 的 `devtool@d9bce9bf95d134bdc5c94cad93df5d6578254685`。经 `devtool finish` 导出，正式配套工程 `tiger:/home/oops/workspace/meta-tiger` 为 `feature/t-019-chapter6-tfa@46f6fc0e2b0335cd8e591ea58fe26cf324da2e70`。仅登记 `meta-arm` collection 时加载版本锁定的动态 append，补丁和参数仅匹配 `tiger-aarch64`。构建与部署目标 `bl1 bl2 bl31 fip`，`PLAT=tiger`，`DEBUG=1`，平台 `NEED_BL33=no`。导出补丁稳定 patch-id 与源码提交相同，正式 `do_patch` 后的 `plat/tiger` 与持久源码逐文件相符。
- **正式重建。** `tiger:/home/oops/workspace/build-t019-tfa-formal` 按锁定层配置重建，配方环境无 workspace 层及 `EXTERNALSRC`。`bitbake trusted-firmware-a` 退出 0，完成 934 项任务，其中 878 项无需重跑。实际产物在该构建的 `tmp/deploy/images/tiger-aarch64`，独立 raw BL1 为 24053 字节，FIP 为 49634 字节，FIP 仅含偏移 `0x88` 的 BL2（20809 字节）与偏移 `0x51d1` 的 BL31（28689 字节）。三个阶段的 ELF、链接 map 和部署哈希已归档。
- **运行结果。** 在既有 QEMU 8.2.7 helper（模型源码 `77e4e217d1e9444fdef89f16402486535104806d`）上，以正式 BL1 和 FIP 运行。物理读回的 ROM BL1、实长 FIP 与输入逐字节相符，BL2/BL31 的 FIP 解包、实际 DDR 装载和正式二进制也逐字节相符。GDB 核对 `0x0/EL3h → 0x40100000/安全 EL1h → 0x40400000/EL3h`，BL31 early setup 验证交接后输出停止标记，终态为 ELF `tiger_park` 内的 `0x40404420/EL3t`。无 GDB 冷启动同样到达该终点。缺失 FIP、坏 magic、越界 ToC 和截断 FIP 均在 BL1 给出区别明确的读异常或格式诊断并停驻，无 BL2 执行。正式六例的 QEMU 宿主进程均经 QMP 退出 0。
- **回归与交接。** 无 meta-arm 的旧 `MACHINE=tiger` 通过配方解析、minboot dry-run 和实际 `runqemu`，UART 为 `TIGER: Hello from UART0!`，QMP 退出 0。TF-A 开发覆盖已解除，共享 build 配置、QEMU 模型和工作区、书稿及原有数据已复核。本轮只覆盖 BL31 早期入口和受控停止。详见 [TF-A 系统实测报告](artifacts/work-records/t019-chapter6-tfa-system-20261201.md) 和[原始证据归档](artifacts/work-records/t019-chapter6-tfa-system-raw-20261201.tar.gz)（SHA-256 `9e05c15a327177b71e1a9e80bd99c1121c345e05463b4c591f74abdbdb31591f`）。项目经理衔接架构复核、正文修订和独立审校，T-019 整体继续 `in_progress`。

### architect 的 D-022 工程复核（2026-12-01）

- 复核人：`book-yocto / architect`。结论：**pass（D-022 固定工程的启动契约）**。两种正向启动与四种固件拒绝用例的源码、产物、读回和终态证据一致，未发现阻断该启动契约的问题。读者取件与从空目录复现留在 T-019 交付门槛，书稿尚待编写、独立审校和用户确认。
- 固定版本：OPC 起点 `feature/book-yocto/t-019-chapter6-tfa@5375cae9c25963ee9589dad88a70bebc8bddbc06`，`project/book-yocto@a92807084a1b6603c139e4a2d77e7b89731ba4df` 为其祖先。书稿 `D:/book-yocto` 的 `feature/t-019-chapter6-tfa@7eee7220c20b23a2c4cb9785051d6681a7a9ef1a`，第 6 章 blob `b3c1bb4396218065e7bf49eb5f4e844fe16c1402`，工作树 SHA-256 `98d1b42056eaf2e142ebfb6f3c8faa5ca8eead23e6fba473c998f5c33cb062fe`。书稿跟踪文件干净，原未跟踪 `yocto/debug.log` 未读、未暂存。
- 只读 SSH 实查：`tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-019-chapter6-tfa@46f6fc0e2b0335cd8e591ea58fe26cf324da2e70` 干净，远端地址符合声明，`main` 与 `chapter5` 均为其基线 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`。TF-A 持久检出为干净的 `devtool@d9bce9bf95d134bdc5c94cad93df5d6578254685`，QEMU 链接工作树为干净的同名 feature 分支 `77e4e217d1e9444fdef89f16402486535104806d`。Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40` 与 meta-arm `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4` 均干净。两份平台 patch 与各自源码提交的稳定 patch-id 分别为 TF-A `9e89c35aba806805e18ddee1a41838413e430808` 和 QEMU `7e9ffc8685668a193dce5aebe444eac7a7b7edfa`，逐一一致。现存 BL1/BL2/BL31、FIP 和 QEMU helper 的 SHA-256 与正式归档的 `18-formal-boot/inputs.sha256` 一致。
- 原始依据：重算[系统证据归档](artifacts/work-records/t019-chapter6-tfa-system-raw-20261201.tar.gz)与[模型证据归档](artifacts/work-records/t019-chapter6-qemu-fip-raw-20261201.tar.gz)的 SHA-256，分别为 `9e05c15a327177b71e1a9e80bd99c1121c345e05463b4c591f74abdbdb31591f` 和 `64fc5f7d14676e30f801f4a8fef42f37ef787747d68bc4af38736f542507fc95`。读取固定 QEMU `hw/arm/tiger.c` 与 TF-A `plat/tiger` 的平台定义、构建选项、映射、IO、异常及 early setup，直接对照读回字节、ELF、链接 map 和实测日志。[系统报告](artifacts/work-records/t019-chapter6-tfa-system-20261201.md)

| D-022 核对项 | 独立判断及写作依据 |
|---|---|
| ROM 与独立只读 FIP | 单独用 `-bios` 装 raw BL1，启动 ROM 为 `[0x0, 0x00100000)`。`-machine tiger,fip=…` 在 CPU 执行前复制普通文件到独立 ROM，接受 1 字节至 16 MiB，按文件实长映射，没传 FIP 则不映射。正式 FIP 窗口的有效部分为 `[0x0a000000, 0x0a00c1e2)`，最大窗口至 `0x0b000000`，与 ROM、PL011、DDR 及本章实际使用区域无交叠。模型归档 `final-run/result.json` 和冷/热复位读回支持跨页、受测写入不改字节、1 字节和 16 MiB 传输边界。模型样本只验证传输，正式两份固件载荷另见下一行。 |
| FIP → BL2 / BL31 的实际字节 | 从 QMP 物理读回 `fip.pmem` 独立读目录并切片，BL2 为 `0x88 + 0x5149`、BL31 为 `0x51d1 + 0x7011`，结束记录指向 `0xc1e2`，等于文件实长。切片分别与 `bl2.fip/bl31.fip`、GDB 入口处 `bl2.ddr/bl31.ddr` 逐字节相同，与正式部署摘要一致。复位暂停时 QMP 读出的 `bl1.pmem` 与正式 raw BL1 摘要一致。FIP 仅包含 `tb-fw` 和 `soc-fw`。 |
| 入口、参数及可写布局 | GDB 实测 `0x0/EL3h → 0x40100000/安全 EL1h → 0x40400000/EL3h`。BL2 的 `SCR_EL3=0x630`（NS=0），`x1=0x400000f0` 对应 BL1 的 `bl2_layout`。BL2 描述仅含 BL31，在 `BL2_RUNS_AT_EL3=0` 的构建中经 SMC 由 BL1 转交，BL31 的 `x0=0x40106180` 对应 BL2 的 `next_bl_params`。BL1、BL2、BL31 可写/链接保留区依次为 `[0x40000000,0x40100000)`、`[0x40100000,0x40400000)`、`[0x40400000,0x40800000)`。ELF 与 map 的实际尾地址分别为 `0x4000a000`、`0x4010f000`、`0x40408480`，栈、BSS、交接参数与实际使用的页表均在对应区间。本章用 QEMU 已提供的 DDR，BL1/BL2 映射启动 DDR、只读 FIP 和轮询 PL011，并区分自身代码与只读数据。 |
| 受控停驻与拒绝路径 | 带断点运行与无 GDB 冷启动均出现 BL31 交接通过及运行时服务之前停止的标记，终态 `0x40404420/EL3t` 落在该 BL31 ELF 的 `tiger_park` 内。四个拒绝用例均留在 BL1 的 `tiger_park`（`0x2a5c`），没有 BL2 标记。缺失和截断为带 FAR/ESR 的读异常，坏 magic 和目录越界为格式拒绝。源码只将 FIP 窗口内符合条件的同步外部读异常改走该诊断。六例宿主退出 0 来自 QMP 的 host quit，固件成败看具名输出和阶段终态。 |
| 正式构建与 minboot | `15-show-layers.stdout`、`15-formal-env.stdout`、`16-formal-build.*`、`17-quilt-applied-patches.txt` 证实正式隔离构建没有 workspace 层或 `EXTERNALSRC`，选中 TF-A 2.10.4 和两份顺序补丁，`tiger-aarch64 / PLAT=tiger / DEBUG=1` 部署四份固件相关二进制及三份 ELF。934 项完成、878 项无需重跑，构建使用既有缓存与同提交 premirror。系统归档 `19-*` 的旧配置没有 TF-A 动态 append，minboot dry-run 和实际 `runqemu` 均退出 0，收到当版 UART。模型归档另保留两版 minboot 的冷启和两次宿主复位。 |

#### 差异、级别与后续验收

- **A6-001 · P2，读者复现与发布条件。** 正式 TF-A 构建后的启动使用另一隔离构建树中已生成的 QEMU helper。服务器正式构建还使用 `build-t019-tfa/t019-tfa-upstream.git` 作为同提交本地 premirror。现有证据证明固定工程的启动链，读者从配套工程自行取得同版源码、生成 helper 和固件的路径尚待专门核验。验收时用公开可取得的精确工程修订、锁定层与同提交源或镜像，按候选正文在新构建目录从正式配方生成 TF-A 和含本章 patch 的 QEMU。记录来源、真实工具路径、产物和到达 BL31 终点的日志，读者步骤不得依赖仅在实验服务器预存的镜像或旧构建目录。
- **A6-002 · P3，正文事实与术语。** 旧稿 §6.1～6.2、§6.5～6.7 要回填实际的 QEMU 提供 RAM、上游锁版加平台 patch、独立 FIP、三个入口地址和 BL31 早期终点。用四类实际拒绝输入的 UART 和终态解释证据，不能把宿主退出 0 或 `NEED_BL33=no` 当成进入 BL31 的证明。正文复核以与固定配套提交、原日志和上述装载地址相符为条件。
- **作者可用结论与未覆盖范围。** 可记录标准 BL1/BL2 装载路径、BL31 early setup 校验实际交接及受控停驻、精确 FIP 两条目和证实的失败行为，标明适用版本。模型容量 16 MiB 是输送上限，固件只接受本章两条目布局并检查相应边界。进阶范围留待 SPI NAND、DDR 训练、BL33/U-Boot、Linux、多核、中断/PSCI、完整 BL31 服务、认证和安全内存隔离。未见针对无效 BL2→BL31 参数的专门运行用例，现有负向试验均停在 BL1。本次仅重算既有证据并读取固定源码，未重跑 BitBake、QEMU 或 GDB，未改受评书稿、工程或他人记录。

### 工程验收后的读者路径核验安排

- project-manager 接收工程 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70` 和 architect 的 D-022 复核 `fb8d7499cdca0e6a3ec70bd21207352ce1ce3014`。只读 FIP 的正式构建和运行判据已有证据。按 A6-001 补齐从确定的上游与正式配套工程取得源码、干净生成 QEMU helper 及 TF-A 并启动的读者步骤。
- 由 yocto-engineer 在同一新构建目录取用锁定版本的 Poky、`meta-arm` 和本章工程。验证公开可取得的 TF-A 同版本来源，核对层的注册顺序、相同机型下的构建命令和真实产物路径。通过本次构建生成的 helper 运行本次构建的 BL1 和 FIP，登记实际命令、产物、日志、退出方式和适用范围。说明配套 GitHub 取件与本地发布候选验证各自的当前状态。

### yocto-engineer 的 A6-001 读者路径实测（2026-12-01）

- 执行人 `book-yocto / yocto-engineer`。**本地配套候选的复现通过，公开配套取件待发布后复核。** OPC 起点 `6c11641f2083dbc99c6d495e185d9c0de97fa43c`。以 `git archive` 导出并复核 meta-tiger 候选 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70`，本轮工程仍为该提交。固定书稿 `7eee7220c20b23a2c4cb9785051d6681a7a9ef1a`，第 6 章 blob `b3c1bb4396218065e7bf49eb5f4e844fe16c1402`。
- Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40` 和 meta-arm `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4` 的精确对象经官方公网端点实取。Gerrit 的 TF-A 全量克隆在设定时限内未完成，首次 GitHub 克隆出现 TLS 断连。以官方 GitHub HTTPS 镜像为首选、官方 Gerrit 为备用，为 TF-A 的 fetch 命令指定 HTTP/1.1 后，BitBake 从无 TF-A 下载缓存的新目录实取成功，退出 0，核对 `lts-v2.10` 中配方锁定的 `569e16caad976a0684147da1ecc6333fd9b7f813`。
- 从上章 `/home/oops/workspace/build` 切换到 `tiger:/home/oops/workspace/build-t019-reader`。通过默认 Poky 三层、候选 meta-tiger、meta-arm-toolchain、meta-arm，针对 `MACHINE=tiger-aarch64` 运行正式配方。默认系统 QEMU 构建主动中断一次，随后在新目录改为 AArch64 的 TCG/串口实验配置，`bitbake trusted-firmware-a qemu-helper-native` 构建通过。实际编译的 QEMU 8.2.7 helper 由该目录的配方任务生成，以 `bitbake-getvar -r qemu-helper-native --value STAGING_BINDIR_NATIVE` 定位。BL1 和 FIP 来自同目录的 `tmp/deploy/images/tiger-aarch64`。
- 正文终端命令实际运行到 BL31 早期 handoff 并停驻，Ctrl+A 再按 x 后宿主退出 0。独立 GDB/QMP 复核了三阶段地址与异常级、同轮 FIP/DDR 字节对账、BL31 `tiger_park` 的 `0x40404420`，并重复四类 FIP 拒绝试验。所有试验 QEMU 已退出，新目录 BitBake 服务已停止。共享配置、持久开发树、旧章节及配套工程候选的终态已核对。
- 作者可用完整命令、真实 UART 和可发布性边界见 [A6-001 读者复现实测报告](artifacts/work-records/t019-chapter6-a6-001-reader-20261201.md) 与[原始证据归档](artifacts/work-records/t019-chapter6-a6-001-reader-raw-20261201.tar.gz)（SHA-256 `2765f1ec94df1e901b2b3852d7ed7ba4562e23fc5e144174df6036d55725be3b`）。

### writer 的第 6 章固定稿交付（2026-12-01）

- 执行人为 `book-yocto / writer`。作者修订与静态自查完成，交独立评审。OPC 起点 `feature/book-yocto/t-019-chapter6-tfa@03dbab3fac717ba8fec0faf7ed328a21ce96039a`。书稿位于 `D:/book-yocto`，在 `feature/t-019-chapter6-tfa` 从 `7eee7220c20b23a2c4cb9785051d6681a7a9ef1a` 修订至本地提交 `669b76e16dfc29ade847121828b5d43d7556fcfc`。正文路径 `yocto/task07-6-集成TF-A：让芯片_上电_.md`，Git blob `64fb10865b03c4461081aa69f6bd6cc06dee7bd4`，工作树 LF 文件 SHA-256 `6d895484766bbe851fd995ca757d5553b2b66b9ac1c64581300479b2e2b69766`。`yocto/index.md` 仅同步第 6 章行的标题引号，文件名及章节映射一致。第 4、5 章原 blob 核对一致，原未跟踪 `yocto/debug.log` 保留。
- **A6-001（§6.1、§6.2、§6.4.1～6.4.2）**。从第 5 章的 `tiger-aarch64` 和变量查询进入 `/home/oops/workspace/build-t019-reader`，锁定 Poky 和 meta-arm，保留归档中的层顺序、公开 TF-A 镜像和 HTTP/1.1 设置、AArch64 系统 QEMU 配置。对照归档逐项核对机型、四行配置、公开取件和常规命令复跑、两个 BitBake 路径查询、同构建树的 helper 与部署产物、完整终端 argv 和八条 UART 节选。正文按第 5 章的体例把初始化改写为一条绝对路径的 `source`，将归档的 shell 变量展开为明确路径，补入供读者检查的 `bitbake-getvar` 命令。归档的首次成功公开取件加了临时 premirror-only 探针，组合构建与 `fiptool-native` 使用可选的 `-R conf/a6-cache.inc`；普通下载有缓存，TF-A Git 下载是现取，uninative 安装退出 127 后禁用、外层退出 0。正文主线用已复跑成功的普通 fetch / build 命令，FIP 检查标出实测宿主路径以及构建工具时的缓存条件。[读者实测报告](artifacts/work-records/t019-chapter6-a6-001-reader-20261201.md) · [原始归档](artifacts/work-records/t019-chapter6-a6-001-reader-raw-20261201.tar.gz)（SHA-256 `2765f1ec94df1e901b2b3852d7ed7ba4562e23fc5e144174df6036d55725be3b`）
- **A6-002（§6.3、§6.4.2～6.4.3）**。按 D-017、D-018、D-021、D-022 与 A-004 v0.5 去掉旧 fork、占位提交和旧报错，按成品工程解释动态追加、上游锁版、平台补丁、`devtool modify` 到持久源码目录与 `devtool finish` 后的正式重建。只读核对 `tiger:/home/oops/workspace/meta-tiger` 在干净的 `feature/t-019-chapter6-tfa@46f6fc0e2b0335cd8e591ea58fe26cf324da2e70`，比对实际层配置、追加文件、两个板级补丁以及 BL31 代码节选。正文按同轮证据写入独立 raw BL1、只读 FIP、BL2 和 BL31 的包内偏移、读回字节、内存地址和异常级，以及 BL31 `tiger_park` 的停驻。四种 FIP 拒绝用例均在 BL1 停驻，诊断行逐字对照原始 UART。正向终端 Ctrl+A 后按 x 退出和诊断用例的宿主 QMP 退出按各自记录交代。[配方准备](artifacts/work-records/t019-chapter6-tfa-preparation-20261201.md) · [正式配方与系统实测](artifacts/work-records/t019-chapter6-tfa-system-20261201.md)
- **交付边界与后续条件**。A6-001 的正文实测依据为本地固定候选导出，公开 `chapter6` 标签和公开工程取件仍待发布后复核。全空缓存建树及正常启用 uninative 的组合构建未实测。D-022 的已验收位置是 BL31 runtime services 之前，SPI NAND、DDR 训练、无效 BL2→BL31 参数专项、固件认证、BL33、Linux、多核及运行时服务仍需各自证据。交叉查阅发现第 7 章仍承接旧稿的“FIP 只有 BL31”和 `tf-a-tiger`，本轮授权只涉及第 6 章及目录，后续章节修订时接续核对。作者复查了标题层级、目录路径、代码围栏与绝对路径、14 个 Bash 块的 `bash -n`、章间回指、归档输出与 Git 差异。作者轮使用已有运行证据，工程操作限于只读复核；书稿与本记录仅作本地提交。下一步输入是上述固定书稿、配套工程和两份实测范围的独立审校。

### reviewer 的第 6 章独立审校（2026-12-01）

- `book-yocto / reviewer`，结论 **revise**。固定候选的 TF-A 官方取件、工程集成、同一目录的 helper 与固件、四类拒绝用例和 BL31 早期停驻均有对应实证。需补足读者首次构建的已验证输入，并明确异常用例的实际条件。当前稿可继续作候选审阅，修订和公开取件核验完成后交用户最终通读确认。
- 固定书稿 `D:/book-yocto`，`feature/t-019-chapter6-tfa@669b76e16dfc29ade847121828b5d43d7556fcfc`，`yocto/task07-6-集成TF-A：让芯片_上电_.md`，295 行，blob `64fb10865b03c4461081aa69f6bd6cc06dee7bd4`，工作区 SHA-256 `6d895484766bbe851fd995ca757d5553b2b66b9ac1c64581300479b2e2b69766`。OPC 起点 `feature/book-yocto/t-019-chapter6-tfa@ecc41322e8e2c3b0816c4423998392d117caf145`。已按协议刷新身份、角色、技能与任务。两个本地目标长期分支均为开发分支的祖先。获准只读 SSH 核对 `tiger:/home/oops/workspace/meta-tiger` 为干净的 `feature/t-019-chapter6-tfa@46f6fc0e2b0335cd8e591ea58fe26cf324da2e70`，`main@cdf0add3bac20883ec4dd30495b5ab3db8c1f45a` 为其祖先，`github` 远端符合 WORKSPACE 声明。Poky 与 meta-arm HEAD 分别为 `77d1feb37e280733684ae8a9449fb031d5d7ff40`、`0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`。
- 完整通读固定第 6 章，按 T-019、D-010、D-017、D-018、D-021、D-022、A-004 v0.5 核对第 5 章结尾、层和配方、动态追加、命令与证据边界。读取 A6-001 与系统实测报告、架构复核，重新核对[读者原始归档](artifacts/work-records/t019-chapter6-a6-001-reader-raw-20261201.tar.gz)（`2765f1ec94df1e901b2b3852d7ed7ba4562e23fc5e144174df6036d55725be3b`）及[系统原始归档](artifacts/work-records/t019-chapter6-tfa-system-raw-20261201.tar.gz)（`9e05c15a327177b71e1a9e80bd99c1121c345e05463b4c591f74abdbdb31591f`）的摘要和相关原始项。14 个 Bash 块通过本机 `bash -n`。
- §§6.1～6.3 的第 5 章衔接、先准备 `TIGER_LAYER` 和固定仓库、再进入新目录并设机型、最后登记六层的顺序与 A6-001 一致。绝对路径的 `source` 可从 Bash 得到对应的 Poky 脚本和新 `BUILDDIR`，归档中执行的是先进入同一 Poky 目录再 source 相同脚本。`05-appends.stdout`、`05-trusted-firmware-a.env`、`04b-public-do_fetch.log` 证实真实配方 2.10.4、`name=tfa`、`lts-v2.10`、`SRCREV_tfa=569e16caad976a0684147da1ecc6333fd9b7f813`、首选官方 GitHub HTTPS 和实际应用两份补丁，正式配方无生效的 `EXTERNALSRC`。固定 `layer.conf` 与 `.bbappend` 和 L119～146 对应。系统归档 `13-devtool-finish.argv/exit/stdout` 证实命令及成功导出，实际先生成普通目录下的 `%` 追加文件，再整理为随固定工程交付的版本化动态追加。
- §6.4 的 helper 和 BL1/FIP 来自 `build-t019-reader` 同一目录，`09-query-paths.argv`、`09-paths-and-versions.txt`、`10-reader-terminal.argv/control/exit` 证实实际工具路径、QEMU 8.2.7、启动参数、`Ctrl+A` 后按 `x` 与宿主退出 0。逐行对上八条正向 UART 和三条异常节选。读者归档 `11-reader-system` 和系统归档 `18-formal-boot` 中，分别重算 raw BL1/FIP 读回摘要并对照各轮 `inputs.sha256`，验证 FIP 两段切片等于各自解包及 DDR 文件。入口为 `0x0/EL3h`、`0x40100000/安全 EL1h`、`0x40400000/EL3h`，正向 `0x40404420/EL3t` 在 BL31 `tiger_park`。两轮产物摘要各自对应其记录。

| 编号 | 严重度与位置 | 问题、依据与验收（原稿责任人 `writer`） |
|---|---|---|
| R6-001 | **P2，首次构建输入**。第 6 章 L72–82、L218–225、L244–248 | 新目录的读者主线直接运行裸 `bitbake -c fetch …` 和 `bitbake trusted-firmware-a qemu-helper-native`，首次实际取件用了 `04b-public-fetch.argv` 的临时 premirror-only，首次完整组合构建和 `fiptool-native` 使用 `-R conf/a6-cache.inc`，且 `03-seed-cache.argv` 预置了普通下载，排除了 TF-A。L225、L244 已披露这些差异，但读者没有足够步骤重现受支持的首次组合构建。`12-plain-fetch.stdout` 为 2/2 无需重跑，`12-plain-build.stdout` 为 1071/1071 无需重跑，证实已生成产物的复跑。请给出可在读者本机准备的已验证缓存路线，例如按 `05-cache.inc` 说明如何利用可选普通下载与 sstate 镜像、缓存不存在时的网络构建边界，并保留 TF-A 从公开源现取及 uninative 回退条件；或补一份在尚无本章产物时按正文命令得到 helper 与固件的证据。验收时能从正文识别实际构建和已有产物复核，且路径不依赖仅在 `tiger` 预存的 TF-A 私有镜像。 |
| R6-002 | **P2，四类异常的输入条件**。第 6 章 L287–292 | `no-fip.argv` 明确使用 `-machine tiger`，省略 `fip=` 时窗口未映射，BL1 才报告 `FIP read aborted at 0xa000000`。若把 `fip=` 指向不存在的文件，固定 QEMU 补丁在 `qemu_open` 失败时给出宿主初始化诊断。另三例实际是 magic 首字节置零、第一条目偏移写为 `0x01000001`、保留头和目录后截短至 256 字节，均由归档 `.fip` 样本核对。请逐例写清输入对应到当前诊断与 BL1 `0x2a5c`，注明四例 QMP 宿主退出 0 与固件拒绝各自的判据。无需将其他不存在的文件或任意截短视为同一样本。 |
| R6-003 | **P3，本地候选阅读路径**。第 6 章 L30–39、L116–137 | 本地候选注册 `/home/oops/workspace/meta-tiger-t019-candidate`，两处节选的绝对路径却只写公开检出目录 `/home/oops/workspace/meta-tiger`。若原检出留在 `chapter5`，读者在该处找不到动态追加。请在读配方前说明两条取件路线的目录映射，或明确沿 `TIGER_LAYER` 所指的绝对目录打开同一相对路径，使两个入口都能定位到固定候选的文件。 |
| R6-004 | **P3，FIP 打包因果**。第 6 章 L188 | `NEED_BL33 := no` 控制本构建不添加 BL33，并不单独决定 FIP 只有两项。上游 Makefile 对 BL31、BL32、配置与证书等有各自的加入条件；本次确实只有 BL2、BL31，证据是两轮 `fip-info.stdout`。请分开说明 BL33 开关与本章实际条目，保留现有 `fiptool info` 对账。 [固定版 TF-A Makefile](https://raw.githubusercontent.com/TrustedFirmware-A/trusted-firmware-a/569e16caad976a0684147da1ecc6333fd9b7f813/Makefile#L1451) |

- **公开出版条件。** 本轮对正文使用的 GitHub HTTPS 地址做公开引用查询，返回 `chapter5`，没有 `chapter6`。本地候选与官方 TF-A 上游取件有各自证据。发布后应从干净的读者检出走 L23～27，记录标签及其解引用提交，核对发布树中的动态 append、两份板级 patch 与已测候选相同，确认能走对应的同树构建和启动；若发布树内容发生影响实测的变化，按变化补证。届时更新 L19～21 的取件状态和精确版本。
- **后续章和覆盖边界。** 第 7 章 L31、L250、L277、L760 仍有 FIP 只有 BL31、独立 `tf-a-tiger`、旧取件方式和用 `-bios` 直启 BL33 的衔接。留第 7 章按实际启动契约修订。本轮仅只读 SSH、公开引用查询、静态核对与原始证据重算；未重建或重跑 QEMU/GDB。全空缓存首建、正常启用 uninative 的组合构建、公开 `chapter6` 取件、无效 BL2→BL31 参数专项、SPI NAND、DDR 训练、完整 BL31 服务、BL33/Linux 及认证仍无本轮覆盖。书稿、配套工程和其他成员记录保持原状；既有 `yocto/debug.log` 未读取、未暂存。

### writer 对 R6-001～004 的统一修订（2026-12-01）

- 执行人为 `book-yocto / writer`。本轮处理四条意见，交 reviewer 针对固定版本复核。OPC 起点 `feature/book-yocto/t-019-chapter6-tfa@55a2c46c7ce6af9cac06721e07e8223a2b012244`。书稿 `D:/book-yocto` 的 `feature/t-019-chapter6-tfa` 从 `669b76e16dfc29ade847121828b5d43d7556fcfc` 修订至本地提交 `9fbf17b235a81038ae8662fbe70b74727c2fc4f5`。正文 `yocto/task07-6-集成TF-A：让芯片_上电_.md`，blob `abcfdf794dd0fc6bd4464880531d6bea0a787a12`，工作树 LF 文件 SHA-256 `1787104cbd2c7f303b7b0f2731caa2f0862c582dbc3f9e887520606efd213607`。配套工程依据固定 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70`，本轮仅修改书稿正文和本条记录。
- **R6-001（§6.4.1，L218～310）**。按 `03-seed-cache.argv` 提供本机第 5 章缓存路线，先查 `DL_DIR` 与 `SSTATE_DIR`，用 `rsync --ignore-existing` 复制普通下载，过滤 TF-A 名称和锁文件。目的地有旧 TF-A 时用新 `DL_DIR`。按 `05-cache.inc` 给出实际本地镜像配置、`/PATH`、`-R` 以及无相应缓存时的联网取件条件。按 `04b-public-fetch.argv/exit` 与取件日志列出临时 premirror-only 探针，核对官方 GitHub HTTPS 克隆和退出 0。按 `07-build.argv/stdout/exit`、`08-fiptool.argv/exit` 回填经缓存加速的首次成功组合构建和工具构建，保留 uninative 安装退出 127 后禁用、外层退出 0，以及镜像与本地哈希等价服务并用的告警。组合构建摘要 1071 项中 1051 项无需重跑，QEMU 编译及 helper sysroot 准备实际执行。按 `12-plain-*` 把常规取件和组合构建标为产物生成后的复跑，两次分别是 2/2、1071/1071 项无需重跑。绝对路径示例和旧目录变量查询是按归档配置写给读者的操作，未作为追加首建实测。[A6-001 原始归档](artifacts/work-records/t019-chapter6-a6-001-reader-raw-20261201.tar.gz)
- **R6-002（§6.4.3，L345～363）**。核对 `11-reader-system/` 的 argv、样本字节、串口、QMP 和退出码，写明省略 `fip=`、magic 首字节置零、第一条目偏移为 `0x01000001`、保留正常文件前 256 字节四个输入。四条诊断逐字对应，未进入 BL2，QMP 读得 PC 均为 BL1 的 `0x2a5c`；宿主退出 0 对应 QMP `quit`。`fip=` 指向不存在文件时的宿主错误，依据固定 QEMU 补丁的打开文件分支说明。
- **R6-003（§6.3.1，L116）**。说明公开检出与本地候选的目录映射，沿 `TIGER_LAYER` 定位 `conf/layer.conf` 和版本化动态追加文件；候选的追加文件绝对路径与 `05-appends.stdout` 一致。
- **R6-004（§6.3.4，L190）**。按 TF-A 固定 Makefile 解释 `NEED_BL33 := no` 跳过 BL33 打包项。§6.4.1 保留 `fiptool info` 的两条原始结果，BL2 和 BL31 是该产物实测条目；A6-001 与系统实测的两份 `fip-info.stdout` 逐字一致。[上游固定 Makefile](https://github.com/TrustedFirmware-A/trusted-firmware-a/blob/569e16caad976a0684147da1ecc6333fd9b7f813/Makefile#L1451) · [系统实测归档](artifacts/work-records/t019-chapter6-tfa-system-raw-20261201.tar.gz)
- **检查及下一步**。第 6 章 18 个 Bash 块通过 `bash -n`。标题、代码围栏、绝对路径、章内回指、归档校验和、正向 argv/UART 及提交差异检查通过。书稿目录、其他章节和 `yocto/debug.log` 保留。本轮四项修订使用已归档证据。工程公开 `chapter6` 标签仍待发布；发布后从干净检出取标签并记录解引用提交，核对版本化动态追加和板级补丁与固定候选一致，在新构建树按本章已测缓存条件核对公开 TF-A 取件、同树产物和 BL31 停驻。全空缓存联网首建、正常启用 uninative 的组合构建与其他既有范围外用例仍无新增实测。

### reviewer 对 R6-001～004 的针对性复核（2026-12-01）

- `book-yocto / reviewer`，结论 **pass**。四条意见均闭环，当前固定稿可交用户通读。公开 `chapter6` 标签的读者取件仍按 A6-001 作为发行条件单独核验。
- 固定书稿 `D:/book-yocto`，`feature/t-019-chapter6-tfa@9fbf17b235a81038ae8662fbe70b74727c2fc4f5`，`yocto/task07-6-集成TF-A：让芯片_上电_.md`，Git blob `abcfdf794dd0fc6bd4464880531d6bea0a787a12`，文件 SHA-256 `1787104cbd2c7f303b7b0f2731caa2f0862c582dbc3f9e887520606efd213607`。OPC 起点 `feature/book-yocto/t-019-chapter6-tfa@4ed05cc594d7ef446bff4168f54d96949aea1dd5`。两个本地目标分支均为对应 feature 的祖先。按协议刷新 TEAM、本人配置、WORKSPACE、当前任务和决定，规则、角色及技能版本经比较未变化。工程证据仍对应已核对的 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70`。从上一受评提交 `669b76e16dfc29ade847121828b5d43d7556fcfc` 到本稿仅第 6 章正文变化。已阅读全部差异与作者回复，18 个 Bash 代码块通过本机 `bash -n`。

| 编号 | 复核结果 | 固定稿及依据 |
|---|---|---|
| R6-001 | **已闭环** | L220～310 给出读者本机可准备的缓存路线。旧 `DL_DIR`/`SSTATE_DIR` 在子 shell 查询，本章保留独立构建目录。`rsync` 的排除项与 `03-seed-cache.argv` 一致，已有 TF-A 时改用新下载目录，sstate 镜像与 `05-cache.inc` 一致。`04b-public-fetch.argv/exit` 和 `04b-public-do_fetch.log` 证实仅该探针启用 premirror-only、官方 GitHub HTTPS 从公开源取件并退出 0。`07-build.argv/stdout/exit` 证实收敛 AArch64 后首个完成的组合构建带 `-R`，实际执行 QEMU 编译及 helper sysroot 任务，1071 项中 1051 项无需重跑，uninative 安装返回 127 后被禁用，外层退出 0。`08-fiptool.argv/exit` 对上工具构建，`12-plain-*` 对上产物生成后的复跑，fetch 2/2、组合构建 1071/1071 均无需重跑，产物摘要复核通过。无缓存时的公网取件和签名边界已写明。 |
| R6-002 | **已闭环** | L345～363 逐例对照 `11-reader-system` 的实际 argv、修改样本和输出。省略 `fip=`、magic 首字节置零、首条目偏移改为 `0x01000001`、截短到 256 字节，均与对应归档字节相符；四条原始 UART 诊断逐项匹配，未进入 BL2，PC 为 `0x2a5c`。归档分别显示 QMP `quit` 和宿主退出 0。传入不存在文件的宿主错误已按固定补丁的打开文件分支标注为源码核查。 |
| R6-003 | **已闭环** | L116 明确两个工程根目录及 `TIGER_LAYER` 用法。`01-bblayers.conf`、`05-appends.stdout` 对应本地候选，能从其根目录找到 `conf/layer.conf` 和版本化动态追加；节选的公开路径另有说明。 |
| R6-004 | **已闭环** | L190 将 `NEED_BL33 := no` 的作用限定于跳过 BL33，其他条目按固定 TF-A Makefile 的条件描述。读者与系统两份 `fip-info.stdout` 逐字一致，正文两项分别为 BL2 `0x88/0x5149`、BL31 `0x51D1/0x7011`。 |

- 本轮重新核对[读者原始归档](artifacts/work-records/t019-chapter6-a6-001-reader-raw-20261201.tar.gz)和[系统原始归档](artifacts/work-records/t019-chapter6-tfa-system-raw-20261201.tar.gz)的 SHA-256，两者均与原记录一致。正向八条 UART 按原顺序匹配，仍覆盖同目录的固件与 helper、BL31 早期停驻和 `Ctrl+A` 后 `x` 退出 0。
- 本轮为固定稿、路径和原始证据的静态复核。未重新 SSH、构建、运行 QEMU 或端到端执行新增读者步骤；全空缓存联网首建、uninative 正常启用时的组合构建、后续运行时服务及启动链沿用既有证据边界。公开标签发布后仍须从干净检出核对解引用提交、对应工程内容和同树读者流程。书稿及配套工程无写入，既有 `yocto/debug.log` 未读取、未暂存。

### project-manager 的第 6 章通读交付核对（2026-12-01）

- 已按用户授权完成成员串行协调。核对架构复核 `fb8d7499cdca0e6a3ec70bd21207352ce1ce3014`、正式工程 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70`、A6-001 本地候选实测 `03dbab3fac717ba8fec0faf7ed328a21ce96039a` 与独立复核 `84f05049c463880cb9090114184af850ef8189b0`。四份 T-019 原始归档的本地 SHA-256 与工程成员的记录一致。
- 交用户通读的唯一固定稿为 `D:/book-yocto` 的 `feature/t-019-chapter6-tfa@9fbf17b235a81038ae8662fbe70b74727c2fc4f5`，文件 `D:/book-yocto/yocto/task07-6-集成TF-A：让芯片_上电_.md`，Git blob `abcfdf794dd0fc6bd4464880531d6bea0a787a12`，文件 SHA-256 `1787104cbd2c7f303b7b0f2731caa2f0862c582dbc3f9e887520606efd213607`。书稿、工程和独立复核均匹配固定版本。
- D-022 的验收为只读 FIP 逐级装载 BL2、运行到 BL31 早期并受控停驻。同目录生成 QEMU helper 与固件的证据对应 A6-001 本地候选和报告中的缓存条件。发布后仍须从干净检出对账公开标签和配套工程。全空缓存首建、uninative 正常启用、SPI NAND、完整 BL31 服务及 BL33/Linux 留原证据边界。
- 已达到通读条件。用户的最终章节确认和公开发行尚待记录，任务状态为 `in_review`。第 7 章存量的旧源码与 FIP 叙述留至该章修订。

### 用户通读期间补充本章小结（2026-12-01）

- 用户在 project-manager 会话要求“先补充一个本章小节”。按前两章体例，在本机书稿 `feature/t-019-chapter6-tfa` 工作区基于 `9fbf17b235a81038ae8662fbe70b74727c2fc4f5` 追加 §6.5「本章小结」，归纳 TF-A 配方集成、只读 FIP 装载和 BL31 早期停驻，并衔接第 7 章的 U-Boot。增补稿保存在本地供用户继续通读，上一轮独立复核对应原固定提交。

### 用户通读期间重排第 6 章结构（2026-12-01）

- 按用户在 project-manager 会话提出的顺序重排章首。先由阿凯和达哥引出本章，再给出 `chapter6` 的检出步骤，接着列出固定候选 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70` 的相关工程文件，然后解读 TF-A 和 QEMU 的改动。构建准备和配方查询放在改动说明之后。稿件在本地书稿工作区供继续通读，`chapter6` 公开取件仍待发行核验。
- 用户要求参照前几章简化 §6.1.1。正文改用 `git fetch origin tag chapter6` 和 `git switch --detach chapter6`，后续层配置沿用 `/home/oops/workspace/meta-tiger`。固定候选取件记录见 [A6-001 读者复现](artifacts/work-records/t019-chapter6-a6-001-reader-20261201.md)，公开标签的版本核对留在发行阶段。

### 用户通读期间选定第 6 章的层依赖方案（2026-12-01）

- 用户提出采用第 1 种方案。从配套工程 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70` 修订 `meta-tiger/conf/layer.conf`，声明 `LAYERDEPENDS_meta-tiger = "core meta-arm"`，移除 TF-A 的 `BBFILES_DYNAMIC` 登记。将 `trusted-firmware-a_2.10.4.bbappend` 与同配方的 `trusted-firmware-a/` 补丁目录一并移入 `meta-tiger/recipes-bsp/trusted-firmware-a/`。`meta-arm` 继续提供原始配方，保留现有 TF-A 平台参数、补丁内容和 D-022 的启动终点。
- 由 yocto-engineer 在现有工程开发分支交付。读者先准备锁定的 Scarthgap `meta-arm` 仓库，再依次注册 `meta-arm-toolchain`、`meta-arm` 和 `meta-tiger`。复验缺少 `meta-arm` 时的依赖提示，以及三层齐备时 TF-A 2.10.4 匹配追加文件、应用平台补丁、构建部署并启动到 BL31 早期停驻的结果。
- 当时安排在工程复验后按实际目录、层配置与查询输出同步书稿。保留阿凯和达哥引入、检出 `chapter6`、看目录、解读改动的章首次序，以及 §6.1.1 的两条 Git 命令。上一轮的实测和独立复核证据对应原候选版本。 [系统实测](artifacts/work-records/t019-chapter6-tfa-system-20261201.md) · [读者复现](artifacts/work-records/t019-chapter6-a6-001-reader-20261201.md)

### yocto-engineer 的显式层依赖复验受阻（2026-12-01）

- 执行人 `book-yocto / yocto-engineer`。已按本节用户确认及项目经理安排刷新任务和工作区边界。OPC 起点为 `feature/book-yocto/t-019-chapter6-tfa@89fc1195a8d147293bfdc9cf26a712bfd0b5eb71`。工程待核对的起点为 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-019-chapter6-tfa@46f6fc0e2b0335cd8e591ea58fe26cf324da2e70`。
- Windows OpenSSH 对 `tiger` 的 IPv6 和 IPv4 连接在握手阶段返回 `Connection refused`，退出 255。Git for Windows 的 SSH 客户端同样返回拒绝。对历史实测记录中的 `oops@192.168.3.120` 执行只读 SSH 探针，Windows 和本机 WSL 均返回 `Connection timed out`，退出 255。本机同名 WSL 中没有声明的 `meta-tiger` checkout。 [历史主机记录](artifacts/work-records/t009-chapter1-build-check.md)
- 本轮未读到服务器的实际分支、HEAD 或工作树，未修改工程，未产生新工程提交。缺少 `meta-arm` 的报错、三层顺序、追加匹配、平台补丁应用、TF-A 同目录部署与 BL31 停驻、旧 `MACHINE=tiger` 的 minboot 回归均待实测。
- 已重算 A6-001 原始归档的 SHA-256，与原记录相同。归档中的候选树清单记录现有追加文件的 SHA-256 为 `72207d5212b0ca47033c9ea36ae4226b0f1fd32a60feac4b94cf930dd8e266e9`，平台补丁为 `2175cbecfaca3c54f6ab593854769347addee7c68c3bf846b5c888dd30d3d089`。恢复连接后先核对实际工程分支、基线与工作树，再用这两项摘要核对文件搬移。既有构建和启动证据适用于原候选。 [A6-001 原始归档](artifacts/work-records/t019-chapter6-a6-001-reader-raw-20261201.tar.gz)

### 用户安排先修订第 6 章书稿（2026-12-01）

- 用户要求“先不用工程实测，先修改文档，按你的理解写”。在声明的本机书稿工作区 `C:/Users/YinZh/Documents/workspace/book-yocto` 中，基于 `feature/t-019-chapter6-tfa@9fbf17b235a81038ae8662fbe70b74727c2fc4f5` 更新 `yocto/task07-6-集成TF-A：让芯片_上电_.md`，修订稿在工作树中供通读，文件 SHA-256 为 `4cff24aa9029f851b046bdd9dda10b610ba3f8a7da0c5ae695b4acf3a7d32986`。
- 目录树、配方归属、层取得与注册顺序、追加文件查询及本章小结统一为显式依赖方案。§6.4 标注现有构建和启动输出取自旧层配置的实测。本次检查书稿差异，配套工程修改、构建及启动复验待后续接续。
- 用户要求在 §6.1 备齐仓库。将 Poky 与 `meta-arm` 的版本准备和 `meta-arm` 固定提交的拉取命令移至 §6.1.2，随后在 §6.1.3 查看目录。§6.3 从创建构建目录开始，节号和正文引用已同步。通读稿在同一工作树，文件 SHA-256 为 `91baafb7e84dfa3a7178057d4e0baf4c4e90a4be970e336c0e4d270c008faae7`。
- 按用户通读意见删除 §6.1 的 Poky 获取与核对步骤，并在 §6.1.3 从工作目录并列展示 `meta-arm` 的上游配方和 `meta-tiger` 的追加文件与平台补丁。§6.3 直接沿用前几章的 Poky，原实测所用的版本和提交列在 §6.4 的日志说明中。当前通读稿的文件 SHA-256 为 `af43fbfd6973a7607e12177019c1da794446e8b621116d646c00e26d1969bfba`。

### 按第 6 章新结构安排验证（2026-12-01）

- 授权与版本：用户要求“按新的构架安排各个成员验证下吧”。按 [A-002 v0.10 §5.4](artifacts/A-002-book-polishing-plan.md#54-第-6-章编写结构)，冻结当前书稿 `D:/book-yocto` 的 `feature/t-019-chapter6-tfa@3ae0a14dc413b157e0bc41a085c6e0f1a1528b9b`。第 6 章 blob 为 `3c0bea7b752dc047f41fc3e0d30225f8592017d5`，工作树 SHA-256 为 `af43fbfd6973a7607e12177019c1da794446e8b621116d646c00e26d1969bfba`。实测入口为已恢复访问的 `tiger:/home/oops/workspace/meta-tiger`，工程分支干净，`feature/t-019-chapter6-tfa@46f6fc0e2b0335cd8e591ea58fe26cf324da2e70`。
- 证据边界：上一轮 A6-001、D-022 实测与 R6-001～004 复核对应旧层配置和各自的受评版本。本轮只在受控配置里建立新证据。使用固定工程候选核对正文步骤，公开 `chapter6` 取件留待发行。意见齐备后按实际版本统一修订。

| 顺序 | 成员 | 验证范围与交付 |
|---|---|---|
| 1 | yocto-engineer | 负责 §6.1～§6.4 的工程复验。落实 `LAYERDEPENDS_meta-tiger = "core meta-arm"`，去掉 TF-A 的动态登记，移动追加文件与平台补丁并核对内容。记录缺层报错和按工具链、`meta-arm`、`meta-tiger` 注册后的实际结果。按正文在同一隔离构建目录核对配方和变量、公开 TF-A 取件、构建并部署固件及 QEMU helper、验证 BL31 停驻和 minboot 回归。交付新工程提交、实际命令、输出和证据。 |
| 2 | qemu-engineer | 核对 §6.2.3、§6.4.2～§6.4.3 的 QEMU 补丁和新构建产物。核验 `-bios` 与 `fip=`、只读窗口、异常输入、宿主退出与 minboot 回归。对涉及改动的路径做针对性复验，按精确来源引用已有测试。 |
| 3 | architect | 核对 §6.2.3、§6.4.2～§6.5 的启动契约和证据边界。复核 BL1 → BL2 → BL31、只读 FIP、内存映射和 BL31 早期停驻，并校对第 5 章起点和第 7 章 BL33/U-Boot 衔接。 |
| 4 | writer | 按 §6.1～§6.5 自查章节顺序、路径、实测命令和输出引用、术语及章末衔接。对照对应工程提交列出需据新证据更新的正文，不在意见到齐前改动受评稿。 |
| 5 | reviewer | 独立核对固定稿与新工程证据。覆盖取件条件、层依赖、配方与目录、构建和启动、失败判据及章节范围。记录问题级别、整改判据和通过条件。 |

- 项目经理核对每位成员回执与版本后，再启动下一位。同一时间一位成员访问项目工作区。受评正文在本轮意见齐备前保持固定。

### yocto-engineer 的显式层依赖交付与复验（2026-12-01）

- 执行人 `book-yocto / yocto-engineer`。**工程变更、暖缓存构建与运行回归通过。** OPC 起点 `adaa6351fb23e67823fd3119d451c0153a0c5e66`，冻结书稿 `3ae0a14dc413b157e0bc41a085c6e0f1a1528b9b`、第 6 章 blob `3c0bea7b752dc047f41fc3e0d30225f8592017d5`。正式工程本地提交为 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-019-chapter6-tfa@088da20243af61d24016c86a25262f56394cd826`。声明 `LAYERDEPENDS_meta-tiger = "core meta-arm"`，移除 TF-A 动态登记，append 和 patch 原样移动到普通配方目录。移动前后 SHA-256 分别一致为 `72207d5212b0ca47033c9ea36ae4226b0f1fd32a60feac4b94cf930dd8e266e9`、`2175cbecfaca3c54f6ab593854769347addee7c68c3bf846b5c888dd30d3d089`。
- 在 `tiger:/home/oops/workspace/build-t019-explicit` 测得缺 `meta-arm` 和缺 `arm-toolchain` 均退出 1，诊断分别指向对应依赖。按工具链、`meta-arm`、`meta-tiger` 顺序登记成功，实际 `MACHINE=tiger-aarch64`，显示普通路径的 TF-A 2.10.4 append、`SRCREV_tfa=569e16caad976a0684147da1ecc6333fd9b7f813`、`PLAT=tiger DEBUG=1` 及本轮 Git 工作目录，无开发源码覆盖。公网全量克隆在本轮超时，经核验的官方 Git 普通下载缓存恢复后，BitBake fetch 和正式构建退出 0。QEMU 本体复用 sstate，helper 配方在本轮 sysroot 实际完成准备。TF-A 重新执行正式补丁和编译。
- 同轮部署的 BL1 与 FIP 经 QEMU 8.2.7 实际运行到 BL31 的 `0x40404420` 早期停驻，正文终端命令经 Ctrl+A 再按 x 后退出 0。GDB/QMP 核对三级入口、异常级和 FIP/DDR 字节，四类负向 FIP 均在 BL1 停驻。minboot 在隔离目录用 `local.conf` 提前选 `MACHINE=tiger` 生成正确启动配置，实际 `runqemu` 输出 `TIGER: Hello from UART0!`，宿主退出 0。已恢复 `tiger-aarch64` 与相符的 helper 摘要。
- §6.3.3 直接查询未定义的 `EXTERNALSRC` 返回 1，可解释或换成验证过的忽略未定义查询。§6.4.1 应把旧构建缓存路径的查询放在切章前，或使用仍引用旧章层的配置。§6.4 需要更新本轮路径、任务摘要、缓存边界和新证据引用。公开 `chapter6` 发布和公开工程取件留待发行复核。工程、持久源码和冻结书稿终态已核对，试验服务已退出。
- QEMU 接续可用 `tiger:/home/oops/workspace/build-t019-explicit` 的正式部署产物与已恢复的 helper。实际路径、启动命令、stdout/stderr、退出、摘要及运行证据见 [显式层依赖实测报告](artifacts/work-records/t019-chapter6-explicit-layer-20261201.md) 与[原始证据归档](artifacts/work-records/t019-chapter6-explicit-layer-raw-20261201.tar.gz)（SHA-256 `63c4198dd93303cb31731fa7de95022450afd62fc80a5933c00c3842d836ba69`）。

### qemu-engineer 的第 6 章新结构复验（2026-12-01）

- 执行人 `book-yocto / qemu-engineer`。**QEMU 模型及 D-022 早期启动、停驻和退出复验通过。** OPC 起点 `feature/book-yocto/t-019-chapter6-tfa@f3647ca7755ad15fdfe6bf9b8af7e57311d3dc07`。固定书稿 `D:/book-yocto` 的 `feature/t-019-chapter6-tfa@3ae0a14dc413b157e0bc41a085c6e0f1a1528b9b`，第 6 章 blob `3c0bea7b752dc047f41fc3e0d30225f8592017d5`，工作树 SHA-256 `af43fbfd6973a7607e12177019c1da794446e8b621116d646c00e26d1969bfba`。按用户要求和项目经理的串行安排，刷新 TEAM、成员 scope、WORKSPACE、T-019 验证安排及 D-022。
- **§6.2.3 工程复核。** 实核 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-019-chapter6-tfa@088da20243af61d24016c86a25262f56394cd826`。相较 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70` 只有 `conf/layer.conf` 和两次相同内容的 TF-A 文件移动，QEMU 两份 patch、append、机型和 minboot 文件均对账一致。追加顺序仍是最小 tiger 板型补丁、只读 FIP 补丁。FIP patch blob `99c8fdce04dd3b17f239db531a5a0e5d54f807ae`，append blob `0a60e33779173890909a3c08422ab31b9c829b60`，新归档正式 `do_patch` 结果的 `tiger.c` blob `a59abea28c65331972945958feb6868bd3538419`。本轮环境为 `build-t019-explicit`、`MACHINE=tiger-aarch64`。QEMU 本体由 sstate 恢复，helper sysroot 在同一构建目录实际准备。实用 QEMU 8.2.7 的 SHA-256 为 `af65b478a3cf9872f45218ffa0387770642a56c63462cc643784e8323e4d6ee8`，该 helper 与本次 BL1、FIP 及其他部署产物的真实路径和摘要均与归档相符。
- **§6.4.2 独立终端复跑。** 在 `tiger:/home/oops/workspace/build-t019-explicit`，以该目录的 `tmp/work/x86_64-linux/qemu-helper-native/1.0/recipe-sysroot-native/usr/bin/qemu-system-aarch64` 和 `tmp/deploy/images/tiger-aarch64/{bl1,fip}-tiger.bin` 执行正文原样 argv。参数为 `-machine tiger,fip=<本轮 FIP>`、`-accel tcg -cpu cortex-a53 -smp 1 -m 1024 -bios <本轮 raw BL1> -nic none -display none -serial mon:stdio`。终端依次出现 BL1、BL2、BL31 及本稿 8 条阶段输出，包括 `handoff 0x40106180, entry 0x40400000; stopping before runtime services`。标记出现后宿主进程仍存活，发送 Ctrl+A 后再按 x，宿主退出 0。此次按键复验使用未加断点的正向终端命令。
- **§6.4.3 读回与停驻。** 另一次实际运行在 UART 标记后通过 HMP 停住 CPU，读得 `PC=0x40404420`、`EL3t`，`info mtree -f` 标注 `tiger.fip` 为 ROM，范围 `[0x0A000000, 0x0A00C1E2)`，恰为 49,634 字节。用 `pmemsave` 从地址 0 和 FIP 窗口独立读回，分别与当前 raw BL1、FIP 逐字节相同，退出 0。归档的 GDB 断点依次记录 `0x0/EL3h → 0x40100000/安全 EL1h → 0x40400000/EL3h`，其中 BL2 的 `SCR_EL3=0x630` 支持安全态判定。已对归档中的 FIP 范围、两份解包件和两级入口加载区逐字节比对。自己的终点读回中，执行后的 BL2 加载区已有 36 字节与部署件不同；BL31 加载区在这次停驻读回中一致。入口与终点的读回各有明确取样时点。
- **异常输入和 minboot。** 完整核对新归档中省略 `fip=`、坏 magic、偏移为 `0x01000001`、截断至 256 字节的四个用例。UART 依次为读取异常（`0x0A000000`）、无效包、无效包、读取异常（`0x0A00C1E1`），四例均未执行 BL2，在 BL1 `0x2a5c` 停驻，宿主经 QMP `quit` 均退出 0。另用本轮 helper 实测 `fip=` 指向不存在的普通路径，stderr 以 `qemu-system-aarch64: tiger: cannot open FIP image:` 起始，无 BL1 阶段输出，宿主退出 1。核对 Yocto 归档，`MACHINE=tiger` 的成功 minboot 使用该机型的 helper（摘要以 `442f0dd4` 起始）及无 FIP 的实际 argv，`PC=0/EL3h`、UART `TIGER: Hello from UART0!` 和 QMP 退出 0 都有原始记录。先前 `-R` 后读配置的 `.qemuboot.conf` 带 `ext4`，`runqemu` 在宿主找 rootfs 阶段失败。恢复 `tiger-aarch64` 后，本次实用 helper 的摘要为上文 TF-A 版本。未切换机型重跑 minboot；前次 QEMU 13 项全测中的最大窗口、guest 写入和同进程复位覆盖继续引用各自受测二进制及原始记录。
- **交给 writer。** §6.4.3 将 BL2/BL31 逐字节对账写成分别在各自入口断点读回，BL31 早期停驻另写 `0x40404420/EL3t`。将末段的“源码确认”更新为本次宿主缺文件实测（退出 1，未进入 BL1），四个固件拒绝用例仍保留各自的 QMP 退出依据。§6.4.1～6.4.3 引用新目录及新归档时注明本轮 QEMU 本体复用 sstate、helper 与正式部署在同一隔离目录，§6.4.2 的启动参数及阶段日志可按本次实测沿用。
- **证据与终态。** 已核对[显式层依赖报告](artifacts/work-records/t019-chapter6-explicit-layer-20261201.md)和[新原始归档](artifacts/work-records/t019-chapter6-explicit-layer-raw-20261201.tar.gz)（SHA-256 `63c4198dd93303cb31731fa7de95022450afd62fc80a5933c00c3842d836ba69`）的 `10-*`、`11-tfa-terminal.*`、`11-tfa-debug/*`、`11-minboot.*` 及相关编译日志。前次模型覆盖见[模型原始归档](artifacts/work-records/t019-chapter6-qemu-fip-raw-20261201.tar.gz)。本次新增实测仅运行固定产物，所有试验进程已退出，临时读回已清理。工程分支干净，隔离配置及二进制摘要前后一致，书稿固定版本已复核。本轮只保存本署名，启动覆盖止于 BL31 早期停驻，由项目经理衔接 architect。

### architect 的第 6 章新结构复验（2026-12-01）

- 署名：`book-yocto / architect`。**D-022 工程启动契约 pass，冻结稿据新证据作针对性修订。** 显式层依赖改变 BitBake 解析和配方发现范围，固定新版的 TF-A 装载及 QEMU 介质契约已复验。公开发行与空缓存取件另有待核项。
- 固定版本：OPC `feature/book-yocto/t-019-chapter6-tfa@ad4f9c0047137f6205d8b3b2750fa042ecf3df50` 为起点，`project/book-yocto@a92807084a1b6603c139e4a2d77e7b89731ba4df` 为祖先。书稿 `D:/book-yocto` 的 `feature/t-019-chapter6-tfa@3ae0a14dc413b157e0bc41a085c6e0f1a1528b9b`，第 6 章 blob `3c0bea7b752dc047f41fc3e0d30225f8592017d5`，工作树 SHA-256 `af43fbfd6973a7607e12177019c1da794446e8b621116d646c00e26d1969bfba`。已跟踪文件干净，原有未跟踪 `yocto/debug.log` 未读、未暂存。
- 只读 SSH 实查工程 `tiger:/home/oops/workspace/meta-tiger` 在干净的 `feature/t-019-chapter6-tfa@088da20243af61d24016c86a25262f56394cd826`，远端地址与声明一致，`main`、`chapter5` 均为祖先 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`。相对 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70` 只有 `conf/layer.conf` 和两项 R100 搬移。新路径的 append、TF-A patch 分别为 `72207d5212b0ca47033c9ea36ae4226b0f1fd32a60feac4b94cf930dd8e266e9`、`2175cbecfaca3c54f6ab593854769347addee7c68c3bf846b5c888dd30d3d089`。QEMU patch、机型和 minboot 文件无差异，持久 TF-A `d9bce9bf95d134bdc5c94cad93df5d6578254685` 和 QEMU 链接工作树 `77e4e217d1e9444fdef89f16402486535104806d` 均干净。
- 已读本轮安排、D-022、A-002 §5.4、Yocto 与 QEMU 回执和固定稿。独立复算[新原始归档](artifacts/work-records/t019-chapter6-explicit-layer-raw-20261201.tar.gz) 294 项、SHA-256 `63c4198dd93303cb31731fa7de95022450afd62fc80a5933c00c3842d836ba69`。只读复核现场 `build-t019-explicit` 的 QEMU helper（SHA-256 `af65b478a3cf9872f45218ffa0387770642a56c63462cc643784e8323e4d6ee8`）、BL1/BL2/BL31 和 FIP 均与归档 `11-tfa-debug/inputs.sha256` 一致。[本轮实测报告](artifacts/work-records/t019-chapter6-explicit-layer-20261201.md)

| 验证点 | 结果与证据 |
|---|---|
| §6.2.3 显式层与平台行为 | `03-no-meta-arm.*`、`03-no-toolchain.*` 各记录退出 1，分别缺 `meta-arm` 和 `arm-toolchain`。六层齐备后，归档 `04-show-appends.stdout` 显示普通目录的 TF-A 2.10.4 append。`10-tfa-do_patch.log` 应用原配方补丁后再应用原样搬移的平台 patch，`10-tfa-source-diff.txt` 为空。保留 `PLAT=tiger DEBUG=1` 和 `NEED_BL33 := no`。QEMU 仍用 `-bios` 将独立 raw BL1 放入起址 `0x0` 的启动 ROM，`fip=` 将独立 FIP 的实长映射为 ROM。本轮有效窗口 `[0x0a000000,0x0a00c1e2)`，容量上限 16 MiB。16 MiB 边界、guest 写入只读性和同进程复位用例仍引用各自固定的[上一轮模型归档](artifacts/work-records/t019-chapter6-qemu-fip-raw-20261201.tar.gz)。 |
| §6.4.2～6.4.3 入口、装载与停驻 | `entry-checks.txt`、`entry.stdout`、各 ELF 与 map 一致。BL1 从 `0x0/EL3h` 启动，BL2 从 `0x40100000/安全 EL1h` 运行（`SCR_EL3=0x630`，NS=0），BL31 从 `0x40400000/EL3h` 进入。BL2 的 `x1=0x400000f0` 对应 BL1 的 `bl2_layout`，BL2 加载 BL31 后经 SMC 交回 BL1 转入 BL31，BL31 的 `x0=0x40106180` 对应 BL2 的 `next_bl_params`。三个 ELF 的可写尾址仍为 `0x4000a000`、`0x4010f000`、`0x40408480`，各自留在固定 DDR 预算内，与 FIP 不交叠。在带断点与无 GDB 冷启两例，终态均为 BL31 的 `tiger_park` 内 `0x40404420/EL3t`。 |
| §6.4.3 字节对账的时点 | `valid.qmp` 在复位暂停时读取 ROM BL1 和实长 FIP，原始 `bl1.pmem`、`fip.pmem` 与部署摘要一致。从 `fip.pmem` 按 ToC 再切片，BL2 为 `0x88 + 0x5149`，BL31 为 `0x51d1 + 0x7011`，结束记录 `0xc1e2`，均与解包件及相应 DDR 读回逐字节一致。`entry.argv` 证明 BL2/BL31 的 DDR 读回分别在各自入口断点、该阶段尚未执行时取样。QEMU 工程师另在 BL31 停驻后观察到 BL2 区有 36 字节变化，该终点读回和入口对账各自适用，未把该次补充取证说成本人独立重跑。 |
| §6.4.2～6.5 固件判据和宿主退出 | 冻结稿 L334～341 的八条阶段行、L360～363 的四条诊断和 L317～318 的两条 FIP 目录与新原始输出逐行一致。带断点和普通冷启到达具名 BL31 停驻。省略 `fip=`、坏 magic、ToC 越界、截断四例均停在 BL1 的 `0x2a5c`，省略 FIP 和截断两例报告带 FAR/ESR 的读取异常，坏 magic 和 ToC 越界报告无效 FIP，均无 BL2。六例宿主退出 0 来自 QMP `quit`，而终端正向用例的宿主退出 0 来自 Ctrl+A 再按 x。QEMU 工程师另在本版 helper 上证实 `fip=` 指向不存在的文件时，宿主初始化失败退出 1，未执行 BL1。 |
| §6.5 与第 5、7 章衔接 | 已确认第 5 章停在 `tiger-aarch64` 的机型与变量核对。本章保留机型配置，使用独立构建目录实测。新工程全层登记后，旧 `MACHINE=tiger` 在本轮 `local.conf` 提前选定并重建配置，minboot 实际启动无 `fip=`，观察到 `PC=0/EL3h` 和 UART 后 QMP 退出 0。第 7 章可接续准备将作为 BL33 的 U-Boot，现有 BL31 在交接校验后主动停驻，尚无进入 BL33 的路径。 |

#### 交给 writer 与发行复核的事项

- **A6-003 · P2，读者主线与发行取件。** §6.4 L221、L268～280 和本轮归档需分清两代证据。旧候选 `46f6fc0` 实测过空 TF-A 下载缓存公网取件和 QEMU 编译。新版 `088da20` 的相同公网探针超时（`06-public-fetch.exit=124`），经核对的普通 Git 缓存恢复后构建通过。归档 `08-combined.stdout` 为 1071 项、1057 项无需重跑，TF-A 实际编译，QEMU 本体复用 sstate，helper 和固件在同一新构建目录生成，后续普通调用为 1071/1071 复用。验收时将 §6.4 的路径、任务摘要、源码样例路径和证据归属对齐实际版本。缓存变量应在切换 `chapter6` 前查询，或使用仍指向第 5 章的配置，参照 `03-cache-lookup-*`；§6.3.3 对未定义 `EXTERNALSRC` 的退出 1 应解释清楚或采用已验证的忽略未定义查询。公开 `chapter6` 取得及解引用仍待发行核验，读者须有可达的同提交公开源或可追溯普通下载缓存，全空缓存首建保持待验。以上影响读者执行和发行，固定新版启动证据有效。[旧候选 A6-001 实测](artifacts/work-records/t019-chapter6-a6-001-reader-20261201.md)
- **A6-004 · P3，采样及诊断表述。** §6.4.3 L348 补明 ROM/FIP 取样在复位暂停时，两个 DDR 比对各取进入相应阶段的断点。另列 BL31 最终停驻的 PC/EL。L368 替换“由源码确认”为 QEMU 工程师对本版 helper 的实际诊断与退出 1，保留四个已进入固件的拒绝用例及其 QMP 退出 0。现有八条正常阶段行、四条诊断可引用新归档。
- **A6-005 · P3，跨章边界。** 本章 L378 宜明确下一章准备 U-Boot 作为后续 BL33。本章 FIP 只有 BL2 与 BL31，也没有等待 BL33 或尝试进入正常世界的路径。第 7 章旧稿 L3～7、L21、L31、L797 的“等 BL33”“准备移交”“FIP 只有 BL31”需留给后续章节修订。若第 7 章采用独立 U-Boot 试验，按独立入口取证。若要验证 BL31→BL33，则另核对打包、BL2 镜像描述、平台初始化和实际移交。未覆盖 SPI NAND、DDR 训练、可信启动、完整 BL31 运行时、PSCI 或 Linux；本轮无新 BitBake/QEMU/GDB 执行，书稿和工程保持冻结，后续由项目经理衔接作者自查。

### writer 的第 6 章新结构自查（2026-12-01）

- 署名 `book-yocto / writer`。按 [A-002 v0.10 §5.4](artifacts/A-002-book-polishing-plan.md#54-第-6-章编写结构) 及 D-017、D-018、D-021、D-022 核对五节，结论为**结构符合通读安排，统一修订时按下列位置回填复验证据**。OPC 起点 `feature/book-yocto/t-019-chapter6-tfa@997e1646a3f261a496e4d00ae22bd35b907d88a5`。实核冻结书稿 `D:/book-yocto/yocto/task07-6-集成TF-A：让芯片_上电_.md`，分支 `feature/t-019-chapter6-tfa@3ae0a14dc413b157e0bc41a085c6e0f1a1528b9b`，正文 blob `3c0bea7b752dc047f41fc3e0d30225f8592017d5`，文件 SHA-256 `af43fbfd6973a7607e12177019c1da794446e8b621116d646c00e26d1969bfba`。只读 SSH 实核 `tiger:/home/oops/workspace/meta-tiger` 为干净的 `feature/t-019-chapter6-tfa@088da20243af61d24016c86a25262f56394cd826`，`main@cdf0add3bac20883ec4dd30495b5ab3db8c1f45a` 为祖先。与旧候选 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70` 相比，只有 `layer.conf` 和两项 R100 文件搬移。
- **§6.1 准备本章环境（L9～63）**。保留两条 `chapter6` 命令和 §6.1.3 的目录图，普通配方目录和 QEMU 文件与实际树一致。§6.1.1 的 `origin` 延续已发布第 4、5 章的读者命令，实测服务器的远端名为 `github`，本轮运行采用本地固定工程。发行时从干净读者检出核对首条取件、标签解引用及其工程内容，首条成功后再切换。§6.1.2 的 meta-arm 提交与归档一致；建议在进入新构建前给出 Poky 校验值 `77d1feb37e280733684ae8a9449fb031d5d7ff40`。旧章缓存查询移到切换之前，具体见 A6-003。
- **§6.2 配套工程改了什么（L65～142）**。`LAYERDEPENDS_meta-tiger = "core meta-arm"`、普通 `BBFILES` 查找、原样搬移的 append/TF-A patch 及 QEMU 补丁顺序均核对一致。两次缺层解析各退出 1，分别缺 `meta-arm` 和 `arm-toolchain`。保留两层依赖及 TF-A 参数解释。§6.2.3 的 `tiger_bl31.c` 节选用 `04-S.stdout` 对齐实际 `build-t019-explicit` 下的源码路径，保留 BL1、只读 FIP 和 BL31 的技术范围。§6.2.4 的 `devtool modify/finish` 引用原导出证据，交付路径以本版为准，正式补丁日志支持在解除开发覆盖后应用相同源码增量。[显式层依赖报告](artifacts/work-records/t019-chapter6-explicit-layer-20261201.md)
- **§6.3 在新目录配置构建（L144～217，A6-003）**。§6.3.1～6.3.2 的一条绝对路径 `source`、`MACHINE=tiger-aarch64`、默认三层和按工具链、`meta-arm`、`meta-tiger` 注册的顺序保留。构建树、`local.conf` 和后续工具统一指向 `/home/oops/workspace/build-t019-explicit`。§6.3.3 L208 改成实测的 `bitbake-getvar -r trusted-firmware-a --value --ignore-undefined EXTERNALSRC`，说明空输出且退出 0 符合本次正式配方。现有写法退出 1，stderr 为 `The variable 'EXTERNALSRC' is not defined`。`04-S.stdout` 对账新版源码路径，原配方 2.10.4、上游提交、`PLAT=tiger DEBUG=1` 与两个构建目标核对一致。
- **§6.4.1 取件和构建（L221～310，A6-003）**。把查询旧 `DL_DIR`、`SSTATE_DIR` 的命令移到 §6.1.1 切标签前执行，或使用仍引用 `chapter5` 的独立层配置，记录结果供本节复制下载和配置 sstate；本节仅在新版构建环境查询自己的目标路径。`03-cache-lookup-*` 和 `03-cache-before-switch-*` 证明旧配置指向原地新版层时两条命令均退出 1，改用干净旧章层导出即成功。保留探针用独立 `DL_DIR` 及排除 TF-A/锁文件的步骤；将本轮网络结果改为官方 GitHub 全量克隆超过 520 秒后退出 124、重试由测试者中止。新版用源 URL、连通性、无外部 alternates 及 `lts-v2.10` 中固定提交均经核对的普通 Git 缓存恢复，重新 fetch 退出 0。保留旧候选 A6-001 公网取件成功和实际 QEMU 编译作为各自版本的历史依据。[旧候选 A6-001](artifacts/work-records/t019-chapter6-a6-001-reader-20261201.md)
- **§6.4.1 构建摘要及路径（同上）**。按 `07-*`、`08-combined.*`、`09-plain-*` 回填新版暖缓存实测。`a6-cache.inc` 实测依次使用 `build-t019-reader`、`build` 和 `build-t019-qemu` 的 sstate，读者将镜像指向自己可读的缓存目录；单目录示例应标示与实测输入的差别。QEMU 本体从 sstate 恢复，正式补丁任务、单独强制的 TF-A 编译与本目录 helper sysroot 准备实际执行。组合构建 1071 项，1057 项无需重跑，外层退出 0，保留 uninative 安装退出 127 后自动禁用及本地哈希等价服务告警。普通 fetch 2/2、组合 1071/1071 为生成产物后的复跑。依据 `10-inputs-and-deploy.txt` 更新 helper、固件部署和 x86-64 fiptool 路径；保留同树变量查询、QEMU 8.2.7 和两条 FIP 目录行。旧 `build-t019-reader` 只保留在需要说明的旧证据或实测缓存来源中。
- **§6.4.2～6.4.3 终端、读回与拒绝（L321～370，A6-004）**。新版实测的终端 argv、八条正向 UART、Ctrl+A 后按 x 退出 0 可直接替换证据归属。L348 明确 raw BL1 和 FIP 在复位暂停时读取；BL2 在 `0x40100000/安全 EL1h`、BL31 在 `0x40400000/EL3h` 的各自入口断点、执行前读取 DDR，再与解包及部署文件对账。BL31 终点另外写 `0x40404420/EL3t`；QEMU 工程师在该终点另测到 BL2 加载区 36 字节有变化，证据仅适用于该取样。四条拒绝诊断及 BL1 `0x2a5c` 停驻经归档匹配，宿主均经 QMP `quit` 退出 0。L368 用 QEMU 工程师本轮独立记录替换仅据源码的说法：显式 `fip=` 给不存在的文件路径时，宿主 stderr 以 `qemu-system-aarch64: tiger: cannot open FIP image:` 起始，无 BL1 标记，退出 1。
- **§6.5 章末和跨章（L372～378，A6-005）**。第 5 章实际章末止于机型及变量查询，第 6 章的起点衔接一致。保留小结的阶段装载与受控停驻，把末句限定为下一章准备将作为 BL33 的 U-Boot。第 7 章旧稿 L3～7、L21、L31、L797 仍说“等 BL33”“准备移交”和“FIP 只有 BL31”；L250 继续使用 `tf-a-tiger`；L760、L795 把独立 `-bios u-boot.bin` 试验写成沿用本章交接或 PSCI 伏笔。留第 7 章据工程和实测修正。独立 U-Boot 启动可按独立入口验收；如需声称 BL31→BL33，另核对 FIP 条目、BL2 镜像描述、BL31 平台初始化和实际移交。
- **自查与待核验**。重算新归档（294 项，SHA-256 `63c4198dd93303cb31731fa7de95022450afd62fc80a5933c00c3842d836ba69`）及旧 A6-001 归档；核对缺层、读取变量、公开探针和暖缓存构建退出码、FIP 样本字节、入口读回、终端命令及诊断。冻结稿五节、31 个代码围栏和绝对文件路径格式检查通过，16 个 Bash 块通过 `bash -n`，语法检查之外的执行结果以归档为准。发行待从干净检出复核公开标签、层路径和同树启动；新版空 TF-A 缓存公网取件、全空缓存首建、uninative 正常启用构建，以及 SPI NAND、完整 BL31 服务、认证、BL33/Linux 仍保留待核。若要补新版公开取件，至少在可达镜像的环境用独立 `DL_DIR` 和固定配方重跑该探针，保存来源 URL、提交与退出码。作者本轮只有读取和静态核对，书稿及工程保持冻结。待 reviewer 意见齐备再统一改正文。[新原始归档](artifacts/work-records/t019-chapter6-explicit-layer-raw-20261201.tar.gz)

### reviewer 的第 6 章新结构独立审校（2026-12-02）

- 署名 `book-yocto / reviewer`。**冻结稿结论为 revise。** §6.1～§6.5 的顺序符合 A-002 v0.10 §5.4。新版显式层配置及 BL31 早期停驻有原始证据。旧缓存查询、变量诊断和首次构建说明影响读者照做，由原稿责任人 `writer` 统一修订，复核后再交用户最终通读。R6-001～004 为上一版已闭环记录。
- OPC 起点为 `feature/book-yocto/t-019-chapter6-tfa@92b28b19e9e71500c83b6ba68a676028de98fe4d`。冻结书稿 `D:/book-yocto` 的 `feature/t-019-chapter6-tfa@3ae0a14dc413b157e0bc41a085c6e0f1a1528b9b`，正文 `yocto/task07-6-集成TF-A：让芯片_上电_.md` 的 blob 为 `3c0bea7b752dc047f41fc3e0d30225f8592017d5`，文件 SHA-256 为 `af43fbfd6973a7607e12177019c1da794446e8b621116d646c00e26d1969bfba`。通过 SSH 只读核对 `tiger:/home/oops/workspace/meta-tiger` 在干净的 `feature/t-019-chapter6-tfa@088da20243af61d24016c86a25262f56394cd826`，较远端跟踪分支领先 1 个提交，`main@cdf0add3bac20883ec4dd30495b5ab3db8c1f45a` 为祖先。相对上一工程候选 `46f6fc0e2b0335cd8e591ea58fe26cf324da2e70` 只有 `layer.conf` 和两次 R100 文件搬移。现场 Poky 为 `77d1feb37e280733684ae8a9449fb031d5d7ff40`，meta-arm 为 `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`。
- 独立核对显式层报告、四份署名和两版原始日志。重算新版原始归档 SHA-256 为 `63c4198dd93303cb31731fa7de95022450afd62fc80a5933c00c3842d836ba69`，旧 A6-001 原始归档为 `2765f1ec94df1e901b2b3852d7ed7ba4562e23fc5e144174df6036d55725be3b`。正文 16 个 Bash 脚本块均通过 `bash -n`。下列原始文件名相对于各自归档中的 `explicit-evidence/` 或 `a6-reader-evidence/`。 [新版实测报告](artifacts/work-records/t019-chapter6-explicit-layer-20261201.md) · [新版原始归档](artifacts/work-records/t019-chapter6-explicit-layer-raw-20261201.tar.gz) · [旧 A6-001 原始归档](artifacts/work-records/t019-chapter6-a6-001-reader-raw-20261201.tar.gz)

| 编号及严重度 | 冻结稿位置与依据 | 最小修订及复核条件 |
|---|---|---|
| **R6-005 · P2** 旧缓存路径查得过晚 | §6.1.1 L13～20、§6.4.1 L225～252。旧 `build` 的 `BBLAYERS` 原地引用 `meta-tiger` 且没有 `meta-arm`。先切到本章层，再在子 shell 载入旧 `build`，两个查询分别退出 1。子 shell 仍读原地切换后的层。旧章层导出加原章配置的对照查询退出 0，返回该对照树的两个绝对路径。证据为 `03-cache-lookup.*`、`03-cache-lookup-{DL_DIR,SSTATE_DIR}.*`、`03-cache-before-switch*` 和 `03-no-meta-arm.stderr`。 | 将可选的旧 `DL_DIR`、`SSTATE_DIR` 查询移到切换标签之前，并在 §6.4.1 使用记下的结果。若用单独的旧章配置，确认它仍指向旧层。复核两条查询均退出 0、本章下载目标仍在新树、旧配置保持原状，无旧缓存也有可直接跳过的路径。 |
| **R6-006 · P2** 正常的未定义值显示为查询失败 | §6.3.3 L203～217。直接查询 `EXTERNALSRC` 退出 1，stderr 为 `The variable 'EXTERNALSRC' is not defined`。这会误导读者判断配方或中断启用遇错即停的命令。归档 `04-EXTERNALSRC.*`、`04-EXTERNALSRC-optional.*` 及 `04-S.stdout` 给出对照。 | 使用已验证的 `bitbake-getvar -r trusted-firmware-a --value --ignore-undefined EXTERNALSRC`，说明空行且退出 0 为预期，同时核对 `S` 指向当前构建的 `WORKDIR/git`。复核选中的是 TF-A 2.10.4 的正式配方。 |
| **R6-007 · P2** 用新版构建和启动证据更新读者主线 | §6.2.3 L121、§6.3.1～6.3.2 L148～189、§6.4 L221～344。L221 仍称新版待复验，L268～277 的公网 fetch 成功、QEMU 实际编译和 1071/1051 对应旧 `46f6fc0` 的 `04b-public-fetch.exit`、`04b-public-do_fetch.log`、`07-build.stdout`。新版 `06-public-fetch.exit` 为 124，重试中止为 1。核验固定提交和来源后复制普通 TF-A Git 下载缓存，`06-cached-fetch.exit` 为 0。新版实际跑了补丁和单独强制的 TF-A 编译，组合构建 1071 项、1057 项无需重跑、退出 0，QEMU 本体 sysroot 经 setscene 恢复，helper 的 sysroot 准备在本树实际执行。复跑 2/2 和 1071/1071 无需重跑。证据为 `06-warm-cache-copy.*`、`06-mirror-pin.txt`、`07-*`、`08-combined.*`、`09-plain-*`、`10-inputs-and-deploy.txt` 和 `11-tfa-terminal.argv`。 | 以 `build-t019-explicit` 一贯给出配置、源码节选、部署、helper、fiptool 和启动路径，将公开探针与可用、可核验的普通 Git 缓存恢复写到读者能继续的位置。注明实测的三个 sstate 来源和读者单镜像示例的条件，保留 uninative 安装返回 127 后 BitBake 自动禁用、外层仍退出 0 和哈希等价服务告警。按新版日志分别核对补丁、编译、首轮组合构建、复跑和同树终端启动，保留旧 A6-001 各自的版本出处。新版公开探针如要写成已跑通，须在可达环境以无 TF-A 缓存的独立 `DL_DIR` 取得同一固定提交，保留来源和退出码。 |
| **R6-008 · P3** 入口读回补明各自取样时点 | §6.4.3 L348。独立重算 `bl1.pmem`、`fip.pmem` 摘要，与归档所列输入相符。FIP 的 `[0x88,0x51d1)` 与 `[0x51d1,0xc1e2)` 分别逐字节等于 BL2 和 BL31 的解包件、相应入口 DDR 读回，摘要与部署文件一致。`11-tfa-debug/entry.argv`、`entry.stdout` 在各级入口执行前取样。QEMU 工程师在最终停驻另测 BL2 区有 36 字节差异。 | 写明复位暂停时采 ROM/FIP，分别在 `0x40100000/安全 EL1h`（`SCR_EL3=0x630`）和 `0x40400000/EL3h` 的入口断点核对相应 DDR。将实际终点 `0x40404420/EL3t` 表述为独立的停驻观察。用 `entry.argv` 的顺序、读回摘要和 `valid.registers`、`cold.registers` 对账即可。 |
| **R6-009 · P3** 宿主缺文件诊断更新为实测 | §6.4.3 L368。本人在 `tiger` 使用本轮同树 helper 和 raw BL1，运行 Cortex-A53、TCG、单核、无图形的命令，给 `-machine tiger,fip=` 指向已确认不存在的文件。helper 和 BL1 摘要与 `11-tfa-debug/inputs.sha256` 相符。stderr 以 `qemu-system-aarch64: tiger: cannot open FIP image:` 起始，含 `No such file or directory`，宿主退出 1，无 BL1 日志，与 QEMU 工程师观察一致。 | 改写为实测，并保留省略 `fip=` 时固件阶段报读取异常的判据。前者在宿主初始化失败并退出 1。后者和另外三个负例在 BL1 `0x2a5c` 停驻，退出 0 来自 QMP `quit`。 |
| **R6-010 · P3** U-Boot 的跨章衔接限定为准备后续 BL33 | §6.5 L378。第 5 章结束于 `tiger-aarch64` 及机型变量检查，本章沿用该机型。新版 FIP 只有 BL2 和 BL31，终点是进入运行时服务前主动停驻。下一章旧稿 L3～7、L21、L31、L797 写有“等 BL33”“准备移交”或“包里只有 BL31”。 | 本章收尾写下一章准备将作为 BL33 的 U-Boot。第 7 章按其工程和实测另行更新上述回指，并给独立 `-bios` 启动保留自己的验收条件。只有观察到完整装载和移交后才能引用 BL31→BL33 接力。 |

- **已核对的读者路径。** 归档 `03-no-meta-arm.*`、`03-no-toolchain.*` 分别显示缺少 `meta-arm`、`arm-toolchain` 后退出 1。登记三层后的六层清单、机型、普通路径的 TF-A 2.10.4 append、固定 `SRCREV_tfa=569e16caad976a0684147da1ecc6333fd9b7f813`、`PLAT=tiger DEBUG=1` 与正式补丁顺序均有证据。冻结稿的两条 FIP 目录、八条正向阶段日志和四条负向诊断与新版归档逐条相符。终端命令用同树 QEMU 8.2.7 和 raw BL1/FIP，Ctrl+A 再按 x 后退出 0。正常冷启和有断点的终态均为 BL31 早期停驻。新版 minboot 回归在隔离树提前以 `local.conf` 选 `MACHINE=tiger`，用该机型的 helper、无 `fip=`，出现 `TIGER: Hello from UART0!` 并在 QMP 退出 0。先前仅用 `-R` 的运行在宿主查找 ext4 rootfs 时失败，见 `11b-11-minboot.*`。
- **发行与覆盖边界。** 公开 `chapter6` 路径留待发行时从干净读者检出执行 `fetch origin tag chapter6`、解引用标签并核对实际发行树、层和补丁，再按其取件条件核对同树启动。新版空 TF-A 缓存的公网探针未取得源码。全空缓存首建及正常启用 uninative 时的构建均未验证。原模型的容量边界、guest 写入和同进程复位按原版本证据引用。SPI NAND、DDR 训练、固件认证、完整 BL31 运行时、PSCI、BL33 和 Linux 均超出此次覆盖。本人只复跑了宿主缺文件用例，其余构建和启动结论依据归档。工程和冻结书稿未改动。

### writer 对 R6-005～010 的统一修订（2026-12-02）

- 署名 `book-yocto / writer`。按 [A-002 v0.10 §5.4](artifacts/A-002-book-polishing-plan.md#54-第-6-章编写结构) 完成六项修订，交独立复核。OPC 起点 `feature/book-yocto/t-019-chapter6-tfa@8188ffbaa00b1cd27abc73776f3f142483f131d9`。书稿分支 `feature/t-019-chapter6-tfa` 从 `3ae0a14dc413b157e0bc41a085c6e0f1a1528b9b` 修订至本地提交 `b0cd26c6b50ebea6b12b923cf13d5a16bccde974`，路径 `D:/book-yocto/yocto/task07-6-集成TF-A：让芯片_上电_.md`，blob `269f0632317bdaf3cf551d0f41f7f6a2d167e8d2`，工作树文件 SHA-256 `aa635180e7898a80bc5604f442784f5241d4cac375e8c957c066daf600650d4b`。只读核对 `tiger:/home/oops/workspace/meta-tiger` 在干净的 `feature/t-019-chapter6-tfa@088da20243af61d24016c86a25262f56394cd826`，`main` 与 `chapter5` 解引用均为基线 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`。书稿提交只含第 6 章，既有 `yocto/debug.log` 保留。
- **R6-005（§6.1.1、§6.4.1）**。切换前可在仍登记 `chapter5` 的配置中记下旧 `DL_DIR`、`SSTATE_DIR`。保留原两条 Git 检出命令。§6.4.1 仅查询当前目标目录，按已经记下的旧路径选择复制和镜像；没有旧缓存时可跳过对应步骤。新版层缺依赖时两条旧查询退出 1，原章配置加旧层导出的对照成功，分别见 `03-cache-lookup-*` 与 `03-cache-before-switch-*`。
- **R6-006（§6.3.3）**。采用 `bitbake-getvar -r trusted-firmware-a --value --ignore-undefined EXTERNALSRC`，解释空输出和退出 0，按 `04-S.stdout` 给出当前 `WORKDIR/git` 的绝对路径。核对 TF-A 2.10.4 及固定 `SRCREV_tfa`。依据 `04-EXTERNALSRC.*` 和 `04-EXTERNALSRC-optional.*`。
- **R6-007（§6.2.3、§6.3、§6.4）**。配置、源码节选、helper、部署和 fiptool 使用 `build-t019-explicit` 的实测路径。新版空 TF-A 缓存探针超时退出 124，重试中止。恢复同一官方地址且包含锁定提交的普通 Git 下载缓存后，探针取件退出 0。正文给出在本地核对来源、对象连通性、alternates 与分支包含关系并复制的步骤。新版按归档补丁、强制 TF-A 编译、组合构建顺序和三处实测镜像条件写入，另注明单镜像示例。组合构建 1071 项、1057 项无需重跑，QEMU 本体 sysroot 由 sstate 恢复，本目录 helper sysroot 实际准备；uninative 安装退出 127 后自动禁用，外层退出 0，并有哈希等价服务告警。普通取件 2/2、组合 1071/1071 属于产物生成后的复跑。旧 `46f6fc0` 的公网成功仍以旧候选为范围。按新版 `06-*`、`07-*`、`08-combined.*`、`09-plain-*`、`10-inputs-and-deploy.txt` 和 `11-tfa-terminal.*` 核对。[新版实测报告](artifacts/work-records/t019-chapter6-explicit-layer-20261201.md) · [旧版 A6-001](artifacts/work-records/t019-chapter6-a6-001-reader-20261201.md)
- **R6-008（§6.4.3）**。按 `11-tfa-debug/entry.argv` 和读回文件说明复位暂停时读取 ROM/FIP，BL2 在 `0x40100000/安全 EL1h`、BL31 在 `0x40400000/EL3h` 的各自入口断点读取 DDR，与相应解包和部署文件逐字节一致。另记 BL31 的最终停驻 `0x40404420/EL3t`。
- **R6-009（§6.4.3）**。按 QEMU 工程师与独立审校者本轮实测，显式 `fip=` 指向不存在文件时由宿主报打开失败，stderr 包含 `No such file or directory`，进程退出 1，UART 无 BL1 标记。省略 `fip=` 和另外三个用例保留本轮四条固件拒绝日志、BL1 `0x2a5c` 停驻及 QMP `quit` 结束宿主进程的退出 0。
- **R6-010（§6.5）**。章末接到下一章准备将作为 BL33 的 U-Boot。第 6 章仍以 BL31 早期停驻为验收点，第 7 章旧回指留该章核验。
- **检查和待办**。五节标题、顺序及下级标题与冻结稿相同，章内回指、路径、18 个 Bash 块的 `bash -n`、提交差异与新版原始 argv、UART、FIP 输出、退出码和读回字节核对通过。新版归档 SHA-256 为 `63c4198dd93303cb31731fa7de95022450afd62fc80a5933c00c3842d836ba69`。作者轮使用已有实测证据，书稿只改上述正文，工程只读，两项成果均保留在本地。公开 `chapter6` 标签及解引用待发行后核验，新版空 TF-A 缓存的公网成功取件、全空缓存首建、正常启用 uninative 的组合构建均待验证。后续运行时、SPI NAND、BL33/Linux 延续既有边界。[新版原始归档](artifacts/work-records/t019-chapter6-explicit-layer-raw-20261201.tar.gz)

### reviewer 对 R6-005～010 的针对性复核（2026-12-02）

- 署名 `book-yocto / reviewer`。**结论 pass，六项全部闭环，可交用户最终通读确认。** 本轮覆盖作者对 R6-005～010 的修订和相关步骤，未发现需再次改稿的问题。§6.1～§6.5 及各级小节标题、顺序与冻结结构一致，两条工程 Git 命令逐行未变，18 个 Bash 块通过 `bash -n`。R6-001～004 沿用上一轮记录。
- OPC 起点 `feature/book-yocto/t-019-chapter6-tfa@968c3c900d24d0ae344756c73a8d035b8159a1cb`。实核书稿 `D:/book-yocto` 的 `feature/t-019-chapter6-tfa@b0cd26c6b50ebea6b12b923cf13d5a16bccde974`，正文 `yocto/task07-6-集成TF-A：让芯片_上电_.md` 的 blob 为 `269f0632317bdaf3cf551d0f41f7f6a2d167e8d2`，文件 SHA-256 为 `aa635180e7898a80bc5604f442784f5241d4cac375e8c957c066daf600650d4b`。SSH 只读实查工程 `tiger:/home/oops/workspace/meta-tiger` 在干净的 `feature/t-019-chapter6-tfa@088da20243af61d24016c86a25262f56394cd826`，较远端跟踪分支领先一条提交，`main` 与 `chapter5` 解引用均为基线 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a`。重算新版原始归档 SHA-256 为 `63c4198dd93303cb31731fa7de95022450afd62fc80a5933c00c3842d836ba69`。 [新版报告](artifacts/work-records/t019-chapter6-explicit-layer-20261201.md) · [新版原始归档](artifacts/work-records/t019-chapter6-explicit-layer-raw-20261201.tar.gz) · [旧 A6-001 原始归档](artifacts/work-records/t019-chapter6-a6-001-reader-raw-20261201.tar.gz)

| 编号 | 闭环依据 |
|---|---|
| **R6-005** | §6.1.1 L15～31 已把可选旧缓存查询移到原两条 Git 命令前，允许使用仍登记旧层的独立配置或跳过。旧配置指向新版工程时 `03-cache-lookup-{DL_DIR,SSTATE_DIR}.exit` 均为 1，旧配置加旧章层导出的 `03-cache-before-switch.exit` 为 0，两个路径都有输出。§6.4.1 L237～265 只查询当前下载目录，按先前记下的路径选取旧下载和 sstate 来源，向新树的独立下载目录复制。 |
| **R6-006** | §6.3.3 L215～229 使用 `--value --ignore-undefined`。`04-EXTERNALSRC-optional.stdout` 只有换行，退出 0，原写法报未定义并退出 1。`04-S.stdout` 中正式 2.10.4 配方的 `WORKDIR/git` 与正文绝对路径一致。 |
| **R6-007** | §6.2.3 L133、§6.3～§6.4.2 使用 `build-t019-explicit` 的配置、源码、工具和部署产物。现场 `LAYERDEPENDS_meta-tiger = "core meta-arm"`、普通配方目录的 append 和 patch 与书稿相符，`03-no-*`、`04-show-layers.stdout` 和 `04-show-appends.stdout` 支持缺层诊断、登记顺序和匹配结果。新版公网探针退出 124、重试中止退出 1，旧版 A6-001 公网成功仍指向旧候选。GitHub 是首选，官方 Gerrit HTTPS 为配置中的备用镜像。只读核实缓存来源 URL、无 alternates、固定提交为 `refs/heads/lts-v2.10` 的祖先，对象连通性、复制和恢复后 fetch 退出 0 见 `06-*`。正文区分三处实测 sstate 和单镜像示例，按 `07-*`、`08-combined.*`、`09-plain-*` 交代补丁、强制编译、组合构建退出 0、1071 项中 1057 项无需重跑、QEMU 本体命中 setscene 及同树 helper 实际准备。复跑分别为 2/2、1071/1071，uninative 自动禁用和哈希等价服务告警均有原日志。两项 FIP 目录、同树 QEMU 8.2.7、部署目录、fiptool 和终端输出及按键退出与 `10-inputs-and-deploy.txt`、`11-tfa-debug/fip-info.*` 和 `11-tfa-terminal.*` 相符。 |
| **R6-008** | §6.4.3 L378～380 明确复位暂停时读取 ROM/FIP，BL2 在 `0x40100000/安全 EL1h`、BL31 在 `0x40400000/EL3h` 分别读取 DDR。按 `11-tfa-debug/entry.argv`、`entry.stdout` 核对断点与读回顺序，重新逐字节比对两份 DDR、解包件和物理 FIP 切片，并核对部署摘要。最终停驻 `0x40404420/EL3t` 由 `valid.registers`、`cold.registers` 独立支持。 |
| **R6-009** | §6.4.3 L382～400 与上一轮本人及 QEMU 工程师的宿主缺文件实测相符。显式 `fip=` 指向不存在文件时，宿主报告 `tiger: cannot open FIP image:` 和 `No such file or directory`，退出 1 且无 BL1 标记。四个固件拒绝样本另有 UART、BL1 `0x2a5c` 和 QMP `quit` 后宿主退出 0 的原始记录。 |
| **R6-010** | §6.5 L404～410 将衔接限定为下一章准备将作为 BL33 的 U-Boot。第 6 章按 D-022 止于 BL31 早期停驻。第 7 章关于等待 BL33、准备移交及 FIP 条目的旧回指留在该章核验。 |

- **待核验范围。** 发行时从干净的读者检出验证公开 `chapter6` 的取件、标签解引用、实际工程内容及同树启动。当前结论基于新版候选的暖缓存实测。新版空 TF-A 缓存的公网成功取件、全空缓存首建和正常启用 uninative 的构建仍待补证。SPI NAND、DDR 训练、固件认证、完整 BL31 运行时、PSCI、BL33 和 Linux 未纳入本轮。此次 SSH 仅核对工程和缓存元数据，未重跑 BitBake、QEMU 或 GDB。书稿和工程未改动。

### project-manager 的第 6 章新结构验证汇总（2026-12-02）

- **本轮验证通过，可交用户通读。** 已核对五位成员的署名交付及作者修订，独立评审对 R6-005～010 的复核结论为 pass。书稿 `b0cd26c6b50ebea6b12b923cf13d5a16bccde974` 的五节与 A-002 v0.10 §5.4 一致。工程以 `088da20243af61d24016c86a25262f56394cd826` 的构建和运行证据为准。公开取件、标签及发行树上的启动留待发行核验。 [成果索引](artifacts/README.md#第-6-章书稿与配套工程)

### 用户通读期间统一第 6 章构建目录（2026-12-02）

- 按用户意见，读者命令、配置和生成路径统一使用 `/home/oops/workspace/build`。§6.3 在原 `BBLAYERS` 中先补齐显式依赖，再运行 BitBake，按实际需要解除配方的 `devtool` 覆盖。§6.4 直接复用已有下载和 sstate 缓存。
- 已检查构建路径、层次序、文档差异及 12 个 Bash 代码块的语法。正文输出继续引用旧隔离目录的真实记录。在上一章 `build` 复跑留待后续核验。

### 用户通读期间调整第 6 章开场（2026-12-02）

- 按用户意见将章首介绍 FIP 和启动终点的说明改为阿凯与达哥的问答。FIP 全称及目录字段放在 §6.4.1 的 `fiptool info` 输出前。修订稿在书稿工作树，基于 `274b7294a3758e0834e068181344e178418595cd`，文件 SHA-256 为 `b341f48840f8f6316987947a5ed09f5f22f236cb7b2f59eeb3dfd2cd7edd00a0`。

### yocto-engineer 的 §6.2.2 平台补丁文件名复验（2026-12-02）

- 执行人 `book-yocto / yocto-engineer`。按用户通读意见，工程 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-019-chapter6-tfa` 从 `088da20243af61d24016c86a25262f56394cd826` 前进到本地提交 `d5c573d67cb007d026e7feed293fb84fa5939b75`。变更由 `recipes-bsp/trusted-firmware-a/trusted-firmware-a/` 下的一次 100% 文件更名和 `trusted-firmware-a_2.10.4.bbappend` 中一处 `file://` 引用组成。新全名为 `0001-plat-add-tiger-early-TF-A-boot-path.patch`。新旧补丁逐字节相同，SHA-256 为 `2175cbecfaca3c54f6ab593854769347addee7c68c3bf846b5c888dd30d3d089`。核对本工程的受版本控制文件及路径，旧全名无引用。
- 在 `tiger:/home/oops/workspace/build-t019-explicit` 的 `MACHINE=tiger-aarch64` 正式环境核对 `bitbake -e trusted-firmware-a`。有效 `SRC_URI` 引用新全名，`SRCREV_tfa` 仍为 `569e16caad976a0684147da1ecc6333fd9b7f813`，`S` 指向本次正式构建的 `WORKDIR/git`。实际运行 `bitbake -c patch trusted-firmware-a` 退出 0，共 104 项任务，其中 100 项无需重跑。新 `log.do_patch` 记录 `Applying patch '0001-plat-add-tiger-early-TF-A-boot-path.patch'`。应用后的 `plat/tiger` 与持久 TF-A 源码逐文件一致。
- 原始配方展开、Git 差异、摘要、退出码和日志在 `tiger:/home/oops/workspace/build-t019-explicit/t019-patch-filename-20261202/` 的 `recipe.stdout`、`engineering.diff`、`patch-after.sha256`、`do-patch.exit` 与 `log.do_patch`。工程 feature 工作树干净，隔离 BitBake 已执行停止，原读者 build 配置的摘要复核一致。书稿通读工作树保留原状，正文文件名由项目经理同步。

### 用户通读期间同步平台补丁小写文件名（2026-12-02）

- 书稿从当前分支提交 `0545f4c69b3ad3ef02bf01ade20c42d302e7a651` 继续通读修订。§6.1.3 文件树和 §6.2.2 正文、代码及变量列表均采用工程复验通过的 `0001-plat-add-tiger-early-TF-A-boot-path.patch`。已核对文件名全文一致，书稿本地工作树 SHA-256 为 `8b9ef40ef36b2369dc0f853e98267967b26d06c78806ae8a36a8f1dd6bcdacac`。

### 用户通读期间拆分第 6 章补丁解读（2026-12-02）

- 依据配套工程 `d5c573d67cb007d026e7feed293fb84fa5939b75` 的两份补丁调整 §6.2。§6.2.3 先用启动链说明两份补丁分工，§6.2.4 逐一解释 TF-A 新增的 9 个文件和 QEMU 补丁修改的 1 个文件，原 `devtool` 交付流程移至 §6.2.5。五个主节的顺序沿用 [A-002 v0.12 §5.4](artifacts/A-002-book-polishing-plan.md#54-第-6-章编写结构)。
- 核对书稿文件清单与补丁的 `diff --git` 一致。当前书稿工作树文件 SHA-256 为 `791084819c569b509070b1622c6c9b8836abd3b00cd336d26c9a21d59452199c`，工程和运行证据沿用已记录版本。

### 用户将 devtool 操作留到后续专章（2026-12-03）

- 按用户通读意见删去 §6.2.5 的开发交付流程及 §6.3.1 的 `devtool` 操作。§6.3.3 通过 `EXTERNALSRC` 核对 TF-A 和 QEMU 配方的源码来源。第 6 章从逐文件解读直接进入构建配置，见 [A-002 v0.13 §5.4](artifacts/A-002-book-polishing-plan.md#54-第-6-章编写结构)。本地通读稿 SHA-256 为 `7544631f4e18da8d3e9668d00c32867edb0abf7f72d7c661b39a23319518062e`。

### 用户通读期间分别展开 TF-A 和 QEMU 补丁（2026-12-03）

- §6.2.3 分别概述 TF-A 平台补丁和 QEMU 只读 FIP 补丁，再用一张启动链图串起两者。新增 §6.3、§6.4 逐文件说明改动并节选关键代码。构建配置、启动验证、小结顺延为 §6.5～§6.7。 [A-002 v0.14 §5.4](artifacts/A-002-book-polishing-plan.md#54-第-6-章编写结构)
- 文件清单及代码节选按工程 `d5c573d67cb007d026e7feed293fb84fa5939b75` 核对。通读稿工作树 SHA-256 为 `a7bf12e8b40bb501d337c51f5218dd743b4b1c7134b6d4071392290f0f547ce5`。

### 用户通读期间调整 meta-arm 的获取命令（2026-12-03）

- §6.1.2 按用户要求使用单条 `git clone -b scarthgap --depth 1` 命令获取 `meta-arm`。通读修订基于书稿 `b7fdc6feb13fa6d8681695dbb21a815ad012354c`，文件 SHA-256 为 `e4005ab757fef058914f2a2429b4221863e4ad262fb04ebfbeec0bafebb565c1`。

### 用户通读期间调整第 6 章启动链说明（2026-12-03）

- 将 BL1、BL2、BL31 的装载、SMC 交接及早期停驻说明移至 §6.3 开头，将 QEMU 的 `-bios` 与 `fip=` 固件输入说明移至 §6.4 开头。§6.2.3 分别说明补丁路径和职责，删去两处预告后文的句子。§6.2.4 标题改为「两份补丁在启动链中怎样配合」。启动图以 ASCII 字符对齐各列，图后直接进入 §6.3。§6.3 开头先交代新增文件的范围，再按固件执行顺序介绍装载和交接。通读稿文件 SHA-256 为 `781e88cdb544d6a485a4eb4cc8fc48ccb123965f8104a725f03efbca38aa3f7f`。

### 用户通读期间按启动阶段重排 §6.3（2026-12-03）

- 按用户意见将 §6.3 依次组织为补丁结构与功能、`platform.mk`、BL1、BL2、BL31。各小节先展示目录树或代码节选，再给出详细说明。总览以单行 `trusted-firmware-a/plat/tiger/` 为树根，列出补丁新增的九个文件。BL2 小节补入交接参数检查代码。已对照配套工程 `d5c573d67cb007d026e7feed293fb84fa5939b75` 核对文件树和代码节选。当前通读稿文件 SHA-256 为 `b82906fc50f34b41e49ad4a598304eef1fafc1dc9074875f9a16965b937622d2`。

### 用户通读期间统一第 6 章代码与说明的顺序（2026-12-03）

- 将 §6.1、§6.2、§6.4～§6.6 中含代码块的十五个小节统一为先展示目录、代码、命令或输出，再展开说明。配置和构建命令保留执行次序，示例输出紧跟对应命令。已逐行核对命令、配置值和实测输出。当前通读稿文件 SHA-256 为 `5fc28975c25b2c9be6ad7963069c80868b518d91da86c98379c98b73f9ff78b2`。

### 持久 QEMU 源码检出第 6 章分支（2026-12-03）

- 按用户要求，将 D-015 指定的 `tiger:/home/oops/workspace/sources/qemu-system-native` 切换到 `feature/t-019-chapter6-tfa@77e4e217d1e9444fdef89f16402486535104806d`，已核对 `hw/arm/tiger.c` 中的 `tiger_load_fip()`。原验证工作树 `tiger:/home/oops/workspace/build-t019-qemu/qemu-source` 以分离 HEAD 检出同一提交。原 `devtool` 分支仍指向 `56cca1395ef631f2b8300f708e9aaa56555429ef`，两份工作树均干净。

### 用户通读期间调整 QEMU 属性代码格式（2026-12-03）

- 按用户要求，§6.4 两处 C 节选的共同缩进去掉，保留内部层级。§6.4.1 中的 `object_class_property_set_description()` 写在一行。
- qemu-engineer 同步持久 QEMU 源码中对应调用及 `meta-tiger` 的只读 FIP 补丁。核对补丁可应用，应用后的 `hw/arm/tiger.c` 与持久源码一致。

### qemu-engineer 的第 6 章 QEMU 排版同步（2026-12-03）

- 按用户确认合并 `hw/arm/tiger.c` 的 `object_class_property_set_description()` 调用和整个 `tiger_load_fip()` 函数中的五处参数或表达式续行，每条语句各占一行，保留正常块缩进。开工时发现函数内另有三处未提交空行，逐行核对后保留，并同步到补丁。相比旧提交去除空白后的源码逐字节相同，控制流、字符串和参数一致。本轮仅只读核对书稿已保存的 §6.4.1 顶格节选，§6.4.2 由项目经理接续。
- 持久 QEMU 检出 `tiger:/home/oops/workspace/sources/qemu-system-native` 的 `feature/t-019-chapter6-tfa` 最终提交为 `9dc70a6e842049361fb0bd0c0e37a59fad497b5d`，父提交为 `77e4e217d1e9444fdef89f16402486535104806d`。声明的工程 `tiger:/home/oops/workspace/meta-tiger` 的同后缀分支最终提交为 `e3625901c1ebeba233aa946a589b3fd8508eb259`，父提交为 `d5c573d67cb007d026e7feed293fb84fa5939b75`。工程仅更新 `recipes-devtools/qemu/files/0002-arm-tiger-add-read-only-fip.patch`，保留原补丁的邮件头、提交说明、`Upstream-Status` 和完整 FIP 功能差异，重算补丁统计、hunk 及 blob 索引。最终补丁 SHA-256 为 `debdb4b3df932ea9e48a6fb20cdc8cf83d19460f722a6e72fb085987861ce958`。
- 用隔离 Git 索引从板型基线 `56cca1395ef631f2b8300f708e9aaa56555429ef` 反向撤下并重应用发布 `chapter4@79d9696c1d37fcbf65724eb05a253b3168d2eab7` 的板型补丁，索引与基线完全相同。旧、新 FIP 补丁分别通过 `git apply --cached --check`，实际重应用新补丁所得 `hw/arm/tiger.c` 与持久源码逐字节一致（blob `0bac2b4537f977ea96b8d9b254333c518dd0d3e8`，SHA-256 `38a48c9dbffb1e2ac21ba86408cf31f2140fa1987edd79d667bd73b917c0efb7`）。源码和补丁的 Git 差异检查通过。两仓工作树干净，原验证工作树保留分离 HEAD `77e4e217d1e9444fdef89f16402486535104806d`，无需重编 QEMU。本轮未运行读者构建、推送、合并或打标签。

### QEMU 单行格式同步至通读稿（2026-12-03）

- §6.4.1～§6.4.2 的两段 C 节选已与持久 QEMU 源码 `9dc70a6e842049361fb0bd0c0e37a59fad497b5d` 逐行核对，书稿仅移除节选整体共有的四空格缩进。工程补丁提交为 `e3625901c1ebeba233aa946a589b3fd8508eb259`，已通过补丁应用验证。通读稿工作树 SHA-256 为 `ac0bb918658b913efbbbbf5420f5e19989947c1632edbc200bdd0caa85d1e9b4`。

### 用户通读期间简化第 6 章构建配置（2026-12-04）

- §6.5.1 改题为「设置机型并登记层」，删去可选镜像覆盖小节，原 §6.5.3 移为 §6.5.2 并按追加文件匹配、源码和构建参数、实际源码目录的顺序整理说明。核对了章内引用、各组命令和示例输出。通读稿工作树 SHA-256 为 `b0f61e13fec61e86651ce2b3cb7bb25b7abda80a31de56b724a7dc92e3d572b1`。 [A-002 v0.15 §5.4](artifacts/A-002-book-polishing-plan.md#54-第-6-章编写结构)

### 用户要求按启动阶段拆分 TF-A 补丁（2026-12-04）

- 拆分范围：在 `plat/tiger/` 下分别使用 `bl1/`、`bl2/`、`bl31/` 保存各阶段实现。共用头文件、内存映射、串口和 FIP I/O 单独组织，由 `platform.mk` 的阶段源文件列表选择实现。移除 tiger 平台里的 `IMAGE_BL1`、`IMAGE_BL2`、`IMAGE_BL31` 等按阶段筛选的条件宏，保留上游编译入口、FIP 布局、日志及 BL31 早期停驻契约。
- 工程交付顺序：公共平台支持、BL1、BL2、BL31 四份补丁，追加文件按依赖顺序登记。配套仓库现声明为 `D:/meta-tiger`，该目录缺失。自动审批拒绝克隆，等待用户明确授权后再建立该检出和写入正式补丁。
- yocto-engineer 先在 D-021 已授权的 `tiger:/home/oops/workspace/sources/trusted-firmware-a` 从基线 `d9bce9bf95d134bdc5c94cad93df5d6578254685` 推进源码与隔离构建验证。最少核对按序应用的源码树、阶段编译、BL1 → BL2 → BL31 停驻和既有 FIP 拒绝边界。正式层和章内目录树、文件引用、示例输出由项目经理接续核对。

### yocto-engineer 的 TF-A 分阶段源码与隔离复验（2026-12-04）

- 执行人 `book-yocto / yocto-engineer`。**四份补丁逐份应用、独立编译与 D-022 启动验收通过。** OPC 起点 `6a741ca9e4c2a01a620ccdfab45b8a5712e04add`。持久 TF-A 仓库为 `tiger:/home/oops/workspace/sources/trusted-firmware-a`，原 `devtool@d9bce9bf95d134bdc5c94cad93df5d6578254685` 保留。从旧平台增量的父提交 `847f6afbe6c993fe16d8f104ec612a73db10a025` 创建配对分支 `feature/t-019-chapter6-tfa`，其独立 worktree 为 `/home/oops/workspace/build-t019-split/feature-source`。四份导出件在同目录的兄弟路径 `/home/oops/workspace/build-t019-split/patches/`。

| 应用顺序及导出文件 | 源码提交 | 导出件 SHA-256 |
| --- | --- | --- |
| `0001-plat-tiger-add-common-platform-support.patch` | `ffa9cc85c1197f3b3d776f474c106db774ef9bbb` | `f5e7ae958c23af00d7e2ea7af95ffc6a0b608f64234be8bbd25904fc1dc04d10` |
| `0002-plat-tiger-add-bl1.patch` | `52d00c3e2eea490451155c7877be96658e3056e2` | `f4709f9ae60b0b285ef84419d0e181caca5955140840314dd511a632b7dc297f` |
| `0003-plat-tiger-add-bl2.patch` | `135d852825a060f0a9d27d4f7d92128a6026bb82` | `5091837445c4fee9d0f8711c726cbc454e54b8eb1fa375f2a9b5cccfc604e909` |
| `0004-plat-tiger-add-bl31.patch` | `89b30a085c9a3a7563568f82957b2acb4b96fa0f` | `b2d12f4becb7d4d61e0824adf9dfc593395226a7cce5460c1e39a508b5f3ecf9` |

- **源码接口。** `plat/tiger/` 下的 `bl1/` 含 `tiger_bl1_setup.c` 和 `tiger_bl1_exceptions.S`，`bl2/` 含 `tiger_bl2_setup.c`，`bl31/` 含 `tiger_bl31.c`，共用实现位于 `common/`，头文件位于 `include/`。BL1 和 BL2 各自把代码及只读数据边界传给 `tiger_map_boot_regions()`，并分别定义链接期确定的 `tiger_load_stage[]`，供共用 FIP I/O 保留原诊断。BL1 FIP 异常按原判据进入本阶段的 C 诊断。第四份补丁注册 `platform.mk` 的三个阶段源列表；`plat/tiger` 无 `IMAGE_BL*` 或替代的阶段选择宏，工程源码差异全部在这个平台目录。
- **应用与编译。** 从父提交在 `build-t019-split/replay-source` 顺序执行四次 `git am`，每一步的 Git 树哈希都等于对应源码提交。以此前隔离目录的 Yocto 交叉 GCC 13.4.0，通过 `make PLAT=tiger DEBUG=1 CROSS_COMPILE=<实际前缀> BUILD_BASE=<本轮输出目录>` 逐次构建 `bl1`、`bl2`、`bl31`、`fip`，四项均退出 0。对象清单验证了 BL1 专用异常入口、BL2 专用装载代码及 BL31 独立实现的链接归属。正式配方尚待配套层接入后核验。
- **实测。** 新编独立 BL1 为 24069 字节，FIP 为 49634 字节。FIP 仅含 BL2 `tb-fw`（偏移 `0x88`、长度 `0x5149`）和 BL31 `soc-fw`（偏移 `0x51d1`、长度 `0x7011`）。使用已验签的 QEMU 8.2.7（SHA-256 `af65b478a3cf9872f45218ffa0387770642a56c63462cc643784e8323e4d6ee8`）。GDB/QMP 核对 `0x0/EL3h → 0x40100000/安全 EL1h → 0x40400000/EL3h`，ROM/FIP 读回与输入一致，DDR 的 BL2/BL31 与解包及同轮编译件逐字节一致。两种正向启动均在 BL31 `0x40404420` 停驻，UART 显示 `handoff 0x40106180, entry 0x40400000; stopping before runtime services`。终端 Ctrl+A 再按 x 退出 0。缺失、坏 magic、越界 ToC、截断四例仍在 BL1 给出对应诊断。本轮隔离产物的拒绝停驻 PC 为 `0x29b8`，后续正式构建应据匹配 ELF 核对该地址。六个 QMP 用例均退出 0。
- **证据与终态。** 归档为 `tiger:/home/oops/workspace/build-t019-split/t019-tfa-stage-split-raw-20261204.tar.gz`，153 项，SHA-256 `46a11eb552de4c92dfbd555000903362b748b67ba2ee49d6796f21a36cf89d12`。原始命令、编译、对象、链接 map、UART、寄存器、字节对账和退出码在同目录的 `evidence/`。验证工作树和持久开发工作树干净，原分支与标签保留，本轮 QEMU 试验已退出，读者及历史隔离配置摘要一致。配套工程未写入，等待声明的本机仓库授权与正式 `.bbappend` 四项注册。书稿由项目经理接续。

### 用户明确配套工程的实际检出位置（2026-12-04）

- 用户说明「D:\meta-tiger 在 ssh tiger  /home/oops/workspace/meta-tiger目录下」。本轮使用用户指定的 SSH 检出，核对工程为干净的 `feature/t-019-chapter6-tfa@e3625901c1ebeba233aa946a589b3fd8508eb259`，第 5 章基线是其祖先。四份已导出补丁摘要与分阶段源码验证记录相符。
- yocto-engineer 在该分支替换旧 TF-A 补丁，保持版本与平台参数，按顺序应用四份新补丁。用隔离 BitBake 环境复验配方解析、补丁、构建部署与启动，记录与书稿直接相关的输出和状态。

### yocto-engineer 的 TF-A 四份补丁正式集成与复验（2026-12-04）

- 执行人 `book-yocto / yocto-engineer`。**正式补丁、构建部署及同树 QEMU 启动全部通过。** OPC 起点 `6c954ccacb34c9f950fcd669a49a3f54d6aa5968`。按用户指定，在 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-019-chapter6-tfa` 从 `e3625901c1ebeba233aa946a589b3fd8508eb259` 前进到本地提交 `69bc7d626b81118948bd09cdbd1899cc45318e02`。改动限于 `recipes-bsp/trusted-firmware-a/`。移除旧合并补丁后，`trusted-firmware-a_2.10.4.bbappend` 的机型限定 `SRC_URI:append:tiger-aarch64` 依次登记 `0001-plat-tiger-add-common-platform-support.patch`、`0002-plat-tiger-add-bl1.patch`、`0003-plat-tiger-add-bl2.patch`、`0004-plat-tiger-add-bl31.patch`，四份配套文件的 SHA-256 与源码导出件一致。
- **正式应用。** 在新隔离目录 `tiger:/home/oops/workspace/build-t019-integrated`，Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`、BitBake 2.8.1、meta-arm `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`。实际 `MACHINE=tiger-aarch64`，`SRCREV_tfa=569e16caad976a0684147da1ecc6333fd9b7f813`，`EXTRA_OEMAKE` 含 `PLAT=tiger DEBUG=1`，构建和安装目标均为 `bl1 bl2 bl31 fip`。有效环境中无 `EXTERNALSRC`，`S` 是本次 `tmp/work/tiger_aarch64-poky-linux/trusted-firmware-a/2.10.4/git`。实际 `do_patch` 在原 meta-arm 补丁之后按上述顺序应用四份补丁，结果 `plat/tiger` 与持久源码 `89b30a085c9a3a7563568f82957b2acb4b96fa0f` 逐文件相同。
- **构建及缓存条件。** 使用已核对来源和固定提交的暖下载缓存，复制自 `build-t019-explicit/downloads`。sstate 只读使用 `build-t019-explicit`、`build-t019-reader` 和原 `build` 的缓存目录。运行 `bitbake -R conf/t019-stage-cache.inc -c patch trusted-firmware-a`、`bitbake -R conf/t019-stage-cache.inc trusted-firmware-a fiptool-native`、`bitbake -R conf/t019-stage-cache.inc qemu-helper-native` 均退出 0，任务计数分别为 104 项中 100 项无需重跑、949 项中 932 项无需重跑、713 项中 689 项无需重跑。TF-A 和 QEMU 系统本体实际重新编译，新 helper 实际进入本轮 recipe sysroot。记录保留 uninative 回落和缓存告警。此次覆盖暖缓存正式验证，公开空缓存取件仍按发行条件核对。
- **部署与启动。** 同树 QEMU 8.2.7 为 `tmp/work/x86_64-linux/qemu-helper-native/1.0/recipe-sysroot-native/usr/bin/qemu-system-aarch64`，SHA-256 为 `864ad93fa14686cd69ecc23b597a33f722000be7c03b67d221fdebdf0e7ddad2`。正式 `tmp/deploy/images/tiger-aarch64/` 的 BL1 为 24053 字节，FIP 为 49634 字节。跟随实际 `fiptool info`，BL2 偏移 `0x88`、长度 `0x5149`，BL31 偏移 `0x51d1`、长度 `0x7011`。先用参考二进制验证了六个运行用例，随后用本轮实编 QEMU 原样复验并再次运行正文终端命令。实际为 `0x0/EL3h → 0x40100000/安全 EL1h → 0x40400000/EL3h`，ROM/FIP 与输入、BL2/BL31 的 DDR 与解包及部署文件逐字节一致。正向 UART 给出 `handoff 0x40106180, entry 0x40400000; stopping before runtime services`，停驻 `0x40404420`。实测 Ctrl+A 再按 x，宿主退出 0。
- **异常输入。** 缺失 FIP、坏 magic、越界 ToC、截断 FIP 四例均在 BL1 的 `0x29b8` 停驻。缺失和截断的实际读异常地址为 `0x0a000000`、`0x0a00c1e1`，均输出 `ESR_EL3=0x96000010`。坏 magic 和越界 ToC 均报告 `invalid FIP at 0xa000000`，属于格式拒绝，UART 无读异常 ESR。两例正向和四例拒绝经 QMP 退出均为 0。适用终点为 BL31 早期停驻。
- **证据与终态。** 原始归档 `tiger:/home/oops/workspace/build-t019-integrated/t019-tfa-staged-bitbake-raw-20261204.tar.gz` 共 249 项，SHA-256 `d7feecf277b9332bba01fdd9ae708bd20d3f554f09d603195d9c48c35747de77`。同目录 `evidence/` 的 `04-applied-order.txt`、`05-firmware.*`、`06-qemu.*`、`08-integrated-debug/`、`08-terminal.*` 和 `09-results.txt` 可复核应用顺序、任务、ELF、FIP、字节读回、真实 argv、UART、ESR 与退出。工程 feature 工作树干净，读者 build 与既有隔离的配置和所核对产物摘要一致，TF-A 持久源码及分阶段 worktree 干净，测试 QEMU 与本轮 BitBake 已退出。工程提交保留在本地，书稿由项目经理接续同步。

### project-manager 同步分阶段补丁与第 6 章通读稿（2026-12-04）

- 已按工程 `69bc7d626b81118948bd09cdbd1899cc45318e02` 核对四份补丁及应用顺序。§6.2～§6.3 更新文件清单、分阶段源码树和对应代码节选，§6.5～§6.6 按正式复验同步配方变量、任务摘要、FIP 条目和串口示例。读者命令继续使用 `/home/oops/workspace/build`。
- 核对了章内小节引用、代码和说明的顺序及 11 个 Bash 代码块的语法。通读稿文件 SHA-256 为 `9a9c01aac0fb8541980186b7384538c3340012461be0aca2a1e5d2a899a6b605`。本轮暖缓存结果和公开取件的发行核验分别见上方工程记录和任务完成条件。

### 同步常用 TF-A 源码目录（2026-12-05）

- 用户指出常用源码目录仍显示旧代码。核对 `tiger:/home/oops/workspace/sources/trusted-firmware-a` 原先检出 `devtool@d9bce9bf95d134bdc5c94cad93df5d6578254685`。两个工作树干净后，将隔离验证检出固定到原提交并释放 feature 分支，再将常用源码目录切换到 `feature/t-019-chapter6-tfa@89b30a085c9a3a7563568f82957b2acb4b96fa0f`。原 `devtool` 分支保留。
- 已核对常用源码目录的 `plat/tiger/` 与正式 BitBake 应用补丁后的目录逐文件一致。BL1、BL2、BL31 各有独立目录，平台代码中无 `IMAGE_BL*` 阶段宏，两个工作树均干净。

### 简化 tiger 平台源码文件名及复验（2026-12-05）

- 按用户意见，`plat/tiger/` 下 10 个文件去掉文件名的板名前缀，按职责命名。常用 TF-A 源码提交为 `f4c6d3b58f36d86988a2a7dd9c4ce2a2f29589ed`，配套工程为 `35f0ee9e0f3f9240ecdbb289d5145d25255d7a15`。已同步 `platform.mk` 的源码列表、局部头文件引用和第 6 章通读稿，四份补丁仍按公共平台、BL1、BL2、BL31 组织。
- BitBake `do_patch`、TF-A 构建部署和 QEMU helper 核对通过，补丁应用结果与常用源码目录逐文件相同。两种正向启动均到达 BL31 早期停驻，四种异常 FIP 均在 BL1 被拒绝。启动日志、FIP 条目与停驻地址同上一轮。复验使用已有缓存，产物摘要和日志见 `tiger:/home/oops/workspace/build-t019-integrated/t019-source-names.MIanqw/`。书稿 SHA-256 为 `fdf85e9442d60c1c344b58f4158936f7bd1074db160bff1c518c95082fb815f2`。

### 统一 TF-A 平台源码列表的格式（2026-12-05）

- 按用户示例统一 `platform.mk` 的五个多行源码列表，赋值行以续行符结束，每个条目用一个 Tab 缩进。常用源码提交为 `7b7cb8243e0c9a05d3bbef13bf34213fc45cdf2b`，配套工程为 `ea921e76cb82174727fc4c3128dff43b9cf6fc23`。已同步 §6.3.2。
- BitBake 的 `do_patch` 和 TF-A 构建均通过。正式应用后的源文件与常用开发检出一致，BL1、BL2、BL31 和 FIP 的 SHA-256 均与上一轮启动验证产物相同。日志见 `tiger:/home/oops/workspace/build-t019-integrated/t019-platform-format.OPz9qq/`。

### 统一 TF-A 平台头文件的宏定义对齐（2026-12-07）

- 按用户要求，`platform_def.h` 内 29 条带值宏定义用 Tab 对齐。源码提交为 `756743cf815e192d898c797890c9c78aaa97b5e0`，配套工程提交为 `832bcc6d41747b70ca0394916fc933ef99900320`，更新公共平台补丁。
- 四份补丁顺序重放、BitBake 补丁应用和构建均通过。部署的 BL1、BL2、BL31 和 FIP 摘要与启动验证记录一致。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-platform-def-tabs.CEQc5h/`。

### 统一 TF-A 平台代码的折行和头文件顺序（2026-12-07）

- 按用户要求，在 `plat/tiger/` 内尽量将调用和表达式写在同一行。保留用户已指定的 `platform.mk` 源码列表格式。头文件按系统头文件、项目头文件分组，两组之间留一空行，组内按头文件路径的字母顺序排列。
- yocto-engineer 在已获授权的虎板检出同步常用 TF-A 源码和正式四份补丁，核对补丁应用结果与持久源码一致，并复验构建。项目经理随后同步章内代码节选。

### 简化 TF-A 平台宏名与头文件保护宏（2026-12-07）

- 按用户要求调整 `plat/tiger/include/` 的八个板级常量名和四个头文件保护宏，同步所有 C、汇编引用和书稿 §6.3。配套工程更新公共、BL1、BL2 三份补丁。源码提交为 `42d128955e02496beee0ca27f932b30c5225df4c`，配套工程提交为 `28a134f45e099cf6149d219a9850b1b421abf563`，通读稿摘要为 `36d15fdc16e8f6ae9ce93e4044070eb90bc9052e4733cb20cd90a6ceb33cae41`。
- 四份补丁顺序重放，BitBake 补丁应用及构建均通过。部署的 BL1、BL2、BL31 和 FIP 摘要与启动验证记录一致。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-platform-macros.dG2fcB/`。

### yocto-engineer 的 TF-A 折行与头文件顺序复验（2026-12-07）

- 执行人 `book-yocto / yocto-engineer`。**源码、四阶段补丁和隔离构建已核验，四个固件逐字节一致。** OPC 起点为 `48199be28a5ae4b40266dabb9af4a38c370ed6c1`。实时检出已包含后续宏名及保护宏改动，因此从实际干净的 `42d128955e02496beee0ca27f932b30c5225df4c`（TF-A）和 `28a134f45e099cf6149d219a9850b1b421abf563`（配套工程）继续。两者均在 `feature/t-019-chapter6-tfa`，新本地提交分别为 `bba1627e73cec2b72103bc61850ec1e6367263b7` 和 `e59a9006520dd765bb2776ecbebf1813a4019f64`。
- 源码修改仅在 `plat/tiger/` 的 `bl1/bl1_setup.c`、`bl2/bl2_setup.c`、`bl31/bl31_setup.c`、`common/boot_mmap.c`、`common/fip_io.c`、`common/platform_common.c`、`include/platform_private.h`。系统头文件在前，TF-A 和板级头文件同属项目组，组间空一行，组内按 include 路径排序，尖括号、引号及包含范围保留。参数、映射项及较短表达式合行，检查 include 以外的源码记号逐项相同。保留 BL2 交接布局、BL31 交接节点、FIP 目录结束项和设备注册四处长条件的折行，便于逐项读短路判定。保留 `platform.mk` 的五个多行列表和 `platform_def.h` 的宏对齐。
- 配套提交仅刷新原四份补丁，保持公共、BL1、BL2、BL31 的次序和原配方引用。以原补丁父基线 `847f6afbe6c993fe16d8f104ec612a73db10a025` 顺序重放，四次生成的树分别与导出提交相同。实际 `do_patch` 也按此顺序应用，`plat/tiger` 与持久检出逐文件一致。
- 在 `tiger:/home/oops/workspace/build-t019-integrated`，`bitbake -R conf/t019-stage-cache.inc -c patch trusted-firmware-a` 和 `bitbake -R conf/t019-stage-cache.inc trusted-firmware-a` 均退出 0。补丁任务共 104 项，其中 101 项无需重跑。构建共 934 项，其中 918 项无需重跑，实际完成编译和部署。部署的 BL1、BL2、BL31 和 FIP 各自与构建前副本逐字节一致，该副本摘要全数匹配上一轮 `t019-source-names.MIanqw/boot-final/inputs.sha256` 的实际启动用产物。运行覆盖沿用该轮同字节的启动证据。
- 原始证据位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-platform-style.ryVFn7/`，包括 `02-source.diff`、`03-patches.sha256`、`04-replay-trees.txt`、`06-log.do_patch`、`07-firmware.stdout`、`07-byte-comparison.txt` 及 `08-git-status.stdout`。两个远端 feature 工作树干净，隔离 BitBake 已停止，读者与隔离构建配置摘要一致。书稿工作树保留，OPC 回执随原有本地差异留在工作树。

### project-manager 核对格式修订及书稿节选（2026-12-07）

- 对照固定提交 `bba1627e73cec2b72103bc61850ec1e6367263b7` 核对 `plat/tiger/` 的 10 个含 include 文件。§6.3 的五段 C 和 Makefile 代码与该提交一致，§6.3.5 已同步 BL31 参数检查与串口打印的合行格式。

### T-019 头文件分组空行修订（2026-12-07）

- 按用户通读反馈统一 `plat/tiger/` 的 include 分组。尖括号引用在前，双引号引用在后，两组之间留一个空行。各组分别按 include 路径排序。
- yocto-engineer 同步持久 TF-A 源码和四份正式补丁，核对分组、补丁重放和正式编译产物。

### yocto-engineer 的 TF-A include 分组空行复验（2026-12-07）

- 执行人 `book-yocto / yocto-engineer`。TF-A 源码从 `bba1627e73cec2b72103bc61850ec1e6367263b7` 前进到本地提交 `a88d3c76cb405564091728dc2dae49dd963086b1`，配套工程从 `e59a9006520dd765bb2776ecbebf1813a4019f64` 前进到本地提交 `09ea2e6aa3b214ec95c57cbba66bf7b91487df62`。两者均在 `feature/t-019-chapter6-tfa`。
- 在 `plat/tiger/` 按源码写法分组。检查了所有 10 个包含头文件的文件，6 个混合文件均为尖括号组在前、双引号组在后，中间恰好一个空行，组内各按路径排序。其余 4 个文件各保留单组。源码差异只涉及 7 个文件的 include 段，保留此前的折行处理。实际 `common/fip_io.c` 的尖括号组末行是 `#include <tools_share/firmware_image_package.h>`，隔一空行接 `#include "fip_io.h"` 和 `#include "platform_private.h"`。
- 正式四份补丁从 `847f6afbe6c993fe16d8f104ec612a73db10a025` 按公共、BL1、BL2、BL31 顺序重放。每步 Git 树与导出提交一致，BitBake `do_patch` 应用后的 `plat/tiger` 又与持久源码逐文件一致。在 `tiger:/home/oops/workspace/build-t019-integrated` 实跑 `bitbake -R conf/t019-stage-cache.inc -c patch trusted-firmware-a` 和 `bitbake -R conf/t019-stage-cache.inc trusted-firmware-a`，两条均退出 0。补丁 104 项任务中 101 项无需重跑，构建 934 项任务中 918 项无需重跑，实际执行编译和部署。BL1、BL2、BL31 与 FIP 均与上轮产物逐字节一致，运行覆盖沿用同字节的启动证据。
- 证据目录为 `tiger:/home/oops/workspace/build-t019-integrated/t019-include-groups.s4dkHD/`。组间空行、正式补丁顺序、编译与字节对账分别见 `02-include-check.txt`、`06-formal-order.txt`、`07-firmware.stdout` 和 `07-byte-comparison.txt`。两个远端 feature 工作树干净，隔离 BitBake 已执行停止，读者 build 配置摘要一致。书稿保留在通读现场，OPC 仅追加本署名回执并保留原有工作树差异。

### project-manager 核对 include 分组空行（2026-12-07）

- 只读核对固定源码 `a88d3c76cb405564091728dc2dae49dd963086b1`。10 个包含头文件的文件均通过检查。6 个混合文件按尖括号和双引号分组，组间恰好一个空行，另外 4 个文件各有一组。两类头文件在各组内分别按路径排序。

### 删除 BL1 FIP 异常函数的前置声明（2026-12-07）

- 按用户确认，删除 `bl1_setup.c` 中 `tiger_fip_read_abort()` 的独立前置声明，将汇编调用说明放在带 `__dead2` 的函数定义上方。TF-A 源码为 `82ac1f0c98e8f55d45ad42768f38e49c8cd36fde`，仅同步 BL1 补丁的配套提交为 `bfc842a8730a16fbd55490784b9cf5ba67d542e3`。
- 四份补丁顺序重放及 BitBake 补丁应用和构建均通过，BL1 ELF 中 `tiger_fip_read_abort` 为已定义的全局函数。QEMU 两种正向启动和四种异常 FIP 用例均通过。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-bl1-declaration.UpVrfP/`。

### TF-A 平台时钟宏单独归组（2026-12-07）

- 根据用户意见，把 `PLATFORM_CLOCK_HZ` 从 UART 宏组移出。已核对该频率用于 `plat_get_syscnt_freq2()`、启动串口注册与异常串口初始化。在 `platform_def.h` 的通用平台参数区单独列出该宏。
- yocto-engineer 同步持久源码与公共平台补丁，并核对补丁顺序、构建和产物。

### yocto-engineer 的 TF-A 平台时钟归组复验（2026-12-07）

- 执行人 `book-yocto / yocto-engineer`。实际干净检出已包含后续函数名调整，因此从 `3092f962abe790c9826b9fddea4ddfa799464f8f`（TF-A）和 `1282fb5330c0c5207c6d8c6037c25547eb7a4262`（配套工程）继续。两个 `feature/t-019-chapter6-tfa` 分支的本地提交分别为 `a111e545b8ead93d520ef14f94f75345378e9d98` 和 `762599797a00eb9f536aa5dce9c845fc70aa23ef`。
- 定义现位于 `plat/tiger/include/platform_def.h:16`，在 `CACHE_WRITEBACK_GRANULE` 与 `PLAT_MAX_PWR_LVL` 之间单独成组。保留 `PLATFORM_CLOCK_HZ`、`U(24000000)` 和 Tab 对齐。UART 组列 `UART_BASE`、`UART_SIZE`、`UART_BAUD`。三个引用仍为 `common/platform_common.c:16` 的 `console_pl011_register()`、同文件第 24 行的 `plat_get_syscnt_freq2()` 返回值，以及 `common/boot_helpers.S:25` 的异常串口初始化。
- 配套层只更新 `0001-plat-tiger-add-common-platform-support.patch`，其余三份补丁 SHA-256 与更新前一致。从 `847f6afbe6c993fe16d8f104ec612a73db10a025` 顺序重放四份正式补丁，结果与持久源码逐文件一致。隔离 BitBake 的 `do_patch`、编译及部署成功，104 项补丁任务中 101 项无需重跑，934 项构建任务中 921 项无需重跑。BL1、BL2、BL31 和 FIP 均与上轮 `t019-platform-function-names.O0lu9R/boot/inputs.sha256` 对应的实际启动产物逐字节一致，运行覆盖沿用该轮。
- 原始证据在 `tiger:/home/oops/workspace/build-t019-integrated/t019-platform-clock.aUVFPU/`，包括 `02-clock.after.txt`、`04-other-patches-check.txt`、`05-formal-order.txt`、`06-firmware.stdout` 和 `06-byte-comparison.txt`。两个远端工程工作树干净，隔离 BitBake 已执行停止，读者构建和书稿保留。OPC 只追加本署名回执，随原有本地差异留在工作树。

### 整理 tiger 平台的文件名与函数名（2026-12-07）

- 按用户要求移除板级函数的 `tiger_` 前缀，FIP 初始化命名为 `fip_io_setup()`。`common/plat.c` 中的控制台初始化和停驻分别为 `plat_console_init()`、`plat_park()`。BL1 汇编入口文件为 `bl1_fip_read_abort.S`，头文件整理为 `plat_def.h`、`plat_private.h`，`platform_def.h` 为 TF-A 通用代码提供固定的包含入口。常用源码提交为 `83a4324aa534f636abaa6afc50bb3aff6ffaedb5`，配套工程提交为 `e8c0c2eacacfec4feb554abe6f230cd07486cd18`。
- 已核对正式补丁应用所得源码树与常用源码逐文件一致。三个阶段各有一个已定义的 `plat_console_init` 符号。两种正向启动均在 BL31 的 `0x40402328` 停驻，四种异常 FIP 均在 BL1 的 `0x2d38` 停驻。原始记录位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-platform-files.CKfev8/`，第 6 章已同步文件、函数和启动示例。

### 统一 BL1 读异常文件与函数名（2026-12-07）

- 按用户要求将汇编文件和对应的 C 函数分别改为 `bl1_read_abort.S` 和 `bl1_read_abort()`。源码提交为 `91a85a0a2878d05b9ba2cf5c46c6ae150e016625`，配套提交为 `b453238e65b37342f7b2c994207e773e2baff419`。已同步 BL1、BL31 两份补丁和第 6 章。
- BitBake 补丁应用、编译和部署均通过，应用所得源码树与常用检出相同。BL1 ELF 提供 `bl1_read_abort` 的全局定义，QEMU 两种正向启动和四种异常 FIP 用例均通过。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-bl1-read-abort.VZQ6WD/`。

### 统一 FIP 阶段标签变量名（2026-12-08）

- 将 `tiger_load_stage` 改为 `load_stage`，同步公共平台、BL1、BL2 三份补丁及第 6 章。BitBake 构建和六项 QEMU 用例通过，串口仍分别打印 BL1、BL2 的 FIP 日志标签。源码和配套提交分别为 `1df4ec656e52ab6e08196f2394eb80bbdad34520`、`1fc5e518b1a237103899195ee0769dbcb2dced70`。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-load-stage.o9gL0M/`。

### 拆分系统计数器和 PL011 时钟宏（2026-12-08）

- `plat_def.h` 的 `SYSTEM_COUNTER_CLK_HZ` 用于 `plat_get_syscnt_freq2()`，`PL011_CLK_HZ` 用于启动串口注册和异常串口初始化，两者按现有 QEMU 模型取 24 MHz。源码提交为 `0b884bc1b22695387a7266538aad4ac03adb37de`，配套提交为 `516f5427b4f9206053f5e77f8d9456294e1fa786`。
- 公共平台补丁已同步，实际 BitBake 应用所得源码树与常用检出逐文件一致。构建和六项 QEMU 启动用例均通过。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-split-clock-macros.6o9w1G/`。

### 统一 UART 时钟宏名称（2026-12-08）

- 按用户要求将 `PL011_CLK_HZ` 改为 `UART_CLK_HZ`，同步启动串口和异常串口的两处引用及公共平台补丁。源码提交为 `b5a764a07c38e931ff28c8734acf7f1a5c724e55`，配套工程为 `0f7b973f39c0b97129bfc175af382e7acf34e082`。
- BitBake 补丁应用和构建通过。部署的 BL1、BL2、BL31 和 FIP 与最近六项 QEMU 启动验证所用产物逐字节一致。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-uart-clock-name.56WA7e/`。

### 统一 BL31 交接范围检查的命名（2026-12-08）

- 将 `bl2_contains()` 改名为 `bl31_handoff_in_bl2_ram()`，同步三处调用、BL31 补丁和第 6.3.5 节。源码提交为 `e32caff5f56d9e74c86b9fbaaecb6033bbe7fd62`，配套工程为 `da55a183181c37dbe65df27c5ec3b1b1e8a93014`。
- 四份补丁按序应用后与常用源码逐文件相同。BitBake 构建通过，BL1、BL2、BL31 和 FIP 与最近 QEMU 启动验证所用产物逐字节一致。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-bl31-handoff-name.JNMjC2/`。

### 合并 tiger 公共启动代码（2026-12-08）

- 将 `boot_helpers.S` 改为 `boot.S`，把 `boot_mmap.c` 的映射函数移入 `plat.c`，统一命名为 `plat_map_boot_regions()`。检查 BL1 和 BL2 ELF 的映射函数定义并复验了六项 QEMU 用例。源码和配套提交分别为 `48c93423de0b9aba9569905cf88c2750e2ccfedc`、`fef24d2618bf04388724c2618d56312af54c3366`。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-merge-boot-platform.tbgojx/`。

### 统一板级 FIP 命名和加载列表（2026-12-08）

- 板级 FIP 源码和头文件分别改为 `io_fip.c`、`io_fip.h`，函数改为 `io_fip_setup()`、`io_fip_span()`。用 TF-A 的静态库规则将上游同名驱动独立编成 `libio_fip.a`，已核对 BL1 和 BL2 各自同时链接了两个实现。BitBake 构建和六项 QEMU 用例通过。源码和配套提交分别为 `a01a63d4b1602cc49e4ce9450143ee5990aba7e2`、`e466cf0e0f8264a2a53dc1b94dddcf5d1f6f5a33`。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-platform-io-fip.ioRHAv/`。
- 将 `TIGER_LOAD_SOURCES` 改为 `LOAD_SOURCES`，同步 BL1 和 BL2 两处引用。源码提交为 `45508d432c829febedaab1b476e53e63860b2ef9`，配套工程为 `170787a168ea98fe37dc25db9d8e368c5ec11107`。BitBake 复验通过，部署的四份固件与上述 QEMU 验证所用产物逐字节一致。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-load-sources-name.rDb9P6/`。当前第 6 章的目录树、构建清单和实测停驻地址已同步。

### 统一平台汇编文件名（2026-12-08）

- 按用户确认将 `common/boot.S` 改为 `common/plat.S`。TF-A 将 `plat.c` 独立编入 `libplat_c.a`，汇编对象继续由各阶段生成。TF-A 公共 FIP 接口继续使用 `register_io_dev_fip()` 和 `fip_dev_get_plat_toc_flag()`。源码提交为 `15bc573dfffbf2072546f47fc04bc6dce5d2ec8a`，配套工程为 `a9c631805c352222b16869019459c61f00b8ffc8`。
- BitBake 补丁应用和构建通过，已分别核对归档和汇编对象。两种正向和四种异常 FIP 用例均通过，已同步第 6 章的目录树、构建示例和停驻地址。日志位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-plat-assembly-name.CNm6UY/`。

### 调整第 6 章补丁解读顺序和函数节选（2026-12-09）

- 按用户通读意见，§6.3 先介绍 QEMU 只读 FIP 补丁，§6.4 再介绍 TF-A 平台补丁。§6.2.3 的补丁概览及 A-002 §5.4 采用相同顺序。
- TF-A 的四处 C 代码节选补上原函数签名和函数体边界，用 `/* ... */` 标示省略处。已核对 §6.3～§6.4 的标题、章内引用和代码块。本地通读稿 SHA-256 为 `71745b4bedc42bcd8f2481b2a9229f3aab752c3161205cd5f8fd7422688c5493`。

### 补充 §6.4.3 的 FIP 文件布局（2026-12-09）

- 按用户要求加入目录头、两条镜像目录项、目录结束项和两段镜像的实测偏移，在 `toc_end` 的代码节选后解释三条目录项及 `0x88` 的最小数据偏移。本地通读稿 SHA-256 为 `66ecd7c1c99094d98072671ea568b52c58fec7e4da554f55f443f89cd3f442f0`。

### 独立讲解 FIP 布局与生成过程（2026-12-09）

- 按用户意见将 FIP 布局表和打包过程独立到 §6.4.3。补充 Makefile、主机打包工具、QEMU 只读映射和 TF-A 镜像装载的具体作用。BL1、BL2、BL31 的解读顺延至 §6.4.4～§6.4.6，§6.4.4 保留 `toc_end` 的三条目录项说明。本地通读稿 SHA-256 为 `40cdc04db96b542c5c814cd48ea19cd234b2fa967cc591ee6f4916f22dacf278`。

### 统一 FIP 镜像计数并梳理 BL1 交接（2026-12-10）

- `FIP_IMAGE_COUNT` 同时用于镜像目录项循环、目录大小及结束项索引。TF-A 源码提交为 `7764393687c60ef486af3b53dd4a370e77f66076`，配套工程提交为 `88d71cb960d9f4a5bf2605028c188087b3f7ee28`。四份补丁顺序重放、BitBake 应用和构建通过，BL1、BL2、BL31 及 FIP 摘要与上一轮启动验证一致。日志见 `tiger:/home/oops/workspace/build-t019-integrated/t019-fip-image-count.3NQ15f/`。
- §6.4.4 分为 BL1 装载 BL2 和 BL1 切换到 BL2 执行两部分，按源码核对了 FIP 计数节选、入口参数和 EL3 退出路径。本地通读稿 SHA-256 为 `244361805f8f31d239ce208562e5145af64072d3eaf6e5549b9e5b4af2529b81`。

### 梳理 §6.4.5 的 BL31 装载与交接（2026-12-10）

- 按 §6.4.4 的体例整理 BL2 装载 BL31 和 SMC 交接，补入 `bl2_main()` 代码节选及调用层级图。已核对镜像装载、入口参数、EL3 异常处理及 `ERET` 路径。本地通读稿 SHA-256 为 `55c0cd866775284e49cd1d40a058bdd881b1c4e85eb849e69b888217d52ddb87`。

- 按后续通读意见，将 §6.4.5 的代码节选换成补丁里的 `bl2_images`，调用图列板级装载及交接接口。SMC 和 `ERET` 在图末作为控制权转移标注。本地通读稿 SHA-256 为 `5349626442278d92870381f3954788f979762bf865d0963db10aebb987294838`。

### 按当前配套补丁更新 §6.5（2026-12-10）

- 按工程 `88d71cb` 核对 TF-A 2.10.4 与 QEMU 8.2.7 的追加文件、有效补丁顺序、源码提交和源码目录。§6.5.2 补充两份配方的 `do_patch` 和应用后源码核对。隔离构建目录的任务返回成功，并从实际源码树核对了 `FIP_IMAGE_COUNT` 和 `tiger_load_fip()` 检查的输出。本地通读稿 SHA-256 为 `69151565fb089bcf01d606505d08cc34036a152f187933e72fb8749d9672535d`。

### 精简补丁核对并整理构建启动步骤（2026-12-10）

- §6.5.2 收到 `SRC_URI` 查询说明为止，删除后续内容及前文中指向源码目录查询的旧引用。§6.6 按构建、核对 FIP 与启动、核对装载结果组织。已核对工程 `88d71cb` 的 QEMU 版本、部署文件和 FIP 条目，串口示例沿用字节一致的启动记录。本地通读稿 SHA-256 为 `19b4388b2485dd0db7c4edc4e427a509ef38f2a9bae0c37cadf2bb4c4efd10c9`。

### 精简第 6 章启动与小结（2026-12-11）

- §6.6.1 说明 FIP 封装 BL2 和 BL31。删除 §6.6.3，§6.7 按配方接入、启动介质和 BL31 停驻整理。本地通读稿 SHA-256 为 `305144b3e1480d5f958c678ea0fd193636c6f8f88d3b4fe3477cc3f87ee201ee`。

### 第 6 章补充 runqemu 启动（2026-12-11）

- §6.6.2 改用独立的 TF-A 启动配置和 `runqemu`，读者路径为 `/home/oops/workspace/build`。使用工程 `88d71cb` 的既有固件及 QEMU 8.2.7，在 tiger 的独立构建目录复验了配置、BL1 → BL2 → BL31 串口输出和 `Ctrl+A` 后按 `x` 退出。完整日志在 `tiger:/home/oops/workspace/build-t019-integrated/t019-runqemu.7MuuDJ/runqemu.log`。本地通读稿 SHA-256 为 `5fe289f00dcf7065cb5bc2b5b328bb9f0db46788ae07fe2998de06f1272a1265`。

### 第 6 章自动生成 TF-A 启动配置（2026-12-11）

- 按用户要求，在 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-019-chapter6-tfa@88d71cb960d9f4a5bf2605028c188087b3f7ee28` 工作区新增 `recipes-core/images/tfa-image.bb`，配方 Git blob 为 `74b1c068533057d6ca741fb0842161d01a06ef7b`。与 `minboot-image` 一样按配方名和机型名部署配置，产物为 `tfa-image-tiger-aarch64.qemuboot.conf`。
- 在 tiger 的既有隔离构建目录完成 `bitbake tfa-image` 与 `bitbake fiptool-native`，生成的配置通过 `runqemu` 启动到 BL31，`Ctrl+A` 后按 `x` 正常退出。构建和串口日志分别位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-auto-qemuboot.qsp5R6/bitbake-tfa-image.log` 和同目录的 `runqemu-tfa-image.log`。§6.1.3、§6.6.1 和 §6.6.2 已同步。本地通读稿 SHA-256 为 `845ddc5eb4d4ad04629f317ecbdc5db047f57b7205aacc6bfdf9ed5e11075b84`。

### 用户完成第 6 章书稿审校（2026-12-11）

- 用户在会话中告知“第6章我审校完成了”。受评稿为 `D:/book-yocto` 的 `feature/t-019-chapter6-tfa` 工作树中的 `yocto/task07-6-集成TF-A：让芯片_上电_.md`，其基准提交为 `92b03deea4a780d38995c528d42592ccf41f8d55`。正文 SHA-256 为 `845ddc5eb4d4ad04629f317ecbdc5db047f57b7205aacc6bfdf9ed5e11075b84`，Git blob 摘要为 `b39b931fab601eb57e584444562a70ecd57fe6d2`。
- 发行阶段需固定包含 `tfa-image.bb` 的配套工程版本，并核对 `chapter6` 取件及读者环境中的构建和启动步骤。

### 提交第 6 章的 meta-tiger 配套配方（2026-12-11）

- 按用户要求，在 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-019-chapter6-tfa` 分支生成本地提交 `d2a32cc5acca17a8749653ac52b4271381600071`。提交新增 `recipes-core/images/tfa-image.bb`，文件 Git blob 为 `74b1c068533057d6ca741fb0842161d01a06ef7b`，与通过 BitBake 构建和 runqemu 启动的版本一致。提交后工作树干净。

### 按功能整理并合入 meta-tiger 本地主线（2026-12-11）

- 按用户指示，以 `cdf0add3bac20883ec4dd30495b5ab3db8c1f45a` 为合入前基线，在 `feature/t-019-chapter6-release` 整理三条单行功能提交。`51cb01c` 为 QEMU 只读 FIP，`e2b4b7c` 为 TF-A 启动集成，`75875ec` 为 `tfa-image` 启动配方。最终文件树与开发提交 `d2a32cc5acca17a8749653ac52b4271381600071` 完全一致。
- 用隔离工作树执行 TF-A 和 QEMU 补丁任务，构建 `tfa-image` 和 `fiptool-native`，以生成的配置运行 `runqemu`，串口依次到达 BL1、BL2、BL31，退出状态为 0。记录位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-meta-tiger-release.ejlmbU/`。
- 本地 `main` 快进到 `75875ec9c4c9cbfc49f56f5e831e543aa27a479f`，附注标签 `chapter6` 指向同一提交，标签对象为 `88f9c0a552ae2a1000cdc1a3b8bfbd9805a612d5`。已核对标签解引用、单行提交消息和工作树状态。

### 推送 meta-tiger 主线和 chapter6 标签（2026-12-11）

- 按用户要求原子推送 `main` 和 `chapter6` 至 GitHub。已查到远端主线和标签解引用均为 `75875ec9c4c9cbfc49f56f5e831e543aa27a479f`，标签对象为 `88f9c0a552ae2a1000cdc1a3b8bfbd9805a612d5`。推送核验后用 `git branch -d` 删除本地整理分支 `feature/t-019-chapter6-release`。
- 推送和远端引用证据位于 `tiger:/home/oops/workspace/build-t019-integrated/t019-meta-tiger-release.ejlmbU/` 下的 `github-push.log` 和 `github-after-push.txt`。

### 将第 6 章审校稿整理并合入书稿本地主线（2026-12-11）

- 根据用户确认，保留 `7eee722..92b03de` 的第 6 章索引更新，将该范围内的正文和已审校稿整理到一条提交。提交只包含 `yocto/index.md` 和第 6 章正文，消息为单行 `docs(T-019): finalize chapter 6 TF-A integration`。
- 本地 `book-yocto/main` 从 `7eee7220c20b23a2c4cb9785051d6681a7a9ef1a` 快进到 `1e9d98d4617f049470cc5fb6b22659588639f822`。正文 Git blob `b39b931fab601eb57e584444562a70ecd57fe6d2` 与审校记录一致。已核对文件范围、单行消息和九个 Bash 代码块的语法。

## T-020：第 7 章《集成 U-Boot》配套工程、实测与审校

- 负责人：project-manager，负责组织开发、实测与审校并汇总结果。专业分工见下文，writer 根据配套工程实测统一修订，用户负责最终通读确认。
- 状态：in_review。原第 7 章经 [D-025](DECISIONS.md#d-025第-7-章用户审校确认) 确认。按 [D-029](DECISIONS.md#d-029第-7-章提前采用统一的内存描述) 更新 U-Boot 内存描述，独立构建与启动实测通过，修订稿待用户继续通读及专业复核、发行核验。
- 授权来源与日期：2026-12-12，用户先要求“先安排各个成员开始审校第7章的内容吧”，随后明确“把第7章的代码啥的，也需要要开发测试下”。
- 变更类型：feature（从首轮静态审校扩展到配套工程、实测与正文修订）。
- OPC 开发分支：`feature/book-yocto/t-020-chapter7-review` → `project/book-yocto`。
- OPC 合入前目标提交：2026-12-16 核对本地与远程 `project/book-yocto` 均为 `0cb0e18227140226b6dde653837e3a3dc756785b`。
- 成果物仓库与开发分支：配套工程为 `tiger:/home/oops/workspace/meta-tiger`，从 `main@75875ec9c4c9cbfc49f56f5e831e543aa27a479f` 建立 `feature/t-020-chapter7-review`，目标 `main`。书稿 `D:/book-yocto` 已于 2026-12-13 核对本地与远端 `main@1e9d98d4617f049470cc5fb6b22659588639f822` 并从该提交建立同名分支，目标 `main`。
- 成果物仓库合入后的最终提交：第 7 章修订稿 `049c1f52fcd61f904fcf45cd7741040e43cdd9aa` 和配套工程 `30093396272818c2ecf3a670db68ee2973296b15` 均已进入各自的 `main`。当前 `chapter7` 指向该工程提交，见 [D-031](DECISIONS.md#d-031第-7-章与第-8-章配套标签与版本基线)。
- 目标与范围：按 [D-023](DECISIONS.md#d-023第-7-章由-tf-a-加载并启动-u-boot) 承接 `chapter6` 和 `tiger-aarch64`，开发并验证 U-Boot 板级适配、Yocto 集成、BL2 加载 BL33 和 BL31 实际移交 U-Boot。此前独立启动只保留历史记录。
- 输入与依赖：[第 6 章书稿及配套工程](artifacts/README.md#第-6-章书稿与配套工程)，配套基线为 `meta-tiger/main@75875ec9c4c9cbfc49f56f5e831e543aa27a479f`（`chapter6`）。依据 [D-007、D-010、D-011、D-013、D-017、D-018、D-022](DECISIONS.md)、[A-002 第 5 节](artifacts/A-002-book-polishing-plan.md#5-逐章叙事建议从配套工程出发)、[A-004 v0.5](artifacts/A-004-体例约定草案.md) 和 [A-005 v0.2](artifacts/A-005-tiger-platform-design.md)。A-005 的后续启动设计候选按其原状态引用。
- 优先级：未设定。
- 完成条件与确认方式：收齐首轮评审意见，锁定实际采用的源码与启动路径。以固定 `meta-tiger` 提交交付追加文件、板级补丁及所需配置，解除 `devtool` 源码覆盖后重新构建，记录产物、真正执行的 QEMU 命令和串口结果，复核第 6 章启动回归。writer 依据实际配套版本和证据统一修订，再行专业复核和用户通读确认。
- 进展：writer、architect、qemu-engineer、yocto-engineer、reviewer 均已提交旧稿意见，结论均为 `revise`。工程已按 D-023 切换到三镜像 FIP，writer 依据实测修订，当前版本见[成果索引](artifacts/README.md#第-7-章书稿与配套工程)。
- 旧版验证证据：正文 blob `603a9e244f486acb12bd24eb2fb57cf6bde7948b`。[平台改名与启动复验](artifacts/work-records/t020-chapter7-arch-tiger-raw-20261215.tar.gz) 补充原 [BL33 归档](artifacts/work-records/t020-chapter7-bl33-raw-20261213.tar.gz)。独立启动版本 `437d95c` 的 [runqemu 归档](artifacts/work-records/t020-chapter7-runqemu-raw-20261213.tar.gz) 以及此前的 [QEMU](artifacts/work-records/t020-chapter7-qemu-raw-20261212.tar.gz) 与 [Yocto](artifacts/work-records/t020-chapter7-yocto-raw-20261213.tar.gz) 归档仅作历史记录。
- 合并与清理状态：2026-12-27 已核对远程书稿和配套标签。修订版的独立实测快照与标签间的差异见[合入与标签核对](#第-7-章与第-8-章合入与标签核对2026-12-27)。独立取件和空缓存首建留待发行核验。
- 2026-12-16 历史版本：原书稿 `827a8de6287e1c34999200dc94d4853b69a2844f`、原工程 `f8c33620276366db018e0e69cc383b613e10bb25`。当时虎机本地 `chapter7` 标签对象为 `8e62c8f3b7c35c7a19b40260871784b34e615489`，远程未查到该标签。
- 旧版合入验证：工程按 U-Boot 板级支持和 TF-A 加载 BL33 整理为 `dd133fe`、`f8c3362`。第 7 章工程文件树与审校时一致。合入后用标准 `runqemu` 复验，BL2 将 BL33 装至 `0x48000000`，BL31 完成交接，串口四条命令执行正常。
- 阻塞与下一位行动人：项目经理跟踪当前版本的专业复核与发行核验。后续章节涉及的旧回指按相应章节修订安排处理。
- 更新日期：2026-12-27。

### 第 7 章同步 U-Boot 预留内存（2026-12-26）

- project-manager，2026-12-26。按 [D-029](DECISIONS.md#d-029第-7-章提前采用统一的内存描述) 调整第 7、8 章衔接，属 T-021 的上游修订。使用已核对的 OPC `feature/book-yocto/t-021-chapter8-review` 与成果物 `feature/t-021-chapter8-review` 工作树，分支和版本见 T-021、D-028。输入书稿分别为 `603a9e244f486acb12bd24eb2fb57cf6bde7948b`、`018dfe08589bcfc1f3fffa13a543ff06ff59af2b`。
- PM 已核实虎机本地 `chapter7@f8c3362` 只有前两份 U-Boot 补丁。修订版工程以该阶段加当前 U-Boot 追加文件与第三份补丁为准，和当前工作树的 U-Boot 一致。原标签与 D-025 仅对应旧版。保留用户工作树，不切换、覆盖或重打标签。
- yocto-engineer 在虎机构建区准备保留可复查的第 7 章独立工程快照，不带第 8 章内核及 QEMU 新增内容。核对配方、补丁、正式构建和标准 runqemu 启动，验证新 BL33、控制树、可用内存、重定位和串口命令，以及书稿引用的装载与交接证据。实验记录在虎机原地保存，保护 D-028 工作区及产物。
- 实测核对通过后，writer 同步两章。第 7 章从配套文件、U-Boot 配置、内存描述、板级初始化到串口观察均匹配新代码。第 8 章精简重复内容，更新相对第 7 章的增量与交接说明。保留已有通读修订。修订完成后交用户继续通读，本次不启动下一轮评审。

#### 第 7 章独立配套工程复验

- project-manager，2026-12-26，已核对 yocto-engineer 的独立构建与标准 runqemu 复验记录，通过后交 writer。实验根目录 `tiger:/home/oops/workspace/build/t020-d029-1226/`。修订版配套工程为其中的 `meta-tiger/`，`candidate.tar` 的 SHA-256 为 `5a6e795b51b1fc90ba94f63bb8df3fbf9a6b4e5e404d4f1e440e397a4a72a1b1`。相对第 6 章新增五个文件、修改一个文件；到第 8 章再新增四个、修改两个，U-Boot 不再变化。三份板级补丁中最后一份与 D-028 相同。
- 工程沿用 Poky `77d1feb`、meta-arm `0a4b911`，独立配置、离线缓存，未登记 devtool 或 EXTERNALSRC。第一次构建缺少 uninative 缓存而中止，第二次在隔离目录使用已核对的宿主加载器。BitBake 2.8.1 的 1504 项任务全部成功，1442 项无需重跑。QEMU 8.2.7 只含第 7 章需要的两份 tiger 补丁。U-Boot 2024.01、TF-A 2.10.4 均实际编译，BL1、BL2、BL31、BL33、FIP 和第 8 章逐字节一致。首次公网下载、公开版本未验。
- 核验证据在 `records/`。原稿四条命令见 `lesson.txt`，含控制树的串口见 `normal.txt`。另见 `REPLAY.txt`、`final/build.log`、`trace.gdb.log`、`bytes.log`、`mmu.log`。BL33 180120 字节（`0x2bf98`），装载前同等范围全零，装载后与部署文件一致；FIP 230074 字节，控制树 656 字节，地址 `0x7fb9db40`，分配空间 `0x2a0`。U-Boot 的 1008 MiB 从 `0x41000000` 开始，页表未映射低端预留区。提示符命令及默认启动结果符合预期。三次启动退出正常，原工程、Git 和第 8 章部署保持不变。

#### 第 7、8 章衔接修订

- project-manager，2026-12-26。复验通过后，writer 以本轮两个输入稿为基础完成第 7 章工作树 blob `dbf833cb4ed8811f6ad0f429fb98c205b903dbc1` 和第 8 章 `c9fc8d3c9d421b9d6cf0dfd333e9cefc8830bea6`。第 7 章 §7.1.2 以追加文件中的第三份补丁识别修订版，§7.3 讲解控制树、预留区、实际可用范围计算与内存回写，§7.4 和 §7.5 更新 BL33、控制树大小和重定位示例。第 8 章从修订后的第 7 章接续，沿用 U-Boot 和 TF-A，说明 Linux 侧的预留和交接。
- PM 核对两版书稿和工程差异、关键数字与交叉引用，保留先前的 GIC 说明和 §8.3.6 删节。尚未提交或发布，两章当前稿均待通读。实际采用的原标签加两处增量及快照见上，下一轮审校另行安排。

### 第 7 章 §7.5 和 §7.6 通读修订（2026-12-16）

- writer 按用户意见将 `6327c29` 修订为 `603a9e2`。§7.5.3 直接引出示例输出，§7.5.4 删除缓存说明及控制设备树拼接检查，§7.5.6 同步修改 `fdt_size` 的说明，保留退出操作和终止消息，删除退出码核对及缓存排障。§7.6 以三个自然段串起打包、装载、交接与重定位，由默认启动命令引出第 8 章。
- PM 核对了全章差异及第 8 章开头。原构建及启动记录仍适用，本轮仅修订正文。

### 第 7 章 §7.5 通读修订（2026-12-15）

- 按用户意见，writer 将 `ca472e2` 更新为 `6327c29`。§7.5.1 沿用第 6 章已启动 TF-A 的环境，去掉重复的 QEMU 核对和本机临时配置。§7.5.2 分别列出 U-Boot 和 TF-A 的查询命令、示例与解读。§7.5.3～7.5.4 从构建日志追到 FIP 里的 BL33，补入 `wc -c` 核对镜像长度。§7.5.5 保留第 8 章引用的标准启动命令，串口出现 `=>` 后的四条命令与退出步骤集中在 §7.5.6。
- 本轮仅调书稿。writer 核对 Bash 语法和示例输出，PM 对照 [BL33 原始记录](artifacts/work-records/t020-chapter7-bl33-raw-20261213.tar.gz) 的 `artifacts.log` 核实部署镜像 180584 字节及 BL33 长度 `0x2C168`。普通构建示例沿用 `reader` 的 1515/1489 记录。本轮未重新构建或启动，§7.5 之外的书稿未变。

### 第 7 章 §7.2.2 通读意见（2026-12-15）

- 用户要求给 `oe_runmake -C ${S} O=${B} ${UBOOT_MACHINE}` 补上所在函数并省略冗余代码。PM 已核对 Poky `77d1feb` 的 `u-boot-configure.inc`。由 writer 基于工作树稿 `335be33` 局部补入 `uboot_configure ()` 和 `UBOOT_MACHINE` 判断，保留原配方和工程。

- writer 已保存书稿 `e43e56d`。PM 逐行核对函数名、条件、两条 `oe_runmake` 和省略位置，§7.2.2 以外未改。

### 第 7 章 U-Boot 持久源码同步（2026-12-15）

- 用户要求把 U-Boot 代码也放到 source 里。沿用与 QEMU、TF-A 同级的 `tiger:/home/oops/workspace/sources/u-boot`。PM 已确认当前 `devtool@9b3865d1ef1efe1b993537d6178126bae32a58f7` 工作树干净，已有首份补丁，缺少 `0002-arm-tiger-reserve-tfa-memory.patch`。由 yocto-engineer 在该持久源码目录补齐第二份补丁，与第 7 章构建树逐文件核对。不改配方、构建配置、工程分支或其他持久源码。

- yocto-engineer 已应用第二份补丁（SHA-256 `8d82bf8280a66b390c1b725940f0231daea313b60caba0694fbe0c420b5e271f`）。PM 复查 `git diff --check`、补丁反向适用性及 9 个板级文件与 `/home/oops/workspace/build/tmp/work/tiger_aarch64-poky-linux/u-boot/2024.01/git` 的字节比对，均通过。`devtool` 保持原 HEAD，4 个文件未暂存，未重编。用户询问 `ARCH_TIGER` 命名，当前仅讨论，未改 `TARGET_TIGER`。

### 第 7 章 U-Boot 平台配置命名（2026-12-15）

- 用户在讨论 `TARGET_TIGER` 与 `ARCH_TIGER` 后明确“我建议还是改成ARCH开头的吧，后面可能会增加板子”。采用 `ARCH_TIGER` 作为平台入口，当前继续使用一块板的目录、默认配置和设备树。
- PM 已核对同轮修改。yocto-engineer 在虎机 `/home/oops/workspace/sources/u-boot` 和 `/home/oops/workspace/meta-tiger` 工作树同步配置定义、板级条件、DTB 选择和 defconfig，检查补丁可重放、BitBake 实际配置及第 7、8 章启动。保留已有 TF-A 内存预留改动及 T-021 独立内核配方，沿用当前分支，不提交或推送。
- writer 将 `e43e56d` 更新为 `ca472e2`。§7.1.1 只保留三条命令，避免切回未含本次修改的 `0263eb2`。§7.3.1～7.3.2 同步平台符号及菜单。按用户意见删去 §7.3.3 的两段问答，直接从设备树转入 MMU 区域表。
- PM 核对九个 U-Boot 文件、生成配置、串口日志及书稿差异。保留板名 `tiger`，由 `UBOOT_MACHINE:tiger-aarch64 = "tiger_defconfig"` 关联 Yocto 机型和板级配置。目前只支持一块板。第 8 章正文和内核输入未变。

#### yocto-engineer 的 ARCH_TIGER 实测（2026-12-15）

- **工程与补丁**　第 7、8 章输入稿 `e43e56d`、`0b7744a`。虎机 `/home/oops/workspace/sources/u-boot` 保持 `devtool@9b3865d`，`meta-tiger` 保持 `feature/t-020-chapter7-review@0263eb2`，以下改动均未暂存。第一份补丁改四处平台引用和菜单。第二份只更新 defconfig 的 `index ef8ecfb..047613c`，原 TF-A 内存调整保留。文件名、追加文件及应用顺序不变。从 `0ba36693` 对涉及的路径逐份检查和重放，最终九个文件与持久源码和正式构建源码逐字节一致。
- **供 writer 同步**　`arch/arm/Kconfig:1052` 为 `config ARCH_TIGER`，菜单 `bool "tiger QEMU platform"`。`board/emulation/tiger/Kconfig:1` 为 `if ARCH_TIGER`，`arch/arm/dts/Makefile:1503` 为 `dtb-$(CONFIG_ARCH_TIGER) += tiger.dtb`，`configs/tiger_defconfig:2` 为 `CONFIG_ARCH_TIGER=y`。正式 `.config` 只变这一项，原符号从源码、配套补丁和生成配置中消失。仍为 `CONFIG_ARM64=y`、`CONFIG_SYS_BOARD="tiger"`、`CONFIG_DEFAULT_DEVICE_TREE="tiger"`，入口和初始栈均为 `0x48000000`，未新增板级选项。
- **正式构建**　原 `/home/oops/workspace/build` 中执行 `bitbake -R /home/oops/workspace/build/t020-arch-tiger-1215/chapter7-qemu.conf tfa-image`，仅屏蔽旧 QEMU 追加。首轮 1515 项全部成功、1502 项无需重跑，U-Boot 实际打补丁和编译，TF-A 部署命中缓存。连接刷新时首轮退出码未落盘，同命令复验全部无需重跑，退出 0。`u-boot-nodtb.bin`（180072 字节）后接 `tiger.dtb`（与 `u-boot.dtb` 相同，512 字节），与部署件和 FIP 中 BL33 相同。U-Boot、BL1、FIP、启动配置和 helper 摘要不变。
- **同次串口**　标准 `runqemu` 使用第 7 章 `tfa-image` 配置，另按第 8 章预装已有 Image 和 Linux DTB。BL1 → BL2 → BL31 → U-Boot 2024.01，`bdinfo` 显示起点 `0x41000000`、大小 `0x3f000000`、重定位 `0x7ffbd000`。`run bootcmd` 输出 `No boot media configured` 后回到提示符。`booti 42000000 - 46000000` 进入 Linux 6.6.0，`bootconsole [pl11] enabled` 后仍在 `Unable to initialise architected timer.` 处 panic。Ctrl+A、x 宿主退出 0。未重建内核，T-021 四个文件、内核产物及原配置未变。
- **证据**　[本次独立归档](artifacts/work-records/t020-chapter7-arch-tiger-raw-20261215.tar.gz) SHA-256 `8e13310105011fc472b85904c9d7d80c6ac477c2a92d3ad1ce60d3023fd53444`，对应 `tiger:/home/oops/workspace/build/t020-arch-tiger-1215/log/`。补丁与镜像摘要见 `source-final.sha256`、`bin-after.sha256`，命令与串口见 `build.cmd`、`boot.cmd`、`boot.uboot.cmd` 和 `boot.serial.log`。

### 第 7 章承接第 6 章的 BL33 交接（2026-12-13）

- 用户确认范围见 D-023。项目经理已核对书稿分支在途 blob `87131c7d0515efb1c388a94049a1b64d9777a5ab`、配套工程干净的 `437d95c` 及 `chapter6` 基线。以下安排更新原独立验证范围，保留首轮记录。
- yocto-engineer 依照 architect 在本任务“后续 BL33 交接与确认范围”中的技术输入，在现有工程开发分支集成。延续 BL1、只读 FIP、标准 `runqemu` 与第 6 章 `tfa-image`。移除本章临时 ROM 跳转和独立预装入口，处理 TF-A 配方、目录校验、镜像装载与参数传递、BL31 运行时及非安全入口。核对常驻区与初始栈、设备树、重定位地址。保留现有辅助源码及用户改动。
- 实测条件为正常构建后的三镜像 FIP、BL33 字节与部署的 U-Boot 一致、同一次启动从 BL1 进入 BL2、BL31 并在非安全状态进入 U-Boot，串口命令和退出可核对。记录实际启动参数、地址和异常级、日志和反例，核对第 6 章原有路径。无需在阶段间复位。工程只在本地开发分支固化，保留发行基线。
- writer 依据新工程和日志修订本章，保留六节和标准 `runqemu`，说明 BL2 装载和 BL31 交接，校正原独立入口的叙述及示例。PM 核对测试与新稿一致性，跟踪后续复核和用户通读。
- 2026-12-13 用户补充通读意见。由 writer 基于 `e8e6c9c` 通改第 7 章，删除涉及 CPU 复位的对白、配置节选和操作提示，承接第 6 章 BL31 停驻处直接讲如何进入 U-Boot。保留真实的装载、交接过程和串口输出，配套工程不变。

- 2026-12-13 project-manager 已核对工程提交、上游基线、部署配置及归档摘要。部署 FIP 从 `0xC322` 开始的 180584 字节与 `u-boot.bin` 逐字节相同。对照同一次串口和另一次调试记录，确认 §7.4 的装入顺序、BL2 经 SMC 回到 BL1 和 BL31 从 EL3 进入非安全 EL2h 的过程。§7.5 的普通构建、FIP 目录和串口示例分别对应 `reader-build.log`、`artifacts.log` 与 `normal.serial.log`。复核书稿摘要、六节结构和 10 个 Bash 块语法通过。上述核对不替代各专业复核或用户确认。

### 第 7 章原统一修订安排（2026-12-13，启动路线已由 D-023 更新）

用户在项目经理会话确认“可以的，按你说的章节结构再修改下”。首轮受评版本的冻结结束。由 writer 在书稿开发分支原文件统一修订，首轮各方意见及证据保留原样。衔接第 6 章 BL31 早期停驻，聚焦在 tiger 上独立启动将来用作 BL33 的 U-Boot。

| 章节 | 本轮内容 |
|---|---|
| 7.1 准备本章工程 | 沿用第 6 章的层和构建目录，说明配套版本及五个新增文件。区分本地版本与公开取件。 |
| 7.2 配套工程改了什么 | 结合 Poky 上游配方与版本化追加文件，分别概述板级补丁、独立启动所需的 ROM 和脚本。 |
| 7.3 U-Boot 板级补丁 | 对照补丁各文件讲清目标选择、内存、串口、控制设备树和默认环境。 |
| 7.4 tiger 怎样启动 U-Boot | 用图和代码区分 QEMU 预装、CPU 复位、ROM 跳转与 U-Boot 重定位。 |
| 7.5 构建并启动 U-Boot | 核对实际配方和配置，构建、部署、启动，按串口输出检查版本、内存和默认命令。 |
| 7.6 本章小结 | 回收独立启动的观察结果，衔接第 8 章 Linux 内核。TF-A 移交 BL33 留到后续启动链。 |

按本任务中 R7-001～008 等意见记录修订范围与未覆盖项。其余章节的旧回指在相应修订轮处理。此次只调整第 7 章书稿及其协作记录，保留工程和发行基线。

- 2026-12-13 用户通读意见（project-manager 记录）。用户要求精简 §7.1.1。由 writer 在工作树稿 `52fcec26ac6663a0c860faf23270b343e1fa8920` 上仅保留用户所列的两条 `rev-parse HEAD` 和一条 `status --short`，用一句话交代第 7 章配套提交的切换前提。完整版本和差异核对留在本任务记录中。
- 2026-12-13 用户通读意见（project-manager 记录）。用户确认修改章首达哥的问句，并要求说清“最后一个问题”所指。由 writer 在书稿 `6e3ea3f` 上只改这两处对白，写清能看到 BL31 日志却看不到 U-Boot 启动信息的情形，以及先独立验证 U-Boot 串口收发的目的。
- 2026-12-13 用户通读意见（project-manager 记录）。用户要求重写章首对白后的三个问句。由 writer 在书稿 `215cfa9` 上按 §7.5.5 的串口输出顺序介绍板名、重定位地址和默认启动命令。
- 2026-12-13 用户进一步建议删去刚增加的段落。由 writer 删除书稿 `b01bf33` 章首的串口操作预告，保留 BL33 的说明和 §7.5.5 的完整示例。

### 第 7 章改用标准 runqemu（2026-12-13）

- 用户在项目经理会话明确要求使用 Yocto 标准 `runqemu` 启动 U-Boot，去掉对 `run-tiger-uboot` 的依赖。书稿已精简 §7.1.1，当前工作树 blob 为 `618d7b6e0572ef2f0178a03a1f77b948c69760aa`。原工程 `9e42d7b` 的脚本测试保留为历史证据。
- yocto-engineer 在已核对的 `tiger:/home/oops/workspace/meta-tiger` 本地 `feature/t-020-chapter7-review` 上接续。参考第 6 章配方，交付 `u-boot-image` 目标和对应的 `.qemuboot.conf`，替换本章专用启动脚本。保留 ROM 入口及通用装载器预装 DDR 的路径，检查镜像容量和依赖，保持第 6 章配置独立。
- 沿用 `/home/oops/workspace/build`，验证 BitBake 目标、部署文件、标准 `runqemu` 参数和串口交互、退出及第 6 章回归。记录本地工程版本、命令及原始证据。不合入、不发布。
- writer 根据新版实测结果同步章节目录树、配方讲解、构建与启动命令及示例。§7.1.1 保留三条查询和一句话，仅同步本地配套版本。PM 负责核对工程、书稿和证据的对应关系。

### 首轮审校安排（2026-12-12）

- 受评正文：`D:/book-yocto/yocto/task08-7-集成U-Boot：让板子_会启动_.md`，`book-yocto/main@1e9d98d4617f049470cc5fb6b22659588639f822`，Git blob `935b123cb07ba9e7846ff97f006d685fdde489f1`。
- 安排来源：用户指示先开展第 7 章审校，由 project-manager 依据成员 scope 安排。按表中顺序在既有成员会话中串行执行。首轮意见收齐前冻结受评文件。

| 顺序 | 成员 | 审校范围与应交结果 |
|---|---|---|
| 1 | `writer` | 作者自查。确认能读取冻结稿，检查章首与第 6 章的衔接、章节层级、术语、命令与示例输出体例，按 D-018 列出配套工程取件、文件讲解、构建和启动几部分的重组建议。 |
| 2 | `architect` | 核对 §7.1、§7.5、§7.8～§7.9。以第 6 章的 BL31 早期停驻和含 BL2、BL31 的 FIP 为起点，分别列出独立启动 U-Boot 与 TF-A 移交 BL33 所需的装载地址、入口、异常级和设备树条件。给出建议的本章终点、证据和待确认项。 |
| 3 | `qemu-engineer` | 核对 §7.5、§7.8。追查 `tiger` 的 `-bios` 装载、ROM 容量、复位入口、串口、RAM、单核与 PSCI 假设，说明现有模型可覆盖的范围，列出所需模型变更及后续验证项目。 |
| 4 | `yocto-engineer` | 核对 §7.2～§7.7 及 §7.8 的部署清单。盘点 Poky 上游配方与 `meta-tiger` 增量、源码版本/`SRCREV`、`UBOOT_MACHINE`、提供者选择、defconfig/DTS、环境与 `boot.scr` 接线。核实哪些版本和输出已有依据，列出待补的 BitBake、产物及启动证据。 |
| 5 | `reviewer` | 对同一稿件独立通读。核对读者入口、命令和预期输出、旧 fork 叙事、第 6 章回指，以及独立启动、BL33 接力和后续 Linux/NAND 的覆盖边界，标注阻塞级问题和待实测示例。 |

- 审校意见记在本小节，注明成员 ID、日期、版本、节号或行号、依据、影响、建议及未覆盖项，给出 `pass`、`revise` 或 `blocked`。作者单列自查。项目经理汇总后安排工程准备，writer 以真实配套工程及验证结果统一修订。

#### writer 的第 7 章作者自查（2026-12-12）

- 署名 `book-yocto / writer`，结论 **revise**。已按首轮安排通读冻结稿，核对第 6 章实际终点、配套基线及 A-002 §5、A-004 v0.5 和 D-010、D-011、D-013、D-017、D-018、D-022。OPC 起点 `feature/book-yocto/t-020-chapter7-review@4e5ec31392f67a2b4eb6c0d0a6ed2cab69747531`。实际书稿 `book-yocto/main@1e9d98d4617f049470cc5fb6b22659588639f822`，`D:/book-yocto/yocto/task08-7-集成U-Boot：让板子_会启动_.md` 的 Git blob `935b123cb07ba9e7846ff97f006d685fdde489f1`，文件 SHA-256 `b098940aeabba96d74e8f864e447c53e752ea0c1067b9a44d8344eb874156cb2`。工作树与固定稿一致。当前声明的本机配套检出 `D:/meta-tiger` 不存在，本轮对配套事实使用 T-019 发行记录和 `75875ec9c4c9cbfc49f56f5e831e543aa27a479f` 的公开固定文件，尚无 T-020 记录的第 7 章配套提交或运行证据。 [第 6 章书稿与配套工程](artifacts/README.md#第-6-章书稿与配套工程)

| 自查位置 | 问题、依据与影响 | 修订建议和需核验的证据 |
|---|---|---|
| 章首 L3～15、§7.1 L19～52、§7.8 L797、§7.9 L805、L837～839 | “等 BL33”“准备移交”“FIP 只有 BL31”与定稿 §6.6～6.7 冲突。当前由 `tfa-image` 生成启动配置，`runqemu` 给 QEMU 传 raw BL1 和独立只读 FIP。FIP 含 BL2、BL31，后者在运行时服务前主动停驻。第 6 章仅用所选上游 TF-A 配方及平台补丁，L13、L277 的“照抄配方/改源码入口”回指也过时。 | 章首从停驻标记和真实产物接到“准备后续可用作 BL33 的 U-Boot”。`TFA_UBOOT` 至多说明特定上游配方中的构建参数和部署依赖。若将来要声称 TF-A 移交 BL33，由 architect 核对 FIP 条目及平台校验、BL2 装载描述、BL31 运行时初始化、非安全入口状态与实际串口/调试证据。用单独入口启动 U-Boot 是本章候选验收，待专业复核与用户选定。 |
| §7.2～§7.4 L62～405、§7.7 L544～558 | 固定 Poky 输入 `77d1feb` 确有 OE-Core 的 `u-boot_2024.01.bb` 及其上游固定 `SRCREV`。草稿却要求读者边读边改目录、机型和 append，并用内网私有 fork、全零修订号及 2024.04 假设收尾。在该稿中无法取得可构建的 U-Boot。L343 将 `PV`、部署名与二进制自报版本写成同一来源。 | 采用 D-013/D-018 的已准备工程，以固定公开上游加 `meta-tiger` 版本化 append、平台 patch 和实际配置交付。读者先取件再解释差异。Yocto 工程师核对实际选择的上游版本、URI/分支/提交、`PE/PV/PR`、版本化匹配与机型作用范围，再分别回填真实部署名和固件 `version`。现有 `2024.04`、私有地址和占位提交均须以所选版实证替换。 [固定 OE-Core 主配方](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/recipes-bsp/u-boot/u-boot_2024.01.bb) · [固定的 u-boot-common.inc](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/recipes-bsp/u-boot/u-boot-common.inc) |
| §7.4.2 L288～339（沿接 C-W2） | 表中十项仍为按时间线预判，§7.7 L623 却把“全部保留”写成核验结论。L306～307 的 `&& … || …` 把 Git 无法解析对象等错误也归为“未合入”。`do_patch` 能否应用只证明本次补丁处理结果。 | 如所选版本涉及基线变化，按实际 `SRC_URI`、精确上游提交及修复内容逐项注明保留、移除或重做的依据，区分 Git 的祖先否定和查询错误。由 Yocto 工程师保存正式补丁顺序与 `do_patch` 结果，表格回填实际处置。 |
| §7.3 L165～263、§7.5 L407～417、§7.6 L421～492（沿接 C-W1） | 旧稿的 defconfig/DTS 路径和板级环境为示意。L262、L425、L488 将 `CONFIG_EXTRA_ENV_SETTINGS` 当成 defconfig 普通 Kconfig 项，U-Boot v2024.04 官方写法区分板级文本 `.env` 与旧式 C 宏 `CFG_EXTRA_ENV_SETTINGS`。运行时 `uEnv.txt` 的导入及 `boot.scr` 的查找依赖有效启动脚本和介质，稿中 `run distro_bootcmd` 也未给出真实查找、兜底依据。 | 保留 `UBOOT_MACHINE` 到 defconfig、构建产物到控制设备树、默认/持久化环境与脚本生成的教学关系。由工程成员核对目标 `.config`、真实 DTS/DTB 来源与交付形态（内嵌、拼接或单独输入）、板级环境来源，以及最终管道是否生成部署 `boot.scr` 和初始环境文本。以目标串口命令和干净环境核对当前值。NAND/UBI、A/B、内核加载只保留经决定的适用范围和待验证接口。 [U-Boot v2024.04 环境文档](https://docs.u-boot.org/en/v2024.04/usage/environment.html) |
| §7.4.4 L388～405、§7.7 L496～728（含 C-W10） | 在仓库搜到 edk2 或其他板卡配置，无法判断本机型有几个可用提供者。L560 的 `??=`“谁先设谁生效”与 BitBake 2.8 规则冲突，后一个弱默认会替换先前弱默认。L577 的 epoch 来自固定 OE-Core `u-boot-common.inc` 的 `PE = "1"`。L643～699 的机型全文也与 `chapter6` 固定文件冲突，基线为 `serial`、单核，TF-A 部署依赖由专用 `tfa-image.bb` 承接。L710～728 在 `virtual/kernel` 阻断的 dry-run 无从证明 U-Boot 已构建或其余依赖可满足。 | 用当前文件增量代替旧机型全文，区分层内候选、有效追加及 override、配方变量和目标依赖。由 Yocto 工程师对照 `show-layers`、`show-recipes`、`show-appends`、有效 `PE/PV/PR`、provider/defconfig 和受测目标任务图。读者先实际构建已发布的 U-Boot 目标，记录部署产物，再作对应启动。缺内核的整镜 dry-run 若保留，只作为已归档的诊断对照。 [固定机型文件](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/75875ec9c4c9cbfc49f56f5e831e543aa27a479f/conf/machine/tiger-aarch64.conf) · [固定的 tfa-image.bb](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/75875ec9c4c9cbfc49f56f5e831e543aa27a479f/recipes-core/images/tfa-image.bb) · [BitBake 2.8 弱默认值](https://docs.yoctoproject.org/bitbake/2.8/bitbake-user-manual/bitbake-user-manual-metadata.html#setting-a-weak-default-value) |
| §7.8 L730～799、§7.9 L812～819（C-W3/C-W4） | 产物名、软链接、DRAM/倒计时、版本和环境输出均待证，章末却宣称命令行通过。L795 说 `-smp 4` 有效，发布模型明确只接受 1 CPU，PSCI conduit 禁用。当前 `-bios` 把不超过 1 MiB 的 raw 文件装入 0 地址 ROM，且拒绝直接传 `-dtb`。因此冻稿的 `-bios u-boot.bin` 能否到提示符依赖实际二进制的装载和启动约定。 | QEMU 工程师和 architect 先核对 raw 文件尺寸、链接/复位入口、异常级、ROM 到 RAM 的初始化与重定位、控制 DTB 来源、PL011、计时器和单核条件，再选择最小可行启动方式。若需新 loader 或模型变更，先固定配套并实测。正文使用经核验的同树 helper 和部署路径，列真实 argv、串口停在命令行及 `version`、`printenv bootcmd` 等最小验收输出，保留真实退出操作和状态。单核按实际模型范围说明。 [固定 QEMU append](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/75875ec9c4c9cbfc49f56f5e831e543aa27a479f/recipes-devtools/qemu/qemu-system-native_8.2.7.bbappend) · [固定的 tiger 模型补丁](https://raw.githubusercontent.com/yinzhongkai/meta-tiger/75875ec9c4c9cbfc49f56f5e831e543aa27a479f/recipes-devtools/qemu/files/0001-arm-add-minimal-tiger-machine.patch) |
| 标题与全章体例，§7.2、§7.3、§7.7、§7.8～§7.9 | 章/节/小节仍是 H2/H3/H4，章名及人物引语多为半角直引号。L646 文件路径注释格式不全，L738、L767～769 混用未解释的 `$BUILDDIR`。L172、L223、L437 是 BitBake 内嵌片段，需让读者识别其执行环境。L399、L512、L611、L744 处含路径占位、手工压缩空格或作者省略行，L632 的“本机实测”也需要对应版本、命令和原始输出。L821～837 保留章末提交、打标签和内部任务编号。 | 后续按 H1/H2/H3、中文引号和一致术语统一正文，变量/路径等用反引号，区分机型 `tiger-aarch64` 与 QEMU 板型 `tiger`、构建期虚拟提供目标与运行时包。文件用书中约定的绝对路径和合适的语言标记，演示命令使用书中统一的构建环境。示例保留所选日志的内容、顺序、空白，节选说明放在代码块外。章末保留结果和下一章承接，内部任务、验收台账与发布操作归 OPC。重组前列节号回指映射，重点检查第 8～10 章及第 16 章对旧 §7.1.2、§7.6.3、§7.7.3 和启动方式的引用。 |

- **建议主线（D-018）**。从第 6 章的已发布 `chapter6` 和 `tiger-aarch64` 接起，交代本章只验收经选定的固件阶段；再提供实际可取得且核过解引用的第 7 章配套引用、固定 Poky/层依赖和正常构建路径。在同一个配套目录展示上游配方与板级增量，依次解释 defconfig、设备树、环境和该阶段确需的脚本。接着初始化本章环境、核对机型/配方与任务输入、实际构建、查看部署产物，最后用同一构建目录的 QEMU 和产物启动、核对串口、退出。反向版本选择或缺配置对照若有教学必要，另在隔离环境复验并给恢复点。主线的命令、产物和日志取自同一固定版本。 [A-002 第 5 节](artifacts/A-002-book-polishing-plan.md#5-逐章叙事建议从配套工程出发)
- **本轮核验边界**。全稿 42 个围栏均有语言标记，围栏内外空行符合当前约定，17 个 `bash` 围栏通过 `bash -n`。语法检查不涵盖 BitBake 展开和运行。已定位 C-W1、C-W2、C-W3、C-W4、C-W6、C-W10 的有效问题，旧 C-W5、C-W9 的原位置不可直接用于当前稿。作者仅静态审校。正式配套来源、实际首次构建、部署摘要、真实 U-Boot 命令行和后续阶段均待进一步证据。正文和工程保持冻结，后续由 architect 按表接续。

#### architect 的第 7 章专业核对与工程交接（2026-12-12）

- 署名 `book-yocto / architect`。首轮结论 **revise**，独立启动候选可进入开发。OPC 起点 `feature/book-yocto/t-020-chapter7-review@fa304d1d22cf7290138ae946fda55b6ffe1e24a2`。冻结书稿 `D:/book-yocto` 的 `main@1e9d98d4617f049470cc5fb6b22659588639f822`，第 7 章 blob `935b123cb07ba9e7846ff97f006d685fdde489f1`。只读核对 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-020-chapter7-review`、`main` 和 `chapter6` 标签解引用均为 `75875ec9c4c9cbfc49f56f5e831e543aa27a479f`，工程工作树干净。实际构建配置为 `tiger-aarch64`，Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`，meta-arm `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`。

| 编号及位置 | 工程事实与修订要求 |
|---|---|
| A7-001 · 阻塞首轮正文 · 章首 L3～15、§7.1 L19～52、§7.8 L797、§7.9 L805、L837～839 | 延续第 6 章已经引入的 FIP。发布日志 `tiger:/home/oops/workspace/build-t019-integrated/t019-meta-tiger-release.ejlmbU/runqemu.log` 确认 raw BL1 从 ROM 启动，经只读 FIP `0x0a000000` 实际装载 BL2 `0x40100000`（secure EL1h）及 BL31 `0x40400000`（以 EL3h 进入）。同一部署目录 `fip-tiger.bin` 的 SHA-256 为 `a58b5f594732f1eebd5fb6222a8fa3ad6ffa5d8010aa34376f9fc6f60e500d5f`，文件长 49634 字节。直接读目录得到 BL2 `tb-fw`（偏移 `0x88`、长度 `0x5149`）、BL31 `soc-fw`（`0x51d1`、`0x7011`）及结束项（`0xc1e2`、长度 0）。平台只登记 BL31 的 BL2 装载描述，BL31 在 `bl31_early_platform_setup2()` 校验交接后受控停驻，运行时服务尚未开始。章首应从这个实际终点引出先独立启动后续可作 BL33 的 U-Boot。 [D-022](DECISIONS.md#d-022第-6-章采用只读-fip-并验证到-bl31-早期入口) · [固定 BL31 补丁](https://github.com/yinzhongkai/meta-tiger/blob/75875ec9c4c9cbfc49f56f5e831e543aa27a479f/recipes-bsp/trusted-firmware-a/trusted-firmware-a/0004-plat-tiger-add-bl31.patch) |
| A7-002 · 阻塞启动示例 · §7.8 L730～770、L795，§7.9 L812 | `tiger_init()` 把必选的非空 raw `-bios` 放进 `[0x0, 0x00100000)` 的 1 MiB 只读 ROM，CPU0 在 `0x0` 以 secure EL3h 复位。机型固定为 TCG、单 Cortex-A53、1024 MiB，DDR 为 `[0x40000000, 0x80000000)`。`-smp 4` 会被板型拒绝，QEMU 的 PSCI conduit 已关闭。单独 `-bios u-boot.bin` 无法兑现下述 DDR 链接和入口契约。即使二进制小于 1 MiB，偏离链接基址时，启用位置无关启动的 AArch64 `start.S` 也可能在原址写动态重定位项。另做 ROM 专用设计需重新证明链接、可写内存和重定位。用下述实测替换启动命令、单核成因、输出及退出方式。 [固定 QEMU 板型补丁](https://github.com/yinzhongkai/meta-tiger/blob/75875ec9c4c9cbfc49f56f5e831e543aa27a479f/recipes-devtools/qemu/files/0001-arm-add-minimal-tiger-machine.patch) · [固定 U-Boot AArch64 入口](https://github.com/u-boot/u-boot/blob/866ca972d6c3cabeaf6dbac431e8e08bb30b3c8e/arch/arm/cpu/armv8/start.S#L56-L144) |
| A7-003 · 需按实物修订 · §7.5 L407～417、§7.8 L774～793、§7.9 L809～819 | 控制 DTB、串口选路、版本和部署名均须对应最终配置与产物。PL011 UART0 在 `0x09000000`、窗口 4 KiB、输入 24 MHz，连接首个串口后端，仅轮询。正文应说明 U-Boot 控制设备树如何进入实际启动文件，环境示例取真实 `printenv` 结果。Linux 设备树、NAND/UBI、持久环境及 `boot.scr` 执行另取证。 [A-005 §4](artifacts/A-005-tiger-platform-design.md#4-本章实例化与后续预留契约) · [固定 PL01x 驱动](https://github.com/u-boot/u-boot/blob/866ca972d6c3cabeaf6dbac431e8e08bb30b3c8e/drivers/serial/serial_pl01x.c#L314-L374) |

##### 独立启动的最小候选

- `qemu-engineer` 先用现有 QEMU 8.2.7 验证。第 6 章构建目录 `tmp/work/x86_64-linux/qemu-system-native/8.2.7/build/aarch64-softmmu-config-devices.mak` 已确认 `CONFIG_GENERIC_LOADER=y`。从 `-bios <ROM入口.bin>` 执行链接在 `0x0` 的小型入口，保留复位的 secure EL3h，屏蔽异常、约定 `x0`～`x3` 为零，再跳转到 DDR 的 `0x48000000`。用 `-device loader,file=<u-boot.bin>,addr=0x48000000,force-raw=on` 预装原始组合镜像，省略 `cpu-num` 以保留板型复位入口。此路径只需 ROM 入口和 DDR 镜像，无 FIP 和外传 DTB。按 A-005 §4.2 将 `[0x48000000, 0x4a000000)` 作为初始镜像预算，核对非空及容量上限。generic loader 按机型总 RAM 大小读取，32 MiB 预算由配套产物检查。若现用 QEMU 实测无法满足预装或复位契约，再评估只给独立模式增加有界 DDR 装载入口，保留 `-bios`、`fip=` 和缺失输入的原行为。 [QEMU 8.2.7 generic loader 文档与实现](https://github.com/qemu/qemu/blob/v8.2.7/docs/system/generic-loader.rst) · [装载与复位实现](https://github.com/qemu/qemu/blob/v8.2.7/hw/core/generic-loader.c#L41-L156)
- `yocto-engineer` 从已锁定的 `u-boot_2024.01.bb` 开始。`u-boot-common.inc` 实际 `SRCREV` 为 `866ca972d6c3cabeaf6dbac431e8e08bb30b3c8e`，含上游配方已有补丁。按任务约定保留开发检出，通过 `devtool finish` 交付机型适用的追加文件和板级补丁，清除开发态覆盖后重建。候选为 AArch64 U-Boot proper，`tiger-aarch64` 选用板级 defconfig，`CONFIG_TEXT_BASE=0x48000000`。用 ELF 头、程序头、符号、链接 map 和 raw 起始指令核对入口 `_start`、VMA/LMA 及文件起点。`crt0_64.S` 需要可写的初始栈和全局数据，然后由 `board_init_f()` 为重定位镜像、BSS、后续栈、malloc 和 FDT 等分配 RAM，再调用 `relocate_code()`。让板级 DRAM 初始化和内存 bank 报告真实 1 GiB，并以 map 与运行结果核对初始栈、装载文件和最终占用互不碰撞。`0x48000000` 是初始入口，最终运行地址取实测。 [固定 OE-Core 源码锁](https://github.com/yoctoproject/poky/blob/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/recipes-bsp/u-boot/u-boot-common.inc) · [AArch64 C 运行环境](https://github.com/u-boot/u-boot/blob/866ca972d6c3cabeaf6dbac431e8e08bb30b3c8e/arch/arm/lib/crt0_64.S) · [重定位内存分配](https://github.com/u-boot/u-boot/blob/866ca972d6c3cabeaf6dbac431e8e08bb30b3c8e/common/board_f.c)
- 控制设备树候选采用 `OF_CONTROL`、`OF_SEPARATE`、板级 `DEFAULT_DEVICE_TREE`。核对已部署 `u-boot.bin` 的尾部 DTB 与构建出的 `u-boot.dtb`，避免误用 `u-boot-nodtb.bin`。PL011 节点使用 `arm,pl011`、实际 `reg`、`serial0` alias、`stdout-path = "serial0:115200n8"`，确保重定位前可绑定。固定 U-Boot 驱动从首个 `clocks` 取得频率，或读取本驱动支持的 `clock` 属性／`CFG_PL011_CLOCK`。首轮可在 U-Boot 控制树中用 `clock = <24000000>`，也可用已验证可早期探测的 24 MHz 固定时钟。确认实际串口收发和计数器轮询，保留无持久介质可进命令行的默认环境。用独立的启动配置部署 ROM 入口、组合镜像和启动参数，按需沿用第 6 章 `qemuboot` 部署方式。 [固定 U-Boot 控制设备树说明](https://github.com/u-boot/u-boot/blob/866ca972d6c3cabeaf6dbac431e8e08bb30b3c8e/doc/develop/devicetree/control.rst#L84-L103) · [固定 PL01x 驱动](https://github.com/u-boot/u-boot/blob/866ca972d6c3cabeaf6dbac431e8e08bb30b3c8e/drivers/serial/serial_pl01x.c#L321-L374)
- 可复验判据。保存解除开发态覆盖后的构建日志、工程和配方版本、ELF/map、有效 `.config`、部署文件摘要与真实启动命令。冷启动在 ROM 入口和 U-Boot `_start` 分别取 PC、异常级和栈选择，在 U-Boot 写内存前将 DDR 输入与组合镜像对账。串口进入 `=>`，输入 `version`、`bdinfo`、`printenv bootcmd`，保留回显与运行时 RAM、重定位和控制 FDT 证据。记录宿主退出状态，并用宿主 `system_reset` 核对 ROM 重新进入及再到提示符。检查缺失镜像、容量校验及 `-smp 4` 的拒绝层级。以同一版本 QEMU 回归 `tfa-image` 的独立 raw BL1、只读 FIP 和 BL31 停驻，也回归 `minboot-image` 的 raw ROM 串口标记。宿主正常退出、TF-A 早期停驻和独立 U-Boot 命令行分别记账。

##### 后续 BL33 交接与确认范围

- 按现有安排，以独立 U-Boot 命令行为本章首个运行验收。若把 TF-A 实际移交 BL33 纳入本章完成条件，由项目经理提交用户确认。该链路需要新增 FIP `nt-fw` 及对应 UUID、目录枚举和范围校验，给 BL2 增加 `BL33_IMAGE_ID` 装载描述及交接链。候选复用 `0x48000000` DDR 链接和入口，核对 BL33 长度、FIP 总容量、完整控制 DTB、BL31 常驻区及 U-Boot 重定位区。需让 BL31 通过早期校验、完成交接所需的运行时和非安全上下文初始化，提供 BL33 入口参数，并验证以约定的 AArch64 非安全异常级（候选 EL2h）实际退出到 U-Boot。独立入口的 EL3h 证据不能替代这组记录。固定 meta-arm 的 `TFA_UBOOT=1` 只接入依赖和 `BL33=<u-boot.bin>` 构建参数，平台仍有 `NEED_BL33=no`、两项 FIP 校验、BL31 停驻和返回 `NULL` 的下一阶段入口，须单独修改并取证。PSCI、GIC、SMP、存储和 Linux 按各自后续用例验证。 [固定 meta-arm TF-A 配方](https://github.com/jonmason/meta-arm/blob/0a4b911d9fd63ab29c4532a907fae3282dbdcfe4/meta-arm/recipes-bsp/trusted-firmware-a/trusted-firmware-a.inc#L125-L137) · [A-005 §4.2](artifacts/A-005-tiger-platform-design.md#42-ram-使用与镜像边界)
- 本轮读取发布日志、现存 FIP 原始目录、固定补丁和上游源码，完成设计核对。尚无 T-020 U-Boot 实物、入口/重定位证据、串口或回归结果，由工程阶段接续。

### 配套代码开发与实测安排（2026-12-12）

- 工作区核对：用户此前指定 `meta-tiger` 位于 `tiger:/home/oops/workspace/meta-tiger`。本机 `D:/meta-tiger` 缺失，通过只读 SSH 核对实际工程检出干净，`main` 和 `chapter6` 均指向 `75875ec9c4c9cbfc49f56f5e831e543aa27a479f`，已据此更新工作区检出位置。Poky 为 `77d1feb37e280733684ae8a9449fb031d5d7ff40`，`meta-arm` 为 `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`。`/home/oops/workspace/build/conf/local.conf` 已设 `MACHINE = "tiger-aarch64"`，当前 `DISTRO` 为 `poky`。固定 Poky 树包含 `u-boot_2024.01.bb`，`chapter6` 配套树还没有 U-Boot 追加文件。
- 开发和集成：architect 先提交独立启动的入口、地址、异常级、设备树及与第 6 章兼容条件的核对。qemu-engineer 验证现有固件装载路线，按确需的范围实现并验证模型改动。yocto-engineer 从固定的 Poky 配方和其上游提交开始，在 `/home/oops/workspace/sources/` 导出开发源码，加入板级 defconfig、设备树和独立启动所需配置，导出源码补丁和追加文件至 `meta-tiger`，核对有效配方、机型、版本、部署路径及产物。旧稿中的 `2024.04`、`u-boot-tiger` 私有 fork 和启动脚本均以实际配套为准。
- 实测顺序：沿用读者的 `/home/oops/workspace/build`，保留现有发行版、层配置与缓存。解除临时开发覆盖后构建，保存 `bitbake` 的实参、状态及日志和部署产物校验值。用同一配套构建出的 QEMU 和固件到串口 `=>`，采集 `version`、`printenv bootcmd` 与退出状态，再回归第 6 章的 `tfa-image` 启动。记录哪些步骤已执行，以及当轮覆盖的阶段。
- 交付顺序：先完成工程与实测，再由 writer 对照已验证的配套文件逐段重写。本轮冻结稿仍供其余专业成员和独立评审者按首轮安排完成意见。问题、结论、提交及原始证据位置归入 T-020。

#### qemu-engineer 的第 7 章首轮审校与板型验证（2026-12-12）

- 署名 `book-yocto / qemu-engineer`。首轮书稿结论 **revise**，现有 QEMU 的独立 ROM→DDR 启动路径以替身实测通过。OPC 起点 `feature/book-yocto/t-020-chapter7-review@27f6d4674b0ee4af62589bbe522fa2eecfd70ab9`。受评书稿为 `D:/book-yocto` 的 `main@1e9d98d4617f049470cc5fb6b22659588639f822`，`yocto/task08-7-集成U-Boot：让板子_会启动_.md` 的 Git blob 和工作树内容均对应 `935b123cb07ba9e7846ff97f006d685fdde489f1`。范围为 §7.5、§7.8 及 §7.9 对这两节的回指。正文责任人为 `writer`。
- 工程 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-020-chapter7-review` 从 `chapter6@75875ec9c4c9cbfc49f56f5e831e543aa27a479f` 接续，本地提交 `ccddb59e05f67dc789c101ef4f58589ae35cc96e`。新增 `recipes-bsp/tiger-uboot-rom/files/tiger-uboot-rom.S` 和 `scripts/run-tiger-uboot`。QEMU 配方与补丁、TF-A 和机型配置与第 6 章基线逐路径无差异。源码、脚本进 Git，生成的 ELF、目标文件和二进制留在测试输出目录。工作树干净，提交留在本地 feature 分支。
- 主试验使用第 6 章发布构建 `/home/oops/workspace/build-t019-integrated` 中 `qemu-helper-native` 的 QEMU 8.2.7，SHA-256 `864ad93fa14686cd69ecc23b597a33f722000be7c03b67d221fdebdf0e7ddad2`。已对照发布构建展开树中的 `hw/arm/tiger.c` 和 `hw/core/generic-loader.c`，两者与持久源码 `9dc70a6e842049361fb0bd0c0e37a59fad497b5d` 的现存文件逐字节相同，配置为 `CONFIG_GENERIC_LOADER=y`。常用 `/home/oops/workspace/build` 的旧 helper 能运行该独立探针，其 `-machine tiger,help` 中缺少 `fip=`，因此第 6 章回归使用成套的发布 helper、BL1 和 FIP。ROM 和探针在现有 `build` 的独立子目录用已有交叉工具构建。本轮沿用现有 BitBake 配置和产物，未触发 BitBake 重建。

| 编号和位置 | 依据、影响与修订要求 |
|---|---|
| Q7-001 · §7.8 L730、L760～770，§7.9 L812 | raw `-bios` 载入 `[0x0, 0x00100000)` 的 1 MiB ROM，复位 `PC=0`、secure EL3h。独立启动的组合镜像应使用 `-device loader,file=…,addr=0x48000000,force-raw=on` 预装到 DDR，省略 `cpu-num`，由 ROM 入口跳转。以两个实际部署文件和运行命令替换草稿的 `-bios u-boot.bin`。第 6 章的 `-bios BL1` 加 `fip=` 是另一条启动路径。 |
| Q7-002 · §7.8 L778、L795，§7.9 L812 | `tiger` 使用 TCG、单颗 Cortex-A53、1024 MiB RAM，DDR 范围 `[0x40000000, 0x80000000)`。实测 `-smp 4` 由 QEMU 的机型 CPU 上限拒绝，退出 1。板型禁用 PSCI conduit。将单核原因写成机型限制，DRAM、重定位和环境的显示值由实际 U-Boot 联调回填。 |
| Q7-003 · §7.5 L409～417，§7.8 L774～793 | 模型 UART0 为 `0x09000000` 的 PL011，4 KiB、24 MHz，接第一个串口后端，替身轮询发出可辨识标记。直接传 `-dtb` 实测由板型拒绝，退出 1。正文应使用实际 U-Boot defconfig 和尾部控制 DTB 的证据说明组合镜像，串口收发仍由实物联调取证。NAND、Linux DTB、持久环境及 `boot.scr` 执行暂无本轮证据。 |
| Q7-004 · §7.8 L774～799，§7.9 L819 | 终端确认 `-serial mon:stdio` 的 Ctrl+A 后按 x 可退出，宿主返回 0。用实测的 `=>`、`version`、`bdinfo`、`printenv bootcmd` 和退出操作替换示意日志。第 6 章本次实际到 BL31 早期停驻，第 7 章本次只执行 DDR 探针，真实 U-Boot 和 TF-A 移交 BL33 均未验证。 |

| 本轮实测 | 结果和原始证据 |
|---|---|
| 冷启动与宿主复位 | 28 字节 ROM 在 0 地址逐字节读回。576 字节探针在 CPU 开始执行前从 `0x48000000` 全量读回。两次进入探针都从 `0x48000000` 记录 `CurrentEL=0xc`、`SPSel=1`、`DAIF=0x3c0`、`x0…x3=0`，PL011 输出 `TIGER CH7 DDR PROBE`。探针写入镜像内的状态记录区后，QMP `system_reset` 使 CPU 回到 `PC=0` 的 EL3h，DDR 恢复到原始 576 字节，再次运行后得到第二次标记。QMP 退出为 0。见 `standalone-reset.{qmp,argv,serial}.log`。 |
| 镜像边界与诊断 | `[0x48000000, 0x4a000000)` 内 32 MiB 的镜像完整读回与原文件相同，左侧最后 8 字节为 `TIGEREND`，自 `0x4a000000` 起的 8 字节仍为零，随后启动成功。启动脚本在调用 QEMU 前拒绝缺失、空文件及大于 32 MiB 的 DDR 镜像，缺失、空文件及大于 1 MiB 的 ROM 镜像也逐项拒绝，均返回 2。通过含逗号和空格的 DDR 文件名验证 QEMU option 转义。见 `standalone-32m.*.log` 和 `verification.log`。 |
| 宿主终端 | 两个现有 helper 均通过原生终端路径输出探针标记，Ctrl+A 后按 x 返回 0。见 `standalone-terminal.*.log` 和 `main-build-terminal.*.log`。 |
| 第 6 章及 minboot 回归 | 发布 helper 使用各自的 raw BL1 和只读 FIP。启动前全量读取 24053 字节 BL1 和 49634 字节 FIP，与文件一致。BL2 从 `0x40100000` 进入 EL1，BL31 从 `0x40400000` 到达早期停驻标记，QMP 暂停时观察到 `PC=0x40402328`，宿主退出为 0。同一 helper 无 `fip=` 启动既有第 4 章 minboot，首次及 `system_reset` 后均输出 `TIGER-CH4: Hello from UART0!`，宿主退出为 0。见 `chapter6.*.log`、`minboot.*.log` 和[第 4 章发布串口记录](artifacts/work-records/manual-monitor-minboot-20261120.log)。 |

- 复验材料在 `tiger:/home/oops/workspace/build/t020-qemu.3weDuO`。原始归档 SHA-256 `946eb92022c396be8e988443c608f84dddeb0acd54af09a1a1914153b925ef5a`，含实际参数、QMP、UART、失败诊断、输入摘要、反汇编和探针复验源码。首次运行将 minboot 标记写成了占位值，第二次运行对 DTB 拒绝文字用了错误的字面匹配。依据发布日志与板级诊断修正判据后完整重跑，最终 `verification.log` 记录 `PASS`。 [第 7 章 QEMU 原始归档](artifacts/work-records/t020-chapter7-qemu-raw-20261212.tar.gz)
- 交给 `yocto-engineer` 的入口为上述 `tiger-uboot-rom.S`，用 AArch64 GNU Binutils 执行 `as -o tiger-uboot-rom.o tiger-uboot-rom.S`、`ld -Ttext=0 -e _start --build-id=none -o tiger-uboot-rom.elf tiger-uboot-rom.o`、`objcopy -O binary -j .text tiger-uboot-rom.elf tiger-uboot-rom.bin`。当前 `tiger-uboot-rom.bin` 为 28 字节，SHA-256 `27b0b01f5a80bfe5b9a6e117d6590cf3e3e4ab54325b675632405d1ed7524dae`。正式配方需将 ROM 文件与基址 `0x48000000` 的 `u-boot.bin` 部署在同一 `tmp/deploy/images/tiger-aarch64/`，其中 `u-boot.bin` 是含控制 DTB 的原始组合镜像，大小 1～33554432 字节。用清除开发态覆盖后同一构建的 helper、ROM 和映像执行以下独立启动命令，随后取证真实 `=>`、`version`、`bdinfo`、`printenv bootcmd`、复位回到提示符以及第 6 章回归。

```bash
WORKSPACE=/home/oops/workspace
BUILD="$WORKSPACE/build"
DEPLOY="$BUILD/tmp/deploy/images/tiger-aarch64"
QEMU="$BUILD/tmp/work/x86_64-linux/qemu-helper-native/1.0/recipe-sysroot-native/usr/bin/qemu-system-aarch64"
"$WORKSPACE/meta-tiger/scripts/run-tiger-uboot" \
    "$QEMU" "$DEPLOY/tiger-uboot-rom.bin" "$DEPLOY/u-boot.bin"
```

#### yocto-engineer 的第 7 章配套交付与首轮核对（2026-12-12～13）

- 署名 `book-yocto / yocto-engineer`。工程独立启动实测 **pass**，冻结稿首轮结论 **revise**。实际受评正文为 `D:/book-yocto` 的 `main@1e9d98d4617f049470cc5fb6b22659588639f822`，第 7 章 blob `935b123cb07ba9e7846ff97f006d685fdde489f1`，书稿工作树干净。OPC 起点 `feature/book-yocto/t-020-chapter7-review@a003fcfe9cf01d05825a4088bafb5726071fffb1`。在 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-020-chapter7-review` 从 `ccddb59e05f67dc789c101ef4f58589ae35cc96e` 接续，正式配套为本地提交 `9e42d7b34687707e7d29abd7b1607875004ca716`。`main` 和 `chapter6` 均解引用到 `75875ec9c4c9cbfc49f56f5e831e543aa27a479f`。
- 环境为 `/home/oops/workspace/build`，`MACHINE=tiger-aarch64`、`DISTRO=poky` 5.0.20、BitBake 2.8.1，Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`，meta-arm `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`。现有层顺序为 `meta`、`meta-poky`、`meta-yocto-bsp`、`meta-arm-toolchain`、`meta-arm`、`meta-tiger`、`workspace`。`bitbake -R "$EVIDENCE/formal.conf" -e virtual/bootloader` 实际解析到 Poky 的 `u-boot_2024.01.bb`，`PE=1`、`PV=2024.01`、`PR=r0`、`UBOOT_MACHINE=tiger_defconfig`。有效 `S` 为本构建目录 `tmp/work/tiger_aarch64-poky-linux/u-boot/2024.01/git`，无 `EXTERNALSRC`，`UBOOT_ENV` 为空。实际 `SRC_URI` 使用配方原有 DENX Git `master`、10 份原有修复和最后追加的 tiger 板级补丁，`do_patch` 全部成功，虎板增量逐文件与持久开发检出一致。
- `devtool modify u-boot /home/oops/workspace/sources/u-boot` 以 `866ca972d6c3cabeaf6dbac431e8e08bb30b3c8e` 为锁定上游，应用配方已有补丁后的 Git 基线为 `0ba366934dab1a3c37241d7f6cb894a81bf77e25`。常规 Git 下载遇超时及提前断流，本轮用官方 GitHub 标签的提交和目录对象校验公开源码归档，完整树均为 `6ec664a399f8e91dbcbb3a4dd4757290485833ce`；另从 Yocto 公共镜像获取 `pyelftools-0.30.tar.gz` 并匹配 Poky 配方 SHA-256。以已核验的文件填充下载缓存后，`devtool modify`、正式 `do_fetch` 均成功。正式配方保留上游 URI 和锁定提交。
- U-Boot 本地开发提交为 `9b3865d1ef1efe1b993537d6178126bae32a58f7`。板级补丁包含 `configs/tiger_defconfig`、`arch/arm/dts/tiger.dts`、`board/emulation/tiger/`、板级头文件与 Kconfig/构建登记。内存来自控制树的一条 1 GiB bank，PL011 `0x09000000`、窗口 `0x1000`、24 MHz，`stdout-path` 为 `serial0:115200n8`。环境来自 `board/emulation/tiger/tiger.env`，`CONFIG_ENV_IS_NOWHERE=y`、`CONFIG_BOOTDELAY=-1`。开发构建曾在链接中报 `print_cpuinfo`、`reset_cpu` 未定义，最终关闭通用 CPU 信息输出并选用现有 SYSRESET 框架，未给 tiger 接入客户机复位后端。`devtool finish u-boot /home/oops/workspace/meta-tiger --mode patch --no-overrides --no-clean` 导出后解除 U-Boot 覆盖，将工具生成的追加文件归入 `u-boot_2024.01.bbappend`，以 `:tiger-aarch64` 限定补丁与 defconfig。板级 patch SHA-256 `f190fd7ba69dbe26d3d96bb06c5ede6a9c4cad593a440338290d67ecefe80bfb`。`tiger-uboot-rom_1.0.bb` 用配套源码和交叉 binutils 生成 ROM 的 ELF 与 raw `.bin`，由 `do_deploy` 安装到同一部署目录。

已执行的正式构建与启动命令如下。验证机原有的第 4 章 QEMU `devtool` 登记由 `formal.conf` 仅在本次 BitBake 命令中屏蔽。其余配置采用现有 `build`。作者按已确认的章节实验顺序说明读者取件、构建和串口验证。 [D-018](DECISIONS.md#d-018以已准备的配套工程组织逐章实验)

```bash
source /home/oops/workspace/poky/oe-init-build-env /home/oops/workspace/build
EVIDENCE=/home/oops/workspace/build/t020-yocto.EZpUby
bitbake -R "$EVIDENCE/formal.conf" u-boot tiger-uboot-rom qemu-helper-native tfa-image

DEPLOY=/home/oops/workspace/build/tmp/deploy/images/tiger-aarch64
QEMU=/home/oops/workspace/build/tmp/work/x86_64-linux/qemu-helper-native/1.0/recipe-sysroot-native/usr/bin/qemu-system-aarch64
/home/oops/workspace/meta-tiger/scripts/run-tiger-uboot \
    "$QEMU" "$DEPLOY/tiger-uboot-rom.bin" "$DEPLOY/u-boot.bin"
runqemu "$DEPLOY/tfa-image-tiger-aarch64.qemuboot.conf" nographic
```

| 验证项 | 实际结果和证据 |
|---|---|
| 正式构建 | `bitbake` 退出 0，共 1,852 项任务，1,819 项无需重跑，U-Boot 的 `do_fetch`、`do_patch`、`do_configure`、`do_compile` 和 `do_deploy` 实际成功。此前 QEMU/TF-A/ROM 同目录准备构建共 1,613 项、1,464 项无需重跑，包含 QEMU 8.2.7 的 `do_compile` 与 `qemu-helper-native:do_addto_recipe_sysroot`。helper 的实际 `fip=<string>` 能力和 SHA-256 `df780dde0c780b400e1706cea2e749f472ea71f7c491def209ce162c08be0129` 已核对。见 `initial-formal.log`、`complete-formal.log`、`artifact-verification.log`。 |
| ROM 与组合镜像 | `tiger-uboot-rom.bin` 为 28 字节，入口 `0x0`，SHA-256 `27b0b01f5a80bfe5b9a6e117d6590cf3e3e4ab54325b675632405d1ed7524dae`，对应汇编和 ELF 与 raw 读回匹配。`u-boot.bin` 指向 `u-boot-tiger-aarch64-2024.01-r0.bin`，共 180,584 字节，SHA-256 `38da6a8183f26321db599ce12c9b814ee61d69d0c2fcb800214875fc2c50e041`。逐字节验证等于 180,072 字节 `u-boot-nodtb.bin` 加 512 字节 `u-boot.dtb`。ELF `_start` 在 `0x48000000`，初始栈顶 `0x40200000`。QMP/GDB 实测 ROM `0x0` 与 DDR `_start` 都为 EL3h，入口 `x0`～`x3` 为 0。正式镜像小于脚本的 32 MiB 上限，CPU 执行前的 ROM 与 DDR 全量读回通过。见 `verified-inputs/`、`standalone-reset.qmp.log`、`standalone-reset.rsp.log`。 |
| 独立串口与复位 | 实际进入 `=>`。`version` 输出 `U-Boot 2024.01 (Jan 08 2024 - 15:37:48 +0000)`，GCC 13.4.0、GNU ld 2.42.0.20240723。`bdinfo` 的 DRAM 起点及大小均为 `0x0000000040000000`，重定位到 `0x000000007ffbd000`，`fdt_blob = 0x000000007fb9dbe0`，大小 `0x0000000000000200`。`printenv bootcmd` 输出 `bootcmd=echo No boot media configured`，`run bootcmd` 输出 `No boot media configured`。QMP `system_reset` 使 `PC` 回到 `0x0`，ROM/DDR 再次全量读回匹配，再次出现 `=>` 并可读默认环境。两次终端用 Ctrl+A 后按 x，宿主均退出 0。缺 ROM/DDR 文件由 runner 拒绝，均退出 2。`-smp 4` 由 QEMU 拒绝并退出 1。见 `standalone-*.log`、`missing-*.log`、`smp4.*.log`。 |
| 第 6 章和 minboot 回归 | 同一 helper 实际启动 `tfa-image`，BL1 自 ROM 运行，读取 49,634 字节的独立只读 FIP。`fiptool info` 显示 BL2 的偏移与长度为 `0x88`/`0x5149`，BL31 为 `0x51d1`/`0x7011`。实际到 BL2 的 `0x40100000`/EL1 和 BL31 的 `0x40400000`/EL3，末行 `TIGER BL31: handoff 0x40106180, entry 0x40400000; stopping before runtime services`。本轮 FIP SHA-256 `c166c9a8a58f868070237bcd0e58fe16c250038ea83d093737e0527cf8f90d47`，本次 TF-A 自报 `v2.10.4(debug):569e16c-dirty`。已有 `minboot` 部署文件使用同一 helper，实际出现 `TIGER-CH4: Hello from UART0!`。两条回归均用 Ctrl+A 后按 x，宿主退出 0。见 `chapter6-runqemu.*.log`、`fip-info.log`、`minboot.*.log`。 |

| 首轮书稿位置 | 需按实测修订 |
|---|---|
| §7.2～§7.4、§7.7 | 以固定 Poky 公共上游、版本限定 append 和同一锁定提交替换私有 fork、全零修订号与 `2024.04`。`PE=1` 来自配方；部署名 `u-boot-tiger-aarch64-2024.01-r0.bin` 与串口版本分别取有效变量和实测。保留 10 份上游配方原有补丁，随后应用 1 份板级补丁。使用已验证的 `u-boot`、`tiger-uboot-rom`、`qemu-helper-native` 目标记录 `virtual/bootloader` 的实际选择及构建。 |
| §7.5～§7.6 | 以实际 defconfig、控制树、`tiger.env` 和初始环境文件说明 UART、拼接镜像和无持久介质的默认环境。本轮用最小提示命令作为默认 `bootcmd`，正式候选在部署目录交付 `u-boot-initial-env`，`UBOOT_ENV` 为空。`boot.scr`、`uEnv.txt`、持久环境及 NAND/UBI、Linux 留给后续用例。 |
| §7.8～§7.9 与第 6 章回指 | 用已实测的 ROM→DDR 入口、控制 DTB、单核 `tiger`、命令行与退出方式替换旧稿示意。章首从第 6 章的 BL31 早期停驻接入本章的独立 U-Boot 验收。TF-A→BL33 实际移交仍属于后续链路。宿主复位使用 QEMU `system_reset`。 |

- 终态。两个工程检出均干净，`meta-tiger` 候选和 U-Boot 开发提交留在本地。核对第 6 章 QEMU、TF-A 配方路径与 `tfa-image.bb` 相对发布基线无差异，读者 `build/conf/local.conf`、`build/conf/bblayers.conf` 与原 QEMU `devtool` 登记的 SHA-256 前后一致。书稿维持固定提交，公开取件版本待项目经理协调。原始证据位于 `tiger:/home/oops/workspace/build/t020-yocto.EZpUby`，归档 SHA-256 `6afc6157dba3d6fed815adbb68e1db9154b715baeee8b5418b6f1d31c3996292`。 [第 7 章 Yocto 原始证据](artifacts/work-records/t020-chapter7-yocto-raw-20261213.tar.gz)

#### reviewer 的第 7 章首轮独立审校（2026-12-13）

- 署名 `book-yocto / reviewer`，**冻结书稿结论为 revise**。正式工程的独立 U-Boot 命令行、宿主复位和同一 helper 的第 6 章回归均有原始证据，足以供作者重写。本稿的取件、配方和启动命令会妨碍读者照做，统一修订并复核后再交用户最终通读。正文责任人为 `writer`，公开配套交付待项目经理协调。
- OPC 起点 `feature/book-yocto/t-020-chapter7-review@d94d6c9c0b41f110f742a8fa52c014ae3bb788b1`，目标基线 `0cb0e18227140226b6dde653837e3a3dc756785b` 为祖先。实核 `D:/book-yocto` 的 `main@1e9d98d4617f049470cc5fb6b22659588639f822` 中 `yocto/task08-7-集成U-Boot：让板子_会启动_.md`，blob `935b123cb07ba9e7846ff97f006d685fdde489f1`，文件 SHA-256 `b098940aeabba96d74e8f864e447c53e752ea0c1067b9a44d8344eb874156cb2`。SSH 只读实查 `tiger:/home/oops/workspace/meta-tiger` 为干净的 `feature/t-020-chapter7-review@9e42d7b34687707e7d29abd7b1607875004ca716`，`main` 和 `chapter6` 均为 `75875ec9c4c9cbfc49f56f5e831e543aa27a479f`。相对基线只有五项新增，分别为 ROM 源码及配方、U-Boot 追加及板级补丁和启动脚本。
- 通读同一冻结稿及四位成员意见。重算 QEMU 原始归档 SHA-256 为 `946eb92022c396be8e988443c608f84dddeb0acd54af09a1a1914153b925ef5a`，Yocto 原始归档为 `6afc6157dba3d6fed815adbb68e1db9154b715baeee8b5418b6f1d31c3996292`。下表的日志先按文件名定位到 Yocto 归档，引用探针时另注明 QEMU 归档。 [QEMU 原始归档](artifacts/work-records/t020-chapter7-qemu-raw-20261212.tar.gz) · [Yocto 原始归档](artifacts/work-records/t020-chapter7-yocto-raw-20261213.tar.gz)

| 编号及严重度 | 位置、问题和影响 | 最小修订与复核条件 |
|---|---|---|
| **R7-001 · P1** 读者取件尚未闭环 | 章首 L9～15、§7.3.3 L244～263、§7.4 L270～284、L349～382 及 §7.9 L821～832。旧稿要求私有 fork、手工集成和读者自行打标签。现有正式候选为已核对的本地工程头。该候选的 U-Boot 配方仍用 DENX HTTPS 的 `master`，验证机直接下载曾超时，另一路 Git 全量取件出现中止或断流，后续用公开标签的提交与 Git tree `6ec664a399f8e91dbcbb3a4dd4757290485833ce` 对账源码归档，填入经 `fsck --strict` 核对的浅层 Git 下载缓存并补齐经配方 SHA-256 核对的 `pyelftools-0.30.tar.gz`，正式 fetch 退出 0。证据为 `devtool-modify*.log`、`public-release-tree.log`、`install-uboot-cache-and-build.sh`、`pyelftools-cache.sha256`、`complete-formal.log`。验证机的 Git 缓存经过重建，仅凭缓存路径或 `origin` 无法证明 DENX 公网首建成功。 | 按 D-018 先给从已发布 `chapter6` 接续、可实际取得的第 7 章工程引用及所需层与配置。发行时从干净检出取件并解引用，核对五项文件，说明并验证读者可取得的上游源码路径。若采用备用下载缓存，公开其可用来源及提交、树和依赖校验方法。实测空缓存的网络取件和无旧构建产物的首建各自应有记录，暂缺的证据明确标注。 |
| **R7-002 · P1** 配方版本、源码与板级交付错误 | §7.2.3 L150～161、§7.3 L219～263、§7.4 L266～405、§7.7 L603～623、§7.9 L806～809。旧稿的 `2024.04`、全零 `SRCREV`、`tiger_aarch64_defconfig`、替换 `SRC_URI` 及 `u-boot_%.bbappend` 均与实物冲突。正式工程使用 Poky 的 `u-boot_2024.01.bb`，有效 `PE=1 PV=2024.01 PR=r0`、`SRCREV=866ca972d6c3cabeaf6dbac431e8e08bb30b3c8e`。版本化 `u-boot_2024.01.bbappend` 以 `:tiger-aarch64` 设 `UBOOT_MACHINE=tiger_defconfig` 并追加板级补丁。`show-appends.log` 同时列出 meta-arm 的通配 append；具体影响按有效变量判断。原十个修复按 `verified-inputs/uboot-do-patch.log` 逐条应用，最后加板级补丁。 | 以固定上游、开发检出和正式 patch 的三者关系重写，移除虚构的换版本、CVE 去留预判和反向版本实验。展示真实追加文件、展开的 `FILE`、`PE/PV/PR`、`SRCREV/SRC_URI`、`UBOOT_MACHINE`、`S` 及正式补丁顺序。文件命名由 BitBake 变量解释，固件自报版本用串口实测。 |
| **R7-003 · P2** 构建入口缺正式 QEMU 选择与缓存条件 | §7.3 L185～215、§7.7.4 L702～728、§7.8 L736～770。冻稿只反复进入 `build`，未处理第 4 章开发环境留下的 QEMU override。QEMU 探针归档说明旧 helper 能进入替身，但其机型缺 `fip=`。正式 `formal.conf` 通过一次性 `-R` 的 `BBMASK` 屏蔽 `/build/workspace/appends/qemu-system-native_8[.]2[.]7[.]bbappend$`。前后配置摘要及 `devtool status` 证明原 QEMU 登记仍在，U-Boot 工作区覆盖已解除。实际准备构建为 1613 项中 1464 项无需重跑，QEMU 本体编译及 helper sysroot 准备成功；正式组合为 1852 项中 1819 项无需重跑，`u-boot` 的 fetch、patch、configure、compile、deploy 成功，两命令均退出 0。 | 给出固定 Poky `77d1feb`、meta-arm `0a4b911`、`MACHINE=tiger-aarch64`、层与构建环境前置。对已有覆盖的读者提供等效的临时隔离并核对有效 QEMU 配方，对没有覆盖的读者给正常入口。引用 `initial-formal.cmd`、`complete-formal.cmd` 交代实测中的 `-R`、实际四个目标、已有下载和构建缓存。复核 U-Boot 无 `EXTERNALSRC`、QEMU 正式追加有效、同树 helper 支持 `fip=`。 |
| **R7-004 · P2** 提供者和整镜验收判据失实 | §7.3.2 L236～242、§7.7 L498～728、§7.9 L811、L818。目录中搜到 edk2 不能证明该机型实际有两个候选。四条 machine 配置、2024.04 版本回退和 `EXTRA_IMAGEDEPENDS` 整镜论证均与固定工程或验证入口不符。现有机型文件相对 `chapter6` 未变。L560 误把 `??=` 解释为先设者生效，L577 误称 `PE=1` 为默认。整镜 dry-run 在缺 `virtual/kernel` 时无从证明 U-Boot 成功或剩余依赖完备。 | 用冻结工程的 `bitbake -R … -e virtual/bootloader` 对照 `uboot-metadata.log` 说明实际选中 OE-Core 的 `u-boot`，选择与构建部署分别取证。若展示竞争或版本回退，先取得固定机型下可重复的候选和退出码。删掉虚构的机型全文与整镜通过推断，以实际固件目标的正式构建、部署文件和串口作为验收。 |
| **R7-005 · P1** 启动命令不能兑现入口约定 | §7.5 L407～417、§7.8 L730～795、§7.9 L812。旧命令把 U-Boot 本体交给 `-bios`，而该参数落在地址 0 的 1 MiB ROM，正式 U-Boot ELF 入口及预装地址为 DDR `0x48000000`。实际串口由同树 helper 运行 `scripts/run-tiger-uboot`，用 28 字节 `tiger-uboot-rom.bin` 复位后跳转，generic loader 预装 180,584 字节组合镜像并省略 `cpu-num`。QMP/GDB 记录两处均为 EL3h，并在执行前读回 ROM 和 DDR。机型只接受一核，`-smp 4` 被 QEMU 拒绝并退出 1。 | 按 `standalone-terminal.argv.log`、`standalone-reset.qemu-argv.log`、`runtime-verification.log` 给出同树 helper、两个部署文件和实测终端参数，保留 `=>`、`version`、`bdinfo` 及 Ctrl+A 再按 x 的退出 0。按 QMP `system_reset` 原记录说明回到 `PC=0`、两段读回再次匹配并再到提示符。明确宿主复位与客户机 `reset` 命令的覆盖区别，单核缘于机型限制。32 MiB 装载边界和 `-dtb` 拒绝属 QEMU 替身阶段证据。 |
| **R7-006 · P2** 控制树、默认环境和介质脚本混写 | §7.5～§7.6 L409～492、§7.8 L734～758、L773～793、§7.9 L809～810、L816～819。正式 `u-boot.bin` 是 180,072 字节 `u-boot-nodtb.bin` 加 512 字节控制 DTB，构建验收已逐字节比对。本人在归档中核对 DTB 文件头、长度、PL011 兼容串和 `stdout-path`。实际配置 `CONFIG_OF_SEPARATE=y`、`CONFIG_ENV_IS_NOWHERE=y`、`CONFIG_BOOTDELAY=-1`，`UBOOT_ENV` 为空。各轮串口都可读到默认 `bootcmd=echo No boot media configured`。旧稿的倒计时、defconfig 内置环境宏和已部署 `boot.scr` 均与工程和日志冲突。 | 以板级 `tiger.env`、`tiger.dts`、实际展开的配置、串口和 `u-boot-initial-env` 重写。说明控制树用于本章 U-Boot，`run bootcmd` 实测仅打印提示。介质上的 `uEnv.txt`、`boot.scr` 与 A/B、NAND/UBI、内核加载留在对应的后续工程和验证中。 |
| **R7-007 · P2** 第 6 章回指和正常世界移交边界错误 | 章首 L3～15、§7.1 L19～52、§7.8 L760、L795～799、§7.9 L805、L837～839。第 6 章已正式引入 FIP，由 `tfa-image` 为 `runqemu` 生成配置，raw BL1 经只读 FIP 装入 BL2 和 BL31，到早期停驻。第 7 章正式 helper 路径在 `standalone-terminal.argv.log` 和 `chapter6-runqemu.stderr.log` 完全相同，后者记录本次 `nographic` 实际带 `-nic none`，得到两项 FIP 目录和末行停驻标记。`tfa-vs-chapter6.log` 同时表明此次重建的固件摘要和自报字符串与发布产物有差别。独立 EL3h 启动没有执行 BL31→非安全 BL33。 | 用已发布第 6 章 §6.6～6.7 及本轮同 helper 的功能回归改写章首和小结，标清具体 argv 与产物来源。仅将 `TFA_UBOOT=1` 解释为配方依赖和构建参数。后续宣称真正移交前须有新增 FIP 条目、BL2 装载描述、BL31 运行时和非安全入口证据。 |
| **R7-008 · P3** 体例和跨章接口回指需更新 | 全章 H2/H3/H4、人物直引号、输出内的占位和作者说明、§7.9 L821～837 的提交/标签与内部任务进入了读者主线。17 个 Bash 块通过 `bash -n`，执行依据仍取实际日志。第 8 章 L224、L458、L622～627、L743 回指旧反向实验、`boot.cmd`、机型与直接 `-bios`；第 9 章 L292～305 把旧脚本当作存储布局裁决的已交付依据；第 16 章 L54 回指旧节号。 | 按 A-004 v0.5 和 D-011/D-018 整理章、节、小节，给可读的绝对路径或已定义变量，输出按固定证据节选。章末保留已验收结果和下一章入口，项目管理步骤归任务记录。重组时保存受影响回指，由相应章节用实际配套重验，尤其保留第 9 章需要重新核对的存储布局依据。 |

- **覆盖与终态。** 两份归档支持替身装载边界检查、正式 U-Boot 实物的独立启动和宿主复位，以及同一正式 helper 上的 TF-A 早期停驻与已有 minboot 串口回归。本人进行了固定版本和归档独立核对，未重跑 BitBake、QEMU 或 GDB。公开配套的取件、空下载与 sstate 的完整首建、客户机复位、TF-A 到正常世界 BL33 实际移交、PSCI/SMP、持久环境和 SPI NAND/UBI/Linux 启动均留待相应阶段。书稿和工程未改动。

#### writer 的第 7 章统一修订与处理回复（2026-12-13）

- 署名 `book-yocto / writer`。按用户确认的六节结构改写原文件，交付作者自查稿，待专业复核、独立复核和用户通读。OPC 起点 `feature/book-yocto/t-020-chapter7-review@d94d6c9c0b41f110f742a8fa52c014ae3bb788b1`，含项目经理已协调保留的审校意见与安排。本次只在 T-020 追加本回复。
- 书稿 `D:/book-yocto/yocto/task08-7-集成U-Boot：让板子_会启动_.md`，分支 `feature/t-020-chapter7-review`，基线 `1e9d98d4617f049470cc5fb6b22659588639f822`，原 blob `935b123cb07ba9e7846ff97f006d685fdde489f1`。新稿为未暂存、未提交的工作树文件，`git hash-object` 计算的正文 blob 为 `52fcec26ac6663a0c860faf23270b343e1fa8920`，工作树 SHA-256（UTF-8、CRLF）为 `72dbc2443eec9f2840799f303daf7ed251899fc8ba98e1e10b6be12b684b4264`，转 LF 后 SHA-256 为 `0e562ae640c0cd9fa2d5354035530f3ca8c05580a7c3f264dfb21acae279cbc4`。复核请直接读该文件并先比对摘要，`HEAD` 仍为旧稿。
- 通过 SSH 只读核对 `tiger:/home/oops/workspace/meta-tiger` 工作树干净，`feature/t-020-chapter7-review@9e42d7b34687707e7d29abd7b1607875004ca716`，树 `7dd1d2b57afa4f69238f04feb24195743586c57f`。`chapter6`、`main`、`github/main` 均指向 `75875ec9c4c9cbfc49f56f5e831e543aa27a479f`。相对该基线只新增五个文件。重算 [QEMU 探针归档](artifacts/work-records/t020-chapter7-qemu-raw-20261212.tar.gz)和 [Yocto 正式归档](artifacts/work-records/t020-chapter7-yocto-raw-20261213.tar.gz)的 SHA-256，与两位工程成员记录一致。下表无特别说明的日志均出自后者。

| 意见 | 新稿位置与处理 | 核对依据及剩余条件 |
|---|---|---|
| R7-001 | §7.1、§7.5.3 先核对 Poky、meta-arm、工程提交和文件树，再看相对 `chapter6` 的五项新增。公开 `chapter7` 尚未发布，检出明确限已有该提交的本地仓库。未取得配套可先读代码。 | `start.log`、`public-release-tree.log`、`install-uboot-cache-and-build.sh`、`pyelftools-cache.sha256`。实测以 `866ca972…` 的树 `6ec664a399f8e91dbcbb3a4dd4757290485833ce` 校验公开归档并补齐 Git 缓存，未证实 DENX 公网空缓存首建。发行时仍须核对公开取件、解引用、从干净检出及空下载和 sstate 起步的构建。若需备用来源，另交付可复现的取件和校验步骤。 |
| R7-002 | §7.2～7.3、§7.5.2～7.5.5 沿 [OE-Core 主配方](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/recipes-bsp/u-boot/u-boot_2024.01.bb)、[源码锁](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/recipes-bsp/u-boot/u-boot-common.inc)、[构建部署](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/recipes-bsp/u-boot/u-boot.inc)及[配置调用](https://raw.githubusercontent.com/yoctoproject/poky/77d1feb37e280733684ae8a9449fb031d5d7ff40/meta/recipes-bsp/u-boot/u-boot-configure.inc)讲解版本化追加和 `tiger_defconfig`。删除换源、虚构版本、修复时间线推断。 | `show-appends.log`、`uboot-metadata.log`、`verified-inputs/uboot-do-patch.log`。原十份修复后应用一份板级补丁。`artifact-verification.log` 记录正式源码与开发检出对应文件相同。配方版本、部署名、串口版本分开核对。 |
| R7-003 | §7.5.1～7.5.4 在同一 `build` 初始化。正常入口使用空数组。可选 `-R` 文件用读者路径 `/home/oops/workspace/build/conf/chapter7-qemu.conf`，沿用 `formal.conf` 的原始 `BBMASK` 规则。检查两份配方的 `S`、`EXTERNALSRC`、QEMU 两份补丁和同树 helper 的 `fip=`。 | `initial-formal.cmd/log` 对应准备阶段，配方仍在开发中，记录头 `ccddb59`，1613 项中 1464 项无需重跑。`complete-formal.cmd/log` 对应 `9e42d7b` 的四目标组合构建，1852 项中 1819 项无需重跑。两次带 `-R` 且退出 0。无旧覆盖的直接调用、读者路径下的等效配置及新版筛选命令仍需按正文复跑。 |
| R7-004 | §7.2、§7.5.2～7.5.4 分清 `virtual/bootloader` 的选择、实际构建与部署。去掉提供者竞争推断、反向版本实验、整镜干跑和旧机型配置。 | `uboot-metadata.log` 中的 `FILE`、`PN`、`PE/PV/PR`，正式日志中 U-Boot 的取件、补丁、配置、编译和部署成功行，以及部署链接。没有推断整镜依赖已齐。 |
| R7-005、A7-002、Q7-001/002/004 | §7.4、§7.5.4～7.5.6 区分 QEMU 预装、28 字节 ROM、EL3h 两处入口和运行重定位。按同树 helper、两个镜像、脚本实参讲串口命令与退出。 | `standalone-terminal.argv.log`、`standalone-reset.qemu-argv.log`、`runtime-verification.log` 和两份串口记录。宿主 QMP 复位后重新到提示符，客户机 `reset` 未验证。单核上限由板型决定。32 MiB 边界和直接传 DTB 的拒绝取自 QEMU 探针归档，正文只讲脚本限值与实际镜像。 |
| R7-006、A7-003、Q7-003 | §7.3、§7.5.4～7.5.5 说明控制树、PL011、内存映射、板级默认环境与 `UBOOT_ENV` 的区别。用 `cmp` 核对 180072 字节程序加 512 字节 DTB，并从 `bdinfo` 查运行时地址。 | `verified-inputs/uboot.config`、`verified-inputs/u-boot-initial-env`、`artifact-verification.log` 和串口实录。`run bootcmd` 只执行 `echo`。没有引入持久环境、介质脚本、A/B、NAND/UBI 或 Linux 加载。 |
| R7-007、A7-001 | 章首、§7.4.2、§7.6 从上一章 BL31 早期停驻引出独立启动。BL33 的实际交接留到启动链阶段。 | `chapter6-runqemu.*.log`、`fip-info.log`、`tfa-vs-chapter6.log`。同一 helper 运行 `runqemu … nographic` 时有 `-nic none`，重建固件的版本串和摘要与第 6 章发布件有别，功能回归仍到早期停驻。未验证新增 BL33 包条目、BL2 装载、BL31 运行时与非安全入口、PSCI 或多核。 |
| R7-008、作者自查 | 按六节重排，保留原章名，统一标题层级、中文引号、绝对路径及紧凑列表。移除内部编号、章末发布动作和无实物依据的示例。 | 第 8 章 L102、202～224、352～378、458、565～627、743 需重核配置、控制树、旧脚本和单核假设。第 9 章 L256、292～305 的卷名与分区依据不能再引用旧脚本。第 10 章 L212～255、319、394～415 需重核环境、BL33 和启动方式。第 16 章 L54 的旧 §7.7.3 可对照新 §7.5.2。附录 B L43～44、88、176～177 仍引用通配追加、脚本和换源。本轮未改这些文件。 |

- 自查通过。回读原文件 885 行，H1/H2/H3 分别为 1/6/19，六节起始行依次为 13、86、151、368、566、871。核对标题、节号回指、55 个带语言标记的围栏及空行、80 列示意图、代码与原始输出。拆开的启动脚本重组后与工程一致，18 个 Bash 块及重组脚本均通过 Git Bash `bash -n`。核对两份归档、17 组配置或输出节选和终端启动实参，书稿 `git diff --check` 通过。作者未重新运行 BitBake、QEMU、GDB，未修改工程、运行环境和其他章节，未提交或推送。本回复不代替复核和定稿。

#### yocto-engineer 的标准 runqemu 工程交付与复验（2026-12-13）

- 署名 `book-yocto / yocto-engineer`。按“第 7 章改用标准 runqemu”执行，工程验证通过，交 writer 同步。OPC 起点 `feature/book-yocto/t-020-chapter7-review@d94d6c9c0b41f110f742a8fa52c014ae3bb788b1`。书稿仅核对第 7 章在途 blob `618d7b6e0572ef2f0178a03a1f77b948c69760aa`，未修改。
- `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-020-chapter7-review` 从 `9e42d7b34687707e7d29abd7b1607875004ca716` 本地提交到 `437d95c80dcbde48bee4c9749cf14ec9cd80200a`，树 `99954217f322a33b01518dd03b10a66f67d102e6`。仅删除 `scripts/run-tiger-uboot`，新增 `recipes-core/images/u-boot-image.bb`（SHA-256 `07b5aeef4511d85f13af3d050b7bdec5d14cd9b8c5751a4afe4d2997a5dd1290`）。相对 `chapter6` 仍新增五项，见 `changes-vs-chapter6.log`。工程干净，`main`、`chapter6^{}` 和本地 `github/main` 均为 `75875ec9c4c9cbfc49f56f5e831e543aa27a479f`。未推送、合入或打标签。
- 在 `tiger` 的原 `/home/oops/workspace/build` 实测。Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`、meta-arm `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`，BitBake 2.8.1、poky 5.0.20、`MACHINE=tiger-aarch64`。第 4 章 QEMU 工作区追加仍在，临时用 `conf/chapter7-qemu.conf` 的唯一一行 `BBMASK += "/build/workspace/appends/qemu-system-native_8[.]2[.]7[.]bbappend$"` 排除它。文件仅在目标路径空闲时临时链接，退出时核对同一文件后解除。无此覆盖时通常直接 `bitbake u-boot-image`，本机实测用了下列带 `-R` 的路径。执行前需具备上述临时文件及已登记的层。

```bash
source /home/oops/workspace/poky/oe-init-build-env /home/oops/workspace/build
bitbake -R /home/oops/workspace/build/conf/chapter7-qemu.conf u-boot-image
runqemu /home/oops/workspace/build/tmp/deploy/images/tiger-aarch64/u-boot-image-tiger-aarch64.qemuboot.conf nographic nonetwork
```

- 配方与依赖。按相同 `-R` 分别取 `-e virtual/bootloader`、`-e qemu-system-native` 和 `-e u-boot-image`。正式 U-Boot 为 OE-Core `1:2024.01-r0`、`SRCREV=866ca972d6c3cabeaf6dbac431e8e08bb30b3c8e`、`tiger_defconfig`。QEMU 8.2.7 和 U-Boot 的 `S` 均在 `tmp/work`，没有生效的 `EXTERNALSRC`。新目标限定本机型，继承 `deploy qemuboot`。实跑 `-g u-boot-image` 退出 0，`graph/task-depends.dot` 确认 `tiger-uboot-rom:do_deploy`、`u-boot:do_deploy` 与 `qemu-helper-native:do_addto_recipe_sysroot`。无内核镜像、rootfs 或 TF-A 构建依赖。
- 构建与边界。主目录新目标首次及再次均退出 0，分别尝试 1513 项、1491 项无需重跑和 1513 项、1511 项无需重跑。`do_check_firmware[nostamp]` 两次均检查部署的普通可读文件，ROM 28 字节、`u-boot.bin` 180584 字节。用独立临时文件调用配方检查函数，两者均拒绝缺失、空文件、超限一字节，接受一字节及各自上限 1 MiB、32 MiB，见 `boundaries.log`。校验发生在构建时，之后手动替换文件不触发该检查。部署摘要见 `final.log`，主目录新配置 SHA-256 `1ecedaddf6508a3d770df0ef6fc57b12524b039c410da71d2ef912e90b61303a`。
- 单目标补充试验。在同一 TOPDIR 用第二个 `-R` 切换独立空 TMPDIR 并设 `BB_NO_NETWORK=1`。首次 `restore.conf` 遇到 uninative 5.1 下载缓存仅存完成标记，安装返回 127，回退后开始编译 LLVM 和 QEMU，主动中断该次补充命令，退出 1。保留 `restore-*.log`。另起 `reuse.conf`，核对已安装加载器的校验记录匹配 Poky 后复用 `UNINATIVE_STAGING_DIR = "/home/oops/workspace/build/tmp/sysroots"`。四个目标文件起初均不存在，离线命中本地 sstate 455/456，单建 `u-boot-image` 退出 0（1513 项中 1508 项无需重跑）。ROM、U-Boot、helper 均与主目录逐字节一致，启动配置仅 `uninative_loader` 相对路径不同，无 BL1/FIP。见 `reuse-*.log` 与 `final.log`。未清理缓存和两处临时输出。
- 运行。标准 Poky `runqemu` 选择 `/home/oops/workspace/build/tmp/work/x86_64-linux/qemu-helper-native/1.0/recipe-sysroot-native/usr/bin/qemu-system-aarch64`（SHA-256 `df780dde0c780b400e1706cea2e749f472ea71f7c491def209ce162c08be0129`）。`QB_DEFAULT_BIOS` 使 `-bios` 指向 `tiger-uboot-rom.bin`。由 `QB_OPT_APPEND` 的 `-device loader,file=@DEPLOY_DIR_IMAGE@/u-boot.bin,addr=0x48000000,force-raw=on` 预装 DDR，实参已展开部署路径，无 `cpu-num`，单核、1024 MiB、`-nic none`，无 `-kernel` 或 rootfs。原文见 `standalone.qemu-argv.json`、`standalone.stderr.log` 和 `standalone.serial.log`。
- 串口进入 `=>`，`version` 返回 `U-Boot 2024.01 (Jan 08 2024 - 15:37:48 +0000)`，`bdinfo` 的 DRAM 起点和长度均为 `0x40000000`，重定位地址 `0x7ffbd000`，控制树地址 `0x7fb9dbe0`、大小 `0x200`。`printenv bootcmd` 返回 `bootcmd=echo No boot media configured`，`run bootcmd` 打印 `No boot media configured` 后回到提示符。另加 `qmp=unix:…` 执行宿主 `stop`、`system_reset`、`info registers`，确认 PC 为 0、EL3h，`cont` 后重新进入提示符并重复四条命令，见 `reset.qmp.log` 与 `reset.serial.log`。
- 第 6 章回归。相同 `-R` 构建 `tfa-image` 退出 0，1382 项均无需重跑。`runqemu /home/oops/workspace/build/tmp/deploy/images/tiger-aarch64/tfa-image-tiger-aarch64.qemuboot.conf nographic nonetwork` 仍用同一 helper，BL1 与 FIP 独立，串口出现 `TIGER BL31: handoff 0x40106180, entry 0x40400000; stopping before runtime services`。三次运行均用 Ctrl+A 再按 x 退出 0。未验证客户机复位、TF-A 到 BL33 移交、介质启动、公开取件或空下载与空 sstate 首建。
- [本轮原始证据](artifacts/work-records/t020-chapter7-runqemu-raw-20261213.tar.gz) SHA-256 `d3d9b69323f9eccfe172360165c5dc702e17a12aaed4d2686fe3013ed5de1a9f`，与 `tiger:/home/oops/workspace/build/t020-runqemu.81Oae2/` 下同名包一致。含实际命令、有效变量摘录、构建日志、任务图、两章配置、实参、串口、复位和退出记录。`final.log` 确认原 `local.conf`、`bblayers.conf`、QEMU 工作区追加、两章既有固件、原 helper 和第 6 章配置摘要均未变。请 writer 同步工程版本、文件树、配方、单目标构建和标准启动入口；旧脚本实测只作为历史依据。OPC 保留未提交，待项目经理核对。

#### writer 的标准 runqemu 同步回复（2026-12-13）

- `book-yocto / writer` 已按用户通读意见更新 `D:/book-yocto/yocto/task08-7-集成U-Boot：让板子_会启动_.md`。工作树 blob 从 `618d7b6e0572ef2f0178a03a1f77b948c69760aa` 更新为 `6e3ea3fe57756dbd75b783ea1c287db4f7fc7306`，文件 SHA-256（CRLF）为 `e8ea498e7e4b51d98a3e6b1526c6fc8b9fef9c3fd70924d1b2901fd985ea8170`。原分支未提交，复核请读工作树。
- §7.1.1 只换短提交，§7.1.2、§7.2～7.4 和小结同步五项文件与启动方式。只读核对工程 `437d95c80dcbde48bee4c9749cf14ec9cd80200a`，§7.4.4 四段代码与 `u-boot-image.bb` 原文一致。§7.5 给出单目标构建和标准 `runqemu`。原 R7-003～006 回复涉及的旧启动脚本、四目标统计和调试读回只适用于原版本。
- 已核对[新归档](artifacts/work-records/t020-chapter7-runqemu-raw-20261213.tar.gz)的变量、任务图、容量检查、配置、实参、串口、QMP 复位与退出。普通入口为 `bitbake u-boot-image`，本机实测带 `-R` 屏蔽旧追加，原构建目录 1513 项中 1491 项无需重跑。控制 DTB 拼接沿用上轮 `cmp` 证据，`final.log` 确认两份固件摘要未变。未加 `-R` 的直接构建、公开取件、空缓存首建及 BL33 交接仍待验证。
- 回读 735 行，六节顺序与标题不变，41 个围栏、9 个 Bash 块的 `bash -n`、配方内 Python 片段语法和 `git diff --check` 均通过。正文未检出旧脚本、旧提交、手工指定 QEMU 路径或旧构建统计。作者未重跑工程实验。

#### yocto-engineer 的 D-023 实际 BL33 交接与工程复验（2026-12-13）

- 署名 `book-yocto / yocto-engineer`。按用户确认的 D-023 及项目经理“第 7 章承接第 6 章的 BL33 交接”实施，工程主线通过。OPC 起点 `feature/book-yocto/t-020-chapter7-review@d94d6c9c0b41f110f742a8fa52c014ae3bb788b1`，书稿工作树第 7 章 blob `87131c7d0515efb1c388a94049a1b64d9777a5ab` 是交接时的旧路线输入，未改正文和 `debug.log`。原独立验证保留历史用途。
- `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-020-chapter7-review` 从 `437d95c80dcbde48bee4c9749cf14ec9cd80200a` 本地提交至 **`0263eb2bce797aadda88712dfe9253a00aa033b2`**，树 `3145a5849074f9d7333257faf0dbc74315386399`。删除独立 ROM 汇编、配方和 `u-boot-image.bb`。相对 `chapter6` 的五处变化见 `commit.log`。保留原四份 TF-A 补丁与 U-Boot 第一份板级补丁，分别追加 `0005-plat-tiger-boot-bl33.patch`、`0002-arm-tiger-reserve-tfa-memory.patch` 并更新两份机型追加。原 `recipes-core/images/tfa-image.bb`、QEMU 和机型均未改动。第一份 U-Boot 补丁保留历史文件名中的 `standalone`。
- 隔离开发目录为 `tiger:/home/oops/workspace/build/t020-bl33-1213/`（下称 E）。从持久源码已提交版本导出完整源码，E 下仅将涉及的板级文件纳入辅助 Git 记录。`tfa/` 基于 `7764393687c60ef486af3b53dd4a370e77f66076`，`plat/tiger` 起点与原正式应用四补丁的树相同，增量 `786928f… → faafbdb… → 467b12b4b31c113734128906991bca69fb46fcf0` 合并导出第五份补丁。`uboot/` 基于 `9b3865d1ef1efe1b993537d6178126bae32a58f7`，增量 `41a7f6a… → c1cb02bc8b2149c62bc2aff53612c0396deb9c8a`。正式配方重放后逐文件比对通过。原 TF-A 工作树 `plat/tiger/include/plat_def.h` 两处注释删除按文件及差异摘要核对未动。两棵持久源码均未提交。本轮未给 TF-A、U-Boot 启用开发态覆盖。
- 平台实现。BL1/BL2 只接受三种指定 UUID 各一次及结束项，检查非空、区间不重叠、镜像上限、FIP 窗口、结束偏移和尾字节读回。BL2 在原 MMU 布局上加 `MT_NS` 可写区 `[0x48000000,0x4a000000)`，按 BL31、BL33 描述符装载，传递双节点参数链。BL31 检查 BL2 参数范围与对齐、类型、版本、长度、镜像及入口、目标状态和链尾，在常驻区复制 BL33 入口信息，开启 EL3 MMU，走 TF-A 标准运行时和非安全上下文退出。单核平台的 PSCI 操作表无电源操作回调，未引入 GIC 或多核模型。

##### 构建与入口

- Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`，meta-arm `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`，BitBake 2.8.1，poky 5.0.20，`MACHINE=tiger-aarch64`。TF-A 2.10.4 的 `SRCREV_tfa=569e16caad976a0684147da1ecc6333fd9b7f813`，U-Boot 2024.01 的 `SRCREV=866ca972d6c3cabeaf6dbac431e8e08bb30b3c8e`、`tiger_defconfig`。见 `*.vars` 及 `graph/task-depends.dot`。机型设置 `TFA_UBOOT=1`，meta-arm 实际引入 `trusted-firmware-a:do_compile → u-boot:do_deploy`，传入 `PLAT=tiger DEBUG=1 BL33=/home/oops/workspace/build/tmp/deploy/images/tiger-aarch64/u-boot.bin`。单目标依赖还包括 TF-A 部署和 `qemu-helper-native:do_addto_recipe_sysroot`。
- 主目录仍有第 4 章 QEMU 覆盖，沿用临时文件 `/home/oops/workspace/build/conf/chapter7-qemu.conf`，内容仅 `BBMASK += "/build/workspace/appends/qemu-system-native_8[.]2[.]7[.]bbappend$"`。仅在文件名空闲时临时链接，结束后已解除。无此覆盖时普通入口是 `bitbake tfa-image`，此处保留本机实测的 `-R` 命令。

```bash
source /home/oops/workspace/poky/oe-init-build-env /home/oops/workspace/build
bitbake -R /home/oops/workspace/build/conf/chapter7-qemu.conf tfa-image
runqemu /home/oops/workspace/build/tmp/deploy/images/tiger-aarch64/tfa-image-tiger-aarch64.qemuboot.conf nographic nonetwork
```

- `ub1.log` 的 U-Boot 先行构建 1082 项中 1059 项无需重跑。TF-A 首次链接因固定版本未定义 `IS_ALIGNED` 失败，退出 1（`tf1.log`、`tf1-compile.log`）。改为 C 取余检查后 `tf2b.log` 构建并启动成功。加入 FIP 总长检查并移除独立路径后 `candidate.log` 为 1515 项中 1498 项无需重跑，正式编译部署成功。提交后 `final.log` 同一单目标 1515 项均无需重跑，以上成功命令退出 0。使用已有下载和 sstate。

##### 同一次启动、装载与交接

- 见 `artifacts.log`、`toc.log` 和 `normal.argv.json`。标准入口用同树 `tmp/work/x86_64-linux/qemu-helper-native/1.0/recipe-sysroot-native/usr/bin/qemu-system-aarch64` 8.2.7，实参有 `-bios …/bl1-tiger.bin`、`-machine fip=…/fip-tiger.bin`、`-machine tiger -accel tcg -cpu cortex-a53 -smp 1 -m 1024`，无 loader、内核、外部 DTB 或 rootfs。BL1 为 24069 字节，SHA-256 `912af1d3a5e8fa479a65fd2eb4356ceb325831cbb8417807641644d60ec7c741`。FIP 为 230538 字节，SHA-256 `80efc0f429c2bcb6fc7578d15279227f9e8c0a327846d17510767b8246410cbf`。配方源树的 `tools/fiptool/fiptool info` 和 `unpack` 后三个条目分别与部署件 `cmp` 一致，结束偏移 `0x3848a` 正好是文件长度。

| 条目 | FIP 偏移 | 字节 | 入口及实际状态 |
|---|---|---:|---|
| BL2 `tb-fw` | `0xb0` | 20993 | `0x40100000`，安全 EL1h |
| BL31 `soc-fw` | `0x52b1` | 28785 | `0x40400000`，EL3h |
| BL33 `nt-fw` | `0xc322` | 180584 | `0x48000000`，非安全 EL2h |

- `u-boot-nodtb.bin` 的 180072 字节加 `u-boot.dtb` 的 512 字节与 `u-boot.bin`、解包的 `nt-fw.bin` 和首指令前的 DDR 内容完全相同，SHA-256 `871f21ccd8cee8ecc9778e09e09e5b230f5c3168e3dd996bebfeedffa4c17f44`。原样复用第 6 章启动配置，摘要 `8ffedd565251babf5047787d92b2ec7db7c4a28465f419516769172f95bedf01`。
- `normal.serial.log` 为未附调试器的一次连续串口。BL1 进入 EL3，经只读 `0x0a000000` FIP 取 BL2。BL2 在 EL1 依次读入 BL31、BL33，经 BL1 进入 BL31。BL31 初始化运行时并准备向正常世界退出，目标 `0x48000000`、SPSR `0x3c9`。随后直接出现 U-Boot 提示符，阶段间无复位。TF-A 保留 Cortex-A53 勘误 835769、843419、855873、1530924 的原有警告。串口 `version` 返回 `U-Boot 2024.01 (Jan 08 2024 - 15:37:48 +0000)`，`bdinfo` 见下项，`printenv bootcmd` 返回 `bootcmd=echo No boot media configured`，`run bootcmd` 打印 `No boot media configured` 后回到 `=>`，Ctrl+A 再按 x 退出 0。
- 另一次连续启动只附加 `qemuparams=-S -gdb unix:…`，见 `bl2.gdb.cmd/log`、`bl2.serial.log`、`bl2-readback.sha256`、`readback.sha256`。上电 PC=0、CPSR=`0x400003cd`，BL33 目标区全零。BL2 入口 CPSR=`0x3c5`。两次在 BL2 装载后回调 `0x401020d0` 断下，`SCTLR=0x8100f`。当 x0=3 时该区仍全零，当 x0=5 时已完整匹配 U-Boot。BL31 入口 CPSR=`0x3cd`、x0=`0x40106240`，BL33 字节保持一致。到达 U-Boot 首指令时 CPSR=`0x3c9`、`SCR_EL3=0x731`（NS 位为 1）、`SCTLR_EL3=0x30cd183f`，确认实际非安全 EL2h。所有阶段的镜像与 FIP 窗口均完成读回比对。
- `input-manifest.log`、链接 map 和 `bdinfo` 一致。BL31 含栈、BSS、页表的区间为 `[0x40400000,0x40411000)`。U-Boot 的控制树、RAM 基址和 MMU 映射排除 DDR 低 16 MiB，可用区为 `[0x41000000,0x80000000)`，显示 **1008 MiB**。初始栈从 `0x48000000` 向下，`board_init_f` 实测 SP=`0x47ffde70`。镜像向上至 `0x4802c168`，重定位地址 `0x7ffbd000`，控制树 `0x7fb9dbe0`，重定位后栈顶 `0x7fb9dbd0`，均与 BL31 常驻区分离。软件保留范围不能证明硬件安全隔离。

##### 反例与回归

- 沿用主目录 helper 直接指向独立 FIP 副本。缺 BL33、重复 UUID、零长、偏移重叠、越过窗口均在 BL1 报 `invalid FIP at 0xa000000`。截去最后一字节报 `FIP read aborted at 0xa038489 (ESR_EL3=0x96000010)`，首次截行保留，完整行见 `short2.serial.log`。均未到 BL2，Ctrl+A、x 的宿主退出码 0 仅表示正常退出模拟器。见 `negative.log`、`toc.log` 和各自的 `*.serial.log`。另用临时文件逐项调用配方内的长度判断，0、16777217 字节拒绝，1、230538、16777216 字节接受，见 `size.log`，此项只验证长度。
- 第 6 章回归。原 `build-t019-integrated` 已不在 tiger。先用本轮开始时保存的 BL1、FIP、原配置副本和主目录同一 helper，确认 `TIGER BL31: handoff 0x40106180, entry 0x40400000; stopping before runtime services`（`snapshot.serial.log`）。另将 `chapter6^{}=75875ec9c4c9cbfc49f56f5e831e543aa27a479f` 导出到 E 下 `ch6/meta-tiger`，在 `base6` 离线复建。复用既有下载、sstate 及已核实的 uninative 加载器，未登记 devtool workspace，`TFA_UBOOT=0`。BL1、BL2、BL31、FIP 均与开工前主目录快照一致，两项 FIP 为 49634 字节，SHA-256 `c166c9a8a58f868070237bcd0e58fe16c250038ea83d093737e0527cf8f90d47`。本次验证第 6 章标签与启动行为，未声称与过往 `a58b5f59…` 发布二进制字节一致。隔离构建 1382 项中 1351 项无需重跑，同目录 QEMU helper 也复现早期停驻并退出 0（`base6-retest.serial.log`）。
- 另在 E 下 `reader` 以主目录配置副本去掉工作区层，沿用上述离线下载、sstate 及宿主加载器配置。先执行 `bitbake --setscene-only tfa-image` 和干跑检查，等第 6 章隔离构建完成后复用 QEMU 缓存，实跑不带 `-R` 的 `bitbake tfa-image`，1515 项中 1489 项无需重跑，退出 0。BL1、BL2、BL31、FIP 和 U-Boot 与主目录逐字节相同。标准 `runqemu` 在该目录自己的 helper 上再次到达 U-Boot 并完成四条命令。
- 两个新目录首次启动均超过取证程序 5 秒的进程发现时限。第 6 章超时遗留的 QEMU 已按确切父子 PID 和 argv 单独退出（`orphan-check.log`）。延长取证等待后两组均通过。缓存恢复可能只准备了 helper，缺少启动配置中 `tfa-image` 自身的 `recipe-sysroot-native` 时，固定版 `runqemu` 尝试 `bitbake -e None`，提示 `Nothing PROVIDES 'None'` 后通过 `virtual/kernel` 回取环境，实际没有传入内核。主目录未出现此提示。隔离 reader 单独执行 `bitbake -c prepare_recipe_sysroot tfa-image` 后复测，提示消失且串口退出 0。见 `reader-retest.stderr.log`、`reader-helper.log`、`reader-ready.stderr.log` 与 `reader-ready.serial.log`。
- [原始证据](artifacts/work-records/t020-chapter7-bl33-raw-20261213.tar.gz) 与 E 下同名归档 SHA-256 均为 `49ba7d73079394d4278db7d118e1033080f4e9fd45197f3a575e071fb2ad3a87`。主要入口为 `commit.log`、`final.cmd/log`、`artifacts.log`、`normal.cmd`、`normal.argv.json`、`normal.serial.log`、`bl2.gdb.cmd/log` 和 `end.log`。源文件与追加文件通过空白检查，外层 Git 将补丁上下文前缀空格及邮件格式尾部分隔符标为警告，原始提示见 `patch-context.log`。未改动无关源码、配置或缓存策略，主部署目录已无原独立 ROM 和专用启动配置。保留 E 下的隔离输出、源码与取证文件。
- 工程工作树干净，`main`、`chapter6^{}`、本地 `github/main` 均仍为 `75875ec…`。未合并、发布或打标签。OPC 仅追加本节与证据，未提交。未验证公网冷取件、空 sstate 首建、硬件安全隔离、PSCI 电源操作、GIC、SMP、存储或 Linux。请 writer 同步工程版本与文件树，移除本章独立 ROM、预装和阶段间复位的描述，用正式串口、FIP 目录、非安全入口与 1008 MiB 可用 RAM 重写对应示例。

#### writer 的 D-023 正文同步与自查（2026-12-13）

- 署名 `book-yocto / writer`。按用户通读意见和 D-023 修订 `D:/book-yocto/yocto/task08-7-集成U-Boot：让板子_会启动_.md`。书稿 `feature/t-020-chapter7-review@1e9d98d4617f049470cc5fb6b22659588639f822`，工作树正文 blob 从 `87131c7d0515efb1c388a94049a1b64d9777a5ab` 更新为 `e8e6c9cf2b7c8d2109b5e432987c1d64b5352c79`，CRLF 文件 SHA-256 `c531145f8a45e7c213943fc6b2b52172e6ecc9f256d08e821a42f0499bed534d`。已保存，未提交，待复核。
- R7-001～004。只读核对 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-020-chapter7-review@0263eb2bce797aadda88712dfe9253a00aa033b2`、`chapter6` 与 `main` 的 `75875ec9c4c9cbfc49f56f5e831e543aa27a479f`。§7.1.1 沿用三条查询，仅更新本地短提交。§7.1.2～7.2 核对四新增一修改、两份 U-Boot 补丁、TF-A 第五份补丁和整包长度检查。§7.5.1～7.5.3 直接查询三份实际配方，按 `*.cmd/vars` 和 `graph/task-depends.dot` 解释依赖。普通命令统计仅取自 `reader-build.log`（无开发覆盖，已有下载、离线共享状态及事先缓存恢复，1515 项中 1489 项无需重跑）。主目录保留第 4 章覆盖，实际按 `final.cmd` 带 `-R`，`reader-helper.log` 核对五份产物一致。缺配方 sysroot 后的处理只对应 `reader-retest.stderr.log`、`reader-prepare.cmd` 和 `reader-ready.stderr.log`。
- R7-005～007、A7-001～003、Q7-001～004。章首、§7.3～7.6 已按实际 BL33 交接改写。上电从地址 0 进入 BL1，BL2 装入两份镜像并通过 SMC 交回 BL1，BL1 进入 BL31，BL31 准备非安全上下文，经 `ERET` 进入 BL33。无额外复位。按 [BL33 归档](artifacts/work-records/t020-chapter7-bl33-raw-20261213.tar.gz)（已核 SHA-256 `49ba7d73079394d4278db7d118e1033080f4e9fd45197f3a575e071fb2ad3a87`）的 `artifacts.log`、`toc.log`、`normal.argv.json` 对照实际源码树 `fiptool`、三项 FIP、控制 DTB 与启动实参。§7.5 的 53 行串口摘录依序匹配 `normal.serial.log`，§7.4.1 的两行同源。另以 `bl2.gdb.cmd/log`、两份读回摘要和 `input-manifest.log` 核对装载前后字节、非安全 EL2h、初始栈与重定位。`base6-retest.serial.log` 仍到早期停驻。历史独立启动和复位验证不再作为本章证据。
- R7-008。回读确认 880 行，H1/H2/H3 分别 1/6/20 个，20 处不同章节引用有对应标题。52 个围栏块配对，10 个 Bash 块逐块及串联 `bash -n` 通过，23 段代码与固定工程配方、补丁及其依次应用的结果匹配。等宽图逐行 77 列，旧入口和旧统计无残留，书稿 `git diff --check` 通过。第 8、9、10、16 章和附录 B 的旧回指仍留相应章节核验，第 10 章另需区分本章已完成的交接和存储介质上的启动。本轮只读核对既有实测，未重跑构建或 QEMU，未验证公开 `chapter7`、空缓存首建、硬件隔离、存储或 Linux。其他章节、工程和 `debug.log` 未改动。

#### writer 的 D-023 通读修订回复（2026-12-13）

- 署名 `book-yocto / writer`。第 7 章工作树稿由 `e8e6c9c` 更新为 blob `335be330fdb5cf27fca4e40efcc94cb9a359e5b7`。章首承接第 6 章停驻处，§7.3.4 改为相关配置节选，§7.4.1、§7.4.4 聚焦 BL31 通过 `ERET` 进入 U-Boot，§7.5.5 精简说明。已通查并移除复位话题。
- 六节及所有 Bash 命令保留，52 个围栏块、77 列等宽图、10 个 Bash 块语法和 `git diff --check` 通过。§7.4.1 与 §7.5 的摘录均已对照 `normal.serial.log`。未重测、未提交，待复核。

## T-021：第 8 章《集成 Linux Kernel》通读稿

- 负责人：project-manager 协调，architect 核对接口，qemu-engineer 负责模型，yocto-engineer 负责集成和实验，writer 修订原稿，reviewer 独立审校。
- 状态：completed。已按 [D-026](DECISIONS.md#d-026第-8-章接通-gic-和架构定时器) 和 [D-027](DECISIONS.md#d-027第-8-章用-reserved-memory-保留-tf-a-内存) 接通 GIC、架构定时器并为 TF-A 保留内存。按 [D-028](DECISIONS.md#d-028第-8-章统一-u-boot-和-linux-的内存描述) 统一两份设备树的内存描述。按 D-029 衔接修订后的第 7 章。第 8 章通读稿按 [D-030](DECISIONS.md#d-030第-8-章本轮审校通过第-9-章暂缓) 通过本轮用户审校。定稿与发布另行跟踪。
- 授权来源与日期：2026-12-14 用户确认第 7 章整体结构可用，细节仍在通读，要求先按同样的章节结构和风格更新第 8 章。此项不代表第 7 章定稿。
- 目标与范围：承接第 7 章的 U-Boot 提示符，依次组织准备工程、配套增量、配置与设备树、内核交接、构建与核验、小结。核对 `virtual/kernel`、`Image`、Linux DTB、模块和可观察的启动阶段，清除旧仓库与占位输出。串口和构建按已验证的范围写明。
- 输入与依赖：第 7 章工作树 blob `335be330fdb5cf27fca4e40efcc94cb9a359e5b7`、第 8 章旧稿 `9d97fb18a2a2528d727d654ef06c63b2a5eb8661`、[T-020](#t-020第-7-章集成-u-boot配套工程实测与审校)、[D-010、D-013、D-017、D-018、D-023](DECISIONS.md)、A-002 §5、A-003 第 8 章与 X-1、A-004 v0.5、A-005 v0.2。
- 前期修订范围与分支：本章最初为第 7 章通读期间相邻章节的书稿预修，沿用当时的 OPC `feature/book-yocto/t-020-chapter7-review`、书稿和配套工程的 `feature/t-020-chapter7-review`，不另起一轮功能开发。OPC 目标 `project/book-yocto@0cb0e18227140226b6dde653837e3a3dc756785b`，书稿目标 `main@1e9d98d4617f049470cc5fb6b22659588639f822`。配套工程目标为 `main@75875ec9c4c9cbfc49f56f5e831e543aa27a479f`。2026-12-16 按用户要求与第 7 章分开提交并快进合并，`yocto/debug.log` 未纳入提交。
- 优先级：按本次通读意见先行修稿。
- 完成条件与确认方式：交付六节可通读正文，核对前后衔接、可运行命令、输出证据、代码块和节号。未覆盖项如实记录。正式配套交付、真实环境复核及用户确认另按定稿要求跟踪。
- 进展：已按 [D-024](DECISIONS.md#d-024第-8-章用独立配方构建官方-linux-66) 加入独立配方和板级文件。当前书稿和 12 月 16 日合入版本的区别见[首轮统一修订与复核](#第-8-章首轮统一修订与复核2026-12-17)。
- 成果物仓库合入后的最终提交：书稿 `D:/book-yocto` 的 `main@f4818dc90b49de6c8d3b62e8f2398c70fcbb6bf5`，工程 `tiger:/home/oops/workspace/meta-tiger` 的 `main@cd5b9aec2f90cb08def313fe0edf9358538ae80c`。2026-12-27 已核对本地与 GitHub，均与 [WORKSPACE.yaml](WORKSPACE.yaml) 一致。
- 2026-12-16 历史基线：书稿 `beab19cf7c19823e1c0500893898ff6cf37c0df0`，工程 `e056d4b039c1ffb43f636168dec682e7a4ca0323`。
- 旧版合入验证：第 8 章内核增量独立于当时的 `chapter7`。整理后文件树与原版本一致。四份补丁在临时副本重放后 17 个文件逐字节一致。离线运行 `bitbake` 核对 `tfa-image` 和 `linux-tiger`，1720 项任务均无需重跑。BL1、FIP、U-Boot、内核和设备树五个部署文件的摘要与实验记录一致。
- 前期证据：[第 8 章通读稿与实验记录](artifacts/README.md#第-8-章书稿与内核实验)。12 月 15 日的架构定时器故障和 12 月 14 日的隔离实验只作历史记录。
- 当前稿：`11931fe`，上游为[第 7 章修订版](#第-7-章同步-u-boot-预留内存2026-12-26) `dbf833c`。本轮两处意见已处理。第 9 章等用户明确通知再启动。后续各章的旧引用留各章修订时处理。
- 更新日期：2026-12-27。

### 第 7 章与第 8 章合入与标签核对（2026-12-27）

- project-manager 按用户要求在 OPC 的 `feature/book-yocto/t-021-chapter8-review` 更新版本索引。目标 `project/book-yocto` 的基线为 `0acd82ed5c65bbdfb5767c3a52c5b09e4dbc65a3`。两处成果物来源分支均为 `feature/t-021-chapter8-review`，均已快进合入各自的 `main` 并推送，本轮均无新增合并提交。
- 书稿从 `beab19c` 依次合入 `049c1f5`、`f4818dc`。第 7、8 章文件的 Git 对象分别为 `dbf833cb4ed8811f6ad0f429fb98c205b903dbc1`、`11931febadb8b52b2af68b6e5c753fe45dec8991`。仅两章正文有变化，`yocto/debug.log` 仍未跟踪。
- 工程在 `e056d4b` 上重放 U-Boot、QEMU 和 Linux 三条功能提交，依次为 `3009339`、`c99d01d`、`cd5b9ae`。Linux 设备树补丁沿用实测版。变基前后文件树均为 `3076d94f3c41665e6aadae4b77194032eef92cc9`，已通过 `t021-init-system-1227/log/layer.sha256` 全量核对。
- 按 [D-031](DECISIONS.md#d-031第-7-章与第-8-章配套标签与版本基线) 核对本地与远程附注标签。`chapter7` 对象 `c54de1aec830c47f330814a4a9429c2f7f6e185f` 指向 `3009339`。与 D-029 独立快照相比，U-Boot 一致，标签另含早期 Linux 机型设置、配方、defconfig 和设备树补丁。`chapter8` 对象 `45599696170ca860de342fbe6e365416fd23f37a` 指向 `cd5b9ae`。两个标签之间仅有 QEMU 追加文件、QEMU 第三份补丁和 Linux 设备树补丁三处差异。
- 后续通读时核对 §8.1.2。正文的“新增四个文件，修改了机型配置和 QEMU 追加文件”以第 7 章独立快照为起点。读者直接比较两个公开标签会看到三处变更。本次只更新项目记录，书稿保持已合入的版本。
- 此次核对覆盖已发布的引用、文件和既有实测证据，未重跑空缓存首建。OPC 仅在当前功能分支提交，未合入长期分支或清理分支。

### 第 8 章整理 QEMU 设备初始化和镜像头示例（2026-12-27）

- 用户要求将 CPU、UART 等设备的创建过程封装成函数，并对齐 §8.4.2 中 `Image` 头的行尾注释。沿用 T-021 现有分支和 D-026 的接线，保留 D-027 至 D-029 的内存布局。
- qemu-engineer 在持久源码 `8a83fcc` 上整理 `hw/arm/tiger.c`，保留 `tiger_create_gic()`，把 CPU 和 PL011 的创建分别提取成函数。同步更新配套工程的 QEMU `0003`，重放三份补丁并做模型回归。
- yocto-engineer 接手新补丁，经正式配方构建，用标准 `runqemu` 核对串口、定时器中断和 Linux 启动位置。writer 根据通过验证的版本同步 §8.3.5，§8.4.2 仅调整空白。项目经理串行协调并复核版本和结果。
- 用户确认条件：以上两处修改完成后，第 8 章本轮审校通过。按用户随后指示，第 9 章暂不启动，等用户明确通知。
- 已核实 qemu-engineer 的持久源码提交 `0ce02cfc0fe0b347ddf1844bddba091b0c036ab6` 和配套工程累计补丁 `recipes-devtools/qemu/files/0003-arm-tiger-wire-gicv2-and-timers.patch`，SHA-256 `5faa648649b7dfacaf6381d259a6149d5eef1dbbdce4a8223f5c459ccd033ee1`。从 `567c58e` 顺序重放三份补丁后文件逐字节相符。重构前后固件串口一致，冷启动及复位共 10 次中断、8 项异常输入均通过，见 `tiger:/home/oops/workspace/build/t021-init.Kb6GZd/` 中的 `comparison.log` 和 `replay.log`。
- yocto-engineer 正式增量构建与系统回归通过。已核对 `tiger:/home/oops/workspace/build/t021-init-system-1227/` 中的 `build.log`、`log/versions.log`、`log/verification.log`、串口和跟踪记录。1851 项任务全部成功，1830 项无需重跑。标准 `runqemu` 启动的 QEMU SHA-256 为 `210dfd3eb05d5007fc39f518480e85b040847467c69d3c5fc3858bc9d158b9fa`。五次启动正常退出，物理定时器中断 61/61 和 62/62，释放的 235792 页无一与 TF-A 预留区重叠，普通串口接管后到达预期的 VFS 停止点。§8.4.2 的镜像头字段未变。
- writer 完成 §8.3.5 和 §8.4.2 的修订，工作树 blob 由 `c9fc8d3c9d421b9d6cf0dfd333e9cefc8830bea6` 更新为 `11931febadb8b52b2af68b6e5c753fe45dec8991`。project-manager 已比对新旧正文。三次调用与 `hw/arm/tiger.c` 一致，GIC 的 12 条说明保留。10 行汇编的指令、操作数和注释分别从第 5、13、33 列起，原注释与指令未变。其余小节无改动。
- 通读稿完成，用户确认条件已满足。修订完成时仅在 QEMU 持久源码追加本地提交，三个项目仓库当时尚未合入。后续发布见上方合入记录，公开取件和空缓存首建留待定稿核验。第 9 章未启动。

### 第 8 章统一两份设备树的内存描述（2026-12-26）

- project-manager，2026-12-26。按 [D-028](DECISIONS.md#d-028第-8-章统一-u-boot-和-linux-的内存描述) 接续本轮工作，沿用 D-027 同一分支与在途版本。已复核工程 `feature/t-021-chapter8-review@f8c3362`、`main@e056d4b` 和上次三份文件摘要，`sources/u-boot` 为 `devtool@9b3865d` 加既有改动，Linux 源码已有 D-027 改动。书稿当前实际工作树 blob `3612bc15f51aa08a14c382bb5157c7141a0ffe59` 与上次索引有差异，保留用户最新通读修改，禁止整章回退。
- yocto-engineer 仅在第 8 章现有工程内同步修改 `sources/u-boot` 和 `meta-tiger` 补丁，使控制树和 Linux 树对 1 GiB 物理内存及 TF-A 的 16 MiB 区域描述一致。实际启动时从控制树取得预留区并排除，核对 DRAM、bank、MMU、重定位、LMB、Linux 入口及低端保护。保持第 7 章历史、既有 Linux 预留机制、非任务文件不变，不提交、不推送。
- 原构建目录正式 BitBake 构建及标准 runqemu 验证。核对 FIP、BL33、控制 DTB 与工作 FDT，证明两棵树均为全 DDR 加预留区，U-Boot 和 Linux 的分配不会覆盖 BL31。复核普通串口、GIC 和定时器、VFS 停止点。证据存虎机新目录，保留之前各轮证据，仅记录所需摘要和教学示例。
- 工程通过并由 PM 核对后，writer 仅更新当前第 8 章，替换两棵树起点不同的旧说明，交代控制树与可用内存的区别。更新相关代码、地址、尺寸、命令、示例与小结，保留此前无关修改。

#### 控制设备树验证和通读要求

- project-manager 核对 yocto-engineer 实施和验证结果，2026-12-26。工程通过。U-Boot `arch/arm/dts/tiger.dts` 与 `board/emulation/tiger/tiger.c` 改动整合进原第 8 章 `0003-arm-tiger-preserve-linux-memory-node.patch`，SHA-256 `2a5cad9d54651c2cf91c5e522a54f08a2973865c6eda794970a88544ccf43461`。保留关闭内存回写的配置。前两份补丁和 Linux 工程未改。BitBake 1851 项全部成功，其中 1832 项无需重跑。
- 两份设备树均声明 1 GiB 及相同的 TF-A 预留区。U-Boot 从控制树校验范围，设置 gd，沿用默认的 `dram_init_banksize()`。重定位前后 DRAM bank 都从 `0x41000000` 开始，容量 1008 MiB。EL2 页表 505 个有效叶描述符均未映射预留区，LMB 记录低端预留。10 组异常配置均在重定位前停止。Linux 入口 FDT 和 D-027 逐字节相同，释放的 235792 页与保留区重叠 0 页，物理定时器中断 37/37、35/35，普通串口正常，到达预期的 VFS 停止点。
- 实测记录在 `tiger:/home/oops/workspace/build/t021-control-1226/log/`。PM 就地核对工程、`mmu-check.log`、`pages-check.log`、`check-irq.log`、`edges.log`、`normal.serial.log` 与 `final.entry.dtb`，校验清单通过。FIP 230074 字节，BL33 为 180120 字节，区间上界 `0x4802bf98`。控制树位于 `0x7fb9db40`，文件与头部长度 `0x290`（656 字节），`bdinfo` 的 `fdt_size` 为对齐后的 `0x2a0`（672 字节）。Linux DTB 仍为 1336 字节。
- 用户在工程验证期间提出去掉 §8.3.6。writer 在本轮统一删除独立小节及其交叉引用，§8.5.2 仅按本次真实执行的任务说明构建，保留此前配置列表与 GIC 说明。

#### 控制树更新与小节精简

- project-manager，2026-12-26。工程实测通过后，writer 更新工作树书稿至 `018dfe08589bcfc1f3fffa13a543ff06ff59af2b`。§8.3.4 用同一段 DTS 说明两个内存节点及 U-Boot 可用范围计算，§8.5.6 分别查看控制树和工作树，§8.4～§8.6 同步 FIP、BL33、控制树及教学示例。删除 §8.3.6 及原回指，§8.5.2 对应本次 U-Boot 与 TF-A 构建日志。
- 作者自查标题、章节引用、代码块、命令、输出及之前的通读意见。PM 核对当前工作树版本、内存与镜像地址、旧数值和删节引用。未改第 7 章或已发布标签，不改变通读状态。

### 第 8 章按代码顺序说明 GIC 初始化（2026-12-26）

- project-manager，2026-12-26。按用户确认的文字，writer 将 §8.3.5 首个 `tiger_create_gic()` 代码块后的三条说明改为十二条，逐项说明设备创建、属性设置、初始化、寄存器映射与中断接线。已核对其余内容与 `5f2a3f6` 一致，当前书稿工作树 blob `1b18b4ef4e1ed63477cfbe10e8a3e07da36a9715`。

### 第 8 章为 TF-A 保留内存（2026-12-26）

- project-manager，2026-12-26。按 [D-027](DECISIONS.md#d-027第-8-章用-reserved-memory-保留-tf-a-内存) 接续本章。OPC `feature/book-yocto/t-021-chapter8-review` 与目标 `project/book-yocto` 同为 `0acd82e`，书稿 `feature/t-021-chapter8-review` 与 main 同为 `beab19c`，书稿工作树 blob `6ac72f5a9eb75844764e8abaa65e600b257fe56d`。工程通过实测前不改书稿。
- 版本核对。PM 已确认 `tiger:/home/oops/workspace/meta-tiger` 当前同名成果物分支 HEAD 为 `f8c3362`，main 和 github/main 均为锁定的 `e056d4b`。现有工作树含 main 的机型、配方、defconfig 和已验证的第 8 章三处变化，三份变更摘要匹配 12 月 22 日归档。按现有工作树接续这轮修改，保留分支、索引、用户文件及同任务未提交修改，不更改历史。正式合入前需另行对齐分支。独立 Linux 源码为 `85fa6f8a`，U-Boot 的 devtool 源码有第 7 章既有修改。
- yocto-engineer 负责在原目录更新 `sources/linux-tiger` 和 `meta-tiger` 中的 DTS 补丁，按需同步 U-Boot 源码及板级配置补丁。沿用 `/home/oops/workspace/build`、官方 Linux 6.6、BitBake、标准 `runqemu`，验证配方实际构建，无外部源码替代。保留其他源码和旧证据，不提交、推送或合入。
- 验证要求。核对两棵源码和部署文件，检查 U-Boot 的内存修正开关及实际影响；核查 `bdinfo`、工作 FDT、内核入口收到的最终 FDT、内核识别的 16 MiB 保留区及未被纳入普通可分配内存的证据。保留 BL31、U-Boot、GIC、定时器、普通串口和缺根文件系统时的 VFS 停止点。保存本次命令、日志、文件版本、DTB 长度、地址、内存和示例结果等可复查的证据，交 PM 核对。
- writer 在 PM 核对实测通过后，更新 §8.3.4 及所有受影响的工程说明、内存图、构建核对、串口输出、示例和小结。核对前后章节和实验结果，保留其他通读意见。PM 维护记录和索引。

#### 工程验证与交稿依据

- project-manager 核对 yocto-engineer 实施与实测结果，2026-12-26。工程通过，交 writer 修稿。已更新 `sources/linux-tiger`、`sources/u-boot` 的板级文件及 `meta-tiger` 工作树。Linux 设备树补丁 SHA-256 为 `1275a79873225d97101383d20b814ec5809c480854a695ef22f6fef2004cde66`，U-Boot 追加文件为 `b9a8c5db954de8e2de9e5d5810ba66082041345d025fa1666c54c8a062496021`，新增 `0003-arm-tiger-preserve-linux-memory-node.patch` 为 `85e81a835649623e46211ca9b882f51d85d6286455813bd5eaf19f40bdb2eee1`。补丁重放与持久源码、正式构建树一致。BitBake 2.8.1 共 1851 项全部成功，1804 项无需重跑，无有效 EXTERNALSRC。BL2、BL31 和 U-Boot 控制设备树保持原样，FIP 229746 字节，其中 BL33 与部署文件一致，179792 字节。
- 对照。原 U-Boot 在 `booti` 后把 Linux 的内存节点改成从 `0x41000000` 开始的 1008 MiB。仅在 tiger_defconfig 禁用 `CONFIG_ARCH_FIXUP_FDT_MEMORY` 后，`bdinfo` 仍为 1008 MiB。Linux 入口 `0x42000000` 处从 X0 指向的 `0x7fb95000` 读回最终 FDT，确认 1 GiB 与 16 MiB 保留区均在。部署 DTB 1336 字节（`0x538`，SHA-256 `732733f44012c89dbbf3f57d36529b0770653f3b3efcd924672ddb14be6fc642`），搬移缓冲区 `0x3538` 字节，末字节 `0x7fb98537`，入口 FDT 总长 4096 字节。
- 验证。PM 已复核 `log/before.entry.dts`、`final.entry.dts`、`final.gdb.log`、`normal.serial.log`、`pages-check.log` 与启动、IRQ 记录。低 16 MiB 的 memblock 标志为 0x4，其余 1008 MiB 为 0。启动时实际交给页分配器的 252 批共 235792 页，最低地址 `0x41000000`，与预留区重叠 0 页。串口 `943168K/1048576K`。两轮物理定时器中断 176/176、89/89。普通串口接管，六次新固件启动均到达本章预期的 VFS 缺少根文件系统停止点。未验证用户空间。
- 实验目录 `tiger:/home/oops/workspace/build/t021-reserved-1226/`，原始结果在 `log/`，归档 `t021-chapter8-reserved-memory-raw-20261226.tar.gz` 的 SHA-256 为 `1b974c2e368dcc95c7b92e8f827e4d706f5aa5f383131417e11d650f67f27cd4`。自动审批未授权把完整日志归档复制到 OPC，原地保存并复核。书稿只取教学所需示例。

#### 通读稿更新

- project-manager，2026-12-26。上述验证通过后，writer 更新第 8 章至工作树 blob `5f2a3f657d656ff6ba1ec71f523f8ee2036a02ba`。§8.1.2 列出相对第 7 章的八个工程文件，§8.3.4 说明完整 DDR、预留区、BL31 常驻和虎板禁用内存回写的依据，§8.4～§8.6 更新重新打包的 FIP、设备树搬移、内核交接和启动示例。
- 作者核对了 76 行 DTS、22 个 Bash 代码块、12 条 U-Boot 命令与实测记录。PM 复核版本、内存和地址表、控制设备树、内核日志、首批页帧、启动终点和工作树差异。保留用户通读状态。书稿、配套工程和本轮 OPC 记录均未提交、未推送。未作公开版本取件或全新构建目录的独立复现。

### 第 8 章通读时改写 §8.3.4 开头（2026-12-26）

- project-manager，2026-12-26。按用户两次通读意见，writer 从第 7 章的控制设备树引出 Linux 所需的中断控制器类型和接线，并分段说明 DTB 部署与交接。已核对此节开头以外的内容不变，当前书稿工作树 blob `6ac72f5a9eb75844764e8abaa65e600b257fe56d`。

### 第 8 章通读时精简 §8.3.3（2026-12-26）

- project-manager，2026-12-26。按用户意见，writer 删去 §8.3.3 末尾重复说明部署文件名为 `tiger.dtb` 的一句。已核对其余内容逐字节不变，当前书稿工作树 blob `ad526551f50c356038a2e7197e763a2a1bf7bc8a`。

### 第 8 章 Linux 持久源码（2026-12-26）

- project-manager，2026-12-26。用户要求将内核源码也放入 `sources`。沿用 D-013、D-024、D-026 及第 7 章持久源码的方式，由 yocto-engineer 在 `tiger:/home/oops/workspace/sources/linux-tiger` 单独保存可编辑的官方 Linux 6.6 和第 8 章设备树改动，与 `build/tmp/work-shared/tiger-aarch64/kernel-source` 核对。保留已有内容，不启用外部源码覆盖，不改变构建、配套仓库、书稿或其他源码目录。
- PM 核对时目标目录尚不存在。工程 `feature/t-021-chapter8-review` 的实际 HEAD 为 `f8c33620276366db018e0e69cc383b613e10bb25`，`main` 仍为 `e056d4b039c1ffb43f636168dec682e7a4ca0323`。当前 `recipes-kernel/linux/` 未跟踪，已逐项核对工作树配方及 defconfig 与 main 一致，DTS 补丁的 SHA-256 为 `2b93910467c7856256dfdc65224c142053389503888ee8e76bc18ccf2eeb0d4b`，与 12 月 22 日实验归档一致。仅从已核实的本机缓存和补丁导出，保留现有分支与工作树，后续工程操作前另核对版本差异。
- 已完成。yocto-engineer 在指定目录建立独立本地 Git 仓库，`feature/t-021-chapter8-review` 的两次提交依次为官方 Linux 6.6 发布包 `8ada130ddc55bfa178335faccdce3ec3d7cc316b` 和 tiger 板级补丁 `85fa6f8a394b12dbaa9e8642433cfa918ab23551`。核对原版 81,766 个条目与归档一致，打补丁后 81,768 个文件和符号链接与构建源码内容一致，未共用硬链接。构建树独有 11 个补丁管理及版本文件。
- PM 复核上述提交、工作树干净、无远端、补丁可反向检查，`arch/arm64/boot/dts/Makefile`、`tiger/Makefile` 和 `tiger/tiger.dts` 与构建树逐字节相同。未启用 `EXTERNALSRC`，未重新构建，未更改 `meta-tiger` 或书稿。

### 第 8 章通读时对齐配置项与说明（2026-12-26）

- project-manager，2026-12-26。按用户两次通读意见，writer 先将 §8.3.2 的说明改为 9 条（`d22be9d`），再将 §8.3.1 的说明改为 11 条。已逐项核对配置名、取值与顺序，代码块和其余正文不变。当前书稿工作树 blob `53538573d3a1c971b4a004c14a0e7803a0854629`。

### 第 8 章通读时精简模块说明（2026-12-26）

- project-manager，2026-12-26。按用户要求，writer 删除 §8.3.1 对内核模块和 `.ko` 文件的解释句，保留加载和卸载配置项的作用。已核对其余正文逐字节不变，书稿工作树 blob `072212a70922aea5ee5c33b2a018226d98ab4c04`。

### 第 8 章通读时调整 §8.3.1（2026-12-24）

- project-manager，2026-12-24。按用户意见，writer 将串口选 `y` 和回环块设备选 `m` 的原因分别移至对应配置项上方的注释，删除原段落。已核对 11 条配置和其余正文均未变，配套工程未改。书稿工作树 blob `2ee4bcee6a1c232aaf24cb6b02918c68203da8be`。

### 第 8 章通读时精简 §8.2（2026-12-24）

- project-manager，2026-12-24。按用户要求，writer 在 `23b87be` 上删除 §8.2.1 延后查询的提示句，再将 §8.2.3 的摘要核对和下载提示改为 `sha256sum` 命令上方的两行 Bash 注释。已核对两次修改均仅涉及指定内容，命令和示例输出不变。当前书稿工作树 blob `e1716147929c578895d1d4ca9facce9ece267a0c`。

### 第 8 章通读时精简 §8.1.2（2026-12-24）

- project-manager，2026-12-24。用户要求删除 §8.1.2 末尾从“在主机上核对这六条路径。”至“再回来看 Linux 源码和生成的配置。”整段。writer 在 `92f4b97641090b93141e1a5117903c115b09ba34` 上仅做这处删节，保留文件树和三条说明，检查后文无变量依赖，直接衔接 §8.2。沿用本任务分支和原实验记录。
- writer，2026-12-24。仅删去原稿第 45～68 行，保留目录树和三条说明，直接衔接 §8.2。后文无相应变量依赖，其余正文逐字节一致，`git diff --check` 通过。新工作树 blob `23b87beff076c80304903b3722b12d3b39607933`。

### 第 8 章接通 GIC 和架构定时器（2026-12-22）

- 授权及分支。用户要求直接补齐 GIC 和 timer，消除原故障并在本章说明。继续本轮 OPC `feature/book-yocto/t-021-chapter8-review`（目标 `project/book-yocto@0acd82e`）。成果物均为 `feature/t-021-chapter8-review`。书稿 `D:/book-yocto/yocto/task09-8-集成LinuxKernel：让板子_活过来_.md` 基于 `main@beab19c`，当前工作树 blob `ea2f5359c243e364cc1b3b66a661c7c54ca6e5d3`。配套工程 `tiger:/home/oops/workspace/meta-tiger` 由项目经理从干净的 `main@e056d4b039c1ffb43f636168dec682e7a4ca0323` 建立同名成果物分支。项目锁定版本与本地目标分支和跟踪引用一致。保留同任务在途变更、用户文件和 `yocto/debug.log`。
- 实施。按 D-013、D-015、D-023、D-024、D-026 串行在虎机实际开发验证，使用 `/home/oops/workspace/build` 和已有源码。architect 先依据 A-005 §3、§4 和锁定源码核对单核 GIC、计时器接口及验证方法。qemu-engineer 核对并在 `/home/oops/workspace/sources/qemu-system-native` 开发，保留历史，新增独立模型补丁交付到 `meta-tiger`。yocto-engineer 核对接口、登记补丁、补齐 Linux DTS 和必要配置，按需处理固件集成，去掉开发态覆盖后正式构建。模型问题退给原作者。
- 验收。标准 `runqemu`，沿用 BL1 → BL2 → BL31 → U-Boot → `booti` → Linux，保留第 7 章功能。验证 Linux 正确识别 GIC、架构定时器并通过时间初始化，另取真实中断投递与处理证据，记录后续实际停止点，保留命令、源码与产物版本、串口及复验证据。禁止用绕过故障、模拟日志或仅检查驱动配置代替运行验证。单核范围，不展开 NAND、多核或完整用户空间。
- 书稿与评审。功能通过后 writer 按 D-017、D-018 修订第 8 章，在 §8.3 说明接线及设备树，§8.5.8 用正常启动和验证替换故障分析。同步核准取件、构建、示例、交叉引用与小结。原稿的入口、文件数、长度、地址和输出仅可按新证据保留。以作者交稿的同一新版本，由 architect 核对中断及启动链，reviewer 独立审校改动与证据，任何修订须待同轮意见收齐。
- 每人按顺序在本节末尾、首轮统一修订标题之前追加本人署名记录，注明日期、依据、准确版本、范围、结果、未覆盖项和下一步。每次交接由项目经理核对，所有成员依次执行。工程和书稿均不合入、不发布。

#### architect 接口核对

- `book-yocto / architect`，2026-12-22。按 D-026、A-005 v0.2 §3～§4 只读核对`tiger` 的 `meta-tiger@e056d4b039c1ffb43f636168dec682e7a4ca0323`、QEMU 8.2.7 `9dc70a6e842049361fb0bd0c0e37a59fad497b5d`、TF-A 2.10.4、Linux 6.6.0。可交接，未改工程或书稿，未构建或实测。
- **交 qemu-engineer**。TIGER 在 Kconfig 选 `ARM_GIC`，保留单核 A53、EL3/EL2 和 24 MHz CNTFRQ。`TYPE_ARM_GIC` 取 `revision=2, num-cpu=1, num-irq=64`（含内部 32）。MMIO 0/1 与 Linux `reg` 依次为 GICD `0x08000000/0x1000`、GICC `0x08010000/0x2000`（含 DIR），输出 0/1 接 CPU0 IRQ/FIQ。见 `hw/intc/arm_gic_common.c:gic_init_irqs_and_mmio`、`hw/arm/virt.c:812–846`。
- 按 `arm,armv8-timer` 顺序列 `GTIMER_* → INTID / GIC 输入 / DTS`，`SEC → 29 / 61 / <1 13 0x104>`、`PHYS → 30 / 62 / <1 14 0x104>`、`VIRT → 27 / 59 / <1 11 0x104>`、`HYP → 26 / 58 / <1 10 0x104>`。本配置 PPI 输入为 `32 + INTID`，CPU0 高电平。PL011 `0x09000000` 合并输出 0 接输入 0（SPI0、INTID 32、`<0 0 4>`）。
- GIC 的 `has-security-extensions`、`has-virtualization-extensions` 均建议关闭，Linux 启用复位 Group 0 走 IRQ，无安全隔离。保留 BL31 → 非安全 EL2h，预计无需改 TF-A。若开启安全扩展，现有 BL31 未配置非安全 Group 1，须补安全侧分组、使能和路由。见 `arm_gic.c:gic_cpu_ns_access`、`bl31/bl31_setup.c:65–120`。
- **交 yocto-engineer**。Linux `tiger.dts` 根设 `interrupt-parent = <&gic>`，`arm,cortex-a15-gic` 声明 `interrupt-controller`、`#interrupt-cells = <3>`、`#address-cells = <0>`。按上述接线，timer 读 CNTFRQ，保留 UART 两个时钟引用。现有 `.config` 已开 GIC、架构定时器和 PL011 控制台。标准 `runqemu` 回归至 `=>` 和 `booti 42000000 - 46000000`，保留 earlycon，用 `console=ttyAMA0,115200` 替换 `keep_bootcon`，核对控制台接管、GIC、24 MHz、通过 `time_init` 后的实际停点。
- **真实中断**。若 EL2 入核、EL1 运行且 EL2 可用，按 `el2_setup.h:51–56`、`arm_arch_timer.c:1377–1388` 预计选 PHYS（INTID 30）。同批产物复跑，用 `-trace` 记录 `arm_gt_update_irq`、`gic_set_irq`、`gic_update_set_irq`、`gic_acknowledge_irq`、`gic_cpu_write`，用 `-d exec,nochain -dfilter` 按本次 `System.map` 限定 `arch_timer_handler_phys` 或 `arch_timer_handler_virt` 和 `tick_handle_periodic`。至少两轮对上置位与撤销、CPU0 IRQ、实际 INTID 应答、处理及 tick 回调、EOIR（分离模式另核 DIR，EOIR 可早于处理）。频率日志单独不足。

#### qemu-engineer 模型交付与验证

- `book-yocto / qemu-engineer`，2026-12-22，按 D-015、D-026 及本轮架构交接完成模型验证。虎机 `/home/oops/workspace/sources/qemu-system-native` 的 QEMU 8.2.7 从 `9dc70a6e842049361fb0bd0c0e37a59fad497b5d` 新建 `feature/t-021-chapter8-review`，本地提交 `8a83fcc527cd37d2247332202d41152cc241541a`，工作树干净。同名分支的 `meta-tiger@e056d4b039c1ffb43f636168dec682e7a4ca0323` 仅新增未提交的 `recipes-devtools/qemu/files/0003-arm-tiger-wire-gicv2-and-timers.patch`，SHA-256 `661a4f4b3e6533ade3d32cc71b5d7cce17139c129f34e59acf9bf9dd2aac5153`。
- **接线**。Kconfig 选择 `ARM_GIC`，单核 GICv2 共 64 个 INTID，关闭 GIC 安全和虚拟化扩展，IRQ/FIQ 接 CPU0。实查 GICD `0x08000000/0x1000`、GICC `0x08010000/0x2000`。按上表，SEC、PHYS、VIRT、HYP 分别接 INTID 29、30、27、26，PL011 合并输出接 SPI0（INTID 32）。保留 24 MHz CNTFRQ、UART 时钟和地址。
- **补丁与实测**。证据在 `tiger:/home/oops/workspace/build/t021-gic.DbZwxA/`。首次误选已含 Tiger 的基线，改用首次引入前的 `567c58eece70b92056342c4eda5ff7f1072a6a4b`。依次应用 0001、0002 后三文件与旧配方展开树一致，再应用 0003 后与本次源码逐字节一致（`replay.log`）。用现有构建的编译及链接参数在独立目录重编板型并重链（`cc.cmd`、`link.cmd`）。EL3 测试固件 `irq.S` 冷启动和 QMP `system_reset` 后均通过，四路定时器及 UART TX 共 10 次中断逐次核对置位、CPU0 IRQ 异常、IAR 应答、撤销和 EOIR（`irq.trace`、`check-trace.log`）。同一验证版用已部署 BL1 和 FIP 经 BL31 非安全 EL2h 交接到 U-Boot 2024.01 的 `=>`（`firmware.cmd`、`firmware.serial`）。
- **交 yocto-engineer**。请在 0002 后登记 0003，按上述接口更新 Linux DTS，隔离开发态覆盖后正式构建并用标准 `runqemu` 验证。本轮只做模型级测试，Linux 通过 `time_init()`、实际选用的 PPI、内核处理函数与 tick 回调、串口接管和后续停点待联调取证。

#### yocto-engineer 正式构建与 Linux 中断验证

- `book-yocto / yocto-engineer`，2026-12-22。按 D-010、D-023、D-024、D-026 和本轮两份交接，目标为沿用第 7 章固件，经标准 `runqemu` 和 `booti` 通过 `time_init()`，验证真实定时器中断及普通串口接管。**本阶段通过**。书稿输入为上列 `ea2f5359c243e364cc1b3b66a661c7c54ca6e5d3`，未改稿。
- **候选工程**　虎机 `/home/oops/workspace/meta-tiger` 的 `feature/t-021-chapter8-review@e056d4b039c1ffb43f636168dec682e7a4ca0323` 加未提交的三处差异。保留上方 0003 原件，在 `recipes-devtools/qemu/qemu-system-native_8.2.7.bbappend` 的 0002 后登记它，追加文件 SHA-256 `3b18ad8d74a951ceb056b18956e7b1c0837d4d3f873fce40a42b397725e5e27b`。更新 `recipes-kernel/linux/linux-tiger/0001-arm64-dts-add-tiger.patch`，SHA-256 `2b93910467c7856256dfdc65224c142053389503888ee8e76bc18ccf2eeb0d4b`。Linux DTS 共 66 行，根引用 GICv2，按上方接线列 GICD/GICC、四路 PPI、PL011 SPI0，保留两路 24 MHz UART 时钟引用，定时器读 CNTFRQ。正式展开的 QEMU 三文件逐字节匹配 `8a83fcc527cd37d2247332202d41152cc241541a`。与第 7 章 `f8c3362` 比共六条路径（两改四增，含未跟踪的 0003），只取 `e056d4b` 不能复现。
- **构建**　虎机 `/home/oops/workspace`，Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`，meta-arm `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`，BitBake 2.8.1，`poky`、`tiger-aarch64`、`package_rpm`。执行 `source /home/oops/workspace/poky/oe-init-build-env /home/oops/workspace/build`，`E=$PWD/t021-gic-timer-1222`。仅用 `mask.txt` 所示临时 `BBMASK` 屏蔽旧 QEMU workspace 追加，核对 `-e` 无有效 `EXTERNALSRC` 后执行 `bitbake -R "$E/chapter8-qemu.conf" qemu-system-native tfa-image virtual/kernel`，退出 0，1851 项全部成功，1802 项无需重跑。无该旧覆盖时省去 `-R` 和文件名。QEMU 8.2.7 正式应用 0001～0003，同树 helper 与本次构建 ELF 的 Build ID 一致，helper SHA-256 `1f750ea5cb570eaba86710b94789304df2fa867b7d95a2255927a4d21e9278b4`。配置、TF-A 2.10.4 的 BL1/FIP、U-Boot 2024.01 和启动配置的前后摘要一致。
- **内核及部署**　`virtual/kernel` 选 `linux-tiger`，PV 为 6.6，沿用有旧产物的目录，构建前后 `KERNEL_VERSION` 均为 6.6.0。11 条配置全部命中，`.config`、`Image` 字节与上轮相同。唯一模块 `loop.ko` 在归档及 `kernel-module-loop-6.6.0-6.6-r0.tiger_aarch64.rpm` 中均可核实。部署的 Image、DTB 与编译目录逐字节一致。Image 4,438,024 字节，头字段依次为 0、`0x490000`、`0xa`。DTB 1,190 字节（`0x4a6`），SHA-256 `e5223d9acbccc53d7c66253010390b7cf7889d51d4a6e3c60ffb1e651b02f352`，见 `kernel-check.log`、`decompiled.dts`、`after.sha256`。
- **读者启动**　`normal.cmd` 和 `normal.uboot.cmd` 为可照录的实跑命令。沿用 §8.5.5 的 `tfa-image-tiger-aarch64.qemuboot.conf nographic nonetwork` 和两个只预装数据的 loader。BL1 → BL2 → BL31 → U-Boot，`run bootcmd` 返回 `No boot media configured`。改用 `setenv bootargs earlycon=pl011,mmio32,0x09000000 console=ttyAMA0,115200 loglevel=8 panic=0`，执行 `booti 42000000 - 46000000`。DTB 加 `0x3000` 共 `0x34a6`，搬至 `0x7fb95000`，末字节 `0x7fb984a5`。独立复跑 `entry.trace` 实见非安全 EL2h 的 U-Boot 入口 `0x48000000`、Image 入口 `0x42000000`（未搬移），后者 X0 为 `0x7fb95000`，随后在 `0x422ec068` 见非安全 EL1h。
- **普通串口与终点**　`normal.serial.log` 第 159～162 行实见 `gic_handle_irq`、分离 EOI/Deactivate 和 `arch_timer: cp15 timer(s) running at 24.00MHz (phys).`。第 187～194 行 `ttyAMA0` 启用、`pl11` 退出、切到 `arch_sys_counter`。串口显示的 Linux IRQ 13 与 SPI0 的 INTID 32 分属不同编号。第 200 行停在 `Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)`。普通、入口和两次 IRQ 追踪均到达该处，均用 Ctrl+A 再按 x 退出，宿主返回 0。保留 TF-A 既有勘误警告。未提供根文件系统，未验证用户空间、Linux 串口收发中断、多核或 NAND。
- **定时器实证**　两次冷启动对照同批 `System.map`，只计首次进入 `panic` 前的事件，完整核对 **57/57、66/66** 次。以 `irq1.prepanic.trace` 第 32～53 行为例，物理 PPI 14 置位，CPU0 在 EL1 接 IRQ，GICC_IAR 读 `0x1e`，先写 EOIR，进入 `arch_timer_handler_phys`（`ffffffc080212b20`）后撤销电平，执行 `tick_handle_periodic`（`ffffffc08009d1f4`）和 `tick_periodic`，最后向 DIR 写 30。两次均经过 `time_init`、`console_init`、`rest_init`。见 `irq.events`、`symbols.map`、`irq1/irq2` 各自的命令、原始追踪及 `check-irq.log`。次数随运行时序变化。
- **交接**　[精简原始证据](artifacts/work-records/t021-chapter8-gic-timer-raw-20261222.tar.gz) SHA-256 `f928652546b1e585005a3534031567c4770e273ff766732703d7bad7598d2d1e`，含 `READ-ME.txt`、变量、任务、实际 argv、完整串口、入口与首次 panic 前追踪。完整构建和追踪留在 `tiger:/home/oops/workspace/build/t021-gic-timer-1222/`。请项目经理核对候选后交作者更新取件、接线、构建、地址、启动及小结。工程 `git diff --check` 通过，辅助 QEMU 源码干净，未提交、合入或发布。

#### writer 接通 GIC 和架构定时器后的正文修订与自查

- `book-yocto / writer`，2026-12-22。按 D-026 和本轮三份交接，在 `D:/book-yocto/yocto/task09-8-集成LinuxKernel：让板子_活过来_.md` 的 `feature/t-021-chapter8-review@beab19cf7c19823e1c0500893898ff6cf37c0df0` 上接续工作树稿 `ea2f5359c243e364cc1b3b66a661c7c54ca6e5d3`。交付未提交的工作树 blob `2cc0d4477fafc8e27c0dff94b3ccf91cb7f1fd38`，文件 SHA-256（CRLF）`28e59c5656bf24bbbfe88f7505555a07cd01c1dd96be6832d85f721e8b8deeed`。
- §8.1～§8.3 保留三条 Git 查询。只读核对 `tiger:/home/oops/workspace/meta-tiger` 同名分支 `e056d4b` 加本轮三处未提交改动，三文件摘要与两位工程成员记录一致。实查相对第 7 章两改四增的六条路径、补丁登记和两个兼容标识。按随书工程已就位写，未把基线当作可单独取用的新版。§8.3.5 对照 QEMU `8a83fcc` 与 66 行 DTS 解释 GICv2、四路 PPI、PL011 和两个 24 MHz 时钟，保留 11 行配置，重编说明顺延至 §8.3.6。
- §8.4～§8.6 按[本轮实测归档](artifacts/work-records/t021-chapter8-gic-timer-raw-20261222.tar.gz)（SHA-256 `f928652546b1e585005a3534031567c4770e273ff766732703d7bad7598d2d1e`）同步三目标构建、1190 字节 DTB、缓冲区 `[0x7fb95000, 0x7fb984a6)`、启动参数和输出。无开发覆盖时用普通命令，实测主机以 `-R` 仅隔离旧 QEMU 追加。分开标明 `entry.trace` 的寄存器、普通串口的物理定时器与控制台接管、另次 IRQ 追踪。§8.5.8 和小结改为 VFS 缺根文件系统的实际停点，后接主机制作 UBI 镜像。
- 自查通过。回读与预期逐字节一致，6 节、25 小节、35 处节号回指、91 个围栏块、地址表、旧文扫描及 `git diff --check` 通过。21 个 Bash 块单独和串联合并运行 `bash -n`，启动参数与 11 条 U-Boot 命令对上 `normal.cmd`、实际 argv 和 `normal.uboot.cmd`。35 组文本示例逐行比对本轮归档、主机实读及第 7 章回顾用的 `original.vars`。合并 DTS 节选与补丁逐行一致。用 `symbols.map` 复核两份首次 panic 前的追踪，INTID 30 经应答、EOIR、物理定时器处理、节拍回调至 DIR 共 57/57、66/66 次。四份串口均到达 VFS 停点。
- 本轮未改工程或其他章节，未重跑构建和启动，未验证无覆盖环境的独立重建、公开取件、Linux 串口收发中断、多核、NAND、根文件系统挂载成功或用户空间。请项目经理固定上述工作树稿交 architect 和 reviewer 依次复核。

#### project-manager 交稿核对

- project-manager，2026-12-23。已复查虎机三份改动摘要、模型中断记录及系统归档。抽核的串口行与追踪显示，Linux 已正常驱动架构定时器并接管控制台，VFS 尝试挂载根文件系统。书稿工作树 blob `2cc0d4477fafc8e27c0dff94b3ccf91cb7f1fd38`，已核对六节层级及引用、地址上界和过时故障文字。按本轮安排，architect 和 reviewer 依次复核此版本，书稿保持不变。

#### architect GIC 与定时器复核

- `book-yocto / architect`，2026-12-23，**pass**。按 D-023、D-024、D-026 和本轮交接复核第 8 章工作树 blob `2cc0d4477fafc8e27c0dff94b3ccf91cb7f1fd38` 的 §8.3.5、§8.5.8 及启动主线。工程为 `meta-tiger@e056d4b039c1ffb43f636168dec682e7a4ca0323` 加[12 月 22 日归档](artifacts/work-records/t021-chapter8-gic-timer-raw-20261222.tar.gz) `changes.sha256` 所列三处改动，QEMU 源码 `8a83fcc527cd37d2247332202d41152cc241541a`。归档内 73 项摘要均通过。
- `versions-and-wiring.log`、`decompiled.dts` 与正文拼回的 66 行 DTS（blob `267864a46e1e6a54a9a633c32027509ad91834a6`）相符。GICD/GICC、四路 PPI、PL011 SPI0 均对应，串口 Linux IRQ 13 与 INTID 32 已区分。系统计数器和 UART 各为 24 MHz，250 Hz 的标称节拍为 4 毫秒、96000 个计数。
- `entry.trace:1–39` 证实 U-Boot 与 Image 在非安全 EL2h 分别进入 `0x48000000`、`0x42000000`，后见 EL1h。1190 字节 DTB 加 `0x3000` 后缓冲区为 `[0x7fb95000, 0x7fb984a6)`，入口 X0 指向起点。按 `symbols.map` 逐次复算两份 `irq*.prepanic.trace`，首次 panic 前 **57/57、66/66** 次均见 CPU0 在 EL1 接 IRQ、IAR 读 30、EOIR、`arch_timer_handler_phys`、撤线、`tick_handle_periodic`、DIR 写 30（例 `irq1.prepanic.trace:32–53`）。
- `normal.serial.log:159–200` 与追踪相互印证，已通过时间初始化，`ttyAMA0` 接管，四次均因无根文件系统停在 VFS `unknown-block(0,0)`。本轮仅复核本地归档和正文，未 SSH、重建或复跑，未验证 Linux 串口收发中断、NAND、用户空间及公开取件。交同版独立审校。

#### reviewer GIC 与定时器复核

- `book-yocto / reviewer`，2026-12-23，**revise**。定向复核书稿工作树 blob `2cc0d4477fafc8e27c0dff94b3ccf91cb7f1fd38`，工程按 `e056d4b` 加 12 月 22 日归档 `changes.sha256` 三项。D-026 功能证据通过，正文有一处回指需改。
- **R8-004 · 局部需修，writer，L833～845**。第 4 章 L20～28 只用 `devtool find-recipe` 查配方，L517～557 引入的是 `meta-tiger` 正式追加，未设置 L843 所说的“第 4 章的外部源码目录”。两个追加同名，误停正式追加会丢失三份板型补丁。请改为“若自行启用了 QEMU 外部源码”，按 `mask.txt` 点明只隔离实测机的 `/home/oops/workspace/build/workspace/appends/qemu-system-native_8.2.7.bbappend`。复核时保留 L405～416 的正式追加，确认 `S` 在构建树内、无有效 `EXTERNALSRC`、`SRC_URI` 末尾仍有 0001～0003。
- **核验**。归档 73 项摘要、六条工程路径、21 段 Bash 语法、三目标任务顺序、1190 字节 DTB、`normal.cmd` 和 11 条串口命令均吻合。按 `symbols.map` 逐次核对两份 `irq*.prepanic.trace`，57/57、66/66 次 INTID 30 均经应答、EOIR、物理定时器处理、节拍回调和 DIR。L1263～1324 与普通串口相符，`ttyAMA0` 接管后停在 VFS，现已衔接第 9 章 L9。
- 本轮只核正文及本地证据，未 SSH 或重跑。L21 以新版配套就位为前提，公开取件、无开发覆盖的独立重建尚待核验。未验证 Linux 串口收发中断、NAND、挂载成功或用户空间。第 9 章 L527～529、624 的旧节号和内核仓库假设留该章修订。

#### project-manager 安排 R8-004 的局部修订与复核

- 2026-12-23。两位成员已提交意见。writer 仅修订 `2cc0d44` 的 §8.5.1 关于外部源码覆盖的两段，按 R8-004 区分工作区和正式追加。其余内容保持不变，追加本人回复和新版本。由 reviewer 在同一新稿对照原文和 `mask.txt` 定向复核 R8-004，核实没有改变受评技术内容并署名记录。

#### writer 回应 R8-004

- `book-yocto / writer`，2026-12-23。已修订 §8.5.1 第 843、845 行，去掉第 4 章误引。按 `mask.txt` 说明实测机使用 `-R` 和 `BBMASK` 仅隔离开发工作区追加，保留 `meta-tiger` 的同名正式追加和三份补丁。未启用外部源码时按原命令操作。
- 第 8 章工作树 blob 从 `2cc0d4477fafc8e27c0dff94b3ccf91cb7f1fd38` 更新为 `92f4b97641090b93141e1a5117903c115b09ba34`，文件 SHA-256（CRLF）`3af4358cddc648bfc990377ddc0a29b1feb982db7bfbb6267c16521a0c1d155e`。逐行字节比对仅这两行变化，`git diff --check` 通过。复查本地归档 `qemu-system-native.vars` 的 `S`、`EXTERNALSRC` 和 `SRC_URI`，未 SSH 或重跑，原实测范围不变。交 reviewer 定向复核 R8-004。

#### reviewer 最终复核 R8-004

- `book-yocto / reviewer`，2026-12-23，**pass，R8-004 已解决，可交用户通读**。未提交书稿 blob `92f4b97641090b93141e1a5117903c115b09ba34` 相对 `2cc0d44` 仅 §8.5.1 L843、845 两行变化。已去掉第 4 章误引，未自行启用外部源码的读者可直接沿用正文命令。
- 对照 12 月 22 日归档，`build-commands.txt` 的查询和构建均使用 `-R`。`mask.txt` 在两条同名路径中只匹配开发工作区追加，保留 §8.3.5 的正式追加。`qemu-system-native.vars`、`.post` 及 `qemu-patch.log` 确认 `S` 位于构建树内，无有效 `EXTERNALSRC`，三份补丁按 0001～0003 顺序应用。本次仅静态复核这两行，沿用上轮 D-026 核验和未覆盖范围，未 SSH、重建或复跑。

#### project-manager 汇总 GIC、定时器和书稿交付

- project-manager，2026-12-23。架构复核通过，独立审校提出的 R8-004 已由作者修订并获原审校人复核通过。已比对修订前后全文，最终工作树 blob `92f4b97641090b93141e1a5117903c115b09ba34` 只对 `2cc0d44` 的 §8.5.1 两行作了澄清，技术正文及实验依据未变。见[书稿与实验记录](artifacts/README.md#第-8-章书稿与内核实验)。
- 两轮中断追踪、四次启动及串口接管支持 D-026 的本章目标。未提供根文件系统，未验收 NAND、用户空间或 Linux PL011 收发中断。虎机实测用临时配置隔离既有开发覆盖，保留用户配置。工程与书稿尚未合入或推送，交付前须再核对远端和公开配套取件。

### 第 8 章首轮统一修订与复核（2026-12-17）

- 用户要求先按各成员意见修改第 8 章，沿用第 6、7 章框架，再由用户通读。本次顺序以新指示为准，保留下方 12 月 16 日的原始评审记录。只改第 8 章书稿和相应协作记录。
- 书稿 `D:/book-yocto/yocto/task09-8-集成LinuxKernel：让板子_活过来_.md` 从 `main@beab19cf7c19823e1c0500893898ff6cf37c0df0`（原 blob `0b7744ad9e718e770f78ab534abb3a8a85f5ea93`）进入 `feature/t-021-chapter8-review`。OPC 沿用 `feature/book-yocto/t-021-chapter8-review`。项目经理已核对两仓库及配套工程的本地、远程基线。保留本任务在途记录和未跟踪的 `yocto/debug.log`。
- 依据 [四位成员的原审意见](#第-8-章第-1-轮专业交叉评审与独立审校2026-12-16)和同一组 12 月 15 日归档，writer 统一处理 A8、Y8、Q8、R8 各项，按工程准备、配套改动、板级代码、启动交接、构建与验证、小结组织，核对节号、示例输出及前后衔接。作者在下方记录处理回复、自查、版本与未覆盖项。
- 项目经理补核。在 `tiger` 的 `/home/oops/workspace/meta-tiger` 确认 `main@e056d4b039c1ffb43f636168dec682e7a4ca0323` 相对 `chapter7` 新增三个文件并修改机型配置。令 `DEPLOY=/home/oops/workspace/build/tmp/deploy/images/tiger-aarch64`，实读 `wc -c` 得到 Image 4438024 字节、tiger.dtb 804 字节。`od -An -tx8 -j 8 -N 24 -w24 --endian=little "$DEPLOY/Image"` 输出 `0000000000000000 0000000000490000 000000000000000a`，Image SHA-256 为 `85c71fa7afade72c1513047b9216126b5c4efd5ac5d3a841bfcac68ff960d4c1`。
- 复核和用户通读均以修订稿 blob `ea2f5359c243e364cc1b3b66a661c7c54ca6e5d3` 为准。yocto-engineer 核对 Y8 及版本接续，architect 核对镜像头、交接与后章边界，qemu-engineer 核对预装和定时器解释，reviewer 独立核对 R8、读者操作顺序与体例。各自在下方署名，注明版本、依据、范围、结论、遗留项。复核期间书稿不变。

#### writer 统一修订与自查

- writer，2026-12-17。按用户本轮先修订再通读的安排，已保存 `D:/book-yocto/yocto/task09-8-集成LinuxKernel：让板子_活过来_.md`。书稿 `feature/t-021-chapter8-review@beab19cf7c19823e1c0500893898ff6cf37c0df0`，原 blob `0b7744ad9e718e770f78ab534abb3a8a85f5ea93`，新工作树 blob `ea2f5359c243e364cc1b3b66a661c7c54ca6e5d3`，文件 SHA-256 `724ddb300e1336998c128e932549d5907c68b146bf533f301eb6abc770994377`。本稿交相关成员复核，未提交。
- **R8-001、Y8-001**　§8.1.1 保持第 7 章三条命令。§8.1.2 从干净的第 7 章工程取配套远端 `origin` 的 `main`，检出并核对 `e056d4b039c1ffb43f636168dec682e7a4ca0323`，保留原构建目录。只读核对 tiger 上 `chapter7@f8c3362` 到该提交的四条路径、机型新增两行和四文件摘要。§8.2.1 只回看 `original.vars`，§8.5.1 初始化后首次实查按 `build1.vars` 选中 `linux-tiger`。已静态核对读者操作顺序，未另做远程取件或切换。
- **Y8-002、Y8-003**　§8.3.5 对照 Poky `77d1feb` 的 `base.bbclass` 和 `kernel.bbclass`，分清重跑解包先清空 `${B}`、保留编译目录时 Kbuild 复用中间文件、sstate 恢复任务结果。§8.5.2～8.5.4 将配方版本和内核版本分组核对，说明缺少工作目录或原生工具时可查部署文件及模块归档，按条件跳过目录比对和 RPM 包内查询。
- **A8-001、R8-002**　§8.4、§8.5.3、§8.5.6～8.5.7 结合 `layout.log`、U-Boot 2024.01 源码和串口区分三种依据。只读重查已部署的 `Image`、`tiger.dtb` 摘要和 `od` 输出，三个小端字段为 `0`、`0x490000`、`0xa`，文件与预留区上界分别为 `0x4243b808` 和 `0x42490000`。串口 `md.l` 只核魔数，入口 `0x42000000`、`x0` 传 `0x7fb95000` 及 `x1`～`x3` 为零由源码和本次输入推得，未采样寄存器。
- **Q8-001**　§8.5.8 对照板型补丁、反编译的 Linux 设备树、`time.c` 和 `arm_arch_timer.c`，解释 CPU 的 `cntfrq` 与驱动保存的 `arch_timer_rate`。缺少架构定时器节点，驱动没有完成初始化，取值仍为零。区分 PL011 轮询输出与尚未接通的 GIC、定时器 PPI。
- **A8-002、R8-003、项目经理汇总**　按第 6、7 章重组开篇、六节和叙述式小结，补齐关键函数上下文，拆分查询与串口操作，去掉重复输出引语、缓存计数和宿主退出状态。§8.6 收在 Linux 6.6.0 的 `time_init()`，尚未尝试挂载根文件系统。第 9 章只衔接主机制作 UBI 镜像。其旧根挂载报错、内核仓库与占位版本、过期节号及板上存储前提留本章之外复核，未改后章。
- **自查与边界**　6 节、24 个小节、80 个代码块、31 处节号引用和地址图已核对。20 段 Bash 分段及合并 `bash -n` 通过。按 [12 月 15 日内核归档](artifacts/work-records/t021-chapter8-linux-tiger-6.6-raw-20261215.tar.gz)及实读镜像头核对 29 组示例、117 个非空行，复算镜像头与地址，核对配方、配置、DTS、两个装载器实参和九条 U-Boot 命令。与[同日第 7 章复验](artifacts/work-records/t020-chapter7-arch-tiger-raw-20261215.tar.gz)对照，QEMU、启动配置、BL1、FIP、U-Boot 五项摘要一致。书稿 `git diff --check` 通过。作者未重跑构建或启动，未实测冷下载、改补丁重编、仅恢复缓存、模块安装与加载、中断投递、板上存储和根挂载。

#### yocto-engineer 复核

- `yocto-engineer`，2026-12-17，**pass**。定向复核书稿 `beab19c` 上的工作树 blob `ea2f5359c243e364cc1b3b66a661c7c54ca6e5d3`，Y8-001～003 均已解决。依据配套工程 `e056d4b`、上轮源码核对及 12 月 15 日内核归档。
- **Y8-001**　L21～55、63～70、659～696 从第 7 章 `f8c3362` 接续，取回并核对本章提交和四项差异。`linux-dummy` 仅回看 `original.vars`，初始化后首次查询选中 `linux-tiger`，13 行与 `build1.vars` 的筛选结果一致。
- **Y8-002、003**　L409～427 已按 Poky `77d1feb` 的 `kernel.bbclass` L182 区分重跑解包先清空 `${B}`、保留编译目录时 Kbuild 增量编译及 sstate 恢复。L760～910 明确缺少工作目录或原生工具时跳过相应比对、包内查询，仍可查部署件与模块归档。配方和 defconfig 摘要与 `final.sha256` 一致，抽核 14 组 52 行输出及 `layout.log` 头字段均相符。
- 本次仅静态复核相关改动，未另行取件、切换、构建、启动或实测改补丁重编、仅恢复缓存与模块加载。

#### architect 复核

- `architect`，2026-12-17，**pass**。定向复核书稿 `beab19c` 上的工作树 blob `ea2f5359c243e364cc1b3b66a661c7c54ca6e5d3`，沿用工程 `e056d4b` 的源码核对和 12 月 15 日归档。
- **A8-001 已解决**。L474、551～552、650～651、833～846、994 与项目经理的 `od` 实读、`layout.log` 原始头及 `boot.serial.log` 一致。小端字段 `0`、`0x490000`、`0xa` 复算得文件及预留区上界 `0x4243b808`、`0x42490000`。`md.l` 只查魔数。由 `booti`、`br x4` 路径和 DTB 搬移日志推得 `x4=0x42000000`、`x0=0x7fb95000`、`x1`～`x3` 为零，已注明未采样寄存器。
- **A8-002 第 8 章衔接已解决**。L1077～1122、1136 与 `decompiled.dts`、串口及 Linux 6.6 `arm_arch_timer.c`、`time.c` 相符。正文已区分 CPU `cntfrq` 与驱动保存的频率，收在 `time_init()` 的 panic，接续主机制作 UBI 镜像。第 9 章旧回指留该章修订。本轮未重跑构建或启动，未验证中断、板上存储及根挂载。

#### qemu-engineer 复核

- `qemu-engineer`，2026-12-17，**pass，Q8-001 已解决**。定向复核书稿 `beab19c` 上的工作树 blob `ea2f5359c243e364cc1b3b66a661c7c54ca6e5d3`，沿用工程 `e056d4b` 的首轮源码核对及 12 月 15 日内核归档。
- L941～962 的两项 `loader` 与 `boot.argv.json` L17～20 一致，按原始字节预装 `Image` 到 `0x42000000`、Linux DTB 到 `0x46000000`，均省略 `cpu-num`，保留 BL1 复位入口。九条 U-Boot 命令及 55 行非空串口摘录与 `boot.uboot.cmd`、`boot.serial.log` 逐项吻合。
- L1077～1122 与 `decompiled.dts`、板型补丁 L140～154 及 Linux 6.6 `arm_arch_timer.c` L73、1073～1075、1460～1461 相符。CPU 已设置 `cntfrq`，Linux DTB 缺架构定时器节点，驱动保存的 `arch_timer_rate` 仍为零，触发 `time_init()` 的 panic。已说明 PL011 使用 24 MHz 时钟并轮询输出，板型尚缺 GIC 和定时器 PPI 连接。本轮未重跑构建或启动，未验证中断投递及根挂载。

#### reviewer 复核

- `reviewer`，2026-12-17，**pass，可交用户通读**。定向复核 `beab19c` 上未提交的书稿 blob `ea2f5359c243e364cc1b3b66a661c7c54ca6e5d3`。六节顺序、分步对照输出和叙述式小结承接第 6、7 章，31 处节号引用均可定位。
- **R8-001 已解决**。L11～70、659～696 保留三条命令，补齐从 `f8c3362` 取到并核对 `e056d4b`、比较四文件和沿用构建目录的步骤。旧值只回看 `original.vars`，初始化后首次查询的 13 行与 `build1.vars` 一致，选中 `linux-tiger`。L409～427 已按上轮核对的 Poky `77d1feb` 区分解包清空 `${B}`、保留目录时的增量编译和 sstate 恢复。
- **R8-002 已解决**。L833～846 的 `od` 与 PM 实读一致。从 12 月 15 日 `layout.log` 独立解得 `0`、`0x490000`、`0xa`，复算预留上界 `0x42490000`。L651、994 区分源码推算和串口魔数读回。
- **R8-003 本章衔接已解决**。L1077～1136 与 `boot.serial.log`、`artifacts.log` 一致，停在 `time_init()`，下一章先在主机制作 UBI 镜像。第 9 章 L9、624～628、715 的旧挂载报错、仓库和占位版本仍待该章修订。本轮未另行取件、切换、重编或启动，未验证中断、板上存储及根挂载。

#### project-manager 复核汇总

- project-manager，2026-12-17。已核对四位成员复核的工作树版本与当前稿一致，均为 `ea2f5359c243e364cc1b3b66a661c7c54ca6e5d3`，本章各项复核均通过。第 8 章保留六节，§8.1.1 三条命令和九条 U-Boot 命令未变，代码块闭合、节号引用及内存图上界已复核。等待用户通读，尚未定稿。
- 此次按原实验记录和部署文件复核，未重跑构建与启动。第 9 章仍需从本章停止位置接续，处理旧根挂载报错、旧内核仓库和占位版本。

### 第 8 章第 1 轮专业交叉评审与独立审校（2026-12-16）

- 授权与版本。用户要求“继续评审第8章吧”。project-manager 依 D-007、D-010、D-018、D-024 组织。受评书稿为 [第 8 章](artifacts/README.md#第-8-章书稿与内核实验)，路径 `D:/book-yocto/yocto/task09-8-集成LinuxKernel：让板子_活过来_.md`，`main@beab19cf7c19823e1c0500893898ff6cf37c0df0`，blob `0b7744ad9e718e770f78ab534abb3a8a85f5ea93`。第 7 章以同一提交中的正文为准。本轮使用12 月 15 日作者自查所对应版本，原稿保持不变。
- 配套工程为 `tiger:/home/oops/workspace/meta-tiger` 的 `main@e056d4b039c1ffb43f636168dec682e7a4ca0323`。PM 已核对两仓库本地与远程头、正文 blob 和变动的四个工程文件摘要。以 [Linux 6.6 构建与串口记录](artifacts/work-records/t021-chapter8-linux-tiger-6.6-raw-20261215.tar.gz) 和 [第 7 章交接复验](artifacts/work-records/t020-chapter7-arch-tiger-raw-20261215.tar.gz) 为准。12 月 14 日的旧配方实验仅供追溯。
- 评审分支。上一轮已合入并清理。本轮只更新 OPC 评审记录，`feature/book-yocto/t-021-chapter8-review` 从 `project/book-yocto@0acd82ed5c65bbdfb5767c3a52c5b09e4dbc65a3` 建立。成果物仓库保持 `main` 只读，不涉及新的成果物分支。书稿仓库未跟踪的 `yocto/debug.log` 不参与评审。
- 依次由 architect 核对 §8.3～8.5 的配置、启动契约、地址、设备树、架构定时器与后续章节依赖，yocto-engineer 核对 §8.1～8.3、§8.5 的配方、元数据、构建与模块包，qemu-engineer 核对 §8.3～8.5 的模型、预装、串口和停止条件，reviewer 独立审校全章的事实、证据、可复现性及前后章衔接。工程成员核对 writer 的书稿，自己实现的代码仅作自查。用户同期通读，PM 汇总。
- 完成条件。各成员只在下方本人小节署名写入日期、实际依据、范围、未覆盖项、结论（`pass`、`revise` 或 `blocked`）。问题按 A8、Y8、Q8、R8 前缀编号，给出位置、依据、影响、修改建议和原稿责任人。沿用本轮指定版本与可追溯的实测证据，区分已验证步骤、未覆盖项和新功能。成员与用户意见到齐后再由 writer 统一修订，相关成员按改动复核；本轮不改稿、不开发、不发布。

#### architect 评审

- `architect`，2026-12-16，**pass**。书稿 `beab19c`（第 8 章 blob `0b7744a`，第 7 章 `603a9e2`）、工程 `e056d4b`。核对 §8.3～8.6、12 月 15 日两份归档及虎机实际配置和源码。第 8 章读者主线无架构阻断项。本轮未重跑构建或启动。
- **实测与复算**。第 7 章 `fip.log`、`bin-after.sha256` 与第 8 章 `protected.sha256`、`boot.argv.json`、`boot.uboot.cmd` 和 `boot.serial.log` 支持原 BL1/FIP 启动、BL2 装入 BL33 到 `0x48000000`、两个 loader 仅预装数据及九条串口命令。按 `layout.log` 原始头复算，`text_offset=0`、`flags=0xa`、`image_size=0x490000`，`booti 42000000 - 46000000` 保留已对齐入口 `0x42000000`。文件和预留区上界分别为 `0x4243b808`、`0x42490000`。Linux DTB 从 `0x46000000` 搬至 `[0x7fb95000,0x7fb98324)`（含 `0x3000` 余量），与控制树 `0x7fb9dbe0` 分开。串口可见 Linux 6.6.0、内存范围、命令行及 PL011 早期输出。
- **A8-001 · 非阻断建议，writer，L515～516、596～597、913～928**。`md.l` 只读了魔数。建议点明头字段来自部署文件，入口、`x0` 及 `x1`～`x3` 由源码推导，避免误读为寄存器采样。已核对 U-Boot `.config` L196、1219、`arch/arm/lib/image.c` L70～75、`bootm.c` L315～328 和 `arch/arm/cpu/armv8/transition.S` L13～30。
- **已知限制，L286～288、398、997～1038**。`artifacts.log` 确认驱动内建，`decompiled.dts` 有串口固定时钟，缺定时器和 GIC 节点。QEMU `0001-arm-add-minimal-tiger-machine.patch` L140～154 设有 `cntfrq`，未接 GIC 和定时器 PPI。结合 Linux `timer-probe.c` L44 和 `arch/arm64/kernel/time.c` L60～66，日志支持无成功探测、取不到有效频率而 panic。宿主退出 0。中断投递、根挂载及模块加载均未验证。
- **A8-002 · 后章衔接，writer，§8.6 L1046～1050**。保留本章终点。第 9 章 L3～13、305、429～456、527～529 尚沿用根挂载失败、`ubifsload`、预置 MTD/UBI 配置、NAND 空节点及旧 §8.10。修订第 9 章时从 `time_init()` 停止接起，先讲主机制作镜像。板上挂载需先验证定时器、中断和存储链路，现有板型还拒绝直接 `-initrd`（上述 QEMU 补丁 L111～112）。

#### yocto-engineer 评审

- `yocto-engineer`，2026-12-16，**revise**。核对 writer 稿 `beab19c`（blob `0b7744a`）§8.1～8.3、§8.5，依据工程 `e056d4b`、Poky `77d1feb`、Linux 6.6 源码及本轮指定的两份 12 月 15 日归档。本人交付的工程和实测仅作依据。
- **Y8-001 · 读者主线，writer，L40、50～62、605～646**。L40 已要求四个新文件就位，L50 又请读者“再用同一条命令查一次”，随后展示旧值。归档 `original.vars` 的 `linux-dummy` 来自加配方前，本版同机型会直接得到 `build1.vars` 的 `linux-tiger`。建议将 L50 改为回看上一章查询摘录，实际操作放在 §8.5.1 初始化后，保留 §8.1.1 三条命令，无需切回旧版。
- **Y8-002 · 构建机制，writer，L400～408**。L407 关于 Kbuild 复用中间文件的条件容易被套用到本例。Poky `base.bbclass` L142、159 将本地补丁校验纳入取件签名，解包在其后。该 `kernel.bbclass` L182 将 `${B}` 列入 `do_unpack[cleandirs]`。建议点明改补丁后若实际重跑解包，会先清空编译目录，不能据此期待只重编 DTB。另述编译目录保留时的 Kbuild 增量行为与 sstate 命中。
- **Y8-003 · 非阻断建议，writer，L707～717、770～782、812～825**。本次 `rpm.log` 及实际目录均支持 `$KWORK/recipe-sysroot-native/usr/bin`。建议在 L707 补充，若只恢复部署件且缺少编译目录或原生工具，可先做部署文件和模块归档检查，跳过依赖工作目录的比对及 RPM 查询。
- **核验与边界**　配方、defconfig、DTS 节选摘要匹配。实查 `run.do_compile` L150～157、203～204，`Image` 和 DTB 同属编译任务，模块另编。`conf.c` L793～809、842～845 与配置解释相符。L631～643 与筛选结果一致，构建前后版本、路径、`loop.ko` 及 RPM 输出可追溯，`pkgdata` 确认 `kernel-module-loop-6.6.0` 提供 `kernel-module-loop`。本轮未重跑构建或启动，未验证冷下载、仅恢复缓存、模块安装或自动加载。

#### qemu-engineer 评审

- `qemu-engineer`，2026-12-16，**pass**。审阅 writer 稿 `beab19c` 的 §8.3～8.5（blob `0b7744a`）及第 7 章衔接（`603a9e2`）。对照工程 `e056d4b`、12 月 15 日两份归档及虎机源码，QEMU 范围内读者主线无阻断项。本轮未重跑构建或启动。
- **预装与入口，L428～439、865～886、913～974**。第 7 章 `fip.log`、`bin-after.sha256` 与第 8 章 `protected.sha256` 对上 BL1、FIP 和 U-Boot。`boot.argv.json` L17～20 的两项 `loader` 均用 `force-raw=on`，省略 `cpu-num`，分别预装 `Image@0x42000000` 和 `tiger.dtb@0x46000000`，保留地址 0 的 BL1 复位入口（QEMU `9dc70a6` 的 `hw/core/generic-loader.c` L50～54、93～105、156～158）。`boot.serial.log` L30～51、88～126 按 LF 计行，依次可见 BL2 装入 BL33、BL31 指定非安全 EL2h 入口 `0x48000000`、U-Boot 核对魔数和树头、`booti` 搬树到 `0x7fb95000` 及 Linux 首行。九条命令与串口摘录均吻合。内核入口与寄存器的证据边界同 A8-001。
- **已知限制，L384～398、947～974、997～1038**。`decompiled.dts` L33～45 的两个时钟引用指向同一 24 MHz 源。串口 L125～126 证实 `pl11` 在 `0x09000000` 以 MMIO32 启用早期控制台。板型补丁 `0001-arm-add-minimal-tiger-machine.patch` L140～154 只接轮询串口，缺 GIC、UART IRQ 和定时器 PPI。串口 L157～171 记录定时器探测失败、panic 和退出，`boot.exit` 的 0 属于宿主。普通串口中断、定时器中断投递及根挂载均未验证。
- **Q8-001 · 非阻断建议，writer，L1026～1028**。两处频率容易混淆。建议补一句，板型已设置 CPU 的 `cntfrq`，Linux DTB 缺架构定时器节点，驱动未初始化，`arch_timer_get_rate()` 读到的驱动变量仍为零。可对照上述补丁 L140 和 Linux 6.6 `drivers/clocksource/arm_arch_timer.c` L73、1073～1075、1460～1461。

#### reviewer 独立审校

- `reviewer`，2026-12-16，**revise**。通读 `beab19c` 第 8 章（blob `0b7744a`），对照第 7 章定稿、第 9 章草稿及 12 月 15 日两份归档。只读核对虎机 `meta-tiger@e056d4b` 四文件摘要与 `final.sha256` 一致。以下修订归 writer。
- **R8-001 · 主线需修，L19～40、50～62、605～646，与 Y8-001 一并处理**。实查 `chapter7@f8c3362` 到本版新增配方、配置种子和补丁，机型文件增加两行。两版干净时 `status --short` 都无输出。停在前版的读者缺文件，已取得本版的读者照 L50 查询又得不到旧值。保留 §8.1.1 三条命令，在 §8.1.2 指明本章配套取件位置和版本，保留上一章构建目录。把 L50 改为回看 `original.vars` 的历史摘录。验收时从第 7 章接入，四文件就位后首次查询在 §8.5.1 初始化后执行，应得到 `build1.vars` 的 `PN="linux-tiger"`，无需切回旧版。
- **Y8-002 · 表述需修，L400～408**。实查 Poky `77d1feb` 的 `base.bbclass` L142、159 与 `kernel.bbclass` L182。请明示本例改补丁后若重跑解包会先清空 `${B}`，分开讲保留编译目录时的 Kbuild 增量与 sstate 恢复。
- **R8-002 · 非阻断建议，L460～462、515、768、913～927**。依 `layout.log` 从偏移 8 按小端读三个 64 位数，得到 `0`、`0x490000`、`0xa`。可在核对文件长度处补这一读法，便于读者复算预留上界和入口。串口只读了镜像魔数，证据边界同 A8-001。
- **实测范围**。配方和 defconfig 节选拼合后摘要吻合。构建、部署与 RPM 示例可由 `build1.log`、`artifacts.log`、`rpm.log` 核对。两章 helper、启动配置、BL1、FIP、U-Boot 摘要相同，`boot.cmd`、`boot.uboot.cmd` 与正文启动参数和九条命令一致。`boot.serial.log` 支持 Linux 6.6.0 停在架构定时器初始化，退出 0 属宿主。本轮未重跑，未验证冷下载、仅恢复缓存、模块加载、中断投递和根挂载。
- **R8-003 · 后章处理，不阻断本章**。同 A8-002，保留 L1050 的停止边界。第 9 章 L9、624～628、715 还假定已到根挂载、要等内核仓库和占位 `SRCREV`。请从 `time_init()` 接起，按 D-024 的官方压缩包和层内补丁重核取件及构建依赖。

#### project-manager 汇总与用户通读

- project-manager，2026-12-16。四份意见均已收到。架构与 QEMU 范围通过，Yocto 和独立审校要求修订。本轮结论为 `revise`，适用于书稿 `beab19c` 的第 8 章。PM 对照 `original.vars`、`build1.vars`、`layout.log`、`boot.serial.log` 和下一章开头复核了主要问题。此次未重跑构建或启动。
- **需修 1（R8-001、Y8-001）**　保留 §8.1.1 三条命令。§8.1.2 说明怎样取得本章对应的 `meta-tiger` 版本，核对三个新增文件和机型配置中的两行设置。`git status --short` 不能区分两个干净版本。§8.2.1 只回顾上一章的 `linux-dummy` 结果。读者在本章环境首次查询应在 §8.5.1 得到 `PN="linux-tiger"`。修后按第 7 章起点核对一次操作顺序。
- **需修 2（Y8-002）**　§8.3.5 明确区分更改配方补丁后实际重跑 `do_unpack` 时清空 `${B}`、保留编译目录时 Kbuild 的增量行为和直接恢复任务结果三种情况。避免暗示只重编 DTB。
- **建议**　按 A8-001、R8-002 补镜像头字段读取方法，标明入口寄存器由源码推导。按 Q8-001 说明设置 `cntfrq` 与驱动成功初始化的区别。按 Y8-003 标明哪些步骤需要保留内核编译目录和 RPM 工具。PM 建议沿用第 7 章体例，§8.5.2 精简缓存统计说明，将两条查询分别对照输出，§8.5.8 退出 QEMU 后直接转入小结。
- **后章衔接（A8-002、R8-003）**　第 9 章 L9 仍写根挂载失败。后续修订从本章 `time_init()` 停止处接续，先核对主机上的 UBI 制作步骤，板上挂载依赖定时器、中断与存储链路另行验证。同步清理旧内核仓库、占位版本和过期节号。
- **下一步**　用户继续通读同一版本。意见到齐后由 writer 统一处理，说明取舍并交相关成员复核。第 8 章保留 `in_review`，未批准或发布。

### 第 8 章通读意见（2026-12-15）

- 用户要求 §8.1.1 沿用上一章的精简格式，内核使用自己的 Linux，不再沿用 `linux-yocto`。由 writer 先在 `fe6e8c7` 基础上把版本核对缩为三条命令。原先的版本、配置和运行记录保留为历史依据，后续内核实验需按选定源码重新核对。
- 用户明确 [D-024](DECISIONS.md#d-024第-8-章用独立配方构建官方-linux-66)。PM 已核对 §8.1.1 工作树稿 `c4c4e7e24de295264b6785e65b663725d363be53`，仅保留与 §7.1.1 相同的三条命令。
- 本次在原通读轮中扩大配套修改范围。yocto-engineer 在 `tiger:/home/oops/workspace/meta-tiger` 的现有 `feature/t-020-chapter7-review@0263eb2bce797aadda88712dfe9253a00aa033b2` 工作树提供独立配方、板级配置、DTS 补丁和机型选择，目标 `main@75875ec9c4c9cbfc49f56f5e831e543aa27a479f`，不改第 7 章固件或其提交。核实上游校验值、配方、部署文件、模块包、实际串口及停止点。writer 依照新实测全面更新第 8 章。保持现有三仓库分支，不提交、推送或发布。

- 2026-12-15 PM 核对当前稿 `0b7744ad9e718e770f78ab534abb3a8a85f5ea93` 的 §8.1.1 和第 7 章命令逐字相同。工程四文件摘要与归档一致，已复核源码包 SHA-256、配方、部署文件大小、9 条 U-Boot 命令、启动输出、14 段 Bash 语法和节号。第 7 章正文仍为 `335be33`。

### 项目经理的通读核对（2026-12-14）

- 核对稿 `623820e`。§8.2.1 中 `KERNEL_IMAGETYPE` 的来源为第 5 章，但用 `bitbake -e virtual/kernel` 检查 `qemuarm64` 提供者的实际示例在第 2 章第 185 行。请 writer 更正后一处回指，保留第 5 章配置的引用。已对照实验增量、实际串口与配置文件，书稿命令按统一目录表述。
- writer 已修正上述一处引用。项目经理对比确认仅第 62 行变化。当前通读稿 blob `fe6e8c7bdd9be10382ea29c59f225dc4ddac84f8`，文件 SHA-256 `08a22572681d01d283f4472774923ce598b32fc7dce54b2b277e766defc368a1`。复查六节顺序、55 个围栏、10 段 Bash 语法、实验记录摘要、串口和第 7 章原稿摘要均通过。

### yocto-engineer 的第 8 章内核隔离核验（2026-12-14）

- **交给 writer 的结论**　第 7 章原机型没有可启动的内核。应用下述实验增量后，原 TF-A 和 U-Boot 可把控制权交给 Linux，PL011 早期串口可见。两次均在架构定时器初始化处 panic，尚未尝试挂载根文件系统。旧稿的根文件系统报错不能作为本章实测终点。
- **输入和复现**　以 `tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-020-chapter7-review@0263eb2bce797aadda88712dfe9253a00aa033b2` 导出副本。Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`，meta-arm `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`，BitBake 2.8.1，poky 5.0.20。实验根目录 `tiger:/home/oops/workspace/build/t021-kernel-1214/` 中保留 `REPRODUCE.md`、`meta-tiger/`、`b/` 和 `t021-kernel.patch`（4,324 字节，SHA-256 `6eb0bbfd1824a12d3a379ad33322a977525abbdc7cc7aa5855400dfb21700aab`）。另一次对干净导出执行 `git apply --check -p1` 和应用后 `diff -qr` 一致。独立配置排除 devtool 工作区，禁用联网，复用下载、sstate 及已有 uninative，未核验冷下载。
- **提供者**　`bitbake -e virtual/kernel` 原为 `linux-dummy 1.0`。只指定 `PREFERRED_PROVIDER_virtual/kernel = "linux-yocto"` 退出 1，诊断为 `incompatible with machine tiger-aarch64 (not in COMPATIBLE_MACHINE)`。独立 local.conf 在加载机型前选 `qemuarm64`，对照为 `linux-yocto` 的 `v6.6/standard/qemuarm64`，不能沿用原 local.conf 后置改名代替此对照。
- **四个文件**　`conf/machine/tiger-aarch64.conf` 指定提供者和 `KERNEL_DEVICETREE = "tiger/tiger.dtb"`。在 `recipes-kernel/linux/` 下用 `linux-yocto_6.6.bbappend` 为本机型扩展兼容性，配合 `linux-yocto/defconfig`、`linux-yocto/0001-arm64-dts-add-tiger.patch`。精简配置用 `--allnoconfig`，首轮网络测试配置项不匹配，按机型移除无关片段后复验。最终 `meta2.vars` 为 `linux-yocto 6.6.151+git`，`v6.6/standard/base`，`SRCREV_machine=5ae544e1312ed5b4ed130d22ff1f44333494c4c3`，`SRCREV_meta=dd201eb6ec53179f45836d41610ca68c725d28e2`。
- **构建与包格式**　`source /home/oops/workspace/poky/oe-init-build-env /home/oops/workspace/build/t021-kernel-1214/b` 后 `bitbake virtual/kernel` 最终退出 0，994 项中 968 项无需重跑。`b/tmp/deploy/images/tiger-aarch64/` 下 `Image` 4,505,608 字节、独立 Linux `tiger.dtb` 804 字节，均与编译输出逐字节相同。唯一的模块配置为 `CONFIG_BLK_DEV_LOOP=m`。`PACKAGE_CLASSES="package_rpm"`，在 `b/tmp/deploy/rpm/tiger_aarch64/` 查到 `kernel-module-loop-6.6.151-yocto-standard`。初查遇到宿主 RPM 数据库和工具路径问题，直接使用配方原生 rpmdb 在实验目录初始化后查询通过，见 `rpm-final.log`。包内和模块归档均有 `lib/modules/6.6.151-yocto-standard/kernel/drivers/block/loop.ko`，未测试安装或加载。
- **交接与停止位置**　完整 `runqemu` 命令、实参和串口命令见 `boot.cmd`、`boot.argv.json`、`boot.uboot.cmd`。沿用第 7 章 `tfa-image-tiger-aarch64.qemuboot.conf nographic nonetwork` 和 QEMU 8.2.7，仅用两个无 cpu-num 的 loader 预装 Image 和 Linux DTB。DTS 为单核 Cortex-A53、可用内存 `[0x41000000,0x80000000)`、PL011 及其时钟。Image 按头部占用 `[0x42000000,0x424a0000)`，DTB 在 `[0x46000000,0x46000324)`。BL1、BL2、BL31、U-Boot 2024.01 顺序可见，`md.l 42000038 1` 读到 `644d5241`，`fdt addr 46000000` 后 `fdt header` 报 `0xd00dfeed`。执行 `setenv bootargs earlycon=pl011,mmio32,0x09000000 keep_bootcon loglevel=8 panic=0` 和 `booti 42000000 - 46000000`，设备树移至 `0x7fb95000`。串口依次可见 `Linux version 6.6.151-yocto-standard`、`Machine model: tiger`、`printk: bootconsole [pl11] enabled`、`nr_cpu_ids=1`、`timer_probe: no matching timers found`、`Kernel panic - not syncing: Unable to initialise architected timer.`。设备树未声明 GIC 或定时器中断。Ctrl+A 再按 x 后宿主退出 0。未验证完整系统、存储及 rootfs。
- **证据和终态**　[精简原始记录](artifacts/work-records/t021-chapter8-kernel-raw-20261214.tar.gz) SHA-256 `1db8274823f3ebaf4f32f8e9d65412a28de14bbb50ee74b49904217783d80518`。解包根目录对应虎机实验的 `log/`，正文取 `build2.log`、`artifacts.log`、`decompiled.dts`、`rpm-final.log`、`boot.serial.log`、`check.log`，首轮记录仅供对照。`end.log` 确认原配置、QEMU 开发追加文件、BL1、FIP、U-Boot、启动配置和 helper 摘要未变，原工程干净。实验增量仅在虎机隔离目录，未改书稿、未提交、未发布。

### writer 的第 8 章通读稿修订与自查（2026-12-14）

- **工作树稿**　已在 `D:/book-yocto` 的 `feature/t-020-chapter7-review@1e9d98d4617f049470cc5fb6b22659588639f822` 保存 `yocto/task09-8-集成LinuxKernel：让板子_活过来_.md`。原 blob `9d97fb18a2a2528d727d654ef06c63b2a5eb8661`，新 blob `623820ebabde9fa66235d441be7f62a4e9ada082`，文件 SHA-256 `770d9e17d207bec0da97a2aed2fb73d5ca7c4852869924ad1187a68461c8d6f1`。第 7 章仍为 `335be330fdb5cf27fca4e40efcc94cb9a359e5b7`。未改其他章节、`debug.log` 或配套工程，未提交、推送或发布。
- **正文和依据**　承接 `run bootcmd`，按第 7 章体例组织六节。§8.1～8.3 对照 `0263eb2` 导出副本的四文件增量（补丁 SHA-256 `6eb0bbfd1824a12d3a379ad33322a977525abbdc7cc7aa5855400dfb21700aab`）、Poky `77d1feb` 和上方归档，核对 `linux-dummy`、只改首选时的兼容性错误、最终配方、11 行配置、两份 Makefile 和 48 行 DTS。§8.4～8.6 按 U-Boot、内核源码和最终一次串口记录区分文件长度与头部占用、两份 DTB、`booti` 交接和定时器初始化失败。C-W11、C-W12、C-W13、C-W16 的旧示例改用本次增量、`build2.log`、`artifacts.log`、`rpm-final.log` 和实测启动链，X-1 采用 RPM。按 D-017 删去 C-W14、C-W15 所涉旧演示，未据此认定旧实验通过。
- **回读自查**　1 个章题、6 节、24 个小节、55 个闭合代码块，节号、16 处节内外引用、地址表列界和旧引用扫描通过。10 段 Bash 单独及合并执行 `bash -n` 通过。18 组示例输出共 101 行逐行对应归档，九条 U-Boot 命令与 `boot.uboot.cmd` 顺序一致。将内核部署路径换算为书中布局后，比对了 `boot.cmd` 和 `boot.argv.json` 中两个装载器的实参。第 8 章 `git diff --check` 通过。
- **尚待核验**　四文件增量尚未公开配套。本次依据隔离目录离线复用缓存的记录，正文按 `/home/oops/workspace/build` 统一路径。未新跑构建或启动，未验证该统一目录全流程、冷下载、模块安装和自动加载。Linux 停在 `time_init()`，尚未尝试挂载根文件系统。GIC、定时器中断、存储和用户空间另需验证。
- **后章回指**　请在对应章节修订时核对第 9 章开头的根挂载报错及第 527 行旧 §8.10、第 10 章第 460 行旧 §8.10 传参、第 11 章第 236 行旧 §8.7 包格式注记、第 14 章第 735 行及第 15 章第 62 行旧 §8.9 引用。本轮交项目经理核对通读稿，待用户通读。

### yocto-engineer 的官方 Linux 6.6 独立配方和实测（2026-12-15）

- **结论**　按 D-024 对照第 8 章输入稿 `c4c4e7e24de295264b6785e65b663725d363be53` 核验。在书中原目录完成 `virtual/kernel` 选取、内核与模块构建、部署比对及启动。第 7 章 TF-A 和 U-Boot 已启动 Linux 6.6.0，早期串口可见，仍在架构定时器初始化时 panic。请 writer 使用本次实测替换 12 月 14 日的旧配方、版本、地址上界和包名。
- **版本与文件**　`tiger:/home/oops/workspace/meta-tiger` 的 `feature/t-020-chapter7-review@0263eb2bce797aadda88712dfe9253a00aa033b2` 加以下四个未提交文件变更。Poky `77d1feb37e280733684ae8a9449fb031d5d7ff40`、meta-arm `0a4b911d9fd63ab29c4532a907fae3282dbdcfe4`，BitBake 2.8.1，poky 5.0.20，`MACHINE=tiger-aarch64`。四项构建前后摘要相同，见 `files.log` 和 `final.sha256`。

| 工程相对路径 | 变更及 SHA-256 |
|---|---|
| `conf/machine/tiger-aarch64.conf` | 只加 `PREFERRED_PROVIDER_virtual/kernel = "linux-tiger"` 和 `KERNEL_DEVICETREE = "tiger/tiger.dtb"`，保留 `KERNEL_IMAGETYPE = "Image"`。 `1b563465a48cd478fe126ccbfc874c2e25f4d83044dd97353dc7329e7dc05138` |
| `recipes-kernel/linux/linux-tiger_6.6.bb` | 新增独立配方，`7db9dffa5c5d2b6a268a91ba161e5f673ec85a9378ab803db38af211a9f25c52` |
| `recipes-kernel/linux/linux-tiger/defconfig` | 11 行，`19799e5072427aaf3d795434ddfa9e6833b124fca77849b12f59af7a40de3788` |
| `recipes-kernel/linux/linux-tiger/0001-arm64-dts-add-tiger.patch` | 官方 6.6 的 DTS Makefile 与补丁基线相同，原补丁直接应用，`bd351e8577b0eaf0ca9fd03b92e573ef70552ad2cc96a65a10eb6c7b858385c6` |

- **§8.2～8.3**　缓存 [linux-6.6.tar.xz](https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.6.tar.xz) 的 SHA-256 为 `d926a06c63dd8ac7df3f86ee1ffc2ce2a3b81a2d168484e76b5b389aba8e56d0`，与 [kernel.org 清单](https://cdn.kernel.org/pub/linux/kernel/v6.x/sha256sums.asc) 相同。包内及解包后 `COPYING` 的 MD5 均为 `6bc538ed5bd9a7fc9398086aedcd7e46`。配方直接 `inherit kernel`，追加 `flex-native`，限定 `^tiger-aarch64$`。取件用发布包 SHA-256，去掉旧稿的双 Git 分支与 SRCREV、内核元数据仓库、配置片段剔除和 `KCONFIG_MODE`。实际类与配置命令见 `resolved-includes.log`、`config-command.log`。通用类的 `do_symlink_kernsrc` 使 `S` 指向 `/home/oops/workspace/build/tmp/work-shared/tiger-aarch64/kernel-source`。`KERNEL_CONFIG_COMMAND` 执行 `oe_runmake -C ${S} O=${B} KCONFIG_ALLCONFIG=${WORKDIR}/defconfig allnoconfig`，11 项逐一匹配最终 `.config`，PL011 控制台和 earlycon 均内建。
- **§8.5 构建与检查**　修改前 `bitbake -e virtual/kernel` 为 `linux-dummy 1.0`，修改后为 `linux-tiger 6.6`。无内核外部源码覆盖。沿用当前层和已有下载、sstate，内核构建不需要 `-R`。以下命令按实测目录整理，构建后再查 `KERNEL_VERSION`。详见 `original.vars`、`build1.vars`、`build1.log`、`final.vars`、`artifacts.log`、`rpm.log`。

```bash
source /home/oops/workspace/poky/oe-init-build-env /home/oops/workspace/build
bitbake-layers show-layers
bitbake -e virtual/kernel | grep -E '^(B|FILE|KERNEL_DEVICETREE|KERNEL_IMAGETYPE|MACHINE|PACKAGE_CLASSES|PN|PV|S|SRC_URI|WORKDIR)='
bitbake virtual/kernel
bitbake-layers show-recipes linux-tiger
bitbake -e virtual/kernel | grep '^KERNEL_VERSION='
KWORK=/home/oops/workspace/build/tmp/work/tiger_aarch64-poky-linux/linux-tiger/6.6
KB="$KWORK/build"
DEPLOY=/home/oops/workspace/build/tmp/deploy/images/tiger-aarch64
cat "$KB/include/config/kernel.release"
grep '=m$' "$KB/.config"
wc -c "$DEPLOY/Image" "$DEPLOY/tiger.dtb"
cmp "$KB/arch/arm64/boot/Image" "$DEPLOY/Image"
cmp "$KB/arch/arm64/boot/dts/tiger/tiger.dtb" "$DEPLOY/tiger.dtb"
tar -tzf "$DEPLOY/modules-tiger-aarch64.tgz" | grep -E '\.ko(\..*)?$'
find /home/oops/workspace/build/tmp/deploy/rpm/tiger_aarch64 -name 'kernel-module-loop-*.rpm'
```

- 构建退出 0，871 项任务全部成功，其中 843 项无需重跑。首次构建前实测 `KERNEL_VERSION="None"`，构建后为 `6.6.0`，与配方 `PV="6.6"` 分开写。补丁正常应用，`patch.log` 有未集成上游 pytest 的 `unimplemented-ptest` 提示，未执行 ptest。唯一的模块选项是 `CONFIG_BLK_DEV_LOOP=m`。包格式 `package_rpm`，文件 `kernel-module-loop-6.6.0-6.6-r0.tiger_aarch64.rpm`，SHA-256 `a981ad4f1f792f249ed7808a017d10cd823b4a5094c58c422f557ca83d575969`。按 §8.5.4 用配方原生 `rpmdb` 在独立临时目录初始化，`rpm -qp`、`-qpl`、`--provides` 均通过。包名 `kernel-module-loop-6.6.0`，提供 `kernel-module-loop`，包内与模块归档均含 `lib/modules/6.6.0/kernel/drivers/block/loop.ko`。
- **§8.4 地址**　两次 `cmp` 均退出 0。`Image` SHA-256 `85c71fa7afade72c1513047b9216126b5c4efd5ac5d3a841bfcac68ff960d4c1`，文件长 4,438,024 字节（`0x43b808`），从 `0x42000000` 写到不含 `0x4243b808`。头部 `text_offset=0`、`image_size=0x490000`、`flags=0xa`，需保留 `[0x42000000,0x42490000)`。独立 Linux `tiger.dtb` SHA-256 `d330ed31c3aa63b84253f3123bb5f9e54c4b9d531a096e045e8a9f4a49df89da`，804 字节，初始 `[0x46000000,0x46000324)`，U-Boot 将它移到 `0x7fb95000`。U-Boot 自身控制树位于 `0x7fb9dbe0`，大小 `0x200`。见 `layout.log`、`decompiled.dts` 和 `boot.serial.log`。
- **§8.5 启动**　原第 7 章 QEMU 8.2.7 helper 和 `tfa-image`，完整命令与实参见 `boot.cmd`、`boot.argv.json`、`boot.uboot.cmd`。两次预装只写入 Image 和 Linux DTB，均无 cpu-num，保留原 BL1 和 FIP 入口。

```bash
runqemu /home/oops/workspace/build/tmp/deploy/images/tiger-aarch64/tfa-image-tiger-aarch64.qemuboot.conf nographic nonetwork 'qemuparams=-device loader,file=/home/oops/workspace/build/tmp/deploy/images/tiger-aarch64/Image,addr=0x42000000,force-raw=on -device loader,file=/home/oops/workspace/build/tmp/deploy/images/tiger-aarch64/tiger.dtb,addr=0x46000000,force-raw=on'
```

在同一串口提示符执行以下命令。

```text
version
bdinfo
md.l 42000038 1
fdt addr 46000000
fdt header
fdt print /memory@41000000
setenv bootargs earlycon=pl011,mmio32,0x09000000 keep_bootcon loglevel=8 panic=0
printenv bootargs
booti 42000000 - 46000000
```

- BL1、BL2、BL31 与 U-Boot 2024.01 顺序可见，BL2 从 FIP 装入 180584 字节的 BL33 到 `0x48000000`。U-Boot 核对 Image 魔数 `644d5241`、DTB 魔数 `0xd00dfeed`，内存 `[0x41000000,0x80000000)`。接着看到 `Starting kernel ...`、`Linux version 6.6.0`、`Machine model: tiger`、`printk: bootconsole [pl11] enabled`、`nr_cpu_ids=1`。最后为 `timer_probe: no matching timers found` 和 `Kernel panic - not syncing: Unable to initialise architected timer.`，对应官方 6.6 的 `drivers/clocksource/timer-probe.c:44` 和 `arch/arm64/kernel/time.c:60,66`。Ctrl+A 再按 x，宿主退出 0。未到 rootfs 挂载，未扩展 GIC、定时器中断或存储，未验证模块安装、加载、冷下载和完整系统。
- **证据和终态**　[本轮精简原始证据](artifacts/work-records/t021-chapter8-linux-tiger-6.6-raw-20261215.tar.gz) SHA-256 `85101388401a3166b8ac44ed4f578eb8003b5f6dc10a5e397671ac3795b941f1`，虎机原始路径 `/home/oops/workspace/build/t021-linux-tiger-1215/log/`。见 `exit-codes.log`、`check.log` 和 `end.log`。原 21 个部署路径及配置、QEMU 开发追加文件与 helper 共 25 项摘要不变。既有第 7 章提交、用户配置、原稿和旧实验保留，工程仅上述四项在工作树，未暂存、提交或发布。交 writer 按本次结果同步通读稿。

### writer 的官方 Linux 6.6 通读稿修订与自查（2026-12-15）

- **版本**　按 D-024 在 `D:/book-yocto` 的 `feature/t-020-chapter7-review@1e9d98d4617f049470cc5fb6b22659588639f822` 保存 `yocto/task09-8-集成LinuxKernel：让板子_活过来_.md`，工作树 blob 从 `c4c4e7e24de295264b6785e65b663725d363be53` 更新为 `0b7744ad9e718e770f78ab534abb3a8a85f5ea93`，文件 SHA-256 `c261ba484bab0002fac39612af1fc188142ffdaa6d270b67bbada4a9b4885bf3`。§8.1.1 三条命令原样保留，第 7 章仍为 `335be330fdb5cf27fca4e40efcc94cb9a359e5b7`。
- **依据与处理**　只读核对 `meta-tiger@0263eb2` 上四项工作树改动，摘要与上方 12 月 15 日归档一致。§8.1～8.3 按独立配方、官方压缩包、`inherit kernel`、`KCONFIG_ALLCONFIG` 与 `allnoconfig` 重写，逐项核对 19 行配方、11 行配置和设备树补丁。§8.4～8.6 采用本次 `build` 下不带 `-R` 的实测，区分 `PV=6.6`、构建前 `KERNEL_VERSION="None"` 与构建后 `6.6.0`。同步镜像、RPM、`booti` 和串口记录，Linux 仍停在架构定时器初始化，未到根挂载。
- **自查与边界**　六节、24 个小节、63 个代码块及 18 处节号引用已核对。14 段 Bash 分段与合并 `bash -n` 通过，21 组示例输出共 112 行与新归档逐行一致。九条串口命令、两个装载器实参、镜像头与地址表、旧版本残留扫描及 `git diff --check` 通过。作者未重跑构建或启动。缓存外首次下载、模块安装与加载、定时器中断、存储和完整启动尚未验证。本轮只改第 8 章及本回复，工程和书稿均未提交。

## 记录样式（不是真实任务）

```text
## T-001：任务标题
- 负责人：<member-id>
- 状态：todo
- 授权来源与日期：<用户直接指派或项目经理安排的可核对依据>
- 目标与范围：<实际授权的结果和边界>
- 输入与依赖：<任务、决定、资料版本；无则写无>
- 优先级：未设定
- 完成条件与确认方式：<可检查的条件；是否需评审，实际确认人>
- 进展：尚未开始
- 成果与验证证据：暂无
- 阻塞与下一位行动人：无
- 更新日期：<实际日期>
```

普通进展更新对应任务。更换负责人、重新打开或取消任务时保留原因、日期和已有成果；历史编号不复用。

## 可选的任务内评审样式（不是真实评审）

需要轻量评审时，将以下小节放到相应任务下；不要求为每位评审者另建任务、交接或报告。使用条件和写入责任见根项目运行协议第 4.1 节。

```text
### 本轮评审：<受评成果 ID、版本、轮次>
- 受评正文：<路径>
- 安排来源与日期：<用户或有权项目经理的明确安排>
- 参与成员、各自范围与完成条件：<member-id 及对应要求>
- 本轮进度与下一位行动人：<依据实际意见记录，不代写结论>

#### <member-id> 的意见
- 日期、评审依据与未覆盖项：<实际信息>
- 结论：<pass / revise / blocked；未提交时写尚未评审>
- 问题：<本轮唯一编号、位置、依据与影响、建议、原稿责任人；无问题则写无>
- 作者处理回复：<作者填写，注明问题编号与修订版本>
- 复核：<实际复核人、问题编号、版本、结果及证据；未复核则写待复核>
```

评审者只更新自己的意见与复核，作者填写处理回复；本轮全部意见提交后才修改受评正文。后续轮次保留前轮记录，不覆盖旧结论。
