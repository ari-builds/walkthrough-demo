# Real source assets only

This folder is intentionally empty. The scaffold will not render a fake house. Add only material the client actually supplied.

## Required

| File | Where it comes from | Rules |
|---|---|---|
| `plan.png` | The real floor plan supplied for this property. | Keep the original bytes. Read printed dimensions/scale from it. The page overlays it faintly under the geometry so you can check wall alignment. Do not redraw or "clean up" the plan into a different measurement. |

## Optional

| Location | Where it comes from | Rules |
|---|---|---|
| `references/*.jpg`, `references/*.png`, etc. | Real photos of the actual property/rooms. | File names are shown as-is in the reference drawer and in each room's `referencePhotos[]`. Do not substitute stock photos or generate lookalikes. Photos are reference-only; rights stay with the provider. |

Then author `../house.json` from `../house.template.json` using **only** measurements read from `plan.png` and details visible in these photos. Anything you cannot confirm goes in the `unrecreated` array rather than being invented.

## What not to put here

- Screenshots of someone else's house, Instagram reels, or demo viewers (Solara, Gizmo Labs villa, The Wave) — those are inspiration links in `../sources.json`, not client assets.
- AI-generated "reference" images presented as real property photos.
- Any file you do not have the right to use for this client.
