# The Cartographer's Vault — Escape Room

[![make.fun bounty](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/feriyansyahlubis/escape-room-game-20261221/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/feriyansyahlubis/escape-room-game-20261221/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)

You are locked in the vault of M. Vane, cartographer of lost coasts — one
room, one great brass door, and **three locks in sequence**. Every code is
hidden in plain sight in the room itself. No hidden levers, no guesswork.

![The vault room](screenshots/01-cover.png)

## The three locks

1. **Lock I · Symbol dial safe** — three rotating dials (MOON / STAR / SUN /
   WAVE). The order is painted on the wall above the bookshelf, in plain sight.
2. **Lock II · Keypad** — dead until you seat the power cell from the safe.
   The four-digit code is numbered on four red books on the shelf.
3. **Lock III · Iron key** — the keypad slides open a steel drawer; the heavy
   iron key inside turns in the vault door. Dawn, and freedom.

## Features

- **One room, one frame** — painting, bookshelf, porthole, desk, dial safe,
  keypad, drawer and the great round vault door, all visible at once, with
  three lock lamps above the door tracking your progress.
- **Inventory bar** always on screen (star note, power cell, iron key),
  objective ribbon, timer, score, and a saved best time.
- **Tiered hints** (H) that escalate from nudge to outright answer, each
  costing score — the puzzle is always fair and can never softlock.
- **Close-up views** for the dial safe, the keypad, and both clues enlarged.
- **Keyboard + mouse**: click glowing hotspots, or Tab/arrows + Enter;
  type digits on the keypad, 1-2-3 turn dials (Shift turns back),
  Esc steps back,
  P pause, M mute, R restart.
- **Juice**: particle bursts, screen shake, hit-stop, tweened door swing,
  floating pickups, animated HUD, and synthesized WebAudio SFX (no files).
- **Offline static files** — open `game/index.html` in desktop Chrome.
  No network, no build, no dependencies. Seeded stars via `?seed=N`.

## Screenshots

| Keypad (Lock II) | Clues in plain sight | Escaped! |
|---|---|---|
| ![Keypad](screenshots/02-keypad.png) | ![Clues](screenshots/03-clue.png) | ![Win](screenshots/04-win.png) |

## Layout

- `game/index.html` — the whole game (vanilla canvas + WebAudio, one file)
- `screenshots/` — four real renders of the game (1280×800)
- `main.ts` — Node 22 entry program; writes `/output/dossier.json`
- `vendor/makefun-game.ts` — make.fun game kit, copied unchanged

## License

MIT — see [LICENSE](LICENSE).
