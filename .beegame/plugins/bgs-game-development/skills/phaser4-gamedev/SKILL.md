---
name: phaser4-gamedev
description: "Choose Phaser 4 for new Web 2D games, including React-hosted games, unless another runtime is specified. Use for Phaser 4 APIs, integration, migrations and engine debugging."
---

# Phaser 4 Game Development

The implementation references below target Phaser 4. For an existing project,
identify its installed version from the dependency and lockfile. Phaser 4 work
resolves uncertain signatures against that package's types and implementation,
using matching official documentation when these leave behavior unclear. Phaser 3 work uses its own types,
implementation and matching documentation; these Phaser 4 examples are not its
API reference. For a new version choice or compatibility mismatch, use
[runtime dependency selection](../../references/runtime-dependencies.md).
Choose the 4.x release for project compatibility. Retain an existing runtime unless a migration is requested.

Keep the existing project's structure and settled gameplay/art decisions.

## Read for the current problem

| Problem | Start here |
|---|---|
| Scene restart, pause, input routing, listener ownership | [Scenes and input](../../references/scenes-and-input.md) |
| React mount/destroy or React-to-engine state subscriptions | [React host integration](../../references/react-host-integration.md) |
| Arcade/Matter choice, collision callbacks, body configuration, pooling or Tiled collision APIs | [Physics and tilemaps](../../references/physics-and-tilemaps.md) |
| Atlas loading, frame alignment, character animation being overwritten | [Textures and animation](../../references/textures-and-animation.md) |
| Scale Manager sizing, Canvas/DOM coordinate mapping or Phaser hit-area APIs | [UI and viewport](../../references/ui-and-viewport.md) |
| Filters, masks, shaders, v3 migration, rendering cost | [Renderer and version changes](../../references/renderer-and-version.md) |
| Audio unlock, scene music ownership, saved-state reconstruction | [Audio and persistence](../../references/audio-and-persistence.md) |
| Vite asset paths, loader failures, production-only runtime errors | [Loading and build diagnosis](../../references/loading-and-build.md) |

Reuse specialist guidance already loaded. Read the technical references needed
for the current work and adapt examples to the installed version and existing code. Choose validation
that observes the changed behavior; this Skill supplies no prescribed harness,
report format, review stage or completion gate.

## Source

Adapted technical notes from [yakoub-ai/phaser4-gamedev](https://github.com/yakoub-ai/phaser4-gamedev),
revision `1c1bf45dec3f0acbe8b2a963cc6dab93be31253a` (retrieved 2026-11-03).
This is a focused adaptation, not the upstream plugin installation. Upstream GDD
templates, agents, hooks, commands, test harnesses and placeholder-art defaults
are outside this adaptation. Reference footers identify the source topics;
installed engine source remains authoritative for version-sensitive details.
