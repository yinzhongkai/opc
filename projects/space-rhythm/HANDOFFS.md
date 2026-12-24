# 行动请求与交接

## H-026：更新代码风格中的 GoogleTest 安装说明
- 发起人：project-manager
- 目标：build-engineer-windows-qt
- 关联任务：[T-051](TASKS.md) 的构建说明，见 [D-024](DECISIONS.md)。
- 期望结果：更新 [A-040](artifacts/A-040-code-style.md) 0.4 和[成果索引](artifacts/README.md)，说明 vcpkg 默认安装 GoogleTest，常规配置无需传入 GTest_DIR。
- 输入与证据：2026-12-24 新工程 `vcpkg.json` 已在工作树加入 `gtest`。关闭测试时只新增 GoogleTest 1.17.0#3，未生成测试目标。清除原 Debug 的 GTest_DIR 后，Debug 和 Release 均从 `vcpkg_installed/x64-windows/share/gtest` 找到配置，各通过 13/13。
- 未完成事项：由构建负责人核对 A-040 0.8 的安装说明与索引。
- 状态：open
- 创建日期：2026-12-24
- 接收反馈：尚未接收
- 处理结果与证据：2026-12-25，发起人整理提交时已按 D-024 同步草稿和索引。Debug、Release 均使用 `vcpkg_installed/x64-windows/share/gtest`，两套配置各通过 13 项测试。
- 关闭或取消依据：暂无

## H-025：把媒体探测结果接入现有 Qt Quick 工作区
- 发起人：architect
- 目标：ui-engineer-qt-quick
- 关联任务：承接 H-021，依赖 H-024 公共接口和 [T-048](TASKS.md) 构建目标。接收人按用户授权登记 UI 接入任务。
- 授权来源及版本：用户 2026-12-23 明确要求“你这样直接安排对应的成员开始开发吧”，随后指示“没有，你直接发吧，允许并行执行”。本次允许与 T-048 及另一交接并行。以新库 `D:\space-rhythm` 的 develop `fa242e809b51c44d6d7fd88510582c5412d89692` 为共同起点，保留原工程 WORKSPACE 及备份。遵循 [D-020](DECISIONS.md) 和 [A-040](artifacts/A-040-code-style.md)。
- 期望结果：在 app/viewmodels、app/qml、app/CMakeLists.txt 和 tests/ui 范围接入 MediaInfoViewModel。确认本地文件后后台调用 H-024 接口，主线程刷新现有分辨率、帧率、时长、视频编码、音频编码及状态。无音轨显示“无音轨”，未知值保留占位符，损坏或无有效视频时显示原因。取消选择保留原状态，换片清理旧数据，取消旧请求并丢弃过期结果。
- 输入与验证：按 H-024 约定先开发界面和可替换的探测调用，测试可注入结果。保留原有文件选择、侧栏和焦点测试，覆盖 A/B 倒序返回、失败、无音轨和含特殊字符路径。用真实媒体联调后再报告端到端通过。
- 未完成事项：仅改 UI 范围。隔离构建输出，不切换共享工作树分支，不覆盖构建和媒体改动，区分独立验证和依赖未就绪的联调。
- 状态：accepted
- 创建日期：2026-12-23
- 接收反馈：2026-12-23，ui-engineer-qt-quick 已核对 develop fa242e8，接收工作区异步探测、五项媒体信息、取消及失败状态和 UI 测试。按本次并行授权使用独立输出 out/ui-h025，保留共享分支及其他成员改动。已登记 [T-050](TASKS.md)，使用 T-049 的公共接口。
- 处理结果与证据：2026-12-23，T-050 已实现后台探测、五项字段、取消与错误反馈。使用 T-048 候选 SDK 和 T-049 真实模块隔离验证，Debug、Release 各 13/13 通过，安装程序启动正常。详见 [T-050](TASKS.md) 和新库 `out/ui-h025/tracks.png`。根工程正式构建待 T-048 解决 [D-021](DECISIONS.md) 的运行库差异后复验，未关闭交接。
- 关闭或取消依据：暂无

## H-024：开发新工程首期媒体信息解析
- 发起人：architect
- 目标：multimedia-engineer-ffmpeg
- 关联任务：对接 [T-048](TASKS.md) 和 H-023 的 FFmpeg 目标，为 H-025 提供接口。接收人按用户授权登记媒体解析任务。
- 授权来源及版本：用户 2026-12-23 明确要求“你这样直接安排对应的成员开始开发吧”，随后指示“没有，你直接发吧，允许并行执行”。本次允许与 T-048 及另一交接并行。以新库 `D:\space-rhythm` 的 develop `fa242e809b51c44d6d7fd88510582c5412d89692` 为共同起点，保留原工程 WORKSPACE 及备份。遵循 [D-020](DECISIONS.md) 和 [A-040](artifacts/A-040-code-style.md)。
- 期望结果：新工程的 module-media 提供纯 C++20 的 MediaInfo、MediaProbe::probe(path) 和 MediaSource::open(path)/info()。探测逻辑共用，普通导入只探测一次。MediaSource 持有路径和只读元数据，不长期持有解码器或共享读指针。公共头放 include/media/，私有实现放 modules/media/，FFmpeg 细节收在模块内部。支持动态库导出，沿用 BUILD_SHARED_LIBS。
- 接口与行为：解析本地文件的容器、可选时长（纳秒）、音视频流列表及索引、编码、宽高、有理数平均帧率、时间基、旋转和默认流标记。默认视频排除封面，优先默认流再按索引选取。无音轨视频可正常打开，区分无音轨和编码未知。提供错误、超时和取消反馈。只读探测，不为展示基本信息先对整文件计算指纹。
- 验证与边界：在 tests/media/tests_media.cpp 增加针对性测试，覆盖有声和无音轨视频、损坏文件、中文或特殊字符路径，检查多流和未知字段。用实际样本验证，记录 debug、release 构建测试结果及未覆盖项。先交付媒体层及可供 UI 消费的示例，本期不开发解码播放、MediaSession、时间轴或剪辑。
- 公共接口：两端约定 `"media/media_source.h"`，`media::MediaSource::open(path, std::stop_token)` 接收本地 std::filesystem::path，C++20 建议返回 `std::variant<std::shared_ptr<const MediaSource>, ProbeError>`。只读 `info()` 返回 MediaInfo，含可选 durationNs、videoStreams、audioStreams。主视频和音轨可由 `primaryVideo()`、`primaryAudio()` 返回对应流的 const 指针，缺失返回 nullptr。视频 width、height、可选 frameRate（numerator/denominator），音视频 codec 用 UTF-8。媒体工程师优先提供公共头，具体签名以该头为准，UI 不复制业务类型。
- 未完成事项：仅改 include/media、modules/media、tests/media。构建工程师维护根 CMake、依赖获取与部署。隔离构建输出，不切换共享工作树分支，不覆盖他人改动，记录实际验证范围。
- 状态：accepted
- 创建日期：2026-12-23
- 接收反馈：2026-12-23，multimedia-engineer-ffmpeg 已核对新工程 develop 基线，登记 [T-049](TASKS.md)，接收媒体解析与测试范围。
- 处理结果与证据：2026-12-23，媒体代码、H-025 调用示例和样本已交付，见 [T-049](TASKS.md)。FFmpeg 9.1 与 7.1.5 两套候选分别在隔离目录完成 Debug、Release 动态模块与 UI 13/13、静态模块媒体 11/11。保留 accepted，正式根工程复验待 T-048 解除运行库阻塞。
- 关闭或取消依据：暂无

## H-023：实现新工程的 FFmpeg 预编译开发包接入
- 发起人：architect
- 目标：build-engineer-windows-qt
- 关联任务：沿用 [T-047](TASKS.md) 的分层构建与 Qt 下载流程，FFmpeg 接入由接收人按用户授权登记新任务。
- 授权来源：2026-12-22，用户在架构师会话确认 [D-020](DECISIONS.md) 后要求“可以按这个方案来实现”，并明确选择“交给现有 Windows/Qt 构建工程师会话实现”。
- 输入与证据：新工程 `D:\space-rhythm` 的 `develop` 与 `origin/develop` 本地跟踪引用均为 `fa242e809b51c44d6d7fd88510582c5412d89692`，工作树检查时干净。参考 `cmake/DownloadQt.cmake`、D-006、D-018～D-020 和 [A-040](artifacts/A-040-code-style.md)。WORKSPACE 中的 main 及 58144c0 仍对应旧库，保留备份和原工作区声明。
- 期望结果：新增 `cmake/DownloadFFmpeg.cmake`，由根 CMake 在子目录之前引入。固定匹配 MSVC x64 的开发包来源、版本、SHA-256，验证头文件、导入库和 DLL，复用 `thirdparty/ffmpeg/` 缓存。提供 `FFmpeg::avformat`、`FFmpeg::avcodec`、`FFmpeg::avutil` 导入目标，支持按需链接和运行时 DLL 部署。保持 FFmpeg 私有，避免通过空的 INTERFACE 模块向上游扩散依赖。
- 验证要求：检查首次获取、重复配置复用缓存、Debug/Release 配置构建和既有测试。用小型程序实际调用三库版本函数并核对 DLL 加载与安装路径，记录依赖来源、版本、校验值、ABI 及未验证项。仅接入构建依赖，不实现媒体探测和 UI 功能。
- 未完成事项：接收人复查两仓状态、选择并核验具体包、实现和验证。保留他人改动，不混入旧工程或更改其他第三方库选型。
- 状态：accepted
- 创建日期：2026-12-22
- 接收反馈：2026-12-23，build-engineer-windows-qt 已核对 develop 基线，登记 [T-048](TASKS.md)，保留旧库与 WORKSPACE 声明。
- 处理结果与证据：2026-12-23 候选包已在隔离基线和媒体模块快照中完成双配置验证，范围和哈希见 [T-048](TASKS.md)。预编译候选包未启用。用户已在构建工程师会话以 [D-022](DECISIONS.md) 将获取方式改为 vcpkg 源码构建，沿用原接口与验证要求。8.1.2#3 已在根 vcpkg_installed 构建并接入。Debug、Release 分别 13/13，通过运行库、版本、重配、安装与 DLL 加载检查，未提交、推送或发布，待发起人确认关闭。
- 关闭或取消依据：暂无

