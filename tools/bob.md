---
title: Bob
tagline: 1.22 MB dependency-free 3D modeling, character rigging, animation, and CPU path-tracing engine built for AI agents — CLI and MCP server.
kind: tool
category: modeling-cad
platforms:
  - universal
  - threejs
  - godot
  - unity
  - unreal
tags:
  - 3d
  - cad
  - path-tracing
  - mcp
  - glb
  - ai-agents
  - rigging
  - modeling
license: MIT
engine_version: Linux x86-64 static binary (v1.1); Docker/WSL on macOS & Windows; Blender 4.0/5.1 add-on; Python 3.8+ MCP
repo_url: https://github.com/Bndrwe/bob
demo_url: https://github.com/Bndrwe/bob/releases/latest
image_url: https://raw.githubusercontent.com/Bndrwe/bob/main/bench/results/figures/summary.png
install_cmd: curl -LO https://github.com/Bndrwe/bob/releases/latest/download/bob-linux-x86_64 && curl -LO https://github.com/Bndrwe/bob/releases/latest/download/SHA256SUMS && sha256sum -c SHA256SUMS && chmod +x bob-linux-x86_64
author:
  github: Bndrwe
  name: Andrew (Bndrwe)
  url: https://zhaoandrew.me/
verify_note: "Reviewed Bndrwe/bob (v1.1): MIT license, Rattle source (src/*.rt) with formally proved closed-solid and GLB container kernel (kernel/src/lib.rt), Sculta-Pipe compatible 3D modeling + CPU path tracer + skeletal rigging/animation + GLB/STL/OBJ/3MF export, zero-dependency Python stdio MCP server (tools/mcp/bob-mcp.py), live viewer (tools/live/bob-live.py), and Blender 4.0/5.1 scene importer (tools/blender/bob_import.py)."
agent_prompt: |
  Help me set up and use Bob (https://github.com/Bndrwe/bob) to generate 3D models, rigged characters, animations, or rendered shots for this game project.

  1. Brief me first on licensing, platform requirements, and installation options: read `LICENSE` (MIT), `README.md`, `skills/bob/SKILL.md`, and `tools/mcp/README.md`. Note that Bob is a 1.22 MB static x86-64 Linux binary (native on Linux/cloud/CI; runs via Docker with QEMU—not Rosetta—on Apple Silicon or WSL on Windows; experimental native Metal and CUDA/OptiX builds exist for GPU rendering).
  2. Never pipe remote scripts into a shell without my confirmation: prefer downloading the latest release binary plus `SHA256SUMS` and verifying with `sha256sum -c`, or cloning the repo so I can inspect `tools/install.sh` / `tools/install.ps1` first. Ask before installing binaries to `~/.local/bin` or registering `tools/mcp/bob-mcp.py` in Claude Code, Cursor, or Claude Desktop.
  3. Follow Bob's compact agent loop (`bob spec` teaches the core language in ~1,000 tokens; use `bob spec materials`, `scene`, `anim`, `rig`, `sculta`, or `cli` as needed):
     - Write a `.pipe` script and run `bob eval --json script.pipe` (milliseconds) to verify every part reports `WT=ok` (watertight), expected shell count (`pieces`) and genus (`g`), bounding boxes, and zero near-miss or missed-cut warnings.
     - Inspect a fast preview with `bob eval -q --preview --render preview.png script.pipe` before full rendering or export.
     - Export with `--out model.glb` (last part, or all parts bound to a skeleton) or `--scene --out scene.glb` (every part plus PBR materials, `KHR_lights_punctual` lights, and camera).
  4. Preserve Bob's game-engine and handoff contracts:
     - Colours are sRGB (matching CSS); one material per part (keep differently coloured pieces as separate parts).
     - GLB exports omit UVs because Bob projects procedural textures in world space; run `python3 tools/glb_uv.py in.glb out.glb` when an engine requires box-projected UVs, or import into Blender with `tools/blender/bob_import.py --bake` to bake procedural shaders into image maps.
     - Default units are metres (`units("mm")` for 3D printing to STL/3MF). For Three.js parity with Bob's lighting, use `ACESFilmicToneMapping`.
capabilities:
  - 3d-modeling
  - procedural-geometry
  - ray-tracing
  - skeletal-rigging
  - animation-export
  - agent-skills
search_terms:
  - AI agent 3D modeling
  - headless 3D CAD engine
  - fast Blender alternative
  - Sculta-Pipe 3D modeling
  - MCP 3D model generator
  - CPU path tracer CLI
  - procedural GLB character rig
  - watertight 3D solid modeling
  - STL 3MF CAD generator
  - Rattle verified 3D engine
technology:
  - Rattle
  - Python
  - glTF
  - Three.js
  - Blender
  - MCP
  - CLI
threejs_integration: ready
feature_compat:
  glb-export: native
  pbr-materials: native
  skeletal-rigging: native
  mcp-server: native
  blender-addon: native
  gpu-rendering: experimental
related:
  - sculta
  - hullyeah
  - bonedry
  - jolteon
  - gltf-transform
  - blockbench
benchmarks: "1.22 MB static binary; 3.82 ms geometric mean across 31 parts (189x faster than Blender 4.0.2, 1.7x faster than Sculta 0.4.8-dev), 1.99 MB peak RAM, 32/32 closed solids."
---

> Open-source 3D modeling, character rigging, animation, and path-tracing engine for AI agents by **[Andrew (Bndrwe)](https://zhaoandrew.me/)** ([github.com/Bndrwe/bob](https://github.com/Bndrwe/bob)). Listed in the Directed Games open-source toolkit with full upstream attribution under the MIT License.

## Overview & Why It Matters for Directed Games

Generating clean, watertight, engine-ready 3D props, architectural kits, and animated characters from a coding agent usually means installing a multi-hundred-megabyte Blender stack or stitching together separate modeling, rigging, and rendering tools. **Bob** packs all four into **one 1.22 MB static binary with zero runtime dependencies**, written in Anthropic's verified systems language [Rattle](https://github.com/anthropics/rattle).

Because Bob's entire core language (`bob spec`) fits in ~1,000 tokens and every evaluation returns compact geometric diagnostics—watertightness (`WT=ok` / `WT=NO` with leak location), shell count, genus (`g`), volume, bounding box, and near-miss gap warnings—coding agents can detect disconnected handles, missed boolean cuts, or stray pieces in milliseconds and self-correct before ever rendering a frame or exporting a `.glb`.

Key capabilities for Three.js, WebGPU, Godot, Unity, Unreal, and Blender pipelines:
- **Constructive & Organic Modeling:** Primitives, revolve, extrude, tubes, sweeps, lofts, splines/Beziers, involute spur gears, screw threads, 3D text, terrain heightfields, bend/twist/taper/curve/lattice deforms, bevel, inset, shell, subdivision surface, mirror/radial/grid arrays, `inst` instancing, `join()` for foliage/trees, and local exact booleans with BSP fallback.
- **Photoreal CPU Path Tracer:** Multi-core BVH path tracer with denoiser, Principled-style BSDF (rough metals, measured edge tints, brushed anisotropy, glass, clearcoat, sheen, subsurface scattering), procedural shaders (wood, marble, brick, wear/dirt, windows, alpine terrain), HDRI/physical skies, depth of field, bloom, AgX/ACES tone mapping, `photo()` studio-room preset, and `transparent=true` RGBA renders.
- **Rigged Characters & Animation:** Built-in biped, bird, quadruped, or custom skeletons (`skeleton(...)`), automatic skinning (`bind`), walk/run/idle/jump/wave/flap cycles, secondary jiggle physics for hair/ears/straps, and GLB export with named animation clips (`clips(...)`) plus PNG sequences, looping GIFs, and Y4M video.
- **Sculta-Pipe Compatibility & Batch Variants:** Runs compatible [Sculta](/tools/sculta/) scripts unchanged and supports batch/variant generation (`--out-dir`, `--variant`) in one CLI or MCP call (cutting MCP token cost by ~70% across 20 variants).

## Technical Architecture & Key Source Files

- **Core Modeler, Booleans, Rigging, Exporter & Path Tracer (`src/`):** [`src/ops.rt`](https://github.com/Bndrwe/bob/blob/main/src/ops.rt) and [`src/csg.rt`](https://github.com/Bndrwe/bob/blob/main/src/csg.rt) (modeling operations and exact local booleans), [`src/mesh.rt`](https://github.com/Bndrwe/bob/blob/main/src/mesh.rt) and [`src/inset.rt`](https://github.com/Bndrwe/bob/blob/main/src/inset.rt) (mesh topology, bevel, inset), [`src/rig.rt`](https://github.com/Bndrwe/bob/blob/main/src/rig.rt) and [`src/anim.rt`](https://github.com/Bndrwe/bob/blob/main/src/anim.rt) (skeletons, skinning, jiggle, keyframes), [`src/render.rt`](https://github.com/Bndrwe/bob/blob/main/src/render.rt) (multi-core CPU path tracer), [`src/export.rt`](https://github.com/Bndrwe/bob/blob/main/src/export.rt) (GLB/STL/OBJ/3MF writer), and [`src/spec.txt`](https://github.com/Bndrwe/bob/blob/main/src/spec.txt) (embedded LLM language reference). Only [`src/cli.rt`](https://github.com/Bndrwe/bob/blob/main/src/cli.rt) performs IO; all other modules are confined.
- **Formally Proved Verification Kernel (`kernel/`):** [`kernel/src/lib.rt`](https://github.com/Bndrwe/bob/blob/main/kernel/src/lib.rt) and [`kernel/README.md`](https://github.com/Bndrwe/bob/blob/main/kernel/README.md) contain Rattle-proved contracts (`bazel build //kernel`) guaranteeing `is_closed(tris, n)` (every directed edge is uniquely matched by its reverse) and glTF 2.0 binary container layout (`glb(json, bin)`).
- **MCP Server, Agent Skill & Live Preview (`tools/`, `skills/`):** [`tools/mcp/bob-mcp.py`](https://github.com/Bndrwe/bob/blob/main/tools/mcp/bob-mcp.py) (zero-dependency Python 3.8+ stdio MCP server exposing `spec`, `eval`, `render`, and `inspect`), [`skills/bob/SKILL.md`](https://github.com/Bndrwe/bob/blob/main/skills/bob/SKILL.md) (coding-agent workflow), and [`tools/live/bob-live.py`](https://github.com/Bndrwe/bob/blob/main/tools/live/bob-live.py) (live auto-reloading preview window with `--lan` phone view).
- **Engine & DCC Handoff Utilities:** [`tools/glb_uv.py`](https://github.com/Bndrwe/bob/blob/main/tools/glb_uv.py) (adds box-projected UVs to exported GLBs), [`tools/blender/bob_import.py`](https://github.com/Bndrwe/bob/blob/main/tools/blender/bob_import.py) (Blender 4.0/5.1 add-on reconstructing procedural shaders, cameras, lights, and texture bakes), [`examples/threejs_scene.pipe`](https://github.com/Bndrwe/bob/blob/main/examples/threejs_scene.pipe), and [`examples/game_character.pipe`](https://github.com/Bndrwe/bob/blob/main/examples/game_character.pipe).

## Quick Start & Integration Playbook

1. **Install & Verify the Binary (Linux x86-64):**
   ```sh
   curl -LO https://github.com/Bndrwe/bob/releases/latest/download/bob-linux-x86_64
   curl -LO https://github.com/Bndrwe/bob/releases/latest/download/SHA256SUMS
   sha256sum -c SHA256SUMS && chmod +x bob-linux-x86_64
   ./bob-linux-x86_64 spec
   ```
   On macOS (via Docker + QEMU, disabling Rosetta) or Windows (via WSL), clone the repository and review [`tools/install.sh`](https://github.com/Bndrwe/bob/blob/main/tools/install.sh) or [`tools/install.ps1`](https://github.com/Bndrwe/bob/blob/main/tools/install.ps1) before running.
2. **Connect to Your Coding Agent via MCP:**
   ```sh
   claude mcp add -s user bob -- python3 /path/to/bob/tools/mcp/bob-mcp.py
   ```
   See [`tools/mcp/README.md`](https://github.com/Bndrwe/bob/blob/main/tools/mcp/README.md) for Claude Desktop and Cursor JSON configurations.
3. **Iterate & Export Game-Ready GLBs for Three.js / WebGPU:**
   ```sh
   # Fast geometry check (milliseconds, prints watertight/genus/bbox JSON)
   bob eval --json examples/threejs_scene.pipe

   # Fast 400px preview render
   bob eval -q --preview --render preview.png examples/threejs_scene.pipe

   # Full scene GLB (all parts + PBR materials + KHR_lights_punctual + camera)
   bob eval --scene --out scene.glb examples/threejs_scene.pipe

   # Optional: generate box-projected UVs if your shader/engine expects TEXCOORD_0
   python3 tools/glb_uv.py scene.glb scene_uv.glb
   ```
   In Three.js, load `scene.glb` with `GLTFLoader` and set `renderer.toneMapping = THREE.ACESFilmicToneMapping` to match Bob's lighting response. Run exported GLBs through **[glTF-Transform](/tools/gltf-transform/)** or **[Hullyeah](/tools/hullyeah/)** when compressing for browser delivery.
4. **Export Rigged Game Characters with Named Clips:**
   ```sh
   bob eval examples/game_character.pipe --out pip.glb
   ```
   Parts bound via `bind(p)` export together with the skeleton and named clips (`idle`, `walk`, `run`, `jump`, `turn`, `attack`) ready for `THREE.AnimationMixer`, Godot, Unity, or Unreal.

## Performance Budget, Trade-offs & Verification

- **Published Benchmarks (31-part geometric mean, 5 runs on a 4-core machine):**
  - Whole run (cold start + build + save GLB): **3.82 ms** vs. **6.59 ms** in Sculta 0.4.8-dev (1.7× faster) and **720 ms** in Blender 4.0.2 (189× faster).
  - Modeling step only: **1.30 ms** (2.1× faster than Sculta, 26× faster than Blender); peak memory **1.99 MB** (vs. 5.89 MB / 219 MB); **32/32 closed solids**.
  - Heavy boolean stress test: a 384×192 sphere with 268 overlapping crater cuts builds watertight in ~2 s.
- **Platform & Pipeline Trade-offs:**
  - Native binary targets x86-64 Linux (macOS/Windows run via Docker/QEMU or WSL; experimental native [Metal](https://github.com/Bndrwe/bob/blob/main/tools/metal/README.md) and [CUDA/OptiX](https://github.com/Bndrwe/bob/blob/main/tools/optix/README.md) builds cover a subset of scenes and are unproved).
  - Each part carries a single material, and procedural shaders export as base colour + material `extras` unless baked via `tools/blender/bob_import.py --bake`.
- **Verification Suite:** Run `bench/tests.sh` for the regression suite, `python3 bench/compare.py` for Sculta parity/timing, `python3 tools/mcp/test_mcp.py` for MCP checks, and `node bench/validate_glb.mjs` to validate exported GLB files.

## Source & Licensing

- **Repository:** https://github.com/Bndrwe/bob
- **Latest Release:** https://github.com/Bndrwe/bob/releases/latest
- **Key Docs:** [`skills/bob/SKILL.md`](https://github.com/Bndrwe/bob/blob/main/skills/bob/SKILL.md) · [`tools/mcp/README.md`](https://github.com/Bndrwe/bob/blob/main/tools/mcp/README.md) · [`tools/blender/README.md`](https://github.com/Bndrwe/bob/blob/main/tools/blender/README.md) · [`docs/FAQ.md`](https://github.com/Bndrwe/bob/blob/main/docs/FAQ.md) · [`bench/results/BLENDER.md`](https://github.com/Bndrwe/bob/blob/main/bench/results/BLENDER.md)
- **License:** [MIT License](https://github.com/Bndrwe/bob/blob/main/LICENSE) (Copyright © 2026 Andrew).
