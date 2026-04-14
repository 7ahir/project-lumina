# Epic Hypotheses

Each Lumina epic is framed as an operational bet with an explicit decision rule.

## Epic 1: Context Architecture

**Hypothesis:** If Microsoft 365 Copilot receives a document structure map, query-scoped evidence, and resolved figure or table references, grounded answer quality on the core cross-modal slice will improve enough to justify limited preview without relying on fine-tuning first.

| Item | Detail |
|---|---|
| Why it matters | This is the cheapest path to a meaningful first lift and the foundation for every later model investment |
| First experiment | Compare baseline answers versus structure-mapped, query-scoped answers on the Lumina Eval Set |
| Decision rule | Continue if grounded answer quality and citation correctness improve together without unacceptable latency |
| Stop rule | If the answer still misses the right evidence, revisit source representation before expanding scope |

## Epic 2: Grounded Answer Experience

**Hypothesis:** If Lumina cites the exact figure or table used in the answer and lets users jump to the source, verification time and re-query behavior will improve even before broader model gains arrive.

| Item | Detail |
|---|---|
| Why it matters | Trust is built by fast verification, not by longer explanations |
| First experiment | Test cited answers against uncited answers in moderated tasks and a limited preview |
| Decision rule | Continue if users verify faster and re-query less without higher confusion |
| Stop rule | If users ignore or distrust citations, simplify the grounding UI before investing further |

## Epic 3: Fine-Tuning Data Program

**Hypothesis:** If hard slices remain weak after architecture improvements, a targeted fine-tuning set built from public and created examples will improve contradiction-heavy and extraction-heavy tasks enough to clear the broader-rollout bar.

| Item | Detail |
|---|---|
| Why it matters | Some failure modes may be too persistent for prompting and retrieval alone |
| First experiment | Train on a bounded dataset after architecture stabilizes, then compare against the architecture-only treatment on hard slices |
| Decision rule | Continue only if hard-slice lift is real and unsupported claims stay controlled |
| Stop rule | If offline gains do not survive human review or preview behavior, keep the investment bounded |

## Epic 4: Uncertainty And Rollout Controls

**Hypothesis:** If the product explicitly qualifies or abstains on ambiguous evidence and rollout is governed by citation correctness, unsupported-claim rate, and verification time, Lumina can improve trust without overpromising.

| Item | Detail |
|---|---|
| Why it matters | A single overconfident failure can erase several correct answers in document-heavy workflows |
| First experiment | Measure user reaction to grounded abstentions versus weak confident answers on ambiguous examples |
| Decision rule | Continue if users prefer honest uncertainty and trust remains stable or improves |
| Stop rule | If abstention patterns create unusable coverage gaps, tighten scope rather than broadening claims |

## Dependency Order

1. Context architecture
2. Grounded answer experience
3. Fine-tuning data program, only if still needed
4. Broader rollout after uncertainty and guardrail behavior hold

*Next: [User Stories ->](user-stories.md)*