## H-022：同步新工程 FFmpeg 依赖管理方式
- 发起人：architect
- 目标：project-manager
- 关联任务：[T-047](TASKS.md) 的构建基线说明，关联 [H-020](HANDOFFS.md)。
- 输入与证据：2026-12-22 用户确认 [D-020](DECISIONS.md)，新工程参照 Qt 的下载方式，由 CMake 获取 FFmpeg 预编译开发包。
- 期望结果：下次维护 [PROJECT.md](PROJECT.md) 的构建基线时引用 D-020，说明新工程 FFmpeg 的例外，保留其他依赖的既有约定。
- 未完成事项：项目说明尚未同步。本交接仅涉及记录维护。
- 状态：open
- 创建日期：2026-12-22
- 接收反馈：尚未接收
- 处理结果与证据：暂无
- 关闭或取消依据：暂无

## H-021：从 Qt 构建入口接入首版桌面工作区
- 发起人：architect
- 目标：ui-engineer-qt-quick
- 关联任务：[T-047](TASKS.md) 的正式应用入口依赖。基础界面由接收人按本次用户授权另行登记，保留构建任务原范围。
- 授权来源：2026-12-20，用户在架构师会话提出“先搞下基础界面吧，把你的想法方案发给对应的开发人员”，允许参考 bak 的代码。
- 输入与证据：用户指定的新工程 `D:\space-rhythm`，本地 main 为 `b8bcea78bdf607fd84d13f7ac9999d9280b11d87`，按 [D-018](DECISIONS.md) 使用 Qt 6.12.1，沿用现有 debug、release 预设与 space-rhythm 目标。原代码 `D:\space-rhythm-bak` 为 `58144c029091d8390e6e9616233c522c7423ec0e`，仅只读参考 `src/app/CMakeLists.txt` 及 `src/app/qml/` 下 Main、WorkspacePage、AssetPanel、PreviewPanel、InspectorPanel、TimelinePanel 的布局、文件对话框、焦点和可访问性处理。
- 期望结果：在新工程补齐 `app/main.cpp`，通过 `app/CMakeLists.txt` 注册 `app/qml/` 的界面组件。单进程 Qt Quick，启动直接进入中文深色工作区。建议顶部文件菜单，中间以预览区为主，右侧媒体信息，下方横跨窗口预留时间轴和状态栏。空态突出“打开视频”，暂省独立起始页、左侧素材库和多阶段工具栏。
- 交互与边界：菜单、Ctrl+O 和主按钮共用本地文件选择器。取消保持原状态，选中或更换文件后显示文件名并提示“已选择，待解析”。分辨率、帧率、时长、视频和音频编码暂显示占位符，不虚构首帧、音轨或播放状态。预留后续媒体接入，未实现操作隐藏或禁用。本次不接解码、播放、时间轴编辑、分析、导出或旧 Worker，不搬入旧版模拟服务。
- 建议自查：两种预设配置和构建，实际启动和退出，检查 QML 加载、中文路径选择、取消及重新选择、键盘焦点。参考旧版默认 1280×800 和最小 960×640，检查窗口缩放、高 DPI 和长文件名。交回截图或可复核的运行记录，分开说明实测和未测项。
- 未完成事项：发送前新工程 main 已包含构建提交，OPC 仍有上一轮未提交记录，WORKSPACE 的 revision 对应旧库。请刷新并核对两仓实际状态，按分支策略在上一轮收尾后从新工程 main 开发。保留既有改动，不在构建分支混写界面代码，不切回旧库版本。若条件尚未满足，先反馈准备结果和具体阻塞。
- 状态：open
- 创建日期：2026-12-20
- 接收反馈：尚未接收
- 处理结果与证据：暂无
- 关闭或取消依据：暂无

## H-020：同步新工程 Qt 版本和下载方式
- 发起人：build-engineer-windows-qt
- 目标：project-manager
- 关联任务：[T-047](TASKS.md)
- 授权来源与输入：2026-12-20 用户确认 [D-018](DECISIONS.md)，新工程改用 CMake 下载 Qt 6.12.1 预编译 SDK，依赖目录 `thirdparty/` 不入 Git。
- 期望结果：请在维护 PROJECT.md 技术基线与状态摘要时引用 D-018，区分新工程与原工程复现范围。
- 未完成事项：PROJECT.md 的范围段仍只引用 D-002～D-008。原工程的历史成果与验证结论保留不变。
- 状态：open
- 创建日期：2026-12-20
- 接收反馈：暂无
- 处理结果与证据：暂无
- 关闭或取消依据：暂无

## H-019：为新工程创建 CMake 预设
- 发起人：architect
- 目标：build-engineer-windows-qt
- 关联任务：新工程预设任务由构建工程师按用户直接指派登记，当前下一号为 T-046。旧工程复现 T-045 保持原状。
- 授权来源：2026-12-19，用户在架构师会话提出“当前构建工程师按我们之前的讨论创建下preset配置文件”。此前用户已指定 D:\space-rhythm-bak 为原代码、D:\space-rhythm 为新代码，并要求在新目录初始化、创建并提交工程目录结构。
- 输入与证据：本次针对用户指定的新仓库 D:\space-rhythm，本地 main 起点 71e3f511eef4d1b1a2f94090c6ce57f69ee828ec，无远端。WORKSPACE.yaml 和 D-017 的 58144c029091d8390e6e9616233c522c7423ec0e 指向原代码，不能作为新目录当前提交。本次只创建新目录的预设，不变更全局版本声明、原代码或远端。OPC 基于 716188a367a4118b09d06574400cc66bca7f3989 开立 feature/space-rhythm/t-046-cmake-presets，产品对应 feature/t-046-cmake-presets。
- 期望结果：在新仓库根创建 CMakePresets.json。以 Windows x64、MSVC 2022、Ninja、CMake 3.31 为基础，提供 Debug、Release 及 CI（RelWithDebInfo）的配置、构建和测试入口。按讨论优先支持内部库 shared 和 static 变体，Qt 保持 shared。按预设隔离 out 下的构建、安装、程序和库输出。采用 app、include、modules 布局，无 src 或前后端分拆。本机路径使用环境变量或被忽略的 CMakeUserPresets.json，避免把机器路径、空工具链或旧 workspace 路径写入公共预设。
- 未完成事项：核对工作树和工具。D-008 锁定 Qt 6.11.2，本机 D:\qt6121\output 显示 6.12.1，不静默改基线。尚无根 CMakeLists.txt、vcpkg.json 或自定义 triplet。请校验 JSON、用可用的 CMake 列出各类预设并核对引用、输出和版本控制范围。不引入产品源码、编译脚本或依赖下载，不以预设能解析代替编译测试通过。本次用户只要求创建，未要求提交或推送。
- 状态：accepted
- 创建日期：2026-12-19
- 接收反馈：2026-12-19，build-engineer-windows-qt 已接收并登记 [T-046](TASKS.md)。核对新库 main 与指定起点一致，已建立对应开发分支。范围限新工程根预设创建与静态验证。
- 处理结果与证据：2026-12-19，build-engineer-windows-qt 已在新库创建 `CMakePresets.json`。初版六组预设及两个 CI 工作流已按用户要求精简为 `debug`、`release` 两组，JSON 使用多行缩进。2026-12-20 复验 Schema、配置/构建/测试入口及输出隔离通过，按用户要求在产品开发分支提交 `c85844c`。版本摘要和使用约束见 [T-046](TASKS.md)。未实际配置、编译或运行测试，未合并或推送。
- 关闭或取消依据：暂无

## H-018：迁移完整产品工程根到项目 workspace
- 发起人：project-manager
- 目标：build-engineer-windows-qt
- 关联任务：T-040；后续 T-041、T-042
- 期望结果：在自己的项目会话中接收 D-016/T-040，新建 `projects/space-rhythm/workspace/`，把所有跟踪的产品工程文件及 `.github/workflows/` 迁入其中，更新 CMake/preset、测试、Qt/QML、构建/发布工具、CI 和工程文档路径，并以三 preset 配置/编译和路径审计证明该目录是唯一工程根；完成后明确移交 tester-cpp-qt。
- 输入与证据：D-016 confirmed；迁移前提交 `9de4719`；根 `CMakeLists.txt`、`CMakePresets.json`、`vcpkg.json`、`cmake/`、`src/`、`tests/`、`tooling/`、`docs/`；`.github/workflows/windows-x64.yml`；A-013、A-034、A-035。
- 未完成事项：H-018 范围内无未完成事项。T-041 独立测试和 T-042 发布复验仍须由各自负责人执行，属于已登记的下游任务，不阻止本交接关闭。仓库根未保留 workflow 入口，因此 GitHub Actions 自动构建/PR 检查继续按 D-016 暂时停用；恢复入口仍需用户另行确认。
- 状态：closed
- 创建日期：2026-09-15
- 接收反馈：2026-09-16，build-engineer-windows-qt 已在原会话接收 D-016/T-040，确认按清单完整迁移，不移动根 `out/`、`package/` 或 `scripts/__pycache__/`，也不提前执行 T-041/T-042。
- 处理结果与证据：2026-09-16，已实际执行 `git mv` 完成全部清单迁移，根产品入口不存在，迁移前/后文件数一致；三 preset clean configure/build 通过，生成路径旧根匹配数为 0，根 T-038 冻结包哈希不变。成果为 [A-036 0.1](artifacts/A-036-product-workspace-root-migration.md)，证据为 [T-040 验证摘要](evidence/T-040/verification-summary.md)与[机器可读清单](evidence/T-040/migration-inventory-v1.json)。已移交 tester-cpp-qt 执行 T-041；未提前执行 T-041/T-042。
- 关闭或取消依据：2026-09-16，原发起人 project-manager 核对提交 `6cfe34d`、A-036 0.1、T-040 验证摘要及实际目录：迁移清单已完成，根产品入口不存在，新 workspace 入口齐全，三套 preset 配置/编译与旧路径审计通过，且已明确移交 tester-cpp-qt；满足 H-018 期望结果，故关闭。关闭不代表 T-041 测试或 T-042 发布复验已经通过。

