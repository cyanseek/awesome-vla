# 精选目录

本文件由 `data/catalog.json` 生成。请不要直接编辑；贡献说明见 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)。

> 标签只描述公开产物是否可定位，不代表本项目已经复现、认可或验证相关结论。

**目录核对日期:** 2026-09-12

## 基础与通用模型

定义或扩展 VLA 范式的关键工作。

| 资源 | 年份 | 类型 | 路径 | 公开产物 | 推荐理由 |
|---|---:|---|---|---|---|
| **RT-1: Robotics Transformer for Real-World Control at Scale**<br>[论文](https://arxiv.org/abs/2212.06817) · [主页](https://robotics-transformer1.github.io/) | 2022 | 模型 | 入门 | 论文, 主页 | 理解大规模离散动作机器人策略的合适起点，也能看到 VLA 术语定型前的技术脉络。 |
| **PaLM-E: An Embodied Multimodal Language Model**<br>[论文](https://arxiv.org/abs/2303.03378) · [主页](https://palm-e.github.io/) | 2023 | 模型 | 入门 | 论文, 主页 | 把具身传感输入接入大语言模型，清楚展示了从 VLM 到机器人决策的桥梁。 |
| **RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control**<br>[论文](https://arxiv.org/abs/2307.15818) · [主页](https://robotics-transformer2.github.io/) | 2023 | 模型 | 入门 | 论文, 主页 | VLA 命名的标志性工作，并直接展示了如何把机器人动作表示为模型 token。 |
| **Octo: An Open-Source Generalist Robot Policy**<br>[论文](https://arxiv.org/abs/2405.12213) · [主页](https://octo-models.github.io/) · [代码](https://github.com/octo-models/octo) | 2024 | 模型 | 动手 | 论文, 主页, 代码 | 面向不同机器人配置适配的开放通用策略，并提供代码和模型使用文档。 |
| **OpenVLA: An Open-Source Vision-Language-Action Model**<br>[论文](https://arxiv.org/abs/2406.09246) · [主页](https://openvla.github.io/) · [代码](https://github.com/openvla/openvla) · [权重](https://huggingface.co/openvla/openvla-7b) | 2024 | 模型 | 动手 | 论文, 主页, 代码, 权重 | 常用的开放 VLA 权重与代码库，适合研究适配、评测和部署之间的权衡。 |
| **π0: A Vision-Language-Action Flow Model for General Robot Control**<br>[论文](https://arxiv.org/abs/2410.24164) · [主页](https://www.physicalintelligence.company/blog/pi0) · [代码](https://github.com/Physical-Intelligence/openpi) | 2024 | 模型 | 深入 | 论文, 主页, 代码 | 把预训练视觉语言骨干与基于流的动作生成结合，用于高频连续控制。 |
| **GR00T N1: An Open Foundation Model for Generalist Humanoid Robots**<br>[论文](https://arxiv.org/abs/2503.14734) · [代码](https://github.com/NVIDIA/Isaac-GR00T) | 2025 | 模型 | 动手 | 论文, 代码 | 把通用 VLA 扩展到人形机器人本体，并公开了训练与部署工具链。 |
| **Gemini Robotics: Bringing AI into the Physical World**<br>[报告](https://storage.googleapis.com/deepmind-media/gemini-robotics/gemini_robotics_report.pdf) · [主页](https://deepmind.google/discover/blog/gemini-robotics-brings-ai-into-the-physical-world/) | 2025 | 报告 | 深入 | 报告, 主页 | 用于审视具身推理、泛化和交互控制主张的一手系统报告。 |
| **π0.5: A Vision-Language-Action Model with Open-World Generalization**<br>[论文](https://arxiv.org/abs/2504.16054) · [主页](https://www.pi.website/blog/pi05) · [代码](https://github.com/Physical-Intelligence/openpi) | 2025 | 模型 | 深入 | 论文, 主页, 代码 | 把 VLA 扩展问题聚焦到新家庭、新物体与更长任务上的开放世界泛化。 |
| **SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics**<br>[论文](https://arxiv.org/abs/2506.01844) · [代码](https://github.com/huggingface/lerobot) · [权重](https://huggingface.co/lerobot/smolvla_base) · [文档](https://huggingface.co/docs/lerobot/en/smolvla) | 2025 | 模型 | 动手 | 论文, 代码, 权重, 文档 | 采用异步推理的紧凑 VLA，适合通过 LeRobot 基线研究延迟与计算成本。 |
| **LingBot-VLA 2.0: From Foundation to Application: Improving VLA Models in Practice**<br>[论文](https://arxiv.org/abs/2607.06403) · [代码](https://github.com/Robbyant/lingbot-vla-v2) · [权重](https://huggingface.co/robbyant/lingbot-vla-v2-6b) | 2026 | 模型 | 动手 | 论文, 代码, 权重 | 提供跨本体策略的代码与权重，结合统一动作空间和预测式视觉监督；适配前应核对对应机器人的配置。 |
| **RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation**<br>[论文](https://arxiv.org/abs/2410.07864) · [主页](https://rdt-robotics.github.io/rdt-robotics/) | 2024 | 模型 | 动手 | 论文, 主页 | 明确处理异构机器人动作表示的双臂扩散基线，可与基于 token 的 VLA 策略对照。 |
| **π0.7: a Steerable Model with Emergent Capabilities**<br>[论文](https://www.pi.website/download/pi07.pdf) · [主页](https://www.pi.website/blog/pi07) | 2026 | 模型 | 深入 | 论文, 主页 | 通过多模态提示和多样化训练数据研究任务组合泛化；这里收录技术报告，不将其标注为开放权重。 |

## 架构与动作表示

策略架构、动作表示与预测组件。

| 资源 | 年份 | 类型 | 路径 | 公开产物 | 推荐理由 |
|---|---:|---|---|---|---|
| **Diffusion Policy: Visuomotor Policy Learning via Action Diffusion**<br>[论文](https://arxiv.org/abs/2303.04137) · [主页](https://diffusion-policy.cs.columbia.edu/) · [代码](https://github.com/real-stanford/diffusion_policy) | 2023 | 方法 | 入门 | 论文, 主页, 代码 | 理解扩散式连续动作生成的核心参考，后续许多机器人策略都沿用了这一方向。 |
| **Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware**<br>[论文](https://arxiv.org/abs/2304.13705) · [代码](https://github.com/tonyzhaozh/aloha) | 2023 | 方法 | 动手 | 论文, 代码 | 通过可实践的双臂系统引入动作分块，让时间聚合这一设计变得具体。 |
| **FAST: Efficient Action Tokenization for Vision-Language-Action Models**<br>[论文](https://arxiv.org/abs/2501.09747) · [代码](https://github.com/Physical-Intelligence/openpi) | 2025 | 方法 | 深入 | 论文, 代码 | 把动作 token 化单独作为设计变量，并研究连续机器人轨迹的紧凑表示。 |
| **V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning**<br>[论文](https://arxiv.org/abs/2506.09985) · [主页](https://ai.meta.com/vjepa/) · [代码](https://github.com/facebookresearch/vjepa2) | 2025 | 模型 | 深入 | 论文, 主页, 代码 | 带有机器人规划评测的预测表征模型，连接了视频世界模型与动作选择。 |
| **Time-Frequency Geometric Cross-Attention for Chunked Vision-Language-Action Models**<br>[论文](https://arxiv.org/abs/2609.09925) | 2026 | 方法 | 深入 | 论文 | 2026 年 9 月预印本，研究动作块的小波与几何注意力，适合分析时序结构和扰动鲁棒性。 |
| **In-Context VLA: Endowing Vision-Language-Action Models with Language via In-Context Post-Training and Agentic Tool Use**<br>[论文](https://arxiv.org/abs/2608.05738) | 2026 | 方法 | 深入 | 论文 | 2026 年 8 月预印本，对比基于感知上下文的动作监督与自由文本推理，适合研究感知工具与控制的接口。 |

## 数据

用于训练策略的机器人数据集与跨本体数据集合。

| 资源 | 年份 | 类型 | 路径 | 公开产物 | 推荐理由 |
|---|---:|---|---|---|---|
| **Open X-Embodiment: Robotic Learning Datasets and RT-X Models**<br>[论文](https://arxiv.org/abs/2310.08864) · [数据](https://robotics-transformer-x.github.io/) · [代码](https://github.com/google-deepmind/open_x_embodiment) | 2023 | 数据集 | 入门 | 论文, 数据, 代码 | 许多通用策略规模化研究背后的核心跨本体数据工程。 |
| **DROID: A Large-Scale In-the-Wild Robot Manipulation Dataset**<br>[论文](https://arxiv.org/abs/2403.12945) · [主页](https://droid-dataset.github.io/) · [数据](https://droid-dataset.github.io/droid/the-droid-dataset) · [代码](https://github.com/droid-dataset/droid) | 2024 | 数据集 | 动手 | 论文, 主页, 数据, 代码 | 多站点操作数据集，适合研究数据多样性、采集协议与策略迁移。 |
| **BridgeData V2: A Dataset for Robot Learning at Scale**<br>[论文](https://arxiv.org/abs/2308.12952) · [主页](https://rail-berkeley.github.io/bridgedata/) · [代码](https://github.com/rail-berkeley/bridge_data_v2) | 2023 | 数据集 | 动手 | 论文, 主页, 代码 | 覆盖较广的操作数据集，并提供可复用的采集与转换资源，适合数据中心基线。 |
| **Emergence of Human to Robot Transfer in Vision-Language-Action Models**<br>[论文](https://arxiv.org/abs/2512.22414) | 2025 | 论文 | 深入 | 论文 | 研究人类视频监督如何与规模化机器人数据结合，用于理解迁移证据，避免直接假定人类视频可以替代机器人示范。 |

## 评测

用于衡量策略行为的基准与环境。

| 资源 | 年份 | 类型 | 路径 | 公开产物 | 推荐理由 |
|---|---:|---|---|---|---|
| **LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning**<br>[论文](https://arxiv.org/abs/2306.03310) · [代码](https://github.com/Lifelong-Robot-Learning/LIBERO) | 2023 | 基准 | 入门 | 论文, 基准, 代码 | 常用的操作任务套件，用于衡量跨任务族迁移与持续学习。 |
| **SIMPLER: Evaluating Real-World Robot Manipulation Policies in Simulation**<br>[论文](https://arxiv.org/abs/2405.05941) · [主页](https://simpler-env.github.io/) · [代码](https://github.com/simpler-env/SimplerEnv) | 2024 | 基准 | 动手 | 论文, 主页, 基准, 代码 | 基于仿真的评测框架，旨在比较策略表现与真实机器人趋势的一致性。 |
| **RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots**<br>[论文](https://arxiv.org/abs/2406.02523) · [主页](https://robocasa.ai/) · [代码](https://github.com/robocasa/robocasa) | 2024 | 基准 | 动手 | 论文, 主页, 基准, 代码 | 包含多样场景和任务的家庭仿真套件，可用于数据生成与通用策略评测。 |
| **CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks**<br>[论文](https://arxiv.org/abs/2112.03227) · [代码](https://github.com/mees/calvin) | 2021 | 基准 | 入门 | 论文, 基准, 代码 | 标准的长时程语言条件操作基准，包含组合式任务序列。 |
| **ManiSkill**<br>[论文](https://arxiv.org/abs/2107.14483) · [主页](https://maniskill.ai/) · [代码](https://github.com/haosulab/ManiSkill) · [文档](https://maniskill.readthedocs.io/) | 2021 | 基准 | 动手 | 论文, 主页, 基准, 代码, 文档 | 持续维护的操作仿真框架与基准家族，适合可复现的操作实验。 |
| **RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation**<br>[论文](https://arxiv.org/abs/2506.18088) · [主页](https://robotwin-platform.github.io/) · [代码](https://github.com/RoboTwin-Platform/RoboTwin) | 2025 | 基准 | 动手 | 论文, 基准, 主页, 代码 | 带受控域随机化的双臂仿真基准与数据生成器，适合分别比较标准环境和随机化环境。 |
| **LIBERO-Plus: A Progressive Robustness Benchmark for Visual-Language-Action Models**<br>[论文](https://openaccess.thecvf.com/content/CVPR2026/papers/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.pdf) · [代码](https://github.com/sylvestf/LIBERO-plus) | 2026 | 基准 | 动手 | 论文, 基准, 代码 | CVPR 2026 基准通过相机、语言、光照等条件变化，揭示标准 LIBERO 分数掩盖的鲁棒性缺口。 |

## 开发工具

缩短从数据到可运行策略路径的开放工具。

| 资源 | 年份 | 类型 | 路径 | 公开产物 | 推荐理由 |
|---|---:|---|---|---|---|
| **LeRobot**<br>[代码](https://github.com/huggingface/lerobot) · [数据](https://huggingface.co/lerobot) · [文档](https://huggingface.co/docs/lerobot/) | 2024 | 工具 | 动手 | 代码, 数据, 文档 | 面向机器人策略训练与评测的开放库、数据平台和硬件工作流。 |
| **robomimic**<br>[论文](https://arxiv.org/abs/2108.03298) · [代码](https://github.com/ARISE-Initiative/robomimic) · [文档](https://robomimic.github.io/) | 2021 | 工具 | 动手 | 论文, 代码, 文档 | 稳定的模仿学习框架，适合在扩展到大型 VLA 系统前建立受控基线。 |

## 安全与效率

围绕快速适配、安全行为与运行时纠错的工作。

| 资源 | 年份 | 类型 | 路径 | 公开产物 | 推荐理由 |
|---|---:|---|---|---|---|
| **OpenVLA-OFT: Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success**<br>[论文](https://arxiv.org/abs/2502.19645) · [主页](https://openvla-oft.github.io/) · [代码](https://github.com/moojink/openvla-oft) | 2025 | 方法 | 动手 | 论文, 主页, 代码 | 实用的 OpenVLA 适配方案，同时把推理速度与任务成功表现纳入设计。 |
| **SafeVLA: Towards Safety Alignment of Vision-Language-Action Model via Constrained Learning**<br>[论文](https://arxiv.org/abs/2503.03480) · [主页](https://sites.google.com/view/pku-safevla) | 2025 | 方法 | 深入 | 论文, 主页 | 把安全约束显式纳入 VLA 后训练目标，并给出可具体讨论的评测对象。 |
| **VLA-Corrector: Lightweight Detect-and-Correct Inference for Adaptive Action Horizon**<br>[论文](https://arxiv.org/abs/2607.01804) · [主页](https://zju-omniai.github.io/vla-corrector/) · [代码](https://github.com/ZJU-OmniAI/vla-corrector) | 2026 | 方法 | 深入 | 论文, 主页, 代码 | 研究无需替换底层 VLA 策略的推理时失败检测与纠错。 |
| **π*0.6: a VLA That Learns From Experience**<br>[论文](https://arxiv.org/abs/2511.14759) | 2025 | 方法 | 深入 | 论文 | RECAP 联合示范、自主执行经验与专家纠正，适合比较任务成功率和每小时成功完成次数。 |
| **MINERVA: How Small Can a Manipulation Policy Be and Still Solve LIBERO?**<br>[论文](https://arxiv.org/abs/2609.03715) | 2026 | 论文 | 深入 | 论文 | 2026 年 9 月预印本，探查 LIBERO 所需的模型容量；紧凑视觉运动策略有助于区分基准拟合与语言条件泛化。 |
