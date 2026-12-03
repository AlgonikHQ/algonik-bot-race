# Scorecard, 2026-12-03

Forward demo trades opened on or after 2026-11-30 only. R is profit or loss divided by the risk taken on the trade.

## Week of 2026-11-30

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 5 | 60% | +12.8 | 11.20 | 0.2 |
| Bot B (demo-exec) | intraday index | 23 | 39% | -2.5 | 0.73 | 5.1 |
| Bot C (challenger) | cross-market signal | 2 | 0% | -0.4 | 0.00 | 0.4 |

## Since the start

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 5 | 60% | +12.8 | 11.20 | 0.2 |
| Bot B (demo-exec) | intraday index | 23 | 39% | -2.5 | 0.73 | 5.1 |
| Bot C (challenger) | cross-market signal | 2 | 0% | -0.4 | 0.00 | 0.4 |

## Promotion rule progress

Letters are the conditions in the README.

**Bot A (oanda-bot): 4 of 7 passed**

- (a) fail 5/100 trades 0/26 wks
- (b) fail avg +2.551 SE n/a t n/a
- (c) PASS 2/3 thirds positive
- (d) fail fills gap +0.007R, 0% off >0.25R, 5/20
- (e) PASS DD 0.2R of 15R
- (f) PASS PF 11.20 of 1.2
- (g) PASS worst day -0.3% of -5%, DD 0.3% of 10%

**Bot B (demo-exec): 3 of 7 passed**

- (a) fail 23/100 trades 0/26 wks
- (b) fail avg -0.107 SE n/a t n/a
- (c) fail 1/3 thirds positive
- (d) PASS fills gap +0.009R, 0% off >0.25R, 23/20
- (e) PASS DD 5.1R of 15R
- (f) fail PF 0.73 of 1.2
- (g) PASS worst day -4.5% of -5%, DD 5.2% of 10%

**Bot C (challenger): 2 of 7 passed**

- (a) fail 2/100 trades 0/26 wks
- (b) fail avg -0.184 SE n/a t n/a
- (c) fail 0/3 thirds positive
- (d) fail fills gap -0.024R, 0% off >0.25R, 2/20
- (e) PASS DD 0.4R of 15R
- (f) fail PF 0.00 of 1.2
- (g) PASS worst day -0.2% of -5%, DD 0.2% of 10%

Qualified for real money: none.

## Extra statistics: reporting only, not part of the promotion rule

Ranges come from resampling whole days or whole weeks of trades 10,000 times. With few days or weeks they are crude.
The last column takes a fixed 0.05R cost off every trade to show how results look with worse fills.

| Bot | Version | Trades | Days with trades | R per day | Avg R | SE (days) | 95% range (days) | SE (weeks) | 95% range (weeks) | Avg R after cost |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | A-v1 | 5 | 3 | +4.25 | +2.551 | 1.79 | -0.25 to +6.14 | n/a | n/a | +2.501 |
| Bot B (demo-exec) | B-v1 | 23 | 3 | -0.82 | -0.107 | 0.21 | -0.44 to +0.37 | n/a | n/a | -0.157 |
| Bot C (challenger) | C-v1 | 2 | 1 | -0.37 | -0.184 | n/a | n/a | n/a | n/a | -0.234 |

Trades and average R by volatility before the trade. The three thirds were fixed in advance from 2015-19 data, or for currency pairs from 2023 to October 2025 prices (used for volatility only). Reporting only.

| Bot | Low | Middle | High | Not measured |
|---|---|---|---|---|
| Bot A (oanda-bot) | 3 at +2.02 | 2 at +3.35 | 0 | 0 |
| Bot B (demo-exec) | 0 | 0 | 23 at -0.11 | 0 |
| Bot C (challenger) | 0 | 0 | 2 at -0.18 | 0 |

## Cost scenarios: reporting only, not part of the promotion rule

What the results would look like with extra costs. None: as recorded. Flat: 0.05R off every trade. Range-scaled: cost in proportion to the range of the entry bar, set so it averages 0.05R a trade. Stress: the same total cost, all of it on stop exits in the high volatility third. The (b), (f) and (g) columns say whether those conditions would pass. Where (g) passes in one scenario and fails in another, the last column gives the first day it would have been breached and which limit. A restart of a bot's clock inside a scenario is not re-run.

| Bot | Scenario | Trades | Net R | Profit factor | Worst day % | Max drawdown % | (b) | (f) | (g) | First (g) breach |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | None | 5 | +12.75 | 11.20 | -0.33 | 0.33 | fail | pass | pass | - |
| Bot A (oanda-bot) | Flat | 5 | +12.50 | 10.26 | -0.38 | 0.38 | fail | pass | pass | - |
| Bot A (oanda-bot) | Range-scaled | 5 | +12.50 | 10.24 | -0.37 | 0.37 | fail | pass | pass | - |
| Bot A (oanda-bot) | Stress | 5 | no qualifying trade | - | - | - | - | - | - | - |
| Bot B (demo-exec) | None | 23 | -2.46 | 0.73 | -4.47 | 5.17 | fail | fail | pass | - |
| Bot B (demo-exec) | Flat | 23 | -3.61 | 0.64 | -4.97 | 5.97 | fail | fail | pass | - |
| Bot B (demo-exec) | Range-scaled | 23 | -3.61 | 0.64 | -4.93 | 6.09 | fail | fail | pass | - |
| Bot B (demo-exec) | Stress | 23 | -3.61 | 0.65 | -5.30 | 6.32 | fail | fail | fail | first breach 2026-12-01, daily loss |
| Bot C (challenger) | None | 2 | -0.37 | 0.00 | -0.18 | 0.18 | fail | fail | pass | - |
| Bot C (challenger) | Flat | 2 | -0.47 | 0.00 | -0.23 | 0.23 | fail | fail | pass | - |
| Bot C (challenger) | Range-scaled | 2 | -0.47 | 0.00 | -0.23 | 0.23 | fail | fail | pass | - |
| Bot C (challenger) | Stress | 2 | no qualifying trade | - | - | - | - | - | - | - |

## Concentration and regime: reporting only, not part of the promotion rule

Net R in full, without the single best market, and without the single best day. Outside main regime: trades and average R outside the volatility third that contributed the most.

| Bot | Net R | Without best market | Without best day | Trades outside main regime | Avg R outside main regime |
|---|---|---|---|---|---|
| Bot A (oanda-bot) | +12.75 | +5.71 | +0.47 | 3 | +2.016 |
| Bot B (demo-exec) | -2.46 | -4.79 | -5.07 | 0 | n/a |
| Bot C (challenger) | -0.37 | -0.31 | n/a | 0 | n/a |
