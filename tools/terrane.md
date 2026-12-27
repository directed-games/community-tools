---
title: Terrane
tagline: Terrain studio in Rust with hydraulic erosion, a versioned save format and WebAssembly plugins, on desktop and in the browser.
kind: tool
category: worlds-terrain
platforms:
  - rust
  - webgl
  - universal
tags:
  - terrain
  - erosion
  - heightfield
  - wasm-plugins
  - world-building
  - rust
license: MIT
repo_url: https://github.com/opencodepers/terrane
demo_url: https://opencodepers.github.io/terrane/
image_url: ""
install_cmd: git clone https://github.com/opencodepers/terrane.git
author:
  github: opencodepers
  name: opencodepers
  url: https://github.com/opencodepers
agent_prompt: |
  Set up Terrane for my game's terrain pipeline in this repository.

  Repository: https://github.com/opencodepers/terrane

  1. Clone it alongside this repository and read its README first. It is MIT licensed and needs a Rust toolchain for the desktop app; the browser build is already served, so try that before building anything.
  2. Tell me what it does and does not do before I depend on it: it is a terrain editor with hydraulic erosion, a versioned save format and WebAssembly plugins. It has no texture authoring, no vegetation scattering and no engine integration.
  3. Ask me before installing global packages, changing build scripts or overwriting files.
  4. Run a small test: make a mountain, run one erosion pass, export the heightfield, and show me the exact command and file sizes.
  5. Do not pipe remote scripts into a shell and do not touch credentials.
---

> Open-source project by **[opencodepers](https://github.com/opencodepers)**. Listed in the Directed Games open-source toolkit with full upstream attribution.

## What it does

Terrane is a terrain studio written in Rust. You shape a heightfield, carve it with hydraulic erosion, paint erosion and flow masks, and export the result for a game or a render. The same core runs as a desktop app and as a WebAssembly build inside a browser tab, so a world can be opened, edited and handed to someone else without an install.

It is a terrain editor, not a world pipeline: there is no vegetation scattering, no texture authoring and no engine exporter. Games usually take the heightfield and masks out of it and do the rest in their own tools.

## How to use it

1. Open the browser build at https://opencodepers.github.io/terrane/ or run the desktop app from the repo.
2. Generate a base shape or raise terrain with the brushes.
3. Run one or more hydraulic erosion passes, then paint the flow and erosion masks.
4. Save the scene as a `.tses` file (format v2, part-based) or export the heightfield and masks.

## Honest limits

- The browser build is raw WebGL 2 and single threaded on purpose, because GitHub Pages cannot send the COOP and COEP headers a shared-memory build needs.
- Large scenes are bounded. A 2048 by 2048 export produced a 419,431,822 byte save with a 579.6 MiB peak while importing, and 4096 squared is still refused rather than made slow.
- Not tested on physical GPUs, Firefox or Safari.

## Links

- **Source:** https://github.com/opencodepers/terrane
- **Live browser build:** https://opencodepers.github.io/terrane/
