# 项目任务

状态与登记权限见根 [项目运行协议](../../PROJECT_PROTOCOL.md)。

## T-001：从真实报价场景形成首版需求
- 负责人：`product-manager`
- 状态：blocked
- 授权来源与日期：用户于 2026-10-05 在产品经理会话中提出，希望建设一个需求来源于真实场景的报价系统。
- 目标与范围：还原一个真实报价业务的参与者、触发条件、现行流程、输入、定价规则、审批、报价输出和异常路径；据此定义首版范围、非目标、优先级及可验证验收标准。本任务只形成产品需求，不预设或决定技术实现。
- 输入与依赖：用户确认系统主要面向河北孟村、盐山的管件行业，需求须来源于该地区的真实报价场景；场景涉及客户、销售和生产厂商三个核心角色。当前主场景中的销售属于中间商：客户提交包含几十至上百项管件的询价清单，中间商销售不能直接给价；因单一生产厂商通常无法覆盖全部管件，销售需要将需求分配给多个生产厂商分别询价。每个参与询价的生产厂商都要独立向销售回价，一次回价通常耗时半天至一天；生产厂商还会同时收到多个销售的询价，但这些询价不一定最终成单，因此需要投入大量成交不确定的售前资源。具体拆分、匹配、回价和汇总规则待用户继续补充。项目业务工作区当前为 `none`，需求成果保存于项目 `artifacts/`。
- 优先级：未设定。
- 完成条件与确认方式：形成可追溯到真实场景的需求说明，至少覆盖目标用户、核心问题、当前流程、业务规则、正常/边界/异常路径、首版范围与非目标、优先级和验收标准；由本次建项用户确认内容符合其实际场景。当前未安排专业交叉评审。
- 进展：用户已确认本轮产品场景输入结束，并于 2026-10-06 确认 MVP 范围可以采用，记录为 `D-001`。用户进一步确认采购清单 PDF 格式可能不固定，并计划在后续架构讨论中评估使用大模型进行清单分析；产品侧将“支持不同格式输入”作为约束，将“大模型分析”作为候选技术方案而非唯一实现。用户于 2026-10-06 进一步明确约 30 分钟不是强制要求（`D-002`），年度订阅先按“账号＋客户端”组合计费（`D-003`）。需求草稿已更新至 0.6。
- 成果与验证证据：[A-001 真实报价场景需求说明 0.6](artifacts/A-001-real-quotation-requirements.md)，状态为 draft；MVP 范围、效率目标性质和初期计费方式已确认，其他字段规则与验收仍待补齐。
- 阻塞与下一位行动人：用户明确其余信息等待取得具体资料后再确认；当前缺少不同版式的脱敏采购清单、字段规则和价格计算资料，无法继续形成可执行的详细验收标准。资料补齐后恢复为 in_progress；下一位行动人为用户。
- 更新日期：2026-10-06。

