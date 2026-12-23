[← Back to Catalog](../../README.md)

<div align="center">
  <h1>Win-Lite</h1>

  [![GitHub Repo](https://img.shields.io/badge/GitHub-Watchdogitsme%2FWin--lite-181717?style=flat-square&logo=github)](https://github.com/Watchdogitsme/Win-lite)
  [![Stars](https://img.shields.io/github/stars/Watchdogitsme/Win-lite?style=flat-square&color=38bdf8)](https://github.com/Watchdogitsme/Win-lite/stargazers)
  [![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](https://github.com/Watchdogitsme/Win-lite/blob/main/LICENSE)
  [![Language: Rust](https://img.shields.io/badge/Language-Rust%20(Win32%20%2B%20Direct2D)-818cf8?style=flat-square&logo=rust)](https://github.com/Watchdogitsme/Win-lite)
  [![Platform: Windows 10/11](https://img.shields.io/badge/Windows-10%20%26%2011%20(x64%20%7C%20x86%20%7C%20ARM64)-0078D4?style=flat-square)](https://github.com/Watchdogitsme/Win-lite/releases)
</div>

---

## TL;DR

**Win-Lite** is a suite of lightweight, native **Rust** replacements for the heaviest **Windows 10 (1809+) and Windows 11** shell components—Start Menu, Spotlight Search, File Explorer, Taskbar, and Task View—rendered directly via **Win32**, **Direct2D/DirectWrite**, and **DWM** without touching system files or requiring admin rights.

---

## Visual Preview

<div align="center">
  <img src="https://raw.githubusercontent.com/Watchdogitsme/Win-lite/main/docs/screenshots/desktop-hero.jpg" alt="Win-Lite desktop with Tokyo Night Settings and Rust Taskbar" width="100%" />
  <br /><br />
  <table>
    <tr>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/Watchdogitsme/Win-lite/main/docs/screenshots/explorer.png" alt="Rust Explorer with tabs and WSL browsing" width="100%" />
        <sub><b>Rust Explorer</b> (Tabs, Dual-Pane &amp; WSL)</sub>
      </td>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/Watchdogitsme/Win-lite/main/docs/screenshots/settings-themes.png" alt="Win-Lite Settings and Theme Studio" width="100%" />
        <sub><b>Theme Studio</b> (Mica, Liquid Glass, Catppuccin, Tokyo Night)</sub>
      </td>
    </tr>
    <tr>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/Watchdogitsme/Win-lite/main/docs/screenshots/start-menu.png" alt="Win-Lite Start Menu" width="100%" />
        <sub><b>Start Menu</b> (Pinned Apps &amp; Folders)</sub>
      </td>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/Watchdogitsme/Win-lite/main/docs/screenshots/spotlight-search.png" alt="QuickSearch Spotlight results" width="100%" />
        <sub><b>QuickSearch</b> (<code>Alt+Space</code> Launcher &amp; Calculator)</sub>
      </td>
    </tr>
  </table>
</div>

---

## The Problem It Solves

Modern Windows 11 shell surfaces (Start Menu, Search, File Explorer, Taskbar flyouts) increasingly rely on heavy WebView/XAML stacks that consume significant RAM and feel sluggish on many machines. Yet most Windows shell tweaks either patch system DLLs, require administrator privileges, or risk breaking updates.

Win-Lite rebuilds these core surfaces from scratch in native Rust while staying **100% per-user (`HKCU`) and non-destructive**.

---

## Architecture & Workspace Crates

Win-Lite is structured as a modular Rust workspace (`x64`, `x86`, and `ARM64`) using native **Win32**, **Direct2D/DirectWrite**, and **DWM** backdrops:

- **`win-lite-core`** — Shared core primitives, IPC/config, and cross-app theme synchronization.
- **`quicksearch`** — Instant Spotlight-style launcher (`Alt+Space` / `Win+S`) and Start Menu (`Win`), including a built-in calculator, unit converter, settings palette, and folder-scoped search.
- **`rust-explorer`** — Tabbed File Explorer (`Win+E`) featuring dual-pane view, native Windows shell context menus, archive compression/extraction, WSL directory browsing, and OLE drag-and-drop.
- **`rust-taskbar`** — Minimal multi-monitor taskbar with Quick Settings, Notification Center, collapsible Calendar & Focus bar, Lofi Radio player, Task View virtual desktop overlay, and native system tray overflow.
- **`win-lite-settings`** — Central appearance & theme studio syncing presets (OLED Obsidian, Adaptive Liquid Glass, Mica, Linear Dark, Catppuccin, Tokyo Night, Custom) across all components.
- **`win-lite-installer`** — Per-user installer targeting `%LOCALAPPDATA%\WinLite` (supporting silent flags and portable `.zip` builds).

On **Windows 10 (1809+)**, Win-Lite automatically falls back to legacy acrylic blur (`SetWindowCompositionAttribute`), `Segoe UI` + `Segoe MDL2 Assets`, and left-aligned Start Menu defaults.

---

## Key Features

- **100% Per-User & Reversible:** Installs into `%LOCALAPPDATA%\WinLite` with `HKCU`-only registry hooks—never alters Windows system files or `Winlogon\Shell`. Exiting or running `rust-taskbar.exe --restore-native` immediately restores the stock Windows shell.
- **Native Performance:** Rendered directly with Win32 + Direct2D/DirectWrite rather than Electron or WebView2.
- **Cross-Architecture Windows Support:** Prebuilt installers and portable ZIPs for **x64**, **x86**, and **ARM64** (cross-compiled via `cargo-zigbuild`).
- **Transparent Build Provenance:** Releases are built on GitHub-hosted runners with `SHA256SUMS.txt` and SLSA/Sigstore GitHub Build Provenance Attestations documented in `CODE_SIGNING.md`.

---

## Strengths & Limitations

**Strengths**
- Clean, modular native Rust architecture covering nearly every daily Windows shell surface in one cohesive themeable suite.
- Safe to try: zero admin rights required, non-destructive, and cleanly uninstallable back to stock Windows defaults.
- Permissive **MIT License** and full multi-arch support (`x64`, `x86`, `ARM64`).

**Limitations**
- **Unsigned binaries (for now):** Release executables are currently unsigned, so Windows Defender SmartScreen may trigger an *"Unknown publisher"* warning (verify via `SHA256SUMS.txt` or `gh attestation verify`).
- **Windows-only:** Purpose-built around Win32/Direct2D/DWM APIs for Windows 10 (1809+) and Windows 11.

---

[← Back to Catalog](../../README.md)
