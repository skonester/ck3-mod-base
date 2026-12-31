---
title: Military, control, civic, religious, court and tribal districts
category: reference
tags: [buildings, military, walls, fort, bureaucratic, temple, entertainment, household, mandala, tribal, wanua]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III game files (common/, localization/) via ck3-mod-base
---

Regular (standard-slot) districts, their main building levels, and every building chain available inside each. See [Districts](districts.md) for slot rules.

_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

How to read an entry: `a/b/c` lists the value at building level 1/2/3 (`–` = none at that level), a single number
applies at every level, and `L3: ...` is what level 3 requires. `[...]` before a modifier is its condition: a terrain, a
government, or the traditions, tenets and doctrines that switch it on. "Needs" are optional trade-good demands filled from
the local market; the bonus after `→` applies while the need is met. A condition in code font is a script
parameter with no named source.

## Border Forts District

General Building Effects; Provides some County Control; Slightly increases Fort Level; Only available outside the County Capital

Unlocked by: Villages District. can be replaced by another district. Requires: (holding Castle OR holding Temple Citadel); innovation Earthworks.

### Border Forts District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Earthworks. L2: innovation Stone Forts; holding main building level 2+. L3: innovation Hoardings; holding main building level 3+. L4: innovation Machicolations; holding main building level 4+
- Barony/county: +40/55/70/85 levies, +75/150/225/300 garrison; -10 Settlement Size Baseline, +1/2/3/4 Building slots for host district, +1/2/3/4 Additional fort level, +2/4/6/8 Control Baseline; +25/50/75/100% Hostile Raid Time
- Market: +0.5% Base Metals Sell Price
- Needs → bonus: 5 Base Metals → +2 Control Baseline

### Watchtowers (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Control Baseline, +2.5/5/7.5/10/12.5% Hostile Raid Time, +5/10/15/20/25% Stationed Archers Toughness
- Market: +0.5% Carpentries Sell Price
- Needs → bonus: 10 Carpentries → +5% Stationed Archers Damage, +1 Control Baseline

### Scout Camps (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +3/4/5/6/7 Defender Advantage, +5/10/15/20/25% Stationed Skirmishers Toughness, +2.5/5/7.5/10/12.5% Hinterland Taxes
- Market: +0.5% Carpentries Sell Price
- Needs → bonus: 10 Carpentries → +1 Defender Advantage, +0.1 Hinterland Taxes /month

### Toll Gates (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Control Baseline, +5/10/15/20/25% Commerce Taxes
- Market: +0.5% Carpentries Sell Price
- Needs → bonus: 10 Carpentries → +0.1 Commerce Taxes /month

### Militia Musterhouses (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +75/150/225/300/375 garrison; +5/10/15/20/25% Levy Size, +5/10/15/20/25% Stationed Men-at-Arms Toughness
- Market: +0.5% Base Metals Sell Price
- Needs → bonus: 5 Base Metals → +2.5% Garrison Size

### Victualing Depots (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25% Supply Limit, -2/-4/-6/-8/-10% Stationed Men-at-Arms Full Maintenance
- Market: +0.5% Cereals Sell Price
- Needs → bonus: 10 Cereals [without Flesh Alone doctrine] → +5% Levy Reinforcement Rate; 10 Meats [Flesh Alone doctrine] → +5% Levy Reinforcement Rate

### Palisaded Villages (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +3/4/5/6/7 Stationed Men-at-Arms Control, +1/2/3/4/5 Defender Advantage
- Market: +0.5% Wood Sell Price
- Needs → bonus: 10 Wood → +1 Additional fort level

### Marcher Garrisons (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +75/150/225/300/375 garrison; +5/10/15/20/25% Stationed Men-at-Arms Toughness, +2.5/5/7.5/10/12.5% Garrison Size
- Market: +0.5% Base Metals Sell Price
- Needs → bonus: 5 Base Metals → +5% Stationed Men-at-Arms Damage

### Stone Redoubts (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +1/2/3/4/5 Additional fort level, +3/6/9/12/15% Stationed Men-at-Arms Control, +2.5/5/7.5/10/12.5% Siege Phase Time
- Market: +0.5% Stone Sell Price
- Needs → bonus: 10 Stone → +2.5% Siege Phase Time, +2.5% Garrison Size

## Walls District

General Building Effects; Main source of County Control; Increases Fort Level; Only available in the County Capital

can be replaced by another district. Requires: not tribal holding; innovation Earthworks; is county capital.

### Walls District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Earthworks. L2: innovation Battlements; holding main building level 2+. L3: innovation Hoardings; holding main building level 3+. L4: innovation Machicolations; holding main building level 4+
- Barony/county: +40/55/70/85 levies, +75/150/225/300 garrison; +1/2/3/4 Building slots for host district, +10/30/30/50 Settlement Size Baseline, +1/2/3/4 Additional fort level, +10/20/25/30 Control Baseline, +2/3/4/6 Defender Advantage; [Castle Keepers tradition] +1 Building slots for host district; [Stalwart Defenders tradition] +1 Building slots for host district

### Gatehouses (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5 Control Baseline, +0.5/1/1.5/2/2.5 Plague Resistance, +2/4/6/8/10% Urban Taxes
- Market: +0.5% Base Metals Sell Price, +0.5% Carpentries Sell Price
- Needs → bonus: 5 Base Metals → +5 Control Baseline; 10 Carpentries → +5 Control Baseline

### Borghi (5 levels)

- Available if: culture has Contado tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +20/40/60/80/100 Settlement Size Baseline, +0.2/0.4/0.6/0.8/1 Commerce Taxes /month, +–/–/0.3/0.4/0.5 Urban Taxes /month
- Market: [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine] +0.5% Meats Sell Price
- Needs → bonus: 10 Meats [without Vegetarians tradition & without Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine] → +0.02 Growth towards Size Baseline /month

### Moats (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +2/5/7.5/10/12.5% Siege Phase Time, +3/4/5/6/7 Defender Advantage, +2/4/6/8/10% Stationed Men-at-Arms Control

### Ramparts (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +75/150/225/300/375 garrison; +1/2/3/4/5 Fort level
- Market: +0.5% Wood Sell Price
- Needs → bonus: 10 Wood → +10% Siege Phase Time

### City Watch (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +75/150/225/300/375 garrison; +1/2/3/4/5 Stationed Skirmishers Control, +1/2/3/4/5 Stationed Heavy Infantry Control, +1/2/3/4/5 Stationed Spearmen Control
- Market: [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5% Leather Sell Price; [Nothing of the Slain doctrine] +0.5% Textiles Sell Price; [without Flesh Alone doctrine] +0.5% Cereals Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine] +0.5% Meats Sell Price
- Needs → bonus: 10 Leather [without Nothing of the Slain doctrine] → +5 Control Baseline; 10 Textiles [Nothing of the Slain doctrine] → +5 Control Baseline; 10 Cereals [without Flesh Alone doctrine] → -2% Stationed Men-at-Arms Reduced Maintenance; 10 Meats [Flesh Alone doctrine] → -2% Stationed Men-at-Arms Reduced Maintenance; 10 Meats [without Vegetarians tradition & without Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine] → +2.5% Garrison Size

### Outer Walls (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/1/2/2/3 Fort level, +10/20/30/40/50% Hostile Raid Time, +10/20/30/40/50 Settlement Size Baseline
- Market: +0.5% Stone Sell Price
- Needs → bonus: 10 Stone → +1 Stationed Archers Control

### Wall Wardens' Office (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +2/4/6/8/10% Siege Phase Time, +0.025/0.05/0.075/0.1/0.125 Growth towards Control Baseline /month, +100/200/300/400/500 Supply Limit, +2.5/5/7.5/10/12.5% Garrison Size
- Market: +0.5% Carpentries Sell Price, +0.5% Stone Sell Price
- Needs → bonus: 10 Carpentries [without Stone Forts innovation] → +2% Siege Phase Time; 10 Stone [Stone Forts innovation] → +2% Siege Phase Time

### Ceremony Office (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline, +1/2/3/4/5 Stationed Heavy Cavalry Control, +1/2/3/4/5 Stationed Archer Cavalry Control, +1/2/3/4/5 Stationed Camel Cavalry Control, +1/2/3/4/5 Stationed Elephant Cavalry Control, +1/2/3/4/5 Stationed Light Cavalry Control
- Market: +0.5% Jewelry Sell Price; [without Natural Primitivism tenet or Nothing of the Slain doctrine] +0.5% Clothes Sell Price; [Nothing of the Slain doctrine] +0.5% Textiles Sell Price
- Needs → bonus: 10 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine] → +1 Stationed Heavy Cavalry Control, +1 Stationed Archer Cavalry Control, +1 Stationed Camel Cavalry Control, +1 Stationed Elephant Cavalry Control, +1 Stationed Light Cavalry Control; 10 Textiles [Nothing of the Slain doctrine] → +1 Stationed Heavy Cavalry Control, +1 Stationed Archer Cavalry Control, +1 Stationed Camel Cavalry Control, +1 Stationed Elephant Cavalry Control, +1 Stationed Light Cavalry Control; 5 Jewelry → +5 Control Baseline

### Bulwarks (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4; building gunpowder
- Barony/county: +1/2/3/4/6 Fort level, +1/2/3/4/5 Stationed Handgunner Control
- Market: +0.5% Copper Sell Price, +0.5% Stone Sell Price
- Needs → bonus: 5 Copper → -0.02 Stationed Handgunner Reduced Maintenance, -0.02 Stationed Handgunner Full Maintenance, -0.02 Stationed Siege Weapon Reduced Maintenance, -0.02 Stationed Siege Weapon Full Maintenance; 10 Stone → +2.5% Siege Phase Time

## Military District

General Building Effects; Provides Levies; Strengthens Stationed Men-at-Arms; Stronger effects if supplied with Base Metals, Horses, and Leather; Only available in the County Capital

can be replaced by another district. Requires: is county capital.

### Military District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Barracks. L2: innovation Household Soldiers; holding main building level 2+. L3: innovation Men-at-Arms; holding main building level 3+. L4: innovation Standing Armies; holding main building level 4+
- Active only while: is county capital
- Barony/county: +75/125/175/225 levies; +10/30/30/30 Settlement Size Baseline, +1/2/3/4 Building slots for host district, +0.1/0.2/0.3/0.4 Civic Taxes /month; +2.5/5/7.5/10% Stationed Men-at-Arms Damage, +2.5/5/7.5/10% Stationed Men-at-Arms Toughness
- Market: [Dravidian pillar or Magyar pillar] +0.5% Horses Sell Price; [Chinese pillar] +0.5% Horses Sell Price
- Needs → bonus: 10 Horses [Dravidian pillar or Magyar pillar] → +3% Stationed Light Cavalry Damage, +3% Stationed Light Cavalry Toughness, +3% Stationed Heavy Cavalry Damage, +3% Stationed Heavy Cavalry Toughness; 5 Horses [Chinese pillar] → +3% Stationed Light Cavalry Damage, +3% Stationed Light Cavalry Toughness, +3% Stationed Heavy Cavalry Damage, +3% Stationed Heavy Cavalry Toughness

### Mustering Grounds (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: is county capital
- Barony/county: +75/125/175/225/275 levies; +5/10/15/20/25% Levy Size, +5/10/15/20/25% Levy Reinforcement Rate, +200/400/600/800/1000 Supply Limit, +5/10/15/20/25% Stationed Spearmen Damage, +5/10/15/20/25% Stationed Spearmen Toughness; [Strength in Numbers tradition] +2.5/5/7.5/10/12.5% Levy Size
- Market: +0.5% Iron Sell Price, +0.5% Carpentries Sell Price
- Needs → bonus: 5 Iron → +5% Levy Size, +0.1 Civic Taxes /month; 10 Carpentries → +2% Stationed Spearmen Damage

### Regimental Fort (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Active only while: is county capital
- Barony/county: +1/2/3/4/5 Stationed Men-at-Arms Control
- Market: +0.5% Precious Metals Sell Price, +0.5% Stone Sell Price
- Needs → bonus: 5 Precious Metals → +0.2 Civic Taxes /month; 10 Stone → +1 Stationed Men-at-Arms Control

### Jungle Fort (5 levels)

- Available if: culture has Jungle Warriors tradition; terrain Jungle
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: is county capital
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; +2/4/6/8/10% Stationed Skirmishers Toughness, +2/4/6/8/10% Stationed Archers Toughness, +2/4/6/8/10% Stationed Elephant Cavalry Toughness
- Needs → bonus: 5 Base Metals → +2% Stationed Men-at-Arms Damage; 10 Stone → +1 Stationed Men-at-Arms Control

