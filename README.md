# Paper Trading Bot

Paper-trading bot for Robinhood defined-risk options. **Simulated only — no live orders, no Robinhood login, no credentials in this repo, ever.**

## Goal
Little-loss first, profit second. No strategy here is proven to profit.
High win-rate ("easy") contracts can still lose money when one loss wipes out many small wins.
The paper journal decides: 30+ trades, positive expectancy after fees/slippage, or it does not go live.

## Rules (hard)
- Defined-risk only: credit spreads / iron condors. No naked options, no martingale, no averaging down.
- Max risk 1% of account per trade. Daily loss stop 2%. Weekly loss stop 5%.
- Liquid underlyings only (SPY/QQQ/IWM/GLD to start). Reject wide bid/ask, low open interest/volume.
- 30–45 DTE, short strike ~0.15–0.25 delta. No 0DTE, no earnings gambles.
- Take profit at 50% of max credit. Cut at 2x credit lost. Close/roll at 21 DTE.
- Every trade logged with thesis, entry, exit, max loss, and result.

## Files
- `PROMPTS.md` — master / scan / backtest / trade-check / journal / build prompts
- `RULES.md` — risk rules in one page
- `AGENT-HANDOFF.md` — coordination record for agents working on this repo
- `journal.csv` — paper trade journal template

## Status
- Paper app built in Muse (Paper Trading Bot space), $10,000 simulated account.
- Weekday scan ~11am ET for SPY/QQQ/IWM/GLD defined-risk setups.
- Model backtest (~1 year) currently negative expectancy — shown honestly, not tuned away.
- Live trading: NOT approved. Robinhood Agentic Trading only if/when paper proof passes, dedicated account, approvals on.
