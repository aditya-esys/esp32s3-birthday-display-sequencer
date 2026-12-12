# ESP32-S3 Multi-Peripheral Birthday Display & LED Sequencer

A custom embedded hardware mini-project powered by an **ESP32-S3** microcontroller that turns a birthday wish into a synchronized desk light-and-sound showcase. It simultaneously drives animated retro pixel graphics on a **1.8" ST7735 SPI TFT color display**, plays the full *Happy Birthday* melody on a **passive buzzer module**, and runs a **5-mode LED light show** across a symmetric array of **10 colored LEDs**—all coordinated smoothly using non-blocking `millis()` scheduling in C++.

> **Project Highlights:** Non-blocking multi-peripheral firmware · Direct-pin SPI configuration (`Adafruit_ST7735`) · Hardware safety verification with a DT9205A multimeter · Real-world design pivot from an 8-bit parallel TFT shield to a compact SPI display

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [Demo Preview](#demo-preview)
4. [Complete Bill of Materials (BOM)](#complete-bill-of-materials-bom)
5. [Detailed Component Breakdown](#detailed-component-breakdown)
6. [Electrical Safety & Resistor Calculations](#electrical-safety--resistor-calculations)
7. [Pin Mapping & Breadboard Wiring](#pin-mapping--breadboard-wiring)
8. [Firmware Architecture & Animation Modes](#firmware-architecture--animation-modes)
9. [Software Requirements & Setup Guide](#software-requirements--setup-guide)
10. [Engineering Challenges & Design Pivot](#engineering-challenges--design-pivot)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Repository Structure](#repository-structure)
13. [Future Improvements](#future-improvements)
14. [Author & License](#author--license)

---

## Project Overview

Rather than keeping a birthday celebration limited to static wishes, this build brings together embedded display graphics, audio frequency generation, and discrete LED sequencing on a single solderless breadboard.

The entire project is designed around **clean GPIO budgeting** and **cooperative multitasking**:

- **Visual Layer:** A 160×128 px color TFT renders festive bunting flags, floating balloons, confetti particles, a multi-layered birthday cake with flickering candle flames, and a dynamic greeting banner.
- **Audio Layer:** A passive buzzer plays the 25-note *Happy Birthday* tune with timed pauses between syllables so each note stays distinct.
- **Lighting Layer:** Ten LEDs arranged symmetrically (`R - Y - G - B - W - W - B - G - Y - R`) cycle through five distinct visual patterns in real time.

Because every task runs on independent `millis()` timers instead of blocking `delay()` calls, the music never stutters during screen redraws, and the LED patterns stay crisp while balloons float across the display.

---

## Key Features

- **Retro Celebration Graphics (160×128 px):** Landscape-oriented pixel interface featuring colorful bunting flags, floating balloons with wavy strings, falling confetti, a layered cake with flickering candles, and cycling greeting messages (such as `"HAPPY BIRTHDAY ADITYA"` and `"MAKE A WISH! ADITYA"`).
- **Synchronized Melody Playback:** Full 25-note *Happy Birthday* sequence generated via `tone()` / `noTone()` on the passive buzzer with a short articulation gap (`45 ms`) between notes and a loop pause between replays.
- **5-Mode Symmetric LED Sequencer:** Cycles automatically across five animations every few seconds across 10 individually controlled GPIOs.
- **True Non-Blocking Firmware:** Independent frame, note, and LED state machines driven by `millis()` for responsive multi-peripheral execution.
- **Zero External Library Edits:** Built on `Adafruit_ST7735` and `Adafruit_GFX` so every SPI pin (`CS`, `DC`, `RST`, `MOSI`, `SCK`) is declared directly inside the `.ino` source code without modifying global header files.
- **Pin-Safe Hardware Design:** Avoids ESP32-S3 strapping pins (`0, 3, 45, 46`), native USB pins (`19, 20`), and flash/PSRAM lines (`26–32`), while protecting every LED with a series current-limiting resistor.

---

## Demo Preview
[![Watch ESP32-S3 Birthday Display Demo on YouTube](https://img.youtube.com/vi/Uz3yYamQVFw/hqdefault.jpg)](https://youtube.com/shorts/Uz3yYamQVFw)

**[Watch the 40-second demo on YouTube Shorts](https://youtube.com/shorts/Uz3yYamQVFw)**


*A 40-second working hardware demonstration showing the animated TFT display, buzzer melody, and all 5 LED lighting modes is also shared on LinkedIn.*

---

## Complete Bill of Materials (BOM)

| Category | Component | Quantity | Key Role in Project |
| :--- | :--- | :---: | :--- |
| Microcontroller | **ESP32-S3 Development Board** | 1 | Main controller handling SPI display, buzzer audio, and 10 LED GPIOs |
| Display | **1.8" ST7735 SPI TFT Color Display (160×128 px)** | 1 | Renders greeting text, balloons, confetti, bunting, and animated cake |
| Audio | **Passive Buzzer Module** | 1 | Plays frequency-modulated *Happy Birthday* melody |
| LEDs | **5mm LEDs (2 Red, 2 Yellow, 2 Green, 2 Blue, 2 White)** | 10 | Symmetric rainbow-order visual light array |
| Resistors | **150 Ω Metal/Carbon Film Resistors** | 5 | Series current limiting for Red, Yellow, and one Green LED |
| Resistors | **100 Ω Metal/Carbon Film Resistors** | 5 | Series current limiting for Blue, White, and one Green LED |
| Prototyping | **Full-Size Solderless Breadboard** | 1 | Holds LED array, resistors, buzzer, and shared `3.3V` / `GND` rails |
| Interconnects | **Jumper Wires (Male-to-Male & Male-to-Female)** | ~20–25 | Connects ESP32-S3 GPIOs, display header, buzzer, and power rails |
| Power | **USB Data Cable / 5V Supply** | 1 | Code flashing and regulated board power |
| Test Equipment | **DT9205A Digital Multimeter** | 1 | Verified exact resistor values before powering the circuit |

*Note: An initially evaluated **2.4" 8-bit Parallel TFT LCD Shield (Arduino UNO form factor)** was set aside during prototyping in favor of the 1.8" SPI display (see [Engineering Challenges & Design Pivot](#engineering-challenges--design-pivot)).*

---

## Detailed Component Breakdown

### 1. ESP32-S3 Microcontroller
- **Why chosen:** Offers dual-core processing, plenty of usable GPIOs, reliable hardware SPI support, and enough headroom to drive graphics, sound, and 10 discrete outputs at once without running short on pins.
- **GPIO Logic Level:** `3.3V` logic on all I/O pins.
- **Pin Hygiene:** Strapping pins (`GPIO 0, 3, 45, 46`), USB data pins (`GPIO 19, 20`), and internal SPI flash/PSRAM pins (`GPIO 26–32`) were intentionally excluded to prevent boot failures or unstable behavior.

### 2. 1.8" ST7735 SPI TFT Color Display (160×128 px)
- **Interface:** 4-wire SPI (`MOSI`, `SCK`, `CS`, `DC`) plus `RST`, power (`VCC`, `GND`), and backlight (`LED`/`BL`).
- **Resolution & Color:** `160 × 128` pixels in landscape orientation (`setRotation(1)`), 16-bit RGB565 color depth.
- **Advantages here:** Requires only 8 total connections (compared to 15+ wires for an 8-bit parallel shield), keeping breadboard routing neat and allowing fast frame refreshes.
- **Pin Label Variations:** Depending on vendor silkscreen, `A0` / `DC` / `RS` refer to Data/Command, `SDA` / `MOSI` / `DIN` refer to SPI Data, `SCK` / `CLK` refer to SPI Clock, and `LED` / `BL` control the backlight.

### 3. Passive Buzzer Module
- **Why *Passive* (not Active):** An active buzzer contains an internal oscillator and can only emit one fixed beep pitch. A **passive** buzzer acts like a tiny speaker driven by PWM/square waves at variable frequencies (`262 Hz` to `523 Hz` in this build), which is required to play an actual melody.
- **Power Option:** Connects cleanly to `3.3V` (or `5V` if the module supports it and louder audio output is desired), while the signal pin stays on `GPIO 14`.

### 4. 10× Colored LEDs (Symmetric Layout)
Arranged in mirror order along the breadboard so expanding and bouncing animations look balanced:

`[Red 1] [Yellow 1] [Green 1] [Blue 1] [White 1] | [White 2] [Blue 2] [Green 2] [Yellow 2] [Red 2]`

- **Lower Forward Voltage (`~1.8V–2.1V`):** Red and Yellow LEDs require higher resistance (`150 Ω`) to safely cap current from `3.3V` GPIOs.
- **Higher Forward Voltage (`~2.8V–3.3V`):** Blue, White, and high-brightness Green LEDs run brightly with `100 Ω` resistors while staying comfortably within safe GPIO current limits.

### 5. Series Current-Limiting Resistors (`100 Ω` & `150 Ω`)
- **Purpose:** Prevents excessive current draw from individual ESP32-S3 GPIOs and avoids overloading the onboard `3.3V` voltage regulator when multiple LEDs illuminate simultaneously.
- **Value Selection:** Confirmed with a multimeter prior to assembly rather than relying solely on visually similar dark color bands (which can make `10 Ω`/`15 Ω` look like `100 Ω`/`150 Ω`, or beige `1 MΩ` strips look usable at a glance).

### 6. Solderless Breadboard & Jumper Wires
- **Power Distribution:** One ESP32-S3 `GND` pin feeds the blue (`-`) rail, and one `3.3V` pin feeds the red (`+`) rail. Display power, display backlight, buzzer power, and all 10 LED cathodes share these clean rails.
- **Wire Types:** Male-to-Male jumpers handle breadboard-to-LED/rail routing; Male-to-Female jumpers link the ESP32-S3/TFT/buzzer headers cleanly.

### 7. DT9205A Digital Multimeter
- **Verification Role:** Used in the `200 Ω` resistance range (probes in `COM` and `V/Ω`, measuring components flat on the desk without touching both metal leads simultaneously) to distinguish `100 Ω` / `150 Ω` resistors from lower-ohm or megaohm strips before soldering or breadboard power-up.

---

## Electrical Safety & Resistor Calculations

An ESP32-S3 GPIO pin safely delivers roughly **12 mA–20 mA** continuous current (with an absolute maximum near `40 mA`), and total chip-wide GPIO current must remain bounded.

Using Ohm's Law across a series resistor:

```text
I = (V_supply - V_f) / R
```

| LED Color Group | Typical Forward Voltage (`V_f`) | Series Resistor (`R`) | Estimated Current at `3.3V` (`I`) | Result |
| :--- | :---: | :---: | :---: | :--- |
| **Red / Yellow** | `1.8V – 2.0V` | `150 Ω` | `~8.7 mA – 10.0 mA` | Bright & pin-safe |
| **Green** | `2.0V – 3.0V` | `150 Ω` / `100 Ω` | `~3.0 mA – 8.7 mA` | Visible & safe |
| **Blue / White** | `2.9V – 3.2V` | `100 Ω` | `~1.0 mA – 4.0 mA` | Bright & low heat |

**Why never wire LEDs directly without resistors?**
Connecting a Red or Yellow LED (`~1.9V`) directly to a `3.3V` ESP32-S3 GPIO forces the remaining `~1.4V` across minimal internal resistance, pushing current well past safe limits and risking permanent GPIO damage or brownout resets when multiple LEDs light together.

---

## Pin Mapping & Breadboard Wiring

### A. 1.8" ST7735 SPI TFT Display → ESP32-S3

| TFT Display Pin | ESP32-S3 Pin | Function |
| :--- | :--- | :--- |
| `VCC` | `3.3V` | Display logic power |
| `GND` | `GND` | Common ground |
| `CS` | `GPIO 10` | SPI Chip Select |
| `RESET` / `RST` | `GPIO 9` | Hardware reset |
| `A0` / `DC` / `RS` | `GPIO 8` | Data / Command select |
| `SDA` / `MOSI` / `DIN` | `GPIO 11` | SPI Master Out Slave In |
| `SCK` / `CLK` | `GPIO 12` | SPI Clock |
| `LED` / `BL` | `3.3V` | Backlight supply (always ON) |

### B. Passive Buzzer Module → ESP32-S3

| Buzzer Pin | ESP32-S3 Pin | Notes |
| :--- | :--- | :--- |
| `I/O` (`S` / Signal) | `GPIO 14` | Audio frequency output |
| `VCC` (`+`) | `3.3V` | Optional `5V` for louder volume (if module supports 5V) |
| `GND` (`-`) | `GND` | Common ground |

### C. 10× LEDs + Series Resistors → ESP32-S3

Connect every LED's **short leg (Cathode `-`)** to the breadboard's common **`GND` rail**, and connect its **long leg (Anode `+`)** in series with the listed resistor to the assigned GPIO:

| Position (Left → Right) | LED Color | Resistor | ESP32-S3 Pin |
| :---: | :--- | :---: | :--- |
| 1 (Left Edge) | Red 1 | `150 Ω` | `GPIO 1` |
| 2 | Yellow 1 | `150 Ω` | `GPIO 2` |
| 3 | Green 1 | `150 Ω` | `GPIO 4` |
| 4 | Blue 1 | `100 Ω` | `GPIO 5` |
| 5 (Center Left) | White 1 | `100 Ω` | `GPIO 6` |
| 6 (Center Right) | White 2 | `100 Ω` | `GPIO 7` |
| 7 | Blue 2 | `100 Ω` | `GPIO 15` |
| 8 | Green 2 | `100 Ω` | `GPIO 16` |
| 9 | Yellow 2 | `150 Ω` | `GPIO 17` |
| 10 (Right Edge) | Red 2 | `150 Ω` | `GPIO 18` |

---

## Firmware Architecture & Animation Modes

### Non-Blocking Execution Loop (`millis()`)
Instead of blocking inside `delay()`, `loop()` polls three independent state machines:

1. **Audio Scheduler (`updateMusic()`):**
   - Uses a 3-state machine (`0 = start note`, `1 = hold duration`, `2 = short 45 ms gap`).
   - Plays the 25-note *Happy Birthday* array (`NOTE_C4` through `NOTE_C5`) and inserts a `1.5 s` pause before repeating.
2. **LED Sequencer (`updateLEDs()`):**
   - Steps every `100 ms` and automatically switches pattern mode every `4 s`.
3. **Display Renderer

<img width="959" height="539" alt="Screenshot 2026-12-12 222037" src="https://github.com/user-attachments/assets/4d731425-ef40-4382-aae5-1f7df0bf6cf5" />
