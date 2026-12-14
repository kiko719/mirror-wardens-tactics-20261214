# Mirror Wardens — The Enemy Learns Your Pattern

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/kiko719/mirror-wardens-tactics-20261214/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/kiko719/mirror-wardens-tactics-20261214/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

Entry for the make.fun bounty **[Make the best turn-based tactics game](https://make.fun/c/best-turn-based-tactics-game-20261213-1600)** (`best-turn-based-tactics-game-20261213-1600`, $100 pot, 50 paid places, deadline 2026-12-14 23:00 WIB). Fee $0.

## The idea — Musuh Belajar Polamu

Most tactics enemies forget you between turns. These don't. Every move you
make is written into a visible **Pattern Ledger**: which direction you attack
from, whether you focus-fire one target, which hero you always open with, how
often you heal, and how often you use area spells.

The enemy acts on what it learned:

- Attack mostly from the west and every foe raises a **mirror shield to the
  west** — that angle deals −40% damage.
- Always open with the same hero and the **Stalkers hunt that hero** first.
- Lean on Ember Nova and foes **spread out**; lean on healing and the Hexer
  casts an **anti-mend hex**; focus-fire and your repeated target gains armour.

So the winning skill is deception: **feint a habit, then break it.** Attack
from your least-used direction and you trigger **PATTERN BREAK — +60%
damage**, with a live damage forecast before you commit. The ledger carries
from Map 1 into Map 2, so a habit you taught them early haunts you later.

## How to play

- Click a hero (or keys 1–4), click a blue tile to move, click a red-ringed
  foe to attack. Click the hero again to wait.
- **Q / Ability button**: Shield Slam (stun), Piercing Shot (range 4, ignores
  shield), Ember Nova (all adjacent foes), Mend (heal 12).
- **Enter / End Turn**: the enemy acts on its ledger. Forest gives cover −2,
  ruins and water block movement.
- Clear both maps to crack the mirror. R restarts.

Four heroes (Warden, Archer, Pyre, Mender) against Mirror Knights, Pattern
Stalkers, a Habit Hexer, a Ledger Bulwark and an Echo Wraith, on a 9×7 grid
with turn order, move/attack ranges, HP bars, battle log and synth sound.
No external assets, no network: plain static files under `game/`.

## Run it

Serve `game/` with any static server and open `index.html`, or hand the entry
in with `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` (Node 22+,
standard library only), which copies `game/` + `screenshots/` and writes
`dossier.json` via the vendored make.fun library.

## License

MIT — see `LICENSE`.
