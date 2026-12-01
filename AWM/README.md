# Skeleton AWM — 3D Game Prop Project

## Project goal

Develop a distinctive, Blender-editable, AWM-inspired skeletal sniper-rifle prop for a fictional game. This is an art asset project, not a functional firearm design.

## Current concept directions

1. **Frost Revenant** — dark gunmetal finish with icy cyan accents.
2. **Obsidian Reaper** — matte-black finish with ember-orange accents.
3. **Bone Warden** — graphite, ivory and antique-gold finish.

## Asset package

The initial concept package contains:
- Three GLB concept models intended for Blender import.
- Three transparent-background PNG concept renders.
- One JPG comparison board.
- A ZIP bundle containing the concept files.

The models are first-pass procedural concepts. They are not finished AAA sculpts, rigged assets, or production-validated Blender scenes. Refine geometry, bevels, UVs, PBR materials, presentation lighting and topology in Blender before calling them production-ready.

## Suggested folder structure

```text
AWM/
├── Blender/       # Editable .blend scenes
├── Models/        # GLB exports
├── Textures/      # Authored texture maps
├── Renders/       # Transparent PNGs and comparison boards
├── Documentation/ # Art direction and production notes
├── README.md
└── ASSET-INVENTORY.md
```

## Blender workflow

1. Open Blender.
2. Use File → Import → glTF 2.0 (.glb/.gltf).
3. Import one concept model from the Models folder.
4. Inspect the object hierarchy and material assignments.
5. Save a native .blend scene in the Blender folder.
6. Refine and render the asset, then export a new GLB for game use.

## Production milestones

- [x] Initial three visual directions established.
- [x] Initial GLB concepts and transparent renders generated.
- [ ] Import and inspect each GLB in Blender.
- [ ] Select one direction for detailed refinement.
- [ ] Improve surface design, bevels and topology.
- [ ] Create UVs and authored PBR texture maps.
- [ ] Produce final transparent and studio renders.
- [ ] Validate GLB export in a target game engine.

## Current status

Concept stage. The concept files are listed in ASSET-INVENTORY.md; their binary assets still need to be uploaded into the matching repository folders.
