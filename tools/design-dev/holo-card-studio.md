[← Back to Catalog](../../README.md)

<div align="center">
  <h1>🃏 Holo Card Studio</h1>

  [![GitHub Repo](https://img.shields.io/badge/GitHub-EverettFish%2Fholo--card--studio-181717?style=flat-square&logo=github)](https://github.com/EverettFish/holo-card-studio)
  [![Stars](https://img.shields.io/github/stars/EverettFish/holo-card-studio?style=flat-square&color=38bdf8)](https://github.com/EverettFish/holo-card-studio/stargazers)
  [![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](https://github.com/EverettFish/holo-card-studio/blob/main/LICENSE)
  [![Stack: Python + Blender + Three.js](https://img.shields.io/badge/Stack-Python%20%7C%20Blender%20%7C%20Three.js-818cf8?style=flat-square)](https://github.com/EverettFish/holo-card-studio)
</div>

---

## TL;DR

**Holo Card Studio** is an open-source **AI agent skill** (`SKILL.md` + Python pipeline) that turns a natural-language prompt or uploaded reference image into both a **finished, editable 3D Blender card (`card.blend`)** and a **responsive, interactive Three.js web page** with view-angle holographic parallax or two-image lenticular flip effects.

---

## Visual Pipeline

```text
Prompt or Reference Image
   │
   ├──► 1. Layered Art & Typography (Pillow + generate_typography.py)
   │        ├── text.png       (surface typography layer)
   │        ├── lineart.png    (glowing contour accents)
   │        ├── subject.png    (foreground subject — pops toward viewer)
   │        └── background.png (receding depth background)
   │
   ├──► 2. Automated Blender 3D Build (ensure_blender.py + build_card.py)
   │        └── Editable card.blend (parallax nodes, rainbow foil, Voronoi sparkle, Metal/GPU)
   │
   └──► 3. Interactive Three.js Viewer (export_web.py + assets/web-template/)
            └── Drag, flip, touch-tilt, & live shader/DOF sliders in the browser
```

---

## The Problem It Solves

Creating authentic 3D holographic or lenticular trading cards requires coordinating illustration layering, typography masking, Blender shader node graphs (parallax, rainbow diffraction, Voronoi sparkle), and WebGL/Three.js shaders.

Holo Card Studio packages that entire 3D + WebGL pipeline into a reusable **agent skill** (`~/.codex/skills/holo-card-studio/`), keeping the skill repo lightweight (code and instructions only) while saving all generated art, `.blend` files, and web builds inside the user's output project.

---

## Architecture & Two Rendering Modes

1. **Holographic Mode (`--mode holographic`):**
   - Composites four separate layers (`background`, `subject`, `lineart`, `text`) with configurable parallax offsets (default subject scale `1.25` / depth `0.4`, background depth `-0.25`), angle-reactive laser rainbow stripes, Voronoi sparkle noise, and gold card edges.
   - The Three.js viewer (`assets/web-holographic/`) reconstructs the same 4-layer UV parallax math directly in the browser.

2. **Lenticular Two-Image Mode (`--mode lenticular`):**
   - Takes two full-card artworks (`assets/image_a.png` + `assets/image_b.png` + `assets/text.png`) and builds a physical card base with lenticular ridges, holographic foil, line glow, and diamond particles in Blender.
   - Exports `web/assets/card.glb` so the Three.js viewer transitions the entire card smoothly between Image A and Image B as the user drags or tilts on mobile.

3. **Zero-Friction Blender Bootstrapping (`scripts/ensure_blender.py`):**
   - Automatically reuses a local Blender install (supporting Metal on macOS) or downloads the official portable Blender into `<project>/tools/` with SHA-256 verification.

---

## Key Features

- **Dual Deliverable:** Produces both a ready-to-share **Three.js web app** and an editable **`card.blend`** with named material/shader node groups.
- **Deterministic Pipeline Scripts:** `validate_assets.py` checks layer integrity, `generate_typography.py` creates crisp transparent text layers, `run_pipeline.py` orchestrates end-to-end builds, and `package_skill.py` bundles clean text-only skill ZIPs.
- **Customizable via `card-config.json`:** Tune rarity, card numbering, parallax depth, laser stripe density/angle, lineart glow, and Voronoi sparkle scale—and even export multi-card collections to a filterable gallery.

---

## Strengths & Limitations

**Strengths**
- Clever blend of **AI agent skill design (`SKILL.md`)**, automated **Blender 3D scene generation**, and **Three.js WebGL presentation**.
- Requires no manual Blender installation thanks to SHA-256-verified portable fetching.
- Permissive **MIT License** for the pipeline and skill code (generated artwork belongs to the user's project).

**Limitations**
- Requires Python 3 + Pillow and Node.js + npm (plus an AI agent environment or manual asset preparation if running `run_pipeline.py` standalone).
- Browser Three.js lighting and offline Blender renders differ slightly in glow and back-face shading.

---

[← Back to Catalog](../../README.md)
