# Contributing

ChefSkills prioritizes small, reviewable culinary skill changes over bulk-generated content.

## Good Contributions

- improve a skill's decision criteria, workflow, or output contract
- add a focused reference that changes agent behavior
- add realistic scenarios with expected routing
- tighten safety guidance with cited, reviewable reasoning
- improve validators or documentation

Avoid:

- large recipe dumps
- unreviewed food-safety claims
- generic cooking advice that does not improve agent decisions
- adding a new skill when an existing skill can be improved

## Contribution Flow

1. Open or link an issue when the change affects routing, safety, evaluation scope, or a new specialist skill.
2. Keep changes small enough to review against one behavior or milestone.
3. Add or update scenarios in `tests/scenarios/` and `tests/expected-routing.yaml` when routing changes.
4. Add or update catalog cases, state examples, fixtures, reports, and scorecards when behavior expectations change.
5. Regenerate `evaluation/scorecards/summary.json` when scorecards change.
6. Update README, roadmap, changelog, or release notes when public expectations change.
7. Run validation before opening the pull request.

## Validation

```powershell
.\scripts\validate-all.ps1
```

The GitHub Actions workflow runs the same validation suite on pushes and pull requests.

## Issue Templates

Use the closest issue form:

- routing bug
- skill proposal
- food-safety concern
- evaluation fixture

Issue templates are stored under [`.github/ISSUE_TEMPLATE/`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/.github/ISSUE_TEMPLATE).

## Pull Requests

Pull requests should explain:

- what behavior changed
- what files changed
- whether routing changed
- whether safety-sensitive guidance changed
- whether source checks are needed
- whether evaluation fixtures, reports, or scorecards changed
- validation evidence

Source file: [`CONTRIBUTING.md`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/CONTRIBUTING.md)
