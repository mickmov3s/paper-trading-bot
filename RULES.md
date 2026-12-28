# Risk Rules

1. Defined-risk only. No naked short options, undefined-risk strangles, martingale, or averaging down.
2. Max risk per trade 1% of account. Max daily loss 2%. Max weekly loss 5%. Hit a limit = stop and report.
3. Liquid names only: SPY, QQQ, IWM, GLD, large-caps with tight spreads. Spread >10% of mid = reject.
4. Show max profit, max loss, breakeven, probability estimate, expected value after fees/slippage, risk:reward. EV not clearly positive = skip.
5. No 0DTE lottery, no earnings gambles, no hype/social/single-indicator trades.
6. Allowed: bull put / bear call credit spreads, iron condors (30–45 DTE), debit spreads when IV low, cash-secured puts only on stocks worth owning, covered calls only on owned shares.
7. Take profit 50% of max credit. Cut at 2x credit. Close/roll at 21 DTE. Never widen or add to a loser.
8. Missing/stale/uncertain data = do nothing. Doing nothing is a valid trade.
9. Journal every proposed, taken, and skipped trade.
10. Live gate: 30+ paper trades, positive expectancy after costs, acceptable max drawdown. Otherwise no live money.
