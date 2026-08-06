# Display Bring-Up

> **Update (2026-08-06):** ★ **the A523 display stack is now UPSTREAM.** `drm-misc-next` carries the full pipeline in mainline form — DSI host (`sun55i-a523-mipi-dsi`), TCON-LCD, the **DE33 mixer**, the SoC DT pipeline, and Jernej Škrabec's DE33 fixes. So our out-of-tree DSI/TCON/mixer/dtsi patches are now redundant, and the plan simplifies to: **base on drm-misc-next**, add only the still-unique **combo-PHY + panel (+ PWM) drivers** and a **board dts**, then build and test. The pipeline already **binds on hardware** (`card0` + DSI-1 + panel attached + `fb0`); the last step is the mixer scanout (first lit pixel), and the upstream drivers may well resolve it. Upstream also fixed the probe-defer we hit — its `sun6i_mipi_dsi` now registers a drm_bridge, so the old `endpoint@1` OF-graph hack is no longer needed. See [[Status]].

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

## What's left

1. Base the kernel on **drm-misc-next** (which has the A523 display + Jernej's DE33 fixes).
2. Add our still-unique pieces: the **combo-PHY driver**, the **panel driver**, and — for
   backlight — the **PWM driver**.
3. Write the Trimui **board dts**: enable `tcon1`/`dsi1`/`dsi1_combo_phy` and add the panel
   + backlight nodes.
4. Build `display=y`, boot, and drive a test pattern via `modetest` → first lit pixel.

If the panel lights, the display is essentially done (upstream scanout + our
combo-PHY/panel); if not, the fault is cleanly isolated to the combo-PHY. This is
Phase 6 of the **[[Bring-Up Runbook]]** and is gated on the UART console.
