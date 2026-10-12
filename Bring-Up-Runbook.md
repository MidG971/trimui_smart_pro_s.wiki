# Bring-Up Runbook

The day-1-on-real-hardware plan. This is the condensed map — the full runbook
(exact commands, tool checklist, the "unknown → file" table) is in
[`docs/HARDWARE-BRINGUP.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/docs/HARDWARE-BRINGUP.md).

> ⚠️ **Brick risk.** Back up the stock firmware first, and stay on the
> brick-safe FEL (RAM-only) path until DRAM + boot are validated.

| Phase | What | Risk |
| :---: | :--- | :--- |
| **1** | **Recon on the stock OS** (read-only) — `adb shell`, run [`recon.sh`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/recon.sh), pull the live DTB. Settles PMIC ID, CPU regulator, AIC8800 variant, input source, partition map. | none |
| **2** | **Back up the eMMC** before writing anything (`dd` over adb, or via FEL). | none |
| **3** | **Brick-safe first boot via FEL** — `sunxi-fel` RAM-boots our mainline U-Boot; validates the DRAM params. Touches nothing on storage. | low |
| **4** | **Boot the mainline kernel from microSD** (not eMMC) — serial console, then microSD/eMMC/USB2/PMIC come up. | low |
| **5** | **Resolve the HW-gated unknowns** from Phase-1 output and lock the device tree to what's real. | — |
| **6** | **Display bring-up** — finish the DE3.5 DT against the live DTB, drive a lit pixel. See **[[Display Bring-Up]]**. | — |
| **7** | **Input, audio, the rest** — LRADC keys, gamepad, codec tuning, WiFi/BT, fan/thermal. | — |

## Tools

- **Host:** `sunxi-fel` (A523-capable), `adb`/`fastboot`, `dtc`, `dd`, the cross
  toolchain, and our U-Boot FEL image (built from
  [`uboot/`](https://github.com/MidG971/trimui_smart_pro_s/tree/main/uboot)).
- **Physical:** USB-C data cable, a 3.3 V USB-TTL adapter for the serial console
  (`ttyS0`, PB9/PB10 @115200), a microSD card.
- **On-device:** `i2c-tools`, `evtest` (push via adb if missing).

Serial console is the lifeline — get `ttyS0` wired before anything else.

## Serial console (UART)

The kernel/U-Boot console is **UART0 on PB9 (TX) / PB10 (RX)**, **3.3 V TTL**, **115200 8N1** (not
RS-232 voltage levels, not 5 V). The pads are inside the case — open the shell and solder a 3-wire
pigtail (TX, RX, GND; leave the adapter's Vcc disconnected). Then, on the host:

```sh
picocom -b 115200 /dev/ttyUSB0
# or:  screen /dev/ttyUSB0 115200   /   minicom -D /dev/ttyUSB0 -b 115200
```

Start the terminal **before** powering on — serial is the only console that sees the earliest output
(SPL, BL31 and the BL31→U-Boot handoff).

**No-solder alternative (kernel only):** build the bring-up kernel with a USB-gadget console
(`console=ttyGS0,115200`) and put the usb/dp OTG port in peripheral mode; the device then enumerates on
the host as `/dev/ttyACM0`. This misses SPL / U-Boot / the earliest kernel lines (the gadget comes up
late in kernel boot), so it's a convenience for kernel-level debugging, not first-boot bring-up.
