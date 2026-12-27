# Fruit Chits Club — Realistic Visual Upgrade (Test Build)

This is a separate visual-upgrade build based on the supplied Fruit Chits Club source. It is intended for a test deployment. Do not replace the original live service until the new build has been tested on phones and in multiplayer.

## What changed

- Reworked the interface into a dark walnut / forest-green / antique-brass visual theme.
- Updated typography, menu panels, buttons, score panels, player labels and game HUD.
- Rebuilt the 3D fruit chit materials: ivory face, decorative border, thicker gold-toned edges, and a deep-green patterned reverse.
- Added a woven green felt texture and warmer lighting.
- Added dark wood floor/table materials, a brass table rim and inlay, and extra table detailing.
- Added dark wall panelling and warm wall sconces to give the play scene a more coherent room environment.
- Refined the chit-flight animation with rotation, scale response and a small landing settle.
- Added subtle fabric weave/bump detail, a softer torso silhouette, collar, zipper and pocket details to the existing stylised avatars.

## What was intentionally preserved

- Game rules and scoring.
- Practice mode and bots.
- Multiplayer rooms and the existing 4 / 6 / 8 / 10 seat choices.
- Avatar customisation and saved settings.
- Existing WebSocket server protocol and private-hand visibility rules.
- Existing PWA structure and app icons.

## Run locally

1. Install Node.js 18 or newer.
2. In this folder run `npm install`.
3. Run `npm start`.
4. Open `http://localhost:3000`.

## Deploy a separate test service on Render

- Create a new GitHub repository named `Fruit-Chits-Club-3D`.
- Upload the contents of this folder to the repository root (not an extra nested folder).
- In Render create a new Web Service connected to that repository.
- Build command: `npm install`
- Start command: `npm start`
- Keep the original Render service unchanged until this test service passes.

## Verification status

- `server.js` passed `node --check`.
- The inline JavaScript in `index.html` passed `node --check`.
- Full browser rendering, Node dependency installation, server startup and multiplayer play were not verified in this environment. The `ws` dependency must install on Render or locally before the server can start.

## Known limitation

This is a substantial visual pass on the existing procedural Three.js scene, not a replacement with photogrammetry or externally modelled photorealistic characters. Character meshes remain the game's existing stylised 3D avatars. A later asset pass would be needed for truly realistic human models and high-detail fruit models.
