# 当前电脑从干净目录重建与验证路线

- 项目：space-rhythm
- 成果 ID：A-039
- 负责人：project-manager
- 关联任务：T-043、T-044、T-045
- 版本：0.3
- 更新日期：2026-10-14
- 状态：draft
- 适用范围：由用户在当前电脑手动执行，从固定源码、开发工具和 Qt SDK 开始，完成依赖冷构建、三套工程回归、双次组包及个人未签名安装验证；助手协助解释命令、分析日志、只读核对并记录。T-044 已取得固定源码，T-045 正在推进 Qt SDK 构建。
- 来源及输入版本：[WORKSPACE.yaml](../WORKSPACE.yaml) 的独立仓库基线；[A-008 0.3](A-008-windows-build-environment-audit-and-execution-plan.md)、[A-009 0.1](A-009-windows-qt-6.11.2-source-sdk-build.md)、[A-013 0.3](A-013-windows-x64-cmake-ci-skeleton.md)、[A-016 0.1](A-016-cpp-qt-test-strategy-and-traceability.md)、[A-017 0.2](A-017-windows-headless-contract-test-entry-and-evidence.md)、[A-033 0.3](A-033-windows-unsigned-deployment-and-transaction-pipeline.md)、[A-034 0.1](A-034-t022-engineering-e2e-fault-recovery-quality-gates.md)、[A-037 0.1](A-037-t041-post-migration-independent-regression.md)、[A-038 0.1](A-038-t042-post-migration-personal-unsigned-delivery.md)；[D-012～D-017](../DECISIONS.md)；用户要求整理从环境搭建到测试验证的路线，并选择“在当前电脑从干净目录重建”。
- 批准依据：尚无；既有决定继续约束个人未签名交付范围。
- 版本记录：2026-10-11，0.1，整理完整阶段、固定输入、历史入口命令、通过条件与重建前置缺口；同日 0.2，依据 T-044 克隆和静态源码核对，确认旧路径/提交门禁，补充独立冷依赖 configure 并更正 headless 复用行为；2026-10-14，0.3，依据用户指定的手动执行模式登记 T-045，补充实际 D 盘 Qt 路径、当前工具差异、Debug 工具启动处理和进度记录入口。

目标是从 `D:\space-rhythm` 重建当前 MVP，得到可核对的 Windows x64 工程测试和个人交付结果。顺序为：固定源码 → 开发工具 → Qt SDK → 非 Qt 依赖冷构建 → 三套回归 → 两次组包 → 安装与核心工作流验证 → 汇总证据。

历史的 T-041/T-042 已通过，但本轮从零重建必须重新产出证据。特别是历史入口校验具体 Qt 二进制哈希，且历史测试含工程根迁移检查；在固定源码中确认这些检查适用于独立仓库，是执行重建的第一道关卡。以下产品命令取自既有执行记录，只有通过 R0 的参数和路径核对后才进入后续阶段。

## 当前手动执行约定

2026-10-14 用户指定本轮完整复现由本人手动执行。当前任务为 T-045，记录分支为 `feature/space-rhythm/t-045-manual-reproduction`；目标项目分支为 `project/space-rhythm`，框架基线为 v0.0.4。用户运行安装、配置、编译、产品测试和部署命令；助手逐步说明命令、分析用户提供的输出、核对可读输入及产物，并在[过程记录](../evidence/T-045/verification-summary.md)中保存阶段进展和失败处理。

T-043 的路线整理和 T-044 的取源码记录继续保留。当前产品 checkout 为 `D:\space-rhythm` 的固定 `58144c0`，产品跟踪文件未修改。任务记录分支承接既有 5 个复现文档改动；它的创建不改变产品源码基线。

| 用途 | 当前用户实际路径或输入 |
|---|---|
| Qt 源码 | `D:\qt6112` |
| Qt 构建目录 | `D:\qt6112\build` |
| Qt SDK 安装目录 | `D:\qt6112\output` |
| 编译器 | Build Tools 2022 17.14.41；MSVC 工具目录 14.44.35207，已有配置日志报告 cl 19.44.35229.0 |
| Windows SDK | 当前 CMake cache 的 rc/mt 路径为 `10.0.22621.0` |
| CMake | 当前 cache 版本 3.29.1，生成器 Ninja Multi-Config |
| Python | 当前 cache 选择本机 Python 3.12 的 `python.exe`；会话已有版本核对为 3.12.10 |

下文 `C:\sr` 是历史入口的默认布局。当前 Qt 操作沿用上表 D 盘路径；R2 的历史全自动入口作为对照，当前人工继续步骤见下方。R3～R6 消费 SDK 时要显式核对 `QtRoot=D:\qt6112\output`，并先满足来源、版本、ABI 和哈希检查。当前输入与 R1 历史固定值存在差异，尚未形成新 SDK 消费基线；不得用路径替换代替验收或取消检查。

