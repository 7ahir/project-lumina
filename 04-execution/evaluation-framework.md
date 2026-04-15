# Evaluation Plan

Lumina should not ship on benchmark lift alone. The release bar is a stack: lab evaluation, human review, limited-preview behavior, and rollout guardrails.

## Evaluation Stack

| Layer | Question | What decides the gate |
|---|---|---|
| Lab evaluation | Can the system answer the core cross-modal tasks correctly and with the right citation? | Grounded answer quality, citation correctness, unsupported-claim rate |
| Human review | Are the answers actually trustworthy on hard cases? | Reviewer scoring, failure taxonomy, abstention quality |
| Limited preview | Do real users verify faster and re-query less? | Verification time, re-query behavior, qualitative trust signal |
| Broader rollout | Do gains hold under wider document variety? | Format parity, guardrail stability, sustained user value |

## Lumina Eval Set

Lumina uses a repo-defined evaluation set built from public or author-created materials.

### Initial Shape

| Dimension | Design |
|---|---|
| Size | Initial 400-example core set |
| Documents | Public filings, public research papers, public policy or regulatory documents, and public slide decks |
| Formats | PDF, PowerPoint, Word-compatible documents |
| Task mix | 40% claim verification, 25% extraction with context, 20% cross-reference resolution, 15% contradiction detection |
| Difficulty mix | Easy for smoke tests, medium for workflow realism, hard for launch decisions |

### Scoring Dimensions

| Dimension | What counts as success |
|---|---|
| Answer correctness | The conclusion matches the source evidence |
| Citation correctness | The cited figure, table, or page is the one that supports the answer |
| Unsupported-claim rate | The answer does not introduce evidence that is not in the source |
| Abstention quality | The product qualifies or declines when the evidence is weak |
| Format parity | No supported format lags unacceptably behind the others |

## Public Benchmark Checks

Lumina should also use public benchmarks as secondary checks, not as release criteria.

| Benchmark | Why it helps | Why it is not enough |
|---|---|---|
| ChartQA | Tests chart reading and value extraction | It does not capture full document context or user verification needs |
| DocVQA | Tests document visual question answering | It is useful coverage, but not a substitute for Lumina's grounded workflow slice |

## Reviewer Protocol

| Step | Requirement |
|---|---|
| Calibration | Reviewers score the same starter batch and align on disagreement patterns |
| Blind review | Reviewers do not know which treatment produced the answer |
| Replay | Each reviewed answer includes the retrieved context and cited evidence |
| Separation | Answer correctness, citation correctness, and unsupported claims are marked separately |

## Failure Taxonomy

| Code | Failure mode | What it means |
|---|---|---|
| F1 | Omitted visual evidence | The answer relied on nearby text and ignored the critical figure or table |
| F2 | Wrong source citation | The answer cited the wrong object even if the conclusion sounded plausible |
| F3 | Extraction error | The system misread a value, label, or direction from the visual |
| F4 | False synthesis | The system saw both sources but drew the wrong conclusion |
| F5 | Unsupported claim | The answer introduced evidence not present in the document |
| F6 | Unsignaled ambiguity | The source was weak but the answer sounded certain |
| F7 | Format artifact | Parsing or layout issues caused the reasoning failure |

## Release Gates

| Gate | Minimum bar |
|---|---|
| Enter limited preview | Core slice clears the preview threshold and citations are reliable enough to audit |
| Enter broader rollout | Hard slices hold up in human review and preview behavior improves |
| Stay in rollout | Unsupported claims, latency, and format drift remain inside guardrails |

## Review Cadence

| Cadence | What happens |
|---|---|
| Per build or prompt change | Run the core eval slice and compare against the prior baseline |
| Weekly | Review a calibrated sample of failures and update the failure mix |
| Before each rollout decision | Re-score the hard slice with human review and inspect replay traces |

The initiative should treat evaluation as a product operating system, not as a post-hoc score report.

*Next: [Experiment Plan ->](experiment-plan.md)*
