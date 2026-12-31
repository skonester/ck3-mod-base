---
title: Holding buildings (castle, city, temple, tribal, citadel, nomadic)
category: reference
tags: [buildings, castle, city, temple, tribal, temple citadel, holding district]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III game files (common/, localization/) via ck3-mod-base
---

Main holding levels and every building that can go in a holding district. The holding's own basic food/goods needs are omitted from the main-building tables (they differ by culture); see [Trade goods](trade-goods.md) and [Districts](districts.md).

_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

How to read an entry: `a/b/c` lists the value at building level 1/2/3 (`–` = none at that level), a single number
applies at every level, and `L3: ...` is what level 3 requires. `[...]` before a modifier is its condition: a terrain, a
government, or the traditions, tenets and doctrines that switch it on. "Needs" are optional trade-good demands filled from
the local market; the bonus after `→` applies while the need is met. A condition in code font is a script
parameter with no named source.

## Castle Holding District

### Castle (4 levels)

- Available if: not barony cannot construct holding
- Cost: 200/150/200/250 Gold
- Build days: 1825
- Requires: L1: not tribal holding; building requirement tribal holding in county; not nomad holding; building requirement nomad holding in county; not herder holding; building requirement herder holding in county; (+1 more conditions in script). L2: era Early Medieval or later; japan castle construction. L3: era High Medieval or later; japan castle construction. L4: era Late Medieval or later; japan castle construction
- Barony/county: +125/225/325/425 levies, +150/450/750/1050 garrison; +1/2/3/4 Building slots for host district, +1/4/8/13 Fort level, +0.1/0.2/0.3/0.4 Civic Taxes /month, +5/10/15/20% Supply Limit, +5/10/15/20 Settlement Size Baseline, -5/-10/-15/-20 Travel Danger, +5/7.5/10/12.5% Stationed Men-at-Arms Toughness, +5/7.5/10/12.5% Stationed Men-at-Arms Damage, +10/15/20/25% Stationed Siege Weapon Siege Progress, +2/3/4/5 Stationed Men-at-Arms Control, +1/2/3/5 Control Baseline; [Castle Keepers tradition or Fortress Mastery tradition] +5/10/15/20 Defender Advantage; [Maritime Mercantilism tradition or Monsoon Merchants tradition & coastal] -10% Market district district construction gold cost, -10% Guild district district construction gold cost; [Hidden Cities tradition & Jungle] +1/2/3/4 Additional fort level; [Dexterous Fishermen tradition & coastal] +2/3/4/5 Defender Advantage; [Sacred Groves tradition & Forest] +0.05/0.1/0.15/0.2 Religious Taxes /month; [Sacred Groves tradition & Jungle] +0.05/0.1/0.15/0.2 Religious Taxes /month; [Sacred Groves tradition & Taiga] +0.05/0.1/0.15/0.2 Religious Taxes /month; [Mountaineer Ruralism tradition & Mountains] +2/4/6/8 Defender Advantage; [Mountain Skirmishing tradition & Mountains] +1 Stationed Skirmishers Control; [Mountain Herding tradition or Yashima tradition & Mountains] +1 Stationed Skirmishers Control; [Mountain Herding tradition or Yashima tradition & Desert Mountains] +1 Stationed Skirmishers Control; [Simony tenet] +0.1 Civic Taxes per Level of Devotion /month
- Holder: [Castle Keepers tradition] +0.02/0.03/0.04/0.05 Prestige /month, +0.01/0.02/0.03/0.04 Renown /month
- Market: [Nothing of the Slain doctrine] +1% Textiles Sell Price; [Vegetarians tradition] -3% Fish Sell Price; [All Meat Forbidden doctrine or Nothing of the Slain doctrine] -3% Fish Sell Price; [Eastern Roman pillar or Central Germanic pillar or Frankish pillar or Iranian pillar or 3 others] +0.5% Furs Sell Price; [Arabic pillar] +0.5% Spices Sell Price; [Dravidian pillar or Magyar pillar] +0.5% Horses Sell Price; [East Slavic pillar] +0.5% Wine Sell Price, +0.5% Silver Sell Price; [North Germanic pillar or West Germanic pillar] +0.5% Beer Sell Price; [Berber pillar] +0.5% Gold Sell Price; [Bantu pillar] +0.5% Ceramics Sell Price; [Sahelian pillar or Senegambian pillar or Guinean Uplander pillar] +0.5% Textiles Sell Price; [Goidelic pillar] +0.5% Cattle Sell Price; [Tiefutu innovation] +0.5% Iron Sell Price; [government is japan administrative] +0.5% Medicaments Sell Price; [government is japan feudal] +0.5% Ceramics Sell Price; [Eastern Roman pillar or Frankish pillar or Iberian pillar or Latin pillar] +0.5% Wine Sell Price; [Horse Breeders tradition or Konni Raids tradition or Caucasian Wolves tradition or Horse Lords tradition or 8 others] +0.5% Horses Sell Price

