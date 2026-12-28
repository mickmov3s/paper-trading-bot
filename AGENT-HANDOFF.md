# Agent Handoff — Paper Trading Bot

Permanent record. Do not delete. Update in the same commit as any change.

## Current state (2026-12-28)
- Paper Trading Bot app live in Muse: $10,000 simulated, no live orders, no Robinhood login.
- Scans SPY/QQQ/IWM/GLD weekdays ~11am ET. Defined-risk credit spreads / iron condors only.
- Risk: ~1% per trade, 2% daily loss stop, exits 50% TP / 2x-credit stop / 21 DTE.
- Journal with 30-trade proof gate + expectancy tracking. Prompt pack + Robinhood checklist in app.
- Model backtest ~1 year: negative expectancy, displayed honestly.
- Credits are model estimates off real underlying prices, not Robinhood quotes.

## Hard rules
- Paper only until 30+ trades show positive expectancy after costs. Live trading not approved by Mike.
- No credentials, passwords, API keys, or account numbers in this repo, ever.
- No naked/undefined-risk strategies, no martingale, no guaranteed-profit claims.
- Before changing rules/strategy, read README.md, RULES.md, PROMPTS.md and this file. Claim work, ship, update this file.
