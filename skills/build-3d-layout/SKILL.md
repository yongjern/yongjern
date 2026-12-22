---
name: build-3d-layout
description: Build, edit, or debug interactive 3D building layouts and walkthroughs from floor plans, sketches, or room lists. Use for rooms, walls, doors, furniture, circulation, navigation, and collision.
---

# Build a 3D building layout

Use this skill for interactive layouts such as homes, offices, stores, museums, and event spaces. The workflow is independent of any rendering engine. Treat the result as a visualization, not a construction drawing or a code-compliance assessment.

## What to prepare

**Minimum:** Supply a readable plan or sketch for each level in scope, or a room list with rough sizes and connections. Mark entrances and important openings. State the intended output (for example, a shareable browser walkthrough or a desktop presentation) and any areas that must be modeled accurately. Include units and at least one known dimension per unscaled drawing if accuracy matters. Without a reliable dimension, start with an annotated blockout and mark estimates explicitly.

**Helpful extras:** Floor-to-floor heights, door widths, stair locations, fixture dimensions, reference photos, and materials can improve fidelity. Existing models and textures are optional; use simple geometry until the layout is approved. Use only assets you have permission to redistribute if the result will be public.

## Technical environment

- **Existing project:** Check the README, dependency manifest, lockfile, and engine version before choosing tools. Use the project's runtime, package manager, and dev/build commands rather than introducing a second stack.
- **New browser project:** One option is Node.js (a version supported by the chosen tooling), TypeScript, and Three.js; use React Three Fiber if the app already uses React. Use a local dev server and a browser with the renderer's required graphics support, such as WebGL 2. Check keyboard, mouse, or touch controls on the devices you intend to support.
- **New desktop project:** Use an engine such as Godot or Unity if a native executable is the deliverable. Confirm the editor version and target platform's export tooling before implementation.
- **Assets:** PNG or JPEG works for plan references, and GLB/glTF is a common option for imported 3D assets when the engine supports it. Check imported scale and orientation against a known dimension before using an asset for placement or collision.

## 1. Establish the plan

- Inventory the levels, rooms, entrances, openings, fixtures, and routes shown in the references. Record units, origin, up axis, and floor elevations before placing geometry.
- Calibrate a reference image against a known dimension when available. If the scale is unknown, label estimated dimensions and keep them in one place rather than treating them as measured.
- For an existing project, find where it defines geometry, collision, and navigation before editing. Reuse its coordinate conventions and helpers.

## 2. Build from shared layout data

- Give floors, rooms, openings, and fixtures stable IDs. Block out the shell and main circulation routes before adding detail. Compare the result with the reference in a top-down view.
- Define each door opening as part of its wall. Build visible walls and collision from the same opening dimensions; model a door leaf separately when its position or open state affects movement.
- Use the same position, rotation, and footprint to place a solid fixture and derive its collision shape. Keep decorative objects local to their parent fixture unless they independently block movement.
- Store walkthrough spawn points separately from room centers and camera targets. Put spawns on walkable surfaces with enough clearance for the player and verify any stairs or other supported level transitions.

## Example: move an office reception desk

Update the desk's shared layout record, not just the visual mesh. Use the new pose for both the mesh and its collider. In the walkthrough, confirm the old position is passable, the new desk blocks movement, and the route from the entrance stays clear.

## Verify

- Check room boundaries, openings, fixture placement, and relative scale from above.
- Walk each changed route in both directions and check corners, door states, and affected spawn points. Where the app supports visibility controls, verify that each layer's collision follows the intended behavior; an X-ray wall may still be solid.
- Run the project's relevant build or tests for implementation changes. Report which walkthrough checks were performed and call out dimensions or routes that remain unverified.
