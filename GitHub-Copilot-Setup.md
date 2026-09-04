# GitHub Copilot Setup

ChefSkills is available as a GitHub CLI agent-skills source for GitHub Copilot.

The repository uses the standard discovery layout:

```text
skills/<skill-name>/SKILL.md
```

That means `gh skill install` installs individual ChefSkills skill packages from the repository.

## Preview

Preview a skill before installing it:

```powershell
gh skill preview jeremylongworth-source/ChefSkills chef-core
```

Preview a pinned release:

```powershell
gh skill preview jeremylongworth-source/ChefSkills chef-core@v0.1.0-public-preview
```

## Install

Install `chef-core` for GitHub Copilot at project scope:

```powershell
gh skill install jeremylongworth-source/ChefSkills chef-core
```

Pin the public-preview release when reproducibility matters:

```powershell
gh skill install jeremylongworth-source/ChefSkills chef-core --agent github-copilot --scope project --pin v0.1.0-public-preview
```

Install the food-safety skill:

```powershell
gh skill install jeremylongworth-source/ChefSkills food-safety --agent github-copilot --scope project --pin v0.1.0-public-preview
```

Install a specialist skill:

```powershell
gh skill install jeremylongworth-source/ChefSkills equipment-cookery --agent github-copilot --scope project --pin v0.1.0-public-preview
```

## Skill Selection

For broad culinary use, start with:

- `chef-core`
- `culinary-reasoning`
- `ingredient-knowledge`
- `cooking-techniques`
- `food-safety`

Add specialist skills only when the project needs them:

- `sauce-work`
- `baking-structure`
- `protein-cookery`
- `fermentation`
- `equipment-cookery`

## Skillsets Versus Skills

`gh skill install` installs atomic skill folders from `skills/`.

ChefSkills also has YAML skillsets under `skillsets/`, but those are repository composition files and are not installed by `gh skill install`.

## Verify

After install, ask Copilot to use the installed skill on a narrow cooking task:

```text
Use the ChefSkills chef-core skill to reason through why my pan sauce split and how to recover it safely.
```

The response should identify the current state, target state, likely mechanism, staged intervention, stop cues, side effects, and food-safety gate.