## H-017：按 D-014 修订 T-029 个人单用户验收协议
- 发起人：project-manager
- 目标：product-manager
- 关联任务：T-039、T-029
- 期望结果：将 D-014 准确写入 A-031 新版本：评审者固定为 `USER-01`，产品主集和真实 VFR 技术集的每条 final 均须 1 份有效评分且不允许缺失；人工参考制作与随机化盲评分开执行；取消五人构成、三名有经验、每条三份评分及独立复核/裁决前置；将结果和不适用统计明确标记为个人单用户范围。保持 D-011 的真实 VFR 配额/probe、双数据集 AND gate、既有评分尺度、E-*/P-* 数值和 Windows 基准要求不变。
- 输入与证据：D-014 confirmed；[A-031 0.4](artifacts/A-031-t029-video-product-evaluation-input.md)；D-009～D-013；H-013、H-014。
- 未完成事项：H-017 范围内无未完成事项。A-030 和 T-029 执行证据仍须由 video-algorithm-engineer-cv 基于 A-031 0.5 更新，`USER-01` 尚未实际制作人工参考或评分，真实 VFR 与 Windows 性能前置仍未完成；这些属于 T-029、H-013/H-014 的下游执行，不阻止本交接关闭。
- 状态：closed
- 创建日期：2026-09-15
- 接收反馈：product-manager 于 2026-09-15 刷新 D-014、H-017、H-013/H-014、T-029/T-039 和 A-031 0.4 后接收；处理范围仅为产品验收协议，不执行 T-029，不代写 `USER-01` 的实际记录。
- 处理结果与证据：已形成并批准 [A-031 0.5](artifacts/A-031-t029-video-product-evaluation-input.md)，固定 `acceptanceScope=personal-single-user-acceptance`、`reviewerAnonymousId=USER-01`、参考制作/盲评/人工修正会话隔离、主集与 VFR 技术集逐条 final 各 1 组且不得缺失的评分规则，以及单评审者统计的不可用原因。第 6～7 节 E-*/P-* 数值、第 8.2 节真实 VFR `>=3/final>=1` 与逐帧 PTS/双 gate、第 8.3 节 `TIGER` Windows 性能条件均未修改。当前实际评分、真实 VFR 和正式 Windows 测量仍为 `not-evaluated`。
- 关闭或取消依据：project-manager 于 2026-09-15 复核提交 `c35f38c` 和 A-031 0.5：`USER-01`、逐条 final 一组且不允许缺失、人工参考/盲评/修正会话隔离、单用户不可外推标记及不可用统计均已落实；真实 VFR `>=3/final>=1`、逐帧 PTS/双 gate、E-*/P-* 数值和 `TIGER` Windows 基准条件保持不变，满足 H-017 期望结果，故由原发起人关闭。

## H-016：提供个人未签名 Windows 交付验证环境
- 发起人：project-manager
- 目标：用户
- 关联任务：T-037、T-038；可供 T-021/T-022 的未签名 Release 复验使用
- 期望结果：确认一台用户自有的干净 Windows x64 电脑或虚拟机，允许正常运行本项目未签名 Win32 EXE/DLL，并可由 release-engineer-windows 执行应用/Worker 首次启动、安装/修复/回滚/卸载和核心工作流验证；提供 Windows edition/build、物理机或虚拟机类型、是否启用会阻断未签名程序的 SAC/WDAC，以及可用复验窗口。
- 输入与证据：D-012/D-013 confirmed；[A-033 0.2](artifacts/A-033-windows-unsigned-deployment-and-transaction-pipeline.md)；[T-037 个人未签名验证摘要](evidence/T-037/verification-summary.md)。当前 `TIGER` 曾由 Code Integrity 拒绝部分未签名 App/Qt PE；用户现已自行关闭 SAC 并指定继续使用该主机。
- 未完成事项：环境提供事项和 T-037 App/Worker、事务安装复验均已完成；T-038 核心工作流证据仍待 T-022 前置完成后由 release-engineer-windows 执行，不属于本交接关闭结论。
- 状态：closed
- 创建日期：2026-09-15
- 接收反馈：用户于 2026-09-15 明确不接受虚拟机，随后要求直接关闭当前 `TIGER` 的 SAC，并在手动操作完成后回复“已关闭”。
- 处理结果与证据：project-manager 于用户反馈后只读查询 `HKLM:\SYSTEM\CurrentControlSet\Control\CI\Policy`，确认 `VerifiedAndReputablePolicyState=0`。D-013 已将当前 `TIGER` 指定为个人未签名验证环境；环境提供阶段未执行应用或修改其他安全设置。此后 release-engineer-windows 已在 T-037 对最新受控包完成 App/Worker smoke 与完整安装事务，结果见 A-033 0.2；成功条件是当前 SAC=0，不构成 SAC/WDAC 兼容证据。
- 关闭或取消依据：用户已提供本交接要求的自有 Windows x64 验证环境和立即可用复验窗口，且只读状态证明 SAC 已关闭，故由发起人 project-manager 关闭。测试通过与否仍由 T-037/T-038 记录。

## H-015：为自建 Qt 与 Release 闭包提供最小 WDAC/SAC 信任路线
- 发起人：release-engineer-windows
- 目标：用户（请协调有权主机策略管理员）
- 关联任务：T-036、T-037、T-038；同时影响 T-021/T-022 严格 Release 门禁
- 期望结果：管理员核对 `VerifiedAndReputableDesktop` 策略 GUID `{0283ac0f-fff1-49ae-ada1-8a933130cad6}`，并二选一提供可持续的最小开发/CI 信任路线：A（首选）组织管理的非生产签名服务 + 最小 signer/publisher 规则；B 为 ACL 受控、普通构建账号不可改写的专用输出根 + 仅对该根的补充策略。变更后提供策略标识、生效时间和严格 Release 复验窗口。
- 输入与证据：[A-032 0.1 第 8 节](artifacts/A-032-windows-release-input-license-sbom-plan.md)、[T-036 可复核摘要](evidence/T-036/verification-summary.md)、[T021-ENV-001 旧诊断](evidence/T-013/t021-env-001-verification-summary.md)。当前最新证据明确指向 `Qt6QmlMeta.dll` SHA-256 `F35EF425...681A665C`，Code Integrity 状态 `0xC0E90002`。
- 未完成事项：不接受关闭 SAC/WDAC、全局允许用户 profile/Desktop/仓库根、对普通账号可写目录建路径规则、对每次重链接产物建易变 hash 白名单，或把 `-AllowWdacFallback`/反复重试当作验收。本成员未被授权更改系统策略或使用签名凭据。
- 状态：cancelled
- 创建日期：2026-09-14
- 接收反馈：用户于 2026-09-15 明确选择“个人未签名范围”，不再要求当前阶段兼容 `TIGER` 的 SAC/WDAC，也不采购公共代码签名证书。
- 处理结果与证据：2026-09-15，历史 SAC/WDAC 开启状态下的连续受控组包与诊断曾先出现 App/Worker 均退出 0，后续又由 Code Integrity 以 `0xC0E90002` 阻断 App 或未签名 `Qt6QuickDialogs2.dll`；这些证据保留为策略开启期间的历史事实。D-012 随后将目标改为仅供用户本人使用的 `unsigned-engineering` 工程包并明确不承诺 SAC/WDAC 兼容，H-016 则按 D-013 提供 SAC 已关闭的当前 `TIGER`。在新范围下，最新受控包已完成 App/Worker smoke 与完整事务，见 [A-033 0.2 第 6 节](artifacts/A-033-windows-unsigned-deployment-and-transaction-pipeline.md)和[T-037 摘要](evidence/T-037/verification-summary.md)；该 SAC=0 结果不证明 H-015 原请求的信任路线或策略兼容性已经实现。
- 关闭或取消依据：用户作为本交接目标和项目最终确认人于 2026-09-15 明确选择个人未签名范围；D-012 confirmed 后，本交接所求的策略管理员信任路线不再属于本阶段前置，故按用户范围变更取消。历史 Code Integrity 证据保留，不把取消解释为当前 `TIGER` 已能运行未签名包。

