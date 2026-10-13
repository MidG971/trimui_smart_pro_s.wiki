# Status

> ## 🖥️ 2026-10 — current state
> Mainline **boots to a shell** with **WiFi+BT, storage, PMIC/battery, USB2 host, the Mali-G57 GPU
> (Panfrost), thermal + fan, warm-reboot, and the full input/audio/peripheral stack** working on
> hardware. The **gamepad** is a complete in-kernel driver (one Xbox-360 pad, FF/rumble). **CPU DVFS:**
> the little cluster scales (408→1416 MHz); the big cluster hangs at boot (parked). The **display lights
> the panel** (full-screen image at 62 MHz) — remaining display work is **colour (YUV↔RGB)**, a
> **panel-IC heat** issue (the DDIC overheats → a "fractal" artifact), and clean upstreaming; a
> 2026-10-09 HW test showed the DE latches via **direct AHB** (so the upstream form drops the BSP RCQ).
> Warm reboot is **fixed** (PMIC power-cycle).
>
> ## 🎮 2026-08-18 — inputs, audio and the side-board peripherals are alive on hardware
> A whole cluster of subsystems came up on real silicon this session — most of them unblocked by **one
> discovery**: **PK15 is the side-board +5 V master enable.** It's a single load-switch gate that feeds the
> two gamepad MCUs, the WS2812 RGB ring **and** the fan — so they were never "board-blocked", just un-gated.
> Driving it (as a fixed-regulator) lit all three at once. **Confirmed working on hardware:** the **side keys**
> (LRADC — an `HOLD_KEY_EN` driver fix; all of Home / Vol±), the **power button** (AXP2202 PEK), the
> **vibrator** (PH12 enable + PWM), **audio analog output** (a codec ramp + reference-LDO fix — on headphones
> *and* the built-in speaker), the **RGB LED ring** (17× WS2812), the **fan**, and **Bluetooth incl. A2DP
> audio** to a headset. The two **gamepad MCUs** now stream (9600-baud serial); a uinput parser is in
> progress. Display scanout remains the last big blocker.

> ## 📡 2026-08-14 — WiFi works; the device is headless over the network
> **On-board WiFi (AIC8800D80 SDIO on `mmc1`) is up on hardware** — `wlan0` scans and associates
> (WPA2, 5 GHz VHT). The wall was the power-on sequence: the vendor `sunxi-rfkill` drives **three**
> chip enables (`power_en` PL7 + `chip_en` PM5 + `wlan_regon` PM1) and we were driving only
> `wlan_regon`, so the chip stayed **silent to CMD5**. Add the other two and cap SDIO to **25 MHz**
> (the A523 sunxi-mmc high-speed read sample-phase is uncalibrated → data reads CRC-fail) and it
> comes fully alive. The device now runs **headless**: a Debian rootfs auto-connects WiFi and brings
> up **Tailscale** on boot (a `fake-hwclock` fixes the no-persistent-RTC clock that otherwise breaks
> TLS), so it's reachable over the network without the UART.

> ## 🎉 2026-08-05 — mainline Linux boots to a shell on hardware
> The device now boots the full chain on real silicon: **BROM → SPL → BL31 → U-Boot →
> Linux v7.2-rc3 → busybox shell** (over a UART on PB9/PB10). **SMP, DRAM (1 GiB), microSD/MMC,
> the AXP2202/AXP717 PMIC + regulators, USB2 and RTC are live on hardware.** The **display** is
> now up too: combo-PHY locks, TCON pixel clock correct, DSI + **panel backlight ON** — the last
> blocker is the DE mixer *scanout* (no frame reaches the TCON yet). The months-long boot blocker turned
> out to be three SPL-stage config bugs (DRAM params, FIT raw sector, a +8 KiB FIT offset) —
> **not** the long-suspected "A523 U-Boot MMC driver" (boot simply never reached U-Boot).

