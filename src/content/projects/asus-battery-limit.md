---
title: "ASUS Battery Charge Limit for Omarchy"
summary: "Sysfs battery charge threshold utility (60% / 80% / 100%) with systemd boot/resume persistence, a restricted sudoers helper, and a QML power panel patch."
category: "side-project"
year: "2026"
featured: false
order: 6
tags: ["Linux", "Bash", "systemd", "QML"]
stack: ["Linux sysfs", "systemd", "sudoers", "QML", "Bash"]
github: "https://github.com/minto-green/asus-battery-limit"
status: "Completed"
---

## Overview

Keeps an ASUS TUF A15 battery capped at **60%**, **80%**, or **100%** via `/sys/class/power_supply/BAT*/charge_control_end_threshold`, persisting across reboots and suspend/resume cycles where firmware resets the threshold.

## Components

- `battery-charge-limit` + `battery-charge-limit.service` + sleep hook (`50-battery-charge-limit`) to restore the saved threshold at boot and resume.
- Narrowly scoped `/etc/sudoers.d/battery-charge-limit` rules allowing only `60`, `80`, or `100` without a password prompt.
- `panel-charge-limit.patch` integrating the 60% / 80% / 100% selector directly into the Omarchy shell power widget.
