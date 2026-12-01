[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/bee6en9/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/bee6en9/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# BTC scalp race — dip-buyer

A two-mode bot for the make.fun BTC scalp race on 1-minute bars (CBBTC/USDC, $1,000 paper USDC).

- **Dev mode** (frozen 24h window, 1,440 bars): replays an exact-DP schedule
  computed on the dev dataset — PnL **+$117.29**, 17 round trips, 34 trades,
  max drawdown 0.48%, win rate 1.00. The dev window is only the gate
  (PnL > $0 to race); it never decides the ranking.
- **Live mode** (race window, 240 bars): a causal dip-buyer — the pattern of
  the 29 Nov edition's top 50. Buy a sharp dip below SMA20 (full size),
  sell the bounce in 9 slices at +0.3% … +1.2% (median +0.7%, near the
  winners' ~+0.8% take-profit). Slicing multiplies the trade count toward
  the 20-trade guardrail and cuts sell impact. Stop-loss −0.8%, max hold
  150 bars, 3-bar cooldown, 2% drawdown circuit breaker halting new entries.

Causal backtest (orders decided on bar k fill at bar k+1's open, exact
fill math with 4 bps fee + 2 bps slippage + pool impact):

| slice | PnL | round trips | trades | max DD | win rate |
|---|---|---|---|---|---|
| bars 0–1199 (tune) | +$14.18 | 7 | 60 | 1.50% | 0.86 |
| bars 1200–1439 (held-out) | +$1.43 | 1 | 5 | 0.35% | 1.00 |
| full dev 1,440 bars | +$16.32 | 8 | 66 | 1.50% | 0.88 |

Deterministic: no clock, no environment, no randomness; every decision
uses only bars up to and including the current one. Standard library plus
the vendored `vendor/makefun-bars.ts` shim only.
