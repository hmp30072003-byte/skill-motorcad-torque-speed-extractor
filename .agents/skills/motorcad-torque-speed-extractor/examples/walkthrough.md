# Prompt Walkthrough: Motor-CAD Parametric Torque-Speed & Efficiency Map Extractor

## Example User Prompt
> "Use `motorcad-torque-speed-extractor` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `motorcad-torque-speed-extractor` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/motorcad-torque-speed-extractor/scripts/extract_torque_speed_map.py --input .agents/skills/motorcad-torque-speed-extractor/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
