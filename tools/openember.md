---
title: OpenEmber
tagline: Real-time smoke and fire simulator in Rust with a node graph, a GPU solver, a Blender bridge and a browser build.
kind: tool
category: shaders-vfx
platforms:
  - rust
  - webgl
  - universal
tags:
  - smoke
  - fire
  - fluid-simulation
  - vfx
  - node-graph
  - rust
license: MIT
repo_url: https://github.com/opencodepers/openember
demo_url: https://opencodepers.github.io/openember/
image_url: ""
install_cmd: git clone https://github.com/opencodepers/openember.git
author:
  github: opencodepers
  name: opencodepers
  url: https://github.com/opencodepers
agent_prompt: |
  Set up OpenEmber for volumetric smoke and fire in my game or VFX work.

  Repository: https://github.com/opencodepers/openember

  1. Clone it alongside this repository and read its README first. It is MIT licensed and needs a Rust toolchain for the desktop app; a browser build is already live, so try that first.
  2. Say plainly what it does and does not do: it simulates and renders smoke and fire on a grid with a node graph and a GPU solver, and it bridges to Blender for volume work. It is not a general fluid solver and it does not render through a game engine.
  3. Ask me before installing global packages, changing build scripts or overwriting files.
  4. Run a small test: load an example, step the solver, and show me the measured step time and grid size rather than a frame rate claim.
  5. Do not pipe remote scripts into a shell and do not touch credentials.
---

> Open-source project by **[opencodepers](https://github.com/opencodepers)**. Listed in the Directed Games open-source toolkit with full upstream attribution.

## What it does

OpenEmber simulates smoke and fire on a 3D grid and renders the result, fast enough to iterate in real time. Setup happens in a node graph: sources, forces, vorticity, turbulence and timing are nodes you wire together, and the graph can be saved, copied and pasted between scenes.

The core is Rust. The same solver runs in the desktop app and as a WebAssembly build in a browser tab, with the solver stepping in a Web Worker so the page stays responsive. Volume data can be handed to Blender.

## How to use it

1. Open the browser build at https://opencodepers.github.io/openember/ or run the desktop app.
2. Load an example scene, or add a source node and a force node and wire them to the solver.
3. Step and look: tweak the graph while the sim runs, then export the volume or take it to Blender.

## Honest limits

- The browser build runs raw WebGL 2 with a single threaded solver. In Chrome, a 32 cubed step measured 23.61 ms against a 50 ms budget, and 48 cubed measured 106.70 ms against a 168.75 ms budget, both on a software GL path. Treat those as budgets met, not as a frame rate promise.
- The WebAssembly module is about 1.8 MB.
- Not tested on physical GPUs, Firefox, Safari or phones.

## Links

- **Source:** https://github.com/opencodepers/openember
- **Live browser build:** https://opencodepers.github.io/openember/
