# Data Collection Plan

Lumina can start with public materials and intentionally created edge cases. Sensitive enterprise documents are not required for the first data program.

## Purpose

The data program exists to improve the hard slices that remain after context architecture and grounded-answer work are in place. It is not a substitute for good retrieval, figure resolution, or evaluation.

## Source Mix

| Source type | Suggested share | Why it is useful |
|---|---|---|
| Public company filings and investor materials | 35% | Rich mix of narrative claims, charts, tables, and references |
| Public regulatory, policy, or government documents | 20% | Dense tables and review-heavy question patterns |
| Public research papers and technical reports | 20% | Harder figure interpretation and cross-reference behavior |
| Public slide decks and presentations | 15% | Tests visual layout variability |
| Created challenge sets | 10% | Fills targeted gaps such as contradiction-heavy or ambiguity-heavy cases |

## Example Schema

```json
{
  "document_id": "lumina-0142",
  "format": "pdf",
  "question_type": "claim_verification",
  "question": "Does Figure 3 support the margin improvement claim?",
  "evidence": {
    "text_span": "Management states that operating margins improved throughout the year.",
    "visual_id": "Figure 3",
    "visual_page": 6,
    "visual_signals": ["margin decline in Q1", "recovery in Q3-Q4"]
  },
  "answer": {
    "verdict": "partially_supported",
    "citation": "Figure 3, page 6",
    "requires_abstention": false
  }
}
```

## Annotation Rules

| Rule | Why it exists |
|---|---|
| Every example must require both text and visual evidence | Prevents the dataset from collapsing into text-only QA |
| Citation fields are mandatory | Teaches and evaluates grounding behavior |
| Ambiguous examples must be labeled explicitly | Supports abstention and uncertainty training |
| Contradiction examples must be included intentionally | This is one of the highest-value workflow slices |
| Natural language questions beat synthetic benchmark phrasing | The product must learn user-shaped queries, not only academic prompts |

## Quality Gates

| Gate | Threshold |
|---|---|
| Annotation agreement on verdict labels | High agreement before scaling volume |
| Citation correctness in reviewed samples | Near-perfect in calibration samples |
| Naturalness of the question wording | Strong enough that the prompts resemble real user requests |
| Separation between train, validation, and test | Strict and enforced from the start |

## Synthetic Data Policy

- Use created examples to fill hard gaps, not to dominate the corpus.
- Do not mix generated examples into the held-out test set.
- Prefer synthetic edge cases only when public examples cannot represent the failure cleanly.

## Train And Eval Separation

The eval set is sacred. If the same examples or near-duplicates leak into training, the entire initiative loses signal quality. Lumina should keep held-out evaluation data isolated and auditable from day one.

*Next: [Measurement Model ->](../05-measurement/metrics-dashboard-spec.md)*
