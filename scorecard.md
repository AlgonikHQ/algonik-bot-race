# Scorecard, 2026-12-11

Forward demo trades opened on or after 2026-11-30 only. R is profit or loss divided by the risk taken on the trade.

Bot C: version C-v2 installed on 2026-12-11, first session without orders; its clock restarts on the day it goes live.

## Week of 2026-12-07

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 14 | 36% | -0.5 | 0.94 | 2.1 |
| Bot B (demo-exec) | intraday index | 35 | 51% | +10.0 | 1.76 | 3.4 |
| Bot C (challenger) | cross-market signal | 0 | - | +0.0 | - | 0.0 |

## Since the start

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 24 | 33% | +6.9 | 1.44 | 7.3 |
| Bot B (demo-exec) | intraday index | 73 | 52% | +11.2 | 1.48 | 5.1 |
| Bot C (challenger) | cross-market signal | 0 | - | +0.0 | - | 0.0 |

## Promotion rule progress

**Progress only, decision on 1 Jun 2027.** No bot can be promoted before then. Letters are the conditions in the README.

**Bot A (oanda-bot): 4 of 9 passed**

- (a) fail 24/100 trades 1/26 wks
- (b) fail avg +0.289 SE 0.276 t +1.0
- (c) PASS 2/3 thirds positive
- (d) fail fills gap -0.045R, 4.3% off >0.25R, 23/20
- (e) PASS DD 7.3R of 15R
- (f) PASS PF 1.44 of 1.2
- (g) PASS worst day -3.8% of -5%, DD 7.6% of 10%
- (j) fail net +6.93R, without best day (01 Dec) -5.36R
- (k) fail, figures shown from week 8 of the clock (now week 2)

**Bot B (demo-exec): 6 of 9 passed**

- (a) fail 73/100 trades 1/26 wks
- (b) fail avg +0.153 SE 0.089 t +1.7
- (c) PASS 2/3 thirds positive [single-regime: high volatility, warning only]
- (d) fail fills gap +0.039R, 7.5% off >0.25R, 67/20
- (e) PASS DD 5.1R of 15R
- (f) PASS PF 1.48 of 1.2
- (g) PASS worst day -4.5% of -5%, DD 5.2% of 10%
- (j) PASS net +11.16R, without best day (10 Dec) +2.16R
- (k) PASS, figures shown from week 8 of the clock (now week 2)

**Bot C (challenger): 0 of 9 passed**

- (a) fail 0/100 trades 0/26 wks
- (b) fail avg +0.000 SE n/a t n/a
- (c) fail 0/3 thirds positive
- (d) fail fills 0/20 matched
- (e) n/a no trades (not passed)
- (f) n/a no trades (not passed)
- (g) n/a no trades (not passed)
- (j) n/a no trades (not passed)
- (k) fail, figures shown from week 8 of the clock (now week 0)

**(i) multiple-bot hurdle, progress:** on 2 weeks, best-of-three 95th percentile +0.00.

- Bot A (oanda-bot): weekly t +0.87, above the hurdle
- Bot B (demo-exec): weekly t +1.27, above the hurdle
- Bot C (challenger): weekly t n/a, below the hurdle

Would pass (a) to (g), (j) and (k) today: none. Nothing is decided before 1 Jun 2027.

## Extra statistics: reporting only, not part of the promotion rule

Ranges come from resampling whole days or whole weeks of trades 10,000 times. With few days or weeks they are crude.
The last column takes a fixed 0.05R cost off every trade to show how results look with worse fills.

| Bot | Version | Trades | Days with trades | R per day | Avg R | SE (days) | 95% range (days) | SE (weeks) | 95% range (weeks) | Avg R after cost |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | A-v1 | 24 | 10 | +0.69 | +0.289 | 0.60 | -0.63 to +1.70 | 0.28 | -0.04 to +0.74 | +0.239 |
| Bot B (demo-exec) | B-v1 | 73 | 10 | +1.12 | +0.153 | 0.17 | -0.17 to +0.50 | 0.09 | +0.03 to +0.28 | +0.103 |
| Bot C (challenger) | C-v2 | 0 | 0 | - | - | - | - | - | - | - |

Trades and average R by volatility before the trade. The three thirds were fixed in advance from 2015-19 data, or for currency pairs from 2023 to October 2025 prices (used for volatility only). Reporting only.

| Bot | Low | Middle | High | Not measured |
|---|---|---|---|---|
| Bot A (oanda-bot) | 17 at +0.23 | 7 at +0.43 | 0 | 0 |
| Bot B (demo-exec) | 0 | 0 | 73 at +0.15 | 0 |
| Bot C (challenger) | 0 | 0 | 0 | 0 |

## Cost scenarios: reporting only, not part of the promotion rule

What the results would look like with extra costs. None: as recorded. Flat: 0.05R off every trade. Range-scaled: cost in proportion to the range of the entry bar, set so it averages 0.05R a trade. Stress: the same total cost, all of it on stop exits in the high volatility third. The (b), (f) and (g) columns say whether those conditions would pass. Where (g) passes in one scenario and fails in another, the last column gives the first day it would have been breached and which limit. A restart of a bot's clock inside a scenario is not re-run.

| Bot | Scenario | Trades | Net R | Profit factor | Worst day % | Max drawdown % | (b) | (f) | (g) | First (g) breach |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | None | 24 | +6.93 | 1.44 | -3.80 | 7.56 | fail | pass | pass | - |
| Bot A (oanda-bot) | Flat | 24 | +5.73 | 1.35 | -3.95 | 8.06 | fail | pass | pass | - |
| Bot A (oanda-bot) | Range-scaled | 24 | +5.73 | 1.35 | -3.94 | 8.02 | fail | pass | pass | - |
| Bot A (oanda-bot) | Stress | 24 | no qualifying trade | - | - | - | - | - | - | - |
| Bot B (demo-exec) | None | 73 | +11.16 | 1.48 | -4.47 | 5.17 | fail | pass | pass | - |
| Bot B (demo-exec) | Flat | 73 | +7.51 | 1.30 | -4.97 | 5.97 | fail | pass | pass | - |
| Bot B (demo-exec) | Range-scaled | 73 | +7.51 | 1.30 | -4.87 | 5.98 | fail | pass | pass | - |
| Bot B (demo-exec) | Stress | 73 | +7.51 | 1.28 | -5.55 | 6.67 | fail | pass | fail | first breach 2026-12-01, daily loss |
| Bot C (challenger) | - | 0 | - | - | - | - | - | - | - | - |

## Concentration and regime: reporting only, not part of the promotion rule

Net R in full, without the single best market, and without the single best day. Outside main regime: trades and average R outside the volatility third that contributed the most.

| Bot | Net R | Without best market | Without best day | Trades outside main regime | Avg R outside main regime |
|---|---|---|---|---|---|
| Bot A (oanda-bot) | +6.93 | -3.64 | -5.36 | 7 | +0.428 |
| Bot B (demo-exec) | +11.16 | +7.25 | +2.16 | 0 | n/a |
| Bot C (challenger) | - | - | - | 0 | - |
