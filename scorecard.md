# Scorecard, 2026-12-01

Forward demo trades opened on or after 2026-11-30 only. R is profit or loss divided by the risk taken on the trade.

## Week of 2026-11-30

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 3 | 67% | +12.0 | 49.15 | 0.2 |
| Bot B (demo-exec) | intraday index | 16 | 38% | -5.1 | 0.32 | 5.1 |
| Bot C (challenger) | cross-market signal | 0 | - | +0.0 | - | 0.0 |

## Since the start

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 3 | 67% | +12.0 | 49.15 | 0.2 |
| Bot B (demo-exec) | intraday index | 16 | 38% | -5.1 | 0.32 | 5.1 |
| Bot C (challenger) | cross-market signal | 0 | - | +0.0 | - | 0.0 |

## Promotion rule progress

Letters are the conditions in the README.

**Bot A (oanda-bot): 3 of 7 passed**

- (a) fail 3/100 trades 0/26 wks
- (b) fail avg +4.013 SE n/a t n/a
- (c) fail 1/3 thirds positive
- (d) fail fills gap -0.038R, 0% off >0.25R, 2/20
- (e) PASS DD 0.2R of 15R
- (f) PASS PF 49.15 of 1.2
- (g) PASS worst day -0.3% of -5%, DD 0.3% of 10%

**Bot B (demo-exec): 2 of 7 passed**

- (a) fail 16/100 trades 0/26 wks
- (b) fail avg -0.317 SE n/a t n/a
- (c) fail 0/3 thirds positive
- (d) fail fills gap +0.009R, 0% off >0.25R, 16/20
- (e) PASS DD 5.1R of 15R
- (f) fail PF 0.32 of 1.2
- (g) PASS worst day -4.5% of -5%, DD 5.2% of 10%

**Bot C (challenger): 0 of 7 passed**

- (a) fail 0/100 trades 0/26 wks
- (b) fail avg +0.000 SE n/a t n/a
- (c) fail 0/3 thirds positive
- (d) fail fills 0/20 matched
- (e) n/a no trades (not passed)
- (f) n/a no trades (not passed)
- (g) n/a no trades (not passed)

Qualified for real money: none.

## Extra statistics: reporting only, not part of the promotion rule

Ranges come from resampling whole days or whole weeks of trades 10,000 times. With few days or weeks they are crude.
The last column takes a fixed 0.05R cost off every trade to show how results look with worse fills.

| Bot | Version | Trades | Days with trades | R per day | Avg R | SE (days) | 95% range (days) | SE (weeks) | 95% range (weeks) | Avg R after cost |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | A-v1 | 3 | 2 | +6.02 | +4.013 | 2.31 | -0.25 to +6.14 | n/a | n/a | +3.963 |
| Bot B (demo-exec) | B-v1 | 16 | 2 | -2.53 | -0.317 | 0.12 | -0.44 to -0.11 | n/a | n/a | -0.367 |
| Bot C (challenger) | C-v1 | 0 | 0 | - | - | - | - | - | - | - |

Trades and average R by volatility before the trade. The three thirds were fixed in advance from 2015-19 data, or for currency pairs from 2023 to October 2025 prices (used for volatility only). Reporting only.

| Bot | Low | Middle | High | Not measured |
|---|---|---|---|---|
| Bot A (oanda-bot) | 1 at +5.33 | 2 at +3.35 | 0 | 0 |
| Bot B (demo-exec) | 0 | 0 | 16 at -0.32 | 0 |
| Bot C (challenger) | 0 | 0 | 0 | 0 |

## Cost scenarios: reporting only, not part of the promotion rule

What the results would look like with extra costs. None: as recorded. Flat: 0.05R off every trade. Range-scaled: cost in proportion to the range of the entry bar, set so it averages 0.05R a trade. Stress: the same total cost, all of it on stop exits in the high volatility third. The last three columns say whether conditions (b), (f) and (g) would pass. A restart of a bot's clock inside a scenario is not re-run.

| Bot | Scenario | Trades | Net R | Profit factor | Worst day % | Max drawdown % | (b) | (f) | (g) |
|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | None | 3 | +12.04 | 49.15 | -0.33 | 0.33 | fail | pass | pass |
| Bot A (oanda-bot) | Flat | 3 | +11.89 | 40.63 | -0.38 | 0.38 | fail | pass | pass |
| Bot A (oanda-bot) | Range-scaled | 3 | +11.89 | 40.85 | -0.38 | 0.38 | fail | pass | pass |
| Bot A (oanda-bot) | Stress | 3 | no qualifying trade | - | - | - | - | - | - |
| Bot B (demo-exec) | None | 16 | -5.07 | 0.32 | -4.47 | 5.17 | fail | fail | pass |
| Bot B (demo-exec) | Flat | 16 | -5.87 | 0.27 | -4.97 | 5.97 | fail | fail | pass |
| Bot B (demo-exec) | Range-scaled | 16 | -5.87 | 0.27 | -4.87 | 5.97 | fail | fail | pass |
| Bot B (demo-exec) | Stress | 16 | -5.87 | 0.29 | -5.05 | 5.97 | fail | fail | fail |
| Bot C (challenger) | - | 0 | - | - | - | - | - | - | - |

## Concentration and regime: reporting only, not part of the promotion rule

Net R in full, without the single best market, and without the single best day. Outside main regime: trades and average R outside the volatility third that contributed the most.

| Bot | Net R | Without best market | Without best day | Trades outside main regime | Avg R outside main regime |
|---|---|---|---|---|---|
| Bot A (oanda-bot) | +12.04 | +5.08 | -0.25 | 1 | +5.332 |
| Bot B (demo-exec) | -5.07 | -5.06 | -4.42 | 0 | n/a |
| Bot C (challenger) | - | - | - | 0 | - |
