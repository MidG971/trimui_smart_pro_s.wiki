# Roadmap

The plan is deliberately simple and **has no timeline** — this is a hobby effort,
and correctness comes before speed.

## Right now: waiting on the device ⏳

The device **hasn't arrived yet**. Pre-hardware prep is essentially done — the
board DTS, the out-of-tree driver/patch series, and the U-Boot DRAM retarget are
all build- and `dt-validate`-verified — so the moment hardware lands, bring-up can
begin from the **[[Bring-Up Runbook]]**.

## First: deep mainline bring-up 🔬

Once the device is in hand, the whole focus is getting the Trimui Smart Pro S
running well on a **mainline** kernel — not the vendor 5.15 blob:

1. **Boot the base on real silicon** — brick-safe FEL RAM-boot of mainline U-Boot,
   then a mainline kernel from microSD: serial console, microSD/eMMC, USB2, PMIC.
   See **[[Bring-Up Runbook]]**.
2. **Resolve the hardware-gated unknowns** — PMIC ID (axp717 vs axp2202), the
   populated CPU regulator, the AIC8800 WiFi variant, the gamepad input source,
   and the eMMC partition map — then lock the device tree to what's actually there.
3. **Land the missing subsystems** — MIPI-DSI display (including the **DE3.5
   mixer/CRTC**, the lit-pixel blocker), PWM backlight, audio codec, analog sticks
   (GPADC), WiFi/BT (AIC8800), USB3. Several of these track in-flight upstream
   series — see **[[Status]]**.
4. **Upstream** what's general: the board DTS plus the A523 SoC drivers/bindings.

## Next: make it a great daily driver ⚡

Once it runs, tune it for everyday handheld use: CPU/GPU DVFS + OPP tables,
thermal/fan curves, battery life + charging behaviour, suspend/resume, audio
quality, input latency, boot time.

## Always: stay current with upstream 🔄

Keep the tree **maintained against future kernels** as upstream moves — rebasing
the patch series, fixing API churn, and dropping our out-of-tree carries as the
in-flight series (display, GPADC, THS thermal, USB3) merge.

These three goals — **mainline → daily driver → forward-maintained** — are the
frame for contributions. See **[[Contributing and Getting Help]]**.