## Tribal Holding District

### Tribal Hold (2 levels)

- Cost: 175.5 Prestige, 90 Gold
- Build days: 1825
- Requires: L2: (innovation Plenary Assemblies OR mpo permafrost building)
- Active only while: tribal holding
- Barony/county: +175/275 levies, +250/500 garrison; +1/2 Building slots for host district, +1/2 Fort level, +5 Stationed Men-at-Arms Control; [government is tribal excluding wanua] +0.05/0.15 Tribal Taxes /month; [government is wanua] +0.025/0.075 Tribal Taxes /month, +1/2 Barter Goods /month; [Hidden Cities tradition & Jungle] +2/4 Additional fort level; [Dexterous Fishermen tradition & coastal] +2/3 Defender Advantage; [Sacred Groves tradition & Forest] +0.05/0.1 Religious Taxes /month; [Sacred Groves tradition & Jungle] +0.05/0.1 Religious Taxes /month; [Sacred Groves tradition & Taiga] +0.05/0.1 Religious Taxes /month; [Tribal Unity tradition] +5/10% Stationed Men-at-Arms Damage, +5/10% Stationed Men-at-Arms Toughness; [Maritime Way of Life tradition & coastal] +5/10% Stationed Men-at-Arms Damage, +50% Cattle Production
- Holder: +35% County fertility growth mult
- Market: [Nothing of the Slain doctrine] +1% Textiles Sell Price; [Vegetarians tradition] -3% Fish Sell Price; [All Meat Forbidden doctrine or Nothing of the Slain doctrine] -3% Fish Sell Price; [Sahelian pillar or Senegambian pillar or Guinean Uplander pillar] +0.5% Textiles Sell Price; [Bantu pillar] +0.5% Glass Sell Price

## City Holding District

### City (4 levels)

- Available if: not barony cannot construct holding
- Cost: 200/150/200/250 Gold
- Build days: 1825
- Requires: L1: not tribal holding; building requirement tribal holding in county; not nomad holding; building requirement nomad holding in county; not herder holding; building requirement herder holding in county. L2: if not culture has Republican Legacy tradition or Parochialism tradition: era Early Medieval or later; otherwise: culture has Republican Legacy tradition or Parochialism tradition. L3: if not culture has Republican Legacy tradition or Parochialism tradition: era High Medieval or later; otherwise: era Early Medieval or later. L4: if not culture has Republican Legacy tradition or Parochialism tradition: era Late Medieval or later; otherwise: era High Medieval or later
- Barony/county: +75/125/175/225 levies, +75/150/225/300 garrison; +1/2/3/4 Building slots for host district, +0.35/0.65/0.95/1.25 Urban Taxes /month, +10/20/30/40 Settlement Size Baseline, +2.5/5/7.5/10% Stationed Men-at-Arms Toughness, +2.5/5/7.5/10% Stationed Men-at-Arms Damage, +2 Popular Opinion Baseline (from L3); [Republican Legacy tradition or Parochialism tradition] +25/50/75/100% Levy Size, +0.5/1/1.5/2% Urban Taxes; [Maritime Mercantilism tradition or Monsoon Merchants tradition & coastal] -10% Market district district construction gold cost, -10% Guild district district construction gold cost; [Dexterous Fishermen tradition & coastal] +2/3/4/5 Defender Advantage; [Sacred Groves tradition & Forest] +0.05/0.1/0.15/0.2 Religious Taxes /month; [Sacred Groves tradition & Jungle] +0.05/0.1/0.15/0.2 Religious Taxes /month; [Sacred Groves tradition & Taiga] +0.05/0.1/0.15/0.2 Religious Taxes /month; +5/5/10/10 County Capital Settlement Size Baseline; [dynasty perk Influential Cities] +20% Prosperity growth factor
- Holder: [government is republic] +10 Trade Competitiveness
- Market: [Nothing of the Slain doctrine] +1% Textiles Sell Price; [Vegetarians tradition] -3% Fish Sell Price; [All Meat Forbidden doctrine or Nothing of the Slain doctrine] -3% Fish Sell Price; [Eastern Roman pillar or Central Germanic pillar or Frankish pillar or Iranian pillar or 3 others] +0.5% Furs Sell Price; [Arabic pillar] +0.5% Spices Sell Price; [Central Germanic pillar or Frankish pillar or Latin pillar or West Germanic pillar] +0.5% Alum Sell Price; [East Slavic pillar] +0.5% Wine Sell Price, +0.5% Silver Sell Price; [North Germanic pillar or West Germanic pillar] +0.5% Beer Sell Price; [Berber pillar] +0.5% Gold Sell Price; [Bantu pillar] +0.5% Ceramics Sell Price; [Latin pillar] +0.5% Cotton Sell Price; [Chinese pillar] +0.5% Ivory Sell Price; [Arabic pillar or Berber pillar or Egyptian pillar] +0.5% Wood Sell Price; [government is republic] +0.5% Hemp Sell Price