## T-002：形成 MVP 架构候选方案与验证计划
- 负责人：`architect`
- 状态：completed
- 授权来源与日期：用户于 2026-10-08 在项目经理会话中明确要求，保留 T-001 feature 分支供后续补充，并基于 T-001 当前阶段性需求启动系统实现架构讨论、创建独立 feature 分支。
- 目标与范围：以 A-001 0.6 及 D-001 至 D-008 为当前输入，形成支持 MVP 讨论的候选系统架构与验证计划，覆盖系统边界、核心模块、接口、数据模型、关键质量属性、非固定格式 PDF 识别与人工校对、大模型候选方案、价格数据与规则追溯、客户端安全升级、异常兜底及主要技术风险。本任务不改变产品范围，不把候选技术提前确认为最终方案，也不包含生产部署或破坏性数据变更。
- 输入与依赖：[A-001 真实报价场景需求说明 0.6](artifacts/A-001-real-quotation-requirements.md)、D-001 至 D-008，以及 T-001 当前已确认的 MVP 范围。T-001 仍因真实样例和详细业务规则不足而 blocked；这些未知项在本任务中须明确记录为假设、待验证项或架构边界。项目业务工作区当前为 `none`，本阶段只形成项目成果文档，不开展产品源码实现。
- 优先级：未设定。
- 变更类型：feature。
- OPC 开发分支：`feature/rbww-system/t-002-mvp-architecture`，目标长期分支为 `project/rbww-system`。
- 成果物仓库及开发分支：不适用；`WORKSPACE.yaml` 为 `none`，本任务只形成 OPC 项目成果。
- 成果物仓库最终合并提交：不适用。
- 完成条件与确认方式：形成可审阅的架构候选说明，至少包含设计依据、系统上下文与边界、模块与关键数据流、接口和核心数据模型草案、质量属性、候选方案权衡、风险、验证性实验计划、对缺失业务资料的依赖，以及推荐的后续开发拆分；用户确认讨论结果符合当前目标，关键技术选择另按决定流程确认。当前未安排专业交叉评审。
- 进展：用户与 `architect` 已完成首轮架构讨论并逐项确认 MVP 架构边界；本地开发分支已按公共分支策略从 `feat/rbww-system/T-002-mvp-architecture` 更名为 `feature/rbww-system/t-002-mvp-architecture`。已形成 A-002 0.1，并以 D-004 记录已确认的架构基线。用户于 2026-10-10 审阅时进一步确认 Windows 桌面客户端是长期唯一客户端形态，不建设企业业务数据或多租户业务域，服务端不保存生产商的客户业务数据，并补充客户端总量预计不超过 10,000 个的容量设计假设，分别记录为 D-005、D-006、D-007；用户随后确认客户端必须具备安全升级能力且服务端必须提供对应升级管理模块，记录为 D-008。用户确认当前有限输入下的整体方案可以接受，后续取得更多输入后再补充；`architect` 已据此完成 A-002 0.2。
- 成果与验证证据：当前为 [A-002 MVP 架构候选方案与验证计划 0.3](artifacts/A-002-mvp-architecture-candidate.md)，用户已依 D-009 批准作为首轮原型准备依据，精确内容提交为 `dbd8216d17938a9d65b83d6e72b3e6be09896c7d`；architect 已按 H-001 同步正文元信息及本人成果索引为 approved，未修改获批技术内容。第 16 节补充首轮原型契约及工作包，第 18 节记录实际作者自查和未验证范围。阶段性证据保留：0.2（Git 提交 `6b07d3c747980712f6205b1084010e33321a72db`）当时为 draft；D-004 已确认架构基线，D-005、D-006 已确认长期客户端形态和业务数据域边界，D-007 已确认当前容量设计假设，D-008 已确认客户端安全升级能力。0.2 已消除阶段性客户端和临时多租户表述，明确服务端数据边界，增加容量假设和 V-10，并覆盖客户端与服务端升级职责、接口、数据模型、安全恢复、发布管理和 V-11。此前阶段性审阅只满足当时的候选讨论条件；本次 0.3 的批准另由 D-009 记录，真实资料和验证结果仍未补齐。
- 合并与清理状态：2026-10-11 已在本地 `project/rbww-system` 完成架构内容的 `--no-ff` 合并 `afe8c15c12f7c74ff83d94712c3ba5b60840da62`，父提交依次为目标基线 `c020e39ed8be1b4f8c799f33eeaa39592df51a19` 和批准同步提交 `a35d0f8b9dcf38b522778031025b3a46920b3e00`；合并后目标验证通过。随后向 OPC origin `git@github.com:yinzhongkai/opc.git` 同步目标与源分支的原子推送被自动审批在执行前拒绝，未发生推送。只读复查远端仍为目标 `c020e39ed8be1b4f8c799f33eeaa39592df51a19`、源 `cb0541da78de21c0216172fadec31d8760346453`；本地/远端开发分支均保留，尚未清理。2026-10-10 的源分支建立、更名及旧远端删除结果保留为历史。本次受阻事实在同一开发分支补记，其提交及后续本地合并由 Git 历史定位，不直接在长期分支追加开发或改写既有提交。
- 阻塞与下一位行动人：本次方案确认及批准同步已完成，T-002 保持 completed；H-001 的远端同步及清理受阻。自动审批认为本轮项目治理记录与架构内容向 OPC origin 的具体推送授权及远端受信属性尚未确认；下一位行动人为用户，明确授权将本轮这些资料推送至 `git@github.com:yinzhongkai/opc.git` 后，architect 才可重新核对远端、同步并验证，再安全清理开发分支；当前不开始下一轮。用户已指定源码仓库 `git@github.com:yinzhongkai/rbww-system.git`，只读远端查询尚未返回任何引用，缺少可锁定版本；本机目录、目标分支、初始化/操作授权、实现职责及测试环境由 H-002 请求用户转交超级管理员落实。真实 PDF、字段规则、目录、实际公式和正式行情源仍影响 V-01 至 V-05；峰值使用模式影响 V-10；签名与信任根、安装器、发布及恢复策略影响 V-11。业务工作区仍为 none，未开展产品源码或实验；真实资料可分批补齐，不把全部资料齐全作为骨架准备的统一前提。
- 更新日期：2026-10-11。
- 重开来源与原因：用户于 2026-10-11 在当前项目经理会话中，针对“先安排架构评估和首轮原型开发”的建议明确要求“你直接让架构师执行吧”。`project-manager` 据此重开 T-002，安排同一架构开发轮中的开发准备补充；保留 2026-10-10 阶段性 completed 结果、A-002 0.2 及原确认依据，不将新补充视为已经完成或批准。现有开发分支尚未合并、验证和清理，本次继续使用该分支，不启动下一轮 feature/bugfix。
- 本次补充范围：以 A-001 0.6、A-002 0.2 及 D-001 至 D-008 为基线，将 A-002 第 16 节展开为可执行的首轮原型实施方案。至少明确 Windows 客户端与服务端的职责、最小接口与数据契约、人工确认及异步任务状态机、错误语义、报价保存和导出语义，以及首轮可演示流程。可评估使用模拟分析响应、人工价格或明确标注的测试价格验证流程，但不得将测试结果表述为真实识别或报价正确性证据；不得推翻客户端不解析或展示原始 PDF、服务端不保存生产商客户业务数据等已确认边界。安全升级能力须在实施拆分和接口依赖中体现，未确定的安装与恢复策略保留为候选。技术方案由 `architect` 评估，产品业务未知项继续保留，不自行确认。
- 本次交付与完成条件：在 A-002 当前正文中以新版本补充上述技术契约、按依赖排序的工作包及各包输入和可检查的完成条件；区分无需真实业务资料即可准备的部分与必须等待样例、公式或授权规则的验证项，列明所需数据和证据；给出源码工作区组织建议、编码职责需求和需用户或超级管理员落实的配置清单，不自行修改 TEAM、成员或 WORKSPACE 配置。同步本人任务事实、成果版本和索引，记录实际自查及未验证范围。原任务的用户确认条件继续适用：候选补充提交后进入 in_review，待用户确认讨论结果，不能沿用旧阶段确认将新增内容直接记为 completed 或 approved。当前未指派其他成员评审或实现，不替其登记执行结果。
- 本次执行进展：2026-10-11，`architect` 已确认项目经理本轮结束，刷新身份、角色、有效技能及全部当前依赖；当前 checkout 为已登记开发分支，目标长期分支是其祖先，工作树原为干净，结构与链接校验通过。开始补充首轮原型契约及工作包，未进行产品源码或外部工作区操作。
- 本次候选提交与自查：2026-10-11，`architect` 形成 A-002 0.3 并同步本人成果索引；覆盖 12 个实施子节、11 个工作包、模拟演示步骤及 V-01 至 V-11 证据缺口。实际完成文档范围/决策边界自查、JSON 示意语法解析、编号与围栏检查、只读框架及链接校验、git diff --check；发现并修正数量字段类型和供应商重试计费表述。作者自查不等同于其他成员评审、真实业务验证或用户批准，V-01 至 V-11 均未运行。新版本待用户确认，当前开发分支继续保留，未合并、清理或推送本轮补充。STATUS/PROJECT 当前摘要由 project-manager 后续按本任务事实同步，本轮未代改其协调记录。
- 项目经理协调核对：2026-10-11，`project-manager` 依据用户告知架构师已执行完成、架构师本会话完成回执及提交 `dbd8216d17938a9d65b83d6e72b3e6be09896c7d`，读取 A-002 0.3 本次补充和当前任务、成果索引，核对已覆盖本次登记的交付项、工作包依赖和开发启动清单；已同步 PROJECT 与 STATUS。核对范围为交付与计划一致性，未作实际代码或业务验证结论，也未代替用户确认。T-002 与 A-002 保持 in_review；源码工作区、实现职责和测试环境仍需落实，后续按 A-002 16.12 及本任务完成条件推进。
- 本次用户确认与后续安排：2026-10-11，用户在当前项目经理会话明确“我看过了先按这个方案继续推进吧”；project-manager 据此记录 D-009，确认 A-002 0.3 内容版本 `dbd8216d17938a9d65b83d6e72b3e6be09896c7d`，本次交付与用户确认条件满足，任务转为 completed。上一条协调核对保留为用户确认前的事实。成果批准元信息、索引和当前开发轮合并/验证/清理交 architect 按 H-001 完成；源码配置和实现职责交用户按 H-002 转请超级管理员。尚未登记或执行新实现任务，WP-00 至 WP-10 不因方案获批自动成为已指派任务。
- architect 批准同步与收口核对：2026-10-11，H-001 已由本人实际接收；正文/索引已同步 approved，旧阶段审阅、自查及全部未验证事实保留。已刷新并核对 origin，目标本地及远端均为 `c020e39ed8be1b4f8c799f33eeaa39592df51a19`，远端架构源头为 `cb0541da78de21c0216172fadec31d8760346453`，本地包含其历史及项目经理批准安排提交 `9a7af3bc3c6aa29b6d898fd047957a103710a2dc`。提交按架构基线、边界/容量/升级修订、原型契约、协调确认及批准同步形成可追溯模块，本轮所有文件均在 rbww-system 项目记录目录，既有共享及获批引用提交不 rebase、不 squash、不强推。合并前框架/本地链接及差异检查、获批正文一致性核对通过后才提交合并；目标最终验证和同步成功后才执行 branch -d 及远端删除，失败则保留分支，不开始下一轮。批准同步的提交由本条、H-001 和 Git 历史定位；合并后不为补记事实直接在长期分支追加开发，发起人依据本轮回执核对 H-001。H-002 的配置与实际实现任务仍由用户转请管理员及项目经理落实，成果物仓库分支/提交继续不适用。
- architect 本地合并验证及同步受阻证据：2026-10-11，批准同步提交 `a35d0f8b9dcf38b522778031025b3a46920b3e00` 已通过合并前检查并合入 `afe8c15c12f7c74ff83d94712c3ba5b60840da62`。目标分支实际完成框架及 376 个本地链接校验、合并差异空白检查、目标与源提交树一致性、A-002 技术正文与获批 `dbd8216d17938a9d65b83d6e72b3e6be09896c7d` 一致性、既有引用提交祖先关系及仅 7 个项目记录文件的范围核对，工作树干净。原子推送请求被自动审批拒绝，命令未启动；未改用其他方式推送，未删除任一分支。随后只读远端查询确认两分支引用均未变化；当前仅补记实际失败证据，H-001 保持 accepted，由发起人在后续同步及清理完成后核对关闭。