### Militia Camps (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: is county capital
- Barony/county: +40/55/70/85/100 levies; [Upland Skirmishing tradition & Hills] +1/2/3/4/5 Defender Advantage, +2.5/5/7.5/10/12.5% Levy Size; +5/10/15/20/25% Levy Reinforcement Rate, +15/20/25/30/35% Stationed Skirmishers Pursuit, +5/10/15/20/25% Stationed Skirmishers Damage, +–/–/25/30/35% Stationed Skirmishers Screen; [Adaptive Skirmishers tradition] +2.5/5/7.5/10/12.5% Stationed Skirmishers Damage, +2.5/5/7.5/10/12.5% Stationed Skirmishers Toughness
- Market: +0.5% Base Metals Sell Price
- Needs → bonus: 5 Base Metals → +2% Stationed Skirmishers Toughness

### Archery Ranges (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3; (innovation Advanced Bowmaking OR era Late Medieval or later). L4-5: district level 4; (innovation Advanced Bowmaking OR era Late Medieval or later)
- Active only while: is county capital
- Barony/county: +40/55/70/85/100 levies; +5/10/15/20/25% Stationed Archers Damage, +15/20/25/30/35% Stationed Archers Pursuit, +–/–/25/30/35% Stationed Archers Screen; [Formation Fighting Experts tradition] +2.5/5/7.5/10/12.5% Stationed Archers Damage, +2.5/5/7.5/10/12.5% Stationed Archers Toughness
- Market: +0.5% Base Metals Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5% Leather Sell Price
- Needs → bonus: 5 Base Metals → +2% Stationed Archers Damage; 10 Leather [without Nothing of the Slain doctrine] → +2% Stationed Archers Toughness; 10 Fabric [Nothing of the Slain doctrine] → +2% Stationed Archers Toughness

### Light Cavalry Stables (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: is county capital
- Barony/county: +5/10/15/20/25% Stationed Light Cavalry Damage, +5/10/15/20/25% Stationed Light Cavalry Toughness, +–/–/25/30/35% Stationed Light Cavalry Screen; [Horse Breeders tradition] +2.5/5/7.5/10/12.5% Stationed Light Cavalry Damage, +2.5/5/7.5/10/12.5% Stationed Light Cavalry Toughness
- Holder: +2/3.5/5/6.5/8% Army Movement Speed, +2/3.5/5/6.5/8% Travel Speed, +–/–/2/4/6% Knight Effectiveness
- Market: +0.5% Horses Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5% Leather Sell Price
- Needs → bonus: 10 Horses → +2% Stationed Light Cavalry Pursuit; 10 Leather [without Nothing of the Slain doctrine] → +2% Stationed Light Cavalry Toughness; 10 Hemp [Nothing of the Slain doctrine] → +2% Stationed Light Cavalry Toughness

### Horse Archer Paddocks (5 levels)

- Available if: if building Tribal Hold or higher: culture has Horse Lords tradition or Devoted Horsemanship tradition; otherwise: (terrain Steppe OR culture has Horse Lords tradition or Devoted Horsemanship tradition)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: is county capital
- Barony/county: +5/10/15/20/25% Stationed Archer Cavalry Damage, +5/10/15/20/25% Stationed Archer Cavalry Toughness, +–/–/25/30/35% Stationed Archer Cavalry Screen; [Horse Breeders tradition] +2.5/5/7.5/10/12.5% Stationed Archer Cavalry Damage, +2.5/5/7.5/10/12.5% Stationed Archer Cavalry Toughness
- Holder: +2/4/6/8/10% Army Movement Speed, +2/4/6/8/10% Movement Speed over land while Raiding
- Market: +0.5% Horses Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5% Leather Sell Price
- Needs → bonus: 10 Horses → +2% Stationed Archer Cavalry Damage; 10 Leather [without Nothing of the Slain doctrine] → +2% Stationed Archer Cavalry Pursuit; 10 Hemp [Nothing of the Slain doctrine] → +2% Stationed Archer Cavalry Pursuit

### Armorer (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: is county capital
- Barony/county: +5/10/15/20/25% Stationed Heavy Infantry Damage, +5/10/15/20/25% Stationed Heavy Infantry Toughness, +–/–/25/30/35% Stationed Heavy Infantry Pursuit; [Metalworkers tradition] +2.5/5/7.5/10/12.5% Stationed Heavy Infantry Damage, +2.5/5/7.5/10/12.5% Stationed Heavy Infantry Toughness
- Market: +0.5% Iron Sell Price, +0.5% Base Metals Sell Price
- Needs → bonus: 5 Iron → +2% Stationed Heavy Infantry Damage; 5 Base Metals → +2% Stationed Heavy Infantry Toughness

### Heavy Cavalry Compound (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: is county capital
- Barony/county: +5/10/15/20/25% Stationed Heavy Cavalry Damage, +5/10/15/20/25% Stationed Heavy Cavalry Toughness, +–/–/25/30/35% Stationed Heavy Cavalry Screen; [Horse Breeders tradition] +2.5/5/7.5/10/12.5% Stationed Heavy Cavalry Damage, +2.5/5/7.5/10/12.5% Stationed Heavy Cavalry Toughness
- Market: +0.5% Iron Sell Price, +0.5% Horses Sell Price
- Needs → bonus: 5 Iron → +2% Stationed Heavy Cavalry Toughness; 10 Horses → +2% Stationed Heavy Cavalry Pursuit

### Military Infirmaries (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Active only while: is county capital
- Barony/county: +5/10/15/20/25% Levy Reinforcement Rate, +5/10/15/20/25% Stationed Men-at-Arms Reinforcement Rate; [Reverence for Veterans tradition] +2/2/4/4/6 Popular Opinion Baseline
- Market: +0.5% Medicaments Sell Price
- Needs → bonus: 10 Medicaments → +5% Stationed Men-at-Arms Reinforcement Rate; 5 Jewelry [Reverence for Veterans tradition] → +2/2/4/4/6 Popular Opinion Baseline

### Gunsmiths (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4; building gunpowder
- Active only while: is county capital
- Barony/county: +5/10/15/20/25% Stationed Handgunner Damage, +5/10/15/20/25% Stationed Handgunner Toughness, +–/–/25/30/35% Stationed Handgunner Screen
- Market: +0.5% Copper Sell Price
- Needs → bonus: 5 Copper → +2% Stationed Handgunner Pursuit

### Elephantry Barracks (5 levels)

- Available if: innovation Elephantry
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: is county capital
- Barony/county: [Lords of the Elephant tradition] +1/2/3/4/5 Popular Opinion Baseline, +0.2/0.4/0.6/0.8/1 Religious Taxes /month; +5/10/15/20/25% Stationed Elephant Cavalry Damage, +5/10/15/20/25% Stationed Elephant Cavalry Toughness, +–/–/25/30/35% Stationed Elephant Cavalry Screen
- Needs → bonus: 5 Ivory → +2% Stationed Elephant Cavalry Toughness; 10 Leather [without Nothing of the Slain doctrine] → +2% Stationed Elephant Cavalry Pursuit; 10 Fabric [Nothing of the Slain doctrine] → +2% Stationed Elephant Cavalry Pursuit

### Camelry Compound (5 levels)

- Available if: innovation War Camels
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: is county capital
- Barony/county: [Desert Travelers tradition] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; +5/10/15/20/25% Stationed Camel Cavalry Damage, +5/10/15/20/25% Stationed Camel Cavalry Toughness, +–/–/25/30/35% Stationed Camel Cavalry Screen
- Holder: +–/–/2/4/6% Knight Effectiveness
- Needs → bonus: 10 Leather [without Nothing of the Slain doctrine] → +2% Stationed Camel Cavalry Pursuit; 10 Hemp [Nothing of the Slain doctrine] → +2% Stationed Camel Cavalry Pursuit

### Workers' Camps (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: innovation Onager. L2: district level 2; innovation Onager. L3: district level 3; innovation Onager. L4-5: district level 4; innovation Onager
- Active only while: is county capital
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Mining Taxes /month; +0.05/0.15/0.25/0.35/0.4 Stationed Men-at-Arms Siege Progress, +2.5/5/7.5/10/12.5% Stationed Men-at-Arms Siege Progress
- Market: +0.5% Cereals Sell Price
- Needs → bonus: 10 Cereals [without Flesh Alone doctrine] → +2.5% Stationed Men-at-Arms Siege Progress; 10 Meats [Flesh Alone doctrine] → +2.5% Stationed Men-at-Arms Siege Progress

### Siegecraft Academies (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3; innovation Mangonels. L4-5: district level 4; innovation Mangonels
- Active only while: is county capital
- Barony/county: -0.025/-0.05/-0.075/-0.1/-0.125 Stationed Siege Weapon Reduced Maintenance, +10/20/30/40/45% Stationed Siege Weapon Siege Progress
- Market: +0.5% Carpentries Sell Price
- Needs → bonus: 10 Carpentries → -0.02 Stationed Siege Weapon Reduced Maintenance

### Powder Mills (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3; building gunpowder. L4-5: district level 4; building gunpowder
- Active only while: is county capital
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; +10/10/10/15/20% Stationed Handgunner Siege Progress, +2.5/15/27.5/40/42.5% Stationed Handgunner Damage, +2.5/15/27.5/40/42.5% Stationed Handgunner Toughness
- Market: +0.5% Wood Sell Price
- Needs → bonus: 10 Wood → +5% Stationed Handgunner Siege Progress, +2.5% Stationed Handgunner Damage, +2.5% Stationed Handgunner Toughness

### Surveyor's Hall (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4; innovation Trebuchet
- Active only while: is county capital
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Mining Taxes /month
- Holder: -2.5/-5/-7.5/-10/-12.5% Siege Phase Time
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Books & Paper → -1% Siege Phase Time

## Bureaucratic District

General Building Effects; Increases Prestige, Taxes, and Control in the entire Realm; Provides Civic Taxes; Provides County Control; Only available in Kingdom Realm Capitals

can be replaced by another district. Requires: bureaucratic district; The holder has an Administrative Government, or this Barony's Culture has discovered the Ledger Innovation.

### Bureaucratic District (4 levels)

- Cost: 100/200/400/600 Gold
- Build days: 180/240/300/360
- Requires: L1: holder highest held title tier >= kingdom; The holder has an Administrative Government, or this Barony's Culture has discovered the Ledger Innovation; province size level >= 3. L2: holder highest held title tier >= kingdom; innovation Magistrates; province size level >= 3; holding main building level 2+. L3: holder highest held title tier >= kingdom; innovation Merchant Law; province size level >= 3; holding main building level 3+. L4: holder highest held title tier >= kingdom; innovation Court Officials; province size level >= 3; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +50/70/80/100 Settlement Size Baseline, +10/15/30/35 Control Baseline; [Scholar Officials tradition] +1 Building slots for host district
- Holder: +2.5/5/10/15% Vassal Tax Contribution
- Needs → bonus: 10 Books & Paper [government has influence] → +1% Monthly Influence

### City Archive (5 levels)

- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25 Control Baseline
- Holder: +5/10/15/20/25% Governor Trait Experience Gain
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Books & Paper → +0.2 Civic Taxes /month

### State Mint (5 levels)

- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: mint building unlock early medieval; No other mint exists in the Province: only one Mint (in the Mining District) or State Mint (in the Bureaucratic District) can be built. L2: district level 2; No other mint exists in the Province: only one Mint (in the Mining District) or State Mint (in the Bureaucratic District) can be built. L3: district level 3; No other mint exists in the Province: only one Mint (in the Mining District) or State Mint (in the Bureaucratic District) can be built. L4-5: district level 4; No other mint exists in the Province: only one Mint (in the Mining District) or State Mint (in the Bureaucratic District) can be built
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.5% Copper Sell Price, +0.5% Silver Sell Price, +0.5% Gold Sell Price
- Needs → bonus: 5 Copper → -1% Stationed Men-at-Arms Reduced Maintenance; 5 Silver → +0.1 Civic Taxes /month, -1% Stationed Men-at-Arms Full Maintenance; 5 Gold → +0.2 Civic Taxes /month

### Postmasters' Office (5 levels)

- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +2.5/5/7.5/10/12.5% Civic Taxes, +0.025 Growth towards Control Baseline /month
- Market: +0.5% Horses Sell Price, +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Horses → +0.025 Growth towards Control Baseline /month; 10 Books & Paper → +1% Civic Taxes

### Census Register (5 levels)

- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L3: district level 3. L4-5: district level 4
- Holder: +4/8/12/16/20% Agricultural Taxes, +4/8/12/16/20% Hinterland Taxes, +2.5/5/7.5/10/12.5% Levy Size
- Market: +0.5% Books & Paper Sell Price, +0.5% Copper Sell Price
- Needs → bonus: 10 Books & Paper → +1% Agricultural Taxes, +1% Hinterland Taxes; 5 Copper → +1% Levy Size

### Printing Press (5 levels)

- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2; innovation Court Officials. L3: district level 3; innovation Court Officials. L4: district level 4; innovation Court Officials. L5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Civic Taxes /month
- Holder: +1/2/3/4/5% Monthly Influence, +1/2/3/4/5% Cultural head fascination mult
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Books & Paper → +0.2 Civic Taxes /month, +1% Cultural head fascination mult

### Court of Law (5 levels)

- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: No other court of law exists in the Province: only one Court of Law (in the Bureaucratic District or the Guild District) can be built. L3: district level 3; No other court of law exists in the Province: only one Court of Law (in the Bureaucratic District or the Guild District) can be built. L4-5: district level 4; No other court of law exists in the Province: only one Court of Law (in the Bureaucratic District or the Guild District) can be built
- Barony/county: [Equitable tradition] +1/2/3/4/5 Popular Opinion Baseline; [Roman Law tradition] +2/4/6/8/10 Popular Opinion Baseline
- Holder: +4/8/12/16/20% Civic Taxes, +2/4/6/8/10 Control Baseline
- Market: +0.5% Precious Metals Sell Price
- Needs → bonus: 5 Precious Metals → +0.2 Civic Taxes /month

### Notary Office (5 levels)

- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2; No other notary office exists in the Province: only one Notary Office (in the Bureaucratic District or the Guild District) can be built. L3: district level 3; No other notary office exists in the Province: only one Notary Office (in the Bureaucratic District or the Guild District) can be built. L4-5: district level 4; No other notary office exists in the Province: only one Notary Office (in the Bureaucratic District or the Guild District) can be built
- Barony/county: +5/7.5/10/12.5/15% Artisan Taxes, +5/10/15/20/25 Control Baseline; [Roman Law tradition] +2/4/6/8/10 Popular Opinion Baseline
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Books & Paper → +1% Artisan Taxes

### Diwan al-Zimam (5 levels)

- Available if: is clan government
- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Holder: +2.5/5/7.5/10/12.5% Civic Taxes
- Market: +0.5% Books & Paper Sell Price, +0.5% Luxury Items Sell Price
- Needs → bonus: 10 Books & Paper → +1% Civic Taxes; 5 Luxury Items → +1 Powerful Vassal Opinion

### Administrative Palace (5 levels)

- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +0.4/0.7/1/1.3/1.6 Civic Taxes /month, +2.5/5/7.5/10/12.5% Urban Taxes
- Holder: [government is administrative] +1/2/3/4/5% Governor Efficiency in the Realm
- Market: +0.5% Luxury Items Sell Price, +0.5% Precious Metals Sell Price, +0.5% Books & Paper Sell Price
- Needs → bonus: 5 Luxury Items → +5 Settlement Size Baseline; 5 Precious Metals → +5 Control Baseline; 10 Books & Paper → +0.025 Growth towards Control Baseline /month

### Capital Magistracy (5 levels)

- Available if: is administrative government
- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: is independent ruler. L2: district level 2; is independent ruler. L3: district level 3; is independent ruler. L4-5: district level 4; is independent ruler
- Active only while: is administrative government; is independent ruler
- Barony/county: +0.2/0.4/0.6/0.8/1 Civic Taxes /month, +5/10/15/20/25 Settlement Size Baseline
- Holder: +1/2/3/4/5% Monthly Prestige per Court Position, +2/4/6/8/10% Monthly Domicile Influence, +2.5/5/7.5/10/12.5% Civic Taxes, +1 Stewardship per Level of Influence (from L4)
- Market: +0.5% Books & Paper Sell Price, +0.5% Luxury Items Sell Price
- Needs → bonus: 10 Books & Paper → +0.2 Civic Taxes /month; 5 Luxury Items [government has influence] → +1% Monthly Domicile Influence

### College of Arms (5 levels)

- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L3: district level 3. L4-5: district level 4
- Holder: +2.5/5/7.5/10/12.5% Vassal Tax Contribution
- Market: +0.5% Luxury Items Sell Price
- Needs → bonus: 5 Luxury Items [government has influence] → +1% Monthly Influence, +1 Powerful Vassal Opinion

### Family Lineage Archive (5 levels)

- Available if: culture has Mystical Ancestors tradition
- Cost: 60/120/240/480/960 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +1/2/3/4/5% Monthly Renown
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Books & Paper → +2 Popular Opinion Baseline

## Royal Household

General Building Effects; Provides bonuses to Activities; Provides Civic Taxes; Increases Settlement Size; Relies on Merchant imports for its Luxury Needs; Only available in Kingdom Realm Capitals

can be replaced by another district. Requires: household district.

### Royal Household (4 levels)

- Cost: 75/150/300/450 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Plenary Assemblies. L2: innovation Royal Prerogative; holding main building level 2+. L3: innovation Heraldry; holding main building level 3+. L4: innovation Noblesse Oblige; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +30/50/60/80 Settlement Size Baseline, +0.1/0.2/0.3/0.4 Civic Taxes /month; [Astute Diplomats tradition] +1 Building slots for host district; +5/10/15/20% Civic Taxes
- Holder: +0.1/0.2/0.3/0.4 Prestige /month
- Market: +0.5% Jewelry Sell Price, +0.5% Alcohol Sell Price; [Baltic pillar or Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or 16 others] +0.5% Furs Sell Price; [Arabic pillar or Austronesian pillar or Burman pillar or Eastern Roman pillar or 16 others] +0.5% Silk Sell Price; [Akan pillar or Berber pillar or Central African pillar or East African pillar or 15 others] +0.5% Textiles Sell Price
- Needs → bonus: 5 Furs [Baltic pillar or Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or 16 others & without Nothing of the Slain doctrine] → +0.01 Prosperity growth /month; 5 Silk [Arabic pillar or Austronesian pillar or Burman pillar or Eastern Roman pillar or 16 others] → +0.01 Prosperity growth /month; 5 Textiles [Akan pillar or Berber pillar or Central African pillar or East African pillar or 15 others] → +0.01 Prosperity growth /month; 5 Jewelry [without Asceticism tenet] → +0.05 Monthly legitimacy add /month; 2 Jewelry [Asceticism tenet] → +0.05 Monthly legitimacy add /month; 10 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.02 Prestige /month; 5 Luxury Consumables [Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.02 Prestige /month

### Great Hall & Kitchens (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month
- Holder: +0.05/0.1/0.15/0.2/0.25 Prestige /month, +1/2/2/3/3 Court grandeur baseline add, +2/4/6/8/10% Stress Loss, +1/2/3/4/5 Minor Landholder Vassal Opinion
- Market: +1% Spices Sell Price, +1% Sugar Sell Price; [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] +1.5% Olive Oil Sell Price; [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] +1.5% Tea Sell Price; [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] +1.5% Fruit Sell Price; [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] +1.5% Honey Sell Price; [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] +1.5% Cheese Sell Price
- Needs → bonus: 10 Olive Oil [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] → +1 Councillor Opinion; 10 Tea [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] → +1 Councillor Opinion; 10 Fruit [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] → +1 Councillor Opinion; 10 Honey [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] → +1 Councillor Opinion; 10 Cheese [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] → +1 Councillor Opinion; 5 Spices/Sugar [without Asceticism tenet] → +0.02 Prestige /month; 2 Spices/Sugar [Asceticism tenet] → +0.02 Prestige /month

### Royal Sanctuary (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +3/6/9/12/15 Popular Opinion Baseline, +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month
- Holder: +0.1/0.2/0.3/0.4/0.5 Piety /month
- Market: +1% Incense Sell Price, +1% Precious Stones Sell Price, +1% Books & Paper Sell Price
- Needs → bonus: 10 Incense → +0.05 Piety /month, +1 Zealot Vassal Opinion; 5 Precious Stones [without Asceticism tenet] → +2 Popular Opinion Baseline; 2 Precious Stones [Asceticism tenet] → +2 Popular Opinion Baseline; 10 Books & Paper → +1 Realm Priest Opinion

### Royal Stables (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +0.2/0.3/0.4/0.5/0.6 Civic Taxes /month, +1/2/3/4/5 Stationed Heavy Cavalry Control, +1/2/3/4/5 Stationed Light Cavalry Control; [Elephantry innovation] +2/4/6/8/10% Stationed Elephant Cavalry Damage; [Horse Lords tradition or Devoted Horsemanship tradition] +1/2/3/4/5 Stationed Archer Cavalry Control; [War Camels innovation] +1/2/3/4/5 Stationed Camel Cavalry Control
- Holder: +1/2/2/3/3 Court grandeur baseline add, +2/4/6/8/10% Travel Speed, +1/2/3/4/5 Travel Safety, +1/2/3/4/5% Stress Loss; [Elephantry innovation] +1/1/2/2/3 Elephant Cavalry Control
- Market: [Elephantry innovation] +1% Ivory Sell Price; +1% Horses Sell Price, +1% Cereals Sell Price, +1% Leather Sell Price
- Needs → bonus: 10 Horses → +2% Stationed Light Cavalry Damage, +2% Stationed Heavy Cavalry Damage; 10 Cereals → -0.02 Stationed Light Cavalry Reduced Maintenance, -0.02 Stationed Heavy Cavalry Reduced Maintenance; 10 Leather → +2% Stationed Light Cavalry Toughness, +2% Stationed Heavy Cavalry Toughness; 5 Ivory [without Asceticism tenet & Elephantry innovation] → +2% Stationed Elephant Cavalry Toughness; 2 Ivory [Asceticism tenet & Elephantry innovation] → +2% Stationed Elephant Cavalry Toughness

### Knights' Hall (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: innovation Knighthood. L2: district level 2; innovation Knighthood. L3: district level 3; innovation Standing Armies. L4-5: district level 4; innovation Standing Armies
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month; [Chivalry tradition] +1/2/3/4/5 Popular Opinion Baseline
- Holder: +2/4/6/8/10% Knight Effectiveness, +1/1/2/2/3 Number of Knights, +2/4/6/8/10% Monthly Focused Martial Lifestyle Experience, +1/2/3/4/5 Belligerent Vassal Opinion; [Eastern Roman pillar] +1/2/3/4/5 Different Culture Opinion; [Futuwaa tradition or Druzhina tradition or Garuda Warriors tradition or Chanson de Geste tradition or 2 others] +0.1/0.2/0.3/0.4/0.5% Knight Effectiveness per Prowess Skill
- Market: [Eastern Roman pillar] +1% Silk Sell Price; +1% Leather Sell Price, +1% Horses Sell Price, +1% Iron Sell Price
- Needs → bonus: 10 Leather [without Nothing of the Slain doctrine & without Eastern Roman pillar] → +1% Knight Effectiveness; 10 Fabric [Nothing of the Slain doctrine & without Eastern Roman pillar] → +1% Knight Effectiveness; 5 Silk [without Asceticism tenet & Eastern Roman pillar] → +1% Knight Effectiveness; 2 Silk [Asceticism tenet & Eastern Roman pillar] → +1% Knight Effectiveness; 10 Horses → -0.02 Stationed Heavy Cavalry Reduced Maintenance; 5 Iron → +1% Knight Effectiveness

### Court Workshops (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +0.02/0.04/0.06/0.08/0.1 Prosperity growth /month, +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month
- Holder: +0.05/0.1/0.15/0.2/0.25 Prestige /month, -3/-6/-9/-12/-15% Artifact Decay Reduction, +1/2/3/4/5 Parochial Vassal Opinion, +2/4/6/8/10% Monthly Focused Stewardship Lifestyle Experience
- Market: +1% Fabric Sell Price, +1% Precious Metals Sell Price
- Needs → bonus: 10 Fabric → +10 Textiles Production, +0.125 Artisan Taxes /month; 5 Precious Metals → +5 Jewelry Production, +0.125 Artisan Taxes /month

### Royal Wardrobe (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month
- Holder: +1/2/2/3/3 Court grandeur baseline add, +0.01/0.02/0.03/0.04/0.05 Prestige per Court Position /month
- Market: +1% Clothes Sell Price, +1% Dyes Sell Price
- Needs → bonus: 10 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine] → +0.2 Civic Taxes /month; 10 Dyes → +2 Attraction Opinion, +0.2 Civic Taxes /month; 5 Silk [government has influence] → +2.5% Monthly Influence

