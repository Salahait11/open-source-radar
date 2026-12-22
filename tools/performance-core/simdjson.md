[← Back to Catalog](../../README.md)

<div align="center">
  <img src="https://raw.githubusercontent.com/simdjson/simdjson/master/images/official_logo/logo_noir/SVG/logo_simdjson_noir.svg" alt="simdjson logo" width="240" />

  <br />

  [![GitHub Repo](https://img.shields.io/badge/GitHub-simdjson%2Fsimdjson-181717?style=flat-square&logo=github)](https://github.com/simdjson/simdjson)
  [![Stars](https://img.shields.io/github/stars/simdjson/simdjson?style=flat-square&color=38bdf8)](https://github.com/simdjson/simdjson/stargazers)
  [![License: Apache-2.0 / MIT](https://img.shields.io/badge/License-Apache--2.0%20%2F%20MIT-34d399?style=flat-square)](https://github.com/simdjson/simdjson/blob/master/LICENSE)
  [![Language: C++](https://img.shields.io/badge/Language-C%2B%2B-818cf8?style=flat-square)](https://github.com/simdjson/simdjson)
</div>

---

## TL;DR

**simdjson** is a peer-reviewed C++ JSON library that uses SIMD vector instructions and branch-minimized microparallel algorithms to parse, validate, and serialize JSON at **gigabytes per second**—over 4× faster than RapidJSON and 25× faster than nlohmann/json—powering Node.js, ClickHouse, Meta Velox, Milvus, Apache Doris, StarRocks, and more.

---

## Visual Preview

<div align="center">
  <img src="https://raw.githubusercontent.com/simdjson/simdjson/master/doc/perf_parsing_twitter.png" alt="simdjson parsing benchmark" width="760" />
  <br /><br />
  <img src="https://raw.githubusercontent.com/simdjson/simdjson/master/doc/perf_serialization_twitter.png" alt="simdjson serialization benchmark" width="760" />
</div>

---

## The Problem It Solves

JSON is ubiquitous across APIs, logs, databases, and configuration pipelines, meaning servers spend significant CPU cycles simply parsing and validating text. Traditional parsers either process characters sequentially one byte at a time (causing heavy branch misprediction and data dependencies) or sacrifice strict UTF-8 / JSON compliance for speed.

simdjson proves you do not have to compromise: it achieves full JSON and UTF-8 validation with exact number parsing at memory-bandwidth speeds.

---

## Architecture & How It Works

1. **SIMD Microparallelism & Two-Stage Design**
   - Uses CPU SIMD instructions to scan 64-byte chunks in parallel, identify structural characters (braces, brackets, colons, commas, quotes), validate UTF-8 in less than one instruction per byte, and eliminate branch mispredictions.
   - Separates structural indexing from value materialization.

2. **On-Demand Parsing Front-End (Default)**
   - Rather than allocating and building a full Document Object Model (DOM) tree in memory for the whole payload, the **On-Demand API** iterates lazily over the indexed tape and only parses the fields your code actually reads.

3. **Automatic Runtime CPU Dispatching**
   - Selects the optimal SIMD implementation for the host CPU automatically at runtime—no manual build flags or configuration required.

4. **Builder, C++26 Reflection & Zero-Overhead Integration**
   - Ships as a single `.h` + `.cpp` pair (`singleheader/simdjson.h` and `singleheader/simdjson.cpp`) for drop-in integration.
   - Supports fast JSON building/serialization (including C++26 static reflection and compile-time parsing).

---

## Key Features

- **Record-Breaking Throughput:**
  - Parses JSON into native structs at **5.11 GB/s** and serializes at **11.2 GB/s** in C++26 static reflection benchmarks (compared to 1.85 GB/s for Rust's Serde or 0.15 GB/s for `nlohmann::json` in the project's benchmark suite).
  - Minifies JSON up to **20 GB/s**, validates UTF-8 at **14–45 GB/s**, and parses NDJSON at up to **6 GB/s** (or >3 GB/s multithreaded).
- **Strict Compliance:** Full UTF-8 validation, lossless parsing, and exact number parsing.
- **Companion Ecosystem:**
  - `fastsimdjson` — Official Python bindings (`pip install fastsimdjson`), >3× faster than Python's stdlib `json`.
  - `sjq` — A `jq`-compatible CLI processor 10× to nearly 200× faster than `jq` on large inputs.
  - `simdjson_arrow` & `simdjson_msgpack` — High-speed conversions with Apache Arrow and MessagePack.
  - Community ports/bindings across Rust, Go, Java, C#/.NET, Zig, Swift, PHP, Ruby, Lua, and Dart.

---

## Strengths & Limitations

**Strengths**
- Battle-tested in production across major runtimes and analytical databases (Node.js, ClickHouse, Meta Velox, Apache Arrow, Elasticsearch, Ladybird Browser).
- Drop-in integration via just two files (`simdjson.h` + `simdjson.cpp`) and dual-licensed **Apache 2.0 / MIT**.
- Peer-reviewed algorithms (published in *VLDB Journal* and *Software: Practice and Experience*).

**Limitations**
- Primarily a **C++ library** (requires a 64-bit system and `g++` 7+ or `clang++` 6+); other languages must use official bindings (`fastsimdjson`) or community ports/wrappers.
- Optimal On-Demand usage requires understanding its single-pass, forward-iterating cursor model (unlike random-access DOM APIs, though simdjson also includes a DOM mode when random access is needed).

---

[← Back to Catalog](../../README.md)
