[← Back to Catalog](../../README.md)

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/meilisearch/meilisearch/main/assets/meilisearch-logo-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/meilisearch/meilisearch/main/assets/meilisearch-logo-light.svg" />
    <img src="https://raw.githubusercontent.com/meilisearch/meilisearch/main/assets/meilisearch-logo-light.svg" alt="Meilisearch logo" width="260" />
  </picture>

  <br />

  [![GitHub Repo](https://img.shields.io/badge/GitHub-meilisearch%2Fmeilisearch-181717?style=flat-square&logo=github)](https://github.com/meilisearch/meilisearch)
  [![Stars](https://img.shields.io/github/stars/meilisearch/meilisearch?style=flat-square&color=38bdf8)](https://github.com/meilisearch/meilisearch/stargazers)
  [![License: MIT](https://img.shields.io/badge/License-MIT%20(core)-34d399?style=flat-square)](https://github.com/meilisearch/meilisearch/blob/main/LICENSE)
  [![Language: Rust](https://img.shields.io/badge/Language-Rust-818cf8?style=flat-square&logo=rust)](https://github.com/meilisearch/meilisearch)
</div>

---

## TL;DR

**Meilisearch** is a lightning-fast, open-source search engine API written in Rust that delivers instant typo-tolerant keyword search and AI-powered hybrid (keyword + semantic vector) search out of the box in a single lightweight binary.

---

## Visual Preview

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/meilisearch/meilisearch/main/assets/demo-dark.gif" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/meilisearch/meilisearch/main/assets/demo-light.gif" />
    <img src="https://raw.githubusercontent.com/meilisearch/meilisearch/main/assets/demo-light.gif" alt="Meilisearch instant search demo" width="720" />
  </picture>
</div>

---

## The Problem It Solves

Traditional search engines like Elasticsearch or OpenSearch are built for massive distributed analytics and log aggregation, which often makes them heavy to operate (JVM tuning, cluster management) and complex to configure for user-facing search bars.

Meilisearch focuses on **developer experience and end-user search relevance**: deploy a single binary or Docker container, push JSON documents, and get sub-50ms search-as-you-type results with minimal configuration.

---

## Architecture & How It Works

Meilisearch is built cleanly in **Rust** around modular internal crates:

- **HTTP API Layer (`meilisearch`)** — Handles REST requests, multi-index management, and asynchronous indexing task queues.
- **Core Search Engine (`milli`)** — Manages inverted indexes and executes the configurable relevance ranking pipeline.
- **Multilingual Tokenizer (`Charabia`)** — Performs text analysis and tokenization across diverse writing systems (Latin scripts, Arabic, CJK languages, and more).
- **Embedded Storage (`heed` over LMDB)** — Wraps **LMDB** (Lightning Memory-Mapped Database) in strongly typed Rust bindings for high-speed memory-mapped key-value storage with minimal overhead.

---

## Key Features

- **Typo Tolerance Out of the Box:** Gracefully handles spelling mistakes without requiring complex manual rules.
- **AI-Powered Hybrid Search:** Combines exact keyword matching (ideal for SKUs, product codes, and acronyms) with semantic vector search (ideal for natural-language intent). Supports native embedder integrations (e.g., OpenAI, Mistral) or pre-computed vectors, with a tunable ratio between keyword and semantic relevance.
- **Custom Ranking & Facets:** Tunable ranking rules (exactness, proximity, attribute order, custom sort), faceted filtering, synonyms, stop words, and geo-search.
- **Tenant Tokens:** Cryptographically signed, scoped API keys that enforce row/document-level access filters at query time for multi-tenant apps.
- **Single-Binary Deployment:** Minimal external dependencies; runs locally, in Docker, or on Meilisearch Cloud.

---

## Strengths & Limitations

**Strengths**
- Sub-50ms search-as-you-type performance with very low operational complexity.
- Clean hybrid search bridging traditional BM25-style keyword precision and AI vector embeddings in one engine.
- Permissive **MIT License** for the core engine.

**Limitations**
- Not intended for heavy log analytics, time-series observability, or petabyte-scale BI aggregations (where Elasticsearch/OpenSearch or ClickHouse shine).
- Advanced distributed multi-node sharding capabilities are separated into commercial/Enterprise offerings.

---

[← Back to Catalog](../../README.md)
