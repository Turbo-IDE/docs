---
title: Turbo-IDE G3 Engine Extensions
sidebar_position: 18
---

# Turbo-IDE G3 Engine Extensions

Turbo-IDE ships four engine extensions ported from Turbo-IDE G3 Advanced Studio (the Gandi 3 engine). Their extension IDs and block opcodes are unchanged from the originals, so `.sb3` projects made in either editor open in the other:

- **Turbo-IDE Physics** (`gandiPhysics`) — rigid bodies, joints, liquids, soft bodies and ropes.
- **Turbo-IDE Particles** (`gandiParticles`) — fire, smoke, weather, explosions and bullets.
- **Turbo-IDE Lighting** (`gandiLighting`) — point, spot and sun lights with soft shadows and bloom, drawn by the renderer's lighting pipeline.
- **Turbo-IDE Kamera v0.2** (`GandiKamera`) — camera movement, follow, zoom and bounds for scrolling games.

:::note
These extensions are served from the editor itself (`/static/turboshare-extensions/gandi-*.js`), so loading them needs a connection to the editor you are using. Projects that use them will **not** work in offline packaged exports — the same limitation as other TurboShare-hosted extensions such as CloudDB.
:::

## Known limitations in v1

- **Blocks only, no rig editor yet.** In G3 Advanced Studio these engines also have an editor-side rig UI (collision shapes, lights and emitters attached to objects, scene settings panels) hosted by that editor. Turbo-IDE v1 does not include that host UI, so configure everything with blocks when the flag is clicked. Rig data saved inside a project by G3 Advanced is preserved and still read.
- **Kamera folder blocks** (`targets in folder`, folder menus) rely on sprite folders, which Turbo-IDE sprites do not have. Those blocks will not match any sprite; the camera movement/follow/zoom blocks work normally.
- **Scene-system projects** from G3 (multiple scenes per project) open as a single flat project; scene-switching blocks are not part of Turbo-IDE.

## Credits and licenses

- Extensions ported from `gandi3` (`packages/fx`), original authors 白猫 (little-starts) and kukemc; Kamera by Shawn and DT. License: MIT.
- The renderer lighting pipeline (`scratch-render/src/lighting/`) is ported from Gandi 3's renderer. License: BSD-3-Clause (see `gandi3/COPYRIGHT.md`).
