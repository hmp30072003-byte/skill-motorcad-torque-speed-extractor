---
name: motorcad-torque-speed-extractor
description: "Motor-CAD Parametric Torque-Speed & Efficiency Map Extractor. Use when the user asks to automate motor-cad parametric torque-speed & efficiency map extractor, run ansys cae workflows (ansys.motorcad.core, calc_efficiency_map), or generate validated engineering outputs (efficiency_map.json, efficiency_grid.csv)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: ansys_cae
  author: hmp30072003-byte
  version: "1.0.0"
---

# Motor-CAD Parametric Torque-Speed & Efficiency Map Extractor

## Purpose
Downstream vehicle drive-cycle simulators require standardized torque-speed efficiency maps with MTPA and flux-weakening envelopes.

## Engineering Context
Extracts speed-torque grid points, computes copper/core/mechanical losses, locates peak efficiency islands, and exports JSON/CSV lookup tables.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `extract_torque_speed_map.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/extract_torque_speed_map.py`

| Flag | Description |
| --- | --- |
| `--spec` | CLI parameter for `extract_torque_speed_map.py` |
| `--max-rpm` | CLI parameter for `extract_torque_speed_map.py` |
| `--vdc` | CLI parameter for `extract_torque_speed_map.py` |
| `--dry-run` | CLI parameter for `extract_torque_speed_map.py` |
| `--output` | CLI parameter for `extract_torque_speed_map.py` |

Example invocation:
```bash
python .agents/skills/motorcad-torque-speed-extractor/scripts/extract_torque_speed_map.py --input .agents/skills/motorcad-torque-speed-extractor/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `efficiency_map.json`
- `efficiency_grid.csv`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
