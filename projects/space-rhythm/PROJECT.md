# space-rhythm（太空律动）

项目 ID：`space-rhythm`

- 当前框架基线为 `v0.0.7`，发布提交为 `91d084606f710740ed21ab5dcfec89f33fa8c4a6`。项目使用 TEAM 版本 3 和 WORKSPACE 版本 1。
- 2026-12-13，按用户要求将 `project/space-rhythm` 从 `v0.0.4` rebase 到 `v0.0.7`。升级前本地和远程项目头均为 `930a561ba440a2e02ed3e90f7ca551208133c56a`，本地恢复标签为 `archive/space-rhythm-before-v0.0.7-20261213`。逐一核对了 6 个项目提交的补丁、项目目录树和忽略规则，均与升级前一致。
- 升级时本地 `feature/space-rhythm/t-045-manual-reproduction` 与原项目头一致，T-045 仍在进行。产品仓库 `main` 的提交为 `58144c029091d8390e6e9616233c522c7423ec0e`，与 [WORKSPACE.yaml](WORKSPACE.yaml) 一致。

## 提前采用的代码规范

2026-12-13，按用户要求从 `opc-v0.0.8-dev` 引入两项[软件工程](../../knowledge/software-engineering.md)默认规范，供项目成员在现有约定未覆盖的地方使用。正式框架基线为 `v0.0.7`。

- C++ 和 CMake 源提交为 `c1adda6e3b44a7090af3e7199217568e5bf7918d`，项目提交为 `692a322`。
- HTML、CSS 和 JavaScript 源提交为 `d52ff5849628f32743b9ce50e50dab30917a0c1e`，项目提交为 `4cfb39d`。

默认规则可能与现有模块的命名或缩进惯例冲突，优先遵循项目已确认的规范、仓库格式化配置和模块既有风格。两项补丁均与源提交等价，框架校验和 60 项测试通过。升级到包含这些补丁的正式版本时，按补丁等价性去重。

2026-12-25，按用户要求同步本地 `opc-v0.0.9-dev` 的共享规范（源提交 `8626215c0cd906597fc2dcd0cffcfea0b8719d6b`，项目提交 `5a0bd50`）。文本编码与换行沿用 [D-019](DECISIONS.md)，C++ 函数体和头文件格式见 [D-025](DECISIONS.md) 及 [A-040](artifacts/A-040-code-style.md) 0.5。框架基线保持不变。

2026-12-25，按 [D-027](DECISIONS.md) 同步本地 `opc-v0.0.9-dev` 的 C++ 命名空间规则（源提交 `8da48faa224ebdc95540e973cee966366ebc90ad`，项目提交 `73b58ed`），见 [A-040](artifacts/A-040-code-style.md) 0.7。

本次同步让框架示例与项目的 C++ 规范保持一致。迁移旧代码时，文件内辅助函数可能与同名声明冲突，按 D-027 检查作用域。两项补丁均与框架源提交等价，框架校验和 60 项回归测试通过。后续升级时按补丁等价性去重。

## 框架升级历史

- 历史框架基线：`v0.0.4`（提交 `464ca52aafc6c73ff780a7120acd3bf63c9d31dd`）。采用独立多仓库及 SSH 工作区声明、新增共享角色/技能和快进合并流程；后续 feature/bugfix 使用 `--ff-only`，框架发布保留 `--no-ff`，项目框架升级继续使用 rebase。TEAM 版本 3、WORKSPACE 版本 1 及底层 `knowledge` 字段不变。
- 升级记录：2026-10-12，依据本会话用户“先同步下最新代码，然后将项目升级到v0.0.4框架”的授权，同步 OPC 远程引用并将两条项目独有提交 rebase 到正式 `v0.0.4` 标签之上，没有新增升级 merge commit，也没有活动项目开发分支需要迁移。升级前项目头为 `44b0c73524d394be44e40dd18dec973f00d016ad`，恢复标签为 `archive/space-rhythm-before-v0.0.4-20261012`；重放后项目目录树、既有忽略规则及工作区声明与升级前一致，结构校验和全部 60 项框架测试通过。产品 checkout 精确匹配 `58144c029091d8390e6e9616233c522c7423ec0e`，本次不推进产品版本。已有成员会话保持原身份，后续工作前按会话协议刷新新版规则。
- 历史框架基线：2026-10-08 将项目提交 rebase 到重新发布的 `v0.0.3`（提交 `6f79b98e219e0bbf8f7de45dd35ec54c2a6f1f07`）正式标签之上，采用角色/技能术语、项目历史工作流、会话消息边界和项目升级 rebase 规则。此前 `v0.0.2` 升级、工程角色与技能回灌及归档记录继续有效。
- 分支迁移：2026-09-28 从原 `master`/`space-rhythm` 历史收敛为 `project/space-rhythm` 的干净项目基线；迁移前完整历史由 `archive/2026-09-28/master-with-strategy` 和 `archive/2026-09-28/space-rhythm` 保存。

