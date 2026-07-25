# Architecture

## One decision flow, seven layers

```
Exchange           market data & orders
   │
Trading Engine      decision engine
   │
Position Manager    position lifecycle
   │
Journal             analytics
   │
Firebase            state & sync
   │
Telegram Bot        alerts & control
   │
Mini App            interface
```

The same decision code drives every surface. There is one trading-engine implementation, imported by both the browser and the server — not two implementations that quietly drift apart over time.

## Surfaces

| Surface | File | Role |
|---|---|---|
| Journal | `index.html` | Trade history, PnL, win rate, strategy stats |
| Bot console | `bot.html` | Bot configuration and monitoring (monitor-only — see below) |
| Mini App | `m.html` | Telegram-native control for every bot on one screen |
| Easter egg | `game.html` / `demo.html` | A hidden Breakout game and demoscene, unlocked from the logo |

```
public/
├── index.html   journal
├── bot.html     bot console
├── m.html       Mini App
├── game.html    game
└── demo.html    easter egg

functions/
├── scalp_indicator.mjs
└── shared/
    ├── trading-engine.js
    └── signal-filter.js
```

## Server vs. browser

The browser (`bot.html`) is monitor-only — it displays state and sends commands, but the actual trading logic runs server-side on a scheduled cron tick. This matters: a browser tab left open (or closed) does not change whether the bot is trading. It's the reason a hard stop-loss lives on the exchange itself rather than in client-side script — see [Engineering Decisions](ENGINEERING_DECISIONS.md#the-most-expensive-bug).

## Backtest → DRY → LIVE

Every configuration change passes through three environments before it's trusted with real money:

```
BACKTEST            the formula, on history
   │
DRY                  real prices, fake money
   │
LIVE                 real trades
```

Each step must reproduce the one before it. A gap between DRY and LIVE is treated as a bug in the code, not "that's just the market" — see [Engineering Decisions](ENGINEERING_DECISIONS.md) for how that parity is enforced and what happens when it breaks.

## Telegram-based authorization

There are 4 bots running across 4 separate Firebase projects, so a conventional login doesn't fit cleanly. Instead:

1. **One-time linking code.** The web app generates a short-lived, owner-only code. A `/register` command in the Telegram bot consumes it once and writes a two-way binding between the Telegram chat and the Firebase user.
2. **Signed session verification.** Every Mini App request carries Telegram's own cryptographically signed session data. The server verifies the signature and rejects anything expired before trusting the request — no separate password, no shared secret exposed to the client.

## What's deliberately not documented here

The trading strategy's decision logic, scoring weights, risk-sizing formulas, and exchange credentials are not part of this repository. This document describes the shape of the system, not the values that make it profitable.
