---
id: EVAL-PROCEDURE
title: Review procedure — running a review or consulting the guidance
type: process
topics: [review, procedure, evaluation, consulting, agents]
status: active
updated: 2026-11-29
---

# Review procedure

The steps for reviewing an existing design against this knowledge base, or for consulting it while planning a new one. It is written for a person or an agent and assumes no particular model, tool or harness. One pass produces one review (or one consultation) and stops; it does not start improvement loops, and it does not modify product code unless the requester asks.

This document gives the order of work. The knowledge it draws on stays where it is defined: what each method can verify in [`methods.md`](methods.md), levels and severity in [`../rubric/scoring.md`](../rubric/scoring.md), the output format in [`review-template.md`](review-template.md), and how to find documents in [`retrieval-guide.md`](retrieval-guide.md).

## Reach the repository first

Read this repository by whichever route is available, and record the route in the review's scope section:

- a Git checkout;
- GitHub, file by file, with no checkout (see [`retrieval-guide.md`](retrieval-guide.md#from-github-without-a-checkout));
- an OpenViking resource of this repository (see [`../integration/openviking.md`](../integration/openviking.md)).

If none is available, say so and stop. Do not substitute guidance from memory for retrieved guidance; memory may be used only to phrase search queries.

When reading a processed copy rather than Git, run the staleness check in the retrieval guide. If freshness cannot be determined, record that limitation and continue with the source you have.

If interactive inspection tools are unavailable, limit the review to the evidence supplied and record the untested behavior.

## Workflow

### 1. Identify the product, users, and primary tasks
Ask or infer from the material: what the product is, who uses it, and the 2–5 primary tasks. If the requester gave none, state your assumption explicitly.

### 2. Identify supported device classes and input modalities
Which of mobile (compact touch), tablet/intermediate, desktop (expanded pointer+keyboard) are supported? Is it installable (PWA)? Which inputs: touch, pointer, keyboard, assistive technology? Never infer input from viewport width.

### 3. Establish scope and method
Determine what evidence you have: **screenshots** (which viewports), **interactive prototype**, **running application** (device/browser/network/AT), **source code**, **automated test output**, **user research**. Read [`methods.md`](methods.md) and write down what this method **cannot** verify. This list goes into the review verbatim.

### 4. Retrieve shared principles and applicable rubric criteria
Retrieve the [`../rubric/dimensions.md`](../rubric/dimensions.md) sections for the dimensions in scope (usually all ten, but read only the `## D-xx` sections you need) and [`../rubric/scoring.md`](../rubric/scoring.md) §1–§5. Retrieve the 2–4 principles most relevant to the primary tasks (`principles/P-xx-*.md`).

### 5. Retrieve relevant patterns and evidence
For each screen or flow under review, name the design problems in plain words (not component names), then retrieve 3–6 patterns as described in [`retrieval-guide.md`](retrieval-guide.md). Follow each pattern's `related:` links only when needed. Read the *Evidence* and *Exceptions and failure modes* sections; note each source's evidence class (E1–E5) because it determines how strongly you may word a finding.

### 6. Inspect the artifact
Work through the primary tasks on each in-scope device context. For each pattern retrieved, answer its *Evaluation questions* that your method can answer; skip and record the rest as untested. Capture concrete observations: location, viewport, input, what happened.

### 7. Evaluate mobile and desktop behaviors
Score each in-scope dimension **per device context** using the behavioral anchors. Score to the worst-affected primary task. Record confidence (high/medium/low) and use `insufficient evidence` or `N/A` where honest.

### 8. Examine responsive transitions and PWA behavior
Within the supported device scope, inspect responsive transitions across the relevant viewport classes (compact < 600, medium 600–839, expanded 840–1199, large 1200–1599, extra-large ≥ 1600 CSS px). With a running app and suitable tools, rotate, switch input where possible, test browser back, reload, deep link, and offline behavior. If installable and installation is within the authorized scope, test standalone display mode. Prototypes establish only the behaviors they simulate. Record unavailable or out-of-scope checks as untested.

### 9. Check objective quality gates
From [`../rubric/quality-gates.md`](../rubric/quality-gates.md), check the gates your method can verify. Report each as `pass`, `fail`, or `not verified` with the method. Never report `pass` from an automated check alone for gates marked manual or AT.

### 10. Produce the review
Use [`review-template.md`](review-template.md) exactly. Blocking conditions first. Findings ordered by severity. Each finding has separate **Observed** and **Inferred** lines, a confidence, and at least one pattern or principle citation with the evidence class of its key source. Recommendations are specific. Include alternatives where the knowledge base documents a genuine tradeoff. End with limitations and the sources applied.

## Rules of claim

These apply to every finding, in addition to the per-method limits in [`methods.md`](methods.md#rules-of-claim).

- **Verified** = you exercised it (running app, AT, measurement). **Likely concern** = inferred from static evidence or source. **Untested** = could not be examined. Label every finding with one of these.
- A screenshot review never verifies keyboard access, screen-reader behavior, performance, back behavior, or task completion. Say so.
- Do not universalize platform conventions: Apple HIG and Material are E3 and apply to their platforms; WCAG is the standard; this repository's recommended thresholds are labeled as such.
- Quote thresholds and units from the retrieved knowledge base, including exceptions and platform applicability. Do not treat remembered figures as current requirements or mix CSS px, pt, and dp.
- When the knowledge base records a disagreement or tradeoff, present both sides; do not force a verdict the evidence does not support.
- Real-user testing outranks this review. Recommend it where the stakes justify it, and never claim the review substitutes for it.

## Consulting mode (planning a new interface)

When asked for guidance rather than a review: run steps 1–2 and 5, then answer with the retrieved patterns' *Recommendation* and *Alternatives and tradeoffs*, citing pattern IDs and evidence classes. Flag any platform-specific guidance as such. Do not produce scores.

## As one voice among several reviewers

The output format is self-contained (scope, per-context results, findings with evidence, limitations), so a review can be one voice in a multi-reviewer design review without depending on any particular council, model, or provider. Do not assume other reviewers exist.
