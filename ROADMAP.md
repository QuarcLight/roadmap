# QuarcLight — public roadmap

QuarcLight is an independent Minecraft: Java Edition launcher in development. The aim is a fast, carefully designed local-first experience with reliable installation, reversible updates and safer world management.

**Current stage: pre-alpha / foundation.** There is no public build or release date yet. All milestones are plans, not shipped features.

| Milestone | Planned scope | Release gate |
|---|---|---|
| Foundation | Native launcher core, local profiles, reproducible CI, design system | Reviewed build and tests |
| Internal MVP | Install and launch a supported vanilla version with a legitimate Minecraft entitlement, Java discovery, download verification, clear errors | Complete end-to-end launch and recovery tests |
| Invited alpha | Modpack installation and migration from supported launchers, update previews, rollback, local world snapshots | Verified restore and interruption recovery, no known critical data-loss issues |
| Public beta | Broader tested game versions/platforms, accessible UI, pack tools, signed distribution | Published support matrix, reproducible performance measurements and tested rollback |
| Stable | Reliable everyday launcher, documentation, support and maintenance | Explicit release review |

## Longer-term exploration

- World history: local snapshots and restore points, optional versioned workflows.
- Creator workflows: pack manifests, compatibility checks and controlled export/import.
- Performance: efficient downloads, deduplicated storage and measured startup latency.
- Interface: modern design, keyboard navigation, localization, reduced motion and customization.

Roadmap priorities can change based on testing and community feedback. No AI features are planned. We will publish progress without exposing private source code.
