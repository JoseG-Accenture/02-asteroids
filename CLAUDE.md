# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Asteroids clone in plain HTML5 Canvas + vanilla JS. No dependencies, no bundler, no build step, no tests, no linter. README and in-game text are in Spanish; keep UI strings and code comments in Spanish for consistency.

## Running

Open `index.html` directly in a browser, or serve locally: `npx serve .` (http://localhost:3000).

## Architecture

Everything lives in `game.js` (loaded by `index.html`, which only defines a fixed 800x600 `<canvas id="canvas">`). The file is organized in sections:

- **Input**: global `keys` (held) and `justPressed` maps keyed by `e.code`. `pressed(code)` is a consume-once read (used for Space so shooting/restart is per keypress, not auto-repeat).
- **Entities** (`Bullet`, `Asteroid`, `Ship`, `Particle`): each has `update(dt)`, `draw()` and a `dead` flag; entities draw directly to the global `ctx`. Positions wrap toroidally with `wrap(v, max)` using the constants `W`/`H` (except `Particle`, which does not wrap).
- **Game state**: module-level globals (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`) and a `state` machine: `'playing'` → `'dead'` (2s respawn timer, asteroids keep moving) → `'playing'`, or → `'gameover'` (Space calls `initGame()`).
- **Loop**: `requestAnimationFrame` loop with `dt` in seconds, clamped to 0.05s. `update(dt)` then `draw()`.

Gotchas:
- Asteroid `size` is 1–3 and indexes the parallel arrays `RADII`, `SPEEDS`, `POINTS`; adding a size or type means updating all three. Note `POINTS` gives smaller asteroids more points (the README table lists it the same way).
- Collision is circle-based via `dist()`; ship-vs-asteroid uses `a.radius * 0.82` as a forgiving hitbox and is skipped while `ship.invincible > 0` (3s after any `ship.reset()`, including each new level).
- Dead entities are removed by `filter` on `dead` each frame; asteroid splits are collected in `newAsteroids` and concatenated after the bullet loop to avoid mutating the array mid-iteration.
- The README mentions power-ups and a "shooting star" asteroid type that are not implemented in `game.js`.
