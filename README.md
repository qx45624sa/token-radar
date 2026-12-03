# Token Radar — build the best token launch radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/qx45624sa/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/qx45624sa/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A program that reads a sealed DefiLlama snapshot and ranks the protocols that record no
token yet by what their launch would be worth, each with a concrete farm plan, rendered as a
static, offline dashboard.

## What it does

`main.ts` (Node 22, standard library only) reads `/input/snapshot.json`, writes the ranked
board to `/output/board.json`, the dashboard's data to `/output/data.js`, copies `dashboard/`
and `screenshots/` to `/output`, and writes `/output/dossier.json` with `buildDossier` from
`vendor/makefun-board.ts`.

## The value model (radar-2)

Every row is scored by one function of the snapshot's own figures. No protocol name is
special-cased, and no row is hand-picked.

```
implied = round( tvl_usd x category multiple
                 x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
                 x (0.6 + min(age_days, 1095) / 1095 x 0.4)
                 x (1 + 0.05 x min(chains - 1, 4)) )
```

- **Category multiple** — the median market-cap / TVL of the live-token protocols in the same
  category (3 peers or more), otherwise the global median across all live-token protocols
  (0.21x here), clamped to [0.05, 1.20]. A category's multiple is what the market already pays
  for a dollar of TVL in that line of business, read out of the snapshot itself: Lending 0.13x,
  Dexs 0.34x, Yield 0.19x, RWA 0.28x, and so on. The dashboard's model panel prints the table.
- **Growth** — the protocol's seven-day TVL change, clamped to [-60%, +120%], half-weighted.
- **Maturity** — age since DefiLlama first listed the protocol, the best record of how long it
  has run with no token; an unlisted age counts as 365 days. Older, still tokenless protocols
  score up to 1.0x; the youngest score 0.6x.
- **Breadth** — +5% per extra chain, up to +20% for five or more chains.

The board covers all 40 watchlist protocols (TVL ≥ $50M, no token on record, not a wrapped,
staked or bridged product) plus the 158 pre-token protocols the watchlist does not name with the
most TVL, ranked by the same rule: 198 rows. Protocols whose token already trades are kept apart in the Live token view, shown
with the market's own market cap — never mixed into the ranking, and their market-cap / TVL
ratios are the comparables the model prices the board with.

Implied value is this entry's own claim, derived from the snapshot. It is not a price, and it
does not predict whether or when a token is issued. Every protocol here *records* no token in
the snapshot; that is the record, not proof it has none.

## Farm plans

Each row carries six steps, each with a cost and a time, derived from the protocol's own
record — its category decides the action (supply, provide liquidity, bridge, stake, mint, …),
its TVL tier decides the capital ($50–$250), its main chain decides the gas estimate, and its
age decides the hold (30–60 days). A fresh wallet first, one qualifying action a week, a claim
only from the protocol's own published link, and a written farm log at the end.

## The dashboard

`dashboard/` is a static page with no network: `index.html`, `app.css`, `app.js`, plus the
`data.js` the program writes beside it. It shows the board (sortable by rank, protocol, TVL,
7-day growth, age and implied value), filters (search, category, chain, watchlist-only), a
detail panel for every protocol (model breakdown, farm plan, snapshot record) and the
live-token view. State lives in the URL hash, so a filtered view or a detail is a link.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input kit/token-radar-01-kit/input/snapshot.json
```

The program runs twice in grading and both runs must write the same bytes: every value comes
from the snapshot and the model, so they do.

## Layout

- `main.ts` — entrypoint
- `lib/model.ts` — the model, the farm plans, the board checks
- `vendor/makefun-board.ts` — make.fun's dossier library, byte for byte from the kit
- `dashboard/` — the static page
- `screenshots/` — board, detail, filtered view
- `board.json` — the ranked board this run wrote (also in `out/`)
- `kit/` — the competition kit, unpacked for reference, not part of the entry
