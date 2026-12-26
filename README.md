# Karesansui

A first-person zen garden in the browser. Rake the sand. No timer, no points.

The garden — stones, moss, trees, lantern, walls — is regenerated on every visit. Add `?seed=1234` to the URL to revisit a specific layout.

## Controls

| Input | Action |
|---|---|
| Click | Enter (pointer lock) |
| WASD | Walk |
| Hold mouse / Space | Rake |
| 1 / 2 / 3 | Single tine, 5-tine, 9-tine rake |
| C | Smooth the bed |
| R | Restore the classic pattern |
| M | Mute |

## Tech

Single `index.html`, Three.js r170 from a CDN. The sand is a 2048×1280 GPU heightfield: rake stamps, angle-of-repose settling, and a displaced, self-shadowed sand material. All audio is synthesised with WebAudio.

Run locally: `python3 -m http.server` in this folder, then open http://localhost:8000.