## T-003：确认 Drogon 可直接提供网页报价验证流程

- 负责人：`architect`
- 状态：completed
- 授权来源与日期：用户于 2026-12-04 在架构师会话要求先用 Drogon 做网页验证，选择正式产品仓库和 OPC 同级相对路径，见 D-010。同日在架构师会话明确要求登记 1.1 至 1.3，并按顺序启动开发。
- 变更类型：feature。
- OPC 开发分支：`feature/rbww-system/t-003-drogon-web-prototype`。
- OPC 合入前目标提交：恢复开发时核对为 `87c22723a2b1d6e1d9291d53185e52acb0343d80`。原记录 `a9daee741732522278011cf7b9328989ed99f3dd` 为暂缓前目标提交，合入前再次核对。
- 成果物仓库与开发分支：`git@github.com:yinzhongkai/rbww-system.git`，`feature/t-003-drogon-web-prototype`。
- 成果物仓库合入后的最终提交：`b8816b120321af191ba9cfb19b06e4c54f7cff67`，已核对为 WSL 本地 `main` 和 `origin/main` 跟踪引用的提交，用户确认作为产品基线。
- 目标与范围：在本机由 Drogon 提供网页与 HTTP API，演示合成 PDF 上传、状态轮询、候选明细编辑以及报价试算。测试数据和业务计算均为演示用途。
- 输入与依赖：[A-002 0.3](artifacts/A-002-mvp-architecture-candidate.md) 的模拟流程、D-004 和 D-010、声明的本机产品工作区和可构建的 Drogon。
- 本机验证口径：直接通过 Drogon 的回环地址提供网页和接口。以一份合成 PDF 为输入，上传返回 HTTP `202` 与任务 ID，轮询完成后得到三条可编辑的模拟明细。默认目标毛利率 20%，演示总价 3,820.00 元。第一项数量由 20 改为 21 后，演示总价为 3,920.00 元。
- 真实业务验证待补资料：多版式脱敏采购清单及人工逐项正确答案、管件目录与规格字段映射、计价公式与人工例算。正式实现职责和测试环境见 [H-002](HANDOFFS.md)。这些资料用于相应的真实业务验收。
- 优先级：未设定。
- 完成条件与确认方式：本机构建运行成功，验证页面和 API 可直连，合成 PDF 能返回任务 ID 并查询模拟明细，浏览器可修改并试算，错误文件得到明确拒绝。记录实际运行环境、步骤和结果。
- 进展：用户先要求补齐资料并暂缓编码，后授权重启首轮开发。旧 Windows 原型所在目录及备份已按用户指令删除，原型运行记录留作验收参考。本轮在 WSL 产品库实现，通过 Windows 浏览器验收。
- 成果与验证证据：暂缓指令前，已在 Windows x64、MSVC 19.44 下用 Drogon 1.9.14、JsonCpp 1.9.6 和 zlib 1.4 构建本机草稿。实测网页与静态资源加载、合成 PDF 上传及轮询、无效文件返回 `415` 和超限文件返回 `413`。浏览器实测三条明细、数量变化后的试算和无效毛利率的输入反馈。以上证据来自未提交草稿，验证范围为本机演示流程。
- 合并与清理状态：旧草稿未提交，旧演示进程已关闭。本次已从核对后的基线新建两个本地开发分支，尚未合并。
- 阻塞与下一位行动人：1.1 和 1.2 已完成。下一项由 `developer-web` 负责 1.4 本机网页原型。1.3 按用户要求后排，由 `project-manager` 在后续排期中协调启动时点，届时由 `architect` 负责。1.2 产品提交 `1e5896bf06584a266ab4796f974141a283ab0b4e` 的验收证据见下方。
- 更新日期：2026-12-05。

### 首轮开发子项

1.1 和 1.2 已按原顺序完成。2026-12-05，用户在项目经理会话要求将 1.3 后排并先开发网页，登记 1.4 为下一项。1.3 保持 `todo`，具体启动时点待后续排期。1.4 先用页面模拟数据验证交互，正式 API 联调在契约明确后安排。

