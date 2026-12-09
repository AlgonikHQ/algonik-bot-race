# Scorecard, 2026-12-09

Forward demo trades opened on or after 2026-11-30 only. R is profit or loss divided by the risk taken on the trade.

## Week of 2026-12-07

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 4 | 25% | -1.9 | 0.35 | 2.0 |
| Bot B (demo-exec) | intraday index | 13 | 38% | -1.7 | 0.68 | 2.8 |
| Bot C (challenger) | cross-market signal | 2 | 0% | -0.8 | 0.00 | 0.8 |

## Since the start

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 14 | 29% | +5.5 | 1.57 | 7.3 |
| Bot B (demo-exec) | intraday index | 51 | 49% | -0.5 | 0.97 | 5.1 |
| Bot C (challenger) | cross-market signal | 4 | 0% | -1.1 | 0.00 | 1.1 |

## Promotion rule progress

**Progress only, decision on 1 Jun 2027.** No bot can be promoted before then. Letters are the conditions in the README.

**Bot A (oanda-bot): 3 of 9 passed**

- (a) fail 14/100 trades 1/26 wks
- (b) fail avg +0.392 SE 0.452 t +0.9
- (c) fail 1/3 thirds positive
- (d) fail fills gap -0.053R, 7.7% off >0.25R, 13/20
- (e) PASS DD 7.3R of 15R
- (f) PASS PF 1.57 of 1.2
- (g) PASS worst day -3.8% of -5%, DD 7.6% of 10%
- (j) fail net +5.48R, without best day (01 Dec) -6.80R
- (k) fail, figures shown from week 8 of the clock (now week 2)

**Bot B (demo-exec): 3 of 9 passed**

- (a) fail 51/100 trades 1/26 wks
- (b) fail avg -0.009 SE 0.059 t -0.2
- (c) fail 1/3 thirds positive [single-regime: high volatility, warning only]
- (d) PASS fills gap +0.025R, 3.9% off >0.25R, 51/20
- (e) PASS DD 5.1R of 15R
- (f) fail PF 0.97 of 1.2
- (g) PASS worst day -4.5% of -5%, DD 5.2% of 10%
- (j) fail net -0.48R, without best day (02 Dec) -3.09R
- (k) fail, figures shown from week 8 of the clock (now week 2)

**Bot C (challenger): 2 of 9 passed**

- (a) fail 4/100 trades 1/26 wks
- (b) fail avg -0.286 SE 0.072 t -4.0
- (c) fail 0/3 thirds positive
- (d) fail fills gap -0.037R, 0.0% off >0.25R, 4/20
- (e) PASS DD 1.1R of 15R
- (f) fail PF 0.00 of 1.2
- (g) PASS worst day -0.4% of -5%, DD 0.6% of 10%
- (j) fail net -1.14R, without best day (02 Dec) -0.78R
- (k) fail, figures shown from week 8 of the clock (now week 2)

**(i) multiple-bot hurdle, progress:** on 2 weeks, best-of-three 95th percentile +0.00.

- Bot A (oanda-bot): weekly t +0.58, above the hurdle
- Bot B (demo-exec): weekly t -0.17, below the hurdle
- Bot C (challenger): weekly t -2.80, below the hurdle

Would pass (a) to (g), (j) and (k) today: none. Nothing is decided before 1 Jun 2027.

## Extra statistics: reporting only, not part of the promotion rule

Ranges come from resampling whole days or whole weeks of trades 10,000 times. With few days or weeks they are crude.
The last column takes a fixed 0.05R cost off every trade to show how results look with worse fills.

