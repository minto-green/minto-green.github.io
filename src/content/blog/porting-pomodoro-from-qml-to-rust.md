---
title: "Porting a Study Timer Across Three Environments: QML, Pure Rust on Windows, and Luau"
summary: "What changed when taking the same Timed + Freedom Pomodoro design from an Arch/Wayland shell plugin to a native Rust Windows tray app."
publishedAt: 2026-12-08
tags: ["Rust", "QML", "Linux", "Windows"]
projectSlug: "sphyr-pomodoro"
cover: "/images/projects/pomodoro-preview.png"
coverAlt: "Pomodoro Focus Ring panel with study analytics"
readingTime: "3 min read"
---

I originally built **[sphyr-pomodoro](/projects/sphyr-pomodoro)** as a QML/Quickshell widget for Omarchy Linux because I wanted two things most Pomodoro apps skip: a **Freedom (`∞ Free`)** mode that lets you study past 25 minutes without interrupting flow, and automatic Do Not Disturb that cleans up after itself.

When I needed the exact same workflow on Windows 10/11, porting it to pure Rust (`sphyr-pomodoro-win`) highlighted a few clean platform trade-offs:

- **DND automation:** On Linux, the plugin talks to `omarchy-shell notifications` over IPC. On Windows, the Rust app toggles `NOC_GLOBAL_SETTING_TOASTS_ENABLED` in `HKCU` and restores the previous registry value on exit or break.
- **Multi-monitor break overlays:** Wayland layer-shell surfaces map naturally per screen in Quickshell; on Windows, `windows-rs` enumerates every active monitor via `EnumDisplayMonitors` to cover all displays cleanly.
- **Zero-overlap chimes & safe persistence:** Both versions enforce sequential alarm playback (cancelling immediately on interaction) and atomic JSON state writes so 16-week study streak history never corrupts on crash or power loss.
