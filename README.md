# Car-Game — Aozora Drift

A high-graphics 3D browser car game: free-drive a full-detail **Cyberpunk car** through a rainy neon Japanese city at dusk, with wet-road planar reflections, neon signs, AI traffic, pedestrians with umbrellas, traffic lights, cherry blossom, and five camera views including a detailed cockpit.

**Play it live: https://car-game-beta-three.vercel.app**

![Chase view — Cyberpunk car on a rain-soaked neon street](screenshots/chase.svg)

![Front view](screenshots/front.svg)

![Cockpit view](screenshots/cockpit.svg)

## Play locally

Serve the folder with any static file server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

A GPU is recommended — the car model is kept at full quality (all triangles, original-resolution textures), so loading may take a few seconds.

## Controls

| Input | Action |
|---|---|
| `W A S D` / arrow keys | Drive |
| `Space` | Drift / handbrake |
| `C` | Change camera (chase, front, hood, cockpit, wide) |
| `R` | Reset car |
| `P` | Pause |
| `M` | Mute |

Touch controls (steering, gas, brake, drift, camera) appear on mobile.

## Features

- Full-detail Cyberpunk player car with steering/spinning wheels, suspension, body roll, emissive light signature, cyan underglow, clearcoat paint reflections and tire spray
- Rainy neon city free-drive grid with intersections, crosswalks and cycling traffic lights
- Wet asphalt with planar reflections of signs, buildings and cars, rain-ripple distortion and standing-water puddles
- PBR textures with normal/bump detail, atmospheric haze, volumetric storm clouds, soft + contact shadows
- AI traffic, pedestrians with umbrellas, minimap, tach-style speedometer and synthesized engine/rain audio
- Adaptive quality that reduces city/post-processing costs on weaker devices — never the car's detail

## Credits

This work is based on "Cyberpunk car" (https://sketchfab.com/3d-models/cyberpunk-car-b4301ff99d214d16a7a43708a5866bf0) by 4d_Bob (https://sketchfab.com/3d_Bob) licensed under CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
