# Algonik bot race

Three trading bots run on separate demo accounts from 30 November 2026. Every week the results are published here, good or bad. Real money only goes to a bot that passes every condition of a rule written before the first trade counted.

**Published:** results in R, the full promotion rule, hashes of the private specs, and a one-line log of each monthly review.
**Private:** the methods. Rules, settings and code are not here.

## The three bots

| Bot | Family | Status |
|---|---|---|
| Bot A (oanda-bot) | intraday FX | demo account, placing orders |
| Bot B (demo-exec) | intraday index | demo account, placing orders |
| Bot C (challenger) | cross-market signal | demo account. Its first version placed orders from 1 December 2026 and was suspended on 11 December 2026, when the broker withdrew the instrument its signal was read from. That version made 4 trades for -1.1R net; they stay on the record but no longer count. A second version, the same method with a pre-registered backup data source, starts on its own first live day, and Bot C's clock restarts from that day. |

R is the profit or loss on a trade divided by the amount risked on it. Net R is after spreads and fills on the demo accounts. The accounts risk different amounts, so R is the fair comparison.

None of the three showed an edge after costs in its own historical test. Nobody should expect them to win. The point is to measure them honestly and in public.

## The promotion rule

Fixed on 29 November 2026, before any trade counted, and the same for all three bots. A bot qualifies for real money only if, on **forward demo trades opened on or after 30 November 2026** (never historical tests), it meets **all** of:

- **(a) Sample:** at least 100 closed trades and at least 26 weeks.
- **(b) Edge:** average net R at or above +0.10, and at least 2 standard errors above zero. The standard error comes from a week-block bootstrap: 10,000 resamples of whole weeks of trades. Fewer than two weeks of trades fails.
- **(c) Not one lucky run:** the period so far is cut into three equal calendar spans, and net R is positive in at least two. A span with no trades is not positive.
- **(d) Execution checked:** demo fills compared with the bot's own rules replayed on market data. The signed average gap is within 0.03R, on at least 20 matched trades, and no more than 5% of them are off by more than 0.25R. Not measured means not passed.
- **(e) Drawdown:** maximum forward drawdown, on daily closed net R, no worse than the smaller of 1.5 times the bot's own historical-test drawdown and 15R. For all three bots that is 15R. With no trades it shows n/a and is not passed.
- **(f) Profit factor:** at least 1.2 on forward net results: winning R divided by losing R.
- **(g) Prop-style limits:** measured as a percentage of the capital the bot sizes from, at one fixed time each weekday evening, counting closed and open profit and loss on its forward trades. No day worse than -5%, and no peak-to-trough drawdown worse than -10%. One breach fails it, and the bot's clock restarts from its next trade. A missed reading is rebuilt from the broker's own records (closed results from the transaction history, open trades at that day's closing price) and marked as rebuilt. If it can't be rebuilt, (g) is not measured and not passed. Nothing is ever entered by hand.

- **(h) Decision date:** no bot can be promoted before 1 June 2027 (26 weeks from 30 November). The full rule is judged once, on that date, not week by week. If none qualifies then, the next decision date is six months later. Weekly figures before then are progress only.
- **(i) Multiple-bot hurdle:** on the decision date, weekly net R for all three bots is taken on the same calendar weeks. Each bot's weekly results are centred at zero, the same weeks are resampled for all three 10,000 times, and each resample keeps the best of the three standardized results (mean divided by its standard error). A bot must beat the 95th percentile of that best-of-three, as well as passing (a) to (g), (j) and (k). This guards against picking whichever bot got luckiest.
- **(j) Not one good day:** on the decision date the bot's net R must still be above zero with its single best day removed. A bot with only one trading day fails.
- **(k) Not one good week:** on the decision date the bot's net R must still be above zero with its single best calendar week (Monday to Sunday) removed. A bot with only one week of trades fails. Its figures are shown from the bot's eighth week.

If no bot qualifies, nothing goes live. No bot is favoured. The rule cannot be loosened after results are seen. Any change to the rule, or to a bot's method, is a new pre-registration and restarts that bot's clock.

Conditions (d) and (e) were clarified on 29 November 2026, also before any trade counted: (d) was changed from an average of absolute gaps to the signed average plus the 5% limit, and the 15R cap was added to (e). The cap was added because 1.5 times the recorded historical drawdowns would have been too loose a limit.

Conditions (h) and (i) were added on 4 December 2026 as a tightening, **after** the first forward trades had closed (Bot A 8, Bot B 30, Bot C 2). They only make promotion harder.

Condition (j) was added on 6 December 2026, also **after** forward trades had closed (Bot A 10, Bot B 38, Bot C 2), and after seeing the 1 December results: Bot A's net R depended on that one day. It only makes promotion harder. Bots are judged on their whole result and on every condition, (a) to (j).

Condition (k) was added on 9 December 2026, also **after** forward trades had closed (Bot A 14, Bot B 51, Bot C 4). It only makes promotion harder. Bots are judged on their whole result and on every condition, (a) to (k).

Conditions (f) and (g) were added on 29 November 2026 as a tightening, again before any trade counted. They keep the earlier go-live gates published in algonik-research, which this rule adds to and does not replace.

## Proof the rules were fixed in advance

[hashes.csv](hashes.csv) holds a SHA-256 hash for each private spec and pre-registration file, with the time it was fixed and the date its hash was first published here. If a method is ever published, anyone can hash the original file and compare. The "fixed on" time is our own record. The hash proves the file existed by the date it was first published here, and no earlier. For the older bots the code may have been written earlier, and the hash covers it as it stood when recorded.

## Files

- [scorecard.md](scorecard.md): this week and since the start, with progress on each condition. Updated after the Friday report.
- [history.csv](history.csv): one row per bot per week.
- [reviews.md](reviews.md): one line per monthly review.
- [hashes.csv](hashes.csv): the hashes.

Research results behind this, including everything that failed: [algonik-research](https://github.com/AlgonikHQ/algonik-research).

Not financial advice. Demo accounts only.
