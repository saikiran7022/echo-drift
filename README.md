# 🌀 Echo Drift

> *A memory's journey to be remembered.*

A single-file HTML5 canvas puzzle game. You are a fading memory drifting across tiles while a flood erases the world behind you. Collect emotion shards — ★ Joy, ▲ Fear, ♥ Love, ✸ Anger — to unlock the core, then race across before the water catches you.

**▶ Play it: https://saikiran7022.github.io/echo-drift/**

## Features

- **50 levels across 5 chapters**, each a stage of life with its own twist:
  | Chapter | Stage | New mechanic |
  | --- | --- | --- |
  | 1 | Childhood | the rising flood, shards, thorns, voids |
  | 2 | Growing Up | **fragile tiles** that crack when you leave |
  | 3 | First Love | **portals** + **ice slides** |
  | 4 | Ambition | **shadow** enemies + **locked gates & keys** |
  | 5 | Twilight | **drift currents** + **dual floods**, all combined |
- **4 powers** — Joy dash, Fear freeze, Love rebuild, Anger blast — charged by collecting shards.
- **Combo scoring**, stars, and a **coin shop** with spirit skins and upgrades.
- **Sound effects**, screen-shake juice, and a reduced-motion setting.
- Deterministic, seeded levels — solvability validated for all 50.
- Progress saved locally; no install, no dependencies.

## Controls

- **Move:** tap a tile next to your spirit, **swipe/slide** in a direction (slide further to move several tiles fast), or use arrow keys / WASD
- **Powers:** tap a power, or press 1–4
- **Pause:** Space / Esc / P · **Mute:** M

## Run locally

It's just one file — open `index.html` in any modern browser, or:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## License

MIT
