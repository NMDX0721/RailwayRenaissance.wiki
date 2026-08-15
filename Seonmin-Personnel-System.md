# Seonmin Personnel System

> Every employee is a person, not a set of numbers — fatigue and loyalty never appear on the UI; they reveal themselves through words and behavior.

## Description

The Seonmin Personnel System manages all recruitable and hired employees in the game. It follows the design philosophy of "minimizing digital input": skill levels (1-5) and skill potential (1-5 stars) are visible, but **fatigue and loyalty are hidden** — the player never sees a "fatigue HP bar" or a "loyalty progress bar", and must infer a crew member's state from behavioral leaks: dialogue turning terse, refusal to work overtime, declining operational efficiency. The system covers crew data management, role matching, skill growth, hidden fatigue/loyalty mechanics, recruitment channels, and attrition. Employees directly affect the economic core (wage costs, maintenance costs, operational efficiency) and are the key to the game's "operational feel" — staffing is always tight, and an unfilled post always has a price.

## Core Mechanics

| Mechanic | Effect | Numeric Node |
|----------|--------|-------------|
| Fatigue System (Hidden) | +10/day base, +5/day after 7 straight days, +3/day for drivers; 61-80: efficiency -25%, accident +15%; 81-100: forced rest | `CrewMember.fatigue` (0-100) |
| Loyalty System (Hidden) | +0.1/day for on-time pay, -1.0/day for late pay, -5.0/incident; <30: 10%/day resignation chance, <0: immediate resignation | `CrewMember.loyalty` (0-100) |
| Skill Growth Curves | 5 skills at 5 levels each, 15-600 days to level up, modified by role-match/mentor/training coefficients | `SkillData.exp` / `expToNext` |
| Role Matching System | Core-skill match: +15~20% efficiency and fewer accidents; level shortfall: efficiency ×0.5, accident rate ×2 | Role requirements vs crew skills |
| Recruitment Channels | Community referral (free, 30d cooldown) / Ad (500 sand dollars, 15d) / Headhunter (2,000 sand dollars, 60d) | Recruitment cooldown timers |
| NPC Memory System | Records topics, punctuality, package delivery; influences subsequent VN dialogue | `NpcMemory` class |

## Key Values

| Value | Baseline | Note |
|-------|----------|------|
| Initial Crew | 5 people | Old Chen/Zhang Gong/Li Ayi/Zhao Shifu/Xiao Fang (Wang Xiaodi a potential recruit) |
| Daily Fatigue Gain | +10/day | Base; drivers +3; rest days recover 30 |
| Crew Size Demand | 1-2 per post, 5 posts | Driver/Mechanic/Conductor/Attendant/Dispatcher |
| Initial Loyalty | 50 | Neutral start for all employees |
| Skill Level Range | 0-5 | Driving/Repair/Management/Service/Freight |
| Base Salary | 15,000 sand dollars/month | 2076 baseline × rank coefficient × post coefficient |
| Monthly Wages (5-person team) | ~90,000 sand dollars | Safety-first configuration |
| Driving Max-Level Time | 1,200 days | 0→5 (longest of all skills) |

## Interactions

- **Sand-Standard Economy**: Crew wages count as daily expenses; higher skills lower maintenance costs and raise service quality
- **Suiyue Narrative Engine**: Fatigue/loyalty triggers character dialogue events; NPC memory affects narrative content
- **Chollima Genesis Core**: City NPC pool determines recruitable employees when cities unlock
- **Visual Novel System**: Employee behavioral leaks are conveyed through VN dialogue text

## See Also

- [Seonmin Personnel System Design Doc](../../docs/compose/specs/先民人事系统.md) (v2.0, full data model, growth curves, hidden mechanics)
- [Character Design](../../参考资料/角色设定.md)
- [Cross-System Linkage Formula](../../docs/compose/specs/跨系统联动公式.md)

*[Back to Home](Home)*