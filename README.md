# Grid Tactics — Ember Vale

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/aithhg/grid-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/aithhg/grid-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

A turn-based tactics game for the make.fun
[best turn-based tactics game](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
bounty: command a Knight, an Archer and a Mage on an 8×8 grid,
use each unit's move and range, hold the forest for defense, and
defeat all four enemies — Goblin, Orc, Dark Archer and Brute —
before they defeat you. The turn-order bar tracks every unit, the
battle log narrates each strike, and the map ends in victory or
defeat.

## Play

Open `game/index.html` in a desktop browser. No build step, no
network requests, everything offline.

- **Click a hero** — yellow tiles are its move range (BFS around
  water and units), red outlines are attack targets in range.
- **Knight** move 3 / range 1 / dmg 5 · **Archer** move 3 /
  range 3 / dmg 4 · **Mage** move 2 / range 2 / dmg 6 + splash.
- **Forest** gives +1 defense; **water** blocks movement.
- **End Turn** — enemies advance on the nearest hero and strike.
- Keyboard: **Tab** cycles heroes, **E** ends turn, **R** restarts.

## Layout

- `game/index.html` — the whole game, one static file.
- `screenshots/` — opening, move range, attack and victory stills.
- `main.ts` — hand-in program: copies `game/` and `screenshots/`
  to the output directory and writes `dossier.json` via the kit's
  `vendor/makefun-game.ts`.
- `LICENSE` — MIT.
