# Contributing and Getting Help

This is a solo bring-up effort and **help is genuinely wanted** — especially from
anyone who owns a Trimui Smart Pro S.

📣 **Reddit call for help:**
https://www.reddit.com/r/trimui/comments/1ug6411/help_wanted_trimui_smart_pro_s_mainline_kernel/

## The most useful things you can do

- **Have the device? Capture hardware facts.** Run
  [`recon.sh`](https://github.com/MidG971/trimui_mainline_dts/blob/main/recon.sh)
  (read-only) on the stock OS over `adb`, or grab serial / `dmesg` / `i2cdetect`
  / `evtest` output. File it via the **Hardware finding** issue template.
- **Confirm or correct** anything tagged 🟡 / `VERIFY` in **[[Status]]** against
  real hardware.
- **Driver / device-tree work** on the blocked subsystems (display DE3.5, audio,
  GPADC sticks, USB3) — open an issue first to avoid duplicating in-flight work.
- **Daily-driver optimization** — DVFS/OPP, thermal, battery, suspend, latency
  (back claims with before/after numbers).
- **Future-kernel maintenance** — rebasing the series, fixing API churn, tracking
  the upstream series we depend on.

## The two non-negotiables

Every contribution must be:

1. **Tested** — you ran it and you say exactly how. A clean `dtc` compile is *not*
   a test. If you don't have a device, say so and state what you *did* validate
   (build / dt-validate / checkpatch). "Unverified on silicon" is an honest,
   welcome state.
2. **Reproducible** — exact commands + baseline, and **provenance for every
   hardware fact** (vendor DTB line / User Manual page / device reading /
   upstream sibling). No invented nodes, addresses, GPIOs, or magic numbers.

## AI is welcome — with two conditions

AI assistance is fine for code, DT, research, or writing, **if** (1) you disclose
it, and (2) it meets the same tested + reproducible bar. LLMs are very good at
producing confident, wrong hardware facts — so verify everything against a real
source.

## How to start

1. Read the full
   [`CONTRIBUTING.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/CONTRIBUTING.md)
   and the [Code of Conduct](https://github.com/MidG971/trimui_mainline_dts/blob/main/CODE_OF_CONDUCT.md).
2. Open an [issue](https://github.com/MidG971/trimui_mainline_dts/issues) (bug,
   hardware finding, or feature) — templates will guide you.
3. Fork, branch, one focused change, fill in the PR template (testing +
   reproduction + AI disclosure), and sign off your commits (`git commit -s`).

Security or "this could brick a device" reports go through
[`SECURITY.md`](https://github.com/MidG971/trimui_mainline_dts/blob/main/SECURITY.md)
(private), **not** a public issue.
