# Thermal and DVFS

How the device measures temperature, cools itself, and scales CPU/GPU frequency —
the groundwork for running it as a sane daily driver. Full technical detail in
[`docs/THERMAL-DVFS-NOTES.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/docs/THERMAL-DVFS-NOTES.md).

Most of the data here was mined from the stock firmware. The vendor device tree is
**byte-identical between firmware v1.0.1 and v1.0.2**, so the frequency/voltage
tables and sensor layout below are current ground truth (pending on-device tuning).

## Where it stands (2026-10)

**THS + the pwm-fan are working on hardware** — 5 zones read (~37–39 °C idle, calibration good) and the
fan is **temperature-controlled** (was pinned), via our local THS (patches 0021–0023) + DTB injection,
pending the upstream THS merge. **CPU DVFS:** the **little cluster scales on HW** (408→1416); the **big
cluster hangs at boot** (parked). **GPU** is enabled and Panfrost binds (DVFS OPP still gated on the
maskdiv fix). The tables below are ground truth + the upstream-adoption plan.

## Thermal sensors (THS) — adopt upstream, don't rewrite

We run THS **locally today** (our patches 0021–0023 — all 5 zones read on HW) and adopt the upstream
series on merge rather than writing our own: **Mikhail Kalashnikov, "A523 THS0/1 controllers"**, now at
**v6** (two SID nvmem calibration cells, `Reviewed-by: Chen-Yu Tsai`; not yet in a release).

| Controller | Base | Sensors |
| :--- | :--- | :--- |
| `ths1` | `0x02009400` | big cores (idx0), little cores (idx1), GPU (idx2) |
| `ths0` | `0x0200a000` | DRAM |

Calibration comes from two SID eFuse cells (0x38, 0x44). The series creates the
zones `cpu0_thermal`, `cpu4_thermal`, `gpu-thermal`, `ddr-thermal` (CPU trips 70/90 °C
passive + 110 °C critical; GPU 60/90 + 110; DDR 110).

> ⚠️ **Adopt the *merged* version, not v5 verbatim.**
> [List review](https://lore.kernel.org/linux-sunxi/20260704171411.1413349-6-iuncuim@gmail.com/)
> flagged two real bugs: the GPU zone's trips node is misnamed `gpu-trips` instead of
> `trips` (so the thermal core silently ignores every GPU trip, including the 110 °C
> critical shutdown), and a calibration guard can abort on valid parts. If we ever carry
> the series before it merges, fix `gpu-trips` → `trips` first.

## Active cooling — the fan (our contribution)

The upstream zones only **passive-throttle cpufreq**; they bind no fan. The board has
a real one, and wiring it up is our piece:

- `pwm_fan` on **PWM0 channel 10 / PB6**, 33 cooling states, already in the board DTS
  (usable manually today).
- [`dts/staging/trimui-thermal.dtsi`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/dts/staging/trimui-thermal.dtsi)
  attaches the fan as an **active cooling device** to the CPU thermal zones. It is
  staged (not built) because it needs the THS series' zone/trip labels.

The vendor `thermald` treats the fan as both a `hwmon` and a thermal `cooling_device`,
ramping it from temperature; the Fn-menu "Fan Level" widget exposes manual override.

## CPU / GPU DVFS

Real per-cluster frequency/voltage ladders (from the vendor OPP tables):

| Domain | Range | Rail |
| :--- | :--- | :--- |
| **CPU little** (cpu0–3) | 408 → **1416 MHz** (0.90 → 1.15 V) | AXP dcdc1 |
| **CPU big** (cpu4–7) | 408 → **1800 MHz** nominal, turbo to 2160 MHz | **axp1530@0x36** (not tcs4838) |
| **GPU** (Mali-G57) | 150 → **600 MHz** (696 on a bin-1 part) | shared fixed-920 mV rail |

These live in [`dts/staging/trimui-cpu-opp.dtsi`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/dts/staging/trimui-cpu-opp.dtsi)
and [`trimui-gpu-opp.dtsi`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/dts/staging/trimui-gpu-opp.dtsi).
The **GPU OPP is now being upstreamed** by Juan Manuel López Carrillo (v2, 2026-08-03):
it fixes the A523 GPU clock — a **cycle-masking divider** the linear model overclocked 25% —
and puts a 150–600 MHz OPP table straight into `sun55i-a523.dtsi`, so our board **inherits it
for free on a kernel rebase** (our staging table is then deleted). On our **fixed 920 mV** rail
the safe ceiling is **600 MHz** (or 696 on a bin-1 part); the vendor's 744/840/888 rows need
1000–1050 mV and are not reachable here. **CPU DVFS** is tested on HW via Andre Przywara's A523 CPU-CCU (v3): the **little cluster scales**
(408→1416), the **big cluster hangs at boot** (parked — the `readl_relaxed_poll_timeout_atomic`
PLL-lock fix, merged `clk-for-7.4`, is the lead). We carry a local CPU-CCU until Andre's merges; the
big-cluster rail is **axp1530@0x36** (mainline), not a blocker.

The vendor's own presets map cleanly to mainline governors — "Performance" =
`performance` governor pinned high, "Normal" = `ondemand` with a ~1 GHz floor.

## What's left

1. ~~THS + fan~~ **working on HW** (local 0021–0023); switch to the upstream two-cell THS on merge, keep our fan map.
2. **CPU little** scales on HW; **big cluster** — pin the boot hang (try the atomic PLL-poll fix) + a serial capture.
3. Adopt Andre's A523 CPU-CCU **v3** on merge (drop our local 0015–0020).
4. GPU OPP: rebase onto the merged GPU-clock series, delete our staging table, read the SID speed bin to confirm 696 MHz.

This is Phase 7 of the **[[Bring-Up Runbook]]** and needs the device on the bench.
