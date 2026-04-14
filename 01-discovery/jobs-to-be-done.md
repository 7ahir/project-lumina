# Jobs To Be Done: Document-Heavy Knowledge Work

Lumina focuses on users who already work inside Microsoft 365 and need Copilot to help with high-consequence document interpretation rather than generic drafting.

## Primary User Groups

| User group | Typical document types | Why Lumina matters |
|---|---|---|
| Financial analysis | Earnings reports, investor decks, operating reviews | They need Copilot to reconcile narrative claims with charts and tables before sharing conclusions |
| Compliance and legal review | Regulatory filings, risk registers, policy packs | They need grounded answers that can survive audit and review |
| Research and strategy | Research papers, competitive decks, technical briefs | They need rapid synthesis across dense narrative and visual evidence |

## Core Functional Jobs

| Job | What success looks like | What breaks today |
|---|---|---|
| Verify whether a textual claim is supported by a chart or table | Copilot returns a clear judgment with the cited source visual | The answer stays text-heavy or visually ungrounded |
| Extract a data point and explain it in context | Copilot provides the number, source, and surrounding narrative implication | The answer describes the visual without using the data |
| Resolve a cross-reference such as "see Figure 4" | Copilot follows the reference and pulls the right evidence into the answer | The system loses the reference chain between text and figure |
| Detect contradictions between narrative and visual evidence | Copilot flags the mismatch instead of smoothing it over | Fluent language hides the conflict instead of exposing it |

## Trust Jobs

| Trust job | Why it matters |
|---|---|
| Verify the source quickly | Users need to confirm the model used the right chart or table without scanning the whole file |
| See uncertainty when the evidence is weak | A qualified answer is safer than an overconfident one |
| Get consistent behavior across formats | Reliability matters more than isolated impressive demos |

## Failure Costs

| Failure mode | Cost to the user |
|---|---|
| Silent omission of a relevant visual | The conclusion may be directionally wrong while still sounding polished |
| Missing or incorrect citation | Verification time stays high and trust stays low |
| Inconsistent format handling | Users develop avoidance behavior and narrow Copilot to low-risk tasks |
| Overconfident wrong answer | The product becomes unsafe for higher-value analytical work |

## Design Implications

- Claim verification is the wedge job because it combines frequency, business consequence, and user visibility.
- Visual grounding is not a cosmetic trust layer. It is part of the core workflow.
- The initiative should prefer fast, correct, bounded answers over broad but brittle "full document intelligence" claims.
- Product quality must be judged by verification speed and answer reliability, not by answer length.

*Next: [Validation Plan ->](validation-plan.md)*
