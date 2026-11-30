---
name: game-systems-designer-expert
description: "Break down a game brief and design the rules of play. Use to identify open choices, define the core loop and its outcomes, or tune challenge, progression and economies."
---

# Game Systems Designer

## Break down the brief

For a new game, separate explicit requirements from genre expectations and delegated choices. Ask what could make this game worth playing and what each plausible experience needs to let the player do. For a brief that only names a genre or activity, consider distinct ways that activity could be satisfying. Follow the player through the moments that matter to those possibilities, which can include learning, acting under changing conditions, recovering or leaving play. One moment can serve several purposes.

Split those moments into player needs and the mechanisms that could serve them. Distinguish a capability the experience requires from a feature that is only one way to provide it. Ask what decisions, states, outcomes and feedback are needed and which units depend on each other. Use the [core-loop method](../../references/core-loop-contract.md) to find the choice that matters. Identify which unresolved choices materially affect the experience, gameplay or what the player sees. When those choices depend on an open experience direction or another unresolved user preference, use the [game direction interview](../grilling/SKILL.md#game-direction-interview). Carry the user's answers and expressly delegated decisions into case research before choosing the player's verb, control model or supporting features.

## Define and check the rules

Resolve the assigned rule, state transition or numerical question. Use [GRL](../../references/grl-research.md) to compare how actual games address consequential open choices. Select rules and features for the consequences they produce across the player flow. Preserve the user-confirmed behavior and the concrete observation that informs a choice. If timing, expression or enjoyment remains uncertain, name the open design choice and how it affects the player.

Base the GDD on the user's latest choices in the conversation. Give each rule one definition. A sentence can show what triggers a change and what the player sees. When several conditions compete, a table can make the different outcomes clearer. Use that same definition when describing controls or tracing a playable passage.

When the brief requires an action or route before a consequence, keep that prerequisite in the rule, including who performs it and when the consequence becomes possible. Preserve its stated quantities and exceptions. Resolve competing order/recovery definitions when they change player-visible outcomes. Controller/cadence coefficients stay implementation or tuning choices unless those values are the design question.

Walk the interacting rules through the same playable situation and their recovery paths. Where a change only raises execution difficulty, describe what becomes harder. Add a separate progression or economy only if it serves the experience.

## Detail for the current question

- [Core loops](../../references/core-loop-contract.md): actions, consequences and the player promise. For competing purposes of the same action, see the [worked gameplay choice](../../references/choosing-the-core-action.md).
- [State boundaries](../../references/state-machine-rules-boundary.md): transitions, simultaneous outcomes and recovery.
- [Parameter analysis and tuning](../../references/parameter-boundary-model.md): units, evidence types, legal calculations and targeted tuning; [growth curves](../../references/scaling-curve-models.md) or [economy](../../references/economy-balancing-spec.md) only for those quantitative questions.
- [Experience questions](../../references/experience-questions.md): assigned critique or an agency/repetition problem, not a GDD checklist.

When implementing or tuning, distinguish numerical causes from control, information or level defects, and observe the smallest interaction that could contradict the affected rule. Preserve valid results when their substantive inputs have not changed.
