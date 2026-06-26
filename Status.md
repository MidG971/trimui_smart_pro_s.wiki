# Status

The board DTS targets **mainline Linux v7.1**. The base — serial console, storage
(microSD/eMMC), USB2, PMIC + regulators, RTC, the LEDC RGB array, the WiFi SDIO
slot (power/reset sequencing) + BT UART, the Mali GPU (Panfrost, already
upstream), and the PWM fan/vibrator — builds against mainline and produces a
valid, `dt-validate`-clean DTB. The MIPI-DSI display, PWM backlight and audio rely
on **drivers not yet upstream**; those ship as a patch series + driver sources
under [`kernel/`](https://github.com/MidG971/trimui_mainline_dts/tree/main/kernel)
(build + dt-validate clean, **not yet validated on hardware**).

| Component | Status | Notes |
| :--- | :---: | :--- |
| 8× Cortex-A55 (boot) | 🟢 | Boots at bootloader voltage; per-cluster cpufreq/DVFS not wired upstream yet — draft OPP tables in [`dts/staging/`](https://github.com/MidG971/trimui_mainline_dts/tree/main/dts/staging) (blocked on the A523 CPU clock not being exposed upstream + the tcs4838 big-cluster regulator driver) |
| AXP717 PMIC + regulators | 🟡 | On `r_i2c0`. Vendor fw drives it as **axp2202**; silk says AXP717C — read i2c ID@0x34 on HW to settle |
| Storage: microSD / eMMC | 🟡 | Nodes + supplies set; rails tagged VERIFY |
| USB2 host / OTG | 🟡 | Controllers enabled; VBUS/ID GPIOs need HW verification |
| USB3 (Type-C SS) | 🟠 | Board has USB3 host (vendor dwc3 + GMA340 SuperSpeed mux); drafted in `dts/staging/` pending the in-flight A523 USB3 series upstream |
| WiFi/BT (SDIO, mmc1) | 🟠 | **Chip = AICSemi AIC8800** (D80/DC); power/reset sequencing wired (`wifi_pwrseq`, BT on UART1 w/ RTS-CTS). Needs the out-of-tree aic8800 module |
| Battery / charger | 🟠 | **5000 mAh design, 1000 mA charge** (from vendor DTB); OCV table still needs porting |
| MIPI-DSI display (4-lane) | 🟡 | DSI host + combo-PHY + TCON-LCD + panel drivers written, dt-validate clean; the **DE3.5 mixer/CRTC** (lit pixel) is the remaining blocker. Not upstream; needs HW — see **[[Display Bring-Up]]** |
| PWM backlight | 🟡 | PWM driver ported (`pwm-sun20i`); `pwm-backlight` wired. Builds + dt-validates; needs HW |
| Analog joysticks (GPADC) | 🟠 | GPADC lands **mainline v7.2**; `adc-joystick` nodes drafted in `dts/staging/` (vendor: gpadc0+gpadc1, 2 ch each) |
| Audio codec | 🟡 | ASoC driver + DT integration done (`sun55i-codec`): playback + capture, mixer controls, DAPM, self-registered card, `audio-routing` + speaker amp (PH6), headset/HMIC jack detection. Builds (W=1) + dt-validates clean; thresholds + on-device tuning need HW — see [`docs/AUDIO-CODEC-NOTES.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/AUDIO-CODEC-NOTES.md) |
| Side keys (LRADC) | 🟡 | `lradc@2009800` + 3 keys (Home / Vol±) wired (`sun4i-lradc-keys`); vref + voltages need HW calibration |
| Gamepad / buttons | 🟠 | Power = **AXP2202 PEK**; main D-pad/ABXY via userspace `trimui_inputd` — *not* a pure USB MCU |
| Vibrator / fan (PWM) | 🟡 | `pwm-vibrator` (ch7) + `pwm-fan` (ch10, inverted, cooling-device) nodes added; needs HW |
| Thermal (THS) | 🔴 | In-flight upstream (A523 THS series, not yet merged); the `pwm-fan` cooling-map hooks the zones once it lands |
| GPU (Mali-G57) | 🟡 | **Upstream** (Panfrost, Valhall-JM); `&gpu` **enabled** (`mali-supply` = AXP2202 dcdc2). Optional DVFS OPP table (150–600 MHz) in `dts/staging/`. Needs HW — see [`docs/GPU-NOTES.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/GPU-NOTES.md) |
| VPU | 🔴 | Not in mainline |

**Legend:** 🟢 works · 🟡 present, needs HW verification · 🟠 partial/stubbed · 🔴 blocked on missing mainline driver.

Many of these were pinned down **before the hardware arrived** by mining the stock
firmware — see [`FIRMWARE-FINDINGS.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/FIRMWARE-FINDINGS.md)
(with a *Methodology* section on how each fact was obtained) and
[`recon.sh`](https://github.com/MidG971/trimui_mainline_dts/blob/main/recon.sh),
the read-only on-device collector for the remaining facts. Submission status lives
in [`docs/UPSTREAM-READINESS.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/UPSTREAM-READINESS.md).
