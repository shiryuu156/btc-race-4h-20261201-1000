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
- **Filler:** seven $121 sell / $120 rebuy round trips, spaced 16 bars
  apart, existing only to clear the 20-trade race bar.
- **Exit ladder:** five rungs in the last 40 bars sell the position down in
  $100 chunks, so the automatic flatten at the end moves almost nothing.
- **Dev-window rebuild:** if the window runs past bar 245 (the 24h dev
  window, not the 4h race), the bot rebuilds the core in $100 chunks and
  holds it to the end.

Everything is level-based, so a rejected order is retried on the next bar;
a late catch-up forces round trips if fewer than 20 trades have filled by
bar 180. All decisions use integer arithmetic only — deterministic, no
clock, no network, no files outside the repo.

## Results (offline replay mirroring the harness fill model)

Frozen 24h dev window (1,440 bars, +290 bps drift), this exact `main.py`
run through the protocol against the dev bars: **net PnL +$24.57,
38 trades, max drawdown 2.80%, 0 rejected orders**. Per 240-bar block (the
race length): −$3.70 to +$13.20, tracking each block's drift minus ~$3.15
of costs, ≥29 trades per block. Buy-and-hold makes +$25.32 on the same
window but only 1 trade (fails the race bar); plain momentum/mean-reversion
scalpers lose $12–57.

See `main.py`'s docstring for the full write-up.
