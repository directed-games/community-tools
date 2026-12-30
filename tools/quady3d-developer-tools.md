---
title: Quady3D Developer Tools
tagline: MIT-licensed clients for quoting 3D prop jobs, resuming tasks and saving GLBs from the credit-based Quady3D API.
kind: library
category: cli-pipeline
platforms:
  - universal
tags:
  - glb
  - game-assets
  - typescript
  - python
  - mcp
license: MIT
repo_url: https://github.com/quady3dai/quady3d-tools
demo_url: https://quady3d.com/developers
install_cmd: npm install --ignore-scripts @quady3d/sdk@0.1.2
author:
  github: quady3dai
  name: Quady3D AI
  url: https://quady3d.com/
agent_prompt: |
  Read the README at https://github.com/quady3dai/quady3d-tools first.
  Suggest a TypeScript or Python client for an offline asset preparation step outside the game runtime.
  Show me where a downloaded GLB would go and how to avoid overwriting existing assets.
  Ask before installing packages or changing files. Use mock task data for the example.
  Do not read credentials, call the hosted API, upload files or spend credits.
---

## What it does

The TypeScript and Python clients let a project tool request a prop from text or an image, keep the task ID and save the resulting GLB. If a download is interrupted, check the existing task before submitting a second job. The repository also includes an MCP server and a skill for coding assistants.

The clients are MIT-licensed. The hosted models require a Quady3D account and generation uses credits. Installing the clients provides no credits or download entitlement.

## Inspect a prop before using it

1. For a no-cost test, download one of the sample chest GLBs from the [three-level comparison](https://quady3d.com/tools/lod-generator). Skip generation.
2. Compare the lid and silhouette in Blender at the intended gameplay scale. Check the origin and materials before adding collision in your engine.
3. For a custom prop, use a server-side client and check the quote before approving any generation. Keep API keys out of game builds and browser code.
