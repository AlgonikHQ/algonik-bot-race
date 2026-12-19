# Scorecard, 2026-12-19

Forward demo trades opened on or after 2026-11-30 only. R is profit or loss divided by the risk taken on the trade.

Bot C: clock restarted on 2026-12-14 with version C-v2. Only trades from that day count.

## Week of 2026-12-14

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 18 | 56% | +13.4 | 2.78 | 3.4 |
| Bot B (demo-exec) | intraday index | 39 | 74% | +26.8 | 4.68 | 0.8 |
| Bot C (challenger) | cross-market signal | 8 | 25% | -4.1 | 0.11 | 4.1 |

## Since the start

| Bot | Family | Trades | Win rate | Net R | Profit factor | Max drawdown (R) |
|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | intraday FX | 42 | 43% | +20.3 | 1.88 | 7.3 |
| Bot B (demo-exec) | intraday index | 112 | 60% | +37.9 | 2.23 | 5.1 |
| Bot C (challenger) | cross-market signal | 8 | 25% | -4.1 | 0.11 | 4.1 |

Bot A corrected on 2026-12-19: Friday evening closes were missing from the trade log. Figures before the correction: since the start 41 trades, win rate 44%, net +20.8R, profit factor 1.92, max drawdown 7.3R, average +0.508R; week of 2026-12-14 17 trades, win rate 59%, net +13.9R, profit factor 2.97, max drawdown 2.9R.

## Promotion rule progress

**Progress only, decision on 1 Jun 2027.** No bot can be promoted before then. Letters are the conditions in the README.

**Bot A (oanda-bot): 7 of 9 passed**

- (a) fail 42/100 trades 2/26 wks
- (b) PASS avg +0.484 SE 0.218 t (progress only) +2.2
- (c) PASS 2/3 thirds positive
- (d) fail fills gap -0.057R, 4.9% off >0.25R, 41/20, corrected spreads from 7 Dec
- (d) old price feed, for comparison: would fail, gap -0.128R, 7.3% off >0.25R
- (e) PASS DD 7.3R of 15R
- (f) PASS PF 1.88 of 1.2
- (g) PASS worst day -3.8% of -5%, DD 7.6% of 10%
- (j) PASS net +20.35R, without best day (01 Dec) +8.06R
- (k) PASS, figures shown from week 8 of the clock (now week 3)

**Bot B (demo-exec): 7 of 9 passed**

- (a) fail 112/100 trades 2/26 wks
- (b) PASS avg +0.339 SE 0.159 t (progress only) +2.1
- (c) PASS 3/3 thirds positive [single-regime: high volatility, warning only]
- (d) fail fills gap +0.006R, 6.2% off >0.25R, 112/20
- (e) PASS DD 5.1R of 15R
- (f) PASS PF 2.23 of 1.2
- (g) PASS worst day -4.5% of -5%, DD 5.2% of 10%
- (j) PASS net +37.92R, without best day (18 Dec) +27.07R
- (k) PASS, figures shown from week 8 of the clock (now week 3)

**Bot C (challenger): 2 of 9 passed**

- (a) fail 8/100 trades 0/26 wks
- (b) fail avg -0.510 SE n/a t (progress only) n/a
- (c) fail 0/3 thirds positive [single-regime: high volatility, warning only]
- (d) fail fills gap +0.002R, 0.0% off >0.25R, 8/20
- (e) PASS DD 4.1R of 15R
- (f) fail PF 0.11 of 1.2
- (g) PASS worst day -0.9% of -5%, DD 2.0% of 10%
- (j) fail net -4.08R, without best day (16 Dec) -4.58R
- (k) fail, figures shown from week 8 of the clock (now week 1)

**(i) multiple-bot hurdle, progress:** n/a (needs 8+ weeks).

- Bot A (oanda-bot): 3 weeks so far
- Bot B (demo-exec): 3 weeks so far
- Bot C (challenger): 1 weeks so far

Would pass (a) to (g), (j) and (k) today: none. Nothing is decided before 1 Jun 2027.

## Extra statistics: reporting only, not part of the promotion rule

Ranges come from resampling whole days or whole weeks of trades 10,000 times. With few days or weeks they are crude.
The last column takes a fixed 0.05R cost off every trade to show how results look with worse fills.

