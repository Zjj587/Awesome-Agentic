# 三维感知、蒸馏与检测器

[返回项目目录](../README.md) · [机器人研究阅读笔记](robot-use-notes.md)

本页收录与视觉工具、联合表征以及三维评测直接相关的技术。表中标出可调用的感知工具、可学习的几何方法与用于比较的检测器。

## 空间理解、分割与三维框

有的工作输出像素或点的归属，有的输出三维框。阅读时注意其监督、输出与评价单位。

| 年份 | 工作与方法 | 发表 / 发布 | arXiv / 论文 | 代码 | 项目页 |
|---|---|---|---|---|---|
| 2026 | **Seg-RSI: Harness-Tool Co-Evolution for Reasoning Segmentation**<br>固定 VLM，依据交互轨迹修改执行 harness，以新 harness 产生的合格空间提示和真值掩码训练 SAM2 解码器，并按开发集结果选择版本。 | arXiv 预印本（12 月 3 日） | [2612.05647](https://arxiv.org/abs/2612.05647) | 未核实 | 未核实 |
| 2026 | **RefineAny3D: Depth Refinement as Semantic Alignment for Monocular 3D Detection**<br>对单目三维框渲染多个深度假设，用带标注扰动训练语义对齐判断。 | NeurIPS 2026（已接收） | [2608.09147](https://arxiv.org/abs/2608.09147) | [GitHub](https://github.com/AlanZhangCS/RefineAny3D) | [项目页](https://alanzhangcs.github.io/RefineAny3D-Page/) |
| 2026 | **Open-vocabulary 3D object detection with promptable segmentation**<br>用多视角 SAM 3 的支持、冲突或缺失证据重新给 LiDAR 候选打分。 | arXiv 预印本 | [2609.19358](https://arxiv.org/abs/2609.19358) | 按作者说明可索取 | 未核实 |
| 2026 | **AutoReg3D · On the Feasibility and Opportunity of Autoregressive 3D Object Detection**<br>将点云的三维目标集序列化，比较监督训练与基于框的奖励。 | [CVPR 2026 Findings](https://doi.org/10.1109/CVPRF71909.2026.00117) | [2603.07985](https://arxiv.org/abs/2603.07985) | [GitHub](https://github.com/tzmhuang/AutoReg3D) | [项目页](https://tzmhuang.github.io/autoreg3d/) |
| 2025 | **SAM 3: Segment Anything with Concepts**<br>用概念与视觉提示分割、跟踪同类实例。 | [ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/e0982cbc81401df3430ee1ff780dc7a2-Abstract-Conference.html) | [2511.16719](https://arxiv.org/abs/2511.16719) | [GitHub](https://github.com/facebookresearch/sam3) | [项目页](https://ai.meta.com/research/publications/sam-3-segment-anything-with-concepts/) |
| 2025 | **3D-LLaVA: Towards Generalist 3D LMMs with Omni Superpoint Transformer**<br>以超点为场景 token，支持三维问答、描述和指代分割。 | CVPR 2025 | [2501.01163](https://arxiv.org/abs/2501.01163) | [GitHub](https://github.com/djiajunustc/3D-LLaVA) | [仓库说明](https://github.com/djiajunustc/3D-LLaVA#readme) |
| 2025 | **SpatialLM: Training Large Language Models for Structured Indoor Modeling**<br>从点云生成室内场景布局及带语义的有向物体框。 | NeurIPS 2025 | [2506.07491](https://arxiv.org/abs/2506.07491) | [GitHub](https://github.com/manycore-research/SpatialLM) | [项目页](https://manycore-research.github.io/SpatialLM/) |
| 2024 | **Better Call SAL: Towards Learning to Segment Anything in Lidar**<br>将 SAM 实例掩码和 CLIP 表征转成点云监督，训练 LiDAR 分割模型。 | ECCV 2024 | [2403.13129](https://arxiv.org/abs/2403.13129) | [作者占位仓库（待发布）](https://github.com/nv-dvl/segment-anything-lidar) | [项目页](https://research.nvidia.com/labs/dvl/projects/sal/) |
| 2024 | **Find n’ Propagate · Find n' Propagate: Open-Vocabulary 3D Object Detection in Urban Environments**<br>在图像视锥中搜索三维候选，按重投影和点密度筛选。 | ECCV 2024 | [2403.13556](https://arxiv.org/abs/2403.13556) | [GitHub](https://github.com/djamahl99/findnpropagate) | [项目页](https://djamahl99.github.io/findnpropagatepage/) |
| 2024 | **LLaVA-3D: A Simple yet Effective Pathway to Empowering LMMs with 3D-awareness**<br>把三维位置加入多视角图像 patch，再聚合成语言模型可读的表示。 | ICCV 2025 | [2409.18125](https://arxiv.org/abs/2409.18125) | [GitHub](https://github.com/ZCMax/LLaVA-3D) | [项目页](https://zcmax.github.io/projects/LLaVA-3D/) |
| 2023 | **Segment Anything**<br>以点或框提示产生二维实例轮廓，提供后续几何关联的候选区域。 | ICCV 2023 | [2304.02643](https://arxiv.org/abs/2304.02643) | [GitHub](https://github.com/facebookresearch/segment-anything) | [项目页](https://segment-anything.com/) |
| 2023 | **SlimSAM: 0.1% Data Makes Segment Anything Slim**<br>压缩 SAM 图像编码器并保留提示分割接口。 | NeurIPS 2024 | [2312.05284](https://arxiv.org/abs/2312.05284) | [GitHub](https://github.com/czg1225/SlimSAM) | [仓库说明](https://github.com/czg1225/SlimSAM#readme) |
| 2023 | **PointLLM: Empowering Large Language Models to Understand Point Clouds**<br>连接点云编码器与语言模型，主要评测彩色物体点云理解。 | [ECCV 2024](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/3601_ECCV_2024_paper.php) | [2308.16911](https://arxiv.org/abs/2308.16911) | [GitHub](https://github.com/Sage-PhysicalAI/PointLLM) | [仓库说明](https://github.com/Sage-PhysicalAI/PointLLM#readme) |
| 2023 | **Point-Bind / Point-LLM · Point-Bind & Point-LLM: Aligning Point Cloud with Multi-modality for 3D Understanding, Generation, and Instruction Following**<br>将点云与图像和语言表征对齐，扩展模型的三维输入。 | arXiv 预印本 | [2309.00615](https://arxiv.org/abs/2309.00615) | [GitHub](https://github.com/ZiyuGuo99/Point-Bind_Point-LLM) | [仓库说明](https://github.com/ZiyuGuo99/Point-Bind_Point-LLM#readme) |
| 2022 | **OpenScene: 3D Scene Understanding with Open Vocabularies**<br>将二维开放词汇特征映射进三维点云，并训练三维语义表征。 | CVPR 2023 | [2211.15654](https://arxiv.org/abs/2211.15654) | [GitHub](https://github.com/pengsongyou/openscene) | [项目页](https://pengsongyou.github.io/openscene) |
| 2020 | **RAR-Net · Reinforced Axial Refinement Network for Monocular 3D Object Detection**<br>以强化学习的平移与缩放动作逐步修正单目三维框。 | [ECCV 2020](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/2822_ECCV_2020_paper.php) | [2008.13748](https://arxiv.org/abs/2008.13748) | 未核实 | 未核实 |
| 2017 | **Frustum PointNets · Frustum PointNets for 3D Object Detection from RGB-D Data**<br>以二维候选形成视锥，分离其中前景点，再估计三维框。 | [CVPR 2018](https://doi.org/10.1109/CVPR.2018.00102) | [1711.08488](https://arxiv.org/abs/1711.08488) | [GitHub](https://github.com/charlesq34/frustum-pointnets) | [项目页](https://stanford.edu/~rqi/frustum-pointnets/) |

## 候选融合、蒸馏与计算分配

这些工作研究如何联合多个几何或语义来源、向轻量学生传递信息，以及选择推理分支。

| 年份 | 工作与方法 | 发表 / 发布 | arXiv / 论文 | 代码 | 项目页 |
|---|---|---|---|---|---|
| 2025 | **ICD-Fusion · Efficient Multimodal 3D Object Detector via Instance-Level Contrastive Distillation**<br>对齐 LiDAR 与图像的实例表示，蒸馏跨模态检测知识。 | [IROS 2025](https://doi.org/10.1109/IROS60139.2025.11246316) | [2503.12914](https://arxiv.org/abs/2503.12914) | [GitHub](https://github.com/nubot-nudt/ICD-Fusion) | [仓库说明](https://github.com/nubot-nudt/ICD-Fusion#readme) |
| 2025 | **Agile3D: Adaptive Contention- and Content-Aware 3D Object Detection for Embedded GPUs**<br>根据场景内容和 GPU 竞争选择检测分支，联合评估精度与时延。 | ACM MobiSys 2025 | [出版原文](https://doi.org/10.1145/3711875.3729147)<br>arXiv 未核实 | [GitHub](https://github.com/ChulanZhang/Agile3D) | [作者归档](https://zenodo.org/records/15073472) |
| 2024 | **MonoTAKD: Teaching Assistant Knowledge Distillation for Monocular 3D Object Detection**<br>用摄像头助教缓解模态差距，再传递剩余的特征知识。 | [CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/html/Liu_MonoTAKD_Teaching_Assistant_Knowledge_Distillation_for_Monocular_3D_Object_Detection_CVPR_2025_paper.html) | [2404.04910](https://arxiv.org/abs/2404.04910) | [GitHub](https://github.com/hoiliu-0801/MonoTAKD) | [仓库说明](https://github.com/hoiliu-0801/MonoTAKD#readme) |
| 2023 | **MS3D: Leveraging Multiple Detectors for Unsupervised Domain Adaptation in 3D Object Detection**<br>融合多个源域检测器并利用轨迹细化目标域伪标注。 | [IEEE ITSC 2023](https://doi.org/10.1109/ITSC57777.2023.10421941) | [2304.02431](https://arxiv.org/abs/2304.02431) | [GitHub](https://github.com/darrenjkt/MS3D/tree/ms3d) | [仓库说明](https://github.com/darrenjkt/MS3D/tree/ms3d) |
| 2023 | **UniDistill: A Universal Cross-Modality Knowledge Distillation Framework for 3D Object Detection in Bird's-Eye View**<br>在 BEV 上传递跨模态前景知识，可使用不同输入模态的教师与学生。 | [CVPR 2023](https://openaccess.thecvf.com/content/CVPR2023/html/Zhou_UniDistill_A_Universal_Cross-Modality_Knowledge_Distillation_Framework_for_3D_Object_CVPR_2023_paper.html) | [2303.15083](https://arxiv.org/abs/2303.15083) | [GitHub](https://github.com/megvii-research/CVPR2023-UniDistill) | [仓库说明](https://github.com/megvii-research/CVPR2023-UniDistill#readme) |
| 2023 | **FocalDistiller / FD3D · Distilling Focal Knowledge From Imperfect Expert for 3D Object Detection**<br>从不完美的三维检测教师选择有价值的实例与位置进行蒸馏。 | CVPR 2023 | [出版原文](https://openaccess.thecvf.com/content/CVPR2023/papers/Zeng_Distilling_Focal_Knowledge_From_Imperfect_Expert_for_3D_Object_Detection_CVPR_2023_paper.pdf)<br>arXiv 未核实 | [GitHub](https://github.com/OpenDriveLab/Birds-eye-view-Perception/tree/master/nuScenes_playground/FocalDistiller) | [仓库说明](https://github.com/OpenDriveLab/Birds-eye-view-Perception/tree/master/nuScenes_playground/FocalDistiller) |
| 2021 | **Offboard 3D Detection · Offboard 3D Object Detection from Point Cloud Sequences**<br>对完整点云序列中已跟踪的物体做离线精修，可利用后续帧。 | [CVPR 2021](https://openaccess.thecvf.com/content/CVPR2021/html/Qi_Offboard_3D_Object_Detection_From_Point_Cloud_Sequences_CVPR_2021_paper.html) | [2103.05073](https://arxiv.org/abs/2103.05073) | 未核实 | 未核实 |
| 2020 | **CLOCs: Camera-LiDAR Object Candidates Fusion for 3D Object Detection**<br>在摄像头与 LiDAR 稀疏候选之间学习关联和融合。 | [IROS 2020](https://doi.org/10.1109/IROS45743.2020.9341791) | [2009.00784](https://arxiv.org/abs/2009.00784) | [GitHub](https://github.com/pangsu0613/CLOCs) | [仓库说明](https://github.com/pangsu0613/CLOCs#readme) |

## 作为专家或基线的三维检测器

收录前序对比中使用的十个基线与研究过的 IS-Fusion。MambaFusion 对应 ICCV 2025 的 Height-Fidelity 实现。

| 年份 | 工作与方法 | 发表 / 发布 | arXiv / 论文 | 代码 | 项目页 |
|---|---|---|---|---|---|
| 2025 | **MambaFusion（Height-Fidelity） · MambaFusion: Height-Fidelity Dense Global Fusion for Multi-modal 3D Object Detection**<br>保留高度信息的点云编码与图像稠密全局融合。 | [ICCV 2025](https://doi.org/10.1109/ICCV51701.2025.02475) | [2507.04369](https://arxiv.org/abs/2507.04369) | [GitHub](https://github.com/AutoLab-SAI-SJTU/MambaFusion) | [仓库说明](https://github.com/AutoLab-SAI-SJTU/MambaFusion#readme) |
| 2025 | **FSHNet: Fully Sparse Hybrid Network for 3D Object Detection**<br>在全稀疏框架中结合局部与大范围空间建模。 | [CVPR 2025](https://doi.org/10.1109/CVPR52734.2025.00832) | [2506.03714](https://arxiv.org/abs/2506.03714) | [GitHub](https://github.com/Say2L/FSHNet) | [仓库说明](https://github.com/Say2L/FSHNet#readme) |
| 2024 | **IS-Fusion: Instance-Scene Collaborative Fusion for Multimodal 3D Object Detection**<br>分层场景融合与实例引导融合联合建模。 | CVPR 2024 | [2403.15241](https://arxiv.org/abs/2403.15241) | [GitHub](https://github.com/yinjunbo/IS-Fusion) | [仓库说明](https://github.com/yinjunbo/IS-Fusion#readme) |
| 2024 | **LION: Linear Group RNN for 3D Object Detection in Point Clouds**<br>在局部分组内以线性递归序列模块处理大规模点云。 | NeurIPS 2024 | [2407.18232](https://arxiv.org/abs/2407.18232) | [GitHub](https://github.com/happinesslz/LION) | [项目页](https://happinesslz.github.io/projects/LION/) |
| 2023 | **VoxelNeXt: Fully Sparse VoxelNet for 3D Object Detection and Tracking**<br>在稀疏体素上直接完成检测和跟踪。 | [CVPR 2023](https://doi.org/10.1109/CVPR52729.2023.02076) | [2303.11301](https://arxiv.org/abs/2303.11301) | [GitHub](https://github.com/dvlab-research/VoxelNeXt) | [仓库说明](https://github.com/dvlab-research/VoxelNeXt#readme) |
| 2023 | **DSVT: Dynamic Sparse Voxel Transformer with Rotated Sets**<br>用旋转集合与动态分组在稀疏体素上计算自注意力。 | CVPR 2023 | [2301.06051](https://arxiv.org/abs/2301.06051) | [GitHub](https://github.com/Haiyang-W/DSVT) | [仓库说明](https://github.com/Haiyang-W/DSVT#readme) |
| 2023 | **UniTR: A Unified and Efficient Multi-Modal Transformer for Bird's-Eye-View Representation**<br>使用统一的 Transformer 处理摄像头与 LiDAR 的 BEV 表示。 | ICCV 2023 | [2308.07732](https://arxiv.org/abs/2308.07732) | [GitHub](https://github.com/Haiyang-W/UniTR) | [仓库说明](https://github.com/Haiyang-W/UniTR#readme) |
| 2022 | **Focals Conv · Focal Sparse Convolutional Networks for 3D Object Detection**<br>依照前景重要性选择稀疏卷积的扩展位置，可结合图像信息。 | CVPR 2022 | [2204.12463](https://arxiv.org/abs/2204.12463) | [GitHub](https://github.com/JIA-Lab-research/FocalsConv) | [仓库说明](https://github.com/JIA-Lab-research/FocalsConv#readme) |
| 2020 | **Voxel R-CNN: Towards High Performance Voxel-based 3D Object Detection**<br>直接在体素特征上池化三维候选区域。 | [AAAI 2021](https://doi.org/10.1609/aaai.v35i2.16207) | [2012.15712](https://arxiv.org/abs/2012.15712) | [GitHub](https://github.com/djiajunustc/Voxel-R-CNN) | [仓库说明](https://github.com/djiajunustc/Voxel-R-CNN#readme) |
| 2019 | **PV-RCNN: Point-Voxel Feature Set Abstraction for 3D Object Detection**<br>将体素特征与关键点抽象结合，用于三维候选精修。 | CVPR 2020 | [1912.13192](https://arxiv.org/abs/1912.13192) | [GitHub](https://github.com/open-mmlab/OpenPCDet) | [仓库说明](https://github.com/open-mmlab/OpenPCDet#readme) |
| 2018 | **PointRCNN: 3D Object Proposal Generation and Detection from Point Cloud**<br>从点云前景生成候选，再对候选三维框精修。 | CVPR 2019 | [1812.04244](https://arxiv.org/abs/1812.04244) | [GitHub](https://github.com/sshaoshuai/PointRCNN) | [仓库说明](https://github.com/sshaoshuai/PointRCNN#readme) |
