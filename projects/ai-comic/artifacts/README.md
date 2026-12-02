# 项目成果索引

每位成果负责人维护自己的条目，协调记录维护人检查索引一致性。元信息与批准规则见根 [项目运行协议](../../../PROJECT_PROTOCOL.md)。

| 成果 ID | 名称与位置 | 存储位置 | 负责人 | 关联任务 | 版本/精确提交 | 状态 | 批准决定 |
|---|---|---|---|---|---|---|---|
| `A-001` | [首轮样片规格与验收标准](A-001-pilot-spec.md) | OPC `artifacts/` | `product-manager` | [T-002](../TASKS.md) | `0.1` | `approved` | [D-002](../DECISIONS.md) |
| `A-002` | [全书核读与原作梳理](A-002-source-reading.md) | OPC `artifacts/` | `writer` | [T-008](../TASKS.md#t-008通读全书并梳理原作依据) | `0.1` · Git blob `b132ab5e9503bb5300687ffd89e9525af57d1484` | `draft` | 尚无 |
| `A-003` | [四集全片规划与连续性基准](A-003-full-story-plan.md) | OPC `artifacts/` | `director` | [T-007](../TASKS.md#t-007形成全片规划与连续性基准) | `0.2` · Git blob `3cbb779dca3eb2d3975afd5b4218335867cb53a4` | `approved` | [D-006](../DECISIONS.md#d-006批准-a-003-v02-并统一年代口径) |
| `A-004` | 样片制作剧本 `scripts/A-004-pilot-script.md` | 成果物仓库 `ai-comic` | `writer` | [T-003](../TASKS.md#t-003将指定段落整理为制作剧本) | `0.1` · `c5aeb8fee88a59944c64b3632c98db47ce89687b` | `approved` | [D-008](../DECISIONS.md#d-008用-a-004-启动分镜并同步成果版本) |
| `A-005` | 样片分镜、镜头表和关键帧说明 `storyboards/A-005-pilot-storyboard.md` | 成果物仓库 `ai-comic` | `director` | [T-004](../TASKS.md#t-004拆解分镜并编制镜头表和关键帧说明) | `0.2` · `d1e70c28228461bfc88987d87f896d0c5b6399e9` | `in_review` | 尚无 |
| `A-006` | 首批角色参考 C01–C04 `assets/characters/`，生成记录 `records/generation/T-005-character-references-v0.1.md` | 本机成果物仓库 `ai-comic` | `visual-designer` | [T-005](../TASKS.md#t-005制作角色场景参考与指定帧图) | `0.1` · `60879a8dbb03988980804dd8286e14229f36b8a2` | `in_review` | 尚无 |
| `A-007` | 样片镜头图与首集交药验证图 `images/`、场景和道具 `assets/scenes/`、`assets/props/`，含角色参考的现用清单 `records/generation/T-005-reference-assets-keyframes-v0.4.md` | 本机成果物仓库 `ai-comic` | `visual-designer` | [T-005](../TASKS.md#t-005制作角色场景参考与指定帧图) | `0.4` · `60879a8dbb03988980804dd8286e14229f36b8a2` | `in_review` | 尚无 |

OPC 治理与协作成果使用当前项目 `artifacts/` 内的正文链接；产品代码和直接业务交付物使用“成果物仓库 + 仓库内路径”，并记录其合入后的最终提交。快进合并后可直接引用通过最终验证的普通功能提交，可移动分支名不能代替精确提交。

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
存储位置：<OPC artifacts 路径 | 成果物仓库、仓库内路径与合入后的最终提交>
批准依据：尚无
版本记录：<日期、版本、主要变化和替代关系>
```

任务完成不自动批准成果。重要交接或批准须引用实际版本及可用的 Git 提交或内容摘要；修改批准内容时更新版本并重新说明评审状态。
