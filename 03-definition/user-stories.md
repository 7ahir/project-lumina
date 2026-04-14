# User Stories

Lumina user stories are written against production behavior, not template completion.

## Story 1: Claim Verification With Grounded Judgment

**Release:** v1 must

**As a** finance or strategy user reviewing a document with charts and narrative
**I need** Copilot to tell me whether the visual evidence supports the claim in the text
**So that** I can use the answer without manually reconstructing the logic first

**Acceptance criteria**

- The answer states support, contradiction, or partial support explicitly
- The answer cites the figure or table it relied on
- The answer includes the key evidence, not just a generic summary
- The answer does not claim certainty when the visual is ambiguous

## Story 2: Data Extraction With Context

**Release:** v1 must

**As a** user reading a chart or table inside a report
**I need** Copilot to extract the relevant value and explain what it means in context
**So that** I do not need a second query to connect the number back to the document narrative

**Acceptance criteria**

- The answer provides the requested value or range when extractable
- The answer cites the source figure, table, or page
- The answer explains the relevance of the value to the user question
- If the value cannot be extracted reliably, the answer says so clearly

## Story 3: Cross-Reference Resolution

**Release:** v1 must

**As a** user reading a section that refers to "Figure 4" or "Table 2"
**I need** Copilot to follow that reference automatically when answering
**So that** the answer uses the evidence the document itself is pointing me toward

**Acceptance criteria**

- The answer follows explicit figure and table references when they are relevant
- The cited source matches the referenced object
- The answer does not rely only on the nearby text if the referenced visual changes the conclusion

## Story 4: Visible Uncertainty

**Release:** v1 must

**As a** user working with ambiguous, low-resolution, or incomplete visuals
**I need** Copilot to qualify or decline the answer when the evidence is weak
**So that** I am not misled by false precision

**Acceptance criteria**

- The answer marks uncertainty when the visual evidence is incomplete or unreadable
- The answer avoids fabricated values or invented chart interpretations
- The product captures the case for review so the failure mode can be analyzed later

## Story 5: Jump To Source

**Release:** v1 should

**As a** user who wants to verify the answer quickly
**I need** to jump from the answer to the cited figure, table, or page
**So that** verification takes seconds instead of a full document scan

**Acceptance criteria**

- A cited answer exposes a direct source interaction
- The destination is the correct page or object
- Returning to the answer is straightforward

## Story 6: Format-Parity Handling

**Release:** v1 should

**As a** user working across PDF, PowerPoint, and Word
**I need** the feature to behave consistently enough that I do not change my workflow by file type
**So that** Lumina feels like one capability rather than three uneven ones

**Acceptance criteria**

- Grounded answer quality stays within the format-parity threshold across supported formats
- Unsupported document types or low-confidence cases are handled explicitly
- Format-specific failures are logged with enough detail to guide roadmap decisions

## Story 7: Reviewer Replay

**Release:** v1 must

**As a** PM, researcher, or reviewer governing the rollout
**I need** to replay the evidence and answer path for sampled outputs
**So that** launch decisions can be based on inspectable failures, not aggregate scores alone

**Acceptance criteria**

- Sampled answers can be replayed with their retrieved context and cited sources
- Reviewers can mark answer correctness, citation correctness, and unsupported claims separately
- Failure modes are labeled consistently enough to drive the next iteration

*Next: [Rollout Plan ->](../04-execution/roadmap.md)*
