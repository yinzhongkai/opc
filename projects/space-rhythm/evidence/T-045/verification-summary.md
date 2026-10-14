# 用户手动完整复现过程记录

- 任务：T-045；当前状态 `in_progress`。
- 记录日期：2026-10-14；后续按用户实际执行更新。
- 记录成员：project-manager；安装、编译、产品测试与部署执行人是本会话用户。
- OPC 分支：`feature/space-rhythm/t-045-manual-reproduction`；目标为 `project/space-rhythm`。
- 起始目标提交：`e0333e4ee9fffdb7c35095831b34ea4a9025c05c`；创建分支前已 fetch 并核对远程一致。
- 产品仓库：`git@github.com:yinzhongkai/space-rhythm.git`，本机 `D:\space-rhythm`，精确 HEAD `58144c029091d8390e6e9616233c522c7423ec0e`，detached 且 clean。
- 执行依据：[A-039 0.3](../../artifacts/A-039-clean-machine-reproduction-route.md)、[任务记录](../../TASKS.md)及 WORKSPACE 固定基线。

用户手动执行本轮复现，助手提供分步命令、解释参数、分析日志、进行必要只读核对并记录。阶段通过绑定本轮实际输入、命令、返回码和结果；历史 T-041/T-042 的 PASS 作为对照，不替代本轮运行。

## 阶段进展

| 阶段 | 截至本次记录的事实 | 下一步 |
|---|---|---|
| R0 固定源码 | T-044 已完成 clone 和固定 checkout，2026-10-14 再次读取 HEAD 与工作树相符；独立仓库入口审计适配尚待处理 | R4/R6 前闭合旧路径及旧 OPC 提交检查 |
| R1 开发环境 | 用户已安装 Build Tools 并开始 Qt 构建；当前 Qt cache 的工具输入与历史基线有差异 | 保存实际版本、源码归档来源及新 SDK 验收所需输入 |
| R2 Qt SDK | Release Core/QML/Quick/Multimedia 主要 DLL 存在；Debug Core 存在，Debug QML/Quick/Multimedia 尚缺；安装目录关键文件尚缺 | 处理 rcc 搜索路径，继续双配置编译、安装及 smoke |
| R3 依赖冷构建 | 本轮尚无依赖冷构建通过记录 | SDK 消费基线核对后准备固定 vcpkg |
| R4 三套工程回归 | 本轮尚无结果，`D:\space-rhythm\out` 尚不存在 | 依赖就绪且入口适配通过后，由用户执行三套回归 |
| R5 双次组包 | 本轮尚无结果 | 使用同一本轮输入生成并比较两次包 |
| R6 个人交付验证 | 本轮尚无结果 | 验证安装、首启、工作流、修复、回滚、卸载与数据保留 |
| R7 汇总 | 正在保存起始状态和既有失败处理 | 按阶段补齐结果，完成后交用户确认 |

## 当前输入与只读核对

Qt 源码、构建、安装路径分别为 `D:\qt6112`、`D:\qt6112\build`、`D:\qt6112\output`。以下为 2026-10-14 对现有 cache 和文件的只读结果，不是重新执行配置或构建的结果。

| 项 | 本轮已读到的值 | 历史对照 |
|---|---|---|
| Build Tools | 安装记录及会话已有核对为 17.14.41 | 17.14.39 |
| MSVC | `14.44.35207\bin\Hostx64\x64\cl.exe`；已有配置日志版本 19.44.35229.0 | 目录 14.44.35207，cl 19.44.35228.0 |
| Windows SDK | CMake 的 rc/mt 路径均指向 10.0.22621.0 | 10.0.26100.0 |
| CMake | cache major/minor/patch 为 3/29/1；Ninja Multi-Config | 3.31.6-msvc6 |
| Python | cache 为 `C:\Users\YinZh\AppData\Local\Programs\Python\Python312\python.exe`；会话已有版本核对为 3.12.10 | NuGet Python 3.13.15 |
| Qt 配置 | shared，Release/Debug，四个子模块，`FEATURE_ffmpeg=OFF`，安装到 `D:/qt6112/output` | 模块及功能选项相同；来源/ABI/哈希关卡待逐项核对 |

