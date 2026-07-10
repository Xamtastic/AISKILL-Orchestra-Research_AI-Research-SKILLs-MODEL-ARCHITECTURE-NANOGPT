# AISKILL-Orchestra-Research_AI-Research-SKILLs-MODEL-ARCHITECTURE-NANOGPT

**nanoGPT - Minimalist GPT Training** — Educational GPT implementation guide (~300 lines) for training and fine-tuning nanoGPT-style transformer models, from character-level Shakespeare on a CPU to reproducing GPT-2 (124M) on multi-GPU.

| | |
|---|---|
| Version | `1.0.0` |
| License | `MIT` |
| Author | Xamtastic |
| Homepage | https://openaiskillpackage.com/ |
| Spec | [Open AI Skill Package Specification](https://openaiskillpackage.com/) |

---

## What This Skill Does

Educational GPT implementation guide (~300 lines) for training and fine-tuning nanoGPT-style transformer models, from character-level Shakespeare on a CPU to reproducing GPT-2 (124M) on multi-GPU. Upgraded from a skill originally authored by [@Orchestra-Research](https://github.com/Orchestra-Research) on GitHub — see **Origin** below for the full provenance trail.

---

## Prerequisites

- Python 3.8+
- `pip install torch numpy transformers datasets tiktoken wandb tqdm`
- The [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT) source repository (this skill is a guide to using it, not a bundled copy of it)

---

## Quick Start

1. Download `MODEL-ARCHITECTURE-NANOGPT-1.0.0.aiskill` from the [Releases](https://github.com/Xamtastic/AISKILL-Orchestra-Research_AI-Research-SKILLs-MODEL-ARCHITECTURE-NANOGPT/releases) page
2. Give your AI agent the following prompt:

```
Using the Skill Package at /path/to/MODEL-ARCHITECTURE-NANOGPT-1.0.0.aiskill,
[describe what you want the skill to do]
```

---

## Skill Archive Contents

```
MODEL-ARCHITECTURE-NANOGPT-1.0.0.aiskill  (ZIP archive)
├── manifest.yaml          # identity & metadata
├── SYSTEM.md              # verification protocol (invariant)
├── SKILL.md               # AI entry point — workflows, configs, troubleshooting
├── README.md              # this file (skill-level)
├── CHANGELOG.md           # version history
├── LICENSE.txt            # MIT (original author's license, preserved)
├── checksums.yaml         # SHA-256 integrity hashes
└── assets/
    └── references/
        ├── architecture.md
        ├── data.md
        └── training.md
```

---

## Origin

This package is a **converted** skill — not originally authored for the `.aiskill` format. Converted per the `.aiskill` v2.2.0 spec's [provenance rules](https://openaiskillpackage.com/#provenance):

- **Original repository:** [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs)
- **Original skill path:** `01-model-architecture/nanogpt`
- **Converted:** 2026-07-10
- **Original license:** MIT (preserved unchanged, not re-licensed)

The `.aiskill`-specific files (`manifest.yaml`, `SYSTEM.md`, this README's packaging sections, `checksums.yaml`) were added during conversion. The skill's actual instructions (`SKILL.md`) and reference material are the original author's content, unmodified beyond format conversion (YAML frontmatter → `manifest.yaml`, directory renames per the mapping in `manifest.yaml`'s `source_*` fields).

---

## Development Workflow

To modify and repackage this skill:

```bash
# 1. Clone the source
git clone https://github.com/Xamtastic/AISKILL-Orchestra-Research_AI-Research-SKILLs-MODEL-ARCHITECTURE-NANOGPT.git
cd AISKILL-Orchestra-Research_AI-Research-SKILLs-MODEL-ARCHITECTURE-NANOGPT

# 2. Edit skill files in skill/
#    - skill/SKILL.md       — execution instructions
#    - skill/assets/        — scripts, references, templates

# 3. Run tests, if any (must pass before packaging)
python3 -m pytest skill/assets/tests/ -v

# 4. Package
python3 skill/assets/scripts/pack.py \
  --skill-dir skill/ \
  --dist-dir dist/

# 5. Bump version in skill/manifest.yaml, update skill/CHANGELOG.md

# 6. Commit, tag, and release
git add -A
git commit -m "feat: MODEL-ARCHITECTURE-NANOGPT v[NEW-VERSION]"
git push origin main
git tag v[NEW-VERSION]
git push origin v[NEW-VERSION]
gh release create v[NEW-VERSION] dist/MODEL-ARCHITECTURE-NANOGPT-[NEW-VERSION].aiskill \
  --title "v[NEW-VERSION]" --notes "..."
```

---

## Version History

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

---

## License

MIT — original license from [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs), preserved unchanged. See [LICENSE](LICENSE).

---

## Contact

**Xamtastic**
For questions or issues with this conversion, open an issue on [GitHub](https://github.com/Xamtastic/AISKILL-Orchestra-Research_AI-Research-SKILLs-MODEL-ARCHITECTURE-NANOGPT). For questions about the original skill content, see the [original repository](Orchestra-Research/AI-Research-SKILLs).