### Royal Mausoleum (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month
- Holder: +2/4/6/8/10% Monthly Renown, +2/4/6/8/10% Legitimacy Gain
- Market: +1% Jewelry Sell Price, +1% Incense Sell Price
- Needs → bonus: 5 Jewelry [without Asceticism tenet] → +1% Monthly Renown; 2 Jewelry [Asceticism tenet] → +1% Monthly Renown; 10 Incense → +0.02 Prestige /month

### Palace Library (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month
- Holder: +1/2/2/3/3 Court grandeur baseline add, +0.05/0.1/0.15/0.2/0.25 Prestige /month, +2/4/6/8/10% Monthly Focused Learning Lifestyle Experience; [Chanson de Geste tradition or Refined Poetry tradition or Northern Stories tradition or Enlightened Magnates tradition or 1 others] +2/4/6/8/10% Poet Trait Experience Gain; [Scholar Officials tradition] +2/4/6/8/10% Confucian Education Trait Experience Gain
- Market: +1% Books & Paper Sell Price, +1% Dyes Sell Price, +1% Gold Sell Price
- Needs → bonus: 10 Books & Paper/Dyes → +0.2 Civic Taxes /month; 5 Gold → +5% Books & Paper Production

### Royal Guesthouse (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month
- Holder: +2/4/6/8/10% Vassal Taxes, +1/2/3/4/5 Courtier and Guest Opinion, +2/4/6/8/10% Monthly Focused Diplomacy Lifestyle Experience, +1/2/3/4/5% Monthly Prestige per Legitimacy Level
- Market: +1% Alcohol Sell Price, +1% Luxury Items Sell Price; [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] +1.5% Olive Oil Sell Price; [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] +1.5% Tea Sell Price; [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] +1.5% Fruit Sell Price; [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] +1.5% Honey Sell Price; [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] +1.5% Cheese Sell Price
- Needs → bonus: 10 Olive Oil [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] → +0.02 Prestige /month; 10 Tea [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] → +0.02 Prestige /month; 10 Fruit [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] → +0.02 Prestige /month; 10 Honey [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] → +0.02 Prestige /month; 10 Cheese [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] → +0.02 Prestige /month; 10 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.02 Prestige /month; 5 Luxury Consumables [Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.02 Prestige /month; 5 Luxury Items [without Asceticism tenet] → +1 Courtly Vassal Opinion, +1 Minority Vassal Opinion; 2 Luxury Items [Asceticism tenet] → +1 Courtly Vassal Opinion, +1 Minority Vassal Opinion

### Inner Court (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month
- Holder: +5/7.5/10/12.5/15% Monthly Court Grandeur Change, +2/4/6/8/10% Monthly Focused Intrigue Lifestyle Experience, +2/4/6/8/10% Scheme Secrecy
- Market: +1% Silk Sell Price, +1% Luxury Consumables Sell Price; [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] +1.5% Olive Oil Sell Price; [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] +1.5% Tea Sell Price; [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] +1.5% Fruit Sell Price; [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] +1.5% Honey Sell Price; [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] +1.5% Cheese Sell Price
- Needs → bonus: 10 Olive Oil [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] → +1 Child Opinion; 10 Tea [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] → +1 Child Opinion; 10 Fruit [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] → +1 Child Opinion; 10 Honey [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] → +1 Child Opinion; 10 Cheese [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] → +1 Child Opinion; 5 Silk [without Asceticism tenet] → +1 Courtly Vassal Opinion; 2 Silk [Asceticism tenet] → +1 Courtly Vassal Opinion; 5 Luxury Consumables [without Asceticism tenet] → +2 Spouse Opinion; 2 Luxury Consumables [Asceticism tenet] → +2 Spouse Opinion

### Chapter House (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline
- Holder: +0.01/0.015/0.02/0.025/0.03 Prestige per Knight /month, +1/1/1/2/2 Number of Knights, +0.1% Knight Effectiveness per Prowess Skill, +2/4/6/8/10% Accolade Glory Gain
- Market: +1% Luxury Items Sell Price
- Needs → bonus: 5 Luxury Items [without Asceticism tenet] → +1 Glory Hound Vassal Opinion, +1% Monthly Renown; 2 Luxury Items [Asceticism tenet] → +1 Glory Hound Vassal Opinion, +1% Monthly Renown

## Religious Enclave

General Building Effects; Benefits a growing Holding or early Era Holding; Greatly increases Settlement Size; Provides Popular Opinion; Increases Religious Taxes

Track: urban. Unlocked by: Housing District. can be replaced by another district. Requires: if culture has Civic Religion tradition: (holding Temple OR holding Temple Citadel OR is theocracy government).

### Religious Enclave (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: if not holding Temple and not holding Temple Citadel and not is theocracy government: province size level >= 4. L2: if not culture has Fervent Temple Builders tradition: innovation Monasticism; holding main building level 2+. L3: if culture has Fervent Temple Builders tradition: innovation Monasticism; holding main building level 2+; otherwise: innovation Vaulting; holding main building level 3+. L4: if culture has Fervent Temple Builders tradition: innovation Vaulting; holding main building level 3+; otherwise: innovation Bricks; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +50/70/80/100 Settlement Size Baseline, +5/6/7/8 Popular Opinion Baseline; [Be Fruitful and Multiply tenet] +10/20/30/40 Settlement Size Baseline, +0.02/0.04/0.06/0.08 Growth towards Size Baseline /month; [Esoteric Power tradition] +1 Stationed Skirmishers Control; [Lords of the Elephant tradition] +1 Stationed Elephant Cavalry Control; [Strong Believers tradition] +2.5/5/7.5/10 Popular Opinion Baseline; [Sacred Mountains tradition & Mountains] +1 Building slots for host district; [Sacred Mountains tradition & Desert Mountains] +1 Building slots for host district; [Sacred Groves tradition & Jungle] +1 Building slots for host district; [Sacred Groves tradition & Forest] +1 Building slots for host district; [Sacred Groves tradition & Taiga] +1 Building slots for host district; [Hydraulic Builders tradition & Wetlands] +1 Building slots for host district; [Hydraulic Builders tradition & Terraced Hills] +1 Building slots for host district; [government extra temple district building slot] +1 Building slots for host district; [Control doctrine] -2 Popular Opinion Baseline; +2.5/5/7.5/10 Plague Resistance
- Holder: +0.15/0.3/0.45/0.6 Piety /month; [Charity tenet] +0.05/0.1/0.15/0.2 Piety /month
- Market: [without Transubstantiation tenet or Communion tenet] +0.5% Incense Sell Price; [Legalism tenet] +0.5% Books & Paper Sell Price; [Control doctrine] +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Wine [Transubstantiation tenet or Communion tenet & without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +2 Popular Opinion Baseline; 10 Incense [without Transubstantiation tenet or Communion tenet] → +2 Popular Opinion Baseline; 10 Books & Paper [Legalism tenet] → +5 Control Baseline; 10 Books & Paper [Control doctrine] → +2 Control Baseline; 10 Olive Oil [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others & Alms and Pacification doctrine] → +2 Popular Opinion Baseline; 10 Tea [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others & Alms and Pacification doctrine] → +2 Popular Opinion Baseline; 10 Fruit [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others & Alms and Pacification doctrine] → +2 Popular Opinion Baseline; 10 Honey [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others & Alms and Pacification doctrine] → +2 Popular Opinion Baseline; 10 Cheese [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others & Alms and Pacification doctrine] → +2 Popular Opinion Baseline; 5 Incense [Arabic pillar or Eastern Roman pillar or Chinese pillar or Israelite pillar or 6 others & Recruitment doctrine] → +2.5% Stationed Men-at-Arms Toughness; 5 Gold [Akan pillar or Dravidian pillar or Frankish pillar or Goidelic pillar or 7 others & Recruitment doctrine] → +2.5% Stationed Men-at-Arms Toughness; 5 Silver [Balto-Finnic pillar or Berber pillar or Central Germanic pillar or Hmongic pillar or 13 others & Recruitment doctrine] → +2.5% Stationed Men-at-Arms Toughness; 5 Gems [Burman pillar or Indo-Aryan pillar & Recruitment doctrine] → +2.5% Stationed Men-at-Arms Toughness; 5 Ceramics [Samhanic pillar & Recruitment doctrine] → +2.5% Stationed Men-at-Arms Toughness; 5 Lacquerware [Tai pillar or Ainuic pillar & Recruitment doctrine] → +2.5% Stationed Men-at-Arms Toughness; 5 Amber [Baltic pillar or West Slavic pillar & Recruitment doctrine] → +2.5% Stationed Men-at-Arms Toughness; 5 Copper [Brythonic pillar or Central African pillar or Buyeo pillar or Qiangic pillar or 5 others & Recruitment doctrine] → +2.5% Stationed Men-at-Arms Toughness; 5 Ivory [East African pillar or Phoenician pillar or Nivkh pillar & Recruitment doctrine] → +2.5% Stationed Men-at-Arms Toughness; 5 Spices [Austronesian pillar & Recruitment doctrine] → +2.5% Stationed Men-at-Arms Toughness; 5 Medicaments [Tibetan pillar & Recruitment doctrine] → +2.5% Stationed Men-at-Arms Toughness

### Sacristy (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month, +0.2/0.4/0.6/0.8/1 Religious Taxes /month, +–/–/4/8/12% Religious Taxes
- Market: +0.5/0.75/1/1.25/1.5% Dyes Sell Price, +0.5/0.75/1/1.25/1.5% Books & Paper Sell Price, +0.5/0.75/1/1.25/1.5% Luxury Items Sell Price, +–/–/–/1.25/1.5% Medicaments Sell Price; [Holy Myron tenet] +0.5/0.75/1/1.25/1.5% Olive Oil Sell Price
- Needs → bonus: 10 Olive Oil [Holy Myron tenet] → +0.01 Piety /month; 10 Incense [Divine Liturgy tenet or Holy Myron tenet or Ancestor Worship tenet] → +0.01 Piety /month

### Relic Chapel (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +0.4/0.7/1/1.3/1.6 Religious Taxes /month, +4/8/12/16/20% Religious Taxes
- Needs → bonus: 5 Jewelry → +0.02 Piety /month; 5 Gold [Sun Worship tenet] → +0.02 Prestige /month; 5 Gold [Simony tenet] → +0.2 Religious Taxes /month; 5 Incense [Arabic pillar or Eastern Roman pillar or Chinese pillar or Israelite pillar or 6 others] → +0.2 Religious Taxes /month; 5 Gold [Akan pillar or Dravidian pillar or Frankish pillar or Goidelic pillar or 7 others] → +0.2 Religious Taxes /month; 5 Silver [Balto-Finnic pillar or Berber pillar or Central Germanic pillar or Hmongic pillar or 13 others] → +0.2 Religious Taxes /month; 5 Gems [Burman pillar or Indo-Aryan pillar] → +0.2 Religious Taxes /month; 5 Ceramics [Samhanic pillar] → +0.2 Religious Taxes /month; 5 Lacquerware [Tai pillar or Ainuic pillar] → +0.2 Religious Taxes /month; 5 Amber [Baltic pillar or West Slavic pillar] → +0.2 Religious Taxes /month; 5 Copper [Brythonic pillar or Central African pillar or Buyeo pillar or Qiangic pillar or 5 others] → +0.2 Religious Taxes /month; 5 Ivory [East African pillar or Phoenician pillar or Nivkh pillar] → +0.2 Religious Taxes /month; 5 Spices [Austronesian pillar] → +0.2 Religious Taxes /month; 5 Medicaments [Tibetan pillar] → +0.2 Religious Taxes /month

### Scriptorium (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Religious Taxes /month, +10/15/20/25/30 Books & Paper Production; [Block Printing innovation] +0.02/0.02/0.03/0.03/0.04 Growth towards Control Baseline /month, +0.02/0.02/0.03/0.03/0.04 Prosperity growth /month; [Religious Law tenet] +10 Books & Paper Production; [Scholasticism tenet] +10 Books & Paper Production
- Holder: [Scholasticism tenet] +0.01/0.02/0.03/0.04/0.05 Piety /month
- Market: +0.5% Dyes Sell Price
- Needs → bonus: 10 Dyes → +0.01 Piety /month, +0.1 Monthly legitimacy add /month (from L3)

### Clerical Housing (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +20/30/30/30/50 Settlement Size Baseline
- Market: +0.5% Luxury Items Sell Price; [Arabic pillar or Eastern Roman pillar or Chinese pillar or Israelite pillar or 6 others] +1.5% Incense Sell Price; [Akan pillar or Dravidian pillar or Frankish pillar or Goidelic pillar or 7 others] +1.5% Gold Sell Price; [Balto-Finnic pillar or Berber pillar or Central Germanic pillar or Hmongic pillar or 13 others] +1.5% Silver Sell Price; [Burman pillar or Indo-Aryan pillar] +1.5% Gems Sell Price; [Samhanic pillar] +1.5% Ceramics Sell Price; [Tai pillar or Ainuic pillar] +1.5% Lacquerware Sell Price; [Baltic pillar or West Slavic pillar] +1.5% Amber Sell Price; [Brythonic pillar or Central African pillar or Buyeo pillar or Qiangic pillar or 5 others] +1.5% Copper Sell Price; [East African pillar or Phoenician pillar or Nivkh pillar] +1.5% Ivory Sell Price; [Austronesian pillar] +1.5% Spices Sell Price; [Tibetan pillar] +1.5% Medicaments Sell Price
- Needs → bonus: 5 Luxury Items [without Vows of Poverty tenet] → +0.2 Religious Taxes /month; 2 Luxury Items [Vows of Poverty tenet] → +0.1 Religious Taxes /month; 5 Incense [Arabic pillar or Eastern Roman pillar or Chinese pillar or Israelite pillar or 6 others] → +5 Settlement Size Baseline; 5 Gold [Akan pillar or Dravidian pillar or Frankish pillar or Goidelic pillar or 7 others] → +5 Settlement Size Baseline; 5 Silver [Balto-Finnic pillar or Berber pillar or Central Germanic pillar or Hmongic pillar or 13 others] → +5 Settlement Size Baseline; 5 Gems [Burman pillar or Indo-Aryan pillar] → +5 Settlement Size Baseline; 5 Ceramics [Samhanic pillar] → +5 Settlement Size Baseline; 5 Lacquerware [Tai pillar or Ainuic pillar] → +5 Settlement Size Baseline; 5 Amber [Baltic pillar or West Slavic pillar] → +5 Settlement Size Baseline; 5 Copper [Brythonic pillar or Central African pillar or Buyeo pillar or Qiangic pillar or 5 others] → +5 Settlement Size Baseline; 5 Ivory [East African pillar or Phoenician pillar or Nivkh pillar] → +5 Settlement Size Baseline; 5 Spices [Austronesian pillar] → +5 Settlement Size Baseline; 5 Medicaments [Tibetan pillar] → +5 Settlement Size Baseline; 5 (from L4) Luxury Consumables [without Vows of Poverty tenet] → +0.01 Prosperity growth /month (from L4); 2 (from L4) Luxury Consumables [Vows of Poverty tenet] → +0.005 Prosperity growth /month (from L4)

### Sacred Grove (5 levels)

- Available if: culture has Sacred Groves tradition; (terrain Jungle OR terrain Forest OR terrain Taiga)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Religious Taxes /month, +1 Stationed Men-at-Arms Control
- Market: +0.5% Carpentries Sell Price
- Needs → bonus: 10 Carpentries [Sacred Groves tradition] → +0.01 Piety /month

### Sacred Pool (5 levels)

- Available if: culture has Hydraulic Builders tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline; [government is mandala] +0.05/0.1/0.15/0.2/0.25 Religious Taxes per Level of Devotion /month
- Holder: +0.01/0.02/0.03/0.04/0.05 Piety /month
- Needs → bonus: 10 Carpentries → +0.01 Piety /month

### Sacred Forge (5 levels)

- Available if: (culture has Sorcerous Metallurgy tradition OR rite has Warmongering tenet)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Religious Taxes /month, +1/2/3/4/5 Popular Opinion Baseline
- Needs → bonus: 5 Base Metals → +0.01 Piety /month

### Hospitals (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3; No other hospital exists in the Province: only one Hospitals (in the Religious Enclave or the Guild District) can be built. L4-5: district level 4; No other hospital exists in the Province: only one Hospitals (in the Religious Enclave or the Guild District) can be built
- Barony/county: +10/20/30/40/50 Settlement Size Baseline; [Love Thy Neighbour tenet] +2/4/6/8/10 Plague Resistance; +1/2/3/4/5 Plague Resistance, -2/-4/-6/-8/-10 Epidemic travel danger; [Love Thy Neighbour tenet] -3/-5/-7/-8/-10 Travel Danger
- Market: +0.5% Medicaments Sell Price
- Needs → bonus: 10 Medicaments → +2 Plague Resistance, -1 Epidemic travel danger

### Processional Path (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month, +1/2/3/4/5 Popular Opinion Baseline
- Market: +0.5% Incense Sell Price, +0.5% Honey Sell Price (from L3); [Patron Gods tenet] +0.5% Dyes Sell Price
- Needs → bonus: 10 Incense → +2 Popular Opinion Baseline; 10 Olive Oil [Veneration of Saints tenet] → +0.01 Piety /month; 10 Dyes [Patron Gods tenet] → +1 Popular Opinion Baseline; 10 (from L3) Honey → +2 Control Baseline (from L3)

### Bell Tower (5 levels)

- Available if: faith religion = Christianity
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5% Monthly Control per Settlement Size Level below varies /month
- Needs → bonus: 5 Copper → +1 Control Baseline

### Minaret (5 levels)

- Available if: faith religion = Islam
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5% Monthly Control per Settlement Size Level below varies /month
- Needs → bonus: 10 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine] → +1 Control Baseline; 10 Textiles [Nothing of the Slain doctrine] → +1 Control Baseline

### Temple School (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +0.01/0.02/0.03/0.04/0.05 Piety /month; [Monastic Communities tradition] +5% Monthly Focused Learning Lifestyle Experience, +–/1/1/1/2 Learning; [Warrior Priests tradition or Warrior Monks tradition] +1/1/2/2/3 Prowess, +–/1/1/2/2 Martial
- Market: +0.5% Books & Paper Sell Price; [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] +1.5% Olive Oil Sell Price; [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] +1.5% Tea Sell Price; [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] +1.5% Fruit Sell Price; [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] +1.5% Honey Sell Price; [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] +1.5% Cheese Sell Price
- Needs → bonus: 10 Books & Paper → +0.01 Piety /month; 10 Olive Oil [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] → +10 Settlement Size Baseline; 10 Tea [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] → +10 Settlement Size Baseline; 10 Fruit [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] → +10 Settlement Size Baseline; 10 Honey [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] → +10 Settlement Size Baseline; 10 Cheese [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] → +10 Settlement Size Baseline

### Soup Kitchen (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2; No other soup kitchen exists in the Province: only one Soup Kitchen (in the Religious Enclave or the Guild District) can be built. L3: district level 3; No other soup kitchen exists in the Province: only one Soup Kitchen (in the Religious Enclave or the Guild District) can be built. L4-5: district level 4; No other soup kitchen exists in the Province: only one Soup Kitchen (in the Religious Enclave or the Guild District) can be built
- Barony/county: +–/10/15/20/25 Food Supply
- Holder: +0.01/0.02/0.03/0.04/0.05 Piety /month, +5/–/–/–/– Food Supply
- Needs → bonus: 10 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine] → +1 Popular Opinion Baseline; 10 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine & Charity tenet] → +1 Popular Opinion Baseline; 10 Textiles [Nothing of the Slain doctrine] → +1 Popular Opinion Baseline

