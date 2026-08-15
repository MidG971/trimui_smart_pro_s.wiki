# Status

> ## 📡 2026-08-14 — WiFi works; the device is headless over the network
> **On-board WiFi (AIC8800D80 SDIO on `mmc1`) is up on hardware** — `wlan0` scans and associates
> (WPA2, 5 GHz VHT). The wall was the power-on sequence: the vendor `sunxi-rfkill` drives **three**
> chip enables (`power_en` PL7 + `chip_en` PM5 + `wlan_regon` PM1) and we were driving only
> `wlan_regon`, so the chip stayed **silent to CMD5**. Add the other two and cap SDIO to **25 MHz**
> (the A523 sunxi-mmc high-speed read sample-phase is uncalibrated → data reads CRC-fail) and it
> comes fully alive. The device now runs **headless**: a Debian rootfs auto-connects WiFi and brings
> up **Tailscale** on boot (a `fake-hwclock` fixes the no-persistent-RTC clock that otherwise breaks
> TLS), so it's reachable over the network without the UART. **Display is deferred to last** while
> the input/audio subsystems get brought up.

> ## 🎉 2026-08-05 — mainline Linux boots to a shell on hardware
> The device now boots the full chain on real silicon: **BROM → SPL → BL31 → U-Boot →
> Linux v7.2-rc3 → busybox shell** (over a UART on PB9/PB10). **SMP, DRAM (1 GiB), microSD/MMC,
> the AXP2202/AXP717 PMIC + regulators, USB2 and RTC are live on hardware.** The **display** is
> now up too: combo-PHY locks, TCON pixel clock correct, DSI + **panel backlight ON** — the last
> blocker is the DE33 mixer *scanout* (no frame reaches the TCON yet). The months-long boot blocker turned
> out to be three SPL-stage config bugs (DRAM params, FIT raw sector, a +8 KiB FIT offset) —
> **not** the long-suspected "A523 U-Boot MMC driver" (boot simply never reached U-Boot).

