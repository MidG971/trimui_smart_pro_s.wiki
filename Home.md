# Trimui Smart Pro S — Mainline Linux

> **🎉 Milestone (2026-08-05):** mainline Linux now **boots to a shell on hardware** (SPL → BL31 → U-Boot → Linux → shell). The DE33 display pipeline binds (`card0` + panel attached); the mixer scanout is the last blocker. See [[Status]] / [[Display Bring-Up]].

Mainline Linux bring-up for the **Trimui Smart Pro S** retro-gaming handheld
(board `A523-PRO2-AXP717C`, model TG5050), built on the Allwinner **A523**
(`sun55iw3p1`). The goal: a clean, upstreamable device tree plus the missing SoC
drivers — then a well-tuned daily driver, kept current with future kernels.

> ⚠️ **Experimental — brick risk.** Flashing or FEL-booting custom firmware can
> permanently brick your device. No warranty; use entirely at your own risk. Full
> disclaimer in the [README](https://github.com/MidG971/trimui_mainline_dts#readme).

## Where things stand

The device **hasn't arrived yet**, so hardware bring-up hasn't started —
everything so far is build- and `dt-validate`-verified, pre-hardware. The base —
serial console, microSD/eMMC, USB2, PMIC + regulators, RTC, the LEDC RGB array,
WiFi-SDIO sequencing + BT UART, and the Mali GPU (Panfrost) — builds against
mainline **v7.1** and is `dt-validate`-clean. The MIPI-DSI display, PWM backlight
and audio ship as an out-of-tree patch series, pending hardware validation and
upstreaming.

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
