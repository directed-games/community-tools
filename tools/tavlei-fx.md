---
title: Tavlei FX
tagline: Preview 3D spells and combat effects in the browser, then attach casts, hits and status effects to a three.js scene.
kind: library
category: shaders-vfx
platforms:
  - threejs
  - webgl
tags:
  - threejs
  - particles
  - vfx
  - webgl
  - react-three-fiber
  - combat
  - animation
license: MIT
repo_url: https://github.com/tavlei/tavlei-fx
demo_url: https://tavlei.github.io/tavlei-fx/
image_url: https://tavlei.github.io/tavlei-fx/100-effects.jpg
install_cmd: npm install three@0.187.0 https://github.com/tavlei/tavlei-fx/releases/download/v0.1.0-preview.1/tavlei-fx-0.1.0-preview.1.tgz
author:
  github: tavlei
  name: Tavlei
  url: https://github.com/tavlei
agent_prompt: |
  Read the Tavlei FX README at https://github.com/tavlei/tavlei-fx and the three.js integration guide in skills/tavlei-fx/references/threejs.md first. This library runs inside my game.
  Check the installed three.js version, renderer, bundler and scene lifecycle. The web preview uses three.js 0.187.x. If compatible, install the project-local web archive linked in the README. Ask before changing build configuration or overwriting existing files. Keep the camera, scene, game loop and existing controls.
  Use the documented texture plugin for Vite. Bind a projectile/orb:fire cast to an existing action and attach status/burn for three seconds on impact. Advance fx.update(dt) once per frame with seconds and dispose the instance on teardown.
  Verify a complete hit and replay in the browser. Check texture requests in development and the production build and show me the trigger code.
---

## From a spell preview to an in-game hit

Tavlei FX supplies authored effect definitions and textures for three.js games. Its WebGL renderer uses three.quarks. A projectile can travel between two objects and trigger a timed status on arrival, so the impact follows the cast without a second timer.

1. Pick an effect in the [browser arena](https://tavlei.github.io/tavlei-fx/) and try the orbit and layer controls.
2. For a Vite project with three.js 0.187.x, install the [web preview archive](https://github.com/tavlei/tavlei-fx/releases/tag/v0.1.0-preview.1). Add the default export of `tavlei-fx/vite` to the existing Vite plugins array.
3. Create one effect manager for the scene. Call `cast` with the source and target objects.

```js
import { createFx } from 'tavlei-fx/game'

const fx = createFx({ scene, renderer, camera })

function cast(source, target) {
  fx.play('projectile/orb:fire', { from: source, to: target })
    .onHit(() => fx.status(target, 'status/burn', { seconds: 3 }))
}
```

Call `fx.update(dt)` with elapsed seconds once per frame before rendering. Call `fx.dispose()` when leaving the scene.

## Examples

- [Rune Break](https://tavlei.github.io/tavlei-fx/fiber/) is a playable React Three Fiber example with downloadable source.
- The [review gallery](https://tavlei.github.io/tavlei-fx/preview/) includes experimental effects outside the release. Scrub the timeline and switch the background to check contrast.
- The [integration guide](https://github.com/tavlei/tavlei-fx/blob/main/skills/tavlei-fx/references/threejs.md) covers existing projects and a local checkout.

The project uses AI-assisted authoring. Texture provenance records accompany the assets.
