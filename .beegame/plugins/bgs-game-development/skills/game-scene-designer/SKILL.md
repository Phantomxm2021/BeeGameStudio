---
name: game-scene-designer
description: "Design and assemble playable 2D spaces and 3D levels. Use when a game needs its first spatial layout, routes, encounters or camera, or for reachability, sightlines, moving scenery and collision alignment."
---

# Playable Scene and Spatial Design

## Shape the playable space

Start with the passage the player needs to play and the movement, contact and recovery rules that shape it. Set out the places where the player gains information, makes a choice and acts. Compare an alternative arrangement when the space could materially change that choice. Use [encounter checks](../../references/encounter-design-patterns.md) to decide what must be traversable, visible or revealed. Sketch the relevant relationships or use a rough playable layout when distance, timing or reach needs a test.

- Organize activity areas by their information, access and recovery needs. Bring together activities needing a shared view or short transfer; separate those whose traffic or exposure would interfere. Choose boundaries and connections from the intended decisions and actual rule gates; rewards alone do not enforce order. A fixed arena can organize these relationships within one field, without extra rooms or travel.
- Use elevation, depth, relative scale or overlap where they clarify action, orientation or the intended experience. Judge these from expected views and movement: reveal a required destination or cue before the action needs it, and use concealment where intended. Landmarks and changes of enclosure/density should make places distinguishable from actual approaches.
- Choose encounter placement for the audience and intended experience. Only where that experience calls for progression or variation, change information, spatial constraints or pressure for their effect on the player's action. No fixed combat peak or lesson sequence is universal.
- Use known movement, collision and checkpoint behavior to size gaps, clearances and recovery space. Where a rule or parameter remains open, describe what visibility, access or space it must provide and keep dependent choices provisional.

Carry the visual relationships chosen with [Art](../game-art-director-expert/SKILL.md) into the first whole-screen sketch with [UI/UX](../game-ui-ux-designer/SKILL.md#compose-around-the-players-decision). Frame the actual place and view from which the player acts. Include the subject, any sightline needed to recognize or reach it, and what remains visible once the action changes the scene. Place controls and feedback in that same view, then follow the action through the supported cameras and screen sizes. Revise the composition together when it harms access, visibility or the clarity of an essential cue.

## Assemble the scene

Place selected files on the planned surfaces and depths. Align visible contact points and boundaries with collision and traversal. In 2D, check which contacts and edges a crop or reflow can hide. In 3D, trace contacts and occlusion from the playable viewpoints. A fixed view only needs its supported framing. Keep individually moving or revealed parts available for separate placement. Preserve usable dimensions and bindings during revisions. Match the selected engine and version, using [Phaser 4](../phaser4-gamedev/SKILL.md) or [Three.js](../threejs-gamedev/SKILL.md) when applicable.

## Environmental motion

Decide what in the place moves on its own, what responds to an event, and what must stay stable for play. Use the materials and mood to choose the rhythm and extent. Distinguish movement in the world from depth revealed by camera motion. Keep an event-driven change attached to its source and preserve its resulting state when appropriate. Watch the action from the supported views: foreground movement, lighting and atmospheric effects should preserve the sightline to a contact or destination.

## Framing and verification

Resolve the action's needed visibility and the interface's actual visual/input occupancy, including offsets, in the same host and camera view. For a first composition, start from the actual positions or support surfaces where the relevant action can occur. Use its established reach, contact and recovery ranges at those locations, the subject's visible extent, and the targets or cues needed for that decision to choose framing, scale or interface reflow. When stable framing is intended, retain it where those relationships remain readable; otherwise choose the camera response or composition change for the information that needs to enter or remain in view. Reuse an applicable allocation in relation to those action locations and the current layout. Map authored contact points with the gameplay geometry so visible contact remains aligned. Accommodate minimum display sizes through that composition while keeping the chosen gameplay dimensions authoritative.

Calculate only an unresolved reachability/rule question that changes the spatial choice; retain its assumptions and result. Distinguish geometric distance, traversable distance and playtime assumptions. Observe affected scenes/encounters in the actual game when runtime verification is in scope; label unavailable observations and untested game feel.

For first-time teaching or the development of an encounter/round, as well as a reported misunderstanding or pacing problem, use [player guidance and progression](../../references/player-guidance-and-progression.md) to choose what the arrangement reveals, lets the player try and changes next. For a lesson that hands control over while play continues, see the [demonstration and response passage](../../references/teaching-during-an-action.md).

For an unresolved arrangement choice, use only the relevant [worked example](../../references/encounter-design-patterns.md): the [playable scene](../../references/encounter-design-patterns.md#worked-scene-study-an-existing-platformer) traces visibility, contact and scale into scene sources; the [two-room route](../../references/encounter-design-patterns.md#worked-route-reasoning-two-rooms-and-a-return) compares topology, information order and return travel. Reuse retained guidance; these are reasoning examples, not level templates.
