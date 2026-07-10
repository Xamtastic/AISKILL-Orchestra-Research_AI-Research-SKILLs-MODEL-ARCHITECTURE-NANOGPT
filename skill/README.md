# nanoGPT - Minimalist GPT Training

Educational GPT implementation guide (~300 lines) for training and fine-tuning nanoGPT-style transformer models, from character-level Shakespeare on a CPU to reproducing GPT-2 (124M) on multi-GPU. Upgraded from a skill originally authored by @Orchestra-Research on GitHub.

**Version:** 1.0.0
**License:** MIT
**Author:** Xamtastic
**Homepage:** https://openaiskillpackage.com/

---

## Prerequisites

- Python 3.8+
- `pip install torch numpy transformers datasets tiktoken wandb tqdm`
- The [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT) source repository (this skill is a guide to using it, not a bundled copy of it)

---

## Quick Start

Give your AI agent the skill package and a training goal, e.g. "train a small character-level GPT on Shakespeare" or "fine-tune GPT-2 on my own text dataset."

---

## Inputs

No structured input file — text data to train/fine-tune on (path or description), plus a target config (CPU/Shakespeare vs. multi-GPU/GPT-2 scale). See `SKILL.md`'s Common Workflows section.

---

## Output

A trained/fine-tuned model checkpoint plus sample generations, per the workflow followed (`sample.py --out_dir=...`). Training artifacts land in `out*/` directories per nanoGPT's own convention.

---

## Origin

Converted from an [Agent Skills](https://agentskills.io) format package to `.aiskill` v2.2.0.

- **Original repository:** [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs)
- **Original skill path:** `01-model-architecture/nanogpt`
- **Converted:** 2026-07-10
- **Original license:** MIT (preserved unchanged — see [LICENSE.txt](LICENSE.txt))

This conversion carries forward the original author's content and license. See [`manifest.yaml`](manifest.yaml) for the machine-readable provenance fields (`source_owner`, `source_repo`, `source_path`, `converted_at`).