2026-10-14 的只读核对已发现 Qt Release 的 Core/QML/Quick/Multimedia 主要 DLL 和 Debug Core DLL。Debug QML/Quick/Multimedia DLL、安装目录下的 Core 双配置 DLL 与 `Qt6Config.cmake` 尚缺，阶段 R2 继续进行；本轮产品构建及测试输出尚未取得。

## 复现范围与完成条件

| 阶段 | 执行内容 | 进入下一阶段的条件 |
|---|---|---|
| R0 | 检出固定源码，核对脚本和独立仓库路径 | HEAD 精确匹配、工作树干净、入口参数及根目录检查可用 |
| R1 | 安装并记录 MSVC、SDK、CMake、Ninja、Python | 版本和 x64 ABI 匹配历史输入，编译器英语资源可用 |
| R2 | 校验 Qt 源码，构建 Release 与 Debug SDK | 双配置 smoke 通过，SDK 来源、配置和文件哈希可核对，满足消费端校验 |
| R3 | 固定 vcpkg，首次从空安装树构建依赖 | baseline、triplet、实际库版本与功能开关一致，未复用历史安装树 |
| R4 | Debug、CI、Release 各执行完整工程回归 | 每套 166/166、0 fail、0 skip，路径审计及输入哈希通过 |
| R5 | 同输入连续两次生成个人未签名包 | 两次 ZIP 与确定性包清单一致，SBOM、许可证和运行闭包完整 |
| R6 | 在隔离目录执行个人交付测试 | 安装、正常 GUI 首启、App/Worker、工作流、repair、rollback、卸载和数据保留通过 |
| R7 | 汇总本轮环境、输入、运行结果和失败记录 | 所有结论可回溯到本轮精确源码、工具、包与原始日志 |

R4 证明工程实现满足已有 oracle；R6 证明本轮包在这台电脑的个人交付链可用。产品效果、自然度、真实 VFR 和正式产品性能仍按 D-015 为 `not-evaluated(deferred-to-personal-use-feedback)`。合成 VFR 用例通过不能代替真实 VFR 评估。当前导出只验证既有 `testOnly` 格式，不作为正式 H.264/AAC/容器交付结论。

## 当前电脑起点与目录

2026-10-11 重建开始前的有限路径检查显示：产品目录与历史约定的 Qt 归档、Python NuGet 包、Qt SDK、vcpkg 目录及默认 `vswhere.exe` 路径均不存在。随后 T-044 已把固定产品源码取得到 `D:\space-rhythm`，HEAD 匹配且工作树 clean；详见[源码取得记录](../evidence/T-044/verification-summary.md)。当前命令行可用 Git `2.55.0.windows.3`、PowerShell `7.6.6`、Python `3.12.10`。这不等于全盘确认所有开发工具都未安装；R1 仍需检查其他安装位置。现有 Python 3.12 是框架可用工具，不自动替代历史 Qt 构建使用的 Python 3.13.15。

主机名仍为 `TIGER`。当前 Windows 版本、内存和 SAC 状态尚未取得可用读数；2026-09-16 的 SAC=0 是历史条件，不能写成本轮状态。

