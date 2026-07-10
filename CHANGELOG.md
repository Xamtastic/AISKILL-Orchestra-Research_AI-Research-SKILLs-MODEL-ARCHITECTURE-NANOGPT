# Changelog — AISKILL-orchestra-research_ai-research-skills-NANOGPT

All notable changes to this repository are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versions follow [Semantic Versioning](https://semver.org/).

---

## [1.0.2] — 2026-07-10

### Added
- **BREAKING** (`.aiskill` spec v2.3.0): new required manifest field
  `synopsis` — a multi-paragraph, hand-authored expansion of `description`,
  feeding both `README.md`'s opening and `CARD.md`'s rendering

### Fixed
- Repo-root `README.md` and `skill/README.md` had diverged since conversion
  (generated from two different templates) — merged into one
  byte-identical README, carrying the best content from both, and fixed
  stale `MODEL-ARCHITECTURE-NANOGPT-1.0.0` filename/command references left
  over from the pre-v1.0.1 repo-naming fix

## [1.0.1] — 2026-07-10

### Fixed
- Repository renamed from `AISKILL-Orchestra-Research_AI-Research-SKILLs-MODEL-ARCHITECTURE-NANOGPT` to `AISKILL-orchestra-research_ai-research-skills-NANOGPT` — the v1.0.0 name predated the v2.2.1 spec's converted-package naming convention

## [1.0.0] — 2026-07-10

### Added
- Initial `.aiskill` v2.2.0 conversion of [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs)'s `01-model-architecture/nanogpt` skill (Agent Skills format)
- Full provenance trail: `manifest.yaml` `origin: converted` fields, README `## Origin` section
- `SYSTEM.md` verification protocol v1.0.0
- Original MIT license preserved verbatim
