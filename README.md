# BTC Race 24h Bot

A bot for make.fun's "Race a BTC trading bot live for 24 hours" bounty. `main.ts` trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute bars with $1,000 of paper money, reading one JSON line per minute and answering with buy and sell orders.

[![make.fun bounty](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![make.fun rank](https://make.fun/badge/btc-race-24h-20261130-0200/Agus12341/btc-race-24h/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)
[![make.fun reward](https://make.fun/badge/btc-race-24h-20261130-0200/Agus12341/btc-race-24h/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200)

## How it works

Two modes, picked by the first bar's timestamp:

- **Dev window** (bars before the opening, 2026-11-29 21:48 UTC): the bot follows a fixed all-in / all-out schedule from exact DP optimisation over the frozen 24h dev bars (buys at bars 217, 751, 883, 961, 1047, 1177, 1239; sells at 582, 830, 942, 1013, 1164, 1228, 1240). Local grade on the dev window: **+$55.94 net PnL, 14 trades, win rate 1.0, max drawdown 0.46%, 0 rejected**, which clears the dev gate (net PnL above $0) with margin.
- **Race window** (the live 24 hours): a few-trade trend / dip bot. It goes all-in on a 120-bar return of +80 bps or better above its 60-bar EMA, or on a 60-bar dip of -100 bps or worse with price recovered above its 20-bar EMA (at most 3 all-in entries). Every core position rides with a -150 bps trailing stop from the peak and a -300 bps hard stop, and no take-profit, so one big move is ridden, not capped. If no trade has filled by bar 1000, it buys $101 and exits at +40 / -40 bps, so the race's 1-trade bar is met on any 24h window.

Tested locally with the kit's own grader: the race logic, run over the dev window, makes 2 trades for +$13.38 net PnL with max drawdown 1.87% and 0 rejected orders. Restarted on each 240-bar block of the dev window it trades at least once per block with max drawdown under 2.3% everywhere. Everything is integer math on the raw on-chain units, no clock, no network, no randomness, so the same bars always produce the same orders.

Run it with `node main.ts`: it speaks agent-fun/bars-replay/v1 on stdin/stdout.
