# Engineering Decisions

Five decisions that shaped the system, in the order they mattered.

## 1. Backtest↔live parity is the #1 rule, not a nice-to-have

Any logic added to the backtest has to be ported to the live path, in the same shared module — not reimplemented. The two environments import the same `trading-engine.js` and `signal-filter.js`, pinned by 49 automated tests. A red test blocks deployment.

This exists because divergence is silent by default: a filter that only ran in the backtest once let live take every signal the backtest had rejected, for no error and no warning — just a live P&L that quietly didn't match the simulation.

## 2. A config only reaches LIVE after it clears everything

```
AUTO+ → CANDIDATES → WALK-FORWARD → VALIDATED → VERIFY SEGMENTS → ● LIVE READY
```

Four separate questions, each a different way a good-looking backtest can lie:

- **Coordinate Descent** — which parameter set performs best, searched across the parameter space
- **Walk-Forward** — is the search itself overfit? Optimize on the past, test on the unseen
- **Verify Segments** — always, or one lucky month? The pass bar is a majority of segments profitable, not one aggregate number
- **Monte Carlo** — 500 block-bootstrap reshuffles of the trade sequence, because a single historical trade order is one sample out of many the market could have produced, and losing streaks are what actually kill accounts, not average returns

None of this replaces judgment — it exists to catch the specific ways a backtest deceives its author before real money finds out.

## 3. The most expensive bug

A position sat open for 7 hours because the only stop-loss protection lived inside the bot's own script — not on the exchange. The browser (monitor-only by design) was offline, so nothing watched the price move against the position, and the trade was eventually closed by hand at a loss.

The fix: a hard stop-loss now gets pushed to the exchange itself on every open or add. It works even if the browser and the server are both down — because the failure mode that mattered wasn't "the strategy was wrong," it was "nothing was watching."

The lesson generalized: a safety net has to survive the failure of everything it's supposed to be a backup for, including the code that's supposed to be managing risk in the first place.

## 4. Cost control is an engineering responsibility, not an afterthought

Running a cron-driven bot every minute across multiple accounts is cheap right up until it isn't. A test bot silently drifted into a billed execution path through a missing config fallback — traced and closed after cloud costs spiked. Production infrastructure gets watched the same way trading performance does: with real numbers, not the assumption that "it's just a small bot."

## 5. Zero build step, on purpose

No framework, no transpilation, no build pipeline. Edit a file, the server serves it a second later. For a trading bot, where every minute of downtime costs money, that mattered more than framework convenience — the same patterns (modules, tests, layered separation) exist underneath, just without a build step sitting between a fix and production.
