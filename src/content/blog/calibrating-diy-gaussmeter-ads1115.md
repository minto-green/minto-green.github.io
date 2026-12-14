---
title: "Why We Added an External 16-Bit ADC and Boot Calibration to Our DIY Gaussmeter"
summary: "Measuring ±3000 G with an AH49H Hall sensor on an ESP32: avoiding internal ADC non-linearity with the ADS1115, checking supply ripple at boot, and adding LED hysteresis."
publishedAt: 2025-06-16
tags: ["Embedded", "PCB Design", "Instrumentation", "ESP32"]
projectSlug: "portable-digital-gaussmeter"
cover: "/images/projects/gaussmeter-magnet.jpg"
coverAlt: "Testing the Portable Digital Gaussmeter near a permanent magnet"
readingTime: "4 min read"
---

On paper, reading an analog Hall-effect sensor with an ESP32 looks like a one-wire job: connect the sensor output straight to an ADC pin and call `analogRead()`. In practice, that breaks down quickly when a `1 mV` shift equals more than **4 Gauss**.

Here is what we changed in our **[Portable Digital Gaussmeter](/projects/portable-digital-gaussmeter)** hardware and firmware:

### 1. Moving to the ADS1115 16-Bit ADC
The AH49H sensor swings roughly `1.0 V` (`-3000 G`) to `2.4 V` (`+3000 G`) around a `~1.71 V` quiescent midpoint—a slope of `4285.71 G/V`. Rather than fighting the ESP32's internal 12-bit ADC noise and non-linearity near rail edges, we routed `U3` into `AIN0` of an **ADS1115** over I²C at `GAIN_ONE` (`±4.096 V`, `0.125 mV/bit`).

### 2. Dynamic `V_zero` Calibration with a Stability Gate
Hardcoding `V_zero = 1.71 V` produces fake residual Gauss readings due to regulator tolerances and sensor offset variance. At boot, `performVoltageStabilityCheck()` collects 10 readings over 1 second:
- If `maxV - minV < 0.001 V`, the average becomes the session's `V_zero`.
- If the rail is still noisy after 5 attempts, the OLED halts with `"Supply Unstable"`.

### 3. Hysteresis on the Detection LED
Threshold indicators chatter when a magnet hovers right at the edge of detection. `LED1` triggers at `V_zero ± 5 mV` (`±21.4 G`) and only resets once the signal settles back inside `V_zero ± 2.5 mV`, keeping the indicator crisp on the bench.