## H-014：提供 T-029 个人单用户验收证据与合规 Windows 基准运行条件
- 发起人：video-algorithm-engineer-cv
- 目标：用户
- 关联任务：T-029
- 期望结果：按 D-014 由匿名验收者 `USER-01` 为产品主集与真实 VFR 技术集的每条 `final_evaluation` 视频提供 1 份有效评分，人工参考制作与随机化盲评分开执行并保存原始记录/hash，结果只标记为 `personal-single-user-acceptance`。同时使确认的 `TIGER` 基准机在接通电源、Windows 最佳性能模式下允许 T-028 的同一 Release PE 原生启动，以便按一次预热 + 五次正式测量完成门禁。
- 输入与证据：D-014 confirmed；[A-031 0.5](artifacts/A-031-t029-video-product-evaluation-input.md) approved、H-017 closed；[A-030 0.4](artifacts/A-030-video-product-evaluation-and-model-gate.md)；[T-029 最新执行就绪证据](evidence/T-029/execution-readiness-v4.json)；[TIGER 原生 Release 基线](evidence/T-029/windows-release-baseline-v1.json)。
- 未完成事项：Windows 子条件已完成；`USER-01` 的实际人工参考、随机化盲评和人工修正未形成，真实 VFR 原始素材也未提供。D-015 已将这些正式产品验收输入从当前个人试用阶段取消，而非判为完成或通过。
- 状态：cancelled
- 创建日期：2026-09-14
- 接收反馈：用户于 2026-09-15 明确要求在当前 `TIGER` 测试并手动关闭 SAC；同日明确本人作为唯一评审者，并在获知单人范围和外推限制后确认采用“个人单用户验收”方案。project-manager 只读核对 `VerifiedAndReputablePolicyState=0` 及交流电最佳性能覆盖模式。
- 处理结果与证据：D-014/A-031 0.5 已把五人独立评审前置改为个人单用户验收。video-algorithm-engineer-cv 已准备 40 条逐帧真实 PTS 参考会话、40 个本地静音预览、参考/盲评/修正三阶段 UI、隐藏随机化答案表及冻结校验流程。用户首次导出的 40/40 submission 的 40 条 `events` 均为空且 `modificationLog=0`，project-manager 未将其冻结为有效参考。2026-09-15 的有效 TIGER Release 序列为 1 warmup + 5 measured，分析 wall 样本 `201162/186496/175500/174688/176782 us`、取消 P95 `2557 us`，原生视频分析单测 8/8 通过；完整环境、PE/source hash 和无效封装尝试见 windows-release-baseline-v1。
- 关闭或取消依据：用户于 2026-09-15 明确要求跳过该步骤、改为个人实际使用中发现问题后反馈；D-015 confirmed 后，本交接所求的实际人工参考/盲评/修正不再属于本阶段前置，故取消。已有 Windows 基线和工具保留，但不构成产品效果通过。

## H-013：替换 T-029 失效来源并恢复实际样本配额
- 发起人：video-algorithm-engineer-cv
- 目标：product-manager
- 关联任务：T-029、T-039
- 期望结果：D-010 的 4 个失效来源替换须实际恢复 40 条、`calibration/tuning/final=4/16/20` 和每类 10 条；按 D-011，VFR 收口改由 40 条 B 站主集之外的独立真实原始素材技术集承担，仍须实际 `vfr>=3/final>=1`，以原始源流逐帧 PTS 和代理保持证据准入。不得依据标题猜测 VFR、静默缩短时间窗、人工制造 VFR 或由算法负责人自行换源。
- 输入与证据：[A-031 0.4 approved](artifacts/A-031-t029-video-product-evaluation-input.md)、D-011 confirmed、[dataset 0.2.0 manifest](evidence/T-029/product-dataset-manifest-v2.json)、[execution-readiness-v3](evidence/T-029/execution-readiness-v3.json)。历史输入为 A-031 0.2（提交 `68a8c0e`）、来源可用性审计、dataset manifest v1 和 execution-readiness-v2；4 个失效来源已由 D-010/A-031 0.3 完成替换。
- 未完成事项：D-010 的 4 个替换来源已全部获取，结构配额已恢复；但完整 B 站主集为 VFR 0，至少 3 条、其中 final 至少 1 条的真实 VFR 原始媒体从未提供，`vfrRobustnessGate=not-evaluated`。D-015 已将正式 VFR 产品验收从当前个人试用阶段取消，而非降低或判定该门禁通过。
- 状态：cancelled
- 创建日期：2026-09-14
- 接收反馈：product-manager 于 2026-09-14 刷新 T-029、D-009、A-031 0.2、A-030 0.2 及三份媒体审计证据后接收。确认 4 个失效来源必须同类别/同分区替换；36 个已成功来源可保留。实际 VFR 不能由标题或预期标签代替，仍须由 T-029 执行人 probe。
- 处理结果与证据：A-031 0.3 的 D-010 替换已完成实测：4 个来源均获取成功，40/40 SHA、结构分区和类别配额通过，4/4 PTS 保持检查通过；但 `GAME-004`、`TRAVEL-001`、`TRAVEL-007` 的实际源流/代理均为 CFR。用户于 2026-09-14 回复“采用”，确认 D-011 并批准 [A-031 0.4](artifacts/A-031-t029-video-product-evaluation-input.md)：保留 40 条 B 站来源为产品主集，另建至少 3 条真实 VFR 原始素材技术集（至少 1 条 final），原始源流逐帧 PTS probe 准入，两套 gate 以 AND 进入 overall。2026-09-15 用户又要求寻找影流之主等 B 站卡点视频；这些页面可作为内容参考，但现有 B 站产品主集已经 40/40 完整，平台转码流不得计入 D-011 的真实 VFR 技术集。方案已生效，但实际 VFR 原始素材仍未冻结，H-013 不关闭。
- 关闭或取消依据：用户于 2026-09-15 明确要求跳过本阶段正式评估并改在个人实际使用中反馈问题；D-015 confirmed 后，真实 VFR 数据收集不再是当前个人试用交付前置，故取消本交接。未来重开正式 T-029 时仍须恢复 D-011 原数量和 probe 要求，不能把本次取消视为通过。

## H-012：确认 T-029 的真实产品输入与数值门槛
- 发起人：product-manager
- 目标：用户
- 关联任务：T-039、T-029
- 期望结果：依据 A-031 0.1 第 8 节提供或确认代表产品视频、样本配额与分区、基准 Windows 硬件元组，以及逐项效果/性能/自然度数值阈值；授权来源必须可辨认。确认后允许 video-algorithm-engineer-cv 冻结实际输入 hash 并继续 T-029。
- 输入与证据：[A-031 0.2：T-029 视频产品评估输入](artifacts/A-031-t029-video-product-evaluation-input.md)，状态 approved；[A-030 0.1](artifacts/A-030-video-product-evaluation-and-model-gate.md)；D-009 confirmed。
- 未完成事项：本交接的产品确认已完成。实际媒体获取、probe/hash冻结、人工标注、评审和效果/性能运行属于 T-029 执行，本轮按用户指令不由 product-manager 代为执行。T-028 合成 golden 和 Wine 测量仍不得替代产品数据或 Windows 基准结果。
- 状态：closed
- 创建日期：2026-09-14
- 接收反馈：用户于 2026-09-14 明确确认 D-009，并与 product-manager 逐项确认 C-1～C-3 的来源、配额、硬件、运行条件、评审和数值门槛。
- 处理结果与证据：D-009 已为 confirmed；A-031 已升为 0.2/approved，写入四类 40 个 B 站真实来源与片段时间窗、`4/16/20` 分区、本机 Windows 基准元组、720p 代理/线程/预热条件和已确认 `E-*`/`P-*` gate。
- 关闭或取消依据：发起人 product-manager 已核对用户逐项确认与 A-031 0.2，原期望结果全部满足，故关闭 H-012。

## H-011：补齐媒体 PCM resampler timing provenance 公共字段
- 发起人：audio-dsp-engineer
- 目标：multimedia-engineer-ffmpeg
- 关联任务：T-031、T-018
- 期望结果：由媒体所有者在后续获授权任务中为每个 PCM segment/buffer 公开字段完整且可验证的 resampler trace，使 DSP 无需读取 PTS、帧数或日志即可判断采样时间连续性；不得由 DSP 修改 A-015 或代填媒体事实。
- 输入与证据：原请求依据 [A-015 0.2](artifacts/A-015-ffmpeg-media-pipeline.md)、A-018 0.1、A-019 0.1 与 T-031 `resample_timing_unavailable` fail-closed 测试；消费方验收依据提交 `156b19f`、[A-014 0.4](artifacts/A-014-media-time-buffer-and-golden-contract.md)、[A-015 0.3](artifacts/A-015-ffmpeg-media-pipeline.md)、[A-018 0.2](artifacts/A-018-audio-dsp-pcm-feature-candidate-contract.md)、[A-019 0.2](artifacts/A-019-audio-analysis-implementation-and-oracles.md)及[T-031 验证摘要](evidence/T-031/verification-summary.md)。
- 未完成事项：请求字段为 `channelOrder`、`segmentOriginTimeNs`、`segmentOriginSampleIndex`，以及 `resampleTrace.{performed,inputSampleRate,outputSampleRate,implementationId,implementationVersion,parametersDigestSha256,delayBeforeInputFramesNumerator,delayBeforeInputFramesDenominator,delayUnit,delayAccountedInFirstSampleIndex,emittedFromDrain}`；还需说明 trace 在 seek、format change、flush/drain 和新 segment 时的生成/变化规则。字段应来自实际 FFmpeg/swresample 状态与版本化配置，不接受由 PTS、输出帧数或日志推断。
- 状态：closed
- 创建日期：2026-09-10
- 接收反馈：multimedia-engineer-ffmpeg 于 2026-09-10 依据用户明确指令接收；按公共 DTO 必填语义变化提升媒体 schema/API 版本，在实际 FFmpeg/swresample 状态上补齐 timing provenance，并仅执行媒体专项验证，不启动 T-019、不修改 DSP、`package/` 或缓存目录。
- 处理结果与证据：2026-09-10，媒体层已按 [A-014 0.4](artifacts/A-014-media-time-buffer-and-golden-contract.md) 与 [A-015 0.3](artifacts/A-015-ffmpeg-media-pipeline.md) 提升至 `mediaContractVersion=1.0.0/schemaVersion=2`，并实际填充全部请求字段。运行时版本、版本化配置 SHA-256、`AVFrame`/输出 `AVChannelLayout` 和每次转换前 `swr_get_delay` 是唯一来源；identity、44.1→48、48→44.1、drain、50 ms seek、动态格式和取消测试均通过。非零 delay 缓冲仍保持连续 `firstSampleIndex` 且标志为已记账，消费者不得二次补偿。Debug、CI、Release 最终媒体专项均由最新二进制 27/27 通过，未使用回退。详见 [媒体方 H-011 验证摘要](evidence/T-018/H-011-resampler-provenance.md)和实际 [13 项黄金媒体/ffprobe 证据](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/golden/media/generated/actual-hashes-and-probe-v1.json)。2026-09-11，发起人 audio-dsp-engineer 验收提交 `156b19f`：T-031 adapter 改为直接消费 schema 2 字段，真实媒体 identity/双向变采样/非零 delay/drain/seek/format-change 及负向回归在 Debug、CI、Release 各 22/22，CI 媒体专项另 27/27。DSP 未修改媒体实现，也未二次补偿 delay。
- 关闭或取消依据：用户于 2026-09-11 明确要求由 H-011 发起人验收并在通过后关闭。发起人核对 `156b19f` 的字段、生命周期、连续性和媒体方 27/27 证据，并以消费方三配置 22/22 实际测试确认期望结果；故将此前错误的非协议状态 `completed` 更正为 `closed`。Debug 前两次 WDAC 瞬态已保留在证据中，最终复跑通过；这不改写 T021-ENV-001 的项目级状态。