| 用途 | 本轮路径 |
|---|---|
| OPC 治理和历史证据 | `D:\opc-space-rhythm\projects\space-rhythm` |
| 产品源码及全部产品生成物 | `D:\space-rhythm`；生成物放其 `out\` 下 |
| 外部工具输入 | `C:\sr\downloads` |
| Qt 源码、构建、SDK | 当前手动使用 `D:\qt6112`、`D:\qt6112\build`、`D:\qt6112\output`；历史入口默认 `C:\sr\s\qt6112`、`C:\sr\b\qt6112`、`C:\sr\q\qt6112` |
| Qt smoke 与证据 | `C:\sr\b\qt6112-smoke`、`C:\sr\stage\qt6112-smoke`、`C:\sr\evidence\T-012` |
| vcpkg 工具仓库 | `C:\sr\tools\vcpkg-2026.07.29` |
| 本轮测试和发布证据 | `D:\space-rhythm\out\evidence\T-041`、`D:\space-rhythm\out\evidence\T-042` |

产品根采用 WORKSPACE 已声明的路径；无需修改 WORKSPACE 或重演 T-040 的目录迁移。历史文档中的 `projects/space-rhythm/workspace/<path>`，在独立产品仓库对应 `<path>`。新目录必须不存在；若已有内容，先核对来源和用途，不执行递归删除或覆盖。Qt 构建与安装目录也必须明确为本轮使用，之后才能调用带清理参数的入口。

源码 clone 和固定提交检出已由 T-044 完成，用户已开始开发工具安装和 Qt 构建。后续事务按 T-045 由用户手动执行并记录；R0 的新目录 clone 命令仅供首次取得源码参考，当前已存在的产品目录沿用固定 checkout。

## R0 固定源码并核对入口

源码仓库为 `git@github.com:yinzhongkai/space-rhythm.git`，固定提交为 `58144c029091d8390e6e9616233c522c7423ec0e`。SSH 需要本机已有该仓库读取权限；认证失败应先处理账号访问，不转用其他来源或移动版本。

在 PowerShell 7 中执行下面的检出步骤；每次原生命令失败就停止：

```powershell
$ErrorActionPreference = 'Stop'
$reproRoot = 'D:\space-rhythm'
$sourceRevision = '58144c029091d8390e6e9616233c522c7423ec0e'
if (Test-Path -LiteralPath $reproRoot) { throw '产品目标目录已存在，请先核对。' }
git clone --branch main --no-checkout 'git@github.com:yinzhongkai/space-rhythm.git' $reproRoot
if ($LASTEXITCODE -ne 0) { throw '源码 clone 失败。' }
git -C $reproRoot checkout --detach $sourceRevision
if ($LASTEXITCODE -ne 0) { throw '固定提交检出失败。' }
$actualRevision = git -C $reproRoot rev-parse HEAD
if ($LASTEXITCODE -ne 0 -or $actualRevision.Trim() -ne $sourceRevision) { throw '源码版本不符。' }
git -C $reproRoot status --porcelain
if ($LASTEXITCODE -ne 0) { throw '工作树检查失败。' }
Set-Location -LiteralPath $reproRoot
```

`status --porcelain` 应无输出。记录 remote、完整 HEAD 和工作树状态，然后先阅读：

- `docs/windows-build.md`、`tooling/qt/README.md`、`CMakePresets.json`、`vcpkg.json` 和自定义 triplet。
- `tooling/qt/Invoke-Qt6112Build.ps1`、`tooling/windows/Invoke-ProjectBuild.ps1`、`tooling/windows/Invoke-HeadlessTests.ps1`。
- `tooling/windows/Invoke-UnsignedRelease.ps1`、`tests/release/Test-PersonalDelivery.ps1`，以及它们调用的路径和来源校验脚本。

先静态读取脚本的 `param`、`ValidateSet`、默认路径和帮助；不要用运行 `-Stage All` 的方式探测参数。确认本路线使用的 `-Stage`、`-Task`、`-Preset`、`-Clean`、`-Parallel` 和发布/交付参数仍有效，确定 Python NuGet 解包位置、Qt 解包目录及 vcpkg 工具根如何传入。

必须核对独立仓库兼容性：Git prefix 在产品仓库根通常为空；路径审计应把当前产品根视为仓库根，而不是要求旧 OPC 内嵌前缀，也不能禁止当前产品根拥有 `src/tests/tooling/docs/out`。发布验证若比较旧 OPC 的提交，必须确认该对象和比较语义在独立仓库中可用。不得为了运行通过删除路径审计或源差异检查；若入口依赖旧布局，先由相应工程负责人修订并验证，再登记新的精确受测提交。

T-044 已取得外部产品 checkout，8 个入口均存在。静态读取确认 `Invoke-HeadlessTests.ps1` 的 T-041 分支仍要求旧 prefix、旧 evidence 路径并排斥仓库根产品入口；`Test-PersonalDelivery.ps1` 直接断言旧内嵌路径，且比较不可读的旧 OPC T-041 提交。因此源码取得已完成，但 R0 的独立仓库兼容性关卡尚未闭合，后续 R4/R6 命令须先完成适配并登记新受测版本。GitHub Actions 当前停用，本机 CI preset 不依赖恢复远程工作流。

## R1 准备开发工具

下表来自 [T-012 工具链证据](../evidence/T-012/verification-summary.md)。先争取完全相同输入；如某项必须替换，记录差异并重新核对 SDK/ABI/哈希门禁，不能继续称为原始工具链完全一致。

| 工具 | 历史固定值 |
|---|---|
| Build Tools | Visual Studio Build Tools 2022 `17.14.39`，installation version `17.14.37614.0` |
| 编译与链接 | MSVC v143 工具目录 `14.44.35207`；cl/link `19.44.35228.0`；host/target x64 |
| Windows SDK | `10.0.26100.0` |
| CMake 与 Ninja | Build Tools 自带 `3.31.6-msvc6` 与 `1.12.1` |
| Python | NuGet `python.3.13.15.nupkg`，x64 WindowsPE build distribution |
| Git | 历史为 `2.55.0.windows.4`；本机现为 `.3`，差异须记入环境记录 |
| PowerShell | 入口使用 `pwsh`；历史证据未固定其小版本，本机 7.6.6 可用于入口参数核对 |
| ABI | C17/C++20、MSVC x64、动态 CRT；Release/CI `/MD`，Debug `/MDd` |

在[微软固定版本发行表](https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-history)中选择 **17.14.39 的 Build Tools**；表中该版 build number 为 `17.14.37614.0`。不要使用会跟随更新的 evergreen 安装入口。安装 C++ x64/x86 工具、Windows 11 SDK 26100、CMake 工具，并安装英语资源。这些[官方组件 ID](https://learn.microsoft.com/en-us/visualstudio/install/workload-component-id-vs-build-tools?view=vs-2022)与历史记录一致：

```text
Microsoft.VisualStudio.Component.VC.Tools.x86.x64
Microsoft.VisualStudio.Component.Windows11SDK.26100
Microsoft.VisualStudio.Component.VC.CMake.Project
```

固定 `VSLANG=1033`，避免中文 `/showIncludes` 前缀影响 Ninja 依赖解析。通过入口的 x64 Build Tools 初始化方式记录 `cl`、`link`、`cmake`、`ninja` 的实际版本和路径；普通 PowerShell 的 PATH 未初始化时查不到 `cl`，不能据此判断工具缺失。安装完成并处理必要重启后再构建。

从[官方 NuGet Python 3.13.15 页面](https://www.nuget.org/packages/python/3.13.15)下载 build distribution，保存到 `C:\sr\downloads\python.3.13.15.nupkg`。固定源码中的 Qt 脚本默认 `PythonRoot=C:\sr\tools\python-3.13.15\tools`；把包解到对应根目录，核对 `tools\python.exe`，或显式传入已核对的 `-PythonRoot`。不要把系统 Python 的自动更新版混入 Qt 构建。

保存安装输入并核对历史 SHA-256：

| 文件 | 字节 | 历史 SHA-256 |
|---|---:|---|
| `vs_BuildTools.exe` | 4,473,896 | `2AEAC090A9CFB2C56474AA9A6C5817AD8CFB879539E0ED1AECEC33DE9FC2DC4F` |
| `python.3.13.15.nupkg` | 14,391,248 | `05357887DF50D3153EFC681BDF432C321D3E2F9CE5788F99F4515B27E8FDA0AC` |

下载入口可访问不等于已验证下载文件相同。若 SHA 不同，应核对官方固定版本、文件签名和实际安装清单并记录差异；不能直接复用旧输入清单。历史资料没有保留完整离线 Build Tools layout，所以安装器本身的哈希也不能证明其下载组件完全一致。

同时记录当前 Windows 版本、CPU、内存、空闲磁盘、GPU 和应用控制状态。Qt 双配置与 FFmpeg/OpenCV 冷构建需要较多空间和时间，资料没有可用的最低资源阈值或整链耗时保证。下文 `Parallel 10` 是历史 Qt 参数；资源不足时降低并发，并记录参数变化。

## R2 从源码重建 Qt SDK

当前 `D:\qt6112\build` 已有成功生成的 Ninja Multi-Config 配置，先处理 Debug 工具运行环境后继续增量构建。以下命令由用户在已初始化 MSVC x64 环境的 CMD 中执行；每次检查返回码为 0 后再进入下一步。`VSLANG=1033` 保持编译器输出语言稳定；CRT 路径是本轮已核对的本机目录。

```bat
set "VSLANG=1033"
set "PATH=D:\qt6112\build\qtbase\bin;%PATH%"
set "PATH=C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Redist\MSVC\14.44.35112\debug_nonredist\x64\Microsoft.VC143.DebugCRT;%PATH%"
cd /d D:\qt6112\build
D:\qt6112\build\qtbase\bin\Debug\rcc.exe --version
echo %ERRORLEVEL%
```

先确认 `rcc 6.11.2` 与返回码 0，再逐条执行并保存输出：

```bat
cmake --build . --config Release --parallel 4
echo %ERRORLEVEL%
cmake --build . --config Debug --parallel 4
echo %ERRORLEVEL%
cmake --install . --config Release
echo %ERRORLEVEL%
cmake --install . --config Debug
echo %ERRORLEVEL%
```

用户已有的 configure 命令选择 shared、Release+Debug、四个子模块、跳过五个可选子模块、关闭 Qt FFmpeg backend，并开启安装配置记录，参数与下方历史配置一致。保存 Qt 原始归档的哈希、当前 cache/config.summary、工具版本和实际编译/安装结果；主要 DLL 存在只证明这些产物已生成，完整阶段通过还要有双配置安装及消费端 smoke。

下面是使用历史 `C:\sr` 默认目录时的首次全流程入口。它与当前 D 盘增量构建属于不同执行布局；当前工作继续采用上面的人工命令，保留已有配置和失败记录。

从[Qt 官方固定归档](https://download.qt.io/official_releases/qt/6.11/6.11.2/single/qt-everywhere-src-6.11.2.tar.xz)取得文件后，先校验，再按 R0 核实的布局解包到 `C:\sr\s\qt6112`，保证该目录下直接存在 `configure.bat`。使用 shadow build，源码、构建、安装、smoke 和暂存根不能相互覆盖。

```powershell
$qtArchive = 'C:\sr\downloads\qt-everywhere-src-6.11.2.tar.xz'
$qtArchiveHash = '6DCFBCA271D76A6502741A2C0DC6FC98EF7DD0B7B4CFD0ABCEBB285A86A26F33'
if ((Get-Item -LiteralPath $qtArchive).Length -ne 1019661552) { throw 'Qt 源码归档大小不符。' }
if ((Get-FileHash -LiteralPath $qtArchive -Algorithm SHA256).Hash -ne $qtArchiveHash) { throw 'Qt 源码归档哈希不符。' }
Set-Location -LiteralPath 'D:\space-rhythm'
pwsh -File .\tooling\qt\Invoke-Qt6112Build.ps1 -Stage All -CleanBuild -Parallel 10
if ($LASTEXITCODE -ne 0) { throw 'Qt SDK 构建或验收失败，请保留日志。' }
```

历史配置为 Qt **6.11.2 EXACT、shared、Release+Debug、动态 CRT**，顶层模块仅 `qtbase,qtdeclarative,qtshadertools,qtmultimedia`；跳过 `qtimageformats,qtlanguageserver,qtsvg,qtquick3d,qtquicktimeline`，不构建 examples/tests，关闭 Qt FFmpeg backend，开启 `QT_INSTALL_CONFIG_INFO_FILES`，不启用 developer-build/static-runtime。完整等价参数见 A-009 第 4 节，应与脚本生成的参数、`config.summary`、CMake cache 相互核对。

两套 smoke 都须真实输出：

```text
SPACE_RHYTHM_QT_SMOKE qt=6.11.2 arch=x86_64 buildAbi=x86_64-little_endian-llp64
SPACE_RHYTHM_QML_SMOKE multimediaReady=true
SPACE_RHYTHM_CHECKPOINT event-loop-ok
```

保存源码、配置、编译/安装日志、双配置 PE/CRT 检查、windeployqt 暂存、SDK 二进制/PDB 哈希和 SBOM。历史有 497 项二进制、170 项 PDB，可用于对照，不仅凭数量宣布相同。

**消费端校验是此阶段的关键出口。** [T-013 记录](../evidence/T-013/verification-summary.md)固定了：

| SDK 文件 | 历史 SHA-256 |
|---|---|
| `bin/Qt6Core.dll` | `94E697C5C7B861E1F9072CB2FB251D3C807ECA053D7EE0F1B4A3BA08023AC1AC` |
| `bin/Qt6Cored.dll` | `647A6565A3F4B7DAC0410213471C0EFE2F24FE1BBBC513CC589570BEE6254E79` |
| `config.summary` | `4BCBDAA6DCBCB98BF2F44F700B77FB35D8EE2982996E1B2051C278C2355F49A3` |

新 SDK 即使版本和 ABI 相同，也可能因编译输入、时间或路径不同而产生不同哈希。先对照固定源码中的实际校验清单：若满足就继续；若不满足，停止并由构建负责人核对来源与双配置验收，形成可审计的新 SDK 输入基线和入口适配，或恢复确切旧 SDK。不能删除哈希检查、替换旧证据或只把新哈希写进旧清单；发生基线变更时 R4～R7 都绑定新的精确版本。

## R3 固定 vcpkg 并冷构建依赖

历史固定输入为 vcpkg tag `2026.07.29`，baseline `9e593bb18ea69cc5095e012465dcd675a822ed0d`，工具版本 `2026-07-27`，triplet `x64-windows-space-rhythm`。先在全新工具目录取得并 bootstrap 固定版本：

```powershell
$vcpkgRoot = 'C:\sr\tools\vcpkg-2026.07.29'
$vcpkgRevision = '9e593bb18ea69cc5095e012465dcd675a822ed0d'
if (Test-Path -LiteralPath $vcpkgRoot) { throw 'vcpkg 目标目录已存在，请先核对。' }
git clone --branch 2026.07.29 'https://github.com/microsoft/vcpkg.git' $vcpkgRoot
if ($LASTEXITCODE -ne 0) { throw 'vcpkg clone 失败。' }
$actualVcpkgRevision = git -C $vcpkgRoot rev-parse HEAD
if ($LASTEXITCODE -ne 0 -or $actualVcpkgRevision.Trim() -ne $vcpkgRevision) { throw 'vcpkg baseline 不符。' }
Set-Location -LiteralPath $vcpkgRoot
.\bootstrap-vcpkg.bat
if ($LASTEXITCODE -ne 0) { throw 'vcpkg bootstrap 失败。' }
$env:VCPKG_ROOT = $vcpkgRoot
$env:VCPKG_BINARY_SOURCES = 'clear'
Set-Location -LiteralPath 'D:\space-rhythm'
```

clone、bootstrap 和 `VCPKG_ROOT` 的用法见[微软 vcpkg 文档](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started-vscode)；按[官方缓存配置规则](https://learn.microsoft.com/en-us/vcpkg/reference/binarycaching)设置 `VCPKG_BINARY_SOURCES=clear`，本轮关闭二进制缓存复用，还须确认产品入口没有通过环境或后续命令行重新添加缓存源。固定源码的 headless 入口内部强制传入 `UseExistingDependencies=true`，所以首次依赖安装必须由独立构建入口的 Configure 完成，不能交给 R4 的原命令。

完整 MVP 应包含 GoogleTest `1.17.0#3`、FFmpeg `8.1.2#3`、OpenCV `4.12.0#7`、KissFFT `131.2.0`。A-013 的“默认仅 GoogleTest”及 7 项测试是早期骨架记录，不能用作完整 MVP 的依赖和验收目标。核对当前 manifest/preset 已启用媒体、视频分析和音频分析需要的 feature；Qt 不进入 vcpkg，FFmpeg 不启用 GPL/nonfree，OpenCV 不引入 DNN、Qt 或其 FFmpeg 集成。

