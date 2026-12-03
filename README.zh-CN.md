# Awesome VLA：视觉-语言-动作精选指南

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![目录检查](https://github.com/cyanseek/awesome-vla/actions/workflows/ci.yml/badge.svg)](https://github.com/cyanseek/awesome-vla/actions/workflows/ci.yml)
[![链接检查](https://github.com/cyanseek/awesome-vla/actions/workflows/links.yml/badge.svg)](https://github.com/cyanseek/awesome-vla/actions/workflows/links.yml)
[![CC0](https://img.shields.io/badge/license-CC0--1.0-blue.svg)](LICENSE)

**面向视觉-语言-动作模型、数据集、基准与开放工具的决策优先双语指南。** 它帮助你判断先读什么、复现什么、构建什么，而不只是继续翻阅一条很长的论文时间线。

[English](README.md) · [搜索目录](https://cyanseek.github.io/awesome-vla/) · [浏览全部 37 项](CATALOG.zh-CN.md) · [使用 JSON 数据](data/catalog.json)

## 为什么做这份指南

多数 VLA 列表回答“有哪些工作”。Awesome VLA 还会回答：

- **应该从哪里开始？** 每项都标记为`入门`、`深入`或`动手`。
- **有哪些产物可检查？** 论文、代码、权重、数据、基准和文档标签说明公开产物。
- **为什么值得收录？** 每项都有简短且中英文对应的收录理由。
- **怎样找到适合自己的路径？** 无依赖网页同时检索中英文，并可按方向、阶段、类型和产物筛选。

产物标签只是可用性元数据，不代表本项目已经复现、认可或验证其主张。详见[收录契约](docs/CURATION.zh-CN.md)。

## 10 分钟开始

| 如果你想…… | 从这里开始 | 接着看 |
|---|---|---|
| 理解“VLA”到底是什么 | [RT-2](https://arxiv.org/abs/2307.15818) | PaLM-E → OpenVLA → π0 |
| 理解连续动作如何生成 | [Diffusion Policy](https://arxiv.org/abs/2303.04137) | ACT → FAST |
| 理解数据规模化路线 | [Open X-Embodiment](https://arxiv.org/abs/2310.08864) | DROID → BridgeData V2 |
| 比较策略而不是只看演示 | [LIBERO](https://arxiv.org/abs/2306.03310) | SIMPLER → RoboCasa |
| 使用开放工具链动手 | [LeRobot](https://github.com/huggingface/lerobot) | OpenVLA 或 Octo + 一个受控基准 |
| 研究失败与约束 | [SafeVLA](https://arxiv.org/abs/2503.03480) | OpenVLA-OFT → VLA-Corrector |

如果你刚接触机器人学习，建议按表中顺序阅读，并始终区分训练主张、仿真结果和真实机器人结果。

## 继续阅读近期研究

| 问题 | 阅读路线 |
|---|---|
| 怎样选择开放基线？ | 用 [SmolVLA](https://arxiv.org/abs/2506.01844) 研究紧凑策略，用 [LingBot-VLA 2.0](https://arxiv.org/abs/2607.06403) 研究跨本体适配。 |
| 基准高分能否经受环境变化？ | [RoboTwin 2.0](https://arxiv.org/abs/2506.18088) → [LIBERO-Plus](https://github.com/sylvestf/LIBERO-plus) → [MINERVA](https://arxiv.org/abs/2609.03715)。 |
| 怎样从示范以外的经验学习？ | [π*0.6 / RECAP](https://arxiv.org/abs/2511.14759) → [人类到机器人迁移](https://arxiv.org/abs/2512.22414) → [π0.7](https://www.pi.website/blog/pi07)。 |
| 动作块设计有哪些变化？ | [FAST](https://arxiv.org/abs/2501.09747) → [TFGCA](https://arxiv.org/abs/2609.09925)，对照推理时序、动作时域和扰动设置。 |

MINERVA 与 TFGCA 是 2026 年 9 月预印本，收录提供阅读线索，不表示已经独立复现。π0.7 收录为技术报告，不添加代码或权重标签。

## 探索目录

- **[可分享的资源阅读卡](https://cyanseek.github.io/awesome-vla/resources/)**：每项资源都有独立页面、中英推荐理由和一手链接，无需 JavaScript 即可阅读。
- **[目录更新](https://cyanseek.github.io/awesome-vla/updates.html) · [Atom 订阅](https://cyanseek.github.io/awesome-vla/updates.xml)**：持续查看有日期的新收录和纠错；目录维护日期与论文发表日期分开记录。
- **[可搜索网页目录](https://cyanseek.github.io/awesome-vla/)：** 即时双语搜索、可分享筛选条件、移动端友好且不使用分析追踪。
- **[中文目录](CATALOG.zh-CN.md)：** 按研究方向分组的全部条目。
- **[English catalog](CATALOG.md)：** 对应的英文条目和产物标签。
- **[机器可读 JSON](data/catalog.json)：** 稳定的 `1.0.0` [Schema](data/catalog.schema.json)，可供 notebook、Agent 和下游工具使用。

目录有意保持精选而非穷举。需要大范围论文时间线时，请查看[相关目录](#相关目录)。

## 学习路径

### 阅读者：建立认知框架

1. 阅读 **RT-1 → PaLM-E → RT-2**，区分具身多模态推理与直接动作生成。
2. 对比 **Diffusion Policy**、**ACT** 和 **FAST** 对动作表示与时间结构的不同回答。
3. 在解读跨机器人泛化主张之前，先阅读 **Open X-Embodiment**。
4. 用 **LIBERO** 与 **SIMPLER** 判断论文提升是否对应你关心的基准与设置。

### 开发者：建立受控基线

1. 从 **LeRobot** 或 **robomimic**、小型数据集和一个基准开始。
2. 比较模型之前，记录观测、动作空间、控制频率、训练/测试划分与硬件假设。
3. 只有在基线评测可复现后，再加入 **OpenVLA** 或 **Octo** 等通用模型。
4. 把外部仓库视为不可信输入：运行前先检查，并使用隔离环境。

### 评测者：核验一项 VLA 主张

1. 对齐所声称的任务、本体、观测、动作时域和评测协议。
2. 分开看待仿真、实验室和开放环境证据。
3. 核对代码、权重、数据与精确评测资产是否真的公开。
4. 先复现一个边界清楚的结果，再外推到通用能力或安全性。

## 范围与标签

收录资源必须直接帮助用户理解、训练、适配、评测或安全研究 VLA 系统。通用 VLM、机器人学或强化学习资源只有在与 VLA 的关系具体明确时才纳入。

| 标签 | 含义 |
|---|---|
| `入门` | 适合第一次接触概念，但不一定容易复现。 |
| `深入` | 建议掌握基础后阅读，聚焦更窄的设计或研究问题。 |
| `动手` | 有支持实际检查或实现的公开产物。 |
| `代码`、`权重`、`数据`、`基准`、`文档` | 存在对应公开定位链接；可获得不代表正确、可复现或许可证兼容。 |

本目录最近一次核对日期是 **2026-09-12**。链接可访问只说明资源能够定位，不能验证论文结论。

## 参与贡献

欢迎高信号的纠错与新增建议。请先阅读 [CONTRIBUTING.zh-CN.md](CONTRIBUTING.zh-CN.md)，再使用[资源建议](https://github.com/cyanseek/awesome-vla/issues/new?template=resource.yml)或[纠错](https://github.com/cyanseek/awesome-vla/issues/new?template=correction.yml)表单。

修改目录时运行：

```bash
python scripts/validate_catalog.py
python scripts/render_catalog.py
python -m unittest discover -s tests -v
```

请提供一手链接、具体收录理由，以及相互对应的中英文摘要。不要只因为某项工作较新或流行就添加。

## 相关目录

- [A Survey on Vision-Language-Action Models for Embodied AI](https://github.com/yueen-ma/Awesome-VLA) — 与综述分类对应的论文列表。
- [Awesome Embodied VLA / VA / VLN](https://github.com/jonyzhang2023/awesome-embodied-vla-va-vln) — 覆盖较广且经常更新的具身策略时间线。
- [Awesome VLA & WAM](https://github.com/DravenALG/awesome-vla-wam) — 在同一目录中覆盖 VLA 与世界动作模型。
- [Awesome World Models](https://github.com/cyanseek/awesome-world-models) — 面向学习环境动力学的配套决策指南。
- [Awesome Embodied AI](https://github.com/fendouai/awesome-embodied-ai) — 补充机器人领域的 VLA 模型、仿真环境、数据集与评测基准。

## 许可证

[CC0 1.0 Universal](LICENSE)。各论文、代码库、数据集、名称和商标仍受其各自所有者与许可证约束。
