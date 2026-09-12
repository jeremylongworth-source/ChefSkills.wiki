# Release And Roadmap

ChefSkills is public alpha software. The current GitHub skill-install distribution is [`v0.1.0-public-preview`](https://github.com/jeremylongworth-source/ChefSkills/releases/tag/v0.1.0-public-preview); the initial public alpha prerelease is [`v0.1.0-alpha`](https://github.com/jeremylongworth-source/ChefSkills/releases/tag/v0.1.0-alpha).

Roadmap source: [`docs/open-source-roadmap.md`](https://github.com/jeremylongworth-source/ChefSkills/blob/main/docs/open-source-roadmap.md)

## Current state

- Repository visibility: public
- Default branch: `main`
- Local and GitHub Actions validation: passing
- Evidence: 9 reports, 38 evaluated fixtures, 0 blockers
- Evidence caveat: before/after outputs are medium-confidence local reviewer simulations
- Live-output status: harness scaffold and first pending foundation packet are complete; raw capture and scoring remain next

## Completed public-alpha gates

- foundation and specialist skill validation
- evaluation caveat labeling and evidence-confidence decision
- GitHub Actions validation
- issue forms and pull request template
- publication and repository-settings audits
- GitHub prerelease and public launch check
- GitHub Copilot skill-install documentation and public-preview distribution
- live-output harness scaffold and first pending foundation packet

## Next work sequence

1. Capture the pending foundation packet in an intentionally clean external host.
2. Preserve and hash baseline and ChefSkills outputs without editing them.
3. Review and score the outputs, including the food-safety hard gate.
4. Compare rerun variance before making stronger evidence claims.
5. Use outside issue and pull request feedback to select the next specialist track.

## Future expansion tracks

### Michelin / Fine-Dining Intelligence

Use public Michelin Guide concepts as one lens for fine-dining analysis. Candidate work includes `fine-dining-evaluation`, `menu-competition-analysis`, `dish-refinement`, and `restaurant-readiness`.

Guardrails: no star prediction, guarantee, certification, affiliation, endorsement, or implied inspector judgment.

### Canadian Commercial Food Safety

Add Canada-specific commercial food-safety reasoning for sanitation, cross-contamination, allergens, cooling, reheating, holding, storage, traceability, recalls, and preventive controls. Candidate work includes `canadian-commercial-food-safety`, `food-premises-readiness`, `allergen-cross-contact-controls`, and `preventive-control-plan-support`.

Guardrails: preserve federal, provincial, territorial, regional, and municipal boundaries; require current official sources; and refuse compliance certification.

Both tracks remain proposals until evidence, scope, and contributor feedback justify implementation.
