# Tripo Prop Generation & GLB Preflight Reference

Loaded by `coordinator` during Stage 1 generation/downloads and by `tripo-artist` during GLB inspection, Meshopt decoding, and contact-sheet QA. Delegate schema, credit rules, and uncertain-task recovery to `tripo-studio-mcp`.

## 1. Reference Resolution Gate

Inspect the source reference image dimensions before choosing an input mode:
- **Clean isolated high-res crop (`>= 256px` on shortest side, minimal background occlusion):** Upload via `tripo_create_image_upload_grant` and call `tripo_image_to_model`.
- **Small (`< 256px` prop crop), crowded, or occluded room photo:** Call `tripo_text_to_model` with crisp, isolated single-object prompts tailored to the photo (specify clean silhouette, isolated single object, no hook, no background).

## 2. Low-Poly Generation Contract (Smart Mesh P1)

For lightweight low-poly scene props that import cleanly without heavy retopology:
- `family`: `"smart_mesh"`
- `model_version`: `"Nexus-v1.0-20260214"`
- `texture`: `true`, `pbr`: `true`, `texture_quality`: `"standard"`, `delight`: `true`
- `face_limit`: `2500`–`3500` (e.g. `3500` for complex hero machinery, `2500` for organic cuts/props)
- Omit Nexus-v1 unsupported options: `quad`, `geometry_quality`, `symmetry`, and `negative_prompt`.
- Check `tripo_get_model_asset.model_url`: Smart Mesh P1 outputs native `.glb`, so skip `tripo_export_model` and skip Blender `DECIMATE` whenever triangle count stays `<= 5,000`.

## 3. Sequential Pacing & Safe Download (`coordinator`)

- Submit **one** `tripo_text_to_model` / `tripo_image_to_model` task at a time with a unique stable `idempotency_key` (`<project>-<prop>-v1`) so Tripo plan concurrency slots are respected.
- Between `tripo_get_model_task` polls, call `schedule(DurationSeconds=20, TimerCondition="any", ...)` and end the turn rather than running shell `sleep`.
- Download the completed `model_url` to `assets/<name>.glb` by piping `url = "<signed_url>"` over stdin to `curl.exe --disable --fail --silent --show-error --output "<dest>" --config -` (omit `--http2` on Windows libcurl; fall back to HTTP/2 only where supported if HTTP 403 occurs). Keep signed URLs out of terminal output, project files, and swarm board posts.
- Verify the downloaded file is `> 10 KB` and starts with `glTF` magic bytes before posting `filename`, local path, byte size, and `model_id` to `@tripo-artist`.

## 4. Meshopt Decode & Prop Preflight (`tripo-artist`)

1. Parse the GLB JSON header (`extensionsUsed`, `extensionsRequired`, mesh/material/image counts, approximate triangle count) and test-import via `blender --background`.
2. When Blender fails with `Extension EXT_meshopt_compression is not available on this addon version`, decode into a sibling file:
   ```powershell
   npx -y @gltf-transform/cli copy "assets/<prop>.glb" "assets/<prop>_decoded.glb"
   ```
3. Import each `*_decoded.glb` via Blender CLI to measure and record:
   - Exact `world_bounding_box` dimensions `(X, Y, Z)` and `z_min` / `z_max` offsets (plus any top wire/pin/loop stub zone so Stage 2 embeds hooks into the meat/body rather than hanging in air).
   - Dominant vertical axis and **actual textured hero front axis** (e.g. distinguish fat-skin back from marbled crimson cut face so `assemble_assets.py` rotates yaw accurately).
   - Embedded PBR map inventory (`Color` sRGB, `ORM` Non-Color, `NormalGL` Non-Color).
4. Render a labeled multi-prop contact sheet (`renders/assets_preview.png` + worker Artifact Directory copy flagged with `Screenshot:`), then publish the verified prop manifest mentioning `@blender-builder` and `@coordinator`.
