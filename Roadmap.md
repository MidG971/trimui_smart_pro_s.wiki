# Roadmap

The plan is deliberately simple and **has no timeline** — this is a hobby effort,
and correctness comes before speed.

## Right now: mainline bring-up in progress 🔬

The device is **in hand** and mainline Linux **boots to a shell on real silicon**
(BROM → SPL → BL31 → U-Boot → Linux v7.2 → shell). Much of the base is HW-validated —
SMP, DRAM, microSD/eMMC, PMIC + regulators, the battery gauge, USB2 host, RTC, the Mali
GPU (Panfrost), and **on-board WiFi** (AIC8800 → `wlan0`). It now runs **headless**,
auto-connecting WiFi + **Tailscale** on boot, so it's reachable over the network without
the UART. The **input / audio / peripheral** subsystems are now up (a full in-kernel **gamepad** with
rumble, **thermal + fan**, **warm-reboot**). Current focus is the **display** (it now **lights the
panel** — open items are colour, a panel-IC heat issue, and clean upstreaming) and the **big CPU
cluster** DVFS boot-hang. See **[[Status]]** and the **[[Bring-Up Runbook]]**.

## The bring-up arc 🔬

Getting the Trimui Smart Pro S running well on a **mainline** kernel — not the vendor
5.15 blob:

1. ✅ **Boot the base on real silicon** — mainline U-Boot + a mainline kernel from
   microSD: serial console, microSD/eMMC, USB2, PMIC. *(Done — boots to a shell.)*
2. ✅ **Resolve the hardware-gated unknowns** — PMIC = **AXP2202 @ 0x34 (AXP717C) +
   AXP1530 @ 0x36**, WiFi = **AIC8800D80**, storage map, gamepad = **MCU-over-UART** (serdev). *(Done.)*
3. 🔬 **Land the missing subsystems** — ✅ WiFi, **Bluetooth**, the **gamepad** (in-kernel, rumble),
   **analog audio** + mic capture, **thermal + fan**, **warm-reboot**, **GPU** (Panfrost); **in
   progress:** the **display** (panel lights — colour + panel-IC heat + clean upstreaming) and **CPU
   DVFS** (little scales; big-cluster boot-hang); **remaining:** USB3, DisplayPort-out over USB-C, and
   USB OTG/gadget. Several track in-flight upstream series — see **[[Status]]**, **[[Thermal and
   DVFS]]** and **[[USB-C and DisplayPort]]**.
4. **Upstream** what's general: the board DTS plus the A523 SoC drivers/bindings.

## Next: make it a great daily driver ⚡

Once it runs, tune it for everyday handheld use: CPU/GPU DVFS + OPP tables,
thermal/fan curves, battery life + charging behaviour, suspend/resume, audio
quality, input latency, boot time. A head start is already on hardware — **THS + the temperature-controlled fan work today** (local), the
**little CPU cluster scales**, and the vendor OPP ladders live in `dts/staging/`; the rest waits on the
upstream CPU-CCU + THS merges and the big-cluster boot-hang (see [[Thermal and DVFS]]).

## Always: stay current with upstream 🔄

Keep the tree **maintained against future kernels** as upstream moves — rebasing
the patch series, fixing API churn, and dropping our out-of-tree carries as the
in-flight series (display, GPADC, THS thermal, USB3) merge.

## Out of scope (for now) 🚫

Some on-die blocks are deliberately **not** on the roadmap. The A523's **NPU**
(~2 TOPS), its **E906 RISC-V** coprocessor, and its **HiFi4** audio DSP are all
present in silicon but **dormant** — the stock firmware ships no runtime for them,
and none has a mainline driver. They add nothing to a gaming handheld's core
experience, so bring-up effort goes elsewhere. The **CedarX video engine** can
encode/decode in hardware, but mainline's `cedrus` is decode-only and doesn't cover
the A523 yet, so gameplay recording is software-encoded. Any of these would be a
standalone reverse-engineering *research project* rather than part of the port — a
welcome contribution if someone's motivated, but not a blocker for anything.
(See **[[Hardware Overview]]**.)

These three goals — **mainline → daily driver → forward-maintained** — are the
frame for contributions. See **[[Contributing and Getting Help]]**.
