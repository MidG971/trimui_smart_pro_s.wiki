# Trimui Smart Pro S — Mainline Linux

> **🎮 Milestone (2026-08-18):** **inputs, audio and the side-board peripherals are alive on hardware** — side keys, the power button, the vibrator, **analog audio** (headphones + speaker), the **RGB LED ring**, the fan, and **Bluetooth incl. A2DP audio**; the two gamepad MCUs are now a complete in-kernel pad. Most were unblocked by one gate — **PK15, the side-board +5 V master enable**. Earlier (**2026-08-14**) **on-board WiFi** came up (AIC8800D80 → `wlan0`, WPA2/5 GHz) and the device went **headless**: WiFi + Tailscale auto-start on boot. Before that (**2026-08-05**) mainline Linux reached a **shell on hardware** (SPL → BL31 → U-Boot → Linux → shell). The display now lights the panel (colour / heat / upstream remain). See [[Status]].

Mainline Linux bring-up for the **Trimui Smart Pro S** retro-gaming handheld
(board `A523-PRO2-AXP717C`, model TG5050), built on the Allwinner **A523**
(`sun55iw3p1`). The goal: a clean, upstreamable device tree plus the missing SoC
drivers — then a well-tuned daily driver, kept current with future kernels.

> ⚠️ **Experimental — brick risk.** Flashing or FEL-booting custom firmware can
> permanently brick your device. No warranty; use entirely at your own risk. Full
> disclaimer in the [README](https://github.com/MidG971/trimui_smart_pro_s#readme).

## Where things stand

The device is **in hand** and mainline Linux **boots to a shell on hardware** (v7.2).
Most of the system is **HW-validated** — serial console, microSD/eMMC, USB2 host, PMIC +
regulators, the battery fuel gauge, RTC, the Mali GPU (Panfrost), **WiFi + Bluetooth**
(AIC8800, the device reachable **headless over Tailscale**), and — new — the **input,
audio and side-board peripheral** subsystems (side keys, power button, vibrator, analog
audio, the RGB ring, the temperature-controlled fan, and the full gamepad — one Xbox-360 pad with
rumble). The little **CPU cluster** scales (DVFS); the big cluster hangs at boot (parked). The
**MIPI-DSI display** now **lights the panel** (full-screen image at 62 MHz); the remaining display work
is **colour (YUV↔RGB)**, a **panel-IC heat** issue, and clean upstreaming (a 2026-10 HW test showed the
DE latches via direct AHB, so the upstream form drops the BSP RCQ). It, the PWM backlight and the audio
codec ship as an out-of-tree patch series.

See **[[Status]]** for the per-subsystem table and **[[Roadmap]]** for the plan.

## Help wanted 🙏

This is a solo effort and **more hands are very welcome** — especially anyone who
owns the device and can capture hardware facts or test patches.

- 📣 **Reddit call for help:** https://www.reddit.com/r/trimui/comments/1ug6411/help_wanted_trimui_smart_pro_s_mainline_kernel/
- 🛠️ **Start here:** **[[Contributing and Getting Help]]**

## Navigate

- **[[Roadmap]]** — the plan: deep mainline first, then optimization
- **[[Status]]** — per-subsystem status table
- **[[Hardware Overview]]** — what the silicon actually is (truth table)
- **[[Bring-Up Runbook]]** — day-1 on a real device
- **[[Building]]** — compile the DTB + kernel
- **[[Display Bring-Up]]** — the display pipeline (the biggest blocker)
- **[[Contributing and Getting Help]]**

The code, issues, and full technical notes live in the
[repository](https://github.com/MidG971/trimui_smart_pro_s).
