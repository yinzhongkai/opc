# 阶段一固定源码取得记录

- 执行日期：2026-10-11。
- 记录成员：project-manager；依据用户直接要求克隆阶段一源码。
- 目标路径：`D:\space-rhythm`，执行前不存在。
- origin：`git@github.com:yinzhongkai/space-rhythm.git`。
- 精确 HEAD：`58144c029091d8390e6e9616233c522c7423ec0e`。
- checkout 状态：detached HEAD，固定复现基线。
- 工作树：`git status --porcelain` 无输出，clean。
- 结果：源码 clone 和固定提交检出通过；未安装开发工具、构建或执行产品测试，完整 R0 的入口兼容性关卡尚未闭合。

## 实际执行与核对

已执行 `git clone --branch main --no-checkout`，取得 WORKSPACE 声明仓库；随后执行 `git checkout --detach 58144c029091d8390e6e9616233c522c7423ec0e`。clone 和 checkout 均退出 0，origin 和 HEAD 已精确核对。SSH 使用 BatchMode 和严格主机校验，未修改全局 Git 配置。

从普通 Codex 沙箱账户读取用户账户创建的仓库时，Git 曾拒绝不同所有者；后续只读核对通过单条命令的 `-c safe.directory=D:/space-rhythm` 信任已由本任务取得的精确路径，不写入永久或通配信任配置。用户账户下完成的原始 checkout 验证和后续只读验证均为 clean。

以下 8 个入口均存在：`docs/windows-build.md`、`CMakePresets.json`、`vcpkg.json`、`tooling/qt/Invoke-Qt6112Build.ps1`、`tooling/windows/Invoke-ProjectBuild.ps1`、`tooling/windows/Invoke-HeadlessTests.ps1`、`tooling/windows/Invoke-UnsignedRelease.ps1`、`tests/release/Test-PersonalDelivery.ps1`。仓库根没有 AGENTS.md；README 明确产品与 OPC 治理边界，CI 工作流保持禁用。

## 后续执行前须处理的源码事实

本轮只静态读取相关脚本段落和 preset，没有执行这些入口。

| 位置 | 当前固定源码中的事实 | 对后续阶段的影响 |
|---|---|---|
| `Invoke-HeadlessTests.ps1:50` | 传给构建入口的 `UseExistingDependencies` 固定为 true | 首次冷依赖构建须先通过独立 configure 完成，不能由原 headless 命令承担 |
| `Invoke-HeadlessTests.ps1:324`、`:379` | T-041 审计要求旧 prefix 和旧 evidence 子路径，且要求仓库根没有产品入口/out | 独立产品根无法满足旧迁移审计语义，R4 前须适配并验证 |
| `Test-PersonalDelivery.ps1:143` | 直接断言产品根为旧 `projects/space-rhythm/workspace` | 当前独立仓库根不满足该断言，R6 前须适配并验证 |
| `Test-PersonalDelivery.ps1:344` | 源差异核对使用旧 OPC T-041 提交 `616307cfc50cb448915358bf1d2a5e6836346eba` | 对象在此产品仓库不可读；需保留可审计的源差异语义并绑定独立仓库基线 |
| `Invoke-ProjectBuild.ps1:32` | 仍固定历史 Qt Core Release/Debug 和 config.summary 哈希 | 新 SDK 的消费基线关卡继续有效 |
| `CMakePresets.json:30` | 安装树为 `${sourceDir}/out/vcpkg_installed`，manifest features 为 `media;audio-analysis;video-analysis` | 先用不带依赖复用开关的 Configure 安装完整依赖，再进入 headless 回归 |

Git prefix 实测为空；旧 T-041 提交的 `git cat-file -e` 返回 `Not a valid object name`。这些是当前源码与对象核对事实，不是已经运行出来的构建或产品测试失败。源码未作适配或修订。

| 本轮读取的脚本 | SHA-256 |
|---|---|
| `tooling/windows/Invoke-HeadlessTests.ps1` | `9DC572BA5D362260413E4144F23335C904E0D225BDA6DBB6CD2DB322EF4F4759` |
| `tooling/windows/Invoke-ProjectBuild.ps1` | `586290FD133AA15D8013CD877D05F026146AAE48D0C171A4DA8159E9104FB420` |
| `tests/release/Test-PersonalDelivery.ps1` | `7BF9D9706C7316F9D6300A1478FE97F0AFF42153582CA98BB114CDDC56FDC06C` |

复现路线的对应更正见 [A-039 0.2](../../artifacts/A-039-clean-machine-reproduction-route.md)。
