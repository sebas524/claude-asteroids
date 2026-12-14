# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A clone of the classic arcade game **Asteroids**, implemented in pure HTML5 canvas with vanilla JavaScript (ES6+). No frameworks, no bundler, no dependencies, no build step — `index.html` loads `game.js` directly via a `<script>` tag.

## Running the game

Open `index.html` directly in a browser, or serve it locally:

```bash
npx serve .
```

There is no build, lint, or test tooling in this repo — it's a static two-file app (`index.html` + `game.js`).

## Architecture

Everything lives in `game.js` (~420 lines), structured as a single `requestAnimationFrame` loop (`loop` → `update(dt)` + `draw()`) with these sections, in order:

- **Input**: a global `keys` / `justPressed` map populated by `keydown`/`keyup` listeners; `pressed(code)` consumes a one-shot press (used for shooting and restarting).
- **Utils**: `wrap` (toroidal edge wrapping — space wraps at canvas bounds `W=800`/`H=600`), `dist`, `rand`, `randInt`.
- **Entity classes**: `Bullet`, `Asteroid`, `Ship`, `Particle`. Each has its own `update(dt)` and `draw()`; entities mark themselves `dead = true` and get filtered out of their array each frame rather than being spliced in place.
- **Game state**: module-level `let` variables (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state`) instead of a state object/class. `state` is one of `'playing' | 'dead' | 'gameover'`.
- **`update(dt)`**: branches on `state` first. Handles shooting, entity updates, bullet↔asteroid collision (splits asteroids into two smaller ones via `Asteroid.split()`, awards points from the `POINTS` table), ship↔asteroid collision (triggers `killShip()`), and level completion (`nextLevel()` when `asteroids.length === 0`).
- **`draw()`**: clears canvas, draws particles → asteroids → bullets → ship → HUD, then a game-over overlay if applicable.

### Key gameplay constants

- Asteroid sizes are `1` (small) to `3` (large); `RADII`, `SPEEDS`, `POINTS` arrays are indexed by size and split via `Asteroid.split()` into two asteroids one size smaller (size `1` doesn't split).
- Ship has temporary invincibility on spawn/respawn (`this.invincible`, visualized as blinking), drag-based movement (`DRAG` multiplier on velocity), and a shoot cooldown.
- All game text (HUD, overlays) is in Spanish (e.g. `"GAME OVER"`, `"PUNTAJE"`, `"NIVEL"`, `"ESPACIO PARA REINICIAR"`) — keep new UI text consistent with this.

### Adding new entities/behavior

Follow the existing entity pattern: a class with `constructor`, `update(dt)`, `draw()`, and a `dead` flag; add its array to the module-level state, update it in `update(dt)`, filter dead instances, and draw it in `draw()` in the correct z-order.
