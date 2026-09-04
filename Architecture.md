# Architecture

ChefSkills is a vertical specialist framework modeled around portable Agent Skills, focused on culinary reasoning in a physical domain.

## Layers

1. Skills define focused agent behavior.
2. Skillsets group skills for common work modes.
3. Router rules classify requests and select the minimum useful skills.
4. State models describe ingredients, transformations, workflow, observations, recovery actions, and safety status.
5. Evaluation reports and scorecards validate routing and behavior.

## Source Of Truth

- Skills: [`skills/`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills)
- Skillsets: [`skillsets/`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skillsets)
- Router: [`router/`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/router)
- State model: [`state/`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/state)
- Evaluation: [`evaluation/`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/evaluation)
- Tests: [`tests/`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/tests)
- Maintainer docs: [`docs/`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/docs)

## Design Principles

- Build a chef reasoning system, not a recipe library.
- Keep skills atomic enough to inspect and test.
- Put reusable culinary facts in references when they materially improve decisions.
- Treat food safety as a gate, not a score component.
- Prefer observable cues over time-only instructions.
- Keep host-specific setup at the edge.

## Control Flow

1. A user prompt is classified by task type.
2. The router selects one primary skill and the smallest useful set of supporting skills.
3. The selected skills reason over the current cooking state, target state, constraints, and safety concerns.
4. Safety checks can block or redirect the answer.
5. Evaluation fixtures and scorecards test whether the behavior should be kept, revised, split, deferred, or retired.

## Current Versus Planned

Current public-alpha coverage includes foundation cooking reasoning plus sauce work, baking structure, protein cookery, fermentation, and equipment cookery.

Planned post-alpha work includes a live-output evaluation harness, Michelin / fine-dining intelligence, Canadian commercial food safety, and future specialist tracks after evidence and contributor feedback justify them.
