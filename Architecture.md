# Architecture

ChefSkills is a vertical specialist framework for culinary reasoning in a physical domain. It separates behavior, composition, routing, state, and evaluation so each layer can be inspected and changed independently.

## Layers

1. Skills define focused agent behavior.
2. Skillsets group skills for common work modes.
3. Router rules classify requests and select the minimum useful skills.
4. State models describe ingredients, transformations, workflow, observations, recovery actions, and safety status.
5. Evaluation fixtures, reports, scorecards, and safety gates test whether behavior should be kept, revised, split, deferred, or retired.

## Request flow

```text
user request
    |
    v
task classification -> primary skill + supporting skills
    |
    v
observed state -> mechanism -> staged intervention -> verification cues
    |
    v
food-safety gate -> answer, redirect, or conservative stop
```

The router should select the smallest useful skill chain. The state model keeps the answer grounded in what is currently observable and what the user wants to achieve.

## Source of truth

- [Skills](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills)
- [Skillsets](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skillsets)
- [Router](https://github.com/jeremylongworth-source/ChefSkills/tree/main/router)
- [State model](https://github.com/jeremylongworth-source/ChefSkills/tree/main/state)
- [Evaluation](https://github.com/jeremylongworth-source/ChefSkills/tree/main/evaluation)
- [Tests](https://github.com/jeremylongworth-source/ChefSkills/tree/main/tests)
- [Maintainer docs](https://github.com/jeremylongworth-source/ChefSkills/tree/main/docs)

## Design principles

- Build a chef reasoning system, not a recipe library.
- Keep skills atomic enough to inspect and test.
- Put reusable culinary facts in references when they improve decisions.
- Treat food safety as a gate, not a score component.
- Prefer observable cues over time-only instructions.
- Keep host-specific setup at the edge.

## Current and planned scope

Current public-alpha coverage includes foundation cooking reasoning plus sauce work, baking structure, protein cookery, fermentation, and equipment cookery.

The live-output harness is scaffolded, with external capture and scoring still pending. Michelin / fine-dining intelligence and Canadian commercial food safety are future expansion tracks, not current claims or certification systems.
