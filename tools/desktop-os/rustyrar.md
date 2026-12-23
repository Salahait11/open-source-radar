[← Back to Catalog](../../README.md)

<div align="center">
  <img src="https://raw.githubusercontent.com/Sujalx77/Rustyrar/main/.github/assets/logo.png" alt="RustyRAR logo" width="96" />

  <h1>RustyRAR</h1>

  [![GitHub Repo](https://img.shields.io/badge/GitHub-Sujalx77%2FRustyrar-181717?style=flat-square&logo=github)](https://github.com/Sujalx77/Rustyrar)
  [![Stars](https://img.shields.io/github/stars/Sujalx77/Rustyrar?style=flat-square&color=38bdf8)](https://github.com/Sujalx77/Rustyrar/stargazers)
  [![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](https://github.com/Sujalx77/Rustyrar/blob/main/LICENSE)
  [![Stack: Rust + Tauri v2 + React](https://img.shields.io/badge/Stack-Rust%20%7C%20Tauri%20v2%20%7C%20eframe-c2410c?style=flat-square&logo=rust)](https://github.com/Sujalx77/Rustyrar)
</div>

---

## TL;DR

**RustyRAR** is a fast, memory-safe, multi-threaded desktop and CLI archive manager written in **Rust** (using **Tauri v2 + React** on Windows and **`eframe`** on Linux), supporting 8+ archive formats (`.zip`, `.7z`, `.rar`, `.tar`, `.gz`, `.zst`), AES-256 encryption, standalone right-click extraction boxes, and built-in Zip-Slip protection—with zero ads or telemetry.

---

## Visual Preview

<div align="center">
  <img src="https://raw.githubusercontent.com/Sujalx77/Rustyrar/main/.github/assets/hero.png" alt="RustyRAR browsing a ZIP archive with compression ratios and toolbar" width="100%" />
  <br /><br />
  <table>
    <tr>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/Sujalx77/Rustyrar/main/.github/assets/extract-box.png" alt="RustyRAR standalone extraction progress box" width="100%" />
        <sub><b>Standalone Extraction Box</b> (Speed, ETA, Pause/Resume)</sub>
      </td>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/Sujalx77/Rustyrar/main/.github/assets/extract-done.png" alt="RustyRAR extraction completed dialog" width="100%" />
        <sub><b>Completed Dialog</b> (Per-user Windows Explorer shell integration)</sub>
      </td>
    </tr>
  </table>
</div>

---

## The Problem It Solves

Classic Windows archive tools often come with nag screens, legacy C/C++ memory-safety risks on untrusted archives, or clunky UX—while minimal CLI tools lack drag-and-drop previews and Explorer context-menu convenience.

RustyRAR combines a **memory-safe Rust archive engine** with modern desktop ergonomics, strict path-traversal defenses, and per-user Windows integration without requiring admin rights.

---

## Architecture & Workspace Layout

- **`crates/rustyrar-core`:** Shared Rust archive, encryption, and security engine combining `zip`, `flate2`, `tar`, `sevenz-rust`, `zstd`, `unrar`, and `rayon` (1 MB buffered ZIP I/O + multi-threaded Zstd).
- **`crates/rustyrar-cli` (`rustyrar.exe` / `rustyrar`):** Zero-dependency CLI supporting `list`, `create`, `extract`, and `test`.
- **`desktop/` (Windows GUI):** **Tauri v2 + React + TypeScript + Tailwind + shadcn/ui + GSAP** frontend, packaged with NSIS (`scripts/installer.nsi`) and reversible `HKCU` Windows Explorer context menus.
- **`crates/rustyrar-native` (Linux GUI):** Native `eframe` desktop app targeting Wayland and X11.

---

## Key Features

- **8+ Archive Formats & AES-256:** Browse, preview, extract, and create `.zip`, `.7z`, `.tar`, `.tar.gz`/`.tgz`, `.tar.zst`/`.tzst`, `.gz`, `.zst`—plus browse/extract `.rar` (including AES-256 encrypted `.rar` extraction, and AES-256 creation/extraction for `.zip` and `.7z`).
- **Standalone Extraction Box:** Right-click in Windows Explorer (*Extract Here*, *Extract to Folder*, *Compress with RustyRAR*) to open a compact progress window with elapsed time, ETA, live speed, Background, Pause/Resume, and Cancel.
- **Quick Look & Bidirectional Drag-and-Drop:** Preview text, source code, images, or binary hex dumps inside an archive before extracting; drag files in to compress or drag entries directly out to Windows Explorer.
- **Zip-Slip & Traversal Hardening:** Strictly sanitizes every extracted path against `..`, drive letters, UNC paths, NUL bytes, Windows reserved device names, and escaping symlinks.
- **Zero Telemetry & One-Click Updates:** Runs 100% offline with no ads or popups; optionally checks GitHub Releases on startup for in-place updates.

---

## Strengths & Limitations

**Strengths**
- Memory-safe Rust core with explicit **Zip-Slip** / symlink-escape sanitization and multi-threaded compression (`rayon`, `zstd`).
- Per-user Windows installer (no admin required) plus native Linux `eframe` build and standalone CLI sharing one engine.
- Clean **MIT License**, zero ads/telemetry, and SHA-256 verified release checksums.

**Limitations**
- **`.rar` is extract-only** because RAR creation uses a proprietary format (use `.7z` or `.zip` when creating archives).
- Linux builds omit Windows Explorer shell integration and the Windows in-app installer updater (and require building from source or running the native `eframe` target).

---

[← Back to Catalog](../../README.md)
