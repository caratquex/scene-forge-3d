---
name: scene-forge-3d
description: >-
  Build low-poly or stylized 3D environments from a reference image using
  Blender, Tripo Studio MCP, and a multi-agent Swarm. Use when turning a photo
  or concept image into a Blender scene, coordinating Tripo hero props with
  procedural Blender architecture, decoding Tripo Meshopt GLBs, or running a
  visual lookdev polish loop in Blender EEVEE.
---

# Scene Forge 3D

Coordinator-owns-MCP, workers-own-CLI pipeline for turning a single reference image into a cohesive low-poly Blender EEVEE scene with Tripo Studio hero props.

## Prerequisites & Delegation

- Delegate Tripo API parameters, credit rules, and task recovery to `tripo-studio-mcp`.
- Delegate Swarm Overview `plan.json` and `Screenshot:` timeline tagging to `swarm_pane`.
- Verify live Blender readiness via `blender/get_addon_status` (`up_to_date: true` and matching `protocol_version`; sync via `uvx mcp-for-blender install-addon` if mismatched).

## Swarm Ownership Boundaries

| Role | Responsibility |
| --- | --- |
| `coordinator` | Sole caller of `tripo` MCP (sequential prop generation/downloads) and live `blender` MCP (`execute_blender_code` + `look` viewport sync). |
| `blender-builder` | Sole author of idempotent Blender CLI scripts (`scripts/build_room.py`, `scripts/assemble_assets.py`), `.blend` saves, and `BLENDER_EEVEE` camera renders. |
| `tripo-artist` | GLB header check, Meshopt decoding (`@gltf-transform/cli`), Blender CLI `world_bounding_box`/front-axis preflight, and contact-sheet QA (`renders/assets_preview.png`). |
| `lookdev-reviewer` | Blind visual-only side-by-side critique and sign-off via [`CRITIC_PROMPT.md`](./CRITIC_PROMPT.md). |

## Four-Stage Pipeline

### Stage 0 — Scaffold & Preflight
Scaffold `references/`, `assets/`, `renders/`, and `scripts/` in the project workspace, copy the reference image into `references/`, and check its pixel dimensions. Verify `blender/get_addon_status`, title the swarm, spawn `blender-builder` and `tripo-artist` (`workspace="inherit"`), and write `.system_generated/swarm/plan.json`.
**Done when:** Directories exist, `blender` reports up-to-date, both workers are active, and `plan.json` is written.

### Stage 1 — Parallel Blockout & Hero Prop Generation
In parallel:
- `blender-builder` reads [`references/blender-lookdev.md`](./references/blender-lookdev.md), writes `scripts/build_room.py` (room shell, fixtures, named `Anchor_*` empties, matched camera, EEVEE lighting), saves the `.blend`, renders `renders/stage1_blockout.png`, and flags `Screenshot:`.
- `coordinator` reads [`references/tripo-pipeline.md`](./references/tripo-pipeline.md), submits hero archetypes sequentially (`1` active task at a time), and hands each `.glb` to `tripo-artist` for Meshopt decoding, axis/bbox profiling, and `renders/assets_preview.png`.
- `coordinator` syncs `scripts/build_room.py` into live Blender and checks via `blender/look`.
**Done when:** `renders/stage1_blockout.png` is synced live and `tripo-artist` posts the verified prop manifest plus `renders/assets_preview.png`.

### Stage 2 — Anchor Assembly
`blender-builder` reads the verified `*_decoded.glb` manifest, writes idempotent `scripts/assemble_assets.py`, imports and places/instances each prop onto `Anchor_*` empties using manifest front-axis and attachment offsets, enforces wall/surface clearance, saves the `.blend`, and renders `renders/stage2_assembled.png`. `coordinator` syncs Stage 2 into live Blender via `blender/execute_blender_code` and inspects `blender/look`.
**Done when:** All props sit grounded or hooked without clipping and live `blender/look` matches `renders/stage2_assembled.png`.

### Stage 3 — Blind Lookdev Polish & Live Sync
Spawn `lookdev-reviewer` pasted verbatim with [`CRITIC_PROMPT.md`](./CRITIC_PROMPT.md) and update `plan.json`. `blender-builder` applies every prioritized fix across `scripts/build_room.py` and `scripts/assemble_assets.py`, re-runs both cleanly, and renders `renders/stage3_final.png`. Once `lookdev-reviewer` replies `APPROVE`, `coordinator` executes **both** scripts sequentially via `runpy` in live Blender (`blender/execute_blender_code`), sets the viewport to camera + rendered view, and verifies framing plus triangle stats with `blender/look`.
**Done when:** `lookdev-reviewer` posts `APPROVE` and live `blender/look` matches `renders/stage3_final.png` pixel-for-pixel.

## Shared 3D Defaults

- **Hybrid split:** Model straight architecture, rails, counters, cables, and framing in Blender; generate only organic or complex hero archetypes in Tripo (`<= 5` unique models instanced across anchors).
- **Named anchor contract:** Lock a right-handed meter coordinate origin at the primary room corner and place `Anchor_*` empties in Stage 1 so Stage 2 snaps mathematically.
- **Anti-repetition instancing:** Break repeated prop rows with varied yaw angles, X-mirrored mesh variants (with reversed face normals), organic height rhythm, and subtle sway.
- **Script-as-source-of-truth:** Keep `build_room.py` and `assemble_assets.py` idempotent and free of `bpy.ops.wm.quit_blender()`; sync live Blender by running both via `runpy` to preserve the active MCP socket instead of calling `open_mainfile`.