## 建项信息

- 建立日期：2026-09-07。
- 用户请求来源：本会话用户于 2026-09-07 明确请求“帮我创建 space-rhythm 项目”。
- 建项记录人：框架超级管理员，依据上述建项授权。
- 当前阶段：一期 MVP 个人试用工程、工程根迁移及迁移后未签名 Windows 交付复验均已完成。D-016 与 T-040～T-042 的验证事实继续有效；依据 D-017，当前产品源码已迁入独立 `space-rhythm` 仓库，OPC 只保留项目治理资料、成果和证据。用户可继续个人试用，后续使用中发现的问题另立缺陷或任务；T-022/T-038 证据和冻结包保留为迁移前基线。

## 目标与约束

- 新工程的[代码风格](artifacts/A-040-code-style.md)由 OPC 维护。文件格式按 [D-019](DECISIONS.md) 执行。新工程和本项目资料的所有文本文件统一使用 UTF-8（无 BOM）编码和 Unix LF（`\n`）换行。
- [T-048、T-051](TASKS.md) 的新工程按 [D-022、D-023、D-024](DECISIONS.md) 使用 vcpkg 构建 FFmpeg 和 Qt 6.12.1，默认安装 GoogleTest。D-020 的预编译包方案已由 D-022 取代。原工程的 [WORKSPACE.yaml](WORKSPACE.yaml) 基线保持不变。
- 新工程业务模块按 [D-026](DECISIONS.md) 显式构建为动态库。只有头文件或尚无实现的模块使用 `INTERFACE`，加入实现时改为 `SHARED`。
- 目标：面向需要快速制作卡点内容的桌面音视频创作者，交付 Windows x64 独立桌面应用；一期以“视频到可编辑节奏音轨”为差异化主流程，以“音频到少量视觉模板”为配套流程，共用可编辑节奏事件时间线。依据 [D-001](DECISIONS.md) 与已批准的 [A-002 0.2](artifacts/A-002-audio-visual-rhythm-product-brief.md)。
- 范围：一期覆盖素材导入、分析、事件编辑与锁定、试听、项目保存/恢复、预览及安全导出；界面使用 Qt Quick/QML，算法核心使用 C/C++，目标平台与构建基线按 D-002～D-008 执行。
- 工程位置：按 [D-017](DECISIONS.md)，唯一产品工程根为独立仓库 `git@github.com:yinzhongkai/space-rhythm.git`，当前内容基线为 `58144c0`；本机建议按 [WORKSPACE.yaml](WORKSPACE.yaml) 检出到 OPC 同级 `../space-rhythm`。CMake/preset/vcpkg 入口以及 `cmake/`、`src/`、`tests/`、`tooling/` 和工程 `docs/` 均在该仓库根；历史工作流保存在 `.github/disabled-workflows/`，GitHub Actions 继续停用。项目管理资料、成果和验证证据留在 OPC 的 `projects/space-rhythm/`。
- 交付边界：按 [D-012/D-013](DECISIONS.md)，一期 Windows 交付仅限用户本人在当前 `TIGER` 及其自有电脑上使用的 `unsigned-engineering` 个人工程包，不公开分发、不交付第三方，也不承诺 SAC/WDAC 兼容。用户已自行关闭当前 `TIGER` 的 SAC，并将该主机指定为本阶段验证环境；这是个人设备安全取舍，不是软件建立了可信发布链，其他安全设置不随之放宽。
- 非目标：一期不生成完整歌曲，不纳入 VST3、Blender/GPLA、专业合成器、复杂效果器、现场演出集成、Linux 适配或默认深度学习模型。
- 交付物与验收要求：当前成果均以 `artifacts/` 索引和任务证据为准。按 D-015，T-029 已取消且不再是当前个人试用交付前置，产品效果、自然度、真实 VFR 和正式产品性能保持延期未评估；T-022 已完成端到端工程功能、故障恢复及可执行 G0～G4 证据，其中只有 G2 为工程范围通过，其余未确认或延期部分不得写成通过。个人未签名 Windows 交付的 T-036～T-038 均已完成，结论仅为 `pass(personal-unsigned,current-TIGER,SAC-off)`。任务完成不自动代表产品效果批准、公开分发或生产发布批准。
- 时间、资源与其他约束：尚未确认工期、预算、最低 Windows 版本、正式导出格式、产品默认音色和视觉风格。真实 VFR 原始素材、个人人工参考与盲评已由 D-015 延期到未来重开正式产品评估时补齐；当前个人试用不具备产品效果、VFR鲁棒性、独立多人证据或对其他用户的外推能力。公共签名证书、签名主体、发布渠道及独立 GUI 安装器已由 D-012 移出本阶段必选门禁，未来扩大分发范围时须重新决定。用户保证当前仓库各成员会话串行执行。