## Temple Holding District

### Temple (4 levels)

- Available if: not barony cannot construct holding; not is mandala government
- Cost: 200/150/200/250 Gold
- Build days: 1825
- Requires: L1: if not culture has Fervent Temple Builders tradition: not tribal holding; building requirement tribal holding in county; otherwise: culture has Fervent Temple Builders tradition; not has character modifier = Aspiring Architect; not nomad holding; building requirement nomad holding in county; not herder holding; (+1 more conditions in script). L2: not has character modifier = Aspiring Architect; if not culture has Fervent Temple Builders tradition: era Early Medieval or later; otherwise: culture has Fervent Temple Builders tradition. L3: not has character modifier = Aspiring Architect; if not culture has Fervent Temple Builders tradition: era High Medieval or later; otherwise: era Early Medieval or later. L4: not has character modifier = Aspiring Architect; if not culture has Fervent Temple Builders tradition: era Late Medieval or later; otherwise: era High Medieval or later
- Barony/county: +55/85/115/145 levies, +75/150/225/300 garrison; +1/2/3/4 Building slots for host district, +0.1/0.2/0.3/0.4 Religious Taxes /month, +10/20/20/25 Settlement Size Baseline, +2.5/5/7.5/10% Stationed Men-at-Arms Toughness, +2.5/5/7.5/10% Stationed Men-at-Arms Damage, +5/7.5/10/12.5% Stationed Siege Weapon Siege Progress; [Maritime Mercantilism tradition or Monsoon Merchants tradition & coastal] -10% Market district district construction gold cost, -10% Guild district district construction gold cost; [Dexterous Fishermen tradition & coastal] +2/3/4/5 Defender Advantage; [Sacred Groves tradition & Forest] +0.05/0.1/0.15/0.2 Religious Taxes /month; [Sacred Groves tradition & Jungle] +0.05/0.1/0.15/0.2 Religious Taxes /month; [Sacred Groves tradition & Taiga] +0.05/0.1/0.15/0.2 Religious Taxes /month; [Simony tenet] +0.1 Religious Taxes per Level of Devotion /month; [Control doctrine] +1/2/3/4 Control Baseline; [Alms and Pacification doctrine] +1/2/3/4 Popular Opinion Baseline; [Recruitment doctrine] -10% Stationed Men-at-Arms Reduced Maintenance, -10% Stationed Men-at-Arms Full Maintenance
- Holder: [Warrior Priests tradition or Warrior Monks tradition] +1/2/3/4 Prowess, +1/2/3/4 Martial
- Market: [Nothing of the Slain doctrine] +1% Textiles Sell Price; [Vegetarians tradition] -3% Fish Sell Price; [Temperate Clergy doctrine] -3% Fish Sell Price; [All Meat Forbidden doctrine or Nothing of the Slain doctrine] -3% Fish Sell Price; [Western Christian doctrine] +0.5% Amber Sell Price; [Qiangic pillar or Tibetan pillar] +0.5% Tea Sell Price; [Dravidian pillar] +0.5% Silver Sell Price

