# 项目成果索引

每位成果负责人维护自己的条目，协调记录维护人检查索引一致性。元信息与批准规则见根 [项目运行协议](../../../PROJECT_PROTOCOL.md)。

| 成果 ID | 名称与正文链接 | 负责人 | 关联任务 | 版本 | 状态 | 批准决定 |
|---|---|---|---|---|---|---|
| A-001 | [真实报价场景需求说明](A-001-real-quotation-requirements.md) | `product-manager` | T-001 | 0.6 | draft | D-001（MVP 范围）、D-002（效率目标）、D-003（计费方式） |
| A-002 | [MVP 架构候选方案与验证计划](A-002-mvp-architecture-candidate.md) | `architect` | T-002 | 0.3 | approved | [D-009](../DECISIONS.md)（批准内容提交 `dbd8216d17938a9d65b83d6e72b3e6be09896c7d`）；D-004 至 D-008 既有基线继续有效，候选及未验证项保留 |
| A-003 | [第一阶段系统测试用例与复测报告](A-003-phase-one-system-tests.md) · [缺陷清单](A-003-phase-one-system-tests.md#缺陷清单) · [F-01 复测](A-003-phase-one-system-tests.md#f-01-复测证据) | `tester` | [T-021](../TASKS.md#t-021第一阶段系统测试与缺陷回归)、[T-022](../TASKS.md#t-022修复成员必填资料的空白校验) | 0.2 | in_review | 待核对。WSL Ubuntu 22.04，`git@github.com:yinzhongkai/rbww-system.git` 的 `web/`、`services/`、`db/`、`tests/`，首轮 main `1d77b729f43dbb365b6370a5e5f85ce26d93e81f`，第二轮 `bugfix/t-022-member-whitespace` 提交 `f7083fc22db6a47ac071354c9e4ad5fddfaf1cd4` |
| A-004 | [账号页面拆分独立复测报告](A-004-account-pages-retest.md) · [登录截图](A-004-account-pages-retest.md#密码图标) · [登录 401 专项](A-004-account-pages-retest.md#登录-401-专项) | `tester` | [T-026](../TASKS.md#t-026账号页面拆分独立复测) | 0.1 | in_review | 已核对，见 [H-009](../HANDOFFS.md#h-009账号页面拆分独立复测)。WSL Ubuntu 22.04，`git@github.com:yinzhongkai/rbww-system.git` 的 `web/`、`services/`、`db/`、`tests/`，`feature/t-023-account-pages` 已快进合入本地 `main`，提交 `39117f3ef054b6790004c1852c4813b924ea6afd` |
| A-005 | [报价系统成果物部署与目录设计](A-005-deployment-layout.md) | `architect` | [T-031](../TASKS.md#t-031设计报价系统成果物部署与目录结构) | 0.3 | approved | [D-019](../DECISIONS.md#d-019批准-a-005-03-并安排-deb-打包验证) 批准内容提交 `a4d4045cd039cb440a512333a7c27e0cd8ad35dd`。实施安排见 [H-010](../HANDOFFS.md#h-010安排构建工程师实现-deb-打包并验证安装与升级)。 |

## 产品代码

- [T-032 服务端 DEB 打包与安装规则](../TASKS.md#2026-12-26-临时分支与代码阅读顺序) 供代码查阅，尚未合入主线。负责人 `build-engineer`，源码位于 `tiger:/home/oops/workspace/rbww-system`，产品仓库 `git@github.com:yinzhongkai/rbww-system.git` 的 `feature/t-032-deb-packaging` 分支。固定版本 [`19c2bc0066211ef23e3954f766e5880f548d5e42`](https://github.com/yinzhongkai/rbww-system/tree/19c2bc0066211ef23e3954f766e5880f548d5e42)，入口为 `CMakePresets.json`、`CMakeLists.txt`、`packaging/build-deb.py` 和 `packaging/DEB.cmake`。

- [T-022 成员必填资料空白校验](../TASKS.md#t-022修复成员必填资料的空白校验) 已合入产品仓库 `git@github.com:yinzhongkai/rbww-system.git` 的 `main`，最终提交 `f7083fc22db6a47ac071354c9e4ad5fddfaf1cd4`。负责人 `developer-server`，路径 `services/api/accounts.cpp`、`tests/integration/auth_http_test.cpp`。验证见 [A-003 第二轮独立复测](A-003-phase-one-system-tests.md#第二轮独立复测)。

- [T-013 至 T-020 成员管理、个人中心和有效日期](../TASKS.md#t-013-至-t-020-合入记录) 已合入产品仓库 `git@github.com:yinzhongkai/rbww-system.git` 的 `main`，本轮最终提交 `1d77b729f43dbb365b6370a5e5f85ce26d93e81f`。网页由 `developer-web` 负责 `web/` 及网页单测，服务端由 `developer-server` 负责 `services/`、`db/` 和集成测试。首轮验证及待修复项见 [A-003](A-003-phase-one-system-tests.md)。

- [T-012 登录页与访问控制](../TASKS.md#t-012未登录时只显示登录表单) 已合入本地产品仓库 `git@github.com:yinzhongkai/rbww-system.git` 的 `main`，提交 `d42f04f16ecabb3e8bc06a2a260571379013224e`。网页负责人 `developer-web`，路径 `web/`。服务端负责人 `developer-server`，路径 `services/main.cpp`、`services/api/auth.cpp` 与 `tests/`。未推送。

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
