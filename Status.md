# Status

> ## 🎉 2026-08-05 — mainline Linux boots to a shell on hardware
> The device now boots the full chain on real silicon: **BROM → SPL → BL31 → U-Boot →
> Linux v7.2-rc3 → busybox shell** (over a UART on PB9/PB10). **SMP, DRAM (1 GiB), microSD/MMC,
> the AXP2202/AXP717 PMIC + regulators, USB2 and RTC are live on hardware.** The **display** is
> now up too: combo-PHY locks, TCON pixel clock correct, DSI + **panel backlight ON** — the last
> blocker is the DE33 mixer *scanout* (no frame reaches the TCON yet). The months-long boot blocker turned
> out to be three SPL-stage config bugs (DRAM params, FIT raw sector, a +8 KiB FIT offset) —
> **not** the long-suspected "A523 U-Boot MMC driver" (boot simply never reached U-Boot).

The board DTS targets **mainline Linux v7.2** (whole series rebased and build-/`dt-validate`-clean on
v7.2-rc1). The base — serial console, storage
(microSD/eMMC), USB2, PMIC + regulators, RTC, the LEDC RGB array, the WiFi SDIO
slot (power/reset sequencing) + BT UART, the Mali GPU (Panfrost, already
upstream), and the PWM fan/vibrator — builds against mainline and produces a
valid, `dt-validate`-clean DTB. The MIPI-DSI display, PWM backlight and audio rely
on **drivers not yet upstream**; those ship as a patch series + driver sources
under [`kernel/`](https://github.com/MidG971/trimui_mainline_dts/tree/main/kernel)
(build + dt-validate clean, **not yet validated on hardware**).

| Component | Status | Notes |
| :--- | :---: | :--- |
| 8× Cortex-A55 (boot) | 🟢 | **Boots mainline Linux to a shell (SMP, all 8 cores).** Per-cluster cpufreq/DVFS not wired upstream yet — the **real vendor OPP ladders** (little cpu0–3: 408→1416 MHz; big cpu4–7: 408→1800 MHz, turbo to 2160) are transcribed into [`dts/staging/`](https://github.com/MidG971/trimui_mainline_dts/tree/main/dts/staging), blocked on the A523 CPU clock not being exposed upstream + the tcs4838 big-cluster regulator driver — see [[Thermal and DVFS]] |
| AXP717 PMIC + regulators | 🟡 | On `r_i2c0`. The **AXP717C datasheet register map matches mainline's `axp717` driver** and the vendor rail map fits it, so `x-powers,axp717` is the strong favourite (board silk + Allwinner reference design agree; vendor fw just names it `axp2202`). AXP717C has no chip-ID register, so a full `i2cdump` at 0x34 on HW is the final confirmation |
| Storage: microSD / eMMC | 🟡 | Nodes + supplies set; rails tagged VERIFY |
| USB2 host / OTG | 🟡 | Controllers enabled. The **"usb/dp" port hosts adapters** (keyboard/mouse/Ethernet) via a Type-C **role-switch** — added to the sunxi MUSB driver (patch `0013`) + `husb311`/connector wired, since the board has no ID pin; the port stays a PD sink (keeps charging) while flipping to host. Build + `dt-validate` clean; needs HW — see [[USB-C and DisplayPort]] |
| USB3 (Type-C SS) | 🟠 | Board has USB3 host (vendor dwc3 + GMA340 SuperSpeed mux); drafted in `dts/staging/` pending the in-flight A523 USB3 series upstream |
| USB-C DisplayPort out | 🟠 | The **"usb/dp" port** does USB + **DisplayPort alt-mode** + PD (`husb311` TCPC → `ps8743` mux → `drm_edp` source, svid 0xff01). PD/charging work now — husb311 is upstream (RT1711H rebrand); DP-out needs the ps8743 mux driver + the greenfield A523 DP source — see [[USB-C and DisplayPort]] |
| WiFi/BT (SDIO, mmc1) | 🟡 | **Chip = AICSemi AIC8800** (D80/DC); power/reset sequencing wired (`wifi_pwrseq`, BT on UART1 w/ RTS-CTS). **Out-of-tree module builds clean on v7.2** — WiFi + BT, from warpme's `v2025_0926` snapshot (fdrv 6.4.3.0, matches stock fw) via `kernel/aic8800/` + a 3-hunk delta. Needs on-device probe (D80 vs DC) — see [`kernel/aic8800/`](https://github.com/MidG971/trimui_mainline_dts/tree/main/kernel/aic8800) |
| Battery / charger | 🟡 | **5000 mAh, 1 A charge, 4.2 V** (from vendor DTB). `simple-battery` node wired to the AXP717 via `monitored-battery` (builds, dt-validate clean). Mainline's `axp717` driver uses the chip's **hardware fuel gauge** for charge %, so the vendor's 32-point OCV curve isn't needed — only on-device %-accuracy calibration remains |
| MIPI-DSI display (4-lane) | 🟡 | **On HW: PHY + TCON + DSI all working, panel backlight ON.** The combo-PHY DISPLL locks (`fd79778`) and the TCON pixel clock is fixed at 93 MHz (`b24145e`) — found the DSI was driving the TCON-TV (CRTC-0 bug) and the combo-PHY was missing its APB clock. **One blocker left: the DE33 mixer scanout** (no frame pushed to the TCON → no lit image yet). Likely route for the last piece = mainline's DE33 mixer (drm-misc-next). See **[[Display Bring-Up]]** |
| PWM backlight | 🟡 | PWM driver ported (`pwm-sun20i`); `pwm-backlight` wired. Builds + dt-validates; needs HW |
| Analog joysticks (GPADC) | 🟠 | GPADC lands **mainline v7.2**; `adc-joystick` nodes drafted in `dts/staging/` (vendor: gpadc0+gpadc1, 2 ch each) |
| Audio codec | 🟡 | ASoC driver + DT integration done (`sun55i-codec`): playback + capture, mixer controls, DAPM, self-registered card, `audio-routing` + speaker amp (PH6), headset/HMIC jack detection. Builds (W=1) + dt-validates clean; thresholds + on-device tuning need HW — see [`docs/AUDIO-CODEC-NOTES.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/AUDIO-CODEC-NOTES.md) |
| Side keys (LRADC) | 🟡 | `lradc@2009800` + 3 keys (Home / Vol±) wired (`sun4i-lradc-keys`); vref + voltages need HW calibration |
| Gamepad / buttons | 🟠 | Power = **AXP2202 PEK**; main D-pad/ABXY via userspace `trimui_inputd` — *not* a pure USB MCU |
| Vibrator / fan (PWM) | 🟡 | `pwm-vibrator` (ch7) + `pwm-fan` (ch10, inverted, cooling-device) nodes added; needs HW |
| Thermal (THS) | 🟠 | A523 THS series in-flight upstream — **v5, near-merge** (Chen-Yu Tsai `Reviewed-by` on 3/5); adds cpu/gpu/ddr sensors + zones. Our `pwm-fan` **active-cooling map** is staged (`dts/staging/trimui-thermal.dtsi`) to hook the zones once it merges — see [[Thermal and DVFS]] |
| GPU (Mali-G57) | 🟡 | **Upstream** (Panfrost, Valhall-JM); `&gpu` **enabled** (`mali-supply` = dcdc2, fixed 920 mV). DVFS OPP table is **being upstreamed** (Juan Manuel's A523 GPU-clock series, v2) into `sun55i-a523.dtsi` → we inherit it on a kernel rebase (ceiling 600/696 MHz on our rail; the maskdiv clock fix lands with it). See [`docs/GPU-NOTES.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/GPU-NOTES.md) |
| VPU | 🔴 | Not in mainline |

**Legend:** 🟢 works · 🟡 present, needs HW verification · 🟠 partial/stubbed · 🔴 blocked on missing mainline driver.

Many of these were pinned down **before the hardware arrived** by mining the stock
firmware — see [`FIRMWARE-FINDINGS.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/FIRMWARE-FINDINGS.md)
(with a *Methodology* section on how each fact was obtained) and
[`recon.sh`](https://github.com/MidG971/trimui_mainline_dts/blob/main/recon.sh),
the read-only on-device collector for the remaining facts. The firmware was re-mined at
**v1.0.2 (beta)**: the vendor DTB is byte-identical to v1.0.1 — confirming the findings — and it
yielded the real CPU/GPU OPP ladders above. Submission status lives
in [`docs/UPSTREAM-READINESS.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/UPSTREAM-READINESS.md).
