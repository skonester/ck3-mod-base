---
title: County
category: realm-and-succession
tags: [county, prosperity, development, control, control baseline, popular opinion, corruption, settlement size, fertility]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III 1.21.2 game files via ck3-mod-base
  - https://ck3.paradoxwikis.com/County
---

A county is a group of 1-7 baronies and the smallest title a playable landed ruler can hold. Its borders and its de jure duchy never change.

Since 1.21 two county stats, **Control** and **Popular Opinion**, drift toward a **Baseline**, and **Development was replaced by Prosperity**. Older guides that say "get Control to 100" or
"raise Development" are out of date. Settlement Size and Food belong to each holding: see [Trade and economy](trade-and-economy.md).

## Control

Control (0-100) is the ruler's grip on the county. Each month it moves toward the **Control Baseline**, by a base 0.1 and at least 0.05. Control above the Baseline decays back to it.

- The Baseline is **35** before modifiers. At 35 a county still loses 20% of its taxes and levies.
- **50 is the break-even point**: no penalties. Above it you gain levies, supply limit and, from 90, defender advantage. 100 no longer gives a tax bonus.
- **Raise the Baseline** with the Walls District and other buildings, stationed Men-at-Arms (each type has a Control value: [Men-at-Arms](../11-reference/men-at-arms.md)), and certain laws and perks for your capital.
- **It is lowered** by Settlement Size (-5 at level 2 down to -85 at level 10) and by each Corruption modifier.
- **Control drops at once** when the county changes hands in a war (-20), is besieged, or is hit by Peasant Factions.
- The Marshal task **Increase Control in County** speeds the climb *up to* the Baseline and removes Corruption. It does not lift Control past the Baseline.
- Travel is more dangerous where Control is below 35.

## Popular Opinion

Popular Opinion (-100 to 100) is how the people feel about the county's holder. It drifts toward its Baseline by a base 0.5 a month, at least 0.1. Unhappy counties start or join Peasant and Populist Factions.

| Cause | Effect |
|---|---|
| Holder of a different faith | Up to -10 (Astray), -20 (Hostile) or -30 (Evil), scaled by the county faith's Fervor: at 50 Fervor, half |
| Holder of a different culture | Up to -15 at zero Cultural Acceptance, shrinking to 0 at 100% |
| Settlement Size | -2 at level 2 down to -25 at level 10 |
| Food shortage | Lowers it |
| Corruption | See the table below |

Convert the county's faith or culture with the matching council task.

## Prosperity

Prosperity (0-100) replaces Development. **100 Prosperity Growth = +1 Prosperity.**

