# Display Bring-Up

> **Current status (2026-10) — the panel shows a full-screen image on hardware** at the stock 62 MHz.
> Getting the first pixel took the PHY/TCON/DSI bring-up plus three fixes (RCQ arm-timing, the TCON
> CPU-interface trigger, the DSI1 clock-gate bit 17) and finally the **panel reset-polarity** fix. The
> remaining display work is: **colour** (a YUV↔RGB conversion in the DE/DSI output is still wrong), a
> **panel-IC heat** issue (the DDIC overheats within ~2 min and shows a "fractal" artifact — it's the DSI
> HS-clock duty, not the backlight), and **clean upstreaming**. A **2026-10-09 HW test** showed the A523
> DE latches via **direct AHB** (like H616), so the upstream form **drops the BSP-derived RCQ engine**.

> **⚠ Upstream status — read this.** The A523 display is **ours — it is NOT in mainline or `drm-misc-next`.**
> It builds on mainline's generic `sun4i` DRM + the in-flight **H616 DE33** rework (Jernej Škrabec), neither
> of which contains any `sun55i-a523` display node/compatible. Our patches `0001`–`0008` *add* the A523
> variants (DSI host, combo-PHY, SoC DT, TCON-LCD, DE33 mixer cfg, PWM, panel) + the board DT. (An earlier
> version of this page wrongly said these were "upstream in drm-misc-next" — corrected 2026-10.)

## The panel

DSI1, **4-lane RGB888, 720×1280@60**, 62 MHz pclk. Lanes PD10–PD19, reset **PD22** (120 ms,
**active-low** — the reset-polarity fix was the final first-pixel unlock), backlight via PWM. The full
MIPI DCS init sequence was decoded from the vendor DTB and is replayed by the panel driver.

## The pipeline (DE → TCON → DSI → combo-PHY → panel)

| Stage | Where it lives |
| :--- | :--- |
| DSI host (`sun55i-a523-mipi-dsi`) | **ours** — patch `0001` (mainline `sun6i_mipi_dsi` has no a523 variant) |
| TCON-LCD (`sun55i-a523-tcon-lcd`) | **ours** — patch `0004` |
| DE33 mixer (`sun55i-a523-de33-mixer-0`) | **ours** — patch `0008` (+ the shared-planes rework — see DE33-ALIGNMENT) |
| SoC DT pipeline (`de`/`mixer`/`tcon-top`/`tcon1`/`dsi1`) | **ours** — patch `0003` |
| Combo D-PHY (`phy-sun55i-dsi-combo`) | **ours** — mainline has the DT node but no driver |
| Panel driver (`panel-trimui-smart-pro-s`) | **ours** — embeds the vendor init blob |
| PWM backlight (`pwm-sun20i`) | **ours** |
| Board DTS (enable pipeline + panel node) | **ours** |

The pipeline binds on hardware (`card`/DSI-1/panel attached/`fb0`) and the panel displays an image. The
panel-lighting fixes currently live in the build tree; the reproducibility artifact + the upstream port
plan are under
[`kernel/harvest-sun55i-de/`](https://github.com/MidG971/trimui_smart_pro_s/tree/main/kernel/harvest-sun55i-de)
(`drm-display-provisional.patch`, `DE33-ALIGNMENT.md`, and the staged `0001–0003` against Jernej's rework).

## What's left

- **Colour** — a YUV↔RGB conversion in the DE/DSI output path is still wrong.
- **Heat** — the panel-IC overheat/fractal (DSI HS-clock duty); it gates *sustained* display use.
- **Upstreaming** — reshape into clean per-subsystem patches on the H616 DE33 rework; the 2026-10-09
  direct-AHB result means no BSP RCQ engine is needed. Coordinate with Jernej's rework (land the whole
  chain together; expect ABI scrutiny). Detail in
  [`docs/DISPLAY-PORT-STATUS.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/docs/DISPLAY-PORT-STATUS.md)
  and [`DE33-ALIGNMENT.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/kernel/harvest-sun55i-de/DE33-ALIGNMENT.md).

## History (milestones)

- **2026-09** — first full-screen image, after the panel **reset-polarity** fix (on top of the RCQ
  arm-timing, the TCON CPU-interface trigger, the DSI1 clock-gate bit 17, and the 62 MHz clock couple).
- **2026-08-10** — on hardware: the combo-PHY **DISPLL locks** (fixed a missing APB clock, an `ENLDOR`
  bit misdefine, wrong analog trim + PLL dividers; `fd79778`) and the **TCON pixel clock** is correct at
  93 MHz (the DSI had been driving the TCON-TV / CRTC-0; disable `tcon_tv0` + pin `tcon-ch0`; `b24145e`).
  The DE mixer scanout was then the open blocker.
- The earlier "RCQ is the last blocker" / "adopt the drm-misc-next DE33 mixer" framing is **superseded** —
  the panel now lights, and direct-AHB works (no BSP RCQ needed).

See [[Status]] and the [[Bring-Up Runbook]] (Phase 6).
