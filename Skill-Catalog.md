# Skill Catalog

ChefSkills `v0.1.0-public-preview` includes thirteen culinary skills and two skillsets.

## Skillsets

| Skillset | Purpose |
|---|---|
| `chef` | Full culinary specialist skillset for cooking, recipe development, troubleshooting, substitution, scaling, and safety-aware kitchen reasoning. |
| `recipe-development` | Focused skillset for creating, adapting, testing, and scaling recipes with ingredient reasoning and safety review. |

## Foundation Skills

| Skill | Purpose |
|---|---|
| `chef-core` | Core culinary specialist behavior for broad cooking, recipe, menu, prep, troubleshooting, adaptation, and planning requests. |
| `culinary-reasoning` | Diagnose culinary mechanisms and choose interventions for troubleshooting, sensory analysis, technique tradeoffs, and recovery. |
| `ingredient-knowledge` | Reason about ingredient properties, functions, flavor roles, storage, and cooking behavior. |
| `cooking-techniques` | Select and explain techniques, heat control, process sequence, doneness cues, and failure points. |
| `ingredient-substitution` | Evaluate substitutions by function, flavor, texture, chemistry, dietary constraint, and side effects. |
| `recipe-development` | Create, refine, test, and adapt recipes with quantities, sequence, cues, constraints, and iteration notes. |
| `recipe-scaling` | Scale recipes across portions, equipment, timing, heat transfer, seasoning, and service workflow. |
| `food-safety` | Evaluate hazards and give conservative handling, cooking, storage, reheating, preservation, allergen, and discard guidance. |

## Specialist Skills

| Skill | Purpose |
|---|---|
| `sauce-work` | Diagnose, build, finish, scale, and recover sauces through emulsion, reduction, starch, fat, acid, texture, and service cues. |
| `baking-structure` | Diagnose and design baked-good structure through gluten, starch, hydration, binders, leavening, fat, mixing, pan geometry, and doneness cues. |
| `protein-cookery` | Guide meat, poultry, seafood, egg, and plant-protein cookery through doneness, carryover, searing, braising, moisture, resting, and safety-aware quality tradeoffs. |
| `fermentation` | Plan, evaluate, troubleshoot, and safety-gate home fermentation for vegetables, sauces, kombucha, brines, pH, salt, temperature, gas, spoilage, and storage. |
| `equipment-cookery` | Plan, adapt, troubleshoot, and safety-gate cooking around equipment, appliances, vessels, heat transfer, capacity, airflow, pressure, microwaves, slow cookers, and tool substitutions. |

## Skill Quality Bar

Each skill should have:

- frontmatter with `name`, `description`, and `license`
- a focused core workflow
- an output contract or deliverable shape
- at least one reference file
- OpenAI agent metadata in `agents/openai.yaml`
- routing, state, fixture, report, and scorecard updates when behavior changes

See [Contributing](Contributing) for the review workflow.
