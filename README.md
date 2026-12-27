# SURVIVAL ARENA

A browser-based 3D third-person survival shooter prototype built with Three.js.

## Run locally
Because the game uses JavaScript modules, serve this folder with a local web server (for example VS Code Live Server). Open `index.html` through the server; do not open it as a `file://` URL.

## Controls
- W / A / S / D — Move
- Mouse — Aim / camera
- Left click — Fire
- Shift — Sprint
- Space — Jump
- R — Reload
- Esc — Release mouse; click the game to resume

## Deploy with GitHub Pages
1. Open the repository Settings.
2. Select Pages.
3. Under Build and deployment, choose Deploy from a branch.
4. Select the `main` branch and `/(root)`, then Save.
5. Wait for GitHub Pages to publish the site. The URL will appear in the Pages section.

## Prototype notes
This is a single-player prototype with a procedural island, simple enemy bots, health/ammo, shooting, and a shrinking safe zone. It uses Three.js from jsDelivr CDN, so an internet connection is required.