# Open Source Radar

A curated, living library of interesting open-source tools, frameworks, and research projects — explained clearly for developers, builders, and curious minds.

Each entry includes a plain-English breakdown of **what the tool does**, **the problem it solves**, **how it works under the hood**, **key features**, and **strengths & limitations**.

---

## Table of Contents

- [Catalog Overview](#catalog-overview)
- [Categories](#categories)
  - [AI Agents & Desktop Automation](#ai-agents--desktop-automation)
  - [AI Safety & Red-Teaming](#ai-safety--red-teaming)
  - [Finance, Trading & Systems](#finance-trading--systems)
  - [Performance & Core Libraries](#performance--core-libraries)
  - [Search & Data Infrastructure](#search--data-infrastructure)
- [How Entries Are Structured](#how-entries-are-structured)
- [License](#license)

---

## Catalog Overview

| Tool | Category | Primary Stack | License | Guide |
| :--- | :--- | :--- | :--- | :--- |
| **[Freefall](https://github.com/walidboulanouar/freefall)** | AI Agents & Desktop Automation | Swift / SwiftUI, Python | MIT | [Read guide](./tools/freefall.md) |
| **[JailbreakSkill](https://github.com/BattleWen/JailbreakSkill)** | AI Safety & Red-Teaming | Python 3.11+ | Research / Open Source | [Read guide](./tools/jailbreakskill.md) |
| **[Meilisearch](https://github.com/meilisearch/meilisearch)** | Search & Data Infrastructure | Rust (LMDB / `heed`) | MIT (core) | [Read guide](./tools/meilisearch.md) |
| **[OpenTick](https://github.com/RitOnchain/opentick)** | Finance, Trading & Systems | Anthropic Rattle, HTML/Canvas | MIT | [Read guide](./tools/opentick.md) |
| **[simdjson](https://github.com/simdjson/simdjson)** | Performance & Core Libraries | C++ (SIMD, single-header) | Apache-2.0 / MIT | [Read guide](./tools/simdjson.md) |

---

## Categories

### AI Agents & Desktop Automation

- **[Freefall](https://github.com/walidboulanouar/freefall)** — Model-agnostic, voice- and screen-driven desktop agent (built primarily for macOS with early Windows/Linux builds) that combines native OS accessibility trees, ScreenCaptureKit streaming, and local or cloud LLMs. → [Detailed guide](./tools/freefall.md)

### AI Safety & Red-Teaming

- **[JailbreakSkill](https://github.com/BattleWen/JailbreakSkill)** — Research framework accompanying *"JailbreakSkill: Scaling Automated Red-Teaming with Reusable and Ever-Evolving Skills"*. Packages LLM robustness tests as modular, evolving `SKILL.md` capabilities using a closed-loop workflow. → [Detailed guide](./tools/jailbreakskill.md)

### Finance, Trading & Systems

- **[OpenTick](https://github.com/RitOnchain/opentick)** — Lightweight, self-hosted, open-source TradingView alternative written in Anthropic's Rattle: 130 KB UI, ~8 MB RAM footprint, zero dependencies, paper trading, bar replay, and formally verified domain types. → [Detailed guide](./tools/opentick.md)

### Performance & Core Libraries

- **[simdjson](https://github.com/simdjson/simdjson)** — Peer-reviewed C++ JSON parser and serializer leveraging SIMD microparallelism and an On-Demand API to process gigabytes of JSON per second; powers Node.js, ClickHouse, Meta Velox, Milvus, and Apache Arrow. → [Detailed guide](./tools/simdjson.md)

### Search & Data Infrastructure

- **[Meilisearch](https://github.com/meilisearch/meilisearch)** — Lightning-fast search engine API written in Rust delivering typo-tolerant keyword search and AI-powered hybrid (keyword + semantic vector) search in a single lightweight binary. → [Detailed guide](./tools/meilisearch.md)

---

## How Entries Are Structured

Every tool in [`tools/`](./tools) follows a consistent template so you can evaluate a project in under two minutes:
1. **TL;DR** — One-sentence summary
2. **The Problem It Solves** — Why this project exists
3. **Architecture & How It Works** — Core components and technical design
4. **Key Features** — What stands out
5. **Strengths & Limitations** — When to use it (and when not to)
6. **Getting Started / Repository Layout** — Quick overview for exploring the repo

Contributions and suggestions are welcome — see [CONTRIBUTING.md](./CONTRIBUTING.md).

---

## License

This curated documentation repository is licensed under the [MIT License](./LICENSE). Individual open-source projects linked here retain their own respective licenses.
