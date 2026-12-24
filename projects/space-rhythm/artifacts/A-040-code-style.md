# 太空律动代码风格

- 项目：space-rhythm
- 成果 ID：A-040
- 负责人：build-engineer-windows-qt
- 关联任务：[T-047、T-051](../TASKS.md)
- 版本：0.8
- 更新日期：2026-12-25
- 状态：draft
- 来源及输入版本：T-047 新工程代码风格原稿、[D-019、D-022、D-023、D-024、D-025、D-026、D-027](../DECISIONS.md) 及用户指定的文档存放位置。
- 版本记录：2026-12-21，project-manager 将原稿移入 OPC，保留示例和格式约定。2026-12-23，按 T-051 更新 Qt 与 FFmpeg 的依赖和部署示例。2026-12-23，0.3 合并 Qt 路径和运行配置。2026-12-23，0.4 将应用和测试的 Qt 组件查找统一放入 Qt.cmake。2026-12-25，0.5 补充 C++ 函数体换行规则和头文件分组示例。2026-12-25，0.6 明确业务模块统一构建为动态库。2026-12-25，0.7 禁止使用匿名命名空间，补充文件内辅助函数的写法。2026-12-25，0.8 按 D-024 更正 GoogleTest 安装说明，区分占位目录和已有测试源文件的模块。

本页适用于太空律动新工程。下文的文件和目录路径均相对于产品仓库根目录。
修改已有文件时保留周围代码的排版，只整理本次改动涉及的内容。

所有文本文件统一使用 UTF-8（无 BOM）编码和 Unix LF（`\n`）换行，包括源码、脚本、配置、测试和文档。
`.editorconfig` 设置编码、换行和缩进，`.gitattributes` 让 Git 在各平台都以 LF 检出文本文件。

## 目录与命名

应用入口和 QML 放在 `app/`，公共头文件放在 `include/<module>/`，模块实现和测试分开维护。
目录直接放在工程根下，不再套一层 `src/`。以 `core` 为例，文件和目标按下表对应。

| 用途 | 位置 | 名称示例 |
| --- | --- | --- |
| 应用 | `app/CMakeLists.txt` | `space-rhythm` |
| 公共头文件 | `include/core/` | 引用时写 `"core/文件名.h"` |
| 模块实现 | `modules/core/CMakeLists.txt` | `module-core` |
| 模块测试 | `tests/core/CMakeLists.txt` | 源文件 `tests_core.cpp`，目标 `tests-core` |

项目自有的 CMake 目标和显式命名的 CTest 测试用小写字母和短横线。文件名与目标名分开处理。
空目录用 `.gitkeep` 占位，加入实际文件后移除该目录的占位文件。

## CMake

每级缩进 4 个空格。简单命令写在一行。多行列表每项一行，右括号单独一行，与命令对齐。
按目标名、依赖查找、目标定义、目标配置、子目录接入分组，组间空一行。

### 根工程与子目录

根目录的 `CMakeLists.txt` 统一设置工具链检查、语言标准和编译选项。
先初始化 CTest 和安装目录，再引入依赖脚本，按字母顺序接入同一组子目录。带条件的测试入口单独放在业务子目录之后。Qt 的运行路径由 `cmake/Qt.cmake` 在生成阶段配置。

```cmake
include(CTest)
include(GNUInstallDirs)

include("${PROJECT_SOURCE_DIR}/cmake/FFmpeg.cmake")
include("${PROJECT_SOURCE_DIR}/cmake/Qt.cmake")

add_subdirectory(app)
add_subdirectory(modules)

if(BUILD_TESTING)
    add_subdirectory(tests)
endif()
```

`modules/CMakeLists.txt` 和 `tests/CMakeLists.txt`
分别按字母顺序列出 `add_subdirectory()`。每个子目录直接使用原生 CMake 命令定义自己的目标，
不再用 `SpaceRhythmModule.cmake` 统一封装。源文件显式列出，便于从构建文件看出目标包含哪些实现。

### 模块与测试

用 `set(target …)` 定义当前目标，后面统一引用 `${target}`。链接其他模块时写实际目标名。
只有头文件或尚无实现的模块按下面的方式传递公共头文件目录。

```cmake
set(target module-core)

add_library(${target} INTERFACE)

target_include_directories(${target} INTERFACE "${PROJECT_SOURCE_DIR}/include")
```

业务模块加入实现后，使用 `add_library(${target} SHARED …)` 显式构建动态库，逐项列出源文件，把公共头文件目录的作用域改为 `PUBLIC`。
各模块直接配置 DLL 导出宏，并通过 `install(TARGETS ${target} RUNTIME DESTINATION "${CMAKE_INSTALL_BINDIR}")` 安装运行库。
根工程和预设不提供业务模块的静态库开关。测试辅助库可按需使用 `STATIC`。

采用 GoogleTest 的模块在 `tests/<module>/CMakeLists.txt` 中定义测试程序，用模块名前缀和标签区分用例。
下面的 `core` 目录尚无测试源文件，先用 `return()` 跳过。已有测试源文件的模块（如 `media`）直接查找 GTest 并创建目标。

```cmake
set(target tests-core)

if(NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/tests_core.cpp")
    return()
endif()

find_package(GTest CONFIG REQUIRED)

add_executable(${target} tests_core.cpp)

target_link_libraries(${target} PRIVATE
    module-core
    GTest::gtest_main
)

gtest_discover_tests(${target} TEST_PREFIX "core-" PROPERTIES LABELS core)
```

