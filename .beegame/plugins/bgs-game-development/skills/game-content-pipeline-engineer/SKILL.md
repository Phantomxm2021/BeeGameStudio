---
name: game-content-pipeline-engineer
description: "Plan and deliver game assets. Use when the GDD needs character motion or sound cues, or when selecting existing assets, adapting art, handing off imported files, checking animation playback or mixing sound in play."
---

# Game Content Pipeline Engineer

## Character animation and audio

- [Character animation](references/character-animation.md) — In design, decide which pose or transition communicates the action. In production, select or adapt clips and check their contact, timing and return to play.
- [Game audio](references/game-audio.md) — In design, decide what the player hears during and between actions. In production, bind sound to the actual event or state and listen to the cues and music together.

## Acquire and deliver usable files

While the design is open, inspect a representative sample against the proposed scene, controls and camera. Identify what the asset must let the player recognize or do. Start with suitable files supplied by the user or already in the project. Let usable assets shape the visual direction. For competing sets with different projection or frame geometry, see the [map asset handoff](../../references/choosing-an-existing-asset-family.md). Preserve explicit appearance, source and licensing requirements.

For a standalone art request or a game scene, stop at the first permitted source that supplies a usable file or set.

1. Call the top-level Library search and inspect the candidates using [preview and project import](../../references/resource-selection.md). If the query returns no matches, broaden it within the user's requirements. Import the selected originals and dependencies.
2. For a gap left by the Library, search permitted web publishers. Verify the sample, license and runtime fit. Report blocked access from the publisher or search tool's actual response.
3. For remaining drawn art, use authorized AI image generation through the resource author within the project budget. For models or rigs, use the [3D production method](../../references/3d-production.md).

Create requested artwork with drawing code only when the user chooses that technique. If the permitted sources leave a gap, report the missing asset. Engine layout, effects and animation of adopted artwork are ordinary implementation work.

Hand off each chosen file’s actual returned project-relative path, gameplay role, source, license and required credits. If a batch partly fails, retain every ready item and its path. Identify failed selections and any left unattempted separately. During implementation, bind the selected files to those roles and exercise them in play. Record the requirement, incompatibility or observed defect that justifies replacing a selection. For integrated public assets, follow the [source record format](../../references/resource-selection.md#adopted-public-sources).

## Produce or adapt artwork when needed

Use the selected visuals and gameplay states to decide what must be drawn, moved or replaced independently. Keep parts that change separately controllable, including the surfaces revealed behind them. For compatible parts, a shared atlas with named regions can preserve independent control. Use the [sheet method](../../references/spritesheet-production.md#relate-the-sheet-to-its-consumers) for frames, contact points and playback sequences.

For authorized image production, use the configured image tool and ImageGen Skill. For missing drawn character poses use the [character reference image](../../references/ai-sprite-animation.md#ai-production-when-selected). For scene art, supply a representative view and identify the parts that move or become exposed. Verify the delivered files with the selected engine's loader.

For import or provenance issues use [production and integration](../../references/production-integration.md). Use [assembly examples](../../references/runtime-assembly-examples.md) for detached contacts, occlusion or stretching, and [sheet playback](../../references/motion-implementation.md#sheet-and-sequence-playback) for timing or endings.

## Detail for the current resource

- [Artwork production](../../references/artwork-production.md): image composition, visual matching and prepared parts at runtime size.
- [3D production](../../references/3d-production.md): new model generation or downloaded-model preparation, with optional provider notes/static-prop scripts. Existing usable meshes need no generation/bake-down.
- [Mesh/material production](../../references/mesh-material-production.md): actual geometry, UV or texture work.
- [Skeletal handoff](../../references/skeletal-animation-handoff.md): compatible rigs/clips or locomotion-transition problems.
