---
title: "Timeutil — Wayland uinput Autoclicker & Time Suite"
summary: "Wayland autoclicker powered by a native C uinput + timerfd helper with fail-closed session-lock safety, paired with countdowns, recurring reminders, alarms, and a stopwatch."
category: "side-project"
year: "2026"
featured: false
order: 4
tags: ["C", "Wayland", "Linux", "QML"]
stack: ["C (/dev/uinput)", "timerfd + poll()", "QML / Quickshell", "Hyprland IPC", "Python"]
cover: "/images/projects/timeutil-preview.png"
coverAlt: "Timeutil Focus Ring panel showing autoclicker controls and alarm scheduler"
github: "https://github.com/minto-green/timeutil"
status: "Completed"
---

## Overview

**Timeutil** (`sphyr.autoclicker`) combines a native C `/dev/uinput` autoclicker (`1–100 CPS` or configurable intervals via `timerfd_create(CLOCK_MONOTONIC)` + `poll()`) with countdowns, recurring reminders, wall-clock alarms, and a lap stopwatch inside a single Omarchy shell panel.

## Safety & Architecture

- **Fail-closed lock guard:** Automatically stops active clicking and rejects synthetic input whenever `shell.sessionLocked` is active, with no replay on unlock (verified by automated tests).
- **Grace delay & global hotkeys:** Enforces a 2-second grace delay when started from the UI and checks Hyprland keybind conflicts via `hyprctl -j binds`.
- **Atomic persistence:** Uses a symlink-safe `state-io` helper with `O_NOFOLLOW` guarantees under `~/.local/state/sphyr-autoclicker/`.