### Qt 与 FFmpeg 依赖

根目录的 `vcpkg.json` 固定依赖基线和 Qt 6.12.1 的端口版本。两个预设共用 `x64-windows` 和工程根目录的 `vcpkg_installed/`。
源码和工具缓存在 `vcpkg_installed/downloads/`，编译中间文件放在较短的 `out/vcpkg/`，避免 Windows 上 Qt 插件生成路径过长。上述目录不提交 Git。
Qt 和 FFmpeg 的 Release 动态库位于 `x64-windows/bin/`，Debug 动态库位于 `x64-windows/debug/bin/`，两者使用对应配置的动态 CRT。

从旧 Qt SDK 迁移时，先用 `cmake --fresh --preset debug` 或 `cmake --fresh --preset release` 清除旧的 CMake 包路径缓存。
`vcpkg.json` 默认安装 GoogleTest，常规配置无需指定 `GTest_DIR`。传入 `-DBUILD_TESTING=OFF` 会跳过测试目标，vcpkg 仍安装 GoogleTest。

`cmake/FFmpeg.cmake` 与 `cmake/Qt.cmake` 各自查找依赖、提供导入目标并安装对应许可证。应用、模块和测试直接链接所需目标。
vcpkg 的 FindFFMPEG 提供各配置的库路径，FFmpeg.cmake 据此定义 `FFmpeg::` 目标。Qt 自带 `Qt6::` 目标，已包含 Debug、Release 的导入库和 DLL 路径。

`cmake/Qt.cmake` 在根目录查找一次应用和测试所需的 Qt 组件。先引入 CTest，确保读取 `BUILD_TESTING` 时已有默认值。

```cmake
set(qt_root "${VCPKG_INSTALLED_DIR}/${VCPKG_TARGET_TRIPLET}")
set(Qt6_DIR "${qt_root}/share/Qt6")

set(qt_components Concurrent Core Gui Qml Quick)
if(BUILD_TESTING)
    list(APPEND qt_components QuickTest Test)
endif()
find_package(Qt6 6.12.1 EXACT CONFIG QUIET REQUIRED COMPONENTS ${qt_components})
```

`EXACT` 精确匹配版本，`CONFIG` 加载 Qt 的 CMake 包配置，`QUIET` 减少可选依赖的提示，`REQUIRED` 保证缺失必需组件时配置失败。
`Qt.cmake` 为应用生成 `qt6.conf`。仅在存在 `tests-ui` 目标时，才按 `Qt6::Core` 的实际 DLL 位置为测试生成独立配置。
`app/CMakeLists.txt` 在应用目录调用 `qt_standard_project_setup`，构建和安装时用 `windeployqt` 扫描 `app/qml/`，部署运行时加载的 QML 模块和插件。

## CMake 预设与 JSON

- `CMakePresets.json` 和 `vcpkg.json` 使用 2 个空格缩进。对象和数组展开为多行，每个字段或数组元素单独一行。
- 配置、构建、测试共用 `debug` 和 `release` 两个名称。`release` 继承 `debug`，只写有差异的字段。
- 共享预设使用 Ninja 和工程相对路径。输出按 `${presetName}` 隔离在 `out/` 下。构建预设用 `TERM=dumb` 逐行显示进度。
- 本机工具路径通过开发环境或 `CMakeUserPresets.json` 提供。个人预设和 `out/` 均不提交 Git。

下面是 `configurePresets` 数组中的 Release 配置。

```json
{
  "name": "release",
  "inherits": "debug",
  "cacheVariables": {
    "CMAKE_BUILD_TYPE": "Release"
  }
}
```

## C++ 默认写法

- 每级缩进一个 Tab。函数声明和定义的签名及参数列表各自保持单行。简单调用、赋值和条件尽量写在一行，复杂表达式按可读性折行。
- 函数定义的左花括号另起一行，左右花括号各占一行，与函数签名对齐。构造函数如有成员初始化列表，在列表结束后换行。析构函数、内联函数、空函数及 `TEST`、`TEST_F` 等测试体也遵循这一格式。
- 源文件、头文件和测试代码中禁止使用匿名命名空间（`namespace { ... }`）。仅供当前源文件使用的非成员辅助函数用 `static` 定义。内部类型按使用范围放在函数、类或具名命名空间中。
- 系统、标准库和第三方头文件统一用 `<...>`，放在第一组。项目头文件用 `"..."`，放在第二组。组内按头文件路径的字母顺序连续排列，两组之间空一行。
- 需要 C 链接的第三方头文件保留 `extern "C"` 包裹，按头文件路径排入第一组。依赖类定义的生成文件（如 Qt 的 `.moc`）在对应定义之后引入。
- 条件和循环的左花括号放在语句行末。多行条件的左花括号跟在右括号后。分支和异常处理写作 `} else if (...) {`、`} else {`、`try {` 和 `} catch (...) {`。
- 裸指针和智能指针统一用 `pointer == nullptr` 判空。优先写显式类型，成员变量用 `apiKey`、`model` 这样的名称，末尾不加下划线。
- 回调用独立命名函数。函数体内直接传参或赋给局部变量的 lambda 也提取为命名函数。

```cpp
#include <cstddef>
#include <vector>

#include "core/item.h"

static const Item* itemAt(const std::vector<Item>& items, std::size_t index)
{
	if (index >= items.size()) {
		return nullptr;
	}

	return &items[index];
}

void reset()
{
}
```
