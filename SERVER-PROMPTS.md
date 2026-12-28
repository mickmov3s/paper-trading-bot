# Server Prompts — Make The Stocks Lab Better

Copy-paste prompts for building/upgrading the server behind the Paper Trading
Bot. Use one at a time, in order. Paper only. No Robinhood login, no live
orders, no credentials in code or repo — secrets live in environment
variables / secret manager only.

## 1. Server architecture audit
Audit the current paper trading bot server. Map every piece: price feed,
scanner, risk engine, journal storage, scheduler, API endpoints, UI calls.
List single points of failure, stale-data risks, and anything that can
double-open a trade. Output: diagram in text, top 5 fixes ranked by impact,
no code changes yet.

## 2. Real options chain data
Replace model-estimated credits with real options chain quotes for
SPY/QQQ/IWM/GLD: bid/ask/mid per leg, open interest, volume, IV, greeks,
expiry, strike. Reject any leg with spread over 10% of mid, open interest
under 500, or volume under 50. Store the quote snapshot with every trade so
results can be audited later. If chain data is stale or missing, scan does
nothing and says why — never trade on guessed prices.

## 3. Real IV rank / IV percentile
Compute true IV rank and IV percentile from at least 1 year of daily IV
history per ticker, not a proxy. Show IV, IV rank, IV percentile, and
historical volatility side by side. Gate premium selling on IV rank 30+
(configurable) and log the values at entry for every trade, taken or skipped.

## 4. Scanner service (scheduled, idempotent)
Build a server-side scanner that runs weekdays at set times (e.g. 10:00,
11:00, 14:00 ET), is idempotent (same run twice = same result, never a
duplicate trade), respects max 1 new bot trade/day and max 3 open positions,
and writes every candidate with pass/reject reasons to the journal database.
Include market-calendar awareness: skip weekends, holidays, half days.

## 5. Risk engine as a hard gate
Move all risk rules into one server-side risk engine that no UI or prompt can
bypass: max 1% risk/trade, 2% daily loss stop, 5% weekly loss stop, max
positions, max total open risk (portfolio heat), defined-risk only, no
naked options, no martingale, no averaging down, no widening a loser.
Every rejection returns the exact rule broken. Unit-test every rule.

## 6. Position manager / auto-exits
Server job that marks open paper positions to real chain quotes every
15 minutes during market hours and auto-exits on: 50% of max credit profit,
2x credit loss stop, 21 DTE, or underlying breaching a short strike.
Log exit reason, exit quote snapshot, and slippage assumption (mid minus
25% default). Alert on every exit. Never let a position sit unmarked
overnight without a stale-data flag.

## 7. Journal database + expectancy API
Store every scan candidate, taken trade, skipped trade, and exit in a real
database (not localStorage). API returns: equity curve, win rate, avg
win/loss, expectancy, profit factor, max drawdown, worst streak, and
breakdowns by ticker, strategy, DTE, delta, credit/width, IV rank, trend,
exit reason. Every number reproducible from stored quote snapshots.

## 8. Backtester v2 (walk-forward, honest costs)
Upgrade the backtester: walk-forward windows, out-of-sample test periods,
realistic fills (mid minus 25%/50%), fees per contract, no lookahead bias,
survivorship-safe data. Report expectancy, drawdown, and trade count per
window. If a setting only works in-sample, label it OVERFIT in the output.

## 9. Learning loop (weekly, one tweak)
Weekly server job: analyze closed trades by bucket (ticker, strategy, IV
rank, delta, DTE, exit reason). Only buckets with 10+ trades count as
evidence. Propose at most ONE rule tweak with the math behind it, backtest
it out-of-sample, and wait for Mike's approval before applying. Never
auto-change live rules. Never increase size after wins or losses.

## 10. Alerts that matter
Alert Mike only on: trade opened, trade closed (with P&L + reason), daily
loss stop hit, scanner failure, stale data over 1 hour in market hours,
proof gate reached (30 trades). No noise alerts. Daily summary weekdays
after scan: equity, open risk, closed today, expectancy, trades to 30.

## 11. Dashboard API for the app
Clean REST/JSON endpoints the Paper Trading Bot app consumes: /state,
/scan, /candidates, /positions, /journal, /stats, /backtest, /settings.
Settings changes require confirmation and are versioned + logged (who, when,
old value, new value). Read endpoints fast (<500ms), cached quotes with
visible as-of timestamps.

## 12. Security + secrets
No API keys, passwords, tokens, or account numbers in code, repo, logs, or
prompts. Secrets from environment/secret manager, least-privilege keys
(read-only market data), rotate on exposure. Rate-limit endpoints, validate
all inputs, audit-log every settings change and trade action. Robinhood
connection, if ever added: official Agentic Trading MCP only, dedicated
funded account, approvals on, paper gate passed first.

## 13. Reliability + monitoring
Health endpoint, uptime checks, error alerting, automatic restart, daily
database backup with tested restore. Scanner runs are logged with start,
finish, candidates found, trades opened, errors. A failed scan must be
loud, never silent — silent failure looks like "no setups" and corrupts
the journal evidence.

## 14. Tests before ship
Test suite covering: risk rules, exit rules, idempotent scans, stale-data
rejection, market-closed handling, expectancy math, duplicate-trade
prevention, settings versioning. No server change ships without tests
passing and a changelog entry in AGENT-HANDOFF.md.

## 15. Go-live readiness review (server side)
When paper journal hits 30+ trades: produce a go-live report — expectancy
after realistic costs, profit factor, max drawdown, worst streak, data
quality audit, risk-engine test results, kill-switch test. Default verdict
NOT READY unless every number clears. Live = tiny size, dedicated Robinhood
Agentic account, approvals on, kill switch tested.
