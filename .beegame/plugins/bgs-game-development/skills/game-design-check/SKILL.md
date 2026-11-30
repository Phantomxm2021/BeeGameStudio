---
name: game-design-check
description: "Independently review a saved GDD before production. Trace requirements through play and find incompatible rules, scene or interface decisions, and unsupported assumptions that block the handoff."
---

# Game Design Check

Review the saved design against the confirmed requirements and current assignment. The review resolves product decisions needed for the current handoff; implementation tuning and asset construction remain downstream work.

## Review questions

- **Requirements and scope:** Trace each confirmed requirement to a rule and an observable result. Before reviewing a mechanic added beyond the brief, check which core outcome or player choice needs it. If the existing loop already delivers that experience, explain the added cost and recommend deferring it.
- **Asset constraints:** Trace any GDD restriction on first-build asset selection to a confirmed user requirement or a cue a player needs in the core passage. Flag a production method fixed by team preference or an unverified asset gap and return that choice to the content pipeline. Review already selected files against the same requirements when available. The GDD can be reviewed while file selection is open.
- **Rule compatibility:** Follow a rule through the controls and player flow that use it. Compare its conditions, exceptions and quantities. Flag a conflict when the same situation produces incompatible actions or outcomes, whether the rule appears in prose, a diagram or a table.
- **Player-flow closure:** Walk the same passage through the rules, scene, camera, interface and feedback. Can the player locate the target, perform the action with the intended controls and reach the correct continuation, recovery or ending? Point to the blocked moment if those pieces cannot work together.
- **Basis for consequential choices:** Trace an important decision to the brief, a relevant observation or an open design question. If the GDD borrows a case, check what was actually observed and how it affects the current player action or cue. A blocking finding needs a concrete effect on the passage or its implementation. A provisional choice can proceed when the team has enough direction to build the passage.

For a concrete uncertainty, use the relevant [targeted design questions](../../references/document-checks.md). Read related clauses together and reuse guidance already in context.

## Findings and repair

Read the full numbered GDD once, alongside the complete confirmed Brief, fixed settings and relevant confirmed references. Read the file in one bounded response when it fits. Compare related rules in that material and retrieve only specific lines still needed to resolve a finding.

For a production handoff, the final Chat response is a JSON array of outstanding blocking findings. Each entry is one sentence or paragraph in the requested language with the GDD lines, triggering situation and consequence. Return an empty array (`[]`) when all blockers are resolved. When deferring a mechanic would resolve several findings, give that option once and identify the affected rules. Group agreeing duplicates separately for the author to consolidate. The original author revises the saved GDD and verifies the changed clauses.

When asked to recheck, use the prior finding and the author's changed lines with any directly linked rules. Read those lines together if you need to verify the saved file. A matching duplicate calls for author cleanup and does not reopen the independent review.

For a separately requested design audit, report each source-backed finding once with its concrete impact. Equally valid preferences and downstream implementation choices are not design defects. For explicitly assigned repair, verify the affected rules and preserve unrelated confirmed decisions.

