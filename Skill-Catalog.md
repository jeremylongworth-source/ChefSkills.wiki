# Skill Catalog

The `v0.1.0-public-preview` distribution contains 13 atomic skills and 2 YAML skillsets.

## Skillsets

| Skillset | Use it for |
|---|---|
| `chef` | Broad cooking, recipe development, troubleshooting, substitution, scaling, planning, and safety-aware reasoning |
| `recipe-development` | Creating, adapting, testing, and scaling recipes |

Source: [`skillsets/`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skillsets)

## Foundation skills

| Skill | Use it for |
|---|---|
| [`chef-core`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/chef-core) | Broad culinary specialist behavior |
| [`culinary-reasoning`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/culinary-reasoning) | Mechanism-based diagnosis and recovery |
| [`ingredient-knowledge`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/ingredient-knowledge) | Ingredient roles, properties, storage, and behavior |
| [`cooking-techniques`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/cooking-techniques) | Technique selection, heat control, sequence, and failure points |
| [`ingredient-substitution`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/ingredient-substitution) | Functional substitutions and side effects |
| [`recipe-development`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/recipe-development) | Recipe creation, refinement, testing, and adaptation |
| [`recipe-scaling`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/recipe-scaling) | Portions, vessels, heat transfer, seasoning, and service workflow |
| [`food-safety`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/food-safety) | Hazards, handling, storage, preservation, allergens, and discard guidance |

## Specialist skills

| Skill | Use it for |
|---|---|
| [`sauce-work`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/sauce-work) | Emulsions, reductions, starch, finishing, scaling, and recovery |
| [`baking-structure`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/baking-structure) | Gluten, starch, hydration, binders, leavening, pan geometry, and crumb |
| [`protein-cookery`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/protein-cookery) | Doneness, carryover, moisture, searing, braising, and safety-aware quality tradeoffs |
| [`fermentation`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/fermentation) | Brines, salt, pH, gas, spoilage, storage, and home-fermentation boundaries |
| [`equipment-cookery`](https://github.com/jeremylongworth-source/ChefSkills/tree/main/skills/equipment-cookery) | Appliances, vessels, capacity, airflow, pressure, heat transfer, and substitutions |

## Selection rule

Start with one primary skill and add only the supporting skills needed by the request. Activate `food-safety` whenever the request plausibly involves raw or undercooked animal products, time-temperature handling, preservation, fermentation, allergens, vulnerable diners, spoilage, equipment hazards, or regulated food service.

## Skill quality bar

Each skill should have focused frontmatter, a clear workflow, an output contract, at least one reference file, and OpenAI agent metadata. Routing, state, fixture, report, and scorecard updates are expected when behavior changes.

See [Contributing](Contributing) for the review workflow.
