# Branch model

| Branch | Role |
|---|---|
| `openke` | **Canonical NebulaOS lineage.** Every kernel-source change NebulaOS made — NS2009 touch, the display panel driver, BT H5 vendor extension, a watchdog fix, DTS wiring, `arch/mips/Kconfig` compression selects — lives here as a real, reviewable commit. |
| `main` | Tracks the original upstream SDK ([`Llixuma/ingenic-linux-kernel6.6-x2000-v1.0-20250221`](https://github.com/Llixuma/ingenic-linux-kernel6.6-x2000-v1.0-20250221)) unmodified — this fork's base, not touched by NebulaOS work. |

**The `openke` branch name is historical.** `NebulaOS-kernel` is a NebulaOS component and is
separate from the [OpenKE](https://github.com/coreflake1/guppyscreen) project — a genuinely
different, independently-released project that shares an author and some engineering lineage with
NebulaOS but is not part of it. The branch predates this repo's rename and kept its original name
rather than being renamed cosmetically for branding. Don't infer any current OpenKE relationship
from the branch name.
