# Tech Stack

A deliberate choice for this task, not a default: zero frameworks, zero build step. The trade-off is explained in [Engineering Decisions](ENGINEERING_DECISIONS.md#5-zero-build-step-on-purpose) — the short version is that for a trading bot, iteration speed on production fixes mattered more than framework ergonomics.

| Layer | Choice |
|---|---|
| Frontend | JavaScript (Vanilla), HTML/CSS |
| Backend | Firebase — Cloud Functions v2, Firestore, Auth |
| Bot interface | Telegram Bot API, Telegram Mini Apps |
| Charts | Custom-built (previously TradingView — replaced, see below) |
| Exchanges | Bybit, Binance, BingX (REST) |
| Rendering | Canvas, WebGL2 |
| Testing | `node:test` — 49 automated tests |
| Version control | Git |

## Why not TradingView

The project initially used TradingView's webhook to drive the bot. It didn't fit: high cost and rate limits at the volume this needed. The webhook, charts, and indicator engine were rebuilt in-house — no per-signal pricing, no external rate limits, full control over execution timing.

## Why not a frontend framework

Same reasoning as the build step: this is a tool that needs to be fixed in production quickly, not a large team-scaled UI. The patterns a framework would enforce — modules, separation of concerns, tested logic — are still there; they're just not mediated by a compile step.
