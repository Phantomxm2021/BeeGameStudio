# Translate artwork relationships into runtime assembly

Examples: [Contact/anchor](#a-painted-contact-point-is-not-the-canvas-edge) · [Occlusion](#occlusion-needs-separable-source-parts) · [Resizable skin](#resize-a-panel-without-stretching-its-identity) · [DOM overlay coordinates](#a-dom-overlay-can-drift-even-when-its-logical-position-is-correct).

Use the relevant example when first choosing or revising artwork parts for
contact, occlusion, skin resizing or DOM alignment, as well as when these
relationships fail in-game. The examples show how source artwork works with
runtime geometry and transforms. Apply the relationship using actual source
measurements and the selected engine's APIs; numbers are hypothetical and
API snippets are engine-specific.

## A painted contact point is not the canvas edge

Suppose an untrimmed 192 by 192 character image has its intended planted-foot
anchor at source pixel (84, 176). At scale 0.5, a generic bottom-center origin
would put that point 6 display units left and 8 above the intended position.
Changing a collider or adding a shadow does not repair this painted offset.

```ts
import type Phaser from 'phaser';

export function placeCharacter(scene: Phaser.Scene, x: number, groundY: number) {
  // 'hero-idle' is an existing untrimmed 192x192 texture, already loaded.
  return scene.add.image(x, groundY, 'hero-idle')
    .setOrigin(84 / 192, 176 / 192)
    .setScale(0.5);
}
```

The normalized origin makes that source point map to (x, groundY). For trimmed
atlas frames, use their source-size/trim semantics rather than treating packed
rectangle dimensions as the original image. A different moving pose can have an
intentional lifted foot; do not independently bottom-align every animation
frame. Collision bodies retain their own intended geometry and offsets.

The same reasoning applies to hanging a prop by its painted hook or attaching a
held object to an authored hand point. Under parent transforms, map both points
through the actual hierarchy rather than comparing one local point with another
world point.

## Occlusion needs separable source parts

Suppose the brief shows a picker reaching into a basket as a crow steals an
apple. Follow the apple through that moment. It starts partly hidden behind
the rim, rises above it and leaves with the crow. The painted weave can stay
with the basket. The inside must still look complete after the apple leaves.
For a painted 2D view, splitting the near rim lets it cover both the apple and
the reaching hand. If the basket changes place in a narrower layout, move its
pieces together and keep the bench beneath it painted. In a 3D scene, a hollow
basket mesh can supply the same occlusion as the camera moves.

Follow the two subjects separately. The picker's planted feet and reaching hand
show the attempt. The crow leans to grip the fruit, lifts it at the beak and
beats its wings to leave. A sliding idle bird would leave the beak and wings in
the same pose throughout. Choose drawings, articulated parts or a rig that
show the contacts the selected reference calls for. Preview the reach and
departure at play size and speed. If the apple pops through the rim or drifts
off the beak, revise the source coverage, pose or attachment that causes it.
Hand off the observed rim order, grip point and release timing with the assets.

For the apple's starting position in this 2D example, the two basket textures
share a full-canvas pivot at bottom center. The apple is a separate texture.

```ts
import type Phaser from 'phaser';

export function assembleBasket(scene: Phaser.Scene, x: number, y: number) {
  const root = scene.add.container(x, y);
  const back = scene.add.image(0, 0, 'basket-back').setOrigin(0.5, 1);
  const apple = scene.add.image(0, -74, 'apple').setOrigin(0.5, 1);
  const front = scene.add.image(0, 0, 'basket-front').setOrigin(0.5, 1);
  root.add([back, apple, front]);
  return root;
}
```

Here -74 is the example's authored apple placement relative to that shared
pivot, not a universal basket coordinate. Container children render in their
list order: the front can cover the apple's lower portion while the rear stays
behind it. Putting both basket images behind the apple loses the rim relation;
putting an opaque complete basket in front can hide the whole apple. Independently
cropped pieces need their actual offsets restored before sharing this pivot.
If artwork lacks a front layer or genuine transparency, code order cannot
recover missing pixels. Reuse/extract suitable separable source parts or obtain
the required derivative through the existing production method.

## Resize a panel without stretching its identity

Suppose an existing untrimmed 96 by 96 UI skin has measured fixed border/corner
regions of 16 source pixels on each side and a stretchable center. In a Phaser
WebGL renderer with this NineSlice API, keep the object's scale at one and
change its layout dimensions:

```ts
import type Phaser from 'phaser';

export function makePanel(scene: Phaser.Scene, x: number, y: number) {
  return scene.add.nineslice(x, y, 'ui', 'panel',
    360, 144, 16, 16, 16, 16);
}
```

Whole-image resizing from 96x96 to 360x144 scales a 16-pixel edge to 60 pixels
horizontally and 24 vertically; this nine-slice keeps its source corner regions.
The minimum dimensions are the sums of opposing fixed regions. A crest, text
or irregular ornament spanning stretch regions still needs separate artwork or
an appropriate non-stretched treatment. The same source-region logic applies
to a DOM border-image or the selected engine's equivalent, not this Phaser call.
In Canvas mode or another API version, use supported facilities rather than
assuming this WebGL-specific object exists.

## A DOM overlay can drift even when its logical position is correct

For a 1280x720 logical game fitted into a 1000x600 borderless wrapper, the canvas
is 1000x562.5 with a vertical offset of 18.75 if centered. Logical HUD point
(40,30) therefore maps to wrapper point (31.25,42.1875), not (40,30). Device pixel
ratio does not change these CSS-coordinate values. Use the actual displayed
rectangle and applicable camera projection, not a second hard-coded layout.
The [React host reference](react-host-integration.md)
explains host alignment and input ownership.

API shapes checked in [Phaser 4.2.1 origin handling](https://github.com/phaserjs/phaser/blob/v4.2.1/src/gameobjects/components/Origin.js),
[Container ordering](https://github.com/phaserjs/phaser/blob/v4.2.1/src/gameobjects/container/Container.js)
and [NineSlice factory](https://github.com/phaserjs/phaser/blob/v4.2.1/src/gameobjects/nineslice/NineSliceFactory.js).
Recheck installed-version behavior when those details differ; these examples
neither select Phaser for another engine nor authorize a version migration.
