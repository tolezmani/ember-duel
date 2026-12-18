# Ember Duel

A card duel of fire & wits — outplay the Ember Witch, or burn trying.

Entry for the make.fun bounty "Make the best card game"
(https://make.fun/bounty/best-card-game-20261218-0000).

## Play

Open `game/index.html` in a desktop browser. It is a single static file with
no network requests and plays fully offline.

Each round you gain energy and draw cards. Click a card to play it — attack
to deal damage, guard to gain block, poison ticks every round, heal to stay
alive. Press **End Turn** and the Ember Witch plays her hand. Both duelists
start at 40 HP with a 25-card deck; first to 0 HP loses.

## Layout

- `main.ts` — Node 22 entry program; copies `game/` and `screenshots/` to
  the output directory and writes `dossier.json`.
- `game/index.html` — the complete game (HTML/CSS/JS inline).
- `screenshots/` — real renders of the game: title/table, midgame, victory,
  defeat.
- `vendor/makefun-game.ts` — copied unchanged from the make.fun starter kit.
- `LICENSE` — MIT.

## Run the entry program

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) [![rank](https://make.fun/badge/best-card-game-20261218-0000/tolezmani/ember-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) [![reward](https://make.fun/badge/best-card-game-20261218-0000/tolezmani/ember-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
