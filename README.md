# WEEKLY

**Trading Automation Ecosystem** — a solo-built algorithmic trading bot, journal, and Telegram Mini App.

[**View Portfolio →**](https://mellokone.github.io/WEEKLY-Portfolio/) · [Architecture](docs/ARCHITECTURE.md) · [Product Vision](docs/PRODUCT_VISION.md) · [Engineering Decisions](docs/ENGINEERING_DECISIONS.md) · [Tech Stack](docs/TECH_STACK.md) · [Development Timeline](docs/DEVELOPMENT_TIMELINE.md) · [Roadmap](docs/ROADMAP.md)

---

## What this is

WEEKLY is a trading automation ecosystem built solo, end to end — product design, backend, trading engine, and infrastructure. It's not one app but three surfaces sharing one decision engine:

- **Bot** — automated execution across multiple exchange accounts
- **Journal** — a trader's analytics dashboard (win rate, PnL, strategy stats)
- **Mini App** — a Telegram-native control surface for every bot

Built in 4 months, in production since March 2026.

## What this repository is (and isn't)

This is the **public-facing portfolio and documentation** for the project — the case study, architecture overview, screenshots, and the reasoning behind the engineering decisions.

It does **not** contain the trading strategy, scoring formulas, risk parameters, exchange credentials, or backend source. That code stays in a private repository. What's public here is deliberately limited to what a reader needs to evaluate the engineering and product thinking — not what they'd need to run the strategy themselves.

## Quick facts

| | |
|---|---|
| Timeline | 4 months, solo |
| Surfaces | 3 (Bot, Journal, Mini App) |
| Automated tests | 49 |
| Exchange integrations | 3 (Bybit, Binance, BingX) |
| Stack | Vanilla JS, Firebase (Cloud Functions v2, Firestore), Telegram Bot API |

See the [full portfolio](https://mellokone.github.io/WEEKLY-Portfolio/) for the complete walkthrough — idea, strategy, backtest↔live parity, the most expensive bug, and how it all fits together.

## Contact

**Skorobagatko Oleksander**
Telegram — [@Mellok](https://t.me/Mellok) · [LinkedIn](https://www.linkedin.com/in/skorobagatko/) · mellokone@gmail.com
