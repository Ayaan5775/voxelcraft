# Voxelcraft

A tiny voxel sandbox in one HTML file. Raw WebGL, no libraries, no CDN, no build step.

## Play

Open `index.html` in a desktop browser, or play online:
https://ayaan5775.github.io/voxelcraft/

## Controls

- **Click the canvas** to capture the mouse (pointer lock)
- **W A S D** — walk
- **Mouse** — look
- **Space** — jump (swim up in water)
- **Shift** — sprint
- **Left click** — break block
- **Right click** — place block
- **1–6** — pick a block for the hotbar
- **Esc** — release the mouse

## What's in the world

- 16×48×16 chunks streamed in a 5-chunk radius around you, generated with value-noise fBm
- Grass, dirt, stone, sand, water, wood, leaves, ore, planks and bedrock
- Trees scattered on grass; ore veins in stone; water filled to sea level
- Face-shaded textured blocks from procedurally drawn 16×16 canvas textures
- Distance fog matching the sky colour
- DDA raycast block picking with a block outline, break and place
- Gravity, jumping, sprinting, axis-separated AABB collision with step-up

## Notes

Original code and textures. Not affiliated with or endorsed by Mojang.
