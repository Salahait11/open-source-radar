[← Back to Catalog](../../README.md)

<div align="center">
  <img src="https://raw.githubusercontent.com/HuhDept/WinRust/main/assets/logo.svg" alt="WinRust logo" width="100" />

  <h1>WinRust</h1>

  [![GitHub Repo](https://img.shields.io/badge/GitHub-HuhDept%2FWinRust-181717?style=flat-square&logo=github)](https://github.com/HuhDept/WinRust)
  [![Stars](https://img.shields.io/github/stars/HuhDept/WinRust?style=flat-square&color=38bdf8)](https://github.com/HuhDept/WinRust/stargazers)
  [![License: MIT / Apache-2.0](https://img.shields.io/badge/License-MIT%20%7C%20Apache--2.0-34d399?style=flat-square)](https://github.com/HuhDept/WinRust/blob/main/LICENSE-MIT)
  [![Language: Rust](https://img.shields.io/badge/Language-Rust%20(Win32)-B7410E?style=flat-square&logo=rust)](https://github.com/HuhDept/WinRust)
  [![Platform: Windows 10/11 x64](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square)](https://github.com/HuhDept/WinRust/releases)
</div>

---

## TL;DR

**WinRust** is a high-speed, native **Rust** replacement suite for core **Windows 10/11 (x64)** components—Taskbar, File Explorer, NTFS MFT Search, Task Manager, Settings, Disk Cleaner, and system utilities—packaged into a single standalone installer (`WinRust.exe`) with zero .NET or Electron overhead.

---

## Visual Preview

<div align="center">
  <img src="https://raw.githubusercontent.com/HuhDept/WinRust/main/docs/screenshots/taskbar.webp" alt="WinRust desktop taskbar and widgets" width="100%" />
  <br /><br />
  <img src="https://raw.githubusercontent.com/HuhDept/WinRust/main/docs/screenshots/benchmark.webp" alt="WinRust benchmark comparison vs stock Windows" width="100%" />
  <br /><br />
  <table>
    <tr>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/HuhDept/WinRust/main/docs/screenshots/explorer.webp" alt="WinRust File Explorer" width="100%" />
        <sub><b>Rust Explorer</b> (Tabs, Multi-Core ZIP/7z &amp; MFT-Speed Ops)</sub>
      </td>
      <td width="50%" align="center">
        <img src="https://raw.githubusercontent.com/HuhDept/WinRust/main/docs/screenshots/task-manager.webp" alt="WinRust Task Manager" width="100%" />
        <sub><b>Task Manager</b> (Performance, Speed &amp; Boot Diagnostics)</sub>
      </td>
    </tr>
  </table>
</div>

---

## The Problem It Solves

Stock Windows 10/11 shell tools (`explorer.exe`, Windows Search, Task Manager, Settings) carry legacy overhead, high memory usage, slow directory/file searches, and bundled telemetry/bloat. WinRust rewrites these daily tools as compact native **Win32 Rust** binaries packaged inside a single installer with rollback support.

---

## Architecture & Included Components

WinRust ships as a unified plugin-launcher installer (`WinRust.exe` / `plugin-launcher`) bundling modular Rust components:

- **`topbar` + `reshell`:** Customizable bar (bottom, top, left, or right edge), built-in CPU/RAM/GPU widgets, snap previews, virtual desktops, screen/video recorder (`Win+Shift+S` / `Win+Shift+R`), and 9 visual themes (including GPU-rendered **Oxid** Liquid Glass).
- **`rust-explorer` (or standalone `rust-explorer-app`):** Tabbed File Explorer with WSL/OneDrive/MTP phone browsing, its own multi-threaded file copier, and a native multi-core **ZIP / 7z** compression engine.
- **`rust-search` (`Alt+Space` / `Win+R`):** Direct **NTFS Master File Table (MFT)** index search across entire drives, plus `text:` content search inside plain text, PDF, and Office files, built-in calculator, `kill <name>`, and a **Mod Store** for sandboxed community mods.
- **`rtaskmgr-win32` + `rs-du` / `wiztree`:** Lightweight Task Manager (`Ctrl+Shift+Esc` via IFEO redirect), boot-slowness diagnostics, disk usage analyzer, and reversible Game/Work speed switches.
- **`rust-settings` & `wintools`:** Native Rust replacements for Settings (Display, Sound, Wi-Fi/VPN, Security, Wallpaper Engine video wallpapers), Notepad, Calculator, Regedit, Event Viewer, Device Manager, and Disk Management, plus `rust-shortcuts`.
- **`debloat` & `purge` (CLI-only):** Reversible telemetry/Copilot/ads disabling (`debloat`) and irreversible removal of preinstalled inbox bloat (`purge`).

---

## Reported Benchmarks (Single-Machine Measurements)

On the project's test machine (Windows 11 IoT Enterprise, RTX 4060 Laptop, NTFS):

- **Full `C:` drive file search:** **45 ms** vs. 8,340 ms (`dir /s`) — **185× faster** *(uses a 53 MB in-memory MFT index)*.
- **Opening a folder window:** **60 ms** vs. 420 ms — **7× faster**.
- **Shell memory footprint:** **46 MB** across 4 shell processes vs. 366 MB (`explorer.exe`) — **8× less RAM**.
- **Packing 5,000 files into a ZIP:** **0.75 s** vs. 48.4 s (`Compress-Archive`) — **64× faster**.

---

## Strengths & Limitations

**Strengths**
- Comprehensive all-in-one Rust Windows replacement suite (dual-licensed **MIT / Apache-2.0**) with **13 UI languages** and **9 styles**.
- Includes a **15-minute "Try without installing"** mode that runs from a temporary folder and restores the stock taskbar on exit.
- Signed update manifests (`manifest.txt`) verified before auto-updates, plus saved pre-install registry/service restoration on uninstall (except `purge`).

**Limitations & Important Warnings**
- **Requires Administrator Rights & Modifies Shell/Services:** Unlike user-space-only tools (such as Win-Lite), installing the full WinRust shell disables Windows Search, replaces `explorer.exe` as the shell, and creates scheduled tasks—test in a VM or spare machine first.
- **Unsigned Binaries:** `WinRust.exe` is not code-signed yet, so Windows SmartScreen and some heuristic antivirus engines may flag it (verify `Get-FileHash` against release `manifest.txt`).
- **Windows x64 Only:** Currently targets 64-bit Windows 10 and 11 (not x86 or ARM64).

---

[← Back to Catalog](../../README.md)