## Nomadic Settlement District

### Nomadic Settlement (1 level)

- Available if: government allows = Uses county fertility
- Cost: 1 Prestige
- Build days: 1095
- Requires: government allows = Uses county fertility
- Active only while: government allows = Uses county fertility
- Barony/county: +1 County fertility growth add, +5% Stationed Men-at-Arms Damage, +50 Food Supply, +100 Control Baseline, -200 Settlement Size Baseline; [Forest Fighters tradition & Forest] +20% Stationed Men-at-Arms Damage, +20% Stationed Men-at-Arms Toughness; [Forest Fighters tradition & Taiga] +20% Stationed Men-at-Arms Damage, +20% Stationed Men-at-Arms Toughness; [Highland Warriors tradition & Hills] +20% Stationed Men-at-Arms Damage, +20% Stationed Men-at-Arms Toughness; [Mountaineers tradition & Mountains] +20% Stationed Men-at-Arms Damage, +20% Stationed Men-at-Arms Toughness; [Mountaineers tradition & Desert Mountains] +20% Stationed Men-at-Arms Damage, +20% Stationed Men-at-Arms Toughness; [Warriors of the Dry tradition & Desert] +20% Stationed Men-at-Arms Damage, +20% Stationed Men-at-Arms Toughness; [Warriors of the Dry tradition & Drylands] +20% Stationed Men-at-Arms Damage, +20% Stationed Men-at-Arms Toughness; [Adaptive Skirmishers tradition] +40% Stationed Skirmishers Damage, +40% Stationed Archers Damage, +40% Stationed Archers Toughness; [Formation Fighting Experts tradition] +10% Stationed Men-at-Arms Damage, +10% Stationed Men-at-Arms Toughness; [Stand and Fight tradition] +20% Stationed Men-at-Arms Toughness; [Hit-and-Run Tacticians tradition] +40% Stationed Men-at-Arms Damage; +25 Plague Resistance, +100% Hostile Raid Time
- Holder: +50% County fertility growth mult
- Market: [All Meat Forbidden doctrine or Nothing of the Slain doctrine] +1% Comforts Sell Price; [Fish Allowed doctrine] +1% Fish Sell Price; [Flesh Alone doctrine] +1% Meats Sell Price; [Nothing of the Slain doctrine] +1% Textiles Sell Price; [Mongolic pillar or Turkic pillar] +0.5% Silk Sell Price, +0.5% Grain Sell Price; [Mongolic pillar] +0.5% Furs Sell Price

## Herder Settlement District

### Herder Pens (1 level)

- Available if: government allows = Replenishes county fertility
- Cost: 1 Prestige
- Build days: 1095
- Requires: government allows = Replenishes county fertility
- Active only while: government allows = Replenishes county fertility
- Barony/county: -80% Holding Taxes, +50 Food Supply, +100 Control Baseline, -200 Settlement Size Baseline; -8 Travel Danger, +25 Plague Resistance; [Communal pillar] +0.35 County fertility growth add; [Pastoralism tradition] +0.35 County fertility growth add
- Market: [All Meat Forbidden doctrine or Nothing of the Slain doctrine] +1% Comforts Sell Price; [Fish Allowed doctrine] +1% Fish Sell Price; [Flesh Alone doctrine] +1% Meats Sell Price; [Nothing of the Slain doctrine] +1% Textiles Sell Price

## Temple Citadel Holding District

### Temple Citadel (4 levels)

