---
title: Barony and holdings
category: realm-and-succession
tags: [barony, holdings, capital, castle, city, temple, tribe, temple citadel, nomadic settlement, herder pens, terrain]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III 1.21.2 game files via ck3-mod-base
  - https://ck3.paradoxwikis.com/Barony
---

A barony is the lowest title rank and the only one that is not playable, though playable characters can hold baronies. A county has 1-7 of them, always in the same realm as the county.
A barony may be empty or have a **holding**. A holding is made of [districts](buildings-overview.md).

## Capitals

- **County capital**: the county's main barony. It always belongs to the holder of the county and is the only barony that can have a Resource District.
- **Duchy capital**: the only place for a Duchy District, which works only while the holder also has the duchy title.
- **Realm capital**: where the ruler lives. It always passes to the primary heir.
- **Market Capital**: the county at the center of a Market, normally the de jure ducal capital. See [Trade and economy](trade-and-economy.md).

See also: Nomadic capital, the domicile of Nomadic government.

## Holdings

A new holding creates a title for its barony, which you can keep or grant. Building or upgrading a holding's main building takes 5 years before bonuses. Castles, cities and temples have 4 levels and cost 200 / 150 / 200 / 250 gold for levels 1-4.

| Holding | Levels | Main benefits per level (1 / 2 / 3 / 4) |
|---|---|---|
| **Castle** | 4 | +125/225/325/425 levies; +150/450/750/1050 garrison; Fort Level +1/4/8/13; stationed Men-at-Arms bonuses; Control Baseline +1/2/3/5; small civic tax |
| **City** | 4 | +75/125/175/225 levies; Urban Taxes +0.35/0.65/0.95/1.25 a month; Settlement Size Baseline +10/20/30/40 |
| **Temple** | 4 | +55/85/115/145 levies; Religious Taxes +0.1/0.2/0.3/0.4 a month; Settlement Size Baseline +10/20/20/25 |
| **Temple Citadel** | 4 | Built only by Mandala rulers. +125/225/325/425 levies; Fort Level +1/4/6/8; Religious Taxes +0.1/0.2/0.3/0.4 a month |
| **Tribal Hold** | 2 | +175/275 levies; +250/500 garrison; Fort Level +1/2; level 2 needs Plenary Assemblies. Costs prestige as well as gold |
| **Nomadic Settlement** | 1 | Useful only to Nomadic rulers |
| **Herder Pens** | 1 | Held by Herder rulers |

Castle levels 2, 3 and 4 need the Early Medieval, High Medieval and Late Medieval era. Cities follow the same eras, one era earlier with the Republican Legacy or Parochialism tradition.
Complete figures and conditions: [Holding buildings](../11-reference/buildings-holdings.md).

Which holdings a ruler can use directly depends on government: [Government overview](government-overview.md). Whether a ruler may hold temples depends on the Rite's clerical doctrine: [Doctrines](../03-religion-and-culture/doctrines.md).

## Terrain

Each barony has one dominant terrain. It sets movement speed, combat width and the defender's advantage, and changes supply, danger, Settlement Size Baseline and what is cheap to produce. Few buildings still require a terrain, mostly ones tied to a cultural tradition.

<!-- BEGIN GENERATED terrain -->
_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

## Terrain table

| Terrain | Movement speed | Combat width | Defender | Barony effects |
|---|---|---|---|---|
| Plains | 100% | 100% |  | +10 Travel Danger, +0.25 County fertility growth add, +25% Grain Production, +25% Flax Production, +30 Settlement Size Baseline |
| Farmlands | 100% | 100% |  | +0.05 Agricultural Taxes /month, +50% Supply Limit, +0.35 County fertility growth add, +20 Food Supply, +50% Cereals Production, +50% Flax Production, +40 Settlement Size Baseline |
| Hills | 80% | 80% | +5 Advantage | +0.02 Mining Taxes /month, -10% Supply Limit, +45 Travel Danger, +0.2 County fertility growth add, +10% Wine Production, +25% Stone Production, +20 Settlement Size Baseline |
| Mountains | 50% | 50% | +12 Advantage | +0.02 Mining Taxes /month, -50% Supply Limit, +65 Travel Danger, +0.15 County fertility growth add, -25% Cereals Production, +50% Stone Production, +25% Wool Production, +10 Settlement Size Baseline |
| Desert | 70% | 100% |  | -30% Supply Limit, +50 Travel Danger, +0.25 County fertility growth add, -50% Cereals Production, +25% Salt Production, -50% Carpentries Production, +25% Incense Production |
| Desert Mountains | 50% | 50% | +12 Advantage, -30% Retreat Losses | -60% Supply Limit, +65 Travel Danger, +0.15 County fertility growth add, -25% Cereals Production, +25% Wool Production, +10 Settlement Size Baseline |
| Oasis | 100% | 100% |  | +10% Supply Limit, +10 Travel Danger, +0.35 County fertility growth add, +10 Food Supply, +50% Fruit Production, -25% Carpentries Production, +30 Settlement Size Baseline |
| Jungle | 50% | 70% | +6 Advantage | +0.02 Hinterland Taxes /month, -25% Supply Limit, +65 Travel Danger, +0.05 County fertility growth add, -50% Grain Production, -25% Beasts of Burden Production, +50% Carpentries Production, +25% Spices Production, +10% Hinterland Taxes, +10 Settlement Size Baseline |
| Forest | 80% | 90% | +3 Advantage | -10% Supply Limit, +45 Travel Danger, +0.15 County fertility growth add, +0.05 Hinterland Taxes /month, +10% Hinterland Taxes, +50% Carpentries Production, +25% Furs Production, +25% Honey Production, +10 Settlement Size Baseline |
| Taiga | 80% | 80% | +4 Advantage | +0.02 Hinterland Taxes /month, -20% Supply Limit, +55 Travel Danger, +0.15 County fertility growth add, -50% Cereals Production, +50% Carpentries Production, +50% Furs Production |
| Wetlands | 70% | 60% | +5 Advantage, +20% Friendly Fatal Casualties, +25% Retreat Losses | +0.03 Hinterland Taxes /month, -25% Supply Limit, +65 Travel Danger, +0.2 County fertility growth add, +10% Salt Production, +25% Fish Production, -25% Grain Production, -25% Millet Production, +25% Rice Production, +20 Settlement Size Baseline |
| Steppe | 100% | 100% |  | +50 Travel Danger, +0.35 County fertility growth add, +50% Beasts of Burden Production, +25% Wool Production, -25% Grain Production |
| Floodplains | 100% | 75% |  | +0.03 Agricultural Taxes /month, +35% Supply Limit, +35 Travel Danger, +0.2 County fertility growth add, +25% Cereals Production, +25% Cotton Production, +40 Settlement Size Baseline |
| Drylands | 100% | 100% |  | +35 Travel Danger, +0.25 County fertility growth add, +25% Millet Production, +25% Cotton Production, +20 Settlement Size Baseline |
| Terraced Hills | 80% | 80% | +5 Advantage | +0.02 Agricultural Taxes /month, +10% Supply Limit, +200% Sugar Production, +200% Cotton Production, +200% Flax Production, +10% Tea Production, +50% Rice Production, +10 Food Supply, +30 Settlement Size Baseline |
<!-- END GENERATED terrain -->
