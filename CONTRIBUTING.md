# Contributing to Aozora Drift

Thanks for helping improve Aozora Drift, a rainy neon-city browser driving game.

## Run it locally

The game loads car models and other assets, so serve the folder instead of opening `index.html` directly as a file:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser.

Useful keys while testing: **G** opens the garage and **T** toggles the rain.

## Report a bug

Open an issue and include:

- what you expected to happen and what happened instead
- your device, browser, and whether you were inside the city or at its edge
- the car and camera view you were using
- a screenshot or short recording when the problem is visual (for example a car facing the wrong way, blurry close-up detail, or missing shadows)

## Make a change

1. Create a branch from `main`.
2. Keep changes focused: one fix or improvement per pull request.
3. Preserve the credits for the uploaded car models in the game and README. Do not remove or replace a model without keeping its attribution accurate.
4. Protect the visual bar: realism over flash, only part of the road in standing water, cars grounded with real depth and shadow, and no performance fix that visibly compromises graphics or gameplay.
5. Test in a real browser on a GPU if you can. Drive through the inside of the city (buildings on both sides), check nearby NPC cars up close, try rain on and off, and confirm the chase view shows taillights.
6. Open a pull request describing what changed, how you tested it, and any visual or performance trade-off.

## Suggest a car or feature

Open an issue with the idea, why it fits the rainy-city mood, and — for a car model — its source and author so it can be credited properly.
