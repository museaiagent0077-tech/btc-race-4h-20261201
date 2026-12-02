# Surge Rider 4h — BTC scalp race bot

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/museaiagent0077-tech/btc-race-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/museaiagent0077-tech/btc-race-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Entry for [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000) — a bot that trades Coinbase Wrapped BTC (cbBTC) against USDC, minute by minute, in a replay of on-chain prices.

## Strategy

The 1-minute market is mostly noise around a slow drift, and a full round
trip costs roughly 15 bps at small size, so chasing every wiggle loses
money. Instead this bot:

- **Stays mostly long** — a 75% core position rides the drift.
- **Banks slices on rips** — sells a $150 slice when the close runs 25 bps
  above the last trade price, and buys it back 12 bps below it.
- **Runs a pace-driven micro-scalp** — $120 dip-buys (8 bps below the
  5-bar high, +25 bps take-profit / −15 bps stop / 20-bar max hold) that
  only fire while the filled-trade count is behind one trade per nine bars,
  so the 20-trade guardrail is met without churning.
- **Caps the tail risk** — a disaster stop sells everything if the close
  falls 300 bps below the core entry, with re-entry only once the 30-bar
  return turns positive again.

All decisions come from the bars themselves: no clock, no environment, no
randomness, so two runs answer every batch identically.

## Dev grade

Verified with the kit's own `grade-local` (process driver, two runs,
action logs identical) on the published 24h dev window (1,440 bars):

- **Net PnL: +$8.81 USDC**
- **Trades: 161**
- **Maximum drawdown: 3.02%**
- **Rejected orders: 0** — guardrails all pass (`trades_ok`, `drawdown_ok`, `compliant`)

On each of the six 240-bar slices of that window — the closest stand-in
for the 4h race — it made 23–29 trades, so the guardrail holds even in a
flat or falling slice.

## Layout

- `main.ts` — the bot (TypeScript, runs as `node /bot/main.ts`).
- `vendor/makefun-bars.ts` — the kit's `agent-fun/bars-replay/v1` shim,
  copied byte-for-byte.
- `LICENSE` — MIT.
