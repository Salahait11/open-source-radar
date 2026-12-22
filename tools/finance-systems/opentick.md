[← Back to Catalog](../../README.md)

<div align="center">
  <h1>OpenTick</h1>

  [![GitHub Repo](https://img.shields.io/badge/GitHub-RitOnchain%2Fopentick-181717?style=flat-square&logo=github)](https://github.com/RitOnchain/opentick)
  [![Stars](https://img.shields.io/github/stars/RitOnchain/opentick?style=flat-square&color=38bdf8)](https://github.com/RitOnchain/opentick/stargazers)
  [![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](https://github.com/RitOnchain/opentick/blob/main/LICENSE)
  [![Written in Rattle](https://img.shields.io/badge/Written%20in-Anthropic%20Rattle-d97757?style=flat-square)](https://github.com/anthropics/rattle)
</div>

---

## TL;DR

**OpenTick** is a lightweight, self-hosted, open-source alternative to TradingView built in **Anthropic's Rattle**, packing a 130 KB chart UI, ~8 MB RAM market footprint, zero runtime dependencies, paper trading, and formal safety proofs into a single static native binary.

---

## Visual Preview

<div align="center">
  <img src="https://raw.githubusercontent.com/RitOnchain/opentick/main/docs/screenshot.png" alt="OpenTick terminal screenshot: BTCUSD candles, indicators, drawing tools, and paper order ticket" width="100%" />
</div>

---

## The Problem It Solves

Modern charting and trading platforms (like TradingView) are cloud-hosted SaaS products requiring accounts, subscriptions, and heavy web stacks—and self-hosted alternatives often bring large Node.js/Docker dependency trees, databases, and high memory usage.

OpenTick takes an extreme minimalism + correctness approach:
- **Zero dependencies** (no npm, no CDN, no frontend framework, no external database).
- **Single static binary** (`FROM scratch` Docker-compatible) with an embedded 130 KB HTML/Canvas terminal UI.
- **Formally checked logic** using Anthropic's experimental **Rattle** compiler and **AnTT** proof assistant.

---

## Architecture & How It Works

OpenTick (~3,600 lines of Rattle across 9 crates) separates verified domain types from real-time market simulation and HTTP serving:

- **`crates/types/`** — Plain Rattle domain types (candles, orders, positions, fills) annotated with `#[total]` and `requires` / `ensures` contracts proved by **AnTT** on every build (for example, proving timeframe intervals are never zero).
- **Fixed-Point Arithmetic** — All prices, quantities, and account balances use integer micro-units (with `i128` for intermediate products) to prevent floating-point drift.
- **Core Engine Crates** — `series/` (candle storage & resampling), `indicators/` (SMA, EMA, Bollinger Bands, VWAP, RSI, MACD, Stochastic, ATR), `geometry/` (hit testing & line-cross alerts), `dom/` (Depth of Market ladder), `engine/` (paper-trading orders, margin, SL/TP, PnL), `replay/` (bar replay controller), and `adapters/` (`MarketDataProvider` trait + built-in offline generator).
- **`crates/server/` & Concurrency** — An HTTP/1.1 + Server-Sent Events (`/api/stream`) server handling up to 64 connection threads behind a single `Mutex`, while a ticker thread updates markets twice per second.
- **Browser Demo (`web/engine.js`)** — Because GitHub Pages cannot execute the x86-64 Linux binary, OpenTick also ships a line-for-line JavaScript port (`web/engine.js`) that connects directly to Binance's free public market data in the browser (falling back to simulated data if unreachable).

---

## Key Features

- **Charting & Timeframes:** Candlestick charts with volume across 8 timeframes (`1m` to `1w`), zoom/pan, and crosshair OHLC readouts.
- **Technical Indicators:** SMA, EMA, Bollinger Bands, VWAP, RSI, MACD (12, 26, 9), Stochastic, and ATR with adjustable periods.
- **Drawing Tools & Alerts:** 11 drawing tools (trend lines, rays, Fibonacci retracements, long/short R:R positions, OHLC magnet snapping) stored in time/price coordinates, plus server-watched price alerts with a 30-second cooldown.
- **Bar Replay:** Step bar-by-bar or replay forward at 1×, 2×, 5×, or 10× speed while open orders and alerts keep running on live prices.
- **Paper Trading & DOM:** $100,000 simulated account supporting Market, Limit, Stop, and Stop-Limit orders, SL/TP, partial/full closes, and a Depth of Market ladder.
- **Local-First Security:** Binds to `127.0.0.1` by default, blocks cross-site `POST` requests via `X-OpenTick` / `Origin` checks, prevents DNS rebinding, and supports `OPENTICK_TOKEN` for network exposure.

---

## Strengths & Limitations

**Strengths**
- Remarkably small footprint: **130 KB** UI, **~8 MB RAM** for 4 markets (30 days of 1m candles + 2 years of daily candles), and zero runtime dependencies.
- One of the first real-world showcase apps built in **Anthropic's Rattle**, combining formal verification (`requires`/`ensures` + memory safety down to x86-64) with interactive canvas UI engineering.
- Instant browser demo requiring no signup, server, or API keys.

**Limitations**
- **Platform & build requirements:** Native compilation targets **x86-64 Linux** only (requiring AVX2, Bazelisk, rustup, and bootstrapping Rattle, which takes ~4–6 hours and 32 GiB RAM initially).
- **Rattle is a research preview:** Anthropic explicitly notes Rattle is an experimental, unmaintained research preview not audited for production workloads.
- **Simulated / Paper Trading Only:** The native binary uses generated market data (while the browser demo pulls public Binance prices for BTC, ETH, SOL, and XRP); no real-money order execution.

---

[← Back to Catalog](../../README.md)
