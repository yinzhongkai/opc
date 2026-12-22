# 角色目录

本目录只包含可供项目成员绑定的角色，按共同职责划分。技术方向和业务领域通过项目角色补充技能表达。每个文件包含职责、边界、产出与基础技能引用。超级管理员是根 [框架管理入口](../SUPER_ADMIN.md)，不属于项目角色。底层目录和配置字段仍使用 `roles`、`role`、`knowledge` 与 `roleKnowledge`。

| 角色 ID | 名称 |
|---|---|
| [project-manager](project-manager.md) | 项目经理 |
| [product-manager](product-manager.md) | 产品经理 |
| [researcher](researcher.md) | 研究员 |
| [investment-advisor](investment-advisor.md) | 投资顾问 |
| [securities-analyst](securities-analyst.md) | 证券分析师 |
| [planner](planner.md) | 规划师 |
| [architect](architect.md) | 系统架构师 |
| [core-systems-engineer](core-systems-engineer.md) | 核心系统工程师 |
| [developer](developer.md) | 研发工程师 |
| [multimedia-engineer](multimedia-engineer.md) | 多媒体工程师 |
| [build-engineer](build-engineer.md) | 构建工程师 |
| [ui-engineer](ui-engineer.md) | 用户界面工程师 |
| [visual-designer](visual-designer.md) | 视觉设计师 |
| [three-dimensional-asset-reviewer](three-dimensional-asset-reviewer.md) | 三维资产质量评估师 |
| [three-dimensional-character-integrator](three-dimensional-character-integrator.md) | 三维角色资产集成师 |
| [video-algorithm-engineer](video-algorithm-engineer.md) | 视频算法工程师 |
| [audio-dsp-engineer](audio-dsp-engineer.md) | 音频 DSP 工程师 |
| [graphics-engineer](graphics-engineer.md) | 实时图形工程师 |
| [release-engineer](release-engineer.md) | 发布工程师 |
| [tester](tester.md) | 测试工程师 |
| [writer](writer.md) | 作者 |
| [director](director.md) | 导演 |
| [video-producer](video-producer.md) | 视频制作与后期 |
| [social-media-operator](social-media-operator.md) | 社交媒体运营 |
| [reviewer](reviewer.md) | 独立评审者 |
| [yocto-engineer](yocto-engineer.md) | Yocto 工程师 |
| [qemu-engineer](qemu-engineer.md) | QEMU 工程师 |

## 使用与维护

职责和基础技能以各角色文件为准，本索引不重复技能配置。字段与引用规则见 [配置规范](../CONFIG_SCHEMA.md)，身份与技能加载见 [会话协议](../SESSION_PROTOCOL.md)，任务、交接和评审流程见 [项目运行协议](../PROJECT_PROTOCOL.md)。

reviewer 是可选的独立检查角色；日常专业交叉评审使用现有角色。

前后端成员复用 developer；软件与旅行项目经理复用 project-manager；旅行和图书规划成员复用 planner。仅当共同职责、边界或产出确实不同，才考虑新增角色。

visual-designer 的公共基础知识是 visual-design；只有采用 AI 生成角色图片的项目，才通过 `TEAM.roleKnowledge` 按需补充 ai-character-image-consistency。补充知识提供方法，不扩大岗位职责或工具权限。

writer 负责内容创作与修订；social-media-operator 负责内容日历、发布准备、人工发布协作、规则核对以及数据和反馈闭环。运营岗位不因承担发布协作而自动获得账号或发布权限。

director 负责视听表达、分镜与创作指导；video-producer 负责镜头制作、声音、剪辑与后期交付。AI 漫剧等具体制作方法通过项目补充技能配置，不强制进入通用角色基础技能。multimedia-engineer 继续负责媒体软件与编解码工程。

可灵 AI 视频创作沿用 director、visual-designer、video-producer 的分工；各角色文件已列出可选方法入口。[可灵角色组合与来源记录](../docs/kling-ai-source.md)提供补充技能建议及阅读覆盖，不创建新的工具专属身份，也不自动配置项目成员。

共享定义的维护与影响检查遵循 [超级管理员入口](../SUPER_ADMIN.md)。
