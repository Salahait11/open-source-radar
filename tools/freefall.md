# Freefall

- **Repository:** [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)
- **Category:** AI Agents & Desktop Automation
- **Primary Stack:** Swift / SwiftUI (macOS client), Python (agent backend), local WebSocket
- **License:** MIT

---

## TL;DR

**Freefall** is a model-agnostic, open-source voice- and screen-driven desktop agent (*"Talk, it clicks"*), created as a free alternative to OpenAI Skydive with primary support for macOS (plus early Windows and Linux preview builds).

---

## The Problem It Solves

Commercial desktop agents like OpenAI Skydive lock users into a single vendor ecosystem and paid subscription tiers. Freefall gives users full control over both **which AI models run their desktop agent** (cloud or 100% local) and **how screen/privacy boundaries are enforced** on their machine.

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
