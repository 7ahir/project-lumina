# Business Impact Model

Lumina should be evaluated as a product investment with explicit assumptions and transparent scenario modeling.

## Why The Initiative Can Matter

| Publicly grounded reason | Why it supports investment |
|---|---|
| Document-heavy work remains central to enterprise productivity | Even modest improvements in trustable document analysis can create outsized workflow value |
| Competitors publicly position document intelligence as a wedge | Closing visible cross-modal gaps matters strategically, not just technically |
| Multimodal reasoning remains harder than text-only assistance | The capability gap is real enough to justify focused product work |

## Value Levers

| Lever | What changes if Lumina works |
|---|---|
| Faster verification | Users spend less time checking whether the answer used the right evidence |
| Higher workflow coverage | Copilot becomes usable for tasks users currently route around |
| Lower re-query burden | Fewer manual repair loops per analytical question |
| Better trust posture | Users can act on answers that are visibly sourced and appropriately qualified |

## Modeled Scenario: Per 1,000 Active Copilot Users

The table below is illustrative. It is a planning model, not an observed Microsoft business result.

Assumption: annual hours recovered below use 48 productive working weeks.

| Scenario | Frequent document-heavy users | Cross-modal tasks per user per week | Minutes saved per successful task | Annual hours recovered | Illustrative value at $80-$120/hour |
|---|---|---|---|---|---|
| Conservative | 150 | 4 | 4 | 1,920 | $154K-$230K |
| Base | 200 | 6 | 6 | 5,760 | $461K-$691K |
| High | 250 | 8 | 8 | 12,800 | $1.0M-$1.5M |

Only part of that time recovery converts into realized business value. The table is best read as a productivity proxy and prioritization aid, not as booked financial return.

## Effort Shape

| Workstream | Expected effort shape |
|---|---|
| Product and design | Grounded answer behavior, source interaction, uncertainty patterns |
| ML and retrieval | Structure mapping, query scoping, normalization, treatment implementation |
| Evaluation and review | Eval set creation, reviewer calibration, failure analysis |
| Data program | Optional second-phase effort if fine-tuning remains justified |

Lumina is not a lightweight copy change. It is a real cross-functional initiative with evaluation and rollout overhead. That is precisely why the initiative should stay narrowly scoped.

## What Would Make The Investment Attractive

- Limited preview clears the quality and grounding gates.
- Users verify faster instead of merely reading longer answers.
- The architecture path moves the problem materially before a large data program begins.
- The base scenario value per 1,000 active users looks meaningfully larger than the ongoing cost to operate the feature.

## What Would Break The Case

- The product still requires heavy manual verification after the grounded-answer layer ships.
- Gains show up only on easy slices while contradiction-heavy tasks stay weak.
- PDF or format complexity turns the initiative into a broad ingestion rewrite.
- Fine-tuning costs rise while real user behavior barely changes.

## Investment Decision

Invest if Lumina proves it can reduce verification effort and re-query behavior while keeping unsupported claims tightly controlled. Hold or narrow scope if the initiative produces benchmark lift without changing the user workflow that justifies the work.