构建目录 `qtbase\bin` 的 `Qt6Core.dll`、`Qt6Cored.dll`、`Qt6Qml.dll`、`Qt6Quick.dll`、`Qt6Multimedia.dll` 已存在；`Qt6Qmld.dll`、`Qt6Quickd.dll`、`Qt6Multimediad.dll` 尚缺。安装目录下 `bin\Qt6Core.dll`、`bin\Qt6Cored.dll` 和 `lib\cmake\Qt6\Qt6Config.cmake` 尚缺。因此 R2 仍在进行，不能仅由已有 Release 文件认定整套 SDK 完成。

## 会话已有错误与处理

以下问题来自用户此前粘贴的命令和日志；日志没有统一运行时间与 run ID，保留发生顺序，后续新增结果按实际日期和原始输出补齐。

| 问题 | 原因与处理 | 已确认范围 |
|---|---|---|
| `Unknown command line option '-prefix=...'` | Qt configure 需要 `-prefix 路径`，改用空格分隔 | 后续用户命令已使用正确语法 |
| Ninja 与 Ninja Multi-Config 冲突 | 原构建目录缓存单配置生成器，`-debug-and-release` 改用多配置 | 当前 cache 已为 Ninja Multi-Config；具体清理操作未记录 |
| `LNK1181: kernel32.lib`，`CMAKE_MT-NOTFOUND` | SDK 输入缺失或未进入开发环境；用户随后调整安装组件并继续配置 | 当前 cache 已记录 SDK 22621 的 rc/mt，主要 Release DLL 已生成；版本差异仍待核对 |
| Debug `rcc.exe` 静默失败 | 工具在 `qtbase\bin\Debug`，依赖 `Qt6Cored.dll` 在上级 `qtbase\bin`；补入当前 CMD 的 PATH | 助手此前仅作版本诊断，补齐 Qt bin 后 `rcc --version` 为 6.11.2、退出 0；用户完整 Debug 构建通过结果尚未取得 |

本轮继续使用 A-039 的人工 R2 命令。用户先确认 `rcc --version` 退出 0，再逐条执行 Release/Debug 构建和安装，每次失败都保留首个错误与完整输出，再分析和继续；新开 CMD 时重新初始化 x64 环境及 DLL 搜索路径。

## 后续关卡与记录要求

1. Qt 原始归档来源、实际工具版本、双配置安装、QML/Quick/Multimedia smoke 与 PE/CRT 核对须形成本轮证据；新 SDK 与历史哈希不同则按来源、配置和验收建立可审计输入，不取消消费检查。
2. `Invoke-HeadlessTests.ps1` 的首次依赖复用、旧内嵌路径审计，以及 `Test-PersonalDelivery.ps1` 的旧路径和旧 OPC 提交比较，按 [T-044](../T-044/verification-summary.md) 的静态事实处理；产品跟踪文件目前未修改。
3. 用户每步提供工作目录、完整命令、实际版本、返回码与完整输出。运行通过、失败、仅发现文件和只读核对分开记录；中断后的增量继续不抹去首次失败。
4. D-012/D-013/D-015 的个人未签名范围继续有效。当前安全策略须按本轮实际状态核对；产品效果、自然度、真实 VFR、正式产品性能和跨 Windows 兼容不由这次工程复现自动判为通过。

## 记录分支检查

2026-10-14 已从最新核对的项目目标提交创建并切换到任务 feature 分支，原有 5 个复现文档改动纳入本轮记录，并新增本过程记录。当前产品 HEAD 与 WORKSPACE 相符，工作树 clean。

负责人完成文档自查：`python -B scripts/validate_framework.py --root D:/opc-space-rhythm` 通过，核对 22 个角色、37 份技能、1 个实际项目、1 套模板和 830 处本地链接；`git diff --check` 通过。这些检查覆盖本轮治理文档结构和引用，产品阶段结果继续按用户手动执行记录。

任务与分支保持进行中、待合并。本轮记录以 T-045、来源分支和 Git 提交历史追溯；完整复现经用户确认后再按分支策略合入并验证。
