# NebulaOS-kernel

**Role in NebulaOS:** Linux 6.6 kernel SDK for the Creality Ender-3 V3 KE / Ingenic X2000
platform. Every kernel-source change NebulaOS made lives here as a real, reviewable commit — not
as a patch file applied at build time.

**Canonical branch:** `openke` (the name is historical — this repo predates its NebulaOS rename and
kept its original branch name; see [Branch Model](Branch-Model)). `main` tracks the unmodified
upstream SDK.

**Complete OS build:** No. [NebulaOS-firmware](https://github.com/coreflake1/NebulaOS-firmware)
pins an exact commit of this repo's `openke` branch, fetches it as a sparse checkout, and applies 8
accepted build-time kernel variants on top before compiling. Building this repo alone does not
produce a working printer image.

**Related repos:**
- [NebulaOS-firmware](https://github.com/coreflake1/NebulaOS-firmware) — integration/build authority
- [NebulaOS](https://github.com/coreflake1/NebulaOS) — end-user releases
- [NebulaOS-klipper](https://github.com/coreflake1/NebulaOS-klipper) — Klipper runtime fork
- [NebulaOS-guppyscreen](https://github.com/coreflake1/NebulaOS-guppyscreen) — touchscreen UI fork

**Audience:** Developers and advanced testers.

---

## Navigation

- [Branch Model](Branch-Model) — `openke` vs. `main`, and the OpenKE-project naming distinction
- [Kernel Development](Kernel-Development) — working on kernel source in this repo
- [Kernel Build & Test](Kernel-Build-and-Test) — building and testing outside the full NebulaOS pipeline
- [Qualified Variants](Qualified-Variants) — the 8 accepted build-time kernel patches
- [Integration with NebulaOS-firmware](Integration-with-NebulaOS-firmware) — how this repo is consumed
- [Debugging](Debugging) — kernel-level debugging notes

This wiki summarizes; the repo's own README and `NebulaOS-firmware`'s tracked docs remain canonical.
