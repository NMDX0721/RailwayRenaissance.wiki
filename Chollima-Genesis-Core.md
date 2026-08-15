# Chollima Genesis Core

> The world is not random events — it is a random world. The Genesis Core is the source of every difference between playthroughs.

## Description

The Chollima Genesis Core is the "structural seed" of the game world. Rather than rolling dice to tweak numbers at the start of each game, it generates three immutable world skeletons: the **City Dependency Graph** (import/export resource dependencies between cities and their industry types), the **Resource Distribution Logic** (concentrated / dispersed / politically-intervened), and the **Political Tendency** (global + city-level lean + cycle length). All subsequent systems — Economy, Narrative, Competition, Personnel — grow on top of this skeleton: the same event carries entirely different meaning on different skeletons. The Core's output is an immutable **WorldSeedData** package, and players can share the same world via seed codes to compete on identical maps.

## Core Mechanics

| Mechanic | Effect | Numeric Node |
|----------|--------|-------------|
| City Dependency Graph Generation | Builds a directed graph (4-7 cities) of import/export dependencies, strong-connectivity checked | `WorldSeedData.cities[].dependencies` |
| Resource Distribution Pattern | Concentrated (bottleneck 0.35) / Dispersed (0.10) / Political (0.25, intervention prob. 0.15) | `resource_distribution.pattern` |
| Political Tendency Generation | Global tendency (authoritarian/market/welfare) + city-level ±1 offset, 150-210 day cycle | `political_tendency` + `political_cycle_length` |
| 5 Initial Trend Values | Trust/Fiscal/Penetration/Political/Decay baseline ± jitter | `initial_trends.*` |
| City-to-Region Assignment | Cities assigned to Regions 0-5 by population and coordinates, determining unlock order | `cities[].unlock_region` |
| Seed Code Sharing | `RR-XXXXX-YYYYY` format (5 hex digits + checksum); entering it reproduces the same world | `WorldGenerator.GenerateFromSeedCode()` |

## Key Values

| Value | Baseline | Note |
|-------|----------|------|
| Number of Cities | 4-7 | At least 1 mining + 1 agriculture guaranteed |
| Initial Trust | 0.62 ± 0.05 | Trend baseline |
| Initial Fiscal Pressure | 0.30 ± 0.05 | Trend baseline |
| Initial Sand Penetration | 0.15 ± 0.05 | Weighted average of city-level penetration |
| Initial Political Pressure | 0.20 ± 0.05 | Trend baseline |
| Initial Infrastructure Decay | 0.30 ± 0.05 | Trend baseline |
| Political Cycle Length | 180 ± 30 days | Global tendency switch |
| Bottleneck Risk | 0.10-0.40 | Varies with distribution pattern |

## Interactions

- **Sand-Standard Economy**: City population → passenger baseline; industries → freight revenue; dependency graph → link-disruption penalties (dependent output -50%)
- **Suiyue Narrative Engine**: Dependency graph → event probability; distribution pattern → event-type tendency; NPC pool → character appearances
- **Iron Dragon Competition System**: City penetration base → initial penetration; political lean → penetration growth speed (fast in market, slow in authoritarian)
- **Seonmin Personnel System**: City NPC pool → recruitable employees when the city unlocks
- **Region Unlock System**: City coordinates/population/type → unlock conditions and new features

## See Also

- [Chollima Genesis Core Design Doc](../../docs/compose/specs/千里马创世核.md) (v3.0, full JSON structure, generation algorithm, 5 preset seeds)
- [Core Gameplay Loop](../../docs/compose/specs/核心玩法循环.md)
- [Region Unlock and Political System Design](../../docs/compose/specs/区域解锁与政治系统设计.md)

*[Back to Home](Home)*