# Building

Two things can be built from this repo: the **board DTB** (quick, syntax-level)
and the **full kernel** with the out-of-tree drivers/patches applied.

> A clean `dtc` compile only proves syntax + phandles resolve — it does **not**
> mean the hardware works, or even that addresses/compatibles are right. Real
> validation is `CHECK_DTBS=y dtbs` + `dt_binding_check` against a kernel tree.
> See [`CONTRIBUTING.md`](https://github.com/MidG971/trimui_smart_pro_s/blob/main/CONTRIBUTING.md).

## 1. Board DTB only (fast)

```bash
./compile.sh
```

Preprocesses the board DTS with the cross GCC and compiles it with `dtc`. Needs
`aarch64-linux-gnu-gcc` and `dtc`. Output lands in `build/`.

## 2. Full kernel (drivers + patch series)

The display/PWM/audio bring-up that mainline lacks lives under
[`kernel/`](https://github.com/MidG971/trimui_smart_pro_s/tree/main/kernel):
new driver sources, the `0001`–`0011` patch series, and DT bindings.

```bash
./kernel/build-trimui-kernel.sh <path-to-v7.2-rc3-kernel-src>
```

This is idempotent: it drops the driver sources in, applies the patch series
(skipping any already applied), wires the board DTS + panel, and builds
`Image` + `dtbs` + modules for `arm64`. Baseline is **mainline Linux v7.2-rc3**.

## Validation gates (run before any PR)

| Change | Validate with |
| :--- | :--- |
| Device tree | `make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- CHECK_DTBS=y dtbs` → `dt-validate` clean |
| DT binding | `make dt_binding_check DT_SCHEMA_FILES=…` + `dt-doc-validate …` |
| Driver / patch | builds `W=1` with no new warnings; `scripts/checkpatch.pl --strict` clean; `git format-patch` form with `Signed-off-by` |

See **[[Contributing and Getting Help]]** for the full contributor workflow.
