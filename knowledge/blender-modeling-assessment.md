---
id: blender-modeling-assessment
name: Blender 建模分阶段评估
status: active
---

# Blender 建模分阶段评估

将建模过程拆成可复测的阶段。开工时明确参考、用途和验收基准，逐阶段保存模型版本、固定相机或测试姿态、检查证据以及复测结果。涉及跨工具交付时使用[三维资产通用检查](three-dimensional-asset-validation.md)的同一验收基准。

| 阶段 | 检查手段 | 通过依据 | 自动检查与人工复核 |
|---|---|---|---|
| 参考分析 | 标记部件、特征点、尺寸与比例，核对透视、姿态和遮挡 | 关键部件有参考或已确认设计决定，待确认区域已标注 | 脚本查输入完整性，AI 提取候选特征点，人工确认基准 |
| 白模搭建 | 固定正、侧、四分之三视角，叠加剪影并测量关键比例 | 主要轮廓和关键比例符合约定，标志性部件完整 | 脚本出图、计算轮廓交并比与比例误差，AI 辅助定位偏差 |
| 结构建模 | 测尺寸、间隙、接地、轴心和部件关系，在约定姿态测相交 | 部件齐全且约束达标，指定姿态无影响使用的非预期穿插 | 脚本测距和检测相交，人工确认装配意图 |
| 精细建模 | 使用灰模和高光 MatCap 或条纹反射检查倒角、夹痕、接缝和异常起伏 | 交付修改器设置下，目标视距的关键表面符合设计 | 脚本生成检查图与几何异常候选，AI 辅助定位，人工判定 |
| 拓扑与变形 | 检查源网格及交付网格，在测试姿态检查重点关节和表情 | 网格无已约定的阻断缺陷，面数达标，指定变形可用 | 脚本查网格、三角面与姿态相交，人工确认塌陷和体积变化 |
| UV 展开 | 棋盘格、拉伸叠加、重叠检查及纹素密度测量 | UV 集齐全，非预期重叠为零，允许区域、边距和密度符合贴图规格 | 脚本查覆盖、重叠、越界和密度，人工复核接缝 |
| 法线和贴图烘焙 | 核查高低模对应、射线范围、切线空间和边距，贴回低模并用斜侧光验证 | 重点区域无可见漏烘、串烘、异常接缝，目标端法线方向正确 | 脚本核对设置和文件，AI 标记可疑像素区域，人工确认 |
| 材质与渲染 | 对照灰模、中性照明和目标镜头，检查材质绑定、反射、颜色及透明 | 引用完整，规定场景下符合材质参考及镜头要求 | 脚本查引用并批量渲染，AI 比对外观，人工确认目标表现 |
| 导出和交付 | 导出后在目标工具回读，核对几何、贴图、变换和适用的绑定及动画 | 交付文件通过格式、回读和用途检查，证据能定位对应版本 | 脚本校验与回读，人工检查目标镜头或交互用例 |

## 判定与复测

统一记录通过、返修、待确认或不适用。缺少参考、视角无法匹配或项目阈值缺失时记录待确认。用已接受样件和已知缺陷样件校准容差，再用于自动判定。计算剪影交并比前固定相机、姿态和前景遮罩口径。固定相机之间分别记录结果，以便定位侧视等单个视角中的问题。

每条记录包含资产版本、阶段、对象或区域、测量条件、实测结果、验收依据、证据文件、判定与复测动作。阻断项独立判定。综合分适用于排序与对比。多模态 AI 输出疑点位置和证据，规则明确的测量由脚本提供，评审者确认设计意图与最终观感。

示例中，胸腔厚度测得肩宽的 0.34 倍，约定基准为 0.30 倍、容差为 0.02 倍。侧视轮廓叠图定位偏差后，将白模标记为返修，调整胸背体块，再用原相机复测正视和侧视。示例数值只适用于该例。

## 来源

会话「Blender 建模段评估方法」提供阶段划分和试测思路。下列书籍按已核对的目录、公开试读和配套材料取用主题，实际检查规则结合公开手册与项目基准制定。

- 形体、布线、细分和倒角。 [《Blender建模与渲染深度解析》](https://item.xhsd.com/items/110000104832499) · [Squeaky Clean Topology in Blender](https://www.packtpub.com/en-us/product/squeaky-clean-topology-in-blender-9781803244082) · [Blender Studio 重拓扑](https://studio.blender.org/training/realistic-human-research/retopology/)
- 几何与目标端交付。 [Polygon Mesh Processing](https://www.pmp-book.org/) · [Blender 网格分析](https://docs.blender.org/manual/en/5.1/modeling/meshes/mesh_analysis.html) · [Khronos 资产指南 2.0](https://github.com/KhronosGroup/3DC-Asset-Creation/blob/main/asset-creation-guidelines/RealtimeAssetCreationGuidelines.md)
- UV、烘焙和灯光。 [《3D游戏角色设计与研发制作流程》](https://cbjj.phei.com.cn/module/goods/wssd_content.jsp?bookid=70912) · [Digital Lighting and Rendering](https://www.peachpit.com/store/digital-lighting-and-rendering-9780133439168) · [Blender UV 拉伸](https://docs.blender.org/manual/en/latest/editors/uv/overlays.html) · [Cycles 烘焙](https://docs.blender.org/manual/en/5.0/render/cycles/baking.html)
