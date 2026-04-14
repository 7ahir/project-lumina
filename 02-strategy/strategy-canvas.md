# Strategy Canvas

## Business Problem

Microsoft 365 Copilot is already useful for a wide range of knowledge-work tasks. The open problem Lumina targets is narrower and more operationally important: the moment when a user needs Copilot to reconcile narrative text with charts, tables, or diagrams inside the same document.

If that moment fails, the product does not just miss an answer. It pushes the user back into manual verification and reduces willingness to trust Copilot on adjacent work.

## User Outcomes

| User outcome | What must become true |
|---|---|
| I can ask whether the visual evidence supports the claim | Copilot must synthesize text and visual evidence instead of choosing one modality |
| I can verify the answer quickly | The answer must cite the exact figure, table, or page it used |
| I can tell when the model is unsure | The product must abstain or qualify the answer when the source is ambiguous |
| I can rely on the workflow across common file types | PDF, PowerPoint, and Word must not feel like different products |

## Strategic Stance

- Start with a workflow users can audit quickly: claim verification and extraction with context.
- Treat source grounding as a product primitive, not as optional instrumentation.
- Win first through structure and retrieval quality before assuming the model itself is the primary bottleneck.
- Make rollout conservative enough that one overconfident failure does not erase several correct answers.

## The Major Bets

| Bet | Why it is worth taking | What would disprove it |
|---|---|---|
| Context architecture can unlock a meaningful first lift | The model often fails because it is given weak document structure and weak visual evidence | Grounded answer quality stays weak even after figure resolution and query scoping |
| Grounded citations materially improve trust | Verification speed is a core part of the value proposition | Users still re-check the whole file or ignore citations |
| PDF-first normalization is the right operational wedge | PDF remains a common and messy document surface for high-value work | Another format proves materially more painful in validation work |
| Fine-tuning becomes valuable after architecture stabilizes | Some hard failure modes will remain even with better retrieval and prompting | Architecture improvements alone meet the scale bar, or fine-tuning fails to improve the hard slices |

## What Needs To Be True Before Scale

| Condition | Why it matters |
|---|---|
| The repo-defined eval set shows durable lift on claim verification and contradiction tasks | Broad rollouts should not be anchored on easy cases |
| Citation correctness is stable | Incorrect grounding destroys trust |
| Unsupported claims stay tightly controlled | Overconfident hallucination is worse than a visible abstention |
| Added latency stays bounded | Slow answers push users back to manual analysis |

## Deliberate Non-Goals

- Lumina does not try to become a standalone document AI product.
- Lumina does not position Microsoft 365 Copilot on benchmark war language.
- Lumina does not promise human-level comprehension across every visual format.

*Next: [Positioning ->](positioning-statement.md)*
