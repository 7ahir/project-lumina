# Rollout Plan

The phases below show the recommended delivery stages for Lumina and the decisions required to move between them.

## Phase Overview

| Phase | Goal | Exit criteria |
|---|---|---|
| Phase 0: Baseline and instrumentation | Establish evaluation, replay, and structure mapping | Baseline cut exists and the evidence path is inspectable |
| Phase 1: Limited preview | Prove the architecture and grounded-answer layer improve real workflows | Preview gates clear on quality, grounding, latency, and verification time |
| Phase 2: Hard-slice lift | Decide whether fine-tuning is necessary and justified | Hard-slice evaluation either clears the bar or triggers a narrower plan |
| Phase 3: Controlled scale | Expand only after the product is trustworthy on the hard cases | Broader rollout holds quality and trust metrics without regressions |

## Phase 0: Baseline And Instrumentation

### Deliver

- Lumina Eval Set and reviewer workflow
- Document structure map and figure or table resolution
- Query-scoped context retrieval
- Answer metadata for citations, confidence, and failure labels

### Exit Criteria

- The team can replay sampled answers with retrieved evidence
- Baseline grounded answer quality is measured on the core slice
- Citation correctness can be scored separately from answer correctness

### Do Not Proceed If

- Figure resolution is too weak to support trustworthy citations
- The review workflow cannot explain why answers fail

## Phase 1: Limited Preview

### Deliver

- Grounded answers with citations
- Source navigation interaction
- Uncertainty or abstention behavior on ambiguous examples
- Preview scorecard for grounded answer quality, citation correctness, unsupported claims, latency, and verification time
- Initial exposure aimed at document-heavy cohorts such as finance, compliance, and reporting-heavy operators

### Exit Criteria

- Grounded answer quality clears the preview threshold
- Citation correctness is stable
- Unsupported claims stay inside the guardrail
- Verification time improves in moderated tasks

### Do Not Proceed If

- Users still re-check the full file despite citations
- Added latency makes the workflow feel slower than manual verification
- Ambiguous cases still return overconfident answers

## Phase 2: Hard-Slice Lift

### Deliver

- Failure analysis focused on contradiction-heavy and extraction-heavy tasks
- PDF normalization improvements where needed
- Fine-tuning experiment only if architecture-only lift plateaus below the scale gate

### Exit Criteria

- The team knows whether the remaining problem is source representation, model behavior, or scope
- Any fine-tuned treatment improves the hard slice without degrading guardrails

### Do Not Proceed If

- Fine-tuning only improves easy cases
- PDF handling consumes the roadmap without improving trust metrics

## Phase 3: Controlled Scale

### Deliver

- Expanded exposure to document-heavy cohorts first
- Separate monitoring for format parity and unsupported claims
- Rollback and containment rules that are tested before broader expansion

### Exit Criteria

- The broader cohort retains the quality gains seen in limited preview
- Guardrails hold under higher traffic and broader document variety

### Do Not Proceed If

- Citation correctness drifts at scale
- One format becomes the silent failure surface
- Trust metrics flatten while unsupported-claim rate rises

## Workstreams

| Workstream | What it owns |
|---|---|
| Product and UX | Grounded answer behavior, source interactions, uncertainty presentation |
| ML and retrieval | Structure mapping, query scoping, format normalization, model variants |
| Evaluation and research | Eval set, reviewer calibration, human review, failure taxonomy |
| PM and rollout governance | Gates, decision reviews, scope control, launch and rollback criteria |

## Uncomfortable Truths

- PDF will likely dominate failure volume even if the product looks good on cleaner documents.
- Scanned-document quality can turn the initiative into an ingestion program if not tightly scoped.
- A benchmark lift that does not reduce verification time is not a product win.
- Broader rollout should wait for citation reliability, not just answer fluency.

## Go Or No-Go Questions

1. Does the product reliably answer the auditable workflow it was built for?
2. Can reviewers explain failures quickly enough to drive the next decision?
3. Are users verifying faster, or only reading prettier answers?
4. Is the remaining gap best solved by data, architecture, or tighter scope?

*Next: [Evaluation Plan ->](evaluation-framework.md)*