- Available if: not barony cannot construct holding; is mandala government
- Cost: 200/150/200/250 Gold
- Build days: 1825
- Requires: L1: not tribal holding; building requirement tribal holding in county; not nomad holding; building requirement nomad holding in county; not herder holding; building requirement herder holding in county; (+1 more conditions in script). L2: if not culture has Fervent Temple Builders tradition: era Early Medieval or later; otherwise: culture has Fervent Temple Builders tradition. L3: if not culture has Fervent Temple Builders tradition: era High Medieval or later; otherwise: era Early Medieval or later. L4: if not culture has Fervent Temple Builders tradition: era Late Medieval or later; otherwise: era High Medieval or later
- Barony/county: +125/225/325/425 levies, +150/225/375/525 garrison; +1/2/3/4 Building slots for host district, +1/4/6/8 Fort level, +0.1/0.2/0.3/0.4 Religious Taxes /month, +10/20/20/25 Settlement Size Baseline, +2.5/5/7.5/10% Stationed Men-at-Arms Toughness, +2.5/5/7.5/10% Stationed Men-at-Arms Damage; [Fortified Strongholds tradition] +1/2/3/4 Fort level, +1 Building slots for host district; [Castle Keepers tradition or Fortress Mastery tradition] +3/6/10/15 Defender Advantage; [Maritime Mercantilism tradition or Monsoon Merchants tradition & coastal] -10% Market district district construction gold cost, -10% Guild district district construction gold cost; [Hidden Cities tradition & Jungle] +1/2/3/4 Additional fort level; [Dexterous Fishermen tradition & coastal] +2/3/4/5 Defender Advantage; [Sacred Groves tradition & Forest] +0.05/0.1/0.15/0.2 Religious Taxes /month; [Sacred Groves tradition & Jungle] +0.05/0.1/0.15/0.2 Religious Taxes /month; [Sacred Groves tradition & Taiga] +0.05/0.1/0.15/0.2 Religious Taxes /month; [Control doctrine] +1/2/3/4 Control Baseline; [Alms and Pacification doctrine] +1/2/3/4 Popular Opinion Baseline; [Recruitment doctrine] -10% Stationed Men-at-Arms Reduced Maintenance, -10% Stationed Men-at-Arms Full Maintenance; [Fortified Strongholds tradition] +5 Control Baseline
- Holder: [Warrior Priests tradition or Warrior Monks tradition] +1/2/3/4 Prowess, +1/2/3/4 Martial
- Market: [Nothing of the Slain doctrine] +1% Textiles Sell Price; [Vegetarians tradition] -3% Fish Sell Price; [Temperate Clergy doctrine] -3% Fish Sell Price; [All Meat Forbidden doctrine or Nothing of the Slain doctrine] -3% Fish Sell Price; [Burman pillar or Tai pillar or Mon-Khmer pillar] +0.5% Gold Sell Price; [Austronesian pillar] +0.5% Ceramics Sell Price; [Horse Breeders tradition or Konni Raids tradition or Caucasian Wolves tradition or Horse Lords tradition or 8 others] +0.5% Horses Sell Price

## Buildings inside holding districts

### Religious Monuments (4 levels)

In: Castle Holding District, Tribal Holding District, City Holding District, Temple Holding District, Temple Citadel Holding District.

- Cost: 90 Gold, 100 Piety/135 Gold, 200 Piety/175.5 Gold, 300 Piety/247.5 Gold, 400 Piety
- Build days: 1095
- Requires: L1-3: faith = the holder's faith. L4: faith = the holder's faith; You have fulfilled the Provide for the Faithful Oath and this Barony has a A Faithful's Oath Fulfilled Modifier
- Active only while: faith = the holder's faith
- Barony/county: +0.1/0.2/0.3/0.4 Religious Taxes /month, +–/4/8/12 Plague Resistance
- Holder: +2.5/5/7.5/10% Monthly Piety, +0.1 Piety /month (from L4), +2 Clergy Opinion (from L4)

### Castle Court (5 levels)

In: Castle Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.05/0.1/0.15/0.2/0.25 Civic Taxes /month, +0.1/0.2/0.3/0.4/0.5 Growth towards Control Baseline /month
- Market: +1% Fabric Sell Price
- Needs → bonus: 5 Fabric → +1 Stationed Men-at-Arms Control

### Citadel (5 levels)

In: Castle Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10 Settlement Size Baseline, +0.05/0.1/0.15/0.2/0.25 Civic Taxes /month, +2.5/5/7.5/10/12.5% Hostile Raid Time
- Market: +1% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +0.05 Growth towards Size Baseline /month

### Castle Larder (5 levels)

