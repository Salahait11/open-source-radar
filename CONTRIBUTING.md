# Contributing to Open Source Radar

Thank you for helping grow this open-source library!

## Repository Structure

```text
open-source-radar/
├── assets/                   # Shared visual assets (hero banner, badges)
├── tools/
│   ├── ai-agents/            # Voice, desktop, and autonomous agent frameworks
│   ├── ai-safety/            # Red-teaming, evals, and model robustness tools
│   ├── design-dev/           # Product design, prototyping, and developer tools
│   ├── desktop-os/           # Native desktop shells, file managers, and OS utilities
│   ├── finance-systems/      # Trading, charting, and verified financial systems
│   ├── performance-core/     # High-throughput parsers, runtimes, and core libs
│   └── search-data/          # Search engines, vector stores, and data infra
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Adding a New Tool

1. Create a Markdown guide under `tools/<category>/<tool-slug>.md` in clear, accessible English.
2. Include official project badges (repository, stars, license) and a verified screenshot, diagram, or logo from the upstream repository when available.
3. Follow the standard guide structure:
   - **Header & Badges** + `← Back to Catalog` link
   - **TL;DR** (one-sentence summary)
   - **Visual Preview** (official screenshot / architecture diagram)
   - **The Problem It Solves**
   - **Architecture & How It Works**
   - **Key Features**
   - **Strengths & Limitations**
4. Add the project to both the **Catalog Overview** table and the **Visual Showcase / Category** section in `README.md`.
5. Keep descriptions factual, neutral, and practical — avoid hype and link directly to the upstream repository.
