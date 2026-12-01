[![BTC scalp race](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![Rank](https://make.fun/badge/btc-race-4h-20261201-1000/nonicon/DriftRunner/rank.svg)](https://make.fun/c/btc-race-4h-20261201-1000)
[![Reward](https://make.fun/badge/btc-race-4h-20261201-1000/nonicon/DriftRunner/reward.svg)](https://make.fun/c/btc-race-4h-20261201-1000)

# DriftRunner

A BTC scalping bot for the [BTC scalp race on 1-minute bars](https://make.fun/c/btc-race-4h-20261201-1000): it races a trading bot live for 4 hours on Coinbase Wrapped BTC (cbBTC) against USDC, starting with 1,000 USDC of paper money.

## Strategy

**Ride the drift, pay as little as possible to trade.** One-minute bars are
mostly noise: on the competition's 24-hour dev window the 1-minute returns
have a standard deviation of about 7.5 bps and almost no exploitable signal
at that horizon, while the drift over a few hours is large (the dev window
rose about 290 bps in 24 hours). Fast trend filters whipsaw on this data —
the kit's EMA-cross baseline loses about 74 USDC on the dev window — and
every frequent-trading trend or mean-reversion variant tested here lost money
too. Holding the drift is what pays; trading is what costs.

1. **Drift core.** On the first scored batch the bot spends all of its cash
   on CBBTC and holds it for the whole window.
2. **Trade-pacing cycler.** The race ranks only entries with at least 20
   trades, so the bot also cycles one small 120 USDC tranche on a schedule
   paced to reach 26 trades per 240 bars (a margin of 6 over the guardrail).
   The tranche is sold when the bot is behind its trade pace and bought back
   as soon as the close is back at or below the sell price, or 12 bars after
   the sell at the latest. A small tranche keeps each cycle near 15 bps of
   its own notional (about 0.18 USDC per cycle). The core position is never
   touched by the cycler.
3. **No exits, no stops.** Trailing stops and EMA exits were tested and
   rejected: they trigger on ordinary 4-hour noise, pay full-size
   round-trip costs on every flip, and strand the bot in cash for the rest
   of the window.

## Local verification

Graded on the kit's dev window with the kit's own command:

```
node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

- Net PnL: **+9.38 USDC** (dev gate: above 0)
- Trades: **155** on the 24-hour dev window; **24-25 trades on every fresh
  4-hour block** of it (guardrail: at least 20)
- Maximum drawdown: **3.7%** on the dev window, at most **2.7%** on
  any 4-hour block (guardrail: at most 25%)

## Layout

- `main.ts` — the bot (TypeScript, runs as `node /bot/main.ts`)
- `vendor/makefun-bars.ts` — a byte-identical copy of the kit's
  `sdk/makefun-bars.ts` protocol shim
- `LICENSE` — MIT

The bot uses only the standard library plus the vendored shim, reads no
clock, environment, or files, and uses no randomness, so the two graded
executions produce identical orders.
