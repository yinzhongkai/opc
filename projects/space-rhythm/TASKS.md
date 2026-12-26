# 项目任务

2026-12-26，按用户要求将 [T-046 至 T-051 的产品基线](WORKSPACE.yaml) 从原工程 `main` 的 `58144c0` 更新为 `develop` 的 `5f6a357213cd2227e27207a70c588584f47c8955`。远端分支、本地分支与实际检出一致，文件树与通过双配置测试的 `e1fef58` 一致。下文的分支和合入进度按当时记录保留。

## T-051：新工程通过 vcpkg 构建并接入 Qt 6.12.1
- 负责人：build-engineer-windows-qt
- 状态：completed
- 2026-12-25 追加重开：用户要求将 QML 生成文件的 C4702 屏蔽、构建后部署和安装时部署移入 cmake/Qt.cmake。沿用当前分支和产品 6070be1686dbdffb9bea9bf5bb2d830649d2ab3a 工作树，保留已有业务和格式改动，复验两套配置。
- 2026-12-25 重开依据：用户要求按方案三仅在 Qt 生成的 QML 缓存 C++ 文件上屏蔽 MSVC C4702，重新编译并检查剩余警告。沿用现有开发分支，产品基于 6070be1686dbdffb9bea9bf5bb2d830649d2ab3a 的当前工作树，保留媒体和 UI 改动。
- 再次重开依据：2026-12-23 用户指出 Qt.cmake 仍未按 FFmpeg.cmake 的逻辑实现。沿用前次授权和分支，集中依赖查找和导入目标，保留应用专属的 QML 扫描与部署。
- 重开依据：2026-12-23 用户在原会话要求将 Qt 版本和查找路径移入 cmake/Qt.cmake，根目录改用 include 引入。沿用当前分支和已有改动，按 T-051 增量验证。
- 授权来源与日期：2026-12-23 用户在构建工程师会话直接要求按 FFmpeg 方式使用 vcpkg 构建 Qt 6.12.1，见 [D-023](DECISIONS.md)。
- 变更类型：feature，沿用 T-046、T-048 本轮构建配置分支，保留已授权并行工作的媒体和 UI 改动。
- OPC 开发分支：`feature/space-rhythm/t-046-cmake-presets`，起点 0d54d8e9371449133c367f9c5ac6315270b7cc2f，目标 `project/space-rhythm`。
- OPC 合入前目标提交：本地目标及本地跟踪引用均为 716188a367a4118b09d06574400cc66bca7f3989，合入前另行复核。
- 成果物仓库及开发分支：新工程 D:\space-rhythm 的 `feature/t-046-cmake-presets`，起点为 FFmpeg 构建提交 82a72f27ea4eb922436be88b914a029ac2a8801a。目标 develop 和本地 origin/develop 均为 fa242e809b51c44d6d7fd88510582c5412d89692，保留 WORKSPACE 旧工程声明。
- 成果物仓库合入后的最终提交：尚未合入。
- 目标与范围：用 vcpkg 替换 Qt SDK 预编译下载，保留 Qt 6.12.1、FFmpeg 8.1.2 和本地旧缓存，复用根 vcpkg_installed，避免更改 UI、媒体功能及旧工程。
- 输入与依赖：T-048、D-006、D-007、D-019、D-022、D-023、[A-040](artifacts/A-040-code-style.md) 和当前 QML 组件、测试与部署要求。
- 优先级：未设定。
- 完成条件与确认方式：负责人核对来源、版本、动态链接与运行库，验证 Debug 和 Release 预设构建、测试、增量配置、安装和 QML 程序运行，区分测试依赖和未验证项。
- 实现：保留原 vcpkg 基线、FFmpeg 8.1.2#3 和旧 Qt 缓存。vcpkg.json 指定 qtbase 6.12.1#1、qtdeclarative 6.12.1 及同版依赖。根 CMakeLists.txt 改从 vcpkg_installed/x64-windows 查找 Qt，删除 cmake/DownloadQt.cmake。CMakePresets.json 将 vcpkg 编译目录缩短为 out/vcpkg，处理 Windows 下 260 字符的 moc 路径。cmake/QtRuntime.cmake 配置构建目录和许可证，app/CMakeLists.txt 仅更新部署相关段落，以 windeployqt 按 app/qml 扫描构建和安装所需模块，修复 Debug 插件后缀缺失。未更改媒体和 UI 业务逻辑。[A-040](artifacts/A-040-code-style.md) 更新为草稿 0.2。
- 构建证据：VS 2022 MSVC 19.44 x64，CMake 3.31.6-msvc6，Ninja。根 SDK 采用保留既有 GoogleTest 的本地清单，vcpkg 从源码构建 Qt 并复用 FFmpeg。Qt Base 和 Declarative 源包 SHA-256 分别为 cd837bb9fd631e20439a04eaa0c2f252f19ad92fdf5adf10229d0fbc2fab2d53 和 91853e52d7ba958bfd85ea46b5efcf4a3b28b02e7bcd0e7c97a7b797ed6d1ecc。dumpbin 核对应用、Qt Core/QML/Quick、avformat 使用动态 CRT，Debug 为 /MDd，Release 为 /MD。
- 自查：日志根目录为新工程 out/build/vcpkg-t051/。主 SDK 的 app-verify/ 与另行使用原始项目清单安装至空目录的 manifest/ 均通过两套预设重复配置、构建、安装和 CTest，各 13/13 通过（媒体 11、UI 2）。独立验证从二进制缓存恢复 Qt，重建 FFmpeg，重复配置无重编。使用单独安装的 GoogleTest 1.17.0，实际 GTest_DIR 为 out/build/ffmpeg-check/gtest/lib/cmake/GTest。关闭测试也单独构建了 Release 应用。清理后主 SDK 再次增量构建无工作，测试仍各 13/13。
- 运行验证：app-verify/final/ 两套安装各核对 35 个 Qt DLL、51 个插件和 4 个 FFmpeg DLL，与 SDK 哈希一致。仅系统 PATH、Windows 平台插件和软件渲染下，构建与安装的 Debug、Release 均成功启动，分别核验 31 个模块路径。证据见 app-*.modules、app-*.stderr、manifest/*.log。未验证硬件渲染、其他机器和发布许可。Qt 头文件仍有 MSVC C4702 提示。
- 追加修订：2026-12-23 用户要求参照 FFmpeg.cmake 将 QtRuntime.cmake 一并移入 Qt.cmake。根文件在子目录前按字母顺序引入 FFmpeg.cmake 和 Qt.cmake，移除独立运行时脚本。Qt.cmake 统一管理版本、SDK 路径、运行配置与许可证。A-040 草稿更新到 0.3。
- 修订验证：在 out/build/vcpkg-t051/ 使用已有 SDK 和独立 GoogleTest 按 debug、release 两套预设重新配置、增量构建和安装，CTest 各 13/13，核对 Qt Quick 插件及三份许可证。首次关闭测试时发现 CMake 会在判断条件前先解析目标路径，改用 tests/ui 的实际构建目录和 TARGET_EXISTS 条件后，关闭测试的 Release 应用也通过构建。另在空目录重新生成两套应用和测试的 qt6.conf，均与原配置哈希一致。日志见 qt-include-*.log。未重编第三方库，未提交或合并。
- 集中查找：2026-12-23 按用户反馈将应用及测试的 Qt 组件查找合并至 cmake/Qt.cmake。根 CMake 提前引入 CTest，Qt.cmake 按 BUILD_TESTING 追加 QuickTest、Test，使用 Qt 已提供的导入目标，按 Qt6::Core 对应配置生成测试运行路径。应用保留目标相关的 QML 部署，其他成员的业务代码和原有两份暂存内容保持不变。同步 A-040 草稿 0.4。
- 集中查找验证：复用已安装的 vcpkg SDK 和独立 GoogleTest，Debug、Release 增量和全新构建、安装、测试均通过，每套 13/13。两套安装各核对 35 个 Qt DLL 和 51 个插件，均匹配 SDK。关闭测试的 Release 增量构建通过，全新配置未引入 Qt Test、QuickTest 或 GTest。三次全新配置的跟踪日志各有一次 Qt 组件查找。见 out/build/vcpkg-t051/qt-package-*.trace、qt-package-*.log。仍有 Qt 头文件 C4702 提示，本次未重新运行 GUI 启动检查。
- 警告处理与验证：2026-12-25 在 app/CMakeLists.txt 的 qt_add_qml_module 之后，仅为 MSVC 编译 .rcc/qmlcache/ 下的 *_qml.cpp 追加 /wd4702。使用系统 PowerShell 7.6.11 匹配原 vcpkg 缓存，恢复 26 个软件包。Debug、Release 均重新配置并以 --clean-first 完整重编，配置与构建各 0 条警告，CTest 各 13/13 通过。两份 compile_commands.json 各 24 条命令均保留 /W4，仅 7 个 QML 生成文件带 /wd4702，手写代码与 qmlcache_loader.cpp 不受影响。日志见新工程 out/c4702-check/。本轮未重新验证安装及 GUI 启动。
- 应用配置整理：2026-12-25 将 MSVC C4702 文件级设置、构建后 windeployqt 和安装部署脚本放入 cmake/Qt.cmake 的 configure_qt_app(target qml_dir)。应用 qt6.conf 随传入目标生成。app/CMakeLists.txt 在安装可执行文件的规则之后传入目标和 QML 源目录，保留应用源码、链接和安装路径定义。
- 整理后验证：Debug、Release 预设重新配置、完整重编、安装均无警告，CTest 各 13/13 通过，二次构建均无需重编。两份 compile_commands.json 与整理前的各自文件逐字节一致，各 24 条命令保留 /W4，仅 7 条 QML 生成命令带 /wd4702。独立空目录安装各含 35 个 Qt 库和 51 个插件。仅系统 PATH、Windows 平台插件和软件渲染下，两套构建与安装的程序均启动成功，每次核对 27 个本地 DLL 加载路径，标准错误均为空。日志见 out/qt-app-check/。未验证硬件渲染或其他机器。
- 合并与清理状态：Qt 接入已提交 a111e61，GoogleTest 清单已提交 6070be1。本轮 C4702 和 Qt 配置整理未暂存、未提交，保留开发分支和其他成员改动，未合并。此前已清理临时编译目录、失败的验证输出和隔离安装副本，保留主 SDK、下载缓存、有效构建和日志。
- 阻塞与下一位行动人：无阻塞。两套预设均从 vcpkg_installed/x64-windows/share/gtest 查找 GoogleTest，无需另行指定 GTest_DIR。后续由用户决定提交。
- 更新日期：2026-12-25。
- 2026-12-25 协调补记（project-manager）：用户已授权按功能提交。Qt 部署与 C4702 设置已提交至本地开发分支，Debug、Release 构建、安装、QML 静态检查和各 13 项测试均通过。尚未合入 develop。

## T-050：Qt Quick 工作区异步显示媒体信息
- 负责人：ui-engineer-qt-quick
- 状态：blocked
- 授权来源与日期：2026-12-23 用户在架构师会话授权启动并行开发，经 [H-025](HANDOFFS.md) 接收。
- 变更类型：feature，与 T-048、T-049 同轮分目录并行，使用新库独立输出 out/ui-h025。
- OPC 开发分支：`feature/space-rhythm/t-046-cmake-presets`，目标 `project/space-rhythm`。
- OPC 合入前目标提交：开工时本地目标为 `716188a367a4118b09d06574400cc66bca7f3989`，合入前另行复核。
- 成果物仓库及开发分支：新库 `D:\space-rhythm` 的 `feature/t-046-cmake-presets`，起点及本地 develop、origin/develop 均为 `fa242e809b51c44d6d7fd88510582c5412d89692`，保留旧工程 WORKSPACE 声明。
- 成果物仓库合入后的最终提交：尚未合入。
- 目标与范围：在 app/viewmodels、app/qml、app/CMakeLists.txt、tests/ui 接入后台 MediaSource::open、五项媒体信息、状态与取消。保留界面和文件选择流程，不接入播放或修改媒体与构建依赖实现。
- 输入与依赖：H-021、H-024、H-025、T-048、T-049、D-002、D-006、D-018～D-020、[A-040](artifacts/A-040-code-style.md)。
- 优先级：未设定。
- 完成条件与确认方式：负责人验证选择与取消、异步换片乱序、未知值、无音轨、损坏与无视频、特殊字符路径、侧栏及焦点，并用真实媒体联调，记录构建测试结果和限制。
- 进展与证据：`app/viewmodels/media_info_view_model.cpp`（SHA-256 `7c5ea2df7f72f958ac22d16e264d397eece5206a237e8919adc672249fbb0826`）由 QtConcurrent 调用真实 MediaSource::open，QFutureWatcher 在主线程更新五项字段。取消或换片请求停止并断开旧结果，取消选文件保留原状态。已更新 app/qml、app/CMakeLists.txt 和 tests/ui，未改根构建或媒体模块。
- 隔离联调：`out/ui-h025/import-local-sdk.cmake` 仅供本机验证，经 CMAKE_PROJECT_space-rhythm_INCLUDE 引入 T-048 的候选 FFmpeg 9.1，使用 T-049 的真实模块、三份样本及本机 GTest 1.17.0。Qt 6.12.1 Debug、Release 分别在 `out/ui-h025/local-{debug,release}/build` 完成构建、qmllint 和 CTest，各 13/13 通过（媒体 11、UI 2）。两套独立安装均在仅系统 PATH 下启动、加载各自目录 DLL 并正常退出。Qt 头文件有 C4702 提示。
- 界面回归：Qt Quick 选择器、Ctrl+O、焦点、侧栏换边、紧凑窗口、换片与取消、无音轨、无视频、损坏文件、中文目录及含空格、#、% 的英文文件名通过。注入测试覆盖未知值、超时、旧请求晚返回及析构取消。独立 UI 两种配置各连跑三轮通过，Release 另测 150% 缩放。截图见 `out/ui-h025/{tracks,silent,error}.png`。未手测 Windows 原生选择器，未接播放。
- 合并与清理状态：未合并或清理。
- 阻塞与下一位行动人：UI 实现与真实样本隔离联调已完成。T-048、T-049 因运行库约束暂停，根工程尚未提供正式 FFmpeg 目标。待用户确认 [D-021](DECISIONS.md) 或构建工程师取得匹配 SDK 并接入后，由本人用正式配置复验。
- 更新日期：2026-12-23。
- 2026-12-25 协调补记（project-manager）：T-048 已提供正式依赖。异步视图模型和工作区接入已分别提交，Debug、Release 各通过 2 项 UI 测试。待媒体负责人复核。

## T-049：实现新工程首期媒体信息解析
- 负责人：multimedia-engineer-ffmpeg
- 状态：blocked
- 授权来源与日期：2026-12-23 用户经架构师会话授权启动开发并允许并行执行，按 [H-024](HANDOFFS.md) 接收。
- 变更类型：feature，同轮与 T-048、H-025 分目录并行。
- OPC 开发分支：`feature/space-rhythm/t-046-cmake-presets`，目标 `project/space-rhythm`。
- OPC 合入前目标提交：接收时本地目标与本地跟踪引用均为 `716188a367a4118b09d06574400cc66bca7f3989`，合入前另行核对。
- 成果物仓库及开发分支：新库 `D:\space-rhythm` 的 `feature/t-046-cmake-presets`，起点与 develop、origin/develop 均为 `fa242e809b51c44d6d7fd88510582c5412d89692`，保留旧库 WORKSPACE 声明。
- 成果物仓库合入后的最终提交：尚未合入。
- 目标与范围：仅在 include/media、modules/media、tests/media 实现 C++20 本地文件只读探测、一次打开及元数据选择，提供取消、超时和结构化错误，供 H-025 消费。不实现播放或剪辑。
- 输入与依赖：H-024、H-025、T-048 的 FFmpeg 三库目标、D-006、D-018～D-020、[A-040](artifacts/A-040-code-style.md)。
- 优先级：未设定。
- 完成条件与确认方式：负责人自查公共接口与动态库边界，实际样本覆盖有声、无音轨、多流、封面、未知值、异常和特殊路径，记录 Debug、Release 构建及测试结果和缺口。
- 进展与证据：公共接口见新库 `include/media/media_source.h`。H-025 后台可直接调用 `media::MediaSource::open(path, stop)`，成功后通过 `source->info().primaryVideo()`、`primaryAudio()` 读取快照，失败读取 `media::ProbeError::code`。真实样本见 `tests/media/fixtures/{silent.mp4,tracks.mp4,cover.m4a}`。本机测试配置可传 `-DGTest_DIR=D:/space-rhythm/out/media-t049/gtest/lib/cmake/GTest`，已分别安装 1.17.0 的 Debug 与 Release。
- 实现：`modules/media/media_probe.cpp` 通过自定义 AVIO 从本地文件按需读取，限制累计读取 32 MiB、128 路流、默认 10 秒协作超时，支持 stop_token。仅 FFmpeg C API 接触库对象并配对释放。原始文件不改写、不预先计算哈希。主视频排除封面，默认流优先，同级取最小索引。探测允许纯音频，视频导入缺视频返回 NoVideo。探测实现 SHA-256 为 `83edb1ddc1152c2b0032052fa99139d5f3b0c83b82596a4a8a235becb1b5b5fa`，测试 `tests/media/tests_media.cpp` 为 `4f41305df692f868a347b2b64c0173a587932fc0c077c297333ce4748ccb55e2`。
- 样本与回归：以 PyAV 17.0.1 离线生成纯色 MPEG-4、静音 AAC、PNG 封面微型文件，仅测试消耗样本，应用和测试代码均为 C++20。实测有声、多流、默认音轨编码未知、无音轨、30000/1001 帧率、90° 旋转、纳秒时长、时间基、中文和特殊字符、文件释放、空文件、截断、预取消、零超时及越过 48 MiB 填充区定位。加强播放列表测试后曾发现嵌套解析器可打开其他文件，已用空协议白名单限制，原用例复跑通过。
- 隔离验证：VS 2022 MSVC 19.44 x64、Qt 6.12.1、GoogleTest 1.17.0（源包 SHA-256 `65fab701d9829d38cb77c14acdc431d2108bfdbf8979e40eb8ae567edf10b27c`）。在 `out/media-t049` 通过 `CMAKE_PROJECT_INCLUDE` 临时引入 T-048 候选脚本副本（ff9.cmake）或 7.1.5 候选目标（ffmpeg-pilot.cmake），分别覆盖构建、产物与安装目录。预设 debug、release 下 FFmpeg 9.1 和 7.1.5 各自动态构建均通过 13/13（媒体 11、UI 离屏与 ViewModel 2），`BUILD_SHARED_LIBS=OFF` 各自通过媒体 11/11。9.1 动态模块两配置同进程各重复 20 轮 11/11 通过。dumpbin 确认媒体 DLL 导入三库，动态版测试未直接导入 FFmpeg。Qt 头有 C4702 提示。
- 复验入口：隔离目录以 `out/media-t049/candidate9-debug` 和 `candidate9-release` 为例，运行 `ctest --test-dir out/media-t049/candidate9-debug/build --output-on-failure`，对应日志在各自的 `build/Testing/Temporary/LastTest.log` 和 `repeat-media.log`。未测阻塞系统调用的硬中断、完整格式矩阵或生产部署。
- 合并与清理状态：仅工作树交付，未提交、合并或清理。
- 阻塞与下一位行动人：媒体实现及隔离联调已完成。T-048 尚未在根工程提供三库目标，待用户确认 [D-021](DECISIONS.md) 或构建工程师取得符合 D-006 的开发包并接入后，本人用正式目标复验。未选定或部署候选依赖。
- 更新日期：2026-12-23。
- 2026-12-25 协调补记（project-manager）：T-048 已按 D-022 提供正式 FFmpeg 目标，D-021 的例外已无须确认。媒体动态库和测试已分别提交，Debug、Release 各通过 11 项媒体测试。待 UI 负责人复核。

## T-048：新工程使用 vcpkg 构建和接入 FFmpeg
- 负责人：build-engineer-windows-qt
- 状态：completed
- 授权来源与日期：2026-12-22 用户在架构师会话确认 [D-020](DECISIONS.md) 并指定由现有 Windows/Qt 构建工程师实施，2026-12-23 经 [H-023](HANDOFFS.md) 接收。编号依任务台账顺序，与历史 UI 分支名称区分。
- 变更类型：feature，沿用 T-046、T-047 同轮构建配置工作。
- OPC 开发分支：`feature/space-rhythm/t-046-cmake-presets`，目标 `project/space-rhythm`。接收时 HEAD 为 `0d54d8e9371449133c367f9c5ac6315270b7cc2f`，保留架构师交接与决定记录。
- OPC 合入前目标提交：开工时目标与本地跟踪引用均为 `716188a367a4118b09d06574400cc66bca7f3989`，合入前另行核对。
- 成果物仓库及开发分支：指定的新库 `D:\space-rhythm` 从干净的 `develop` 建立本地 `feature/t-046-cmake-presets`。目标 develop 与本地 origin/develop 均为 `fa242e809b51c44d6d7fd88510582c5412d89692`。保留旧工程 WORKSPACE 声明。
- 成果物仓库合入后的最终提交：尚未合入。
- 目标与范围：2026-12-23 用户在本会话确认 [D-022](DECISIONS.md)，改用 vcpkg 在根 vcpkg_installed 目录构建 Windows x64 的 FFmpeg 动态库，提供 avformat、avcodec、avutil 导入目标和运行时部署。保留 module-media 接口边界，不接入媒体业务或 UI。
- 输入与依赖：H-023、D-003、D-006、D-018～D-022、[A-040](artifacts/A-040-code-style.md) 及新库 DownloadQt.cmake。
- 优先级：未设定。
- 完成条件与确认方式：负责人自查版本和工具链、许可证与依赖、SHA-256、首次获取与重复配置、双配置编译测试、版本 API 链接运行和安装后 DLL 加载路径。
- 验证来源：[System233 FFmpeg 9.1](https://github.com/System233/ffmpeg-msvc-prebuilt/releases/tag/ffmpeg-9.1-261201)，批次 261201 的 x64 Windows Shared LGPL，Binary SHA-256 `903710d3498e9058e4d9d1f7faf46d4a9ac053233e103fe0f8545c9654504a88`，Debug SHA-256 `99de912d6d43f0ccb9bd4ec8cdd210490f4d1ceadcd60b135372824a946e9991`。与 GitHub Release 摘要一致。直链初次中断，使用系统既有网络设置取得 Binary，Debug 使用范围续传后完整校验。
- 候选 ABI：VS 2022 x64，MSVC 19.44.35230.0，工具集 14.44.35207，SDK 10.0.26100.0，CMake/CTest 3.31.6-msvc6，Ninja 1.12.1。DLL 为 x64，链接器 14.44，FFmpeg 配置为 msvc、shared、/MT 和 /MTd。三库返回 LGPL version 3 or later，无 enable-gpl 或 enable-nonfree。安装副本带 LICENSE.txt、copyright 和 sbom.spdx.json，未做发布许可审查。
- 隔离验证：在新库 out/build/ffmpeg-check/candidate9 验证 DownloadFFmpeg.cmake，校验归档后按需解压，断网修复损坏的调试导入库、重复配置与增量构建通过。三库版本 avformat 63.16.100、avcodec 63.24.100、avutil 61.19.100 与头文件一致。使用系统 PATH 在构建及安装目录核对三库和 swresample-7.dll 的实际加载路径与哈希。
- 联调证据：在 out/build/ffmpeg-check/integration 的 fa242e8 副本使用同一 Qt 6.12.1 缓存和候选脚本。两套预设配置、构建、安装和现有 ui-workspace 各通过 1/1。加入 T-049 媒体模块快照（media_probe.cpp SHA-256 `fd6e056efef90fab299d8df283130fd9c1785ba336efcdf299a56b69761c8b45`）后复验通过。独立测试程序使用安装目录的 module-media.dll 和英文样本 tracks.mp4、silent.mp4，Debug、Release 各通过 64 次打开、读取和释放。未覆盖全部媒体路径或其他机器。
- 追加自查：加入 T-049、T-050 当前媒体和 UI 测试快照，使用本机 T-049 构建的 GoogleTest 1.17.0 副本。隔离 Debug、Release 各 11/11 通过（媒体 9、UI 2），安装目录四个 FFmpeg DLL 与对应 SDK 哈希一致，三库调用通过。Qt 头文件有 MSVC C4702 提示。两个 ZIP 已按 SHA-256 核验并缓存到 thirdparty/ffmpeg/downloads，均被 Git 忽略。
- 已搁置的历史候选补丁（未应用）：`out/build/ffmpeg-check/ffmpeg-9.1.patch`（SHA-256 `2e4650755359770ce0edaac527e246deeaede8c0f75e94f0ae2f01307d56d4a7`），仅含根 CMakeLists.txt 和 cmake/DownloadFFmpeg.cmake，git apply --check 通过。
- 合并与清理状态：未合并或清理分支。
- 正式接入（D-022）：在当前产品工作树新增 vcpkg.json 和 cmake/FFmpeg.cmake，更新根 CMakeLists.txt、CMakePresets.json 和 .gitignore。保留 Qt 6.12.1 原设置。使用 VS 2022 开发者环境的 VCPKG_ROOT 和 x64-windows，清单固定微软基线 9e593bb18ea69cc5095e012465dcd675a822ed0d。开启测试时随清单安装已有测试依赖 GoogleTest 1.17.0#3。
- 构建证据：首次安装关闭二进制缓存，vcpkg 2025-11-19 从 FFmpeg n8.1.2 源码构建 8.1.2#3，约 12 分钟。源码归档 SHA-256 `9fd092511605bbebafe095ea6d38d9e40f34d12f7386e1258372df8be0576eb7`，包 ABI `37771528ed677d6f6b9b3b80880b0113e93984a0e90067fe94b8484ea2fada2a`，构建日志 `out/build/vcpkg-t048/install.log`。新安装位于 vcpkg_installed/x64-windows。原 9.1 候选 ZIP 曾随目录改名移动，自动审批拒绝将 vcpkg_installed 下的 FFmpeg 目录迁回。最终复查 vcpkg_installed 下没有该旧目录，两个旧 ZIP 的完整副本仍位于 out/build/ffmpeg-check/candidate9/thirdparty/ffmpeg/downloads，SHA-256 与上文一致，未用于本次构建。Qt 已还原至 thirdparty/qt，下载脚本哈希与基线一致，两处缓存均被 Git 忽略。
- 编译检查：VS 2022 MSVC 19.44 x64，avcodec、avformat、avutil、swresample、swscale 的 Debug 和 Release DLL 均经 dumpbin 核对动态 CRT，分别为 /MDd 和 /MD。独立 MSVC 程序核对三库头文件与运行时版本 avformat 62.12.102、avcodec 62.28.102、avutil 60.26.102，库自报 LGPL version 3 or later，未启用 GPL 或 nonfree。无需 D-021 例外，未做发布许可审批。
- 工程自查：在真实工作树使用 debug、release 预设并将输出隔离到 `out/build/vcpkg-t048/verify`，各配置两次、构建、安装成功，未重编 FFmpeg。CTest 各 13/13（媒体 11、UI 2），日志位于 `verify/build/<preset>/Testing/Temporary/LastTest.log`。构建、安装目录各含四个实际运行库，逐个匹配对应配置 DLL 哈希并在系统 PATH 下核对加载路径，安装含许可证。Qt 头仍有 C4702 警告。未测试其他机器或发布包。
- 2026-12-23 用户要求将下载缓存放到新工程根目录下。CMakePresets.json 在 debug 配置预设设置 `VCPKG_DOWNLOADS` 为 `vcpkg_installed/downloads`，release 继承。根 CMakeLists.txt 在 project() 调用 vcpkg 前创建目录。首次配置自动建目录，vcpkg 获取了 7-Zip 等工具。保留用户原缓存，补齐 37 个缺少的文件，核对 40 个缓存文件 SHA-256 一致。两套预设重复配置均未再次下载或重编 FFmpeg，隔离构建和 CTest 各 13/13 通过。Qt 头文件仍有 C4702 提示。日志在 `out/build/vcpkg-t048/cache-verify/`，Git 忽略下载缓存。
- 阻塞与下一位行动人：本项无阻塞。H-023 保留给发起人确认关闭，T-049 和 T-050 可按各自范围复验。
- 更新日期：2026-12-23。

## T-047：为新工程接入分层 CMake 构建
- 负责人：build-engineer-windows-qt
- 状态：completed
- 授权来源与日期：2026-12-20，用户在构建工程师会话直接要求“下一步编写cmake吧，可以看下Z:\workspace\rbww-system目录下cmake的结构”。
- 变更类型：feature，延续 T-046 所在的同一轮 CMake 开发。
- OPC 开发分支：`feature/space-rhythm/t-046-cmake-presets`，目标 `project/space-rhythm`。
- OPC 合入前目标提交：开工时目标及本地远端跟踪引用均为 `716188a367a4118b09d06574400cc66bca7f3989`，合入前另行复核。
- 成果物仓库及开发分支：用户指定的新本地仓库 `D:\space-rhythm`，`feature/t-046-cmake-presets` 从 T-046 提交 `c85844c10bc38eaaf1f95d08a336ee2080ac7716` 继续，目标 main 仍为 `71e3f511eef4d1b1a2f94090c6ce57f69ee828ec`，无远端。
- 成果物仓库合入后的最终提交：尚未合入。
- 目标与范围：在现有目录中接入根工程、内部模块、Qt 应用与 CTest，沿用 debug、release 两套预设。只读参考 rbww-system 的分层和目标写法，不引入业务实现或下载安装依赖。
- 输入与依赖：T-046、新库目录、[H-019](HANDOFFS.md) 的新旧仓库区分及 [D-002～D-008](DECISIONS.md)。不切换到 WORKSPACE 中原工程的历史。
- 优先级：未设定。
- 完成条件与确认方式：负责人自查两套预设的配置、构建、测试入口与输出隔离，验证内部库链接方式，区分构建检查和真实应用验证。
- 追加范围：2026-12-20 用户确认 [D-018](DECISIONS.md)，重开本项，使用 CMake 下载 Qt 6.12.1 Windows x64 预编译包至 thirdparty/，检查包哈希、缓存、Git 忽略和 Qt 组件可用性。关联 [H-020](HANDOFFS.md)。
- 初版进展与证据：在新库增加根、app、modules、10 个模块及 tests 的 CMakeLists.txt，共用 cmake/modules/SpaceRhythmModule.cmake。空模块只传递 include 路径，列入实现文件后跟随 BUILD_SHARED_LIBS。保留现有预设。测试代码仅在 tests/contract/runtime.c、runtime_test.cpp，检查 C17 与 C++20 跨库共享同一线程的 CRT 状态。
- 自查结果：VS 2022 x64，MSVC 19.44.35230.0，Windows SDK 10.0.26100.0，CMake/CTest 3.31.6-msvc6，Ninja 1.12.1。对 debug、release 依次运行 `cmake --preset <name>`、`cmake --build --preset <name>`、`ctest --preset <name>`，各 1/1 通过，二次构建无待执行项。另在 out/build/t-047-checks 隔离目录验证 BUILD_SHARED_LIBS=OFF，两种构建各 1/1 通过。dumpbin 核实四者均为 x64，只有动态版本导入 build-contract.dll，均使用对应动态 CRT。
- 初版验证边界：关闭 BUILD_TESTING 后无测试目标，因暂无其他编译目标，CMake 提示输出和编译数据库变量未使用。新库尚无 app/main.cpp，默认跳过应用。独立检查确认提供入口后缺少 Qt 6.11.2 会在 find_package 失败，未编译或运行 Qt 应用。
- 追加修订：2026-12-20 用户要求按字母排序，重开本项并完成调整。根 CMakeLists.txt 先接入 app 再接入 modules，工具集与预设不变。debug 和 release 复验配置、构建成功，CTest 各 1/1 通过，应用仍因缺少入口跳过。
- 目录清理：2026-12-20 按用户要求删除 cmake/modules 和 tests/contract 中已被本轮文件替代的两个 .gitkeep。逐项核对其余 56 个仍用于保留空目录，git diff --check 通过。
- 追加修订：2026-12-20 用户要求移除自定义模块函数，重开并完成。删除封装文件和根引用，10 个空模块直接使用原生 add_library 与 INTERFACE 头文件路径，后续加入实现时需显式列出源码并将路径作用域改为 PUBLIC。测试库直接使用 add_library，保留 BUILD_SHARED_LIBS 切换。cmake/modules 清空后恢复原 .gitkeep。新工程中已无封装引用，Debug、Release 各自动态和静态四组清理后重编，CTest 各 1/1 通过，dumpbin 复核链接方式符合预期。应用仍缺入口，未参与验证。
- D-018 实现：2026-12-20 已在新工程接入 cmake/DownloadQt.cmake，app/CMakeLists.txt 精确查找动态 Qt 6.12.1，CMakePresets.json 同步使用说明。第三方包与 SDK 放在 Git 忽略的 thirdparty/qt/ 下。官方 qtbase、qtdeclarative 均为 Windows MSVC 2022 x64 构建 6.12.1-0-202611180427，SHA-256 实测分别为 `7e96dac9569f350c4e328be9f4a53ed18175ebfeec3e997cdd16832582ceb71e`、`00e0c3b59893fdb19379a50d695a795ba0264c5038c99b6f291f5b42752ebbe1`，匹配官方仓库摘要。初次解压发现归档直接包含 bin、lib 等，已修正目的目录为 thirdparty/qt/6.12.1/msvc2022_64。
- D-018 自查：`cmake -P cmake/DownloadQt.cmake` 成功，重复运行和两套预设复用缓存，压缩包时间戳未变。git check-ignore 命中，thirdparty 下跟踪及未忽略文件均为 0。out/build/t-047-checks 中独立入口加载实际应用构建文件，临时将 SDK 的 bin 加入进程 PATH，使用 offscreen 创建 Qt Quick 对象并核验运行时版本，Debug、Release 下 Qt 和 C/C++ 测试各 2/2 通过。
- 当前验证边界：两套实际预设均在独立构建目录定位到本地 Qt6Core、Gui、Qml、Quick。应用配置不再跳过缺失入口，当前缺 app/main.cpp，生成阶段报错。独立测试入口未写入 app，未生成正式产品。
- 追加修订：2026-12-20 按用户建议重开本项并将 DownloadQt.cmake 的唯一引入点移至根 CMakeLists.txt 的子目录接入之前。app 保留 Qt 组件查找、动态库检查、应用定义与安装。使用实际两套预设及 out/build/t-047-checks/root-qt-{debug,release} 临时入口复验，Qt 缓存命中，Debug、Release 均通过编译、CTest 1/1、Qt Quick 离屏运行和 bin/space-rhythm.exe 安装路径检查。未新增正式入口，未验证独立部署。
- 测试目录修订：2026-12-20 按用户要求重开并完成 tests 分层。tests/CMakeLists.txt 按字母顺序接入 10 个模块和 contract，每个 tests/<module>/CMakeLists.txt 独立定义程序，跟随工作树的 module-<module> 库名。各模块有 *_test.cpp 时查找 GTest、生成独立程序并注册带模块前缀和标签的用例。现有构建契约移入 tests/contract/CMakeLists.txt。
- 自查：out/build/t-047-checks 中以临时应用入口验证两套预设，contract 各 1/1 通过，关闭 BUILD_TESTING 后无测试目录。临时 GoogleTest 1.17.0 归档首次与浮动分支摘要不符，核对原项目 vcpkg 基线 9e593bb18ea69cc5095e012465dcd675a822ed0d 的 SHA-512 及发布包 SHA-256 相符后，仅在 out 下构建。12 份测试 CMake 文件与验证副本逐一比对一致，临时用例验证 10 个独立程序、单独构建 audio、标签筛选和同名区分，含 contract 共 12/12 通过。正式工程当前仅有 contract 测试，未新增业务用例、正式 app/main.cpp 或 GTest 安装流程。
- 测试清理：2026-12-20 用户明确要求删除 tests/contract，已移除该目录的三个文件和 tests/CMakeLists.txt 中的子目录引用。10 个测试模块与业务模块名称、顺序一致。保留工作树中已有的 tests-<module> 命名与显式空 sources 列表。复用 out 中临时应用入口重新生成 Debug 和 Release，均无契约测试目标，CTest 各发现 0 项。预设继续对无用例报错。
- 合并与清理状态：未提交、合并、推送或清理分支。
- 阻塞与下一位行动人：Qt 依赖下载和校验已完成。应用构建待入口源码，项目说明同步见 H-020。
- 追加修订：2026-12-20 用户确认按建议消除可选 Vulkan 头文件提示，重开本项并完成。新库 main 已包含构建提交 `b8bcea78bdf607fd84d13f7ac9999d9280b11d87`。按用户要求在已告知的 `feature/t-048-basic-workspace` 现有工作树中，仅给 `app/CMakeLists.txt` 和 `tests/ui/CMakeLists.txt` 的 Qt 查找增加 `QUIET`，保留 `EXACT REQUIRED` 和已有界面改动。未切换分支或提交。
- 复验：正式应用入口已在该工作树中提供。临时将缓存的 Qt 6.12.1 的 bin 加入进程 PATH，debug、release 的 CMake 配置与构建均通过，WrapVulkanHeaders 提示均为 0，CTest 的 ui-workspace 离屏测试各通过 1/1。独立示例模拟缺少必需的 Qt Quick，配置仍按预期失败。项目说明同步仍见 H-020。
- 产品提交：2026-12-21 按用户要求在 `feature/t-048-basic-workspace` 提交 `0c658653cf6cbae3b3ee3cb05a0f21a93daf95c6`，仅包含应用和 UI 测试的两条 Qt 查找语句。原未跟踪的 `tests/ui/CMakeLists.txt` 只提交首行。其余 UI 代码仍在工作区，以上双配置验证基于含这些代码的工作区。已核对提交差异，未合并或推送。
- 代码风格：2026-12-21 用户要求把本轮约定写入新工程，重开并完成本项的文档补充。当时在同一产品分支新增代码风格文档与 `.editorconfig`，记录目录与目标命名、分层 CMake、Qt 和测试、预设 JSON 及已采用的 C++ 默认写法。移除文档目录的空占位文件。核对 11 个相对链接、4 段 CMake、Release JSON、10 组模块和测试命名，13 个文件名的缩进匹配检查通过。对比 65 份既有文件哈希均未变化。当时文档与配置未提交。
- 文档位置：2026-12-21，用户指定代码风格正文存放在 OPC。project-manager 已将其移至 [A-040](artifacts/A-040-code-style.md)，产品库保留格式配置并恢复空目录占位文件。
- 安装修订：2026-12-21 用户反馈双击已安装程序缺少 DLL，确认按建议修改，重开并完成本项。沿用新库 `feature/t-048-basic-workspace` 的 `0c65865` 和已有界面工作树。根工程引入 `GNUInstallDirs`，应用按 `CMAKE_INSTALL_BINDIR` 安装并执行 `qt_generate_deploy_qml_app_script`。缓存的 Qt 6.12.1 缺少翻译包，使用 `NO_TRANSLATIONS`。2026-12-21 按用户要求在该产品分支提交 `eb7c03ec794dadae1ac5e2e87a1f03e611ddf9cf`，仅含根目录和 app 的 CMake 安装修订。下述验证基于含未提交 UI 代码的工作树。未合并、推送。
- 自查：VS 2022 x64 下，debug 和 release 分别完成配置、构建与安装，CTest 各通过 1/1。仅保留 Windows 系统路径并清除 Qt 搜索路径后，两套安装目录的 EXE 在本机后台启动并响应，检查到的 26 个 Qt 相关模块各自来自对应安装目录。另用独立 Debug 构建验证 `CMAKE_INSTALL_BINDIR=runtime` 和 `cmake --install --prefix`，程序、Qt DLL 和 qt.conf 均随目录调整。未在其他机器验证。
- 更新日期：2026-12-21。

## T-046：为新工程创建 Windows x64 CMake 预设
- 负责人：build-engineer-windows-qt
- 状态：completed
- 授权来源与日期：2026-12-19，用户在架构师会话直接要求“当前构建工程师按我们之前的讨论创建下preset配置文件”，见 [H-019](HANDOFFS.md)。
- 变更类型：feature
- OPC 开发分支：`feature/space-rhythm/t-046-cmake-presets`，目标 `project/space-rhythm`。
- OPC 合入前目标提交：开工时目标及本地远端跟踪引用均为 `716188a367a4118b09d06574400cc66bca7f3989`，合入前另行复核。
- 成果物仓库及开发分支：用户指定的新本地仓库 `D:\space-rhythm`，无远端，从干净的 `main`（`71e3f511eef4d1b1a2f94090c6ce57f69ee828ec`）建立 `feature/t-046-cmake-presets`。
- 成果物仓库合入后的最终提交：尚无，产品开发分支的本地提交为 `c85844c10bc38eaaf1f95d08a336ee2080ac7716`，尚未合入 main。
- 目标与范围：只在新工程根创建 `CMakePresets.json`，按用户最新要求只保留 `debug`、`release` 两组配置及同名构建和测试入口，JSON 使用多行缩进。按预设隔离构建、安装、程序和库输出，本机路径独立配置。
- 输入与依赖：H-019、新工程目录骨架与忽略规则、[D-002～D-008、D-017](DECISIONS.md)。用户将新旧代码分开，WORKSPACE 及 D-017 的 `58144c0` 仍对应原工程。本任务不切换两套历史，不改原工程、T-045 或工作区声明。
- 优先级：未设定。
- 完成条件与确认方式：负责人自查 JSON、CMake 3.31 预设枚举、继承与引用、输出隔离及 Git 范围。当前没有根 CMakeLists.txt，不包含真实配置、编译、运行测试或依赖安装。
- 当前成果与验证：2026-12-19，用户要求仅保留 debug、release 并整理为多行 JSON，重开 T-046、移除 CI 工作流和独立静态库变体后完成，保留动态库默认值。2026-12-20 复验 CMake 3.31 Schema、CMake/CTest 枚举和两组 `cmake -N --preset` 变量展开通过，输出按预设隔离。文件 SHA-256 为 `0B6C0B5E563F0A91541EEAACB812493428F0A8E2DAA60A052CB58B660CC3955E`。
- 初版进展：新工程根已创建预设。沿用 A-013 的三个基础名 `windows-msvc-x64-debug`、`windows-msvc-x64-release`、`ci-windows-msvc-x64`，默认 `BUILD_SHARED_LIBS=ON`，追加 `-static` 切换为 OFF。两种模式均用 Ninja、MSVC v143 x64、C17/C++20 和动态 CRT。仅未显式指定类型的 `add_library` 目标跟随该开关。
- 成果与验证证据：`D:\space-rhythm\CMakePresets.json`，初版 SHA-256 `5FC2A495AA48E438EF884C0D1721F3C1260A0E1483822D4C523E092434B9FE80`。产品仓库仅新增这一文件，`out/` 与 `CMakeUserPresets.json` 已由原规则忽略。
- 追加修订：2026-12-19，用户要求“再简化一些”，重开 T-046 并完成精简。176 行减至 92 行，Schema 通过，六组预设展开结果与初版一致。该版 SHA-256 `1587F2D54156A1EB0B72D2465A5E0A3472868C8E8D9D55BF17213993C2C469BF`。
- 六组预设历史自查：VS Build Tools 的 CMake/CTest 3.31.6-msvc6、Ninja 1.12.1。JSON 重复键检查及随附 schema 校验通过。执行 `cmake --list-presets=all`、`cmake --build --list-presets`、`ctest --list-presets`、`cmake --workflow --list-presets`，配置、构建、测试各 6 个，CI 工作流 2 个。逐项 `cmake -N --preset <name>` 验证变量展开，检查继承、引用及 `out/{build,install,bin,lib}/<name>` 共 24 条路径无跨预设冲突。模拟 VS 目标变量为 x86 或 arm64 时无可选配置。
- 使用边界：命令行需 VS 2022 x64 开发环境及 PATH 中的 Ninja。用环境变量 `Qt6_ROOT` 指向 6.11.2 动态 SDK，按需提供 `CMAKE_TOOLCHAIN_FILE`。未指定机器路径、Qt 6.12.1 或不存在的 triplet。实际编译器架构、Qt 精确版本与动态链接须在工程接入后验证。本轮未生成构建树、运行产品测试或启用远程 CI。
- 合并与清理状态：2026-12-20 用户要求本地提交。未合并、推送或清理分支。
- 阻塞与下一位行动人：本轮范围无阻塞。结果已记入 H-019，待发起人 architect 核对关闭。
- 更新日期：2026-12-20。

## T-045：协助用户从干净目录手动完整复现项目
- 负责人：project-manager
- 状态：in_progress
- 授权来源与日期：2026-10-14，用户明确当前任务为“从干净目录完整复现项目”，指定“复现过程由我来手动执行，你需要协助我来完成”，并要求先创建 feature 分支记录该任务。
- 变更类型：feature
- OPC 开发分支：`feature/space-rhythm/t-045-manual-reproduction`。
- OPC 合入前目标提交：`e0333e4ee9fffdb7c35095831b34ea4a9025c05c`；2026-10-14 已 fetch 并确认 `project/space-rhythm` 与对应远程提交一致，任务结束合入前再次核对最新目标。
- 成果物仓库与开发分支：`git@github.com:yinzhongkai/space-rhythm.git`，固定源码为 `58144c029091d8390e6e9616233c522c7423ec0e`；当前成果物开发分支不适用，尚无产品跟踪文件修改。
- 成果物仓库合入后的最终提交：不适用；当前仅记录治理文档和读取既有输入，不推进 WORKSPACE revision。
- 目标与范围：沿 A-039 的 R0～R7，在当前电脑完成固定源码、工具链与 Qt SDK、依赖冷构建、三套工程回归、双次确定性组包、个人未签名安装与核心工作流验证。用户在本机终端手动执行下载、安装、配置、编译、产品测试及部署；助手提供分步命令、解释参数、分析日志、进行必要的只读核对并维护过程记录。产品源码、入口或版本基线若需变更，先明确负责成员和获授权范围，并按同后缀成果物分支及跨仓库规则登记。
- 当前排障调整：2026-10-21 用户明确要求“暂时不用保持版本的一致，单纯的解问题”。当前先使用本机现有工具解决配置与编译错误，不把历史 vcpkg tag、编译器补丁号、Qt 二进制哈希对齐作为排障前置；用户手动执行方式和实际结果记录保持，历史完整复现要求保留供后续对照。
- 输入与依赖：T-043/T-044 completed；[A-039 0.3](artifacts/A-039-clean-machine-reproduction-route.md)；WORKSPACE 固定版本；D-012～D-017；历史 T-012/T-013/T-041/T-042 证据；用户已提供的安装与 Qt 配置、编译日志。
- 优先级：未设定；本会话当前执行任务。
- 完成条件与确认方式：用户执行的各阶段有可回溯的命令、实际输入、返回码、结果和失败处理记录；完成 Qt Release/Debug 安装及双配置 smoke、依赖冷构建、三套各 166/166 工程回归、双次同输入组包及个人安装/repair/rollback/uninstall/数据保留验证；SDK 哈希与独立仓库入口关卡闭合。project-manager 汇总本轮证据，由本会话用户确认完整复现完成；保留 D-015 的产品效果、真实 VFR、正式性能及既有分发边界。
- 进展：2026-10-14 已创建任务分支并承接此前 5 个本地复现文档改动。固定产品源码仍精确匹配且 clean；当前用户已开始手动 Qt 构建。只读核对发现 Release 的 Core/QML/Quick/Multimedia 主要库已生成，Debug 仅确认 Core，Debug QML/Quick/Multimedia 库与安装目录关键 SDK 文件尚缺；现有 cache 使用 SDK 10.0.22621.0、CMake 3.29.1 和 Python 3.12 路径。此前 rcc 的 Qt DLL 路径问题已给出修正，尚无用户继续完整 Debug 构建通过的结果。
- 下载来源记录：2026-10-15 补齐 Build Tools 17.14.41 的官方固定下载链接及 17.14.39 历史对照链接，集中记录 Qt 6.11.2 官方归档入口、已知安装/源码/构建/输出目录及历史预期归档哈希。用户本次原始安装器与源码压缩包的本机保存位置、实际来源和文件哈希尚待确认；详见 T-045 过程记录。
- 最新失败与诊断：2026-10-18 用户继续 Debug 构建，在 `[497/5693]` 的 jsRootMetaTypes rcc 步骤再次失败。助手只读版本探测在原环境返回 `0xC0000135`，子进程 PATH 加入 `D:\qt6112\build\qtbase\bin` 后输出 `rcc 6.11.2`、返回 0；尚未读取用户当前 CMD 的 PATH，也未重跑资源生成或构建。用户下一步在同一个编译终端补齐路径并验证 rcc 后继续 Debug 构建，完整结果仍待取得。
- 编译安装后续：2026-10-19 用户报告已完成 Qt 编译和安装。只读核对确认安装根 `D:\qt6112\output` 中四个主要模块的八个双配置 DLL 均存在且版本为 6.11.2，Core 导入库、CMake 配置、安装摘要/清单及部署工具存在；Core 双配置 PE 为 x64，CRT 依赖与配置相符。本轮 Core 双配置及配置摘要三项哈希均不同于历史消费清单，已原样保存；已准备用户手动执行的双配置消费 smoke 命令，运行结果、原始构建/安装返回码及新输入基线仍待补齐。产品 HEAD 重新核对精确匹配 WORKSPACE 且 clean。
- 产品编译入口准备：同日静态核对产品要求 CMake >=3.31，本机 Build Tools 自带 3.31.6-msvc6 可用；固定 vcpkg 可执行文件及产品依赖安装树尚缺。已保存用户在 SDK 验收及本轮输入基线就绪后手动使用 CMake presets 的环境、固定 vcpkg 获取、Debug/Release configure/build 命令；旧封装另有精确 MSVC 19.44.35228 校验，与当前 19.44.35229 不符，连同旧 Qt 哈希留待适配。未下载、bootstrap、配置或编译产品。
- 产品配置尝试：同日用户执行 Release configure，在读取 presets 时被当前 CMake 3.29 系列拒绝，未进入依赖构建。助手仅查询路径和版本，确认 `C:\Program Files\CMake\bin` 为 3.29.1，Build Tools 自带版本为 3.31.6-msvc6，已记录当前 CMD 的 PATH 切换和检查命令；项目最低版本要求保持 3.31，用户重试结果待取得。
- Release 重试：用户已使用 Build Tools CMake 3.31 读取预设，但 `VCPKG_ROOT`、`NINJA_PATH`、`QT_ROOT` 为空，出现无效工具链、Ninja 未设置及后续编译器检测错误。只读确认 VS 自带 vcpkg 已存在，独立固定 checkout 仍缺，失败 Release cache 已落盘；已记录固定版本获取、同一 CMD 完整初始化和 `cmake --fresh --preset windows-msvc-x64-release` 恢复步骤。产品 HEAD 仍匹配，复查工作树 clean，助手未改产品或代运行配置/构建。
- 现有工具恢复准备：2026-10-21 已只读确认 VS 自带 vcpkg 的可执行文件及 CMake 工具链均存在，Ninja、CMake、MSVC 初始化脚本和 Qt package 路径存在；按用户调整，已保存直接使用 VS 内置 vcpkg、初始化本机可用 x64 环境并重新配置 Release 的手动命令。SDK 22621 的关键库和 rc 文件存在，故按可用性选择该 SDK；当前不再要求另克隆固定 vcpkg，实际重试结果待用户提供。
- 成果与验证证据：[A-039 0.3](artifacts/A-039-clean-machine-reproduction-route.md)、[T-044 源码取得记录](evidence/T-044/verification-summary.md)、[T-045 手动复现过程记录](evidence/T-045/verification-summary.md)。后续按用户实际执行逐阶段补充，历史通过结果只作对照。
- 合并与清理状态：待合并；先在本任务 feature 分支持续记录，完整复现和用户确认完成后按 `--ff-only` 合回 `project/space-rhythm` 并验证，再清理分支。
- 阻塞与下一位行动人：用户按最新过程记录直接使用 VS 自带 vcpkg，在同一 CMD 完整初始化 MSVC/Qt/Ninja 后重新配置失败的 Release cache；助手按首个实际错误继续诊断。历史版本对齐不再作为当前排障前置，完整复现与后续测试保持未完成。
- 更新日期：2026-10-21。

## T-044：克隆并核对阶段一固定产品源码
- 负责人：project-manager
- 状态：completed
- 授权来源与日期：2026-10-11，用户明确要求“先把阶段1的源码帮我clone下吧”；目标路径与固定提交沿用已交付 A-039 和 WORKSPACE。
- 变更类型：governance-only
- OPC 开发分支：不适用
- 成果物仓库与开发分支：`git@github.com:yinzhongkai/space-rhythm.git`；仅首次取得源码并检出固定基线，不修改产品跟踪文件、不开展 feature/bugfix。
- 成果物仓库最终合并提交：不适用
- 目标与范围：克隆到当前不存在的 `D:\space-rhythm`，检出 `58144c029091d8390e6e9616233c522c7423ec0e`，核对 origin、HEAD、工作树和阶段入口；不安装工具链、构建依赖或运行产品测试。
- 输入与依赖：WORKSPACE；D-017 confirmed；[A-039 0.1](artifacts/A-039-clean-machine-reproduction-route.md) R0。
- 优先级：高；用户当前直接请求。
- 完成条件与确认方式：声明仓库在声明路径可读，HEAD 精确匹配，工作树干净；记录入口存在性及未解决的 R0 兼容性检查，由负责人核对取源码事实，不替代工程验收。
- 进展：2026-10-11，已在新 `D:\space-rhythm` 完成 clone 和固定提交 detached checkout；origin、HEAD 精确匹配且工作树 clean，8 个阶段入口均存在。静态读取确认测试/交付入口仍含旧内嵌路径与旧 OPC 提交检查，headless 还强制复用依赖，已更正 A-039 后续阶段条件；产品跟踪文件未修改。
- 成果与验证证据：[T-044 源码取得记录](evidence/T-044/verification-summary.md)、[A-039 0.2](artifacts/A-039-clean-machine-reproduction-route.md)；外部仓库完整 HEAD 为 `58144c029091d8390e6e9616233c522c7423ec0e`。
- 合并与清理状态：不适用；首次固定版本 checkout，无产品修改或分支合并。
- 阻塞与下一位行动人：源码获取范围无阻塞并已完成；完整 R0/R4/R6 的独立仓库入口适配仍待后续工程工作，R1～R7 的安装、构建和测试尚未执行。
- 更新日期：2026-10-11。

## T-043：整理当前电脑从干净目录重建与验证路线
- 负责人：project-manager
- 状态：completed
- 授权来源与日期：2026-10-11，用户要求依据现有资料整理从开发环境搭建到最终测试验证的复现路径，并明确选择“在当前电脑从干净目录重建”。
- 变更类型：governance-only
- OPC 开发分支：不适用
- 成果物仓库与开发分支：不适用；仅形成 OPC 治理成果，外部产品源码不修改。
- 成果物仓库最终合并提交：不适用
- 目标与范围：固定 WORKSPACE 源码基线，串联工具链、Qt SDK、非 Qt 依赖、三套工程回归、确定性组包和个人交付验收；核对当前可读资料与本机起点，给出入口、通过条件及执行前必须补齐的缺口。本任务不执行安装、clone、构建或产品测试。
- 输入与依赖：WORKSPACE revision `58144c029091d8390e6e9616233c522c7423ec0e`；A-008/A-009/A-013/A-016/A-017/A-033/A-034/A-037/A-038；D-012～D-017；历史 T-012/T-013/T-041/T-042 证据。
- 优先级：高；用户当前直接请求。
- 完成条件与确认方式：形成可逐阶段执行和核对的复现路线，清楚区分历史通过与本轮未执行；给出固定输入、路径、命令、失败处理及未评估范围；登记索引并完成文档与框架一致性自查，由负责人确认。
- 进展：2026-10-11，已完成 A-039 R0～R7 路线和负责人自查；本机约定产品/SDK/依赖路径不存在，固定产品脚本与归档对象不可读；独立仓库入口核对、新 SDK 哈希消费基线和冷依赖构建已列为明确前置。路线完成不表示本轮环境或产品验证通过。
- 成果与验证证据：[A-039 0.1](artifacts/A-039-clean-machine-reproduction-route.md)；框架只读校验通过（20 个角色、35 份技能、1 个实际项目、1 套模板、800 处本地链接）；6 个 PowerShell 文档命令块仅语法解析通过；`git diff --check` 通过。未执行文档中的安装、clone、构建、测试和交付事务。
- 合并与清理状态：不适用；治理文档变更，不涉及产品分支合并和清理。
- 阻塞与下一位行动人：路线整理无阻塞；实际重建尚未启动，须先执行 A-039 R0 并处理其列明的前置，不能把历史 PASS 作为本轮结果。
- 更新日期：2026-10-11。

## T-042：从新工程根重建并验证个人未签名交付包
- 负责人：release-engineer-windows
- 状态：completed
- 授权来源与日期：2026-09-15，本会话用户明确要求在 `projects/space-rhythm/` 下新建独立目录保存完整产品工程；project-manager 依据 D-016 将发布闭环复验纳入迁移计划。
- 目标与范围：在 T-040/T-041 完成后，从 `projects/space-rhythm/workspace/` 新工程根重建确定性 `unsigned-engineering` 包，验证发布脚本、清单路径、安装事务、正常首启、App/Worker smoke 和核心工作流仍可执行；不修改 D-012/D-013/D-015 的个人使用边界，不批准公开或生产发布。
- 输入与依赖：T-040、T-041 completed；D-012、D-013、D-015、D-016 confirmed；A-033～A-035；迁移前冻结包和证据只读保留。
- 优先级：高；位于工程迁移关键路径末端。
- 完成条件与确认方式：从新工程根生成包和机器可读输入清单；连续两次同输入归档一致；当前 `TIGER` 完成安装、repair、rollback、uninstall、用户数据保留、正常 GUI 首启、App/Worker smoke 和核心工作流；所有路径均指向新工程根且没有依赖根目录旧 `src/tests/tooling/docs/cmake`；输出版本化证据并保持 `candidateEligible=false` 与全部延期未评估边界；负责人自查。
- 进展：2026-09-16，负责人从 `projects/space-rhythm/workspace/` 的提交 `24dd28e7c80ea85cb53558592d705f5dbb1c9645` 连续两次重建 `0.1.0-dev-t042`，两个 44,740,452 字节归档的 SHA-256 均为 `52E0BED1C7342995591D5F33335EF059BB6204BDCA4386E98F2A1A5E133C56B4`。包内输入清单、CMake cache、构建、vcpkg、组包和证据路径均指向新 workspace；仓库根旧 `src/tests/tooling/docs/cmake` 及产品 CMake/vcpkg 入口均不存在，相对 T-041 受测提交的产品/核心工作流源差异为空。当前 `TIGER` 实际通过包校验、安装、拒绝未登记 repair、repair、rollback、已安装校验、卸载、根外用户数据保留、无参数正常 GUI 首启、App/Worker smoke、回滚后 App smoke和 Release 核心工作流；SAC 前后均为 0。
- 成果与验证证据：[A-033 0.3](artifacts/A-033-windows-unsigned-deployment-and-transaction-pipeline.md)、[A-038 0.1](artifacts/A-038-t042-post-migration-personal-unsigned-delivery.md)、[T-042 验证摘要](evidence/T-042/verification-summary.md)及[机器可读证据索引](evidence/T-042/tiger-workspace-delivery-20260916.json)；原始包、清单和日志位于被忽略的 `workspace/out/release/T-042/` 与 `workspace/out/evidence/T-042/`。包保持 `candidateEligible=false`。
- 阻塞与下一位行动人：T-042 执行范围无阻塞并已完成负责人自查。结论仅为 `pass(personal-unsigned,current-TIGER,SAC-off,post-migration-workspace)`；`sacWdacCompatibilityValidated=false`，不宣称 SAC/WDAC 或其他 Windows 兼容，不批准公开/第三方交付或生产发布。产品效果、自然度、真实 VFR 和正式产品性能继续为 `not-evaluated(deferred-to-personal-use-feedback)`；后续个人使用反馈另立缺陷或任务。
- 更新日期：2026-09-16。

## T-041：在新工程根独立复验构建、测试和路径隔离
- 负责人：tester-cpp-qt
- 状态：completed
- 授权来源与日期：2026-09-15，本会话用户明确要求在 `projects/space-rhythm/` 下新建独立目录保存完整产品工程；project-manager 依据 D-016 将独立回归纳入迁移计划。
- 目标与范围：独立确认迁移后的工程从 `projects/space-rhythm/workspace/` 配置、构建和测试，既有公开契约、端到端、故障恢复及路径隔离不因目录变化退化；不替开发修复迁移缺陷，不重开已取消的 T-029。
- 输入与依赖：T-040 completed；D-016 confirmed；A-016、A-017、A-034；迁移前 T-022 三 preset 166/166 基线。
- 优先级：高；位于 T-040 与 T-042 之间。
- 完成条件与确认方式：从新工程根以干净跟踪工作树执行 Windows x64 Debug、CI/RelWithDebInfo、Release 三套统一入口；核对 CTest/JUnit、Qt/QML、真实 UI/Worker、媒体、存储、取消和恢复结果；检查测试临时目录、fixture、生成清单及证据路径不写回仓库根旧工程位置；记录失败、修正归属、测试数量变化和未评估边界，形成版本化证据并由负责人自查。
- 进展：2026-09-16，用户明确要求 tester-cpp-qt 接收并执行 T-041。负责人从受测提交 `616307cfc50c` 创建全新干净 clone，并从其中的 `projects/space-rhythm/workspace/` 通过短 `R:` 映射实际执行 Debug、CI/RelWithDebInfo、Release 三套统一入口；最终各 166/166、0 fail、0 skip，测试数与迁移前 T-022 基线一致，三套 CTest/JUnit、Qt/QML、9 个真实 UI/Worker 场景、媒体、存储、取消恢复及路径隔离均通过。三套最终路径审计都确认配置前/测试后 tracked-clean、CMake/build/vcpkg/证据/TEMP 均属于新 workspace，旧根产品入口与根 `out/` 未被写入。首轮诊断依次暴露干净 clone 缺少被忽略开发音色、深路径 MSVC C1083、`subst` 路径审计误判，均限测试准备/诊断入口修正；另一次 Debug 为 165/166，取消→重连场景约 113 秒后状态为 `failed`，随后在未修改 oracle、测试或产品实现的独立 Debug 中 3.30 秒通过。全部失败证据保留，没有用终态结果覆盖历史。
- 成果与验证证据：[A-037 0.1](artifacts/A-037-t041-post-migration-independent-regression.md)、[T-041 验证摘要](evidence/T-041/verification-summary.md)及[机器可读运行索引](evidence/T-041/runs-v1.json)；原始 JUnit、CTest/Qt 日志、环境、结构化测量、路径审计和逐文件哈希位于被忽略的 `workspace/out/evidence/T-041/`。测试基础设施提交为 `d198c09`、`e8448a3`、`616307c`；没有修改 `src/`、既有 oracle 或被测媒体实现。
- 阻塞与下一位行动人：T-041 的执行范围无阻塞并已完成；最终三套为 `pass(engineering-scope)`，但保留一次未复现 Debug 取消恢复瞬态，不能表述为从未发生或产品质量全绿。产品效果、自然度、真实 VFR 与正式产品性能继续为 `not-evaluated(deferred-to-personal-use-feedback)`。下一行动人为 release-engineer-windows 在后续明确启动后执行 T-042；本会话未启动 T-042。
- 更新日期：2026-09-16。

## T-040：将完整产品工程根迁入项目目录
- 负责人：build-engineer-windows-qt
- 状态：completed
- 授权来源与日期：2026-09-15，本会话用户确认仍使用 `opc` 仓库，并要求在 `projects/space-rhythm/` 下新建独立目录保存完整工程源码；2026-09-16 又在获知 GitHub 自动发现限制后明确要求 `.github/workflows/` 先完全移入 workspace。project-manager 依据已确认范围登记执行任务。
- 目标与范围：新建 `projects/space-rhythm/workspace/`，使用保留 Git 历史的移动，将根 `CMakeLists.txt`、`CMakePresets.json`、`vcpkg.json`、`cmake/`、`src/`、`tests/`、`tooling/`、工程 `docs/` 和 `.github/workflows/` 迁入其中，修订 CMake、preset、Qt/QML、测试、发布脚本、CI 和文档中的有效路径，使该目录成为唯一产品工程根；不修改产品行为或框架规则。
- 输入与依赖：D-016 confirmed；当前 HEAD 与迁移前 T-022/T-038 证据；根工程入口、`.github/workflows/windows-x64.yml`、`.gitignore`；现有 Qt 6.11.2/vcpkg/MSVC 基线。
- 优先级：高；当前迁移关键路径首项。
- 完成条件与确认方式：通过 `git mv` 或等价保留历史的方式完成全部跟踪工程文件迁移；仓库根不再保留产品 `src/tests/tooling/docs/cmake`、产品 CMake/vcpkg 入口或 `.github/workflows/`；迁移后的工作流保存在 `projects/space-rhythm/workspace/.github/workflows/`，并明确记录其不会被 GitHub 自动发现；所有相对路径、本地 Markdown 链接、QML import、CMake source/binary 路径、测试 fixture、发布输入与 Git source-delta 检查均更新；未来构建/测试/发布输出进入 `projects/space-rhythm/workspace/out/`；不得移动或删除根 `out/` 历史证据、冻结包、未跟踪 `package/` 或框架 `scripts/__pycache__/`；至少完成三 preset 配置/编译和构建工程自查，形成版本化迁移说明与证据。
- 进展：2026-09-16，build-engineer-windows-qt 已通过实际 `git mv` 完成全部清单迁移并修订 CMake/preset、Qt/QML、测试、T-029、发布、Git source-delta、CI 和 Markdown 路径。迁移前后跟踪数保持 `cmake=2`、`docs=2`、`src=67`、`tests=67`、`tooling=11`、workflow `=1`；根产品入口已清空，根历史输出与排除项保留。Debug、Release、CI/RelWithDebInfo 三 preset 的 clean configure/build 均通过，87 个生成文件无旧根路径。GitHub Actions 暂时停用是用户已知并确认的迁移结果，不应误报为路径缺陷。
- 成果与验证证据：[A-036 0.1](artifacts/A-036-product-workspace-root-migration.md)、[T-040 验证摘要](evidence/T-040/verification-summary.md)及[机器可读清单](evidence/T-040/migration-inventory-v1.json)；原始日志位于 workspace 被忽略的 `out/evidence/T-040/`。迁移前提交为 `9de4719`。
- 阻塞与下一位行动人：本任务无遗留阻塞；已明确移交 tester-cpp-qt 执行 T-041。T-041/T-042 尚未执行，不得把本任务的 build pass 扩写为测试或发布通过。
- 更新日期：2026-09-16。

## T-039：形成 T-029 所需的视频产品评估输入
- 负责人：product-manager
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-14 明确要求刷新项目资料、核对并按条件关闭 H-001，随后登记并执行下一编号任务，形成 T-029 所需的代表视频集要求、人工标注协议、“卡点自然” rubric、评分尺度、播放条件及效果阈值，并将无法替用户决定的素材、基准硬件和阈值列为最小确认清单；明确禁止使用合成 golden 替代产品数据。
- 目标与范围：在 D-001 已确认产品范围内，把 T-029/A-030 的产品侧缺口整理成可执行输入协议；固定产品视频集的覆盖和元数据要求、人工标注与复核流程、自然度 rubric、五级评分尺度、盲评播放条件、效果与性能指标/比较符/聚合口径，并显式保留真实素材、基准 Windows 硬件和数值阈值的用户确认边界。本任务不选择具体用户视频、不替用户承诺硬件、不编造通过数值、不运行 T-029，也不引入模型。
- 输入与依赖：D-001～D-008 confirmed；A-002 0.2 approved；A-011 0.1、A-016 0.1、A-028 0.2、A-029 0.1、A-030 0.1；T-029 当前 `blocked`；H-001 的项目经理处理结果；本次用户直接授权。
- 优先级：未设定；当前用于解除 T-029 的产品输入阻塞。
- 完成条件与确认方式：形成版本化产品评估输入，覆盖代表视频切片、数据分区和许可/hash、人工标注/复核/分歧处理、人工修正计量、自然度维度与评分锚点、盲评播放条件、逐指标门槛结构和最小用户确认清单；自查与 A-030 输入字段一致，不将 T-028 合成 golden、Wine 性能或未确认数值写为产品通过基线。本任务只要求形成输入协议，不要求用户在同一任务内提供实际素材或数值。
- 进展：已形成并批准 A-031 0.2，固定 `productEvaluationInputVersion=0.1.0`。用户逐项确认 D-009：product-manager 依授权筛选四类 40 个 B 站真实来源并固定时间窗、`4/16/20` 分区与 slice 配额；记录当前 Windows 基准机、720p 代理、线程和预热条件；确认全部效果、人工修正、自然度、评审和性能 gate。T-028 合成 golden 和 Wine 测量仍禁止代替产品数据与 Windows 基准。
- 成果与验证证据：[A-031 0.2：T-029 视频产品评估输入](artifacts/A-031-t029-video-product-evaluation-input.md)，状态 approved；D-009 confirmed；H-012 closed。本轮只进行产品输入确认和只读素材来源/本机信息收集，没有运行 T-029。
- 阻塞与下一位行动人：T-039 范围内无阻塞并已完成；产品输入确认已完成。下一位行动人为 video-algorithm-engineer-cv，依 A-031 0.2 获取实际媒体、复核 slice 配额、冻结 probe/hash 与标注后执行 T-029；本轮用户明确要求 product-manager 不代为执行。
- 更新日期：2026-09-14。

## T-038：验证当前 TIGER 并形成个人未签名交付证据
- 负责人：release-engineer-windows
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交；2026-09-15 又通过 D-015 将 T-029 正式产品效果验收移出本阶段个人试用交付前置。
- 目标与范围：在功能、质量和个人未签名部署流水线就绪后，于用户指定且已关闭 SAC 的当前 `TIGER` 验证安装、首次启动、修复/升级、卸载、回滚、用户数据保留和诊断，形成可追溯的个人交付证据；不验证干净系统兼容矩阵或 SAC/WDAC 兼容，不批准公开分发或生产发布。
- 输入与依赖：T-022、T-037；T-029 已按 D-015 cancelled 且不是本阶段前置；D-004～D-008、D-012、D-013、D-015；最低 Windows 版本仍待确认；A-011 0.1；H-016 closed。
- 优先级：未设定（架构建议：个人交付验证阶段必需）。
- 完成条件与确认方式：在当前 `TIGER` 上复核哈希、明确记录 unsigned 与 SAC-off 状态、依赖、安装/修复或升级/卸载/回滚、首次启动和核心工作流；记录系统版本、安全策略适用边界、环境、命令、结果、失败与未覆盖项，输出个人未签名交付证据包。必须注明 `productEffectEvaluation=not-evaluated(deferred-to-personal-use-feedback)`；不得把结果外推为产品效果/VFR通过、SAC/WDAC 兼容、干净 Windows 兼容矩阵、公开分发或生产发布；负责人自查。
- 进展：2026-09-15，用户先通过 D-012 将任务收口为个人未签名交付验证，通过 D-013 指定当前 `TIGER` 且 SAC 状态为 0，并通过 D-015 将产品效果验收延期。同日 T-022/T-037 completed 后，release-engineer-windows 在当前主机完成 T-038。最终包源/验证器提交为 `bd9eb97a3b538550790d340b6117362184ee65f2`，ZIP 为 44,740,342 字节、SHA-256 `2CC3F8B4AC5A6BC4B3EE8CC42C8305094F372A9E16F9DCAF937B59872FF8C3E6`；相同 OutputRoot 连续两次生成一致。完整事务、无参数正常 GUI 首启、App/Worker smoke、T-022 Release 核心工作流、repair/rollback/installed validate/回滚后 smoke/uninstall 和根外用户数据保留均实际通过，策略状态前后为 0。修复前 Worker 在重定向 stdout 时 exit 0 但 marker 丢失，已显式 flush、重建包并以无重试 smoke 通过；Qt Test harness 的两次失败也保留在结构化证据中。`productEffectEvaluation=not-evaluated(deferred-to-personal-use-feedback)`，不外推 SAC/WDAC、干净 Windows、产品效果或发布资格。
- 成果与验证证据：[A-035 0.1](artifacts/A-035-windows-personal-unsigned-delivery-validation.md)、[T-038 验证摘要](evidence/T-038/verification-summary.md)、[TIGER 机器可读证据](evidence/T-038/tiger-personal-delivery-20260915.json)、[A-033 0.2](artifacts/A-033-windows-unsigned-deployment-and-transaction-pipeline.md)、[A-034 0.1](artifacts/A-034-t022-engineering-e2e-fault-recovery-quality-gates.md)及 `tests/release/Test-PersonalDelivery.ps1`。完整原始证据位于被忽略的 `out/evidence/T-038/`，冻结生成物位于 `out/release/T-038/`。
- 阻塞与下一位行动人：T-038 在 D-012/D-013/D-015 范围内无阻塞并已完成，H-010 已由发起人 architect 核对关闭；D-016 迁移后的 T-042 也已从新 workspace 重建并复验个人未签名包。包继续为 `unsigned-engineering`、`candidateEligible=false`；后续个人试用反馈若发现问题，应另建缺陷/任务。最低 Windows、正式 H.264/AAC/容器、VC Runtime、其他主机和 SAC/WDAC 兼容仍未评估。
- 更新日期：2026-09-15。

## T-037：建立 Windows 个人未签名部署与事务安装流水线
- 负责人：release-engineer-windows
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交。
- 目标与范围：从受控构建产物建立仅供用户本人在自有 Windows 电脑上使用的应用私有部署、安装/修复/升级/卸载和回滚流水线；输出明确标记为 `unsigned-engineering`，不使用签名凭据、不承诺 SAC/WDAC 兼容、不公开分发或发布产品。
- 输入与依赖：T-013、T-019、T-032、T-035、T-036；D-004～D-008、D-012、D-013；最低 Windows 版本待确认；A-011 0.1；H-016 closed。
- 优先级：未设定（架构建议：功能闭环后启动）。
- 完成条件与确认方式：部署清单仅使用受控产物；应用、Qt、运行库、插件和原生依赖采用私有布局；安装、修复/升级、卸载和失败回滚边界明确；生成可复现脚本、日志、哈希、SBOM 和许可证包；所有输出显式标记 unsigned、个人使用与不兼容 SAC/WDAC 的边界，并在 D-013 指定的当前 `TIGER` 完成 App/Worker smoke。独立 GUI 安装器和代码签名不作为本阶段完成条件；负责人自查。
- 进展：2026-09-15，已按 D-012/D-013 收口个人未签名范围。流水线固定核对 Qt/`windeployqt`/vcpkg，执行 dry-run 来源门禁、实际部署与递归 PE 导入闭包校验，生成 runtime/payload/bundle hash、build-inputs schema 3、SPDX 2.3、上游 SPDX、许可证/notices、Qt 替换说明、known limitations 和无凭据 signing request；schema 3 明确写入用户本人、自有 Windows、禁止公开/第三方交付且不宣称 SAC/WDAC 兼容。显式路径事务工具覆盖 install、含未登记文件时拒绝 repair、repair、rollback、installed validate、uninstall 和根外用户数据保留。由已提交源 `02c65ce4b596675d102ed3c82459528b60f63297` 生成的最新 ZIP 大小为 44,725,623 字节，SHA-256 为 `CD94BC9CABF1B0AD29062EE39DD14DEBCBF2AAEB6B777D69036874221D8C634C`，相同输入连续两次归档一致；闭包为 81 个 PE/103,338,584 字节，78 个未签名。当前 `TIGER` 的 `VerifiedAndReputablePolicyState` 在验证前后均为 0；同一次完整验证中 App 以 `SPACE_RHYTHM_APP_SMOKE_OK Qt=6.11.2 arch=x64` 退出 0，Worker 以 `SPACE_RHYTHM_WORKER_SMOKE_OK Qt=6.11.2 arch=x64` 退出 0，随后完整卸载、安装根清除且根外数据哨兵保留。该结果只适用于 SAC-off 的当前主机，不构成 SAC/WDAC 兼容证据。
- 成果与验证证据：[A-033 0.2](artifacts/A-033-windows-unsigned-deployment-and-transaction-pipeline.md)、[T-037 个人未签名验证摘要](evidence/T-037/verification-summary.md)、[TIGER SAC-off 结构化证据](evidence/T-037/tiger-sac-off-smoke-20260915.json)、[使用说明](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/docs/windows-unsigned-release.md)及 `tooling/windows/Invoke-UnsignedRelease.ps1`、`tooling/windows/Invoke-UnsignedInstallTransaction.ps1`、`tests/release/Test-UnsignedPackage.ps1`。完整生成物位于被忽略的 `out/release/T-037/`。
- 阻塞与下一位行动人：T-037 在 D-012/D-013 范围内无阻塞并已完成。包继续强制标记 `unsigned-engineering`、`candidateEligible=false`，不得称为发布候选、生产发布物或 SAC/WDAC 兼容包。下一位行动人为 release-engineer-windows：待 T-022 完成后按 T-038 在同一当前主机形成个人交付证据；最低 Windows、正式媒体格式/H.264/AAC 和产品默认资产继续按各自责任链处理。
- 更新日期：2026-09-15。

## T-036：制定 Windows 发布输入、许可证与 SBOM 计划
- 负责人：release-engineer-windows
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交。
- 目标与范围：定义发布候选输入、部署布局、依赖/SBOM/许可证材料、安装事务、签名隔离和干净环境验证计划；不作法律结论，不接触凭据，不执行生产发布。
- 输入与依赖：D-004～D-008，A-004 0.5、A-005 0.3、A-006 0.1 WP-10、A-009 0.1、A-011 0.1；可与实现任务并行。
- 优先级：未设定（架构建议：立即启动，以提前暴露分发风险）。
- 完成条件与确认方式：列出源提交、构建预设、工具链、依赖、测试和版本冻结输入；定义私有部署、安装/升级/卸载/回滚、用户数据、缓存和日志边界；建立 Qt/FFmpeg/OpenCV/FFT/音色/模型/安装器许可证与 SBOM 字段；列出签名、最低 Windows 和渠道待决定项；形成版本化计划并自查。
- 进展：2026-09-14，release-engineer-windows 按用户指令完成会话初始化并接收 H-010；形成 A-032 0.1，覆盖发布输入冻结、私有依赖布局、安装/升级/卸载/回滚和用户数据边界、SBOM/许可证字段、签名隔离、干净 Windows 矩阵及待确认项。实际运行当前 Release 安装阶段：`windeployqt` 成功生成闭包，严格 App smoke 以 `0xC0E90002` 失败；Code Integrity 3033/3077 将根因定位到未签名 `Qt6QmlMeta.dll` 不满足 `VerifiedAndReputableDesktop` 策略。已完成不修改策略/白名单/签名的受控取证和 `windeployqt` 缩减 dry-run。
- 成果与验证证据：[A-032 0.1](artifacts/A-032-windows-release-input-license-sbom-plan.md)、[T-036 可复核摘要](evidence/T-036/verification-summary.md)；完整机器日志位于被忽略的 `out/evidence/T-036/`。
- 阻塞与下一位行动人：T-036 计划完成条件已满足。依据 D-012/D-013，T-037/T-038 改走当前 `TIGER` 上的个人未签名工程包路线，不再等待 H-015、H-016、签名证书、发布渠道或独立 GUI 安装器；下一步由 release-engineer-windows 在当前主机收口 T-037。最低 Windows 和正式格式/H.264 后端仍按各自责任链确认。
- 更新日期：2026-09-15。

## T-035：验证屏上/离屏一致性、GPU 降级与渲染性能
- 负责人：graphics-engineer-qt-scenegraph
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交。
- 目标与范围：让预览与导出复用同一渲染配方和核心数据，建立 GPU 能力探测、降级、设备差异和性能证据；不负责媒体编码或发布批准。
- 输入与依赖：T-025、T-032、T-034；基准硬件和像素容差待确认；A-011 0.1。完成后的离屏帧由媒体导出任务消费，该下游关系不是本任务前置。
- 优先级：未设定（架构建议：视觉模板基础完成后启动）。
- 完成条件与确认方式：相同事件修订、特征、参数、尺寸、帧时间和种子产生可解释的屏上/离屏等价结果；输出帧接口可由媒体层消费；记录帧时间、CPU/GPU、显存和上传量；低能力设备有明确降级与诊断；负责人自测并保存兼容/性能证据。
- 进展：2026-09-11，完成 offscreen schema/contract 0.1.0 和 `SpaceRhythm::OffscreenRendering`：默认 D3D11 GPU 使用公共 `QQuickGraphicsDevice/QQuickRenderControl/QQuickRenderTarget`，Qt Software 使用公共 paint-device fallback；两者固定复用同一 immutable snapshot、recipe、`build_geometry_frame()`、帧时间和 seed，输出 A-021 RGBA8/sRGB/top-down `RenderedFrame/FrameLease` 并沿用 lease 级有界背压。实现能力探测、进程级后端边界、结构化 render/device-lost diagnostic、旧 generation/session 终止和新 generation 重建；未使用 Qt 私有 API。
- 成果与验证证据：[A-025 0.1](artifacts/A-025-qt-offscreen-rendering-and-measurements.md)、[公共接口](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/include/space_rhythm/rendering/offscreen_renderer.hpp)、[实现](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/offscreen_renderer.cpp)、[7 项 GoogleTest](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/unit/offscreen_rendering_test.cpp)、[机器可读测量](evidence/T-035/measurements-v1.json)及[验证摘要](evidence/T-035/verification-summary.md)。本机 software/GPU 各三模板屏上/离屏 exact hash 均相等，六组 max diff=0、diff pixels=0；帧/CPU/geometry/readback、上传顶点/bytes、working set 已实测，GPU frame time/动态显存占用明确 unavailable。最终 T-035 2/2 CTest 进程、内部 7/7 case 通过；T-033～T-035 合并回归 31/31 通过。
- 阻塞与下一位行动人：T-035 无实现阻塞并按负责人完成条件结束。基准 GPU、像素容差和性能阈值尚未确认，全部结果仅为 `measured/not-evaluated`，不作性能/视觉批准。H-009 仍保持 accepted，下一行动人为 architect，验收 T-033～T-035 后决定关闭。
- 更新日期：2026-09-11。

## T-034：实现高密度时间线、波形与三类视觉模板
- 负责人：graphics-engineer-qt-scenegraph
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交。
- 目标与范围：使用 Qt Quick Scene Graph 实现高密度事件/波形绘制和波形/示波器、频谱几何、粒子或线条脉冲三类基础模板；不实现产品工作流、音频分析或媒体编码。
- 输入与依赖：T-012、T-014 和 D-003 已完成/确认；仍依赖 T-013、T-030、T-033；A-011 0.1。
- 优先级：未设定（架构建议：工程骨架和契约就绪后启动）。
- 完成条件与确认方式：高密度数据采用批量几何/纹理/等价方案而非一点一个 QML Item；三类模板参数、范围、默认值和随机种子版本化；线程与 GPU 资源生命周期符合契约；具备裁剪、空输入、极密数据和设备恢复自测；形成可供 UI 和离屏路径消费的模块。
- 进展：2026-09-11，完成 geometry schema 1/contract 0.1.0 的纯 C++ 几何核心和公共 Qt Scene Graph 适配：事件时间线按像素聚合，波形按像素 min/max envelope，频谱按宽度分组取峰值，节奏脉冲由版本化 seed 稳定生成；三模板均为 1.0.0，参数范围、工程默认值、摘要、批次/总顶点上限版本化。`SceneGraphRenderItem` 仅在 `updatePaintNode()` 创建/复用 `QSGGeometryNode`，使用动态批量顶点和 device generation 重建；屏上与后续离屏共用 `build_geometry_frame()`。未执行 T-035。
- 成果与验证证据：[A-022 0.1](artifacts/A-022-batched-scene-graph-visual-templates.md)、[几何公共接口](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/include/space_rhythm/rendering/geometry_core.hpp)、[Scene Graph 公共接口](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/include/space_rhythm/rendering/scene_graph_render_item.hpp)、[实现](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/geometry_core.cpp)、[Qt 适配](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/scene_graph_render_item.cpp)、[9 项几何 GoogleTest](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/unit/render_geometry_test.cpp)、[2 项 QSG GoogleTest](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/unit/render_scene_graph_test.cpp)及[验证摘要](evidence/T-034/verification-summary.md)。Windows x64 Debug `/W4 /WX` 全目标构建通过，最终 T-034 专项 11/11 通过。
- 阻塞与下一位行动人：T-034 无阻塞并按完成条件结束。视觉风格、效果/性能门槛、基准 GPU、像素容差和设备矩阵仍未确认，不在本任务宣称通过。T-035 保持 todo，须由用户另行明确启动；H-009 在 T-035 完成前保持 accepted。
- 更新日期：2026-09-11。

## T-033：定义 RenderRecipe、渲染线程与离屏接口契约
- 负责人：graphics-engineer-qt-scenegraph
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交。
- 目标与范围：定义版本化渲染配方、数据快照、界面/渲染线程边界、GPU 资源生命周期、命中接口及离屏帧契约；不冻结后端私有 API，不改变 UI 或核心事件语义。
- 输入与依赖：A-004 0.5、A-005 0.4、A-006 0.1 WP-07、A-011 0.1，D-003 confirmed；与 T-014/T-024/T-030/T-017 对齐，可先用接口草案和测试向量。
- 优先级：未设定（架构建议：立即启动）。
- 完成条件与确认方式：RenderRecipe 含修订、特征、模板参数、尺寸、时间范围、帧率、颜色和种子；明确不可变快照、节点/资源创建更新释放、设备丢失、错误和版本兼容；离屏输出含帧时间、格式、所有权和背压；形成版本化契约及边界测试向量，负责人自查。
- 进展：2026-09-11，完成 `renderContractVersion 0.1.0/schema 1` 的纯 C++ 契约：版本化 RenderRecipe、深拷贝不可变 RenderSnapshot、精确帧时间、整数坐标/命中、Scene Graph device generation 生命周期、RGBA8/sRGB/top-down 离屏帧、FrameLease 与按在途 lease 计数的有界背压/取消/设备丢失语义。明确 QQuickItem/QSGGeometryNode 只在 `updatePaintNode()` 渲染线程同步点更新、UI 线程只交换快照、资源经 render job/invalidation 清理；仅使用 Qt 公共 API，未实现 T-034。
- 成果与验证证据：[A-021 0.1](artifacts/A-021-render-recipe-thread-offscreen-contract.md)、[公共接口](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/include/space_rhythm/rendering/render_contract.hpp)、[实现](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/render_contract.cpp)、[GoogleTest 契约向量](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/contract/render_public_contract_test.cpp)及[验证摘要](evidence/T-033/verification-summary.md)。Windows x64 Debug `/W4 /WX` 全目标构建通过，`RenderContractVectors.*` 18/18 通过。
- 阻塞与下一位行动人：T-033 无阻塞并按完成条件结束。T-034/T-035 均未启动；视觉风格、实际模板参数、基准 GPU 与像素/性能容差仍留给后续任务。须由用户另行明确启动 T-034，H-009 在 T-033～T-035 全部完成前保持 accepted。
- 更新日期：2026-09-11。

## T-032：实现事件音色触发、确定性混音、试听与离线输出
- 负责人：audio-dsp-engineer
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交。
- 目标与范围：实现事件到音色映射、采样精确触发、重叠/尾音、增益/削波控制、确定性混音、Qt 设备试听及 PCM/WAV 输出；不负责媒体容器封装或音色许可决定。
- 输入与依赖：T-012 和 D-003 已完成/确认；仍依赖 T-013、T-015、T-016、T-030、T-031及合法音色输入；A-011 0.1。完成后的混音 PCM 由媒体导出和离屏图形任务消费，这些下游关系不是本任务前置。
- 优先级：未设定（架构建议：节奏特征和核心事件就绪后启动）。
- 完成条件与确认方式：相同事件、音色、参数和种子产生等价 PCM；试听与离线复用混音核心，设备失败不破坏离线输出；重叠、尾音、非有限值、峰值与削波受控；合法测试音色有来源/许可/哈希；提交自动化测试、WAV/PCM 黄金结果和性能记录。
- 进展：2026-09-11，用户明确启动 T-032；前置与 A-018 三个 CC0 测试音色已满足。已实现纯 C++ Q23 确定性混音、EventKind→音色映射、nearest-even 采样触发、重叠/尾音/增益/声像/硬削波、PCM/WAV 输出及只传输同一核心 PCM 的 QAudioSink 适配。测试音色继续只用于测试，不登记产品默认音色。
- 成果与验证证据：[A-020 0.1](artifacts/A-020-audio-rendering-and-preview-implementation.md)、[T-032 验证摘要](evidence/T-032/verification-summary.md)、[render oracle](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/audio/render-oracles-v1.json)。Debug/CI 功能与 golden 有 13/13 同源成功记录，Release 同源专项曾 14/14；最终复跑时 Release 单元进程也受 WDAC/SAC 阻断，最新 Release 专项不宣称通过。Release 实测 140,724,290 frames/s、峰值工作集 243,499,008 bytes、取消延迟 0.085 ms，均为 measured/not-evaluated。
- 阻塞与下一位行动人：任务实现无阻塞。T021-ENV-001/WDAC-SAC 阻止最新 Release 单元门禁；产品默认音色、效果/性能阈值、声卡矩阵与完整发布门禁仍待对应责任人和确认人，全仓 Release 另有非 T-032 Qt smoke 缺口。H-008 由发起人按流程关闭；本成员停止，不启动后续任务。
- 更新日期：2026-09-11。

## T-031：实现音频特征、瞬态和节拍候选分析
- 负责人：audio-dsp-engineer
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交。
- 目标与范围：实现短时能量、频段能量、谱变化、瞬态、节拍和置信度等 C/C++ DSP 分析；不直接修改核心时间线，不把低置信度素材伪装成稳定节拍。
- 输入与依赖：T-013、T-014、T-017、T-018、T-030 已完成，D-003 已确认 C++ DSP + KissFFT 总体路线；A-011 0.1、A-012 0.1、A-014 0.4、A-015 0.3、A-016 0.1、A-017 0.2、A-018 0.2。
- 优先级：未设定（架构建议：PCM 契约和媒体输入就绪后启动）。
- 完成条件与确认方式：窗、步长、FFT、平滑、峰值和置信度参数版本化；输出候选含时间、类型、强度、置信度、来源和失败原因；固定 PCM 结果确定性；覆盖稳定节拍、变速、自由节奏、弱瞬态、噪声和静音；记录吞吐、内存、取消延迟和数值容差，负责人提交自测。
- 进展：2026-09-10，用户明确确认全部前置满足并启动；audio-dsp-engineer 已完成 A-018 PCM 窄适配、周期 Hann/KissFFT 分析、短时/频段能量、谱变化、瞬态/节拍候选、置信度、稳定排序、错误/取消/资源限制及 Windows 验证。2026-09-11，用户明确授权把已 `completed` 的 T-031 作为 H-011 验收修订重新置为 `in_progress`；修订删除调用者补填媒体事实的 `PcmAdapterContext`，直接消费 `156b19f` 的媒体 schema 2 `PcmBuffer`，完成真实管线和 fail-closed 回归后恢复 `completed`。算法、参数、oracle、固定 baseline 均未改变，T-032 未执行。
- 成果与验证证据：[A-019 0.2：音频特征、瞬态与节拍候选实现和算法 oracle](artifacts/A-019-audio-analysis-implementation-and-oracles.md)、[A-018 0.2](artifacts/A-018-audio-dsp-pcm-feature-candidate-contract.md)、[公共接口](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/audio_analysis/include/space_rhythm/audio/analysis.hpp)、[实现](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/audio_analysis/analysis.cpp)、[A-018 算法 oracle](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/audio/algorithm-oracles-v1.json)、[GoogleTest](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/unit/audio_analysis_test.cpp)及[验证摘要](evidence/T-031/verification-summary.md)。原三配置专项各 17/17；本次验收修订 Debug、CI/RelWithDebInfo、Release 各 22/22，CI 媒体专项另 27/27。Debug 前两次曾被 WDAC 在断言前阻止，最终重建复跑通过；既有性能实测继续有效，未确认阈值保持 `measured/not-evaluated`。
- 阻塞与下一位行动人：T-031 功能与验收修订完成，无实现阻塞；H-011 已由发起人验收并关闭。T021-ENV-001 的项目级环境问题仍按原任务记录，本次 Debug 瞬态不改写该结论。T-032 保持 `todo`，须由用户另行明确启动。
- 更新日期：2026-09-11。

## T-030：定义 PCM、采样时间、音频特征与测试音色契约
- 负责人：audio-dsp-engineer
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交。
- 目标与范围：定义 DSP 输入 PCM、采样时间、缓冲所有权、特征/候选、参数、错误和测试音色边界；不冻结 FFT 后端或随包音色，不重定义媒体 PTS 或核心事件。
- 输入与依赖：A-004 0.5、A-006 0.1 WP-06、A-011 0.1、A-012 0.1、A-014 0.4、A-015 0.3、A-016 0.1；T-014/T-017/T-018/T-020 已完成并已对齐。
- 优先级：未设定（架构建议：立即启动）。
- 完成条件与确认方式：明确格式、采样率、声道、交错、有效帧、起点、重采样延迟、样本索引到 timeNs 舍入；定义特征帧、候选、置信度、错误和版本兼容；建立脉冲、节拍、变速、噪声、静音等可生成黄金样例和合法测试音色清单；形成版本化契约及测试向量，负责人自查。
- 进展：2026-09-10，audio-dsp-engineer 依据用户明确指令接收 H-008，并完成 `dspContractVersion 0.1.0`。契约已收窄 A-015 实际 interleaved float PCM，冻结 segment/采样索引/重采样证据、精确 TimeNs 舍入、lease 生命周期、特征/候选 DTO、低置信语义、版本/摘要、错误及消费者边界；未实现分析或混音算法。
- 成果与验证证据：[A-018 0.2：音频 DSP PCM、特征、候选与测试音色契约](artifacts/A-018-audio-dsp-pcm-feature-candidate-contract.md)、[向量清单](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/audio/fixtures-v1.json)、[生成/校验器](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/audio/Generate-AudioDspVectors.ps1)、[实际 SHA-256 证据](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/audio/generated/actual-hashes-v1.json)与[许可声明](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/audio/LICENSE.md)。10 项 CC0 合成向量（含 3 个合法测试音色）在生成模式和 `-ValidateOnly` 模式均通过 hash、长度、schema、许可和登记自检；2026-09-11 的 0.2 修订已对齐媒体 schema 2 直接消费边界。
- 阻塞与下一位行动人：T-030 无阻塞并按完成条件结束。原媒体 provenance 缺口已由提交 `156b19f` 补齐并经 T-031 消费方验收，H-011 已关闭；缺字段、旧 schema 或矛盾 trace 继续 fail closed。T-032 保持 `todo`，须由用户另行明确启动。
- 更新日期：2026-09-11。

## T-029：评估视频卡点效果、性能并执行可选模型门禁
- 负责人：video-algorithm-engineer-cv
- 状态：cancelled
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交；同一用户于 2026-09-14 明确授权启动 T-029，并要求纳入代表产品视频与人工标注、“卡点自然”评估口径、基准硬件和效果/性能阈值；随后要求按 A-031 0.2 获取实际视频。D-010/A-031 0.3 形成后，用户再次明确继续 T-029，仅获取/probe 4 个替换来源、更新 manifest 和验证配额，满足后核对 H-013；暂时禁止越过真人裁决标注和 Windows 基准条件运行正式 classic 门禁。2026-09-15，用户在获知独立性和外推限制后确认 D-014，将本阶段主观评审改为个人单用户验收；同日又明确要求依据 A-031 0.5/D-014 继续准备 `USER-01` 三阶段流程，并在当前 `TIGER` 最佳性能模式下执行 T-028 Release PE 一次预热加五次正式测量；真实 VFR 和 overall 门禁不变。
- 目标与范围：在代表性数据上评估镜头、运动和动作候选的效果、可解释性、人工修正量与性能，决定是否具备进入可选模型评估的证据；不自行确定产品门槛或引入模型。
- 输入与依赖：T-027、T-028 已完成；D-009～D-011、D-014 confirmed；A-031 0.5 approved，已确认 40 条 B 站产品主集、独立真实 VFR 技术集双 gate 和个人单用户验收协议，H-017 已由发起人复核关闭；A-011 0.1、A-028 0.2、A-029 0.1、A-030 0.4。
- 优先级：未设定（架构建议：经典算法可运行后启动）。
- 完成条件与确认方式：按样本类别报告命中、误报、时间误差、人工修正量或确认的等价指标；记录吞吐、内存、线程和取消；列出已知失败模式；经典算法未达门槛时提交模型收益、运行时、许可、CPU/GPU 和包体影响，等待新决定；形成可复核效果/性能报告。
- 进展：负责人按 D-010/A-031 0.3 获取并 probe `GAME-004`、`TRAVEL-001`、`TRAVEL-007`、`LIFE-007` 四个替换来源，保留其余 36 个代理，形成 dataset 0.2.0。40/40 媒体 SHA 复核一致，总计 1,359,437,599 bytes、1,815.044 秒；来源时间窗、`calibration/tuning/final=4/16/20` 及舞蹈/游戏/旅行/生活各 10 条均通过。实际结果同时否定 D-010 的 VFR 选源假设：完整数据为 CFR 40、VFR 0。2026-09-15 接收 A-031 0.5/D-014/H-017 后，负责人建立 `USER-01` 参考制作、隐藏随机化 A/B 盲评和人工修正三阶段工具/界面/冻结校验；重新核对 40/40 媒体和源逐帧 PTS，生成 40 个 Git 忽略的静音 H.264 预览，并冻结 preview ordinal→source true `timeNs` 映射。参考会话 40 条中 final 20 条，界面已可用；用户首次导出的 40/40 submission 结构完整，但 40 条 `events` 全部为空且 `modificationLog=0`，未冻结为有效人工参考。当前 `TIGER` 的 AC Best Performance overlay 和 SAC=0 已同轮保存，T-028 Release PE 在 OpenCV 8/FFmpeg 2 线程下完成一组有效 1 warmup + 5 measured；wall 样本 `201162/186496/175500/174688/176782 us`、取消 P95 `2557 us`，原生视频分析单测 8/8 通过。该 synthetic 160×90 基线仅证明主机/PE 就绪，不构成正式 T-029 P-*；未运行产品/VFR 正式 classic，未提出模型方案、未引入 ONNX。
- 成果与验证证据：[A-030 0.4](artifacts/A-030-video-product-evaluation-and-model-gate.md)、[A-031 0.5](artifacts/A-031-t029-video-product-evaluation-input.md)、D-010/D-011/D-014 confirmed、H-017 closed、[dataset 0.2.0 manifest](evidence/T-029/product-dataset-manifest-v2.json)、[execution-readiness-v4](evidence/T-029/execution-readiness-v4.json)、[TIGER Windows Release 基线](evidence/T-029/windows-release-baseline-v1.json)、[T-028 PE 原始 1+5](evidence/T-029/t028-release-windows-measurement-v1.json)、[USER-01 工作流工具](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/evaluation/video/prepare_user01_workflow.py)及[操作界面说明](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/evaluation/video/user01-app/README.md)。实际媒体、预览、会话、草稿、隐藏答案表和人工结果均留在 Git 忽略的 `out/`。
- 阻塞与下一位行动人：用户于 2026-09-15 明确要求跳过本步骤、改为个人实际使用中发现问题后反馈；D-015 confirmed 后，T-029 在当前阶段取消，H-013/H-014 同步取消。T-022/T-038 后续工程与个人交付验证均已完成，H-007 已由发起人依据 `T-027/T-028 completed + T-029 cancelled` 关闭。现有结果保持 `not-evaluated`，不得将取消或空 submission 解释为通过；未来只有用户基于实际问题明确要求时才新建缺陷任务或重开 T-029。
- 更新日期：2026-09-15。

## T-028：实现经典镜头、运动与动作峰值分析
- 负责人：video-algorithm-engineer-cv
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交；同一用户于 2026-09-14 明确要求刷新身份后执行 T-028，生成真实 golden 并完成确定性、PTS/VFR、有界内存、取消及性能自测，同时不得提前启动 T-029。
- 目标与范围：基于 C++/OpenCV 和代理帧实现镜头切换、全局/局部运动曲线与动作峰值候选；不直接融合或覆盖核心时间线，不默认引入模型。
- 输入与依赖：T-013、T-014、T-017、T-018、T-020、T-027 已完成，D-003 已确认 OpenCV 经典算法路线；A-011 0.1、A-012 0.1、A-014 0.4、A-015 0.3、A-016 0.1、A-028 0.1。
- 优先级：未设定（架构建议：工程、媒体和契约就绪后启动）。
- 完成条件与确认方式：输出 shot/motion_peak/action_peak 的 timeNs、强度、置信度、来源、算法/参数版本和低质量原因；真实 PTS/VFR 映射正确；相同输入与参数结果可复现；覆盖闪烁、运镜、局部动作、快切、慢切和静止样例；使用有界内存并支持取消；负责人提交单元、黄金和性能自测。
- 进展：video-algorithm-engineer-cv 于 2026-09-14 完成 `SpaceRhythm::VideoAnalysis`：OpenCV 4.12.0 经典硬切/渐变/flash、Farneback 全局/局部运动、局部显著性及 acceleration/reversal/PTS-window stop 动作峰；直接消费媒体 schema 2 真实 `timeNs`，输出 core schema 1 稳定候选、算法/参数摘要、置信度和低质量原因。10 项 CC0 配方已由固定 FFmpeg 8.1.2 生成真实 FFV1 golden，连续两次生成 hash 一致；三套 `/W4 /WX` 构建目标通过，三套最终 Windows PE 在 Wine 8.0 隔离环境各 8/8 测试通过，覆盖确定性、PTS 回跳/VFR、有界内存和取消。2026-09-15 在 D-013 的当前 TIGER SAC=0 范围内，Release benchmark 增加可复核的显式运行次数并固定 OpenCV 8/FFmpeg 2 线程；原生完成 1 warmup + 5 measured 和视频分析单测 8/8。合成集效果及 Release 性能均只记为 `measured/not-evaluated`。
- 成果与验证证据：[A-029 0.1：经典视频分析实现、真实 golden 与自测](artifacts/A-029-classic-video-analysis-and-golden.md)、[公共接口](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/video_analysis/include/space_rhythm/video/analysis.hpp)、[实现](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/video_analysis/analysis.cpp)、[真实 golden manifest](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/video/fixtures-v1.json)、[实际 hash/ffprobe 证据](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/video/generated/actual-hashes-and-probe-v1.json)、[GoogleTest](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/unit/video_analysis_test.cpp)、[历史验证摘要](evidence/T-028/verification-summary.md)、[当前 TIGER 原生 Release 基线](evidence/T-029/windows-release-baseline-v1.json)及[1+5 原始结果](evidence/T-029/t028-release-windows-measurement-v1.json)。合成矩阵 shot/motion/action 分别为 5/0/0、5/0/0、4/0/0（TP/FP/FN），仅为 `measured/not-evaluated`。
- 阻塞与下一位行动人：负责人范围内实现和自测无阻塞；历史 SAC/WDAC 拒绝证据继续保留，但当前 D-013 个人未签名范围已允许同一目标在 TIGER 原生运行。T-029 已由用户另行启动且当前 blocked，不能把 T-028 synthetic 测量代替产品/VFR 正式门禁。
- 更新日期：2026-09-14。

## T-027：建立视频分析契约、样本矩阵和效果指标
- 负责人：video-algorithm-engineer-cv
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交；同一用户于 2026-09-14 明确要求初始化成员身份、接收 H-007 并执行 T-027，完成后才进入 T-028/T-029。
- 目标与范围：定义代理帧输入、视频候选、参数/算法版本、失败诊断、代表性样本和效果/性能测量方法；不设定未经产品确认的门槛，不重定义媒体或核心时间。
- 输入与依赖：A-002 0.2、A-004 0.5、A-005 0.4、A-006 0.1 WP-05、A-011 0.1、A-012 0.1、A-014 0.4、A-015 0.3、A-016 0.1；D-001～D-008 confirmed；T-013/T-014/T-017/T-018/T-020 已完成，可立即开展。
- 优先级：未设定（架构建议：立即启动）。
- 完成条件与确认方式：输入明确帧格式、尺寸、方向、真实 timeNs、代理映射和生命周期；候选含类型、时间、强度、置信度、来源、版本和低质量原因；样本覆盖快/慢切、闪烁、运镜、局部动作、静止和慢镜头并登记来源/许可/哈希；指标区分效果、人工修正量和性能，未定阈值标明待确认；形成版本化成果并自查。
- 进展：video-algorithm-engineer-cv 已于 2026-09-14 完成身份与有效知识刷新并接收 H-007；形成 A-028 0.1，冻结 media schema 2 真实 `timeNs` 输入、core `AnalysisCandidate` 输出、shot/motion_peak/action_peak 语义、稳定版本/ID/排序、PPM 强度/置信度、低质量 token、确定性匹配及效果/人工修正/性能测量口径。另建立 10 项 CC0 合成样本配方和标注矩阵，覆盖 9 类必需场景；实际媒体字节留给 T-028 固定生成器产生。
- 成果与验证证据：[A-028 0.1：视频分析输入/输出契约、代表样本与效果指标](artifacts/A-028-video-analysis-contract-sample-metrics.md)、[样本 manifest](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/video/fixtures-v1.json)、[manifest 校验器](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/video/Test-GoldenVideoManifest.ps1)、[许可声明](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/video/LICENSE.md)及[T-027 验证摘要](evidence/T-027/verification-summary.md)。校验器实际返回 `GOLDEN_VIDEO_MANIFEST=PASS fixtures=10 coverage=9 contract=0.1.0`；JSON、本地链接和 `git diff --check` 通过。系统 Python/工作区 Python 分别因占位符/PyYAML 缺失而未运行框架 YAML 校验，明确记为 unavailable。
- 阻塞与下一位行动人：T-027 无阻塞且已完成；下一步由 video-algorithm-engineer-cv 另行接收并执行 T-028，完成经典算法及真实 golden 后才可进入 T-029。代表产品素材、人工标注和“卡点自然”阈值仍待用户/产品确认，只允许后续记录 `measured/not-evaluated`，不构成本任务自设通过标准。
- 更新日期：2026-09-14。

## T-026：完成时间线编辑、作业状态、错误恢复和用户路径集成
- 负责人：ui-engineer-qt-quick
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-12 明确要求执行 T-026、接入现有真实能力、提交自测证据并更新 T-026/H-006；同日用户根据 architect 对提交 `f792e64` 的验收结论，明确重新打开 T-026，要求修复 `T026-DEFECT-001`～`004`、补针对性测试并重新提交；architect 随后在提交 `b6f00ed` 登记 `T026-DEFECT-005`、`006`，同日用户再次明确重开 T-026 修复两项问题并补回归测试，要求 H-006 暂不关闭且修复完成前不启动 T-022；原任务由 2026-09-09 编制请求登记。
- 目标与范围：完成事件时间线、播放头、参数、作业进度/取消、错误/恢复界面及导入—分析—编辑—试听—保存—导出用户路径；不在 UI 内实现算法或媒体循环。
- 输入与依赖：T-015、T-016、T-018、T-019、T-025、T-032、T-034、T-035 已完成；A-011 0.1、A-024 0.1、A-025 0.1、A-026 0.1，以及当前核心、系统、媒体、音频和渲染公开契约。完成后的用户路径由端到端质量任务验证，该下游关系不是本任务前置。
- 优先级：未设定（架构建议：核心和媒体接口可用后启动）。
- 完成条件与确认方式：支持缩放/滚动/拖动/锁定/偏移、播放头、键盘及撤销重做；作业状态可取消且不阻塞 UI；错误含阶段、项目安全、恢复动作和诊断 ID；高 DPI、窗口缩放、焦点和可访问性具备检查；提交 Qt Quick/UI 集成自测和用户路径记录。
- 进展：2026-09-12，用户明确要求执行 T-026；首版 `f792e64` 接入真实六阶段路径、核心编辑、T-019 时钟、保存、冻结/离屏/安全导出及 UI 自动化。architect 随后在 `f3af651` 登记 `T026-DEFECT-001`～`004` 并给出 `revise`，用户明确重开。提交 `8bdfdbb` 将 bridge 提升为 0.3.0/schema 3，完成 pending 手势、真实 UI/worker 双进程、事件音轨和后台保存/分块导出；architect 在 `b6f00ed` 复核确认前四项通过，但新登记 `T026-DEFECT-005`（取消令牌泄漏到重连后试听）和 `T026-DEFECT-006`（打开项目仍在 GUI 线程同步读盘），用户再次明确重开。本轮已将作业/试听取消源和试听操作序号分域，取消分析后重连不再污染事件试听；项目打开的 load/可写性检查迁移到后台 IO，以 workspace generation 拒绝迟到结果并支持失败重试。Debug 与 CI/RelWithDebInfo 构建通过，真实集成均 11/11，UI/headless 均 5/5，ProjectStore/取消关联选择集 9/9；固定媒体黄金 fixture 的 WDAC/SAC 限制继续如实保留。T-022 未启动。
- 成果与验证证据：[A-027 0.3：Qt Quick 真实服务、时间线与安全导出集成](artifacts/A-027-qt-quick-real-workflow-integration.md)及 [T-026 验证摘要](evidence/T-026/verification-summary.md)。
- 阻塞与下一位行动人：architect 已独立复核提交 `6e3f37d`，确认 `T026-DEFECT-005`、`006` 修复及针对性回归通过，T-026 无范围内实现阻塞，H-006 已关闭。视觉风格、产品文案、产品默认音色、发布导出格式、产品默认视觉模板参数、设备矩阵及可访问性/性能门槛继续待确认；A-018 CC0 映射仅能显式作为开发用途，当前导出仍为 T-019 `testOnly`。T-022 仍等待 T-029；下一条项目执行任务为 video-algorithm-engineer-cv 接收 H-007 并执行 T-027。
- 更新日期：2026-09-12。

## T-025：实现 Qt Quick 工作区、页面骨架与 C++ ViewModel 桥接
- 负责人：ui-engineer-qt-quick
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交。
- 目标与范围：实现应用外壳、项目/素材导入、预览、播放、参数和任务页面骨架，以及 QML 与 C++ ViewModel/模型/作业接口；可使用 mock service 并行，不实现媒体或算法本体。
- 输入与依赖：T-012/T-013/T-014/T-024 已完成，D-002/D-003 confirmed；A-011 0.1、A-023 0.1，以及当前核心、系统、媒体、音频和图形公开契约。
- 优先级：未设定（架构建议：设计与工程骨架就绪后启动）。
- 完成条件与确认方式：QML 仅负责视图/绑定/交互；领域和作业通过版本化 C++ 接口；页面覆盖空闲、加载、处理中、取消、失败、恢复和只读状态；mock 与真实 service 可替换；无长任务阻塞界面线程；组件具备对象名/可访问标识和基础 Qt Quick 自测。
- 进展：2026-09-11，用户明确确认前置条件全部满足并要求执行 T-025；ui-engineer-qt-quick 完成启动页、持续工作区和致命错误页，拆分素材、预览、时间线、检查器、任务抽屉等 11 个 QML 组件，新增 UI bridge 0.1.0/schema 1 的 `WorkspaceService`、共享 DTO、一个 QObject ViewModel 和三个 QAbstractItemModel。QML 只接收格式化时间/修订及字符串化模板整数，不保存或计算 `TimeNs`、revision、frame index；实际 `SceneGraphRenderItem` 由 C++ 在 Loader 进入工作区后挂载。确定性 mock 覆盖 idle/loading/running/cancelling/failed/recovery/readOnly/fatal，并与后续真实 service 共用接口、错误和异步快照语义。关键控件具备稳定 `objectName` 与 Accessible 信息；新增 Qt Quick Test、C++ bridge test 和 CTest headless 入口。本轮未执行 T-026。
- 成果与验证证据：[A-024 0.1：Qt Quick 工作区与版本化 ViewModel 桥接实现](artifacts/A-024-qt-quick-workspace-and-viewmodel-bridge.md)及 [T-025 验证摘要](evidence/T-025/verification-summary.md)。Windows x64 Debug 定向构建和 `space_rhythm_app_qmllint` 通过；C++ bridge 9/9、QML 6/6，最终 `ctest -L '^t025$'` 3/3 通过，含实际应用 QML/Scene Graph smoke。
- 阻塞与下一位行动人：T-025 无阻塞并按完成条件结束。T-026 保持 `todo`，须等待用户后续明确启动；T-035 的 T-025 前置现已满足，但本任务未执行 T-035。视觉风格、产品文案、默认音色、发布导出格式、产品默认模板参数和可访问性/性能门槛继续待确认。
- 更新日期：2026-09-11。

## T-024：定义 UI 信息架构、交互原型与基础设计系统
- 负责人：ui-engineer-qt-quick
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 要求补充系统架构师判断的新增成员及成员任务并提交。
- 目标与范围：将已确认的独立桌面应用主辅流程转成信息架构、线框/交互原型、界面状态、组件和基础视觉规范；不改变产品范围，不以原型代替 QML 实现或产品批准。
- 输入与依赖：D-001～D-008 confirmed；A-002 0.2、A-004 0.5、A-005 0.4、A-006 0.1 WP-03、A-011 0.1、A-012 0.1、A-014 0.4、A-015 0.3、A-016 0.1、A-018 0.2、A-019 0.2、A-020 0.1、A-021 0.1、A-022 0.1；T-014/T-017/T-020 已完成并完成契约对齐。
- 优先级：未设定（架构建议：立即启动）。
- 完成条件与确认方式：覆盖导入、分析、编辑、试听、保存、导出及失败恢复；明确导航、布局、空/忙/取消/失败/恢复状态、快捷键、焦点、高 DPI 和可访问性；定义颜色、排版、间距、选中/锁定/错误及组件状态；列出 ViewModel/mock API 需求和未确认产品问题；形成版本化原型/规范，负责人自查。
- 进展：ui-engineer-qt-quick 于 2026-09-09 完成成员会话初始化并接收 H-006；2026-09-11 依据用户“继续完成 T-024”授权完成成果。设计采用持续编辑工作区而非强制向导，覆盖导入—分析—编辑—试听—保存—导出、启动/工作区/恢复/失败/只读线框、完整状态矩阵、时间线/预览/模板/任务规则、快捷键/焦点/DPI/可访问性、基础令牌与组件状态，并把 C++ 契约映射为 QML-facing ViewModel/mock 清单。纳秒时间、64 位修订、媒体/音频/几何计算均留在 C++，未修改 QML 或执行 T-025。
- 成果与验证证据：[A-023 0.1：Qt Quick/QML 信息架构、交互线框与基础设计系统](artifacts/A-023-qt-quick-ui-information-architecture-and-design-system.md)。第 11 节已按 T-024 八类完成条件逐项自查；视觉风格、产品文案、默认音色、导出格式、默认模板参数、可访问性/性能门槛均明确保持待确认，没有以工程默认值替代产品批准。
- 阻塞与下一位行动人：T-024 无阻塞并按完成条件结束。T-025 保持 `todo`，本轮按用户要求不启动；T-035 仍须等待 T-025，即使其他前置已完成也不得提前执行。H-006 保持 accepted，等待 T-025/T-026 后续授权与交付。
- 更新日期：2026-09-11。

## T-023：确定完整研发编制并细化新增成员任务
- 负责人：architect
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-09 指出系统架构师应判断各领域开发人员及任务，并明确要求把新增成员和成员任务补充到文档并提交。
- 目标与范围：从完整 MVP 数据流和交付链判断人员覆盖，在现有四位研发基础上提出 UI、视频算法、音频 DSP、实时图形和 Windows 发布岗位，形成 scope、任务、依赖与交接；成员配置由框架超级管理员依据同一用户授权建立。本任务不替项目经理承诺排期，不把配置当成会话已启动，不确认 D-003 或生产发布。
- 输入与依赖：TEAM 和全部成员配置；D-001～D-008；A-002 0.2、A-004 0.5、A-005 0.3、A-006 0.1、A-007 0.1；T-011～T-022；本轮用户直接授权。
- 优先级：高（用户要求本轮完成并提交）。
- 完成条件与确认方式：形成 A-011 0.1；由框架超级管理员建立五个职责无重叠的成员配置及有效岗位/知识组合；登记 T-024～T-038 与 H-006～H-010；更新现有集成任务依赖；校验配置、编号、链接、责任覆盖和 Git 提交边界，不混入其他成员未提交工作。
- 进展：已形成九个研发岗位覆盖 WP-01～WP-10 的完整矩阵；框架超级管理员已按用户授权新增五位成员，architect 已登记十五条研发任务和五条启动交接；UI/UX 在 MVP 内与 QML 开发合并，高密度 Scene Graph 与发布工程独立负责。
- 成果与验证证据：[A-011 0.1：一期 MVP 完整研发编制与任务计划](artifacts/A-011-complete-mvp-engineering-staffing-and-task-plan.md)；成员配置、T-024～T-038、H-006～H-010及校验记录。
- 阻塞与下一位行动人：本任务无阻塞。五位成员须在各自会话接收交接后才开始；D-003、产品样本/门槛、最低 Windows、编码/安装/签名输入仍由用户或对应流程确认。
- 更新日期：2026-09-09。

## T-022：建立端到端集成、故障恢复与质量门禁证据
- 负责人：tester-cpp-qt
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 C++/Qt 测试工程师执行；2026-09-15 又通过 D-015 取消本阶段 T-029 正式产品效果验收，授权在明确保留未评估边界的情况下继续个人试用工程质量验证。
- 目标与范围：在工程骨架、核心/系统和媒体基础实现就绪后，独立验证 UI 空壳—worker—核心—媒体—存储链路，覆盖故障恢复、兼容和性能测量，并汇总 A-004 G0～G4 证据；不替开发修复缺陷，不虚构产品或性能阈值，不批准成果或发布。
- 输入与依赖：T-013、T-015、T-016、T-018、T-019、T-021、T-026、T-032、T-035 已完成；T-029 按 D-015 cancelled 且不再是本阶段前置；D-001、D-002、D-004～D-008、D-012、D-013、D-015 confirmed；A-004 0.5、A-007 0.1、A-011 0.1。
- 优先级：高；按前置条件排队。
- 完成条件与确认方式：形成可重复的端到端测试，至少覆盖取消、worker 崩溃、损坏/不支持媒体、缓存损坏、素材丢失、磁盘不足和并发输出冲突；记录时延、吞吐、峰值内存、seek、音画漂移及恢复数据；按可执行范围输出 G0～G4 证据、失败项、复现步骤和归属任务，T-029 所承载的产品效果、自然度、人工修正量、真实 VFR 与正式产品性能固定报告 `not-evaluated(deferred-to-personal-use-feedback)`，不得误写 pass；负责人自查并把结果登记为版本化成果。
- 进展：tester-cpp-qt 于 2026-09-15 按用户明确指令启动并完成 T-022。已把统一 Windows headless 入口扩展为 T-022 门禁，新增工程时延/吞吐/峰值内存测量、并发输出冲突契约及不支持媒体公开错误契约；将 9 个真实 Qt UI/worker 场景拆成独立进程，保留原断言并归档各自 Qt/JUnit 报告，避免跨用例 worker 生命周期污染。取消、worker 崩溃、损坏/不支持媒体、缓存损坏、素材丢失、磁盘/编码失败、并发输出、原子保存和 autosave fallback 均有实际自动化覆盖。最终跟踪提交 `be61c71` 在 Windows x64 Debug、CI/RelWithDebInfo、Release 三个 preset 各实际执行 166/166 pass、0 fail、0 skip；此前失败运行完整保留在索引中，未以重试覆盖。
- 成果与验证证据：[A-034 0.1：T-022 工程端到端、故障恢复与质量门禁](artifacts/A-034-t022-engineering-e2e-fault-recovery-quality-gates.md)、[T-022 验证摘要](evidence/T-022/verification-summary.md)及[运行索引与 SHA-256](evidence/T-022/runs-v1.json)。原始环境、JUnit、CTest、Qt 报告、构建/运行日志、测量 JSON 和输入哈希保存在忽略的 `out/evidence/T-022/`；样例审计覆盖 13 个媒体、10 个视频、10 个音频 CC0-1.0/项目合成资产。性能数据只按实际结果标记 `measured`，无阈值项未写 pass；产品效果、自然度、真实 VFR 和正式产品性能均明确记录为 `not-evaluated(deferred-to-personal-use-feedback)`。
- 阻塞与下一位行动人：T-022 工程可测范围无阻塞并已完成，H-005 已由发起人 architect 核对关闭；后续 T-038、迁移后 T-041/T-042 亦已完成。G2 工程功能门禁通过；G0、G1、G3 正式性能结论和 G4 因产品输入/门槛延后，整体不能写成全绿。最低 Windows、真实设备/GPU、正式 H.264/AAC/容器和产品兼容矩阵仍未评估；`T021-ENV-001` 的历史 blocked 记录不因 D-015/SAC-off 环境成功运行而追溯改写。
- 更新日期：2026-09-15。

## T-021：实现统一测试入口、契约测试与黄金样例库
- 负责人：tester-cpp-qt
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 C++/Qt 测试工程师执行；同一用户于 2026-09-10 确认 T-013、T-014、T-017、T-020、D-003 前置满足及 T-015、T-016、T-018 已有实现，并明确启动 T-021；同日用户明确要求基于 `40b1734` 独立复测 T021-DEFECT-001，只有 Debug 和 CI/RelWithDebInfo 通过后才标记 resolved。
- 目标与范围：在测试策略和首批核心/媒体契约可用后，依据 D-003 建立 Windows headless 测试入口、契约测试和许可可核对的黄金样例；不把 `package/` 逆向样本作为可分发测试资产。
- 输入与依赖：T-013、T-014、T-017、T-020 completed，D-003 confirmed；T-015、T-016、T-018 实际实现；A-004 0.5、A-005 0.4、A-007 0.1、A-012 0.1、A-014 0.3、A-015 0.2、A-016 0.1；T021-DEFECT-001 修复提交 `40b1734`。
- 优先级：高（用户要求本轮执行）。
- 完成条件与确认方式：提供统一 `ctest` 入口、标签、headless 配置和失败诊断归档；覆盖时间换算边界/溢出、事件锁定/事务/修订、PTS/VFR/旋转、IPC 状态机、schema 迁移及原子保存契约；黄金样例登记来源或生成方式、许可证、哈希、期望值及容差依据；按 D-003 接入 GoogleTest、Qt Test/Qt Quick Test；负责人自查并在 Windows x64 可用环境中保存实际运行证据。
- 进展：tester-cpp-qt 于 2026-09-10 完成统一 `Invoke-HeadlessTests.ps1`、CTest `t021` 与分层/门槛标签、JUnit/环境/日志/LastTest 失败归档；首轮新增 11 项仅调用公开 API 的独立契约测试及 12 个 CC0 样例/30 个时间向量审计。用户同日要求基于 `40b1734` 独立复测 T021-DEFECT-001 后，保留 GM-ROT-SAR-001 的 `limited` oracle，并补齐经公开 `MediaSource` 观察的 `full/unknown` 用例，独立契约增至 12 项。Debug 与干净 CI/RelWithDebInfo 各实际执行 63 项并 63 pass、0 fail、0 blocked、0 skip；首次 Release 记录仍为 34 pass、1 个当时的契约 fail、26 blocked。
- 成果与验证证据：[A-017 0.2：Windows headless 契约测试入口与证据](artifacts/A-017-windows-headless-contract-test-entry-and-evidence.md)、[T-021 验证摘要](evidence/T-021/verification-summary.md)、[首次运行索引](evidence/T-021/runs-v1.json)及 [`40b1734` 独立复测索引](evidence/T-021/runs-v2.json)。原始证据位于忽略的 `out/evidence/T-021/`，索引记录输入、环境、JUnit、CTest、发现、标签、LastTest、构建日志及 result SHA-256；所有运行使用固定 seed、UTC、offscreen、软件 RHI 和独立 TEMP/TMP。
- 阻塞与下一位行动人：`T021-DEFECT-001` 已按用户指定条件独立复测为 `resolved`：A-014 0.3 的公开 `limited/full/unknown` 映射及 GM-ROT-SAR-001 在 Debug、CI/RelWithDebInfo 均通过，既有 oracle 与媒体实现未由测试会话修改。`T021-ENV-001` 继续为 `blocked`：首次 Release 的既有 `space_rhythm_core_tests.exe` 被 WDAC 阻止启动，原 26 项记录不得改写；build-engineer-windows-qt 已完成专项诊断并以重建产物真实运行 26/26，但严格 Release 全套仍为 53/63，Code Integrity `VerifiedAndReputableDesktop` 对其他同轮生成程序继续给出 `0xC0E90002`/Win32 4551。下一行动人为主机策略管理员，需按 [专项诊断](evidence/T-013/t021-env-001-verification-summary.md)提供最小开发信任路线后，再由 tester-cpp-qt 无 fallback 复跑 63/63。G0～G4、性能、效果和硬件兼容均为 `not-evaluated`。T-022 保持 todo，未启动。
- 更新日期：2026-09-10。

## T-020：制定测试策略、需求追踪与可复现规则
- 负责人：tester-cpp-qt
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 C++/Qt 测试工程师执行；同一用户于 2026-09-10 明确要求 tester-cpp-qt 接收 H-005、启动 T-020，并基于已完成的 T-013～T-018、A-012、A-014 0.2 和 A-015 形成版本化测试计划后提交。
- 目标与范围：把 A-004 技术需求与 G0～G4 转成单元、契约、集成、Qt/QML、黄金样例、性能、故障和兼容测试计划，定义开发自测与独立验证分工；当前阶段不引入未确认的框架、不编造产品阈值、不代替其他成员实现被测模块。
- 输入与依赖：A-004 0.5、A-005 0.4、A-006 0.1、A-007 0.1、A-012 0.1、A-014 0.2、A-015 0.1，D-001～D-008 confirmed；T-013～T-018 completed；H-005 及用户 2026-09-10 的本轮边界。
- 优先级：高（用户要求本轮启动）。
- 完成条件与确认方式：逐项追踪 TR-A-001～006、TR-F-001～018、TR-Q-001～010 与 G0～G4；定义测试层级、目录、命名、种子/时钟、临时目录、日志与环境归档、跳过规则、失败注入、样例来源/许可/哈希和统一执行入口；列出需用户确认的阈值与基准输入；形成并登记版本化测试计划，负责人完成覆盖和可执行性自查，无独立评审要求。
- 进展：tester-cpp-qt 于 2026-09-10 接收 H-005 并按用户要求完成 T-020。已把 T-013～T-018 的开发自测与后续独立验证分开登记，建立 UT/CT/GM/IT/QQ/PF/FI/CO 八层策略，逐项追踪全部 34 条 TR 和 G0～G4，并定义随机种子、时钟、临时目录、日志、环境归档、黄金样例来源/许可/hash、跳过、重试及 `measured/not-evaluated` 判定规则。T-021/T-022 未启动，未执行测试或修改被测实现。
- 成果与验证证据：[A-016 0.1：C++/Qt 测试策略、需求追踪与可复现规则](artifacts/A-016-cpp-qt-test-strategy-and-traceability.md)，状态 draft。负责人完成编号覆盖、输入版本、状态语义、本地链接和边界自查；未确认的性能、效果、硬件、最低 Windows、发布格式与兼容矩阵均保持 `not-evaluated`，已有数值只登记为 `measured` 或开发自测输入，不写成 tester 独立通过。
- 阻塞与下一位行动人：T-020 无阻塞并按完成条件结束。T-021/T-022 保持 `todo`，本轮按用户要求停止；后续只有在用户明确启动且各自前置满足后执行。H-005 保持 accepted，等待发起人 architect 核对 A-016/T-020 后关闭。
- 更新日期：2026-09-10。

## T-019：实现预览同步与安全导出事务
- 负责人：multimedia-engineer-ffmpeg
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 FFmpeg 多媒体工程师执行；同一用户于 2026-09-12 明确确认全部前置条件已满足并要求执行 T-019。
- 目标与范围：在时间线、worker 和解码基础可用后实现播放主时钟、帧调度、seek/暂停/恢复、漂移诊断及固定修订导出事务；不决定 H.264 发布后端、格式产品范围或许可证策略，不实现视觉模板与音频 DSP。
- 输入与依赖：T-015、T-016、T-018、T-032、T-035；A-004 0.5、A-006 0.1 WP-04、A-007 0.1、A-011 0.1；H.264/容器发布矩阵仍待确认。
- 优先级：高；按前置条件排队。
- 完成条件与确认方式：明确并验证预览主时钟、视频帧选择、掉帧和漂移处理；导出开始冻结 `timelineRevision`、媒体/渲染/音频参数与随机种子，写临时文件后成功提交，取消/失败不覆盖已有目标；编码器接口可替换，在后端未定时只用已确认测试格式；对测试样例证明预览与导出事件位置误差不超过一个输出帧并保存日志；负责人完成自测并登记证据。
- 进展：multimedia-engineer-ffmpeg 于 2026-09-12 完成 T-019。`PreviewSynchronizer` 有音轨时仅按设备实际累计播放 frame 数推进，无音轨时按单调时钟推进；实现 VFR 实际时间戳选帧、暂停/恢复、可重置音频计数的 seek、presentation drop 与漂移诊断，播放头全部由 C++ `TimeNs` 状态产生。导出开始逐项冻结修订、媒体指纹/流选择、`RenderRecipe/RenderSnapshot`、T-032 音频参数/音色 hash、范围/fps/seed；直接接受 T-035 `RenderedFrame` 和 T-032 `RenderedPcm`。可替换编码器当前只允许显式 `testOnly` NUT/rawvideo/PCM，FFmpeg C API 完成写出；同目录临时文件仅在 trailer 成功后原子替换。取消、磁盘不足、编码失败、旧修订、错序和 worker 中断均 fail closed。
- 成果与验证证据：[A-026 0.1：预览同步与安全导出事务](artifacts/A-026-preview-synchronization-and-safe-export.md)、[T-019 验证摘要](evidence/T-019/verification-summary.md)及 `src/playback_export`/`tests/unit/playback_export_test.cpp`。Windows x64 Debug `/W4 /WX` 构建并实际 9/9 pass；CI/RelWithDebInfo 与 Release 均构建成功，但新测试程序均被既有 Code Integrity/WDAC `0xC0E90002` 阻止启动，未使用 fallback、未写成通过。Debug 真实 FFmpeg 产物由公开 `MediaSource` 重新探测到 video/audio 流，事件位置测试在 30 fps 下最大误差 33,000,000 ns，小于一帧上限 33,333,334 ns。
- 阻塞与下一位行动人：T-019 技术范围无剩余实现阻塞。H.264、发布容器/编码器矩阵与许可证仍未确认，因此不形成发布导出结论；`T021-ENV-001` 主机策略问题仍归原责任链处理。H-004 保持 accepted，等待发起人 architect 验收 A-026/T-019 后关闭。
- 更新日期：2026-09-12。

## T-018：实现 FFmpeg 探测、解码、时间映射与代理管线
- 负责人：multimedia-engineer-ffmpeg
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 FFmpeg 多媒体工程师执行。
- 目标与范围：依据已确认契约，用 FFmpeg C API 和 C++ RAII 实现只读媒体探测、解复用、视频/音频解码、格式归一、真实时间映射、代理帧/缩略图/波形源数据和 seek；不实现镜头/运动算法、节奏 DSP、QML 页面或最终发布编码矩阵。
- 输入与依赖：T-012/T-014 已完成，D-003 已确认 FFmpeg 库 API 路线；仍依赖 T-013、T-017；A-004 0.5、A-005 0.4、A-007 0.1。
- 优先级：高；按前置条件排队。
- 完成条件与确认方式：FFmpeg 资源全部使用可审计生命周期管理；CFR/VFR、旋转、多流和音频样例的 `timeNs`/定位符合契约；长素材使用有界队列和缓存，不整段加载；取消、损坏、不支持与资源不足返回结构化错误且不泄漏；记录 FFmpeg build configuration、格式能力矩阵、峰值内存和单元/集成自测；产出代码和可复核运行证据。
- 进展：multimedia-engineer-ffmpeg 于 2026-09-10 完成原 T-018，同日解决 T021-DEFECT-001；随后依据用户明确指令接收 H-011 并补齐媒体 PCM resampler timing provenance。公共版本提升为 `mediaContractVersion=1.0.0/schemaVersion=2`，`PcmBuffer` 实际填充声道顺序、segment 原点和逐转换 trace；delay 直接来自每次 `swr_convert` 前的 `swr_get_delay`，版本来自运行时 swresample，参数摘要来自版本化实际配置。新增样本精确 audio seek、动态采样率 segment/epoch、取消不排空及旧 schema 拒绝。固定 baseline 与 default/GPL/nonfree 状态未变；未修改 DSP、`package/` 或缓存目录。
- 成果与验证证据：[A-015 0.3](artifacts/A-015-ffmpeg-media-pipeline.md)、[A-014 0.4](artifacts/A-014-media-time-buffer-and-golden-contract.md)、[H-011 验证摘要](evidence/T-018/H-011-resampler-provenance.md)、[原可复核摘要](evidence/T-018/verification-summary.md)、[T021-DEFECT-001 修复证据](evidence/T-018/T021-DEFECT-001.md)、[运行时 DLL 哈希](evidence/T-018/runtime-dlls.sha256.csv)及[13 项实际黄金媒体 SHA-256/ffprobe 证据](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/media/generated/actual-hashes-and-probe-v1.json)。H-011 修订后 Windows x64 Debug、CI/RelWithDebInfo、Release 媒体专项均由最终二进制 27/27 通过；schema 1 独立拒绝 oracle 与非零 delay/连续 `firstSampleIndex` 断言均通过。
- 阻塞与下一位行动人：H-011 与 T021-DEFECT-001 已修复且无剩余媒体实现阻塞；H-011 发起人 audio-dsp-engineer 可在后续获授权任务中消费 schema 2 字段，DSP 不得重复补偿 delay。后续获用户明确授权的 T-019 已于 2026-09-12 完成。
- 更新日期：2026-09-12。

## T-017：定义媒体时间、缓冲契约与黄金样例矩阵
- 负责人：multimedia-engineer-ffmpeg
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 FFmpeg 多媒体工程师执行。
- 目标与范围：先于具体 FFmpeg 实现定义媒体信息、流选择、帧/PCM 缓冲、PTS/DTS/time_base 映射、VFR/旋转/颜色/seek 和结构化错误契约，并建立许可可核对的测试样例矩阵；不锁定发布编码器，不重定义核心规范时间或事件模型。
- 输入与依赖：A-004 0.5 第 4 节与 TR-F-001～003、TR-F-014～015，A-005 0.4，A-006 0.1 WP-04，A-007 0.1，A-012 0.1，D-003/D-006 confirmed；根据用户 2026-09-09 本轮指令以 A-012 规范 `timeNs` 为唯一核心时间。
- 优先级：高（用户要求本轮启动）。
- 完成条件与确认方式：定义 `MediaInfo`、旋转/SAR/DAR、流选择、帧/PCM 所有权/背压/生命周期；明确未知/负时间戳、start time、CFR/VFR、seek、采样索引和舍入规则；生成 CFR、VFR、旋转、采样率差异、损坏和缺失流样例或脚本，登记来源/许可/哈希和期望时间向量；与 T-014 契约无同义冲突；形成并登记版本化契约成果，负责人自查，无独立评审要求。
- 进展：multimedia-engineer-ffmpeg 于 2026-09-09 接收 H-004 并完成本任务。已定义 `MediaInfo`、显式流选择、PTS/DTS/time_base/start time 与负/未知时间戳处理、CFR/VFR、seek、采样索引、旋转/SAR/DAR/颜色、帧/PCM lease、背压、动态格式 epoch 和结构化错误；全部纳秒结果直接使用 A-012 `TimeNs`，未建立同义时间模型。已建立 10 个 CC0 合成/固定字节样例配方和 28 个精确时间向量，未执行 T-018/T-019。
- 成果与验证证据：[A-014 0.2：媒体时间、流、缓冲与黄金样例契约](artifacts/A-014-media-time-buffer-and-golden-contract.md)，状态 draft；[fixtures-v1.json](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/media/fixtures-v1.json)、[manifest 验证器](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/media/Test-GoldenMediaManifest.ps1)、[可复现生成器](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/media/Generate-GoldenMedia.ps1)和[许可声明](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/media/LICENSE.md)。T-018 使用固定 FFmpeg 后已扩展并实际生成 12 个样例、30 个时间向量及真实媒体 SHA-256/ffprobe 证据；`mediaContractVersion` 仍为 0.1.0，既有向量语义未变。
- 阻塞与下一位行动人：本任务无阻塞且已完成。后续明确授权的 T-018、T-019 亦已完成；H-004 发起人 architect 可核对完整交付。
- 更新日期：2026-09-12。

## T-016：实现 worker、版本化 IPC、项目存储与恢复骨架
- 负责人：core-systems-engineer-cpp
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 C++ 核心/系统工程师执行。
- 目标与范围：建立长任务进程隔离、作业状态机、版本化 IPC、取消/诊断、项目 schema/迁移、原子保存、恢复和可重建缓存；先用 mock job 证明系统语义，不实现媒体/算法任务本体，不让 worker 直接持有 UI `QObject`。
- 输入与依赖：T-013～T-015 已完成，D-003 已确认；A-004 0.5、A-006 0.1 WP-08、A-007 0.1。
- 优先级：高；按前置条件排队。
- 完成条件与确认方式：状态机覆盖 queued/running/cancelling/succeeded/failed/cancelled，具备版本握手、幂等请求、进度、取消、超时和诊断 ID；IPC 不用 JSON 复制大帧/PCM；项目保存/迁移/自动恢复/素材重定位/缓存指纹和临时结果提交可测；worker 崩溃、磁盘不足、缓存损坏不破坏最近成功保存；负责人提交开发自测和故障注入证据。
- 进展：2026-09-09，已交付纯作业状态机、schema/protocol 1 长度前缀本地 IPC、同用户权限与强制版本握手、mock Worker、幂等请求/取消、进度/超时/崩溃/诊断 ID、过期修订保护；已交付项目 schema 2、v1→v2 迁移、原子主保存/自动保存、带来源及时间的异常恢复、指纹素材重定位，以及带格式/长度/SHA-256 校验和配额裁剪的可重建缓存。JSON IPC 只承载小型控制元数据，大帧、PCM、采样和像素等通过 file/cache 引用传递；公共系统接口无 Qt 类型。
- 成果与验证证据：实现位于仓库 `src/system`，mock 入口位于 `src/worker/main.cpp`，GoogleTest 位于 `tests/unit/job_system_test.cpp`、`ipc_system_test.cpp` 和 `project_store_test.cpp`；[T-016 可复核验证摘要](evidence/T-016/verification-summary.md)记录故障矩阵和 MSVC 19.44 `/W4 /WX` 下 Debug、Release、CI 三套 Windows x64 CTest 32/32 通过结果。
- 阻塞与下一位行动人：T-016 无剩余阻塞并已按完成条件结束；H-003 已由发起人 architect 核对关闭，T-022/T-041 的完整工程回归未发现核心/系统契约退化。媒体、UI、CV 或 DSP 仍由各自责任链处理。
- 更新日期：2026-09-09。

## T-015：实现事件时间线事务、撤销与确定性融合核心
- 负责人：core-systems-engineer-cpp
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 C++ 核心/系统工程师执行。
- 目标与范围：依据核心 0.x 契约实现事件增删移锁、批量偏移、命令/事务、撤销重做、分析候选融合、密度和修订冲突检查；不实现 QML 控件、媒体解码、CV/DSP 算法或视觉效果。
- 输入与依赖：T-013 的纯 C++ x64 构建预设、T-014；A-004 0.5、A-006 0.1 WP-02、A-007 0.1。
- 优先级：高；按前置条件排队。
- 完成条件与确认方式：人工及锁定事件在重分析后保持；合并按单事务提交并可撤销；失败/取消不改变当前修订；过期 revision 被结构化拒绝；相同输入、算法版本、参数和种子产生等价事件集合；公共 API、关键不变量、边界和并发语义具备开发自测；形成可供 UI/worker/测试消费的无 Qt Quick 依赖库。
- 进展：2026-09-09，已基于 A-012 0.1/A-013 0.1 完成纯 C++20 时间、轨道/事件、不可变快照、原子事务、撤销/重做、稳定排序、锁定/人工保护、确定性融合、密度限制及 timeline/analysis 版本冲突实现；72 个 A-012 唯一向量 ID 已全部接入 GoogleTest，并补充并发提交点、快照不变性和融合策略自测。
- 成果与验证证据：核心公共 API 与实现位于仓库 `src/domain`，GoogleTest 位于 `tests/unit/core_contract_vectors_test.cpp`；[T-015 可复核验证摘要](evidence/T-015/verification-summary.md)记录向量 72/72 对应、MSVC 19.44 `/W4 /WX` 编译及 Debug/Release/CI 三套 Windows x64 CTest 16/16 通过结果。
- 阻塞与下一位行动人：T-015 无剩余阻塞；按本轮用户边界停止，不启动 T-016。后续由用户另行授权 T-016。
- 更新日期：2026-09-09。

## T-014：定义规范时间、事件、修订和事务核心契约 0.x
- 负责人：core-systems-engineer-cpp
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 C++ 核心/系统工程师执行。
- 目标与范围：冻结前先形成无 QML/FFmpeg 依赖的核心 0.x 契约，拥有规范 `timeNs`、事件、轨道、修订、锁定/人工编辑、错误和事务语义；不决定媒体 PTS 的具体解释，不改变 A-004 产品/技术范围，不把 proposed 技术栈写成定案。
- 输入与依赖：A-004 0.5 第 4 节、TR-A-002～005、TR-F-004/006/007，A-006 0.1 WP-02，A-007 0.1；与 T-017 对齐媒体边界，与 T-020 对齐测试向量。
- 优先级：高（用户要求本轮启动）。
- 完成条件与确认方式：定义有符号 64 位 `timeNs`、带检查的换算/溢出/舍入规则；定义 `RhythmEvent`、来源/强度/置信度、锁定/人工编辑、`timelineRevision`、`analysisRevision`、错误 taxonomy 与诊断 ID；定义命令和事务提交、取消/失败、DTO/schema 版本兼容；提供正常、边界和错误测试向量；媒体层能映射进来、测试层能独立断言且无同义模型；形成并登记版本化契约成果，负责人自查，无独立评审要求。
- 进展：core-systems-engineer-cpp 已依据 A-010 完成核心契约 0.1，定义 TimeNs/ProjectTimeNs、轨道、RhythmEvent/AnalysisCandidate、timelineRevision/analysisRevision、原子事务、幂等与取消、撤销重做和保存点、稳定错误 taxonomy 及编码中立的 DTO/schema 兼容规则；未启动 T-015，未创建业务源码。
- 成果与验证证据：[A-012 0.1：核心时间、事件、修订与事务契约 0.x](artifacts/A-012-core-domain-contract-0x.md)，状态 draft；包含 72 条具有唯一稳定 ID、具体输入和可判定预期的 TIME/EVENT/TXN/MERGE/HISTORY/DTO 测试向量。负责人已完成需求追踪、术语与责任边界、舍入和负数预期、事务原子性、锁定保护、幂等顺序、错误码、兼容行为、向量唯一性、本地链接及尾随空白自查；72 条向量 ID 无重复，引用文件均存在，bundled Python `Fraction` 对关键正负舍入向量的独立复算结果为 `TIME_VECTOR_ARITHMETIC=PASS`。仓库尚无 T-013 业务构建骨架，本任务为契约成果，因此未执行 C++ 编译或自动化测试。
- 阻塞与下一位行动人：本任务无阻塞并已按完成条件结束。D-003 已在任务完成后由用户确认；T-015 保持 todo，当前只等待 T-013 的纯 C++ x64 工程骨架。A-012 可由 T-017 复用规范时间边界、由 T-020 按原向量 ID 建立独立断言。
- 更新日期：2026-09-09。

## T-013：建立应用、worker、核心库和测试的 CMake/CI 工程骨架
- 负责人：build-engineer-windows-qt
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 Windows/Qt 构建工程师执行。
- 目标与范围：依据已确认的 D-003/D-006 先建立纯 C++ 核心、媒体适配和测试目标，再基于已完成的可复现 Qt SDK 补齐应用、worker 与 Qt 目标的 CMake Presets/Ninja 工程骨架、依赖清单和 Windows CI；不实现业务 UI/算法，不批准签名或发布。
- 输入与依赖：T-011/T-012 已完成；D-003、D-006、D-007、D-008 confirmed；A-005 0.4 第 7、9 节，A-006 0.1 WP-01，A-007 0.1，A-008 0.3，A-009 0.1，A-012 0.1。
- 优先级：高；按前置条件排队。
- 完成条件与确认方式：建立 A-005 建议目录的最小可链接目标；提供开发/CI presets、编译警告、x64/运行库/ABI 保护、统一测试入口和依赖 manifest/baseline；x86/ARM64 配置明确失败；CI 可配置、编译、运行无 GUI 单测和最小 QML 冒烟，并检查运行时依赖；保存构建日志和产物清单；负责人自查，不包含正式安装器/签名批准。
- 进展：build-engineer-windows-qt 已完成应用、Worker、纯 C++ 核心、媒体适配和测试的 Windows x64 工程骨架；加入 CMake 3.31/Ninja 的 Debug、Release、CI presets，MSVC 19.44/x64/C17/C++20/动态 CRT/精确 Qt 6.11.2 门禁，固定 vcpkg manifest/baseline 及 FFmpeg/OpenCV/KissFFT 可选入口，GoogleTest/CTest、Qt Test/Qt Quick Test、应用 QML、Worker 进程、x86/ARM64 拒绝测试，Windows CI、部署、PE/依赖核对和逐文件哈希证据。只复用 T-012 SDK，未重新构建 Qt，未实现业务逻辑，未修改 `package/`。2026-09-10 按用户明确授权完成 T021-ENV-001 后续诊断：旧 Release core 哈希稳定触发 Win32 4551/Code Integrity `0xC0E90002`；原路径 clean rebuild 与全新目录 rebuild 后 core 均可运行，当前 26/26 实际通过；严格 Release headless 全套仍为 53/63，未使用 fallback，未把其余策略阻断改写为通过。
- 成果与验证证据：[A-013 0.3：Windows x64 CMake/Ninja 工程与 CI 骨架](artifacts/A-013-windows-x64-cmake-ci-skeleton.md)，状态 draft；0.3 已按 D-016/T-040 更新有效工程入口，原验证数字保持历史基线；[T-013 可复核摘要](evidence/T-013/verification-summary.md)、[T021-ENV-001 专项诊断](evidence/T-013/t021-env-001-verification-summary.md)及其 [Code Integrity 事件摘录](evidence/T-013/t021-env-001-code-integrity-events.json)保留迁移前证据，迁移后构建/测试由 A-036/A-037 承接。
- 阻塞与下一位行动人：T-013 工程骨架本身无剩余阻塞并保持 completed；H-002 已由发起人 architect 核对关闭，D-016/T-040/T-041 又确认迁移后的新 workspace 三套构建与 166/166 回归有效。`T021-ENV-001` 的历史 Code Integrity 阻断继续保留，不因 D-013 当前 `TIGER` SAC-off 条件下的成功运行而追溯改写；最低 Windows 版本仍需在后续兼容/发布任务中确认。
- 更新日期：2026-09-10。

## T-012：从官方源码构建可复现的 Windows x64 Qt SDK
- 负责人：build-engineer-windows-qt
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 Windows/Qt 构建工程师执行；Qt 源码构建和 x64 已由此前用户要求确认。
- 目标与范围：依据已确认的 MSVC 2022 Build Tools x64 和 LGPLv3/shared 路径，在用户确认 Qt 确切版本后，从固定官方源码建立可复现 x64 shared Qt SDK，并验证最小 Qt Quick/QML 程序；不自行改变 D-006/D-007，不使用预编译 Qt 包，不把 `-developer-build` 当交付 SDK。
- 输入与依赖：T-011；D-002、D-004、D-005、D-006、D-007、D-008 confirmed；A-004 0.5、A-005 0.3、A-007 0.1、A-008 0.3。
- 优先级：高；按前置条件排队。
- 完成条件与确认方式：源码、构建和安装目录隔离且路径短；登记源码来源/版本/哈希、编译器/SDK/CMake/Ninja/Python 版本、完整 configure 参数/摘要、模块白名单、产物/符号/运行库清单和哈希；完成 Debug/Release 约定配置及最小 QML x64 编译运行/部署暂存冒烟；证明 Qt 与同进程原生依赖 ABI/运行库一致；形成脚本、说明和实际日志，负责人自查。
- 进展：用户于 2026-09-08 明确要求“启动 T-012”后，已安装并验证 Visual Studio Build Tools 2022 17.14.39、MSVC 19.44.35228.0、Windows SDK 10.0.26100.0、CMake 3.31.6-msvc6、Ninja 1.12.1 和 Python 3.13.15 x64。Qt 6.11.2 官方源码归档的 1,019,661,552 字节及 SHA-256 已与 D-008 完全核对；已在 `C:\sr` 隔离短路径完成 x64 shared Release/Debug 配置、构建和安装。独立 CMake 消费端已完成 Qt Quick/QML + Multimedia 双配置编译、`windeployqt` 部署与 offscreen 运行；Qt 版本、x64 ABI、QML load、`MediaPlayer` 实例化、事件循环和 Release/Debug CRT 均通过实际验证。最终日志和三份 SHA-256 清单已生成，任务完成条件全部满足。
- 成果与验证证据：[A-009 0.1：Windows x64 Qt 6.11.2 源码 SDK 构建与验收记录](artifacts/A-009-windows-qt-6.11.2-source-sdk-build.md)；[T-012 可复核摘要](evidence/T-012/verification-summary.md)；复现入口为仓库 `tooling/qt/Invoke-Qt6112Build.ps1`，完整机器日志和清单位于 `C:\sr\evidence\T-012`，SDK 位于 `C:\sr\q\qt6112`。负责人已逐项自查，最终 configure/build/install/smoke/manifest 均退出 0。
- 阻塞与下一位行动人：T-012 无剩余阻塞。D-003 已确认，T-013 的 Qt SDK 和技术组合前置均已满足；由 build-engineer-windows-qt 依据 H-002 启动工程骨架与 CI 基线。最低 Windows 版本仍未确认，不影响 T-013 工程骨架，但会约束后续兼容与发布验收。
- 更新日期：2026-09-08。

## T-011：审计 Windows 构建环境并形成 D-006 决策输入
- 负责人：build-engineer-windows-qt
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确要求把任务细化后交给已创建的 Windows/Qt 构建工程师执行。
- 目标与范围：对当前 Windows x64 构建环境做只读事实盘点，比较 MSVC 2022 Build Tools 与全链路 MinGW-w64 对 Qt 源码、FFmpeg/C++ 依赖、ABI、调试和 CI 的影响，向用户提供 D-006 的可核对决策输入；不安装软件、不下载源码、不编译 Qt、不替用户确认技术决定。
- 输入与依赖：D-002、D-004、D-005 confirmed，D-006 proposed；A-004 0.5、A-005 0.3、A-006 0.1 WP-01、A-007 0.1；当前主机只读环境信息。
- 优先级：高（用户要求本轮启动）。
- 完成条件与确认方式：盘点 Windows/CPU/内存/磁盘、`vswhere`、MSVC/Windows SDK、MinGW、CMake、Ninja、Python、Git 与环境变量；区分已安装、可发现、版本不满足和缺失；从 Qt 支持范围、x64 ABI、依赖可得性、调试/CI、安装体量与许可输入比较两路线，给出推荐、风险、最小安装清单和验证命令；列出 Qt 版本/许可证/最低 Windows 版本等仍需决定项；形成并登记版本化报告，所有结论可由命令输出复核。
- 进展：build-engineer-windows-qt 已于 2026-09-08 接收 H-002，完整读取任务输入并完成当前主机只读盘点。已核对 Windows/硬件/磁盘、Visual Studio/MSVC/Windows SDK、MinGW、CMake/Ninja/Python/Git、Qt/vcpkg、相关环境变量、长路径策略及仓库构建骨架；未下载、安装或编译任何组件。已基于 Qt 与 Microsoft 官方资料完成 MSVC/MinGW 比较和后续执行方案。
- 成果与验证证据：[A-008 0.3：Windows 构建环境审计与执行方案](artifacts/A-008-windows-build-environment-audit-and-execution-plan.md)，状态 draft。当前主机为 Windows 11 x64，硬件与磁盘容量可进入构建准备；Git 2.55.0.windows.4 可用，未发现 MSVC/Windows SDK、MinGW、CMake、Ninja、Qt 或 vcpkg，系统 `python.exe` 仅为不可用的 Windows Store 别名。报告保存审计范围、命令复核入口、路线比较、已确认的 MSVC/LGPLv3/Qt 6.11.2 基线、最小安装清单与 T-012/T-013 门禁；负责人已完成覆盖和决定边界自查。
- 阻塞与下一位行动人：本任务无阻塞并已按完成条件形成版本化报告。用户后续已确认 D-003、D-006、D-007 与 D-008，T-012 也已完成；T-013 当前可由 build-engineer-windows-qt 启动。
- 更新日期：2026-09-08。

## T-010：细化四位研发成员任务并发起执行交接
- 负责人：architect
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-08 明确列出已创建的 Windows/Qt 构建、C++ 核心/系统、FFmpeg 多媒体、C++/Qt 测试四位研发同事，并要求“把任务拆解的再细些，然后让他们就执行”。
- 目标与范围：核对四位成员实际 ID、岗位 scope 与岗位知识，将 A-006 工作包细化为可执行任务、依赖、产物、验收和契约责任，登记面向各成员的启动交接；不冒充成员接收任务，不把任务登记当成会话已启动，不修改项目经理负责的 STATUS.md，不把当前人员未覆盖领域写成已经有人承担。
- 输入与依赖：TEAM.yaml、四位成员配置与岗位知识；D-001、D-002、D-004、D-005 confirmed，D-003/D-006 proposed；A-004 0.5、A-005 0.3、A-006 0.1；本轮用户直接授权。
- 优先级：高（用户要求本轮启动）。
- 完成条件与确认方式：形成 A-007 0.1，登记 T-011～T-022 和 H-002～H-005；每人具有一个无技术前置阻塞的首任务及两个带明确依赖的后续任务；说明现有四人覆盖范围、未覆盖岗位、共享契约唯一责任人和停止条件；负责人完成成员 ID/scope、编号、链接、状态和决定边界自查，无独立评审要求。
- 进展：已完成四位成员身份与岗位边界核对，将研发工作分成 E0 契约/准备、E1 基础实现和 E2 集成三批；已登记任务与开放交接，等待四位成员分别在自己的项目会话中接收。
- 成果与验证证据：[A-007 0.1：四人研发任务细化与启动计划](artifacts/A-007-four-engineer-execution-plan.md)，状态 draft；T-011～T-022；H-002～H-005。
- 阻塞与下一位行动人：本文档与登记任务无阻塞。下一位行动人为四位目标成员，分别接收 H-002～H-005 并把 T-011/T-014/T-017/T-020 更新为 in_progress；D-003/D-006 等决定仍由用户确认。
- 更新日期：2026-09-08。

## T-009：按专业领域拆分技术需求
- 负责人：architect
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-07 要求“你先把这些技术需求按不同的领域拆分下，后面我找专人来开发”。
- 目标与范围：把现有一期技术需求拆成可供后续专业人员独立承接、并行开发和验收的领域工作包；每个工作包明确专业画像、范围、输入、输出、接口、验收和依赖，并定义跨领域共享契约与集成顺序。不创建新成员、不替项目经理指派负责人，不把 D-003/D-006 proposed 内容写成已确认决定。
- 输入与依赖：D-001、D-002、D-004、D-005 confirmed，D-003/D-006 proposed，[A-004 0.5](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)、[A-005 0.3](artifacts/A-005-mvp-technology-stack-proposal.md)及本轮用户拆分要求。
- 优先级：未设定。
- 完成条件与确认方式：形成 A-006 0.1 draft，覆盖 A-004 的 TR-A-001～006、TR-F-001～018、TR-Q-001～010，给出领域边界、共享契约、依赖阶段、招募组合和待确认门槛；负责人完成需求覆盖、责任无重叠/无遗漏、本地链接与状态自查，无独立评审要求。
- 进展：已将技术需求拆为平台构建、核心领域、Qt UI、媒体同步、视频算法、音频 DSP、图形渲染、worker/存储、测试性能、发布合规十个工作包，并定义跨包契约和推荐启动顺序。
- 成果与验证证据：[A-006 0.1：一期技术需求领域拆分与专业工作包](artifacts/A-006-domain-work-packages.md)，状态 draft；需求覆盖矩阵逐项映射 A-004 技术需求。
- 阻塞与下一位行动人：本文档任务无阻塞。正式启动开发前，用户需确认 D-006 编译器路线并决定是否整体接受 D-003；项目经理或用户可据 A-006 安排人员，新增项目成员仍由超级管理员入口按实际岗位和 scope 创建。
- 更新日期：2026-09-07。

## T-008：确认 Windows x64 与 Qt 源码构建要求
- 负责人：architect
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-07 明确表示“Qt 匹配的 MSVC 工具链也没有，需要从零开始编译qt源码，架构就x64”。
- 目标与范围：把 Windows x64 和 Qt 官方源码自行构建转成可执行的工程约束，明确源码/构建/安装隔离、构建可追溯性和原生 ABI 一致性；说明源码构建仍需外部编译器，并提出 MSVC 与 MinGW 的待选方案。此任务不安装工具、不实际编译 Qt，也不替用户选择尚未确认的编译器、Qt 版本或许可证。
- 输入与依赖：D-002、D-003 proposed、D-004、[A-004 0.4](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)、[A-005 0.2](artifacts/A-005-mvp-technology-stack-proposal.md)、本轮用户约束及 Qt 官方 Windows 源码构建文档。
- 优先级：未设定。
- 完成条件与确认方式：登记 D-005 confirmed 和 D-006 proposed；将 A-004 更新到 0.5、A-005 更新到 0.3，明确 x64、Qt 源码构建前置工具、ABI、目录、版本与复现要求；负责人完成状态、版本、链接和冲突自查，无独立评审要求。
- 进展：已确认 Windows x64 和 Qt 源码构建方式；已识别“当前无编译器工具链”为正式构建前置缺口，并形成 MSVC 2022 Build Tools 优先、MinGW-w64 统一 ABI 备选的方案。
- 成果与验证证据：D-005、D-006 proposed；[A-004 0.5](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)；[A-005 0.3](artifacts/A-005-mvp-technology-stack-proposal.md)。
- 阻塞与下一位行动人：本文档任务无阻塞。实际 Qt 构建在 D-006 确认且对应编译器、Windows SDK（MSVC 路线）、CMake、Ninja、Python 3 可用前不能开始；下一位行动人为用户确认 MSVC 2022 Build Tools 路线，或明确禁止 MSVC 并选择 MinGW-w64 路线。
- 更新日期：2026-09-07。

## T-007：确认第一阶段 Windows 平台范围
- 负责人：architect
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-07 明确表示“首先考虑windows平台，linux平台暂不考虑”。
- 目标与范围：把第一阶段目标系统收敛为 Windows，明确 Linux 不进入本阶段的设计目标、构建、CI、分发和验收范围；同步修正架构与技术栈文档中的跨平台表述。此任务不替用户确认 D-003 的其余技术栈，也不擅自确定最低 Windows 版本、CPU 架构或安装器形式。
- 输入与依赖：D-001、D-002、D-003 proposed、[A-004 0.3](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)、[A-005 0.1](artifacts/A-005-mvp-technology-stack-proposal.md)及本轮用户平台约束。
- 优先级：未设定。
- 完成条件与确认方式：登记 confirmed 决定 D-004；将 A-004 更新到 0.4、A-005 更新到 0.2，删除一期 Linux 编译/CI/分发/验收要求并保留必要的平台解耦边界；负责人完成术语、版本、索引和本地链接自查，无独立评审要求。
- 进展：已确认 Windows 为第一阶段唯一目标操作系统；已从工程和验收范围移除 Linux，并将最低 Windows 版本等具体发布参数保留为待确认项。
- 成果与验证证据：D-004；[A-004 0.4](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)；[A-005 0.2](artifacts/A-005-mvp-technology-stack-proposal.md)。
- 阻塞与下一位行动人：本任务无阻塞。CPU 架构后由 D-005 确认为 x64；最低 Windows 版本、安装器/签名方式仍需后续确认，D-003 其余技术栈继续等待用户确认或调整。
- 更新日期：2026-09-07。

## T-006：确认 Qt Quick/QML 并形成其余技术栈建议
- 负责人：architect
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-07 回复“OK，我理解了那就使用Qt Quick/QML，其他的技术选择呢”。
- 目标与范围：把 Qt Quick/QML 作为已确认界面形态写入 D-002 和 A-004，并在已确认产品边界内提出一期构建、媒体、视频/音频算法、渲染、并发隔离、持久化、测试、依赖和分发技术栈；区分已确认方向、架构建议和仍需用户/原型确认的许可与版本问题。
- 输入与依赖：D-001、D-002、A-002 0.2、[A-004 0.2](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)，以及 Qt、FFmpeg、OpenCV、CMake/vcpkg 和测试框架的当前官方资料。
- 优先级：未设定。
- 完成条件与确认方式：更新 D-002 和 A-004 0.3，形成 A-005 0.1 技术栈建议，并以 D-003 proposed 汇总等待确认的其余技术基线；负责人自查范围、依赖方向、许可证风险和验证门槛，无独立评审要求。
- 进展：已确认 Qt Quick/QML；已完成一期技术栈分层、组件选择、排除项、目录边界、版本策略、许可证门槛和首个垂直切片建议。
- 成果与验证证据：D-002 更新；D-003 proposed；[A-004 0.3](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)；[A-005 0.1](artifacts/A-005-mvp-technology-stack-proposal.md)。
- 阻塞与下一位行动人：本任务无阻塞。D-003 尚待用户确认或调整；目标平台已由 D-004 收敛为 Windows，在 Qt 许可证路径、H.264 编码后端和最低 Windows 版本未确认前，不冻结发布构建。
- 更新日期：2026-09-07。

## T-005：落实 Qt 界面与 C/C++ 算法技术方向
- 负责人：architect
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-07 明确提出“我的想法界面使用qt，算法使用c/c++来实现”。
- 目标与范围：把用户给出的界面框架和算法实现语言转成项目技术基线，明确 Qt 界面/应用层与独立 C/C++ 算法核心的依赖边界，更新 A-004；不在本任务中擅自确定 Qt Widgets/Qt Quick/QML 形态、具体版本、编译器、第三方库许可或发布平台顺序。
- 输入与依赖：D-001、A-002 0.2、[A-004 0.1](artifacts/A-004-mvp-technical-feasibility-and-requirements.md) 及本轮用户技术方向。
- 优先级：未设定。
- 完成条件与确认方式：登记已确认技术决定 D-002；将 A-004 更新为 0.2，明确 Qt 与 C/C++ 技术基线、模块依赖方向、跨边界数据/内存/线程契约和待细化项；负责人自查记录与用户原话一致，无独立评审要求。
- 进展：已确认当前身份、岗位和项目资料未发生阻断变化；已登记 D-002，并把 A-004 的候选栈改为已确认基线，新增六项架构实现约束。
- 成果与验证证据：D-002；[A-004 0.2](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)。Qt UI 形态和 C/C++ 具体标准保持为后续技术细化项，没有超出用户本轮方向。
- 阻塞与下一位行动人：无。Qt Quick/QML 已由后续 T-006 与 D-002 确认；原型启动前仍需由架构与研发确定 Qt minor 版本、许可证路径、编译器和构建预设。
- 更新日期：2026-09-07。

## T-004：评估一期产品技术可行性并形成技术需求
- 负责人：architect
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-07 直接指派“根据产品需求判断技术的可实现性，并将其转成为技术需求”。
- 目标与范围：依据 D-001 已确认方向和 A-002 0.2 已批准产品需求，判断第一阶段独立桌面应用的技术可实现性，将产品能力转换为可实现、可验证的系统边界、模块职责、数据与接口契约、功能和质量属性要求，并列明关键风险、验证门槛与待产品确认项；不擅自扩大产品范围，不把候选技术选型写成已批准决定，也不授权生产部署。
- 输入与依赖：[A-002 0.2](artifacts/A-002-audio-visual-rhythm-product-brief.md)、D-001；[A-001 0.1](artifacts/A-001-package-static-analysis.md) 与 [A-003 0.1](artifacts/A-003-software-functional-reverse-analysis.md) 作为媒体处理、分发风险和参考能力边界的静态证据，二者 draft 状态不作为本项目实现来源或运行验收结论。
- 优先级：未设定。
- 完成条件与确认方式：形成 A-004 0.1 draft，包含总体可行性结论、假设和边界、建议架构、核心技术契约、可追踪的功能与非功能技术需求、验证计划、风险及待确认项；由负责人按 A-002 0.2 与 D-001 自查，本任务不要求独立评审或用户批准，成果是否转为 approved 另按项目确认流程处理。
- 进展：已刷新 architect 身份、岗位和有效知识，完整读取 A-002 0.2、D-001、相关项目记录，并核对 A-001 0.1 与 A-003 0.1 的参考能力和分发风险；已完成总体可行性判断、建议模块边界、统一时间与事件契约、18 项 P0 功能需求、10 项质量属性需求、产品需求追踪、风险控制和 G0～G4 验证门槛。
- 成果与验证证据：[A-004 0.1：一期 MVP 技术可行性与技术需求](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)，状态 draft。负责人已按 A-002 0.2 全部 P0 条目自查追踪关系，并将已确认范围、工程假设、候选选型和 8 项待确认输入分开记录；结论为“有条件可实现，允许进入算法原型和端到端垂直切片，不在验证门槛通过前承诺完整 MVP 效果或工期”。
- 阻塞与下一位行动人：本任务无阻塞，已按约定形成候选稿。目标平台已由 D-004 收敛为 Windows；最低 Windows 版本、典型素材与格式/规模边界、基准硬件、离线或云端边界、音色许可及“卡点自然”评分口径仍需用户/产品侧确认。下一位行动人为 project-manager，可在接收现有 H-001 后依据 A-004 协调 G0/G1 原型计划，成果批准仍由项目确认流程另行处理。
- 更新日期：2026-09-07。

## T-003：逆向梳理安装包所含软件的完整功能面
- 负责人：developer-reverse
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-07 直接指派“进一步帮我分析下这几款软件的所有功能”。
- 目标与范围：基于 `package/` 中与 A-001 0.1 同版本的样本，深入梳理 `osci-render`、`sosci`、其独立程序与 VST3 形态以及 Blender 插件的静态可见功能；覆盖用户工作流、输入输出、项目与预设、音频/MIDI、可视化、效果器、录制/视频导出、互联、设置、许可限制和异常路径，并区分直接证据、静态推断和待动态验证。这里的“所有功能”以当前样本可静态恢复的功能面为边界，不把通用 JUCE/系统库能力或孤立字符串误报为产品功能。
- 输入与依赖：`package/` 中 5 个 ZIP；[A-001 0.1](artifacts/A-001-package-static-analysis.md) 的样本哈希、包结构与安全基线。A-002 及 D-001 属于产品候选方向，不作为逆向结论依据。
- 优先级：未设定。
- 完成条件与确认方式：形成 A-003 draft 功能逆向报告，按产品和交付形态给出可核对的功能分类、关键类/符号/字符串或源码证据、产品间差异、置信度与未覆盖项；负责人自查，无独立评审或用户批准要求。
- 进展：已完成 Linux 独立程序与 VST3 的产品符号/字符串二次提取、交付形态编译单元对比、sosci 内嵌项目参数恢复、VST 元数据核对和 Blender 源码逐功能审查；已按产品、工作流和交付形态重建静态可见功能面。
- 成果与验证证据：[A-003 0.1：安装包软件功能逆向报告](artifacts/A-003-software-functional-reverse-analysis.md)。报告列出 osci-render 的输入/生成器、MIDI 合成、26 种内置效果与 Lua 自定义效果、调制和 Blender 互联，sosci 的音频示波器能力，两者共用的显示/录制/离线导出，以及 VST3/平台差异；同时给出 ELF 虚拟地址、文件偏移、VST metadata 和 Blender 源码位置作为复核索引。
- 阻塞与下一位行动人：无。负责人已完成静态自查；报告列出的动态验证不属于本任务完成条件，如需执行应由用户另行授权隔离环境。
- 更新日期：2026-09-07。

## T-002：定义音画双向节奏创作工具的产品方向与 MVP
- 负责人：product-manager
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-07 直接提出“将声音做成可视化”以及“有视频可以生成对应卡点的音频，有节奏感”的产品设想。
- 目标与范围：澄清声音驱动视觉和视频驱动节奏音频两条用户流程，提炼可共享的产品能力，形成目标用户、核心价值、MVP 范围、非目标、验收标准及待决定事项的候选需求；本任务不决定具体算法、框架或工程实现。
- 输入与依赖：用户本轮产品设想；A-001 0.1 的样本边界、安全与分发风险；A-003 0.1 对 osci-render、sosci、独立程序、VST3 和 Blender 插件功能面的静态重建。两份逆向报告均为参考输入，不等同于获准复刻其实现、协议、素材或品牌。
- 优先级：未设定。
- 完成条件与确认方式：形成一份可供用户评审的候选产品需求，覆盖双向流程、建议的一期切片、可验证验收条件和关键待决定项；由本会话用户确认目标用户与一期主路径后完成，后续技术可行性由相应技术岗位评估。
- 进展：已依据 A-003 0.1 将 A-002 修订为 0.2。逆向输入表明参考软件在音频/MIDI、示波器、效果调制、脚本、VST3、Blender 和专业互联上功能完整，但没有确认“从普通视频的镜头/运动事件生成节奏音轨”的工作流。用户于 2026-09-07 回复“OK，把你生成的内容提交一把”，确认采用独立桌面应用、视频到可编辑节奏音轨为主、音频到基础视觉为辅的第一阶段方向；D-001 已确认。
- 成果与验证证据：[A-002 0.2：音画双向节奏创作工具产品需求](artifacts/A-002-audio-visual-rhythm-product-brief.md)，输入版本为 A-001 0.1 与 A-003 0.1，状态 approved，批准依据为 D-001。
- 阻塞与下一位行动人：无。后续协调请求见 H-001；下一位行动人为 project-manager，接收后依据已确认需求协调项目目标摘要和技术可行性评估计划。
- 更新日期：2026-09-07。

## T-001：分析 package 目录中的安装包
- 负责人：developer-reverse
- 状态：completed
- 授权来源与日期：本会话用户于 2026-09-07 直接指派“我把待分析的安装包已经放在package目录了，你来帮我分析下”。
- 目标与范围：对 `package/` 中现有安装包开展不执行样本的静态分析，记录样本标识与 SHA-256，识别压缩包结构、目标平台、可执行文件格式与架构、直接相关依赖、关键程序与安装行为线索，并形成可复核报告；不上传样本、不修改原始安装包、不在当前日常主机直接运行未知程序。
- 输入与依赖：`package/` 中 5 个 ZIP 安装包；以任务登记后实际计算的文件清单、大小和 SHA-256 为准。
- 优先级：未设定。
- 完成条件与确认方式：形成一份 draft 静态分析报告，包含样本清单、环境与方法、包结构、主要二进制及格式/架构、依赖和行为线索、证据与复现命令、结论、限制和待动态验证项；负责人自查，无独立评审或用户批准要求。
- 进展：已完成 5 个 ZIP 的哈希与包结构核对、Linux ELF 分析、Windows Inno Setup 6.7.0 元数据及载荷拆取、PE/ELF 安全属性和依赖检查、关键行为字符串取证，以及 Blender 插件源码审查；全程未执行样本。
- 成果与验证证据：[A-001 0.1：package 安装包静态分析报告](artifacts/A-001-package-static-analysis.md)。报告记录了全部外层和主要内层文件 SHA-256、文件偏移证据、复现命令与动态验证边界；Windows 安装器及抽出载荷的 Authenticode 状态为 `NotSigned`。
- 阻塞与下一位行动人：无。动态验证不在本任务授权范围内，已列入 A-001 待办；如需继续，应由用户另行授权在隔离环境执行样本。
- 更新日期：2026-09-07。

状态与登记权限见根 [项目运行协议](../../PROJECT_PROTOCOL.md)。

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
