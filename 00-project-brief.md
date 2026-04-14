# Lumina: Initiative Brief

## Initiative

| Field | Detail |
|---|---|
| Product context | Microsoft 365 Copilot |
| Initiative | Lumina |
| Focus | Multimodal document intelligence for single-document analytical workflows |
| Surfaces in scope | PDF, PowerPoint, and Word documents with embedded charts, tables, or diagrams |
| Status | Independent initiative design |

## Why This Exists

Microsoft 365 Copilot already handles many document tasks well enough to earn usage: drafting, summarization, search, and question answering over textual content. The harder workflow starts when the answer depends on the relationship between text and visual evidence inside the same file.

That is where trust breaks. A partial answer can sound polished while ignoring the chart that changes the conclusion. In document-heavy work, that is not a small quality miss. It forces manual verification, slows the workflow, and pushes Copilot back toward low-risk drafting instead of higher-value analysis.

Lumina targets that gap.

## Why Now

- Public AI productivity positioning has moved beyond generic chat quality and toward workflow-specific trust.
- Cross-modal reasoning is strong enough to matter commercially, but still uneven enough to require explicit product design.
- Microsoft 365 Copilot is already embedded where the document work happens, so the highest-leverage move is to improve that workflow instead of inventing another surface.

## Initiative Thesis

- Start with claim verification, extraction with context, and figure or table resolution inside a single document.
- Treat answer grounding and uncertainty handling as part of the product, not as optional UX decoration.
- Improve retrieval and context structure before committing to expensive model retraining.
- Use rollout gates that reward trustable behavior, not benchmark lift alone.

## Evidence Basis

| Source type | What it supports |
|---|---|
| Public Microsoft 365 Copilot documentation and support material | Copilot already operates across core productivity surfaces and grounded answers are part of the user expectation |
| Public competitive positioning from Google and Adobe | Document intelligence is an active wedge in the AI productivity market |
| Public multimodal benchmark literature | Chart and document reasoning remain materially harder than text-only understanding |
| Repo analysis in this dossier | The highest-value workflow slice is cross-modal verification, not generic summarization |

## Modeled Planning Assumptions

| Assumption | Working value | Why it matters |
|---|---|---|
| Current grounded answer quality on hard cross-modal tasks | Planning assumption: low-to-mid 60s on a repo-defined eval slice | Sets the bar for limited preview and scale gates |
| Meaningful preview threshold | At least mid-70s grounded answer quality on core tasks | Below this, users still spend too much time verifying |
| Scale threshold | Mid-80s grounded answer quality on the core slice plus stable guardrails | Above this, broader rollout becomes defensible |
| Added latency budget | No more than sub-second incremental latency versus current document Q&A flows | Document analysis value collapses if response time stretches too far |
| Primary trust signal | Lower re-query and faster verification, not just longer answers | The goal is reliable use, not more text generation |

## Scope

### In scope

- Questions that require synthesizing text with charts, tables, or diagrams
- Figure and table citation in answers
- Query-scoped context retrieval and document structure mapping
- Human and automated evaluation for grounded cross-modal quality
- Progressive rollout design with guardrails

### Out of scope for v1

- Multi-document analysis
- Image generation or editing
- General-purpose OCR recovery for poor scans
- A separate Lumina-branded product surface or standalone SKU

## Decision Statement

Lumina is worth pursuing if Microsoft 365 Copilot can become visibly more reliable on document-heavy analytical tasks without hiding uncertainty and without turning rollout into a benchmark-only exercise. The initiative fails if it improves offline scores while leaving users stuck in the same verification loop.

*Start here if you want the full definition: [PRD ->](03-definition/prd.md)*
