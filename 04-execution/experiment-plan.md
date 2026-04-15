# Experiment Plan

Lumina uses experiments to answer product decisions, not to create activity. The treatments below are modeled rollout mechanics for the initiative.

## Experiment 1: Grounded Answer Experience

| Item | Detail |
|---|---|
| Objective | Test whether citations and source navigation reduce verification effort |
| Control | Cross-modal answer without explicit grounding cues |
| Treatment | Cross-modal answer with figure or table citation and jump-to-source |
| Primary metric | Verification time in moderated tasks and re-query rate in preview |
| Guardrails | Confusion rate, citation misuse, added latency |
| Stop rule | Stop if users do not value the citation pattern or if the UI adds friction without trust benefit |

## Experiment 2: Query-Scoped Context Architecture

| Item | Detail |
|---|---|
| Objective | Test whether structure mapping and query-scoped retrieval improve grounded answer quality on the core slice |
| Control | Baseline document-answer path |
| Treatment | Structure map, figure resolution, and bounded evidence retrieval |
| Primary metric | Grounded cross-modal answer rate |
| Guardrails | Citation correctness, unsupported-claim rate, latency |
| Stop rule | Stop if the system still misses the right evidence or if latency costs overwhelm the quality gain |

## Experiment 3: Fine-Tuning On Hard Slices

| Item | Detail |
|---|---|
| Objective | Decide whether data investment improves contradiction-heavy and extraction-heavy tasks after architecture gains plateau |
| Control | Best architecture-only treatment |
| Treatment | Architecture plus targeted fine-tuned model |
| Primary metric | Hard-slice grounded answer quality under human review |
| Guardrails | Unsupported-claim rate, format drift, preview behavior |
| Stop rule | Stop if offline lift does not survive human review or preview behavior |

## Experiment 4: Controlled Expansion

| Item | Detail |
|---|---|
| Objective | Confirm that limited-preview gains survive broader document variety and cohort diversity |
| Expansion unit | Start with document-heavy cohorts before general expansion |
| Primary metric | Sustained grounded answer quality and verification gains |
| Guardrails | Citation correctness, unsupported claims, latency, format parity |
| Stop rule | Pause expansion if any guardrail drifts or if one format degrades materially |

## Decision Rules

| Outcome | Action |
|---|---|
| Quality and trust both improve | Expand carefully |
| Quality improves but trust does not | Rework the grounded answer experience before broader rollout |
| Trust improves but quality stays weak | Do not scale; the product is becoming easier to verify, not more useful |
| Offline lift appears without preview lift | Treat the result as non-production-grade and investigate why |

## Anti-Patterns To Avoid

| Anti-pattern | Why it is dangerous |
|---|---|
| Declaring success on easy slices | The hardest workflow remains broken while aggregate numbers look good |
| Treating citations as decorative | Incorrect or ignored citations actively damage trust |
| Scaling because the model sounds better | Fluency is not evidence |
| Mixing too many changes in one treatment | It becomes impossible to learn which lever actually helped |

*Next: [Data Collection Plan ->](data-collection-spec.md)*