The board DTS targets **mainline Linux v7.2** (whole series rebased and build-/`dt-validate`-clean).
**Much of the base is now HW-validated** — serial console, storage (microSD + eMMC), USB2 host,
PMIC + regulators, the battery fuel gauge, RTC, the Mali GPU (Panfrost, already upstream), and
**WiFi** (AIC8800 SDIO → `wlan0`). The MIPI-DSI display, PWM backlight and audio rely on **drivers
not yet upstream**; those ship as a patch series + driver sources under
[`kernel/`](https://github.com/MidG971/trimui_mainline_dts/tree/main/kernel) — the display is up to
*backlight-on* (scanout WIP), and backlight/audio still need on-device bring-up.

| Component | Status | Notes |
| :--- | :---: | :--- |
| 8× Cortex-A55 (boot) | 🟢 | **Boots mainline Linux to a shell (SMP, all 8 cores).** Per-cluster cpufreq/DVFS not wired upstream yet — the **real vendor OPP ladders** (little cpu0–3: 408→1416 MHz; big cpu4–7: 408→1800 MHz, turbo to 2160) are transcribed into [`dts/staging/`](https://github.com/MidG971/trimui_mainline_dts/tree/main/dts/staging), blocked on the A523 CPU clock not being exposed upstream + the tcs4838 big-cluster regulator driver — see [[Thermal and DVFS]] |
| PMIC + regulators | 🟢 | **HW-confirmed: AXP2202 @ 0x34 (= AXP717C; mainline `axp717` driver binds) + a second AXP1530 @ 0x36** (the CPU-cluster rail — *not* the tcs4838 earlier guessed). On `r_i2c0`. Regulators + the battery fuel gauge are live on hardware |
| Storage: microSD / eMMC | 🟢 | **Both init on hardware** — microSD (`mmc0`, 50 GiB) + eMMC (`mmc2`, HS200, `p1–p6`). The A523 pin **withstand-voltage** fix (patch `0032`) + per-bank `vcc-pc`/`vcc-pg` supplies were needed for PortC/PortG to come up |
| USB2 host / OTG | 🟢 / 🟡 | **Host works on HW** — a USB-ethernet dongle enumerates (`r8152`). **OTG role-switch still 🟡:** the Type-C `husb311`/vbus-id-detect + AXP drivevbus aren't wired in the DT yet, so gadget-mode + reliable auto host-switch don't work (a powered OTG hub helps). See [[USB-C and DisplayPort]] |
| USB3 (Type-C SS) | 🟠 | Board has USB3 host (vendor dwc3 + GMA340 SuperSpeed mux); drafted in `dts/staging/` pending the in-flight A523 USB3 series upstream |
| USB-C DisplayPort out | 🟠 | The **"usb/dp" port** does USB + **DisplayPort alt-mode** + PD (`husb311` TCPC → `ps8743` mux → `drm_edp` source, svid 0xff01). PD/charging work now — husb311 is upstream (RT1711H rebrand); DP-out needs the ps8743 mux driver + the greenfield A523 DP source — see [[USB-C and DisplayPort]] |
| WiFi (SDIO, mmc1) | 🟢 | **Working on hardware — `wlan0` scans + associates (WPA2, 5 GHz VHT).** Chip = **AIC8800D80**. The bring-up fix (`29f4eee`): the `wifi_pwrseq` must drive **three** enables — `power_en` **PL7** + `chip_en` **PM5** + `wlan_regon` **PM1** (the vendor `sunxi-rfkill` does; driving only `wlan_regon` left the chip **silent to CMD5**). `mmc1` is capped to **25 MHz** (the A523 sunxi-mmc high-speed read sample-phase is uncalibrated → data reads CRC-fail, `RD DCE`). Firmware loads from **`/lib/firmware/aic8800_sdio/`**. Out-of-tree module from warpme `v2025_0926` (fdrv 6.4.3.0) via `kernel/aic8800/`. **BT** (AIC8800 UART HCI on `uart1`) not yet brought up — see [`kernel/aic8800/`](https://github.com/MidG971/trimui_mainline_dts/tree/main/kernel/aic8800) |
| Battery / charger | 🟢 | **HW-verified: charge %, voltage, charge current/status and USB-power detection read live from the AXP717 hardware fuel gauge.** 5000 mAh / 1 A / 4.2 V. The chip's E-gauge means the vendor's 32-point OCV curve isn't needed — only fine %-accuracy calibration remains |
| MIPI-DSI display (4-lane) | 🟡 | **On HW: PHY + TCON + DSI all working, panel backlight ON.** The combo-PHY DISPLL locks (`fd79778`) and the TCON pixel clock is fixed at 93 MHz (`b24145e`) — found the DSI was driving the TCON-TV (CRTC-0 bug) and the combo-PHY was missing its APB clock. **One blocker left: the DE33 mixer scanout** (no frame pushed to the TCON → no lit image yet). Likely route for the last piece = mainline's DE33 mixer (drm-misc-next). See **[[Display Bring-Up]]** |
| PWM backlight | 🟡 | PWM driver ported (`pwm-sun20i`); `pwm-backlight` wired. Builds + dt-validates; needs HW |
| Analog joysticks (GPADC) | 🟠 | GPADC lands **mainline v7.2**; `adc-joystick` nodes drafted in `dts/staging/` (vendor: gpadc0+gpadc1, 2 ch each) |
| Audio codec | 🟡 | ASoC driver + DT integration done (`sun55i-codec`): playback + capture, mixer controls, DAPM, self-registered card, `audio-routing` + speaker amp (PH6), headset/HMIC jack detection. Builds (W=1) + dt-validates clean; thresholds + on-device tuning need HW — see [`docs/AUDIO-CODEC-NOTES.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/AUDIO-CODEC-NOTES.md) |
| Side keys (LRADC) | 🟡 | `lradc@2009800` + 3 keys (Home / Vol±) wired (`sun4i-lradc-keys`); vref + voltages need HW calibration |
| Gamepad / buttons | 🟠 | Power = **AXP2202 PEK**; main D-pad/ABXY via userspace `trimui_inputd` — *not* a pure USB MCU |
| Vibrator / fan (PWM) | 🟡 | `pwm-vibrator` (ch7) + `pwm-fan` (ch10, inverted, cooling-device) nodes added; needs HW |
| Thermal (THS) | 🟠 | A523 THS series in-flight upstream — **v5, near-merge** (Chen-Yu Tsai `Reviewed-by` on 3/5); adds cpu/gpu/ddr sensors + zones. Our `pwm-fan` **active-cooling map** is staged (`dts/staging/trimui-thermal.dtsi`) to hook the zones once it merges — see [[Thermal and DVFS]] |
| GPU (Mali-G57) | 🟢 | **Panfrost binds the Mali-G57 on hardware** (`Initialized panfrost 1.6.0`, id `0x9091`); `&gpu` enabled (`mali-supply` = dcdc2, 920 mV). DVFS OPP table is **being upstreamed** (Juan Manuel's A523 GPU-clock series, v2) into `sun55i-a523.dtsi` → inherited on a kernel rebase (ceiling 600/696 MHz on our rail; the maskdiv clock fix lands with it). See [`docs/GPU-NOTES.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/GPU-NOTES.md) |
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