这次首次 configure 应从产品新 `out/` 中的空依赖安装树开始，不传 `-UseExistingDependencies`，记录依赖下载、端口构建、版本和 feature 清单。历史后续验证复用过既有安装树，因此冷构建本身是本轮必须补出的证据；辅助程序被系统策略阻断时不能用历史安装树把冷构建改写为通过。

在 R1/R2 满足后，以下独立 configure 入口负责首次冷安装。参数已由固定源码静态确认，实际 configure 尚未执行：

```powershell
Set-Location -LiteralPath 'D:\space-rhythm'
pwsh -File .\tooling\windows\Invoke-ProjectBuild.ps1 -Preset windows-msvc-x64-debug -Stage Configure -Clean -Parallel 4 -EvidenceRoot ./out/evidence/reproduction-dependencies
if ($LASTEXITCODE -ne 0) { throw '首次 configure 或冷依赖构建失败。' }
```

preset 的依赖安装树为 `out/vcpkg_installed`，当前已启用 `media;audio-analysis;video-analysis`。保存冷构建日志和安装清单后，R4 可复用本轮新建且已验证的安装树；这与复用历史机器产物不同。不要把 R4 的“未显式传入复用开关”误解为没有内部复用。

## R4 执行三套工程回归

R3 的冷 configure 通过后，统一 headless 入口复用本轮依赖并完成准备、configure/build/test，无需先跑另一遍完整测试。以下命令来自 [T-041 执行摘要](../evidence/T-041/verification-summary.md)；参数在固定源码中存在，但 T-041 旧路径审计必须先适配独立仓库并验证，否则不作为可直接执行的通过路线。