### Ecclesiastical Court (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +2/4/6/8/10 Control Baseline; [Equitable tradition] +1/2/3/4/5 Popular Opinion Baseline
- Needs → bonus: 10 Books & Paper → +10% Growth towards Control Baseline

## Religious Community District

General Building Effects; Provides Prosperity; Provides Piety; Increases Religious Taxes; Provides Popular Opinion

Track: rural. Unlocked by: Villages District. can be replaced by another district.

### Religious Community District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L2: if not culture has Fervent Temple Builders tradition: innovation Monasticism; if not culture has Monastic Communities tradition; not culture has Fervent Temple Builders tradition: holding main building level 2+. L3: if culture has Fervent Temple Builders tradition: innovation Monasticism; otherwise: innovation Land Grants; if (culture has Monastic Communities tradition OR culture has Fervent Temple Builders tradition): holding main building level 2+; otherwise: holding main building level 3+. L4: if culture has Fervent Temple Builders tradition: innovation Land Grants; otherwise: innovation Agronomy; if (culture has Monastic Communities tradition OR culture has Fervent Temple Builders tradition): holding main building level 3+; otherwise: holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, -10 Settlement Size Baseline; [Saharan Traders tradition & Oasis] +1 Building slots for host district; [Esoteric Power tradition] +1 Stationed Skirmishers Control; [Warrior Monks tradition] +5/10/15/20% Stationed Spearmen Toughness; [Monastic Communities tradition] +1 Building slots for host district; [To Work Is to Pray tenet] +1 Building slots for host district; [Strong Believers tradition] +2.5/5/7.5/10 Popular Opinion Baseline; [Sacred Mountains tradition & Mountains] +1 Building slots for host district; [Sacred Mountains tradition & Desert Mountains] +1 Building slots for host district; [Sacred Groves tradition & Jungle] +1 Building slots for host district; [Sacred Groves tradition & Forest] +1 Building slots for host district; [Sacred Groves tradition & Taiga] +1 Building slots for host district; [Hydraulic Builders tradition & Wetlands] +1 Building slots for host district; [Hydraulic Builders tradition & Terraced Hills] +1 Building slots for host district; [government gets theocratic building modifiers] +0.2/0.4/0.6/0.8 Religious Taxes /month
- Holder: +0.15/0.3/0.45/0.6 Piety /month; [Charity tenet] +0.05/0.1/0.15/0.2 Piety /month
- Needs → bonus: 5 Wine [Transubstantiation tenet or Communion tenet & without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +1 Popular Opinion Baseline; 5 Incense → +0.01 Piety /month

### Hostelry (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Religious Taxes /month, +0.0025/0.005/0.0075/0.01/0.0125 Prosperity per Settlement Size Level below varies /month; [Vows of Poverty tenet] +1/2/3/4/5 Popular Opinion Baseline; -2/-4/-6/-8/-10 Travel Danger
- Market: +0.5% Comforts Sell Price, +0.5% Luxury Items Sell Price (from L5); [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5% Clothes Sell Price; [Nothing of the Slain doctrine] +0.5% Textiles Sell Price; [Ritual Hospitality tenet] +0.5% Salt Sell Price
- Needs → bonus: 5 Comforts → +0.01 Piety /month, -2 Travel Danger; 5 Comforts [Charity tenet] → +0.01 Piety /month, -2 Travel Danger; 5 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine] → +0.01 Piety /month, -2 Travel Danger; 5 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine & Charity tenet] → +0.01 Piety /month, -2 Travel Danger; 5 Textiles [Nothing of the Slain doctrine] → +0.01 Piety /month, -2 Travel Danger; 5 Salt [Ritual Hospitality tenet] → +0.01 Piety /month; 5 (from L5) Luxury Items [without Vows of Poverty tenet] → +0.2 Religious Taxes /month (from L5); 5 (from L5) Luxury Items [without Vows of Poverty tenet & Charity tenet] → +0.2 Religious Taxes /month (from L5); 2 (from L5) Luxury Items [Vows of Poverty tenet] → +0.1 Religious Taxes /month (from L5)

### Herbal Gardens (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Religious Taxes /month, +15/30/45/60/75 Medicaments Production, +15/30/45/60/75 Fruit Production
- Market: +0.5% Wood Sell Price
- Needs → bonus: 5 Wood → +0.01 Prosperity growth /month

### Scriptorium (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Religious Taxes /month, +10/15/20/25/30 Books & Paper Production; [Block Printing innovation] +0.02/0.02/0.03/0.03/0.04 Growth towards Control Baseline /month, +0.02/0.02/0.03/0.03/0.04 Prosperity growth /month; [Religious Law tenet] +10 Books & Paper Production; [Scholasticism tenet] +10 Books & Paper Production
- Holder: [Scholasticism tenet] +0.01/0.02/0.03/0.04/0.05 Piety /month
- Market: +0.5% Dyes Sell Price
- Needs → bonus: 10 Dyes → +0.01 Piety /month, +0.1 Monthly legitimacy add /month (from L3)

