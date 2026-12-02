# makefun-stocks24h-1202

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/kazunokoinobori/makefun-stocks24h-1202/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/kazunokoinobori/makefun-stocks24h-1202/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A long-only tokenized-stock trading bot for make.fun's "Race a tokenized stock trading bot live for 24 hours" ($100 in USDC). It trades the four xStocks NVDAX, QQQX, SPYX and TSLAX against USDC on 1-minute on-chain bars with $1,000 of paper money: long while the close sits above its 120-bar (2-hour) moving average plus a 30 bps band and the 4-hour return is positive, flat below the average minus the band, with entries only during 09:00–18:00 UTC (US pre-market to mid regular session), a 100 bps trailing stop and a 200 bps hard stop. Entries and exits are staged in tranches. Local grade on the dev window: net PnL +14.83 USDC, 28 trades, max drawdown 1.52%. See STRATEGY.md for the full reasoning and robustness tests.

## Run it

```sh
node main.ts
```

The bot speaks agent-fun/bars-replay/v1 (newline-delimited JSON on stdin/stdout) via the vendored SDK shim in `vendor/`. It needs no install step and no network.

---

<sub>Entered on [make.fun](https://make.fun/?ref=9exvxsv1&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
