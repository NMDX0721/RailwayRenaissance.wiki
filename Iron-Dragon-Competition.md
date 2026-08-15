# Iron Dragon Competition System

> Sand energy is not a "random event" — it is an AI opponent with its own strategy. The Iron Dragon is USET's dark side. The heavenly horse gallops through the sky; the dragon moves beneath the earth. One builds worlds, the other manages the rival.

## Description

The Iron Dragon Competition System controls all competitive actions of USET (United Sand Energy Technology) in the game, and is the dark half of the "Chollima / Iron Dragon" mirror-image design. It operates on two levels: the **open face** of sand energy penetration (Chollima brand promotion, advertising, trial rides, price wars — competing for market share) and the **hidden face** of the Iron Dragon Project (approaching struggling lines as a "Railway Preservation Foundation," embedding acquisition clauses in aid agreements, and ultimately buying lines cheap before scrapping the tracks for sand-energy routes). The system includes per-city penetration rates, a 30-day sand AI decision cycle, AI memory (recording player counterattacks and adjusting strategy), player countermeasures, and a key event timeline for the Iron Dragon Project — it is an AI opponent with memory and strategy that targets the player's weaknesses, not a passive event generator.

## Core Mechanics

| Mechanic | Effect | Numeric Node |
|----------|--------|-------------|
| City Penetration Rate | Per-city 0-1, initial 0.15, natural growth +0.0015/day, decay -0.0005/day | `SandRivalManager.penetration[city]` |
| 30-Day Action Round (Sand AI) | Assess global situation → pick strategy by penetration (ad campaign / free trial / price war / acquisition probe) → execute → record | 30-day timer + AI decision tree |
| Sand AI Memory | Records player actions and counterattack results; switches strategy if last move was countered | `SandAIMemory` class |
| Penetration → Passenger/Revenue | 0.30-0.45: flow -15%; 0.60-0.75: flow -40%; 0.75+: flow -60%, with rising political pressure | Penetration tier table |
| Player Countermeasures | PR (community 200 / media 500 / lobbying 1,000 / festival 2,000 sand dollars) + operational moves (discounts / better service / feeder partnerships) | Cooldown timers |
| Iron Dragon Acquisition Offer | Triggered when penetration >0.60 or the player is cash-strapped; offers to "preserve" the line | Acquisition event |

## Key Values

| Value | Baseline | Note |
|-------|----------|------|
| Initial Penetration | 0.15 / city | Baseline after 4 years of abandonment |
| Natural Growth | +0.0015/day | ~0.045/month, 0.54/year |
| Natural Decay | -0.0005/day | Sand incidents / reputation loss |
| Action Round Interval | 30 days | Sand AI decision cycle |
| Ad Campaign | Penetration +0.05, Trust -0.03 | Triggered when global penetration <0.30 |
| Price War | Revenue -15% for 14 days | Triggered when penetration >0.50 |
| Acquisition Trigger | Penetration >0.60 OR player cash-strapped | Core Iron Dragon mechanism |
| PR Cost Range | 200-2,000 sand dollars | 7-60 day cooldowns |

## Interactions

- **Sand-Standard Economy**: Penetration rate affects the `(1 - penetration)` factor in the passenger formula in real time; the player's financial status decides when Iron Dragon makes contact
- **Chollima Genesis Core**: City penetration base and political lean determine initial penetration and growth speed (fast in market, slow in authoritarian)
- **Suiyue Narrative Engine**: Sand AI action rounds trigger competition narrative events; penetration changes trigger news
- **Seonmin Personnel System**: (Reserved) Crew loyalty may affect counter-penetration effectiveness

## See Also

- [Iron Dragon Competition System Design Doc](../../docs/compose/specs/铁龙竞争系统.md) (v2.0, full behavior model, countermeasures, event timeline)
- [Sand-Standard Economy Design Doc](../../参考资料/沙本位经济核.md)
- [Core Gameplay Loop](../../docs/compose/specs/核心玩法循环.md)
- [USET (United Sand Energy Technology)](USET（联合沙能科技）)

*[Back to Home](Home)*