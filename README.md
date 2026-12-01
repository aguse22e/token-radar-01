# token-radar-01

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/aguse22e/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/aguse22e/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it reads a sealed DefiLlama snapshot of 758 protocols, finds the ones with no token that are not wrapped, staked or bridged products of a token that already trades, and ranks them by an implied launch value built only from the snapshot's own figures — TVL, seven-day change, time without a token, chain breadth and category. Every protocol gets a farm plan with a cost and a time, and the dashboard lets the reader re-score the board live in a model sandbox.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

Node 22 or newer, standard library only, no install. The program writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` and `out/dossier.json`. Open `out/dashboard/index.html` in a browser to use the radar.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>

## Model (radar-2)

```
implied = round( tvl_usd ^ 0.7 x 90
  x (1 + clamp(change_7d, -60, 150) / 100)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + 0.04 x min(chains - 1, 5))
  x category )
```

- **Base** grows slower than TVL: doubling TVL does not double what a launch is worth.
- **Growth** is seven-day momentum, clamped so one week's spike cannot run the board.
- **Maturity** is time listed with no token; an unlisted age counts as 365 days.
- **Breadth** is one more chain, one more distribution surface, capped at five extra chains.
- **Category** tiers: 1.25 for Lending, CDP, Collateral Markets and Uncollateralized Lending; 1.15 for Dexs, Derivatives and Basis Trading; 1.10 for RWA, Onchain Capital Allocator, Risk Curators and Yield Aggregator; 1.00 for everything else.

The board covers all 40 watchlist slugs and adds every remaining rankable pre-token protocol below the $50M floor — 178 rows in total. The same exclusion the watchlist uses decides the early radar too, so a bridge, a liquid-staking product or an exchange's own product is never ranked. Farm plans are derived per protocol: the category picks the action, the first chain picks the gas price, TVL picks the capital, age picks the hold.

## Layout

- `main.ts` — the entrypoint: reads the snapshot, writes the board, the dashboard data, the screenshots and the dossier.
- `lib/model.ts` — the model, the board builder, the farm plans and the snapshot parser.
- `vendor/makefun-board.ts` — make.fun's dossier library, vendored from the kit.
- `dashboard/` — the static offline dashboard: `index.html`, `app.css`, `app.js`.
- `screenshots/` — the board, a protocol detail view and a filtered view, rendered from this dashboard.