| 子项 | 负责人及协作 | 依赖 | 验收条件 | 状态 |
|---|---|---|---|---|
| 1.1 启动核对 | `architect`；`project-manager` 协调安排 | 用户恢复开发的授权；WORKSPACE；已发布的产品初始提交 | 核对 OPC 项目线、Windows checkout、WSL 仓库与远端基线；核对旧任务分支与草稿处置；从确认的基线建立两仓库同后缀本地开发分支并记录可用同步通道 | completed |
| 1.2 建立构建入口 | `build-engineer`；`developer-server` 配合验证 Drogon 启动入口 | 1.1 完成；WSL Ubuntu 22.04 产品任务分支 | 落地 CMake 构建入口和预设，记录编译器、Drogon 及相关依赖的实际版本和获取方式；用干净 checkout 按 README 构建并启动最小 Drogon 服务，记录命令、环境、回环地址和实测 HTTP 响应 | completed |
| 1.3 定义接口和样例 | `architect`；`developer-server`、`developer-web`、`tester` 核对各自的实现或验证输入 | 1.2 验收完成；A-002 0.3、D-010；T-003 演示口径 | 在 `contracts/openapi.yaml` 定义 PDF 上传、任务状态、候选结果三项接口，覆盖 `202`、未知任务、`413`、`415` 及未就绪响应；固定三条模拟明细、十进制字符串和演示标记；样例明确 20% 默认毛利率下总价为 3,820.00 元，首项数量从 20 调到 21 后为 3,920.00 元，并可按契约复核 | todo |
| 1.4 开发本机网页原型 | `developer-web` | 1.2 验收完成；D-010；T-003 演示口径 | 在 Windows 浏览器打开本机页面，使用合成 PDF 演示文件选择、模拟分析进度和失败提示、候选明细编辑及报价试算；页面显著标注模拟结果，记录演示步骤与浏览器实测结果 | completed |

- 1.1 核对证据：2026-12-04，OPC 本地与远程项目线均为 `87c22723a2b1d6e1d9291d53185e52acb0343d80`；Windows 与 WSL 产品库工作树干净，本地与远程 `main` 均为 `27490fb4b38fe5aef1ebdd02168c8cefe6740b69`。两侧远端都未返回旧 T-003 开发分支，两个本地开发分支已从上述基线建立。Windows 产品克隆保留在 `main` 作为 OPC 声明的版本基线，本轮开发分支在 WSL。

- 1.2 初次验收证据（2026-12-05，`build-engineer`，源码依赖模式，历史记录）：
  - 产品提交 `9adea32b46b1d42a329b43b871d1482051c2e7dc`，位于 WSL `/home/oops/workspace/rbww-system` 的 `feature/t-003-drogon-web-prototype`，父提交为登记基线 `27490fb4b38fe5aef1ebdd02168c8cefe6740b69`。包含 `CMakeLists.txt`、`CMakePresets.json`、`services/api/main.cpp` 和 README 构建说明。
  - 实测环境为 WSL 2 Ubuntu 22.04.5 LTS x86_64、GCC/G++ 11.4.0、C++17、CMake 3.22.1、Ninja 1.10.1、curl 7.81.0。Ubuntu Jammy apt 包提供 JsonCpp `1.9.5-3`、UUID `2.37.2-4ubuntu3.6`、OpenSSL `3.0.2-0ubuntu1.31` 和 zlib `1:1.2.11.dfsg-2ubuntu9.2`。CMake FetchContent 通过上游 HTTPS Git 获取 Drogon 1.9.14（`3aae769cc405cf5abb9d477675c6430924f02c7c`）及其锁定的 Trantor 子模块（`78e480f5e138acdc05f76c55a2716718cd846364`）。
  - 从 WSL 产品仓库以 `git clone --no-local --single-branch --branch feature/t-003-drogon-web-prototype` 新建独立临时 checkout，核对提交一致、工作树干净且无初始构建目录。按 README 执行 `cmake --preset wsl-debug`、`cmake --build --preset wsl-debug` 及 `./build/wsl-debug/rbww_api`，配置及 Ninja 110 步构建成功。
  - 在 WSL 执行 `curl --noproxy '*' --fail --silent --show-error --include http://127.0.0.1:8080/healthz`，实得 `HTTP/1.1 200 OK`，`content-type: application/json; charset=utf-8`，`server: drogon/1.9.14`，响应体 `{"status":"ok"}`。用 `ss` 确认进程监听 `127.0.0.1:8080`，验证后停止进程，临时 checkout 的 Git 工作树仍干净。
  - 1.2 验收通过，覆盖干净 checkout 构建、Drogon 启动和回环健康检查。1.3 状态为 `todo`。

- 1.2 SDK 切换及复验（2026-12-05，`build-engineer`）：依用户要求改用预编译 SDK。产品提交 `cd7ba440df4192f989e2a4859bef7c562eb5afaf` 移除 `FetchContent`，使用 `find_package(Drogon 1.9.14 EXACT CONFIG REQUIRED)` 和 `Drogon::Drogon`。在 WSL 校验官方 Linux/amd64 镜像摘要 `sha256:072ab8c05156d5b6701dc928c4b7e8cfabea16af5fc7f91541f9766c4c1b8614` 及 SDK 层 SHA-256，从该层提取头文件、CMake 包配置及预编译静态库至 `/home/oops/.local/opt/drogon-1.9.14`。系统链接依赖和版本见产品 README。在干净克隆运行 `cmake --preset wsl-debug -DCMAKE_PREFIX_PATH="$HOME/.local/opt/drogon-1.9.14"` 和 `cmake --build --preset wsl-debug --verbose`，仅两步，编译项目的 `main.cpp` 并链接已安装的 `libdrogon.a` 和 `libtrantor.a`。启动 `rbww_api` 后，请求 `http://127.0.0.1:8080/healthz` 实得 `HTTP/1.1 200 OK`、`server: drogon/1.9.14` 和 `{"status":"ok"}`。验证后停止服务，1.2 复验通过，1.3 仍为 `todo`。

- 1.2 SDK 系统安装复验（2026-12-05，`build-engineer`）：按用户要求将已验证的预编译 SDK 安装到 WSL Ubuntu 22.04 的 `/usr/local`。干净 checkout 无需传入 `CMAKE_PREFIX_PATH`，`cmake --preset wsl-debug` 自动找到 `/usr/local/lib/cmake/Drogon` 和 `/usr/local/lib/cmake/Trantor`，构建链接系统目录的预编译静态库。回环 `/healthz` 实测为 `HTTP/1.1 200 OK`，响应体 `{"status":"ok"}`。产品提交 `1f309584e494f130de8b4e66849e5ce10353c1cb` 更新 README，构建实现在上一条所记提交中。

