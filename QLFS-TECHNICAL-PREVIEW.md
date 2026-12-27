<div align="center">
  <img src="assets/quarclight-banner.png" alt="QuarcLight" width="100%" />
  <h1>QLFS · Technical Preview</h1>
  <p><strong>Local-first storage, versioned worlds and verifiable recovery.</strong></p>
  <p>Engineering update · 27 December 2026 · Pre-alpha</p>
  <p><a href="ROADMAP.md">Roadmap</a> · <a href="PERFORMANCE.md">Performance methodology</a> · <a href="CHANGELOG.md">Development log</a> · <a href="https://discord.gg/8RdsDNWYTj">Community</a></p>
</div>

> [!IMPORTANT]
> This is an engineering preview of internally tested Rust components, not a playable release or a downloadable launcher. The public repository currently provides the foundation and documentation. This update does not publish development-only implementation branches.

## What is working internally

QLFS is an application-level storage layer built on the host operating system, not a kernel filesystem or a replacement for NTFS. The initial implementation targets Windows x64. Its purpose is to make launcher-managed files portable, verifiable and recoverable.

| Component | Verified capability | Status |
| :--- | :--- | :--- |
| Local profiles | Stable local UUID, encrypted export, verified import, local key storage separated from transfer | Internal prototype |
| Streaming CAS | Content-addressed file storage, incremental SHA-256, shared chunks and deduplication | Internal prototype |
| .qlmanifest | Canonical chunk manifest with whole-file integrity checks | Internal prototype |
| .qlsnapshot | Immutable linear snapshot ancestry with independently retained head | Internal prototype |
| .qlworld / .qlpack | Bounded, verified streaming archives of approved public file trees | Internal prototype |
| WorldGit | Offline file-level history, comparison, named pins and restore to a separate directory | Internal prototype |
| Fsck | Read-only verification of stored objects and all reachable historical content | Internal prototype |
| GC preview | Canonical plan bound to live/protected roots and inventory; stale-plan rejection | Internal prototype |
| Maintenance / compaction | Coordinated access, recoverable quarantine, retention and journal compaction | In development |

Archive support does not yet mean a complete modpack installer or compatibility solver. WorldGit does not yet perform live-game capture or semantic Minecraft chunk merging. Local profiles do not establish game entitlement.

## Evidence, not marketing claims

The internal development revision covered by the 27 December preview completed:

| Verification | Result |
| :--- | ---: |
| Windows Rust workspace tests | 169 passed |
| Isolated Windows guest core tests | 157 passed |
| Final GC-preview interruption checks | 2 / 2 successful |
| Targeted GC-preview mutation candidates | 106 |
| Surviving mutations | 0 |
| ASan binary-format fuzz inputs | 30,000 |
| Property-generated binary-format cases | 512 |

Mutation candidates included 98 detected changes and 8 unviable mutants. These are scoped tests and not proof of the absence of bugs. Earlier component-level hard-reset experiments verified snapshot publication, profile transfer, archive restore, and WorldGit journal recovery in an isolated guest.

Two approved public test-world fixtures were restored byte-for-byte: 20 original files totaling 21,687,246 bytes. File hashes were independently compared.

### Illustrative local measurements

- A read-only release-build Fsck run checked 2,002 objects (1,000 synthetic files, approximately 4.3 MB of stored data) in **0.84 seconds**.
- A pure QLGC format round-trip checked **100,000 logical descriptors** (4,000,148 encoded bytes) in **0.30 seconds** in a release test. This did not allocate 100,000 physical files.

These are individual lab measurements under a specific workload. They are not comparisons against other launchers, in-game FPS claims, or guarantees for real-world storage sizes.

## 28 December 2026 — WorldGit research update

We're working toward bringing WorldGit into the game itself, rather than limiting world history to the launcher.

In an isolated Minecraft Java Edition 1.21.5 dedicated-server experiment, a saved world was staged while the server remained running. After the original world was changed, an encrypted QLFS round-trip restored the earlier state into a separate directory. A second isolated server opened the restored world and verified the original block marker.

The encrypted round-trip covered **34 files (6,979,851 bytes)**. Capture and restoration both completed successfully, and the source was unchanged by the QLFS round-trip. The experiment had no connected players; it does not establish reliable snapshots during active single-player gameplay or support for every Minecraft version.

### Quarc Runtime (planned)

The goal is a launcher-managed client component with a native in-game WorldGit screen:

- Create a snapshot, inspect world history and restore an independent copy.
- Access the same history from the launcher and the game.
- Keep storage, verification and recovery in the Rust core, outside the game's JVM.
- Use version-specific, lightweight game adapters rather than a separate storage engine for each release.

Performance will be measured separately for game frame times, save coordination and snapshot processing. Compatibility and live-save correctness must be proven for each supported version before enabling the feature.

**Status:** research and internal testing, not a released feature. No in-game menu or interactive live-snapshot support is being announced as complete.

## Why it matters

The player should retain control over their data. Immutable content allows independent verification; version history makes changes inspectable; restore to a new directory protects the current world from replacement. Recovery uses independently retained intent rather than guessing from a damaged local journal.

Security and durability remain explicit engineering gates. A hash detects mismatches against a trusted anchor, not identity or a digital signature. The tests do not prove protection against complete disk-and-anchor rollback, a compromised OS, hardware power loss or live-world races.

## What comes next

1. Coordinate writers and maintenance access; test reversible quarantine and retention before enabling reclamation.
2. Verify complete storage history and recovery across larger workloads.
3. Finish the native installation and launch path for legitimately entitled game versions.
4. Build the end-user interface, compatibility workflows and release verification.

No public executable, launch date, or production-readiness claim is implied. Progress and early testing will be announced in the [official Discord](https://discord.gg/8RdsDNWYTj). QuarcLight is independent of Mojang and Microsoft.
