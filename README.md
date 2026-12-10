# Walkthrough demo (no-build, phone-first)

A working Three.js 3D walkthrough of an **original demo house** (not a client
property), built with the Omnya Lab method: a floor plan in real metres
extruded to walls, and a guided camera rail that walks through the home.

Live: <https://ari-builds.github.io/walkthrough-demo/>

## What is here

| File | Purpose |
|---|---|
| `index.html` | Single page, no build step. Three.js r180 vendored in `assets/vendor/` (import map, no CDN dependency). WASD / arrow keys + drag-to-look on desktop; virtual joystick + drag-to-look on phone. Guided tour bar (play / pause / stop) with a 14-stop eased camera path through entry, living room, kitchen, bedroom and bathroom. Room buttons jump to each room. Buttons: capture the current view as PNG, reference-photo drawer, reset. |
| `house.json` | The single source of truth: rooms, walls (with real door/window openings), furniture, lights, and the `cameraTour` keyframes. Edit this file, not the code. |
| `assets/plan.png` | Floor plan overlay, generated from `house.json` (see "Regenerating the plan" below). |
| `house.template.json` | The data contract for pointing this at a **real** client plan + photos. Empty arrays are intentional: no example geometry is supplied. |
| `prompts.md` | The verbatim source prompts this was built from. |

## Run it

Any static server works, e.g.:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000/>. Do **not** open `index.html` with `file://`;
`fetch('house.json')` needs an HTTP server. GitHub Pages serves it as-is.

## What the demo is (and is not)

- The bundled `house.json` is an **honest demo design in real metres**, labelled
  "Demo" in the UI. It is not a real property and claims no client measurements.
- To make a client version: replace `house.json` with measurements read from the
  real plan and details visible in real reference photos (see
  `assets/README.md`), drop the real `plan.png` and photos into `assets/`, and
  list anything that could not be recreated in `unrecreated`.

## Data contract (summary)

- `bounds` — overall extents in metres; same coordinate system as rooms and walls.
- `rooms[]` — `bounds`, optional `floorColor`, `camera` start `{x,z,yaw,pitch}`, `referencePhotos[]`, `furniture[]`.
- `walls[]` — `a:[x,z]`, `b:[x,z]`, `height`, `thickness`, `color`, `openings[]` with `start`/`end` in metres along the wall from `a`, plus `bottom`, `top`, `glass`. Doors have `bottom: 0`; windows have `bottom > 0` and `glass: true`. Walls are solid collision boxes; openings are real gaps.
- `cameraTour[]` — guided-tour keyframes `{name, x, z, yaw, pitch}`; the camera eases between them at walking speed. Manual input pauses the tour.
- `lights[]`, `water[]`, `sun`, `exposure`, `eyeHeight` — optional realism pass.
- Furniture `type` is `box` or `cylinder`; `solid: true` adds a collision box.

## Regenerating the plan

`assets/plan.png` is drawn from `house.json` so the overlay always matches the
geometry: run a small script that renders an SVG of the walls/rooms and
screenshots it (see the runner workdir). Do not hand-edit the PNG.

## Design rules carried in

- One settings file (`house.json`); no code keeps its own copy of dimensions.
- Doors are openings, not painted rectangles. Walls stop the camera.
- Phone-first: joystick + drag-to-look, low draw calls, simple box collision.
- Render and inspect a screenshot at 390 px and 1440 px before calling it done.
- Optional future modules from the references (floor picker, day/night,
  floor-aware enquiry) are **not** implemented here and are not shown as demo UI.

## Source and cost notes

Built from the Omnya Lab 3D-walkthrough method (omnyalab.com/guides, logged in
the netclicks-brain REFERENCES.md) and the verbatim prompts in `prompts.md`
(AgentMail message `2026-11-29T00:16:08.000Z`). Uses only a vendored public
Three.js module (MIT, license in `assets/vendor/THREE-LICENSE.md`) and local
files. No accounts, paid services, or generation credits are required.
