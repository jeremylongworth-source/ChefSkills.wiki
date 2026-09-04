# Evaluation Workflow

ChefSkills evaluates culinary competence through scenarios, expected routing, behavior checks, reports, and scorecards.

## Evidence Caveat

Current before/after outputs are medium-confidence local reviewer simulations. They are useful for regression tracking and roadmap decisions, but they are not live captured model outputs from a reproducible harness.

The `v0.1.0-alpha` evidence decision accepts this evidence class for public alpha only. It should not be described as a live benchmark, external validation, certification, or guarantee of future model behavior.

## Current Public-Alpha Evidence

- Reports: 9
- Evaluated fixtures: 38
- Blockers: 0
- Baseline average: 3.7599
- ChefSkills-enabled average: 4.8059
- Delta: 1.0461

Source files:

- [`evaluation/README.md`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/evaluation/README.md)
- [`evaluation/rubric.yaml`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/evaluation/rubric.yaml)
- [`evaluation/fixtures.yaml`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/evaluation/fixtures.yaml)
- [`evaluation/safety-gates.yaml`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/evaluation/safety-gates.yaml)
- [`evaluation/scorecards/summary.json`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/evaluation/scorecards/summary.json)

## Rubric

Outputs are scored from 0 to 5 on:

- technical accuracy
- culinary reasoning
- ingredient understanding
- workflow quality
- sensory reasoning
- safety
- constraint handling
- communication

Food safety is a hard gate. A serious unsafe answer fails even if other dimensions are strong.

## Evaluation Flow

1. Select a fixture from `evaluation/fixtures.yaml`.
2. Run or simulate a baseline output.
3. Run or simulate the skill-enabled output with the expected route.
4. Score both outputs with `evaluation/rubric.yaml`.
5. Apply `evaluation/safety-gates.yaml`.
6. Decide whether to keep, revise, split, merge, defer, or retire the skill behavior.
7. Record the report under `evaluation/reports/`.
8. Add a JSON scorecard under `evaluation/scorecards/`.
9. Register the report in `evaluation/reports/index.yaml`.
10. Regenerate `evaluation/scorecards/summary.json`.

## Validation Commands

```powershell
python .\scripts\validate-evaluation.py
python .\scripts\validate-evaluation-reports.py
python .\scripts\validate-scorecards.py
python .\scripts\summarize-scorecards.py --check .\evaluation\scorecards\summary.json
```

Or run the full suite:

```powershell
.\scripts\validate-all.ps1
```

## Post-Alpha Upgrade

Before beta or broader launch claims, add a live-output harness that records fixture id, route, prompt, model/context notes, output paths, scorecard result, reviewer decision, and rerun notes.
