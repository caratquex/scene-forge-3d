# Blender 5.1 EEVEE Lookdev & Live Sync Reference

Loaded by `blender-builder` during Stage 1/2/3 CLI scripting and by `coordinator` for live `blender` MCP synchronization.

## 1. Blender 5.1 Script Hygiene

- Look up shader nodes by `type` (`next(n for n in mat.node_tree.nodes if n.type == "BSDF_PRINCIPLED")`), never localized node names.
- Assign render engine and color-management enums inside `try/except TypeError` (`BLENDER_EEVEE`, `AgX`, `AgX - Medium High Contrast`).
- Write material colors on shader node inputs rather than relying solely on `material.diffuse_color`.
- Keep scripts idempotent (`clear_scene()` in `build_room.py`; `clear_previous_assembly()` removing prior `Props_Assembled` objects in `assemble_assets.py`) and omit `bpy.ops.wm.quit_blender()` so both CLI background runs and live MCP `runpy` calls work identically.

## 2. Negative-Scale Mirror Normals

When creating an X-mirrored mesh variant with `bmesh.ops.scale(bm, vec=(-1.0, 1.0, 1.0), verts=bm.verts)`:
- Negative scaling flips triangle winding; immediately follow with `bmesh.ops.reverse_faces(bm, faces=bm.faces)` and `bm.normal_update()` before `bm.to_mesh(...)`. `recalc_face_normals` alone can leave inverted faces dark or inside-out under EEVEE.

## 3. Delighted Tripo Albedo & Surface Materials

Tripo assets generated with `delight: true` frequently appear pale or pastel under neutral lighting:
- On organic hero materials only (leave brushed/chrome machinery untouched), insert `ShaderNodeHueSaturation` (`Hue ~0.495`, `Saturation ~1.20–1.25`, `Value ~0.56–0.74`) and `ShaderNodeRGBCurve` (pulling down midtones while preserving bright highlights/fat) between the `Color` image texture and `BSDF_PRINCIPLED` `Base Color`.
- Add wet specular depth: `Coat Weight = 0.35–0.50`, `Coat Roughness = 0.14–0.18`, `Specular IOR Level ~0.62`, and restrained `Subsurface Weight = 0.04–0.08` (higher SSS washes out deep crimson/dark tones).
- Keep thin colored plastic liners laid over dark stainless steel opaque and high-coat (`Alpha = 1.0`, `Transmission Weight = 0.0`, `Coat Weight ~0.90`, `Coat Roughness ~0.04`) so underlying metal does not desaturate the sheet.
- Keep brushed stainless steel dark-reflective (`Metallic ~0.92–0.94`, base albedo `0.17–0.33`, stretched noise roughness `0.14–0.28`) so overhead highlights contrast cleanly.

## 4. 2D-Viewport EEVEE Lighting & Shell Bounds

- Extend walls, floor, and ceiling well behind the camera location to prevent exterior world/horizon bleed.
- Split warm and cool practical area lights (`Light_WarmCorner` vs `Light_CoolFluorescent`), keep `World` background `Strength` low (`~0.06`), keep camera-axis fill subtle (`~15W`), and set `eevee.use_fast_gi = True`, `eevee.fast_gi_method = "AMBIENT_OCCLUSION_ONLY"`, `eevee.fast_gi_distance = 0.65` so under-counter shadow pockets stay moody and grounded.
- Store the single authoritative `MainCamera` inside `build_room.py` and keep `assemble_assets.py` focused strictly on prop placement + shader lookdev so offline renders and live sync match pixel-for-pixel.

## 5. Socket-Safe Live Blender Sync (`coordinator`)

- Never call `bpy.ops.wm.open_mainfile` through `blender` MCP (loading a `.blend` fires `load_post` and can interrupt the live addon socket).
- Instead, execute `build_room.py` and `assemble_assets.py` functions sequentially via `runpy.run_path(..., run_name="..._live")` inside `blender/execute_blender_code` (skipping redundant headless PNG renders), switch `VIEW_3D` spaces to `view_perspective = "CAMERA"` and `shading.type = "RENDERED"`, print object + evaluated triangle counts, and verify visually with `blender/look(mode="camera", shading="rendered")`.
