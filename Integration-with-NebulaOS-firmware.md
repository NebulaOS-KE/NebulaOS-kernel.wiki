# Integration with NebulaOS-firmware

[`NebulaOS-firmware`](https://github.com/coreflake1/NebulaOS-firmware) pins an exact commit of this
repo's `openke` branch (`KERNEL_PIN` in `manifests/dependencies.conf`), fetches it as a **sparse
checkout** (`kernel/kernel-6.6` only — the full SDK is ~684MB), and applies the
[8 accepted build-time variants](Qualified-Variants) on top before compiling.

If you want the complete, flashable NebulaOS OS image, start at `NebulaOS-firmware`, not here — see
its [Build From Source page](https://github.com/coreflake1/NebulaOS-firmware/wiki/Build-From-Source).
Building this repo standalone does not produce a working printer image.

Every real build records this repo's exact commit (`git_commit_kernel` in `build-manifest.txt`) —
see [Build Provenance](https://github.com/coreflake1/NebulaOS-firmware/wiki/Build-Provenance).
