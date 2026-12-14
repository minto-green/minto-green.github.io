---
title: "Why Visual Verification Matters More Than 'Motion Done' on a Robotic Sorter"
summary: "Notes from building a closed-loop YOLOv11s + ArUco 5-DOF sorting pipeline: surviving camera nudges, taming glare, and refusing to trust open-loop arm completion."
publishedAt: 2026-11-25
tags: ["Robotics", "Computer Vision", "YOLOv11s", "ESP32-S3"]
projectSlug: "apples-oranges-sorter"
cover: "/images/projects/sorter-frame.png"
coverAlt: "Apples and oranges inside the ArUco-calibrated sorting zone"
readingTime: "4 min read"
---

When building an autonomous pick-and-place system with a low-cost 5-DOF robotic arm, the easiest trap is trusting the arm controller's `"done"` reply. A stepper-driven arm can finish its entire G-code trajectory and return home even if a fruit rolled slightly out of the gripper or slipped mid-lift.

In **[apples-oranges-sorter](/projects/apples-oranges-sorter)**, three simple design choices turned a fragile demo into a reliable closed-loop sorter:

### 1. Four ArUco Markers + Homography Beat Fixed Pixel Coordinates
Hardcoding pixel `(x, y)` boxes breaks the moment someone bumps the tripod. Instead, four matte-printed ArUco markers (`ID 0–3`) sit at the corners of the sorting platform. Whenever all four are visible, a perspective homography projects the `2×2` grid (`S1–S4`) onto the live feed—meaning the camera can sit off-axis or even be nudged mid-run without recalibration.

### 2. Separate Time-Stability Windows for Firing vs. Verifying
Single-frame detections flicker, especially when the arm swings across the camera's field of view. Each sector runs a state machine:
- **`EMPTY → OCCUPIED`**: requires a continuous detection for `STABLE_S = 1.0 s`.
- **`OCCUPIED → COMMANDED`**: fires **one** pick-and-drop sequence (`POST /api/sequence`) and ignores the camera while the arm moves.
- **`COMMANDED → VERIFY`**: waits `CLEAR_S = 2.5 s` after the arm parks before deciding whether the object is actually gone.

If the object is still there, the sector enters `ATTENTION` instead of looping endlessly.

### 3. Whitelisting LLM Intents Before Firmware
Voice and chat commands pass through an LLM that outputs JSON intents, which `app.py` validates against a strict whitelist before `arm_sender.py` ever sends HTTP commands to the ESP32-S3. The microcontroller never sees raw natural-language output.
