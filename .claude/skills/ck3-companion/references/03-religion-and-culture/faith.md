---
title: Faith
category: religion-and-culture
tags: [faith, rite, religion, fervor, heresy, hostility, conversion, reformation, unreformed, head of faith, virtues, sins, new faith]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III 1.21.2 game files via ck3-mod-base
  - https://ck3.paradoxwikis.com/Faith
---

Belief has three levels since 1.20: **religion → faith → rite**. Characters and counties follow a **Rite**. New faiths, reform, heresy, personal tenets and Spiritual Fulfillment all work through Rites now:
read [Rites and Spiritual Fulfillment](rites-and-spiritual-fulfillment.md) for those. This page covers hostility, conversion, unreformed faiths and the Head of Faith.
Every faith and rite with its tenets: [All religions, faiths and rites](faiths-and-rites.md).

## Fervor in short

- 0-100, starts at 50, grows a base **+0.5 a year** (it was 3.5 before 1.20).
- Rises from converting counties and winning or resisting holy wars. Falls when divergent and heretical Rites appear.
- At **40 or below** a heresy can break out. Low Fervor also makes creating a Rite cheaper, up to 50% off.

## Faith hostility

| View | Character opinion | Popular Opinion Baseline at 100 Fervor | Advantage per point of hostility advantage |
|---|---|---|---|
| Righteous | 0 | 0 | 0 |
| Astray | -10 | -10 | 0 |
| Hostile | -20 | -20 | 0.5 |
| Evil | -30 | -30 | 1 |

The Popular Opinion effect scales with the county faith's Fervor. Hostility depends on how closely two faiths are related and on their doctrines (Pluralist lowers it, Fundamentalist raises it, syncretism tenets soften it).
Rites with a Divergence below 1 count as one step less hostile. Hostile and Evil faiths can be targets of holy wars.

## Unreformed and organized faiths

Most pagan faiths start **unreformed**. Every other faith is organized.

| Unreformed faith | Value |
|---|---|
| Raiding and the Conquest casus belli | Allowed |
| Monthly Prestige | +20% |
| Opinion of clan, feudal and republic vassals | -20 |
| Combat | Advantage in counties of its own faith |

**Reforming** makes the faith organized. Requirements: `common/religion/` and `common/scripted_rules/`.
The **Mass Conversion** Great Project converts many counties of unreformed faiths at once.

## Virtues and sins

They come from the religion plus the Rite's tenets. A Rite keeps at most 7 virtues and 7 sins, highest weight first. A virtue gives opinion and monthly Piety, a sin costs them, and both set the base of your
Spiritual Fulfillment. Weights per religion are in [All religions, faiths and rites](faiths-and-rites.md).

## Head of faith

The head of faith leads the faith. The doctrine decides whether there is one, and whether it is **spiritual** (a Pope) or **temporal** (a Caliph). A head of faith gains +1 Piety a month and their Rite is the Mainline Rite.

## Converting yourself

Open the Faith window and pick another faith or rite. The Piety cost starts from the difference in tenets and doctrines and is then **multiplied** by each factor that applies. It is never below 250.

| Situation | Cost factor |
|---|---|
| Each point of Learning | -1% |
| New faith in the same religion / another religion | -50% / -35% |
| Both rites Pluralist / only yours | -25% / -15% |
| Different religion, same family / different family | +100% / +200% |
| From unreformed to organized | -90% |
| From organized to unreformed | +500% |
| To unreformed as clan / feudal / republic | +25% / +50% / +75% |
| Spouse or concubine follows the new rite | -50% (-90% if going from unreformed to organized) |
| You are defending in a Holy War | -50% (-90% if going from unreformed to organized) |
| The new religion has no followers left | +500% |

Fervor of the two faiths also shifts the cost.

## Founding a new faith

There is no separate "create faith" step. Design a Rite with **100 Divergence** and it becomes a new Faith, see [Rites and Spiritual Fulfillment](rites-and-spiritual-fulfillment.md).

