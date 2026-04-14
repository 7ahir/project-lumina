# Product Requirements Document: Lumina

| Field | Detail |
|---|---|
| Document status | Definition draft |
| Product context | Microsoft 365 Copilot |
| Initiative | Lumina |
| Focus | Multimodal document intelligence for single-document analytical workflows |

## 1. Summary

Lumina is a scoped initiative to make Microsoft 365 Copilot more reliable on document questions that depend on both narrative text and visual evidence. The target workflow is not generic summarization. It is claim verification, extraction with context, contradiction detection, and cross-reference resolution inside a single file.

The initiative starts with context architecture and grounded answer design. Fine-tuning remains in scope, but only after the product can reliably retrieve the right evidence, map textual references to figures and tables, and express uncertainty when the source material is weak.

## 2. Evidence And Assumptions

### Observed Public Signals

| Signal | Why it matters |
|---|---|
| Microsoft 365 Copilot is already positioned as a document assistant across core productivity surfaces | Users expect document answers to be grounded and actionable, not generic |
| Competitors publicly emphasize document and multimodal intelligence | The market already treats document reasoning as a meaningful comparison point |
| Public benchmark literature shows chart and document reasoning remain hard | The initiative needs explicit evaluation depth and should not assume language quality transfers automatically |

### Modeled Planning Assumptions

| Assumption | Working position |
|---|---|
| Current grounded answer quality on the hard cross-modal slice is likely in the low-to-mid 60s | Use as a planning assumption until a baseline cut exists |
| Users value fast verification more than verbose reasoning displays | Prioritize citations, jump-to-source, and clear support or contradiction judgments |
| Architecture can deliver the first meaningful lift before retraining | Sequence retrieval and structure work before major data investment |
| Fine-tuning is justified only if hard slices remain weak after architecture improvements | Keep the second-phase investment conditional |

### Questions To Validate After Staffing

| Question | Why it matters |
|---|---|
| Which document types dominate the target workflow in practice | Determines the right initial surface mix |
| How often do ambiguous or low-quality visuals appear | Shapes abstention behavior and scope |
| Do users value direct source navigation or simple citations more | Determines the first grounding interaction pattern |
| Which hard slices remain after context architecture improves | Determines whether fine-tuning is worth the cost |

## 3. Users And Core Workflows

| User group | Workflow | Why failure is costly |
|---|---|---|
| Finance and business operators | Verify whether narrative claims align with charts and tables | Wrong synthesis can change what gets presented upward |
| Compliance, legal, and audit users | Check whether tables, matrices, and narrative sections support each other | Overconfident errors are unacceptable in review-heavy work |
| Research, strategy, and operations users | Extract evidence from dense decks and reports quickly | Slow verification erases the product value |

### Core Workflow Types

| Workflow | Definition |
|---|---|
| Claim verification | Determine whether the visual evidence supports the text |
| Extraction with context | Pull a value from a chart or table and explain what it means in the document |
| Cross-reference resolution | Follow references such as "see Figure 4" or "as shown in Table 2" |
| Contradiction detection | Expose tension between narrative and visual evidence instead of smoothing it over |

## 4. Product Thesis

- The strongest v1 promise is grounded single-document reasoning, not broad document intelligence.
- Source grounding and uncertainty handling are part of the core product value.
- Retrieval and structure quality are likely to determine the first major lift.
- Rollout should expand only after hard slices, not just easy slices, show improvement.

## 5. Scope

### In Scope

- PDF, PowerPoint, and Word documents
- Single-document question answering where text and visual evidence must be combined
- Figure and table citations in answers
- Query-scoped context retrieval and structure mapping
- Limited-preview and broader-rollout gating

### Out Of Scope In V1

- Multi-document synthesis
- Image generation or editing
- Broad scanned-document remediation beyond basic support
- A separate Lumina-branded product or pricing surface

## 6. Requirements

### User-Facing Requirements

| ID | Requirement |
|---|---|
| UR1 | Copilot must answer whether visual evidence supports, contradicts, or only partially supports a textual claim |
| UR2 | Copilot must cite the figure, table, or page used in a cross-modal answer |
| UR3 | Copilot should allow the user to jump from the answer to the cited source |
| UR4 | Copilot must resolve textual references to figures and tables when they are relevant to the question |
| UR5 | Copilot must state uncertainty or abstain when the visual evidence is ambiguous or unreadable |

### System Requirements

| ID | Requirement |
|---|---|
| SR1 | Build a structure map that links sections, pages, figures, and tables |
| SR2 | Retrieve only the document evidence required for the query instead of stuffing the full file into context |
| SR3 | Normalize core evidence handling across PDF, PowerPoint, and Word |
| SR4 | Produce answer-level metadata for citations, source confidence, and failure classification |
| SR5 | Support reviewer sampling and replay for grounded answer evaluation |