### Home Grange (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.0025/0.005/0.0075/0.01/0.0125 Prosperity per Settlement Size Level below varies /month, +5/10/15/20/25 Food Supply; [Rice potential] +5% Rice Production; [Grain potential] +5% Grain Production; [Millet potential] +5% Millet Production; [Wine potential] +5% Wine Production; [Cattle potential] +5% Cattle Production; [Horses potential] +5% Horses Production
- Holder: [government gets theocratic building modifiers] +4/8/12/16/20% Ecclesiastical Government Vassal Tax Contribution, +4/8/12/16/20% Theocracy Vassal Tax Contribution
- Market: +0.5% Beasts of Burden Sell Price
- Needs → bonus: 5 Beasts of Burden → +0.2 Religious Taxes /month

### Schools (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.0025/0.005/0.0075/0.01/0.0125 Prosperity per Settlement Size Level below varies /month
- Holder: [Monastic Communities tradition] +5% Monthly Focused Learning Lifestyle Experience; [Warrior Priests tradition or Warrior Monks tradition] +1/1/2/2/3 Prowess, +–/1/1/2/2 Martial
- Market: +0.5% Books & Paper Sell Price, +0.5% Honey Sell Price; [Mind Without Mind tenet] +0.5% Tea Sell Price
- Needs → bonus: 5 Books & Paper → +0.01 Prosperity growth /month; 5 Honey → +0.2 Religious Taxes /month; 5 Tea [Mind Without Mind tenet] → +1 Popular Opinion Baseline

### Cemeteries (5 levels)

- Available if: not rite has Sky Burials doctrine
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Religious Taxes /month
- Holder: +0.01/0.02/0.03/0.04/0.05 Piety /month
- Market: +0.5% Stone Sell Price; [Mummification doctrine] +0.5% Medicaments Sell Price, +0.5% Fabric Sell Price; [Filial Piety tenet] +0.5% Ceramics Sell Price, +0.5% Base Metals Sell Price
- Needs → bonus: 5 Stone [without Mummification doctrine] → +0.01 Piety /month; 5 Medicaments [Mummification doctrine] → +0.01 Piety /month; 5 Ceramics [Filial Piety tenet & without Mummification doctrine] → +0.02 Piety /month; 5 Fabric [Mummification doctrine] → +0.02 Piety /month; 5 Base Metals [Filial Piety tenet] → +0.02 Prestige /month

### Water Canal (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 3; (is river province OR is coastal). L3-5: district level 4; (is river province OR is coastal)
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month, +0.2/0.4/0.6/0.8/1 Religious Taxes /month, +15 Fish Production (from L2); [Waterworks innovation] +1/2/3/4/5% Agricultural Taxes; [Wool potential] +5% Wool Production; [Grain potential] +5% Grain Production; [Millet potential] +5% Millet Production; [Rice potential] +5% Rice Production

### Forges & Bloomeries (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 3; (has potential for trade good = Iron OR has potential for trade good = Copper). L3-5: district level 4; (has potential for trade good = Iron OR has potential for trade good = Copper)
- Barony/county: +0.2/0.4/0.6/0.8/1 Religious Taxes /month, +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month; [Iron potential] +5% Iron Production; [Copper potential] +5% Copper Production

### Relic Chapel (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +0.4/0.7/1/1.3/1.6 Religious Taxes /month, +4/8/12/16/20% Religious Taxes
- Needs → bonus: 5 Jewelry → +0.02 Piety /month; 5 Gold [Sun Worship tenet] → +0.02 Prestige /month; 5 Gold [Simony tenet] → +0.2 Religious Taxes /month; 5 Incense [Arabic pillar or Eastern Roman pillar or Chinese pillar or Israelite pillar or 6 others] → +0.2 Religious Taxes /month; 5 Gold [Akan pillar or Dravidian pillar or Frankish pillar or Goidelic pillar or 7 others] → +0.2 Religious Taxes /month; 5 Silver [Balto-Finnic pillar or Berber pillar or Central Germanic pillar or Hmongic pillar or 13 others] → +0.2 Religious Taxes /month; 5 Gems [Burman pillar or Indo-Aryan pillar] → +0.2 Religious Taxes /month; 5 Ceramics [Samhanic pillar] → +0.2 Religious Taxes /month; 5 Lacquerware [Tai pillar or Ainuic pillar] → +0.2 Religious Taxes /month; 5 Amber [Baltic pillar or West Slavic pillar] → +0.2 Religious Taxes /month; 5 Copper [Brythonic pillar or Central African pillar or Buyeo pillar or Qiangic pillar or 5 others] → +0.2 Religious Taxes /month; 5 Ivory [East African pillar or Phoenician pillar or Nivkh pillar] → +0.2 Religious Taxes /month; 5 Spices [Austronesian pillar] → +0.2 Religious Taxes /month; 5 Medicaments [Tibetan pillar] → +0.2 Religious Taxes /month

### Spiritual Endowment (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 3. L3-5: district level 4
- Barony/county: -5/-7.5/-10/-12.5/-15 Settlement Size Baseline
- Holder: +0.05/0.04/0.03/0.02/0.01 Piety /month
- Market: +0.5% Comforts Sell Price, +0.5% Luxury Items Sell Price; [Khachkars tenet] +0.5% Stone Sell Price
- Needs → bonus: 5 Comforts → +1 Popular Opinion Baseline; 5 Luxury Items [without Vows of Poverty tenet] → +0.2 Religious Taxes /month; 2 Luxury Items [Vows of Poverty tenet] → +0.1 Religious Taxes /month; 5 Stone [Khachkars tenet] → -1 Travel Danger

### Temple Archives (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +4/8/12/16/20% Religious Taxes
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 5 Books & Paper → +0.2 Religious Taxes /month

### Sacred Grove (5 levels)

- Available if: culture has Sacred Groves tradition; (terrain Jungle OR terrain Forest OR terrain Taiga)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Religious Taxes /month, +1 Stationed Men-at-Arms Control
- Market: +0.5% Carpentries Sell Price
- Needs → bonus: 10 Carpentries [Sacred Groves tradition] → +0.01 Piety /month

### Infirmary Hall (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: [Love Thy Neighbour tenet] +2/4/6/8/10 Plague Resistance; +1/2/3/4/5 Popular Opinion Baseline, +1/2/3/4/5 Plague Resistance; [Love Thy Neighbour tenet] -3/-5/-7/-8/-10 Travel Danger
- Holder: +0.01/0.02/0.03/0.04/0.05 Piety /month
- Market: +0.5% Medicaments Sell Price
- Needs → bonus: 5 Medicaments → +1 Plague Resistance

### Walled Compound (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Control Baseline
- Market: +0.5% Stone Sell Price
- Needs → bonus: 5 Stone → +1 Additional fort level

### Ribat (5 levels)

- Available if: culture has Desert Ribats tradition; (terrain Desert OR terrain Desert Mountains OR terrain Oasis)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1 Additional fort level; -2/-4/-6/-8/-10 Travel Danger
- Holder: +0.01/0.02/0.03/0.04/0.05 Piety /month
- Market: +0.5% Comforts Sell Price
- Needs → bonus: 10 Comforts → -2% Stationed Men-at-Arms Full Maintenance

## Mandala District

General Building Effects; Provides Piety; Provides Religious Taxes, scaled by Level of Devotion; Increases Fort Level; Relies on Merchant imports for its Needs

can be replaced by another district. Requires: holding Temple Citadel; is mandala government; is county capital.

### Mandala District (4 levels)

- Cost: 75/150/300/450 Gold
- Build days: 180/240/300/360
- Requires: L2: innovation Royal Prerogative; holding main building level 2+. L3: innovation Divine Right; holding main building level 3+. L4: innovation Exotic Regalia; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +10/30/50/80 Settlement Size Baseline, +0.1/0.2/0.3/0.4 Religious Taxes /month, +1/2/3/4 Additional fort level; [Esoteric Power tradition] +1/2/3/4 Stationed Skirmishers Control
- Market: +0.5% Copper Sell Price
- Needs → bonus: 5 Copper → +0.1 Religious Taxes /month

### Temple Viharas (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +2/4/6/8/10 Popular Opinion Baseline
- Holder: +0.1/0.2/0.3/0.4/0.5 Piety /month
- Market: +0.5% Comforts Sell Price, +0.5% Incense Sell Price
- Needs → bonus: 10 Comforts → +0.1 Religious Taxes /month; 10 Incense → +0.05 Piety /month

### Audience Pavilions (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Holder: +2.5/5/7.5/10/12.5% Tributary Piety contributions
- Market: +0.5% Luxury Items Sell Price, +0.5% Luxury Consumables Sell Price
- Needs → bonus: 5 Luxury Items [without Asceticism tenet] → +2% Vassal Piety Contribution; 2 Luxury Items [Asceticism tenet] → +1% Vassal Piety Contribution; 5 Luxury Consumables [without Asceticism tenet] → +0.01 Prosperity growth /month; 2 Luxury Consumables [Asceticism tenet] → +0.005 Prosperity growth /month

### Sacred Pool (5 levels)

- Available if: culture has Hydraulic Builders tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline; [government is mandala] +0.05/0.1/0.15/0.2/0.25 Religious Taxes per Level of Devotion /month
- Holder: +0.01/0.02/0.03/0.04/0.05 Piety /month
- Needs → bonus: 10 Carpentries → +0.01 Piety /month

### Donation Store (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +40/55/70/85/100 levies; +0.05/0.1/0.15/0.2/0.25 Religious Taxes per Level of Devotion /month
- Market: [Arabic pillar or Eastern Roman pillar or Chinese pillar or Israelite pillar or 6 others] +1.5% Incense Sell Price; [Akan pillar or Dravidian pillar or Frankish pillar or Goidelic pillar or 7 others] +1.5% Gold Sell Price; [Balto-Finnic pillar or Berber pillar or Central Germanic pillar or Hmongic pillar or 13 others] +1.5% Silver Sell Price; [Burman pillar or Indo-Aryan pillar] +1.5% Gems Sell Price; [Samhanic pillar] +1.5% Ceramics Sell Price; [Tai pillar or Ainuic pillar] +1.5% Lacquerware Sell Price; [Baltic pillar or West Slavic pillar] +1.5% Amber Sell Price; [Brythonic pillar or Central African pillar or Buyeo pillar or Qiangic pillar or 5 others] +1.5% Copper Sell Price; [East African pillar or Phoenician pillar or Nivkh pillar] +1.5% Ivory Sell Price; [Austronesian pillar] +1.5% Spices Sell Price; [Tibetan pillar] +1.5% Medicaments Sell Price
- Needs → bonus: 5 Incense [Arabic pillar or Eastern Roman pillar or Chinese pillar or Israelite pillar or 6 others] → +0.1 Religious Taxes /month; 5 Gold [Akan pillar or Dravidian pillar or Frankish pillar or Goidelic pillar or 7 others] → +0.1 Religious Taxes /month; 5 Silver [Balto-Finnic pillar or Berber pillar or Central Germanic pillar or Hmongic pillar or 13 others] → +0.1 Religious Taxes /month; 5 Gems [Burman pillar or Indo-Aryan pillar] → +0.1 Religious Taxes /month; 5 Ceramics [Samhanic pillar] → +0.1 Religious Taxes /month; 5 Lacquerware [Tai pillar or Ainuic pillar] → +0.1 Religious Taxes /month; 5 Amber [Baltic pillar or West Slavic pillar] → +0.1 Religious Taxes /month; 5 Copper [Brythonic pillar or Central African pillar or Buyeo pillar or Qiangic pillar or 5 others] → +0.1 Religious Taxes /month; 5 Ivory [East African pillar or Phoenician pillar or Nivkh pillar] → +0.1 Religious Taxes /month; 5 Spices [Austronesian pillar] → +0.1 Religious Taxes /month; 5 Medicaments [Tibetan pillar] → +0.1 Religious Taxes /month

### Martial Cloisters (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5% Stationed Men-at-Arms Damage per Level of Devotion, +1/2/3/4/5% Stationed Men-at-Arms Toughness per Level of Devotion
- Market: +0.5% Iron Sell Price, +0.5% Stone Sell Price
- Needs → bonus: 5 Iron → +2% Stationed Men-at-Arms Toughness; 10 Stone → +1 Defender Advantage

### Sacred Steles (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +2/4/6/8/10% Legitimacy Gain, +5/10/15/20/25% Legend Spread Chance
- Market: +0.5% Stone Sell Price
- Needs → bonus: 10 Stone → +2 Popular Opinion Baseline