```powershell
Set-Location -LiteralPath 'D:\space-rhythm'
pwsh -File .\tooling\windows\Invoke-HeadlessTests.ps1 -Task T-041 -Preset windows-msvc-x64-debug -Clean -Parallel 4
if ($LASTEXITCODE -ne 0) { throw 'Debug 回归失败，请保留本轮证据。' }
pwsh -File .\tooling\windows\Invoke-HeadlessTests.ps1 -Task T-041 -Preset ci-windows-msvc-x64 -Clean -Parallel 4
if ($LASTEXITCODE -ne 0) { throw 'CI 回归失败，请保留本轮证据。' }
pwsh -File .\tooling\windows\Invoke-HeadlessTests.ps1 -Task T-041 -Preset windows-msvc-x64-release -Clean -Parallel 4
if ($LASTEXITCODE -ne 0) { throw 'Release 回归失败，请保留本轮证据。' }
```

这里 `T-041` 是既有脚本的执行批次选择，输出在全新产品目录中；它不会重新打开 OPC 的历史任务。不要假设任意新 Task 字符串均受脚本支持。三个 preset 分别是 Debug、RelWithDebInfo、Release。

干净源码缺少被忽略的开发音色 PCM 时，入口必须在构建前调用既有确定性生成器；禁止复制旧 `out/` 解决。保持 seed `0x5350414345524859`、UTC/稳定 locale、headless QPA `offscreen`、RHI `software`，每轮 TEMP/TMP 指向自己的证据 `work/`。核对 13 个 media、10 个 video、10 个 audio 合成/固定字节样例和 generated 清单哈希；golden/oracle 不因失败自动重写。

