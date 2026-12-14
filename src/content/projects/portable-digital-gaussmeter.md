---
title: "Portable Digital Gaussmeter"
summary: "Low-cost magnetic flux density meter (±3000 G) built with an AH49H linear Hall-effect sensor, 16-bit ADS1115 I²C ADC, SSD1306 OLED, and ESP32-WROOM-32 on a custom KiCad PCB."
category: "engineering"
year: "2025"
featured: true
order: 2
tags: ["PCB Design", "Embedded", "Instrumentation", "KiCad"]
stack: ["ESP32-WROOM-32", "AH49H Hall Sensor", "ADS1115 16-bit ADC", "SSD1306 OLED", "KiCad 9", "Arduino C++"]
cover: "/images/projects/gaussmeter-board.jpg"
coverAlt: "Fabricated Portable Digital Gaussmeter PCB displaying live voltage and Gauss readings"
github: "https://github.com/minto-green/portable-digital-gaussmeter"
status: "Completed"
---

## Overview

The **Portable Digital Gaussmeter** is a compact instrument for measuring static and slowly varying magnetic fields across a **±3000 Gauss** range. Built from schematic capture in KiCad through PCB fabrication, firmware development, and benchtop validation.

<div class="gallery-grid">
  <img src="/images/projects/gaussmeter-magnet.jpg" alt="Close-up measuring a magnet near the AH49H sensor and ADS1115" />
  <img src="/images/projects/gaussmeter-neg.png" alt="Negative pole reading (-326.1 G) with threshold LED lit" />
  <img src="/images/projects/gaussmeter-pos.png" alt="Positive pole reading (+378.2 G) with threshold LED lit" />
</div>

## How It Works

1. **Hall-Effect Transduction (`U3`):** An **AH49H** linear Hall sensor generates a voltage proportional to perpendicular magnetic flux density around a ~1.71 V zero-field baseline (`1.0 V` at `-3000 G`, `2.4 V` at `+3000 G`).
2. **Low-Noise Power & 16-bit Acquisition:** USB-C (`J4`) or external battery input passes through ferrite beads (`Fe1`, `Fe2`) and an **HT7533-1** 3.3 V regulator (`U1`). Instead of relying on the ESP32's noisy 12-bit internal ADC, the sensor output goes into an **ADS1115** 16-bit I²C ADC (`GAIN_ONE`, `0.125 mV/bit`).
3. **Boot-Time Stability Check & Dynamic Calibration:** At startup, the firmware samples 10 readings over 1 second. Only if peak-to-peak variation is under `1 mV` does it lock the average as `V_zero`, compensating for supply and sensor offset drift.
4. **Averaged Conversion & Hysteresis Indicator:** Each loop averages 3 ADS1115 samples, converts `(voltage - V_zero) * 4285.71 G/V`, updates the 128×32 **SSD1306** OLED, flags out-of-range faults outside `1.0–2.4 V`, and drives `LED1` (`IO19`) using a `±5 mV` trigger / `±2.5 mV` reset hysteresis band.