- 1.2 CMake 分层复验（2026-12-05，`build-engineer`）：按用户要求，产品提交 `65a21be1c38d05ca0daf6dbb5306a6f05a05d8cb` 将 API 目标及其 Drogon SDK 依赖移入 `services/api/CMakeLists.txt`。顶层保留全局 C++ 设置及 `add_subdirectory(services/api)`。在干净 checkout 用 `wsl-debug` 预设成功构建，仍自动链接 `/usr/local` 的预编译库。原启动路径 `./build/wsl-debug/rbww_api` 可用，回环健康检查返回 `HTTP/1.1 200 OK` 和 `{"status":"ok"}`。

- 1.2 服务目录构建复验（2026-12-05，`build-engineer`）：产品提交 `8798b061ef8b45fa4432ad6400158014b5e05840` 增加 `services/CMakeLists.txt`，顶层通过 `add_subdirectory(services)` 进入服务目录，由服务层通过 `add_subdirectory(api)` 接入 API 模块。干净 checkout 用 `wsl-debug` 预设构建并从原路径启动，回环健康检查实得 HTTP 200 和 `{"status":"ok"}`。

- 1.2 本轮验收结果（2026-12-05，`build-engineer`）：构建与 API 目录调整整理为产品提交 `1e5896bf06584a266ab4796f974141a283ab0b4e`，位于 WSL 本地 `feature/t-003-drogon-web-prototype`，父提交为登记基线 `27490fb4b38fe5aef1ebdd02168c8cefe6740b69`。顶层 CMake 调度 `services/`，服务入口为 `services/main.cpp`，`services/api/healthz.cpp` 与 `healthz.h` 按 URL 同目录组织，由 Drogon Controller 自动注册 `GET /healthz`。
  - 干净克隆该提交，在 WSL 2 Ubuntu 22.04.5 LTS x86_64 使用 GCC 11.4.0、CMake 3.22.1、Ninja 1.10.1，按 README 执行 `cmake --preset debug`、`cmake --build --preset debug`、`./build/debug/rbww_system`。CMake 自动找到 `/usr/local` 的 Drogon 1.9.14 和 Trantor SDK，未设置 `CMAKE_PREFIX_PATH`，干净构建成功。
  - WSL `curl` 和 Windows 原生 `curl.exe` 分别请求 `http://127.0.0.1:8080/healthz`，均实得 `HTTP/1.1 200 OK`、`content-type: application/json; charset=utf-8`、`server: drogon/1.9.14` 和 `{"status":"ok"}`。Windows 端第一次紧接服务启动请求时连接失败，重新启动并等待转发就绪后复验通过。验收进程已停止。1.2 为 `completed`，1.3 仍为 `todo`。

- 1.4 验收结果（2026-12-08，`developer-web`）：用户确认以产品提交 `1e5896bf06584a266ab4796f974141a283ab0b4e` 为基线并授权开发。网页提交 `16fca83127392c2c9ad0a0b48ff89833844a1340` 在 WSL 产品分支 `feature/t-003-drogon-web-prototype`，包含 `web/quote-demo/index.html`、合成 PDF、README 启动步骤及模拟标记。
  - 在 WSL Ubuntu 22.04 产品根目录运行 `cmake --preset debug`、`cmake --build --preset debug`、`./build/debug/rbww_system`，默认网页地址为 `http://127.0.0.1:8080/quote-demo/index.html`。验收时 8080 已被占用，使用临时 8081 实例测试并停止，默认构建已恢复至 8080。
  - Windows Edge 158.0.4370.61 实测合成 PDF、无效文件提示、模拟进度、模拟失败与重试、三条可编辑明细。默认毛利率 20% 总价 3,820.00 元，首项数量从 20 调到 21 后为 3,920.00 元。输入 100% 毛利率显示错误，改回 20% 恢复试算。1.3 待排，正式接口联调待契约明确。

- 1.4 后续处置（2026-12-08，`developer-web`）：按用户指示移除本机网页演示。产品提交 `7ad2e02902196e8d66a53c3c6c2012e062aabf16` 删除 `web/quote-demo` 及专用合成 PDF，移除静态页面配置和启动说明。WSL 重新构建通过。上方验收结果作为移除前的历史证据保留。

- 1.4 目录调整（2026-12-09，`developer-web`）：用户明确保留网页并去掉 `quote-demo` 层。产品提交 `849ca87f38aa1fcc91ea3156d5c827a50c5011ca` 恢复网页到 `web/index.html`，样式和脚本位于 `web/assets/`，并恢复合成 PDF、Drogon 静态页面配置及启动说明。WSL 构建通过。Windows 请求 `/index.html`、两项静态资源及 `/healthz` 均返回 HTTP 200，旧入口返回 HTTP 404。

- 1.4 迁移后浏览器复验（2026-12-09，`developer-web`）：用 Windows Edge 158.0.4370.61 的无头模式在 `http://127.0.0.1:8080/index.html` 选择仓库合成 PDF，并验证无效 PDF 提示、模拟进度、失败后重试和三条候选明细。默认毛利率 20% 时总价为 3,820.00 元。首项数量从 20 改为 21 后为 3,920.00 元，再将该项单位成本从 80 改为 84 元后为 4,025.00 元。输入 100% 毛利率后出现错误并撤下总价，改回 20% 后恢复 4,025.00 元。

- 1.4 最终交付提交（2026-12-09，`developer-web`）：产品提交 `b8816b120321af191ba9cfb19b06e4c54f7cff67` 基于 `1e5896bf06584a266ab4796f974141a283ab0b4e` 整理网页、Drogon 接入及启动说明。合成 PDF 仅保留为本机未跟踪的验收样例，README 提示自备合成 PDF。此前编号保留用于说明各次实现和验证过程。

- 收口确认（2026-12-09）：用户明确确认以网页交付提交 `b8816b1` 为产品基线并收口 T-003。已交付范围为 1.1、1.2、1.4。1.3 接口和样例以及真实异步 API 联调延期，保留原验收条件和实际进展供后续安排。收口沿用上方网页与构建验收证据。

## T-004：实现 DeepSeek 服务端适配器

