[← Back to Catalog](../../README.md)

<div align="center">
  <h1>Antidraw</h1>

  [![GitHub Repo](https://img.shields.io/badge/GitHub-AntidrawHQ%2Fantidraw-181717?style=flat-square&logo=github)](https://github.com/AntidrawHQ/antidraw)
  [![Stars](https://img.shields.io/github/stars/AntidrawHQ/antidraw?style=flat-square&color=38bdf8)](https://github.com/AntidrawHQ/antidraw/stargazers)
  [![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](https://github.com/AntidrawHQ/antidraw/blob/main/LICENSE)
  [![Language: TypeScript](https://img.shields.io/badge/Language-TypeScript-818cf8?style=flat-square)](https://github.com/AntidrawHQ/antidraw)
  [![Platform: macOS Alpha](https://img.shields.io/badge/macOS-Apple%20Silicon%20%26%20Intel-black?style=flat-square&logo=apple)](https://github.com/AntidrawHQ/antidraw/releases)
</div>

---

## TL;DR

**Antidraw** is an open-source, Figma-like product design and prototyping canvas powered by **real React code** and local coding agents (running **Claude Code** on your machine), allowing teams to design directly with production component libraries from npm.

---

## Visual Preview

<div align="center">
  <img src="https://raw.githubusercontent.com/AntidrawHQ/antidraw/main/.github/assets/readme-banner.png" alt="Antidraw: the design canvas for your coding agents" width="100%" />
</div>

---

## The Problem It Solves

Traditional design tools (like Figma) produce static drawings or fake click-through prototypes that have to be rebuilt from scratch by engineers—and fail to capture real responsive behavior, real data logic, or physics-driven animations.

Antidraw flips the workflow: every frame on the canvas **is live React code** generated and iterated on locally by your coding agent, using the exact component libraries and design systems your engineering team already ships.

---

## Architecture & How It Works

Antidraw is structured as a TypeScript monorepo combining a local desktop canvas with optional cloud publishing/sharing workers:

- **`packages/shell/`** — The core **Electron** desktop app (main + preload + renderer) providing the Figma-like multi-frame canvas, local execution environment, and `electron-updater` auto-updates.
- **Local Coding Agent Runtime** — Executes **Claude Code** locally on your machine using your own Claude account (no cloud agent lock-in), installing and rendering any npm library directly inside workspace frames.
- **`packages/create-workspace/` & `packages/plugin-runtime/`** — Scaffolder (`npm create @antidrawapp/create-workspace`) and runtime consumed inside user design workspaces.
- **Optional Sharing & Publishing Stack** — `packages/server/` (Cloudflare Worker API built with Hono + D1), `packages/site-upload/`, `packages/site-worker/`, and `packages/share-page/` for publishing interactive prototypes to shareable URLs via Cloudflare R2.

---

## Key Features

- **Any npm Component Library:** Works out of the box with **shadcn/ui**, Radix, Ark UI, React Aria, Mantine, Material UI, Chakra UI, Motion, Recharts, Remotion, React Three Fiber, and enterprise design systems (Cloudflare Kumo, Microsoft Fluent UI, Shopify Polaris, GitHub Primer, IBM Carbon, Adobe React Spectrum, etc.)—including private registries.
- **Real Prototypes, Not Static Slides:**
  - **Interactive Flows & Logic:** Real search, sorting, filtering, pricing math, and state transitions (hover, loading, empty, error) backed by real data samples.
  - **True Responsive Reflow:** Resizing a canvas frame reflows the layout like a real browser instead of duplicating mobile/tablet/desktop mockups.
  - **Code-Driven Motion & Media:** Supports spring/gesture physics with Motion, 3D scenes with React Three Fiber, and launch videos/decks with Remotion.
- **Signed & Notarized macOS Builds:** Distributed as `.dmg` installers for both Apple Silicon (`arm64`) and Intel (`x64`).

---

## Strengths & Limitations

**Strengths**
- Eliminates the "design-to-code handoff gap"—every prototype frame is already runnable React code using your real design system.
- Local-first execution with your own Claude Code account under a permissive **MIT License**.
- Useful across roles: PMs (PRD exploration), Designers (real motion/states), Marketers (Remotion launch videos), and Sales (prospect-branded live mockups).

**Limitations**
- **Early Alpha & macOS Only:** Currently supports macOS (Apple Silicon and Intel) only; the authors note to expect rough edges.
- **Agent Dependency:** Requires a local Claude Code / Claude account setup (and Node 20+ if building from source).

---

[← Back to Catalog](../../README.md)