### Temple Treasuries (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Religious Taxes /month, +4/8/12/16/20% Religious Taxes
- Market: +0.5% Jewelry Sell Price, +0.5% Rice Sell Price
- Needs → bonus: 5 Jewelry → +0.1 Religious Taxes /month; 10 Rice → +10 Settlement Size Baseline

### Dharma Halls (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Holder: +2/4/6/8/10% Monthly Piety
- Market: +0.5% Luxury Consumables Sell Price, +0.5% Medicaments Sell Price
- Needs → bonus: 5 Luxury Consumables [without Asceticism tenet] → +0.05 Piety /month; 2 Luxury Consumables [Asceticism tenet] → +0.025 Piety /month; 10 Medicaments → +0.05 Piety /month

### Devaraja Image (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Holder: +0.02/0.04/0.06/0.08/0.1 Renown /month
- Market: +0.5% Precious Stones Sell Price, +0.5% Copper Sell Price
- Needs → bonus: 5 Precious Stones → +0.01 Renown /month; 5 Copper → +0.1 Religious Taxes /month

## Entertainment District

General Building Effects; Main source of Popular Opinion; Provides Urban Taxes, if its Comforts Needs are met

Track: urban. Unlocked by: Housing District. can be replaced by another district.

### Entertainment District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L2: innovation Communal Government; holding main building level 2+. L3: innovation Urbanization; holding main building level 3+. L4: innovation Bricks; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +10/30/50/80 Settlement Size Baseline, +4/6/8/10 Popular Opinion Baseline
- Market: [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] +1.5% Olive Oil Sell Price; [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] +1.5% Tea Sell Price; [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] +1.5% Fruit Sell Price; [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] +1.5% Honey Sell Price; [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] +1.5% Cheese Sell Price
- Needs → bonus: 10 Olive Oil [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] → +1 Popular Opinion Baseline; 10 Tea [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] → +1 Popular Opinion Baseline; 10 Fruit [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] → +1 Popular Opinion Baseline; 10 Honey [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] → +1 Popular Opinion Baseline; 10 Cheese [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] → +1 Popular Opinion Baseline

### Tavern Streets (5 levels)

