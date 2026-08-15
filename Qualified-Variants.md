# Qualified variants

The 8 accepted build-time kernel variants, tracked and applied by `NebulaOS-firmware`'s
`scripts/build/apply-qualified-baseline.sh` (order-independent — each owns disjoint files or a
uniquely-marked append-only region):

1. `preempt-variant.sh` (R1) — PREEMPT_RT
2. `wifi-sdio-variant.sh` (W3) — WiFi SDIO IRQ priority
3. `display-vsync-variant.sh` (V1) — VSYNC-gated pan
4. `pinctrl-ownership-fix-variant.sh` (FIX1)
5. `backlight-final-controller-variant.sh` (FINAL1)
6. `pwm-state-readback-variant.sh` (GETSTATE1)
7. `touch-final-qualification-variant.sh` (FINALQUAL1)
8. `wifi-roamoff-disable-variant.sh` (ROAMOFF1) — disables brcmfmac firmware roaming

**These scripts live in `NebulaOS-firmware`, not this repo** — this repo only holds the base kernel
source they patch at build time. `NebulaOS-firmware`'s own `manifests/dependencies.conf` names the
current `QUALIFIED_BASELINE_TAG` these are qualified against.

See also: [Integration with NebulaOS-firmware](Integration-with-NebulaOS-firmware).
