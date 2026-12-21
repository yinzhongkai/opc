# 项目成果索引

每位成果负责人维护自己的条目，协调记录维护人检查索引一致性。元信息与批准规则见根 [项目运行协议](../../../PROJECT_PROTOCOL.md)。

| 成果 ID | 名称与位置 | 存储位置 | 负责人 | 关联任务 | 版本/精确提交 | 状态 | 批准决定 |
|---|---|---|---|---|---|---|---|
| A-001 | [投资组合跟踪基线与复盘约定](A-001-tracking-baseline.md) | OPC 治理成果 | investment-advisor | [T-006](../TASKS.md#t-006建立投资组合跟踪基线与复盘约定)、[T-062](../TASKS.md#t-062跟踪voo定投与半年换汇计划) | v0.14，VOO 计划与渠道核查见第 5 节。初始核查与拆分起点保留，当前报价及期中复盘见 A-004，月度执行指南见 A-005；本期文件版本与仓库基线分开定位，研究入口见 A-006 | draft | 尚无整体批准；已确认部分见 D-002、D-003、D-005、D-006、D-007、D-010 |
| A-002 | [长期投资执行准则](A-002-investment-rules.md) | OPC 治理成果 | investment-advisor | [T-008](../TASKS.md#t-008固化长期投资执行准则) | v1.0；正文及 D-004 定位批准范围；治理提交由 [T-009](../TASKS.md#t-009提交长期投资准则与治理记录)、A-002 路径及 Git 历史定位 | approved（原版本） | [D-004](../DECISIONS.md#d-004确认长期投资执行准则)。ETF 后续计划见 [D-010](../DECISIONS.md#d-010确认voo定投计划的跟踪口径) |
| A-003 | [投资计划表拆分与Git版本管理](A-003-portfolio-versioning.md) | OPC 版本说明；asset-compass 成果物仓库：`portfolio/实操记录.xlsx`、`portfolio/定投组合蒙特卡洛模拟_2026-2036.xlsx`；本机路径见正文 | investment-advisor | [T-011](../TASKS.md#t-011拆分实操记录并改用git版本管理) | v2.0；成果物 main 最终提交 `4d19e7cf6c90b0e73672e91e9bf39fa3175a60d8`，文件 SHA-256 见正文 | approved（结构及版本管理安排） | [D-007](../DECISIONS.md#d-007确认拆分实操记录并仅用git保存版本) |
| A-004 | [12月期中投资复盘核查记录](A-004-current-review.md) | 成果物仓库 asset-compass 中的 `portfolio/实操记录.xlsx` 及 `portfolio/analysis/latest.json`，OPC 保留核查口径 | investment-advisor | [T-060](../TASKS.md#t-060更新实操记录报价并核对12月期中估值)、[T-061](../TASKS.md#t-061补充跨月买入说明) | v0.7，本期成果物 main `527ae06845e11427f6dda054eb19497c44fae79f` | draft（期中估值已核对，早于 D-010，实际收益待核） | 尚无整体批准。跟踪和留存见 D-005、D-007，价格更新见 T-060 |
| A-005 | [投资组合月度更新与复盘流程](A-005-monthly-review-workflow.md) | OPC 治理流程；实操表及详细结果入口见正文，流程形成时的文件版本 `3ca8ac65e834f5fe64d7da663a0ff4c0d01d4042`；仓库当前基线另见 WORKSPACE，T-014 原核对版本保留在成果物恢复标签中 | investment-advisor | [T-014](../TASKS.md#t-014整理月度更新与投资复盘流程文档)、[T-062](../TASKS.md#t-062跟踪voo定投与半年换汇计划) | v1.1，按批核对换汇与月度 ETF 预算，保留历史核查和 Git 留存 | draft（执行指南已形成，沿用已有确认） | 尚无单独整体批准；生成文档授权见 T-014，分工见 D-005，ETF 后续计划见 D-010 |
| A-006 | [ETF底仓与止盈回补策略历史回测记录](A-006-etf-exit-backtest.md) | OPC 核查摘要；成果物仓库 `research/etf-exit-backtest/` 保存报告、决定、数据、脚本和图表 | investment-advisor | [T-019](../TASKS.md#t-019回测etf底仓与止盈回补策略)、[T-020](../TASKS.md#t-020记录回测结论并同步双仓库远程) | v1.1；成果物 main `6a42b987dbbea912e9a7f6de47741580cea4e3f0`，原计算结果不变 | draft（历史研究及作者验证）；暂不启用决定已确认 | [D-008](../DECISIONS.md#d-008维持现行准则并暂不启用etf止盈回补) 仅确认维持现行准则、暂不启用候选 |
| A-007 | [投资组合与长期准则风险重评](A-007-portfolio-policy-reassessment.md) | OPC 治理评估；个人明细留在既有成果物输入及本次分析回复 | investment-advisor | [T-021](../TASKS.md#t-021结合新增技能重评组合与长期投资准则) | v1.0；只读输入基线 `6a42b987dbbea912e9a7f6de47741580cea4e3f0`；本轮没有成果物修改 | draft（基于 10 月期中快照的有界重评，候选待确认） | 尚无；[D-009](../DECISIONS.md#d-009组合风险预算流动性底线及etf到期规则的改进候选) 仍为 proposed。原评估基于 A-002 v1.0，ETF 后续计划见 D-010 |
| A-008 | VOO 定投实操页及填报说明 | 本机 `asset-compass` 的 `portfolio/实操记录.xlsx` 和 `README.md` | investment-advisor | [T-064](../TASKS.md#t-064调整实操记录中的voo工作表)、[T-065](../TASKS.md#t-065更新voo美元报价和人民币市值公式)、[T-066](../TASKS.md#t-066提交用户最新保存的实操记录) | v1.1，2026-12-19，main `8917be361755d077f669cd0e0b09167b9df873c0`，用户再次保存，数据和公式同 T-065 | draft（已核对美元报价及人民币折算） | 保留 D-007 本地版本管理。未批准投资渠道或交易 |
| A-009 | [分部估值与指数穿透复核](A-009-segment-valuation.md) | OPC 复核方法和核对表。业务基线见成员原会话正式回执 | project-manager | [T-059](../TASKS.md#t-059按日派发成员复核并汇总) | v1.0，2026-12-21 | draft | [D-011](../DECISIONS.md#d-011确认每日研究增加分部估值与指数穿透) 确认方法范围，不批准具体估值 |

OPC 治理与协作成果使用当前项目 `artifacts/` 内的正文链接；产品代码和直接业务交付物使用“成果物仓库 + 仓库内路径”，并记录其最终合并提交。可移动分支名不能代替精确提交。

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
存储位置：<OPC artifacts 路径 | 成果物仓库、仓库内路径与最终合并提交>
批准依据：尚无
版本记录：<日期、版本、主要变化和替代关系>
```

任务完成不自动批准成果。重要交接或批准须引用实际版本及可用的 Git 提交或内容摘要；修改批准内容时更新版本并重新说明评审状态。
