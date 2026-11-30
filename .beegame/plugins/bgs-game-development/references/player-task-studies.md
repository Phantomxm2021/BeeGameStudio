# Organize game interfaces around player tasks

Use for an open UI/UX choice that changes how a player enters, acts in or returns to play. Pick the relevant situation and compare treatments within the brief, supported devices and available art. Keep the choice with the passage it affects in the current design.

## Organize information and actions

Ask what the player knows, what they are trying to do, and how much attention the action allows. Decide which information is needed now, which can be requested, and what the game leaves for the player to discover. Lay out the playfield, its cues and its controls together. Compare what stays visible and actionable when the player moves to a different task or when space changes.

| Player task | Information and action relationship to construct | Tradeoff to resolve |
| --- | --- | --- |
| Enter or resume | Make an intended first action available with enough context to take it. Restore a recognizable place, goal or selection when the player returns | Starting immediately preserves momentum. A choice or orientation view can establish intent when the player has real alternatives or has lost context |
| Read while acting | Keep decision-critical state available for brief glances; show an immediate event near its meaningful subject when useful, then retain the resulting state | Persistent HUD, local marks and contextual cues compete differently with the action. Too little context can hide a threat; repeating everything creates competing signals |
| Inspect or operate one subject | Retain the selected subject's identity and relevant context while exposing its current state, available action and consequence | A world-attached control can clarify ownership but be occluded or too small; a stable detail view can aid reading but separate the action from its subject |
| Compare or organize alternatives | Keep candidate, baseline and decision-relevant attributes visible together; expose differences without losing item identity, selection or collection position | Side-by-side detail, aligned fields, filtering or a compact summary can serve different amounts of information. A summary can hide a decisive property; repeated opening and closing forces memory-based comparison |
| Plan then commit a spatial action | Keep the board/map and affected subjects connected to range, cost, targets or queued intent; distinguish a provisional choice from the confirmed consequence | A preview must follow the real rules. Dense overlays can obscure terrain, while separate lists can conceal spatial relationships. Cancel/edit/commit follow the actions the game actually offers |
| Navigate, return or recover | Retain useful category, selection and scroll/focus context; make the next legal action and return destination understandable | A quick repeated task needs a shorter path than a rare consequential commitment. Error feedback should preserve usable work instead of unnecessarily restarting the whole interaction |
| Coordinate with another player | Make action ownership and relevant shared state clear. Place shared or directed signals where the intended player can act on them | Shared information can support planning. A directed cue can protect attention or preserve a role's private information |

For discovery, compare a direct instruction, a cue in the environment and a safe attempt with a legible consequence. The right amount to reveal depends on whether the challenge is making an inference or executing a known action. Use [guidance and progression](player-guidance-and-progression.md) for learning over several encounters. When planning or inspecting a subject, keep the information needed for the decision connected to it. On a narrow device, reflow that relationship first and check whether the player can still see and reach the next action.

Browsing, selecting and activating are distinct actions even when they share a control. On the chosen device, provide a usable path to the selected item and its actions; pointer hover alone cannot serve touch or focused navigation. For a drag operation, keep the source, destination and accepted/rejected result understandable, including cancellation. Device-to-action mapping uses the existing [interaction guidance](../skills/game-feel-designer/SKILL.md); the UI owns how selection and the result are communicated.

## Follow the player across states

Consider a navigation task in an original exploration game. If the experience is recognizing the landscape, use sightlines and recognizable landmarks during movement. A route view can show places the player has already found and let them select a destination, then return them to the same view with the selected landmark recognizable. If the task is an urgent return before a known hazard, keep the critical route cue and remaining opportunity visible during movement. Use a layout that preserves the space needed to steer or dodge. A compact route cue and a full planning view can solve different moments in either version.

Check the choices as one passage. Can the player open the route view, recognize their location, act on a choice, tell whether it was accepted, and resume with the position and controls they expect? If entering a mode interrupts play, decide what happens to movement, selection and uncommitted work on both confirm and cancel. When space is tight, test whether a reflow preserves those relationships at the actual play size. Carry the selected subject and context into the [motion and input handoff](motion-language.md#input-and-state-lifecycle).

Use [visual production](visual-production.md#explore-the-unresolved-appearance) when art and layout choices affect each other. A still can show what fits together; use the actual play sequence for focus, feedback, timing and recovery. When the decision depends on whether newcomers discover an action, use an uncoached player observation when available.

Find actual game screens and sequences for the open player task through [GRL](grl-research.md#find-evidence-for-the-same-player-moment).

## Concrete task studies

### Read during combat: Hades

Use the [shared published combat picture](ui-visual-hierarchy.md#hades-dense-painting-combat-emphasis-and-distributed-hud), sourced from the [developer/publisher gallery](https://store.steampowered.com/app/1145360/Hades/). Its early-version image shows a boss bar, ability icons and player health at different scales around the exposed fight, while a bright attack shape emphasizes a local event. This separates sustained state from immediate consequence. Apply that relationship to the current game's actual glance decisions; copying those positions or adding the same readouts would not establish a useful HUD. The still does not establish response timing or player comprehension.

### Choose equipment: Diablo III

Blizzard's [item-comparison development account](https://news.blizzard.com/en-gb/article/20120910/diablo-then-now-item-comparison-evolution) describes reducing equipment-review interruption, comparison tooltips and a quick-equip path. It also explains how overly generalized stat summaries became misleading and were revised. For a comparison task, keep the candidate and relevant baseline available together, with a summary that does not conceal the deciding property. The UI presents the game's actual calculations; this example does not authorize new stat formulas, a quick-equip feature or declaring one item universally better. This is a developer account, not a new observation of live interaction.

### Plan a turn: Into the Breach

Matthew Davis's [GDC design postmortem](https://media.gdcvault.com/gdc2019/presentations/Into%20the%20Breach%20Postmortem%20Final.pdf#page=14), especially slides 14 and 27–35, relates disclosed enemy attacks to the problem of showing each target and attack type on the board. The useful UI relationship is threat → affected place/subject → available counteraction, so the player can reason before committing. Preserve that spatial relationship when using a preview or contextual detail instead of replacing it with disconnected text. Their project-specific mechanical constraints are not requirements for another game; an assigned UI change preserves its existing rules. This source does not validate the current game's preview or difficulty.

### Act in the world, then organize items: Minecraft

The official [controls guide](https://www.minecraft.net/en-us/article/minecraft-controls) distinguishes targeting a world object and using the selected hotbar item from opening the inventory, moving items and returning to the main view. The useful separation is between acting on a visible subject and manipulating a collection; each retains different context. Apply it by keeping selected tool/subject identity meaningful during world action and preserving useful collection context when returning from item work. A separate menu is not necessary for every world action. The guide covers different devices; borrow the relationship, not a universal button binding, inventory grid or pixel-art treatment.

## General task and transition studies

[Nintendo’s UI/UX role overview](https://www.nintendo.co.jp/jobs/introduction/design/work03.html) describes how imagery and text support play. The [Zelda UI interview](https://www.nintendo.co.jp/jobs/keyword/150.html) discusses choosing what deserves emphasis and how the interface expresses the game’s character. Apply the observation that addresses the current player task and verify it in the project’s own interface.
