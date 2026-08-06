# Thermal and DVFS

How the device measures temperature, cools itself, and scales CPU/GPU frequency —
the groundwork for running it as a sane daily driver. Full technical detail in
[`docs/THERMAL-DVFS-NOTES.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/THERMAL-DVFS-NOTES.md).

Most of the data here was mined from the stock firmware. The vendor device tree is
**byte-identical between firmware v1.0.1 and v1.0.2**, so the frequency/voltage
tables and sensor layout below are current ground truth (pending on-device tuning).

## Thermal sensors (THS) — adopt upstream, don't rewrite

There is an in-flight mainline series that fully covers the A523 sensors:
**Mikhail Kalashnikov, "Allwinner: A523: add support for A523 THS0/1 controllers"**,
latest **v5** (based on 7.2-rc1, `Reviewed-by: Chen-Yu Tsai` on 3/5 patches — close
to merge, not yet in a release). We adopt it when it merges rather than writing our own.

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
- [`dts/staging/trimui-thermal.dtsi`](https://github.com/MidG971/trimui_mainline_dts/blob/main/dts/staging/trimui-thermal.dtsi)
  attaches the fan as an **active cooling device** to the CPU thermal zones. It is
  staged (not built) because it needs the THS series' zone/trip labels.

The vendor `thermald` treats the fan as both a `hwmon` and a thermal `cooling_device`,
ramping it from temperature; the Fn-menu "Fan Level" widget exposes manual override.

## CPU / GPU DVFS

Real per-cluster frequency/voltage ladders (from the vendor OPP tables):

| Domain | Range | Rail |
| :--- | :--- | :--- |
| **CPU little** (cpu0–3) | 408 → **1416 MHz** (0.90 → 1.15 V) | AXP dcdc1 |
| **CPU big** (cpu4–7) | 408 → **1800 MHz** nominal, turbo to 2160 MHz | tcs4838 |
| **GPU** (Mali-G57) | 150 → **600 MHz** (696 on a bin-1 part) | shared fixed-920 mV rail |

These live in [`dts/staging/trimui-cpu-opp.dtsi`](https://github.com/MidG971/trimui_mainline_dts/blob/main/dts/staging/trimui-cpu-opp.dtsi)
and [`trimui-gpu-opp.dtsi`](https://github.com/MidG971/trimui_mainline_dts/blob/main/dts/staging/trimui-gpu-opp.dtsi).
The **GPU OPP is now being upstreamed** by Juan Manuel López Carrillo (v2, 2026-08-03):
it fixes the A523 GPU clock — a **cycle-masking divider** the linear model overclocked 25% —
and puts a 150–600 MHz OPP table straight into `sun55i-a523.dtsi`, so our board **inherits it
for free on a kernel rebase** (our staging table is then deleted). On our **fixed 920 mV** rail
the safe ceiling is **600 MHz** (or 696 on a bin-1 part); the vendor's 744/840/888 rows need
1000–1050 mV and are not reachable here. **CPU DVFS** is still blocked on the A523 **CPU clock
unit** (`ccu-sun55i-a523-cpu.c`) that `cpufreq-dt` needs — Juan's offered next follow-up, which
we've asked for (with a Trimui `Tested-by` offer) — plus the big-cluster regulator.

The vendor's own presets map cleanly to mainline governors — "Performance" =
`performance` governor pinned high, "Normal" = `ondemand` with a ~1 GHz floor.

## What's left

1. THS series merges → rebase; sensors read temperature.
2. Enable `trimui-thermal.dtsi`; tune fan trips + governor against measured temps.
3. The A523 CPU clock unit (`ccu-sun55i-a523-cpu.c`) + the big-cluster regulator land → enable CPU `cpufreq-dt`.
4. GPU OPP: rebase onto the merged GPU-clock series, delete our staging table, read the SID speed bin to confirm 696 MHz.

This is Phase 7 of the **[[Bring-Up Runbook]]** and needs the device on the bench.
