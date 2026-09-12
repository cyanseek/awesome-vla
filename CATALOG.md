# Curated catalog

This file is generated from `data/catalog.json`. Do not edit it directly; see [CONTRIBUTING.md](CONTRIBUTING.md).

> Artifact labels describe what can be located publicly; they do not mean this project reproduced, endorsed, or verified the associated claims.

**Catalog reviewed:** 2026-09-12

## Foundation models

Milestones that define or scale the VLA paradigm.

| Resource | Year | Type | Path | Public artifacts | Why it belongs |
|---|---:|---|---|---|---|
| **RT-1: Robotics Transformer for Real-World Control at Scale**<br>[paper](https://arxiv.org/abs/2212.06817) · [project](https://robotics-transformer1.github.io/) | 2022 | Model | Start | paper, project | A useful starting point for understanding large-scale tokenized robot policies before VLA terminology stabilized. |
| **PaLM-E: An Embodied Multimodal Language Model**<br>[paper](https://arxiv.org/abs/2303.03378) · [project](https://palm-e.github.io/) | 2023 | Model | Start | paper, project | Connects embodied sensor inputs with a large language model and clarifies the bridge from VLMs to robot decision making. |
| **RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control**<br>[paper](https://arxiv.org/abs/2307.15818) · [project](https://robotics-transformer2.github.io/) | 2023 | Model | Start | paper, project | The naming landmark for VLA models and a direct demonstration of casting robot actions as model tokens. |
| **Octo: An Open-Source Generalist Robot Policy**<br>[paper](https://arxiv.org/abs/2405.12213) · [project](https://octo-models.github.io/) · [code](https://github.com/octo-models/octo) | 2024 | Model | Build | paper, project, code | An open generalist policy designed for adaptation across robot setups, with code and model-oriented documentation. |
| **OpenVLA: An Open-Source Vision-Language-Action Model**<br>[paper](https://arxiv.org/abs/2406.09246) · [project](https://openvla.github.io/) · [code](https://github.com/openvla/openvla) · [weights](https://huggingface.co/openvla/openvla-7b) | 2024 | Model | Build | paper, project, code, weights | A widely used open VLA checkpoint and codebase for studying adaptation, evaluation, and deployment tradeoffs. |
| **π0: A Vision-Language-Action Flow Model for General Robot Control**<br>[paper](https://arxiv.org/abs/2410.24164) · [project](https://www.physicalintelligence.company/blog/pi0) · [code](https://github.com/Physical-Intelligence/openpi) | 2024 | Model | Deepen | paper, project, code | Pairs a pretrained vision-language backbone with flow-based action generation for high-frequency continuous control. |
| **GR00T N1: An Open Foundation Model for Generalist Humanoid Robots**<br>[paper](https://arxiv.org/abs/2503.14734) · [code](https://github.com/NVIDIA/Isaac-GR00T) | 2025 | Model | Build | paper, code | Extends the generalist VLA discussion to humanoid embodiments with an openly documented training and deployment stack. |
| **Gemini Robotics: Bringing AI into the Physical World**<br>[report](https://storage.googleapis.com/deepmind-media/gemini-robotics/gemini_robotics_report.pdf) · [project](https://deepmind.google/discover/blog/gemini-robotics-brings-ai-into-the-physical-world/) | 2025 | Report | Deepen | report, project | A primary-source system report for examining embodied reasoning, generalization, and interactive control claims. |
| **π0.5: A Vision-Language-Action Model with Open-World Generalization**<br>[paper](https://arxiv.org/abs/2504.16054) · [project](https://www.pi.website/blog/pi05) · [code](https://github.com/Physical-Intelligence/openpi) | 2025 | Model | Deepen | paper, project, code | Focuses the VLA scaling question on generalization to new homes, objects, and longer tasks. |
| **SmolVLA: A Vision-Language-Action Model for Affordable and Efficient Robotics**<br>[paper](https://arxiv.org/abs/2506.01844) · [code](https://github.com/huggingface/lerobot) · [weights](https://huggingface.co/lerobot/smolvla_base) · [docs](https://huggingface.co/docs/lerobot/en/smolvla) | 2025 | Model | Build | paper, code, weights, docs | A compact VLA with asynchronous inference; useful for studying the latency and compute costs of an accessible LeRobot baseline. |
| **LingBot-VLA 2.0: From Foundation to Application: Improving VLA Models in Practice**<br>[paper](https://arxiv.org/abs/2607.06403) · [code](https://github.com/Robbyant/lingbot-vla-v2) · [weights](https://huggingface.co/robbyant/lingbot-vla-v2-6b) | 2026 | Model | Build | paper, code, weights | Open code and checkpoints for cross-embodiment policies with a unified action space and predictive visual supervision; inspect each robot configuration before adaptation. |
| **RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation**<br>[paper](https://arxiv.org/abs/2410.07864) · [project](https://rdt-robotics.github.io/rdt-robotics/) | 2024 | Model | Build | paper, project | A bimanual diffusion baseline that makes heterogeneous robot action representations explicit, complementing token-based VLA policies. |
| **π0.7: a Steerable Model with Emergent Capabilities**<br>[paper](https://www.pi.website/download/pi07.pdf) · [project](https://www.pi.website/blog/pi07) | 2026 | Model | Deepen | paper, project | Studies compositional task generalization through multimodal prompting and diverse training data; the linked technical report is not an open-checkpoint release. |

## Architectures and actions

Policy designs, action representations, and predictive components.

| Resource | Year | Type | Path | Public artifacts | Why it belongs |
|---|---:|---|---|---|---|
| **Diffusion Policy: Visuomotor Policy Learning via Action Diffusion**<br>[paper](https://arxiv.org/abs/2303.04137) · [project](https://diffusion-policy.cs.columbia.edu/) · [code](https://github.com/real-stanford/diffusion_policy) | 2023 | Method | Start | paper, project, code | A core reference for understanding diffusion-based continuous action generation used by many later robot policies. |
| **Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware**<br>[paper](https://arxiv.org/abs/2304.13705) · [code](https://github.com/tonyzhaozh/aloha) | 2023 | Method | Build | paper, code | Introduces action chunking with a practical bimanual system, making temporal aggregation concrete. |
| **FAST: Efficient Action Tokenization for Vision-Language-Action Models**<br>[paper](https://arxiv.org/abs/2501.09747) · [code](https://github.com/Physical-Intelligence/openpi) | 2025 | Method | Deepen | paper, code | Isolates action tokenization as a design variable and studies a compact representation for continuous robot trajectories. |
| **V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning**<br>[paper](https://arxiv.org/abs/2506.09985) · [project](https://ai.meta.com/vjepa/) · [code](https://github.com/facebookresearch/vjepa2) | 2025 | Model | Deepen | paper, project, code | A predictive representation model with a robot-planning evaluation that links video world models and action selection. |
| **Time-Frequency Geometric Cross-Attention for Chunked Vision-Language-Action Models**<br>[paper](https://arxiv.org/abs/2609.09925) | 2026 | Method | Deepen | paper | A September 2026 preprint on wavelet and geometric attention for action chunks; useful for examining temporal structure and perturbation robustness. |
| **In-Context VLA: Endowing Vision-Language-Action Models with Language via In-Context Post-Training and Agentic Tool Use**<br>[paper](https://arxiv.org/abs/2608.05738) | 2026 | Method | Deepen | paper | An August 2026 preprint contrasting action-only supervision on grounded context with free-form reasoning; useful for analyzing perception-tool and control interfaces. |

## Data

Robot datasets and cross-embodiment collections used to train policies.

| Resource | Year | Type | Path | Public artifacts | Why it belongs |
|---|---:|---|---|---|---|
| **Open X-Embodiment: Robotic Learning Datasets and RT-X Models**<br>[paper](https://arxiv.org/abs/2310.08864) · [data](https://robotics-transformer-x.github.io/) · [code](https://github.com/google-deepmind/open_x_embodiment) | 2023 | Dataset | Start | paper, data, code | The central cross-embodiment dataset effort behind many generalist-policy scaling studies. |
| **DROID: A Large-Scale In-the-Wild Robot Manipulation Dataset**<br>[paper](https://arxiv.org/abs/2403.12945) · [project](https://droid-dataset.github.io/) · [data](https://droid-dataset.github.io/droid/the-droid-dataset) · [code](https://github.com/droid-dataset/droid) | 2024 | Dataset | Build | paper, project, data, code | A multi-site manipulation dataset useful for studying data diversity, collection protocols, and policy transfer. |
| **BridgeData V2: A Dataset for Robot Learning at Scale**<br>[paper](https://arxiv.org/abs/2308.12952) · [project](https://rail-berkeley.github.io/bridgedata/) · [code](https://github.com/rail-berkeley/bridge_data_v2) | 2023 | Dataset | Build | paper, project, code | A broad manipulation dataset with reusable collection and conversion resources for data-centric baselines. |
| **Emergence of Human to Robot Transfer in Vision-Language-Action Models**<br>[paper](https://arxiv.org/abs/2512.22414) | 2025 | Paper | Deepen | paper | Examines how human-video supervision interacts with robot data at scale; use it to reason about transfer evidence rather than assuming human footage substitutes for robot demonstrations. |

## Evaluation

Benchmarks and environments for measuring policy behavior.

| Resource | Year | Type | Path | Public artifacts | Why it belongs |
|---|---:|---|---|---|---|
| **LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning**<br>[paper](https://arxiv.org/abs/2306.03310) · [code](https://github.com/Lifelong-Robot-Learning/LIBERO) | 2023 | Benchmark | Start | paper, benchmark, code | A widely used suite for measuring transfer and continual learning across manipulation task families. |
| **SIMPLER: Evaluating Real-World Robot Manipulation Policies in Simulation**<br>[paper](https://arxiv.org/abs/2405.05941) · [project](https://simpler-env.github.io/) · [code](https://github.com/simpler-env/SimplerEnv) | 2024 | Benchmark | Build | paper, project, benchmark, code | A simulation-based evaluation framework designed to compare policy behavior against real-robot trends. |
| **RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots**<br>[paper](https://arxiv.org/abs/2406.02523) · [project](https://robocasa.ai/) · [code](https://github.com/robocasa/robocasa) | 2024 | Benchmark | Build | paper, project, benchmark, code | A household simulation suite with diverse scenes and tasks for data generation and generalist-policy evaluation. |
| **CALVIN: A Benchmark for Language-Conditioned Policy Learning for Long-Horizon Robot Manipulation Tasks**<br>[paper](https://arxiv.org/abs/2112.03227) · [code](https://github.com/mees/calvin) | 2021 | Benchmark | Start | paper, benchmark, code | A standard long-horizon, language-conditioned manipulation benchmark with compositional task sequences. |
| **ManiSkill**<br>[paper](https://arxiv.org/abs/2107.14483) · [project](https://maniskill.ai/) · [code](https://github.com/haosulab/ManiSkill) · [docs](https://maniskill.readthedocs.io/) | 2021 | Benchmark | Build | paper, project, benchmark, code, docs | A maintained simulation framework and benchmark family for reproducible manipulation experiments. |
| **RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation**<br>[paper](https://arxiv.org/abs/2506.18088) · [project](https://robotwin-platform.github.io/) · [code](https://github.com/RoboTwin-Platform/RoboTwin) | 2025 | Benchmark | Build | paper, benchmark, project, code | A dual-arm simulation benchmark and data generator with controlled domain randomization; compare clean and randomized settings separately. |
| **LIBERO-Plus: A Progressive Robustness Benchmark for Visual-Language-Action Models**<br>[paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Fei_LIBERO-Plus_A_Progressive_Robustness_Benchmark_for_Visual-Language-Action_Models_CVPR_2026_paper.pdf) · [code](https://github.com/sylvestf/LIBERO-plus) | 2026 | Benchmark | Build | paper, benchmark, code | The CVPR 2026 benchmark varies camera, language, lighting, and other conditions to expose robustness gaps hidden by standard LIBERO scores. |

## Build tools

Open libraries that shorten the path from data to a runnable policy.

| Resource | Year | Type | Path | Public artifacts | Why it belongs |
|---|---:|---|---|---|---|
| **LeRobot**<br>[code](https://github.com/huggingface/lerobot) · [data](https://huggingface.co/lerobot) · [docs](https://huggingface.co/docs/lerobot/) | 2024 | Tool | Build | code, data, docs | An open library, dataset hub, and hardware-oriented workflow for training and evaluating robot policies. |
| **robomimic**<br>[paper](https://arxiv.org/abs/2108.03298) · [code](https://github.com/ARISE-Initiative/robomimic) · [docs](https://robomimic.github.io/) | 2021 | Tool | Build | paper, code, docs | A stable imitation-learning framework for building controlled baselines before scaling to larger VLA systems. |

## Safety and efficiency

Work on faster adaptation, safer behavior, and runtime correction.

| Resource | Year | Type | Path | Public artifacts | Why it belongs |
|---|---:|---|---|---|---|
| **OpenVLA-OFT: Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success**<br>[paper](https://arxiv.org/abs/2502.19645) · [project](https://openvla-oft.github.io/) · [code](https://github.com/moojink/openvla-oft) | 2025 | Method | Build | paper, project, code | A practical OpenVLA adaptation recipe that foregrounds inference speed and task success together. |
| **SafeVLA: Towards Safety Alignment of Vision-Language-Action Model via Constrained Learning**<br>[paper](https://arxiv.org/abs/2503.03480) · [project](https://sites.google.com/view/pku-safevla) | 2025 | Method | Deepen | paper, project | Makes safety constraints an explicit VLA post-training objective and supplies a concrete evaluation target. |
| **VLA-Corrector: Lightweight Detect-and-Correct Inference for Adaptive Action Horizon**<br>[paper](https://arxiv.org/abs/2607.01804) · [project](https://zju-omniai.github.io/vla-corrector/) · [code](https://github.com/ZJU-OmniAI/vla-corrector) | 2026 | Method | Deepen | paper, project, code | Studies inference-time failure detection and correction without replacing the underlying VLA policy. |
| **π*0.6: a VLA That Learns From Experience**<br>[paper](https://arxiv.org/abs/2511.14759) | 2025 | Method | Deepen | paper | RECAP connects demonstrations, autonomous experience, and expert corrections; useful for comparing task success with successful completions per hour. |
| **MINERVA: How Small Can a Manipulation Policy Be and Still Solve LIBERO?**<br>[paper](https://arxiv.org/abs/2609.03715) | 2026 | Paper | Deepen | paper | A September 2026 preprint probing the capacity needed for LIBERO; its compact visuomotor policies help distinguish benchmark fit from language-conditioned generalization. |