每套验收同时满足：

- CTest 发现 166 项并实际执行，JUnit 为 **166 passed、0 failed、0 skipped**；仅退出码 0、零项发现、标签子集或早期 7/63 项结果都不够。
- Qt/QML、真实 UI/Worker、媒体、音频、视频、存储、取消/崩溃恢复、损坏输入、磁盘/编码失败和并发输出场景有执行证据。
- configure 前、测试后源码均干净；CMake home 是 `D:\space-rhythm`，build、依赖安装、fixture、日志和临时文件都在本产品 `out/` 下。Qt SDK/vcpkg 工具根作为明确外部输入单独记录。
- `environment.json`、`ctest-discovery.json`、`ctest-labels.log`、`ctest.log`、`ctest-junit.xml`、Qt 文本报告、`result.json`、路径审计、输入与证据文件哈希齐全并可复算。

历史 Debug 取消后重连曾出现 165/166 的一次失败，后续未改 oracle 的独立运行通过；本轮若再出现，保留第一次失败及重跑，不能只报最后一次结果或宣称稳定性问题消失。工程性能仅记录测量值，既有资料没有已批准的正式性能阈值。

构建入口的历史独立诊断命令是 `pwsh -File .\tooling\windows\Invoke-ProjectBuild.ps1 -Preset windows-msvc-x64-debug -Stage All -Clean`，另两套可替换 preset；它用于定位统一入口中的构建/部署问题，不需要无故重复三套完整验证，也不能用它的局部成功替代 R4。

