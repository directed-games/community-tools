---
title: Horrd
tagline: Find CC0 GLB props that fit a scene's dimensions and download budget before fetching the meshes.
kind: plugin
category: level-design
platforms:
  - universal
  - threejs
tags:
  - glb
  - gltf
  - cc0
  - mcp
  - scene-layout
license: MIT
repo_url: https://github.com/naurunnahansa/horrd-plugin
demo_url: https://horrd.com/developers/
author:
  github: naurunnahansa
  name: Himashi
  url: https://horrd.com/
agent_prompt: |
  Read the README at https://github.com/naurunnahansa/horrd-plugin and the horrd-model-fit skill first. Explain what the local Python helper reads and what enabling the optional remote MCP connection would share.
  Work alongside my game project. Ask before cloning, installing anything, contacting a remote service or changing files. Do not overwrite project files.
  Use a saved Horrd models.json if available. Try finding a coffee table up to 1200 mm wide and 650 mm deep with a 12000000-byte GLB limit. Show the model page, dimensions, license and remaining bytes. Stop before downloading a mesh.
---

## Choose a prop before loading geometry

A level designer can search for props through the read-only MCP connection or use the included Python skill with a saved model index. The second route works offline once you have the index.

For example, a table might fit between two sofas but exceed your scene's remaining download budget. From the plugin repository root, run this with Python 3 and a saved [model index](https://horrd.com/models/models.json).

```sh
python3 skills/horrd-model-fit/scripts/fit.py "coffee table" --manifest models.json --width 1200 --depth 650 --bytes 12000000
```

In the tested catalog, the smoked glass coffee table measures 1,200 × 600 mm and its GLB uses 11,625,516 bytes. That leaves 374,484 bytes and no spare width. Reduce the width limit if the scene needs clearance. File bytes measure transfer size, not GPU memory.

The MIT license covers the plugin code. The example uses Horrd's AI-assisted CC0 models. Check each result's license and source separately. The hosted service has download limits.
