# Trimui Smart Pro S — Mainline Linux

> **📡 Milestone (2026-08-14):** **on-board WiFi works** — AIC8800D80 → `wlan0` scans + associates (WPA2, 5 GHz), and the device runs **headless**: WiFi + Tailscale auto-start on boot, reachable over the network without the UART. Earlier (**2026-08-05**) mainline Linux reached a **shell on hardware** (SPL → BL31 → U-Boot → Linux → shell). Display scanout is deferred to last (backlight is on). See [[Status]].

Mainline Linux bring-up for the **Trimui Smart Pro S** retro-gaming handheld
(board `A523-PRO2-AXP717C`, model TG5050), built on the Allwinner **A523**
(`sun55iw3p1`). The goal: a clean, upstreamable device tree plus the missing SoC
drivers — then a well-tuned daily driver, kept current with future kernels.

> ⚠️ **Experimental — brick risk.** Flashing or FEL-booting custom firmware can
> permanently brick your device. No warranty; use entirely at your own risk. Full
> disclaimer in the [README](https://github.com/MidG971/trimui_mainline_dts#readme).

## Where things stand

The device is **in hand** and mainline Linux **boots to a shell on hardware** (v7.2).
Much of the base is **HW-validated** — serial console, microSD/eMMC, USB2 host, PMIC +
regulators, the battery fuel gauge, RTC, the Mali GPU (Panfrost), and **WiFi** (AIC8800
SDIO → `wlan0`, the device reachable **headless over Tailscale**). The MIPI-DSI display,
PWM backlight and audio ship as an out-of-tree patch series; the display is up to
*backlight-on* (scanout WIP, deferred to last), and backlight/audio still need on-device
bring-up.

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
[repository](https://github.com/MidG971/trimui_mainline_dts).
