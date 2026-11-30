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

Use [Grill Me](../grilling/SKILL.md) to ask about the difference most likely to change the game. When the user can answer from experience, ask now and wait. Bring references into the conversation when seeing the difference would help them answer. A genre and build settings alone leave direction open.

After a reply changes the intended experience, revisit how the player should see the world: where they look from, what fills the frame and which visual qualities convey the mood. Keep explicit preferences. For delegated choices, use [GRL](../../references/grl-research.md) to compare treatments suited to this answer, including an alternative to earlier favorites when they still compete. Reuse earlier evidence where it answers the new question.

When play, look and overall experience are clear or delegated, describe the chosen moment and the tradeoff that settled it. Carry open visual decisions into the scene and interface sketches.

## 3. Design how the game plays

Define the required features for the chosen activity. Connect the mechanisms into the player's flow from first contact through the relevant actions, consequences and changes in play to recovery or an ending. Place teaching, new decisions and changes in stakes where they serve the brief. Walk through the rules and select the passage that delivers the intended experience at MVP scope.

## 4. Let art direction lead the scene and UI/UX together

Use [Art direction](../game-art-director-expert/SKILL.md) to sketch competing whole frames at play size where the look is open. Keep the player moment fixed; vary viewpoint, spatial arrangement and visual treatment. Could the same frame serve the discarded experience with only new labels or colors? If so, identify the shared constraint or try a composition that better expresses the chosen experience.

Develop [scene](../game-scene-designer/SKILL.md) and [UI/UX](../game-ui-ux-designer/SKILL.md) on that frame. Resolve space, sightlines, controls and feedback together. Revise the composition and art when the action is hard to read or operate. A thumbnail or rough diagram is enough to compare. Inspect user files, project assets and [Library samples](../../references/resource-selection.md) if their visual or motion properties could change the direction's fit.

## 5. Assemble and review the GDD

Once the player flow and joint visual design fit, assemble the complete MVP design in `docs/GDD.md`. Use the user's title or a short project title as the first level-one heading. Document the experience, scope, flow, rules, art, playable space and interface at buildable detail. Put the observed case, discarded alternative and reason beside major choices. Specify what remains to test in the first build.

Give any delegated GDD author and the independent native [reviewer](../game-design-check/SKILL.md) the original brief, the user's actual interview answers and qualifications, fixed settings, chosen direction and its evidence. The reviewer reads the saved GDD in a fresh context. Resolve blocking findings before implementation. Nonessential art and tuning may remain open.

## Build the first playable version

Use the [content pipeline](../game-content-pipeline-engineer/SKILL.md) to select and integrate suitable files for the passage. Follow its source order for gaps. Use actual delivery paths to bind assets to the objects, actions and feedback they serve. Keep replaceable presentation separate from gameplay rules. If a core asset is unavailable, identify the affected action and continue with the parts that can be tried.

Assemble the agreed scene, interface and rules in the selected engine. Use [Phaser 4](../phaser4-gamedev/SKILL.md) or [Three.js](../threejs-gamedev/SKILL.md) when that is the selected runtime. Finish the agreed passage with normal player controls before expanding it.

## Let play determine the next change

Play the core passage on each delivery target in scope using normal controls. Compare actions, cues and outcomes with the brief or GDD, including essential transitions and recovery. Honor explicit acceptance commitments. Use [browser playtest](../game-playtest-performance/SKILL.md) for web builds. Report editor and target-device evidence separately.

Outside those checks, sample the changed case with the greatest potential impact on play. Expand only when an issue or separate risk could block the agreed experience.

- The player understands the goal but the action fails or responds at the wrong time: inspect input, rules, timing or collision.
- The action works but the player misses the opportunity or misreads the result: inspect the actual asset and state binding, framing, contrast, feedback or UI at play speed.
- The controls and cues work but the player has no reason to make the intended decision: revisit the rule or encounter in the GDD. Confirm any change to the user's agreed intent.

Fix the observed cause and replay the affected moment. Stop when those checks are done and no observed issue blocks the agreed experience. If a check is blocked, report the outcome as unverified and explain why. Deliver the build with observed results and remaining issues.

## Skill responsibilities

| Current task | Skill |
| --- | --- |
| Establish the user's intent for a game with open direction or an interview they request | [Grilling](../grilling/SKILL.md) |
| Break down a brief, define player actions and consequences, or tune the rules | [Game systems](../game-systems-designer-expert/SKILL.md) |
| Lead the visual direction for the playable world and interface | [Art direction](../game-art-director-expert/SKILL.md) |
| Shape the playable space, camera and encounters, or check access and sightlines | [Scene design](../game-scene-designer/SKILL.md) |
| Compose the view around the player's decisions, controls and feedback | [UI/UX](../game-ui-ux-designer/SKILL.md) |
| Define how an action should respond, or tune input timing, movement and impact | [Controls and feel](../game-feel-designer/SKILL.md) |
| Find, prepare and hand off art, animation or audio that conveys the intended action or state | [Content pipeline](../game-content-pipeline-engineer/SKILL.md) |
| Define or implement a body-scale XR interaction involving reach, tracking or comfort | [Spatial gameplay](../spatial-computing-game-expert/SKILL.md) |
| Independently review the saved GDD against the brief | [Design review](../game-design-check/SKILL.md) |
| Implement or debug gameplay in the project's chosen engine | [Phaser 4](../phaser4-gamedev/SKILL.md) or [Three.js](../threejs-gamedev/SKILL.md), when applicable |
| Play a browser build with the intended controls or reproduce a player-visible defect there | [Browser playtest](../game-playtest-performance/SKILL.md) |
