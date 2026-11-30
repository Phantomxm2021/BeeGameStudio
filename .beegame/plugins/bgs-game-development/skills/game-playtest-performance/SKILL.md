---
name: game-playtest-performance
description: "Play a browser build using player controls. Use for core-loop and GDD acceptance, defect reproduction and focused retests, or a requested QA pass on HUD readability, viewport behavior or runtime performance."
---

# Game Playtest

## Open the BGS browser build

Use the selected build URL when BGS supplies one. Otherwise, open the saved build with `bun "$BGS_PROJECT_TOOLS_DIR/preview.mjs" start` (PowerShell: `bun "$env:BGS_PROJECT_TOOLS_DIR/preview.mjs" start`). Use the returned URL and artifact identity. For a source preview, use `dev` on supported targets. A saved-build check requires a saved artifact.

## Play the agreed passage

Choose the shortest player path that can demonstrate the agreed core action, its outcome and recovery. Start at the first actionable screen. Use normal input and verify outcomes on the same build and page. Configure and verify the viewport, input capabilities and language required by the check. For repeated or timing-sensitive steps, group input and observation in one playable sequence.

Inspect the whole viewport at the decisive visual state the player actually reaches. Capture frames or motion when the result depends on what the player sees. Use observable values for state changes such as a score, screen or checkpoint. Trace an onscreen asset to its actual binding when artwork is in scope.

If the core path is blocked, diagnose the failure and replay the affected passage after the fix. A development preview or setup state can isolate the cause. Recheck affected acceptance outcomes on the saved build through the intended controls. Finish when the core passage, highest-risk change and explicit acceptance commitments have evidence or a documented blocker. Record untested outcomes.

For a requested QA pass, use the relevant [playtest checks](../../references/playtest-checklist.md). For a build that fails to load, see [loading and build](../../references/loading-and-build.md).
