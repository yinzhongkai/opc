---
id: three-dimensional-asset-validation
name: 三维资产通用检查与交付验收
status: active
---

# 三维资产通用检查与交付验收

用于跨建模工具检查多边形资产及其交付文件。验收前记录资产用途、源版本、目标格式和消费端版本、单位和方向、关键尺度及容差、目标观察距离或姿态、性能预算以及允许的例外。对缺少参考的数据保留待确认结论。检查实际交付文件，并在干净场景或目标应用中回读。

| 检查项 | 方法与通过依据 | 自动化 |
|---|---|---|
| 文件与依赖 | 格式可解析，必需对象、材质、贴图和外部引用完整，回读后结构可用 | 格式校验、依赖遍历、回读 |
| 尺度与方向 | 核对单位、朝上轴、正面、原点、枢轴及关键尺寸，回读结果符合约定 | 读取元数据，测量包围盒和特征点 |
| 网格数据 | 顶点坐标有限，面索引有效，无零面积面、零长度边及非预期重复面 | 按网格元素报告缺陷位置。近零容差随资产尺度设定 |
| 连通性与相交 | 核查边界边、非流形连接、面朝向、独立壳体及自相交。意外缺陷按用途判定，允许项注明对象与依据 | 几何谓词、连通分量、空间相交查询 |
| 形体与表面 | 对齐参考和模型，测量关键尺寸及表面偏差。在约定视角、距离与照明下检查轮廓和可见曲面缺陷 | 脚本测量，多模态 AI 标记疑点，人工确认观感与意图 |
| UV、材质及贴图 | 核查必需 UV 集、允许的坐标范围和重叠、材质绑定、贴图路径及目标端外观 | 脚本检查数量、覆盖和依赖，人工复核接缝与外观 |

## 按交付用途增加检查

- 游戏、Web 与 AR 检查实际三角化后的面数、贴图及运行时预算，并按用例验证碰撞体、LOD 和光照 UV。glTF Validator 检查格式，Khronos Asset Auditor 检查适用的资产要求。
- 影视与动画在指定镜头和极端姿态检查轮廓、体积损失、穿模与变形。USD 交付核对场景尺度、朝上轴、外部引用及实际消费端表现。
- 3D 打印核查要求封闭的壳体、面朝向和意外自相交。最小壁厚、间隙与切片结果按材料和工艺验证。
- CAD／STEP 在目标端回读并对比体积、面积与质心等验证属性。关键尺寸、公差和装配要求按工程基准另行验证。

开放边界、重叠 UV、三角面与多边面可在特定用途下获准使用。按实际消费端和实例验证。发生不符合时报告对象、版本、规则、实测值、影响、证据与复测条件。格式校验结果和目标端表现都纳入验收证据。

## 来源

- Autodesk Maya 的网格清理与 CGAL 的退化面、相交和表面距离方法。 [Maya Cleanup](https://help.autodesk.com/cloudhelp/2023/ENU/Maya-Modeling/files/GUID-0E2A7B88-E5B4-4B2A-96D0-C1BCBF6D3C27.htm) · [CGAL 网格处理](https://doc.cgal.org/6.0/Polygon_mesh_processing/index.html) · [Polygon Mesh Processing 配套资料](https://www.pmp-book.org/)
- 格式、运行时检查及目标端约束。 [glTF 2.0](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html) · [glTF Validator](https://github.com/KhronosGroup/glTF-Validator) · [glTF Asset Auditor](https://github.com/KhronosGroup/gltf-asset-auditor) · [OpenUSD 场景度量](https://openusd.org/dev/user_guides/schemas/usdGeom/overview.html) · [Unreal Engine 静态网格管线](https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-static-mesh-pipeline-in-unreal-engine)
- 打印与 CAD 交换。 [3MF 核心规范](https://3mf.io/wp-content/uploads/sites/55/2025/02/3MF_Core_Specification_v1.3.0.pdf) · [CAx-IF 几何验证推荐实践](https://www.mbx-if.org/home/wp-content/uploads/2024/05/rec_prac_gvp_v45.pdf)
