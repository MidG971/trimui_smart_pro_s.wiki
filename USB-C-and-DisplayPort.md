# USB-C and DisplayPort

The board has **two USB-C ports**. Full technical detail in
[`docs/USB-TYPEC-NOTES.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/USB-TYPEC-NOTES.md).
Facts are from the vendor DTB; mainline driver status was checked against v7.2-rc1.

| Port (silk) | Does | Key parts |
| :--- | :--- | :--- |
| USB host | USB3 super-speed host | `dwc3` + GMA340 SuperSpeed redriver |
| **"usb/dp"** | USB data + **DisplayPort out** + USB-PD charging | `husb311` TCPC + `ps8743` USB3/DP mux + `drm_edp` DP source (via TCON3) |

## The "usb/dp" port really does DisplayPort

It is **not** power-only. The vendor DTB wires a complete DP-over-Type-C chain:

```
TCON3 → drm_edp (allwinner,drm-dp, 4-lane)              ← DisplayPort source
      → husb311 TCPC  (connector altmode svid = 0xff01) ← negotiates DP alt-mode + PD
      → ps8743 mux    (parade,ps8743, orientation)      ← routes USB3 / DP lanes
      → USB-C connector
```

`svid = 0xff01` is the VESA DisplayPort SVID, and the connector is dual data-role /
dual power-role with PD profiles — so the port is **USB data + DP video-out + PD charging**.

## Mainline driver status

| Component | Mainline? | Notes |
| :--- | :--- | :--- |
| **husb311** (Type-C PD controller) | ✅ **Yes** | Rebrand of Richtek **RT1711H** (pin/register compatible). Use `compatible = "hynetek,husb311", "richtek,rt1711h";` — no driver to write |
| **ps8743** (USB3/DP mux) | ❌ No | Needs a small new `typec_mux` driver, modelled on `ps883x.c` |
| **drm_edp** (A523 DP source) | ❌ No | Greenfield — same class as the DSI/DE work; rides on the [[Display Bring-Up]] |
| **dwc3** USB3 host + combo-PHY | ⏳ In-flight | Upstream A523 USB3 series (needs a v2); adopt when merged |

## What works, and what waits

1. **Now:** USB2 data + USB-PD charging on the "usb/dp" port work with only the
   husb311 / RT1711H TCPC — that's already upstream.
2. **USB3 host:** adopt the upstream A523 USB3 series when it lands.
3. **DisplayPort out (Phase 6+):** gated on two of our own pieces — the **ps8743 mux
   driver** and the **A523 DP/eDP source** — plus the Type-C/DP-alt-mode glue. It rides on
   the display bring-up; the internal MIPI-DSI panel stays the priority.

The day-one recon script captures the live Type-C / alt-mode state on the stock OS, so all
of the above is confirmed on the real device. See the **[[Bring-Up Runbook]]**.
