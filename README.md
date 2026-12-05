# Walkthrough prototype (no-build, phone-first)

A deliberately empty Three.js scaffold for turning a **real** floor plan and **real** reference photos into a walkable browser walkthrough. Nothing client-specific is bundled: no invented rooms, wall sizes, furniture, materials, or media.

## What is here

| File | Purpose |
|---|---|
| `index.html` | Single page, no build step. Three.js loaded from a CDN via an import map. WASD / arrow keys + drag-to-look on desktop; virtual joystick + drag-to-look on phone. Buttons: capture the current room as PNG, open the reference-photo drawer, reset to the first room. |
| `house.template.json` | The data contract. Copy it to `house.json`, then replace placeholders with measurements actually read from the plan and details actually visible in the reference photos. Empty arrays are intentional. |
| `assets/README.md` | Exactly which real files to drop in and where. |

## Run it

From `C:\Users\Arian\architecture-references`:

```powershell
py -3 -m http.server 8000
```

Open <http://localhost:8000/walkthrough-prototype/> in a browser. Do **not** open `index.html` with `file://`; `fetch('house.json')` needs an HTTP server.

Until a valid `house.json` with at least one room exists, the page shows a "Waiting for real source material" gate instead of a fake scene.

## Make it client-specific (only with real inputs)

1. Copy the real plan to `assets/plan.png` (see `assets/README.md`).
2. Copy the real reference photos into `assets/references/`.
3. Copy `house.template.json` → `house.json`.
4. Read printed dimensions off the plan. Put every wall, door, window and room into one shared metre coordinate system in `house.json`. Do not scale from a screenshot or guess.
5. Walk it at phone size. Use "Capture room" and compare each room screenshot against the reference photos. Fix alignment in `house.json`, not in code.
6. Record anything that could not be accurately recreated in the `unrecreated` array. The UI does not fabricate it.

## Data contract (summary)

- `bounds` — overall extents in metres; same coordinate system as rooms and walls.
- `rooms[]` — `bounds`, optional `floorColor`, `camera` start `{x,z,yaw,pitch}`, `referencePhotos[]`, `furniture[]`.
- `walls[]` — `a:[x,z]`, `b:[x,z]`, `height`, `thickness`, `color`, `openings[]` with `start`/`end` in metres along the wall from `a`, plus `bottom`, `top`, `glass`. Doors have `bottom: 0`; windows have `bottom > 0` and `glass: true`. Walls are solid collision boxes; openings are real gaps.
- `lights[]`, `water[]`, `sun`, `exposure`, `eyeHeight` — optional realism pass. Must be supported by the references.
- Furniture `type` is `box` or `cylinder`; `solid: true` adds a collision box.

## Design rules carried in

- One settings file (`house.json`); no generator keeps its own copy of dimensions.
- Doors are openings, not painted rectangles. Walls stop the camera.
- Phone-first: joystick + drag-to-look, low draw calls, simple box collision.
- Render/inspect a screenshot of every room; compare to real photos; report mismatches honestly.
- Optional future modules from the references (floor picker, day/night, floor-aware enquiry) are **not** implemented here and are not shown as demo UI.

## Source and cost notes

Built from the design rules in `../README.md` and the verbatim prompts in `../prompts.md` (AgentMail message `2026-11-29T00:16:08.000Z`). It uses only a public Three.js CDN module and local files. No accounts, paid services, Scenario credits, Higgsfield credits, or generation tools are connected or required.
