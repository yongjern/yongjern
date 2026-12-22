# Build 3D Layout

Turn a floor plan, sketch, or room list into an interactive 3D layout. Use this Copilot skill to build a new walkthrough or update an existing one, from moving furniture to checking that doors and circulation routes are navigable. It works for homes, offices, stores, museums, and event spaces.

## Install and use

This repository includes the skill. To reuse it in another project, copy this folder to `.github/skills/build-3d-layout/` in that repository. Keep [SKILL.md](./SKILL.md) in the folder. Open the project in VS Code, start a Copilot chat, and mention `build-3d-layout` in your request. Attach your references or point Copilot to their paths in the workspace.

## What to prepare

- **Required:** A readable plan or sketch for each level, or a room list with rough sizes and connections. Identify entrances and important openings, and say whether you want a browser walkthrough, a desktop build, or changes to an existing project.
- **For accurate scale:** Provide units and one known dimension per unscaled drawing. If dimensions are unknown, ask for a rough blockout with estimates marked.
- **Optional:** Photos, ceiling or floor-to-floor heights, door widths, stair details, fixture dimensions, and models or textures you have permission to use.

## Environment

The skill doesn't require a specific engine. Use the existing project's tools when possible. For a new browser walkthrough, Node.js and Three.js are one option; test in a browser with the graphics support your renderer requires. For a native desktop build, Godot or Unity are options; check that the editor and export tools support your target platform.

## Example prompt

> Use `build-3d-layout` to turn the attached office plan into a browser walkthrough. The main corridor is 1.8 m wide. Start with walls, doors, and simple furniture. Mark estimated dimensions and verify that visitors can walk from reception to both meeting rooms.

The skill uses shared layout data to keep visible geometry and collision aligned. It guides checks from a top-down view and inside the walkthrough. The result is a visualization, not a construction drawing or code-compliance assessment.
