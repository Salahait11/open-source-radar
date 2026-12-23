[← Back to Catalog](../../README.md)

<div align="center">
  <img src="https://raw.githubusercontent.com/theoneand33/stremflix-rs/main/assets/icon.png" alt="Stremflix-rs icon" width="72" />

  <h1>Stremflix-rs</h1>

  [![GitHub Repo](https://img.shields.io/badge/GitHub-theoneand33%2Fstremflix--rs-181717?style=flat-square&logo=github)](https://github.com/theoneand33/stremflix-rs)
  [![Stars](https://img.shields.io/github/stars/theoneand33/stremflix-rs?style=flat-square&color=38bdf8)](https://github.com/theoneand33/stremflix-rs/stargazers)
  [![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-34d399?style=flat-square)](https://github.com/theoneand33/stremflix-rs/blob/main/LICENSE)
  [![Stack: Rust + egui + libmpv](https://img.shields.io/badge/Stack-Rust%20%7C%20egui%20%7C%20libmpv%20%7C%20librqbit-818cf8?style=flat-square)](https://github.com/theoneand33/stremflix-rs)
</div>

---

## TL;DR

**Stremflix-rs** is a lightweight, cross-platform **Rust** desktop client for **Stremio addons**—built with `egui`, `libmpv`, `librqbit`, and `SQLite`—delivering Stremio account sync, local media playback, Chromecast/DLNA casting, and a 9×–12× smaller memory footprint than the official multi-process desktop app.

---

## Visual Preview

<div align="center">
  <img src="https://raw.githubusercontent.com/theoneand33/stremflix-rs/main/assets/screenshot.png" alt="Stremflix-rs home screen with hero banner and film posters" width="100%" />
</div>

---

## The Problem It Solves

Official media-center apps that embed Chromium/Qt web UIs and bundled streaming servers often consume over 1 GB of RAM across 8+ processes just to browse catalogs and launch playback.

Stremflix-rs replaces that heavy web wrapper with a single native **Rust** process using an immediate-mode UI (`egui`) and `libmpv`, while remaining fully compatible with the Stremio addon protocol and `api.strem.io` account sync.

---

## Architecture & How It Works

Stremflix-rs pairs native Rust components with zero embedded browser runtime:

- **Native UI (`egui`):** Single-process interface (`Home`, `Discover`, `Library`, `Addons`, `Settings`) supporting keyboard navigation, customizable home rows, and `stremio://` deep links.
- **Media & Torrent Playback (`libmpv` + `librqbit` + `yt-dlp`):** Plays HTTP streams, local video/audio files, magnet links/`.torrent` files (via `librqbit`), and YouTube `ytId` streams/trailers (via optional `yt-dlp`).
- **Persistence & Sync (`SQLite` + `api.strem.io`):** Stores playback progress, Continue Watching, household profiles (with child-safe PIN locking), and syncs addons, library items, watched marks, and resume points with a Stremio account—or imports from a local Stremio install.
- **Local Control API:** Exposes an optional HTTP API (`127.0.0.1:11471`) so external scripts/apps can trigger searches or playback (`/api/search`, `/api/play`), alongside `mpv` IPC sockets.

---

## Key Features & Benchmarks vs. Official Stremio

- **Rich Player & Casting Controls:** Hover seekbar preview frames, intro/recap/credits skip (`TheIntroDB` or chapters), A-B loops, hardware decoding, external player handoff, and **Chromecast / DLNA TV** casting.
- **Cross-Platform Builds:** Linux (`x86_64`, `arm64` AppImage/tarball), macOS (`arm64`, `x86_64`), and Windows (`x86_64` per-user installer requiring no admin rights + portable ZIP bundling `libmpv-2.dll`).
- **Reported Linux Benchmarks (Medians vs. `com.stremio.Stremio` 1.2.2 Flatpak):**
  - **First visible window:** **0.08 s** vs. 0.58 s (**7× faster**)
  - **Memory 15 s after launch (RSS / PSS):** **136 MB / 86 MB** vs. 1,229 MB / 1,018 MB (**9× / 12× less RAM**)
  - **Processes:** **1** vs. 8 (**8× fewer**)
  - **CPU time (first 15 s):** **0.2 s** vs. 4.5 s (**26× less**)

---

## Strengths & Limitations

**Strengths**
- Dramatic startup and memory efficiency compared to Electron/web-based desktop clients while keeping full **Stremio addon & account sync** support.
- Ships with **zero hardcoded addons or content sources** and no DRM circumvention; all sources are user-installed.
- Includes a local HTTP API, household profiles, and TV casting out of the box.

**Limitations**
- **GPL-3.0** license and **unsigned** release binaries (Windows SmartScreen may warn on first run).
- Chromecast/DLNA casting transmits files directly from the host computer (so YouTube, DASH, or proxy-dependent HLS streams and embedded/burn-in tracks have format constraints).
- Requires `libmpv` (bundled in Linux AppImage and Windows builds; installed via package manager on tarball/source builds).

---

[← Back to Catalog](../../README.md)
