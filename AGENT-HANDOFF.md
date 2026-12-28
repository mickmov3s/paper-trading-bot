# Agent Handoff — Paper Trading Bot

Permanent record. Do not delete. Update in the same commit as any change.

## Current state (2026-12-28)
- Paper Trading Bot app live in Muse: $10,000 simulated, no live orders, no Robinhood login.
- Scans SPY/QQQ/IWM/GLD weekdays ~11am ET. Defined-risk credit spreads / iron condors only.
- Risk: ~1% per trade, 2% daily loss stop, exits 50% TP / 2x-credit stop / 21 DTE.
- Journal with 30-trade proof gate + expectancy tracking. Prompt pack + Robinhood checklist in app.
- Model backtest ~1 year: negative expectancy, displayed honestly.
- Credits are model estimates off real underlying prices, not Robinhood quotes.
- Daily weekday report ~9:35am America/Denver set 2026-12-28 at Mike's request: run bot, report, learn from wins/losses, one tweak max, no overfitting.
- PERFECTING-PROMPTS.md (12 prompts) and SERVER-PROMPTS.md (15 server prompts: real chain data, IV rank, scanner, risk engine, journal DB, backtester v2, alerts, security) added 2026-12-28.

## Hard rules
- Paper only until 30+ trades show positive expectancy after costs. Live trading not approved by Mike.
- No credentials, passwords, API keys, or account numbers in this repo, ever.
- No naked/undefined-risk strategies, no martingale, no guaranteed-profit claims.
- Before changing rules/strategy, read README.md, RULES.md, PROMPTS.md and this file. Claim work, ship, update this file.