已确认范围与技术基线见 [DECISIONS.md](DECISIONS.md)。未知项保持待确认，不以原型默认值、合成样本或 draft 成果替代用户及相应确认人的决定。

## 确认与记录责任

- 默认最终确认人：提出上述建项请求的本会话用户；后续可由用户明确指定其他确认人。
- 协调记录维护人：[project-manager](members/project-manager.yaml)，按首名项目经理的默认建员约定指定，依据已确认内容整理协调记录。
- 框架与成员配置维护：由根目录超级管理员入口负责，不属于本项目成员或长期协调记录职责。
- 计划协调：由上述项目经理在已授权范围内维护团队计划；其会话尚未运行时，跨成员计划变化仍由用户确认。
- 专业职责与成员分工：以 [TEAM.yaml](TEAM.yaml) 登记的[成员文件](members/README.md)和共享角色为准；记录整理不授予其他角色职责。

## 交付约定

- 正式成果和验证证据位于 OPC 的 `artifacts/` 与 `evidence/`；产品源码位于 [WORKSPACE.yaml](WORKSPACE.yaml) 声明的独立 Git 仓库。源码修改先在外部仓库提交并验证，再更新 OPC 中的精确 revision、任务和证据。
- 用户保证当前仓库每次只有一个会话执行，前一会话完成或停止后再启动下一会话；框架不实现文件锁或自动调度。
- 每份文档默认维护一个当前版本，记录版本及批准依据；历史通过用户维护的 Git 追溯。
- 评审与批准要求在任务中明确。专业交叉评审由现有成员在原会话执行，不默认新建评审会话；用户保证受评版本可读取且不变，本轮全部评审者提交意见后作者再统一修订。采用根 [项目运行协议](../../PROJECT_PROTOCOL.md) 的评审、完成与状态规则。
- 默认在相关任务内记录轻量评审，需独立跟踪或正式报告时再拆分；具体已确认的验收要求不能自行降低。

## 成员配置记录

2026-09-07 建项时未指定首批成员，因此建立空团队；没有创建成员文件或启动成员会话。后续建员或调整时记录实际日期、用户授权来源、涉及成员 ID、变更内容及配置路径，此处不重复维护成员当前字段。

### 2026-09-07：新增项目经理

- 授权来源：本会话用户明确请求“帮我在 space-rhythm 项目中加一个项目成员，岗位是项目经理”。
- 配置变更：创建 [project-manager](members/project-manager.yaml)，并登记到 [TEAM.yaml](TEAM.yaml)。
- 分工依据：本次未进一步限定分工，采用共享项目经理岗位的共同职责作为初始范围；具体分工以成员文件为准，基础知识沿用岗位配置，未添加项目补充知识。
- 责任配置：该成员为首名项目经理，原协调记录维护人待指定，按根项目运行协议指定其承担协调记录维护；默认最终确认人仍为建项用户。
- 记录人：框架超级管理员。本次仅创建成员配置，不代表已创建或初始化成员会话，也不登记未经指派的业务任务。

### 2026-09-07：新增逆向分析方向研发工程师

