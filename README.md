# Ammo Runner Prototype

A single-page React + Tailwind prototype for a hybrid-casual runner/matcher game. Everything lives in `index.html` and loads from CDNs, so you can open and play it without installing dependencies.

## Play the game

### Easiest: open the file directly
1. Locate `index.html` in the repo root.
2. Double-click it (or right-click → open with your browser). The browser will load the game using the CDN scripts.

### Optional: run a tiny local server
If you prefer `http://localhost` instead of a `file://` URL:
1. In this folder, run: `python -m http.server 3000`
2. Visit `http://localhost:3000/index.html` in your browser.

## Controls
- **Left / Right buttons** on-screen move lanes.
- **ArrowLeft / ArrowRight keys** also work.

## Gameplay rules
- Grab colored ammo pickups to set your current weapon.
- Break walls only when your weapon color matches the wall color.
- Being empty or mismatching a wall ends the run.
- Each cleared wall grants +10 points; speed ramps ~10% every 50 points.
- A Game Over overlay includes a **Play Again** button to restart.
