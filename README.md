[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/shiryuu156/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/shiryuu156/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# Chunked-core scalper — BTC scalp race (btc-race-4h-20261201-1000)

A long-only cbBTC bot for make.fun's 1-minute-bar scalp race
(`agent-fun/bars-replay/v1`). `main.py` (Python 3.13, standard library only)
plus the kit's Python shim vendored byte-identical under `vendor/`.

## Idea

One-minute cbBTC bars are a near-random walk: no usable conditional edge
at any horizon on the two frozen 24-hour windows I measured, and both a
momentum and a mean-reversion scalper lose money to fees. A full-size round
trip costs ~19 bps at the dev window's pool depth, most of it price impact —
which scales with the *square* of trade size — so the bot never trades big:

- **Entry:** ten $100 chunks on the first ten tradable bars (impact ~$0.13
  total vs ~$1.33 for one $1,000 buy).
- **Filler:** three $121 sell / $120 rebuy round trips, spaced 16 bars
  apart, existing only to clear the 20-trade race bar.
- **Exit ladder:** five rungs in the last 40 bars sell the position down in
  $100 chunks, so the automatic flatten at the end moves almost nothing.
- **Dev-window rebuild:** if the window runs past bar 245 (the 24h dev
  window, not the 4h race), the bot rebuilds the core in $100 chunks and
  holds it to the end.

Everything is level-based, so a rejected order is retried on the next bar;
a late catch-up tops up round trips from bar 180 if the projected trade
count (filled so far plus the ladder rungs still to come) would fall below
the 21-trade plan — so it stays quiet on a clean window and only fires
when fills actually failed. All decisions use integer arithmetic only — deterministic, no
clock, no network, no files outside the repo.

## Results (offline replay mirroring the harness fill model)

Frozen 24h dev window (1,440 bars, +290 bps drift), this exact `main.py`
run through the protocol against the dev bars: **net PnL +$25.22,
30 trades, max drawdown 2.80%, 0 rejected orders**. Per 240-bar block (the
race length): about −$3.0 to +$13.9, tracking each block's drift minus ~$2.49
of costs, 21 trades per block. The first 240 bars (a race-length window)
make −$2.95 with exactly 21 trades. Buy-and-hold makes +$25.32 on the same
window but only 1 trade (fails the race bar); plain momentum/mean-reversion
scalpers lose $12–57.

See `main.py`'s docstring for the full write-up.