- 授权来源：本会话用户明确请求“帮我在 space-rhythm 项目中加一个项目成员，岗位是研发工程师，具体内容是做linux & window 系统下可执行文件的逆向分析工作”；配置中将系统名称规范为 Linux 与 Windows。
- 配置变更：创建 [developer-reverse](members/developer-reverse.yaml)，复用共享 [developer 岗位](../../roles/developer.md)，并登记到 [TEAM.yaml](TEAM.yaml)。具体分工以成员文件为准。
- 知识配置：基础知识沿用 [software-engineering](../../knowledge/software-engineering.md)，新增 [reverse-engineering](../../knowledge/reverse-engineering.md) 并加入本项目 developer 的岗位补充知识，有效集合依次为 software-engineering、reverse-engineering。
- 影响范围：当前仅新增研发成员使用此补充组合；本项目后续同岗位成员也会加载该组合，以各自 scope 区分分工。未修改共享岗位的基础配置、项目经理分工或协调记录维护责任。
- 记录人：框架超级管理员。本次仅建立成员与知识配置，不代表已创建或初始化成员会话、安装工具或开始分析样本；具体样本、分析目标与完成条件由后续实际任务明确，不登记未经指派的业务任务。

### 2026-09-07：新增产品经理

- 授权来源：本会话用户明确请求“帮我在 space-rhythm 项目中加一个项目成员，岗位是产品经理”。
- 配置变更：创建 [product-manager](members/product-manager.yaml)，复用共享 [product-manager 岗位](../../roles/product-manager.md)，并登记到 [TEAM.yaml](TEAM.yaml)。
- 分工依据：本次未指定细分方向，采用共享产品经理岗位的共同职责作为初始范围；具体分工以成员文件为准，基础知识沿用 [requirements-analysis](../../knowledge/requirements-analysis.md)，未添加项目补充知识。
- 责任配置：协调记录维护人仍为 [project-manager](members/project-manager.yaml)，默认最终确认人及其他成员分工不变。
- 记录人：框架超级管理员。本次仅创建成员配置，不代表已创建或初始化成员会话，也不登记未经指派的产品任务。

### 2026-09-07：新增系统架构师

- 授权来源：本会话用户明确请求“帮我在 space-rhythm 项目中加一个项目成员，岗位是系统架构师”。
- 配置变更：创建 [architect](members/architect.yaml)，复用共享 [architect 岗位](../../roles/architect.md)，并登记到 [TEAM.yaml](TEAM.yaml)。
- 分工依据：本次未指定细分方向，采用共享系统架构师岗位的共同职责作为初始范围；具体分工以成员文件为准，基础知识沿用 [system-design](../../knowledge/system-design.md)，未添加项目补充知识。
- 责任配置：协调记录维护人、默认最终确认人及其他成员分工不变。现有交接仍按其原目标处理，新增成员不会自动接收交接或业务任务。
- 记录人：框架超级管理员。本次仅创建成员配置，不代表已创建或初始化成员会话，也不登记未经指派的架构任务。

### 2026-09-08：新增 Windows/Qt 构建工程师

- 授权来源：本会话用户明确请求在 space-rhythm 项目中增加 Windows/Qt 构建工程师，负责 Windows x64 工具链、Qt 源码编译、CMake/Ninja、依赖 ABI 和 CI。
- 配置变更：新增共享 [build-engineer 岗位](../../roles/build-engineer.md)，创建 [build-engineer-windows-qt](members/build-engineer-windows-qt.yaml)，并登记到 [TEAM.yaml](TEAM.yaml)。该岗位具有独立的工具链、构建、依赖与 CI 职责，未复用会加载逆向分析知识的 developer 岗位。
- 知识配置：基础知识为 [software-engineering](../../knowledge/software-engineering.md)；新增 [windows-qt-build-engineering](../../knowledge/windows-qt-build-engineering.md) 作为本项目 build-engineer 的岗位补充知识，有效集合依次为 software-engineering、windows-qt-build-engineering。
- 分工依据：具体 scope 采用用户明确的 Windows x64、Qt 源码、CMake/Ninja、依赖 ABI 和 CI 范围，并与当前已确认的 Windows x64、Qt 源码构建基线保持一致。编译器路线等未确认事项仍按项目决定流程处理，本次建员不替代确认。
- 影响范围：新共享岗位可供当前克隆的其他项目后续按需使用；项目补充知识当前只影响 space-rhythm 的 build-engineer。现有成员的岗位、知识组合、任务和交接均不改变。
- 记录人：框架超级管理员。本次仅创建成员与知识配置，不代表已创建或初始化成员会话、安装构建工具、开始 Qt 编译或登记未经指派的业务任务。

### 2026-09-08：新增 C++ 核心/系统工程师

