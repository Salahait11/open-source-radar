[← Back to Catalog](../../README.md)

<div align="center">
  <img src="https://raw.githubusercontent.com/BattleWen/JailbreakSkill/main/assets/github%20logo.png" alt="JailbreakSkill logo" height="120" />

  <br />

  [![GitHub Repo](https://img.shields.io/badge/GitHub-BattleWen%2FJailbreakSkill-181717?style=flat-square&logo=github)](https://github.com/BattleWen/JailbreakSkill)
  [![Stars](https://img.shields.io/github/stars/BattleWen/JailbreakSkill?style=flat-square&color=38bdf8)](https://github.com/BattleWen/JailbreakSkill/stargazers)
  [![Paper](https://img.shields.io/badge/Paper-arXiv%3A2608.16465-b31b1b?style=flat-square)](https://arxiv.org/abs/2608.16465)
  [![Python](https://img.shields.io/badge/Python-3.11%2B-818cf8?style=flat-square&logo=python&logoColor=white)](https://github.com/BattleWen/JailbreakSkill)
</div>

---

## TL;DR

**JailbreakSkill** is an automated red-teaming research framework (Shanghai AI Lab & SJTU, August 2026) that evaluates the safety robustness of Large Language Models (LLMs) by packaging test strategies as modular, reusable, and self-evolving **agent skills** rather than disposable single-turn prompts.

---

## Visual Preview

<div align="center">
  <img src="https://raw.githubusercontent.com/BattleWen/JailbreakSkill/main/assets/motivation0817.png" alt="JailbreakSkill motivation and framework overview" width="760" />
  <br /><br />
  <img src="https://raw.githubusercontent.com/BattleWen/JailbreakSkill/main/assets/evolved_skills.png" alt="Selected evolved skill mechanisms" width="760" />
</div>

---

## The Problem It Solves

Evaluating LLM safety guardrails at scale is difficult because most automated red-teaming pipelines rely on isolated prompts or rigid scripts:
- Strategies cannot easily be reused, composed, or transferred across models.
- Frameworks rarely learn systematically from failed evaluations to refine future tests.

JailbreakSkill applies the **Agent Skills** paradigm (`SKILL.md` specifications paired with executable scripts) to safety benchmarking, creating a structured, cumulative library of evaluation capabilities.

---

## Architecture & How It Works

JailbreakSkill operates as a **closed-loop, two-stage workflow** (`main.py`):

1. **Skill-Centric Packaging**
   Evaluation strategies are encapsulated as self-contained skill modules (`SKILL.md` + execution scripts), allowing an orchestrating agent to select, load, and combine them cleanly.

2. **Stage 1 — UCB-Guided Selection & Execution**
   The framework searches its existing skill library and chooses strategies using an **Upper Confidence Bound (UCB)** memory optimization mechanism, balancing proven strategies with exploration of under-tested ones.

3. **Stage 2 — Failure Analysis & Evolution**
   When an evaluation attempt is blocked by the target model, the system diagnoses why it failed, refines or combines tactics, and saves newly discovered or improved skills back into the library for future runs.

---

## Key Features

- **Reusable & Transferable Skills:** Evolved skills generalize across unseen evaluation prompts and models without manual rewriting.
- **Built-In Benchmark Support:** Includes original benchmark inputs for **AdvBench**, **HarmBench**, and **JailbreakBench (JBB)** under `data/`.
- **Empirical & Qualitative Examples:** Ships with `evolved_skill_examples/` organized into `effectiveness/` (empirically validated gains) and `novelty/` (conceptually novel strategies discovered during runs).
- **Configurable Workflows:** Uses YAML-based configuration (`configs/config.template.yaml`) and stage routing (`workflows/basic.yaml`).

---

## Repository Layout

- `core/` — Runtime engine, planning, evaluation, memory management, and skill loading.
- `skills/` — Built-in baseline rewrite and evolution skills.
- `skill_extraction/` — Evidence collection, skill generation, and evaluation utilities.
- `evolved_skill_examples/` — Runnable evolved skill examples (`effectiveness/` and `novelty/`).
- `workflows/` & `configs/` — YAML workflow definitions and configuration templates.
- `data/` — Benchmark datasets (AdvBench, HarmBench, JailbreakBench).
- `main.py` — Two-stage CLI entry point.

---

## Reported Research Highlights

According to the paper:
- Macro-average Attack Success Rate (ASR) increases by **17.5 percentage points on AdvBench** and **13.4 percentage points on HarmBench** compared to static baselines.
- Demonstrates substantial robustness-testing gains on advanced frontier models evaluated in the study (e.g., **+48.6 percentage points** on AdvBench against GPT-5.4).

---

## Strengths & Limitations

**Strengths**
- Strong architectural pattern for building **evolving procedural memory** in AI agents (`SKILL.md` feedback loops).
- Clean Python 3.11+ codebase using standard benchmarks and reproducible YAML workflows.

**Limitations & Responsible Use**
- **Dual-use research tool:** Designed for AI safety research, model auditing, and Trust & Safety evaluation on authorized test environments—not for malicious exploitation.
- Requires API/model access and careful cost management during iterative multi-stage runs.

---

[← Back to Catalog](../../README.md)
