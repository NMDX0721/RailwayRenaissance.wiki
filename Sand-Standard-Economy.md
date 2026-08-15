# Sand-Standard Economy

> The economic engine is the runtime heart of the game — it settles all income, expenses, trend-line changes, and system interactions on a daily basis. Story is the lifeline of the economy.

## Description

The Sand-Standard Economy Core is the financial backbone of *Railway Renaissance: Sand Energy Impact*. Modeled as a Discrete-Time Dynamic System (DTDS), it updates state variables — Money, Trust, Train Condition, Passenger Flow, and more — every in-game day. Every player decision (dispatch plan, maintenance strategy, crew assignment, service policy, external strategy) is translated into tangible financial consequences through this core. The economy does not run in isolation: it receives penetration-rate influence from the Iron Dragon Competition System, wage and efficiency modifiers from the Seonmin Personnel System, and event shocks from the Suiyue Narrative Engine. It is the central hub through which all numerical flows pass. Its core design principle is "story is the lifeline": pure operations inevitably lose money in the early game, so players must advance the plot and complete prologue tasks to secure the cash injections needed to survive.

## Core Mechanics

| Mechanic | Effect | Numeric Node |
|----------|--------|-------------|
| Daily Settlement Loop (AdvanceDay) | Dispatch plan → passenger flow → income → fuel → wages → maintenance → net income → trend changes, 17 steps in order | `GameData.AdvanceDay()` |
| Seasonal System | Spring ×1.15 (tea harvest) / Summer ×1.05 (tourism) / Autumn ×1.20 (freight peak) / Winter ×0.90 (off-season) | `SeasonModifier` (looked up by `Day`) |
| Capacity Constraint | Per-trip passenger flow vs carriage capacity (30 seats/car × trips); demand > 120% capacity triggers crowding penalty (Trust -1/day) | `CarCount × 30 × trips` |
| Sand Penetration Link | The `(1 - penetration)` factor in the passenger formula reads the Iron Dragon system's city penetration in real time | `SandRivalManager` city penetration |
| Piecewise Trust Factor | Trust <30: passenger avalanche (×0.25); 30-70: normal linear; ≥70: diminishing returns | `TrustFactor` piecewise formula |
| 3-Level Bankruptcy Protection | Money ≤10,000 warning → ≤5,000 emergency injection (Old Chen's 10,000) → ≤0 government bailout (5,000 + political pressure) | `CheckBankruptcy()` |

## Key Values

| Value | Baseline | Note |
|-------|----------|------|
| Starting Capital | 40,000 sand dollars | Normal difficulty (Fireman 50,000 / Engineer 30,000) |
| Ticket Price | 35 sand dollars/person | 23 km × 1.5 sand dollars/km |
| Diesel Price | 15 sand dollars/liter | 2026 price 6.7 yuan × 50-yr inflation 2.29 |
| Fuel Consumption | 58.5 L/100km | NF-5 Ox locomotive |
| Base Subsidy | 8,000 sand dollars/month | Minimum government support, credited as 8000/30 per day |
| Monthly Wages (5-person team) | 90,000 sand dollars | Safety-first configuration (rank × post coefficient) |
| Early Monthly Net Loss | ~ -106,875 sand dollars | Months 1-2; depends on story subsidies |
| Break-even (operations only) | 5 carriages + 75% occupancy | Around month 12 |

## Interactions

- **Iron Dragon Competition System**: Sand penetration rate directly affects the `(1 - penetration)` factor; penetration rising from 0.15 to 0.50 cuts passenger flow by ~41%
- **Seonmin Personnel System**: Crew wages count as daily expenses; higher skills lower maintenance costs and raise service quality
- **Suiyue Narrative Engine**: Trend-line data serves as event triggers (losses trigger financial-crisis events); event outcomes feed back into the economy
- **Chollima Genesis Core**: City population, industry types, and the dependency graph determine passenger baseline and freight revenue

## See Also

- [Sand-Standard Economy Design Doc](../../参考资料/沙本位经济核.md) (v4.2, full formulas, diagnosis A1-A9 and optimization O1-O9)
- [Cross-System Linkage Formula](../../docs/compose/specs/跨系统联动公式.md)
- [Core Gameplay Loop](../../docs/compose/specs/核心玩法循环.md)

*[Back to Home](Home)*