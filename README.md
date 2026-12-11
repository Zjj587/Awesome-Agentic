# Awesome-Agentic

阅读能够观察环境、调用工具、检验执行结果的机器人和视觉 agent 工作。目录保留论文原题，中文注释说明每项工作实际操作或评测了什么。

[机器人研究的对照阅读](docs/robot-use-notes.md) · [Robota-RSI 与近期 Harness 演化](docs/robot-use-notes.md#robota-rsi-与近期-harness-演化) · [基础策略与三维检测纠偏](docs/robot-use-notes.md#从基础策略到检测纠偏) · [三维感知、蒸馏与检测器索引](docs/perception.md)

年份取首次可核验的预印本或项目公开年份，会议与期刊列使用发表年份。arXiv 预印本、作者技术报告、Findings 和软件工程按各自记录标注。代码列会说明作者占位仓库和依申请提供的实现。“仓库说明”链接到项目维护者的使用文档，“未核实”表示截至最近一次核查尚未找到相应的公开入口。最新增补核查日期为 2026-12-10。

## 按工程职责找论文

[COH · 观测](#coh) · [ASC · 技能](#asc) · [VCH · 校验](#vch) · [RA · 运行时分配](#ra)

从你想改进的环节开始读。同一项工作可以有多个入口，例如 ASPIRE 的执行者写下修复步骤，验证者另行复现，再决定是否收录。

### COH

**Context & Observation Harness · 感知与上下文压缩**。模型作决定前能看到哪些证据，这些证据来自哪里？

- 从 ROS 2 读取传感器观测，由编码 agent 编写程序测量物体位置。[OpenRUA](https://openrua.sh/)
- 将带语义的三维点存入空间记忆，回到旧位置时用当前观测复查目标。[LingBot-Navi](https://technology.robbyant.com/lingbot-navi)
- 用视觉语言模型给出空间提示，由分割工具返回候选掩码和质量分，供后续判断与细化。[Seg-RSI](https://arxiv.org/abs/2612.05647)

### ASC

**Action & Skill Consolidation · 动作与工具固化**。哪些动作值得封成技能，下次执行时能直接复用？

- 把搬运、结果检查和有限重试封进 `carry`。需要看腕部图像判断物体朝向时，`stand_up` 会把决定交回模型。[Robota-RSI 图 4–5](https://arxiv.org/html/2612.13193v1#S2) · [原生工具表](https://robota-ai.github.io/robota-rsi/tools.html)
- 将感知与控制写成能按观测分支的程序，再对读如何把成功程序存入技能库，供新任务检索和组合。[Code as Policies](https://code-as-policies.github.io/) · [Voyager](https://voyager.minedojo.org/)
- 从一次执行失败中提取修复步骤，记录它适用的条件，供后续执行者调用。[ASPIRE](https://research.nvidia.com/labs/gear/aspire/)

### VCH

**Verifier & Critic Harness · 校验与失败归因**。哪一步出了错，什么独立证据能说明修复有效？

- 让独立验证者只按技能提案重做修复，通过之后才将其收录。[ASPIRE 验证协议](https://arxiv.org/html/2607.00272)
- 在真机执行后判定任务成败，把结果和日志交给开发 agent 修改下一版策略。[ENPIRE](https://research.nvidia.com/labs/gear/enpire/)
- 生成仿真任务后复位并重放参考程序，同时独立检查评分器本身能否可靠区分成功与失败。[RoboUniverse-10K](https://lab.einsia.ai/robo-universe/)

### RA

**Runtime Allocation · 动静切换与算力分配**。什么时候沿用已有程序，什么时候把下一步交给模型或另一个执行器？

- 全程运行既有代码、故障时唤起模型、每个子目标都调用模型，三种方式在同一基准上比较。[X-Harness](https://google-research.github.io/x-as-policies/)
- 在同一个操作阶段内切换视觉语言动作策略和代码执行器，交接时保留该阶段的上下文。[STAGE](https://arxiv.org/abs/2611.35981)
- 根据训练时收集的偏好为查询选择模型，比较不同预算下的回答质量与调用成本。[RouteLLM](https://arxiv.org/abs/2406.18665)

## 近期机器人研究

从操作策略和数据整理到空间记忆、执行接口和跨形态评测。

| 年份 | 工作与方法 | 发表 / 发布 | arXiv / 论文 | 代码 | 项目页 |
|---|---|---|---|---|---|
| 2026 | **Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning**<br>27B 策略先用可验证的任务进度做强化学习，4B 学生学习成功轨迹后再做 RL。 | 技术报告 · arXiv | [2612.02557](https://arxiv.org/abs/2612.02557) | [GitHub](https://github.com/molinx-ai/Neso) | [项目页](https://molinx.com/research/neso/) |
| 2026 | **X-Harness · Toward Agentic Robotics: A Large-Scale Study of Harness Design for Robot-Use Agents**<br>用同一套基准比较离线代码、失败触发的模型调用、全程在线调度。 | arXiv 预印本 | [2611.34778](https://arxiv.org/abs/2611.34778) | [GitHub](https://github.com/google-research/x-as-policies) | [项目页](https://google-research.github.io/x-as-policies/) |
| 2026 | **Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates**<br>编码 agent 根据学生的开发集失误修订示范生成程序、训练数据和训练配方。 | arXiv 预印本 | [2612.06252](https://arxiv.org/abs/2612.06252) | [GitHub](https://github.com/XinyueZhuXY/agentic-data-curation) | [项目页](https://xinyuezhu.com/agentic-data-curation/) |
| 2026 | **RoboUniverse-10K: Toward the Scaling Era of Agentic Robotics via Real-to-Sim Environments**<br>从视频重建可复位仿真任务，独立检查参考执行和评分器，分开训练环境与验证任务。 | arXiv 预印本 | [2611.31002](https://arxiv.org/abs/2611.31002) | [GitHub](https://github.com/Einsia/RoboUniverse-10K) | [项目页](https://lab.einsia.ai/robo-universe/) |
| 2026 | **OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies**<br>编码 agent 从 ROS 2 读取原始观测并编写度量程序，文件工作区保存中间结果。 | arXiv 预印本 | [2610.02459](https://arxiv.org/abs/2610.02459) | [GitHub](https://github.com/terminalworld/OpenRUA) | [项目页](https://openrua.sh/) |
| 2026 | **Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation**<br>技能把视觉、力与触觉观测转为对接触阶段的判断，底层柔顺控制调节动作。 | arXiv 预印本 | [2611.29377](https://arxiv.org/abs/2611.29377) | [GitHub](https://github.com/NTUMARS/Contact-Harness) | [项目页](https://ntumars.github.io/ContactHarness/) |
| 2026 | **RoboWild: Can Frontier Models Generalize to Robot Use in the Wild?**<br>分开发布 Isaac Lab 环境和 agent harness，支持在相同场景中更换具身形态、接口与传感器。 | 作者技术报告 | [作者报告](https://huggingface.co/datasets/xlangai/RoboWild/blob/main/RoboWild.pdf)<br>arXiv 未核实 | [环境](https://github.com/xlang-ai/RoboWild) · [Harness](https://github.com/xlang-ai/RoboWild-Harness) | [项目页](https://robowild.xlang.ai/) |
| 2026 | **EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments**<br>跨形态评测包含传感器、执行器及配置信息异常，单独报告应对扰动的结果。 | arXiv 预印本 | [2612.04362](https://arxiv.org/abs/2612.04362) | [GitHub](https://github.com/MirroS-Lab/EmbodiVerse) | [项目页](https://embodiverse.github.io/) |
| 2026 | **LingBot-Navi · Scene-aware Navigation with Spatial Memory**<br>用带语义特征的三维点保存历史观测，重复访问时检索、定位，再复查可能已移动的目标。 | arXiv 预印本 | [2611.35914](https://arxiv.org/abs/2611.35914) | [GitHub](https://github.com/Robbyant/lingbot-navi) | [项目页](https://technology.robbyant.com/lingbot-navi) |
| 2026 | **Envisioning Agentic Robotics: A New Era of Robotic Systems**<br>综述把目标推理、工具技能与实体控制分层，讨论独立验证和反应时间。 | 路线图 · arXiv | [2611.18359](https://arxiv.org/abs/2611.18359) | 不适用（路线图） | [项目页](https://grid-robotics-official.github.io/agentic-robotics-roadmap/) |
| 2026 | **RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation**<br>在真实户型中约束可通行性，以状态回滚和确定性回放校验长时程轨迹。 | arXiv 预印本 | [2611.37700](https://arxiv.org/abs/2611.37700) | [GitHub](https://github.com/Roboparty/RoboHome) | [项目页](https://roboparty.github.io/RoboHome/) |

## 机器人策略、技能与执行反馈

这些工作提供工具轨迹、技能验证、空间规划和小模型后训练的比较。

| 年份 | 工作与方法 | 发表 / 发布 | arXiv / 论文 | 代码 | 项目页 |
|---|---|---|---|---|---|
| 2026 | **Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents**<br>冻结控制模型，跨任务学习通用策略和工具，将多步骤操作固化为原生技能，再用继承的工具适配目标任务。 | 技术报告 · arXiv（12 月 8 日） | [2612.13193](https://arxiv.org/abs/2612.13193) | [GitHub（作者预告两周后发布实现）](https://github.com/robota-ai/robota) | [项目页](https://robota-ai.github.io/robota-rsi/) · [原生工具表](https://robota-ai.github.io/robota-rsi/tools.html) |
| 2026 | **STAGE · Stage by Stage: Coordinating Vision-Language-Action Policy and Code-as-Policy for Long-Horizon Manipulation**<br>以独立阶段定义目标和完成条件，在同一阶段内切换 VLA 与代码执行器并保留策略上下文。 | arXiv 预印本（11 月 26 日） | [2611.35981](https://arxiv.org/abs/2611.35981) | [GitHub（评测代码与配置）](https://github.com/illimit3/stage-robotics) | [项目页](https://illimit3.github.io/stage-robotics/) |
| 2026 | **Kinex: One Self-Improving Agent for Every Robot**<br>将设备、执行程序和技能分层，分别把交互经验沉淀为独立策略程序或供不同模型调用的技能库。 | 技术报告 · arXiv（12 月 8 日） | [2612.12448](https://arxiv.org/abs/2612.12448) | [GitHub](https://github.com/stacx-lab/kinex) | [项目页](https://kinex-agent.org/) |
| 2026 | **R²SI: Recursive Robot Self-Improvement for Generalizable Embodied Agents**<br>保持推理与策略模型权重固定，跨任务修订共享提示、Python 工具和执行设置，并测量未入选型任务上的迁移。 | arXiv 预印本（12 月 7 日） | [2612.11024](https://arxiv.org/abs/2612.11024) | 未核实对应本版实现 | [较早的系统预览](https://r2si.worldscape.io/) |
| 2026 | **Social Harness: Continual Self-Improvement for Robot Social Intelligence**<br>记录真实人机交互，用相同历史感知输入回放原版与修改后的 harness，再评估交互行为。 | arXiv 预印本（12 月 5 日） | [2612.08766](https://arxiv.org/abs/2612.08766) | 未核实 | 未核实 |
| 2026 | **LoopEngine: Recursive Self-Improvement of Generalist Robot Policies from Deployment Rollouts**<br>利用成功轨迹监督策略，并从同组及上一轮结果构造相对学习信号，再部署策略收集下一轮经验。 | arXiv 预印本（12 月 3 日） | [2612.06147](https://arxiv.org/abs/2612.06147) | [GitHub](https://github.com/BofangJia/LoopEngine) | [项目页](https://bofangjia.github.io/LoopEngine/) |
| 2026 | **Grounded Recursive Self-Improvement of Robot Agents**<br>以测量证据修订冻结模型的操作规则，在留出任务上配对检验，同时检验改进程序自身的变化与安全约束。 | arXiv 预印本（11 月 29 日，12 月 2 日 v2 更名） | [2611.39595](https://arxiv.org/abs/2611.39595v2) | [作者所列仓库（本次无法访问核验）](https://github.com/Fibonaccirabbit/GroundedRSI) | 未核实 |
| 2026 | **RoboEvo²: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution**<br>用策略失败指导代码技能搜索，将经核验的修复轨迹和同初态偏好对用于策略学习，再以新策略的失败指导下一轮。 | arXiv 预印本（11 月 25 日） | [2611.34675](https://arxiv.org/abs/2611.34675) | [GitHub（部分配套运行资源待发布）](https://github.com/kaiknower/RoboEvo2) | [作者项目地址](https://kaiknower.github.io/RoboEvo2/) |
| 2026 | **Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation**<br>Actor 执行任务，Reflector 根据观测和结果定位失败，把修订后的操作经验保存在跨任务记忆中。 | arXiv 预印本（11 月 20 日） | [2611.27689](https://arxiv.org/abs/2611.27689) | 未核实 | [项目页](https://embodied-harness.github.io/) |
| 2026 | **Cléo: From Robot-Use To Robot-Dev Agents**<br>Agent 在开发阶段搭建仿真、生成数据，并根据执行结果反复训练策略。部署到真机后由学到的策略实时控制。 | arXiv 预印本 | [2612.07934](https://arxiv.org/abs/2612.07934) | 未核实公开实现 | [作者项目页](https://cleo.blog/) |
| 2026 | **ENPIRE: Agentic Robot Policy Self-Improvement in the Real World**<br>真机环境负责复位和判定成败，编码 agent 根据执行记录修改策略或训练方法，再部署验证。 | [CoRL 2026](https://openreview.net/forum?id=0cK9Wf9Eeq) | [2606.19980](https://arxiv.org/abs/2606.19980) | [GitHub](https://github.com/NVlabs/ENPIRE) | [项目页](https://research.nvidia.com/labs/gear/enpire/) |
| 2026 | **Agentic RSR: Real-to-Sim-to-Real through Scene Reconstruction and Execution-Grounded Robot Policies**<br>从工作区视频恢复场景尺度，在 MuJoCo 中检验任务所需的交互，再用执行反馈把依赖物体真值位姿的策略改为使用视觉观测。 | arXiv 预印本 | [2610.10479](https://arxiv.org/abs/2610.10479) | [GitHub（部分复现材料待发布）](https://github.com/HY-LiYihan/agentic_rsr) | [项目页](https://agentic-rsr.github.io/) |
| 2026 | **Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation**<br>用执行反馈修正仿真场景和策略，把验证过的步骤存为技能。拧螺母时，闭环策略按观测修正脚本给出的旋转动作。 | arXiv 预印本 | [2611.31098](https://arxiv.org/abs/2611.31098) | [GitHub（框架与示例，任务专用策略代码需自备）](https://github.com/real2worlds2real/real2worlds2real#scope-and-limits) | [项目页](https://real2worlds2real.github.io/) |
| 2026 | **RoboProbe / RoboDojo 评测 · An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond**<br>冻结 Astra 在多视角观测下控制机器人，并对同布局的示范条件做配对比较。 | arXiv 预印本 | [2609.24170](https://arxiv.org/abs/2609.24170) | [GitHub](https://github.com/RoboProbe/RoboProbe) | [项目页](https://roboprobe.org/blog/gpt-6-astra-eval/) |
| 2026 | **RoboDojo: A Unified Sim-and-Real Benchmark for Comprehensive Evaluation of Generalist Robot Manipulation Policies**<br>提供统一的操作任务、机器人设置与评分协议，支撑跨模型和仿真到真机的比较。 | arXiv 预印本 | [2607.04434](https://arxiv.org/abs/2607.04434) | [GitHub](https://github.com/RoboDojo-Benchmark/RoboDojo) | [项目页](https://robodojo-benchmark.com/) |
| 2026 | **Fast-RUA: Post-Training a Real-Time Robot-Use Agent**<br>持续工具环境中，成功短轨迹的监督微调接续终局奖励 GRPO。 | arXiv 预印本 | [2612.06021](https://arxiv.org/abs/2612.06021) | [GitHub](https://github.com/roboterax/Fast-RUA) | [项目页](https://roboterax.github.io/Fast-RUA/) |
| 2026 | **PEAR · Training Reasoning Models in Simulation to Natively Use Real Robots**<br>用仿真奖励训练开放模型直接预测末端目标，并评估跨任务、跨机器人迁移。 | arXiv 预印本 | [2611.18562](https://arxiv.org/abs/2611.18562) | [GitHub](https://github.com/mit-han-lab/pear) | [项目页](https://mit-han-lab.github.io/pear-blog/) |
| 2026 | **PEAR-eLite**<br>上游 PEAR 的轻量实验工程，提供 SFT、逐 token 蒸馏和成功轨迹训练配方。 | 开源工程 | 未核实独立论文 | [GitHub](https://github.com/Robotic-Agent/PEAR-eLite) | [仓库说明](https://github.com/Robotic-Agent/PEAR-eLite#readme) |
| 2026 | **ASPIRE: Agentic /Skills Discovery for Robotics**<br>从感知、规划和抓取的逐步执行记录定位故障。独立验证者复现程序修复后，系统将适用条件和修复步骤存为技能。 | CoRL 2026 Workshops · [Agentic Robotics](https://agentic-robotics-workshop.github.io/papers) · [CSIR](https://openreview.net/forum?id=l31QSeIQhu) | [2607.00272](https://arxiv.org/abs/2607.00272) | [GitHub](https://github.com/NVlabs/ASPIRE) | [项目页](https://research.nvidia.com/labs/gear/aspire/) |
| 2026 | **RobotUse: Allocating Computation, Context, and Decisions**<br>把视觉动作选择、子 agent 的上下文及可持久保存的执行经验分开比较。 | arXiv 预印本 | [2610.04929](https://arxiv.org/abs/2610.04929) | [GitHub](https://github.com/robotuse-team/RobotUse) | [项目页](https://robotuse-team.github.io/) |
| 2023 | **Voyager: An Open-Ended Embodied Agent with Large Language Models**<br>在 Minecraft 中保存可执行技能，利用环境反馈与执行错误修订程序。 | [TMLR 2024](https://openreview.net/forum?id=P8E4Br72j3) | [2305.16291](https://arxiv.org/abs/2305.16291) | [GitHub](https://github.com/MineDojo/Voyager) | [项目页](https://voyager.minedojo.org/) |
| 2023 | **VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models**<br>将语言目标和视觉观测转为三维值图，供运动规划器求解。 | [CoRL 2023](https://proceedings.mlr.press/v229/huang23b.html) | [2307.05973](https://arxiv.org/abs/2307.05973) | [GitHub](https://github.com/huangwl18/VoxPoser) | [项目页](https://voxposer.github.io/) |
| 2022 | **Code as Policies: Language Model Programs for Embodied Control**<br>语言模型编写能读取感知输出、计算几何量、调用控制接口的程序，支持按观测分支和循环。 | [ICRA 2023](https://doi.org/10.1109/ICRA48891.2023.10160591) | [2209.07753](https://arxiv.org/abs/2209.07753) | [GitHub](https://github.com/google-research/google-research/tree/master/code_as_policies) | [项目页](https://code-as-policies.github.io/) |
| 2022 | **SayCan · Do As I Can, Not As I Say: Grounding Language in Robotic Affordances**<br>将语言模型的技能偏好与机器人实际可执行技能的价值估计结合。 | [CoRL 2022（论文集 2023）](https://proceedings.mlr.press/v205/ichter23a.html) | [2204.01691](https://arxiv.org/abs/2204.01691) | [GitHub](https://github.com/google-research/google-research/tree/master/saycan) | [项目页](https://say-can.github.io/) |

## 视觉工具与指代定位

可通过工具、新的观测或输出奖励检验感知推理。任务覆盖二维定位和三维指代。

视觉工具与 harness 联合改进的实例 Seg-RSI 见[空间理解与分割索引](docs/perception.md#空间理解分割与三维框)。

| 年份 | 工作与方法 | 发表 / 发布 | arXiv / 论文 | 代码 | 项目页 |
|---|---|---|---|---|---|
| 2026 | **OpenVLHarness: Real World Visual Agentic Tool-Use with Multimodal Memory**<br>用任务工具、可读观测和多模态记忆支持冻结视觉语言模型。 | arXiv 预印本 | [2610.26860](https://arxiv.org/abs/2610.26860) | [GitHub](https://github.com/uclanlp/OpenVLHarness) | [项目页](https://openvlharness.github.io/) |
| 2026 | **DetAS / DetAS-X · Detect in Any Scene: An Agentic Framework for Object Detection with Experience-Aware Reasoning**<br>依据图像质量和经验选择复原与检测专家，评估二维检测。 | arXiv 预印本 | [2605.31174](https://arxiv.org/abs/2605.31174) | 未核实公开实现 | [项目页](https://keio-csg.github.io/en/projects/detas/) |
| 2026 | **AgentGrounder: Zero-Shot 3D Visual Pointcloud Grounding using Multimodal Language Models**<br>在三维候选表、几何关系和按需渲染之间切换，解决语言指代定位。 | arXiv 预印本 | [2605.25901](https://arxiv.org/abs/2605.25901) | [GitHub](https://github.com/be2rlab/AgentGrounder) | [项目页](https://be2rlab.github.io/AgentGrounder/) |
| 2025 | **GroundingAgent · Connecting the Dots: Training-Free Visual Grounding via Agentic Reasoning**<br>分步产生并核对图像候选，输出指代表达对应的区域。 | [AAAI 2026](https://ojs.aaai.org/index.php/AAAI/article/view/37709) | [2511.19516](https://arxiv.org/abs/2511.19516) | [GitHub](https://github.com/loiqy/GroundingAgent) | [仓库说明](https://github.com/loiqy/GroundingAgent#readme) |
| 2025 | **Rex-Omni · Detect Anything via Next Point Prediction**<br>把多种视觉定位任务统一为坐标序列预测，结合 SFT 与任务奖励。 | [CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_Detect_Anything_via_Next_Point_Prediction_CVPR_2026_paper.html) | [2510.12798](https://arxiv.org/abs/2510.12798) | [GitHub](https://github.com/IDEA-Research/Rex-Omni) | [项目页](https://rex-omni.github.io/) |
| 2025 | **Perception-R1（PR1） · Perception-R1: Pioneering Perception Policy with Reinforcement Learning**<br>用感知任务的匹配奖励训练策略，区分空间定位和文本输出。 | [NeurIPS 2025](https://proceedings.neurips.cc/paper_files/paper/2025/hash/880ee6e23b6ee548ebcccafe0ef0f513-Abstract-Conference.html) | [2504.07954](https://arxiv.org/abs/2504.07954) | [GitHub](https://github.com/linkangheng/PR1) | [仓库说明](https://github.com/linkangheng/PR1#readme) |
| 2025 | **VisionReasoner: Unified Reasoning-Integrated Visual Perception via Reinforcement Learning**<br>在统一模型上对检测、计数和分割使用可验证的输出奖励。 | [ICLR 2026](https://openreview.net/forum?id=QoDOwjsbAq) | [2505.12081](https://arxiv.org/abs/2505.12081) | [GitHub](https://github.com/JIA-Lab-research/VisionReasoner) | [仓库说明](https://github.com/JIA-Lab-research/VisionReasoner#readme) |
| 2025 | **VTool-R1: VLMs Learn to Think with Images via Reinforcement Learning on Multimodal Tool Use**<br>对图像工具调用和调用后观察进行强化学习。 | ICLR 2026 | [2505.19255](https://arxiv.org/abs/2505.19255) | [GitHub](https://github.com/VTOOL-R1/vtool-r1) | [项目页](https://vtool-r1.github.io/) |
| 2025 | **SpaceTools / Toolshed · SpaceTools: Tool-Augmented Spatial Reasoning via Double Interactive RL**<br>视觉工具生成空间证据，工具宿主提供分布式推理与面向训练的接口。 | CVPR 2026 | [2512.04069](https://arxiv.org/abs/2512.04069) | [Toolshed](https://github.com/NVlabs/SpaceTools-Toolshed) · [论文代码](https://github.com/spacetools/SpaceTools) | [项目页](https://spacetools.github.io/) |

## 策略学习、记忆与专家调用

涵盖推理、网页操作、视觉工具和专家转交，各工作的指标对应其原任务。

| 年份 | 工作与方法 | 发表 / 发布 | arXiv / 论文 | 代码 | 项目页 |
|---|---|---|---|---|---|
| 2026 | **Tool-to-Self: Internalizing Visual Tool Capabilities via Scaffolded Reinforcement Learning**<br>在训练中逐步撤去视觉工具支撑，将工具能力转移到模型参数。 | arXiv 预印本 | [2611.28564](https://arxiv.org/abs/2611.28564) | 未核实 | 未核实 |
| 2026 | **RSI-OPD · Recursive Self-Improvement via On-Policy Distillation for Reasoning**<br>学生采样推理轨迹，教师利用特权信息做在线策略蒸馏。 | arXiv 预印本 | [2609.30652](https://arxiv.org/abs/2609.30652) | 未核实 | 未核实 |
| 2026 | **ReSAIL: Mitigating Collapse in Iterative Agent Self-Distillation**<br>研究反复自蒸馏中的能力退化，并选择保留可用的监督。 | arXiv 预印本 | [2609.39306](https://arxiv.org/abs/2609.39306) | [GitHub](https://github.com/ShengjieJin/ReSAIL) | [项目页](https://shengjiejin.github.io/projects/resail/) |
| 2024 | **Agent Workflow Memory**<br>从成功轨迹归纳工作流，在后续网页任务中检索并复用。 | [ICML 2025](https://proceedings.mlr.press/v267/wang25bx.html) | [2409.07429](https://arxiv.org/abs/2409.07429) | [GitHub](https://github.com/zorazrw/agent-workflow-memory) | [仓库说明](https://github.com/zorazrw/agent-workflow-memory#readme) |
| 2024 | **RouteLLM: Learning to Route LLMs with Preference Data**<br>从比较偏好学习何时付出额外成本调用较强专家。 | [ICLR 2025](https://proceedings.iclr.cc/paper_files/paper/2025/file/5503a7c69d48a2f86fc00b3dc09de686-Paper-Conference.pdf) | [2406.18665](https://arxiv.org/abs/2406.18665) | [GitHub](https://github.com/lm-sys/RouteLLM) | [项目页](https://sky.cs.berkeley.edu/project/routellm/) |
| 2020 | **Learning to Defer · Consistent Estimators for Learning to Defer to an Expert**<br>在分类损失中纳入向专家转交样本的代价与误差。 | [ICML 2020](https://proceedings.mlr.press/v119/mozannar20b.html) | [2006.01862](https://arxiv.org/abs/2006.01862) | [GitHub](https://github.com/clinicalml/learn-to-defer) | [仓库说明](https://github.com/clinicalml/learn-to-defer#readme) |
| 2010 | **DAgger · A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning**<br>让学生参与执行，请专家标注实际到达状态下应采取的动作，把新样本并入训练集后再训练学生。 | [AISTATS 2011](https://proceedings.mlr.press/v15/ross11a.html) | [1011.0686](https://arxiv.org/abs/1011.0686) | [imitation（第三方实现）](https://github.com/HumanCompatibleAI/imitation/blob/master/src/imitation/algorithms/dagger.py) | [第一作者研究页与演示](https://www.cs.cmu.edu/~sross1/research.html) |

三维框估计、像素与点云的对应、检测蒸馏，以及可用作专家的检测器另见[三维感知索引](docs/perception.md)。