In: Castle Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 3. L3-5: district level 4
- Barony/county: +0.05/0.1/0.15/0.2/0.25 Civic Taxes /month, +–/–/2.5/5/7.5% Stationed Heavy Cavalry Damage, +–/–/2.5/5/7.5% Stationed Heavy Cavalry Toughness
- Market: +1% Cattle Sell Price; [All Meat Forbidden doctrine] +1% Cereals Sell Price; [Nothing of the Slain doctrine] +1% Cereals Sell Price; [Fish Allowed doctrine] +1% Fish Sell Price
- Needs → bonus: 5 Cattle [without Vegetarians tradition & without Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine] → -2% Stationed Men-at-Arms Reduced Maintenance, -2% Stationed Men-at-Arms Full Maintenance; 5 Cereals [Vegetarians tradition & without Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine] → -2% Stationed Men-at-Arms Reduced Maintenance, -2% Stationed Men-at-Arms Full Maintenance; 5 Cereals [Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine & without Fish Allowed doctrine] → -2% Stationed Men-at-Arms Reduced Maintenance, -2% Stationed Men-at-Arms Full Maintenance; 5 Fish [Fish Allowed doctrine] → -2% Stationed Men-at-Arms Reduced Maintenance, -2% Stationed Men-at-Arms Full Maintenance

### Martial Grants (4 levels)

In: Castle Holding District, Tribal Holding District, City Holding District, Temple Holding District, Temple Citadel Holding District.

- Cost: 90 Gold, 125 Prestige/135 Gold, 250 Prestige/175.5 Gold, 375 Prestige/247.5 Gold, 500 Prestige
- Build days: 1095
- Requires: L4: You have fulfilled the Provide for the Warriors Oath and this Barony has a A Warrior's Oath Fulfilled Modifier
- Barony/county: +2.5/5/7.5/10% Stationed Men-at-Arms Damage, +2.5/5/7.5/10% Stationed Men-at-Arms Toughness, –/-2/-4/-6% Stationed Men-at-Arms Reduced Maintenance, –/-2/-4/-6% Stationed Men-at-Arms Full Maintenance, +–/–/0.05/0.1 Stationed Men-at-Arms Siege Progress
- Holder: +1 Number of Knights, +2/4/6/8% Knight Effectiveness

### Official Almshouses (4 levels)

In: Castle Holding District, Tribal Holding District, City Holding District, Temple Holding District, Temple Citadel Holding District.

- Cost: 90 Gold, 125 Prestige/135 Gold, 250 Prestige/175.5 Gold, 375 Prestige/247.5 Gold, 500 Prestige
- Build days: 1095
- Requires: L4: You have fulfilled the Provide for the Poor Oath and this Barony has a A Poor's Oath Fulfilled Modifier
- Barony/county: -2/-4/-6/-8% Urban Taxes, +0.05/0.1/0.2/0.3 Prosperity growth /month, +2/4/6/8 Popular Opinion Baseline, +–/5/15/20% Prosperity growth factor

### Castle Garrison (5 levels)

In: Castle Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +40/55/70/85/100 levies, +75/150/225/300/375 garrison; +200/400/600/800/1000 Supply Limit, +–/–/2.5/5/7.5% Stationed Heavy Infantry Damage, +–/–/2.5/5/7.5% Stationed Heavy Infantry Toughness, +–/–/2.5/5/7.5% Stationed Spearmen Damage, +–/–/2.5/5/7.5% Stationed Spearmen Toughness
- Market: [without Flesh Alone doctrine] +1% Cereals Sell Price; [Flesh Alone doctrine] +1% Meats Sell Price; [Chinese pillar] +0.5% Horses Sell Price
- Needs → bonus: 5 Cereals [without Flesh Alone doctrine] → +5% Levy Size; 5 Meats [Flesh Alone doctrine] → +5% Levy Size; 5 Horses [Chinese pillar] → +3% Stationed Light Cavalry Damage, +3% Stationed Light Cavalry Toughness, +3% Stationed Heavy Cavalry Damage, +3% Stationed Heavy Cavalry Toughness

### Great Hall (5 levels)

In: Castle Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline
- Market: +1% Comforts Sell Price
- Needs → bonus: 5 Comforts → +1 Popular Opinion Baseline

### Drill Grounds (5 levels)

