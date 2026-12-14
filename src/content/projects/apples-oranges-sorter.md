---
title: "Autonomous Vision Fruit Sorter"
summary: "Closed-loop robotic sorting system pairing YOLOv11s detection, ArUco 2×2 homography localization, a 5-DOF ESP32-S3 cycloidal-drive arm, and a whitelist-validated LLM assistant."
category: "engineering"
year: "2025–2026"
featured: true
order: 1
tags: ["Robotics", "Computer Vision", "Embedded", "Python"]
stack: ["YOLOv11s", "OpenCV ArUco", "ESP32-S3", "Flask + SocketIO", "PlatformIO", "LLM Intent API"]
cover: "/images/projects/sorter-frame.png"
coverAlt: "Overhead platform sample frame with apples and oranges in the 2x2 sorting zone"
github: "https://github.com/minto-green/apples-oranges-sorter"
status: "Completed"
---

## Overview

`apples-oranges-sorter` is a closed-loop autonomous sorting pipeline where a USB webcam monitors a marker-defined platform, a **YOLOv11s** model classifies apples and oranges at 640 px inference, and a **5-DOF ESP32-S3 cycloidal-drive robotic arm** picks each object into its designated bin over Wi-Fi G-code.

## System Architecture

```text
Camera → YOLOv11s → ArUco 2×2 zone (S1–S4) → 5-DOF arm (Wi-Fi G-code)
                            ↑
                  AI assistant (chat + voice)
```

### Key Engineering Decisions

- **Camera-movement-resilient localization:** Four printed ArUco markers (`ID 0–3`) define the platform boundary. A perspective homography maps the 2×2 grid (`S1–S4`) so the camera can sit anywhere or be nudged mid-run without recalibration.
- **Flicker-proof sector state machine:** Each sector transitions `EMPTY → OCCUPIED → COMMANDED → VERIFY` using time-stable readings (`STABLE_S = 1.0 s`, `CLEAR_S = 2.5 s`) so transient detections or the arm passing over the frame never double-fire.
- **Visual truth verification:** Firmware `"motion done"` is not treated as grip success—after the move completes, the vision loop re-scans the sector and counts a pick as successful only when the object is physically gone.
- **Safe LLM & voice command layer:** Natural-language text or voice commands parse into strict JSON intents validated against a whitelist in `app.py` before reaching `arm_sender.py`. The ESP32-S3 firmware never receives raw model output.
- **Single-order HTTP protocol:** The ESP32-S3 exposes `POST /api/sequence` (HTTP `409 BUSY` while executing, with `ID:` deduplication), `POST /api/override` (`STOP` / `CLEAR` / `HO` / `GH`), and `GET /api/status` for live 3D UI sync.
