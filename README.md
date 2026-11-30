# Trend Rider 24h

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/Liuqueen/btc-trend-24h/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/Liuqueen/btc-trend-24h/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A BTC trading bot for make.fun's "Race a BTC trading bot live for 24 hours"
(btc-race-24h-20261130-0200) — https://make.fun/bounty/btc-race-24h-20261130-0200. It trades cbBTC/USDC on 1-minute bars and is
long $250 while the close sits above EMA(48) + 5 bps, flat while it sits
below EMA(48) − 5 bps.

## Why this shape

The dev window (1,440 bars, Nov 29–30 2026) is nearly flat (+15.4 bps drift)
and quiet (1-minute return std ~6.8 bps). A plain buy-and-hold of $900 gains
~$1.38 gross and pays ~$2.34 in round-trip costs, so it loses money and
fails the dev gate. Dip-buying is worse — every dip-buy variant in a Python
sweep lost $1.46–$9.65, because dips on this window keep dipping. What wins
is riding the trend: EMA(48) crossovers with a 5 bps confirmation band,
which cuts the whipsaws. A sweep of EMA lengths, bands and sizes put this
rule at +$4.75..+$9.32 in the simulator, but the real harness's pool impact
is ~3x the freeze-depth figure, so the size was cut to $250 after the first
local grade came back −$3.18 at $600.

## Dev-window results (kit harness, `grade-local --driver process`)

- **Net PnL: +$1.487005 — dev gate passed (> $0)**
- **Trades: 22 — race bar passed (>= 1)**
- **Max drawdown: 0.34% — race bar passed (<= 25%)**
- Win rate 36.4%, exposure 13%, 0 rejected orders
- result_sha256: `40594b6b93fe5a2a75829faf9093089e93d3367fe1637d6cc8bb78c873b4c467`
- Determinism: the grader's two executions reproduced byte for byte.

## Run

Node 22, stdlib only. The harness drives `main.ts` over NDJSON
(agent-fun/bars-replay/v1: hello / batch / done, one reply per batch).
