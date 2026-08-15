# Integration with NebulaOS-firmware

[`NebulaOS-firmware`](https://github.com/coreflake1/NebulaOS-firmware) pins an exact commit of this
repo's `openke` branch, fetches just the kernel source it needs (a sparse checkout — the full SDK
here is ~684MB), and applies the [8 build-time variants](Qualified-Variants) before compiling.

If you want the complete, flashable image, start at `NebulaOS-firmware` — see its
[Build From Source page](https://github.com/coreflake1/NebulaOS-firmware/wiki/Build-From-Source).
Building this repo on its own won't get you a working printer image.

Every real build records this repo's exact commit in `build-manifest.txt` — see
[Build Provenance](https://github.com/coreflake1/NebulaOS-firmware/wiki/Build-Provenance).
