# Measurement Model

This file separates direct product measures from modeled business proxies so rollout decisions stay tied to evidence.

## Direct Product Metrics

| Metric | What it measures | Why it matters |
|---|---|---|
| Grounded cross-modal answer rate | Correctness plus correct source grounding on the core slice | Primary quality signal for the workflow Lumina is meant to fix |
| Citation correctness | Whether the answer cites the right figure, table, or page | Trust depends on correct grounding, not just visible grounding |
| Unsupported-claim rate | Whether the answer invents evidence or values | Core guardrail |
| Re-query rate | Whether users need to repair the answer with follow-up prompts | Strong proxy for unresolved friction |
| Verification time | How long users take to validate the answer against the source | Best direct measure of user value in this workflow |
| Format parity gap | Quality spread across PDF, PowerPoint, and Word | Prevents one format from becoming the silent failure surface |

## Operational Metrics

| Metric | What it governs |
|---|---|
| Added latency versus current document Q&A | Whether the feature remains usable in live analysis workflows |
| Reviewer disagreement rate | Whether evaluation criteria are stable enough to support decisions |
| Failure-mode distribution | Whether the roadmap is attacking the right problems |
| Feature-qualified weekly active users | Whether users keep returning to the workflow after trying it |

## Modeled Business Proxies

| Proxy | Why it is modeled rather than measured directly in this repo |
|---|---|
| Analyst or reviewer time recovered | Depends on deployment context and actual product instrumentation |
| Expansion of document-heavy usage | Requires real product exposure and cohort tracking |
| Differentiation in document-heavy accounts | Depends on field evidence the repo does not claim to possess |
| Support burden reduction | Requires production support tagging and volume history |

## Decision Thresholds

### Launch-Blocking Metrics

| Metric | Why it blocks launch |
|---|---|
| Grounded cross-modal answer rate | The feature is not solving the core workflow if this remains weak |
| Citation correctness | Incorrect grounding makes the answer harder to trust, not easier |
| Unsupported-claim rate | Overconfident fabrication is a launch-stopping failure mode |
| Added latency versus current document Q&A | A slow answer collapses the workflow value |
| Format parity gap | One broken format can poison the overall perception of the feature |

### Decision Logic

| Decision | Threshold logic |
|---|---|
| Enter limited preview | Grounded answer quality and citation correctness clear the preview bar with stable guardrails |
| Expand beyond preview | Verification improves and unsupported claims remain controlled |
| Hold or rollback | Citation drift, unsupported claims, latency, or format parity break the gate |

## Review Cadence

| Cadence | Review focus |
|---|---|
| Per treatment or build | Core eval slice and guardrails |
| Weekly | Failure taxonomy, reviewer notes, and format spread |
| Before rollout decisions | Verification studies, preview behavior, and scale readiness |
| Monthly | Modeled business proxies and whether the initiative still clears the investment bar |

## Measurement Principle

Lumina succeeds when it becomes easier to trust Copilot for document-heavy analysis, not when it merely creates a dense dashboard. Every metric in this file should answer a real product decision.

*Next: [Business Impact Model ->](feature-investment-analysis.md)*
