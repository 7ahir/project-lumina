# Validation Plan: Targeted User Interviews

Lumina is grounded in public product context and repo analysis. The next validation step is direct user work with document-heavy operators who can tell us whether the proposed wedge is correct.

## Objective

Pressure-test four questions:

1. Is claim verification the highest-value cross-modal workflow slice?
2. Does visible source grounding materially reduce verification effort?
3. Which document formats and visual types create the most trust friction?
4. What failure is worse in practice: abstaining too often or answering too confidently?

## Target Participants

| Segment | Target count | Recruitment path | Screening criteria |
|---|---|---|---|
| Financial analysts or finance managers | 4-5 | Professional network, LinkedIn outreach, finance communities | Reviews decks or reports with charts at least weekly |
| Compliance, legal, or audit operators | 4-5 | Professional associations, direct outreach, advisory contacts | Works with tables, filings, or risk dashboards |
| Strategy, research, or operations leads | 4-5 | Professional network and domain communities | Uses AI tools to synthesize long-form documents with visuals |

## Interview Structure

| Section | Purpose | Example prompts |
|---|---|---|
| Recent workflow | Anchor the conversation in real behavior | "Walk me through the last document where the chart changed your conclusion." |
| Failure recovery | Understand what users do when the assistant is directionally wrong | "What did you do when the answer missed the visual evidence?" |
| Verification behavior | Learn how much traceability matters | "What would make you trust the answer enough not to re-check the whole file?" |
| Tradeoff tolerance | Force a real prioritization | "Would you rather get a slower grounded answer, or a faster answer that might need rework?" |
| Prototype reaction | Test the initiative frame without feature theater | "If the answer cited Figure 3 and showed uncertainty, would that materially change usage?" |

## Signals To Validate

| Signal | Why it matters |
|---|---|
| Users describe the wedge as verification, not generic summarization | Confirms Lumina is targeting the right job |
| Users prefer fast source grounding over longer reasoning displays | Supports a grounded-answer-first design |
| PDF and presentation workflows dominate the pain | Strengthens the initial surface focus |
| Users tolerate abstention when ambiguity is visible | Justifies stronger uncertainty and rollback rules |

## Signals That Would Weaken The Initiative

| Signal | Consequence |
|---|---|
| Users mostly want broader summarization, not cross-modal verification | Lumina is solving a narrower problem than the market values |
| Users do not care about source grounding | The UX thesis weakens and the initiative becomes a pure model-quality bet |
| The pain is concentrated in heavily scanned or low-quality documents | OCR and ingestion become the real first problem |
| Users prefer manual review regardless of output quality | The workflow may be less productizable than assumed |

## Risks In The Research

| Risk | Mitigation |
|---|---|
| Interviewing only AI-forward users | Recruit at least a few skeptical operators who use Copilot cautiously |
| Talking in solution language too early | Anchor on recent behavior before showing any framed concept |
| Over-weighting one domain | Keep finance, compliance, and strategy balanced in the sample |
| Getting enthusiasm without commitment | Ask what behavior would actually change, not what sounds useful |

*Next: [Discovery Synthesis ->](discovery-synthesis.md)*