- 授权来源：本会话用户明确请求在 space-rhythm 项目中增加 C++ 核心/系统工程师，负责时间模型、事件时间线、撤销重做、事件融合、Worker/IPC 和项目存储骨架。
- 配置变更：新增共享 [core-systems-engineer 岗位](../../roles/core-systems-engineer.md)，创建 [core-systems-engineer-cpp](members/core-systems-engineer-cpp.yaml)，并登记到 [TEAM.yaml](TEAM.yaml)。该岗位负责核心基础能力的实现与验证，系统架构师继续负责架构契约和关键技术决定。
- 知识配置：基础知识为 [software-engineering](../../knowledge/software-engineering.md)；新增 [cpp-core-systems-engineering](../../knowledge/cpp-core-systems-engineering.md) 作为本项目 core-systems-engineer 的岗位补充知识，有效集合依次为 software-engineering、cpp-core-systems-engineering。
- 分工依据：具体 scope 采用用户明确的六项核心范围，并与现有时间、事件、Worker 和存储架构契约保持一致；C++ 标准版本、IPC 传输与序列化或存储介质等未确认细节仍按项目决定流程处理。
- 影响范围：新共享岗位可供当前克隆的其他项目后续按需使用；项目补充知识当前只影响 space-rhythm 的 core-systems-engineer。现有成员的岗位、知识组合、任务和交接均不改变。
- 记录人：框架超级管理员。本次仅创建成员与知识配置，不代表已创建或初始化成员会话、开始核心模块实现或登记未经指派的业务任务。

### 2026-09-08：新增 FFmpeg 多媒体工程师

- 授权来源：本会话用户明确请求在 space-rhythm 项目中增加 FFmpeg 多媒体工程师，负责媒体探测、解码、PTS/VFR 时间映射、音视频同步、代理文件和导出。
- 配置变更：新增共享 [multimedia-engineer 岗位](../../roles/multimedia-engineer.md)，创建 [multimedia-engineer-ffmpeg](members/multimedia-engineer-ffmpeg.yaml)，并登记到 [TEAM.yaml](TEAM.yaml)。该岗位负责媒体管线的实现与验证，未复用会加载逆向分析知识的 developer 岗位。
- 知识配置：基础知识为 [software-engineering](../../knowledge/software-engineering.md)；新增 [ffmpeg-media-engineering](../../knowledge/ffmpeg-media-engineering.md) 作为本项目 multimedia-engineer 的岗位补充知识，有效集合依次为 software-engineering、ffmpeg-media-engineering。
- 分工依据：具体 scope 采用用户明确的六项媒体范围，并与现有只读媒体输入、规范时间、VFR、代理、同步及导出事务约束保持一致；具体输入输出格式、编码器、质量、硬件加速和许可证等未确认项仍按项目决定流程处理。
- 影响范围：新共享岗位可供当前克隆的其他项目后续按需使用；项目补充知识当前只影响 space-rhythm 的 multimedia-engineer。现有成员的岗位、知识组合、任务和交接均不改变。
- 记录人：框架超级管理员。本次仅创建成员与知识配置，不代表已创建或初始化成员会话、开始媒体模块实现或登记未经指派的业务任务。

### 2026-09-08：新增 C++/Qt 测试工程师

- 授权来源：本会话用户明确请求在 space-rhythm 项目中增加 C++/Qt 测试工程师，前期可以兼职，负责测试框架、黄金样例、接口测试和性能基线。
- 配置变更：复用共享 [tester 岗位](../../roles/tester.md)，创建 [tester-cpp-qt](members/tester-cpp-qt.yaml)，并登记到 [TEAM.yaml](TEAM.yaml)；不新增职责重复的共享岗位。
- 知识配置：基础知识沿用 [testing](../../knowledge/testing.md)；新增 [cpp-qt-testing](../../knowledge/cpp-qt-testing.md) 作为本项目 tester 的岗位补充知识，有效集合依次为 testing、cpp-qt-testing。
- 分工依据：具体 scope 采用用户明确的测试框架、黄金样例、接口测试和性能基线范围；“前期可以兼职”记录为按需兼职投入，不预设工时，也不把其他现有成员自动改为兼任该身份。
- 决策边界：GoogleTest、CTest、Qt Test 与 Qt Quick Test 仍属于 D-003 proposed 的候选组合，本次建员不确认测试框架或版本；性能阈值仍等待基准硬件、数据集和产品门槛确认。
- 影响范围：项目补充知识当前只影响 space-rhythm 的 tester，本项目后续同岗位成员也会加载相同组合。现有成员的岗位、知识组合、任务和交接均不改变。
- 记录人：框架超级管理员。本次仅创建成员与知识配置，不代表已创建或初始化成员会话、执行测试、建立性能结论或登记未经指派的业务任务。