In: Castle Holding District, Temple Citadel Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +2.5/5/7.5/10/12.5% Stationed Men-at-Arms Toughness, +2.5/5/7.5/10/12.5% Stationed Men-at-Arms Damage
- Market: +1% Iron Sell Price, +1% Horses Sell Price; [Elephantry innovation] +1% Ivory Sell Price
- Needs → bonus: 3 Iron → +2.5% Stationed Men-at-Arms Toughness, +2.5% Stationed Men-at-Arms Damage; 5 Horses [without Horse Breeders tradition or Konni Raids tradition or Caucasian Wolves tradition or Horse Lords tradition or 8 others] → -0.02 Stationed Light Cavalry Full Maintenance, -0.02 Stationed Heavy Cavalry Full Maintenance, -0.02 Stationed Archer Cavalry Full Maintenance; 5 Horses [Horse Breeders tradition or Konni Raids tradition or Caucasian Wolves tradition or Horse Lords tradition or 8 others] → -0.02 Stationed Light Cavalry Full Maintenance, -0.02 Stationed Heavy Cavalry Full Maintenance, -0.02 Stationed Archer Cavalry Full Maintenance, +3% Stationed Light Cavalry Damage, +3% Stationed Heavy Cavalry Damage, +3% Stationed Archer Cavalry Damage; 5 Ivory [Elephantry innovation] → -0.02 Stationed Elephant Cavalry Full Maintenance, +2.5% Stationed Elephant Cavalry Damage, +2.5% Stationed Elephant Cavalry Toughness

### Local Shrine (5 levels)

In: Castle Holding District, City Holding District.

- Available if: if holding Castle: is republic government
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1 Popular Opinion Baseline; +0.1/0.2/0.3/0.4/0.5 Growth towards Popular Opinion Baseline /month
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +0.1 Growth towards Popular Opinion Baseline /month

### Magistrate (5 levels)

In: Castle Holding District, City Holding District.

- Available if: if holding Castle: is republic government
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.05/0.1/0.15/0.2/0.25 Urban Taxes /month, +0.1/0.2/0.3/0.4/0.5 Growth towards Control Baseline /month
- Market: +1% Books & Paper Sell Price
- Needs → bonus: 5 Books & Paper → +0.05 Urban Taxes /month

### Craftsmen's Lodge (2 levels)

In: Tribal Holding District.

- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige
- Build days: 180/270
- Requires: L2: district level 2
- Barony/county: -2/-3% Tribal economy prestige district district construction time, -2/-3% Tribal military district district construction time, -2/-3% Tribal wanua district district construction time; +5/10% Trade Goods Production, +2.5/5% Tribal Taxes
- Needs → bonus: 5 Carpentries → -10% Tribal economy prestige district district construction gold cost, -10% Tribal military district district construction gold cost, -10% Tribal wanua district district construction gold cost

### Warriors' Compound (2 levels)

In: Tribal Holding District.

- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige
- Build days: 180/270
- Requires: L2: district level 2
- Barony/county: +35/70 levies; +2.5/5% Stationed Men-at-Arms Toughness, +2.5/5% Levy Size

### Sacred Groves (2 levels)

In: Tribal Holding District.

- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige
- Build days: 180/270
- Requires: L2: district level 2
- Barony/county: +5/10% Supply Limit
- Holder: +0.1 Prestige /month
- Needs → bonus: 5 Wood → +2.5% Monthly Prestige

### Town Market (5 levels)

In: City Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Commerce Taxes /month; +5/10/15/20/25 County Capital Settlement Size Baseline
- Market: +1% Fabric Sell Price
- Needs → bonus: 5 Fabric → +0.01 Prosperity growth /month

### Town Watch (5 levels)

In: City Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +75/150/225/300/375 garrison; +0.05/0.1/0.15/0.2/0.25 Urban Taxes /month, +2.5/5/7.5/10/12.5% Levy Size
- Market: [without Flesh Alone doctrine] +1% Cereals Sell Price; [Flesh Alone doctrine] +1% Meats Sell Price
- Needs → bonus: 5 Cereals [without Flesh Alone doctrine] → +5% Levy Reinforcement Rate; 5 Meats [Flesh Alone doctrine] → +5% Levy Reinforcement Rate

### Council Hall (5 levels)

