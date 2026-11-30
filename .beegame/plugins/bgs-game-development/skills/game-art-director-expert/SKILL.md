---
name: game-art-director-expert
description: "Direct the look of the game world, characters and UI. Use when composing a first GDD view, translating references into shapes, type and motion, or realizing the chosen look with sprites, materials, lighting and VFX."
---

# Game Art Direction and Realization

Develop shared appearance from the subject, player action and audience, or realize an adopted scene/subject treatment in the selected renderer. Preserve confirmed gameplay and selected designs. A local rendering or playback repair goes directly to its applicable method; it need not reopen art direction.

## Derive the expression

Find how subjects are constructed, occupy space, move, make contact and change. Materials, visual traditions or an appropriate abstract system can supply characteristic relationships. Use the user's stated appearance, supplied references and established project treatment first. Distinguish observed relationships from proposed applications; reference access does not grant asset reuse rights or select a direction.

For an MVP with an open look, use [GRL](../../references/grl-research.md#find-evidence-for-the-same-player-moment) to find `art_style` evidence for the unresolved visual relationship and `ui_ux` evidence when the question is how the interface shares the view. Open the actual full game views. Use a mechanic example for a visual choice only when its picture shows the relationship in question at play scale. Compare whole-frame treatments of the same action by what each makes recognizable: the focal subject, the space and the change the player causes. Compare differences in framing, depth, form or material that affect that reading. Carry the chosen visual relationships into the first shared scene and UI sketch.

Inspect suitable available art when scale, projection, silhouette or motion could change the direction's fit. When camera or scale changes which set will work, use the [asset family comparison](../../references/choosing-an-existing-asset-family.md). Carry user-specified appearance and source requirements through production.

Translate the useful relationship into dominant forms, joins, quiet space, recognizable edges and material cues. Folded construction might suggest planes and hinged movement; cast construction, mass and settling. Carry it through scale, type and motion rather than apply a style label, palette or decoration to a predetermined layout. Controls need not become literal props. Explain through the assigned artifact.

Carry shared form, type and material relationships through scenes, subjects and interface surfaces. For relationships being built or changed, read [UI/UX](../game-ui-ux-designer/SKILL.md) for interface information, control states and transitions, or [Scene/spatial design](../game-scene-designer/SKILL.md) for playable access, scale, contact and visibility. Compose attention around action and perceptible consequence; reuse existing implementation and methods already read in context. For API mechanics, match the selected engine and version: [Phaser 4](../phaser4-gamedev/SKILL.md) for Phaser 4, [Three.js](../threejs-gamedev/SKILL.md) for Three.js, and corresponding APIs and documentation for Phaser 3 or other engines.

For environmental motion use [Scene](../game-scene-designer/SKILL.md).

## Realize the expression

Take the visual relationship the design relies on and choose the moment that exposes it. For example, a folded wing reveals its hinges as it opens. For missing art, follow [Pipeline's source order](../game-content-pipeline-engineer/SKILL.md#acquire-and-deliver-usable-files). Inspect the adopted subject through that action at the game's camera distance. If its defining feature disappears, correct the artwork or its integration and replay the same moment before reusing the treatment.

Use [Character Animation](../game-content-pipeline-engineer/references/character-animation.md) for poses, loops and action timing. Preserve hierarchy, anchors, depth and transparency during integration. Drive visual changes from the appropriate time, event or material parameter.

Bind feedback to the real event subject and intended coordinate space. Keep presentation, simulation and input clocks distinct. On interruption, subject removal or scene change, finish a retained tail on its owning clock or release the owned work and restore only its overrides. Observe the relevant contact, ending and transition at play speed; stills cannot establish playback. Preserve required reduced-motion alternatives. Diagnose the affected relationship and measure before optimizing.

## Detail for the current question

- Style vocabulary: [stylization](../../references/stylization-language.md) or [2D styles and assets](../../references/2d-style-and-assets.md). Read only the relevant comparisons.
- Composition and appearance: [visual studies](../../references/ui-visual-hierarchy.md), [framing](../../references/camera-framing.md), [color](../../references/color-language-system.md), [shape](../../references/shape-language-framework.md) or [lighting](../../references/lighting-mood-framework.md). Inspect actual pictures where needed; reuse retained observations and disclose unavailable viewing.
- Surface construction: [material and shading](../../references/material-and-shading.md), with [style-to-rendering cases](../../references/style-rendering-cases.md). Sprite sampling/light/masks use [2D rendering](../../references/2d-rendering-cases.md); alpha, depth, color/output and effect layers use [compositing](../../references/compositing-cases.md).
- Motion: [implementation and sequence playback](../../references/motion-implementation.md), [deformation cases](../../references/deformation-cases.md) or [skeletal handoff](../../references/skeletal-animation-handoff.md).
- Effects: [VFX craft and diagnosed cases](../../references/vfx-craft.md). A measured runtime/loading bottleneck uses [cost tradeoffs](../../references/runtime-cost-tradeoffs.md).
- Production: [visual handoff](../../references/visual-production.md) retains selected pictures and reconciles them with the required expression.
