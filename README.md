# VESC No-Faults Firmware ⚡

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Base: VESC BLDC](https://img.shields.io/badge/Base-VESC%20Firmware-orange)](https://github.com/vedderb/bldc)
[![Status: Experimental](https://img.shields.io/badge/Status-Experimental-red)]
[![Use: Racing / Testing](https://img.shields.io/badge/Use-Race%20%7C%20Test-yellow)]

This repository contains a **VESC firmware modification that completely disables all software fault handling**.

It is intended for users who experience **random, unstable or unwanted software faults** during:
- high load
- racing / track use
- dyno testing
- debugging custom hardware or firmware forks

⚠️ **This firmware disables ALL software safety stops.**  
Hardware protections remain active.

---

## 🚀 What This Firmware Does

✔️ Disables all **software-generated VESC faults**  
✔️ Prevents PWM shutdown caused by firmware logic  
✔️ Keeps the motor running unless **hardware protection intervenes**  
✔️ Eliminates:
- Undervoltage / overvoltage (software)
- Overtemperature (software)
- Input current faults
- Encoder / sensor faults
- DRV software faults
- Random fault-triggered cutouts

The VESC Tool will always report **`FAULT_CODE_NONE`**.

---

## 🔒 What This Firmware Does NOT Do

❌ Does NOT disable hardware protections:
- Gate driver protection
- Overcurrent comparators
- Shoot-through protection
- Brown-out resets
- MCU watchdog resets

If the controller shuts down after this modification, **it is NOT a software fault**.

---

## 🛠️ Technical Overview

This firmware modification:
- Neutralizes `mc_interface_fault_stop()`
- Replaces `fault_stop_thread` with a minimal no-op implementation
- Prevents fault propagation, logging and PWM shutdown at software level

Only fault handling logic is modified.  
**FOC control, hardware drivers and power-stage logic are untouched.**

---

## 🧪 Intended Use

✅ Racing  
✅ Track / dyno testing  
✅ High-power builds  
✅ Debugging unstable setups  

❌ Daily commuting  
❌ Safety-critical vehicles  

---

## ⚠️ WARNING

This firmware removes **all software safety stops**.

You are fully responsible for:
- Hardware integrity
- Battery and wiring safety
- Thermal management
- Power-stage reliability

**Use at your own risk.**

---

## 📦 Base Firmware

This project is based on the official VESC firmware:

👉 https://github.com/vedderb/bldc  
👉 https://vesc-project.com/

---

# 🔧 Build Instructions (from official VESC firmware)

## Supported boards

All VESC-supported boards.

To list supported targets:
```bash
make
