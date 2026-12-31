---
title: Rites, divergence and Spiritual Fulfillment
category: religion-and-culture
tags: [rite, rites, divergence, heresy, fervor, mainline rite, head of rite, personal tenet, tenet status, tenet popularity, spiritual fulfillment, virtues, sins, create faith, reform faith, monastic order, military order, excommunication, antipope]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III 1.21.2 game files and in-game encyclopedia via ck3-mod-base
  - Official 1.20.0 to 1.21.2 patch notes
---

The 1.20 "Crozier" free patch rebuilt religion. The old chain Religion → Faith is now **Religion → Faith → Rite**, tenets work on two levels, and characters have
a personal religious score.

## Religion, Faith, Rite

- A **Rite** is a branch of a Faith with its own tenets, doctrines and Head of Rite. Characters and counties follow a Rite. Former faiths and schools such as Mozarabic, Hanafi or Theravada are now Rites.
- The Faith's own beliefs are those of its **Mainline Rite**. With a Head of Faith, that is whichever Rite they follow, so a new Pope of another Rite changes it.
  Without one, a Rite takes over by having more counties and at least as many Holy Sites.
- Only the **Head of Rite** can edit a Rite. That is the Head of Faith if they follow it, otherwise the holder of the Clerical Region where it is strongest, otherwise the ruler with most of its counties.
- Administrative realms now have a **State Rite**.

Full list: [All religions, faiths and rites](faiths-and-rites.md).

## Divergence

Divergence (0-100) measures how far a Rite is from the Mainline. Each doctrine adds its own amount, and each core tenet adds or subtracts by how the Faith regards it:

| Tenet status in the Faith | Divergence |
|---|---|
| Core | -5 |
| Permitted | +5 |
| Known or Unknown | +15 |
| Prohibited | +30 |

| Divergence | Result |
|---|---|
| Above 65 | The Rite counts as heretical |
| 100 | It breaks away as a new Faith. Creating a Rite at 100 or more creates a Faith directly |

So to **create a new Faith**, design a Rite with 100 Divergence. To stay inside your Faith, prefer Permitted tenets.

## Creating and changing a Rite

- You can only use tenets and doctrines you **know**. You know everything in your own Faith. Learn more through the Study Rite scheme, travel, activities, spouses and friends.
- Cost is Piety per tenet and doctrine. Low Fervor makes it cheaper: 1% off per point below 100, at most 50%.
- Founding a Rite converts your same-faith domain and court; rulers who accept convert theirs too.
- Editing the *Mainline* Rite needs proposed tenets to be at least Very Popular (since 1.20.1).
- Founding a new Faith gives three free Holy Site actions. See [Holy sites](holy-sites.md).

Costs by tenet and doctrine: [Tenets](tenets.md), [Doctrines](doctrines.md).

## Fervor and heresy

Fervor starts at 50 and grows a base 0.5 a year. Converting counties, winning holy wars and reining in Rites raise it; new and divergent Rites drain it. Above 50 the Mainline Rite converts others more easily; below 50 the others do.

At **40 or below** a **Heresy** can break out, in three strengths: an existing Rite drifts further, a strongly divergent Rite appears, or (Christian) a historical heresy such as Catharism.
The two stronger ones need a Mainline Rite with at least 100 counties. Every outbreak ends with a rise in Fervor.

## Core Tenets and Personal Tenets

- **Core Tenets**: 3 per Rite, affecting everyone in it.
- **Personal Tenets**: held by one character, with separate effects. Base limit 1, more from Level of Devotion and the Radiant perk. One change every 3 years (1,095 days).
- Holding a Core or Permitted tenet raises Spiritual Fulfillment. Holding a **Prohibited** one creates a Secret that can be exposed.
- **Tenet Popularity** tracks how common a tenet is. Evangelize raises it, Persecute Tenet lowers it. At 2,000 the Head of Faith will most likely permit the tenet.

## Spiritual Fulfillment

A score from -100 to 100 for each character. Virtuous and sinful traits set the base; acting on virtues or sins moves it. Weights: Personal and Core Tenets count double,
Permitted tenets half. A Rite shows at most 7 virtues and 7 sins.

High Fulfillment reduces Stress and unlocks devotional options. Very low Fulfillment adds Stress, but for Christians it also unlocks wicked options, so a deliberate villain can use it. Levels are in the table below.

## Monastic and Military Orders

Holy Orders were split in two:

- **Monastic Orders** champion one tenet, live from leased temples and gifts, and return Piety and Spiritual Fulfillment to their patron. Found one with Found Monastic Order; support one with Bestow a Monastery.
- **Military Orders** fight for same-faith rulers against Hostile or Evil faiths for Piety. Their Patron pays nothing.

## Excommunication and antipopes

- An excommunicated ruler is a criminal to their faith and gains half Piety. Independent ones can face an Excommunication War that forces them to abdicate; winning it lifts the sentence. Other ways out are repentance,
  petitioning the Head of Faith, converting, or joining a Great Holy War.