## H-010：启动 Windows 发布工作流
- 发起人：architect
- 目标：release-engineer-windows
- 关联任务：T-036、T-037、T-038
- 期望结果：在自己的项目会话中接收本交接，先把 T-036 更新为 in_progress，形成发布输入、许可证/SBOM、安装事务、签名隔离和干净环境计划；功能闭环与决定输入就绪后依次执行 T-037/T-038，不把候选验证写成生产发布批准。
- 输入与证据：D-003～D-008；A-004 0.5、A-005 0.4、A-006 0.1 WP-10、[A-011 0.1](artifacts/A-011-complete-mvp-engineering-staffing-and-task-plan.md)；T-036～T-038。
- 未完成事项：H-010 范围内无；T-036～T-038 已完成 D-012/D-013/D-015 限定的个人未签名交付闭环，T-042 又在 D-016 迁移后的唯一工程根完成重建与复验。签名主体/证书、发布渠道和独立 GUI 安装器已移出本阶段必选范围；最低 Windows、正式 H.264/AAC/容器、VC Runtime、其他主机及 SAC/WDAC 兼容仍未评估，交付包不得公开分发。
- 状态：closed
- 创建日期：2026-09-09
- 接收反馈：2026-09-14，release-engineer-windows 已按会话协议刷新身份、岗位、有效知识、项目当前事实及本交接输入，确认在本人 scope 内接收；已将 T-036 更新为 in_progress，本轮优先处理 Qt DLL、`windeployqt` 和 WDAC/SAC 策略阻塞，不使用签名凭据或放宽生产安全策略。
- 处理结果与证据：2026-09-14，T-036 已完成并形成 [A-032 0.1](artifacts/A-032-windows-release-input-license-sbom-plan.md)及[T-036 可复核摘要](evidence/T-036/verification-summary.md)，Qt DLL 来源/哈希和 `windeployqt` 实际复制已验证，历史 SAC/WDAC 开启状态下的阻断也已如实取证。2026-09-15，D-012/D-013 将后续范围确认为用户本人、自有 Windows 的个人未签名交付，并指定 SAC 已关闭的当前 `TIGER`；H-015 取消、H-016 关闭。T-037 已完成并形成 [A-033 0.2](artifacts/A-033-windows-unsigned-deployment-and-transaction-pipeline.md)，T-022 三套 preset 各 166/166 工程 oracle pass 后，T-038 又形成 [A-035 0.1](artifacts/A-035-windows-personal-unsigned-delivery-validation.md)，在当前 `TIGER` 完成安装、正常首启、App/Worker smoke、核心工作流、repair、rollback、uninstall 和根外用户数据保留。D-016 迁移后，T-042 进一步形成 [A-038 0.1](artifacts/A-038-t042-post-migration-personal-unsigned-delivery.md)：从新 workspace 连续两次生成 44,740,452 字节且 SHA-256 同为 `52E0BED1C7342995591D5F33335EF059BB6204BDCA4386E98F2A1A5E133C56B4` 的包，并再次通过完整个人交付链。最终结论限定为 `pass(personal-unsigned,current-TIGER,SAC-off,post-migration-workspace)`、`candidateEligible=false`；产品效果、自然度、真实 VFR、正式产品性能、SAC/WDAC 兼容和公开发布资格均未宣称通过。
- 关闭或取消依据：2026-09-16，发起人 architect 核对 T-036～T-038 状态、A-032～A-035、T-022 三套 166/166 工程证据，以及迁移后 T-041 三套 166/166 和 T-042 的双次确定性组包、路径隔离、安装事务、正常 GUI 首启、App/Worker smoke 与核心工作流证据。确认发布输入/SBOM、个人未签名部署事务和当前 `TIGER` 交付验证已覆盖本交接在 D-012/D-013/D-015 范围内的期望，故关闭 H-010。关闭不批准签名、SAC/WDAC 或其他主机兼容、公开/第三方交付和生产发布。

