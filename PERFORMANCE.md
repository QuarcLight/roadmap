# Performance

QuarcLight aims to make the launcher responsive and resource-efficient while protecting player data. We will publish measured results, not unverified speed claims.

**Status: pre-alpha.** No launcher benchmark data is available yet.

## Planned measurements

| Metric | Measurement |
|---|---|
| Launcher cold startup | Time from launch to interactive window |
| Idle resource use | Resident memory and CPU utilization after a fixed idle interval |
| Install and update | Wall-clock time for a fixed version/pack, with cold and warm caches reported separately |
| Storage footprint | Bytes occupied by identical profiles and cached assets |
| Game launch | Time from Play to a usable game menu, with identical Minecraft, Java and mods |
| World recovery | Snapshot and verified restoration time, with integrity checks |

## Reproducibility

Record hardware, OS, launcher versions, Java version, pack manifest, connection conditions and cache state. Repeat comparable workloads, publish sample counts and median/spread, and distinguish launcher resource use from game FPS. Include errors and limitations. Never use personal world saves, accounts, or credentials in public reports.

Results will be added only when a runnable build and a controlled comparison exist.
