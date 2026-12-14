---
title: "Pomodoro Focus Suite (Linux & Windows)"
summary: "Timed (up to 12h) and Freedom study timer built as a native Omarchy QML shell plugin, a pure Rust Windows 10/11 tray app, and a Luau Noctalia port."
category: "side-project"
year: "2026"
featured: true
order: 3
tags: ["Rust", "QML", "Linux", "Windows"]
stack: ["Rust (egui/eframe)", "windows-rs", "QML / Quickshell", "Luau", "Python"]
cover: "/images/projects/pomodoro-preview.png"
coverAlt: "Pomodoro Focus Ring panel with study timer, daily taskpad, and 16-week study contribution graph"
github: "https://github.com/minto-green/sphyr-pomodoro-win"
status: "Active"
---

## Overview

A cross-platform study utility designed around two modes: classic **Timed** blocks (1–720 minutes) and **Freedom (`∞ Free`)** count-up sessions with indefinite break overlays, automatic Do Not Disturb, non-overlapping chimes, and a 16-week study contribution graph.

## Editions

- **[sphyr-pomodoro](https://github.com/minto-green/sphyr-pomodoro)** — Native QML/Quickshell bar pill and Focus Ring panel for Omarchy Linux, featuring `omarchy-shell notifications` DND IPC, tagged daily taskpad, and symlink-safe Python state persistence.
- **[sphyr-pomodoro-win](https://github.com/minto-green/sphyr-pomodoro-win)** — Pure Rust port for Windows 10/11 (`eframe`/`egui`, `tray-icon`, `rodio`, `windows-rs`) with multi-monitor break overlays via `EnumDisplayMonitors`, registry DND toggling, and automatic Windows theme/accent sync.
- **[sphyr-pomodoro-noctalia](https://github.com/minto-green/sphyr-pomodoro-noctalia)** — Luau plugin port for Noctalia.
