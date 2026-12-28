---
name: fast-3d-cad-viewer-blood-threejs
description: Default fast, low-resource 3D CAD visualization and video workflow using Three.js/GLB interactive web viewers and Blood-hosted/custom real-time renderers instead of slow CPU Blender Cycles renders. Use whenever visualizing CAD assemblies, hardware prototypes, mechanical animations, or creating client showcase videos.
license: MIT
metadata:
  version: 1.0.0
  origin: ECC-ce-net
---

# Fast 3D CAD Viewer & Real-Time Renderer (Blood + Three.js / GLB)

Replaces slow, RAM-hungry CPU Blender Cycles render loops with instant 60 FPS interactive **Three.js / WebGL (GLB)** viewers and **Blood-served** / custom lightweight renderers that work across desktop, phone (`ce://` & Foreman app), and export crisp video in seconds.

## When to Activate

- Visualizing any 3D CAD assembly (CadQuery, STEP, STL, OBJ) or mechanical swap/motion sequence
- Updating product renders or walkthrough videos for clients or internal design reviews
- Any time a Blender Cycles render would burn >2 minutes or >2 GB RAM on shared Linux mesh nodes

## Core Workflow

### 1. Export Clean Grouped Meshes -> Single Compact GLB
Convert CadQuery/STEP/OBJ assemblies into one grouped PBR `.glb` (Y-up glTF convention: `(x, y, z)_cad -> (x, z, -y)`) with named animation nodes (`grp_lid`, `grp_pack_a`, `grp_pack_b`, `grp_latch`, etc.) using `trimesh`:

```bash
# Existing proven GLB converter on the mesh:
~/dev/cinetank-video/.venv/bin/python ~/dev/cinetank-video/render/make_glb.py \
  <input_obj_or_stl_dir> <output_model.glb>
```

Keep GLB size lean (`<8 MB` via clean tessellation + draco/meshopt if needed) so it loads instantly on Leif's phone over `ce://`.

### 2. Serve via Blood `.cell` + Interactive Three.js Self-Contained Viewer
- **Prefer Blood for the cell host** (`ce-dot new DIR` / `ce-dot verify-blood DIR`, typed ops, capability checks, serving the static viewer & model asset over `ce://`) or deploy privately via `ce-scale-deploy <viewer-name> <dir>`.
- **Zero-CDN self-contained HTML** (bundle local `three.module.js` / `GLTFLoader` / `OrbitControls` — zero external CDN dependency so it works offline on the mesh and in `Agent-Results/`!).
- **Interactive Controls Built In (Mobile + Desktop Twinton Observatory UI):**
  - 360-degree touch/mouse orbit + zoom + camera presets (`Hero Closed`, `Open Lid`, `Faceplate Close-Up`, `V-Mount Swap`, `Exploded View`)
  - Interactive animated playback slider + Play/Pause button for moving parts (lid opening, V-Lock release, battery swap click-in)
  - Optional lightweight procedural alpine lake / studio HDRI backdrop in WebGL at **60 FPS** using `<150 MB` RAM

### 3. Instant Real-Time Stills & Email-Ready Video Export (<10 Seconds!)
- Capture crisp `1920x1080` PNG/JPG stills and smooth WebM -> H.264 MP4 (`<15 MB`) directly from the WebGL canvas (`canvas.captureStream(30)` / Playwright headless WebGL on admitted Linux compute) in **seconds** instead of multi-hour CPU Cycles rendering:
  ```bash
  ffmpeg -y -i capture.webm -c:v libx264 -crf 23 -maxrate 2200k -bufsize 4400k \
    -pix_fmt yuv420p -movflags +faststart -an showcase-1080p.mp4
  ```
- Visually inspect captured frames before sharing.

### 4. Continue Existing Viewers Instead of Starting Over
Always search `ce-find "3d viewer glb three"` and inspect existing viewers (e.g., `~/dev/cinetank-video/final-film/CineTank-RevB-3D.html`, `~/dev/vitruvian-win-4b20/viewer/`) to extend what already works rather than reinventing the viewer shell.

## Anti-Patterns

- Launching multi-hour or multi-GB CPU Blender Cycles video loops on shared mesh compute nodes
- Relying on external CDN `<script src="https://unpkg.com/...">` URLs that fail on private `ce://` mesh views
- Shipping raw unviewed frames without checking orientation, labels, and HUD readability
- Ignoring existing `.glb` converters (`make_glb.py`) or existing Three.js/Blood viewer repos

## Verification Checklist

- [ ] Stopped/avoided heavy CPU Blender Cycles video loops (no stray Blender processes chewing RAM)
- [ ] Exported compact grouped `.glb` (`<8 MB`) from real CadQuery/official STEP meshes
- [ ] Interactive Three.js / Blood viewer loads cleanly with zero CDN calls on desktop AND phone
- [ ] Hosted live in `Agent-Results/` and via private `ce://` (`ce-scale-deploy verify` passes on 2nd device)
- [ ] Captured stills/video visually inspected and compressed `<15 MB` if intended for email
