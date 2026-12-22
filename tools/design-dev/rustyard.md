[← Back to Catalog](../../README.md)

<div align="center">
  <img src="https://raw.githubusercontent.com/rustyardorg/rustyard/main/docs/assets/logo.png" alt="Rustyard logo" height="100" />

  <h1>Rustyard</h1>

  [![GitHub Repo](https://img.shields.io/badge/GitHub-rustyardorg%2Frustyard-181717?style=flat-square&logo=github)](https://github.com/rustyardorg/rustyard)
  [![Stars](https://img.shields.io/github/stars/rustyardorg/rustyard?style=flat-square&color=38bdf8)](https://github.com/rustyardorg/rustyard/stargazers)
  [![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](https://github.com/rustyardorg/rustyard/blob/main/LICENSE)
  [![Language: Rust](https://img.shields.io/badge/Language-Rust-818cf8?style=flat-square&logo=rust)](https://github.com/rustyardorg/rustyard)
  [![MCP](https://img.shields.io/badge/MCP-Local%20%2B%20Remote-FD5501?style=flat-square)](https://github.com/rustyardorg/rustyard/blob/main/docs/MCP.md)
</div>

---

## TL;DR

**Rustyard** is a free, open-source app store and cross-platform package manager dedicated to software written in Rust—offering a native GPU-rendered GUI, a standalone static CLI, checksum-verified installs, an open JSON registry, a REST API, and an **MCP server** for AI coding agents.

---

## Visual Preview

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rustyardorg/rustyard/main/docs/assets/app-light.png" />
    <img src="https://raw.githubusercontent.com/rustyardorg/rustyard/main/docs/assets/app-dark.png" alt="Rustyard native desktop app" width="760" />
  </picture>
  <br /><br />
  <img src="https://raw.githubusercontent.com/rustyardorg/rustyard/main/docs/assets/cli-demo.gif" alt="Rustyard CLI demo: search, checksum verification, and replace" width="760" />
</div>

---

## The Problem It Solves

Great Rust replacements exist for classic developer and desktop tools (like `Zed` for VS Code, `ripgrep` for `grep`, `uv` for `pip`, `Typst` for LaTeX, `RustDesk` for TeamViewer, `eza` for `ls`), yet discovering them, checking feature parity, and safely installing or swapping them across Windows, macOS, and Linux remains fragmented across package managers and GitHub releases.

Rustyard unifies discovery, feature comparison, safe installation, and AI-agent accessibility in one native tool.

---

## Architecture & How It Works

Rustyard is written in **Rust** without Electron or embedded browser engines:

- **Native GUI + Headless CLI (`crates/rustyard/`, `crates/core/`):**
  - The desktop app renders directly with the **GPU**; all capabilities are equally exposed via the `rustyard` CLI.
  - A CLI-only edition omits GUI/display libraries and compiles to a **static binary** on Linux (running cleanly on Alpine, containers, and servers).
- **Open Registry & Verification (`registry/apps/`, `crates/app-check/`):**
  - Every catalog entry is backed by a manifest file in `registry/apps`.
  - Downloads are verified against published checksums, installed into the user account (no admin required on Windows `irm` setup), and cleanly tracked for updates/removal.
- **Agent & API Ecosystem (`crates/api/`, `docs/MCP.md`, `worker/`):**
  - Exposes a keyless **REST API** (OpenAPI 3.1) and JSON catalog (`apps.json`) alongside a remote read-only MCP server and a local `rustyard mcp` server that lets AI agents search and install apps with user approval.

---

## Key Features

- **Search by Existing Tool:** Query `vscode`, `grep`, `tmux`, or `postman` to see Rust alternatives labeled as **Direct** or **Partial** replacements, with `rustyard compare <app1> <app2>` for side-by-side feature comparison.
- **"Oxidize" & Reversible Swap:** `rustyard oxidize` scans your machine for tools with Rust equivalents; `rustyard replace eza` transparently maps `ls` to `eza` (and `rustyard restore eza` reverts it).
- **Cross-Platform Packaging:** Supports Windows (PowerShell, Scoop), macOS (Homebrew cask/CLI), Linux (`.deb`, `.rpm`, tarball, Nix flake, static CLI), and `cargo install`.
- **Private & Offline-Friendly:** No user accounts, no telemetry, and no background daemon.
- **AI-Agent Native:** Built-in MCP server (`rustyard mcp`) so coding agents can recommend and install Rust tools safely.

---

## Strengths & Limitations

**Strengths**
- Native GPU-accelerated UI + static CLI with zero Electron bloat, zero telemetry, and MIT licensing.
- Practical "search by what you already use" discovery model plus reversible `replace`/`restore` workflow.
- First-class **MCP server + open REST API** designed for both humans and AI agents.

**Limitations**
- Catalog scope is intentionally focused on **Rust-written software** (`registry/apps`), not a universal package manager for all ecosystems.
- Actively growing project (started December 2026); some system package managers like WinGet and AUR submissions are still maturing.

---

[← Back to Catalog](../../README.md)