- Available if: not rite has Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline, -1/-2/-3/-4/-5 Control Baseline
- Market: [Alcohol Permitted doctrine] +0.5% Alcohol Sell Price; [Mendicant Preaching tenet] +0.5% Comforts Sell Price
- Needs → bonus: 10 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.2 Urban Taxes /month; 10 Alcohol [Settlement Size 4 & without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.2 Urban Taxes /month; 10 Comforts [Mendicant Preaching tenet] → +0.01 Piety /month; 10 (from L2) Alcohol [Settlement Size 5 & without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.2 Urban Taxes /month (from L2); 10 (from L3) Alcohol [Settlement Size 6 & without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.2 Urban Taxes /month (from L3); 10 (from L4) Alcohol [Settlement Size 7 & without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.2 Urban Taxes /month (from L4); 10 (from L5) Alcohol [Settlement Size 8 & without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.2 Urban Taxes /month (from L5)

### Cookshops (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Urban Taxes /month
- Market: +0.5% Comforts Sell Price, +0.5% Spices Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine] +0.5% Meats Sell Price
- Needs → bonus: 10 Comforts → +5 Food Supply; 10 Meats [without Vegetarians tradition & without Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine] → +0.2 Growth towards Popular Opinion Baseline /month; 5 Spices [Culinary Artists tradition] → +1 Popular Opinion Baseline

### Public Execution Site (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline, +1/2/3/4/5 Control Baseline; [Gruesome Festivals tenet] +1/2/3/4/5 Control Baseline
- Market: +0.5% Comforts Sell Price; [Gruesome Festivals tenet] +0.5% Beasts of Burden Sell Price
- Needs → bonus: 10 Comforts → +0.1 Urban Taxes /month; 10 Beasts of Burden [Gruesome Festivals tenet] → +1 Control Baseline

### Performance Stages (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline
- Market: +0.5% Comforts Sell Price, +0.5% Wood Sell Price, +0.5% Incense Sell Price
- Needs → bonus: 10 Comforts → +0.2 Urban Taxes /month; 10 Wood/Incense → +0.1 Growth towards Popular Opinion Baseline /month

### Bathhouses (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline, +0.1/0.2/0.3/0.4/0.5 Urban Taxes /month; [Water Rituals tradition] +1/2/3/4/5 Popular Opinion Baseline; +1/2/3/4/5 Plague Resistance
- Market: +0.5% Wood Sell Price, +0.5% Comforts Sell Price
- Needs → bonus: 10 Wood → +0.1 Growth towards Popular Opinion Baseline /month; 10 Comforts → +0.1 Urban Taxes /month

### Brothels (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +2/4/6/8/10 Popular Opinion Baseline, -2/-4/-6/-8/-10 Control Baseline, +0.1/0.2/0.3/0.4/0.5 Urban Taxes /month; [Carnal Exaltation tenet] +1/2/3/4/5 Popular Opinion Baseline
- Market: +0.5% Dyes Sell Price; [without Natural Primitivism tenet or Nothing of the Slain doctrine] +0.5% Clothes Sell Price; [Nothing of the Slain doctrine] +0.5% Textiles Sell Price
- Needs → bonus: 10 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine] → +0.1 Urban Taxes /month; 10 Textiles [Nothing of the Slain doctrine] → +0.1 Urban Taxes /month; 10 Dyes → +0.1 Urban Taxes /month

### Guild Feast Hall (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3; district Guild District. L4-5: district level 4; district Guild District
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline
- Holder: +1/2/3/4/5 Parochial Vassal Opinion
- Market: +0.5% Comforts Sell Price, +0.5% Spices Sell Price; [Alcohol Permitted doctrine] +0.5% Alcohol Sell Price; [Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] +0.5% Luxury Consumables Sell Price
- Needs → bonus: 10 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +1 Popular Opinion Baseline; 5 Luxury Consumables [Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +1 Popular Opinion Baseline; 10 Comforts → +0.2 Urban Taxes /month; 5 Spices [Culinary Artists tradition] → +1 Popular Opinion Baseline

### Enclosed Lists (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline, +0.05/0.1/0.15/0.2/0.25 Urban Taxes /month
- Holder: +1/2/3/4/5 Glory Hound Vassal Opinion
- Market: +0.5% Horses Sell Price, +0.5% Comforts Sell Price
- Needs → bonus: 10 Horses → +1 Popular Opinion Baseline, +2.5% Stationed Men-at-Arms Toughness; 10 Comforts → +0.05 Urban Taxes /month

### Banquet Hall (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Urban Taxes /month; [Ritual Celebrations tenet] +1/2/3/4/5 Popular Opinion Baseline
- Holder: +1/2/3/4/5 Courtly Vassal Opinion, +2/4/6/8/10% Stress Loss
- Market: +0.5% Luxury Consumables Sell Price, +0.5% Spices Sell Price; [Alcohol Permitted doctrine] +0.5% Alcohol Sell Price; [Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] +0.5% Luxury Items Sell Price
- Needs → bonus: 10 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +1 Popular Opinion Baseline; 5 Luxury Items [Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +1 Popular Opinion Baseline; 5 Luxury Consumables → +1 Popular Opinion Baseline; 5 Spices [Culinary Artists tradition] → +1 Popular Opinion Baseline

### Tea House (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: not building Tea Stalls or higher; culture has Tea Culture innovation. L2: district level 2; not building Tea Stalls or higher; culture has Tea Culture innovation. L3: district level 3; not building Tea Stalls or higher; culture has Tea Culture innovation. L4-5: district level 4; not building Tea Stalls or higher; culture has Tea Culture innovation
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline
- Market: +0.5% Tea Sell Price
- Needs → bonus: 10 Tea → +1 Popular Opinion Baseline

## Feast Halls District

General Building Effects; Provides Tribal Taxes; Provides Prestige; Provides Popular Opinion

can be replaced by another district. Requires: is tribal government.

### Feast Halls District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L2: innovation City Planning; holding main building level 2+. L3: innovation City Planning; holding main building level 3+. L4: innovation Communal Government; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +0.1/0.2/0.3/0.4 Tribal Taxes /month, +25/50/75/100 Settlement Size Baseline; [Jungle Dwellers tradition & Jungle] +1 Building slots for host district
- Holder: +0.15/0.3/0.45/0.6 Prestige /month
- Market: [Baltic pillar or Balto-Finnic pillar or East Slavic pillar or North Germanic pillar or 2 others] +0.5% Dyes Sell Price; [Central African pillar or Sahelian pillar or Senegambian pillar or Guinean Uplander pillar] +0.5% Salt Sell Price; [Akan pillar or Niger Delta pillar] +0.5% Copper Sell Price
- Needs → bonus: 5 Amber [Baltic pillar or Balto-Finnic pillar or East Slavic pillar or North Germanic pillar or 1 others] → +0.05 Prestige /month; 5 Dyes [Baltic pillar or Balto-Finnic pillar or East Slavic pillar or North Germanic pillar or 2 others] → +0.05 Prestige /month; 5 Salt [Central African pillar or Sahelian pillar or Senegambian pillar or Guinean Uplander pillar] → +2% Tribal Taxes; 10 Copper [Akan pillar or Niger Delta pillar] → +2% Tribal Taxes

### Chief's Hall (5 levels)

- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +2/4/6/8/10 Stationed Men-at-Arms Control; +2.5/5/7.5/10/12.5% Tribal Taxes
- Needs → bonus: 5 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine] → +0.1 Prestige /month; 5 Textiles [Nothing of the Slain doctrine] → +0.1 Prestige /month; 5 Comforts → +0.1 Prestige /month

### Hunters' Lodges (5 levels)

- Available if: building requirement meat allowed; has potential for trade good = Furs
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +0.055/0.11/0.165/0.22/0.275 Tribal Taxes /month, +5/10/15/20/25 Cured Meat Production; [Furs potential] +5/10/15/20/25 Furs Production
- Needs → bonus: 5 Carpentries → +0.025 Growth towards Control Baseline /month, +0.02 Growth towards Size Baseline /month, +5% Furs Production

### Foragers' Storage (5 levels)

- Available if: (has potential for trade good = Fruit OR has potential for trade good = Honey OR has potential for trade good = Spices OR has potential for trade good = Amber OR has potential for trade good = Gems OR has potential for trade good = Salt)
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +5/10/15/20/25 Grain Production; [Fruit potential] +5/10/15/20/25 Fruit Production; [Honey potential] +5/10/15/20/25 Honey Production; [Spices potential] +5/10/15/20/25 Spices Production; [Amber potential] +5/10/15/20/25 Amber Production, +1% Precious Stones Buy Price; [Gems potential] +5/10/15/20/25 Gems Production, +1% Precious Stones Buy Price; [Salt potential] +5/10/15/20/25 Salt Production
- Holder: +0.1/0.1/0.15/0.2/0.25 Prestige /month
- Needs → bonus: 5 Carpentries → +5 Food Supply

### Communal Fields (5 levels)

- Available if: (has potential for trade good = Grain OR has potential for trade good = Millet OR has potential for trade good = Rice OR has potential for trade good = Hemp)
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +0.055/0.11/0.165/0.22/0.275 Tribal Taxes /month; [Grain potential] +5/10/15/20/25 Grain Production; [Millet potential] +5/10/15/20/25 Millet Production; [Rice potential] +5/10/15/20/25 Rice Production; [Hemp potential] +5/10/15/20/25 Hemp Production
- Needs → bonus: 5 Cattle → +0.025 Growth towards Control Baseline /month, +0.02 Growth towards Size Baseline /month, +5% Grain Production, +5% Millet Production, +5% Rice Production, +5% Hemp Production

### Pastures (5 levels)

- Available if: (has potential for trade good = Wool OR has potential for trade good = Horses OR has potential for trade good = Cattle)
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: [Wool potential] +5/10/15/20/25 Wool Production; [Horses potential] +5/10/15/20/25 Horses Production; [Cattle potential] +5/10/15/20/25 Cattle Production
- Needs → bonus: 5 Cereals → +0.025 Growth towards Control Baseline /month, +0.02 Growth towards Size Baseline /month, +5% Wool Production, +5% Horses Production, +5% Cattle Production

### Traders' Meet (5 levels)

- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +0.055/0.11/0.165/0.22/0.275 Tribal Taxes /month
- Market: +0.5/0.75/1/1.25/1.5% Comforts Sell Price, +0.5/0.75/1/1.25/1.5% Carpentries Sell Price, +0.5/0.75/1/1.25/1.5% Cattle Sell Price, +0.5/0.75/1/1.25/1.5% Grain Sell Price, +0.5/0.75/1/1.25/1.5% Precious Stones Sell Price, +0.5/0.75/1/1.25/1.5% Base Metals Sell Price, +0.5/0.75/1/1.25/1.5% Incense Sell Price, +0.5/0.75/1/1.25/1.5% Fabric Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5/0.75/1/1.25/1.5% Clothes Sell Price

### Menders' Yards (5 levels)

- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +200/400/600/800/1000 Supply Limit, -3% Stationed Men-at-Arms Reduced Maintenance, -3% Stationed Men-at-Arms Full Maintenance
- Needs → bonus: 5 Fabric → +5 Textiles Production

### Village Hunter (5 levels)

- Available if: building requirement meat allowed; (culture has Forest Wardens tradition or Forest Folk tradition and (terrain Forest OR terrain Taiga) OR culture has Bush Hunting tradition or Jungle Dwellers tradition and terrain Jungle OR culture has Land of the Bow tradition and is riverside province OR culture has Prolific Hunters tradition)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/15/20/25/30 Cured Meat Production, +2/4/6/8/10% Stationed Archers Damage, +2/4/6/8/10% Stationed Skirmishers Damage; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [Furs potential] +10/15/20/25/30 Furs Production

### Trophy Hall (5 levels)

- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Holder: +0.1/0.1/0.15/0.2/0.25 Prestige /month
- Needs → bonus: 5 Precious Stones/Base Metals → +0.1 Prestige /month

### Temple Sanctuary (5 levels)

- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline
- Holder: +0.1/0.1/0.15/0.2/0.25 Piety /month
- Needs → bonus: 5 Precious Stones/Incense → +0.05 Piety /month

## War Lodges District

General Building Effects; Strengthens Stationed Men-at-Arms; Provides Levies

can be replaced by another district. Requires: is tribal excluding wanua government.

### War Lodges District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L2: innovation Barracks; holding main building level 2+. L3: innovation Barracks; holding main building level 3+. L4: innovation Household Soldiers; holding main building level 4+
- Barony/county: +70/140/210/280 levies; +1/2/3/4 Building slots for host district, +2.5/5/7.5/10% Stationed Men-at-Arms Toughness, +2.5/5/7.5/10% Stationed Men-at-Arms Damage
- Market: [Akan pillar or Austronesian pillar or Brythonic pillar or Niger Delta pillar] +0.5% Dyes Sell Price
- Needs → bonus: 10 Dyes [Akan pillar or Austronesian pillar or Brythonic pillar or Niger Delta pillar] → +2.5% Stationed Men-at-Arms Damage

### Warrior Households (5 levels)

- Available if: building Tribal Hold or higher; not is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +75/125/175/225/275 levies; +5/10/15/20/25% Levy Size, +5/10/15/20/25% Stationed Skirmishers Damage
- Market: +0.5% Fabric Sell Price
- Needs → bonus: 5 Fabric → +5% Stationed Skirmishers Toughness

### Armed Clans (5 levels)

- Available if: building Tribal Hold or higher; not is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +5/10/15/20/25% Stationed Spearmen Damage, +5/10/15/20/25% Stationed Spearmen Toughness; [Horse Lords tradition or Devoted Horsemanship tradition] +5/10/15/20/25% Stationed Archer Cavalry Damage
- Market: +0.5% Carpentries Sell Price; [Horse Lords tradition or Devoted Horsemanship tradition] +0.5% Horses Sell Price
- Needs → bonus: 5 Carpentries → +2% Stationed Spearmen Damage; 5 Horses [Horse Lords tradition or Devoted Horsemanship tradition] → +5% Stationed Archer Cavalry Toughness

### Hunter Lodgings (5 levels)

- Available if: building requirement meat allowed; building Tribal Hold or higher; not is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +5/10/15/20/25% Stationed Archers Damage, +5/10/15/20/25% Stationed Archers Toughness, +2/4/6/8/10 Cured Meat Production
- Market: +0.5% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +2% Stationed Archers Damage

### War Storage (5 levels)

- Available if: building Tribal Hold or higher; not is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +150/300/450/600/750 garrison
- Holder: -5/-10/-15/-20/-25% Hostile County Attrition while Raiding
- Market: +0.5% Clothes Sell Price, +0.5% Furs Sell Price
- Needs → bonus: 5 Clothes → +5% Garrison Size; 5 Furs → +1 Defender Advantage in Provinces affected by Winter

### Martial Festivals (5 levels)

- Available if: building Tribal Hold or higher; not is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Holder: +1/1/2/2/3 Number of Knights
- Market: +0.5% Alcohol Sell Price
- Needs → bonus: 5 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +5% Knight Effectiveness

### Fortified Holds (5 levels)

- Available if: building Tribal Hold or higher; not is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +2/4/6/8/10 Defender Advantage, +1/2/3/4/5 Fort level
- Market: +0.5% Wood Sell Price, +0.5% Stone Sell Price
- Needs → bonus: 5 Wood/Stone → +1 Defender Advantage

### Weaponsmiths' Forge (5 levels)

- Available if: building Tribal Hold or higher; not is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Active only while: tribal holding
- Barony/county: +5/10/15/20/25% Stationed Men-at-Arms Damage, +5/10/15/20/25% Stationed Heavy Infantry Damage
- Market: +0.5% Iron Sell Price
- Needs → bonus: 5 Iron → +5% Stationed Heavy Infantry Toughness

### Retainers' Hall (5 levels)

- Available if: building Tribal Hold or higher; not is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Active only while: tribal holding
- Barony/county: +5 Stationed Men-at-Arms Control
- Market: +0.5% Base Metals Sell Price
- Needs → bonus: 5 Base Metals → +2 Stationed Men-at-Arms Control

### Horse Archer Paddocks (5 levels)

- Available if: if building Tribal Hold or higher: culture has Horse Lords tradition or Devoted Horsemanship tradition; otherwise: (terrain Steppe OR culture has Horse Lords tradition or Devoted Horsemanship tradition)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: is county capital
- Barony/county: +5/10/15/20/25% Stationed Archer Cavalry Damage, +5/10/15/20/25% Stationed Archer Cavalry Toughness, +–/–/25/30/35% Stationed Archer Cavalry Screen; [Horse Breeders tradition] +2.5/5/7.5/10/12.5% Stationed Archer Cavalry Damage, +2.5/5/7.5/10/12.5% Stationed Archer Cavalry Toughness
- Holder: +2/4/6/8/10% Army Movement Speed, +2/4/6/8/10% Movement Speed over land while Raiding
- Market: +0.5% Horses Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5% Leather Sell Price
- Needs → bonus: 10 Horses → +2% Stationed Archer Cavalry Damage; 10 Leather [without Nothing of the Slain doctrine] → +2% Stationed Archer Cavalry Pursuit; 10 Hemp [Nothing of the Slain doctrine] → +2% Stationed Archer Cavalry Pursuit

## Wantilans District

General Building Effects; Strengthens Stationed Men-at-Arms; Provides County Control; Increases Domain Limit and Vassal Limit; Turns Trade Goods into Barter Goods

can be replaced by another district. Requires: is wanua government.

### Wantilans District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L2: innovation Plenary Assemblies; holding main building level 2+. L3: innovation Plenary Assemblies; holding main building level 3+. L4: innovation Hereditary Rule; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +0.25/0.5/0.75/1 Barter Goods /month
- Holder: +–/–/1/2 Maximum Domain Limit, +–/–/1/2 Maximum Vassal Limit
- Market: [Akan pillar or Austronesian pillar or Brythonic pillar or Niger Delta pillar] +0.5% Dyes Sell Price
- Needs → bonus: 10 Dyes [Akan pillar or Austronesian pillar or Brythonic pillar or Niger Delta pillar] → +2.5% Stationed Men-at-Arms Damage

### Storehouses (5 levels)

- Available if: building Tribal Hold or higher; is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Active only while: building requirement wanua
- Barony/county: +5/10/15/20/25 Settlement Size Baseline; +2.5/5/7.5/10/12.5% Tribal Taxes
- Market: +0.5% Carpentries Sell Price, +0.5% Cereals Sell Price
- Needs → bonus: 5 Carpentries → +2.5% Tribal Taxes; 5 Cereals [without Flesh Alone doctrine] → +5 Settlement Size Baseline; 5 Meats [Flesh Alone doctrine] → +5 Settlement Size Baseline

### Barter Markets (5 levels)

- Available if: building Tribal Hold or higher; is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: building requirement wanua
- Barony/county: +2.5/5/7.5/10/12.5% Tribal Taxes, +2/4/6/8/10% Monthly Barter Goods
- Market: +0.5% Gems Sell Price, +0.5% Incense Sell Price; [Austronesian pillar] +0.5% Ceramics Sell Price
- Needs → bonus: 5 Gems/Incense → +0.1 Barter Goods /month; 5 Ceramics [Austronesian pillar] → +2% Tribal Taxes

### Hall of Elders (5 levels)

- Available if: building Tribal Hold or higher; is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: building requirement wanua
- Barony/county: +5/10/15/20/25 Control Baseline; +0.075/0.1/0.125/0.15/0.2 Growth towards Control Baseline /month
- Market: +0.5% Medicaments Sell Price
- Needs → bonus: 5 Medicaments → +2 Plague Resistance

### Festival Grounds (5 levels)

- Available if: building Tribal Hold or higher; is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: building requirement wanua
- Barony/county: +2/4/6/8/10 Popular Opinion Baseline
- Market: +0.5% Incense Sell Price, +0.5% Sugar Sell Price; [Patron Gods tenet] +0.5% Dyes Sell Price
- Needs → bonus: 5 Incense → +0.05 Prestige /month; 5 Sugar [without Asceticism tenet] → +2 Popular Opinion Baseline; 2 Sugar [Asceticism tenet] → +1 Popular Opinion Baseline; 5 Dyes [Patron Gods tenet] → +1 Popular Opinion Baseline

### Chiefly Longhouse (5 levels)

- Available if: building Tribal Hold or higher; is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Active only while: building requirement wanua
- Barony/county: +3/6/9/12/15% Stationed Spearmen Damage, +3/6/9/12/15% Stationed Spearmen Toughness
- Holder: +2.5/5/7.5/10/12.5% Knight Effectiveness
- Market: +0.5% Iron Sell Price
- Needs → bonus: 5 Iron → +3% Stationed Spearmen Damage

### Idjang Forts (5 levels)

- Available if: building Tribal Hold or higher; is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: building requirement wanua
- Barony/county: +1/2/3/4/5 Fort level, +5/10/15/20/25% Stationed Archers Toughness
- Market: +0.5% Carpentries Sell Price, +0.5% Stone Sell Price
- Needs → bonus: 5 Carpentries → +5% Stationed Archers Damage; 5 Stone → +1 Defender Advantage

### Subak Water-Temples (5 levels)

- Available if: building Tribal Hold or higher; is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: building requirement wanua
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Barter Goods /month
- Holder: +0.1/0.2/0.3/0.4/0.5 Piety /month
- Market: +0.5% Incense Sell Price, +0.5% Luxury Items Sell Price
- Needs → bonus: 5 Incense → +0.05 Piety /month; 5 Luxury Items [without Asceticism tenet] → +0.1 Barter Goods /month; 2 Luxury Items [Asceticism tenet] → +0.05 Barter Goods /month

### Kora-Kora Yards (5 levels)

- Available if: building Tribal Hold or higher; (is coastal OR is riverside province); is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: building requirement wanua
- Barony/county: +0.05/0.1/0.15/0.2/0.25 Barter Goods /month, +4/8/12/16/20% Stationed Skirmishers Damage, +4/8/12/16/20% Stationed Skirmishers Toughness
- Holder: +2.5/5/7.5/10/12.5% Naval Speed
- Market: +0.5% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +2% Raid Speed

### Wantilan Compound (5 levels)

- Available if: building Tribal Hold or higher; is wanua government
- Cost: 30 Gold, 60 Prestige/60 Gold, 120 Prestige/120 Gold, 180 Prestige/240 Gold, 240 Prestige/480 Gold, 300 Prestige
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Active only while: building requirement wanua
- Holder: +1/1/1/2/2 Maximum Vassal Limit, +2/4/6/8/10% Monthly Prestige
- Market: +0.5% Luxury Items Sell Price, +0.5% Alcohol Sell Price
- Needs → bonus: 5 Luxury Items [without Asceticism tenet] → +2% Vassal Barter Goods Contribution; 2 Luxury Items [Asceticism tenet] → +1% Vassal Barter Goods Contribution; 5 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +1 Vassal Opinion
