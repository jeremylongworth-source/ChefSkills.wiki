# Routing And State Model

ChefSkills uses routing and state modeling so an agent can choose focused culinary behavior and reason from the current cooking situation to the desired result.

## Routing Questions

The router answers:

1. What kind of culinary task is this?
2. Which primary skill owns the decision?
3. Which supporting skills are necessary?

Source files:

- [`router/README.md`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/router/README.md)
- [`router/classification-schema.yaml`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/router/classification-schema.yaml)
- [`router/routing-catalog.yaml`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/router/routing-catalog.yaml)
- [`tests/expected-routing.yaml`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/tests/expected-routing.yaml)

## Task Classes

| Class | Meaning |
|---|---|
| `MAKE` | Create a dish, recipe, prep plan, or menu. |
| `FIX` | Diagnose and recover a dish, process, flavor, or texture problem. |
| `JUDGE` | Evaluate a recipe, substitution, plan, dish, or safety decision. |
| `PLAN` | Organize prep, shopping, workflow, timing, or service. |
| `LEARN` | Explain a technique, ingredient, mechanism, or culinary concept. |
| `ADAPT` | Modify for constraints, dietary needs, equipment, scale, or ingredient availability. |
| `PRESERVE` | Store, hold, reheat, ferment, cure, can, freeze, or assess leftovers. |

## Skill Ceiling

Use one primary skill and up to three supporting skills for ordinary requests.

Use up to five skills only when a request genuinely spans recipe design, scale, safety, workflow, and troubleshooting.

For larger work, write a brief first and stage the work.

## Safety Preflight

Activate `food-safety` when a request plausibly involves:

- raw or undercooked animal products
- time and temperature abuse
- canning, curing, fermenting, dehydration, sous vide, or vacuum storage
- allergens or medically relevant diet constraints
- vulnerable diners
- spoilage, mold, off odors, or uncertain storage

## State Model

ChefSkills treats cooking as movement from observed state to target state.

Source files:

- [`state/README.md`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/state/README.md)
- [`state/state-schema.yaml`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/state/state-schema.yaml)
- [`state/state-examples.yaml`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/state/state-examples.yaml)

## State Categories

- Ingredient state
- Heat state
- Moisture state
- Texture state
- Flavor state
- Workflow state
- Safety state

## Reasoning Pattern

1. Identify the user's goal.
2. Identify current observable state.
3. Identify target state.
4. Explain the mechanism behind the gap.
5. Choose the lowest-risk intervention.
6. Predict side effects.
7. Give verification cues.
8. Apply the safety gate before final advice.