| Bot | Version | Trades | Days with trades | R per day | Avg R | SE (days) | 95% range (days) | SE (weeks) | 95% range (weeks) | Avg R after cost |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | A-v1 | 14 | 7 | +0.78 | +0.392 | 0.93 | -0.89 to +2.56 | 0.45 | -0.49 to +0.74 | +0.342 |
| Bot B (demo-exec) | B-v1 | 51 | 7 | -0.07 | -0.009 | 0.13 | -0.25 to +0.24 | 0.06 | -0.13 to +0.03 | -0.059 |
| Bot C (challenger) | C-v1 | 4 | 2 | -0.57 | -0.286 | 0.07 | -0.39 to -0.18 | 0.07 | -0.39 to -0.18 | -0.336 |

Trades and average R by volatility before the trade. The three thirds were fixed in advance from 2015-19 data, or for currency pairs from 2023 to October 2025 prices (used for volatility only). Reporting only.

| Bot | Low | Middle | High | Not measured |
|---|---|---|---|---|
| Bot A (oanda-bot) | 7 at +0.36 | 7 at +0.43 | 0 | 0 |
| Bot B (demo-exec) | 0 | 0 | 51 at -0.01 | 0 |
| Bot C (challenger) | 0 | 0 | 4 at -0.29 | 0 |

## Cost scenarios: reporting only, not part of the promotion rule

What the results would look like with extra costs. None: as recorded. Flat: 0.05R off every trade. Range-scaled: cost in proportion to the range of the entry bar, set so it averages 0.05R a trade. Stress: the same total cost, all of it on stop exits in the high volatility third. The (b), (f) and (g) columns say whether those conditions would pass. Where (g) passes in one scenario and fails in another, the last column gives the first day it would have been breached and which limit. A restart of a bot's clock inside a scenario is not re-run.

| Bot | Scenario | Trades | Net R | Profit factor | Worst day % | Max drawdown % | (b) | (f) | (g) | First (g) breach |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | None | 14 | +5.48 | 1.57 | -3.80 | 7.56 | fail | pass | pass | - |
| Bot A (oanda-bot) | Flat | 14 | +4.78 | 1.47 | -3.95 | 8.06 | fail | pass | pass | - |
| Bot A (oanda-bot) | Range-scaled | 14 | +4.78 | 1.47 | -3.95 | 8.07 | fail | pass | pass | - |
| Bot A (oanda-bot) | Stress | 14 | no qualifying trade | - | - | - | - | - | - | - |
| Bot B (demo-exec) | None | 51 | -0.48 | 0.97 | -4.47 | 5.17 | fail | fail | pass | - |
| Bot B (demo-exec) | Flat | 51 | -3.03 | 0.82 | -4.97 | 5.97 | fail | fail | pass | - |
| Bot B (demo-exec) | Range-scaled | 51 | -3.03 | 0.82 | -4.88 | 6.01 | fail | fail | pass | - |
| Bot B (demo-exec) | Stress | 51 | -3.03 | 0.83 | -5.75 | 6.95 | fail | fail | fail | first breach 2026-12-01, daily loss |
| Bot C (challenger) | None | 4 | -1.14 | 0.00 | -0.39 | 0.57 | fail | fail | pass | - |
| Bot C (challenger) | Flat | 4 | -1.34 | 0.00 | -0.44 | 0.67 | fail | fail | pass | - |
| Bot C (challenger) | Range-scaled | 4 | -1.34 | 0.00 | -0.45 | 0.67 | fail | fail | pass | - |
| Bot C (challenger) | Stress | 4 | no qualifying trade | - | - | - | - | - | - | - |

## Concentration and regime: reporting only, not part of the promotion rule

Net R in full, without the single best market, and without the single best day. Outside main regime: trades and average R outside the volatility third that contributed the most.

| Bot | Net R | Without best market | Without best day | Trades outside main regime | Avg R outside main regime |
|---|---|---|---|---|---|
| Bot A (oanda-bot) | +5.48 | -1.56 | -6.80 | 7 | +0.355 |
| Bot B (demo-exec) | -0.48 | -3.00 | -3.09 | 0 | n/a |
| Bot C (challenger) | -1.14 | -0.98 | -0.78 | 0 | n/a |
