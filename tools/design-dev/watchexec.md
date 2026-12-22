[← Back to Catalog](../../README.md)

<div align="center">
  <img src="https://raw.githubusercontent.com/watchexec/watchexec/main/doc/logo.svg" alt="Watchexec logo" height="120" />

  <h1>Watchexec</h1>

  [![GitHub Repo](https://img.shields.io/badge/GitHub-watchexec%2Fwatchexec-181717?style=flat-square&logo=github)](https://github.com/watchexec/watchexec)
  [![Stars](https://img.shields.io/github/stars/watchexec/watchexec?style=flat-square&color=38bdf8)](https://github.com/watchexec/watchexec/stargazers)
  [![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-34d399?style=flat-square)](https://github.com/watchexec/watchexec/blob/main/LICENSE)
  [![Language: Rust](https://img.shields.io/badge/Language-Rust-818cf8?style=flat-square&logo=rust)](https://github.com/watchexec/watchexec)
</div>

---

## TL;DR

**Watchexec** is a fast, standalone, cross-platform CLI tool (and embeddable Rust library suite) that watches paths for file changes and automatically runs, restarts, or signals commands—without tying you to any specific language, runtime, or cryptic `xargs` pipelines.

---

## Visual Preview

```console
# Rebuild when JS, CSS, or HTML files change
$ watchexec -e js,css,html npm run build

# Restart a Python server on .py changes
$ watchexec -r -e py -- python server.py

# Stream raw filesystem events as JSON lines
$ watchexec --emit-events-to=json-stdio --only-emit-events
{"tags":[{"kind":"source","source":"filesystem"},{"kind":"fs","simple":"modify","full":"Modify(Data(Any))"},{"kind":"path","absolute":"/home/code/rust/watchexec/crates/cli/README.md","filetype":"file"}]}
```

---

## The Problem It Solves

Developers constantly repeat the same edit-save-run loop (re-running unit tests, linters, builds, or restarting local servers). Traditional Unix approaches like `find | entr` or `inotifywait` often break across OSes, require awkward `xargs` wiring, struggle with modern editors that save via temporary/swap files, or leave orphaned child processes behind when restarting servers.

Watchexec solves these edge cases cleanly out of the box on Linux, macOS, Windows, and BSD.

---

## Architecture & How It Works

Watchexec is structured as both a single standalone CLI (`watchexec-cli`) and a modular set of Rust crates used by tools like `devenv.sh`, `cargo-lambda`, `ghciwatch`, `dotter`, and `tectonic`:

- **`watchexec` library (`crates/lib/`):** Core watch-and-react orchestration built on top of the `notify` filesystem crate.
- **`watchexec-supervisor` (`crates/supervisor/`) & `process-wrap`:** Manages child process lifecycles inside **process groups**, ensuring forked subprocesses are cleanly terminated or signaled (`SIGTERM`, `SIGKILL`, `SIGHUP`, etc.) on restart.
- **`ignore-files` & `project-origins`:** Automatically discovers and applies `.gitignore` and `.ignore` rules so build artifacts (like `target/` or `node_modules/`) do not trigger infinite loops.
- **Event Coalescing & Emission:** Debounces/coalesces rapid bursts of filesystem events (e.g., editor swap files) and can pass changed paths to your command via environment variables (`$WATCHEXEC_WRITTEN_PATH`, `$WATCHEXEC_CREATED_PATH`, etc.) or `json-stdio`.

---

## Key Features

- **Zero Runtime Dependencies & Language-Agnostic:** Works identically for Rust, Python, Go, JS/TS, LaTeX, or shell scripts.
- **Smart Filtering:** Filter by extension (`-e js,css,html`), glob patterns (`-i "target/**"`), watched directories (`-w src`), or event kind (`--fs-events create`).
- **Process Supervision:** Restart servers on save (`-r`), send custom signals (`--signal SIGHUP`), clear the screen between runs (`-c`), or trigger desktop toast notifications (`-N`).
- **Custom Shells & Windows Support:** Choose your shell (`--shell=pwsh` on Windows, or `-n` / `--shell=none` to invoke binaries directly).
- **Advanced Build Modes:** Optional **PID1** support for container entrypoints and **Eyra** support on Linux for building without a C libc dependency.

---

## Strengths & Limitations

**Strengths**
- Clean, memorable CLI ergonomics compared to `entr` or `inotifywait` scripts.
- Rock-solid process group cleanup (prevents zombie background servers) and editor swap-file coalescing.
- Reusable Rust crate ecosystem powering major developer tools (`devenv`, `cargo-lambda`, `tectonic`).

**Limitations**
- Focused purely on local filesystem watching and command execution (not a full task runner like `just` or build cache like `Bazel`, though it pairs well with both).
- Large monorepos with thousands of untracked files still benefit from explicit `-w` / `-i` filters if `.gitignore` isn't present.

---

[← Back to Catalog](../../README.md)
