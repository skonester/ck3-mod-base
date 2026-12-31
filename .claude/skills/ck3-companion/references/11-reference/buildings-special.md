---
title: Special buildings
category: reference
tags: [buildings, special, wonders, mines, holy buildings, monuments, legendary]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III game files (common/, localization/) via ck3-mod-base
---

How to read an entry: `a/b/c` lists the value at building level 1/2/3 (`–` = none at that level), a single number
applies at every level, and `L3: ...` is what level 3 requires. `[...]` before a modifier is its condition: a terrain, a
government, or the traditions, tenets and doctrines that switch it on. "Needs" are optional trade-good demands filled from
the local market; the bonus after `→` applies while the need is met. A condition in code font is a script
parameter with no named source.

Unique and semi-unique special districts. One special slot per holding, where history or a decision/great project provides it. "Starts in" lists baronies where province history places the building or its slot at any start date.

_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

## Legendary buildings (Legends of the Dead)

### Legendary Shrine (1 level)

- Cost: 1000 Gold, 1000 Piety
- Build days: 2190
- Barony/county: +0.1 Religious Taxes per Level of Devotion /month, +2% Stationed Men-at-Arms Damage per Level of Devotion; +5% Religious Taxes, +5 Control Baseline, +6 Popular Opinion Baseline
- Holder: +0.15 Piety /month

### Legendary Palace (1 level)

- Cost: 1500 Gold
- Build days: 2190
- Barony/county: +20% Religious Taxes
- Market: +1% Textiles Sell Price
- Needs → bonus: 5 Textiles → +4% Prosperity growth factor

### Legendary Statue (1 level)

- Cost: 1000 Gold, 1000 Prestige
- Build days: 2190
- Barony/county: +20 Stationed Men-at-Arms Damage, +10% Stationed Men-at-Arms Damage; +15 Popular Opinion Baseline, +5 Control Baseline

### Legendary Watchtower (1 level)

- Cost: 1000 Gold, 1000 Prestige
- Build days: 2190
- Requires: dynasty perk Down in History
- Barony/county: +10 Stationed Men-at-Arms Toughness, +20% Stationed Men-at-Arms Toughness, +10 Stationed Men-at-Arms Damage, +20% Stationed Men-at-Arms Damage, +4 Fort level, +200% Garrison Size, -25 Travel Danger; +10% Religious Taxes, +2000 Supply Limit, +35% Hostile Raid Time
- Market: +1% Iron Sell Price
- Needs → bonus: 5 Iron → +2% Prosperity growth factor

### Legendary Hunting Lodge (1 level)

- Cost: 1000 Gold, 1000 Prestige
- Build days: 2190
- Barony/county: +20% Religious Taxes
- Holder: +10% Hunter Trait Experience Gain

## Other special districts

### Drassanes (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Castle Baileys
- Barony/county: +15% Maritime Taxes
- Holder: +25% Naval Speed, -25% Embarkation Cost, +10% Levy Reinforcement Rate
- Market: +1% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +3% Prosperity growth factor

### Great Kyz Kala (1 level)

- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +6 Defender Advantage, +4 Fort level, +20 Settlement Size Baseline; +50% Hostile Raid Time, -20 Travel Danger
- Holder: +5% Monthly Renown, +5% Monthly Prestige
- Market: +1% Silk Sell Price
- Needs → bonus: 5 Silk → +10 Settlement Size Baseline

### Cluny Monastery (2 levels)

