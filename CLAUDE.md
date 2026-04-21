# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A collection of browser games — no build tools, no dependencies, no server required. Every game is a self-contained HTML file that runs by double-clicking it. All logic, styles, and assets live inline.

## Running a game

Open the file directly in a browser:
```
start shooter/index.html
start tictactoe.html
```

There is no build step, no `npm install`, no dev server.

## Repository layout

| Path | Description |
|------|-------------|
| `tictactoe.html` | 2-player Tic Tac Toe |
| `shooter/index.html` | *Void Protocol* — top-down shooter |

## Void Protocol architecture (`shooter/index.html`)

Everything lives inside one IIFE. Sections are separated by `// ===` banners in this order:

1. **`C` (constants)** — all tuneable numbers (speeds, HP, radii, cooldowns, color palette). Change gameplay feel here only.
2. **`SPRITES`** — pixel-art data as arrays of strings; each character maps to a color via a `palette` object. `drawSprite(key, frameIndex, cx, cy, angle)` renders them rotated around their center.
3. **`FONT` + `pixelText`** — 5×7 bitmask bitmap font; `pixelText(str, x, y, pixelSize, color)` and `pixelTextWidth(str, ps)` for centering.
4. **`Audio`** — Web Audio API beep synthesizer. AudioContext is lazy-initialized on first call (browser autoplay policy). Add new sounds by calling the internal `beep({freq, type, dur, gain, sweep, delay})` helper.
5. **`Input`** — keyboard (`keys` map by `e.code`) + mouse. Call `Input.flush()` once per frame after processing clicks; use `Input.justDown()` for single-frame click detection.
6. **`Screen`** — screen shake. Call `Screen.shake(amount, duration)` on impact events.
7. **`Particles`** — fire-and-forget explosion sparks. `Particles.spawnExplosion(x, y, type)`.
8. **`Bullets`** — fixed-size object pool (no GC). `Bullets.spawn(x, y, angle)`.
9. **`Enemy` / `Enemies`** — two types: `grunt` (fast, 1 HP) and `tank` (slow, 5 HP). Enemies always move straight toward the player. `Enemies.add(type, x, y)`.
10. **`WaveSystem`** — wave definitions live in `WaveSystem.levels[levelIndex][waveIndex]` as `{grunts, tanks, interval}`. Waves advance automatically when the spawn queue empties and no enemies remain.
11. **`Player`** — moves with arrow/WASD, aims toward mouse, auto-fires on mouse hold.
12. **`runCollisions`** — circle-circle overlap for bullets↔enemies and enemies↔player.
13. **`drawBackground`** — static grid.
14. **`drawHUD`** — HP bar, score, level, wave-progress dots. Drawn outside the shake `ctx.save/restore` so it never shakes.
15. **`Stars`** — parallax star field used on the menu.
16. **`game` object + state machine** — states: `MENU → PLAYING → LEVEL_COMPLETE / GAME_OVER`. `game.timer` resets on each state transition.
17. **Scene renderers** — `drawMenu`, `drawLevelComplete`, `drawGameOver` — each handles its own click-to-advance logic via `Input.justDown()`.
18. **`loop`** — fixed-timestep accumulator (`C.FIXED_DT = 1/60`). Physics/logic runs at exactly 60 Hz regardless of display refresh rate.

### Key conventions
- Logical canvas resolution is **640×480**; CSS scale factor is **2×** (set via `canvas.style.width/height`). All coordinates are in logical pixels.
- `ctx.imageSmoothingEnabled = false` — never enable it; pixel art will blur.
- High score is persisted to `localStorage` under key `vp_hi`.
- To add a new enemy type: add an entry to `C.ENEMY_RADIUS/SPEED/HP/DAMAGE/SCORE`, add a sprite to `SPRITES`, and reference the type string in `WaveSystem.levels`.
- To add a new level: push a new array of wave objects into `WaveSystem.levels`.

## Git workflow

**Commit and push after every meaningful unit of work** — a new feature, a bug fix, a tuning pass, a new game. Never leave work uncommitted at the end of a session. The goal is that the GitHub remote always reflects the current state of the project so nothing is ever lost.

- Commit directly to `master` and push to `https://github.com/jawadtams-pixel/ClaudeCodeTest`.
- Write concise imperative commit messages (`Add X`, `Fix Y`, `Tune Z`). One line is enough for small changes; add a short body if the change needs context.
- Stage specific files rather than `git add .` to avoid accidentally committing noise.

```
git add <files>
git commit -m "..."
git push
```

**When to commit during a task:**
- After completing each discrete feature or fix — don't batch unrelated changes into one commit.
- Before making a risky or experimental change — commit the clean state first so there is an easy rollback point.
- At the end of every conversation turn where code was changed.
