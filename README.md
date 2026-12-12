# 雾港归灯 · Fogharbor Lantern Maze

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/li3117516-afk/maze-game/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/li3117516-afk/maze-game/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

An original, fully offline maze game. You are the harbour's lantern
keeper, crossing fog-locked warehouse lanes by oil-lamp light to reach
the lighthouse. The fog hides the maze — only the glow around you is
clear — while the harbour chart at the side fills in cell by cell as
you explore. Gather shell stars, find brass keys to open locked tide
gates, and follow the lighthouse beacon sweeping through the fog.

## How to play

Open `game/index.html` in any desktop browser. No build step, no
server, no network: the whole game (markup, styles, logic, Canvas
art, synthesized WebAudio sound) lives in that one file.

- **Move** — arrow keys / WASD (hold to keep walking), click an
  adjacent cell, click any already-charted cell to auto-walk there,
  swipe to step, or use the on-screen D-pad (touch friendly).
- **Goal** — reach the lighthouse marked 灯塔. Its beacon sweeps
  through the fog and its chart marker is always known, so you always
  know what you are seeking; brass keys glimmer on the chart too.
- **Fog & chart** — cells near your lantern are lit, explored cells
  stay dimly remembered, and the sidebar chart fills in as you walk
  (walls, stars, keys, gates, exit and your position drawn live).
- **Timer & steps** — both run in the HUD from your first step; the
  victory screen grades you S/A/B/C from route efficiency and stars.
- **Keys & tide gates** — later levels lock tide gates across the
  route; each brass key is hidden in the reachable region before its
  gate, so every level is solvable.
- **Hints** — press `H` (three per level) to light the next stretch
  of the true path toward your current objective.
- `P` pause · `R` restart · `M` mute · `Esc` level select.

## Levels

Six seeded, deterministic mazes of growing size and mechanics
(recursive-backtracker generation with a few loops carved for route
choice; the lighthouse stands at the farthest cell from the start):

| # | Level | Size | New element |
|---|-------|------|-------------|
| 1 | 渔火巷 Fisher Lane | 13×9 | learn the lighthouse |
| 2 | 贝壳市集 Shell Market | 15×11 | 3 collectible shell stars |
| 3 | 铜锁码头 Brasslock Pier | 17×11 | key + locked tide gate |
| 4 | 雾钟回廊 Fogbell Walk | 19×13 | denser fog, smaller sight radius |
| 5 | 双潮门 Twin Tidegates | 21×13 | two keys, two gates |
| 6 | 灯塔之巅 Lighthouse Crown | 23×15 | largest maze, thickest fog |

Best clear times are kept in `localStorage`. All levels are
selectable from the cover screen and the sidebar.

## Presentation

Hand-drawn Canvas 2D art throughout: timber warehouse walls with
posts and lit top edges, stone-slab lanes with puddles and scattered
shells, a bobbing lantern keeper in an oilskin coat and sou'wester,
drifting fog banks, a sweeping lighthouse beacon, particle bursts on
pickups, and a moonlit harbour backdrop. Sound is synthesized with
WebAudio (steps, chimes, gate creaks, a quiet harbour pad) and can
be muted. The interface is in Chinese; this README is the English
guide.

## Repository structure

- `game/index.html` — the entire game, self-contained and offline.
- `screenshots/` — four real 1280×720 captures: cover / level
  select, foggy exploration with the filling chart, a late twin-gate
  level, and the victory grading screen.
- `main.ts` — Node 22 hand-in program (standard library only):
  copies `game/` and `screenshots/` to `/output` (or
  `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via the vendored
  make.fun library. Deterministic output.
- `vendor/makefun-game.ts` — the competition kit's library, copied
  unchanged.
- `LICENSE` — MIT.

## Run the hand-in program

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
