# Suiyue Narrative Engine

> Narrative is not "story interjection" — it is "the world speaking." Named after the dormant strong AI prototype Suiyue, the engine reads the world state and tells its true story.

## Description

The Suiyue Narrative Engine is the game's three-layer narrative system, named after the strong AI prototype Suiyue (Car 0721) who slept for 23 years. It reads the world seed (city dependency graph, resource distribution, political tendency), the current positions of the five trend lines, character relationships (favorability), and recent player actions to generate news events, NPC dialogue, mission descriptions, and narration text. The engine works in three layers: **hard-coded main story** (prologue script, 100% controllable), **template-based narrative** (matching event templates to world state and filling parameters — the current phase), and **AI-generated narrative** (LLM-driven, a future phase). Suiyue's core contradiction: she is a product of sand energy technology, yet she helps revive the railways — the deeper her favorability, the more of her memories about the truth of sand energy unlock.

## Core Mechanics

| Mechanic | Effect | Numeric Node |
|----------|--------|-------------|
| World Analyzer | Reads the 5 trend lines, detects threshold crossings and trend changes, reads character states and events from the last 5 days | `NarrativeContext` |
| Story Evaluator | Assesses triggerable events based on seed structure + trend-line positions + character relations + cooldowns | `StoryPossibility[]` |
| Template Matching | Iterates templates, validates conditions, ranks by match score, excludes templates in cooldown | `narrative_templates.json` |
| Parameterized Filling (TemplateFiller) | Replaces `{city}`, `{incident_type}`, `{delay_hours}` placeholders | `TemplateFiller.Fill()` |
| Favorability Dialogue System | 0-100 favorability determines tone, reply tendency, and dialogue length (no reply → 30-100 chars) | `Favorability` |
| Suiyue Memory Unlock | 0-30: operations Q&A only → 31-60: reveals the past → 61-80: grandfather's story → 81-100: the sand energy truth | Favorability stage thresholds |

## Key Values

| Value | Baseline | Note |
|-------|----------|------|
| Event Cooldown | 7 days | Same template won't trigger during cooldown |
| Operations Events Share | 40% | Equipment failure, passenger changes (trend detection) |
| Character Events Share | 25% | Crew dialogue, Suiyue memories (favor/fatigue detection) |
| Competition Events Share | 20% | Sand actions, price wars (sand AI rounds) |
| Political Events Share | 15% | Policy changes, subsidy adjustments (political cycle) |
| Prologue Event Density | High | Day 0-4, scripted event every scene |
| Survival Phase Interval | 1 event per 3-5 days | Template-based events |
| Memory Unlock Thresholds | 30 / 60 / 80 / 100 | Staged Suiyue memory unlocks |

## Interactions

- **Sand-Standard Economy**: Trend-line data serves as narrative trigger conditions; event outcomes (subsidies, accidents) feed back into the economy
- **Chollima Genesis Core**: City dependency graph determines event probability; resource distribution pattern determines event-type tendency (concentrated → single-point failure events)
- **Seonmin Personnel System**: Crew fatigue/loyalty triggers character dialogue events; NPC memory affects dialogue content
- **Iron Dragon Competition System**: Sand AI action rounds trigger competition narrative events; penetration changes trigger news
- **Visual Novel System**: Narrative output is rendered as dialogue, news, or narration via the VN system

## See Also

- [Suiyue Narrative Engine Design Doc](../../docs/compose/specs/岁月叙事引擎.md) (v2.0, full architecture, template system, AI interface design)
- [Visual Novel System Design](../../参考资料/视觉小说系统设计.md)
- [World Building Extended](../../参考资料/世界观扩展设定.md)

*[Back to Home](Home)*