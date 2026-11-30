# Playtest Checklist

Choose the checks relevant to the requested browser QA pass or observed defect.

## Opening and core passage

- Does the game boot into a useful first state?
- Are the main verbs obvious and responsive?
- Does the HUD remain readable over gameplay?
- Does the first playable screen prioritize play over dashboard chrome?
- Can the player see the subject and information needed for the current action together?
- Do pause, failure, and recovery states work?
- Does the game survive viewport changes?

## 2D checks

- sprite baseline consistency
- hit, hurt, and attack timing
- command menu focus and input state
- tile or platform readability
- particle or camera effects obscuring gameplay

## 3D checks

- camera control stability
- camera and menu-state handoff
- depth readability
- persistent overlay weight versus scene readability
- whether the player can find a needed detail in time or an open overlay blocks the action
- resize and aspect-ratio handling
- renderer fallback or context-loss handling
- material and lighting stability across states
- GLB asset and texture streaming behavior
- collision proxy alignment
- GPU bottlenecks isolated with capture tools when needed

## Browser checks

- desktop and mobile viewports
- input modality differences
- safe-area insets where they affect visible controls
- reduced-motion behavior
- pause behavior when focus changes
- pointer-lock and camera-input release when overlays open
- React state and scene state synchronization for React Three Fiber transitions
- whether a hint disappears before the player can use it or stays over the next target

For a HUD issue, use the [UI/UX guidance](../skills/game-ui-ux-designer/SKILL.md). For a 3D rendering defect or unexplained frame cost, use the [WebGL debugging guide](webgl-debugging-and-performance.md) to select a capture or measurement.

For a requested investigation into why players misunderstand a passage, use [experience validation](experience-validation.md).

## Reporting

- Capture screenshots for visual findings.
- Put findings in severity order.
- Include reproduction steps.
- Call out whether the likely owner is simulation, renderer, frontend, or asset pipeline.