| Per point | At 100 |
|---|---|
| +0.25% taxes | +25% taxes |
| +150 Supply Limit | +15,000 Supply Limit |
| +0.5% Sell Prices (uses the average of the Market's counties) | +50% Sell Prices |

Average Prosperity also speeds up a culture's innovations (+0.02 per average level) and era progress. Below 50 Prosperity goods are slightly cheaper to buy.

**Ways to raise it**

- **Steward task: Increase Prosperity in County.** Monthly growth is `0.1 + 0.175 × Stewardship`, reduced as Prosperity rises.
- **Spread**: 0.1 a month per point of difference to the most prosperous neighbor. Only the highest neighbor counts.
- Buildings, roads, trade, Monastic Orders, court positions and artifacts.

**The task's penalty** grows with Prosperity up to -87.5%. The Steward's culture decides where that maximum is reached:

| Steward's culture knows | Maximum penalty reached at |
|---|---|
| None of these | 10 Prosperity |
| Public Works | 20 |
| Communal Government | 35 |
| Urbanization | 55 |
| Renaissance Thought | 90 |

Tribal rulers can also suffer a further -50%.

**Prosperity falls** when Control is under 35, from -0.25 growth a month at 30-34 Control to -5 at 0-4.

## County Corruption

Corruption modifiers appear while **Control is below 24** or the holder is **in debt**. A county can have 3 at most.

- A county whose Control *Baseline* is 24 or higher does not gain Corruption. That makes the Baseline the real defense.
- Untreated Corruption gets worse. While Control stays below 24, each quarter has a 10% chance to push a modifier to its next stage, up to stage 3.
- Each stage lowers the Control Baseline by 5 / 10 / 15, so Corruption feeds itself.
- Clear it with the Marshal's Increase Control task, get out of debt, and raise the Baseline.

All modifiers and stages are in the table at the end.

## County Fertility

County Fertility affects Herd. Things like steppe season, Terrain, Holding type, and more affects County Fertility & Fertility Growth.

<!-- BEGIN GENERATED county-tables -->
_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

## Control levels

| Control | Level | Effects |
|---|---|---|
| 0-4 | Nonexistent | -90% Holding Taxes, -90% Levy Size, -50% Monthly Barter Goods, -5 Prosperity decline /month |
| 5-9 | Lawless | -85% Holding Taxes, -85% Levy Size, -42.5% Monthly Barter Goods, -3.5 Prosperity decline /month |
| 10-14 | Chaotic | -70% Holding Taxes, -70% Levy Size, -35% Monthly Barter Goods, -2 Prosperity decline /month |
| 15-19 | Unruly | -60% Holding Taxes, -60% Levy Size, -30% Monthly Barter Goods, -1 Prosperity decline /month |
| 20-24 | Troubled | -50% Holding Taxes, -50% Levy Size, -25% Monthly Barter Goods, -0.75 Prosperity decline /month |
| 25-29 | Tenuous | -40% Holding Taxes, -40% Levy Size, -20% Monthly Barter Goods, -0.5 Prosperity decline /month |
| 30-34 | Precarious | -30% Holding Taxes, -30% Levy Size, -15% Monthly Barter Goods, -0.25 Prosperity decline /month |
| 35-39 | Fragile | -20% Holding Taxes, -20% Levy Size, -10% Monthly Barter Goods |
| 40-44 | Marginal | -10% Holding Taxes, -10% Levy Size, -5% Monthly Barter Goods |
| 45-49 | Uncertain | -5% Holding Taxes, -5% Levy Size, -2.5% Monthly Barter Goods |
| 50-54 | Ordinary | 0% Holding Taxes |
| 55-59 | Manageable | +3% Levy Size, +2.5% Levy Reinforcement Rate, +2% Supply Limit |
| 60-64 | Settled | +4% Levy Size, +5% Levy Reinforcement Rate, +4% Supply Limit |
| 65-69 | Orderly | +5% Levy Size, +7.5% Levy Reinforcement Rate, +6% Supply Limit |
| 70-74 | Stable | +6% Levy Size, +10% Levy Reinforcement Rate, +8% Supply Limit |
| 75-79 | Organized | +8% Levy Size, +12.5% Levy Reinforcement Rate, +10% Supply Limit |
| 80-84 | Assertive | +10% Levy Size, +15% Levy Reinforcement Rate, +12% Supply Limit |
| 85-89 | Disciplined | +15% Levy Size, +17.5% Levy Reinforcement Rate, +14% Supply Limit |
| 90-94 | Secure | +18% Levy Size, +20% Levy Reinforcement Rate, +16% Supply Limit, +1 Defender Advantage |
| 95-99 | Entrenched | +20% Levy Size, +22.5% Levy Reinforcement Rate, +18% Supply Limit, +2 Defender Advantage |
| 100 | Absolute | +25% Levy Size, +25% Levy Reinforcement Rate, +20% Supply Limit, +3 Defender Advantage |

## County Corruption modifiers

| Corruption | Stages | Effects (stage 1 → 2 → 3) |
|---|---|---|
| Incompetent Tax Collection | 3 | -5 Control Baseline, -40% Civic Taxes, -40% Urban Taxes, -40% Artisan Taxes → -10 Control Baseline, -55% Civic Taxes, -55% Urban Taxes, -55% Artisan Taxes → -15 Control Baseline, -70% Civic Taxes, -70% Urban Taxes, -70% Artisan Taxes |
| Deserting Levies | 3 | -5 Control Baseline, -30% Levy Size, +5 Travel Danger → -10 Control Baseline, -40% Levy Size, +10 Travel Danger → -15 Control Baseline, -50% Levy Size, +15 Travel Danger |
| Smuggling Ring | 3 | -5 Control Baseline, -30% Prosperity growth factor, -30% Supply Limit → -10 Control Baseline, -50% Prosperity growth factor, -40% Supply Limit → -15 Control Baseline, -80% Prosperity growth factor, -50% Supply Limit |
| Banditry Afoot | 3 | -5 Control Baseline, -20% Hinterland Taxes, -20% Agricultural Taxes, -50% Prosperity growth factor, +10 Travel Danger → -10 Control Baseline, -30% Hinterland Taxes, -30% Agricultural Taxes, -80% Prosperity growth factor, +20 Travel Danger → -15 Control Baseline, -40% Hinterland Taxes, -40% Agricultural Taxes, -80% Prosperity growth factor, +30 Travel Danger |
| Inefficient Census | 3 | -5 Control Baseline, -20% Urban Taxes, -30% Garrison Size → -10 Control Baseline, -30% Urban Taxes, -40% Garrison Size → -15 Control Baseline, -40% Urban Taxes, -50% Garrison Size |
| Lack of Sheriffs | 3 | -5 Control Baseline, -20% Civic Taxes, -10 Popular Opinion Baseline, -30% Prosperity growth factor, +5 Travel Danger → -10 Control Baseline, -30% Civic Taxes, -15 Popular Opinion Baseline, -50% Prosperity growth factor, +10 Travel Danger → -15 Control Baseline, -40% Civic Taxes, -20 Popular Opinion Baseline, -80% Prosperity growth factor, +15 Travel Danger |
| Distrust of Courts | 3 | -5 Control Baseline, -25 Popular Opinion Baseline → -10 Control Baseline, -35 Popular Opinion Baseline → -15 Control Baseline, -45 Popular Opinion Baseline |
| Thievery Afoot | 3 | -5 Control Baseline, -10% Artisan Taxes, -10% Civic Taxes, -80% Prosperity growth factor, +5 Travel Danger → -10 Control Baseline, -15% Artisan Taxes, -15% Civic Taxes, -80% Prosperity growth factor, +10 Travel Danger → -15 Control Baseline, -20% Artisan Taxes, -20% Civic Taxes, -80% Prosperity growth factor, +15 Travel Danger |
| Unsafe Highways | 3 | -5 Control Baseline, -10 Popular Opinion Baseline, -20% Prosperity growth factor, +5 Travel Danger → -10 Control Baseline, -15 Popular Opinion Baseline, -30% Prosperity growth factor, +10 Travel Danger → -15 Control Baseline, -20 Popular Opinion Baseline, -50% Prosperity growth factor, +15 Travel Danger |
| Uncooperative Guilds | 3 | -5 Control Baseline, +25% Construction time, +25% Construction gold cost, +25% Construction piety cost, +25% Construction prestige cost → -10 Control Baseline, +40% Construction time, +40% Construction gold cost, +40% Construction piety cost, +40% Construction prestige cost → -15 Control Baseline, +60% Construction time, +60% Construction gold cost, +60% Construction piety cost, +60% Construction prestige cost |
| Lackluster Administration | 3 | -50% Levy Reinforcement Rate, -5 Control Baseline → -10 Control Baseline, -65% Levy Reinforcement Rate, -5% Holding Taxes → -15 Control Baseline, -80% Levy Reinforcement Rate, -10% Holding Taxes |
| Roaming Bandits | 3 | +10 Travel Danger, -5 Control Baseline, -10 Popular Opinion Baseline → -10 Control Baseline, +20 Travel Danger, -20 Popular Opinion Baseline → -15 Control Baseline, +30 Travel Danger, -30 Popular Opinion Baseline |
| Wild Beast Attacks | 3 | -5 Control Baseline, +5 Travel Danger, +15% County fertility decline mult, -15 Popular Opinion Baseline → -10 Control Baseline, +10 Travel Danger, +25% County fertility decline mult, -25 Popular Opinion Baseline → -15 Control Baseline, +15 Travel Danger, +35% County fertility decline mult, -35 Popular Opinion Baseline |
| Upset Shepherds | 3 | -5 Control Baseline, -20 Popular Opinion Baseline, +25% County fertility decline mult → -10 Control Baseline, -30 Popular Opinion Baseline, +35% County fertility decline mult → -15 Control Baseline, -40 Popular Opinion Baseline, +45% County fertility decline mult |
| Renegade Warriors | 3 | -5 Control Baseline, +20 Travel Danger, -20 Popular Opinion Baseline, -50% Hostile Raid Time → -10 Control Baseline, +30 Travel Danger, -30 Popular Opinion Baseline, -60% Hostile Raid Time → -15 Control Baseline, +40 Travel Danger, -40 Popular Opinion Baseline, -70% Hostile Raid Time |
| Unruly Nomads | 3 | -5 Control Baseline, -30 Popular Opinion Baseline → -10 Control Baseline, -45 Popular Opinion Baseline → -15 Control Baseline, -60 Popular Opinion Baseline |
<!-- END GENERATED county-tables -->
