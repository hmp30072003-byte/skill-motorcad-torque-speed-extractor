# Motor-CAD Parametric Torque-Speed & Efficiency Map Extractor

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**ANSYS CAE** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Downstream vehicle drive-cycle simulators require standardized torque-speed efficiency maps with MTPA and flux-weakening envelopes.

## Engineering Context
Extracts speed-torque grid points, computes copper/core/mechanical losses, locates peak efficiency islands, and exports JSON/CSV lookup tables.

Key integrated APIs and concepts:
- `ansys.motorcad.core`
- `calc_efficiency_map`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/motorcad-torque-speed-extractor/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/extract_torque_speed_map.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (ansys.motorcad.core, calc_efficiency_map)"]
    M --> O["Structured Artifacts (efficiency_map.json, efficiency_grid.csv)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/motorcad-torque-speed-extractor` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/motorcad-torque-speed-extractor ~/.gemini/antigravity/skills/motorcad-torque-speed-extractor
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/motorcad-torque-speed-extractor .claude/skills/motorcad-torque-speed-extractor
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/motorcad-torque-speed-extractor ~/.codex/skills/motorcad-torque-speed-extractor
```

## Usage Example

```bash
python .agents/skills/motorcad-torque-speed-extractor/scripts/extract_torque_speed_map.py --input .agents/skills/motorcad-torque-speed-extractor/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/motorcad-torque-speed-extractor/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/motorcad-torque-speed-extractor/scripts/extract_torque_speed_map.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/motorcad-torque-speed-extractor/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/motorcad-torque-speed-extractor/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
