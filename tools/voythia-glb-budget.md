---
title: GLB Budget by Voythia
tagline: Local GLB preflight for configurable file-size, triangle-estimate and embedded-image budgets before shipping web 3D assets.
kind: tool
category: cli-pipeline
platforms:
  - threejs
  - webgpu
  - webgl
  - universal
tags:
  - glb
  - gltf
  - asset-pipeline
  - preflight
  - ci
license: MIT
repo_url: https://github.com/Jambenni/voythia-glb-budget
demo_url: https://voythia.com/outils/glb-budget/web/index.html
install_cmd: git clone https://github.com/Jambenni/voythia-glb-budget.git
author:
  github: Jambenni
  name: Voythia
  url: https://voythia.com/
agent_prompt: |
  Evaluate GLB Budget as a standalone asset-preflight tool alongside my game repository, not as a runtime dependency.
  Read the README and source documentation at https://github.com/Jambenni/voythia-glb-budget before running anything. It needs Node.js 20+ for the CLI and has no npm dependencies.
  Ask me before cloning into a particular folder, installing software, modifying build scripts or overwriting files. Use the original synthetic fixture first. Run npm test from the tool folder, generate a fixture with node examples/fixture.mjs example.glb, and inspect it with node bin/glb-budget.mjs --json example.glb.
  Present the result and explain the distinction between stored and scene triangle estimates. Do not equate static measurements with frame rate, GPU memory, or full glTF specification compliance. Suggest a project-specific budget only after discussing actual device testing.
---

## What it does

GLB Budget is an experimental MIT-licensed standalone asset preflight for binary glTF (GLB) files. It checks actual file size, an estimate of stored triangles, embedded image bytes, external resource declarations and selected structural fields before a model is added to a Three.js, WebGL or WebGPU pipeline. It can run locally in a modern browser or in a Node.js CLI. Selected model data stays in the browser in the web tool.

For a game pipeline, it can act as a budget gate after exporting or optimizing an asset. It does not modify models. This is complementary to glTF-Transform or the official Khronos glTF Validator rather than a replacement.

## How to use it

1. Read the upstream README and confirm the project-specific size and geometry budgets.
2. With Node.js 20+, run the included automated tests, then generate an original synthetic asset and inspect it.

```sh
npm test
node examples/fixture.mjs example.glb
node bin/glb-budget.mjs --max-mib 8 --max-triangles 200000 --max-texture-mib 4 example.glb
node bin/glb-budget.mjs --json example.glb
```

3. Use meaningful limits for your project; the numerical defaults are illustrative starting points, not measured limits for a particular device. Exit code 0 indicates passing checks and budgets; 1 indicates structural or budget failure; 2 indicates invalid arguments or read/inspection error.
4. For a reproducible node-reuse check, run `node examples/two-mesh-nodes.mjs two-mesh-nodes.glb` and inspect the resulting file. It has one stored triangle and two scene triangles. This distinction matters when reusing one mesh in multiple nodes.
5. Confirm full specification compliance with Khronos glTF Validator, then test actual performance and rendering on target devices.

## Limitations

Version 0.1.2 is experimental. It does not measure FPS, LCP, GPU memory, draw calls, or viewport-visible triangles. Some extensions, sparse accessors, image decoding and animation semantics are not fully validated. The repository includes 33 internal automated tests and original synthetic fixtures. Development was AI-assisted; external critical evaluations are welcome.

## Links

- **Browser demo:** https://voythia.com/outils/glb-budget/web/index.html
- **Source and tests:** https://github.com/Jambenni/voythia-glb-budget
- **Technical methodology and independent evaluation kit:** https://voythia.com/outils/glb-budget/web/evaluation.html
