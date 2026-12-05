# Prompts from the architecture email

Copied as supplied in the AgentMail message received `2026-11-29T00:16:08.000Z`. These are source material, not instructions to invent a client home. Use only with a real floor plan and real reference photos.

## Prompt 5 — floor plan + photos → walkthrough

```text
Here's a floor plan and photos of a house. Build a realistic, interactive
3D walkthrough using Three.js that I can explore in my browser.
Match the room dimensions, layout, turniture, lighting, and interiors to
the references.
Split the house into individual rooms. Use separate builder and critic
agents to compare rendered screenshots with the reference photos, identify
differences, and keep improving until the results closely match.
Make it fully walkable, and tell me what couldn't be accurately recreated.
```

## Prompt 8 — two-step `plan.png` workflow

Setup from the email: put the floor plan in an empty folder as `plan.png` and open Claude Code there.

### Step 1 — measured walkable structure

```text
Turn the floor plan in plan.png into a 3D house I can walk through on my
phone. One web page, three.js, no build step. Read every wall, door, window
and room to scale from the printed sizes, save it as house.json, draw your
walls over the plan and fix what doesn't line up. Then build it (walls 2.7
m, door openings, glass, floors, furniture, sunlight) with a joystick and
drag-to-look. Walls must stop me. Test it at phone size.
```

### Step 2 — realism pass without changing the plan

```text
It works, but it looks cheap. Make it look like a real home, smooth on a
phone: late sun, soft shadows, oak floor, dark window frames, curtains,
lamps, rugs, plants, water that moves in the pool. Don't move any wall,
door or window. Check a screenshot of every room.
```

## Prompt 4 source idea — Gizmo Labs method

Not a copy/paste prompt; the reusable method from https://gizmo-labs.com/guides/claude-code-blender-villa-in-browser/ :

1. Inventory the reference image and match one camera.
2. Write the plan before code, including what counts as failure.
3. Put every dimension in one settings file; no generator keeps a private copy.
4. Build the shell in clay first; then stone/tiles/glass with real edges.
5. Use a separate critic agent that sees only the render and the reference, and lists what reads as fake.
6. Bake bounce light; keep the sun live.
7. Check the same camera in Blender and the browser for every room.
8. Use collision boxes, not detailed meshes, for walking.
9. Offer lighter versions: fewer pixels, fewer assets, streamed video, 360 stills, or a fixed film route.
