# Prioritization and Sequencing

Lumina should sequence work by how fast it creates trustworthy signal, not by how impressive the technical plan sounds.

## Decision Criteria

| Criterion | What it means in this initiative |
|---|---|
| User leverage | How directly the work improves verification-heavy document tasks |
| Technical confidence | How likely the team can ship and evaluate the change cleanly |
| Speed to signal | How quickly the work produces a credible go or no-go decision |
| Durability | Whether the asset keeps paying off across later model and product iterations |
| Delivery cost | Cross-functional effort including engineering, data, evaluation, and review burden |

## Sequencing Table

| Track | User leverage | Technical confidence | Speed to signal | Durability | Delivery cost | Decision |
|---|---|---|---|---|---|---|
| Query-scoped context architecture | High | High | High | High | Medium | P0 |
| Grounded answer UX | High | High | High | Medium | Medium | P0 |
| Evaluation set and reviewer operations | High | High | High | High | Low | P0 |
| PDF-first normalization | Medium | Medium | Medium | Medium | Medium | P1 |
| Fine-tuning data program | High | Medium | Low | High | High | P1 |
| Power-user reasoning display | Low | Medium | Medium | Low | Low | P2 |
| Multi-document reasoning | Medium | Low | Low | Medium | High | P3 |

## What Moves First

### P0

- Build the document structure map, figure resolution, and query-scoped context path.
- Ship citations and jump-to-source behavior in the answer experience.
- Create the eval set, reviewer workflow, and guardrail scorecard before asking for scale.

### P1

- Normalize PDF handling because it is the most likely source of ugly format-specific failures.
- Stand up the data program for fine-tuning only after the eval and architecture layers exist.

### P2 And Beyond

- Defer reasoning-display UI until the core answer is grounded and useful.
- Defer multi-document reasoning until single-document trust is defensible.

## Why Prompting Is Not The Whole Plan

Prompt work belongs in the first wave, but only as part of the architecture track. Prompt improvements help when the model already sees the right evidence. They do not fix missing figure links, weak chart extraction, or noisy context packing.

## Stop Conditions

| Condition | Decision |
|---|---|
| Architecture lift is small and citation correctness remains weak | Do not broaden scope; reassess source representation first |
| Users do not materially value grounded answers | Reduce UX surface area and keep the initiative focused on answer quality |
| Fine-tuning improves easy tasks but not contradiction-heavy tasks | Keep the investment bounded and revisit data strategy |
| PDF normalization consumes the roadmap without improving trust metrics | Tighten surface scope before continuing |

*Next: [Context Architecture Assessment ->](context-architecture-assessment.md)*
