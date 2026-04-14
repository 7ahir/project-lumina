# Opportunity Map

## Desired Outcome

Make Microsoft 365 Copilot reliably useful for single-document questions that depend on both narrative text and visual evidence.

## Opportunity Areas

| Opportunity | Why it matters | First solution tracks |
|---|---|---|
| Users cannot tell whether the answer used the right chart or table | Trust stays low when grounding is invisible | Explicit figure and table citations, jump-to-source, answer-level uncertainty |
| The system does not consistently connect text references to visual evidence | Cross-reference resolution is required for verification workflows | Document structure map, figure and table indexing, query-scoped retrieval |
| The model receives weak visual context | Prompting and fine-tuning both degrade when visual evidence is poorly represented | Chart and table extraction, normalized visual metadata, bounded context packing |
| Performance varies by file format | Reliability collapses if format differences stay user-visible | PDF-first normalization, PPTX support, DOCX parity checks |

## Solution Tracks

| Track | User leverage | Confidence | Delivery cost | Sequencing |
|---|---|---|---|---|
| Grounded answer UX | High | High | Medium | Start immediately |
| Document structure and figure resolution | High | High | Medium | Start immediately |
| Query-scoped context packing | High | Medium | Medium | Start immediately |
| PDF-first normalization | Medium | Medium | Medium | Start in parallel |
| Public-data evaluation set | High | High | Low | Start immediately |
| Fine-tuning data program | High | Medium | High | Start after baseline architecture lands |
| Multi-document reasoning | Medium | Low | High | Defer |

## First Decision Path

1. Establish a repo-defined eval set and human review process.
2. Build structure mapping, query scoping, and grounded citations.
3. Test whether those changes move grounded answer quality and verification time enough to justify scale.
4. Add fine-tuning only if architecture gains plateau below the scale threshold.

## Stop Rules

| Condition | Consequence |
|---|---|
| Grounded answer quality stays weak after structure mapping and query scoping | Reassess the wedge or the source representation before scaling |
| Users do not value citations in validation work | Reduce UX investment and concentrate on answer accuracy |
| PDF normalization adds too much latency | Narrow scope further before broad rollout |
| Fine-tuning improves offline scores without reducing unsupported claims or re-query behavior | Do not scale the model update |

*Next: [Strategy Canvas ->](../02-strategy/strategy-canvas.md)*
