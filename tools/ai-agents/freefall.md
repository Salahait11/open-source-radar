[← Back to Catalog](../../README.md)

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/walidboulanouar/freefall/main/assets/freefall-logo-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/walidboulanouar/freefall/main/assets/freefall-logo-light.png" />
    <img src="https://raw.githubusercontent.com/walidboulanouar/freefall/main/assets/freefall-logo-light.png" alt="Freefall logo" width="280" />
  </picture>

  <br />

  [![GitHub Repo](https://img.shields.io/badge/GitHub-walidboulanouar%2Ffreefall-181717?style=flat-square&logo=github)](https://github.com/walidboulanouar/freefall)
  [![Stars](https://img.shields.io/github/stars/walidboulanouar/freefall?style=flat-square&color=38bdf8)](https://github.com/walidboulanouar/freefall/stargazers)
  [![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](https://github.com/walidboulanouar/freefall/blob/main/LICENSE)
  [![Platforms](https://img.shields.io/badge/macOS%2014%2B-Windows%20%26%20Linux%20preview-818cf8?style=flat-square)](https://github.com/walidboulanouar/freefall)
</div>

---

## TL;DR

**Freefall** is a model-agnostic, open-source voice- and screen-driven desktop agent (*"Talk, it clicks"*), created as a free alternative to OpenAI Skydive with primary support for macOS (plus early Windows and Linux preview builds).

---

## Visual Preview

<div align="center">
  <img src="https://raw.githubusercontent.com/walidboulanouar/freefall/main/assets/freefall-hook-talk-small.gif" alt="Freefall live voice-to-click demo" width="520" />
  <br /><br />
  <img src="https://raw.githubusercontent.com/walidboulanouar/freefall/main/assets/freefall-feature-how-it-works.png" alt="Freefall architecture diagram" width="760" />
</div>

---

## The Problem It Solves

Commercial desktop agents like OpenAI Skydive lock users into a single vendor ecosystem and paid subscription tiers. Freefall gives users full control over both **which AI models run their desktop agent** (cloud or 100% local) and **how screen and privacy boundaries are enforced** on their machine.

---

## Architecture & How It Works

Freefall uses a decoupled **Client / Brain** architecture connected over a local WebSocket to balance low-latency interaction with multi-step visual reasoning:

1. **Native Frontend (`Freefall.app` in Swift / SwiftUI)**
   - Lives in the macOS menu bar and manages microphone capture and OS input execution (clicks, typing, scrolling).
   - Streams screen updates efficiently using Apple's native **ScreenCaptureKit**.
   - Supports local speech-to-text options (such as Whisper or ONNX Runtime models).

2. **Python Agent Backend ("The Brain")**
   - Receives visual/UI state over the local WebSocket, orchestrates planning with the configured LLM, and runs validation layers before sending actions back to the client.

3. **Accessibility Tree + Vision**
   - Rather than relying purely on raw pixel coordinates from screenshots, Freefall parses **macOS Accessibility APIs** to inspect UI hierarchies, button labels, and text fields for more reliable targeting.

4. **Change-Gated Streaming**
   - Uses frame-difference change-gating so screenshots are not continuously re-sent to the model when nothing on screen has changed, saving tokens and latency.

---

## Key Features

- **Model-Agnostic Backends:** Works with OpenAI, Anthropic (Claude), Google Gemini, OpenRouter, DeepSeek, or fully offline/local models via **Ollama**, **LM Studio**, and **vLLM**.
- **Multiple Execution Modes:**
  - **Dry-run (default):** Simulates planned actions without modifying anything.
  - **Guide:** Overlays visual guidance annotations on screen.
  - **Drive:** Full active desktop control.
- **Privacy & Safety Safeguards:**
  - `SecureFieldMask.swift` detects and blacks out password fields and sensitive inputs before screen frames leave the local environment.
  - Explicit confirmation prompts before destructive or sensitive actions (deletions, credential access, purchases/payments).
  - Instant kill-switch: pressing `Escape` twice stops execution immediately.

---

## Strengths & Limitations

**Strengths**
- Truly model-agnostic (cloud or 100% private local inference) under a permissive **MIT License**.
- Thoughtful desktop engineering: ScreenCaptureKit, change-gated streaming, accessibility-tree grounding, and password field masking.
- Safe-by-default UX with Dry-run mode and a double-`Escape` kill switch.

**Limitations**
- Primary polish and native capabilities target **macOS** (Apple Silicon); Windows and Linux support is earlier-stage via preview builds.
- Requires granting sensitive OS permissions on first launch (**Screen Recording**, **Accessibility**, and **Microphone**).

---

[← Back to Catalog](../../README.md)
