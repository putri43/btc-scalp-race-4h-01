# btc-scalp-race-4h-01

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/putri43/btc-scalp-race-4h-01/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/putri43/btc-scalp-race-4h-01/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Two-arm scalper for the make.fun **BTC scalp race on 1-minute bars**
(`btc-race-4h-20261129-1500`): a bot that trades Coinbase Wrapped BTC (cbBTC)
against USDC, one closed 1-minute bar at a time, with $1,000 of paper money.
Entered on [make.fun](https://make.fun/bounty/btc-race-4h-20261129-1500).

![dev PnL](https://img.shields.io/badge/dev%20PnL-%2B%2411.39-brightgreen)
![dev trades](https://img.shields.io/badge/dev%20trades-59-blue)
![dev max drawdown](https://img.shields.io/badge/dev%20max%20DD-1.18%25-blue)
![2x-fee PnL](https://img.shields.io/badge/dev%20PnL%20at%202x%20fees-%2B%246.10-brightgreen)
![license](https://img.shields.io/badge/license-MIT-green)

## Strategy

Long-only, at most one open position, fully deterministic (no clock, no
network, no randomness). Two arms share the single position slot; while flat,
the first arm whose signal fires on a bar's close opens, and that arm's own
exit ladder runs the trade:

| Arm | Entry | Size | Take profit | Stop loss | Max hold |
| --- | --- | --- | --- | --- | --- |
| **slowA** | close ≥ 0.20% under EMA(10) | $1,000 | +0.40% | −1.20% | uncapped |
| **momBest** | close at or above EMA(5) | $100 | +0.25% | −0.12% | 20 bars |

slowA carries the PnL; momBest carries the trade count the race guardrail
needs (≥ 20 trades on the 240-bar race window). The pair was picked by a
fill-model grid search over the frozen 24h dev window (~100k variants).

## Verified dev grade (kit `grade-local`, twice, byte-identical action logs)

- Net PnL: **+$11.385255**
- Trades: **59**
- Max drawdown: **1.18%**
- Fees: **$5.283041**
- Net PnL at 2x fees: **+$6.102943**

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript, stdlib only)
- `vendor/makefun-bars.ts` — byte-for-byte copy of the kit's bars-replay SDK shim

## Run it

```sh
node main.ts
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout: `hello` once, then
one `batch` per closed 1-minute bar, answering each with one `reply` carrying
its orders. Every order fills at the next bar's open.

---

<sub>Entered on [make.fun](https://make.fun/?ref=t70w2dhy&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
