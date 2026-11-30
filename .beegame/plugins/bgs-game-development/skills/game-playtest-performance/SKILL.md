---
name: game-playtest-performance
description: "Play a browser build using player controls. Use for core-loop and GDD acceptance, defect reproduction and focused retests, or a requested QA pass on HUD readability, viewport behavior or runtime performance."
---

# Game Playtest

## Open the BGS browser build

Use the selected build URL when BGS supplies one. Otherwise, open the saved build with `bun "$BGS_PROJECT_TOOLS_DIR/preview.mjs" start` (PowerShell: `bun "$env:BGS_PROJECT_TOOLS_DIR/preview.mjs" start`). Use the returned URL and artifact identity. For a source preview, use `dev` on supported targets. A saved-build check requires a saved artifact.

## Play the agreed passage

Start at the first actionable screen. Use normal player inputs on the same target page and observe the actual result of each action that matters to the check. For timing-sensitive actions, play the sequence together at play speed. Use direct browser controls when they suffice and script a sequence when repeating it is worth the setup.

Inspect the whole game viewport at play size, including the scene and HUD. For canvas or WebGL, capture the view reached through play. Watch motion and feedback in sequence when timing or readability depends on them. When artwork verification is requested or a visible result calls the artwork into question, trace the onscreen object’s active binding to the imported file or its adaptation.

Use the visible result to decide what to investigate. A state set up for diagnosis gives evidence for that state alone. Fix the observed issue and replay the affected passage, reusing observations that still apply. Report what the player could do, how to reproduce any remaining defect and which outcomes remain unverified.

For a requested QA pass, use the relevant [playtest checks](../../references/playtest-checklist.md). For a build that fails to load, see [loading and build](../../references/loading-and-build.md).
