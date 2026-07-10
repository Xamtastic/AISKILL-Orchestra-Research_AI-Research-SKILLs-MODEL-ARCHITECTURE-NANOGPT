# nanoGPT - Minimalist GPT Training

Educational GPT implementation guide (~300 lines) for training and fine-tuning nanoGPT-style transformer models, from character-level Shakespeare on a CPU to reproducing GPT-2 (124M) on multi-GPU. Upgraded from a skill originally authored by @Orchestra-Research on GitHub.

An educational ~300-line guide for training and fine-tuning nanoGPT-style
transformer models, spanning character-level Shakespeare on a single CPU
up to reproducing GPT-2 (124M) across multiple GPUs -- workflows,
configs, and troubleshooting for karpathy/nanoGPT, not a bundled copy of
it.

Reach for this whenever someone wants to actually train or fine-tune a
small-to-mid-size GPT model hands-on, for learning purposes or for a
genuine small-scale training run, rather than just reading about
transformers in the abstract.

Preserves the original MIT license from Orchestra-Research/AI-Research-
SKILLs unchanged, and carries the same SYSTEM.md external-registry
verification as every other package in this ecosystem.

**Version:** 1.0.2
**Author:** Xamtastic
**License:** MIT
**Package ID:** `com.xamtastic.ai-research-skills.nanogpt`
**Package UUID:** `38abde4d-2d01-4012-bd7e-ae7f4a7603bf`
**Homepage:** https://openaiskillpackage.com/

---

## Capabilities

- `filesystem.read`
- `filesystem.write`
- `process.exec`

## Permissions

- **`filesystem.read`** — paths: `*.py`, `config/*.py`, `data/**`
- **`filesystem.write`** — paths: `data/**`, `out*/**`
- **`process.exec`** — commands: `pip install *`, `python data/*/prepare.py`, `python train.py *`, `python sample.py *`, `torchrun *`

---

*Generated deterministically by `build_card.py` from `manifest.yaml` — do not hand-edit.
Re-run `build_card.py` after any `manifest.yaml` change, before packaging.*
