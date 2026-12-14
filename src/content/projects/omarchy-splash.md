---
title: "Omarchy Wallpaper-Cutout Splash Overrides"
summary: "Theme-aware boot, login, startup reveal, and shutdown splash overrides for Omarchy Linux without modifying upstream /usr/share/omarchy files."
category: "side-project"
year: "2026"
featured: false
order: 5
tags: ["Linux", "QML", "mkinitcpio", "Bash"]
stack: ["QML / Quickshell", "mkinitcpio", "ImageMagick", "Hyprland", "Plymouth"]
github: "https://github.com/minto-green/omarchy-splash"
status: "Completed"
---

## Overview

**omarchy-splash** replaces Omarchy's static accent-colored boot, greeter, startup cover, and shutdown glyphs with a dynamic cutout revealing the user's current wallpaper—all installed under `/usr/local/` so system updates never clobber it and `uninstall.sh` restores stock behavior cleanly.

## How It Integrates

- **Boot splash:** A custom `mkinitcpio` install hook (`omarchy-splash-custom`) embeds the masked `wordmark.png` and `boot/Logo.qml` into the initramfs after the stock splash hook.
- **Login & Startup reveal:** `wrappers/Hyprland` and `wrappers/quickshell` redirect the greeter and `startup-cover.qml` so the wordmark opens over the live desktop.
- **Shutdown cover & Plymouth:** `wrappers/omarchy-shell` launches `shutdown-cover.qml` in a transient systemd user unit to zoom a black mask inward to the exact 180×180 Plymouth glyph geometry.
