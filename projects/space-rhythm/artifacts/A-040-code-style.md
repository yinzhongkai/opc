# 太空律动代码风格

- 项目：space-rhythm
- 成果 ID：A-040
- 负责人：build-engineer-windows-qt
- 关联任务：[T-047](../TASKS.md)
- 版本：0.1
- 更新日期：2026-12-21
- 状态：draft
- 来源及输入版本：T-047 新工程代码风格原稿、[D-018、D-019](../DECISIONS.md) 及用户指定的文档存放位置。
- 版本记录：2026-12-21，project-manager 将原稿移入 OPC，保留示例和格式约定。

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

根目录的 `CMakeLists.txt` 统一设置工具链检查、语言标准、编译选项和内部库开关。
先引入依赖脚本，再按字母顺序接入同一组子目录。带条件的测试入口单独放在最后。

```cmake
include("${PROJECT_SOURCE_DIR}/cmake/DownloadQt.cmake")

add_subdirectory(app)
add_subdirectory(modules)

include(CTest)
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

加入实现后，在 `add_library` 中列出源文件，把公共头文件目录的作用域改为 `PUBLIC`。
需要跟随 `BUILD_SHARED_LIBS` 的内部库省略 `STATIC` 和 `SHARED`。默认生成动态库。

每个有 C++ 用例的模块在 `tests/<module>/CMakeLists.txt` 单独定义一个 GoogleTest 程序。
缺少测试源文件时先 `return()`，有用例时才查找 GTest。用模块名前缀和标签区分用例。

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

### Qt 依赖

`cmake/DownloadQt.cmake` 集中维护 Qt 版本、下载地址和 SHA-256。
当前使用 Qt 6.12.1 的 Windows x64 预编译包。依赖缓存放在 `thirdparty/`，不提交 Git。
各目录只查找自己使用的组件，复用 `${qt_version}`。

```cmake
# app/CMakeLists.txt
find_package(Qt6 ${qt_version} EXACT QUIET REQUIRED COMPONENTS Core Gui Qml Quick)

# tests/ui/CMakeLists.txt
find_package(Qt6 ${qt_version} EXACT QUIET REQUIRED COMPONENTS QuickTest)
```

`EXACT` 精确匹配版本，`QUIET` 减少查找过程中的普通提示，包括缺少可选 Vulkan 头文件的提示。
`REQUIRED` 保证缺失必需组件时配置失败。UI 测试在 `tests/ui/CMakeLists.txt` 单独使用 Qt Quick Test。

## CMake 预设与 JSON

- `CMakePresets.json` 使用 2 个空格缩进。对象和数组展开为多行，每个字段或数组元素单独一行。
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
- 系统、标准库和第三方头文件用 `<...>`，项目头文件用 `"..."`。两组之间空一行，组内按头文件路径的字母顺序排列。
- 条件和循环的左花括号放在语句行末。多行条件的左花括号跟在右括号后。分支和异常处理写作 `} else if (...) {`、`} else {`、`try {` 和 `} catch (...) {`。
- 裸指针和智能指针统一用 `pointer == nullptr` 判空。优先写显式类型，成员变量用 `apiKey`、`model` 这样的名称，末尾不加下划线。
- 回调用独立命名函数。函数体内直接传参或赋给局部变量的 lambda 也提取为命名函数。