## R5 连续两次组包

R4 全部通过、SDK 消费校验通过且跟踪源码干净后，从产品根执行同版本、同 OutputRoot 的两次组包，EvidenceRoot 各自独立：

```powershell
Set-Location -LiteralPath 'D:\space-rhythm'
pwsh -File .\tooling\windows\Invoke-UnsignedRelease.ps1 -Version 0.1.0-dev-t042 -OutputRoot ./out/release/T-042/unsigned -EvidenceRoot ./out/evidence/T-042/packaging-first
if ($LASTEXITCODE -ne 0) { throw '第一轮组包失败。' }
$releaseZip = 'D:\space-rhythm\out\release\T-042\unsigned\space-rhythm-0.1.0-dev-t042-unsigned.zip'
$firstZipHash = (Get-FileHash -LiteralPath $releaseZip -Algorithm SHA256).Hash
$firstZipBytes = (Get-Item -LiteralPath $releaseZip).Length
$firstSummaryHash = (Get-FileHash -LiteralPath './out/evidence/T-042/packaging-first/unsigned-package-summary.json' -Algorithm SHA256).Hash
[pscustomobject]@{ sha256=$firstZipHash; bytes=$firstZipBytes } | ConvertTo-Json | Set-Content -LiteralPath './out/evidence/T-042/packaging-first/reproduction-zip.json' -Encoding utf8
pwsh -File .\tooling\windows\Invoke-UnsignedRelease.ps1 -Version 0.1.0-dev-t042 -OutputRoot ./out/release/T-042/unsigned -EvidenceRoot ./out/evidence/T-042/packaging-second
if ($LASTEXITCODE -ne 0) { throw '第二轮组包失败。' }
$secondZipHash = (Get-FileHash -LiteralPath $releaseZip -Algorithm SHA256).Hash
if ($secondZipHash -ne $firstZipHash -or (Get-Item -LiteralPath $releaseZip).Length -ne $firstZipBytes) { throw '两轮归档不一致。' }
$secondSummaryHash = (Get-FileHash -LiteralPath './out/evidence/T-042/packaging-second/unsigned-package-summary.json' -Algorithm SHA256).Hash
if ($secondSummaryHash -ne $firstSummaryHash) { throw '两轮确定性包摘要不一致。' }
```

组包前核对脚本不会清理另一轮 EvidenceRoot；第一轮归档被第二轮覆盖前保留其哈希与确定性包摘要、输入清单和文件清单。两次生成的 `unsigned-package-summary.json` 也须逐字节一致。历史命令带 `-AllowDirtySource` 是为了排除当时 OPC 根目录的无关未跟踪项；本轮全新独立仓库不默认使用这个开关。

包须包含 App/Worker、Release Qt/QML/插件及实际依赖闭包、SBOM、许可证/notices、build-inputs 与 payload/runtime/bundle 哈希清单；不得混入 Debug CRT、测试程序或构建工具。类型继续为 `unsigned-engineering`、`personal-unsigned`、`candidateEligible=false`。历史的 VC Runtime 分发方式没有形成跨主机结论，本机开发环境中的可运行性也不能替代干净系统验证。

T-042 历史 ZIP 为 44,740,452 字节、SHA-256 `52E0BED1C7342995591D5F33335EF059BB6204BDCA4386E98F2A1A5E133C56B4`，可作对照。它绑定旧 OPC 提交、目录和当时输入，不能要求本轮独立仓库或新 SDK 包必然相同；本轮确定性验收比较本轮两次相同输入的归档。

