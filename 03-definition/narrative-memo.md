# Narrative Memo: Lumina

If Lumina ships well, the user-visible promise is simple:

Ask Microsoft 365 Copilot whether the chart supports the narrative, and get a grounded answer that points to the exact figure or table it used. If the evidence is weak or ambiguous, the product says so instead of bluffing.

## Why This Memo Exists

This memo forces one product judgment the rest of the dossier only implied: when Lumina should answer directly, when it should return partial support, and when it should abstain.

If that rule stays vague, the launch bar is fake. The failure mode Lumina is designed to remove is simple: a polished answer that never touched the visual evidence that should have changed the conclusion.

## The V1 User Promise

Lumina gives users a bounded answer they can audit quickly:

- which visual source informed the answer
- whether the source supports, contradicts, or only partially supports the claim
- when the model cannot verify the answer safely enough to answer directly

## The V1 Scope

The v1 experience centers on a narrow set of high-value tasks:

- claim verification against charts or tables
- data extraction with surrounding narrative context
- figure and table reference resolution
- contradiction detection within a single document

## The V1 Judgment Call: Abstain, Hedge, Or Answer

Lumina uses three answer modes:

1. Answer directly when the cited figure, table, or page is resolved correctly and the evidence is readable enough to support the conclusion.
2. Return partial support when the evidence is mixed, incomplete, or directionally supportive but not strong enough for a clean yes or no.
3. Abstain explicitly when the source cannot be resolved, the extraction confidence is too weak for a numerical or directional claim, or the answer would otherwise force the system to guess.

The operating rule is simple: Lumina should prefer a visible abstention over a fabricated detail, and a partial-support judgment over a falsely binary answer.

## What That Looks Like

> User: "Does the operating margin chart support management's efficiency claim?"
>
> Copilot: "Partially. Figure 2 on page 6 shows margin improvement in the second half, but not in the first half. The narrative is directionally right, but the chart does not support a uniform improvement across the full period."

That answer is useful because it is bounded, sourced, and easy to audit. A weak alternative would have been either a confident "yes" or a vague summary of the paragraph near the chart.

## What Does Not Ship In V1

- Multi-document comparison
- Broad "understands any document" claims
- Always-on reasoning traces for every user
- A separate Lumina product surface or SKU

## Launch Consequence

Lumina should not broaden if abstentions are rare because the product is bluffing, and it should not broaden if abstentions are common because the scope is still too loose. The rollout only works if users can tell the difference between a supported answer, a partial-support answer, and an honest stop.

The point of Lumina is not to make Copilot sound smarter. The point is to make Copilot more dependable on the kinds of document questions that determine whether users trust it for real analytical work.
