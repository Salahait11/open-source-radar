[← Back to Catalog](../../README.md)

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NVIDIA/NOCA/main/docs/readme/noca-dark.svg" />
    <img src="https://raw.githubusercontent.com/NVIDIA/NOCA/main/docs/readme/noca-light.svg" alt="NVIDIA Open Computer Agent (NOCA) logo" width="460" />
  </picture>

  <br /><br />

  [![GitHub Repo](https://img.shields.io/badge/GitHub-NVIDIA%2FNOCA-181717?style=flat-square&logo=github)](https://github.com/NVIDIA/NOCA)
  [![Stars](https://img.shields.io/github/stars/NVIDIA/NOCA?style=flat-square&color=38bdf8)](https://github.com/NVIDIA/NOCA/stargazers)
  [![Paper](https://img.shields.io/badge/Paper-arXiv%3A2612.29645-b31b1b?style=flat-square)](https://arxiv.org/abs/2612.29645)
  [![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-34d399?style=flat-square)](https://github.com/NVIDIA/NOCA/blob/main/LICENSE)
  [![Stack: Go + Python](https://img.shields.io/badge/Stack-Go%20%2B%20Python-818cf8?style=flat-square)](https://github.com/NVIDIA/NOCA)
</div>

---

## TL;DR

**NVIDIA Open Computer Agent (NOCA)** is an open-source research toolkit and CLI for running **secure, isolated computer-use AI agents** across desktop GUIs, browsers, and terminals on separate target VMs—separating the agent sandbox (**NVIDIA OpenShell**), model credentials, and target machine execution.

---

## Visual Preview

<div align="center">
  <img src="https://raw.githubusercontent.com/NVIDIA/NOCA/main/docs/architecture.svg" alt="NOCA architecture: CLI, OpenShell sandbox, model router, and target VM HTTPS controllers" width="100%" />
</div>

---

## The Problem It Solves

Giving an AI agent direct control over a desktop, browser, and shell introduces serious security and reproducibility challenges:
- Running the agent directly on the target machine exposes API keys/credentials and blurs privilege boundaries.
- Evaluating multi-step computer use across dozens of VMs or benchmarks (like OSWorld or WebArena) requires consistent isolation, audit trails, and human-in-the-loop approval controls.

NOCA separates **orchestration**, **agent reasoning**, **model credentials**, and **target OS execution** into distinct security domains.

---

## Architecture & How It Works

NOCA combines three decoupled layers:

1. **Operator CLI & Credential Router (Go — `cmd/`, `main.go`)**
   - Provisions and manages isolated target VMs (via Multipass or SSH) and creates agent sandboxes.
   - Acts as the **model request router**, keeping LLM provider API keys/credentials **out of the agent sandbox**.
   - Logs task state, execution events, and approval prompts; can orchestrate multiple parallel VMs/sandboxes from one terminal.

2. **Sandboxed Agent Runtime (Python / Pydantic AI — `agent/`)**
   - Packaged as `ghcr.io/nvidia/noca` and executed inside an **[NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell)** sandbox with runtime filesystem and network policies.
   - Splits reasoning into **Planner**, **Executors** (computer GUI, browser, terminal), and **Assessor** roles (supporting separate OpenAI-compatible endpoints for planning vs. execution, plus MCP servers and a model-free **Lite mode**).

3. **Target Machine Controllers (`controllers/`)**
   - Lightweight HTTPS services installed on the isolated target VM that execute GUI, browser, and shell actions inside the target user's session (plus a noVNC VM dashboard for live inspection).

---

## Key Features & Benchmark Results

- **Security Controls First:** Sandbox isolation via OpenShell, credential separation via the Go router, configurable tool approvals, human feedback requests, and full audit traces.
- **Multi-Modal Action Scope:** Drives native desktop apps (e.g., KiCad, SolveSpace, photo editing), web browsers, and terminals in unified workflows.
- **Reported Benchmark Results (from NOCA's README):**
  - **OSWorld 1.0** (360 tasks, Claude Opus 5.5): **88.1%** full success (**90.8%** partial credit)
  - **OSWorld 2.1** (108 tasks, Claude Opus 5.5): **44.4%** full success (**83.0%** partial credit)
  - **WebArena-Verified** (678/812, Claude Opus 5.5): **76.4%** pass rate
  - **MyPCBench** (184 tasks): **63.6%** (Claude Opus 4.8) / **60.3%** (GPT-5.6-sol)
  - **WeaveBench** (114 tasks, Claude Opus 4.7): **42.1%** pass rate (score ≥ 0.80)

---

## Strengths & Limitations

**Strengths**
- Reference-grade **security architecture** for computer-use agents: strict sandbox isolation, zero provider secrets inside the agent container, and auditable traces.
- Clean **Go + Python** split with reproducible demo tasks and parallel multi-VM orchestration.
- Permissive **Apache 2.0** license for NVIDIA-authored code.

**Limitations**
- Positioned explicitly as an **experimental research toolkit** (heavier infrastructure setup with Multipass/VMs, Docker/OpenShell sandboxes, and external container images compared to lightweight local companions like Freefall).
- No model weights are bundled; requires configuring external OpenAI-compatible model endpoints.

---

[← Back to Catalog](../../README.md)
