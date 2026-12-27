<div align="center">
  <img src="assets/quarclight-banner.png" alt="QuarcLight" width="100%" />
  <h1>QuarcLight Roadmap</h1>
  <p><strong>From a small foundation to a next-generation Minecraft launcher.</strong></p>
  <p>Public planning, transparent milestones, technical direction and measurable release gates.</p>
  <p>
    <a href="ROADMAP.md"><img src="https://img.shields.io/badge/stage-pre--alpha-16CAE5?style=for-the-badge&labelColor=0D1017" alt="Pre-alpha" /></a>
    <a href="https://github.com/QuarcLight/QuarcLight"><img src="https://img.shields.io/badge/source-available-FBEFDC?style=for-the-badge&labelColor=0D1017" alt="Public source" /></a>
    <a href="https://discord.gg/8RdsDNWYTj"><img src="https://img.shields.io/badge/Discord-join%20the%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=0D1017" alt="Join the official Discord" /></a>
  </p>
  <p><a href="ROADMAP.md">Roadmap</a> · <a href="PERFORMANCE.md">Performance</a> · <a href="CHANGELOG.md">Development log</a> · <a href="https://github.com/QuarcLight/QuarcLight">Source code</a></p>
</div>

---

> [!IMPORTANT]
> **QuarcLight is in pre-alpha.** The current foundation is a Rust workspace and diagnostic CLI; no public playable launcher or release date exists. The roadmap describes intended development. Internally tested components are distinguished from released features in the [QLFS technical preview](QLFS-TECHNICAL-PREVIEW.md).

## The route to release

| Stage | Goal | Gate |
| :---: | :--- | :--- |
| ◈ **Foundation** | Rust core, architecture, design system and engineering checks | Reviewed build and tests |
| 02 **MVP** | Verified installation and launch | End-to-end launch and recovery |
| 03 **Invited alpha** | Instances, modpacks, snapshots and migration | Verified restore and error recovery |
| 04 **Public beta** | Broader compatibility, accessible UI, signed releases | Tested platforms, rollback and measured performance |
| 05 **Stable** | Reliable daily launcher and maintainability | Explicit release review |

[Explore the full roadmap →](ROADMAP.md)

## Four areas of development

<table>
<tr>
<td width="50%"><strong>⚡ Performance</strong><br />Measured startup, memory, storage and downloads.</td>
<td width="50%"><strong>◈ QLFS & worlds</strong><br />An internally tested storage foundation, native formats, version history and recovery. [Technical preview](QLFS-TECHNICAL-PREVIEW.md).</td>
</tr>
<tr>
<td><strong>✦ Player experience</strong><br />Modern interface, accessibility and predictable instance management.</td>
<td><strong>🛡️ Secure distribution</strong><br />Integrity checks, protected development, signed official releases and privacy.</td>
</tr>
</table>

## Project links

- **[Official Discord](https://discord.gg/8RdsDNWYTj)** — the single official hub for project announcements, support, community discussion, events and early testing. Follow news and choose notification roles there.
- [Launcher source code](https://github.com/QuarcLight/QuarcLight) — public source and technical issues.
- [Roadmap](ROADMAP.md) — current planned milestones and QLFS direction.
- [Performance methodology](PERFORMANCE.md) — how measurements will be made.
- [Technical development changelog](CHANGELOG.md) — recorded engineering milestones.
- Project email: [quarclight@gmail.com](mailto:quarclight@gmail.com).

The launcher code is source-available under [PolyForm Noncommercial 1.0.0](https://github.com/QuarcLight/QuarcLight/blob/main/LICENSE). Noncommercial forks are subject to the license and brand policy. Commercial use outside it requires separate authorization. **Commercial server operators and partners:** contact the team through the [official Discord](https://discord.gg/8RdsDNWYTj) to discuss commercial licensing. Use the private /contact command in Discord. QuarcLight is independent of Mojang and Microsoft.
