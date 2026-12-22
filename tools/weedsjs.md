---
title: WeedsJS
tagline: Procedural grass, row crops, vineyards, climbers, moss, and wildflower habitats (180 species, 42 biomes) for Three.js WebGPU & WebGL 2.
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
  - tsl
  - vegetation
  - grass
  - foliage
  - procedural-generation
  - webgl
license: MIT
engine_version: Three.js >=0.185.1 <0.188.0 (WebGPURenderer & WebGL 2), Node.js 24, Vite 8.2
repo_url: https://github.com/maxliebscher/WeedsJS
demo_url: https://maxliebscher.github.io/WeedsJS/
image_url: https://raw.githubusercontent.com/maxliebscher/WeedsJS/main/docs/media/root-trail.webp
install_cmd: npm install three@0.187.0 https://github.com/maxliebscher/WeedsJS/archive/main.tar.gz
author:
  github: maxliebscher
  name: Maximilian Georg Liebscher
  url: https://www.maxliebscher.com
verify_note: "Reviewed maxliebscher/WeedsJS (v0.24.1): MIT license, optional peer Three.js >=0.185.1 <0.188.0, subpath exports (weedsjs, weedsjs/grass, weedsjs/crops, weedsjs/geometry), 180 catalog entries + 6 moss/lichen surface presets (186 scientific taxa in plantTaxa), 42 biomes, 32 interactive habitats, TSL WebGPU/WebGL 2 shaders, 4-body plant contact controller, and docs/API.md."
agent_prompt: |
  Help me integrate WeedsJS (https://maxliebscher.github.io/WeedsJS/ · https://github.com/maxliebscher/WeedsJS) for procedural grass, crops, wildflowers, vines, climbers, moss, or aquatic vegetation in this game project.

  1. Brief me first on licensing and compatibility: read `LICENSE` (MIT), `README.md`, and `docs/API.md`. Note that `weedsjs` is currently installed from GitHub (pin a commit SHA in production) and targets `three >=0.185.1 <0.188.0`.
  2. Choose the right subpath and renderer path for my project:
     - **Animated Three.js WebGPU / WebGL 2 fields (`weedsjs`, `weedsjs/grass`, `weedsjs/crops`):** Use `createGrass`, `createCrop`, `createMixedField`, etc. with `WebGPURenderer` from `three/webgpu` (its WebGL 2 fallback runs the same TSL thin-leaf materials).
     - **Standalone / Worker / Classic `WebGLRenderer` geometry (`weedsjs/geometry`):** Use `createPlantGeometry`, `getPlantData`, `createStandGeometry`, `getBedPlan`, `getLagoonPlan`, `getSurfaceData`, `plantCatalog`, and `plantTaxa` with zero dependency on `three/webgpu`, TSL, or the DOM.
  3. Preserve WeedsJS's coordinate, terrain, contact, and memory contracts:
     - All coordinates use local metres with **Y up**; `extent` is a **half-width** in metres (`extent: 6` covers 12 × 12 m; `extent: 512, distance: 52` creates a 1,024 m field with a 52 m moving window).
     - Supply `heightAt(x, z)` or `surfaceAt(x, z)` for uneven terrain, `createObstacleMask` to keep roots clear of static props, and `growBudget` in `update()` to spread far-tile planting across frames.
     - For walking contact, update up to 4 nearby actor capsules via `contacts.advance(dt, actors)` (each actor supports a custom world-space `up` axis for spherical worlds); note contact bends rendered vertices only and does not affect CPU raycasts.
     - Always call `.dispose()` on retired fields and own disposal of custom geometries/materials built via `weedsjs/geometry`.
  4. Ask me before installing packages, changing Three.js versions, or modifying scene render loops. Verify a local checkout with `npm test` (and `npm run check` when Chrome with WebGPU is available).
capabilities:
  - foliage-vegetation
  - wind-simulation
  - procedural-terrain
  - worlds-terrain
  - lod-impostors
  - photorealistic-environments
search_terms:
  - procedural grass Three.js
  - Three.js WebGPU foliage vegetation
  - interactive grass bending contact
  - procedural crops vineyards wildflowers
  - Three.js TSL grass shader
  - procedural moss lichens climbers
  - large field instanced grass LOD
  - harvestable game garden crops
  - underwater seagrass coral lagoon
  - headless plant geometry generator
technology:
  - Three.js
  - WebGPU
  - TSL
  - WebGL
  - JavaScript
  - Node.js
threejs_integration: ready
feature_compat:
  webgpu-tsl: native
  webgl2-fallback: native
  plant-contact: native
  lod-streaming: native
  headless-geometry: native
  moss-climbers: native
related:
  - geolojs
  - folio-2025
  - living-trees
  - ez-tree
  - directed-desert
  - directed-lighting
  - terrain3d-scatter
benchmarks: "180 catalog species (+6 moss/lichen presets), 42 biomes, 32 habitats; 42–56 tris/tuft near tall grass with 2,048+ shared far instance pages and 1,024m+ moving-window fields."
---

> Open-source procedural vegetation, crop, climber, moss, and habitat engine for Three.js (WebGPU & WebGL 2) by **[Maximilian Georg Liebscher](https://www.maxliebscher.com)** ([github.com/maxliebscher/WeedsJS](https://github.com/maxliebscher/WeedsJS)). Listed in the Directed Games open-source toolkit with full upstream attribution under the MIT License.

## Overview & Why It Matters for Directed Games

Shipping lush natural environments in browser games usually stalls on massive foliage texture atlases, brittle billboard pop-in, and static grass that clips right through walking characters. **WeedsJS** generates **180 cataloged plant and reef entries** (plus **6 moss and lichen surface presets**, all mapped to scientific names in `plantTaxa`), **42 biomes**, and **32 interactive habitats** directly in JavaScript—with zero external model files, automatic multi-tier LODs, shared far-instance buffer reuse, and TSL wind/contact shading across both WebGPU and WebGL 2.

What sets WeedsJS apart for Three.js and WebGPU worlds:
- **Grass, Crops, Vineyards & Mixed Fields:** Three grass styles (`meadow`, `painterly`, `lawn`), 41 field profiles (grains, pulses, roots, oilseeds, flax, maize, sunflowers, hop yards with shared instanced posts/wires, storm lodging, tramlines, stubble), 3 vineyard training systems (`arch`, `y`, `lyre`), and `createMixedField` where each planting point stays pinned to one species across camera travel and LOD switches.
- **Harvestable Gardens, Formal Hedges, Climbers & Moss:** Interactive picking/cutting and regrowth across 12 kitchen/fruit/root beds (with optional underground root cutaways), path-driven clipped box/yew hedges and topiary, climbing vines (`ivy`, `bostonIvy`, `virginiaCreeper`, `honeysuckle`, `clematis`, `houseVine`, `climbingRose`) guided over walls/corners/arches/poles, and mesh-crawling moss/lichen colonies that cross UV seams and replay onto user GLBs.
- **Woodland, Wetlands, Ponds & Underwater Reefs:** Primeval fern/horsetail/butterbur understories, ponds and shallow-water banks driven by water depth/current, plus submerged seagrass lagoons and coral gardens (`seaAnemone`, `seaFan`, `tableCoral`, `brainCoral`, `seaStar`, `seaCucumber`, `cushionSponge`).
- **Interactive Plant Contact & Leaf Spacing:** Swept capsule trails for up to **4 simultaneous moving actors** (supporting slope normals and arbitrary world-space `up` axes for spherical planets), `createObstacleMask` static clearance discs, and optional `leafSeparation` for close-up broad-leaf shots.
- **Renderer-Free Geometry Subpath (`weedsjs/geometry`):** Build individual species templates, typed array buffers, and single-draw distant stands in Node.js, Web Workers, or classic `WebGLRenderer` / external engines with zero `three/webgpu` or DOM dependency.

## Technical Architecture & Key Source Files

- **Field & Biome Entry Points (`weedsjs`, `weedsjs/grass`, `weedsjs/crops`):** [`src/field.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/field.js) (main package entry), [`src/grass.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/grass.js) / [`src/blades.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/blades.js) (tall/short grass tufts, basal shoots, far instance paging), [`src/crops.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/crops.js), [`src/vineyard.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/vineyard.js), [`src/hop-yard.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/hop-yard.js), [`src/biome.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/biome.js), [`src/cultivation.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/cultivation.js), and [`src/seasons.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/seasons.js).
- **Standalone Geometry & Taxonomy Core (`weedsjs/geometry`):** [`src/geometry.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/geometry.js) (`createPlantGeometry`, `getPlantData`, `createStandGeometry`, `plantCatalog`), [`src/taxonomy.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/taxonomy.js) (`plantTaxa` covering 186 IDs), [`src/species.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/species.js), [`src/plants.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/plants.js), [`src/beds.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/beds.js), [`src/hedge.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/hedge.js), [`src/climbing.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/climbing.js), [`src/surface.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/surface.js) (moss & lichen colonies), and [`src/lagoon-reef.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/lagoon-reef.js) / [`src/reef-corals.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/reef-corals.js).
- **Contact, Leaf Spacing & Distance Streaming:** [`src/contacts.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/contacts.js) and [`src/contact-node.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/contact-node.js) (4-body swept capsule contact shader + spherical `up` support), [`src/leaf-spacing.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/leaf-spacing.js), [`src/distance.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/distance.js), and [`src/storage.js`](https://github.com/maxliebscher/WeedsJS/blob/main/src/storage.js).
- **Six Interactive Labs & Complete Reference Scene:** [`lab/example.js`](https://github.com/maxliebscher/WeedsJS/blob/main/lab/example.js) (minimal complete lighting scene) plus `/`, `/plants.html`, `/contact.html`, `/climbers.html`, `/moss.html`, and `/example.html` live at [maxliebscher.github.io/WeedsJS](https://maxliebscher.github.io/WeedsJS/).

## Quick Start & Integration Playbook

1. **Install With Three.js r187 (`three >=0.185.1 <0.188.0`):**
   ```sh
   npm install three@0.187.0 https://github.com/maxliebscher/WeedsJS/archive/main.tar.gz
   ```
   Replace `main` with a commit SHA to pin a production build.
2. **Add an Animated Meadow or Large Moving-Window Field (`WebGPURenderer`):**
   ```js
   import { createGrass } from 'weedsjs'

   const meadow = createGrass({
     style: 'meadow',
     extent: 6, // half-width in meters (12 x 12 m patch); use e.g. extent: 512, distance: 52 for large worlds
     seed: 144,
     heightAt: (x, z) => myTerrainHeight(x, z)
   })
   scene.add(meadow.group)

   function draw(seconds) {
     meadow.update(camera, seconds, 0.6)
     renderer.render(scene, camera)
   }
   // On scene teardown:
   // meadow.dispose()
   ```
3. **Wire Player Contact & Static Obstacle Clearance:**
   ```js
   import { createGrass, createObstacleMask } from 'weedsjs'

   const mask = createObstacleMask([{ x: -1, z: 3, radius: 0.42 }], {
     clearance: 0.08,
     reach: 0.6,
     cellSize: 1
   })
   const verge = createGrass({ ...mask, style: 'meadow' })
   ```
   Pass a shared contact controller (`contacts.advance(dt, actors)`) into `createGrass`/`createCrop` to bend grass and crop leaves cleanly around up to four walking actors or rolling objects.
4. **Generate Headless Individual Plants or Single-Draw Stands (`weedsjs/geometry`):**
   ```js
   import * as THREE from 'three'
   import { createPlantGeometry, createStandGeometry, plantCatalog, plantTaxa } from 'weedsjs/geometry'

   const geom = createPlantGeometry('dandelion', { variant: 1, lod: 'near', maturity: 0.96, growth: 1 })
   const { roughness, metalness } = geom.userData.material
   const mesh = new THREE.Mesh(
     geom,
     new THREE.MeshStandardMaterial({ vertexColors: true, side: THREE.DoubleSide, roughness, metalness })
   )
   console.log(plantTaxa.dandelion.scientificName, plantCatalog.dandelion.lods)
   ```
   Pairs naturally with **[GeoloJS](/tools/geolojs/)** (for matching procedural stone and outcrops), **[Directed Lighting](/packages/directed-lighting/)**, and **[Directed Desert](/packages/directed-desert/)**.

## Performance Budget, Trade-offs & Verification

- **LOD Geometry & Buffer Budgets (`docs/API.md`):**
  - Near tall grass uses **42 triangles per tuft** (fresh cut, 7 basal shoots) to **56 triangles** (mature), addressing 70 vertices, collapsing from 4 segments → 2 → 1 with distance.
  - Beyond a 15 m nominal radius, far grass reuses **shared pages of ≥2,048 instances** while nearby tiles keep dedicated buffers; `growBudget` spreads far-tile planting across frames.
  - Large moving-window fields (`extent: 512, distance: 52` for 1,024 × 1,024 m) share a single 256 × 256 single-channel ground variation texture; coral/lagoon distant stands drop to **20–48 triangles per clump**.
- **Trade-offs & Contracts:**
  - The thin-leaf TSL material approximates light transmission and canopy occlusion (no multi-scattering or rectangular area lights) and requires `WebGPURenderer` (WebGPU or WebGL 2 backend); use `weedsjs/geometry` with standard materials on classic `WebGLRenderer`.
  - Contact bending runs in the vertex shader (max 4 actors) and does not alter baked CPU geometry or raycasts; static obstacles require rebuilding the mask if moved.
- **Built-in Verification Suite:**
  - `npm test` runs 30+ Node test files across placement, growth, weather, biomes, climbers, moss, harvest, contacts, and buffer reuse.
  - `npm run check`, `npm run check:contacts`, `npm run check:climbers`, `npm run check:moss`, `npm run check:plants`, and `npm run motion` exercise all 180 species, 32 habitats, and contact/motion regressions on both WebGPU and WebGL 2 in Chromium.

## Source & Licensing

- **Live Labs:** [Field Lab](https://maxliebscher.github.io/WeedsJS/) · [Plant Library](https://maxliebscher.github.io/WeedsJS/plants.html) · [Contact Lab](https://maxliebscher.github.io/WeedsJS/contact.html) · [Climber Lab](https://maxliebscher.github.io/WeedsJS/climbers.html) · [Moss Lab](https://maxliebscher.github.io/WeedsJS/moss.html)
- **Repository:** https://github.com/maxliebscher/WeedsJS
- **API Guide:** [`docs/API.md`](https://github.com/maxliebscher/WeedsJS/blob/main/docs/API.md)
- **License:** [MIT License](https://github.com/maxliebscher/WeedsJS/blob/main/LICENSE) (Copyright © 2026 maxliebscher; Three.js is a peer dependency).
