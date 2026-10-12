# Hardware Overview

What the silicon actually is, distilled from the decompiled vendor device tree and
the stock firmware. This is the short version — the full truth table (with vendor
DTB citations) is in
[`PORTING-NOTES.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/PORTING-NOTES.md),
and the validated pin map in
[`docs/BOARD-PINMAP.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/docs/BOARD-PINMAP.md).

| Subsystem | What it is |
| :--- | :--- |
| **SoC** | Allwinner **A523** (`sun55iw3p1`), 8× Cortex-A55 in two clusters — little ≤1.416 GHz, big ≤1.8 GHz (2.16 GHz turbo bins). Board `A523-PRO2-AXP717C`, model TG5050. |
| **Main PMIC** | **AXP2202 @ `0x34`** on **`r_i2c0`** (S-TWI0, PL0/PL1) — *not* `i2c0`. Confirmed on HW; the mainline **axp20x** driver binds (reports AXP717). Big-cluster rail = **AXP1530 @ 0x36**. |
| **CPU supply** | Dual-cluster: little → AXP717 `dcdc1`; big → **AXP1530 @ 0x36** `dcdc1` (confirmed on HW; the tcs4838 @ 0x41 first guessed is absent). |
| **DRAM** | LPDDR4, 1200 MHz / 2400 MT/s, `dcdc3` @ 1.10 V. Board-specific timings decoded from vendor boot0 → [`uboot/DRAM-PARAMS.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/uboot/DRAM-PARAMS.md). |
| **eMMC** | `mmc2`, 8-bit, HS200/HS400 1.8 V, non-removable (PC pins). |
| **microSD** | `mmc0`, 4-bit, CD = **PF6** active-low, UHS. |
| **WiFi / BT** | **AICSemi AIC8800** (D80/DC) — SDIO on `mmc1`, BT over UART1. Control on **R_PIO Port M** (regon PM1, hostwake PM0, chip_en PM5; BT rst/wake/hostwake PM2/3/4). Out-of-tree module. |
| **Display** | Panel on **DSI1**, 4-lane RGB888, **720×1280@60**, 62 MHz pclk. Lanes **PD10–PD19**, reset **PD22** (120 ms). Backlight = PWM0 ch0 on PD23. Full MIPI DCS init blob lives in the vendor DTB. |
| **Analog sticks** | **Hall sensors read by the two gamepad MCUs over UART** (uart5/uart7), published by the in-kernel serdev gamepad driver — *not* SoC GPADC (the earlier GPADC-stick assumption was dropped on HW). |
| **Buttons** | **No gpio-keys** — power = AXP2202 PEK; Vol/Home = LRADC (`lradc@2009800`, 3 keys); the main pad (D-pad/ABXY/sticks/rumble) via an **in-kernel serdev driver** (one virtual Xbox360 pad), replacing the vendor `trimui_inputd` daemon. |
| **Audio** | Integrated A523 codec (`codec@7110000`), DAC L/R + 3 ADC + lineout/HP + jack; speaker-amp enable on PH6. |
| **USB** | USB-C = USB2 OTG + **USB3** host (vendor dwc3 + GMA340 SuperSpeed mux, sel PH7 / oe PH8); plus internal USB2 host ports. |
| **LEDs** | 17-LED WS2812-style RGB array on **PH19** via the LEDC controller (upstream). |
| **Fan / vibrator** | PWM fan (ch10, inverted, 32 cooling levels) + vibrator (ch7). |
| **NPU** | Allwinner NPU (`npu@7122000`, ~2 TOPS, 546 / 696 MHz), DT-enabled but **dormant** — the stock firmware ships no runtime, and there is no mainline driver. Off the roadmap. |

**On-die accelerators we're *not* targeting.** Besides the NPU, the A523 carries an
**E906 RISC-V** coprocessor and a **HiFi4** audio DSP — both present in silicon but
dormant (the stock firmware loads no firmware onto them) and with no mainline driver,
so they're off the port's roadmap. The **CedarX video engine** (`ve@1c0e000`) can
decode *and* encode H.264/JPEG in hardware, but mainline's sunxi codec (`cedrus`) is
**decode-only** and doesn't cover the A523 yet — so video, including gameplay
recording, is **software-encoded** for now. Visual effects like CRT/VHS are GPU shaders
(RetroArch/Panfrost), not an NPU job.

GPIO encoding in the vendor DTS uses two controllers — `&pio` (banks A–K) and
`&r_pio` (PL/PM). Mind the phandle when decoding pins; see
[`docs/BOARD-PINMAP.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/docs/BOARD-PINMAP.md).

Register-level references (Allwinner A523 datasheet + User Manual) are
**confidential** and kept off the repo; the chapter→page map and peripheral memory
map are in
[`docs/A523-DOCS-INDEX.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/docs/A523-DOCS-INDEX.md).
