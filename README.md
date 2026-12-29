# Neon Racing Game

A browser-based 3D neon street-racing prototype built with Three.js.

## Play locally
1. Open this repository in a terminal.
2. Run a local static server in the project folder, for example:
   `python -m http.server 8000`
3. Visit `http://localhost:8000`.

The page imports Three.js from jsDelivr, so an internet connection is required.

## Controls
- **W / Up:** accelerate
- **S / Down:** brake / reverse
- **A,D / Left,Right:** steer
- **Space:** nitro
- **R:** reset car
- **Mobile:** use the on-screen steering, throttle, brake and nitro controls.

## Deploy
This is a static site. It can be hosted with GitHub Pages or any static hosting provider. Set the publish/root directory to the repository root; the entry file is `index.html`.

## Current scope
Single-player arcade racing prototype with a neon circuit, chase camera, AI rivals, lap timing, speed HUD and responsive touch controls. It is a prototype, not an online multiplayer game.
