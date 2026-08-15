# Branch model

| Branch | What's there |
|---|---|
| `openke` | The real NebulaOS lineage. Every kernel change NebulaOS made — NS2009 touch, the display panel driver, the BT H5 vendor extension, a watchdog fix, DTS wiring, some Kconfig compression selects — lives here as an actual commit. |
| `main` | The unmodified upstream SDK ([`Llixuma/ingenic-linux-kernel6.6-x2000-v1.0-20250221`](https://github.com/Llixuma/ingenic-linux-kernel6.6-x2000-v1.0-20250221)) — this fork's starting point, untouched by any NebulaOS work. |

This looks a little odd because the branch is called `openke`. That's historical — this repo is
part of NebulaOS, not the separate [OpenKE](https://github.com/coreflake1/guppyscreen) project. The
branch predates this repo's rename and just never got renamed for branding. Don't read anything
into the name beyond that.
