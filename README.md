# SSD/FTL Research

Two simulator-based studies exploring FTL data placement and host-provided lifetime hints.

| Project | Research question | Key results |
|---|---|---|
| [Online Hot/Cold FTL](https://github.com/brightlcy/online-hotcold-ftl) | Can recent write frequency reduce garbage collection migration? | Alibaba dev4: WAF −34.03%, migration −47.51%. dev740 showed neutral behavior. |
| [Host Hint Safe Fallback](https://github.com/brightlcy/host-hint-safe-fallback) | When should an FTL stop trusting imperfect host placement hints? | False fallback rate decreased from 34.67% to 8.00% in a seed-matched comparison. |

## Experimental Scope

- **Online Hot/Cold:** Python FTL simulator evaluated on four finite Alibaba trace slices.
- **Host Hint:** Controlled synthetic experiments evaluated across five final seeds.
- Both projects share an FTL implementation lineage but evaluate different policies and workloads. Their WAF results are not directly comparable because their evaluation intervals differ.

## Limitations

These are simulator-based studies, not measurements from physical SSDs. They do not establish actual SSD latency, endurance, or production NVMe FDP behavior.

WAF is calculated as page programs divided by host writes.

See each project's README for implementation details, experimental methodology, reproduction instructions, and limitations.