- 负责人：`developer-server`。
- 状态：completed。
- 授权来源与日期：2026-12-09 用户确认收口 T-003 后单独实现适配器，并以合成文本和模拟响应验证。
- 变更类型：feature。
- OPC 开发分支：`feature/rbww-system/t-004-deepseek-adapter`，合入前目标提交当前为 `949f1c2`。
- 成果物仓库与开发分支：`git@github.com:yinzhongkai/rbww-system.git`，`feature/t-004-deepseek-adapter`。
- 成果物仓库合入后的最终提交：`651651fe8ffc5d3a8d1eee0e13d4d83cf5675435`。已核对产品远端 `main`、WSL `main` 和同步后的 Windows `main`。
- 目标与范围：服务端供应商适配器，以采购清单提取文本为输入，返回结构化候选明细或明确错误。PDF 上传、异步任务编排、前端和真实业务数据验证留待后续任务。
- 输入与依赖：A-002 0.3 第 16.2 至 16.4 节，DeepSeek API 契约，WSL Ubuntu 22.04 和已安装的 Drogon SDK。
- 优先级：未设定。
- 完成条件与确认方式：WSL 构建通过；以合成文本和模拟响应验证请求与配置、结构化输出、异常响应拒绝和超时。交付代码及验证证据。
- 进展：适配器使用现有 Drogon 异步 HTTP 客户端。模型可配置，API Key 从服务端环境变量读取。输出校验覆盖候选描述、十进制字符串数量及单位；保留缺失值，不采信模型返回的确认状态。区分传输、超时、鉴权、限流、上游和响应格式错误。
- 成果与证据：WSL Ubuntu 22.04 产品提交 `ff43e7033536c2c0e5ac40ebd9b9ac213f17a01e`。实现位于 `services/common/infrastructure/llm/deepseek.cpp`。实际运行 `cmake --preset debug`、`cmake --build --preset debug` 和 `ctest --test-dir build/debug --output-on-failure`，一项 CTest 通过，覆盖合成文本请求、合法结果及空值、非法 JSON、截断结果、数字类型数量、空明细、鉴权失败、限流、上游故障和超时。
- 合并与清理状态：用户确认按 `651651f` 收口。产品本地开发分支已不存在，已同步 WORKSPACE 基线并在产品目标分支复验。
- 阻塞与下一位行动人：本轮实现及模拟验收完成。已通过一次合成文本的真实 DeepSeek API 调用。PDF 分析模块另开任务。

## T-005：实现通用 PDF 分析模块

- 负责人：`developer-server`。
- 状态：completed。
- 授权来源与日期：2026-12-09 用户确认以产品提交 `651651f` 收口 T-004，另开任务实现通用 PDF 分析。
- 变更类型：feature。
- OPC 开发分支：`feature/rbww-system/t-005-pdf-analysis`，目标分支基线 `a803d9a0be07cec191afef4069eb13d121f38a57`。
- 成果物仓库与开发分支：`git@github.com:yinzhongkai/rbww-system.git`，`feature/t-005-pdf-analysis`。
- 成果物仓库合入后的最终提交：`9d3ebe802e09c3d9f8ad86c6877ced68c84c7cc0`，已核对远端及双端 `main`。
- 目标与范围：实现通用 PDF 文档引用和来源、传统文本与表格候选提取、现有模型接口的 PDF 文本输入准备及输入方式记录。报价清单结果持久化与交叉比对由上层模块处理。
- 输入与依赖：现有 `ModelClient`、WSL Ubuntu 22.04、Poppler C++ API、合成 PDF。
- 优先级：未设定。
- 完成条件与确认方式：WSL 构建通过，实测合成 PDF 的文本、位置、表格候选和无文本页，模拟模型验证输入来源记录及失败路径。
- 进展：实现文档与来源类型、基于 Poppler 的文本和位置提取、按间距推断的表格候选行，以及基于现有 `ModelClient` 的带页码文本输入和来源记录。无文本页显式报告。当前模型路径共享 PDF 文本提取，OCR、原始 PDF 或页图像模型输入留待后续。
- 成果与证据：WSL 产品提交 `22ed5b3caf09fec6efcb14345ec0bd3d2befbb4e`，源码位于 `services/common/pdf_analysis/`。实际使用 Poppler C++ 22.02.0，`cmake --preset debug`、`cmake --build --preset debug` 和 CTest 通过（2/2）。合成 PDF 覆盖文本页、位置、表格候选、无文本页；模拟模型覆盖延迟回调、提交及省略页记录、错误传递，以及文件不存在、无文本和超长输入拒绝。
- 合并与清理状态：用户确认以 `9d3ebe8` 收口。产品主线已复验（CTest 2/2），产品开发分支已不存在。
- 阻塞与下一位行动人：本轮实现及合成测试完成。后续任务可接入报价清单分析和交叉验证。

## T-006：实现报价清单 PDF 分析

- 负责人：`developer-server`。
- 状态：completed。
- 授权来源与日期：2026-12-09 用户要求实现报价清单分析，确认以产品提交 `9d3ebe8` 收口 T-005 后另开任务。
- 变更类型：feature。
- OPC 开发分支：`feature/rbww-system/t-006-quotation-pdf`，目标基线 `a388f40eb71a5fcfb70354c41f2798daff580abf`。
- 成果物仓库与开发分支：`git@github.com:yinzhongkai/rbww-system.git`，`feature/t-006-quotation-pdf`。
- 成果物仓库合入后的最终提交：`2e1decd4717167efa7dfa078c203105412eff5ca`，已核对产品远端和双端 `main`。
- 目标与范围：编排传统与大模型两路，定义报价字段和归一化，分别保存两路结果的接口，逐行匹配和待复核差异。保持现有模型文本输入方式，暂不接入数据库、网页或真实业务资料。
- 输入与依赖：T-005 通用 PDF 分析模块及现有 ModelClient。
- 优先级：未设定。
- 完成条件与确认方式：WSL 构建与 CTest 通过；合成 PDF、模拟模型和存储验证一致、冲突、单路缺项与单路失败。
- 进展：已实现两路编排、候选描述/数量/单位归一化、按分析尝试 ID 分别保存的接口以及差异比对。唯一的归一化描述用于匹配，重复描述标记歧义；模型路沿用文本输入并记录输入方式。
- 成果与证据：产品提交 `59a4c4657c8dc879566347a4de8dd7237795ed50`，源码位于 `services/worker/analysis/quotation_pdf/`。WSL 配置及构建成功，CTest 3/3 通过。合成 PDF 与模拟模型和存储验证一致、数量冲突、未知字段、双向单路缺项、重复描述歧义、单路失败和保存失败。
- 合并与清理状态：用户确认以 `2e1decd` 收口，产品主线 CTest 3/3 通过。本地产品开发分支已不存在。
- 阻塞与下一位行动人：本轮实现及模拟验收完成；数据库存储实现和任务或网页接入留待后续任务。
- 收口核对（2026-12-09）：WSL 产品库工作树干净，`main` 和本地 `origin/main` 跟踪引用均指向报价清单分析提交 `2e1decd4717167efa7dfa078c203105412eff5ca`，本地 T-006 产品分支已不存在。Windows 产品 checkout 和 OPC 工作区声明仍为 `9d3ebe802e09c3d9f8ad86c6877ced68c84c7cc0`，OPC 仍在 T-006 开发分支。待确认新产品基线并同步、收口后，再启动 PostgreSQL 基础层。

