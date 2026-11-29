---
id: ADR-002
title: The review procedure lives in this repository
type: decision
status: accepted
updated: 2026-11-29
---

# ADR-002: The review procedure lives in this repository

## Context

From the first version, the steps for running a review were packaged as a separate agent skill, `web-app-ux-review`, installed outside this repository: first in one harness's skill directory, then as an OpenViking skill. This repository held the knowledge, the methods, the scoring and the output template. The skill held the order of work and several rules of claim.

The split had three observed costs:

- The `verified` / `likely concern` / `untested` labels were defined only in the skill, although [`evaluation/review-template.md`](../../evaluation/review-template.md) requires one on every finding. The notes at the end of [`examples/reviews/EX-01-mobile-signup-form.md`](../../examples/reviews/EX-01-mobile-signup-form.md) record this.
- The skill carried its own copy of the scenario-to-identifier table. It drifted from [`examples/scenarios.md`](../../examples/scenarios.md): `QG-020` in the skill against `QG-020a` here, for EX-02.
- An agent working in a harness where the skill was not installed had the knowledge base but no procedure for using it.

## Decisions

1. **The procedure is a document in this repository**, [`evaluation/review-procedure.md`](../../evaluation/review-procedure.md), under the same validation and review process as everything else.
2. **A harness skill, where one is wanted, is a trigger and a pointer**: a description that matches UX review requests and a link to the procedure. It does not copy the steps, the rules of claim or any identifier table.
3. **The procedure requires no particular access route.** A checkout, GitHub file by file, and an OpenViking resource are all acceptable, and the review records which was used.

## Consequences

- Changes to the procedure arrive as pull requests and are checked by `scripts/validate.py`.
- The skill's copy of the scenario table is dropped. `examples/scenarios.md` is the only copy.
- Existing installations of the skill should be reduced to a pointer or removed. That happens outside this repository.

## Alternatives considered

- **Keep the skill as the procedure's home and install it in every harness.** One step to load inside a harness, but the installation repeats per harness and per machine, and the copies drift as recorded above.
- **Ship a skill file inside this repository** (for example under `.agents/skills/`). Project skill directories load for agents working in this repository, while reviews are run from the product repositories being reviewed, so the trigger would not fire where it is needed.
