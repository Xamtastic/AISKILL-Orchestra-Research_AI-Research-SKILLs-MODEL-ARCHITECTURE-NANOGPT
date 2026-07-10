# AISKILL-orchestra-research_ai-research-skills-NANOGPT

**nanoGPT - Minimalist GPT Training** — Educational GPT implementation guide (~300 lines) for training and fine-tuning nanoGPT-style transformer models, from character-level Shakespeare on a CPU to reproducing GPT-2 (124M) on multi-GPU.

An educational ~300-line guide for training and fine-tuning nanoGPT-style transformer models, spanning character-level Shakespeare on a single CPU up to reproducing GPT-2 (124M) across multiple GPUs — workflows, configs, and troubleshooting for karpathy/nanoGPT, not a bundled copy of it.

Reach for this whenever someone wants to actually train or fine-tune a small-to-mid-size GPT model hands-on, for learning purposes or for a genuine small-scale training run, rather than just reading about transformers in the abstract.

Preserves the original MIT license from Orchestra-Research/AI-Research-SKILLs unchanged, and carries the same SYSTEM.md external-registry verification as every other package in this ecosystem.

| | |
|---|---|
| Version | `1.0.2` |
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

1. Download `NANOGPT-1.0.2.aiskill` from the [Releases](https://github.com/Xamtastic/AISKILL-orchestra-research_ai-research-skills-NANOGPT/releases) page
2. Give your AI agent the skill package and a training goal, e.g.:

```
Using the Skill Package at /path/to/NANOGPT-1.0.2.aiskill,
train a small character-level GPT on Shakespeare.
```

---

## Inputs

No structured input file — text data to train/fine-tune on (path or description), plus a target config (CPU/Shakespeare vs. multi-GPU/GPT-2 scale). See `SKILL.md`'s Common Workflows section.

---

## Output

A trained/fine-tuned model checkpoint plus sample generations, per the workflow followed (`sample.py --out_dir=...`). Training artifacts land in `out*/` directories per nanoGPT's own convention.

---

## Skill Archive Contents

```
NANOGPT-1.0.2.aiskill  (ZIP archive)
├── manifest.yaml          # identity & metadata
├── SYSTEM.md              # verification protocol (invariant)
├── SKILL.md               # AI entry point — workflows, configs, troubleshooting
├── README.md              # this file — byte-identical to the repo-root copy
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
git clone https://github.com/Xamtastic/AISKILL-orchestra-research_ai-research-skills-NANOGPT.git
cd AISKILL-orchestra-research_ai-research-skills-NANOGPT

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
git commit -m "feat: NANOGPT v[NEW-VERSION]"
git push origin main
git tag v[NEW-VERSION]
git push origin v[NEW-VERSION]
gh release create v[NEW-VERSION] dist/NANOGPT-[NEW-VERSION].aiskill \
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
For questions or issues with this conversion, open an issue on [GitHub](https://github.com/Xamtastic/AISKILL-orchestra-research_ai-research-skills-NANOGPT). For questions about the original skill content, see the [original repository](Orchestra-Research/AI-Research-SKILLs).