The board DTS + patch series are rebased onto **mainline Linux v7.3-rc7** (builds clean, `dt-validate`-clean),
and the device **dual-boots v7.2-rc3 and v7.3-rc7** via `extlinux`. Of the series we tracked for upstreaming,
two genuinely merged and are dropped on 7.3 — the **pinctrl voltage-withstand** fix and the **AXP20x
power-off/restart**. The **A523 CPU-CCU (cpufreq)**, **THS thermal**, and **audio codec** series were *posted*
upstream but are **not in v7.3-rc7 yet**, so we still carry them (an earlier revision of this page wrongly
called them merged). **On 7.3 hardware:** boot, Wi-Fi/Tailscale, storage and **thermals** (5 zones +
temperature-controlled pwm-fan) are validated; the display binds (per-frame `vblank` updates WIP); **cpufreq
and audio are currently off** on the 7.3 build pending a patch rebase. v7.2-rc3 remains the fully-featured
baseline.
**Most of the system is now HW-validated** — serial console, storage (microSD + eMMC), USB2 host,
PMIC + regulators, the battery fuel gauge, RTC, the Mali GPU (Panfrost, already upstream), **WiFi +
Bluetooth** (AIC8800 SDIO/UART), and — new this session — the **input, audio and side-board peripheral**
subsystems (side keys, power button, vibrator, analog audio, the RGB ring, the fan, and gamepad power).
The **MIPI-DSI display** now **lights the panel** (full-screen image at 62 MHz); the remaining work is
colour (YUV↔RGB), a panel-IC **heat** issue, and clean upstreaming — it, the PWM backlight, and the
audio codec ship as drivers **not yet upstream**, as a patch series + driver sources under
[`kernel/`](https://github.com/MidG971/trimui_smart_pro_s/tree/main/kernel).

| Component | Status | Notes |
| :--- | :---: | :--- |
| 8× Cortex-A55 (boot) + DVFS | 🟢 / 🟡 | **Boots mainline to a shell (SMP, all 8 cores).** CPU DVFS tested on HW via Andre Przywara's A523 CPU-CCU (v3): the **little cluster scales 408→1416 MHz** 🟢; the **big cluster hangs at boot** 🟡 (parked — first big-PLL reprogram; the `readl_relaxed_poll_timeout_atomic` PLL-lock fix is the lead). Big-cluster rail = **axp1530@0x36** (mainline), not the tcs4838 first guessed. Vendor OPP ladders in [`dts/staging/`](https://github.com/MidG971/trimui_smart_pro_s/tree/main/dts/staging) — see [[Thermal and DVFS]] |
| PMIC + regulators | 🟢 | **HW-confirmed: AXP2202 @ 0x34 (= AXP717C; mainline `axp717` driver binds) + a second AXP1530 @ 0x36** (the CPU-cluster rail — *not* the tcs4838 earlier guessed). On `r_i2c0`. Regulators + the battery fuel gauge are live on hardware |
| Storage: microSD / eMMC | 🟢 | **Both init on hardware** — microSD (`mmc0`, 50 GiB) + eMMC (`mmc2`, HS200, `p1–p6`). The A523 pin **withstand-voltage** fix (patch `0032`) + per-bank `vcc-pc`/`vcc-pg` supplies were needed for PortC/PortG to come up |
| USB2 host / OTG | 🟢 / 🟡 | **Host works on HW** — a USB-ethernet dongle enumerates (`r8152`). **OTG role-switch still 🟡:** the Type-C `husb311`/vbus-id-detect + AXP drivevbus aren't wired in the DT yet, so gadget-mode + reliable auto host-switch don't work (a powered OTG hub helps). See [[USB-C and DisplayPort]] |
| USB3 (Type-C SS) | 🟠 | Board has USB3 host (vendor dwc3 + GMA340 SuperSpeed mux); drafted in `dts/staging/` pending the in-flight A523 USB3 series upstream |
| USB-C DisplayPort out | 🟠 | The **"usb/dp" port** does USB + **DisplayPort alt-mode** + PD (`husb311` TCPC → `ps8743` mux → `drm_edp` source, svid 0xff01). PD/charging work now — husb311 is upstream (RT1711H rebrand); DP-out needs the ps8743 mux driver + the greenfield A523 DP source — see [[USB-C and DisplayPort]] |
| WiFi (SDIO, mmc1) | 🟢 | **Working on hardware — `wlan0` scans + associates (WPA2, 5 GHz VHT).** Chip = **AIC8800D80**. The bring-up fix (`29f4eee`): the `wifi_pwrseq` must drive **three** enables — `power_en` **PL7** + `chip_en` **PM5** + `wlan_regon` **PM1** (the vendor `sunxi-rfkill` does; driving only `wlan_regon` left the chip **silent to CMD5**). `mmc1` is capped to **25 MHz** (the A523 sunxi-mmc high-speed read sample-phase is uncalibrated → data reads CRC-fail, `RD DCE`). Firmware loads from **`/lib/firmware/aic8800_sdio/`**. Out-of-tree module from warpme `v2025_0926` (fdrv 6.4.3.0) via `kernel/aic8800/` |
| Bluetooth (AIC8800) | 🟢 | **Working on hardware, incl. A2DP audio to a headset.** Same AIC8800 chip as WiFi; the HCI comes up via the vendor `hciattach` **"aic"** line discipline on `uart1` (mainline BlueZ lacks that type) → `hci0`. It pairs/connects a Bluetooth headset and streams **A2DP** through PulseAudio — which also gives clean audio output independent of the analog codec. Persistence (systemd units) is folded into the rootfs. Cleaner-upstream path = serdev `hci_uart` / `btattach` |
| Battery / charger | 🟢 | **HW-verified: charge %, voltage, charge current/status and USB-power detection read live from the AXP717 hardware fuel gauge.** 5000 mAh / 1 A / 4.2 V. The chip's E-gauge means the vendor's 32-point OCV curve isn't needed — only fine %-accuracy calibration remains |
| Audio codec | 🟢 | **HW-confirmed: analog output works — headphones *and* the built-in speaker** (user heard a 440 Hz tone). Root cause was a driver gap, not analog/DAPM: the mainline A523 codec variant never wrote two analog enables — the DAC output **ramp** (`RAMP_REG` 0x31c bit0) and the **VRP reference LDO** (`POWER_REG` 0x348 bit24). Adding both as DAPM widgets (`kernel/patches/0035`) restored sound; the speaker also needs the **PK15 +5 V** + its PH6 amp enable. **Mic capture** is also fixed on HW (patch `0037` — `arecord` works; acoustic tuning + fan-noise suppression ongoing). (This dev unit's left-speaker cable is physically damaged, so *stereo*-speaker is unverified on it.) See [`docs/AUDIO-CODEC-NOTES.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/docs/AUDIO-CODEC-NOTES.md) |
| MIPI-DSI display (4-lane) | 🟡 | **On HW: the panel shows a full-screen image** at the stock 62 MHz (combo-PHY DISPLL locks, TCON pixel clock correct, DSI + panel up; the ST7703/er68576 reset-polarity was the final first-pixel fix). **Remaining:** colour is still wrong (a **YUV↔RGB** conversion in the DE/DSI output), a **panel-IC heat** issue (the DDIC overheats within ~2 min → a "fractal" artifact — the DSI HS-clock duty, not the backlight), and clean upstreaming. A 2026-10-09 HW test showed the A523 DE latches via **direct AHB** (like H616), so the upstream form **drops the BSP RCQ engine**. See **[[Display Bring-Up]]** |
| PWM backlight | 🟡 | PWM driver ported (`pwm-sun20i`); `pwm-backlight` wired and the panel backlight is on. Brightness-dimming control still needs on-device verification |
| RGB LED ring | 🟢 | **HW-confirmed lit.** 17× WS2812 addressable LEDs via the mainline **`sun50i-a100-ledc`** driver (`/sys/class/leds/rgb:indicator-0..16`, multicolor). Needed `CONFIG_LEDS_SUN50I_A100` + `LEDS_CLASS_MULTICOLOR` enabled **and** the **PK15 +5 V** rail (WS2812 = 5 V) — with the rail up, the ring lights and animates |
| Gamepad / buttons | 🟢 | **Power button = AXP2202 PEK** (logind ignores it so a tap can't shut down a headless unit). The pad is a complete **in-kernel serdev driver**: the two side-board MCUs (`uart5`/`uart7`, 19200-baud RX-only) are merged into **one Xbox-360 pad** ("TRIMUI Player1", 045e:028e) — D-pad as `ABS_HAT0X/Y`, L2/R2 as `ABS_Z/RZ`, Hall sticks scaled to ±32767, and **FF/rumble** — verified on HW (`evtest` + rumble felt) and auto-loads |
| Analog joysticks | 🟢 | **Working** via the gamepad serdev driver — Hall sticks on the side-board MCUs (UART), scaled to ±32767 with per-axis calibration + deadzone (not SoC GPADC). See the Gamepad row |
| Vibrator / fan | 🟢 | **Both HW-confirmed.** Vibrator: PWM motor via **PH12** enable (now also driven as the gamepad's FF/rumble). Fan: `pwm-fan` (ch10, inverted) on the **PK15 +5 V** side-board rail, now **temperature-controlled** by the THS cooling map (was pinned) |
| Thermal (THS) | 🟢 | **Working on HW** — 5 zones read (~37–39 °C idle, calibration good) and the `pwm-fan` is temperature-controlled, via our local THS (patches 0021–0023) + DTB injection. Upstream path = Kalashnikov's A523 THS (now **v6**, two nvmem calibration cells, Reviewed-by wens); switch to it on merge, keeping only our fan cooling-map. See [[Thermal and DVFS]] |
| GPU (Mali-G57) | 🟢 | **Panfrost binds the Mali-G57 on hardware** (`Initialized panfrost 1.6.0`, id `0x9091`); `&gpu` enabled (`mali-supply` = dcdc2, 920 mV). DVFS OPP table is **being upstreamed** (Juan Manuel's A523 GPU-clock series, v2) into `sun55i-a523.dtsi` → inherited on a kernel rebase (ceiling 600/696 MHz on our rail; the maskdiv clock fix lands with it). See [`docs/GPU-NOTES.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/docs/GPU-NOTES.md) |
| VPU | 🔴 | Not in mainline |

**Legend:** 🟢 works · 🟡 present, needs HW verification / in progress · 🟠 partial/stubbed · 🔴 blocked on missing mainline driver.

Many of these were pinned down **before the hardware arrived** by mining the stock
firmware — see [`FIRMWARE-FINDINGS.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/FIRMWARE-FINDINGS.md)
(with a *Methodology* section on how each fact was obtained) and
[`recon.sh`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/recon.sh),
the read-only on-device collector for the remaining facts. The firmware was re-mined at
**v1.0.2 (beta)**: the vendor DTB is byte-identical to v1.0.1 — confirming the findings — and it
yielded the real CPU/GPU OPP ladders above. Submission status lives
in [`docs/UPSTREAM-READINESS.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/docs/UPSTREAM-READINESS.md).

> **Note on validation:** the input/audio/peripheral results above are confirmed on **one** dev unit and
> will be **re-verified with the display up and the system under full load** before anything goes to
> mainline — the display is the gating blocker for that final pass.
