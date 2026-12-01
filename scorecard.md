# Scorecard, 2026-12-01

Forward demo trades opened on or after 2026-11-30 only. R is profit or loss divided by the risk taken on the trade.

## Week of 2026-11-30

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 2 | 50% | +6.7 | 27.82 | 0.2 |
| Bot B (demo-exec) | intraday index | 11 | 18% | -5.7 | 0.23 | 5.7 |
| Bot C (challenger) | cross-market signal | 0 | - | +0.0 | - | 0.0 |

## Since the start

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 2 | 50% | +6.7 | 27.82 | 0.2 |
| Bot B (demo-exec) | intraday index | 11 | 18% | -5.7 | 0.23 | 5.7 |
| Bot C (challenger) | cross-market signal | 0 | - | +0.0 | - | 0.0 |

## Promotion rule progress

Letters are the conditions in the README.

**Bot A (oanda-bot): 3 of 7 passed**

- (a) fail 2/100 trades 0/26 wks
- (b) fail avg +3.353 SE n/a t n/a
- (c) fail 1/3 thirds positive
- (d) fail fills gap -0.038R, 0% off >0.25R, 2/20
- (e) PASS DD 0.2R of 15R
- (f) PASS PF 27.82 of 1.2
- (g) PASS worst day -0.3% of -5%, DD 0.3% of 10%

**Bot B (demo-exec): 2 of 7 passed**

- (a) fail 11/100 trades 0/26 wks
- (b) fail avg -0.517 SE n/a t n/a
- (c) fail 0/3 thirds positive
- (d) fail fills gap -0.004R, 0% off >0.25R, 6/20
- (e) PASS DD 5.7R of 15R
- (f) fail PF 0.23 of 1.2
- (g) PASS worst day -0.7% of -5%, DD 0.7% of 10%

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
| Bot A (oanda-bot) | A-v1 | 2 | 2 | +3.35 | +3.353 | 2.54 | -0.25 to +6.96 | n/a | n/a | +3.303 |
| Bot B (demo-exec) | B-v1 | 11 | 2 | -2.84 | -0.517 | 0.32 | -1.01 to -0.11 | n/a | n/a | -0.567 |
| Bot C (challenger) | C-v1 | 0 | 0 | - | - | - | - | - | - | - |

Trades and average R by volatility before the trade. The three thirds were fixed in advance from 2015-19 data, or for currency pairs from 2023 to October 2025 prices (used for volatility only). Reporting only.

| Bot | Low | Middle | High | Not measured |
|---|---|---|---|---|
| Bot A (oanda-bot) | 0 | 2 at +3.35 | 0 | 0 |
| Bot B (demo-exec) | 0 | 0 | 11 at -0.52 | 0 |
| Bot C (challenger) | 0 | 0 | 0 | 0 |
