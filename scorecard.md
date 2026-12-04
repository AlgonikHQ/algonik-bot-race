# Scorecard, 2026-12-04

Forward demo trades opened on or after 2026-11-30 only. R is profit or loss divided by the risk taken on the trade.

## Week of 2026-11-30

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 8 | 38% | +10.2 | 3.65 | 2.6 |
| Bot B (demo-exec) | intraday index | 30 | 47% | -1.1 | 0.89 | 5.1 |
| Bot C (challenger) | cross-market signal | 2 | 0% | -0.4 | 0.00 | 0.4 |

## Since the start

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 8 | 38% | +10.2 | 3.65 | 2.6 |
| Bot B (demo-exec) | intraday index | 30 | 47% | -1.1 | 0.89 | 5.1 |
| Bot C (challenger) | cross-market signal | 2 | 0% | -0.4 | 0.00 | 0.4 |

## Promotion rule progress

**Progress only, decision on 1 Jun 2027.** No bot can be promoted before then. Letters are the conditions in the README.

**Bot A (oanda-bot): 3 of 7 passed**

- (a) fail 8/100 trades 0/26 wks
- (b) fail avg +1.271 SE n/a t n/a
- (c) fail 1/3 thirds positive
- (d) fail fills gap +0.015R, 0% off >0.25R, 7/20
- (e) PASS DD 2.6R of 15R
- (f) PASS PF 3.65 of 1.2
- (g) PASS worst day -1.6% of -5%, DD 1.7% of 10%

**Bot B (demo-exec): 3 of 7 passed**

- (a) fail 30/100 trades 0/26 wks
- (b) fail avg -0.037 SE n/a t n/a
- (c) fail 1/3 thirds positive
- (d) PASS fills gap +0.003R, 0% off >0.25R, 30/20
- (e) PASS DD 5.1R of 15R
- (f) fail PF 0.89 of 1.2
- (g) PASS worst day -4.5% of -5%, DD 5.2% of 10%

**Bot C (challenger): 2 of 7 passed**

- (a) fail 2/100 trades 0/26 wks
- (b) fail avg -0.184 SE n/a t n/a
- (c) fail 0/3 thirds positive
- (d) fail fills gap -0.024R, 0% off >0.25R, 2/20
- (e) PASS DD 0.4R of 15R
- (f) fail PF 0.00 of 1.2
- (g) PASS worst day -0.2% of -5%, DD 0.2% of 10%

**(i) multiple-bot hurdle, progress:** on 1 weeks, best-of-three 95th percentile n/a.

- Bot A (oanda-bot): weekly t n/a, below the hurdle
- Bot B (demo-exec): weekly t n/a, below the hurdle
- Bot C (challenger): weekly t n/a, below the hurdle

Would pass (a) to (g) today: none. Nothing is decided before 1 Jun 2027.

## Extra statistics: reporting only, not part of the promotion rule

Ranges come from resampling whole days or whole weeks of trades 10,000 times. With few days or weeks they are crude.
The last column takes a fixed 0.05R cost off every trade to show how results look with worse fills.

| Bot | Version | Trades | Days with trades | R per day | Avg R | SE (days) | 95% range (days) | SE (weeks) | 95% range (weeks) | Avg R after cost |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | A-v1 | 8 | 5 | +2.03 | +1.271 | 1.37 | -0.77 to +4.15 | n/a | n/a | +1.221 |
| Bot B (demo-exec) | B-v1 | 30 | 4 | -0.28 | -0.037 | 0.17 | -0.32 to +0.28 | n/a | n/a | -0.087 |
| Bot C (challenger) | C-v1 | 2 | 1 | -0.37 | -0.184 | n/a | n/a | n/a | n/a | -0.234 |

Trades and average R by volatility before the trade. The three thirds were fixed in advance from 2015-19 data, or for currency pairs from 2023 to October 2025 prices (used for volatility only). Reporting only.

| Bot | Low | Middle | High | Not measured |
|---|---|---|---|---|
| Bot A (oanda-bot) | 5 at +0.90 | 3 at +1.89 | 0 | 0 |
| Bot B (demo-exec) | 0 | 0 | 30 at -0.04 | 0 |
| Bot C (challenger) | 0 | 0 | 2 at -0.18 | 0 |

## Cost scenarios: reporting only, not part of the promotion rule

What the results would look like with extra costs. None: as recorded. Flat: 0.05R off every trade. Range-scaled: cost in proportion to the range of the entry bar, set so it averages 0.05R a trade. Stress: the same total cost, all of it on stop exits in the high volatility third. The (b), (f) and (g) columns say whether those conditions would pass. Where (g) passes in one scenario and fails in another, the last column gives the first day it would have been breached and which limit. A restart of a bot's clock inside a scenario is not re-run.

| Bot | Scenario | Trades | Net R | Profit factor | Worst day % | Max drawdown % | (b) | (f) | (g) | First (g) breach |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | None | 8 | +10.17 | 3.65 | -1.58 | 1.74 | fail | pass | pass | - |
| Bot A (oanda-bot) | Flat | 8 | +9.77 | 3.39 | -1.68 | 1.99 | fail | pass | pass | - |
| Bot A (oanda-bot) | Range-scaled | 8 | +9.77 | 3.39 | -1.69 | 2.01 | fail | pass | pass | - |
| Bot A (oanda-bot) | Stress | 8 | no qualifying trade | - | - | - | - | - | - | - |
| Bot B (demo-exec) | None | 30 | -1.11 | 0.89 | -4.47 | 5.17 | fail | fail | pass | - |
| Bot B (demo-exec) | Flat | 30 | -2.61 | 0.76 | -4.97 | 5.97 | fail | fail | pass | - |
| Bot B (demo-exec) | Range-scaled | 30 | -2.61 | 0.76 | -4.89 | 6.03 | fail | fail | pass | - |
| Bot B (demo-exec) | Stress | 30 | -2.61 | 0.77 | -5.55 | 6.67 | fail | fail | fail | first breach 2026-12-01, daily loss |
| Bot C (challenger) | None | 2 | -0.37 | 0.00 | -0.18 | 0.18 | fail | fail | pass | - |
| Bot C (challenger) | Flat | 2 | -0.47 | 0.00 | -0.23 | 0.23 | fail | fail | pass | - |
| Bot C (challenger) | Range-scaled | 2 | -0.47 | 0.00 | -0.23 | 0.23 | fail | fail | pass | - |
| Bot C (challenger) | Stress | 2 | no qualifying trade | - | - | - | - | - | - | - |

## Concentration and regime: reporting only, not part of the promotion rule

Net R in full, without the single best market, and without the single best day. Outside main regime: trades and average R outside the volatility third that contributed the most.

| Bot | Net R | Without best market | Without best day | Trades outside main regime | Avg R outside main regime |
|---|---|---|---|---|---|
| Bot A (oanda-bot) | +10.17 | +3.12 | -2.12 | 5 | +0.897 |
| Bot B (demo-exec) | -1.11 | -3.28 | -3.73 | 0 | n/a |
| Bot C (challenger) | -0.37 | -0.31 | n/a | 0 | n/a |
