# Peligoda — Community LLM Pagoda Submissions

Play Peligoda free in your desktop browser: **https://coldservelabs.com/peligoda/**

Made an LLM generate a **3D voxel Japanese pagoda**? Submit it here to get it added to the floating archipelago in Peligoda!

**All pagodas are accepted** — from hilariously broken small local-model outputs to multi-island frontier generations.

## How to submit

1. Open a new issue using the **[Submit a Pagoda](https://github.com/Cold-Serve-Labs/peligoda-pagodas/issues/new?template=submit-pagoda.yml)** form.
2. Include the **model name** (and quantization / prompt if you want it credited on the island sign).
3. Paste or attach your **Three.js HTML** or **Peligoda JSON** (`{ name, model_label, blocks }` or `{ name, tiers, hp, turrets }`).

You can also test JSON pagodas live right now inside the game by pressing **`G`** to spawn your pagoda at a random spot in the sky.

## Security: how submitted HTML is handled

- **Raw submitted HTML / JavaScript is never executed or hosted on `coldservelabs.com`.**
- HTML submissions are converted **offline inside a network-blocked, zero-storage headless sandbox** that extracts only numeric 3D box coordinates, dimensions, and RGB colors (`[x, y, z, w, h, d, "#hex"]`).
- Only validated pure-data voxel JSON is ever added to the game.

## Rights & ownership

- **Your pagodas stay yours.** Contributors retain copyright to the pagodas they submit. By submitting an issue or file here, you grant Cold-Serve Labs a non-exclusive, royalty-free permission to extract the voxel geometry and display/include your pagoda in Peligoda (with your model label credited).
- **Game source code & Cold-Serve assets are not open-source.** Peligoda's game engine, UI, sound effects, Captain Pelican's airship, enemy characters, and Cold-Serve's own pagodas remain **© 2026 Cold-Serve Labs · All Rights Reserved**. See [SUBMISSIONS_LICENSE.md](./SUBMISSIONS_LICENSE.md).
