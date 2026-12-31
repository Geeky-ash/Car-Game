# Car-Game — Aozora Drift

A high-graphics 3D browser car game: free-drive a full-detail **2024 Porsche 992 GT3 R** through a rainy neon Japanese city at dusk, with wet-road planar reflections, neon signs, AI traffic, pedestrians with umbrellas, traffic lights, cherry blossom, and five camera views including a detailed cockpit.

![Chase view — Porsche 992 GT3 R on a rain-soaked neon street](screenshots/chase.svg)

![Front view](screenshots/front.svg)

![Cockpit view](screenshots/cockpit.svg)

## Play

Open `index.html` in a modern browser, or serve the folder with any static file server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

A GPU is recommended — the car model is kept at full quality (489,304 triangles, original-resolution textures), so loading may take a few seconds.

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

- Full-detail Porsche 992 GT3 R player car with steering/spinning wheels, suspension, body roll, clearcoat paint reflections and tire spray
- Rainy neon city free-drive grid with intersections, crosswalks and cycling traffic lights
- Wet asphalt with planar reflections of signs, buildings and cars, rain-ripple distortion and standing-water puddles
- PBR textures with normal/bump detail, atmospheric haze, volumetric storm clouds, soft + contact shadows
- AI traffic, pedestrians with umbrellas, minimap, tach-style speedometer and synthesized engine/rain audio
- Adaptive quality that reduces city/post-processing costs on weaker devices — never the car's detail

## Credits

This work is based on "2024 Porsche 992 GT3 R" (https://sketchfab.com/3d-models/2024-porsche-992-gt3-r-b76c9b2ae2d548c3869426eac4ab8a19) by Dave Love SketchFab (https://sketchfab.com/Tyler_Dave) licensed under CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
