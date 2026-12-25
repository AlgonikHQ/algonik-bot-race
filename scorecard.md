# Scorecard, 2026-12-25

Forward demo trades opened on or after 2026-11-30 only. R is profit or loss divided by the risk taken on the trade.

Bot C: clock restarted on 2026-12-14 with version C-v2. Only trades from that day count.

## Week of 2026-12-21

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 0 | - | +0.0 | - | 0.0 |
| Bot B (demo-exec) | intraday index | 24 | 38% | -4.5 | 0.52 | 5.9 |
| Bot C (challenger) | cross-market signal | 2 | 50% | +0.0 | 1.42 | 0.0 |

## Since the start

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 0 | - | +0.0 | - | 0.0 |
| Bot B (demo-exec) | intraday index | 136 | 56% | +33.5 | 1.84 | 5.9 |
| Bot C (challenger) | cross-market signal | 10 | 30% | -4.0 | 0.13 | 4.1 |

Bot A corrected on 2026-12-19: Friday evening closes were missing from the trade log. Figures before the correction: since the start 41 trades, win rate 44%, net +20.8R, profit factor 1.92, max drawdown 7.3R, average +0.508R; week of 2026-12-14 17 trades, win rate 59%, net +13.9R, profit factor 2.97, max drawdown 2.9R.

## Promotion rule progress

**Progress only, decision on 1 Jun 2027.** No bot can be promoted before then. Letters are the conditions in the README.

**Bot A (oanda-bot): 0 of 9 passed**

- (a) fail 0/100 trades 0/26 wks
- (b) fail avg +0.000 SE n/a t (progress only) n/a
- (c) fail 0/3 thirds positive
- (d) fail fills 0/20 matched
- (e) n/a no trades (not passed)
- (f) n/a no trades (not passed)
- (g) n/a no trades (not passed), 1 restart(s)
- (j) n/a no trades (not passed)
- (k) fail, figures shown from week 8 of the clock (now week 1)

**Bot B (demo-exec): 6 of 9 passed**

- (a) fail 136/100 trades 3/26 wks
- (b) fail avg +0.246 SE 0.160 t (progress only) +1.5
- (c) PASS 2/3 thirds positive [single-regime: high volatility, warning only]
- (d) fail fills gap +0.004R, 5.1% off >0.25R, 136/20
- (e) PASS DD 5.9R of 15R
- (f) PASS PF 1.84 of 1.2
- (g) PASS worst day -4.5% of -5%, DD 5.9% of 10%
- (j) PASS net +33.45R, without best day (18 Dec) +22.60R
- (k) PASS, figures shown from week 8 of the clock (now week 4)

**Bot C (challenger): 2 of 9 passed**

- (a) fail 10/100 trades 1/26 wks
- (b) fail avg -0.405 SE 0.202 t (progress only) -2.0
- (c) fail 1/3 thirds positive [single-regime: high volatility, warning only]
- (d) fail fills gap -0.006R, 0.0% off >0.25R, 10/20
- (e) PASS DD 4.1R of 15R
- (f) fail PF 0.13 of 1.2
- (g) PASS worst day -0.9% of -5%, DD 2.0% of 10%
- (j) fail net -4.05R, without best day (16 Dec) -4.54R
- (k) fail, figures shown from week 8 of the clock (now week 2)

**(i) multiple-bot hurdle, progress:** n/a (needs 8+ weeks).

- Bot A (oanda-bot): 1 weeks so far
- Bot B (demo-exec): 4 weeks so far
- Bot C (challenger): 2 weeks so far

Would pass (a) to (g), (j) and (k) today: none. Nothing is decided before 1 Jun 2027.

## Extra statistics: reporting only, not part of the promotion rule

Ranges come from resampling whole days or whole weeks of trades 10,000 times. With few days or weeks they are crude.
The last column takes a fixed 0.05R cost off every trade to show how results look with worse fills.

| Bot | Version | Trades | Days with trades | R per day | Avg R | SE (days) | 95% range (days) | SE (weeks) | 95% range (weeks) | Avg R after cost |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | A-v1 | 0 | 0 | - | - | - | - | - | - | - |
| Bot B (demo-exec) | B-v1 | 136 | 18 | +1.86 | +0.246 | 0.14 | -0.02 to +0.53 | 0.16 | -0.05 to +0.54 | +0.196 |
| Bot C (challenger) | C-v2 | 10 | 5 | -0.81 | -0.405 | 0.20 | -0.80 to -0.01 | 0.20 | -0.51 to +0.02 | -0.455 |

Trades and average R by volatility before the trade. The three thirds were fixed in advance from 2015-19 data, or for currency pairs from 2023 to October 2025 prices (used for volatility only). Reporting only.

| Bot | Low | Middle | High | Not measured |
|---|---|---|---|---|
| Bot A (oanda-bot) | 0 | 0 | 0 | 0 |
| Bot B (demo-exec) | 0 | 5 at +0.31 | 131 at +0.24 | 0 |
| Bot C (challenger) | 0 | 0 | 10 at -0.40 | 0 |

## Cost scenarios: reporting only, not part of the promotion rule

What the results would look like with extra costs. None: as recorded. Flat: 0.05R off every trade. Range-scaled: cost in proportion to the range of the entry bar, set so it averages 0.05R a trade. Stress: the same total cost, all of it on stop exits in the high volatility third. The (b), (f) and (g) columns say whether those conditions would pass. Where (g) passes in one scenario and fails in another, the last column gives the first day it would have been breached and which limit. A restart of a bot's clock inside a scenario is not re-run.

| Bot | Scenario | Trades | Net R | Profit factor | Worst day % | Max drawdown % | (b) | (f) | (g) | First (g) breach |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | - | 0 | - | - | - | - | - | - | - | - |
| Bot B (demo-exec) | None | 136 | +33.45 | 1.84 | -4.47 | 5.92 | fail | pass | pass | - |
| Bot B (demo-exec) | Flat | 136 | +26.65 | 1.62 | -4.97 | 6.72 | fail | pass | pass | - |
| Bot B (demo-exec) | Range-scaled | 136 | +26.65 | 1.62 | -4.89 | 6.55 | fail | pass | pass | - |
| Bot B (demo-exec) | Stress | 136 | +26.65 | 1.57 | -5.73 | 6.93 | fail | pass | fail | first breach 2026-12-01, daily loss |
| Bot C (challenger) | None | 10 | -4.05 | 0.13 | -0.88 | 2.01 | fail | fail | pass | - |
| Bot C (challenger) | Flat | 10 | -4.55 | 0.09 | -0.93 | 2.24 | fail | fail | pass | - |
| Bot C (challenger) | Range-scaled | 10 | -4.55 | 0.10 | -0.93 | 2.24 | fail | fail | pass | - |
| Bot C (challenger) | Stress | 10 | -4.55 | 0.12 | -1.06 | 2.26 | fail | fail | pass | - |

## Concentration and regime: reporting only, not part of the promotion rule

Net R in full, without the single best market, and without the single best day. Outside main regime: trades and average R outside the volatility third that contributed the most.

| Bot | Net R | Without best market | Without best day | Trades outside main regime | Avg R outside main regime |
|---|---|---|---|---|---|
| Bot A (oanda-bot) | - | - | - | 0 | - |
| Bot B (demo-exec) | +33.45 | +25.85 | +22.60 | 5 | +0.314 |
| Bot C (challenger) | -4.05 | -2.13 | -4.54 | 0 | n/a |
