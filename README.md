# Car-Game — Aozora Drift

A high-graphics 3D browser car game: choose from **7 cars**, then free-drive through a rainy neon Japanese city at dusk — partial puddle reflections, realistic rain, NPC traffic, pedestrians, traffic lights, and full collision physics.

**Play it live: https://car-game-beta-three.vercel.app**

![Choose your car — 7-car garage](screenshots/selection.svg)

![Chase view in the rain](screenshots/chase.svg)

![Front view](screenshots/front.svg)

![Cockpit view with rain on the windshield](screenshots/cockpit.svg)

## Cars

Pick your vehicle in the garage (keys `1`–`7` or tap). Traffic and parked cars use the same models — no random cars.

1. Cyberpunk car
2. 1987 Porsche 959 Sport
3. Chevrolet Corvette ZR1 C7
4. Chevrolet Corvette C7 Stingray
5. Corvette Stingray C8
6. Lotus Élise
7. Tesla Model 3 Performance (2024) — EV whine, instant torque, regen braking

The fleet is decimated to ~585k triangles total at player LOD0, with smooth crossfading LODs for traffic, frustum + occlusion culling, and adaptive quality.

## Play locally

Serve the folder with any static file server (car models load from `assets/`):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

A GPU is recommended.

## Controls

| Input | Action |
|---|---|
| `W A S D` / arrow keys | Drive |
| `Space` | Drift / handbrake |
| `C` | Change camera (chase, front, hood, cockpit, wide) |
| `1`–`7` | Select car in garage |
| `R` | Reset car |
| `P` | Pause |
| `M` | Mute |

Touch controls appear on mobile.

## Features

- Realistic rain: velocity streaks, wind gusts, puddle splashes/ripples, road mist, windshield droplets with wipers
- Partial wetness: standing water on ~a third of the asphalt, damp aggregate elsewhere, worn markings
- Full collision: NPC/parked cars, buildings (slide-and-bounce), props; sparks, shake, impact sound, NPC brake/swerve/honk
- NPC traffic with lane driving and red-light stopping; pedestrians with umbrellas who dodge
- Weathered neon city: detailed facades, rooftop units, canopies, signs, fog depth, photographic grade
- Frustum culling, occlusion culling, smooth-transition LOD, adaptive quality

## Credits

- This work is based on "Cyberpunk car" (https://sketchfab.com/3d-models/cyberpunk-car-b4301ff99d214d16a7a43708a5866bf0) by 4d_Bob (https://sketchfab.com/3d_Bob) licensed under CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- This work is based on "1987 Porsche 959 Sport" (https://sketchfab.com/3d-models/1987-porsche-959-sport-7f0032b6fcb64fcca34400ce4e05cc76) by Ddiaz Design (https://sketchfab.com/ddiaz-design) licensed under CC-BY-NC-SA-4.0 (http://creativecommons.org/licenses/by-nc-sa/4.0/)
- This work is based on "Chevrolet Corvette ZR1 C7" (https://sketchfab.com/3d-models/chevrolet-corvette-zr1-c7-b3fc6ff6bdaf41f4a3a0af51c37bc4c8) by Nieve5677 (https://sketchfab.com/niev) licensed under CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- This work is based on "chevrolet corvette c7 stingray pre-release" (https://sketchfab.com/3d-models/chevrolet-corvette-c7-stingray-pre-release-70527a9968fa400aa80e08948e28e206) by amogusstrikesback2 (https://sketchfab.com/amogusstrikesback2) licensed under CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- This work is based on "Corvette Stingray" (https://sketchfab.com/3d-models/corvette-stingray-edabade6d6074197ba73a52809e398a4) by Harri3D (https://sketchfab.com/harrisondorn) licensed under CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- This work is based on "LOTUS ÉLISE" (https://sketchfab.com/3d-models/lotus-elise-75e9045ac1af4cdbb69318108c81edfd) by Stéphane Agullo (https://sketchfab.com/sa3d) licensed under CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- This work is based on "Tesla Model 3 Performance (2024)" (https://sketchfab.com/3d-models/tesla-model-3-performance-2024-c123cf3df2e14561a80c9ef5d88e3076) by geyges (https://sketchfab.com/geyges) licensed under Sketchfab Standard (https://sketchfab.com/licenses)
