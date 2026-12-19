<p align="center">
  <img src="./assets/kzlabs_logo.png" alt="Kaze Labs — KVG OLED Simulator" width="60" height="60" />
</p>

<h1 align="center">KVG OLED Simulator</h1>

<p align="center">
  <b>Interactive 128×64 1-bit SSD1306 browser simulator — live preview for the upcoming KVG vector engine.</b><br/>
  Zero dependencies. Real Bresenham &amp; Bézier rasterization. 18 animated companion eye expressions.
</p>

<p align="center">
  <a href="https://kzlabs-devs.github.io/kvg-oled-sim/"><b>▶ Launch Live Simulator</b></a>
</p>

---

## Screenshots

<p align="center">
  <img src="./docs/kvg_eyes.png" alt="Companion Eyes mode — ENIG Gold OLED phosphor" width="440" />
  &nbsp;&nbsp;
  <img src="./docs/kvg_vector.png" alt="KVG Vector Engine mode — STM32 LQFP chip" width="440" />
</p>

<sub><i>Left: Companion Eyes mode with 18 expressions, autonomous blinking/gaze, and separated eye/pupil parallax. Right: KVG Vector Engine rendering an STM32 LQFP vector path with real 1-bit Bresenham lines.</i></sub>

---

## What's Inside

A single consolidated, zero-dependency HTML/CSS/JS simulator styled as a **matte-black & ENIG gold `0.96" I2C SSD1306` module** with **5 selectable OLED phosphor colors** (`ENIG Gold`, `Cyber Cyan`, `Cool White`, `Signal Emerald`, `Warm Amber`):

1. **Companion Eyes (18 Expressions):**
   - `Idle / Alert`, `Purr / Happy`, `Focus / Hunt`, `Wink`, `Affectionate`, `Curious`, `Side-Eye`, `Sleep`, `Glitch`, `Grumpy`, `Pleading`, `Startled`, `Starry`, `Suspicious`, `Confused`, `Thinking`, `Low Battery`, `Laser Mode`.
   - Autonomous blinking, breathing, random gaze saccades, and optional **Follow Cursor** tracking with separated eye/pupil parallax.
2. **KVG Vector Engine (128×64 1-Bit):**
   - Exact **Bresenham line rasterizer + Bézier subdivision** (`M`, `L`, `H`, `V`, `Q`, `C`, `S`, `Z`).
   - Built-in presets (`STM32 LQFP Chip`, `ECG Pulse Wave`, `Bézier Heart`, `5-Point Star`, `KAZE LABS` text) + **custom `<svg>` input**.
   - **7 real-time animation modes:** `Stroke Reveal + Breathe`, `Breathe + Tilt`, `Heartbeat / Pulse`, `Glitch / Matrix Band`, `3D Perspective Crawl`, `3D Horizontal Flip 360°`, and `Static`.

---

## Why This Exists

Instead of bloating microcontroller Flash with static `1,024-byte` bitmaps (`PROGMEM` / *Adafruit GFX*), the upcoming **`KVG` C library** stores compact binary vector geometries (typically **50–250 bytes**) and animates them procedurally on the MCU in real time.

This browser simulator serves as the **interactive preview & design workbench** before the full cross-MCU `KVG` C benchmark repository (`STM32F103`, `STM32F401RE`, `STM32G474`, `ESP32-S3`, `RP2350`).

---

## Run Locally

Just open `index.html` in any modern browser — no build step, no `npm install`, no backend.

---

## License

MIT — © 2026 **Kaze Labs**
