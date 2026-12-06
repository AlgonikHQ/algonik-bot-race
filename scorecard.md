# Scorecard, 2026-12-06

Forward demo trades opened on or after 2026-11-30 only. R is profit or loss divided by the risk taken on the trade.

## Week of 2026-11-30

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 10 | 30% | +7.4 | 2.13 | 5.3 |
| Bot B (demo-exec) | intraday index | 38 | 53% | +1.2 | 1.12 | 5.1 |
| Bot C (challenger) | cross-market signal | 2 | 0% | -0.4 | 0.00 | 0.4 |

## Since the start

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 10 | 30% | +7.4 | 2.13 | 5.3 |
| Bot B (demo-exec) | intraday index | 38 | 53% | +1.2 | 1.12 | 5.1 |
| Bot C (challenger) | cross-market signal | 2 | 0% | -0.4 | 0.00 | 0.4 |

## Promotion rule progress

**Progress only, decision on 1 Jun 2027.** No bot can be promoted before then. Letters are the conditions in the README.

**Bot A (oanda-bot): 3 of 8 passed**

- (a) fail 10/100 trades 0/26 wks
- (b) fail avg +0.743 SE n/a t n/a
- (c) fail 1/3 thirds positive
- (d) fail fills gap -0.071R, 10% off >0.25R, 10/20
- (e) PASS DD 5.3R of 15R
- (f) PASS PF 2.13 of 1.2
- (g) PASS worst day -3.8% of -5%, DD 5.5% of 10%
- (j) fail without best day (12-01) -4.86R

**Bot B (demo-exec): 2 of 8 passed**

- (a) fail 38/100 trades 0/26 wks
- (b) fail avg +0.031 SE n/a t n/a
- (c) fail 1/3 thirds positive
- (d) fail fills gap +0.024R, 5% off >0.25R, 38/20
- (e) PASS DD 5.1R of 15R
- (f) fail PF 1.12 of 1.2
- (g) PASS worst day -4.5% of -5%, DD 5.2% of 10%
- (j) fail without best day (12-02) -1.42R

**Bot C (challenger): 2 of 8 passed**

- (a) fail 2/100 trades 0/26 wks
- (b) fail avg -0.184 SE n/a t n/a
- (c) fail 0/3 thirds positive
- (d) fail fills gap -0.024R, 0% off >0.25R, 2/20
- (e) PASS DD 0.4R of 15R
- (f) fail PF 0.00 of 1.2
- (g) PASS worst day -0.2% of -5%, DD 0.2% of 10%
- (j) n/a one trading day (not passed)

**(i) multiple-bot hurdle, progress:** on 1 weeks, best-of-three 95th percentile n/a.

- Bot A (oanda-bot): weekly t n/a, below the hurdle
- Bot B (demo-exec): weekly t n/a, below the hurdle
- Bot C (challenger): weekly t n/a, below the hurdle

Would pass (a) to (g) and (j) today: none. Nothing is decided before 1 Jun 2027.

## Extra statistics: reporting only, not part of the promotion rule

Ranges come from resampling whole days or whole weeks of trades 10,000 times. With few days or weeks they are crude.
The last column takes a fixed 0.05R cost off every trade to show how results look with worse fills.

| Bot | Version | Trades | Days with trades | R per day | Avg R | SE (days) | 95% range (days) | SE (weeks) | 95% range (weeks) | Avg R after cost |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | A-v1 | 10 | 5 | +1.49 | +0.743 | 1.29 | -0.99 to +3.83 | n/a | n/a | +0.693 |
| Bot B (demo-exec) | B-v1 | 38 | 5 | +0.24 | +0.031 | 0.15 | -0.26 to +0.30 | n/a | n/a | -0.019 |
| Bot C (challenger) | C-v1 | 2 | 1 | -0.37 | -0.184 | n/a | n/a | n/a | n/a | -0.234 |

Trades and average R by volatility before the trade. The three thirds were fixed in advance from 2015-19 data, or for currency pairs from 2023 to October 2025 prices (used for volatility only). Reporting only.

| Bot | Low | Middle | High | Not measured |
|---|---|---|---|---|
| Bot A (oanda-bot) | 6 at +0.58 | 4 at +0.99 | 0 | 0 |
| Bot B (demo-exec) | 0 | 0 | 38 at +0.03 | 0 |
| Bot C (challenger) | 0 | 0 | 2 at -0.18 | 0 |

## Cost scenarios: reporting only, not part of the promotion rule

What the results would look like with extra costs. None: as recorded. Flat: 0.05R off every trade. Range-scaled: cost in proportion to the range of the entry bar, set so it averages 0.05R a trade. Stress: the same total cost, all of it on stop exits in the high volatility third. The (b), (f) and (g) columns say whether those conditions would pass. Where (g) passes in one scenario and fails in another, the last column gives the first day it would have been breached and which limit. A restart of a bot's clock inside a scenario is not re-run.

| Bot | Scenario | Trades | Net R | Profit factor | Worst day % | Max drawdown % | (b) | (f) | (g) | First (g) breach |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | None | 10 | +7.43 | 2.13 | -3.80 | 5.54 | fail | pass | pass | - |
| Bot A (oanda-bot) | Flat | 10 | +6.93 | 2.00 | -3.95 | 5.94 | fail | pass | pass | - |
| Bot A (oanda-bot) | Range-scaled | 10 | +6.93 | 2.00 | -3.96 | 5.96 | fail | pass | pass | - |
| Bot A (oanda-bot) | Stress | 10 | no qualifying trade | - | - | - | - | - | - | - |
| Bot B (demo-exec) | None | 38 | +1.19 | 1.12 | -4.47 | 5.17 | fail | fail | pass | - |
| Bot B (demo-exec) | Flat | 38 | -0.71 | 0.94 | -4.97 | 5.97 | fail | fail | pass | - |
| Bot B (demo-exec) | Range-scaled | 38 | -0.71 | 0.94 | -4.90 | 6.03 | fail | fail | pass | - |
| Bot B (demo-exec) | Stress | 38 | -0.71 | 0.94 | -5.83 | 7.07 | fail | fail | fail | first breach 2026-12-01, daily loss |
| Bot C (challenger) | None | 2 | -0.37 | 0.00 | -0.18 | 0.18 | fail | fail | pass | - |
| Bot C (challenger) | Flat | 2 | -0.47 | 0.00 | -0.23 | 0.23 | fail | fail | pass | - |
| Bot C (challenger) | Range-scaled | 2 | -0.47 | 0.00 | -0.23 | 0.23 | fail | fail | pass | - |
| Bot C (challenger) | Stress | 2 | no qualifying trade | - | - | - | - | - | - | - |

## Concentration and regime: reporting only, not part of the promotion rule

Net R in full, without the single best market, and without the single best day. Outside main regime: trades and average R outside the volatility third that contributed the most.

| Bot | Net R | Without best market | Without best day | Trades outside main regime | Avg R outside main regime |
|---|---|---|---|---|---|
| Bot A (oanda-bot) | +7.43 | +0.38 | -4.86 | 6 | +0.581 |
| Bot B (demo-exec) | +1.19 | -1.61 | -1.42 | 0 | n/a |
| Bot C (challenger) | -0.37 | -0.31 | n/a | 0 | n/a |
