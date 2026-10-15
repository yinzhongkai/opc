# 用户手动完整复现过程记录

- 任务：T-045；当前状态 `in_progress`。
- 起始记录日期：2026-10-14；最近更新：2026-10-19。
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
| R2 Qt SDK | 2026-10-19 用户报告已完成编译和安装；安装目录四个主要模块的八个双配置 DLL 均存在且版本为 6.11.2，配置文件与安装清单已生成 | 用户执行双配置消费 smoke；补齐来源证据并核对新 SDK 消费基线 |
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

2026-10-14 的历史文件快照为：构建目录 `qtbase\bin` 的 `Qt6Core.dll`、`Qt6Cored.dll`、`Qt6Qml.dll`、`Qt6Quick.dll`、`Qt6Multimedia.dll` 已存在；`Qt6Qmld.dll`、`Qt6Quickd.dll`、`Qt6Multimediad.dll` 尚缺，安装目录关键文件尚缺。2026-10-19 已确认双配置主要库落入安装目录，最新事实见下方安装完成记录；R2 后续消费 smoke 和来源/哈希验收仍待完成。

## 下载来源与本机路径

2026-10-15 根据用户要求核对并补齐。下列固定下载链接用于重新取得指定版本；用户本次实际使用的原始下载 URL、文件保存位置和文件哈希尚未取得，不能把这些链接直接作为本次下载的来源证明。

