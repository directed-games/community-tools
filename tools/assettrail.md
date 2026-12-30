---
title: AssetTrail
tagline: Check a web game build or ZIP for missing glTF buffers, texture name mismatches and incorrect deployment paths.
kind: tool
category: cli-pipeline
platforms:
  - threejs
  - webgl
  - universal
tags:
  - vite
  - gltf
  - web-games
  - zip
  - deployment
  - offline
license: MIT
repo_url: https://github.com/xming5432-collab/assettrail
demo_url: "https://xming5432-collab.github.io/assettrail/?demo=files&lang=en"
image_url: "https://xming5432-collab.github.io/assettrail/gltf-card.png"
install_cmd: npm install -D github:xming5432-collab/assettrail#v0.2.0
author:
  github: xming5432-collab
agent_prompt: |
  Check the distribution files for this web game locally using AssetTrail.
  Read https://github.com/xming5432-collab/assettrail and identify the build output directory and intended deployment path.
  Show me the proposed command. Ask before installing dependencies, changing build settings or overwriting files.
  If the tool is already installed, use the local assettrail CLI on the finished folder or ZIP with the intended --base path.
  Keep files and reports local. Show any missing file, its referring source and the request path. Run the same check again after a repair.
---

## Find a missing model dependency

A web game can load its HTML, JavaScript and even the model JSON successfully, then fail when the loader requests a separate binary file.

1. Open the [example ZIP report](https://xming5432-collab.github.io/assettrail/?demo=files&lang=en). Look for `models/peak.gltf:5`.
2. Follow the chain to `peak.bin`. The relative URI puts the file beside the model, inside `models/`.
3. Select **Check fixed ZIP**. The second archive includes the geometry, corrects the spelling of a texture and fixes an image path.
4. Select **Check your build** and drop in the ZIP you plan to ship. The browser checks it locally.

## Catch the same problem in Vite

Install the development dependency above. Add the import and plugin entry to your existing config. Keep the other plugins and replace `/jam/` with your actual hosting directory.

```js
import { defineConfig } from 'vite'
import { assetTrail } from 'assettrail/vite'

export default defineConfig({
  base: '/jam/',
  plugins: [assetTrail({ base: '/jam/' })]
})
```

Vite writes the files. AssetTrail checks the result against the expected deployment directory. If you package or rename assets later, check the final archive too.

```sh
npx --no-install assettrail game.zip --base /jam/
```

The check is static. Run the game in a browser to test dynamically generated requests, server behavior and rendering.

[Source and installation](https://github.com/xming5432-collab/assettrail) · [glTF troubleshooting](https://github.com/xming5432-collab/assettrail/blob/main/docs/gltf.md)
