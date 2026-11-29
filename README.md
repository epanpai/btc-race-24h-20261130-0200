# Breakout Rider 24h — BTC Race Bot

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/epanpai/btc-race-24h-20261130-0200/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/epanpai/btc-race-24h-20261130-0200/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A trading bot for the [24-hour BTC race](https://make.fun/bounty/btc-race-24h-20261130-0200) (make.fun). It trades Coinbase Wrapped BTC (cbBTC) against USDC on Solana Orca pool prices, one 1-minute bar at a time, with $1,000 of paper money. Simulation only — no real money is traded.

## Strategy

Ride momentum-confirmed breakouts, long only:

- **Trend:** EMA(8) above EMA(32) over 1-minute closes.
- **Breakout:** the close makes a new 10-bar high while in an uptrend.
- **Momentum confirmation:** the 10-bar return is above +20 bps — a new high by one tick in a flat market does not trigger. The unconfirmed version whipsaws to −$2.97 on the dev window; confirmation alone lifts it to +$11.10.
- **Downtrend veto:** no entry while the 60-bar return is below −50 bps, so the bot does not buy dead-cat bounces in a falling market (+$5.72 more on dev).
- The trigger opens a **$1,000 target position** (100% of the $1,000 start, capped at equity).
- **Trailing stop:** once riding, exit when the close falls 50 bps under the highest close since the trigger. 40 bps nets +$11.20 and 60 bps +$8.09 on dev; 50 bps is the sweet spot at +$17.96.
- **Sizing:** rebalance toward the target in **$100 steps**, at most 1 order per bar. $100 steps keep price impact near ~1.5 bps (the pool is ~$700k deep; a $1,000 fill would pay ~14 bps of impact alone). A $200 step was tested and is worse (+$1.23). Sell steps are sized at $102 of value so the fill stays above the $100 minimum notional after integer truncation; the final remainder is sold whole (emptying is exempt from the minimum).

What did *not* work (tested on the dev window with the exact fill model): the plain breakout without momentum confirmation (−$2.97), EMA-cross (−$13.56 at 8/21), crash-buying 60-bar dips (loses on this window), a fast exit on 5-bar drops (worse), and a re-entry cooldown after exits (kills the re-rides that make slice 3 pay). The 1-minute bars are mostly noise (std 6.84 bps) against ~26 bps round-trip cost at full size, so the money is in riding the few big up-moves and sitting out flat and falling markets.

## Results on the frozen dev window (local grade)

```
node cli/makefun.mjs grade-local --kit . --bot . --driver process
net PnL: +$17.96   trades: 96   max drawdown: 0.76%   rejected orders: 0
net PnL at 2x fees: +$14.10   deterministic (two runs identical)
```

Dev gate needs net PnL > $0; the race needs ≥ 1 trade and max drawdown ≤ 25%.

## Files

- `main.ts` — the bot (Node 22, TypeScript, erasable syntax only). Deterministic: float64 EMA/log math on closes only, no clock, no environment, no randomness.
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's `sdk/makefun-bars.ts` protocol shim.
- `BUILD_LOG.md` — the research log: data analysis, strategy sweeps, and what did not work.

## Grade locally

From the unpacked kit directory:

```
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repo> --driver process
```