| Bot | Version | Trades | Days with trades | R per day | Avg R | SE (days) | 95% range (days) | SE (weeks) | 95% range (weeks) | Avg R after cost |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | A-v1 | 42 | 15 | +1.36 | +0.484 | 0.40 | -0.27 to +1.31 | 0.22 | -0.04 to +0.75 | +0.434 |
| Bot B (demo-exec) | B-v1 | 112 | 15 | +2.53 | +0.339 | 0.15 | +0.04 to +0.64 | 0.16 | +0.03 to +0.69 | +0.289 |
| Bot C (challenger) | C-v2 | 8 | 4 | -1.02 | -0.510 | 0.23 | -0.85 to -0.02 | n/a | n/a | -0.560 |

Trades and average R by volatility before the trade. The three thirds were fixed in advance from 2015-19 data, or for currency pairs from 2023 to October 2025 prices (used for volatility only). Reporting only.

| Bot | Low | Middle | High | Not measured |
|---|---|---|---|---|
| Bot A (oanda-bot) | 25 at +0.36 | 16 at +0.78 | 1 at -1.01 | 0 |
| Bot B (demo-exec) | 0 | 0 | 112 at +0.34 | 0 |
| Bot C (challenger) | 0 | 0 | 8 at -0.51 | 0 |

## Cost scenarios: reporting only, not part of the promotion rule

What the results would look like with extra costs. None: as recorded. Flat: 0.05R off every trade. Range-scaled: cost in proportion to the range of the entry bar, set so it averages 0.05R a trade. Stress: the same total cost, all of it on stop exits in the high volatility third. The (b), (f) and (g) columns say whether those conditions would pass. Where (g) passes in one scenario and fails in another, the last column gives the first day it would have been breached and which limit. A restart of a bot's clock inside a scenario is not re-run.

| Bot | Scenario | Trades | Net R | Profit factor | Worst day % | Max drawdown % | (b) | (f) | (g) | First (g) breach |
|---|---|---|---|---|---|---|---|---|---|---|
| Bot A (oanda-bot) | None | 42 | +20.35 | 1.88 | -3.80 | 7.56 | pass | pass | pass | - |
| Bot A (oanda-bot) | Flat | 42 | +18.25 | 1.75 | -3.95 | 8.06 | fail | pass | pass | - |
| Bot A (oanda-bot) | Range-scaled | 42 | +18.25 | 1.75 | -3.93 | 7.99 | fail | pass | pass | - |
| Bot A (oanda-bot) | Stress | 42 | +18.25 | 1.72 | -4.66 | 7.56 | pass | pass | pass | - |
| Bot B (demo-exec) | None | 112 | +37.92 | 2.23 | -4.47 | 5.17 | pass | pass | pass | - |
| Bot B (demo-exec) | Flat | 112 | +32.32 | 1.98 | -4.97 | 5.97 | fail | pass | pass | - |
| Bot B (demo-exec) | Range-scaled | 112 | +32.32 | 1.98 | -4.87 | 5.98 | fail | pass | pass | - |
| Bot B (demo-exec) | Stress | 112 | +32.32 | 1.89 | -5.69 | 6.87 | fail | pass | fail | first breach 2026-12-01, daily loss |
| Bot C (challenger) | None | 8 | -4.08 | 0.11 | -0.88 | 2.01 | fail | fail | pass | - |
| Bot C (challenger) | Flat | 8 | -4.48 | 0.08 | -0.93 | 2.21 | fail | fail | pass | - |
| Bot C (challenger) | Range-scaled | 8 | -4.48 | 0.08 | -0.93 | 2.21 | fail | fail | pass | - |
| Bot C (challenger) | Stress | 8 | -4.48 | 0.10 | -1.01 | 2.21 | fail | fail | pass | - |

## Concentration and regime: reporting only, not part of the promotion rule

Net R in full, without the single best market, and without the single best day. Outside main regime: trades and average R outside the volatility third that contributed the most.

| Bot | Net R | Without best market | Without best day | Trades outside main regime | Avg R outside main regime |
|---|---|---|---|---|---|
| Bot A (oanda-bot) | +20.35 | +10.79 | +8.06 | 26 | +0.304 |
| Bot B (demo-exec) | +37.92 | +28.12 | +27.07 | 0 | n/a |
| Bot C (challenger) | -4.08 | -2.04 | -4.58 | 0 | n/a |