- Available if: not tribal holding
- Cost: 1000/1000 Gold
- Build days: 2190
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Monasticism
- Active only while: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: +20/– Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline; +10/15% Religious Taxes, +5 Control Baseline
- Holder: +1/– Learning, +10/20% Monthly Piety, -5/-10% Rite Creation and Reformation Cost, +1 Learning per Level of Devotion (from L2); [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +2/3% Prosperity growth factor

### Walls of York (1 level)

- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +4 Defender Advantage, +4 Fort level, +20% Garrison Size; +50% Hostile Raid Time, +15% Supply Limit, -20 Travel Danger
- Holder: +15% Legend Spread Chance
- Market: +1% Stone Sell Price
- Needs → bonus: 5 Stone → +2 Control Baseline

### Great Mosque of Damascus (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: (islam or syncretic with islam trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: +40 Settlement Size Baseline; +20% Religious Taxes, +5 Control Baseline
- Holder: -10% Construction time, +0.5 Piety /month
- Market: +1% Glass Sell Price, +1% Fruit Sell Price
- Needs → bonus: 5 Glass → +4% Prosperity growth factor; 5 Fruit → +10 Settlement Size Baseline

### Jokhang Temple (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +10% Religious Taxes, +6 Popular Opinion Baseline, +5 Control Baseline
- Holder: +0.02 Piety per Dread /month, +0.1 Piety per Powerful Vassal on the Council /month, +10% Monthly Lifestyle Experience
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor

### Wartburg (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Castle Baileys
- Barony/county: +3 Fort level, +5% Stationed Men-at-Arms Damage, +5% Stationed Men-at-Arms Toughness, +20 Settlement Size Baseline, +10 Control Baseline; -20 Travel Danger, +50% Hostile Raid Time
- Holder: +1 Diplomacy, +50% Level of Fame Impact
- Market: +1% Stone Sell Price
- Needs → bonus: 5 Stone → +2 Control Baseline

### St George of Lalibela (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Manorialism
- Active only while: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: +4 Defender Advantage, -10% Construction time; +15% Religious Taxes
- Holder: +50% Level of Devotion Impact, +10% Legitimacy Gain
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Holy Wisdom of God (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: -20 Travel Danger, +10 Books & Paper Production; +10% Religious Taxes, +5 Control Baseline
- Holder: +0.1 Piety per Knight /month, +1 Martial per Level of Devotion
- Market: -1% Books & Paper Buy Price, +1% Jewelry Sell Price
- Needs → bonus: 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month

### Kano Earthworks (1 level)

- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Earthworks
- Barony/county: +4 Defender Advantage, +2 Fort level, +20% Garrison Size; +100% Hostile Raid Time, +20% Civic Taxes
- Holder: +1 Stewardship
- Market: +1% Stone Sell Price, +1% Dyes Sell Price
- Needs → bonus: 5 Stone → +0.1 Civic Taxes /month; 5 Dyes → +4% Prosperity growth factor

### Somapura University (1 level)

- Available if: building university requirement; not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline; +10% Civic Taxes
- Holder: +1 Learning per Level of Devotion, +10% Monthly Lifestyle Experience, +10% Stress Loss; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor

### Duomo of Florence (4 levels)

- Available if: not tribal holding
- Cost: 1000/1000/1000/1000 Gold
- Build days: 2190
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Monasticism. L3: holding main building level 3+; holder culture: innovation Guilds. L4: holding main building level 4+; holder culture: innovation Cranes
- Active only while: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: [Civic Religion tradition] +0.5 Civic Taxes /month; +10 Books & Paper Production, +20 Settlement Size Baseline, –/-10/-20/-30% Construction time; +5/10/15/20% Artisan Taxes
- Holder: +5/5/10/20% Monthly Piety, +1 Stewardship (from L2), +1 Diplomacy (from L3), +–/–/5/10% Republican Vassal Tax Contribution, +1 Learning (from L4), +20% Monthly Prestige (from L4)
- Market: -1% Books & Paper Buy Price, +1% Jewelry Sell Price, +1% Incense Sell Price
- Needs → bonus: 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month; 5 Incense → +1/2/3/4% Prosperity growth factor

### Konarak Sun Temple (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Guilds
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +15% Religious Taxes
- Holder: +5% Monthly Piety per Powerful Vassal on the Council, +10% Legitimacy Gain, +5 Control Baseline
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor

### University of al-Qarawiyyin (1 level)

- Available if: building university requirement; not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline; +10% Civic Taxes
- Holder: +1 Diplomacy per Level of Devotion, +10% Monthly Lifestyle Experience, +10% Cultural head fascination mult; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor

### Kairouan Basins (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +50% Hostile Raid Time, +4 Defender Advantage, +40 Settlement Size Baseline; +10 Popular Opinion Baseline, +15% Agricultural Taxes
- Holder: +5% Monthly Renown, +0.1 Negate health penalty add
- Market: -1% Cereals Buy Price, +1% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +10 Settlement Size Baseline

### Ghana Palace (1 level)

- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +50% Hostile Raid Time; +10% Commerce Taxes, +5 Control Baseline
- Holder: +5% Monthly Renown, +5% Vassal Taxes, +5 Court grandeur baseline add
- Market: +1% Textiles Sell Price
- Needs → bonus: 5 Textiles → +2% Prosperity growth factor

### Visegrad Citadel (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Castle Baileys
- Barony/county: +4 Fort level, +20% Garrison Size, +5% Stationed Men-at-Arms Damage; -20 Travel Danger, +5 Control Baseline
- Holder: +5% Monthly Renown, +5% Monthly Prestige, +10% Monthly Focused Diplomacy Lifestyle Experience

### Collegiate Church of St Mary and St Alexius (3 levels)

- Available if: not tribal holding
- Cost: 400/800/1400 Gold
- Build days: 2190
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Monasticism. L3: holding main building level 3+; holder culture: innovation Cranes
- Active only while: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: [Civic Religion tradition] +0.25/0.5/0.5 Civic Taxes /month; +2/4/8 Fort level, +5/10/20% Stationed Men-at-Arms Toughness, +10 Books & Paper Production; +5/10/15% Religious Taxes, +4/8/8 Popular Opinion Baseline
- Holder: +5/10/20% Monthly Piety from Buildings, +2/4/6 Clergy Opinion, +–/2/5% Monthly Renown
- Market: -1% Books & Paper Buy Price, +1% Jewelry Sell Price, +1% Incense Sell Price
- Needs → bonus: 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month; 5 Incense → +2/2/3% Prosperity growth factor

### Vatapi Caves (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +10% Religious Taxes, +4 Popular Opinion Baseline
- Holder: +2 Piety /month, +20% Stress Loss, +10% Monthly Lifestyle Experience, +5 Eastern Opinion

### Golden Fort (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Hoardings
- Barony/county: +4 Fort level, +4 Defender Advantage, +20% Garrison Size; -20 Travel Danger, +5 Control Baseline
- Holder: +5 Parochial Vassal Opinion, +6 Desert Advantage
- Market: +1% Dyes Sell Price
- Needs → bonus: 5 Dyes → +4% Prosperity growth factor

## Special (historical and holy) districts

### Grand Basilica (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: is holy site of = the holder's faith; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: [Civic Religion tradition] +0.5 Civic Taxes /month; +1 Religious Taxes /month, +10 Books & Paper Production
- Holder: +0.25 Piety /month, +5% Monthly Renown, -15% Military Order Hire Cost, +5 Clergy Opinion, +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price, +1% Jewelry Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month

### Grand Mosque (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: is holy site of = the holder's faith; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: +1 Religious Taxes /month
- Holder: +0.25 Piety /month, +5% Monthly Renown, +15% Domain Taxes (Different Faith), +15% Levy Reinforcement Rate (Same Faith), +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Great Fire Temple (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: is holy site of = the holder's faith; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: +1 Religious Taxes /month
- Holder: +0.25 Piety /month, +5% Monthly Renown, +15% Domain Taxes (Different Faith), +15% Levy Reinforcement Rate (Same Faith), +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Grand Temple (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: is holy site of = the holder's faith; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: +350 levies; +1 Religious Taxes /month; +10% Levy Size
- Holder: +0.25 Piety /month, +5% Monthly Renown, +15% Knight Effectiveness, +10% Levy Reinforcement Rate, +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Grand Temple (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: is holy site of = the holder's faith; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: +1 Religious Taxes /month
- Holder: +0.25 Piety /month, +5% Monthly Renown, +5 Different Faith Opinion, -15% Different faith popular opinion mult, +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Grand Temple (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: is holy site of = the holder's faith; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: +1 Religious Taxes /month
- Holder: +0.25 Piety /month, +5% Monthly Renown, +5 Different Faith Opinion, -15% Different faith popular opinion mult, +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Grand Shrine (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: is holy site of = the holder's faith; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: +1 Religious Taxes /month
- Holder: +0.25 Piety /month, +5% Monthly Renown, +5 Different Faith Opinion, -15% Different faith popular opinion mult, +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Grand Temple (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: is holy site of = the holder's faith; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: +1 Religious Taxes /month
- Holder: +0.25 Piety /month, +5% Monthly Renown, +5 Different Faith Opinion, -15% Different faith popular opinion mult, +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Grand Temple (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: is holy site of = the holder's faith; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: +1 Religious Taxes /month
- Holder: +0.25 Piety /month, +5% Monthly Renown, +5 Different Faith Opinion, -15% Different faith popular opinion mult, +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Grand Temple (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: is holy site of = the holder's faith; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: +1 Religious Taxes /month
- Holder: +0.25 Piety /month, +5% Monthly Renown, -2.5% Men-at-Arms Maintenance, -10% Short Reign Duration, +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Mahabodhi Temple (1 level)

- Starts in: Gaya (Gaya)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: is holy site of = the holder's faith
- Barony/county: +20% Religious Taxes
- Holder: +1 Piety /month, +5% Monthly Renown, +1 Learning per Level of Devotion, +5 Different Faith Opinion, +10 Religious Vassal Opinion, -20% Different faith popular opinion mult
- Market: +1% Incense Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Imam Ali Mosque (1 level)

- Starts in: An-Najaf (Kufa)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: is holy site of = the holder's faith; islam or syncretic with islam trigger: character = the holder
- Barony/county: +20% Religious Taxes
- Holder: +1 Piety /month, +5% Monthly Renown, -10% Men-at-Arms Maintenance, +0.1 Character capital county monthly control change add /month, +5 Same Faith Opinion
- Market: +1% Incense Sell Price, +1% Olive Oil Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Olive Oil → +10 Settlement Size Baseline

### Great Mosque of Mecca (1 level)

- Starts in: Mecca (Mecca)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: is holy site of = the holder's faith
- Barony/county: +40 Settlement Size Baseline; +20% Religious Taxes
- Holder: +1 Piety /month, +5% Monthly Renown, -10% Men-at-Arms Maintenance, +0.1 Character capital county monthly control change add /month, +5 Same Faith Opinion
- Market: +1% Incense Sell Price, +1% Textiles Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Textiles → +10 Settlement Size Baseline

### The Great Mosque of Cordoba (1 level)

- Starts in: Cordoba (Cordoba)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: (islam or syncretic with islam trigger: character = the holder OR christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: +40 Settlement Size Baseline; +15% Religious Taxes, +15% Levy Size
- Holder: +5 Different Culture Opinion, +0.5 Piety /month, +5% Monthly Renown
- Market: +1% Incense Sell Price, +1% Books Sell Price, +1% Leather Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Books → +0.1 Religious Taxes /month; 5 Leather → +10 Settlement Size Baseline

### Great Mosque of Djenne (1 level)

- Starts in: Jenne-Jeno (Jenne)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: (islam or syncretic with islam trigger: character = the holder OR is holy site of = the holder's faith); innovation Public Works
- Active only while: (islam or syncretic with islam trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: +15% Religious Taxes, +15% Levy Size
- Holder: -15% Construction gold cost, +1 Piety /month, +5% Monthly Renown
- Market: +1% Incense Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Great Mosque of Samarra (1 level)

- Starts in: Samarra (Samarra)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: (islam or syncretic with islam trigger: character = the holder OR is holy site of = the holder's faith)
- Active only while: (islam or syncretic with islam trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: +40 Settlement Size Baseline; +20% Religious Taxes
- Holder: -10% Construction gold cost, -10% Construction time, +0.3 Piety /month, +5% Monthly Renown
- Market: +1% Incense Sell Price, +1% Horses Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Horses → +2 Control Baseline

### Cologne Cathedral (1 level)

- Starts in: Cologne (Cologne)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith); innovation Public Works
- Active only while: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: [Civic Religion tradition] +0.5 Civic Taxes /month; +10 Books & Paper Production; +20% Religious Taxes
- Holder: +15% Monthly Piety, +5% Monthly Renown, +0.1 Piety per Knight /month, +20% Knight Effectiveness, +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price, +1% Jewelry Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month

### Canterbury Cathedral (3 levels)

- Starts in: Canterbury (Kent)
- Available if: not tribal holding
- Cost: 1000/1000/1000 Gold
- Build days: 2190
- Requires: L1: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith). L2: holding main building level 2+; (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith); innovation Monasticism. L3: holding main building level 3+; (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith); innovation Vaulting
- Active only while: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: [Civic Religion tradition] +0.5 Civic Taxes /month; +10 Books & Paper Production; +20/20/30% Religious Taxes, +4 Popular Opinion Baseline (from L3)
- Holder: +0.25/0.5/1 Piety /month, +5% Monthly Renown, +0.05/0.1/0.25 Character capital county monthly control change add /month, +0.1/0.2/0.3 Piety per Powerful Vassal on the Council /month
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price, +1% Jewelry Sell Price, +1% Wine Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +2/4/4% Prosperity growth factor; 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month; 5 Wine → +0.02/0.04/0.04 Prosperity growth /month

### The Prophetic Mosque (1 level)

- Starts in: Al-Madina (Medina)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: (islam or syncretic with islam trigger: character = the holder OR is holy site of = the holder's faith)
- Active only while: (islam or syncretic with islam trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: +40 Settlement Size Baseline; +20% Religious Taxes, +100% Supply Limit
- Holder: +0.5 Piety /month, +4 Popular Opinion Baseline, -15% Military Order Hire Cost, +20% Knight Effectiveness, +5% Monthly Renown
- Market: +1% Incense Sell Price, +1% Textiles Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Textiles → +10 Settlement Size Baseline

### Doge's Palace (1 level)

- Starts in: Venezia (Venezia)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: Government is not Republic or Administrative
- Barony/county: +100% Garrison Size, +3 Fort level, +100% Levy Size, +10 Defender Advantage, -20 Travel Danger, +40 Settlement Size Baseline; +20% Commerce Taxes, +20% Maritime Taxes, +50% Hostile Raid Time
- Market: +1% Spices Sell Price, +1% Silk Sell Price, +1% Glass Sell Price, +1% Stone Sell Price
- Needs → bonus: 5 Spices [without Asceticism tenet] → +1 Popular Opinion Baseline; 5 Silk [without Asceticism tenet] → +0.1 Commerce Taxes /month; 5 Glass → +3% Prosperity growth factor; 5 Stone → +10 Settlement Size Baseline

### Walls of Genoa (1 level)

- Starts in: Genoa (Genoa)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +25% Garrison Size, +2 Fort level, +2 Commerce Taxes /month, -20 Travel Danger, +40 Settlement Size Baseline; +5 Defender Advantage, +50% Hostile Raid Time
- Market: +1% Textiles Sell Price, +1% Stone Sell Price
- Needs → bonus: 5 Textiles → +3% Prosperity growth factor; 5 Stone → +2 Control Baseline

### Visby Ringmur (1 level)

- Starts in: Visby (Gotland)
- Available if: not tribal holding
- Cost: 500 Gold
- Build days: 2190
- Requires: holder culture: innovation Battlements
- Barony/county: +25% Garrison Size, +1 Fort level, +10 Settlement Size Baseline; +5 Defender Advantage, +15% Civic Taxes, +4 Popular Opinion Baseline, +50% Hostile Raid Time, -20 Travel Danger
- Market: +1% Stone Sell Price, +1% Furs Sell Price
- Needs → bonus: 5 Stone → +0.1 Commerce Taxes /month; 5 Furs → +3% Prosperity growth factor

### Walls of Benin (1 level)

- Starts in: Benin City (Benin)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +50% Garrison Size, +2 Fort level, -20 Travel Danger; +50% Levy Size, +5 Defender Advantage, +20% Civic Taxes, +50% Hostile Raid Time
- Market: +1% Stone Sell Price, +1% Copper Sell Price
- Needs → bonus: 5 Stone → +0.1 Civic Taxes /month; 5 Copper → +3% Prosperity growth factor

### The Colosseum (1 level)

- Starts in: Rome (Roma)
- Available if: not tribal holding
- Cost: 3000 Gold
- Build days: 2190
- Barony/county: -10% Construction time, +10 Stone Production
- Holder: -5% Army Gold Maintenance
- Market: -1% Stone Buy Price

### Iron Pillar of Delhi (1 level)

- Starts in: Indraprastha (Delhi)
- Available if: not tribal holding
- Cost: 3000 Gold
- Build days: 2190
- Holder: +5% Monthly Prestige, -5% Army Gold Maintenance, +10% Heavy Infantry Toughness, +10% Heavy Cavalry Toughness, +5% Monthly Renown
- Market: +1% Iron Sell Price
- Needs → bonus: 5 Iron → +3% Prosperity growth factor

### Iron Pillar of Dhar (1 level)

- Starts in: Dhara (Dhara)
- Available if: not tribal holding
- Cost: 2000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +15% Levy Size
- Holder: +5 Advantage, +5% Monthly Renown
- Market: +1% Iron Sell Price
- Needs → bonus: 5 Iron → +2% Prosperity growth factor

### The Pyramids (1 level)

- Starts in: Gizeh (Giza)
- Available if: not tribal holding
- Cost: 3000 Gold
- Build days: 2190
- Barony/county: +25 Stone Production
- Holder: +5% Monthly Renown, -20% Short Reign Duration
- Market: -1% Stone Buy Price, +1% Medicaments Sell Price
- Needs → bonus: 5 Medicaments → +2% Prosperity growth factor

### Stonehenge (1 level)

- Starts in: Salisbury (Wiltshire)
- Available if: not tribal holding
- Cost: 3000 Gold
- Build days: 2190
- Holder: +2 Learning, +15% Monthly Focused Learning Lifestyle Experience, -20% Faith Conversion Cost

### Offa's Dyke (1 level)

- Starts in: Chester (Cheshire), Shrewsbury (Shropshire), Westbury (Shropshire), Hereford (Herefordshire), Wigmore (Herefordshire), Clifford (Herefordshire)
- Available if: not tribal holding
- Cost: 3000 Gold
- Build days: 2190
- Barony/county: +5 Defender Advantage, +5% Stationed Men-at-Arms Toughness

### Hadrian's Wall (1 level)

- Starts in: Bamburgh (Northumberland), Hexham (Northumberland), Carlisle (Cumberland), Wigton (Cumberland)
- Available if: not tribal holding
- Cost: 3000 Gold
- Build days: 2190
- Barony/county: -10% Construction gold cost, +10 Stone Production
- Market: -1% Stone Buy Price

### Petra (1 level)

- Starts in: Baidha-Petra (Negev)
- Available if: not tribal holding
- Cost: 3000 Gold
- Build days: 2190
- Barony/county: +10% Civic Taxes, +25% Supply Limit
- Market: +1% Stone Sell Price
- Needs → bonus: 5 Stone → +4% Prosperity growth factor

### Buddhas of Bamian (1 level)

- Starts in: Bamian (Bamian)
- Available if: not tribal holding
- Cost: 3000 Gold
- Build days: 2190
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +10% Religious Taxes
- Holder: +10% Monthly Piety, +1 Diplomacy per Level of Devotion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Alhambra (2 levels)

- Starts in: Granada (Granada)
- Available if: not tribal holding
- Cost: 3000/2000 Gold
- Build days: 2190
- Requires: L2: holding main building level 2+; holder culture: innovation Hoardings
- Barony/county: +250/750 garrison; +2/6 Defender Advantage, +2/6 Fort level, +5/10% Stationed Men-at-Arms Damage, +5/10% Stationed Men-at-Arms Toughness, +10/15% Stationed Siege Weapon Siege Progress, -10/-20 Travel Danger, +40 Settlement Size Baseline; +5 Control Baseline (from L2)
- Holder: +10% Monthly Prestige (from L2)
- Market: +1% Stone Sell Price, +1% Ceramics Sell Price, +1% Silk Sell Price (from L2)
- Needs → bonus: 5 Stone → +2 Control Baseline; 5 Ceramics → +10 Settlement Size Baseline; 5 (from L2) Silk [without Asceticism tenet] → +4% Prosperity growth factor (from L2)

### Citadel of Aleppo (2 levels)

- Starts in: Halab (Aleppo)
- Available if: not tribal holding
- Cost: 3000/2000 Gold
- Build days: 2190
- Requires: L2: holding main building level 2+; holder culture: innovation Hoardings
- Barony/county: +250/750 garrison; +2/6 Defender Advantage, +2/6 Fort level, +5/10% Stationed Men-at-Arms Damage, +5/10% Stationed Men-at-Arms Toughness, +10/15% Stationed Siege Weapon Siege Progress, -10/-20 Travel Danger, +40 Settlement Size Baseline
- Holder: +0.1/0.3 Prestige /month, +2 Prowess per Level of Devotion (from L2)
- Market: +1% Stone Sell Price, +1% Cotton Sell Price, +1% Olive Oil Sell Price (from L2)
- Needs → bonus: 5 Stone → +2 Control Baseline; 5 Cotton → +5 Settlement Size Baseline; 5 (from L2) Olive Oil → +3% Prosperity growth factor (from L2)

### House of Wisdom (1 level)

- Starts in: Baghdad (Baghdad)
- Available if: not tribal holding
- Cost: 3000 Gold
- Build days: 2190
- Barony/county: +90 Settlement Size Baseline, +25 Books & Paper Production; [Roman Law tradition] +5 Popular Opinion Baseline; +20% Civic Taxes, +10 Control Baseline
- Holder: +1 Learning per Level of Fame, +15% Monthly Lifestyle Experience, +10 Different Culture Opinion, +10% Cultural head fascination mult, -10% Rite Creation and Reformation Cost, +5% Monthly Renown; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Medicaments Sell Price, +1% Dyes Sell Price, +1% Hemp Sell Price, -1% Books & Paper Buy Price
- Needs → bonus: 5 Medicaments → +10 Settlement Size Baseline; 5 Dyes → +2 Control Baseline; 5 Hemp → +3% Prosperity growth factor

### The Tower of London (1 level)

- Starts in: London (Middlesex)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Battlements
- Barony/county: +750 garrison; +6 Defender Advantage, +6 Fort level, +10% Stationed Men-at-Arms Damage, +10% Stationed Men-at-Arms Toughness, +15% Stationed Siege Weapon Siege Progress, -20 Travel Danger, +20 Settlement Size Baseline, +0.5 Civic Taxes /month
- Holder: +30% Dread Gain
- Market: +1% Stone Sell Price, +1% Wool Sell Price
- Needs → bonus: 5 Stone → +2 Control Baseline; 5 Wool → +3% Prosperity growth factor

### London Bridge (1 level)

- Starts in: Southwark (Middlesex)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Urbanization
- Barony/county: -30 Travel Danger; +10% Civic Taxes, +6 Popular Opinion Baseline
- Holder: +10% Cultural head fascination mult, +5 Parochial Vassal Opinion, +10% Legitimacy Gain
- Market: +1% Stone Sell Price
- Needs → bonus: 5 Stone → +3% Prosperity growth factor

### Notre-Dame (1 level)

- Starts in: Paris (Isle de France)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: christianity or syncretic with christianity trigger: character = the holder; innovation Vaulting
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: [Civic Religion tradition] +0.5 Civic Taxes /month; +10 Books & Paper Production, +40 Settlement Size Baseline; +4 Popular Opinion Baseline, +20% Religious Taxes
- Holder: +1 Piety /month, +1 Stewardship per Level of Devotion, +5% Monthly Renown
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price, +1% Jewelry Sell Price, +1% Wood Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month; 5 Wood → +10 Settlement Size Baseline

### Brihadeeswarar Temple (1 level)

- Starts in: Tanjavur (Cholamandalam)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Manorialism
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +20% Religious Taxes
- Holder: +0.25 Piety /month, +5% Monthly Renown, +5 Same Faith Opinion, +1 Stewardship per Level of Devotion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Shwedagon Pagoda (1 level)

- Starts in: Dagon (Dagon)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +20% Religious Taxes
- Holder: +0.5 Piety /month, +5 Clergy Opinion, -10% Tyranny Gain, +5% Monthly Renown
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Ananda Temple (1 level)

- Starts in: Pagan (Pagan)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +1 Religious Taxes /month, +40 Settlement Size Baseline
- Holder: +2 Learning, +5% Monthly Piety, +4 Popular Opinion Baseline, +0.1 Character capital county monthly control change add /month, +5% Monthly Renown
- Market: +1% Incense Sell Price, +1% Rice Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Rice → +10 Settlement Size Baseline

### The Friday Mosque (1 level)

- Starts in: Isfahan (Isfahan)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: islam or syncretic with islam trigger: character = the holder
- Active only while: (islam or syncretic with islam trigger: character = the holder OR zoroastrian or syncretic with eastern trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: +40 Settlement Size Baseline; +20% Religious Taxes
- Holder: +50% Level of Devotion Impact, +5% Monthly Renown
- Market: +1% Incense Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Ceramics → +10 Settlement Size Baseline

### Temple City (1 level)

- Starts in: Chanderi (Chanderi)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +20% Religious Taxes
- Holder: +10 Different Faith Opinion, -20% Faith Conversion Cost, +5% Monthly Piety per Powerful Vassal on the Council
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Palace of Aachen (1 level)

- Starts in: Aachen (Aachen)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +20 Settlement Size Baseline
- Holder: +5 Powerful Vassal Opinion, +5 Clergy Opinion, +0.1 Prestige per Powerful Vassal on the Council /month, -20% Tyranny Gain, +5% Monthly Renown
- Market: +1% Precious Metals Sell Price, +1% Wine Sell Price
- Needs → bonus: 5 Precious Metals → +3% Prosperity growth factor; 5 Wine → +10 Settlement Size Baseline

### Hagia Sophia (2 levels)

- Starts in: Constantinople (Byzantion)
- Available if: not tribal holding
- Cost: 1000 Gold/1000 Gold, 1000 Piety
- Build days: 2190
- Requires: L2: holding main building level 2+; islam or syncretic with islam trigger: character = the holder; innovation Vaulting
- Active only while: is holy site of = the holder's faith
- Barony/county: +10 Books & Paper Production, +50 Settlement Size Baseline
- Holder: +0.1 Piety per Knight /month, +2 Intrigue per Level of Fame, +2 Learning, +2 Number of Knights, +20% Knight Effectiveness, +5% Monthly Renown
- Market: +1% Incense Sell Price, +1% Precious Metals Sell Price, +1% Jewelry Sell Price, -1% Books & Paper Buy Price
- Needs → bonus: 10 Incense → +0.05 Piety /month; 5 Precious Metals → +0.1 Religious Taxes /month; 5 Jewelry [without Asceticism tenet] → +10 Settlement Size Baseline

### Temple in Jerusalem (2 levels)

- Starts in: Jerusalem (Jerusalem)
- Available if: not tribal holding
- Cost: 1000 Gold/1000 Gold, 1000 Piety
- Build days: 2190
- Requires: L2: holding main building level 2+; is holy site of = the holder's faith; judaism or syncretic with judaism trigger: character = the holder; innovation Public Works
- Active only while: is holy site of = the holder's faith; judaism or syncretic with judaism trigger: not character = the holder
- Barony/county: +40 Settlement Size Baseline; +30% Religious Taxes
- Holder: +3% Monthly Piety per Knight, +5% Monthly Renown, +0.1 Character capital county monthly control change add /month, +1 Martial per Level of Devotion, +20% Knight Effectiveness, +1 Learning per Level of Fame (from L2), +5 Same Faith Opinion (from L2)
- Market: +1% Incense Sell Price, +1% Olive Oil Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Olive Oil → +10 Settlement Size Baseline

### Hall of Heroes (5 levels)

- Cost: 0/225/300/375/450 Gold
- Build days: 0/500/500/500/500
- Requires: L2: holding main building level 2+. L3: holding main building level 3+. L4-5: holding main building level 4+
- Active only while: building hall of heroes requirement
- Barony/county: +105/185/265/350/490 levies, +75/110/150/225/260 garrison
- Holder: +0.1 Piety per Knight /month, +1/1/2/2/3 Prowess, +5/10/15/20/25% Knight Effectiveness

### University (1 level)

- Available if: not tribal holding; building university requirement
- Cost: 1000 Gold
- Build days: 2190
- Requires: highest held title tier >= duchy; prestige level >= 4; prosperity level >= 30
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline
- Holder: +1 Learning per Level of Fame, +10% Monthly Lifestyle Experience, +5% Cultural head fascination mult, +0.25 Renown /month; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price, +1% Leather Sell Price
- Needs → bonus: 5 Books → +2% Prosperity growth factor; 5 Leather → +0.02 Prosperity growth /month

### Al-Azhar University (1 level)

- Starts in: Cairo (Cairo)
- Available if: not tribal holding; building university requirement
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +40 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline
- Holder: +1 Learning per Level of Fame, +1 Diplomacy per Level of Fame, +10% Monthly Lifestyle Experience, +5% Cultural head fascination mult, +0.25 Renown /month; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price, +1% Olive Oil Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor; 5 Olive Oil → +10 Settlement Size Baseline

### The University of Sankoré (1 level)

- Starts in: Tirakka (Tirakka)
- Available if: not tribal holding; building university requirement
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline
- Holder: +1 Learning per Level of Fame, +1 Martial per Level of Fame, +10% Monthly Lifestyle Experience, +5% Cultural head fascination mult, +0.25 Renown /month; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor

### The University of Siena (1 level)

- Starts in: Siena (Siena)
- Available if: not tribal holding; building university requirement
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline
- Holder: +1 Learning per Level of Fame, +1 Intrigue per Level of Fame, +10% Monthly Lifestyle Experience, +5% Cultural head fascination mult, +0.25 Renown /month; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor

### Nalanda University (1 level)

- Starts in: Pataliputra (Magadha)
- Available if: not tribal holding; building university requirement
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline
- Holder: +1 Learning per Level of Fame, +1 Stewardship per Level of Fame, +10% Monthly Lifestyle Experience, +5% Cultural head fascination mult, +0.25 Renown /month; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price, +1% Medicaments Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor; 5 Medicaments → +10 Settlement Size Baseline

### Parliament (1 level)

- Cost: 1500 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: is county capital
- Barony/county: +1 Civic Taxes /month; +5 Control Baseline, +15 Popular Opinion Baseline
- Holder: +0.75 Prestige /month
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +5% Prosperity growth factor

### Glass Monument (1 level)

- Build days: 2190
- Barony/county: +1 Civic Taxes /month; +15 Popular Opinion Baseline
- Holder: +0.25 Health, +1 Prestige /month
- Market: +1% Glass Sell Price
- Needs → bonus: 5 Glass → +5% Prosperity growth factor

### Hotin Fortification (2 levels)

- Starts in: Hotin (Hotin)
- Cost: 400/800 Gold
- Build days: 1825
- Requires: L1: innovation Public Works. L2: holding main building level 2+; holder culture: innovation Hoardings
- Barony/county: +250/500 garrison; +4/6 Defender Advantage, +2/4 Fort level, +5/10% Stationed Men-at-Arms Damage, +5/10% Stationed Men-at-Arms Toughness, +10/15% Stationed Siege Weapon Siege Progress, -10/-20 Travel Danger; +5% Civic Taxes (from L2), +5 Control Baseline (from L2)
- Holder: +5% Monthly Renown, +1 Martial per Level of Fame (from L2)

### Golden Gate of Kyiv (1 level)

- Starts in: Kyiv (Kyiv)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Battlements
- Barony/county: +250 garrison; +2 Fort level, +2 Defender Advantage, -20 Travel Danger; +10% Civic Taxes
- Holder: +10% Monthly Prestige, +10% Monthly Piety
- Market: +1% Honey Sell Price
- Needs → bonus: 5 Honey → +3% Prosperity growth factor

### Heddal Stave Church (1 level)

- Starts in: Túnsberg (Vestfold)
- Cost: 1000 Gold
- Build days: 1825
- Requires: holder culture: innovation City Planning
- Barony/county: +10% Religious Taxes, +10% Levy Size, +6 Popular Opinion Baseline
- Holder: +10% Monthly Piety, +5% Monthly Renown, +20% Knight Effectiveness, +1 Number of Knights
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Temple of Uppsala (2 levels)

- Starts in: Sigtuna (Uppland)
- Cost: 1000/1000 Gold
- Build days: 2190
- Requires: L1: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith); innovation City Planning. L2: holding main building level 2+; (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith); innovation Monasticism
- Active only while: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: [Civic Religion tradition] +0.5 Civic Taxes /month (from L2); +10 Books & Paper Production (from L2); +10/15% Religious Taxes, +10/15% Levy Size
- Holder: +0.25 Piety /month, +5% Monthly Renown, -10% Men-at-Arms Maintenance, +15/20% Knight Effectiveness, +2% Monthly Prestige per Knight (from L2)
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price (from L2), +1% Jewelry Sell Price (from L2)
- Needs → bonus: 5 Incense → +4/5% Prosperity growth factor; 5 (from L2) Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month (from L2)

### Lund Cathedral (1 level)

- Starts in: Lund (Skåne)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith); innovation Public Works
- Active only while: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: [Civic Religion tradition] +0.5 Civic Taxes /month; +10 Books & Paper Production; +20% Religious Taxes
- Holder: +0.3 Piety /month, +5% Monthly Renown, +0.1 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price, +1% Precious Metals Sell Price, -1% Books & Paper Buy Price, +1% Jewelry Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Precious Metals → +0.05 Piety /month; 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month

### Danevirke (1 level)

- Starts in: Hedeby (Slesvig), Husumbro (Slesvig)
- Cost: 300 Gold
- Build days: 2190
- Barony/county: +5 Defender Advantage, +5% Stationed Men-at-Arms Toughness

### Roman Walls of Lugo (1 level)

- Starts in: Lugo (Astorga)
- Cost: 300 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +10% Garrison Size, +1 Fort level, -10 Travel Danger
- Holder: +1 Learning, +5% Monthly Renown
- Market: +1% Stone Sell Price
- Needs → bonus: 5 Stone → +0.2 Civic Taxes /month

### Rock of Gibraltar (1 level)

- Starts in: Algeciras (Algeciras)
- Cost: 300 Gold
- Build days: 2190
- Barony/county: +1 Fort level, +2 Defender Advantage
- Holder: +1 Stewardship, +20% Diplomatic Range
- Market: +1% Fish Sell Price
- Needs → bonus: 5 Fish → +2% Prosperity growth factor

### Aljafería (1 level)

- Starts in: Zaragoza (Zaragoza)
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Hoardings
- Barony/county: +500 garrison; +6 Defender Advantage, +4 Fort level, +10% Stationed Men-at-Arms Damage, +10% Stationed Men-at-Arms Toughness, +15% Stationed Siege Weapon Siege Progress, -20 Travel Danger; +5% Civic Taxes, +5 Control Baseline
- Holder: +5% Monthly Renown, +1 Diplomacy per Level of Fame
- Market: +1% Stone Sell Price
- Needs → bonus: 5 Stone → +2 Control Baseline

### Farum Brigantium (1 level)

- Starts in: A Corunnã (Coruna)
- Cost: 300 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +1 Commerce Taxes /month
- Holder: +25% Naval Speed, -25% Embarkation Cost
- Market: +1% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +0.1 Maritime Taxes /month

### City Walls of Toledo (1 level)

- Starts in: Toledo (Toledo)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +25% Garrison Size, +2 Fort level, -20 Travel Danger, +20 Settlement Size Baseline; +5 Defender Advantage, +10% Civic Taxes, +50% Hostile Raid Time
- Market: +1% Stone Sell Price, +1% Leather Sell Price
- Needs → bonus: 5 Stone → +2 Control Baseline; 5 Leather → +3% Prosperity growth factor

### Alcázar of Segovia (1 level)

- Starts in: Segovia (Cuellar)
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Hoardings
- Barony/county: +500 garrison; +6 Defender Advantage, +4 Fort level, +10% Stationed Men-at-Arms Damage, +10% Stationed Men-at-Arms Toughness, +15% Stationed Siege Weapon Siege Progress, -20 Travel Danger; +5% Civic Taxes, +5 Control Baseline
- Holder: +5% Monthly Renown, +1 Martial per Level of Fame
- Market: +1% Stone Sell Price
- Needs → bonus: 5 Stone → +2 Control Baseline

### Cathedral of Santiago de Compostela (1 level)

- Starts in: Santiago (Santiago)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: (islam or syncretic with islam trigger: character = the holder OR christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: [Civic Religion tradition] +0.5 Civic Taxes /month; +10 Books & Paper Production; +30% Religious Taxes
- Holder: +0.25 Piety /month, +5% Monthly Renown, -15% Military Order Hire Cost, +5 Clergy Opinion, -20 Learn Language Phase Length days faster per Scheme Phase
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price, +1% Jewelry Sell Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month

### Sanctuary of Imam Reza (1 level)

- Starts in: Tus (Tus)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: (islam or syncretic with islam trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: +15% Religious Taxes
- Holder: +0.2 Piety /month, +1 Learning per Level of Devotion, +10 Shi'ite Opinion, +5 Advantage against coreligionists, +5% Monthly Renown
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Dome of Soltaniyeh (1 level)

- Starts in: Zanjan (Zanjan)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Urbanization
- Holder: +3% Monthly Piety per Knight, +5% Monthly Renown, +5 Clan Ruler of Same Faith Opinion, +10% Cultural head fascination mult
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +2% Prosperity growth factor

### Ruins of the Palace of Ctesiphon (2 levels)

- Starts in: an-Nahrawan (Baghdad)
- Available if: not tribal holding
- Cost: 3000/2000 Gold
- Build days: 2190
- Requires: L2: holding main building level 2+; (zoroastrian or syncretic with eastern trigger: character = the holder OR faith = Manichaeism OR faith = Nestorianism OR faith = Hellenism) and highest held title tier >= kingdom; innovation Vaulting
- Barony/county: +10/– Stone Production, +1 Religious Taxes /month (from L2); -10/–% Construction time, -20% Construction prestige cost (from L2), -20% Construction gold cost (from L2)
- Holder: +5 Zoroastrian Opinion, +1/– Learning, +5% Monthly Renown (from L2), +0.2 Prestige per Powerful Vassal on the Council /month (from L2), +1 Diplomacy per Level of Devotion (from L2), -25% Title Creation Cost (from L2), +5 Persian Opinion (from L2)
- Market: -1/–% Stone Buy Price, +1% Silk Sell Price (from L2)
- Needs → bonus: 5 (from L2) Silk [without Asceticism tenet] → +0.05 Prestige /month (from L2)

### Falak-ol-Aflak (1 level)

- Starts in: Dez-e Sīāh (Saimara)
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Hoardings
- Barony/county: +500 garrison; +6 Defender Advantage, +4 Fort level, +10% Stationed Men-at-Arms Damage, +10% Stationed Men-at-Arms Toughness, +15% Stationed Siege Weapon Siege Progress; +5% Civic Taxes, +5 Control Baseline, +6 Popular Opinion Baseline
- Holder: -50% Attrition Taken in Desert Mountains

### Minaret of Jam (1 level)

- Starts in: Firuzkuh (Ghur)
- Cost: 1000 Gold
- Build days: 2190
- Requires: islam or syncretic with islam trigger: character = the holder; innovation Public Works
- Active only while: (islam or syncretic with islam trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: +5% Religious Taxes, +5 Control Baseline
- Holder: +5% Monthly Renown, +0.1 Piety per Knight /month, +1 Stewardship per Level of Fame, +5 Clan Ruler of Same Faith Opinion
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Great Wall of Gorgan (1 level)

- Starts in: Bakrabad (Gurgan), Abaskun (Gurgan)
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Hoardings
- Barony/county: -10% Construction gold cost, +1 Fort level, +25% Garrison Size, +25% Hostile Raid Time

### Lake Maharloo (1 level)

- Starts in: Shiraz-Farsi (Shiraz)
- Cost: 300 Gold
- Build days: 2190
- Barony/county: +10 Salt Production; +4 Popular Opinion Baseline, +0.1 Prosperity growth /month
- Holder: +1 Learning, +10% Stress Loss
- Market: -1% Salt Buy Price

### Rainbow Mountains (1 level)

- Starts in: Ahar (Tabriz)
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Hoardings
- Barony/county: +20% Prosperity growth factor, +10% Hinterland Taxes
- Holder: +1 Diplomacy

### Mount Damavand (1 level)

- Starts in: Firrim (Baduspan)
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Hoardings
- Barony/county: +10% Stationed Men-at-Arms Toughness; +50% Levy Size in Mountains, -30 Travel Danger, +30% Prosperity growth factor
- Holder: +10% Stress Loss, -10 Mountains Danger

### Tomb of Batsheba (1 level)

- Starts in: Istakhr (Istakhr)
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Hoardings
- Barony/county: +5 Control Baseline
- Holder: +10 Close Family Opinion, +0.1 Negate health penalty add, +5% Monthly Renown

### Ark of Bukhara (1 level)

- Starts in: Bukhara (Bukhara)
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Hoardings
- Barony/county: +500 garrison; +6 Defender Advantage, +4 Fort level, +5% Stationed Men-at-Arms Damage, +5% Stationed Men-at-Arms Toughness, +40 Settlement Size Baseline; +25% Hostile Raid Time
- Holder: +5% Monthly Renown, -25% Attrition Taken in Drylands
- Market: +1% Cotton Sell Price, +1% Furs Sell Price, +1% Cattle Sell Price
- Needs → bonus: 5 Cotton → +2% Prosperity growth factor; 5 Furs → +0.02 Prosperity growth /month; 5 Cattle → +10 Settlement Size Baseline

### Shah-i-Zinda (2 levels)

- Starts in: Samarkand (Samarkand)
- Cost: 400/800 Gold
- Build days: 2190
- Requires: L1: holder culture: innovation Public Works. L2: holding main building level 2+; innovation Vaulting
- Barony/county: +40 Settlement Size Baseline; +5 Control Baseline
- Holder: +0.1/– Piety /month, +1 Learning per Stress Level, +0.1 Piety per Powerful Vassal on the Council /month (from L2), +5 Clan Ruler of Same Faith Opinion (from L2)
- Market: +1% Stone Sell Price, +1% Incense Sell Price (from L2)
- Needs → bonus: 5 Stone → +10 Settlement Size Baseline; 5 (from L2) Incense → +3% Prosperity growth factor (from L2)

### Alamut Castle (2 levels)

- Starts in: Alamut (Qazwin)
- Cost: 400 Gold/600 Gold, 400 Piety
- Build days: 1825/2190
- Requires: L2: holding main building level 2+; employs court position = Master Assassin; innovation Battlements
- Barony/county: -30/-50 Travel Danger, +200/300% Hostile Raid Time, +10/20% Stationed Men-at-Arms Toughness, +6/8 Fort level; +2/4 Defender Advantage, +5 Control Baseline
- Holder: +0.2 Character capital county monthly control change add /month, +0.2/0.5 Piety /month, +1 Max Hostile Schemes (from L2), +1 Learning (from L2)

### Hashshashin Castle IV (1 level)

- Cost: 600 Gold, 400 Piety
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: -50 Travel Danger, +300% Hostile Raid Time, +20% Stationed Men-at-Arms Toughness, +8 Fort level; +4 Defender Advantage, +5 Control Baseline
- Holder: +1 Max Hostile Schemes, +0.5 Piety /month, +1 Learning, +0.2 Character capital county monthly control change add /month

### Tower of Silence (1 level)

- Cost: 175.5 Gold
- Build days: 2190
- Barony/county: +4 Popular Opinion Baseline
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +2% Prosperity growth factor

### Temple of the Theotokos (2 levels)

- Starts in: Athens (Attica)
- Cost: 1000 Gold, 1000 Gold
- Build days: 1825
- Requires: L1: christianity or syncretic with christianity trigger: character = the holder. L2: holding main building level 2+; holder faith religion = Hellenic pagan.religion
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: -10 Travel Danger, +1 Religious Taxes /month
- Holder: +0.3 Piety /month, +5% Monthly Renown, +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Hagios Demetrios (1 level)

- Starts in: Thessaloniki (Thessalonika)
- Cost: 1000 Gold
- Build days: 1825
- Requires: christianity or syncretic with christianity trigger: character = the holder
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: +0.5 Religious Taxes /month, +40 Settlement Size Baseline; +4 Popular Opinion Baseline
- Holder: +0.2 Piety /month, +0.05 Character capital county monthly control change add /month, +5 Same Faith Opinion
- Market: +1% Incense Sell Price, +1% Olive Oil Sell Price
- Needs → bonus: 5 Incense → +0.02 Prosperity growth /month; 5 Olive Oil → +10 Settlement Size Baseline

### Kassiopi Castle (1 level)

- Starts in: Corfu (Corfu)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Battlements
- Barony/county: +6 Defender Advantage, +4 Fort level, +20% Garrison Size; +50% Hostile Raid Time, -20 Travel Danger, +30% Levy Size
- Holder: +0.1 Influence /month, +5% Monthly Influence
- Market: +1% Olive Oil Sell Price
- Needs → bonus: 5 Olive Oil → +4% Prosperity growth factor

### Church of Saint Lazarus (1 level)

- Starts in: Nicosia (Nicosia)
- Cost: 750 Gold
- Build days: 1825
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: +0.4 Religious Taxes /month; +4 Popular Opinion Baseline
- Holder: +0.3 Piety /month, +0.05 Character capital county monthly control change add /month, +5 Same Faith Opinion, +5% Monthly Renown
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor

### Sumela Monastery (2 levels)

- Starts in: Trebizond (Trebizond)
- Cost: 1000/750 Gold
- Build days: 1825/2190
- Requires: L2: holding main building level 2+; christianity or syncretic with christianity trigger: character = the holder; innovation Monasticism
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: +4 Popular Opinion Baseline, +10/20% Religious Taxes
- Holder: +0.3/0.4 Piety /month, +0.05/0.1 Character capital county monthly control change add /month, +5 Same Faith Opinion, +5/10 Clergy Opinion, +5% Monthly Renown (from L2)
- Market: +1% Incense Sell Price, +1% Wine Sell Price
- Needs → bonus: 5 Incense → +2/4% Prosperity growth factor; 5 Wine → +0.02/0.04 Prosperity growth /month

### Patras Castle (1 level)

- Starts in: Patras (Achaia)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 1825
- Barony/county: +6 Defender Advantage, +4 Fort level, +20% Garrison Size, +5% Stationed Men-at-Arms Damage, +5% Stationed Men-at-Arms Toughness, +20 Settlement Size Baseline; +75% Hostile Raid Time, -20 Travel Danger, +20% Levy Size, +6 Popular Opinion Baseline
- Holder: +5% Monthly Renown, +0.1 Influence /month, +5% Monthly Influence
- Market: +1% Wine Sell Price
- Needs → bonus: 5 Wine → +2% Prosperity growth factor

### Maiden's Tower (1 level)

- Starts in: Chalcedon (Bithynia)
- Available if: not tribal holding
- Cost: 750 Gold
- Build days: 1825
- Barony/county: +8 Defender Advantage, +2 Fort level, +10% Stationed Men-at-Arms Damage, +10% Stationed Men-at-Arms Toughness; +100% Hostile Raid Time, -25 Travel Danger, +4 Popular Opinion Baseline, +20% Artisan Taxes
- Holder: +5% Monthly Renown, +0.1 Influence /month, +5% Monthly Influence

### Despots' Palace (1 level)

- Starts in: Mistra (Laconia)
- Available if: not tribal holding
- Cost: 1200 Gold
- Build days: 2190
- Requires: holder culture: innovation Primogeniture; cultural pillar Eastern Roman
- Barony/county: +5 Control Baseline, +10 Popular Opinion Baseline, +30% Artisan Taxes
- Holder: +10% Monthly Renown, +5 Powerful Vassal Opinion, +0.15 Prestige per Powerful Vassal on the Council /month, +5 Courtly Vassal Opinion, +5 Parochial Vassal Opinion, +10% Legitimacy Gain, +0.2 Influence /month, +30% Monthly Influence
- Market: +1% Silk Sell Price, +1% Textiles Sell Price
- Needs → bonus: 5 Silk [without Asceticism tenet] → +0.05 Prestige /month; 5 Textiles → +4% Prosperity growth factor

### Meteora (2 levels)

- Starts in: Stagoi (Thessaliotis)
- Cost: 500/1000 Gold
- Build days: 1825/2190
- Requires: L2: holding main building level 2+; holder culture: innovation Cranes
- Active only while: holder rite: doctrine Eastern Christian
- Barony/county: +6 Popular Opinion Baseline, +10/20% Religious Taxes
- Holder: +0.2/0.3 Piety /month, +0.05 Character capital county monthly control change add /month (from L2), +5 Clergy Opinion (from L2), +5 Parochial Vassal Opinion (from L2), +5 Zealot Vassal Opinion (from L2), +20% Zealot Vassal Tax Contribution (from L2), +20% Zealot Vassal Levy Contribution (from L2)
- Market: +1% Incense Sell Price, +1% Wine Sell Price
- Needs → bonus: 5 Incense → +2/3% Prosperity growth factor; 5 Wine → +0.02/0.03 Prosperity growth /month

### Mount Athos (3 levels)

- Starts in: Ierrisos (Chalkidike)
- Cost: 300/600/1000 Gold
- Build days: 1825/1825/2190
- Requires: L2: holding main building level 2+; innovation Monasticism. L3: holding main building level 3+; holder culture: innovation Cranes
- Active only while: holder rite: doctrine Eastern Christian
- Barony/county: +10 Books & Paper Production; +10/20/30% Religious Taxes, +–/4/6 Popular Opinion Baseline
- Holder: +5/10/10 Religious Vassal Opinion, +–/0.2/0.4 Piety /month, +–/5/10 Zealot Vassal Opinion, +–/5/10 Clergy Opinion, +10% Cultural head fascination mult (from L3), -10% Rite Creation and Reformation Cost (from L3)
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price, +1% Precious Metals Sell Price, +1% Olive Oil Sell Price
- Needs → bonus: 5 Incense → +2/3/4% Prosperity growth factor; 5 Precious Metals → +0.05 Piety /month; 5 Olive Oil → +0.02/0.03/0.04 Prosperity growth /month

### Sant'Apollinare Nuovo (1 level)

- Starts in: Ravenna (Ravenna)
- Cost: 1000 Gold
- Build days: 1825
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: [Civic Religion tradition] +0.25 Civic Taxes /month; +10 Books & Paper Production, +20 Settlement Size Baseline; +6 Popular Opinion Baseline, +30% Religious Taxes
- Holder: +0.2 Piety /month, +5 Religious Vassal Opinion, +0.1 Character capital county monthly control change add /month, +5 Zealot Vassal Opinion, +5 Clergy Opinion
- Market: +1% Precious Metals Sell Price, +1% Jewelry Sell Price, -1% Books & Paper Buy Price
- Needs → bonus: 5 Precious Metals → +5% Prosperity growth factor; 5 Jewelry [without Asceticism tenet] → +0.05 Piety /month

### Saint Catherine's Monastery (1 level)

- Starts in: Saint Catherine (Sinai)
- Cost: 1000 Gold
- Build days: 1825
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: +2 Fort level, +10 Books & Paper Production; +30% Religious Taxes
- Holder: +0.3 Piety /month, +5 Religious Vassal Opinion, +0.2 Character capital county monthly control change add /month, +10% Monthly Lifestyle Experience, +10% Cultural head fascination mult, +5 Zealot Vassal Opinion, +5 Clergy Opinion
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price, +1% Precious Metals Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Precious Metals → +0.05 Piety /month

### Jvari Monastery (1 level)

- Starts in: Mtskheta (Kakheti)
- Cost: 700 Gold
- Build days: 1825
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: +30% Religious Taxes, +6 Popular Opinion Baseline
- Holder: +0.3 Piety /month, +5 Religious Vassal Opinion, +5 Zealot Vassal Opinion, +10 Clergy Opinion, +0.1 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price, +1% Honey Sell Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor; 5 Honey → +0.02 Prosperity growth /month

### Cathedral of Vagarshapat (1 level)

- Starts in: Yerevan (Hayk)
- Cost: 1000 Gold
- Build days: 2190
- Active only while: holder rite = Apostolic
- Barony/county: [Civic Religion tradition] +0.5 Civic Taxes /month; +10 Books & Paper Production; +30% Religious Taxes, +6 Popular Opinion Baseline
- Holder: +0.4 Piety /month, +10 Religious Vassal Opinion, +10 Zealot Vassal Opinion, +10 Clergy Opinion, +5% Monthly Renown, +5 Same Faith Opinion
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price, +1% Jewelry Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month

### Cattolica di Stilo (1 level)

- Starts in: Squilluce (Reggio Calabria)
- Cost: 750 Gold
- Build days: 1825
- Requires: christianity or syncretic with christianity trigger: character = the holder
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: +10% Religious Taxes, +6 Popular Opinion Baseline
- Holder: +0.5 Piety /month, +5 Religious Vassal Opinion, +5 Zealot Vassal Opinion, +5 Clergy Opinion, -15% Military Order Hire Cost
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor

### Hosios Loukas (1 level)

- Starts in: Amfissa (Boeotia)
- Cost: 1000 Gold
- Build days: 1825
- Requires: christianity or syncretic with christianity trigger: character = the holder
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: +40% Religious Taxes
- Holder: +0.2 Piety /month, +5 Religious Vassal Opinion, +5 Zealot Vassal Opinion, +5 Clergy Opinion, +0.3 Prestige /month, +0.2 Influence /month, +0.05 Negate health penalty add
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Church of Saint Sophia (1 level)

- Starts in: Ohrid (Ohrid)
- Cost: 1000 Gold
- Build days: 2190
- Requires: christianity or syncretic with christianity trigger: character = the holder
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: [Civic Religion tradition] +0.25 Civic Taxes /month; +10 Books & Paper Production; +20% Religious Taxes
- Holder: +0.3 Piety /month, +5 Religious Vassal Opinion, +5 Zealot Vassal Opinion, +10 Clergy Opinion, +0.05 Character capital county monthly control change add /month, +5% Monthly Renown
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price, +1% Jewelry Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month

### Troglodytic Settlements (1 level)

- Starts in: Kaisereia (Kaisereia)
- Cost: 250 Gold
- Build days: 2190
- Barony/county: +10% Garrison Size, +10% Levy Size, -10 Travel Danger; +15% Prosperity growth factor, +50% Hostile Raid Time, +5 Defender Advantage

### Cilician Gates (1 level)

- Starts in: Tyana (Cappadocia)
- Cost: 500 Gold
- Build days: 2190
- Barony/county: -10 Travel Danger; +100% Hostile Raid Time, +5 Defender Advantage, +5 Control Baseline, +2 Fort level
- Holder: +5% Monthly Renown, +0.1 Influence /month, +10% Monthly Influence

### Pleasure Dome (1 level)

- Build days: 2190
- Holder: +15% Monthly Prestige, +25% Owned hostile scheme success chance add, +25% Owned personal scheme success chance add, +12 Court grandeur baseline add, +15% Monthly Income from Herd, +25% Herd Capacity, +0.5% Herd Conversion into Horde Riders

### Burkhan Khaldun (1 level)

- Starts in: Khentii (Khentii)
- Cost: 300 Gold
- Build days: 2190
- Barony/county: +2 Fort level, +6 Defender Advantage; +4 Popular Opinion Baseline, +25% County Fertility Growth in Mountains Terrain
- Holder: +0.25 Piety /month, +5% Monthly Renown, +5 Clergy Opinion

### Pemba Trade Ports (1 level)

- Starts in: Tumbe (Pemba)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +100% Garrison Size, +1 Fort level, +2 Commerce Taxes /month, +1 Maritime Taxes /month; +50% Hostile Raid Time
- Holder: +25% Naval Speed, -50% Embarkation Cost
- Market: +1% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +3% Prosperity growth factor

### Zanzibar Trade Ports (1 level)

- Starts in: Unguja Ukuu (Zanzibar)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +100% Levy Size, +1.5 Commerce Taxes /month, +0.5 Maritime Taxes /month
- Holder: +25% Naval Speed, -50% Embarkation Cost
- Market: +1% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +4% Prosperity growth factor

### Port of Mombasa (1 level)

- Starts in: Mombasa (Mombasa)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +100% Garrison Size, +2 Fort level, +1.5 Commerce Taxes /month, +0.5 Maritime Taxes /month; +10% Levy Size, +10 Defender Advantage
- Holder: +25% Naval Speed, -25% Embarkation Cost
- Market: +1% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +4% Prosperity growth factor

### Pate Island Trade Ports (1 level)

- Starts in: Pate (Pate)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +2 Commerce Taxes /month, +1 Maritime Taxes /month; +10% Levy Size
- Holder: -50% Embarkation Cost, +0.25 Piety /month, +5% Monthly Renown, +15% Domain Taxes (Different Faith)
- Market: +1% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +4% Prosperity growth factor

### Lamu Trade Ports (1 level)

- Starts in: Lamu (Lamu)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +1.5 Commerce Taxes /month, +0.5 Maritime Taxes /month
- Holder: -25% Embarkation Cost, +1 Diplomacy per Level of Devotion, +1 Stewardship per Level of Fame, +10 Different Culture Opinion
- Market: +1% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +4% Prosperity growth factor

### Wulingyuan (1 level)

- Starts in: Cili (Hezhou)
- Cost: 1000 Gold
- Build days: 2190
- Holder: +1 Prestige /month, +10% Monthly Renown

### Leshan Giant Buddha (1 level)

- Starts in: Suishan (Jiazhou)
- Available if: not tribal holding
- Cost: 2000 Gold
- Build days: 2190
- Active only while: (eastern or syncretic with eastern trigger: character = the holder OR sinitic or syncretic with sinitic trigger: character = the holder)
- Barony/county: +10% Religious Taxes, +4 Popular Opinion Baseline, -10 Travel Danger
- Holder: +10% Monthly Piety, +5% Stress Loss per Level of Devotion
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Yungang Grottoes (1 level)

- Starts in: Yunzhou (Datong)
- Available if: not tribal holding
- Cost: 2000 Gold
- Build days: 2190
- Active only while: (eastern or syncretic with eastern trigger: character = the holder OR sinitic or syncretic with sinitic trigger: character = the holder)
- Barony/county: +40 Settlement Size Baseline; +10% Religious Taxes
- Holder: +10% Monthly Piety, +1 Intrigue per Level of Devotion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Wudang Mountain Temples (1 level)

- Starts in: Wudang (Junzhou)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: (eastern or syncretic with eastern trigger: character = the holder OR sinitic or syncretic with sinitic trigger: character = the holder)
- Barony/county: +10% Religious Taxes
- Holder: +3% Monthly Piety per Court Position, +1 Prowess per Level of Devotion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +5% Prosperity growth factor

### Shaolin Monastery (1 level)

- Starts in: Dengfeng (Henan)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: (eastern or syncretic with eastern trigger: character = the holder OR sinitic or syncretic with sinitic trigger: character = the holder)
- Barony/county: +20% Religious Taxes
- Holder: +0.5 Piety /month, +30% Monthly Piety from Buildings, +3 Prowess per Level of Devotion, +10 Buddhist Opinion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Lingyin Temple (1 level)

- Starts in: Yuhang (Hangzhou)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: (eastern or syncretic with eastern trigger: character = the holder OR sinitic or syncretic with sinitic trigger: character = the holder)
- Barony/county: +1 Religious Taxes /month, +10 Tea Production
- Holder: +15% Monthly Piety, +5% Monthly Renown, +0.5 Learning per Merit Rank
- Market: +1% Incense Sell Price, -1% Tea Buy Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Giant Wild Goose Pagoda (1 level)

- Starts in: Chang'an (Jingzhao)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: (eastern or syncretic with eastern trigger: character = the holder OR sinitic or syncretic with sinitic trigger: character = the holder)
- Barony/county: +90 Settlement Size Baseline, +10 Books & Paper Production; +10% Religious Taxes
- Holder: +1 Piety /month, +7% Monthly Piety per Powerful Vassal on the Council, +2 Same heritage county advantage add, -20% Faith Conversion Cost, +1 Learning
- Market: +1% Incense Sell Price, +1% Silk Sell Price, -1% Books & Paper Buy Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor; 5 Silk → +10 Settlement Size Baseline

### Kaifeng Imperial Palace (1 level)

- Starts in: Kaifeng (Bianzhou)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +40 Settlement Size Baseline; +30% Civic Taxes
- Holder: +10% Monthly Renown, +1 Stewardship per Level of Influence, +5 House Opinion, +10% Monthly Influence
- Market: +1% Silk Sell Price, +1% Lacquerware Sell Price, +1% Ceramics Sell Price, +1% Millet Sell Price
- Needs → bonus: 5 Silk/Lacquerware [without Asceticism tenet] → +0.05 Prestige /month; 5 Ceramics → +4% Prosperity growth factor; 5 Millet → +10 Settlement Size Baseline

### Qianling Mausoleum (1 level)

- Starts in: Liquan (Jingzhao)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +10% Levy Size, -5% Construction gold cost
- Holder: +10% Monthly Renown

### Quanzhou Seaport (1 level)

- Starts in: Jinjiang (Quanzhou)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +2 Commerce Taxes /month, +40 Settlement Size Baseline
- Holder: +25% Naval Speed, +20% Cultural Acceptance Gain, +5 Different Culture Opinion
- Market: +1% Carpentries Sell Price, +1% Tea Sell Price
- Needs → bonus: 5 Carpentries → +4% Prosperity growth factor; 5 Tea → +10 Settlement Size Baseline

### Angkor Wat (1 level)

- Starts in: Angkor (Angkor)
- Available if: not tribal holding
- Cost: 2000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +1 Religious Taxes /month, +40 Settlement Size Baseline; +5 Control Baseline
- Holder: +20% Monthly Piety, +4 Negate learning penalty add, +10 Clergy Opinion, +20% Monthly Focused Learning Lifestyle Experience, +5% Monthly Renown
- Market: +1% Incense Sell Price, +1% Stone Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Stone → +10 Settlement Size Baseline

### Citadel of Thăng Long (2 levels)

- Starts in: Thăng Long (Thăng Long)
- Available if: not tribal holding
- Cost: 750/1000 Gold
- Build days: 2190
- Requires: L2: holding main building level 2+; innovation Battlements
- Barony/county: +2/4 Fort level, +5/10 Defender Advantage, +5/10% Stationed Men-at-Arms Damage, +40 Settlement Size Baseline; +25/50% Hostile Raid Time
- Holder: +5/–% Monthly Prestige, +1/3% Knight Effectiveness per Martial Skill, +5% Monthly Prestige per Legitimacy Level (from L2), +10% Monthly Renown (from L2), +10% Legitimacy Gain (from L2)
- Market: +1% Wood Sell Price, +1% Horses Sell Price (from L2)
- Needs → bonus: 5 Wood → +10 Settlement Size Baseline; 5 (from L2) Horses → +2% Prosperity growth factor (from L2)

### Po Klong Garai Temple (1 level)

- Starts in: Panduranga (Panduranga)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +20% Religious Taxes, +5 Control Baseline, +10 Plague Resistance
- Holder: +4% Monthly Piety per Legitimacy Level, +1 Learning
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Krakatoa (1 level)

- Starts in: Palas Pasemah (Lampung)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +5 Travel Danger; +0.1 Prosperity growth /month
- Holder: +10% Stress Loss, +10 Dread Baseline, +5% Monthly Renown

### Borobudur (1 level)

- Starts in: Borobodur (Mataram)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +20% Religious Taxes, -10% Construction time
- Holder: +20% Monthly Piety, +10% Monthly Renown, +5 Different Faith Opinion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Hōshi Ryokan (1 level)

- Starts in: Enuma (Kaga)
- Available if: not tribal holding
- Cost: 500 Gold
- Build days: 2190
- Barony/county: +1 Artisan Taxes /month, -10 Travel Danger
- Holder: +20% Stress Loss, +10 House Opinion
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +0.01 Prosperity growth /month

### Bazaar of Herat (2 levels)

- Available if: any character situation with (situation type = The Silk Road)
- Cost: 400/800 Gold
- Build days: 1825
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Coinage
- Barony/county: +2 Commerce Taxes /month, -10/-15 Travel Danger, +20/40 Settlement Size Baseline; [Silk Road Entrepreneurs tradition] +10% Commerce Taxes
- Holder: +5% Cultural head fascination mult (from L2)
- Market: +1% Textiles Sell Price, +1% Wool Sell Price
- Needs → bonus: 5 Textiles → +4% Prosperity growth factor; 5 Wool → +10 Settlement Size Baseline

### Bazaar of Tabriz (2 levels)

- Available if: any character situation with (situation type = The Silk Road)
- Cost: 400/800 Gold
- Build days: 1825
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Coinage
- Barony/county: +2 Commerce Taxes /month, -10/-15 Travel Danger; [Silk Road Entrepreneurs tradition] +10% Commerce Taxes
- Holder: +5% Cultural head fascination mult (from L2)
- Market: +1% Textiles Sell Price
- Needs → bonus: 5 Textiles → +4% Prosperity growth factor

### Khrom of Lhasa (2 levels)

- Available if: any character situation with (situation type = The Silk Road)
- Cost: 400/800 Gold
- Build days: 1825
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Coinage
- Barony/county: +2 Commerce Taxes /month, -10/-15 Travel Danger; [Silk Road Entrepreneurs tradition] +10% Commerce Taxes
- Holder: +5% Cultural head fascination mult (from L2)
- Market: +1% Tea Sell Price
- Needs → bonus: 5 Tea → +4% Prosperity growth factor

### Bazaar of Gurganj (2 levels)

- Available if: any character situation with (situation type = The Silk Road)
- Cost: 400/800 Gold
- Build days: 1825
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Coinage
- Barony/county: +2 Commerce Taxes /month, -10/-15 Travel Danger; [Silk Road Entrepreneurs tradition] +10% Commerce Taxes
- Holder: +5% Cultural head fascination mult (from L2)
- Market: +1% Furs Sell Price
- Needs → bonus: 5 Furs → +4% Prosperity growth factor

### Market of Cháng'ān (2 levels)

- Cost: 400/800 Gold
- Build days: 1825
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Coinage
- Barony/county: -15/-20 Travel Danger, +2/3 Commerce Taxes /month; [Silk Road Entrepreneurs tradition] +10% Commerce Taxes
- Holder: +5/10% Cultural head fascination mult
- Market: +1% Silk Sell Price
- Needs → bonus: 5 Silk [without Asceticism tenet] → +3/4% Prosperity growth factor

### Bazaar of Lahur (2 levels)

- Cost: 400/800 Gold
- Build days: 1825
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Coinage
- Barony/county: +2 Commerce Taxes /month, -10/-15 Travel Danger, +20/40 Settlement Size Baseline; [Silk Road Entrepreneurs tradition] +10% Commerce Taxes
- Holder: +5% Cultural head fascination mult (from L2)
- Market: +1% Cotton Sell Price, +1% Salt Sell Price
- Needs → bonus: 5 Cotton → +4% Prosperity growth factor; 5 Salt → +10 Settlement Size Baseline

### Hamadan Bazaar (2 levels)

- Cost: 400/800 Gold
- Build days: 1825
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Coinage
- Barony/county: +2 Commerce Taxes /month, -10/-15 Travel Danger; [Silk Road Entrepreneurs tradition] +10% Commerce Taxes
- Holder: +5% Cultural head fascination mult (from L2)
- Market: +1% Spices Sell Price
- Needs → bonus: 5 Spices [without Asceticism tenet] → +4% Prosperity growth factor

### Market of Dūnhuáng (2 levels)

- Cost: 400/800 Gold
- Build days: 1825
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Coinage
- Barony/county: +2 Commerce Taxes /month, -10/-15 Travel Danger; [Silk Road Entrepreneurs tradition] +10% Commerce Taxes
- Holder: +5% Cultural head fascination mult (from L2)
- Market: +1% Silk Sell Price
- Needs → bonus: 5 Silk [without Asceticism tenet] → +4% Prosperity growth factor

### Sunday Bazaar (2 levels)

- Cost: 400/800 Gold
- Build days: 1825
- Requires: L1: innovation Public Works. L2: holding main building level 2+; innovation Coinage
- Barony/county: +2 Commerce Taxes /month, -10/-15 Travel Danger; [Silk Road Entrepreneurs tradition] +10% Commerce Taxes
- Holder: +5% Cultural head fascination mult (from L2)
- Market: +1% Jade Sell Price
- Needs → bonus: 5 Jade → +4% Prosperity growth factor

### Mount Fuji (1 level)

- Starts in: Fuji (Suruga)
- Cost: 1000 Gold
- Build days: 2190
- Active only while: (holder religion = Shintōism OR is holy site of = the holder's faith OR holder faith: doctrine Immaterial Harmony)
- Barony/county: +15% Religious Taxes, -30 Travel Danger
- Holder: +0.25 Piety /month, +5% Monthly Renown, +10% Stress Loss
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Itsukushima Shrine (2 levels)

- Starts in: Itsukushima (Aki)
- Cost: 1000/1000 Gold
- Build days: 2190
- Requires: L2: holding main building level 2+; innovation Monasticism
- Active only while: (holder religion = Shintōism OR is holy site of = the holder's faith OR holder faith: doctrine Immaterial Harmony)
- Barony/county: +10/30% Religious Taxes
- Holder: +0.25/0.5 Piety /month, +5/10% Monthly Renown, -10/-20% Embarkation Cost
- Market: +1% Incense Sell Price, +1% Lacquerware Sell Price
- Needs → bonus: 5 Incense → +2/4% Prosperity growth factor; 5 Lacquerware → +0.02/0.04 Prosperity growth /month

### Heian Palace (1 level)

- Starts in: Heian-kyō (Yamashiro)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +1400 levies; +2 Fort level, +5 Defender Advantage, +40 Settlement Size Baseline; +30% Civic Taxes
- Holder: +10 Court grandeur baseline add, +10% Monthly Renown, +1 Diplomacy per Level of Influence, +5 Courtly Vassal Opinion, +5% Monthly Influence
- Market: +1% Silk Sell Price, +1% Lacquerware Sell Price, +1% Textiles Sell Price
- Needs → bonus: 5 Silk [without Asceticism tenet] → +10 Settlement Size Baseline; 5 Lacquerware [without Asceticism tenet] → +0.05 Prestige /month; 5 Textiles → +4% Prosperity growth factor

### Ise Shrine (1 level)

- Starts in: Ise-jingū (Ise)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +10% Religious Taxes
- Holder: +0.25 Piety /month, +5% Monthly Renown, +5% Travel Speed
- Market: +1% Incense Sell Price, +1% Wood Sell Price
- Needs → bonus: 5 Incense → +2% Prosperity growth factor; 5 Wood → +0.02 Prosperity growth /month

### Kōfuku Temple (1 level)

- Starts in: Kōfuku-ji (Yamato)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +40 Settlement Size Baseline; +20% Religious Taxes
- Holder: +0.25 Piety /month, +5% Monthly Renown, -10% Rite Creation and Reformation Cost
- Market: +1% Incense Sell Price, +1% Lacquerware Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Lacquerware → +10 Settlement Size Baseline

### Enryaku Temple (1 level)

- Starts in: Enryaku-ji (Ōmi)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +20% Religious Taxes
- Holder: +0.25 Piety /month, +5% Monthly Renown, -10% Rite Creation and Reformation Cost
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Dazaifu Office (1 level)

- Starts in: Dazaifu (Chikuzen)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +2 Fort level; +10% Civic Taxes
- Holder: +0.25 Prestige /month, +0.1 Character capital county monthly control change add /month, -10% Construction time, +1 Diplomacy per Level of Influence; [government is administrative] +0.5 Influence /month
- Market: +1% Textiles Sell Price
- Needs → bonus: 5 Textiles → +3% Prosperity growth factor

### Chinjufu District (1 level)

- Starts in: Isawa (Isawa)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +2 Fort level; +50% Hostile Raid Time, +20% Levy Size
- Holder: +0.1 Prestige /month, +5 Glory Hound Vassal Opinion, +1 Vassal Limit, +4 Defender Advantage
- Market: +1% Horses Sell Price
- Needs → bonus: 5 Horses → +2% Prosperity growth factor

### Hakata Port (1 level)

- Starts in: Hakata (Chikuzen)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +2 Commerce Taxes /month, +40 Settlement Size Baseline
- Holder: +5 Parochial Vassal Opinion, +10% Naval Speed, -10% Embarkation Cost
- Market: +1% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +3% Prosperity growth factor

### Hwangnyong Temple (1 level)

- Starts in: Gyeongju (Gyeongju)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +40 Settlement Size Baseline; +20% Religious Taxes
- Holder: +0.25 Piety /month, +5% Monthly Renown, +15% Levy Reinforcement Rate (Same Faith), +0.05 Character capital county monthly control change add /month
- Market: +1% Incense Sell Price, +1% Silver Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor; 5 Silver → +10 Settlement Size Baseline

### Byeokran Port (1 level)

- Starts in: Gaeseong (Gaeseong)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +2 Commerce Taxes /month, +20 Settlement Size Baseline
- Holder: +5 Parochial Vassal Opinion, +10% Naval Speed, -10% Embarkation Cost
- Market: +1% Carpentries Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Carpentries → +3% Prosperity growth factor; 5 Ceramics → +10 Settlement Size Baseline

### Mount Baekdu (1 level)

- Starts in: Changbaishan (East Yālü)
- Cost: 1000 Gold
- Build days: 2190
- Active only while: is holy site of = the holder's faith
- Barony/county: +2 Fort level, +6 Defender Advantage; +4 Popular Opinion Baseline, +10% Religious Taxes
- Holder: +0.25 Piety /month, +5% Monthly Renown, +10% Stress Loss
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Dâu Temple (1 level)

- Starts in: Ha Bac (Thăng Long)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +10% Religious Taxes, +10 Plague Resistance
- Holder: +1 Learning per Level of Devotion, +0.1 Health, +5 Buddhist Opinion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +0.02 Prosperity growth /month

### Liuhe Pagoda (1 level)

- Starts in: Yuqian (Hangzhou)
- Available if: not tribal holding
- Cost: 1250 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +1 Religious Taxes /month; -10 Travel Danger
- Holder: +0.15 Character capital county monthly control change add /month, +10% Monthly Piety, +5% Monthly Prestige, +5 Clergy Opinion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +0.02 Prosperity growth /month

### Muaro Jambi Compounds (1 level)

- Starts in: Jambi (Jambi)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +2 Fort level, +10% Levy Size, -20 Travel Danger; +10% Religious Taxes
- Holder: +0.1 Character capital county monthly control change add /month, +1 Martial per Level of Devotion, +5 Direct Vassal Opinion
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Hanging Temple (1 level)

- Starts in: Yanmen (Daizhou)
- Available if: not tribal holding
- Cost: 2000 Gold
- Build days: 2190
- Barony/county: +10% Religious Taxes
- Holder: +10% Level of Devotion Impact, +5% Monthly Piety per Legitimacy Level, +5 Taoist Opinion, +5 Buddhist Opinion, +5 Confucian Opinion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +0.02 Prosperity growth /month

### Pagoda of Fogong Temple (1 level)

- Starts in: Shenwu (Shuozhou)
- Available if: not tribal holding
- Cost: 2000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: -15% Artifact Decay Reduction; +10% Religious Taxes, +4 Popular Opinion Baseline
- Holder: +10% Monthly Piety from Buildings, +5% Monthly Piety per Legitimacy Level, +5 Buddhist Opinion, +5 Zealot Vassal Opinion, +10% Monthly Renown
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +0.02 Prosperity growth /month

### Plain of Jars (1 level)

- Starts in: Sam Nuea (Sam Nuea)
- Available if: not tribal holding
- Cost: 2000 Gold
- Build days: 2190
- Barony/county: -20 Travel Danger
- Holder: +10% Stress Loss per Level of Devotion, +20% Diplomatic Range, +1 Intrigue per Level of Devotion, +10% Levy Reinforcement Rate (Same Faith)
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Dieng Plateau (1 level)

- Starts in: Dieng (Kalingga)
- Available if: not tribal holding
- Cost: 2000 Gold
- Build days: 2190
- Holder: +10% Stress Loss per Level of Devotion, +15% Dread Gain, +1 Intrigue, +5% Monthly Piety per Dread, +1 Learning
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Mount Apo (1 level)

- Starts in: Magugpo (Mandaya)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +1 Religious Taxes /month
- Holder: +25% Level of Devotion Impact, -10% Rite Creation and Reformation Cost, +5% Stress Loss, +10 Realm Priest Opinion
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Besakih Temple (1 level)

- Starts in: Bedulu (Bali)
- Available if: not tribal holding
- Cost: 2000 Gold
- Build days: 2190
- Barony/county: +15% Religious Taxes
- Holder: +3% Monthly Piety per Knight, +10 Hindu Opinion, +10% Monthly Renown, +1 Learning, +10% Legitimacy Gain
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor

### Gongsanseong Fortress (1 level)

- Starts in: Gongju (Gongju)
- Cost: 1500 Gold
- Build days: 1825
- Barony/county: +500 garrison; +2 Defender Advantage, +4 Fort level, +5% Stationed Men-at-Arms Damage, +10% Stationed Men-at-Arms Toughness, +10% Stationed Siege Weapon Siege Progress, -20 Travel Danger, +40 Settlement Size Baseline
- Holder: +10% Monthly Renown, +0.5 Character capital county monthly control change add /month, +5 Control Baseline
- Market: +1% Rice Sell Price
- Needs → bonus: 5 Rice → +5 Settlement Size Baseline

### White Deer Grotto Academy (1 level)

- Starts in: Hanyin (Jiangzhou)
- Available if: not tribal holding; building university requirement
- Cost: 1000 Gold
- Build days: 2190
- Requires: highest held title tier >= duchy; prestige level >= 4; prosperity level >= 30; innovation Public Works
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline
- Holder: +2 Learning, +10% Monthly Lifestyle Experience, +5% Cultural head fascination mult; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor

### Shigu Academy (1 level)

- Starts in: Hengyang (Hengzhou)
- Available if: not tribal holding; building university requirement
- Cost: 1000 Gold
- Build days: 2190
- Requires: highest held title tier >= duchy; prestige level >= 4; prosperity level >= 30; innovation Public Works
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline
- Holder: +1 Learning per Level of Fame, +10% Monthly Lifestyle Experience, +0.1 Renown /month; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor

### Culai Academy (1 level)

- Starts in: Xiaqiu (Yanzhou)
- Available if: not tribal holding; building university requirement
- Cost: 1000 Gold
- Build days: 2190
- Requires: highest held title tier >= duchy; prestige level >= 4; prosperity level >= 30; innovation Public Works
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline
- Holder: +1 Learning per Level of Devotion, +10% Monthly Lifestyle Experience, +0.05 Prestige /month; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor

### Lize Academy (1 level)

- Starts in: Luze (Shenzhou)
- Available if: not tribal holding; building university requirement
- Cost: 1000 Gold
- Build days: 2190
- Requires: highest held title tier >= duchy; prestige level >= 4; prosperity level >= 30; innovation Public Works
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline
- Holder: +1 Learning per Merit Rank, +10% Monthly Lifestyle Experience, +15% Level of Fame Impact; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor

### Maoshan Academy (1 level)

- Starts in: Jiangning (Jiangning)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline; +20% Civic Taxes
- Holder: +0.25 Piety /month, +5% Monthly Renown, -10% Rite Creation and Reformation Cost; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor

### Tiantai Monasteries (1 level)

- Starts in: Dongyang (Wuzhou)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +20 Settlement Size Baseline, +10 Tea Production; [Roman Law tradition] +5 Popular Opinion Baseline; +10% Religious Taxes
- Holder: +0.2 Piety /month, -5% Rite Creation and Reformation Cost; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Incense Sell Price, +1% Books Sell Price, -1% Tea Buy Price
- Needs → bonus: 5 Incense/Books → +2% Prosperity growth factor

### Jizu Shan Temples (1 level)

- Starts in: Yongchang (Yongchang)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline; +10% Religious Taxes
- Holder: +0.2 Piety /month, -5% Rite Creation and Reformation Cost; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Incense Sell Price, +1% Books Sell Price
- Needs → bonus: 5 Incense/Books → +2% Prosperity growth factor

### Nanhua Temple (1 level)

- Starts in: Guiyang (Lianzhou)
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline; +10% Religious Taxes
- Holder: +0.2 Piety /month, -5% Rite Creation and Reformation Cost; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Incense Sell Price, +1% Books Sell Price
- Needs → bonus: 5 Incense/Books → +2% Prosperity growth factor

### Mozu Tombs (1 level)

- Starts in: Ōtori (Kawachi)
- Available if: not tribal holding
- Cost: 2000 Gold
- Build days: 2190
- Barony/county: +4 Popular Opinion Baseline, +2 Defender Advantage
- Holder: +5% Monthly Renown, -10% Short Reign Duration, +0.15 Piety /month

### Saint Peter's Basilica (1 level)

- Starts in: Vaticano (Vaticano)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Active only while: (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith)
- Barony/county: [Civic Religion tradition] +0.5 Civic Taxes /month; +100% Garrison Size, +10 Books & Paper Production; +30% Religious Taxes, -20 Travel Danger
- Holder: +20% Monthly Piety, -15% Military Order Hire Cost
- Market: +1% Precious Metals Sell Price, +1% Jewelry Sell Price, -1% Books & Paper Buy Price; [Encouraged doctrine or Local Rites doctrine or Mandatory doctrine or Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Mandatory doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price; [Hajj doctrine] +1% Incense Sell Price, +1% Olive Oil Sell Price, +1% Honey Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Precious Metals → +4% Prosperity growth factor; 5 Jewelry [without Asceticism tenet] → +0.05 Piety /month

### Boudhanath (1 level)

- Cost: 3000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: (is holy site of = the holder's faith OR eastern or syncretic with eastern trigger: character = the holder)
- Barony/county: +15% Religious Taxes
- Holder: +25% Monthly Piety, +5 Same Faith Opinion, +4 Popular Opinion Baseline, -10% Rite Creation and Reformation Cost
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor

### Iron Pillar of Delhi (4 levels)

- Available if: not tribal holding
- Cost: 3000/1000/3000/3000 Gold
- Build days: 2190
- Requires: L1: innovation Public Works. L2: holding main building level 2+; (is holy site of = the holder's faith OR islam or syncretic with islam trigger: character = the holder); innovation Stone Forts. L3: holding main building level 3+; (is holy site of = the holder's faith OR islam or syncretic with islam trigger: character = the holder); innovation Cranes. L4: holding main building level 4+; (is holy site of = the holder's faith OR islam or syncretic with islam trigger: character = the holder); innovation Cranes
- Barony/county: +–/5/7/10% Religious Taxes
- Holder: +5/10/15/20% Monthly Prestige, -5% Army Gold Maintenance, +10% Heavy Infantry Toughness, +10% Heavy Cavalry Toughness, +5/5/7/10% Monthly Renown, +–/5/8/10% Domain Taxes (Different Faith)
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +3/4/4/4% Prosperity growth factor

### Great Stupa of Sanchi (1 level)

- Cost: 2000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +10% Religious Taxes
- Holder: +15% Monthly Piety, +5 Buddhist Opinion, +5% Monthly Renown
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Grand Mosque of Yazd (1 level)

- Available if: not tribal holding
- Cost: 1500 Gold
- Build days: 2190
- Requires: (is holy site of = the holder's faith OR islam or syncretic with islam trigger: character = the holder); innovation Cranes
- Active only while: (is holy site of = the holder's faith OR islam or syncretic with islam trigger: character = the holder)
- Barony/county: +25% Religious Taxes
- Holder: +0.25 Piety /month, -2.5% Men-at-Arms Maintenance, +5% Monthly Renown, +15% Domain Taxes (Different Faith), +15% Levy Reinforcement Rate (Same Faith)
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Mont-Saint-Michel (4 levels)

- Cost: 750/750/1000/2000 Gold
- Build days: 2190
- Requires: L1: innovation Public Works. L2: holding main building level 2+; (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith); innovation Stone Forts. L3: holding main building level 3+; (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith); innovation Castle Baileys; innovation Guilds. L4: holding main building level 4+; (christianity or syncretic with christianity trigger: character = the holder OR is holy site of = the holder's faith); innovation Cranes; innovation Sappers; innovation Gunpowder
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: +2/2/4/4 Defender Advantage, +10 Books & Paper Production, +–/1/2/4 Fort level; +10/10/20/30% Religious Taxes, +4/4/4/6 Popular Opinion Baseline
- Holder: +0.2/0.25/0.3/0.4 Piety /month, +5 Religious Vassal Opinion, +5 Zealot Vassal Opinion, +5 Clergy Opinion, +5 Same Faith Opinion (from L4)
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price, +1% Precious Metals Sell Price
- Needs → bonus: 5 Incense → +2/4/4/4% Prosperity growth factor; 5 Precious Metals → +0.05 Piety /month

### Tomb of a Goguryeo King (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Barony/county: +4 Popular Opinion Baseline, +2 Defender Advantage
- Holder: +5% Monthly Renown, -10% Short Reign Duration, +0.15 Piety /month

### Great Buddha of Kamakura (1 level)

- Available if: not tribal holding
- Cost: 2000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +5% Stationed Men-at-Arms Damage, +5% Stationed Men-at-Arms Toughness; +10% Religious Taxes, +6 Popular Opinion Baseline
- Holder: +0.2 Piety /month, +0.15 Prestige per Powerful Vassal on the Council /month
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +2% Prosperity growth factor

### Lingapura Pyramid (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +20% Religious Taxes
- Holder: +0.25 Piety /month, +10% Legitimacy Gain, +5 Tributary Opinion, +10% Tributary Piety contributions
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor

### Maijishan Grottoes (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Active only while: (eastern or syncretic with eastern trigger: character = the holder OR sinitic or syncretic with sinitic trigger: character = the holder)
- Barony/county: +10% Religious Taxes, -15% Construction gold cost
- Holder: +10% Monthly Piety, +1 Learning per Level of Influence
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Three Pagodas of Dali (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +20 Settlement Size Baseline; +20% Religious Taxes
- Holder: +0.2 Piety /month, +0.05 Renown /month, +5 Eastern Opinion, +2 Number of Knights
- Market: +1% Incense Sell Price, +1% Tea Sell Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor; 5 Tea → +10 Settlement Size Baseline

### Iron Lion of Cangzhou (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Barony/county: -20 Travel Danger; +10% Religious Taxes, +10% Urban Taxes, +50% Hostile Raid Time, +6 Popular Opinion Baseline
- Holder: +5% Monthly Prestige, +5% Monthly Renown, -25% Embarkation Cost, +2 Travel Safety
- Market: +1% Iron Sell Price
- Needs → bonus: 5 Iron → +4% Prosperity growth factor

### Gaocheng Observatory (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline; +10% Civic Taxes
- Holder: +2 Learning, +10% Cultural head fascination mult, +5% Monthly Focused Learning Lifestyle Experience; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor

### Candi of Muara Takus (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +20% Religious Taxes
- Holder: +0.5 Piety /month, +5% Monthly Renown, +5 Religious Vassal Opinion, +10% Tributary Taxes, +5 Tributary Opinion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Stone Pagoda of Mireuksa (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +20% Religious Taxes
- Holder: +1 Piety /month, +10% Monthly Renown, +10% Legitimacy Gain
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor

### Thuriang Kilns (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Urbanization
- Barony/county: +10 Ceramics Production; +15% Artisan Taxes
- Holder: +1 Stewardship, +5 Different Culture Opinion
- Market: +1% Wood Sell Price, -1% Ceramics Buy Price
- Needs → bonus: 5 Wood → +4% Prosperity growth factor

### Yuelu Academy (1 level)

- Available if: not tribal holding; building university requirement
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +20 Settlement Size Baseline; [Roman Law tradition] +5 Popular Opinion Baseline; +10% Civic Taxes
- Holder: +1 Learning per Merit Rank, +10% Monthly Lifestyle Experience, +15% Confucian Education Trait Experience Gain, +5% Cultural head fascination mult, -3 Study Phase Length days faster per Scheme Phase; [Roman Law tradition] +5% Trade Competitiveness
- Market: +1% Books Sell Price
- Needs → bonus: 5 Books → +3% Prosperity growth factor

### Slopes of Russet (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding
- Barony/county: +10% Hinterland Taxes
- Holder: +1 Diplomacy, +10% Stress Loss

### Fanfang of Guangzhou (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Barony/county: +3 Commerce Taxes /month, +20 Settlement Size Baseline
- Holder: +20% Cultural Acceptance Gain, +5 Different Culture Opinion, +10% Monthly Influence
- Market: +1% Ceramics Sell Price, +1% Spices Sell Price
- Needs → bonus: 5 Ceramics → +3% Prosperity growth factor; 5 Spices → +10 Settlement Size Baseline

### Wilwatikta Palace (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Barony/county: +3 Civic Taxes /month; +5 Control Baseline
- Holder: -10% Rite Creation and Reformation Cost, +5% Monthly Renown, +5 Tributary Opinion
- Market: +1% Textiles Sell Price
- Needs → bonus: 5 Textiles → +4% Prosperity growth factor

### Ha Long Bay (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding
- Barony/county: +2 Defender Advantage; +10% Maritime Taxes, +50% Hostile Raid Time, +10% Prosperity growth factor
- Holder: +10% Stress Loss, +10% Naval Speed, -10% Embarkation Cost, +1 Stewardship

### My Son Sanctuary (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: +20% Religious Taxes
- Holder: +0.5 Piety /month, +10% Stress Loss, +10% Cultural head fascination mult, -15% Military Order Hire Cost, +10% Level of Devotion Impact
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +4% Prosperity growth factor

### Gunung Api (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding
- Barony/county: +4 Popular Opinion Baseline, +10% Agricultural Taxes, +20% Prosperity growth factor
- Holder: +10% Stress Loss, -5 Mountains Danger, +0.2 Piety /month

### Sulawesi Megaliths (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding
- Barony/county: -20 Travel Danger, +5 Control Baseline
- Holder: +0.25 Piety /month, +5% Monthly Renown, +10% Stress Loss
- Market: +1% Incense Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month

### Kizuki Taisha (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Barony/county: +20% Religious Taxes
- Holder: +10% Level of Devotion Impact, +0.25 Piety /month, +5% Monthly Renown, +5 Shintōist Opinion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +3% Prosperity growth factor

### Temple of Confucius (1 level)

- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: not tribal holding; innovation Public Works
- Active only while: is holy site of = the holder's faith
- Barony/county: +10% Religious Taxes, +10% Civic Taxes
- Holder: +0.5 Piety /month, +10% Level of Devotion Impact, +5% Monthly Renown, +1 Learning, +2% Monthly Piety per Court Position, +10 Confucian Opinion
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +2% Prosperity growth factor

### Imperial Citadel of Lin'an (1 level)

- Available if: not tribal holding
- Cost: 1500 Gold
- Build days: 2190
- Requires: holder culture: innovation Communal Government
- Barony/county: +10% Civic Taxes, +5 Control Baseline
- Holder: +0.1 Renown /month, +1 Intrigue per Level of Influence, +10% Cultural head fascination mult
- Market: +1% Silk Sell Price, +1% Lacquerware Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Silk/Lacquerware [without Asceticism tenet] → +0.05 Prestige /month; 5 Ceramics → +2% Prosperity growth factor

### Temples of Angkor (2 levels)

- Available if: not tribal holding
- Cost: 1000/1000 Gold
- Build days: 2190
- Requires: L1: not tribal holding; innovation Public Works. L2: holding main building level 2+; not tribal holding; innovation Vaulting
- Active only while: eastern or syncretic with eastern trigger: character = the holder
- Barony/county: +10/15% Religious Taxes, +5 Control Baseline
- Holder: +5% Monthly Renown, +20% Monthly Piety (from L2), +4 Negate learning penalty add (from L2), +10 Clergy Opinion (from L2), +20% Monthly Focused Learning Lifestyle Experience (from L2)
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +2/4% Prosperity growth factor

### Tower of Pisa (1 level)

- Starts in: Pisa (Pisa)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Barony/county: +2 Commerce Taxes /month; +4 Popular Opinion Baseline
- Holder: +5% Monthly Prestige, +5% Monthly Renown
- Market: +1% Stone Sell Price, +1% Salt Sell Price
- Needs → bonus: 5 Stone → +0.1 Commerce Taxes /month; 5 Salt → +2% Prosperity growth factor

### Leaning Tower of Pisa (1 level)

- Barony/county: +2 Commerce Taxes /month; +6 Popular Opinion Baseline
- Holder: +10% Monthly Prestige, +5% Monthly Renown, +10% Cultural head fascination mult
- Market: +1% Stone Sell Price, +1% Salt Sell Price
- Needs → bonus: 5 Stone → +0.1 Commerce Taxes /month; 5 Salt → +4% Prosperity growth factor

### Abbey of St Gall (1 level)

- Starts in: Sankt Gallen (Konstanz)
- Available if: not tribal holding
- Cost: 700 Gold
- Build days: 2190
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: +0.5 Religious Taxes /month, +10 Books & Paper Production; +0.1 Prosperity growth /month, +15% Prosperity growth factor, +5% Growth towards Control Baseline
- Holder: +0.25 Piety /month, +5% Monthly Lifestyle Experience, -10% Rite Creation and Reformation Cost
- Market: -1% Books & Paper Buy Price, +1% Precious Metals Sell Price
- Needs → bonus: 5 Precious Metals → +0.05 Piety /month

### Palais des Papes (1 level)

- Starts in: Avignon (Venaissin)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Manorialism
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: +3 Religious Taxes /month; +0.1 Prosperity growth /month, +15% Prosperity growth factor, +5% Growth towards Control Baseline
- Holder: +1 Intrigue, +0.2 Piety /month, -10% Rite Creation and Reformation Cost
- Market: +1% Precious Metals Sell Price
- Needs → bonus: 5 Precious Metals → +2 Control Baseline

### Archbasilica of Saint John Lateran (1 level)

- Starts in: Ostia (Roma)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: [Civic Religion tradition] +0.4 Civic Taxes /month; +10 Books & Paper Production; +0.1 Prosperity growth /month, +15% Prosperity growth factor, +10% Growth towards Control Baseline, +10% Religious Taxes
- Holder: +0.35 Piety /month, +5% Monthly Renown, +5% Monthly Lifestyle Experience
- Market: +1% Incense Sell Price, -1% Books & Paper Buy Price, +1% Jewelry Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month; 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month

### Reims Cathedral (1 level)

- Starts in: Reims (Reims)
- Available if: not tribal holding
- Cost: 1000 Gold
- Build days: 2190
- Requires: holder culture: innovation Manorialism
- Active only while: christianity or syncretic with christianity trigger: character = the holder
- Barony/county: [Civic Religion tradition] +0.4 Civic Taxes /month; +10 Books & Paper Production; +0.1 Prosperity growth /month, +15% Prosperity growth factor, +10% Growth towards Control Baseline, +20% Religious Taxes
- Holder: +0.25 Piety /month, +5% Monthly Prestige, +5 Clergy Opinion
- Market: -1% Books & Paper Buy Price, +1% Jewelry Sell Price
- Needs → bonus: 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month

## Special mines

### Copper Mines (4 levels)

- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +0.5/0.625/0.75/1.75 Mining Taxes /month, +30/60/90/120 Copper Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +0.5/1/2/3% Prosperity growth factor

### Silver Mines (4 levels)

- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month, +25/50/75/100 Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +0.8/1.6/2.4/3.2% Prosperity growth factor

### Gold Mines (4 levels)

- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1.5/2/2.5/3 Mining Taxes /month, +25/50/75/100 Gold Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +0.8/1.6/2.4/3.2% Prosperity growth factor

### The Rammelsberg Mines (4 levels)

- Starts in: Goslar (Goslar)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +3/4/5/6 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Kutná Hora Mine (4 levels)

- Starts in: Čáslav (Čáslav)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Baofeng Silver Mines (4 levels)

- Starts in: Ningde (Ningzhou)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Kremnica Mines (4 levels)

- Starts in: Turóc (Trenčín)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Gold Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Zijinshan Mines (4 levels)

- Starts in: Shanghang (Tingzhou)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Gold Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Jiaodong Mines (4 levels)

- Starts in: Ye (Laizhou)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Gold Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### The Falun Mines (4 levels)

- Starts in: Falene (Dalabergslagen)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +40/55/70/85% Copper Production, +–/20/30/40% Levy Size
- Market: +1% Wood Sell Price, +1% Cattle Sell Price
- Needs → bonus: 5 Wood → +5% Copper Production, +1/2/3/4% Prosperity growth factor; 5 Cattle [without Vegetarians tradition & without Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine] → +5 Cured Meat Production, +0.05 Mining Taxes /month

### Schwaz Mine (4 levels)

- Starts in: Innsbruck (Innsbruck)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Liangzhe Mines (4 levels)

- Starts in: Yongjia (Wenzhou)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### Argentiera Mine (4 levels)

- Starts in: Iglesias (Cagliari)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Kollur Mines (4 levels)

- Starts in: Mudigonda (Mudigonda)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +3/4/5/6 Mining Taxes /month; +25/40/55/70% Gems Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### Siderokausia Mines (4 levels)

- Starts in: Polygyros (Chalkidike)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Gold Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### Gold Mines of Mali (4 levels)

- Starts in: Figuira (Niani), Siguiri (Bure), Yaresnā (Bambuk)
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +3/4/5/6 Mining Taxes /month; +40/55/70/85% Gold Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/4% Prosperity growth factor

### Konasamudram Mines (4 levels)

- Starts in: Vemulavada (Vemulavada)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting; innovation Wootz Steel. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +10/20/30/40% Levy Size, +50/80/110/140% Iron Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Mines of the Forest of Dean (4 levels)

- Starts in: St. Briavels (Gloucestershire)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month, +5 Defender Advantage, +5% Stationed Men-at-Arms Toughness; +10/20/30/40% Levy Size, +50/80/110/140% Iron Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Mines of Phnom Dek (4 levels)

- Starts in: Phnom Dek (Koh Ker)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +10/20/30/40% Levy Size, +50/80/110/140% Iron Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Mines of Hanxing (4 levels)

- Starts in: Fuyang (Mingzhou)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +10/20/30/40% Levy Size, +50/80/110/140% Iron Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Chihu Iron Mines (4 levels)

- Starts in: Yongxing (Ezhou)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +10/20/30/40% Levy Size, +50/80/110/140% Iron Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### The Zawar Mines (4 levels)

- Starts in: Aghata (Medapata)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Copper Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Takkeda Mines (4 levels)

- Starts in: Takkeda (Takkeda)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +10/20/30/40% Levy Size, +25/40/55/70% Copper Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### The Khetri Copper Mines (4 levels)

- Starts in: Sakarāi (Sakarāi)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +10/20/30/40% Levy Size, +25/40/55/70% Copper Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### The Taghaza Salt Pan (4 levels)

- Starts in: Taghaza (Taghaza)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +25/40/55/70% Salt Production
- Holder: -4/-8/-12/-16% Levy Maintenance, +5/10/15/20% Supply Limit
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Ijil Salt Mines (4 levels)

- Starts in: Ijil (Azukki)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +25/40/55/70% Salt Production
- Holder: -4/-8/-12/-16% Levy Maintenance, +5/10/15/20% Supply Limit
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Torda Salt Mines (4 levels)

- Starts in: Torda (Torda)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +25/40/55/70% Salt Production
- Holder: -4/-8/-12/-16% Levy Maintenance, +5/10/15/20% Supply Limit
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Wieliczka Salt Mines (4 levels)

- Starts in: Wieliczka (Sącz)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +25/40/55/70% Salt Production
- Holder: -4/-8/-12/-16% Levy Maintenance, +5/10/15/20% Supply Limit
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Ziliujing & Gongjing Salt Wells (4 levels)

- Starts in: Gongjing (Rongzhou)
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: not tribal holding; castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +25/40/55/70% Salt Production
- Holder: -4/-8/-12/-16% Levy Maintenance, +5/10/15/20% Supply Limit
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### The Phocaea Alum Mines (4 levels)

- Starts in: Phocaea (Aeolis)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +10/20/30/40% Levy Size, +40/55/70/85% Alum Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### The Panjshir Mines (4 levels)

- Starts in: Panjhir (Bamian)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Trepča Mines (4 levels)

- Starts in: Zvecan (Hvosno)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Rudnik Mines (4 levels)

- Starts in: Rudnik (Beograd)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Cévennes Mines (4 levels)

- Starts in: Cevennes (Montpellier)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Guiyang Mines (4 levels)

- Starts in: Chen (Chenzhou)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Kaibao Mines (4 levels)

- Starts in: Qianyuan (Longzhou)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Khotan Mines (4 levels)

- Starts in: Khotan (Khotan)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +40/55/70/85% Jade Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Dushan Mines (4 levels)

- Starts in: Nanyang (Dengzhou)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +40/55/70/85% Jade Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### Xiuyan Jade Mines (4 levels)

- Starts in: Diezhou (Diezhou)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Jade Production
- Holder: +2/4/6/8% Monthly Renown
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Itoigawa Jade Mines (4 levels)

- Starts in: Kubiki (Echigo)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Jade Production
- Holder: +3/6/9/12% Level of Fame Impact
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +1/2/3/4% Prosperity growth factor

### Lantian Jade Mines (4 levels)

- Starts in: Lantian (Jingzhao)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +40/55/70/85% Jade Production
- Holder: +–/3/6/10% Monthly Prestige per Legitimacy Level
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/4% Prosperity growth factor

### Fengtian Jade Mines (3 levels)

- Starts in: Kilai (Pangcah)
- Available if: not tribal holding
- Cost: 175.5/247.5/360 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills
- Barony/county: +2/2.5/3 Mining Taxes /month; +40/55/70% Jade Production
- Holder: +3/6/10% Monthly Prestige
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4% Prosperity growth factor

### Hpakant Jade Mines (4 levels)

- Starts in: Takon (Takon)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +40/55/70/85% Jade Production
- Holder: +2/3/4/5% Stress Loss per Level of Fame
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Wadi al-Allaq Mines (4 levels)

- Starts in: Allaqi (Allaqi)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Gold Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Verespatak Mines (4 levels)

- Starts in: Abrudbánya (Fehér)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Gold Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Suvarnadvipa Mines (4 levels)

- Starts in: Singkil (Barus)
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: not tribal holding; castle, city or temple level 1+; innovation Advanced Mills. L2: holding main building level 2+; castle, city or temple level 2+; innovation Deep Mining. L3: holding main building level 3+; castle, city or temple level 3+; innovation Deep Mining. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Gold Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Nishapur Mines (4 levels)

- Starts in: Nishapur (Nishapur)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Gems Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### Srebrenica Mine (4 levels)

- Starts in: Srebrenica (Vrhbosna)
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: not tribal holding; castle, city or temple level 1+; innovation Advanced Mills. L2: holding main building level 2+; castle, city or temple level 2+; innovation Deep Mining. L3: holding main building level 3+; castle, city or temple level 3+; innovation Deep Mining. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +3/4/5/6 Mining Taxes /month; +40/55/70/85% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Ratnapura Mines (4 levels)

- Starts in: Samantakuta (Malaya)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +3/4/5/6 Mining Taxes /month; +40/55/70/85% Gems Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Sar-i Sang Mines (4 levels)

- Starts in: Badakhshan (Badakhshan)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +1/1.25/1.5/1.75 Mining Taxes /month; +25/40/55/70% Gems Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### The Mogok Valley Mines (4 levels)

- Starts in: Momeik (Madaya)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +3/4/5/6 Mining Taxes /month; +25/40/55/70% Gems Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### Kinka Gold Mine (4 levels)

- Starts in: Taga (Korehari)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Gold Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### Tsushima Silver Mine (4 levels)

- Starts in: Yora (Tsushima)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Silver Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### Sado Gold Mine (4 levels)

- Starts in: Sado (Echigo)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +2/2.5/3/3.5 Mining Taxes /month; +25/40/55/70% Gold Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +2/3/4/5% Prosperity growth factor

### Tada Copper Mine (4 levels)

- Starts in: Fukuhara (Settsu)
- Available if: not tribal holding
- Cost: 175.5/247.5/360/522 Gold
- Build days: 1825
- Requires: L1: castle, city or temple level 1+. L2: holding main building level 2+; castle, city or temple level 2+; innovation Prospecting. L3: holding main building level 3+; castle, city or temple level 3+; innovation Advanced Mills. L4: holding main building level 4+; castle, city or temple level 4+; innovation Deep Mining
- Barony/county: +0.5/0.625/0.75/1.75 Mining Taxes /month; +25/40/55/70% Copper Production
- Market: +1% Wood Sell Price
- Needs → bonus: 5 Wood → +0.5/1/2/3% Prosperity growth factor
