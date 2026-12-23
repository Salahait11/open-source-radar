[← Back to Catalog](../../README.md)

<div align="center">
  <img src="https://raw.githubusercontent.com/HKUDS/Vibe-Trading/main/assets/icon.png" alt="Vibe-Trading logo" width="110" />

  <h1>Vibe-Trading</h1>

  [![GitHub Repo](https://img.shields.io/badge/GitHub-HKUDS%2FVibe--Trading-181717?style=flat-square&logo=github)](https://github.com/HKUDS/Vibe-Trading)
  [![Stars](https://img.shields.io/github/stars/HKUDS/Vibe-Trading?style=flat-square&color=38bdf8)](https://github.com/HKUDS/Vibe-Trading/stargazers)
  [![Paper](https://img.shields.io/badge/Paper-arXiv%3A2611.24845-b31b1b?style=flat-square)](https://arxiv.org/abs/2611.24845)
  [![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](https://github.com/HKUDS/Vibe-Trading/blob/main/LICENSE)
  [![Stack: Python + FastAPI + React](https://img.shields.io/badge/Stack-Python%203.11%2B%20%7C%20FastAPI%20%7C%20React%2019-818cf8?style=flat-square)](https://github.com/HKUDS/Vibe-Trading)
</div>

---

## TL;DR

**Vibe-Trading** (by HKUDS) is an agent-native personal financial research, quantitative backtesting, and portfolio trading workspace—installable with `pip install vibe-trading-ai` and accessible via CLI, React web UI, REST API, and an MCP server.

---

## Visual Preview

<div align="center">
  <table>
    <tr>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/HKUDS/Vibe-Trading/main/assets/feature-market-research-card.svg" alt="Market Research" width="100%" />
      </td>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/HKUDS/Vibe-Trading/main/assets/feature-research-teams-card.svg" alt="Research Teams" width="100%" />
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/HKUDS/Vibe-Trading/main/assets/feature-quant-lab-card.svg" alt="Quant Lab" width="100%" />
      </td>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/HKUDS/Vibe-Trading/main/assets/feature-trading-portfolio-card.svg" alt="Trading and Portfolio" width="100%" />
      </td>
    </tr>
  </table>
</div>

---

## The Problem It Solves

Quantitative research and personal investing usually require stitching together separate tools for market data feeds, SEC filings, factor benchmarking, options pricing, backtesting, trade journaling, and broker APIs—while generic LLM chatbots lack verified data pipelines, backtest ledgers, and safety boundaries.

Vibe-Trading unifies these workflows around **evidence-grounded runs**, reproducible backtests, and strict separation between research, paper simulation, and user-authorized broker mandates.

---

## Architecture & How It Works

Vibe-Trading runs as a **Python 3.11+ / FastAPI backend** paired with a **React 19 web frontend**, an interactive CLI (`vibe-trading`), a Docker stack, and an **MCP server** (`vibe-trading-mcp`):

- **Agent Kernel & On-Demand Tools (`agent/`):** Each session is persisted as a replayable `thread.jsonl` with context compaction, cross-session project/thesis memory (`~/.vibe-trading/projects/`, `~/.vibe-trading/memory/`), and lazy tool loading (`load_tools`).
- **OS Confinement:** Generated backtest code and multi-agent **Desk** shells execute under OS sandboxing (**Seatbelt** on macOS; **bubblewrap / Landlock** on Linux) so generated scripts cannot access runtime roots or credentials.
- **Unified Market-Data Gateway:** Supports **25 data sources** with market-aware fallback chains (Yahoo Finance, Sina, Tencent, Eastmoney, OKX, Binance, CCXT, AKShare, local CSV/Parquet/DuckDB) plus shared caching and OHLC sanity checks.
- **Four Core Pillars:**
  1. **Market Research:** SEC EDGAR filings (10-K, 8-K, 13F), DCF & peer comps valuations, arXiv/OpenAlex paper search, and document analysis.
  2. **Quant Lab:** **Alpha Zoo** (478 alphas across Qlib, Alpha101, GTJA191, academic & fundamental libraries), walk-forward & cost-sensitivity backtests, **Options Lab** (QuantLib payoffs, Greeks, IV surfaces), and **Risk X-Ray** (drawdown episodes, VaR/ES, Brinson attribution).
  3. **Research Teams (`Desk`):** 31 preset multi-agent committees (bull–bear reviews, quant desks) and scheduled briefs sent to Slack, Telegram, Discord, or email.
  4. **Trading & Portfolio:** **20 broker connectors** (Alpaca, Binance, IBKR, Robinhood, eToro, Futu, OKX, Tiger, Zerodha, MT5, OpenAlgo, etc.) split into Read / Sim / Live profiles, **Paper Trading**, and **Shadow Account** (replaying your real trade journal against rule-based strategies).

---

## Key Features

- **Natural-Language to Audited Backtest:** Ask in plain English (`vibe-trading run -p "..."`), inspect exact equity curves, fills, slippage, and benchmark comparisons.
- **Zero-Halt Safety Controls:** Broker trading is strictly opt-in under user-defined symbol, order, and exposure limits with an instant kill switch.
- **Multiple Interfaces:** Interactive CLI, Web UI (`http://localhost:8899`), REST API (`/sessions`, `/runs`), and stdio **MCP plugin** (`vibe-trading-mcp`) for Claude Desktop and other MCP clients.

---

## Strengths & Limitations

**Strengths**
- Remarkably comprehensive open-source quant & financial research suite (**MIT License**), spanning data loaders, 478 benchmarked alphas, options modeling, and multi-agent workflows.
- Thoughtful engineering safeguards: replayable `thread.jsonl` traces, OS-level sandboxing for generated code, and read-only vs. mandate-gated broker profiles.

**Limitations**
- **Not investment advice & experimental live execution:** The authors explicitly warn that broker-trading capabilities are experimental and unverified against real accounts—use strictly at your own risk.
- Large, fast-moving codebase with many optional market-data and broker dependencies to configure depending on target regions/assets.

---

[← Back to Catalog](../../README.md)
