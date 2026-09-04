# Getting Started

This page is for developers, contributors, and agent builders who want to inspect ChefSkills locally and run the validation suite.

## Prerequisites

- Git
- Python 3.10 or newer
- PowerShell for the wrapper script

The current validators use the Python standard library only.

## Install For GitHub Copilot

ChefSkills can be installed through GitHub CLI agent skills:

```powershell
gh skill install jeremylongworth-source/ChefSkills chef-core
```

Pin the public-preview release when reproducibility matters:

```powershell
gh skill install jeremylongworth-source/ChefSkills chef-core --agent github-copilot --scope project --pin v0.1.0-public-preview
```

See [GitHub Copilot Setup](GitHub-Copilot-Setup) for skill selection, scope guidance, and verification prompts.

## Clone

```powershell
git clone https://github.com/jeremylongworth-source/ChefSkills.git
cd ChefSkills
```

## Validate

Run the full validation suite from the repository root:

```powershell
.\scripts\validate-all.ps1
```

Expected result:

```text
All ChefSkills validation checks passed.
```

If PowerShell is unavailable, run the individual Python validators listed in the repository [README](https://github.com/jeremylongworth-source/ChefSkills/blob/main/README.md#validation).

## First Useful Read

Start with these source files:

- [README.md](https://github.com/jeremylongworth-source/ChefSkills/blob/main/README.md)
- [docs/architecture.md](https://github.com/jeremylongworth-source/ChefSkills/blob/main/docs/architecture.md)
- [docs/routing.md](https://github.com/jeremylongworth-source/ChefSkills/blob/main/docs/routing.md)
- [docs/state-model.md](https://github.com/jeremylongworth-source/ChefSkills/blob/main/docs/state-model.md)
- [evaluation/README.md](https://github.com/jeremylongworth-source/ChefSkills/blob/main/evaluation/README.md)

## First Agent Route

Use a skillset first:

- `skillsets/chef.yaml` for broad culinary reasoning
- `skillsets/recipe-development.yaml` for recipe design, adaptation, testing, and scaling

Example route:

```text
Prompt: My chicken thighs keep charring on the grill before they are cooked near the bone.
Route: chef-core, equipment-cookery, protein-cookery, food-safety, cooking-techniques
```

That route keeps equipment behavior, protein doneness, and food safety active without loading unrelated specialist skills.

## Troubleshooting

- Run commands from the repository root.
- Confirm Python is on `PATH` with `python --version`.
- If scorecard validation fails after changing reports, regenerate the summary:

```powershell
python .\scripts\summarize-scorecards.py --output .\evaluation\scorecards\summary.json
```

- If routing validation fails, check `tests/scenarios/`, `tests/expected-routing.yaml`, and `router/routing-catalog.yaml`.