## T-007：实现 PostgreSQL 基础层

- 负责人：`developer-server`。
- 状态：completed。
- 授权来源与日期：2026-12-09 用户确认以 `2e1decd` 收口 T-006，并要求实现 PostgreSQL 基础层及运行测试。
- 变更类型：feature。
- OPC 开发分支：`feature/rbww-system/t-007-postgres-client`，目标基线 `862ca4a6dc4d6e45856a15f35755feaff1ec983a`。
- 成果物仓库与开发分支：`git@github.com:yinzhongkai/rbww-system.git`，`feature/t-007-postgres-client`。
- 成果物仓库合入后的最终提交：`9a317b784f08cb1fcb9e83adde0826cf50bc55d4`，已核对产品远端和双端 `main`。
- 目标与范围：复用 Drogon PostgreSQL 池实现参数化 query、execute、同连接 transaction 和脱敏错误。业务 SQL、表迁移、任务存储及对外 API 留待后续。
- 输入与依赖：Drogon 1.9.14、WSL PostgreSQL 14。
- 优先级：未设定。
- 完成条件与确认方式：构建和 CTest 通过，隔离 PostgreSQL 实测参数绑定、查询结果、影响行数、事务提交与失败回滚。
- 进展：新增 `services/common/postgres/`，通过既有 Drogon 池提供参数化查询、影响行数、同连接事务和脱敏错误；服务启动时启用 Drogon 数据库日志详情脱敏。
- 成果与证据：本地产品提交 `f0caabd6cbe20d0c2b514bdf86991b99231c6ee5`。WSL Ubuntu 22.04、Drogon 1.9.14 和 PostgreSQL 14.25。运行 `cmake --preset debug`、`cmake --build --preset debug`；用 `initdb -D <临时目录>/data -A peer` 和 `pg_ctl -D <临时目录>/data -o "-c listen_addresses= -k <临时目录> -p 55432" -w start` 创建临时实例，再以 `RBWW_TEST_POSTGRES_DSN="host=<临时目录> port=55432 dbname=postgres" ctest --test-dir build/debug --output-on-failure` 得到 4/4 通过。验证文本及 SQL NULL 参数、结果行、0/1 影响行数、事务同连接及提交可见性、约束和应用错误回滚、提交失败、日志无原始约束详情。临时实例已停止并清理。
- 合并与清理状态：2026-12-10 用户确认按 `9a317b7` 收口，最终交付含单元测试和集成测试目标拆分。产品开发分支已不存在。
- 阻塞与下一位行动人：本轮实现及隔离数据库验收完成。后续业务任务按各自范围接入。

## T-008：统一产品库 C++ 控制语句与判空风格

- 负责人：`developer-server`。
- 状态：completed。
- 授权来源与日期：2026-12-10 用户确认以 `9a317b7` 收口 T-007，并要求按四条规范调整产品源码及测试并运行测试。
- 变更类型：feature。
- OPC 开发分支：`feature/rbww-system/t-008-cpp-style`，目标基线 `2cb265d364817b7a64b23496c0f47d2157bb34c7`。
- 成果物仓库与开发分支：`git@github.com:yinzhongkai/rbww-system.git`，`feature/t-008-cpp-style`。经用户确认，本地产品主线快进合入 `6799cdbbad45d3b5ef9e9afd8102cc9cd719d137`。
- 目标与范围：统一简短语句折行、控制语句和异常处理花括号、指针判空；保持业务行为。
- 输入与依赖：项目 C++ 规范及产品基线 `9a317b784f08cb1fcb9e83adde0826cf50bc55d4`。
- 优先级：未设定。
- 完成条件与确认方式：复查全部受 Git 跟踪的 C++ 文件，差异检查、WSL 构建及隔离 PostgreSQL CTest 通过。
- 进展：T-007 已在本地 OPC 收口。检查 26 个受 Git 跟踪的 C++ 文件，修改 12 个；移动 109 处左花括号、连接 14 处分支、合并一处简单折行、显式修改 7 处指针判空。
- 成果与证据：产品 T-008 工作树的字符级对照仅涉及空白与等价的判空写法。`git diff --check`、WSL 构建和 CTest 通过；无 DSN 时 3 个通过、`postgres-client` 跳过，连接隔离 PostgreSQL 14 时 4/4 通过。
- 合并与清理状态：WSL 和 Windows 产品 `main` 均已同步到 `6799cdb`，Windows 通过本地 bundle 接收。OPC 工作区基线同步为相同提交。本轮为本地收口。
- 阻塞与下一位行动人：本轮调整及复验完成。

## T-009：初始化、迁移与备份 PostgreSQL

- 负责人：`developer-server`。
- 状态：completed。
- 授权来源与日期：2026-12-10，用户委托系统架构师转达数据库生命周期实施安排，并确认以 `6799cdb` 收口 T-008。
- 变更类型：feature。
- OPC 开发分支：`feature/rbww-system/t-009-postgres-lifecycle`，目标基线 `cc2366f0392b7d448c20e846f61929a31ae53516`。
- 成果物仓库与开发分支：`git@github.com:yinzhongkai/rbww-system.git`，`feature/t-009-postgres-lifecycle`。最终合入提交为 `4ce08c2b64e5eb3dc584f09de78b5ecc7dc44ee0`。
- 目标与范围：先验证角色、数据库、迁移和任务表，再实现与验证备份、恢复和开发环境定时触发。
- 输入与依赖：PostgreSQL 14、psql、pg_dump、pg_restore、systemd。
- 优先级：未设定。
- 完成条件与确认方式：隔离环境验证初始化和迁移可重复、角色权限受限、备份恢复一致，以及实际定时触发。
- 进展：初始化和迁移完成验证后，实现归档发布、留存、恢复及示例 systemd 单元。
- 成果与证据：WSL 产品提交 `444ea889f10117dccf6949f8c7419e16efe564c9`（初始化与迁移）和 `4ce08c2b64e5eb3dc584f09de78b5ecc7dc44ee0`（备份与恢复）。在 PostgreSQL 14 隔离实例上以私有 Unix socket 运行 `db/bootstrap/init_database.sh` 两次、`PGUSER=rbww_migrate db/migrate.sh` 两次；运行角色能插入和查询合成任务，在 public 和 rbww 建表均被拒绝。额外验证失败迁移回滚和已应用文件校验值变化拒绝。以 `RBWW_BACKUP_DIR=<隔离目录> PGUSER=rbww_migrate db/backup/backup.sh` 备份，再在初始化后的 `rbww_restore` 以 `RBWW_DB_NAME=rbww_restore PGUSER=rbww_migrate db/backup/restore.sh <归档目录>` 恢复，核对版本 001、两个索引和运行角色查询。验证非空库拒绝、损坏归档拒绝、失败不留存清理，以及成功归档后清理过期备份。以 `systemd-run --on-active=2s --timer-property=AccuracySec=1s` 启动临时定时器调用相同脚本，journal 记录成功发布归档，测试实例及定时器已清理。
- 合并与清理状态：用户确认以 `4ce08c2` 收口，已核对远端及双端产品主线，本地产品开发分支已不存在。正式调度、认证与保留值待部署确认。
- 阻塞与下一位行动人：开发环境验收完成。