### Trust And Safety Requirements

| ID | Requirement |
|---|---|
| TS1 | Unsupported claims must remain below the defined guardrail threshold before scale |
| TS2 | Citation correctness must be measured separately from answer correctness |
| TS3 | Ambiguous visuals must trigger visible uncertainty, not silent confidence |
| TS4 | The feature must respect the existing Microsoft 365 permission and document access model |
| TS5 | Rollback conditions must exist for unsupported-claim rate, latency regression, and citation failure |

## 7. Success Metrics And Launch Gates

### Repo-Defined Primary Metric

**Grounded cross-modal answer rate** measures whether the answer is correct, grounded to the right source, and appropriately scoped to the available evidence.

### Launch Gates

| Metric | Baseline status | Limited preview gate | Scale gate | Notes |
|---|---|---|---|---|
| Grounded cross-modal answer rate on the core eval slice | Baseline cut required; planning assumption low-to-mid 60s | At least mid-70s | Mid-80s or better | Core slice emphasizes claim verification and contradiction tasks |
| Citation correctness | Baseline cut required | At least 85% | At least 90% | Incorrect citations are launch blockers |
| Unsupported-claim rate | Baseline cut required | At most 3% | At most 2% | Measured separately from generic answer correctness |
| Added P95 latency versus current document Q&A | Baseline cut required | Within sub-second added latency | Tighter than preview and stable | Speed matters for live document analysis |
| Re-query rate on eligible sessions | Baseline cut required | Meaningful reduction versus control | Larger and sustained reduction | Proxy for whether users still need manual repair loops |
| Verification time in moderated tasks | Baseline cut required | At least 25% faster | At least 40% faster | User-value check beyond lab metrics |
| Format parity gap | Baseline cut required | Within 10 points across supported formats | Within 5 points | Prevents one format from becoming the hidden failure surface |

## 8. Tradeoffs And Decision Criteria

| Tradeoff | Decision |
|---|---|
| Broader scope vs. trustworthy scope | Choose a narrow, auditable v1 |
| Verbose reasoning vs. fast source grounding | Favor compact grounded answers first |
| Prompt work vs. retrieval work | Prompting helps only after retrieval quality is adequate |
| Retrieval work vs. fine-tuning | Build the context path first, then decide whether data investment is justified |
| Confidence vs. honesty | Visible uncertainty is preferable to fluent overstatement |

## 9. Rollout Model

### Phase 0: Baseline And Architecture Cut

- Stand up the eval set, reviewer flow, and failure taxonomy
- Ship structure mapping, query scoping, and citation metadata in a controlled environment

### Phase 1: Limited Preview

- Enable grounded answers for a small, document-heavy cohort
- Track grounded answer quality, citation correctness, unsupported-claim rate, verification time, and latency
- Hold expansion if citation quality or unsupported-claim rate drifts

### Phase 2: Broader Rollout Decision

- Expand only if the hard slices hold up in limited preview
- Add fine-tuning only if architecture improvements do not clear the scale threshold on their own

## 10. Risks And Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Weak figure resolution makes grounded answers brittle | The product appears grounded but cites the wrong source | Make citation correctness a first-class gate |
| PDF complexity dominates the roadmap | Delivery slows while user-visible value stays low | Keep the initial workflow narrow and audit PDF-first decisions explicitly |
| Fine-tuning lifts easy slices but not contradiction-heavy work | The initiative burns time without moving the hard job | Keep the data program conditional on hard-slice failure analysis |
| Users still re-check the full document despite citations | The trust thesis weakens | Test citation patterns and jump-to-source behavior early |
| Ambiguous visuals generate overconfident answers | Trust damage outweighs apparent capability gain | Treat abstention and uncertainty as release criteria |

## 11. Kill Conditions

Lumina should be narrowed or stopped if any of the following become true:

- Architecture improvements fail to move the hard slice enough to justify limited preview
- Citation correctness stays too weak for users to audit answers safely
- Verification time does not improve even when offline quality improves
- PDF and scan complexity consume the roadmap without producing a trustworthy workflow
- Fine-tuning produces benchmark lift while unsupported claims or preview behavior worsen

## 12. Open Decisions

| Decision | Why it matters |
|---|---|
| How much value extraction to expose in v1 versus source-only grounding | Affects both latency and trust |
| Whether jump-to-source should open the exact object or just the page | Changes the UX investment size |
| How heavily to support scanned documents in the initial phase | Could change the initiative into an ingestion program |
| Whether fine-tuning should target all hard slices or only contradiction-heavy tasks | Controls data volume and schedule risk |

*Next: [Epic Hypotheses ->](epic-hypotheses.md)*
