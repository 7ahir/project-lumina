# Context Architecture Assessment

Lumina assumes the first meaningful lift comes from better evidence packaging, not immediately from new model weights.

That assumption matters because a multimodal model cannot reason over evidence it never receives in usable form. When a question depends on the relationship between narrative text and a chart or table, the answer quality is constrained by how the document is represented, how references are resolved, and how much irrelevant content is packed alongside the signal.

## Current Failure Pattern

| Failure pattern | Likely effect on the answer |
|---|---|
| Flat document extraction with weak page or figure structure | The model sees content, but not the relationships that matter |
| Caption-like visual representations instead of extracted values or structured cues | The answer sounds descriptive instead of analytical |
| No durable link from "Figure 3" in text to the actual figure object | The model cannot reliably follow the document's own cross-references |
| Too much context stuffed into the prompt | Relevant evidence competes with noise and the answer drifts toward nearby text |
| No explicit abstention path | Ambiguous visuals become overconfident guesses |

## Lumina Context Design

### 1. Structure Map

Before answer generation, the system creates a document map with:

- sections and page ranges
- figure and table identifiers
- links between textual references and visual objects
- extracted chart or table primitives when available

### 2. Query-Scoped Retrieval

Instead of handing the model the whole document, the system selects:

- the sections most relevant to the user question
- any figure or table explicitly or implicitly referenced by those sections
- the minimal surrounding narrative needed to interpret the evidence

### 3. Answer Plan

The answer step should force a narrow sequence:

1. Identify the relevant evidence.
2. State whether the evidence supports, contradicts, or only partially answers the question.
3. Cite the exact visual source.
4. Express uncertainty or abstain if the evidence is ambiguous.

### 4. Rendered Trust Cues

The product experience should expose:

- figure and table citations
- jump-to-source behavior
- uncertainty labels where extraction confidence is weak

## Example Structure Object

```json
{
  "section_refs": [
    {
      "section": "Executive Summary",
      "pages": [1, 2],
      "linked_figures": ["Figure 3"]
    }
  ],
  "figures": [
    {
      "id": "Figure 3",
      "page": 5,
      "type": "bar_chart",
      "signals": ["revenue trend", "quarter labels", "decline in Q3"]
    }
  ],
  "cross_references": [
    {
      "source_text": "as shown in Figure 3",
      "target": "Figure 3"
    }
  ]
}
```

## Prompt Vs. Context Vs. Fine-Tuning

| Lever | Best use | Where it fails on its own |
|---|---|---|
| Prompting | Enforce answer structure, citation discipline, and uncertainty behavior once the right evidence is present | It cannot fix missing figure links or weak visual representations |
| Context architecture | Decide what evidence enters the answer path and how it is organized | It does not teach the model new reasoning behavior if the hard slice remains out of distribution |
| Fine-tuning | Improve persistent hard slices such as contradiction detection or nuanced chart interpretation | It is expensive and noisy if the retrieval and grounding path is still weak |

## Recommended Implementation Sequence

1. Stand up structure mapping and query-scoped retrieval.
2. Layer prompt scaffolding for support, contradiction, partial support, and abstention patterns.
3. Add grounded-answer rendering in the product.
4. Use failure analysis to determine whether fine-tuning is still needed.

## Uncomfortable Truths

- If low-quality scans dominate the target workflow, the first problem may be ingestion, not reasoning.
- Larger context windows do not solve reference discipline; they usually hide it.
- If chart extraction is unreliable, citation-only grounding may ship earlier than value-level extraction.
- Fine-tuning can raise offline scores while still failing the verification-speed test that matters in-product.

## Decision

Lumina should invest first in the context path that gets the right evidence to the model and the right citations back to the user. Model retraining is a second-phase bet, not the opening move.

*Next: [Narrative Memo ->](../03-definition/narrative-memo.md)*