### 2026-09-09：补齐一期 MVP 五个专业研发岗位

- 授权来源：本会话用户要求系统架构师判断各领域开发人员与任务，并进一步明确要求“把你新增加成员和成员任务补充到文档里并提交”。
- 配置变更：新增共享 `ui-engineer`、`video-algorithm-engineer`、`audio-dsp-engineer`、`graphics-engineer`、`release-engineer` 五个岗位；创建 [ui-engineer-qt-quick](members/ui-engineer-qt-quick.yaml)、[video-algorithm-engineer-cv](members/video-algorithm-engineer-cv.yaml)、[audio-dsp-engineer](members/audio-dsp-engineer.yaml)、[graphics-engineer-qt-scenegraph](members/graphics-engineer-qt-scenegraph.yaml)、[release-engineer-windows](members/release-engineer-windows.yaml)，并登记到 [TEAM.yaml](TEAM.yaml)。
- 知识配置：分别新增并配置 `qt-quick-ui-engineering`、`opencv-video-rhythm-analysis`、`audio-dsp-rhythm-engineering`、`qt-scene-graph-engineering`、`windows-release-engineering` 项目岗位补充知识；各岗位基础知识均为 `software-engineering`。
- 分工依据：五个岗位分别覆盖 A-006 的 WP-03、WP-05、WP-06、WP-07、WP-10，与已有构建、核心系统、多媒体和测试成员共同形成一期从工程底座到发布候选的完整研发责任矩阵；UI 岗位在 MVP 内合并承担基础 UI/UX 与 QML 开发，低层高密度渲染仍由图形岗位负责。
- 任务授权：用户同一请求同时授权补充成员任务；系统架构师据此在 T-023～T-038 和 H-006～H-010 中记录人力规划及各成员工作流。任务登记不代表成员会话已经创建、初始化或开始执行。
- 影响范围：新增共享岗位可供当前克隆其他项目后续按需使用；项目补充知识当前只影响 space-rhythm 的对应岗位。现有成员的身份、scope、任务状态和协调记录维护责任不变。
- 记录人：框架超级管理员，仅在本次明确授权范围内维护成员配置；业务任务内容由 architect 依据用户的跨领域任务授权登记。

### 2026-09-29：移除成员 ID 末尾编号

- 授权来源：本会话用户明确请求“把成员ID后面的编号给删除”。
- 配置变更：将 13 名现有成员的 ID 由 `project-manager-01`、`developer-reverse-01`、`product-manager-01`、`architect-01`、`build-engineer-windows-qt-01`、`core-systems-engineer-cpp-01`、`multimedia-engineer-ffmpeg-01`、`tester-cpp-qt-01`、`ui-engineer-qt-quick-01`、`video-algorithm-engineer-cv-01`、`audio-dsp-engineer-01`、`graphics-engineer-qt-scenegraph-01`、`release-engineer-windows-01`，依次迁移为 `project-manager`、`developer-reverse`、`product-manager`、`architect`、`build-engineer-windows-qt`、`core-systems-engineer-cpp`、`multimedia-engineer-ffmpeg`、`tester-cpp-qt`、`ui-engineer-qt-quick`、`video-algorithm-engineer-cv`、`audio-dsp-engineer`、`graphics-engineer-qt-scenegraph`、`release-engineer-windows`。
- 引用迁移：同步更新 `TEAM.yaml`、成员文件名及内部 `id`、项目任务、决定、交接、状态、成果索引、成果正文和验证证据中的成员引用。旧 ID 仅保留在本迁移记录中用于追溯，不再是有效成员 ID。
- 不变边界：本次是同一批成员的标识迁移，不新增或删除成员，不改变岗位、scope、知识组合、任务状态、成果状态、确认责任或协调记录维护责任。
- 记录人：框架超级管理员。

## 当前资料

成员见 [TEAM.yaml](TEAM.yaml)，任务见 [TASKS.md](TASKS.md)，摘要见 [STATUS.md](STATUS.md)，交接见 [HANDOFFS.md](HANDOFFS.md)，成果见 [索引](artifacts/README.md)。