- **Declare an Antipope** installs a rival Head of Faith from your Rite; **Proclaim Yourself Antipope** makes it you (Muslims: Challenge the Caliph). Winning the Challenge Head of Faith war makes your Rite the Mainline.

<!-- BEGIN GENERATED fulfillment -->
_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

## Spiritual Fulfillment levels

### Christian scale (Christianity)

| Level | From | Modifiers | Unlocks / effects |
|---|---|---|---|
| Doomed | ≤ -95 | +50% Stress Gain, -10% Monthly Piety, -20% Enemy hostile scheme success chance add | May use Dread to establish Puppets and have them Behave wickedly; Can take the Mortify Flesh Decision; Less likely to succeed when demanding conversion or swaying a ruler to your Rite, and swaying costs more Piety; Can use the Fabricate Hook Scheme against your Court Chaplain; Can use the Fabricate Hook Scheme against your Head of Rite if you are a Theocratic ruler; No Stress gain from Hostile Schemes (Except Murder); Can use Donate to Monastic Order Interaction's Plead desperately for special intercession option for the Monastic Intercession Modifier; No Stress gain from Murder Schemes; Can take the Attempt Suicide Decision; Landed Theocratic and Ecclesiastical Vassals of your Faith above Baron rank are more willing to join Factions against you |
| Forsaken | ≤ -65 | +25% Stress Gain, -5% Monthly Piety | May use Dread to establish Puppets and have them Behave wickedly; Can take the Mortify Flesh Decision; Less likely to succeed when demanding conversion or swaying a ruler to your Rite, and swaying costs more Piety; Can use the Fabricate Hook Scheme against your Court Chaplain; No Spiritual Fulfillment loss or Stress gain from Hostile Schemes (Except Murder); Can use Donate to Monastic Order Interaction's Plead desperately for special intercession option for the Monastic Intercession Modifier |
| Troubled | ≤ -30 | +10% Stress Gain | May use Dread to establish Puppets and have them Behave wickedly; Can take the Mortify Flesh Decision; Less likely to succeed when demanding conversion or swaying a ruler to your Rite, and swaying costs more Piety |
| Penitent | neutral |  |  |
| Absolved | ≥ 30 | +10% Stress Loss | Can use the Befriend Scheme against your Court Chaplain; May use familial and Special Relations to establish Puppets and have them Behave kindly and nobly; Pilgrimage costs 25% less |
| Settled | ≥ 65 | +25% Stress Loss | Can use the Befriend Scheme against your Court Chaplain; Can use the Befriend Scheme against your Head of Rite; May use familial and Special Relations to establish Puppets and have them Behave kindly and nobly; Levy the Tithes and Send Legatine Mission cost less; Pilgrimage costs 25% less; Can take the Stage an Act of Devotion Decision; May use pious Traits to establish same-Rite Puppets and have them Behave zealously; More likely to succeed when demanding conversion or swaying a ruler to your Rite, and swaying costs less Piety |
| In Grace | ≥ 95 | +50% Stress Loss, +20% Enemy hostile scheme success chance add | Can use the Befriend Scheme against your Court Chaplain; Can use the Befriend Scheme against your Head of Rite; Can use the Befriend Scheme against your Head of Faith; May use familial and Special Relations to establish Puppets and have them Behave kindly and nobly; Levy the Tithes and Send Legatine Mission cost even less; Pilgrimage costs 50% less; Can take the Stage an Act of Devotion Decision; May use pious Traits to establish same-Rite Puppets and have them Behave zealously; More likely to succeed when demanding conversion or swaying a ruler to your Rite, and swaying costs less Piety; Can take the Provide Spiritual Guidance Decision; Cannot take the Attempt Suicide Decision |

### Default scale (all other religions)

| Level | From | Modifiers | Unlocks / effects |
|---|---|---|---|
| Adrift | ≤ -65 | -50% Faith Conversion Cost, -20% Rite Creation and Reformation Cost, +25% Stress Gain, -10 Same Faith Opinion | Dropping a Personal Tenet does not cause Stress; Less likely to succeed when demanding conversion or swaying a ruler to your Rite, and swaying costs more Piety |
| Searching | ≤ -30 | -25% Faith Conversion Cost, +10% Stress Gain, -5 Same Faith Opinion | Dropping a Personal Tenet does not cause Stress |
| Observant | neutral |  |  |
| Devout | ≥ 30 | +25% Faith Conversion Cost, +10% Stress Loss, +5 Same Faith Opinion | Pilgrimage costs 25% less |
| At Peace | ≥ 65 | +50% Faith Conversion Cost, +25% Stress Loss, +10 Same Faith Opinion | Pilgrimage costs 50% less; More likely to succeed when demanding conversion or swaying a ruler to your Rite, and swaying costs less Piety |
<!-- END GENERATED fulfillment -->
