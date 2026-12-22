---
title: GeoloJS
tagline: Procedural rock formations, outcrops, basalt columns, hoodoos, tsingy, and fractured stone for Three.js WebGPU/WebGL 2 and headless pipelines.
kind: library
category: worlds-terrain
platforms:
  - threejs
  - webgpu
  - webgl
  - universal
tags:
  - threejs
  - webgpu
  - webgl
  - procedural-generation
  - rocks
  - terrain
  - geology
  - lod
license: MIT
engine_version: Three.js >=0.185.0 <0.188.0 (WebGPURenderer & WebGL 2), Node.js 24, TypeScript 5.9
repo_url: https://github.com/maxliebscher/GeoloJS
demo_url: https://maxliebscher.github.io/GeoloJS/
image_url: https://raw.githubusercontent.com/maxliebscher/GeoloJS/main/docs/media/launch.jpg
install_cmd: npm install three@0.185 https://github.com/maxliebscher/GeoloJS/archive/refs/heads/main.tar.gz
author:
  github: maxliebscher
  name: Maximilian Georg Liebscher
  url: https://www.maxliebscher.com
verify_note: "Reviewed maxliebscher/GeoloJS (v0.5.0): MIT license (THIRD_PARTY.md documents MIT synthetic rock maps and optional CC0 scans), renderer-free geometry core (src/index.js, src/formations/, src/outcrop.js, src/piece.js, src/detach.js, src/gravel.js), Three.js/WebGPU TSL node materials (src/three.js, src/webgpu.js), GeologyWorker (src/client.js, src/worker.js), TypeScript declarations, and docs/guide.md."
agent_prompt: |
  Help me integrate GeoloJS (https://maxliebscher.github.io/GeoloJS/ · https://github.com/maxliebscher/GeoloJS) to generate procedural rock formations, outcrops, boulders, talus, or gravel in this game project.

  1. Brief me first on licensing and compatibility: read `LICENSE` (MIT), `THIRD_PARTY.md` (MIT code & optional synthetic WebP rock maps; optional demo scans documented separately), `README.md`, and `docs/guide.md`. Note that `geolojs` is currently installed from GitHub (or `npm pack`), requires no renderer in its core (`geolojs`), and declares optional peer `three >=0.185.0 <0.188.0` for `geolojs/three` and `geolojs/webgpu`.
  2. Ask which geology features and rendering path match my project:
     - **Renderer-free core (`geolojs`):** `compile()`, `formation()`, `outcrop()`, `piece()`, `Corridor`, `talusFan()`, `visibleIndices()`, `bakeOcclusion()`, `gravelData()` — works in browsers, Web Workers, or Node.js and emits closed indexed typed arrays, 3 LODs (`near`/`mid`/`far`), and convex prism `colliders`.
     - **Three.js WebGPU / WebGL 2 adapters:** Use `mesh(cell)` from `geolojs/three` for vertex colors on any renderer, or `stoneMaterial()` + `weatherTexture()` from `geolojs/webgpu` (TSL node material running on `WebGPURenderer` with WebGPU or WebGL 2 backend) for weathering, moss, wet stream banks, hairline joints, and close-up relief.
     - **Off-thread builds (`geolojs/client`):** Use `GeologyWorker` to stream plans with transferable buffers and revision-safe cancellation (`jobs.cancel()` on teardown).
  3. Preserve GeoloJS's coordinate, terrain, and disposal contracts:
     - All coordinates use local metres with **Y up**; paths/polygons are `[x, z]`, sizes/stations are `[x, y, z]`, and angles are radians.
     - Pass terrain either as a regular grid `{ origin: [x, z], step: [dx, dz], rows }` or irregular triangles `{ positions, indices }` (Y up, single height per XZ) so stones settle directly on rendered faces.
     - Keep original buffers for collision/growth queries and derive shorter draw index lists with `visibleIndices(cell, terrain, { clearance: 0.015 })` only where the host renders matching opaque ground.
     - The host owns disposal of all geometries, textures, and materials when replacing revisions or `Corridor` sections.
  4. Ask me before installing packages, modifying bundler/worker configs, or overwriting scene files. Verify a local checkout with `npm run check` and `npm run benchmark`.
capabilities:
  - procedural-terrain
  - worlds-terrain
  - photorealistic-environments
  - procedural-geometry
  - lod-impostors
  - pbr-materials
search_terms:
  - procedural rocks Three.js
  - Three.js WebGPU cliffs outcrops
  - basalt columns generator
  - hoodoos tsingy concretions
  - fractured stone meshes
  - Three.js rock LOD colliders
  - TSL stone weathering shader
  - wet rock moss stream shader
  - headless procedural geology
  - roadside gravel talus generator
technology:
  - Three.js
  - WebGPU
  - TSL
  - WebGL
  - JavaScript
  - TypeScript
  - Node.js
threejs_integration: ready
feature_compat:
  webgpu-tsl: native
  webgl2-fallback: native
  web-worker: native
  lod-mesh: native
  convex-colliders: native
  glb-export: native
related:
  - directed-desert
  - hydraulic-erosion
  - terrain3d-scatter
  - directed-ocean
  - directed-lighting
  - pbr-surface-library
benchmarks: "73-stone field edge builds in 48.2 ms near (23,360 tris) / 19.1 ms mid (8,030 tris, 0.221 cm p95) / 10.3 ms far (3,066 tris) in 1 draw call; 12 formations across 3 LODs."
---

> Open-source procedural geology engine for Three.js (WebGPU & WebGL 2) and headless pipelines by **[Maximilian Georg Liebscher](https://www.maxliebscher.com)** ([github.com/maxliebscher/GeoloJS](https://github.com/maxliebscher/GeoloJS)). Listed in the Directed Games open-source toolkit with full upstream attribution under the MIT License.

## Overview & Why It Matters for Directed Games

Hand-sculpting believable cliffs, talus slopes, river cobbles, and distinctive rock landmarks normally bloats browser game bundles with tens of megabytes of photogrammetry meshes that still show seams where they meet custom terrain. **GeoloJS** grows closed, watertight rock formations, fractured bedrock walls, detached slabs, loose boulders, and roadside gravel purely from a seed and compact numeric parameters—with **zero model files required**.

Its renderer-free core runs identically in browsers, Web Workers, and Node.js, outputting **one indexed buffer per rock type and spatial cell** across three silhouette-matched LOD tiers (`near`, `mid`, `far`), **convex prism colliders**, terrain-hugging contact placement, and **WebGPU TSL node materials** that respond dynamically to stream height, wetness, moss, ambient occlusion, and hairline fractures.

Key geological systems included:
- **12 Signature Formations (4 Families):**
  - *Basalt:* `organ` (Svartifoss-style pipes), `rosette`, and `causeway` (hexagonal steps with ball-and-socket cross joints), driven by `cooling`.
  - *Concretions:* `whole`, `split` (calcite-veined septarian boulders), and `trovant` (lobed sandstone growths), driven by `shrinkage` / `growth`.
  - *Hoodoos:* `spires`, `goblins`, `chimneys`, and `mushroom` sharing horizontal strata across a site, driven by `erosion`.
  - *Tsingy (Karst):* `corridor` (passable for a 0.3 m body radius), `maze`, and single `blade`, driven by `rain`.
- **Coherent Bedrock-to-Gravel Continuity:** Follow the same sandstone, Elbe sandstone (`gohrisch`), limestone, or granite from `outcrop()` walls/shelves/pillars/alcoves to matching `cliff.detach` socketed slabs (where every seam vertex has an exact mate on the wall), `talusFan()` slope debris, `piece()` loose stones (`slab`, `boulder`, `pebble`, `chip`, `menhir`, `capstone`, `drum`), and procedural `gravelData()` height/normal/albedo maps.
- **Streams, Roads & Terrain Integration:** Accepts regular height grids or arbitrary triangulated terrain meshes (`{ positions, indices }`), computes signed `waterDistance` along sloping rivers for live TSL wet-band/moss shading, and includes an incremental `Corridor` API for road cuts and verges.

## Technical Architecture & Key Source Files

- **Headless Geometry Core (`geolojs`):** [`src/index.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/index.js) (`src/index.d.ts`) orchestrates [`src/formations/`](https://github.com/maxliebscher/GeoloJS/tree/main/src/formations) (`basalt.js`, `concretion.js`, `hoodoo.js`, `tsingy.js`, `voronoi.js`, `network.js`, `shell.js`), [`src/outcrop.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/outcrop.js), [`src/detach.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/detach.js), [`src/piece.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/piece.js), [`src/contact.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/contact.js) (vertical settling & two-contact capstone/slab solver), [`src/decimate.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/decimate.js) / [`src/reduction.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/reduction.js) (quadric seam-preserving LOD reducer), [`src/buried.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/buried.js) (`visibleIndices` terrain occlusion filter), [`src/occlusion.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/occlusion.js) (`bakeOcclusion`), [`src/water.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/water.js), and [`src/gravel.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/gravel.js).
- **Three.js & WebGPU TSL Material Adapters:** [`src/three.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/three.js) (`mesh`, `gravelMaps`, `gravelTexture`, `addTriplanarProjection`) works on any Three.js renderer; [`src/webgpu.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/webgpu.js) provides `stoneMaterial()`, `weatherTexture()`, `laminaTexture()`, and `sandstonePoreTexture()` for `WebGPURenderer` (both WebGPU and WebGL 2 backends).
- **Zero-Stall Module Worker (`geolojs/client`):** [`src/client.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/client.js) and [`src/worker.js`](https://github.com/maxliebscher/GeoloJS/blob/main/src/worker.js) stream `compile()` builds off-thread with transferred typed arrays, automatically cancelling superseded jobs so stale revisions never overwrite newer ones.
- **Interactive Lab & GLB Export:** [`demo/`](https://github.com/maxliebscher/GeoloJS/tree/main/demo) powers the live WebGPU/WebGL 2 lab at [maxliebscher.github.io/GeoloJS](https://maxliebscher.github.io/GeoloJS/), including GLB export for Godot, Unity, Unreal, or Blender.

## Quick Start & Integration Playbook

1. **Install Next to Three.js (`three >=0.185.0 <0.188.0`):**
   ```sh
   npm install three@0.185 https://github.com/maxliebscher/GeoloJS/archive/refs/heads/main.tar.gz
   ```
   Or clone locally (`Node.js 24`), inspect the demo (`npm ci && npm run dev`), and pack a local tarball (`npm pack`).
2. **Generate Formations & Colliders into Three.js:**
   ```js
   import { compile } from 'geolojs'
   import { mesh } from 'geolojs/three'

   const site = compile({
     seed: 42,
     lod: 'near',
     formations: [
       { id: 'pipes', kind: 'basalt', form: 'organ', cooling: 0.35 },
       { id: 'gorge', kind: 'tsingy', form: 'corridor', rain: 0.6, x: 14 }
     ],
     pieces: [{ id: 'drum', kind: 'drum', rock: 'basalt', x: 1, z: 3, size: [1.1, 0.45, 0.43] }]
   })

   for (const cell of site.cells) scene.add(mesh(cell))
   for (const { id, colliders } of site.objects) {
     // One convex prism (footprint, bottom, top) per column, tower, or blade
   }
   ```
3. **Add WebGPU TSL Weathering, Moss & Off-Thread Builds:**
   ```js
   import { mesh } from 'geolojs/three'
   import { stoneMaterial, weatherTexture } from 'geolojs/webgpu'
   import { GeologyWorker } from 'geolojs/client'

   const jobs = new GeologyWorker()
   const weather = weatherTexture(512)
   const next = await jobs.build({ ...plan, lod: 'mid', revision: 1, joints: true, occlusion: { groundY: 0 } })
   if (next) {
     for (const cell of next.cells) {
       const material = stoneMaterial(cell.material, {
         weather,
         waterline: -0.09,
         moss: 0.85,
         joints: !!cell.joints,
         occlusion: !!cell.visibility,
         sourceCoordinates: !!cell.rockPositions
       })
       scene.add(mesh(cell, material))
     }
   }
   ```
4. **Cull Buried Triangles Against Your Terrain & Pair With Directed Packages:** Pass your height grid or `{ positions, indices }` mesh into `compile()` so rocks rest cleanly on slopes, then call `visibleIndices(cell, terrain, { clearance: 0.015 })` to trim buried triangles while keeping full closed buffers for collision. Pairs naturally with **[Directed Desert](/packages/directed-desert/)**, **[Directed Ocean](/packages/directed-ocean/)**, and **[Directed Lighting](/packages/directed-lighting/)**.

## Performance Budget, Trade-offs & Verification

- **Measured CPU & Geometry Budgets (`docs/guide.md`):**
  - 73-stone FELDEN field-edge benchmark (Node.js 24.14.0): **48.20 ms** near (`23,360` tris, `566 KB`, `1` rock draw), **19.13 ms** mid (`8,030` tris, `0.221 cm` radial p95 vs. near), **10.27 ms** far (`3,066` tris, `0.469 cm` p95).
  - Default sandstone creek (`profile: 'game'`): `12,288 / 4,608 / 1,536` triangles for the closed wall; `25,608 / 11,669 / 4,205` drawn above terrain in 1 draw call per tier.
  - Formations span from `648 / 216 / 192` tris (single tsingy `blade`) up to `27,868 / 13,368 / 5,592` tris (basalt `organ`).
- **Trade-offs & Contracts:**
  - Convex prism `colliders` enclose undercuts—use the triangle mesh where players need to walk underneath overhangs (such as a hoodoo mushroom cap).
  - `contact.js` is a geometric vertical placement solver (no rigid-body friction or tipping simulation); pair with Jolt or Rapier for dynamic rockfall physics.
  - Peer dependency targets `three >=0.185.0 <0.188.0`; the host owns GPU buffer/texture disposal when swapping `GeologyWorker` revisions or `Corridor` sections.
- **Built-in Verification Suite:**
  - `npm run check` runs unit/topology/worker regression tests (`npm test`), strict TypeScript checks (`npm run test:types`), production bundling (`npm run test:build`), the FELDEN benchmark (`npm run benchmark -- --check`), and package isolation (`npm run test:package`).
  - `npm run benchmark:gohrisch` checks thin-fin and sharp-tip invariants across seeds; `npm run qa` adds Playwright visual LOD-transition regression checks across 33 camera poses.

## Source & Licensing

- **Live WebGPU / WebGL 2 Lab:** https://maxliebscher.github.io/GeoloJS/
- **Repository:** https://github.com/maxliebscher/GeoloJS
- **Documentation:** [`docs/guide.md`](https://github.com/maxliebscher/GeoloJS/blob/main/docs/guide.md) · [`THIRD_PARTY.md`](https://github.com/maxliebscher/GeoloJS/blob/main/THIRD_PARTY.md)
- **License:** [MIT License](https://github.com/maxliebscher/GeoloJS/blob/main/LICENSE) (Copyright © 2026 Max Liebscher; optional demo surface maps and sources documented in [`THIRD_PARTY.md`](https://github.com/maxliebscher/GeoloJS/blob/main/THIRD_PARTY.md)).