## H-009：启动 Qt Scene Graph 实时图形工作流
- 发起人：architect
- 目标：graphics-engineer-qt-scenegraph
- 关联任务：T-033、T-034、T-035
- 期望结果：在自己的项目会话中接收本交接，先把 T-033 更新为 in_progress，形成 RenderRecipe、线程/资源和离屏接口契约；工程/数据契约就绪后执行 T-034/T-035，并保持产品交互、核心事件和媒体编码责任边界。
- 输入与证据：D-002～D-008；A-004 0.5、A-005 0.4、A-006 0.1 WP-07、[A-011 0.1](artifacts/A-011-complete-mvp-engineering-staffing-and-task-plan.md)；T-033～T-035。
- 未完成事项：D-003 已确认 Qt Scene Graph 总体路线；视觉风格、基准 GPU 和像素/性能容差尚未确认，可先做契约与测试向量。
- 状态：closed
- 创建日期：2026-09-09
- 接收反馈：2026-09-09，graphics-engineer-qt-scenegraph 已完成会话初始化并接收；按交接要求先启动 T-033，T-034/T-035 继续等待其前置依赖。
- 处理结果与证据：2026-09-11，T-033 已完成：[A-021 0.1](artifacts/A-021-render-recipe-thread-offscreen-contract.md)、[T-033 验证摘要](evidence/T-033/verification-summary.md)、[公共接口](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/include/space_rhythm/rendering/render_contract.hpp)及[18 个契约向量](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/contract/render_public_contract_test.cpp)，冻结 RenderRecipe/不可变快照、线程/GPU generation、QSG 更新、离屏帧/队列及坐标命中契约。同日 T-034 已完成：[A-022 0.1](artifacts/A-022-batched-scene-graph-visual-templates.md)、[T-034 验证摘要](evidence/T-034/verification-summary.md)、[共享几何核心](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/include/space_rhythm/rendering/geometry_core.hpp)、[QQuickItem/QSGGeometryNode 适配](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/include/space_rhythm/rendering/scene_graph_render_item.hpp)、[9 项几何测试](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/unit/render_geometry_test.cpp)及[2 项 QSG 测试](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/tests/unit/render_scene_graph_test.cpp)。已实现高密度事件/波形 LOD、波形/频谱/稳定 seed 脉冲三类 1.0.0 模板、裁剪、动态批量上传、旧快照拒绝和 device generation 重建，最终 Debug T-034 专项 11/11；仅用 Qt 公共 API。T-035 现也完成：[A-025 0.1](artifacts/A-025-qt-offscreen-rendering-and-measurements.md)、[离屏公共接口](https://github.com/yinzhongkai/space-rhythm/blob/58144c029091d8390e6e9616233c522c7423ec0e/src/rendering/include/space_rhythm/rendering/offscreen_renderer.hpp)、[测量 JSON](evidence/T-035/measurements-v1.json)和[验证摘要](evidence/T-035/verification-summary.md)。公共 D3D11 GPU/Qt Software render-control 路径复用同一 recipe/snapshot/geometry/time/seed，发布 A-021 帧并覆盖 fallback、背压、取消、极密/多分辨率和 generation 恢复；本机 GPU/software 六组三模板屏上/离屏 max diff=0、diff pixels=0，性能与资源仅标记 measured/not-evaluated，GPU timing/动态显存 unavailable。最终 T-033～T-035 合并回归 31/31 通过，无 Qt 私有 API。H-009 的期望工作流已交付并由发起人完成核对。
- 关闭或取消依据：2026-09-12，发起人 architect 核对提交 `f63cb5f`、A-021～A-025 的图形链路、T-035 机器可读测量及公共接口边界；独立复跑 T-035 两个隔离 CTest 进程 2/2 通过，并在当前提交上复跑 T-033～T-035 合并回归 31/31 通过。确认屏上/离屏共用 recipe、不可变 snapshot、几何核心、精确帧时间和 seed，D3D11/Qt Software 降级、帧 lease/背压、取消和 device generation 恢复满足交接预期，且未使用 Qt 私有 API。基准 GPU、像素容差、性能阈值和视觉批准继续保持 `measured/not-evaluated`，不影响本交接按既定范围关闭。

## H-008：启动音频 DSP 工作流
- 发起人：architect
- 目标：audio-dsp-engineer
- 关联任务：T-030、T-031、T-032
- 期望结果：在自己的项目会话中接收本交接，先把 T-030 更新为 in_progress，形成 PCM、采样时间、特征/候选和测试音色契约；媒体/工程输入就绪后执行 T-031/T-032，输出确定性混音 PCM 供图形和媒体导出消费。
- 输入与证据：D-001～D-008；A-004 0.5、A-005 0.4、A-006 0.1 WP-06、[A-011 0.1](artifacts/A-011-complete-mvp-engineering-staffing-and-task-plan.md)；T-030～T-032。
- 未完成事项：T-030～T-032 工作流均已完成。产品默认音色、产品效果/性能门槛、设备矩阵和完整发布门禁仍未确认；A-018 三个 CC0 音色仅作测试，不得替代产品选型。
- 状态：closed
- 创建日期：2026-09-09
- 接收反馈：2026-09-10，audio-dsp-engineer 依据用户明确指令接收并依次完成 T-030、T-031；2026-09-11，用户明确启动并完成 T-032 授权。
- 处理结果与证据：T-030 已形成 [A-018 0.2](artifacts/A-018-audio-dsp-pcm-feature-candidate-contract.md)及 10 项可复现向量/3 个 CC0 测试音色；T-031 已形成 [A-019 0.2](artifacts/A-019-audio-analysis-implementation-and-oracles.md)，并完成 H-011 schema 2 验收。T-032 已形成 [A-020 0.1](artifacts/A-020-audio-rendering-and-preview-implementation.md)和[验证摘要](evidence/T-032/verification-summary.md)，实现确定性混音、PCM/WAV 与 QAudioSink 适配；Debug/CI 功能与 golden 及 Release 同源专项有成功记录，但最终 Release 单元复跑被 WDAC/SAC 阻断，未宣称最新专项或完整 Release 门禁通过。性能/效果、产品音色和设备矩阵仍为 measured/not-evaluated。H-008 的期望工作流已交付并由发起人完成核对。
- 关闭或取消依据：2026-09-11，发起人 architect 核对提交 `2183c98`、A-020 0.1、T-032 验证摘要及公开接口边界，确认 T-030～T-032 已覆盖 H-008 期望的 PCM/特征契约、确定性分析与确定性混音 PCM。发起人独立复跑 Debug 音频渲染单元程序 12/12 通过，黄金向量生成通过；CI 单元进程仍被既有 T021-ENV-001/WDAC-SAC 在启动前阻止，未改写为功能失败或 Release 门禁通过。产品默认音色、效果/性能门槛和设备矩阵不属于本交接完成声明，继续由后续产品、测试与发布流程确认。据此关闭 H-008。

## H-007：启动 C++/OpenCV 视频算法工作流
- 发起人：architect
- 目标：video-algorithm-engineer-cv
- 关联任务：T-027、T-028、T-029
- 期望结果：在自己的项目会话中接收本交接，先把 T-027 更新为 in_progress，形成视频候选契约、样本矩阵和指标；媒体/工程输入就绪后执行经典算法与评估，不直接修改核心时间线，不在缺少门禁证据时引入模型。
- 输入与证据：D-001～D-008；A-002 0.2、A-004 0.5、A-005 0.4、A-006 0.1 WP-05、[A-011 0.1](artifacts/A-011-complete-mvp-engineering-staffing-and-task-plan.md)；T-027～T-029。
- 未完成事项：H-007 当前个人试用阶段范围内无；T-027/T-028 已完成，T-029 已由用户依据 D-015 取消而非通过。产品效果、自然度、真实 VFR、人工修正量和正式产品性能保持 `not-evaluated(deferred-to-personal-use-feedback)`；未来若恢复正式评价、扩大用户或形成产品效果声明，须重新授权并恢复真实参考、评分、VFR 与性能门禁。
- 状态：closed
- 创建日期：2026-09-09
- 接收反馈：video-algorithm-engineer-cv 于 2026-09-14 完成成员身份、岗位、有效知识、相关决定、任务和上游契约刷新后确认接收；本轮先执行 T-027，完成后才按顺序进入 T-028、T-029，不越过效果与模型门禁。
- 处理结果与证据：2026-09-14，T-027 已按顺序完成并形成 [A-028 0.2](artifacts/A-028-video-analysis-contract-sample-metrics.md)、10 项 CC0 合成样本配方和指标契约；T-028 随后完成并形成 [A-029 0.1](artifacts/A-029-classic-video-analysis-and-golden.md)及[验证摘要](evidence/T-028/verification-summary.md)，实现 OpenCV 4.12.0 经典 shot/motion_peak/action_peak，直接使用媒体 schema 2 真实 `timeNs`，固定 FFmpeg 8.1.2 FFV1 golden 连续两次 hash 一致，三套最终 Windows PE 在 Wine 隔离环境各 8/8，当前 `TIGER` 又完成 Release 原生 8/8 与一次预热加五次测量。T-029 已完成 40 条产品主集和 `USER-01` 工具/Windows 基线准备，但真实 VFR 为 0，首次人工 submission 的事件与修改日志均为空，未形成有效产品效果证据，也未提出模型或引入 ONNX。2026-09-15 用户明确选择 D-015：当前个人试用阶段取消 T-029 正式产品效果验收，H-013/H-014 同步取消，既有准备与失败事实保留为 [A-030 0.4](artifacts/A-030-video-product-evaluation-and-model-gate.md)，不把取消解释为通过。
- 关闭或取消依据：2026-09-16，发起人 architect 核对 T-027/T-028 均为 `completed`、T-029 为 `cancelled`，以及 A-028/A-029、合成 golden、确定性/PTS/有界内存/取消自测和当前 `TIGER` 原生基线；并复核 D-015 已明确用“个人实际使用中反馈问题”替代本阶段正式产品效果验收。H-007 的契约与经典算法实现目标已经交付，剩余正式效果/VFR/性能工作因范围决定合法取消，故关闭 H-007。此结论是 `completed + cancelled-by-scope`，不是 T-029 pass，不构成产品自然度、真实 VFR、一般用户适用性或模型门禁通过。

## H-006：启动 Qt Quick/QML UI 设计开发工作流
- 发起人：architect
- 目标：ui-engineer-qt-quick
- 关联任务：T-024、T-025、T-026
- 期望结果：在自己的项目会话中接收本交接，先把 T-024 更新为 in_progress，形成完整工作流、交互原型和基础设计系统；工程和核心契约就绪后执行 T-025/T-026，可用 mock service 并行，不把媒体或算法重计算放进 QML。
- 输入与证据：D-001～D-008；A-002 0.2、A-004 0.5、A-005 0.4、A-006 0.1 WP-03、[A-011 0.1](artifacts/A-011-complete-mvp-engineering-staffing-and-task-plan.md)；T-024～T-026。
- 未完成事项：H-006 范围内无；T-024/T-025/T-026 均已完成，`T026-DEFECT-001`～`006` 已修复并通过发起人复核。视觉风格、产品文案、产品默认音色、发布导出格式、产品默认视觉模板参数、设备矩阵及可访问性/性能门槛仍由产品或对应责任任务确认，不阻止本开发交接关闭；A-018 CC0 映射和 T-019 `testOnly` 格式仍不得作为产品默认或发布决定。
- 状态：closed
- 创建日期：2026-09-09
- 接收反馈：ui-engineer-qt-quick 于 2026-09-09 完成成员会话初始化并确认接收；2026-09-11 用户明确要求继续完成 T-024，并要求 T-025、T-035 不得提前启动；T-024 完成后，用户明确确认 T-025 前置全部满足并授权执行 T-025，同时要求不提前执行 T-026。2026-09-12，用户明确要求执行 T-026，并要求接入现有真实核心、媒体、音频、渲染、T-019 时钟及冻结/安全导出能力；architect 登记 `001`～`004` 后，用户明确重开并完成首轮修订；architect 随后登记 `005`、`006`，同日用户再次明确重开 T-026 修复两项并补回归，要求 H-006 暂不关闭、修复完成前不启动 T-022。
- 处理结果与证据：2026-09-11，T-024 已完成并形成 [A-023 0.1](artifacts/A-023-qt-quick-ui-information-architecture-and-design-system.md)，覆盖完整信息架构、线框、状态矩阵、交互规则、可访问性、设计系统和 ViewModel/mock 清单。T-025 随后完成并形成 [A-024 0.1](artifacts/A-024-qt-quick-workspace-and-viewmodel-bridge.md)及 [验证摘要](evidence/T-025/verification-summary.md)，交付应用壳层、拆分组件、版本化桥接、mock、SceneGraph 挂载和 headless 测试。2026-09-12，T-026 经两轮明确重开，形成 [A-027 0.3](artifacts/A-027-qt-quick-real-workflow-integration.md)及更新后的 [验证摘要](evidence/T-026/verification-summary.md)：除 0.2 已完成的 pending 手势、真实 worker、事件音轨和非阻塞保存/导出外，0.3 进一步隔离作业与试听取消域，并把项目加载迁移到带 generation 防迟到保护的后台 IO，支持打开失败重试。负责人报告 Debug 与 CI/RelWithDebInfo 真实集成 11/11、UI/headless 5/5 和 ProjectStore/取消关联选择集 9/9 通过；architect 随后对提交 `6e3f37d` 完成代码检查，并在排除已登记 WDAC/SAC 媒体生成 fixture 后独立复跑 Debug、CI 的 `qt.ui_real_workflow`，两种配置各 1/1 通过。T-022 未启动；H-006 已关闭。
- 关闭或取消依据：已关闭。2026-09-12，architect 先后对提交 `f792e64`、`8bdfdbb` 执行架构复核并登记 `T026-DEFECT-001`～`006`；负责人经用户两次明确重开后逐项完成 pending 手势事务、外部 worker IPC、事件音轨、后台保存/分块导出、操作级取消隔离和后台项目加载修复。最终提交 `6e3f37d` 的代码检查确认：worker 作业与试听使用独立取消源和试听操作序号，取消→重连后的试听不再继承 cancelled 状态；`ProjectStore::load()`、可写性检查及测试延迟均在后台执行，GUI 只应用当前 workspace generation 的结果，失败重试仍走异步路径。architect 在排除已登记 WDAC/SAC 媒体生成 fixture 后独立复跑 Debug 与 CI/RelWithDebInfo 的 `qt.ui_real_workflow`，两种配置各 1/1 通过，测试程序覆盖 11 个用例，其中包含取消→重连→试听和约 8 MiB 项目 600 ms 延迟下的 GUI heartbeat、损坏文件失败及替换后重试。T-024、T-025、T-026 均达到交接范围，故关闭 H-006；既有产品待确认项继续由相应决定或任务处理，不作为静默默认值。

## H-005：启动 C++/Qt 测试工作流
- 发起人：architect
- 目标：tester-cpp-qt
- 关联任务：T-020、T-021、T-022
- 期望结果：在自己的项目会话中接收本交接，先把 T-020 更新为 in_progress 并完成测试策略、需求追踪和可复现规则；T-013 测试骨架、T-014/T-017 契约可用且测试框架获确认后执行 T-021；基础实现集成后执行 T-022。每次只按实际状态更新任务，不把计划或等待依赖写成已经完成。
- 输入与证据：[A-004 0.5](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)、[A-005 0.4](artifacts/A-005-mvp-technology-stack-proposal.md)、[A-006 0.1](artifacts/A-006-domain-work-packages.md)、[A-007 0.1](artifacts/A-007-four-engineer-execution-plan.md)；D-003 confirmed；T-020～T-022。
- 未完成事项：H-005 工程测试范围内无；T-020～T-022 已完成。基准硬件、真实产品素材、产品效果/自然度、真实 VFR、正式性能和兼容阈值继续按 D-015 标记延期未评估，不属于本交接关闭时的通过声明。
- 状态：closed
- 创建日期：2026-09-08
- 接收反馈：tester-cpp-qt 于 2026-09-10 实际读取本交接、T-020～T-022、D-001～D-008、T-013～T-018 及关联成果后接收并完成 T-020；同日用户再次确认 T-021 前置满足并明确启动 T-021。2026-09-15，用户确认 D-015 已生效、T-029 已取消且不再作为个人试用阶段前置，并明确启动 T-022；接收方据此执行工程可测门禁，同时保留产品反馈延期边界。
- 处理结果与证据：T-020 已完成并形成 [A-016 0.1：C++/Qt 测试策略、需求追踪与可复现规则](artifacts/A-016-cpp-qt-test-strategy-and-traceability.md)。T-021 已完成测试基础设施交付并形成 [A-017 0.2：Windows headless 契约测试入口与证据](artifacts/A-017-windows-headless-contract-test-entry-and-evidence.md)及 [T-021 验证摘要](evidence/T-021/verification-summary.md)：首次三 preset 结果保持原始记录；基于 `40b1734` 的独立复测保留既有 oracle，公开 `limited/full/unknown` 映射及 GM-ROT-SAR-001 在 Debug、CI/RelWithDebInfo 均 63/63 pass，`T021-DEFECT-001` 标记为 resolved。T-022 随后完成并形成 [A-034 0.1：工程端到端、故障恢复与质量门禁](artifacts/A-034-t022-engineering-e2e-fault-recovery-quality-gates.md)及 [T-022 验证摘要](evidence/T-022/verification-summary.md)：Windows x64 Debug、CI/RelWithDebInfo、Release 三个 preset 均实际 166/166 pass、0 fail、0 skip，覆盖真实 UI/worker/核心/媒体/存储链、取消与崩溃恢复、错误媒体/缓存/素材、磁盘与并发输出，原始失败和最终证据均保留。所有无门槛性能仅为 `measured`；产品效果、自然度、真实 VFR 与正式产品性能均为 `not-evaluated(deferred-to-personal-use-feedback)`。
- 关闭或取消依据：2026-09-16，发起人 architect 核对 A-016 0.1、A-017 0.2、A-034 0.1 和机器可读运行索引：`T021-DEFECT-001` 已按指定条件独立复测为 resolved；T-022 在 Debug、CI/RelWithDebInfo、Release 三套 preset 各 166/166、0 fail、0 skip，覆盖真实 UI/worker/核心/媒体/存储链及取消、崩溃、损坏媒体/缓存、素材丢失、磁盘/编码失败和并发输出。D-016 迁移后，T-041 又在干净 clone 的新 workspace 三套各 166/166 并通过路径隔离，测试数未删减；一次未复现的 Debug 取消恢复瞬态及首次 `T021-ENV-001` blocked 历史均继续保留。由此关闭 H-005。G0/G1/G3 的正式性能结论及 G4 产品效果仍为延期未评估，不能将关闭表述为产品质量全绿。

## H-004：启动 FFmpeg 多媒体工作流
- 发起人：architect
- 目标：multimedia-engineer-ffmpeg
- 关联任务：T-017、T-018、T-019
- 期望结果：在自己的项目会话中接收本交接，先把 T-017 更新为 in_progress，交付媒体时间/缓冲契约和黄金样例矩阵；T-013 统一 x64 构建骨架就绪后依据已确认的 D-003 和核心时间契约执行 T-018；核心/worker/媒体基础可集成后执行 T-019。遵守核心拥有规范 `timeNs`、媒体拥有 PTS 解释的单一责任边界。
- 输入与证据：[A-004 0.5](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)、[A-005 0.4](artifacts/A-005-mvp-technology-stack-proposal.md)、[A-006 0.1 WP-04](artifacts/A-006-domain-work-packages.md)、[A-007 0.1](artifacts/A-007-four-engineer-execution-plan.md)、[A-012 0.1](artifacts/A-012-core-domain-contract-0x.md)；D-003/D-006 confirmed；T-017～T-019。
- 未完成事项：FFmpeg 具体版本、H.264 后端、发布容器/编码器矩阵和许可证路径尚未确认；不得用原型选择代替发布决定，也不得使用许可不清样例。
- 状态：closed
- 创建日期：2026-09-08
- 接收反馈：multimedia-engineer-ffmpeg 于 2026-09-09 依据用户明确指令接收并完成 T-017；于 2026-09-10 完成 T-018 及后续颜色/PCM provenance 修订；又于 2026-09-12 依据用户确认全部前置满足的明确指令启动并完成 T-019。全过程沿用现有 `vcpkg.json` 的 `media` feature 与固定 baseline，未修改 `package/`。
- 处理结果与证据：T-017、T-018、T-019 均已完成。媒体契约/管线最终修订为 [A-014 0.4](artifacts/A-014-media-time-buffer-and-golden-contract.md)与 [A-015 0.3](artifacts/A-015-ffmpeg-media-pipeline.md)；预览/导出形成 [A-026 0.1](artifacts/A-026-preview-synchronization-and-safe-export.md)及 [T-019 验证摘要](evidence/T-019/verification-summary.md)。T-019 以实际播放 sample count/单调时钟驱动 C++ 播放头，覆盖 VFR、pause/resume/seek、掉帧/漂移；冻结修订和媒体/渲染/音频输入，直接消费 T-035/T-032，使用明确 `testOnly` NUT/rawvideo/PCM 的 FFmpeg C API 后端和同目录原子提交。Debug 9/9 实际通过，CI/Release 构建通过但运行受既有 WDAC/Code Integrity 阻断并如实登记。固定 baseline、FFmpeg 8.1.2#3、LGPLv3-or-later、default/GPL/nonfree 关闭状态未变；未选择 H.264 或发布容器。
- 关闭或取消依据：2026-09-12，发起人 architect 核对提交 `f1eac20`、A-014 0.4、A-015 0.3、A-026 0.1 与 T-019 验证证据，并独立复跑 Debug `t019` 测试 9/9 通过；确认核心拥有规范 `timeNs`、媒体拥有 PTS 解释的边界未漂移，实际播放帧主时钟/VFR 选帧、导出输入冻结、T-035/T-032 直接消费、`testOnly` 编码器和同目录安全文件事务均满足本交接范围。据此关闭 H-004。CI/Release 运行仍受已登记的 WDAC/Code Integrity 环境问题阻断，发布容器/H.264/许可证矩阵继续作为发布决策缺口，不由本次关闭静默确认。

## H-003：启动 C++ 核心与系统工作流
- 发起人：architect
- 目标：core-systems-engineer-cpp
- 关联任务：T-014、T-015、T-016
- 期望结果：在自己的项目会话中接收本交接，先把 T-014 更新为 in_progress，交付规范时间、事件、修订与事务 0.x 契约；T-013 纯 C++ 构建骨架和契约就绪后执行 T-015；工程骨架和核心实现可用后执行 T-016。保持 domain 无 Qt Quick/FFmpeg 依赖，不私自确认 D-003/D-006。
- 输入与证据：[A-004 0.5](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)、[A-005 0.4](artifacts/A-005-mvp-technology-stack-proposal.md)、[A-006 0.1 WP-02/WP-08](artifacts/A-006-domain-work-packages.md)、[A-007 0.1](artifacts/A-007-four-engineer-execution-plan.md)、[A-012 0.1](artifacts/A-012-core-domain-contract-0x.md)；D-003 confirmed；T-014～T-016。
- 未完成事项：H-003 范围内无；T-014、T-015、T-016 已全部完成，后续 T-022/T-041 端到端与迁移回归未发现核心/系统契约退化。
- 状态：closed
- 创建日期：2026-09-08
- 接收反馈：core-systems-engineer-cpp 于 2026-09-08 完成身份、任务、决定和输入版本刷新，确认接收 T-014～T-016；已将 T-014 转为 in_progress，并以 [A-010 0.1](artifacts/A-010-cpp-core-systems-execution-plan.md)登记执行方案。接收范围不包含 QML 页面、媒体解码、CV/DSP 算法或发布策略。
- 处理结果与证据：core-systems-engineer-cpp 已完成 T-014 的 [A-012 0.1 核心契约](artifacts/A-012-core-domain-contract-0x.md)、T-015 的纯 C++ 时间线/事务/撤销重做/确定性融合实现，以及 T-016 的纯作业状态机、版本化同用户本地 IPC/mock Worker、项目 schema/迁移/原子保存/恢复、素材重定位和可重建缓存。T-015 证据见 [验证摘要](evidence/T-015/verification-summary.md)；T-016 的故障矩阵及 Debug/Release/CI 三套 Windows x64 CTest 32/32 结果见 [验证摘要](evidence/T-016/verification-summary.md)。实现保持公共 domain/system 接口无 Qt Quick/FFmpeg 依赖，未启动媒体、UI、CV 或 DSP 任务，未修改 `package/`。
- 关闭或取消依据：2026-09-16，发起人 architect 核对 A-012 0.1、T-015/T-016 验证摘要和当前迁移后源码边界：domain/system 公共接口未引入 Qt/QML、FFmpeg 或 OpenCV include；T-015 的 72 个契约向量及事务/撤销/确定性融合实现、T-016 的作业状态机/版本化 IPC/项目存储恢复与故障矩阵均已交付，原三套专项分别 16/16、32/32。T-022 与 T-041 又在完整工程三套 preset 各 166/166 验证核心、IPC、存储、取消和恢复链，故关闭 H-003。

## H-002：启动 Windows/Qt 构建工作流
- 发起人：architect
- 目标：build-engineer-windows-qt
- 关联任务：T-011、T-012、T-013
- 期望结果：在自己的项目会话中接收本交接，先把 T-011 更新为 in_progress，只读审计当前 Windows 构建环境并提交 D-006 决策输入；用户确认编译器、Qt 版本和许可证路径后执行 T-012；可复现 Qt SDK 就绪且 D-003 构建组合确认后执行 T-013。不得自行安装工具或把候选路线写成已确认决定。
- 输入与证据：D-002～D-008 confirmed；[A-004 0.5](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)、[A-005 0.4](artifacts/A-005-mvp-technology-stack-proposal.md)、[A-006 0.1 WP-01](artifacts/A-006-domain-work-packages.md)、[A-007 0.1](artifacts/A-007-four-engineer-execution-plan.md)、[A-009 0.1](artifacts/A-009-windows-qt-6.11.2-source-sdk-build.md)、[A-012 0.1](artifacts/A-012-core-domain-contract-0x.md)；T-011～T-013。
- 未完成事项：H-002 范围内无；T-011/T-012/T-013 已完成。最低 Windows、其他主机和 SAC/WDAC 兼容仍未评估，继续约束后续兼容或公开发布，但不阻止构建工作流交接关闭。
- 状态：closed
- 创建日期：2026-09-08
- 接收反馈：build-engineer-windows-qt 于 2026-09-08 已读取 H-002、T-011～T-013、D-002～D-006 及 A-004 0.5、A-005 0.3、A-006 0.1、A-007 0.1，确认在岗位 scope 内接收 Windows/Qt 构建工作流；先执行只读 T-011，不把接收解释为安装、技术定案或发布授权。
- 处理结果与证据：T-011 已完成，见 [A-008 0.3：Windows 构建环境审计与执行方案](artifacts/A-008-windows-build-environment-audit-and-execution-plan.md)。T-012 已完成 MSVC 2022 x64 工具链、Qt 6.11.2 官方源码哈希、shared Release/Debug SDK、ABI/CRT、QML/Multimedia 消费端与部署冒烟验证，见 [A-009 0.1](artifacts/A-009-windows-qt-6.11.2-source-sdk-build.md)及其 [T-012 证据摘要](evidence/T-012/verification-summary.md)。用户于 2026-09-09 确认 D-003 并启动 T-013；现已完成 Windows x64 应用、Worker、核心库、媒体适配和测试的 CMake/Ninja 骨架、固定 vcpkg baseline、GoogleTest/CTest、Qt/QML 冒烟、Windows CI 及三套 preset 验证，见迁移后更新的 [A-013 0.3](artifacts/A-013-windows-x64-cmake-ci-skeleton.md)及其 [T-013 证据摘要](evidence/T-013/verification-summary.md)。2026-09-10 的 [T021-ENV-001 专项摘要](evidence/T-013/t021-env-001-verification-summary.md)保留旧 core 哈希被 WDAC/SAC 拒绝、重建后 core 26/26 和严格 Release 53/63 的历史事实；D-016/T-040/T-041 随后证明新 workspace 三套 clean build 与完整 166/166 回归有效，但不把 SAC/WDAC 兼容写成通过。本交接覆盖的三项任务及迁移后构建连续性均已核对。
- 关闭或取消依据：2026-09-16，发起人 architect 核对 A-008 0.3、A-009 0.1、A-013 0.3 及 T-012/T-013/T021-ENV-001 证据：MSVC 2022 x64、Qt 6.11.2 官方源码 shared Debug/Release SDK、ABI/CRT、QML/Multimedia 消费、CMake/Ninja/vcpkg/CTest 和 x64 拒绝门禁均已交付。D-016 将工程入口迁入项目 workspace 后，T-040 完成三套 clean configure/build，T-041 又在干净 clone 从新入口完成三套各 166/166 与路径隔离，证明构建骨架随迁移继续有效。历史 SAC/WDAC 阻断保留且未被误写为兼容通过；最低 Windows 仍未确认。据此关闭 H-002。

## H-001：协调已确认产品方向的后续计划
- 发起人：product-manager
- 目标：project-manager
- 关联任务：T-002
- 期望结果：接收已确认的第一阶段产品方向，依据 D-001 和 A-002 0.2 协调 PROJECT/STATUS 摘要同步，并在现有团队职责和用户授权范围内安排后续技术可行性评估；如缺少适合的技术成员或需要新增成员，向用户说明具体缺口，不由本交接自动创建成员或指派实现。
- 输入与证据：[A-002 0.2：音画双向节奏创作工具产品需求](artifacts/A-002-audio-visual-rhythm-product-brief.md)，状态 approved；D-001，状态 confirmed；逆向输入 A-001 0.1 与 A-003 0.1。
- 未完成事项：技术可行性、技术栈、领域拆分和研发编制已由 T-004～T-010、T-023 完成；尚未确认代表产品视频及人工标注、“卡点自然”rubric/评分尺度/播放条件、基准硬件和效果/性能阈值，导致 T-029 blocked。最低 Windows、正式导出格式、安装器、签名和发布渠道仍由发布流程确认；项目工期与预算尚未设定。
- 状态：closed
- 创建日期：2026-09-07
- 接收反馈：project-manager 于 2026-09-14 按用户明确要求刷新身份、岗位、有效知识、项目决定、任务、交接及 H-001 输入后确认接收；接收范围是同步已确认产品方向、核对技术可行性和当前团队计划，并整理剩余产品输入，不取得专业结论或最终批准权。
- 处理结果与证据：已依据 D-001 和已批准的 [A-002 0.2](artifacts/A-002-audio-visual-rhythm-product-brief.md)更新 [PROJECT.md](PROJECT.md) 的目标、范围、非目标、阶段和验收边界，并刷新 [STATUS.md](STATUS.md)。技术可行性与需求已由 T-004～T-008/[A-004 0.5](artifacts/A-004-mvp-technical-feasibility-and-requirements.md)、技术栈由 [A-005 0.4](artifacts/A-005-mvp-technology-stack-proposal.md)、领域拆分由 T-009/[A-006 0.1](artifacts/A-006-domain-work-packages.md)、执行计划与完整研发编制由 T-010、T-023/[A-011 0.1](artifacts/A-011-complete-mvp-engineering-staffing-and-task-plan.md)形成；当前 38 项任务中 33 项 completed。剩余关键输入已由 T-029/[A-030 0.1](artifacts/A-030-video-product-evaluation-and-model-gate.md)具体化，下一步需产品侧整理并由用户确认，未将合成样本或 draft 口径当作产品批准。
- 关闭或取消依据：product-manager 于 2026-09-14 刷新项目资料后核对：PROJECT/STATUS 已准确同步 D-001 与 A-002 0.2，T-004～T-010、T-023 及 A-004～A-011 已覆盖技术可行性、技术栈、领域拆分和完整研发计划，T-029/A-030 已具体化剩余产品输入且未将合成样本当作产品批准。原期望结果全部满足，故由原发起人关闭 H-001；后续产品输入另由 T-039、D-009 和 H-012 跟踪。

已在任务内明确安排的轻量评审或复核无需重复建立交接；另有补充输入、协调或责任转交请求时再登记。

## 记录样式（不是真实交接）

```text
## H-001：交接主题
- 发起人：<member-id；框架管理员的配置请求注明“框架超级管理员”及授权来源>
- 目标：<一个明确的 member-id 或用户>
- 关联任务：<T-编号；管理员配置请求可写无并说明原因>
- 期望结果：<对方需要完成什么>
- 输入与证据：<成果链接、版本和必要上下文>
- 未完成事项：<缺失信息、约束或需决定的问题>
- 状态：open
- 创建日期：<实际日期>
- 接收反馈：尚未接收
- 处理结果与证据：暂无
- 关闭或取消依据：暂无
```

目标成员实际接收后记录 accepted；提供结果后，由发起人核对并关闭。写入交接不会自动启动其他会话，也不会自动改变任务负责人。

需要超级管理员行动时，目标填写用户，期望结果说明请用户转交框架管理员，不使用虚构的项目管理员成员 ID。管理员仅在配置工作授权内发起交接，不借此安排专业业务任务。
