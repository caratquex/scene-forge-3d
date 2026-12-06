# Design Retrospective — Low-Poly Butcher Shop (`2026-12-06`)

Source session: Hybrid Blender 5.1.2 (`BLENDER_EEVEE`) + Tripo Studio MCP (`Nexus-v1.0-20260214`) + 3-worker Swarm (`blender-builder`, `tripo-artist`, `lookdev-reviewer`) recreating an interior butcher shop photo at low poly (`151` objects / `109` mesh objects / `44,137` evaluated triangles).

## Progression & Artifacts

1. `renders/stage1_blockout.png` — Procedural L-corner tiled room shell, brushed steel counters, meat rail + 15 S-hooks, butcher block + tools, outlets/cord, red liner, matched camera, and warm/cool area lighting (`132` objects).
2. `renders/assets_preview.png` — 5 sequential Smart Mesh P1 props (`meat_grinder` 3,349 tris, `meat_rib_rack` 2,496 tris, `meat_shoulder_chunk` 2,446 tris, `meat_long_loin_a` 2,365 tris, `meat_long_loin_b` 2,489 tris), Meshopt-decoded with `@gltf-transform/cli` and inspected for 2048x2048 PBR maps, bounding boxes, and true hero front axes.
3. `renders/stage2_assembled.png` — Grounded grinder + cord snap, 15 instanced hanging cuts across `HookAnchor_L/M/R*`, and initial wet-meat BSDF coat (`143` objects).
4. `renders/stage3_final.png` — Blind lookdev polish & live Blender viewport parity (`151` objects, `44,137` tris, `1200x900` `BLENDER_EEVEE` `AgX - Medium High Contrast`).

## 3-Lens Delta Audit

- **Lacking:** Pre-assembly GLB Meshopt decoding + axis/front-face contact-sheet preflight, negative-scale normal reversal on mirrored instances, delighted-albedo color grading (`ShaderNodeHueSaturation` + `ShaderNodeRGBCurve`), and a blind Stage 3 visual audit.
- **Redundant:** Assigning `tripo`/`blender` MCP tools to swarm workers (blocked by worker sandbox), calling `tripo_export_model` on Smart Mesh P1 `.glb` outputs, passing `--http2` to Windows `curl.exe`, and cropping `<256px` prop sub-regions from a `596x449` room photo.
- **Better Approach:** **Coordinator-owns-MCP / Workers-own-CLI** swarm division; running `scripts/build_room.py` and `scripts/assemble_assets.py` sequentially via `runpy` in live Blender (omitting `open_mainfile` and `quit_blender()`) so live viewport matches offline renders pixel-for-pixel.

## Root Causes & Graduated Rules

| Finding | Root Cause | Graduated Destination |
| --- | --- | --- |
| Worker MCP permission errors | Swarm workers lack `tripo`/`blender` MCP access (`server ... is not allowed in this context`) | `SKILL.md` (`Swarm Ownership Boundaries`) |
| `meat_long_loin_b` facing pale skin backward | Tripo front orientation differed from photo assumption; caught on contact sheet | `references/tripo-pipeline.md` (`Meshopt Decode & Preflight`) |
| Windows `curl` `--http2` failure & Blender Meshopt import error | Windows libcurl rejects `--http2`; Blender 5.1 glTF addon lacks `EXT_meshopt_compression` | `references/tripo-pipeline.md` (`Safe Download` & `Meshopt Decode`) |
| Dark/inverted mirrored cuts (`R4_B`, `R7_A`) | Negative X-scale in `bmesh` inverted triangle winding | `references/blender-lookdev.md` (`Negative-Scale Mirror Normals`) |
| Pale pastel meat & washed-out liner over steel | `delight=true` textures + higher SSS/transparency desaturated under neutral lighting | `references/blender-lookdev.md` (`Delighted Tripo Albedo & Surface Materials`) |
| Stage 2 live `look` camera edge mismatch + Stage 2 visual gaps | Live Blender ran only Stage 1/2 scripts without unified camera sync; 21.2mm lens left ceiling/floor excess and floating chute | `SKILL.md` (`Stage 3`) + `CRITIC_PROMPT.md` |
