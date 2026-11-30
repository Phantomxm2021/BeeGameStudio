# Character consistency and pose production

Use this production reference after [Character Animation](../skills/game-content-pipeline-engineer/references/character-animation.md) has established the motion and Pipeline has selected image generation. Use the [spritesheet method](spritesheet-production.md) for layout and extraction.

## AI production when selected

Establish the static character reference before expanding it into animation. Reuse a suitable supplied image, or generate a static identity atlas with clearly separated, complete subjects and their equipment. Its purpose is identity and visual treatment, not action coverage. Choose reference views to expose design details; they do not prescribe the later sequence's camera or facing. Additional views serve a specific hidden detail rather than a fixed view list.

When the supplied reference contains a scene or several characters, extract the complete target character at a useful view and pass that project PNG as the actual reference image. Use a clean identity view when occlusion or low resolution hides the defining details. Use the same reference for related clips.

## Writing a sequence request

Start with what the character does in play. Attach the character cutout and describe one action in ordinary language. Keep the feature the player must see when shortening the prompt. Say whether it repeats or ends, and include the facing, camera or point of contact when they matter to gameplay. Let the image model choose the performance between those constraints. A precise pose or beat belongs in the prompt when the reference, gameplay event or a visible defect calls for it.

For example, “Use the attached courier. Make a relaxed standing idle that loops naturally, with the boots planted and a little life in the upper body.” For a run, “The same courier runs in place toward screen right, with each leg visibly taking the weight in turn over a full stride. Keep the camera still and make the stride loop smoothly.” A jump triggered by gameplay might read, “Show the courier leaping off the ledge and catching it with one hand. End hanging from the ledge.” An action with a variable airborne duration may need separate takeoff, airborne and landing clips so it can follow the actual landing.

For the BGS production PNG tool, pass the actual cutout via `referenceImagePath`. Add a short packing instruction to the action request, for example, “One transparent strip, equal cells in playback order, same drawing scale and ground baseline.” Include a count and grid when the chosen layout requires them. Supply timing with the runtime frames. Record actual cell size, order, pivot and any padding for import. [Aseprite sprite sheets](https://aseprite.org/docs/sprite-sheet/) · [Unity sprite slicing](https://learn.unity.com/tutorial/introduction-to-sprite-editor-and-sheets) · [OpenAI animation prompting](https://developers.openai.com/api/docs/guides/image-prompting?model=gpt-image-2.6)

Use the [spritesheet method](spritesheet-production.md) to inspect the generated poses, cut them in order and preserve their shared origin. Scaling every pose to its own tight bounds destroys weight shifts. Choose playback timing from the sequence in motion unless gameplay already fixes it. For travel, advance the character at its intended speed and watch the support foot against a ground mark across contact and the loop seam. A missing phase or a single drawing moved as a whole remains a gap in the delivery.

## Method references

- [OpenAI image prompting: consistent characters](https://developers.openai.com/api/docs/guides/image-prompting#keep-a-character-consistent): reference-guided identity preservation across changed poses and scenes.
- [Agent Sprite Forge](https://github.com/0x0funky/agent-sprite-forge) (MIT): reference-grounded character actions and playable previews are useful ideas; its additional providers, orchestration and retake loops are not dependencies or requirements here.

These sources inform methods, not verified BGS generation results.
