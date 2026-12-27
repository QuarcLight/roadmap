<div align="center">
  <img src="assets/quarclight-banner.png" alt="QuarcLight" width="100%" />
  <h1>QuarcLight · Product Roadmap</h1>
  <p><strong>Pre-alpha / Foundation</strong> · <a href="https://discord.gg/8RdsDNWYTj">Official Discord</a> · <a href="https://github.com/QuarcLight/QuarcLight">Source</a></p>
</div>

---

QuarcLight is an independent Minecraft: Java Edition launcher in development. The aim is a fast, carefully designed local-first experience with reliable installation, reversible updates and safer world management.

**Current stage: pre-alpha / foundation.** There is no public build or release date yet. Release milestones remain plans, not shipped features. For verified internal storage prototypes, see the [QLFS technical preview](QLFS-TECHNICAL-PREVIEW.md).

## Release milestones

| Milestone | Planned scope | Release gate |
|---|---|---|
| ◈ **Foundation** | Native launcher core, local profiles, reproducible CI, design system | Reviewed build and tests |
| 02 · **Internal MVP** | Install and launch a supported vanilla version with a legitimate Minecraft entitlement, Java discovery, download verification, clear errors | Complete end-to-end launch and recovery tests |
| 03 · **Invited alpha** | Modpack installation and migration from supported launchers, update previews, rollback, local world snapshots | Verified restore and interruption recovery, no known critical data-loss issues |
| 04 · **Public beta** | Broader tested game versions/platforms, accessible UI, pack tools, signed distribution | Published support matrix, reproducible performance measurements and tested rollback |
| 05 · **Stable** | Reliable everyday launcher, documentation, support and maintenance | Explicit release review |

## Product directions

- World history: local snapshots and restore points, optional versioned workflows.
- Creator workflows: pack manifests, compatibility checks and controlled export/import.
- Performance: efficient downloads, deduplicated storage and measured startup latency.
- Interface: modern design, keyboard navigation, localization, reduced motion and customization.

## Planned QuarcLight File System (QLFS) and native file formats

QuarcLight plans its own cross-platform **virtual file system / storage layer** for launcher-managed content, built on the host OS filesystem. QLFS is an application-level storage foundation with internally tested Rust prototypes; it is not a released or kernel-level disk filesystem. The design will use versioned manifests, content-addressed deduplication, transactional updates, integrity verification and isolated profiles/worlds. Snapshots and rollback must work safely after interruptions. Minecraft will still receive ordinary compatible game files; users will retain import/export and recovery options.

Proposed native extensions (working names, to be validated):

| Extension | Planned purpose |
|---|---|
| `.qlprofile` | Portable launcher instance/profile manifest: game version, loader, settings and dependency references |
| `.qlpack` | Versioned modpack manifest or package with compatibility and integrity metadata |
| `.qlworld` | Portable world archive with recovery metadata, retaining standard Minecraft world compatibility |
| `.qlsnapshot` | Versioned snapshot/rollback manifest, with verified restore and deduplicated content references |
| `.qlmanifest` | Structured content manifest for file hashes, provenance and reproducible installations |

Development gates: specify formats and schema migration; implement atomic writes and content verification; test safe archive extraction, corrupted and interrupted writes, cross-platform imports/exports; benchmark space use and startup vs existing layouts. Credentials and private keys must never be stored in shareable packages. Prefer documented, interoperable formats rather than vendor lock-in. File associations, extension names and exact storage design are provisional until validated.

Roadmap priorities can change based on testing and community feedback. No AI features are planned. The [launcher source](https://github.com/QuarcLight/QuarcLight) is available under PolyForm Noncommercial 1.0.0. Development infrastructure, signing keys and private user data remain private.


## Join the community

[Official Discord](https://discord.gg/8RdsDNWYTj) is the central place for announcements, support, community discussion and early testing. GitHub is the technical home for source, roadmap and issues.
