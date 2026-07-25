# Product Vision

## The goal

Not a casino, not a hype product. The goal was a trading system that could become a predictable, recurring source of income — the market as the source, not the promise of a jackpot.

## The core belief

Most retail trading tools optimize for excitement: bigger positions, more signals, louder notifications. WEEKLY optimizes for the opposite — a small, boring edge that survives contact with real markets, verified the same way a backtest is verified: with numbers, not conviction.

That shows up as a deliberate set of constraints:

- **A portfolio of experiments, not a jackpot.** Multiple bots on multiple pairs, each sized small, rather than one large bet on one strategy.
- **Small capital targets setups that funds ignore.** The strategy is deliberately shaped around a niche too small for institutional capital to bother with.
- **DRY tells the truth, not the backtest.** A backtest can lie by construction. A live-priced, zero-risk simulation mode exists specifically to catch that before real money does.

## Why a journal, why a bot, why a Mini App

The project didn't start as "build a trading bot." It started as a trading journal — a place where a trader sees their discipline in numbers, not feelings. That's a genuinely underserved niche: there aren't many trading journals in the world, and fewer still built for a Ukrainian-speaking trader.

The bot came from wanting the journal to fill itself. The Mini App came from not wanting to open four browser tabs to check on four bots.

## Honesty about the limits

This isn't a money machine, and edge decays — that's the law, not a caveat. The hardest part of this project wasn't writing a bot; it was building a system that avoids overfitting itself into a strategy that only ever worked on one slice of history. See [Engineering Decisions](ENGINEERING_DECISIONS.md) for how that's enforced.
