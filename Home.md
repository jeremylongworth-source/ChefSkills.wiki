# ChefSkills Wiki

ChefSkills is an open-source culinary Agent Skills framework for building AI agents that reason about cooking, ingredients, techniques, routing, state, safety, and evaluation.

The current public release is [`v0.1.0-public-preview`](https://github.com/jeremylongworth-source/ChefSkills/releases/tag/v0.1.0-public-preview). The initial public alpha prerelease is [`v0.1.0-alpha`](https://github.com/jeremylongworth-source/ChefSkills/releases/tag/v0.1.0-alpha).

Repository: [github.com/jeremylongworth-source/ChefSkills](https://github.com/jeremylongworth-source/ChefSkills)

## Choose a path

| You want to... | Start here |
|---|---|
| Install a skill for GitHub Copilot | [GitHub Copilot Setup](GitHub-Copilot-Setup) |
| Clone the repository and run checks | [Getting Started](Getting-Started) |
| Understand the framework | [Architecture](Architecture) |
| Choose a skill or route a request | [Skill Catalog](Skill-Catalog) and [Routing and State Model](Routing-and-State-Model) |
| Review evidence and scoring | [Evaluation Workflow](Evaluation-Workflow) |
| Review safety boundaries and source use | [Safety and Source Checks](Safety-and-Source-Checks) |
| Propose or review a change | [Contributing](Contributing) |
| Maintain releases and repository controls | [Maintainer Operations](Maintainer-Operations) |

## At a glance

ChefSkills separates culinary behavior into five layers:

- focused skills under `skills/`
- YAML composition manifests under `skillsets/`
- routing rules under `router/`
- cooking-state concepts under `state/`
- scenarios, reports, scorecards, and safety gates under `evaluation/`

The project is a behavior framework, not a recipe corpus. Its purpose is to make culinary AI more inspectable, easier to test, and clearer about uncertainty.

## Current evidence

The repository currently contains 9 evaluation reports covering 38 fixtures with no recorded blockers. These before/after outputs are medium-confidence local reviewer simulations. They are useful for regression tracking, but they are not live benchmark results, external validation, certification, or a guarantee of future model behavior.

A provider-neutral live-output harness is available. The first foundation smoke packet is pending external capture and scoring; see [Evaluation Workflow](Evaluation-Workflow).

## Boundaries

Food safety is a hard gate. ChefSkills does not certify legal, medical, regulatory, commercial-kitchen, allergen, nutrition, or food-safety compliance. Safety-sensitive work requires current authoritative sources, conservative uncertainty handling, and escalation to the relevant authority or qualified professional when appropriate.

## Start with one test case

Use [Getting Started](Getting-Started) to walk through a pancake batch-scaling fixture or an allergy contradiction. Both are case files you can read and compare against an agent’s output.

The roadmap retains [Michelin / fine-dining analysis](https://github.com/jeremylongworth-source/ChefSkills/blob/main/docs/open-source-roadmap.md#michelin--fine-dining-intelligence) and [Canadian commercial food-safety research](https://github.com/jeremylongworth-source/ChefSkills/blob/main/docs/open-source-roadmap.md#canadian-commercial-food-safety) as scoped proposals. ChefSkills does not offer Michelin affiliation, star predictions, or food-safety certification.

## Support ChefSkills

Help fund the less visible work that makes culinary agents easier to trust: better failure scenarios, independently captured comparisons, and clear source and safety guidance. [Sponsor ChefSkills development](https://github.com/sponsors/jeremylongworth-source) through GitHub Sponsors.

## Reference map

- [Repository README](https://github.com/jeremylongworth-source/ChefSkills#readme)
- [Architecture source](https://github.com/jeremylongworth-source/ChefSkills/blob/main/docs/architecture.md)
- [Evaluation source](https://github.com/jeremylongworth-source/ChefSkills/tree/main/evaluation)
- [Open-source roadmap](https://github.com/jeremylongworth-source/ChefSkills/blob/main/docs/open-source-roadmap.md)
- [Latest release](https://github.com/jeremylongworth-source/ChefSkills/releases/tag/v0.1.0-public-preview)
