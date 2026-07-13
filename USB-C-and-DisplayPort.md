# USB-C and DisplayPort

The board has **two USB-C ports**. Full technical detail in
[`docs/USB-TYPEC-NOTES.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/docs/USB-TYPEC-NOTES.md).
Facts are from the vendor DTB; mainline driver status was checked against v7.2-rc1.

| Port (silk) | Does | Key parts |
| :--- | :--- | :--- |
| USB host | USB3 super-speed host | `dwc3` + GMA340 SuperSpeed redriver |
| **"usb/dp"** | USB data + **DisplayPort out** + USB-PD charging | `husb311` TCPC + `ps8743` USB3/DP mux + `drm_edp` DP source (via TCON3) |

## USB host mode — plugging adapters *into* the device

"Host mode" is the handheld acting as the USB host so you can plug a **keyboard,
mouse, USB-Ethernet dongle, hub or flash drive** into it. (This is the opposite of the
ethernet-*gadget* case, where the handheld pretends to be a NIC *to a PC*.)

| Port | Hosts adapters? |
| :--- | :--- |
| **"usb/dp"** (USB2 OTG) | ✅ **wired — build-verified, needs HW.** This board has **no ID pin**, so the data role is set by the `husb311` Type-C controller. Mainline's sunxi MUSB had no role-switch support, so we added it (**patch `0013`**, *usb: musb: sunxi: add optional USB role-switch support*) and wired `husb311` → `usb-c-connector` → `usb-role-switch` on `&usb_otg`. The port stays a **PD sink (keeps charging)** while the data role flips to host. `sunxi.o` cross-compiles; DTB + `dt-validate` clean. The TCPM → role-switch → host chain is not yet silicon-verified. |
| **"USB host"** (USB3) | ⏳ pending the `dwc3` USB3 bring-up (in-flight A523 series). Once it lands, this port hosts USB3 **and** USB2. |

### Charging caveat (one Type-C controller)
There is **one** TCPC (`husb311`), on the **usb/dp** port — so that is the **only port that
charges**, and it is also the **only DP-out port**. The USB3 "USB host" port only drives VBUS
*out* (no PD sink). So doing **charge + external display + peripherals** at once needs a
**USB-C dock** (DP-alt + PD passthrough + a USB hub) on the usb/dp port.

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
| **husb311** (Type-C PD controller) | ✅ **Yes** | On **i2c5** (PB11/PB12). Rebrand of Richtek **RT1711H** — `compatible = "hynetek,husb311", "richtek,rt1711h";`, no driver to write. Also drives the OTG **role-switch** for host mode (patch `0013`) — see above |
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
