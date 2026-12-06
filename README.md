# Scene Forge 3D

A reusable agent skill for building low-poly or stylized 3D environments from a reference image using **Blender (5.1+ EEVEE)**, **Tripo Studio MCP**, and a coordinated **multi-agent Swarm**.

## How It Works

```text
Reference Image
   │
   ├──► blender-builder (Blender CLI) ──► scripts/build_room.py (shell, fixtures, Anchor_* empties, lights, camera)
   │
   ├──► coordinator (Tripo Studio MCP) ─► assets/*.glb (sequential Smart Mesh P1 hero props)
   │          │
   │          └──► tripo-artist (glTF Transform + Blender CLI) ─► *_decoded.glb + renders/assets_preview.png + axis manifest
   │
   ├──► blender-builder ──► scripts/assemble_assets.py ──► renders/stage2_assembled.png
   │
   ├──► lookdev-reviewer (blind visual audit via CRITIC_PROMPT.md) ──► Stage 3 polish ──► renders/stage3_final.png
   │
   └──► coordinator (Blender MCP) ──► runpy live GUI sync + blender/look verification
```

### Swarm Ownership Split
- **`coordinator`** holds exclusive access to `tripo` MCP (sequential prop generation & safe downloads) and live `blender` MCP (`execute_blender_code` + `look` verification).
- **`blender-builder`** authors idempotent Blender CLI scripts (`scripts/build_room.py`, `scripts/assemble_assets.py`), saves `.blend`, and renders EEVEE milestones.
- **`tripo-artist`** decodes `EXT_meshopt_compression` via `@gltf-transform/cli`, inspects bounding boxes and actual textured front axes, and renders `renders/assets_preview.png`.
- **`lookdev-reviewer`** audits renders side-by-side against the target reference using visual-only criteria in `CRITIC_PROMPT.md`.

## Prerequisites

- **Blender 5.1+** with **MCP for Blender** (`uvx mcp-for-blender`) enabled and running on port `9876`
- **Tripo Studio MCP** (`https://msapi.tripo3d.ai/mcp`) authenticated via OAuth + the `tripo-studio-mcp` skill
- **Node.js / `npx`** (for `@gltf-transform/cli` Meshopt decoding) and **`curl`**

## Install

Via the Skills CLI:

```bash
npx skills add caratquex/scene-forge-3d --skill scene-forge-3d
```

Or clone locally and link a Directory Junction on Windows (PowerShell):

```powershell
git clone https://github.com/caratquex/scene-forge-3d.git "$env:USERPROFILE\scene-forge-3d"
New-Item -ItemType Junction -Path "$env:USERPROFILE\.gemini\config\skills\scene-forge-3d" -Target "$env:USERPROFILE\scene-forge-3d\skills\scene-forge-3d"
New-Item -ItemType Junction -Path "$env:USERPROFILE\.agents\skills\scene-forge-3d" -Target "$env:USERPROFILE\scene-forge-3d\skills\scene-forge-3d"
```

## Repository Structure

```text
scene-forge-3d/
├── README.md
├── retros/
│   └── 2026-12-06-butcher-shop.md        # Retrospective from initial production run
└── skills/
    └── scene-forge-3d/
        ├── SKILL.md                      # 4-stage pipeline, swarm roles & shared 3D defaults
        ├── CRITIC_PROMPT.md              # Blind visual-only lookdev audit prompt
        └── references/
            ├── tripo-pipeline.md         # Tripo Smart Mesh P1 contract, curl download, Meshopt decode
            └── blender-lookdev.md        # Blender 5.1 EEVEE hygiene, mirror normals, live MCP sync
```
