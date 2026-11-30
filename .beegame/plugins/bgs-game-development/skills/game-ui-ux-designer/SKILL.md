---
name: game-ui-ux-designer
description: "Design how players see, act in and move through a game. Use for whole-screen composition, how information and controls share space with play, visual treatment, feedback, accessibility and motion."
---

# Game UI/UX Designer

## Compose around the player's decision

For a new design, make the first whole-screen sketch with [Scene](../game-scene-designer/SKILL.md) using the chosen [art direction](../game-art-director-expert/SKILL.md). Start at a meaningful moment of play. Show what the player is trying to achieve, what they see and operate to give the intended input, and what changes on screen when the game responds. Show the resulting state or next action on the sketch, using a second rough view only if the composition meaningfully changes.

Let the action determine what gets space. A board, inventory, panel or menu can be the primary play surface when the player makes the game's decisions there. Keep an area persistent when it serves a recurring decision, input or orientation need during the passage. Show brief or local cues in context and make reference material available on request. Add headers, sidebars and card groups only when they serve an actual player task. Keep time-sensitive cues near the action and deciding attributes together when the player stops to compare them. Use [player task studies](../../references/player-task-studies.md#organize-information-and-actions) and [whole-screen composition](../../references/ui-visual-hierarchy.md#read-the-relevant-picture) for these tradeoffs. When the arrangement is open, inspect actual `ui_ux` views in [GRL](../../references/grl-research.md#find-evidence-for-the-same-player-moment) that address the same player task. Compare what each arrangement keeps visible and operable before and after input.

Use [type and copy by information role](../../references/type-and-copy.md#choose-treatments-by-information-role) to distinguish titles, short cues and frequently scanned values.

For new complete games, default to Simplified Chinese and English with an in-game language choice. Respect explicit language requirements and preserve existing localization on focused repairs. See [language and copy](../../references/type-and-copy.md#localize-the-player-facing-expression) for text, fonts and switching. Voice translation is optional when requested.

For missing UI art, follow the [asset source order](../game-content-pipeline-engineer/SKILL.md#acquire-and-deliver-usable-files). Open the supplied kit before sizing controls from its [artwork and insets](../../references/production-integration.md#ui-artwork-at-runtime-size). The runtime owns live text, layout and hit areas. At the smallest supported size in each orientation, check that the opening action is visible before scrolling or moving focus, localized labels fit their faces, and in-play cues leave their subjects readable. If a label clips or a control misses input, [measure the runtime layout](../../references/layout-calculation.md#container-and-control-geometry).

## Make actions tangible and truthful

Acknowledge input promptly and show success when the game confirms it. Keep keyboard focus visible, with a touch path for essential actions that also have a hover treatment. Give conditional HUD cues a real trigger and check the information the player needs when they appear. When a new input is taught during uninterrupted play, see [cue timing across a player handoff](../../references/teaching-during-an-action.md).

When an interaction needs an audible response, use [sound feedback](../../references/sound-composition.md#from-meaning-to-audible-treatment) to choose a cue for the confirmed event and its frequency.

## Build state-change motion

Connect the triggering action and current focus to the destination’s next available action. Use a cut for immediate repetition, a deliberate break or a static treatment. For an animated transition, follow the [motion and input lifecycle](../../references/motion-language.md#input-and-state-lifecycle). Show the departing surface through its exit, disable departing controls, and give focus to the destination. Use the actual input to check the handoff at play speed, including the reduced-motion alternative where applicable.

When choosing how the movement should look and feel, see [motion language](../../references/motion-language.md#let-meaning-and-material-choose-the-motion).

For an interface placed in XR space, use [spatial interface construction](../../references/spatial-interface.md) for anchoring, gaze, gestures and tracking loss. Use [spatial gameplay](../spatial-computing-game-expert/SKILL.md) for locomotion and room constraints.
