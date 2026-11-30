# Character animation

Read the brief for what each participant does while the player waits, holds an input or triggers an action. In the GDD, identify the pose or change the player needs to recognize and when it matters. In production, inspect the available clips and choose which hold, loop or end. Preserve the feature the player must see in each action, including another participant's reaction when it matters. Gameplay owns movement and hits.

## Choose the production reference

Read the reference for the asset the game will play. A 2.5D camera can show either sprites or animated models.

- **2D sprite sequence:** use the [spritesheet method](../../../references/spritesheet-production.md) for slicing and handoff. When generating drawn frames, read the [character sequence guide](../../../references/ai-sprite-animation.md#ai-production-when-selected) before choosing a reference image or writing the prompt.
- **3D skeletal clip:** use the [skeletal handoff](../../../references/skeletal-animation-handoff.md) for authoring and playing the clip on its target model.
- **2D cutout rig:** animate the existing articulated parts and deliver the clip for that rig. Consult [deformation cases](../../../references/deformation-cases.md) when a joint or contact needs attention.

## Inspect the motion

Watch the whole character through repeated playback at game size and speed. In a standing idle, look for the intended signs of life and steady contact with the ground. In a run, watch the weight transfer between legs and the rhythm of the arms and torso as the character travels. A stride can touch the baseline on both steps and still look like the same leg hopping twice. If the motion reads awkwardly, inspect the frames around that beat to distinguish the drawing, alignment and playback cadence. Report the observed defect even when the grid, pivot and frame rate are correct. For a one-shot, check the decisive action, its ending and the transition to the next state. Use the [motion comparisons](../../../references/motion-implementation.md) for a specific contact or playback problem.
