# Roadmap

The plan is deliberately simple and **has no timeline** — this is a hobby effort,
and correctness comes before speed.

## Right now: device inbound ⏳

The device is **on its way** (arriving in the coming weeks). Pre-hardware prep is
essentially done — the board DTS, the out-of-tree driver/patch series, and the
U-Boot DRAM retarget are all build- and `dt-validate`-verified, and the day-one
recon script now also captures the full PMIC register dump and the live Type-C /
DisplayPort state — so the moment hardware lands, bring-up can begin from the
**[[Bring-Up Runbook]]**.

## First: deep mainline bring-up 🔬

Once the device is in hand, the whole focus is getting the Trimui Smart Pro S
running well on a **mainline** kernel — not the vendor 5.15 blob:

1. **Boot the base on real silicon** — brick-safe FEL RAM-boot of mainline U-Boot,
   then a mainline kernel from microSD: serial console, microSD/eMMC, USB2, PMIC.
   See **[[Bring-Up Runbook]]**.
2. **Resolve the hardware-gated unknowns** — PMIC ID (datasheet evidence now
   strongly favours **axp717**; the i2c read confirms), the populated CPU
   regulator, the AIC8800 WiFi variant, the gamepad input source, and the eMMC
   partition map — then lock the device tree to what's actually there.
3. **Land the missing subsystems** — MIPI-DSI display (including the **DE3.5
   mixer/CRTC**, the lit-pixel blocker), PWM backlight, audio codec, analog sticks
   (GPADC), WiFi/BT (AIC8800), USB3, and DisplayPort-out over USB-C. Several of
   these track in-flight upstream series — see **[[Status]]**, **[[Thermal and DVFS]]**
   and **[[USB-C and DisplayPort]]**.
4. **Upstream** what's general: the board DTS plus the A523 SoC drivers/bindings.

## Next: make it a great daily driver ⚡

Once it runs, tune it for everyday handheld use: CPU/GPU DVFS + OPP tables,
thermal/fan curves, battery life + charging behaviour, suspend/resume, audio
quality, input latency, boot time. A head start is already in the tree — the real
vendor OPP ladders and a `pwm-fan` active-cooling map are drafted in `dts/staging/`,
waiting on the upstream CPU-clock/regulator and THS hooks (see [[Thermal and DVFS]]).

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
