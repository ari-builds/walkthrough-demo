# Assets

## Demo assets (bundled)

| File | What it is |
|---|---|
| `plan.png` | Demo floor plan, **generated from `house.json`** so the 3D floor overlay always matches the geometry. Regenerate from the data; do not hand-edit. |
| `vendor/three.module.js`, `vendor/three.core.js` | Three.js r180 (MIT) vendored so the page works without any CDN. License: `vendor/THREE-LICENSE.md`. |

## For a real client version

The demo layout above is an original demo design, not a real property. To build
a client walkthrough, replace the demo data with real source material:

| File | Where it comes from | Rules |
|---|---|---|
| `assets/plan.png` | The real floor plan supplied for this property. | Keep the original bytes. Read printed dimensions/scale from it. The page overlays it faintly under the geometry so you can check wall alignment. Do not redraw or "clean up" the plan into different measurements. |
| `references/*.jpg`, `references/*.png` | Real photos of the actual property/rooms. | File names are shown in the reference drawer and in each room's `referencePhotos[]`. Do not substitute stock photos or generate lookalikes. |

Then author `../house.json` from `../house.template.json` using **only**
measurements read from the real plan and details visible in the real photos.
Anything you cannot confirm goes in the `unrecreated` array rather than being
invented.