## R6 验证安装和正常使用链

先只读记录当前 SAC/WDAC 条件和运行策略日志。若策略阻止未签名程序，结果为 blocked，并保留事件和受阻文件哈希；不自动修改安全策略，也不传 `-AllowWdacFallback` 获得通过。历史 D-013/T-042 的 SAC-off 条件必须在本轮重新确认。

使用已有交付测试入口，在新的、明确用于测试的 TestRoot 内执行安装/卸载事务。先读脚本确认安装根、状态根、用户数据根彼此不重叠且都为本轮测试用途，避免使用真实个人素材或现有安装目录。

```powershell
Set-Location -LiteralPath 'D:\space-rhythm'
pwsh -File .\tests\release\Test-PersonalDelivery.ps1 `
  -TaskId T-042 `
  -BundleRoot ./out/release/T-042/unsigned/space-rhythm-0.1.0-dev-t042-unsigned `
  -ZipPath ./out/release/T-042/unsigned/space-rhythm-0.1.0-dev-t042-unsigned.zip `
  -ReleaseBuildRoot ./out/build/windows-msvc-x64-release `
  -TestRoot ./out/tests/T-042-personal-delivery-final `
  -EvidenceRoot ./out/evidence/T-042/final
if ($LASTEXITCODE -ne 0) { throw '个人交付验证失败，请保留证据。' }
```

验收链为：bundle/payload 校验 → install → 无参数、非 offscreen 的正常 GUI 首启 → 已安装 App/Worker smoke → 核心工作流 → 拒绝含未登记文件的 repair → 正常 repair → rollback → installed validate 与回滚后 smoke → uninstall → 根外用户数据保留。

核心工作流覆盖合成素材导入、分析、编辑/锁定/撤销、开发音色预览、保存重开和安全 `testOnly` 导出，再探测/解码输出。GUI 首启验证窗口保持存活只证明启动，不能直接推出实际产品效果和长时间稳定性；个人试用观察单独记录反馈。

最终结论绑定本轮包哈希、源码、主机和实际策略状态。仅在所有步骤实际通过时写 `pass(personal-unsigned,current-host,actual-policy-state)`，不沿用历史 PASS 文本。当前路线不扩展到其他 Windows、第三方分发、SAC/WDAC 兼容或生产发布。

## R7 汇总证据与问题处理

原始产品日志留在产品 `out/` 或 Qt 工具证据目录，不复制进 OPC 冒充历史运行。OPC 新验证摘要引用产品仓库 URL、完整 commit、实际工具输入、证据路径和 SHA-256；本轮索引单独保存，不覆盖 T-012/T-041/T-042 的历史摘要和机器索引。

汇总至少包含：当前环境、源码和 dirty 状态、安装输入与 SDK 来源、依赖 baseline/版本/feature、每轮命令和退出码、样例哈希、三套发现/JUnit/路径审计、两次包摘要与 ZIP 哈希、交付事务与 GUI/工作流结果，以及所有失败/重试和未评估项。最后再检查源码状态，防止生成物写入受控源码。

| 现象或缺口 | 停在哪一步 | 解决后继续的依据 |
|---|---|---|
| 仓库不可读，入口参数或独立仓库路径检查不匹配 | R0 | 取得精确源码；工程负责人验证入口及根目录/源差异检查；如修订，记录新提交 |
| 工具版本不符或固定安装组件不能取得 | R1 | 补齐固定输入；若调整，明确新工具元组和后续 SDK/ABI 复验范围 |
| SDK smoke 通过但历史 DLL/config 哈希不同 | R2 | 构建负责人完成来源、双配置和消费端基线验收；保留旧清单并登记新基线 |
| vcpkg 下载/辅助程序受阻或首次安装失败 | R3 | 记录端口与策略日志，解决冷构建问题，不用旧安装树替代 |
| 测试不足 166 项、skip、oracle 或路径审计失败 | R4 | 定位准备/实现/环境问题，保留失败；按职责修订后重新绑定受测版本 |
| 两次包不一致或闭包/SBOM/来源校验失败 | R5 | 发布负责人定位输入、路径、时间/归档因素，修订后再次双构建 |
| 当前安全策略阻断、事务或正常 GUI/工作流失败 | R6 | 保留受阻记录或缺陷；如需环境决定，由用户另行明确，不自动放宽门禁 |

上述专业处理方向是后续执行安排的依据，尚未向其他成员指派或发送任务。当前可交付的是完整分阶段路线；**R0 的产品脚本核对、R2 的新 SDK 消费基线、R3 的冷依赖构建证据是确保整链可执行的三个关键前置**。这些通过后，按 R4→R5→R6→R7 顺序完成最终复现，不需要重做已经结束的研发任务历史。