## T-010：实现首轮账号认证

- 负责人：`developer-server`。
- 状态：completed。
- 授权来源与日期：2026-12-10 D-011 及用户经系统架构师转达的实施安排，用户确认以 `4ce08c2` 收口 T-009。
- 变更类型：feature。
- OPC 开发分支：`feature/rbww-system/t-010-auth`，目标基线 `4d91a37b0dd759988e659ef81c08b4a075e1c4ac`。
- 成果物仓库与开发分支：`git@github.com:yinzhongkai/rbww-system.git`，`feature/t-010-auth`，最终合入提交 `bb15d4b1327dd8b4fc34d4fd5b7145ece069a376`。
- 目标与范围：登录与会话、管理员手动新增待激活账号并记录审计、用户一次性限时激活、按角色加载界面。后续设备、订阅、停用和重置留待另行安排。
- 输入与依赖：D-011、Drogon、PostgreSQL 客户端与迁移入口。
- 优先级：未设定。
- 完成条件与确认方式：隔离库真实 HTTP 验收管理员、普通账号越权、激活前后及过期和重复凭据。
- 进展：新增 `/auth/login`、`/auth/me`、`/auth/activate`、`/admin/`、`/admin/accounts` 和共用网页入口。后台只创建待激活普通账号，凭据一次性且有效期 24 小时。登录会话有效期 8 小时。密码及凭据在存储中使用摘要。账号开通与审计同语句原子写入，激活和凭据作废同语句原子更新。新增 `002_create_auth.sql` 及受控管理员初始化命令。
- 成果与证据：产品提交 `abff5f31d21bb7cb6e47894b9c1da3fea6b8b6ac`。WSL 运行 `cmake --preset debug`、`cmake --build --preset debug`、`tests/integration/run_auth_http_test.sh`，隔离 PostgreSQL 14 HTTP 验收及 CTest 4/4 通过。验证管理员登录和开通审计、普通账号越权拒绝、待激活登录拒绝、并发激活仅一次成功、激活后登录、过期或重复凭据拒绝、会话过期及认证表恢复。归档不恢复会话数据。验收使用环回 HTTP，正式入口 HTTPS 和登录限速待部署。
- 合并与清理状态：2026-12-11 用户确认以 `bb15d4b` 收口，已核对远端和双端 `main`，本地产品开发分支已不存在。原决定台账的未提交改动保留。
- 阻塞与下一位行动人：首轮实现与隔离验收完成。设备、订阅、停用及密码重置留待后续任务。

## T-011：实现操作事件模块

- 负责人：`developer-server`。
- 状态：completed。
- 授权来源与日期：2026-12-11 用户经系统架构师转达实施，确认以 `bb15d4b` 收口 T-010。同日用户在项目经理会话确认以 `bd30b52` 收口 T-011。
- 变更类型：feature。
- OPC 开发分支：`feature/rbww-system/t-011-operation-events`，基线 `dff9c6e4f4f5ebd1658f3a54c122e4fc87193c9c`。
- 成果物仓库与开发分支：`git@github.com:yinzhongkai/rbww-system.git`，`feature/t-011-operation-events`，基线 `bb15d4b1327dd8b4fc34d4fd5b7145ece069a376`，最终合入提交 `bd30b5230c5931ff4e93f55c36f4d532cbdbc41f`。
- 目标与范围：新增事件表、存储与认证事件接入；支持请求 ID 关联、业务原子性、脱敏及按日期和结果查询。PDF 事件、查询页面和正式留存周期另行安排。
- 输入与依赖：现有认证路由、PostgresClient、迁移和备份。
- 优先级：未设定。
- 完成条件与确认方式：隔离 HTTP 与 PostgreSQL 验收覆盖四种事件、失败追踪、敏感字段缺失及原子回滚。
- 进展：新增 `services/common/events/` 和迁移 003，接入四种认证事件。开户和激活成功事件与业务事务一起提交；失败及拒绝独立追加，写入异常按请求 ID 输出诊断。原开通审计保留，去重查询示例录入数据库说明。
- 成果与证据：产品提交 `5482e6c0f9090df9f608769b811a60b62ec016f2`。WSL 执行 `cmake --preset debug`、`cmake --build --preset debug`。在 PostgreSQL 14 私有 Unix socket 上运行 `db/bootstrap/init_database.sh`、`PGUSER=rbww_migrate db/migrate.sh` 两次，初始化合成管理员，通过环回 HTTP 和三个集成测试环境变量运行 `ctest --test-dir build/debug --output-on-failure`，5/5 通过。SQL 按日期、类型和结果统计：登录成功 2、失败 3，开户成功 2、失败 2，激活成功 1、失败 4，越权拒绝 4。通过请求 ID 联结一条失败登录的 HTTP 响应、事件和服务日志。强制事件约束拒绝时确认开户和激活回滚，独立写失败可观察。确认密码、测试会话令牌、激活凭据及请求内容样例未写入事件，并验证 003 归档恢复事件、会话数据不恢复。
- 合并与清理状态：2026-12-11 已核对 WSL 产品库工作树干净，产品本地和远端 `main` 均为 `bd30b5230c5931ff4e93f55c36f4d532cbdbc41f`，远端已无 T-011 开发分支。`WORKSPACE.yaml` 已锁定该版本。上文 5/5 验收证据对应开发提交 `5482e6c`。临时数据库和 HTTP 进程已清理。
- 阻塞与下一位行动人：本轮验收完成；PDF 事件、查询网页及正式留存另行安排。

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