In: City Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 3. L3-5: district level 4
- Barony/county: +1/2/3/4/5% Urban Taxes, +10/20/30/40/50 Settlement Size Baseline
- Market: +1% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +0.05 Growth towards Size Baseline /month

### Hostels (5 levels)

In: Temple Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.05/0.1/0.15/0.2/0.25 Religious Taxes /month, -4/-8/-12/-16/-20 Travel Danger
- Market: +1% Comforts Sell Price, +1% Fabric Sell Price
- Needs → bonus: 5 Comforts → +1 Popular Opinion Baseline; 5 Fabric → +0.05 Religious Taxes /month

### Reliquary (5 levels)

In: Temple Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.05/0.1/0.15/0.2/0.25 Religious Taxes /month; +0.1/0.2/0.3/0.4/0.5 Growth towards Popular Opinion Baseline /month
- Market: +1% Copper Sell Price; [Western Christian doctrine] +0.5% Amber Sell Price
- Needs → bonus: 5 Copper → +0.1 Growth towards Popular Opinion Baseline /month; 5 Amber [Western Christian doctrine] → +2% Religious Taxes

### Religious Fairs and Festivals (5 levels)

In: Temple Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +2/4/6/8/10% Religious Taxes; +0.1/0.2/0.3/0.4/0.5 Growth towards Popular Opinion Baseline /month
- Market: +1% Comforts Sell Price, +1% Fabric Sell Price; [Teachings of Jesus doctrine or Teachings of the Prophet doctrine] +0.5% Amber Sell Price; [Patron Gods tenet] +1% Dyes Sell Price
- Needs → bonus: 5 Comforts → +1 Popular Opinion Baseline; 5 Fabric → +0.05 Religious Taxes /month; 5 Amber [Teachings of Jesus doctrine or Teachings of the Prophet doctrine] → +0.05 Religious Taxes /month; 5 Dyes [Patron Gods tenet] → +1 Popular Opinion Baseline

### Almshouses (5 levels)

In: Temple Holding District, Temple Citadel Holding District.

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 County Capital Settlement Size Baseline, +1/2/3/4/5 Plague Resistance
- Market: +1% Medicaments Sell Price
- Needs → bonus: 5 Medicaments → +0.05 Growth towards Size Baseline /month, +1 Plague Resistance

### Megalith (5 levels)

In: Temple Holding District.

- Available if: holder rite: rite has Megalithic Constructions tenet
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: This County must follow a Faith that believes in the significance of Megaliths.
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Growth towards Popular Opinion Baseline /month, +2/4/6/8/10% Prosperity growth factor
- Holder: +0.1/0.2/0.3/0.4/0.5 Piety /month; [government is mandala] +0.01/0.01/0.02/0.02/0.03 Piety /month

### Tithe Barns (4 levels)

In: Temple Citadel Holding District.

- Cost: 30/60/120/240 Gold
- Build days: 180/270/365/1095
- Requires: L2: district level 2. L3: district level 3. L4: district level 4
- Barony/county: +2.5/5/7.5/10% Religious Taxes
- Market: +1% Precious Stones Sell Price
- Needs → bonus: 5 Precious Stones [without Vows of Poverty tenet] → +0.05 Religious Taxes /month; 5 Precious Stones [Vows of Poverty tenet] → +0.025 Religious Taxes /month

### Shrine (4 levels)

In: Temple Citadel Holding District.

- Cost: 30/60/120/240 Gold
- Build days: 180/270/365/1095
- Requires: L2: district level 2. L3: district level 3. L4: district level 4
- Holder: +0.1/0.2/0.3/0.4 Piety /month; [government is mandala] +0.1/0.1/0.4/0.6 Piety /month, +–/–/10/20% Monthly Piety from Buildings
- Market: +1% Incense Sell Price
- Needs → bonus: 5 Incense → +0.05 Piety /month

### Outer Wall (4 levels)

In: Temple Citadel Holding District.

- Cost: 30/60/120/240 Gold
- Build days: 180/270/365/1095
- Requires: L2: district level 2. L3: district level 3. L4: district level 4
- Barony/county: +1/2/3/4 Defender Advantage, -8 Travel Danger, +1/2/3/4% Religious Taxes, +1/1/2/2 Fort level
