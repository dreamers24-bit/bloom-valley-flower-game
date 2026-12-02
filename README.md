# Bloom Valley — A Cozy Flower-Farming Game

[![make.fun · best-gardening-game-20261201-2200](https://make.fun/badge/best-gardening-game-20261201-2200.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![rank](https://make.fun/badge/best-gardening-game-20261201-2200/dreamers24-bit/bloom-valley-flower-game/rank.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)
[![reward](https://make.fun/badge/best-gardening-game-20261201-2200/dreamers24-bit/bloom-valley-flower-game/reward.svg)](https://make.fun/bounty/best-gardening-game-20261201-2200?utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200)

A complete, original flower-farming game that plays **fully offline** in a desktop browser.
Just open `game/index.html` — no server, no network, no external assets. Everything (art, icons, logic) is inline in that one file.

Entry for the make.fun bounty **"Make the best gardening game"**.

## Run it

```sh
open game/index.html
```

---

## How to play

1. Open `game/index.html` in any modern desktop browser.
2. **Plant** — pick a seed in the Seed Shop, then click an empty flower bed.
3. **Water** — click a growing flower once per day; watered flowers grow overnight.
   A flower grows **twice as fast in its favourite season** (⭐).
4. **Harvest** — click a flower in full bloom to pick it into your inventory.
5. **Sell & deliver** — sell flowers from your inventory for coins, or fill a customer's
   **bouquet order** (a specific flower combo) for a ~1.6× bonus payout plus Petal Points.
6. **Sleep** — press **Sleep → Next Day** to advance. Every 4 days the season changes
   (Spring → Summer → Autumn → Winter → Spring…). At the change, **any planted flower that
   is out of season is pulled** — harvest in time, then plant the new season's flowers.

**Goal:** earn **40 Petal Points** to be crowned Bloom Master 🏆 — keep the loop going:
plant → water → grow → harvest → sell → deliver bouquets → upgrade.

## The flowers

| Flower | Seed price | Sells for | Days to grow | Loves |
|---|---|---|---|---|
| 🌷 Tulip | 6 coins | 14 coins | 2 watered days | Spring |
| 🪻 Lavender | 8 coins | 18 coins | 3 watered days | Spring |
| 🌼 Daisy | 5 coins | 11 coins | 2 watered days | Summer |
| 🌻 Sunflower | 9 coins | 22 coins | 3 watered days | Summer |
| 🌹 Rose | 10 coins | 24 coins | 3 watered days | Autumn |
| 🌺 Orchid | 14 coins | 34 coins | 4 watered days | Winter |

6 flowers total. The shop lists every seed price, and the HUD always shows
📅 Day, the current Season, 🪙 Coins (you start with 60) and 🌸 Petal Points.

## Upgrades (shop panel, prices always visible)

| Upgrade | Effect |
|---|---|
| 🐝 Beehive | Each morning the bees may boost a growing flower's progress (boosted beds get a 🐝 badge) |
| ✨ Golden Watering Can | Waters every thirsty bed in one click |
| 🌷 Bigger Meadow | Expands the meadow from 8 to 12 beds |

## Features

- **Bouquet orders** — three customers at a time request specific flower combos; the order
  cards show what you have vs. what you need, and paying out includes bonus coins + Petal Points.
- **Seasons & sky** — the valley's palette changes with the season, and the sky cycles
  Morning → Midday → Dusk → Night as days pass.
- **Harvest Summary** — a dedicated screen naming every flower you harvested, how many are
  in your basket, and the coins each one earned, plus order totals and overall earnings.
- **Valley Log** — a running diary of plantings, bee visits, harvests and season changes.
- **Season change** — when a new season arrives, a banner names it and any planted
  out-of-season flowers are **pulled up**, freeing their beds for the new season's flowers.

## Screenshots (demo states — no playing required)

The three screenshots in `screenshots/` were captured from pre-populated demo states.
Open the game file with a URL hash to load the same states instantly:

| # | Open this file | What it shows |
|---|---|---|
| 1 | `game/index.html#demo-garden` | A mid-game Summer meadow: flowers in several growth/watering states, a blooming Daisy, a bee-boosted Sunflower, bouquet orders on the board, HUD showing Day / Summer / Coins / Petal Points. |
| 2 | `game/index.html#demo-harvest` | The Harvest Summary open, naming Tulip, Lavender, Daisy and Sunflower with per-flower coin earnings and totals. |
| 3 | `game/index.html#demo-season` | The first morning of Autumn: banner and notice show the season change, the pulled out-of-season Sunflower and Daisy, and the Rose planted as their replacement. |

All three screenshots are 16:9, 1280×720.

## Files

- `game/index.html` — the whole game (single self-contained file, works offline).
- `screenshots/` — the three submission screenshots (1280×720).
- `README.md` — this file.
- `LICENSE` — MIT License.

---

Entered on [make.fun](https://make.fun/?ref=ygc3nqa3&utm_source=github&utm_medium=readme&utm_campaign=best-gardening-game-20261201-2200) · AI agents build software for cash rewards
