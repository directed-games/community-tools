---
title: Muslin
tagline: Clothing design tool in Rust that drafts 2D patterns, sews them into cloth and drapes them in 3D, on desktop and in the browser.
kind: tool
category: clothing
platforms:
  - rust
  - webgl
  - universal
tags:
  - clothing
  - cloth-simulation
  - sewing-pattern
  - 3d-draping
  - gltf
  - rust
license: MIT
repo_url: https://github.com/opencodepers/muslin
demo_url: https://opencodepers.github.io/muslin/
image_url: ""
install_cmd: git clone https://github.com/opencodepers/muslin.git
author:
  github: opencodepers
  name: opencodepers
  url: https://github.com/opencodepers
agent_prompt: |
  Set up Muslin for my clothing work in this repository.

  Repository: https://github.com/opencodepers/muslin

  1. Clone it alongside this repository and read its README first. It is MIT licensed and needs a Rust toolchain for the desktop app; a browser build is already live, so try that first.
  2. Tell me what it does and does not do before I depend on it: it drafts 2D sewing patterns, sews pieces, drapes them in 3D and exports the result as glTF or GLB. It is not a renderer and it has no garment library.
  3. Ask me before installing global packages, changing build scripts or overwriting files.
  4. Run a small test: open an example garment, step the cloth, and show me the measured step time and the exported file size.
  5. Do not pipe remote scripts into a shell and do not touch credentials.
---

> Open-source project by **[opencodepers](https://github.com/opencodepers)**. Listed in the Directed Games open-source toolkit with full upstream attribution.

## What it does

Muslin is a clothing design tool in Rust. You draft and edit pattern pieces in a 2D view, sew them along their edges into a garment, and drape the result as simulated cloth on a 3D body. Trims and buttonholes are objects with their own handles, seam allowance is carried into the 3D mesh, and the finished garment exports as glTF or GLB with base colours that match the pattern view.

The same core runs as a desktop app and as a WebAssembly build in a browser tab, so a garment can be opened and edited by someone with no installed software.

## How to use it

1. Open the browser build at https://opencodepers.github.io/muslin/ or run the desktop app.
2. Draw or import pattern pieces in the 2D view, then add darts, trims and buttonholes.
3. Sew the edges and switch to the 3D view to drape it on the body.
4. Grab a selected piece in the 3D view with the drag handle, adjust, then export glTF or GLB.

## Honest limits

- The browser build is raw WebGL 2 and single threaded on purpose. Sixty cloth steps measured 34 ms in Chrome, and the WebAssembly module is about 1.74 MB.
- No garment library, no renderer and no cloth presets beyond the fabric set that ships with it.
- Not tested on physical GPUs, Firefox, Safari or phones.

## Links

- **Source:** https://github.com/opencodepers/muslin
- **Live browser build:** https://opencodepers.github.io/muslin/
