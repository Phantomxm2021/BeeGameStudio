---
name: game-development-workflow
description: "Turn a game brief into a playable MVP. Research open gameplay choices, design the player flow and the game's art, scene and UI together, then review the GDD, integrate assets and playtest."
---

# Game Development Workflow

## Choose the starting point

Read the request and fixed settings. Explore open direction for a new game. For an approved GDD, resumed session or scoped change, continue from settled decisions.

## 1. Explore what this game could be

Use [Game systems](../game-systems-designer-expert/SKILL.md) to separate requirements from genre habits. Where direction is open, sketch different games that honor the brief. Describe the same moment in each: what the player does, notices and cares about, and how it looks or feels. If the descriptions still fit each other after changing the names, explore a different choice. Keep specified mechanics or visuals fixed and explore where the user left room.

## 2. Shape the direction with the user and GRL

Use [Grill Me](../grilling/SKILL.md) when an unresolved user choice could meaningfully change the game. Ask about the highest-impact difference and wait for the answer. Bring references into the conversation when seeing the difference would help.

When a reply changes the experience, revisit viewpoint, composition and mood. For delegated choices, use [GRL](../../references/grl-research.md) to compare treatments that fit the brief, including alternatives to early favorites. Reuse evidence that answers the new question.

When the consequential choices about play, look and overall experience are answered or explicitly delegated, describe the chosen moment and the tradeoff that settled it. Carry visual details that remain flexible into the scene and interface sketches.

## 3. Design how the game plays

Connect the required mechanics into a player flow from first contact through actions, consequences and changes in stakes to recovery or an ending. Plan where the player learns and makes new decisions. Walk through the rules and choose the passage that delivers the intended experience at MVP scope.

## 4. Let art direction lead the scene and UI/UX together

Use [Art direction](../game-art-director-expert/SKILL.md) to sketch competing whole frames at play size where the look is open. Keep the player moment fixed; vary viewpoint, spatial arrangement and visual treatment. Could the same frame serve the discarded experience with only new labels or colors? If so, identify the shared constraint or try a composition that better expresses the chosen experience.

Develop [scene](../game-scene-designer/SKILL.md) and [UI/UX](../game-ui-ux-designer/SKILL.md) on that frame. Resolve space, sightlines, controls and feedback together in a rough sketch. Before choosing how to produce core art, inspect suitable user or project files, then [Library samples](../../references/resource-selection.md) for missing roles. Use what works at play size; carry gaps into production.

## 5. Assemble and review the GDD

Assemble the MVP design in `docs/GDD.md` under the user's title or a short project title. Distinguish user requirements from team choices about MVP scope. Describe player flow, rules, visual direction, scenes and interface at buildable detail. Identify user-confirmed appearance and required player cues. For major choices, record the evidence, alternative and reason. Keep unresolved design questions with the choices they affect. Leave test procedures and coverage to QA; retain any user-requested delivery checks in the brief.

Spawn a separate native sub-agent to [review the saved GDD](../game-design-check/SKILL.md) in a fresh context. Give the reviewer and any delegated author the original brief, interview answers, fixed settings, chosen direction and evidence. Have the reviewer check rules, player flow and any restriction on first-build assets.

If the native tool is missing or rejects the request, report the missing tool or returned error and leave the design awaiting independent review. While waiting for the reviewer's report, only prepare work independent of the design. Resolve blocking findings in the GDD, ask the same reviewer to recheck the affected decisions, and wait for that report. Start implementing the reviewed design once the latest report clears the blockers.

## Build the first playable version

Use the [content pipeline](../game-content-pipeline-engineer/SKILL.md) to inspect and integrate available files that let players read and play the core passage. Adapt open visual details around suitable assets and preserve the user's confirmed requirements. Follow the pipeline's source order for uncovered roles. Use actual delivery paths to bind assets to the objects, actions and feedback they serve. Keep presentation replaceable for a later reskin. If a core asset is unavailable, identify the affected action and continue with the parts that can be tried.

Assemble the agreed scene, interface and rules in the selected engine. Use [Phaser 4](../phaser4-gamedev/SKILL.md) or [Three.js](../threejs-gamedev/SKILL.md) when that is the selected runtime. Finish the agreed passage with normal player controls before expanding it.

## Let play determine the next change

Play one representative core passage on each delivery target in scope. Verify the agreed actions, cues, outcomes and recovery through normal controls. Use [browser playtest](../game-playtest-performance/SKILL.md) for web builds. Report editor and target-device evidence separately.

Honor explicit acceptance commitments and sample the change most likely to affect play. Expand when a distinct risk or observed failure could block the agreed experience.

- The player understands the goal but the action fails or responds at the wrong time: inspect input, rules, timing or collision.
- The action works but the player misses the opportunity or misreads the result: inspect the actual asset and state binding, framing, contrast, feedback or UI at play speed.
- The controls and cues work but the player has no reason to make the intended decision: revisit the rule or encounter in the GDD. Confirm any change to the user's agreed intent.

Fix the observed cause and replay the affected moment. Stop when those checks are done and no observed issue blocks the agreed experience. If a check is blocked, report the outcome as unverified and explain why. Deliver the build with observed results and remaining issues.

## Skill responsibilities

| Current task | Skill |
| --- | --- |
| Clarify open decisions with the user | [Grilling](../grilling/SKILL.md) |
| Break down a brief or design and tune the rules | [Game systems](../game-systems-designer-expert/SKILL.md) |
| Lead the visual direction for the playable world and interface | [Art direction](../game-art-director-expert/SKILL.md) |
| Shape the playable space, camera and encounters | [Scene design](../game-scene-designer/SKILL.md) |
| Compose the view around the player's decisions, controls and feedback | [UI/UX](../game-ui-ux-designer/SKILL.md) |
| Tune input, movement and impact | [Controls and feel](../game-feel-designer/SKILL.md) |
| Find, prepare and hand off art, animation or audio | [Content pipeline](../game-content-pipeline-engineer/SKILL.md) |
| Design or implement XR reach, tracking or comfort | [Spatial gameplay](../spatial-computing-game-expert/SKILL.md) |
| Independently review the saved GDD against the brief | [Design review](../game-design-check/SKILL.md) |
| Implement or debug gameplay in the project's chosen engine | [Phaser 4](../phaser4-gamedev/SKILL.md) or [Three.js](../threejs-gamedev/SKILL.md), when applicable |
| Play a browser build with the intended controls or reproduce a player-visible defect there | [Browser playtest](../game-playtest-performance/SKILL.md) |
