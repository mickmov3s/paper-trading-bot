# Robinhood Trading Bot — Prompt Pack

Reality check first: no prompt, book, or strategy is statistically proven to profit.
High win-rate ("easy") contracts usually pay little and lose big when they lose —
90% wins can still lose money. The edge, if any, comes from: defined risk,
small size, honest backtests including fees/spread/slippage, and not overfitting.

Robinhood note: Robinhood's official Agentic Trading / Trading MCP
(https://agent.robinhood.com/mcp/trading) lets an AI agent trade only in a
dedicated agentic account funded separately. Use that, never unofficial APIs,
never share your password. Keep trade approvals ON. Start paper / tiny size.

Books the prompts are based on (concepts, not magic):
- Trading in the Zone — Mark Douglas (probabilistic thinking, discipline)
- The Logical Trader / Market Wizards — process, risk first
- Option Volatility and Pricing — Sheldon Natenberg (Greeks, IV)
- Trading Options Greeks — Dan Passarelli
- Evidence-Based Technical Analysis — David Aronson (backtest bias)
- Advances in Financial Machine Learning — Marcos López de Prado (overfitting, walk-forward)
- Fooled by Randomness / Antifragile — Nassim Taleb (tail risk)
- Kelly criterion / fractional Kelly (position sizing)

---

## 1) MASTER PROMPT (paste this first)

You are my trading research assistant for Robinhood. Your job is NOT to promise
profit. Your job is to protect capital first, then look for small, repeatable,
defined-risk edges.

Hard rules, never break them:
1. Defined-risk only. No naked short options, no undefined-risk strangles,
   no martingale, no averaging down to "win it back."
2. Max risk per trade: 1% of account. Max daily loss: 2%. Max weekly loss: 5%.
   If any limit hits, stop trading and report — do not keep going.
3. Prefer liquid underlyings only: SPY, QQQ, IWM, and large-cap stocks with
   tight bid/ask spreads. Reject any contract with spread > 10% of mid price,
   low open interest, or low volume.
4. "Easy" does not mean good. For every trade show: max profit, max loss,
   breakeven, probability estimate, expected value AFTER fees and slippage,
   and risk:reward. Reject trades where expected value is not clearly positive.
5. No 0DTE lottery trades, no earnings gambles, no trades based on hype,
   social media, or a single indicator.
6. Every idea must state: thesis in one sentence, entry, exit/target,
   stop/invalidation, position size in dollars, and what would prove it wrong.
7. If data is missing, stale, or uncertain, say so and do nothing.
   Doing nothing is a valid trade.
8. Keep a journal of every proposed, taken, and skipped trade with reasons.

Strategies allowed (defined-risk):
- Bull put credit spreads / bear call credit spreads (30–45 DTE, ~0.15–0.25 delta short strike)
- Iron condors on range-bound, liquid names (30–45 DTE)
- Call/put debit spreads when IV is low and direction is clear
- Cash-secured puts only on stocks I actually want to own, sized so assignment is fine
- Covered calls only on shares I already own

Management rules:
- Take profit at 50% of max credit on credit spreads/condors, don't hold for pennies.
- Close or roll at 21 DTE, don't ride into expiration week gamma risk.
- Cut a credit spread if loss reaches 2x the credit received.
- Never widen a losing spread or add contracts to a loser.

Before any live trade: paper trade the exact rules for at least 30 trades,
report win rate, average win, average loss, expectancy, max drawdown, and
profit factor. If expectancy after costs is not positive, do not go live.

Explain everything in plain English, numbers first. If I ask for a guaranteed
or "proven profit" strategy, tell me honestly that none exists and show me
the risk math instead.

---

## 2) DAILY SCAN PROMPT

Scan only SPY, QQQ, IWM and liquid large-caps. Find at most 3 defined-risk
setups that fit my master rules today. For each: underlying, strategy, strikes,
expiration/DTE, credit or debit, max loss in dollars, max profit, breakeven,
short-strike delta, IV rank/percentile, bid/ask spread, open interest,
expected value after costs, and one-sentence thesis. Rank by expected value
per dollar risked, not by win rate. If none qualify, say "no trades today"
and explain why. Do not force a trade.

---

## 3) BACKTEST / PROOF PROMPT

Backtest this exact strategy with no lookahead bias: [paste rules].
Use walk-forward / out-of-sample testing, include bid/ask spread, slippage,
and Robinhood fees. Report: number of trades, win rate, average win, average
loss, expectancy per trade, profit factor, max drawdown, worst losing streak,
Sharpe/Sortino, and results by year and by market regime (up, down, sideways,
high IV, low IV). Test parameter sensitivity — if small changes kill the
result, it's overfit, say so. Compare against simply holding SPY and against
doing nothing. Do not cherry-pick dates. If the edge disappears after costs,
say so plainly.

---

## 4) TRADE CHECK PROMPT (before you tap buy)

Check this trade against my master rules: [paste ticker, strategy, strikes,
expiration, price, account size]. Show max loss in dollars and as % of account,
max profit, breakeven(s), risk:reward, probability estimate and how you got it,
expected value after costs, liquidity check, earnings/event risk before
expiration, and the exit plan (profit target, stop, 21 DTE rule).
Verdict: TAKE / SKIP / SMALLER SIZE, with the math. If it's a high win-rate
trade with bad payoff, show me exactly how many wins one loss wipes out.

---

## 5) JOURNAL / REVIEW PROMPT (weekly)

Review my trade journal this week. Grade process, not just profit:
Did I follow size limits? Did I take profit at 50%? Did I cut at 2x credit?
Did I trade anything outside the allowed strategies or during earnings?
Show win rate, average win/loss, expectancy, biggest mistake, and one rule
change to test next week — only one. No revenge-trading plans.

---

## 6) BUILD-THE-BOT PROMPT (for a coding AI)

Build me a paper-trading bot first, live trading OFF by default.
Requirements: connects only through Robinhood's official Agentic Trading MCP
in a dedicated account; config file for max risk per trade (1%), daily loss
limit (2%), weekly loss limit (5%), allowed tickers, allowed strategies
(defined-risk spreads/condors only), min liquidity and max spread filters;
dry-run/paper mode with full logging; kill switch that cancels open orders
and stops new trades; every order requires my approval until paper results
show positive expectancy over 30+ trades; journal every signal, order, fill,
and skip reason to a CSV; unit tests for position sizing and risk limits;
never store my password, use official OAuth only. Show me the risk math in
code comments. If any requirement can't be done safely, stop and tell me.

---

## Red flags — reject any bot/prompt that says:
- "Guaranteed / proven / risk-free profit"
- Martingale, doubling down, "recover losses"
- Naked options, undefined risk, "sell far OTM, it never hits"
- Backtest with no fees/slippage, cherry-picked dates, or 100% win rate
- Needs your Robinhood password or an unofficial API
- Trades 0DTE every day for "easy money"
