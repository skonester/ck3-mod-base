---
title: Buildings and districts overview
category: realm-and-succession
tags: [buildings, districts, construction, holdings, building slots, needs, settlement size, resource district, duchy district]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III 1.21.2 game files via ck3-mod-base
  - https://ck3.paradoxwikis.com/Building
---

Since 1.21 buildings sit inside **districts**: county → barony → holding → districts → buildings. The older system, with a handful of generic slots per barony, 8-level buildings and a terrain
chart of what fits where, is gone. This page explains the rules. Exact costs and effects are in the reference tables linked below.

## District types

| District | Where | Notes |
|---|---|---|
| **Holding** | Every holding, exactly one | Its main building is the castle, city, temple and so on. Upgrading it raises the holding's tier and opens building slots |
| **Standard** | Any holding | 1 slot to begin with, more with Settlement Size (up to +5). Most are **urban** (grow the settlement) or **rural** (keep it small) |
| **Resource** | County capitals only | Extracts one raw Trade Good from the county's Potential Production |
| **Duchy** | The de jure capital of a duchy, one per duchy | Works only while its owner also holds the duchy title. Often affects every holding in the duchy |
| **Special** | Fixed places | Wonders, cathedrals, famous mines. Some exist at the start, others must be built |
| **Great** | From Great Projects | For example the Great Wall |
| **Trade Post** | Built by republican Patricians, also outside their own land | Needs Silk & Silver |
| **Entrepôt** | Trading hubs | Has Needs met only by Profit Route imports, then resells the goods locally |

A holding has at most 7 districts, and a district at most 8 buildings including its main one.

## How building works

- Each district has a **main building**. Upgrading that main building opens slots for the others.
- Replacing a district destroys the incompatible buildings in it. Replacing a **Resource District** gives no refund.
- If a holding shrinks and loses a slot, one district becomes inactive until the slot returns. Drag districts into order to choose which one stays active and which gets goods first.
- **Settlement Size changes build time.** Small settlements build at up to +100% time; that penalty shrinks to nothing at level 10.
- **Needs**: many buildings want Trade Goods and give an extra bonus while supplied. Unmet Needs only cost you the bonus. Food for the holding's main building is the exception.

## Choosing districts

**Inferred:** from the rules above, not from community testing.

- **City builder**: Housing first to raise the Settlement Size Baseline, then Market and Guild districts. Budget for food and for lost Control and Popular Opinion.
- **Small and safe**: Villages and other rural districts. Fewer slots, but no Control or plague penalties.
- **Troop holding**: a castle with a Military District. Stationed Men-at-Arms also raise Control Baseline.
- **Low Control**: a Walls District before further growth.

## Where to look things up

| Question | Page |
|---|---|
| Every district, who can build it, what fits inside | [Districts](../11-reference/districts.md) |
| Castles, cities, temples, tribal holds and their buildings | [Holding buildings](../11-reference/buildings-holdings.md) |
| Market, guild, port, housing and other economic buildings | [Economic buildings](../11-reference/buildings-economic.md) |
| Military, walls and administrative buildings | [Military and civic buildings](../11-reference/buildings-military-civic.md) |
| Mines, farms, forestry and goods workshops | [Resource buildings](../11-reference/buildings-resource.md) |
| Duchy buildings | [Duchy buildings](../11-reference/buildings-duchy.md) |
| Wonders, cathedrals, universities, named mines | [Special buildings](../11-reference/buildings-special.md) |
| Trade posts and entrepôts | [Trade posts](../11-reference/buildings-great-trade-post.md) |
| Estates, camps, company and consortery buildings | [Domicile buildings](../11-reference/domicile-buildings.md) |
| Markets, goods, routes, food | [Trade and economy](trade-and-economy.md) |

## Oath buildings

Martial Grants, Official Almshouses and Religious Monuments (4 levels each) sit in the holding district. They can only be built by a ruler who swore the matching oath: Support My Knights, Provide for the Poor, or Provide for the Faithful.
Levels, requirements and effects are in [Holding buildings](../11-reference/buildings-holdings.md).
