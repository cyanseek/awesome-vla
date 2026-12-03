# Awesome VLA

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![Catalog checks](https://github.com/cyanseek/awesome-vla/actions/workflows/ci.yml/badge.svg)](https://github.com/cyanseek/awesome-vla/actions/workflows/ci.yml)
[![Link checks](https://github.com/cyanseek/awesome-vla/actions/workflows/links.yml/badge.svg)](https://github.com/cyanseek/awesome-vla/actions/workflows/links.yml)
[![CC0](https://img.shields.io/badge/license-CC0--1.0-blue.svg)](LICENSE)

**A decision-first, bilingual guide to vision-language-action models, datasets, benchmarks, and open tooling.** It helps you choose what to read, reproduce, or build—not just scroll through another paper timeline.

[中文](README.zh-CN.md) · [Search the catalog](https://cyanseek.github.io/awesome-vla/) · [Browse all 37 entries](CATALOG.md) · [Use the JSON data](data/catalog.json)

## Why this guide

Most VLA lists answer “what exists?” Awesome VLA also answers:

- **Where should I start?** Every item is marked `Start`, `Deepen`, or `Build`.
- **What can I inspect?** Paper, code, weights, data, benchmark, and docs labels describe public artifacts.
- **Why is it here?** Every item has a concise, bilingual reason for inclusion.
- **How do I find my path?** The dependency-free web catalog searches both languages and filters by track, level, type, and artifact.

Artifact labels are availability metadata—not reproduction claims or endorsements. See the [curation contract](docs/CURATION.md).

## Start in 10 minutes

| If you want to… | Start here | Then inspect |
|---|---|---|
| Understand what “VLA” means | [RT-2](https://arxiv.org/abs/2307.15818) | PaLM-E → OpenVLA → π0 |
| See how continuous actions are generated | [Diffusion Policy](https://arxiv.org/abs/2303.04137) | ACT → FAST |
| Understand the data scaling story | [Open X-Embodiment](https://arxiv.org/abs/2310.08864) | DROID → BridgeData V2 |
| Compare policies rather than demos | [LIBERO](https://arxiv.org/abs/2306.03310) | SIMPLER → RoboCasa |
| Build with an open stack | [LeRobot](https://github.com/huggingface/lerobot) | OpenVLA or Octo + a controlled benchmark |
| Study failure and constraints | [SafeVLA](https://arxiv.org/abs/2503.03480) | OpenVLA-OFT → VLA-Corrector |

New to robot learning? Read the rows in that order and keep training claims, simulator results, and real-robot results separate.

## Continue with current research

| Question | Reading route |
|---|---|
| How do I choose an open baseline? | [SmolVLA](https://arxiv.org/abs/2506.01844) for a compact policy; [LingBot-VLA 2.0](https://arxiv.org/abs/2607.06403) for cross-embodiment adaptation. |
| Does a strong benchmark score survive changed conditions? | [RoboTwin 2.0](https://arxiv.org/abs/2506.18088) → [LIBERO-Plus](https://github.com/sylvestf/LIBERO-plus) → [MINERVA](https://arxiv.org/abs/2609.03715). |
| How do policies learn beyond demonstrations? | [π*0.6 / RECAP](https://arxiv.org/abs/2511.14759) → [human-to-robot transfer](https://arxiv.org/abs/2512.22414) → [π0.7](https://www.pi.website/blog/pi07). |
| What is changing in action-chunk design? | [FAST](https://arxiv.org/abs/2501.09747) → [TFGCA](https://arxiv.org/abs/2609.09925); compare timing, action horizon, and perturbation settings. |

MINERVA and TFGCA are September 2026 preprints. Their inclusion supplies reading leads, not independently reproduced results. π0.7 is linked as a technical report without a code or weights label.

## Explore the catalog

- **[Shareable resource notes](https://cyanseek.github.io/awesome-vla/resources/):** a permanent page for each entry, with both languages and primary links; readable without JavaScript.
- **[Catalog updates](https://cyanseek.github.io/awesome-vla/updates.html) · [Atom feed](https://cyanseek.github.io/awesome-vla/updates.xml):** follow dated additions and corrections. Curation dates are separate from paper publication dates.
- **[Searchable web catalog](https://cyanseek.github.io/awesome-vla/):** instant bilingual search, shareable filters, mobile-friendly cards, no analytics.
- **[English catalog](CATALOG.md):** all entries grouped by research track.
- **[中文目录](CATALOG.zh-CN.md):** the same entries and artifact labels in Chinese.
- **[Machine-readable JSON](data/catalog.json):** stable `1.0.0` [schema](data/catalog.schema.json) for notebooks, agents, and downstream tools.

The compact catalog is intentionally curated rather than exhaustive. For broad paper timelines, see [related directories](#related-directories).

## Learning paths

### Reader: build the mental model

1. Read **RT-1 → PaLM-E → RT-2** to separate embodied multimodal reasoning from direct action generation.
2. Compare **Diffusion Policy**, **ACT**, and **FAST** as three different answers to action representation and temporal structure.
3. Read **Open X-Embodiment** before interpreting cross-robot generalization claims.
4. Use **LIBERO** and **SIMPLER** to ask whether a reported gain matches the benchmark and setting you care about.

### Builder: reach a controlled baseline

1. Start with **LeRobot** or **robomimic**, a small dataset, and one benchmark.
2. Record observations, action space, control frequency, train/test split, and hardware assumptions before comparing models.
3. Add a generalist checkpoint such as **OpenVLA** or **Octo** only after the baseline evaluation is reproducible.
4. Treat external repositories as untrusted: inspect and isolate them before running anything.

### Evaluator: check a VLA claim

1. Match the claimed task, embodiment, observations, action horizon, and evaluation protocol.
2. Separate simulator, lab, and in-the-wild evidence.
3. Check whether code, weights, data, and exact evaluation assets are actually public.
4. Reproduce a narrow result before extrapolating to general-purpose capability or safety.

## Scope and labels

Included resources must directly help someone understand, train, adapt, evaluate, or safely study VLA systems. Generic VLM, robotics, or reinforcement-learning resources are out of scope unless the VLA connection is concrete.

| Label | Meaning |
|---|---|
| `Start` | A good first contact with the concept; not necessarily easy to reproduce. |
| `Deepen` | Best after the foundations; focuses on a narrower design or research question. |
| `Build` | Has public artifacts that support hands-on inspection or implementation. |
| `code`, `weights`, `data`, `benchmark`, `docs` | A public locator exists for that artifact. Availability does not establish correctness, reproducibility, or license compatibility. |

The catalog was last reviewed on **2026-09-12**. A reachable link proves only that a resource can be located; it does not verify a paper's claims.

## Contributing

High-signal corrections and additions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), then use the [resource proposal](https://github.com/cyanseek/awesome-vla/issues/new?template=resource.yml) or [correction](https://github.com/cyanseek/awesome-vla/issues/new?template=correction.yml) form.

For catalog edits:

```bash
python scripts/validate_catalog.py
python scripts/render_catalog.py
python -m unittest discover -s tests -v
```

Please add primary links, a specific reason for inclusion, and matching English/Chinese summaries. Do not add an item only because it is new or popular.

## Related directories

- [A Survey on Vision-Language-Action Models for Embodied AI](https://github.com/yueen-ma/Awesome-VLA) — survey-aligned taxonomy and paper list.
- [Awesome Embodied VLA / VA / VLN](https://github.com/jonyzhang2023/awesome-embodied-vla-va-vln) — a broad, frequently updated embodied-policy timeline.
- [Awesome VLA & WAM](https://github.com/DravenALG/awesome-vla-wam) — VLA and world-action-model coverage in one directory.
- [Awesome World Models](https://github.com/cyanseek/awesome-world-models) — the companion decision guide for learned environment dynamics.
- [Awesome Embodied AI](https://github.com/fendouai/awesome-embodied-ai) — adjacent robotics resources for VLA models, simulation environments, datasets, and benchmarks.

## License

[CC0 1.0 Universal](LICENSE). Individual papers, codebases, datasets, names, and trademarks remain under their respective owners and licenses.