| 输入 | 官方固定下载链接 | 用途与核对依据 |
|---|---|---|
| Visual Studio Build Tools 2022 17.14.41 | [vs_BuildTools.exe（17.14.41）](https://download.visualstudio.microsoft.com/download/pr/bc92e2cb-33de-4a0c-995d-efa817f16b16/37bb0fb429d163ecebd272a865d11a37b906d152bef960da2ddb29c2e2fd6eeb/vs_BuildTools.exe) | 对应当前已记录安装版本；微软发行表的 build number 为 `17.14.37710.0` |
| Visual Studio Build Tools 2022 17.14.39 | [vs_BuildTools.exe（17.14.39）](https://download.visualstudio.microsoft.com/download/pr/fa619120-9c0e-47e6-bfe0-3ee96fb671b2/236367b68ba9a51708263ab10a1c85546cc4a8eca78b365168811d19c4fb2f29/vs_BuildTools.exe) | A-039 的历史工具链对照；build number 为 `17.14.37614.0`，不是本轮已安装版本 |
| Qt 6.11.2 源码 | [qt-everywhere-src-6.11.2.tar.xz](https://download.qt.io/official_releases/qt/6.11/6.11.2/single/qt-everywhere-src-6.11.2.tar.xz) | A-039 已保存的固定源码归档入口；本轮实际归档文件仍待定位和核验 |

Build Tools 两个固定链接于本次从[微软官方发行历史表](https://learn.microsoft.com/en-us/visualstudio/releases/2022/release-history)对应版本的 Build Tools 列取得。这里只读取官方链接，没有下载或执行安装器，也未核验这两个安装器的实际文件哈希。两个版本的文件名均为 `vs_BuildTools.exe`，本地归档时需区分版本。固定引导安装器不等于完整离线组件包；历史资料没有保存完整 Build Tools layout。

| 本机位置 | 已记录的路径或状态 |
|---|---|
| Build Tools 安装目录 | `C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools` |
| Build Tools 原始安装器保存位置 | 待用户确认完整文件路径；安装目录不能作为安装器保存位置 |
| Qt 原始源码压缩包保存位置 | 待用户确认完整文件路径；A-039 的 `C:\sr\downloads\qt-everywhere-src-6.11.2.tar.xz` 是历史建议路径，尚未确认本轮使用 |
| Qt 解压后的源码目录 | `D:\qt6112`，其中 `configure.bat` 已存在 |
| Qt 构建目录 | `D:\qt6112\build` |
| Qt 安装输出目录 | `D:\qt6112\output`；2026-10-19 已确认双配置主要库、CMake 配置及安装配置摘要存在 |

本次仅在常见下载位置进行只读查找：`C:\sr\downloads` 与 `D:\Downloads` 不存在；`C:\Users\YinZh\Downloads` 下未找到匹配 `*vs*BuildTools*.exe`、`*qt-everywhere*`、`*qt-opensource*` 或 `*qt-unified*` 的文件。未进行全盘查找，因此不能据此断言原始文件已删除。

Qt 归档的历史预期大小为 `1,019,661,552` 字节，SHA-256 为 `6DCFBCA271D76A6502741A2C0DC6FC98EF7DD0B7B4CFD0ABCEBB285A86A26F33`，沿用 A-039 的固定输入；尚未与用户本轮实际压缩包比较。取得两份原始文件路径后，再记录文件大小、SHA-256 和 Build Tools 安装器签名，补齐本轮来源证据。

## Qt 源码手动配置、编译与安装命令

2026-10-15 将会话中的实际 D 盘配置命令、双配置编译/安装命令及已给出的环境修正集中留档。以下由用户在 **CMD** 中逐条执行，每个关键步骤后立即查看 `echo %ERRORLEVEL%`，返回 0 才继续；这些命令的保存不代表本轮已全部执行通过。

### 1. 初始化 MSVC x64 环境

新开 CMD 后执行；若已从 “x64 Native Tools Command Prompt for VS 2022” 进入且确认编译器环境有效，可沿用该终端。初始化脚本路径和下方 Debug CRT 目录在 2026-10-15 只读检查时均存在。

```bat
set "VSLANG=1033"
call "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvarsall.bat" x64
echo %ERRORLEVEL%
where cl
where cmake
where ninja
where python
```

保存工具实际路径和版本，核对上方“当前输入与只读核对”中的本轮值；新终端的默认 SDK 选择可能与已有 cache 不同，需要核对，不能仅凭初始化成功认定工具链一致。

### 2. 首次配置（当前已有有效配置时跳过）

以下保留用户实际使用的 configure 参数。首次配置须在空构建目录进行；当前 `D:\qt6112\build` 已为 Ninja Multi-Config，继续现有构建时直接进入第 3 步。若重建或调整生成器，另选经核对的空构建目录并同步后续命令路径，不在当前目录直接清除已有构建和失败证据。

```bat
if not exist D:\qt6112\build mkdir D:\qt6112\build
cd /d D:\qt6112\build
call D:\qt6112\configure.bat ^
  -prefix D:\qt6112\output ^
  -opensource ^
  -confirm-license ^
  -shared ^
  -debug-and-release ^
  -submodules qtbase,qtdeclarative,qtshadertools,qtmultimedia ^
  -skip qtimageformats,qtlanguageserver,qtsvg,qtquick3d,qtquicktimeline ^
  -nomake examples ^
  -nomake tests ^
  -no-feature-ffmpeg ^
  -- -DQT_INSTALL_CONFIG_INFO_FILES=ON
echo %ERRORLEVEL%
```

`-prefix` 与路径之间用空格。续行符 `^` 后不留空格；上面是 CMD 写法。保存配置完整输出、`CMakeCache.txt` 及生成的配置摘要，核对 `Ninja Multi-Config`、Release/Debug、安装前缀及实际工具路径。

### 3. 补齐构建工具的 DLL 搜索路径

每次新开用于继续构建的 CMD，都在第 1 步后设置：

```bat
set "PATH=D:\qt6112\build\qtbase\bin;%PATH%"
set "PATH=C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Redist\MSVC\14.44.35112\debug_nonredist\x64\Microsoft.VC143.DebugCRT;%PATH%"
cd /d D:\qt6112\build
```

针对当前已经生成 Debug rcc、此前在该工具启动时失败的构建，先执行：

```bat
D:\qt6112\build\qtbase\bin\Debug\rcc.exe --version
echo %ERRORLEVEL%
```

预期输出 `rcc 6.11.2`，返回 0 后继续。全新构建尚未生成 rcc 时，不把此诊断命令当作首次构建的前置要求；已有 rcc 启动失败则先保留错误并处理。

### 4. 编译与安装 Release、Debug

在 `D:\qt6112\build` 中逐条执行。并发数沿用用户选择的 4；任一步非 0 就停止，保留该步的完整输出与返回码。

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

安装前缀来自第 2 步，为 `D:\qt6112\output`。四步全部通过后，再按 [A-039 R2](../../artifacts/A-039-clean-machine-reproduction-route.md) 核对双配置 SDK、Core/QML/Quick/Multimedia smoke、PE/CRT 和消费端哈希门禁，并保存本轮日志。2026-10-19 用户报告编译和安装已完成，助手已核对安装目录主要文件；完整命令日志及消费 smoke 结果尚待补齐，R2 保持进行中。

## 会话已有错误与处理

以下问题来自用户此前粘贴的命令和日志；日志没有统一运行时间与 run ID，保留发生顺序，后续新增结果按实际日期和原始输出补齐。

| 问题 | 原因与处理 | 已确认范围 |
|---|---|---|
| `Unknown command line option '-prefix=...'` | Qt configure 需要 `-prefix 路径`，改用空格分隔 | 后续用户命令已使用正确语法 |
| Ninja 与 Ninja Multi-Config 冲突 | 原构建目录缓存单配置生成器，`-debug-and-release` 改用多配置 | 当前 cache 已为 Ninja Multi-Config；具体清理操作未记录 |
| `LNK1181: kernel32.lib`，`CMAKE_MT-NOTFOUND` | SDK 输入缺失或未进入开发环境；用户随后调整安装组件并继续配置 | 当前 cache 已记录 SDK 22621 的 rc/mt，主要 Release DLL 已生成；版本差异仍待核对 |
| Debug `rcc.exe` 静默失败 | 工具在 `qtbase\bin\Debug`，依赖 `Qt6Cored.dll` 在上级 `qtbase\bin`；补入当前 CMD 的 PATH | 助手此前仅作版本诊断，补齐 Qt bin 后 `rcc --version` 为 6.11.2、退出 0；用户完整 Debug 构建通过结果尚未取得 |

本轮继续使用 A-039 的人工 R2 命令。用户先确认 `rcc --version` 退出 0，再逐条执行 Release/Debug 构建和安装，每次失败都保留首个错误与完整输出，再分析和继续；新开 CMD 时重新初始化 x64 环境及 DLL 搜索路径。

## 2026-10-18：Debug rcc 再次失败与版本诊断

用户提供的本次命令及失败片段如下；未提供该次启动环境的 PATH、进程返回码或完整构建日志。

```text
D:\qt6112\build>cmake --build . --config Debug --parallel 4
[497/5693] Running rcc for resource jsRootMetaTypes
FAILED: qtdeclarative/src/qmltyperegistrar/.qt/rcc/qrc_jsRootMetaTypes.cpp D:/qt6112/build/qtdeclarative/src/qmltyperegistrar/.qt/rcc/qrc_jsRootMetaTypes.cpp
C:\Windows\system32\cmd.exe /C "cd /D D:\qt6112\build\qtdeclarative\src\qmltyperegistrar && D:\qt6112\build\qtbase\bin\Debug\rcc.exe --output D:/qt6112/build/qtdeclarative/src/qmltyperegistrar/.qt/rcc/qrc_jsRootMetaTypes.cpp --name jsRootMetaTypes D:/qt6112/build/qtdeclarative/src/qmltyperegistrar/.qt/rcc/jsRootMetaTypes.qrc --no-zstd"
[500/5693] Automatic MOC for target Network
ninja: build stopped: subcommand failed.
```

助手仅执行只读检查和 `rcc --version` 诊断，没有启动资源生成、Qt 编译或安装。检查时 rcc、`qtbase\bin\Qt6Cored.dll`、输入 qrc 及其引用的 `D:\qt6112\qtdeclarative\src\qmltyperegistrar\jsroot_metatypes.json` 均存在；`dumpbin /DEPENDENTS` 显示 rcc 依赖 `Qt6Cored.dll`、`MSVCP140D.dll`、`VCRUNTIME140D.dll`、`ucrtbased.dll` 和 `KERNEL32.dll`。cache 仍为 Ninja Multi-Config、安装到 `D:/qt6112/output`，rc/mt 指向 SDK 22621。

| 助手版本诊断环境 | 返回码 | 输出 |
|---|---|---|
| 沿用助手进程原有 PATH | `3221225781` / `0xC0000135` | stdout/stderr 均为空 |
| 仅在该子进程 PATH 前加入 `D:\qt6112\build\qtbase\bin` | `0` | `rcc 6.11.2` |
| 加入 Qt bin 及本机 `Microsoft.VC143.DebugCRT` 目录 | `0` | `rcc 6.11.2` |

[微软 NTSTATUS 定义](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55)将 `0xC0000135` 定义为 `STATUS_DLL_NOT_FOUND`。本机版本探测再次复现 DLL 搜索路径缺失，补齐 Qt bin 后可启动；据此，本次构建失败优先按同一原因处理。用户当前 CMD 的环境尚未读取，本次资源生成完整命令也未重跑，不能把版本探测成功写成用户本次构建已恢复。

下一步由用户在执行构建的同一个已初始化 MSVC x64 的 CMD 中运行第 3 节的 PATH 和 rcc 诊断命令。确认版本输出及返回 0 后，继续 `cmake --build . --config Debug --parallel 4`；PATH 设置只对该终端及其子进程生效，新终端需重新设置。若仍失败，保留 `rcc --version`、紧随其后的 `echo %ERRORLEVEL%` 及构建首个错误输出。阶段 R2 继续进行。

### rcc 的用途与 DLL 搜索路径排障经验

`rcc` 是 Qt 的资源编译器（Resource Compiler）。它读取 `.qrc` 资源清单，将清单中的资源数据生成到 C++ 源码，再由后续编译步骤编入程序或库，详见 [Qt 6.11 官方 rcc 说明](https://doc.qt.io/qt-6.11/rcc.html)。本次任务中，`jsRootMetaTypes.qrc` 列出了 `jsroot_metatypes.json`，rcc 将其转换为 `qrc_jsRootMetaTypes.cpp`，供 Qt QML 模块后续编译使用。

本次 rcc 位于 `D:\qt6112\build\qtbase\bin\Debug`，其依赖的 `Qt6Cored.dll` 位于上一级 `D:\qt6112\build\qtbase\bin`。DLL 文件已经存在，运行工具的进程仍可能因搜索路径缺失而无法启动；上述版本探测确认，在子进程 PATH 中加入 Qt bin 后可正常启动。

遇到 `Running rcc` 随后失败、没有具体资源错误信息的情况，先单独检查 rcc 能否启动及其返回码，再检查资源清单和文件。针对本次路径，在执行构建的同一个 CMD 中先运行：

```bat
set "PATH=D:\qt6112\build\qtbase\bin;%PATH%"
D:\qt6112\build\qtbase\bin\Debug\rcc.exe --version
echo %ERRORLEVEL%
```

确认输出 `rcc 6.11.2` 且返回 0 后，在该窗口进入 `D:\qt6112\build`，继续 `cmake --build . --config Debug --parallel 4`。如果仍有 Debug CRT 依赖缺失，再按“补齐构建工具的 DLL 搜索路径”一节加入已核对的 Debug CRT 目录。新开 CMD 时重新初始化 MSVC x64 并设置 PATH；这次 `set` 不会永久修改系统环境变量。

版本探测成功只说明工具可以启动。是否修复本次资源生成失败，以用户随后构建的实际结果为准；如果版本探测成功而资源生成仍失败，再保留完整 rcc 错误并核对 `.qrc` 引用文件、访问权限和参数。

## 2026-10-19：用户报告 Qt 编译和安装完成

用户明确报告“我已经完成编译并安装了”。助手只读检查安装产物、cache、PE 信息和文件哈希，没有代执行编译、安装或消费 smoke。用户未提供四条编译/安装命令的末尾输出和返回码；本次按用户报告及文件核对登记，不要求重跑整套 Qt 构建。

安装根为 `D:\qt6112\output`，以下八个文件均存在，文件版本均为 `6.11.2.0`：

| 模块 | Release | Debug |
|---|---|---|
| Core | `bin\Qt6Core.dll`，10,354,688 字节 | `bin\Qt6Cored.dll`，23,239,168 字节 |
| QML | `bin\Qt6Qml.dll`，5,327,360 字节 | `bin\Qt6Qmld.dll`，18,701,312 字节 |
| Quick | `bin\Qt6Quick.dll`，6,574,080 字节 | `bin\Qt6Quickd.dll`，19,438,592 字节 |
| Multimedia | `bin\Qt6Multimedia.dll`，1,288,192 字节 | `bin\Qt6Multimediad.dll`，4,988,416 字节 |

同时已确认 `lib\cmake\Qt6\Qt6Config.cmake`、Core 双配置导入库、`bin\qtpaths.exe`、`bin\windeployqt.exe`、offscreen 双配置平台插件及 `config.summary` 存在。构建目录的 `install_manifest.txt` 大小为 715,006 字节，文件修改时间读数为 `2026-10-19 03:00:30`；该读数不是本轮命令退出码或用户报告的精确完成时间。

cache 仍记录 Ninja Multi-Config、Release/Debug、四个指定子模块、shared、`FEATURE_ffmpeg=OFF`、SDK 22621、CMake 3.29.1 和 Python 3.12 路径。安装摘要报告 `win32-msvc (x86_64)`、MSVC `19.44.35229.0`、debug and release、shared。Core 双配置 PE 均为 `8664 machine (x64)` / `PE32+`；Release 依赖 MSVC 动态 CRT，Debug 依赖 Debug CRT 和 `ucrtbased.dll`。这些静态事实不代替启动与 QML/Multimedia 运行结果。

本轮安装文件 SHA-256 为：

| 文件 | 2026-10-19 实际 SHA-256 |
|---|---|
| `bin\Qt6Core.dll` | `D51DAA0D95C04133768358EFF19D0938EFE107F22CED909407BD05C69A6B04E5` |
| `bin\Qt6Cored.dll` | `2C9B483A331266AC2A7178BEA017D003EE2853963A183637C83F1643F8B00B25` |
| `config.summary` | `F53CBBE60D0EFB4262C0A786DA0787DA9FBB9D82483EA633CC435FC45C41B8B6` |

三项均与 T-013 历史消费清单不同，固定产品源码的 `Invoke-ProjectBuild.ps1` 仍硬编码历史三项哈希。因此下一步先做本轮 SDK 消费验证并补齐来源证据，再按授权和职责建立新输入基线及入口适配；不能直接把本轮值覆盖进旧证据或取消检查。

产品仓库已重新核对：remote 为 `git@github.com:yinzhongkai/space-rhythm.git`，HEAD 精确为 `58144c029091d8390e6e9616233c522c7423ec0e`，工作树 clean。助手沙箱读取该仓库时使用命令级 `safe.directory`，没有修改用户全局 Git 配置。

### 下一步由用户手动执行双配置 Qt 消费 smoke

沿用固定产品源码中 `tooling\qt\smoke` 的 CMake/QML/C++ 测试，不新增测试实现。历史 `Invoke-Qt6112Build.ps1 -Stage Smoke` 在进入阶段前仍要求已校验的源码归档、历史 Python 和 SDK 26100，且会清理固定的 C 盘 smoke 目录；本轮先手动执行其消费测试步骤，生成物全部放在产品仓库 `out\t-045`。这项运行验证与上述来源、输入基线核对分别记录。

以下路径在本次只读检查时尚不存在：`D:\space-rhythm\out\t-045\qt-smoke-build`、`D:\space-rhythm\out\t-045\qt-smoke-stage`。如果实际执行时已有内容，先核对，不直接删除。新开一个用于本次验证的 CMD，逐条执行；每次 `echo %ERRORLEVEL%` 非 0 都先停止并保存输出。

```bat
set "VSLANG=1033"
call "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvarsall.bat" x64 10.0.22621.0
echo %ERRORLEVEL%
set "PATH=D:\qt6112\output\bin;C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Redist\MSVC\14.44.35112\debug_nonredist\x64\Microsoft.VC143.DebugCRT;%PATH%"
D:\qt6112\output\bin\qtpaths.exe --qt-version
echo %ERRORLEVEL%
cmake -S D:\space-rhythm\tooling\qt\smoke -B D:\space-rhythm\out\t-045\qt-smoke-build -G "Ninja Multi-Config" -DCMAKE_PREFIX_PATH=D:/qt6112/output -DCMAKE_INSTALL_PREFIX=D:/space-rhythm/out/t-045/qt-smoke-stage
echo %ERRORLEVEL%
```

`qtpaths` 预期输出 `6.11.2`。初始化显式选择与本轮 Qt cache 一致的 SDK 22621；本机 `vcvarsall.bat` 的帮助及参数传递已只读核对支持该 SDK 版本参数。配置成功后，先编译、暂存并部署 Release：

```bat
cmake --build D:\space-rhythm\out\t-045\qt-smoke-build --config Release --parallel 4
echo %ERRORLEVEL%
cmake --install D:\space-rhythm\out\t-045\qt-smoke-build --config Release --prefix D:\space-rhythm\out\t-045\qt-smoke-stage\Release
echo %ERRORLEVEL%
D:\qt6112\output\bin\windeployqt.exe --release --compiler-runtime --include-plugins qoffscreen --qmldir D:\space-rhythm\tooling\qt\smoke --dir D:\space-rhythm\out\t-045\qt-smoke-stage\Release\bin D:\space-rhythm\out\t-045\qt-smoke-stage\Release\bin\space_rhythm_qt_smoke.exe
echo %ERRORLEVEL%
```

再编译、暂存并部署 Debug：

```bat
cmake --build D:\space-rhythm\out\t-045\qt-smoke-build --config Debug --parallel 4
echo %ERRORLEVEL%
cmake --install D:\space-rhythm\out\t-045\qt-smoke-build --config Debug --prefix D:\space-rhythm\out\t-045\qt-smoke-stage\Debug
echo %ERRORLEVEL%
D:\qt6112\output\bin\windeployqt.exe --debug --compiler-runtime --include-plugins qoffscreen --qmldir D:\space-rhythm\tooling\qt\smoke --dir D:\space-rhythm\out\t-045\qt-smoke-stage\Debug\bin D:\space-rhythm\out\t-045\qt-smoke-stage\Debug\bin\space_rhythm_qt_smoke.exe
echo %ERRORLEVEL%
```

检查两个消费程序的架构及 CRT 依赖，再运行：

```bat
dumpbin /headers D:\space-rhythm\out\t-045\qt-smoke-stage\Release\bin\space_rhythm_qt_smoke.exe
echo %ERRORLEVEL%
dumpbin /dependents D:\space-rhythm\out\t-045\qt-smoke-stage\Release\bin\space_rhythm_qt_smoke.exe
echo %ERRORLEVEL%
dumpbin /headers D:\space-rhythm\out\t-045\qt-smoke-stage\Debug\bin\space_rhythm_qt_smoke.exe
echo %ERRORLEVEL%
dumpbin /dependents D:\space-rhythm\out\t-045\qt-smoke-stage\Debug\bin\space_rhythm_qt_smoke.exe
echo %ERRORLEVEL%
set "QT_QPA_PLATFORM=offscreen"
D:\space-rhythm\out\t-045\qt-smoke-stage\Release\bin\space_rhythm_qt_smoke.exe
echo %ERRORLEVEL%
D:\space-rhythm\out\t-045\qt-smoke-stage\Debug\bin\space_rhythm_qt_smoke.exe
echo %ERRORLEVEL%
```

两个程序应均返回 0，均打印以下关键内容，并有 `event-loop-ok` 检查点；启动使用 offscreen，不要求弹出窗口：

```text
SPACE_RHYTHM_QT_SMOKE qt=6.11.2 arch=x86_64 buildAbi=x86_64-little_endian-llp64
SPACE_RHYTHM_QML_SMOKE multimediaReady=true
SPACE_RHYTHM_CHECKPOINT event-loop-ok
```

保留配置、双配置编译/安装、部署、PE 检查、运行的完整输出和返回码；这仅验证小型 QML/Multimedia 对象构造及事件循环，不是媒体解码、产品效果或整条产品回归通过。验证完成后关闭这个测试 CMD，避免临时 `QT_QPA_PLATFORM` 等环境设置影响后续手动操作。该手动步骤尚未执行，R2 保持进行中，下一阶段 R3 仍以前述 SDK 验收与消费基线核对为前置。

## 后续关卡与记录要求

1. Qt 原始归档来源、实际工具版本、双配置安装、QML/Quick/Multimedia smoke 与 PE/CRT 核对须形成本轮证据；新 SDK 与历史哈希不同则按来源、配置和验收建立可审计输入，不取消消费检查。
2. `Invoke-HeadlessTests.ps1` 的首次依赖复用、旧内嵌路径审计，以及 `Test-PersonalDelivery.ps1` 的旧路径和旧 OPC 提交比较，按 [T-044](../T-044/verification-summary.md) 的静态事实处理；产品跟踪文件目前未修改。
3. 用户每步提供工作目录、完整命令、实际版本、返回码与完整输出。运行通过、失败、仅发现文件和只读核对分开记录；中断后的增量继续不抹去首次失败。
4. D-012/D-013/D-015 的个人未签名范围继续有效。当前安全策略须按本轮实际状态核对；产品效果、自然度、真实 VFR、正式产品性能和跨 Windows 兼容不由这次工程复现自动判为通过。

## 记录分支检查

2026-10-14 已从最新核对的项目目标提交创建并切换到任务 feature 分支，原有 5 个复现文档改动纳入本轮记录，并新增本过程记录。当前产品 HEAD 与 WORKSPACE 相符，工作树 clean。

2026-10-14 负责人完成文档自查：`python -B scripts/validate_framework.py --root D:/opc-space-rhythm` 通过，核对 22 个角色、37 份技能、1 个实际项目、1 套模板和 830 处本地链接；`git diff --check` 通过。2026-10-19 补充安装完成记录和手动消费验证步骤后再次通过同一结构校验与空白检查，本次本地链接数为 831，其余计数不变。这些检查覆盖治理文档结构和引用，产品阶段结果继续按用户手动执行记录。

任务与分支保持进行中、待合并。本轮记录以 T-045、来源分支和 Git 提交历史追溯；完整复现经用户确认后再按分支策略合入并验证。
