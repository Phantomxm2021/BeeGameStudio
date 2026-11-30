---
name: game-design-check
description: "Independently review a saved GDD before production. Trace requirements through play and find incompatible rules, scene or interface decisions, and unsupported assumptions that block the handoff."
---

# Game Design Check

Review the saved design against the confirmed requirements and current assignment. The review resolves product decisions needed for the current handoff; implementation tuning and asset construction remain downstream work.

## Review questions

- **Requirements and scope:** Trace each confirmed requirement to a rule and an observable result. Before reviewing the details of a mechanic added beyond the brief, check which core outcome or player choice needs it. If it adds implementation or verification work and the existing loop already provides that experience, explain the cost and recommend that the author defer it. If a team-proposed appearance would discard usable assets, trace the constraint to the brief or to a cue the player needs for the action. Keep unsupported styling open for production. Judge any already selected files against those requirements; a GDD review can proceed before files are selected.
- **Rule compatibility:** Follow a rule through the controls and player flow that use it. Compare its conditions, exceptions and quantities. Flag a conflict when the same situation produces incompatible actions or outcomes, whether the rule appears in prose, a diagram or a table.
- **Player-flow closure:** Walk the same passage through the rules, scene, camera, interface and feedback. Can the player locate the target, perform the action with the intended controls and reach the correct continuation, recovery or ending? Point to the blocked moment if those pieces cannot work together.
- **Basis for consequential choices:** Trace an important decision to the brief, a relevant observation or a named uncertainty to test. If the GDD borrows a case, check what was actually observed and how it affects the current player action or cue. A blocking finding needs a concrete effect on the passage or its implementation. A provisional choice with a usable test can proceed where the passage can still be built and tried.

For a concrete uncertainty, use the relevant [targeted design questions](../../references/document-checks.md). Read related clauses together and reuse guidance already in context.

## Findings and repair

Read the full numbered GDD once, alongside the complete confirmed Brief, fixed settings and relevant confirmed references. Read the file in one bounded response when it fits. Compare related rules in that material and retrieve only specific lines still needed to resolve a finding.

For a production handoff, the final Chat response is a JSON array of outstanding blocking findings. Each entry is one sentence or paragraph in the requested language with the GDD lines, triggering situation and consequence. Return an empty array (`[]`) when all blockers are resolved. When deferring a mechanic would resolve several findings, give that option once and identify the affected rules. Group agreeing duplicates separately for the author to consolidate. The original author revises the saved GDD and verifies the changed clauses.

When asked to recheck, use the prior finding and the author's changed lines with any directly linked rules. Read those lines together if you need to verify the saved file. A matching duplicate calls for author cleanup and does not reopen the independent review.

For a separately requested design audit, report each source-backed finding once with its concrete impact. Equally valid preferences and downstream implementation choices are not design defects. For explicitly assigned repair, verify the affected rules and preserve unrelated confirmed decisions.

