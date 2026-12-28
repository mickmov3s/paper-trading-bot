# Prompts To Perfect The Paper Trading Bot

Use one at a time. Change ONE variable per test. Paper only until 30+ trades
show positive expectancy after fees/slippage. Never tune to a few trades —
that's overfitting, the #1 way bots look great in backtest and bleed live.

## 1. Daily run + report
Run the paper bot today. Report: scan result, opened/held/no-trade and why,
open positions with max loss, closed today, equity, total P&L, win rate,
expectancy, trades toward 30. Numbers first, plain English. No forced trades.

## 2. Learn from wins AND losses (weekly)
Review all closed paper trades. Break down by ticker, strategy, DTE, delta,
width, credit-to-width, IV rank, trend vs 50-day, exit reason.
Which buckets actually make money after costs? Which bleed?
Sample size per bucket? If under 10 trades, say "not enough data" — do not
change rules on noise. Propose at most ONE tweak to test next, with the math.

## 3. Kill the bleed
Find the single biggest source of losses: strategy, ticker, entry condition,
or exit rule. Show the trades. Propose the smallest rule change that would
have avoided most of that loss without killing the wins. Backtest that change
out-of-sample before applying it.

## 4. Improve entries
Are we entering when IV is too cheap, credit too thin, or trend against us?
Test stricter gates one at a time: IV rank 30+ vs 40+, credit/width 25%+ vs
33%+, delta 0.15 vs 0.20 vs 0.25, DTE 30 vs 38 vs 45.
Report expectancy, win rate, avg win/loss, max drawdown for each. Pick the
gate that improves expectancy, not just win rate.

## 5. Improve exits
Compare exit rules on the same trades: take profit 25% vs 50% vs 75%,
stop at 1.5x vs 2x vs 3x credit, close at 21 DTE vs 14 vs hold to expiry.
Which gives best expectancy and smallest drawdown? Beware: holding longer
raises win rate and tail loss at the same time — show both.

## 6. Position sizing check
Given win rate, avg win, avg loss, what does fractional Kelly say?
Cap at 1% risk per trade regardless. Show what 0.5%, 1%, 2% risk does to
drawdown over the worst losing streak so far. Smaller is fine — survival first.

## 7. Regime check
Split results by market regime: uptrend, downtrend, sideways, high IV, low IV.
Does the bot only work in one regime? If so, add a regime filter (e.g. no put
spreads below 50-day, no condors in strong trends) and test it out-of-sample.

## 8. Overfit detector
Take the current best settings and test them on data they were NOT tuned on:
different year, different ticker, walk-forward windows.
If expectancy collapses, the settings are overfit — say so and revert to
simpler rules. Simple rules that survive beat clever rules that don't.

## 9. Cost reality check
Re-run results with worse fills: mid-price minus 25%, minus 50%, plus fees.
At what slippage does expectancy go negative? If thin credits only work at
perfect fills, reject those setups — real Robinhood fills won't be perfect.

## 10. Trade autopsy (every loss)
For this losing trade: was the thesis wrong, entry bad, size too big, exit too
slow, or just normal variance inside the plan? One sentence each.
If it followed the rules, it's a good loss — change nothing.
If it broke a rule, name the rule and how the bot allowed it.

## 11. Challenger strategy
Propose ONE alternative defined-risk strategy to paper-test alongside the
current one (e.g. debit spreads when IV low, broken-wing butterflies,
put spreads only). Same risk limits, same journal. After 30 trades each,
keep the better expectancy, drop the other. No strategy soup.

## 12. Go-live gate review
We have [N] paper trades. Grade honestly: expectancy after costs, profit
factor, max drawdown, worst streak, win rate vs payoff.
Is this ready for tiny live size in a dedicated Robinhood Agentic account
with approvals on — or not? If not, what exact evidence is missing?
Default answer is "not yet" unless the numbers clearly say otherwise.

## Red flags in any "improvement"
- Win rate up, expectancy down
- Tuned on the same data it was tested on
- Needs perfect fills / no fees to work
- Bigger size to "make it back"
- More indicators, more complexity, no out-of-sample test
