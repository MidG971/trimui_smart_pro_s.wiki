# Display Bring-Up

> **Update (2026-08-05, on hardware):** the whole pipeline now **binds** — `card0` + the DSI-1 connector + **panel attached** + `fb0`. The DSI host, combo-PHY, TCON-LCD and panel described below all work on silicon (the key fix: the `tcon1_out` OF-graph endpoint must be `@1`/reg=1, like A64, or `sun4i_tcon` defers forever). The remaining blocker is now the **DE33 mixer scanout** (CRTC vblank/flip_done timeout, no pixel yet); plan = adopt the upstream DE33 fixes rather than re-derive. See [[Status]].

The display is the **single biggest blocker** and the most original work in the
repo: mainline has no MIPI-DSI host or display engine for the A523, so most of the
pipeline had to be written. Full detail in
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
| **DSI host** (`sun6i_mipi_dsi` A523 variant) | ✅ written — same IP family as A31/A64/A100, register-compatible |
| **Combo D-PHY** (`phy-sun55i-dsi-combo`) | ✅ written — D-PHY front-end + integrated DISPLL PLL |
| **TCON-LCD** (sun55i variant of `sun4i_tcon`) | ✅ written |
| **Panel driver** (`panel-trimui-smart-pro-s`) | ✅ written — embeds the vendor init blob |
| **PWM backlight** (`pwm-sun20i`) | ✅ written |
| **DE3.5 mixer/CRTC** (`de@5000000`) | 🔧 **the remaining blocker** — DE3.5 is DE33-class (mixer cfg done), but the DE **DT assembly** + final CRTC wiring needs the live DTB and real hardware |

Everything except the DE3.5 CRTC builds clean and `dt-validate`s on v7.1, but
**none of it is silicon-verified yet** — DSI/PHY/TCON/panel can probe, but without
a CRTC feeding the TCON there's no lit pixel.

## What's left

1. Finish the `de@5000000` / display-engine DT against the device's live DTB.
2. Bring the whole pipeline up as one DRM device.
3. Drive a solid-colour test pattern via TCON → DSI → panel, then `modetest`.

This is Phase 6 of the **[[Bring-Up Runbook]]** and is best done with the device
on the bench.
