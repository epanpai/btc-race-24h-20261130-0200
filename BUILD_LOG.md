# BUILD_LOG — btc-race-24h-20261130-0200 ("Race a BTC trading bot live for 24 hours")

Entry: trading bot cbBTC/USDC, 1-minute bars, paper $1,000. Pot $100 USDC, escrow funded.
Opens 2026-11-29T21:48:00Z (30 Nov 04:48 WIB), deadline 2026-11-30T21:48:00Z (1 Des 04:48 WIB).
Race: 24h from 22:03 UTC 30 Nov. Dev gate: net PnL > $0 on frozen 24h dev window (1440 bars).
Guardrails race: >= 1 trade, max drawdown <= 25%.

## 2026-11-30 04:52 WIB — start
- Detail JSON fetched via mfget.sh (200, 99,970 bytes). Free entry, escrow funded
  (held 100000000/100000000 base units), pot $100, submissionCount 0.
- Kit JSON fetched via mfget.sh (200, 5,393 bytes). Tarball downloaded via mfget.sh
  (18,235,727 bytes) -> btc-race-24h-20261130-0200-kit/ (kit.json bundle_sha256
  b637d819bd0a75c31edb854e1f8e413a7749849d8bff81e38912d25551b8e9ca).
- RULES.txt read IN FULL (424 lines). Same protocol/fees as btc-race-4h-20261129-1500;
  differences: 24h race window, guardrails only >=1 trade + maxDD <=25%.
- Docker NOT available on this VM -> grade-local uses --driver process.

## Dev window analysis (research/sim24.py, exact fill model from harness, validated
## against grade-local buy-and-hold on this window: sim -$1.42 stepped vs grader
## -$2.77 all-in — difference is step sizing, fill math itself matches)
- 1440 bars, BTC $59,200.13 -> $59,291.05 (+15.4 bps), std 1m return 6.84 bps,
  354 flat bars, depth ~$507k-$1.04M (mean $702k). Buy-and-hold maxDD -2.58%.
- Slices (4h): 0: -3.6 bps (flat), 1: +47.5, 2: -167.6 (range 195), 3: +156.1 (range 278),
  4: +71.1, 5: -96.6 (range 264). Money is in catching the big up-moves, sitting out
  flat/down markets.

## Strategy research (research/sweep*.py)
- #208 strategy as-is LOSES here (-$2.97): whipsaw in flat slice 0 and falling slice 5.
- Breakthrough: momentum confirmation (10-bar return > +20 bps) on the breakout:
  +$11.10, 112 trades, maxDD 1.1% — slice 0 drops to 0 trades.
- Downtrend veto (no entry while 60-bar return < -50 bps): +$16.82, 94 trades, maxDD 0.7%.
  Veto threshold is flat (-30..-70 all identical) — not knife-edge.
- Target $1000 (vs $900): +$17.96, 100 trades, maxDD 0.8%, fees $3.85, 2x-fee PnL +$14.11.
- Rejected: fast exit on 5-bar drop (worse), re-entry cooldown (kills slice-3 re-rides),
  trail 40 (+$11.20) / 60 (+$8.09) — 50 bps is the sweet spot, $200 steps (+$1.23,
  impact dominates), crash-buy (loses on this window), EMA-cross exit (much worse).
- FINAL: EMA(8)>EMA(32) + close > 10-bar high + ret10 > +20 bps + ret60 > -50 bps;
  target $1000, trailing stop 50 bps, $100 steps, max 1 order/bar, sell steps $102.

## 2026-11-30 05:02 WIB — grade-local v1 (process driver, bot = main.ts + vendor shim)
- net PnL +$17.955081, 96 trades, max drawdown 0.76%, fees $3.85, 2x-fee PnL +$14.10,
  0 rejected, L1 regrade reproduced byte for byte. Guardrails met.
- Python sim predicted +$17.96 / 100 trades — 4-trade gap is the intra-bar pool
  movement the Python model does not capture (same direction as #208's gap).
- DEV GATE LOLOS dengan margin besar (butuh > $0; hasil +$17.96). DIPILIH v1, no tuning
  further: parameters sit in flat regions (thr 15-25, trail 40-60, veto -30..-70 all
  positive), so no overfit chasing.
