# nanoGPT - Minimalist GPT Training

Educational GPT implementation guide (~300 lines) for training and fine-tuning nanoGPT-style transformer models, from character-level Shakespeare on a CPU to reproducing GPT-2 (124M) on multi-GPU. Upgraded from a skill originally authored by @Orchestra-Research on GitHub.

**Version:** 1.0.1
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
