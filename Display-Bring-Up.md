# Display Bring-Up

> **Update (2026-08-18):** the last blocker is now **pinned to the DE-v35x RCQ commit.** The A523 display
> engine ("DE3.5") latches its pipeline through an **RCQ** (Register Config Queue — a per-frame register-block
> DMA); our `sun8i_mixer` writes the DE33 registers by **direct MMIO**, which land in a shadow that never
> latches — so the DSI starves after ~1 line (`curr_line` freezes at 1) and the panel shows backlight but no
> image. The fix is to **harvest the HW-proven RCQ backend** from the ut-slayer / OrangePi-4A A523 effort into
> our mixer (a `sun55i_de` commit engine + a two-pass fb-hold / stage-lock commit). The reconstructed backend
> and a port plan are committed under [`kernel/harvest-sun55i-de/`](https://github.com/MidG971/trimui_mainline_dts/tree/main/kernel/harvest-sun55i-de),
> and a coherent v6.18 + ut-slayer reference tree is staged on the build host for the merge. The IOMMU is **not**
> involved (our kernel runs the DE on CMA). This supersedes the earlier "just adopt the drm-misc-next DE33 mixer"
> idea — that mixer is the very thing that needs the RCQ path. See [[Status]].

> **Update (2026-08-10):** ★★ **On hardware — PHY + TCON + DSI all working; the panel backlight is on.** Every layer of the display stack is solved and committed except the DE33 mixer. The from-scratch **combo-PHY DISPLL locks** on silicon (fixed four stacked bugs: a missing APB register clock, an `ENLDOR` register-bit misdefine, wrong analog trim, and wrong PLL dividers — commit `fd79778`). The **TCON pixel clock** is now the correct **93 MHz** — the dclk was NULL because the DSI was hard-wired to CRTC 0 while the TCON-TV had grabbed it (`sun6i_mipi_dsi` hardcodes `possible_crtcs = BIT(0)`); disabling `tcon_tv0` (no HDMI here) + pinning `tcon-ch0` to 372 MHz fixes it (commit `b24145e`). The **one remaining blocker is the DE33 mixer scanout** — the mixer isn't pushing a frame through the TCON, so the CRTC page-flip never completes (backlight on, no image yet). These were fixed on our v7.2-rc3 tree, not by migrating (drm-misc-next's TCON path is byte-identical to ours) — but its **DE33 mixer** is the likely route for the last piece. See [[Status]].

The display was the **single biggest blocker** and the most original work in the
repo. When this effort started, mainline had no MIPI-DSI host or display engine for
the A523, so most of the pipeline was written from the BSP + User Manual — but the
A523 display has since **landed upstream** (see the update above), so our carried
drivers for the DSI host, TCON-LCD and DE33 mixer are retired in favour of the
mainline versions. Full detail in
[`docs/DISPLAY-PORT-STATUS.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/DISPLAY-PORT-STATUS.md),
[`docs/DISPLAY-NOTES.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/DISPLAY-NOTES.md),
and [`kernel/DE35-NOTES.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/kernel/DE35-NOTES.md).

## The panel

DSI1, **4-lane RGB888, 720×1280@60**, 62 MHz pclk. Lanes PD10–PD19, reset PD22
(120 ms), backlight PWM0 ch0 on PD23. The full MIPI DCS init/exit sequence was
decoded from the vendor DTB and is replayed by the panel driver.

## The pipeline (DE → TCON → DSI → combo-PHY → panel)

| Stage | State |
| :--- | :--- |
| **DSI host** (`sun55i-a523-mipi-dsi`) | ✅ **now UPSTREAM** (drm-misc-next) — our `0001` retired |
| **TCON-LCD** (`sun55i-a523-tcon-lcd`) | ✅ **now UPSTREAM** — our `0004` retired |
| **DE33 mixer** (`sun55i-a523-de33-mixer-0`) | ✅ **now UPSTREAM** — our `0008` retired |
| **SoC DT pipeline** (`de`/`mixer`/`tcon-top`/`tcon1`/`dsi1`) | ✅ **now UPSTREAM** — our `0003` retired |
| **Combo D-PHY** (`phy-sun55i-dsi-combo`) | 🟢 **still ours** — mainline has the DT node but no driver; the novel piece (+ our DSI `-110` suspect) |
| **Panel driver** (`panel-trimui-smart-pro-s`) | 🟢 **still ours** — embeds the vendor init blob |
| **PWM backlight** (`pwm-sun20i`) | 🟢 **still ours** — backlight only, optional for first scanout |
| **Board dts** (enable pipeline + panel node) | 🔧 **the remaining assembly** |

The pipeline already **binds on hardware** (`card0` + DSI-1 + panel attached + `fb0`);
what's unproven is the **mixer scanout** (first lit pixel) — and that now runs on the
**upstream** DE33 mixer + Jernej's fixes rather than our old out-of-tree mixer.

## What's left — the DE-v35x RCQ scanout commit

The PHY, TCON, DSI and panel are all up on hardware; the single remaining task is the DE (mixer)
**RCQ commit**. The plan (foundation committed under `kernel/harvest-sun55i-de/`):

1. Port the reconstructed **`sun55i_de` RCQ backend** into `drivers/gpu/drm/sun4i/` and add it to the Makefile.
2. Wire it into `sun8i_mixer`: a `uses_rcq` cfg flag on the sun55i-a523 mixer, a `struct sun55i_de *de`
   + a `detop_regs` regmap (the DE-top block at DE base `0x5000000`), and **delegate the atomic commit**
   when `uses_rcq` — a two-pass, lock-held flow (pass 1 hold the outgoing framebuffers so the RCQ arm
   doesn't fault the MBUS port; pass 2 stage-lock → per-plane update → commit).
3. Add the DE MMIO reg range (and, if needed, a low reserved-mem region for the RCQ pool) to the DT.
4. Rebuild `sun8i_mixer.ko` with `sun55i_de` linked in, install, and **reboot** (the display stack
   OOPSes on `rmmod`, so re-init cleanly) → watch `SUN6I-DSI-VID curr_line` climb past 1 into a lit image.

A coherent **v6.18 + ut-slayer** reference tree is staged on the build host so the merge is a diff, not a
re-derivation. This is Phase 6 of the **[[Bring-Up Runbook]]**.
