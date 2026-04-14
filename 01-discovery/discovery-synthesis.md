# Discovery Synthesis

The review behind this repo combined public Microsoft 365 Copilot context, public competitive positioning, public benchmark literature, and workflow decomposition across document-heavy analytical tasks.

## Evidence Base Used In This Repo

| Evidence type | What it contributed |
|---|---|
| Public Microsoft 365 Copilot behavior and support material | Established the current product context and user expectation for document assistance |
| Public competitive messaging from Google and Adobe | Clarified where document intelligence is being marketed as a differentiator |
| Public chart and document reasoning benchmarks | Confirmed that cross-modal reasoning is still a materially hard problem |
| Repo analysis of document workflows | Surfaced where answer quality, grounding, and verification speed matter most |

## What The Review Surfaced

### 1. The wedge is verification, not generic "understanding"

The most defensible starting point is not broad claims about AI reading documents like a human. It is the narrower workflow where the user needs Copilot to verify whether the visual evidence and the narrative actually line up.

That wedge matters because it is both high-value and easy to judge. Either the answer used the right figure or it did not. Either the chart supports the claim or it does not.

### 2. Partial answers are worse than visible uncertainty

A fluent answer that omits the critical chart is more dangerous than an abstention. In document-heavy work, the user would rather see "I cannot verify this from the available visual evidence" than receive a confident but weak synthesis.

This pushes uncertainty handling out of the research appendix and into the product core.

### 3. Grounding is part of the product, not a confidence garnish

Users do not need a theatrical reasoning dump. They need the answer tied to the right figure, table, or page fast enough that verification is easy.

That means source grounding should be treated as a first-order requirement alongside answer quality. A model improvement that does not improve verification speed is only a partial win.

### 4. Format normalization is a product issue

The initiative will not feel reliable if it works on one clean document type and falls apart on another. PDF, PowerPoint, and Word create different failure patterns, so retrieval and structure mapping have to normalize those differences early.

### 5. Context architecture is the first major bet

The strongest non-obvious conclusion in the repo is that retrieval and structure may matter as much as model weights. If the assistant never receives the right section, figure mapping, or extracted visual values, prompt work and fine-tuning both underperform.

Lumina therefore starts with context architecture and grounded UX before treating fine-tuning as the primary answer.

## Implications

- Start with single-document workflows where the answer can be grounded to a specific visual source.
- Measure success through verification speed, citation correctness, unsupported-claim rate, and re-query behavior.
- Treat ambiguous visuals as a designed abstention path, not as an evaluation edge case.
- Defer broad claims about multi-document reasoning or universal document intelligence until the core workflow is reliable.

*Next: [Opportunity Map ->](opportunity-map.md)*
