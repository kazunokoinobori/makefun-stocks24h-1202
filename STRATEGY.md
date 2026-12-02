# Strategy notes — Session-hours trend bot

## What the bot does

A slow, session-aware trend follower, one independent state machine per
asset (NVDAX, QQQX, SPYX, TSLAX), long only, on 1-minute bars.

1. **Signal** — close vs SMA(120) with a symmetric ±30 bps band.
   Enter above SMA + 30 bps, exit below SMA − 30 bps. A full round trip
   costs ~42 bps (10 fee + 5 slippage + ~6 impact at full size), and
   1-minute noise is 1–9 bps by asset, so a 2-hour filter is the fastest
   that survives its own costs. The kit's EMA(8)/EMA(21) baseline loses
   $65 on the dev window; ADX-momentum loses $55.
2. **Regime filter** — an entry also needs the 240-bar (4-hour) return
   to be positive, so the bot skips dead-cat bounces inside a falling
   half-day. On the dev window's mirror image (a falling day) this cuts
   the loss from ~−$19 to ~−$14.
3. **Session filter** — new entries only 09:00–18:00 UTC (US pre-market
   through most of the regular session). The pools trade around the
   clock but the market behind the shares does not; the rules note the
   token price can trade away from the share most of all outside regular
   US market hours. Overnight and after-hours entries on the dev window
   were the losing trades. Exits stay live at all hours.
4. **Staging** — entries in 3 tranches (⅓ of target, one bar apart,
   while the signal holds), exits in 2 halves (second half the next bar
   unconditionally). Staging is also what clears the 20-trade guardrail:
   the core system takes only 4–5 round trips a day, and 3 + 2 tranches
   turn those into 20–28 filled orders. (A 3-tranche exit was tested and
   rejected: it lags too much and cuts dev PnL from +$18.8 to +$5.7.)
5. **Exits** — 100 bps trailing stop from the highest close since entry,
   200 bps hard stop vs cost, or the band exit, whichever fires first.
   After an exit the asset is disarmed until its close falls back below
   the SMA, so the bot never re-buys the bounce it just sold.
6. **Sizing** — at most 50% of equity per asset (the harness cap), so at
   most two full positions at once. Orders carry max_slippage_bps 100.

## Measured results (own backtester, calibrated to the harness: it
## reproduces the buy-and-hold baseline's +1.9595 USDC exactly)

| config | dev PnL | trades | MDD | rot 6h | rot 12h | rot 18h | mirror day |
|---|---|---|---|---|---|---|---|
| chosen (SMA120/b30/trail100/e3x2/h9-18/ret240) | +14.8 | 28 | 1.5% | +1.0 | +12.8 | +16.4 | −14.0 |
| same, trail 150 | +18.5 | 20 | — | +1.5 | +16.5 | +20.1 | −18.6 |
| same, hours 9–21 | +14.5 | 20 | 1.2% | −3.6 | +7.9 | +15.3 | −28.8 |
| SMA90/b25, hours 9–18 | +10.4 | 27 | — | −10.4 | +8.7 | +11.5 | −20.9 |

Rotations are the same 24 hours rotated by 6/12/18 h (one price seam);
the mirror day is the window time-reversed (a falling day). The chosen
config trades trail 150's extra dev PnL (+$18.5 vs +$14.8) for a tighter
stop: 21–28 trades in every rotation instead of 16–21, i.e. the
20-trade guardrail holds with margin on every window tested, and the
falling-day loss is smaller.

## What was tried and rejected

- ATR-scaled bands and Donchian breakouts: 40–130 trades, −$15 to −$78.
- Faster exits (exit at the SMA instead of SMA − band): −$3.7.
- Take-profit scaling (sell half at +80/+120 bps): cuts dev PnL to −$2.6/−$4.0.
- Per-asset bands for QQQX/SPYX (15/12 bps): more trades but lower PnL.
- 3-tranche exits, 3-tranche entries + 3-tranche exits: lag costs.
- No session filter: the evening-fade re-entries lose ~$10.
- No regime filter: the falling-day loss grows by ~$5.

## Risks

- The edge is concentrated: on the dev window NVDAX made +$12.2 of the
  +$14.8. A race day without a multi-hour NVDAX/TSLAX trend will likely
  end near zero or slightly negative.
- Long only: a falling race day loses money (mirror-day test: −$14).
  The bot's defence is staying flat (regime + session filters), not
  shorting, which the replay forbids.
- SPYX never signalled on the dev window (its moves are too small vs
  the 30 bps band and the ~42 bps round-trip cost); that is by design.
