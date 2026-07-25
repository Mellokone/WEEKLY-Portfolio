# Development Timeline

4 months, solo, from a curiosity experiment to production.

**Day 1** — Tried building a simple margin calculator with an AI coding assistant. It worked on the first try. Kept playing.

**Week 2** — The idea shifted toward a trading journal — a genuinely underserved niche, especially for a Ukrainian-speaking trader.

**Month 1**
- Found that EUR/USD's average daily volatility sits around 0.5%, wrote an indicator around it, wired up a strategy — it worked.
- A cluster-bot approach was planned first, then rejected after research showed the risk was too high. Not every idea that works on paper deserves real money.

**Month 2**
- TradingView's webhook didn't fit the cost and rate limits needed — replaced with an in-house webhook, charts, and indicator engine.
- Iteration on indicators, strategy shape, and filters; backtests started showing the first consistently positive results.

**Month 3**
- Started checking parity between backtest and live — DRY was born: a mode that simulates real trading with real prices and no real money.
- One bot on one pair couldn't deliver a stable result. Moved to several bots across different pairs and separate accounts.
- Monitoring each bot separately in a browser tab became impractical — the idea for a Telegram Mini App came from that friction, not from a feature checklist.

**Month 4**
- Stepped back and asked: what makes this bot better than hundreds of others? Does it actually have an edge, or does it just look like one?
- That question is answered in [Engineering Decisions](ENGINEERING_DECISIONS.md) — walk-forward validation, segment verification, and Monte Carlo re-sampling exist specifically because "it worked in my backtest" isn't good enough evidence on its own.

**In production since March 2026.**
