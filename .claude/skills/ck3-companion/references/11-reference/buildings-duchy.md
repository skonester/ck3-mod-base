---
title: Duchy capital districts
category: reference
tags: [buildings, duchy, duchy capital district]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III game files (common/, localization/) via ck3-mod-base
---

A Duchy Capital District can be built only in the capital county of a de jure duchy and only one per duchy. In 1.21 the old single-line duchy buildings became districts with their own building slots.

_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

How to read an entry: `a/b/c` lists the value at building level 1/2/3 (`–` = none at that level), a single number
applies at every level, and `L3: ...` is what level 3 requires. `[...]` before a modifier is its condition: a terrain, a
government, or the traditions, tenets and doctrines that switch it on. "Needs" are optional trade-good demands filled from
the local market; the bonus after `→` applies while the need is met. A condition in code font is a script
parameter with no named source.

## Governance Quarter

General Building Effects; Special Celestial Buildings, such as the Examination Hall; Entire Duchy: Provides County Control; Provides Popular Opinion; Provides Prosperity; Provides Civic Taxes

can be replaced by another district. Requires: is celestial government.

### Governance Hall (4 levels)

- Available if: castle, city or temple level 1+; not tribal holding; is celestial government
- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Ledger. L2: innovation Magistrates; holding main building level 2+. L3: innovation Divine Right; holding main building level 3+. L4: innovation Court Officials; holding main building level 4+
- Active only while: is celestial government
- Barony/county: +1/2/3/4 Building slots for host district; +5/7/10/12 Control Baseline
- Market: +0.5% Dyes Sell Price, +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Dyes/Books & Paper → +0.1 Influence /month

### Examination Hall (5 levels)

- Available if: building examination hall requirement; castle, city or temple level 1+
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: not tribal holding; not has county modifier = Backwater; building requirement no great barracks project; highest held title tier >= duchy. L2: district level 2; not tribal holding; not has county modifier = Backwater; highest held title tier >= duchy. L3: district level 3; not tribal holding; not has county modifier = Backwater; highest held title tier >= duchy. L4-5: district level 4; not tribal holding; not has county modifier = Backwater; highest held title tier >= duchy
- Active only while: has merit government
- Barony/county: +10/15/20/25/30% Prosperity growth factor
- Holder: +15% Monthly Merit, +0.5/0.75/1/1.25/1.5 Influence /month, +4/6/8/10/12% Monthly Lifestyle Experience

### Great Barracks (5 levels)

- Cost: 135/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: Can only be constructed by completing the Construct great barracks Great Project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: county holder: not a military Governor
- Barony/county: -12/-14/-16/-18/-20% Stationed Men-at-Arms Reduced Maintenance, -12/-14/-16/-18/-20% Stationed Men-at-Arms Full Maintenance, +1/2/3/4/5 Stationed Men-at-Arms Control, +100/110/120/130/140% Supply Limit, +150/160/170/180/190% Garrison Size, +50/55/60/65/70% Hostile Raid Time, +15/16/17/18/19 Defender Advantage, +6 Additional fort level, -30/-32/-34/-36/-38 Travel Danger
- Holder: +5/6/7/8/9% Monthly Influence, +1/1/2/2/3 Size of Title Men-at-Arms Regiments, +1/1/2/2/3 Max Title Men-at-Arms Regiments, -10/-12/-14/-16/-18% Men-at-Arms Recruitment Cost; [government uses governor efficiency] +5% Base Governor Efficiency

### State Granary (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline
- Holder: +0.2/0.4/0.6/0.8/1 Influence /month
- Market: [without Flesh Alone doctrine] +0.5% Cereals Sell Price; [Flesh Alone doctrine] +0.5% Meats Sell Price
- Needs → bonus: 10 Cereals [without Flesh Alone doctrine] → +0.2 Influence /month, +1 Popular Opinion Baseline; 10 Meats [Flesh Alone doctrine] → +0.2 Influence /month, +1 Popular Opinion Baseline

### Dragon Kiln (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; county holder culture: culture has Dragon Kilns innovation
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: culture has Dragon Kilns innovation; building requirement no great barracks project. L2: culture has Dragon Kilns innovation; (building Ducal Staple II or higher OR building Governance Hall II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: culture has Dragon Kilns innovation; (building Ducal Staple III or higher OR building Governance Hall III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: culture has Dragon Kilns innovation; (building Ducal Staple IV or higher OR building Governance Hall IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +1.3/1.3/1.6/1.6/1.9 Artisan Taxes /month, +5/10/15/20/25 Ceramics Production
- Holder: +4/6/8/10/12 Court grandeur baseline add, +0.2/0.3/0.4/0.5/0.6 Character capital county monthly prosperity growth add /month
- Market: +1% Ceramics Buy Price

### Mining Office (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25% Mining Taxes, +2.5/3.75/5/6.25/7.5% Stationed Men-at-Arms Siege Progress

### Exchequer (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25% Civic Taxes, +–/–/6/8/10% Stationed Heavy Infantry Damage, +–/–/4.5/6/7.5% Stationed Heavy Infantry Toughness

### Minting Court (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.4/0.7/1/1.3/1.6 Civic Taxes /month
- Holder: +0.1/0.2/0.3/0.4/0.5 Prestige /month
- Market: +0.5% Precious Metals Sell Price, +0.5% Copper Sell Price
- Needs → bonus: 5 Precious Metals/Copper → +0.05 Civic Taxes /month

### Prerogative Chancery (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; has influence government
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +0.2/0.4/0.6/0.8/1 Influence /month, +0.1/0.2/0.3/0.4/0.5 Prestige /month, +–/–/5/8/10% Monthly Influence
- Market: +0.5% Silk Sell Price
- Needs → bonus: 5 Silk → +0.2 Influence /month

### Reckoning School (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +2/4/6/8/10 Control Baseline
- Holder: +5/10/15/20/25% Monthly Focused Stewardship Lifestyle Experience
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Books & Paper → +1 Control Baseline

### Feodary's Circuit (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Civic Taxes /month
- Holder: +3/6/9/12/15% Vassal Tax Contribution, +3/6/9/12/15% Vassal Levy Contribution
- Market: +0.5% Luxury Items Sell Price
- Needs → bonus: 5 Luxury Items → +1 Direct Vassal Opinion

## Assay District

General Building Effects; Provides Civic Taxes; Entire Duchy: Increases Mining Taxes; Provides County Control

can be replaced by another district. Requires: not is celestial government.

### Assay (4 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Prospecting. L2: innovation Prospecting; holding main building level 2+. L3: innovation Vaulting; holding main building level 3+. L4: innovation Deep Mining; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +10/30/50/80 Settlement Size Baseline; +2.5/5/7.5/10% Mining Taxes, +2.5/5/7.5/10% Civic Taxes, +0.2/0.4/0.6/0.8 Growth towards Control Baseline /month

### Mining Office (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25% Mining Taxes, +2.5/3.75/5/6.25/7.5% Stationed Men-at-Arms Siege Progress

### Exchequer (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25% Civic Taxes, +–/–/6/8/10% Stationed Heavy Infantry Damage, +–/–/4.5/6/7.5% Stationed Heavy Infantry Toughness

### Minting Court (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.4/0.7/1/1.3/1.6 Civic Taxes /month
- Holder: +0.1/0.2/0.3/0.4/0.5 Prestige /month
- Market: +0.5% Precious Metals Sell Price, +0.5% Copper Sell Price
- Needs → bonus: 5 Precious Metals/Copper → +0.05 Civic Taxes /month

### Prerogative Chancery (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; has influence government
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +0.2/0.4/0.6/0.8/1 Influence /month, +0.1/0.2/0.3/0.4/0.5 Prestige /month, +–/–/5/8/10% Monthly Influence
- Market: +0.5% Silk Sell Price
- Needs → bonus: 5 Silk → +0.2 Influence /month

### Reckoning School (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +2/4/6/8/10 Control Baseline
- Holder: +5/10/15/20/25% Monthly Focused Stewardship Lifestyle Experience
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Books & Paper → +1 Control Baseline

### Feodary's Circuit (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: building requirement no great barracks project. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Civic Taxes /month
- Holder: +3/6/9/12/15% Vassal Tax Contribution, +3/6/9/12/15% Vassal Levy Contribution
- Market: +0.5% Luxury Items Sell Price
- Needs → bonus: 5 Luxury Items → +1 Direct Vassal Opinion

## Bailiwick District

General Building Effects; Increases Settlement Size; Entire Duchy: Increases Taxes from Rural Districts; Cheaper Buildings in Rural Districts

can be replaced by another district.

### Bailiwick Court (4 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Magistrates. L2: innovation Magistrates; holding main building level 2+. L3: innovation Scutage; holding main building level 3+. L4: innovation Agronomy; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district; +2.5/5/7.5/10% Agricultural Taxes, +2.5/5/7.5/10% Hinterland Taxes
- Holder: +1 Trade Routes (from L3)

### Survey Office (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25% Agricultural Taxes, +10/15/20/25/30% Agricultural Goods Production, +2/4/6/8/10% Levy Size, +–/–/6/8/10% Stationed Heavy Cavalry Damage, +–/–/4.5/6/7.5% Stationed Heavy Cavalry Toughness

### Verderers' Hall (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25% Hinterland Taxes, +10/15/20/25/30% Wood Production, +10/15/20/25/30% Furs Production, +2/4/6/8/10% Stationed Archers Damage, +1.5/3/4.5/6/7.5% Stationed Archers Toughness

### Colonization Office (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: -5/-10/-15/-20/-25% Villages district district construction gold cost, -5/-10/-15/-20/-25% Manor houses district district construction gold cost, -5/-10/-15/-20/-25% Religious community district district construction gold cost, +0.05/0.1/0.15/0.2/0.25 Growth towards Size Baseline /month, -0.05/-0.1/-0.15/-0.2/-0.25 Settlement Size when above Baseline /month, +–/–/6/8/10% Stationed Light Cavalry Damage, +–/–/4.5/6/7.5% Stationed Light Cavalry Toughness

### Ducal Chase (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.4/0.7/1/1.3/1.6 Hinterland Taxes /month, +5/10/15/20/25 Furs Production, +5/10/15/20/25 Cured Meat Production
- Holder: +–/–/1/1/2 Number of Knights, +–/–/1/1/2 Prowess
- Market: +0.5% Horses Sell Price
- Needs → bonus: 10 Horses → +2% Knight Effectiveness

### Courts of the Commons (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +20/35/50/65/80 Settlement Size Baseline; +1/2/3/4/5 Popular Opinion Baseline

## The Theodosian Walls

can be replaced by another district.

### The Theodosian Walls (1 level)

- Available if: barony = Constantinople; not tribal holding
- Cost: 3000 Gold
- Build days: 2190
- Barony/county: +500 levies, +1000 garrison; +4 Building slots for host district, +2 Civic Taxes /month, +5 Fort level, +100% Garrison Size, -20 Travel Danger, +10 Control Baseline, +20 Settlement Size Baseline; +15% Levy Size, +15% Civic Taxes, +50% Hostile Raid Time
- Market: +1% Stone Sell Price, +1% Spices Sell Price
- Needs → bonus: 5 Stone → +0.1 Civic Taxes /month; 5 Spices [without Asceticism tenet] → +2% Prosperity growth factor

### Staple Court (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Commerce Taxes
- Market: +0.5% Trade Goods Sell Price

### Court of the Towns (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Urban Taxes
- Holder: +1 Diplomacy (from L4)

### Alnager's Office (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Artisan Taxes, +10/15/20/25/30% Beer Production, +10/15/20/25/30% Cured Meat Production, +10/15/20/25/30% Leather Production, +10/15/20/25/30% Textiles Production, +10/15/20/25/30% Jewelry Production, +10/15/20/25/30% Glass Production, +10/15/20/25/30% Books & Paper Production, +2/4/6/8/10% Stationed Spearmen Damage, +–/–/4.5/6/7.5% Stationed Spearmen Toughness
- Market: +1% Beer Buy Price, +1% Cured Meat Buy Price, +1% Leather Buy Price, +1% Textiles Buy Price, +1% Jewelry Buy Price, +1% Glass Buy Price, +1% Books & Paper Buy Price

### Admiralty Court (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; port district
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Maritime Taxes, +10/15/20/25/30% Fish Production
- Holder: –/–/-5/-8/-10% Embarkation Cost

### Grain Exchange (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Growth towards Size Baseline /month, +10/20/30/40/50 Settlement Size Baseline
- Market: +0.5/0.75/1/1.25/1.5% Cereals Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine] +0.5/0.75/1/1.25/1.5% Meats Sell Price

### Court of Town Liberties (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +2/4/6/8/10 Popular Opinion Baseline, -1/-2/-3/-4/-5 Control Baseline

### Dragon Kiln (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; county holder culture: culture has Dragon Kilns innovation
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: culture has Dragon Kilns innovation; building requirement no great barracks project. L2: culture has Dragon Kilns innovation; (building Ducal Staple II or higher OR building Governance Hall II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: culture has Dragon Kilns innovation; (building Ducal Staple III or higher OR building Governance Hall III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: culture has Dragon Kilns innovation; (building Ducal Staple IV or higher OR building Governance Hall IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +1.3/1.3/1.6/1.6/1.9 Artisan Taxes /month, +5/10/15/20/25 Ceramics Production
- Holder: +4/6/8/10/12 Court grandeur baseline add, +0.2/0.3/0.4/0.5/0.6 Character capital county monthly prosperity growth add /month
- Market: +1% Ceramics Buy Price

## The Aurelian Walls

can be replaced by another district.

### The Aurelian Walls (1 level)

- Available if: barony = Rome; not tribal holding
- Cost: 3000 Gold
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +500 garrison; +4 Building slots for host district, +3 Fort level, +50% Garrison Size, -20 Travel Danger, +10 Control Baseline; +15% Levy Size, +15% Civic Taxes, +50% Hostile Raid Time
- Market: +1% Stone Sell Price, +1% Wine Sell Price
- Needs → bonus: 5 Stone → +2 Control Baseline; 5 Wine → +0.02 Prosperity growth /month

### Staple Court (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Commerce Taxes
- Market: +0.5% Trade Goods Sell Price

### Court of the Towns (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Urban Taxes
- Holder: +1 Diplomacy (from L4)

### Alnager's Office (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Artisan Taxes, +10/15/20/25/30% Beer Production, +10/15/20/25/30% Cured Meat Production, +10/15/20/25/30% Leather Production, +10/15/20/25/30% Textiles Production, +10/15/20/25/30% Jewelry Production, +10/15/20/25/30% Glass Production, +10/15/20/25/30% Books & Paper Production, +2/4/6/8/10% Stationed Spearmen Damage, +–/–/4.5/6/7.5% Stationed Spearmen Toughness
- Market: +1% Beer Buy Price, +1% Cured Meat Buy Price, +1% Leather Buy Price, +1% Textiles Buy Price, +1% Jewelry Buy Price, +1% Glass Buy Price, +1% Books & Paper Buy Price

### Admiralty Court (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; port district
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Maritime Taxes, +10/15/20/25/30% Fish Production
- Holder: –/–/-5/-8/-10% Embarkation Cost

### Grain Exchange (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Growth towards Size Baseline /month, +10/20/30/40/50 Settlement Size Baseline
- Market: +0.5/0.75/1/1.25/1.5% Cereals Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine] +0.5/0.75/1/1.25/1.5% Meats Sell Price

### Court of Town Liberties (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +2/4/6/8/10 Popular Opinion Baseline, -1/-2/-3/-4/-5 Control Baseline

### Dragon Kiln (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; county holder culture: culture has Dragon Kilns innovation
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: culture has Dragon Kilns innovation; building requirement no great barracks project. L2: culture has Dragon Kilns innovation; (building Ducal Staple II or higher OR building Governance Hall II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: culture has Dragon Kilns innovation; (building Ducal Staple III or higher OR building Governance Hall III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: culture has Dragon Kilns innovation; (building Ducal Staple IV or higher OR building Governance Hall IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +1.3/1.3/1.6/1.6/1.9 Artisan Taxes /month, +5/10/15/20/25 Ceramics Production
- Holder: +4/6/8/10/12 Court grandeur baseline add, +0.2/0.3/0.4/0.5/0.6 Character capital county monthly prosperity growth add /month
- Market: +1% Ceramics Buy Price

## Staple District

General Building EffectsEntire Duchy: Increases Taxes from Urban Districts; Provides Popular Opinion; Provides Settlement Size

can be replaced by another district.

### Ducal Staple (4 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Coinage. L2: innovation Coinage; holding main building level 2+. L3: innovation Banking; holding main building level 3+. L4: innovation Bricks; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +10/30/50/80 Settlement Size Baseline; +2.5/5/7.5/10% Urban Taxes, +2.5/5/7.5/10% Commerce Taxes, +2.5/5/7.5/10% Artisan Taxes, +2.5/5/7.5/10% Maritime Taxes
- Holder: +1 Trade Routes (from L3)

### Staple Court (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Commerce Taxes
- Market: +0.5% Trade Goods Sell Price

### Court of the Towns (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Urban Taxes
- Holder: +1 Diplomacy (from L4)

### Alnager's Office (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Artisan Taxes, +10/15/20/25/30% Beer Production, +10/15/20/25/30% Cured Meat Production, +10/15/20/25/30% Leather Production, +10/15/20/25/30% Textiles Production, +10/15/20/25/30% Jewelry Production, +10/15/20/25/30% Glass Production, +10/15/20/25/30% Books & Paper Production, +2/4/6/8/10% Stationed Spearmen Damage, +–/–/4.5/6/7.5% Stationed Spearmen Toughness
- Market: +1% Beer Buy Price, +1% Cured Meat Buy Price, +1% Leather Buy Price, +1% Textiles Buy Price, +1% Jewelry Buy Price, +1% Glass Buy Price, +1% Books & Paper Buy Price

### Admiralty Court (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; port district
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +5/10/15/20/25% Maritime Taxes, +10/15/20/25/30% Fish Production
- Holder: –/–/-5/-8/-10% Embarkation Cost

### Grain Exchange (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Growth towards Size Baseline /month, +10/20/30/40/50 Settlement Size Baseline
- Market: +0.5/0.75/1/1.25/1.5% Cereals Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine] +0.5/0.75/1/1.25/1.5% Meats Sell Price

### Court of Town Liberties (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: (building Ducal Staple II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: (building Ducal Staple III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: (building Ducal Staple IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +2/4/6/8/10 Popular Opinion Baseline, -1/-2/-3/-4/-5 Control Baseline

### Dragon Kiln (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; county holder culture: culture has Dragon Kilns innovation
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: culture has Dragon Kilns innovation; building requirement no great barracks project. L2: culture has Dragon Kilns innovation; (building Ducal Staple II or higher OR building Governance Hall II or higher OR building The Theodosian Walls OR building The Aurelian Walls). L3: culture has Dragon Kilns innovation; (building Ducal Staple III or higher OR building Governance Hall III or higher OR building The Theodosian Walls OR building The Aurelian Walls). L4-5: culture has Dragon Kilns innovation; (building Ducal Staple IV or higher OR building Governance Hall IV or higher OR building The Theodosian Walls OR building The Aurelian Walls)
- Barony/county: +1.3/1.3/1.6/1.6/1.9 Artisan Taxes /month, +5/10/15/20/25 Ceramics Production
- Holder: +4/6/8/10/12 Court grandeur baseline add, +0.2/0.3/0.4/0.5/0.6 Character capital county monthly prosperity growth add /month
- Market: +1% Ceramics Buy Price

## Endowment District

General Building EffectsEntire Duchy: Increases Religious Taxes; Provides Plague Resistance; Provides Piety; Provides Popular Opinion

can be replaced by another district.

### Endowment (4 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Monasticism. L2: innovation Monasticism; holding main building level 2+. L3: innovation Vaulting; holding main building level 3+. L4: innovation Bricks; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +0.4/0.7/1/1.3 Religious Taxes /month; +2.5/5/7.5/10% Religious Taxes, +2/3/4/5 Popular Opinion Baseline

### Consistory (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.4/0.7/1/1.3/1.6 Religious Taxes /month; +5/10/15/20/25% Religious Taxes

### Almonry General (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +4/8/12/16/20 Plague Resistance, +0.05/0.1/0.15/0.2/0.25 Growth towards Size Baseline /month
- Market: +0.5% Comforts Sell Price
- Needs → bonus: 10 Comforts → +1 Popular Opinion Baseline

### Pilgrimage Office (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25% Prosperity growth factor, -4/-8/-12/-16/-20 Travel Danger
- Holder: +5/10/15/20/25% Monthly Piety from Buildings

### Burial Site (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; DLC feature Legends of the dead
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +4/4/6/6/6 Popular Opinion Baseline, +5/10/15/20/25 Plague Resistance; [Ancestor Worship tenet] +1/1/2/3/3 Popular Opinion Baseline
- Holder: +0.3/0.4/0.5/0.75/1 Piety /month, +2/3/4/5/6 Court grandeur baseline add, +20/25/30/35/40% Legend Spread Chance, +10/12.5/15/17.5/20% Legitimacy Gain

### Charnel Grounds (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; rite has Sky Burials doctrine
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: rite has Sky Burials doctrine. L2: district level 2; rite has Sky Burials doctrine. L3: district level 3; rite has Sky Burials doctrine. L4-5: district level 4; rite has Sky Burials doctrine
- Barony/county: +0.4/0.7/1/1.3/1.6 Religious Taxes /month; +5 Popular Opinion Baseline, +5/10/15/20/25 Plague Resistance
- Holder: +0.3/0.4/0.5/0.75/1 Piety /month, -10/-12.5/-15/-17.5/-20% Stress Gain, +5/7.5/10/12.5/15 Clergy Opinion, +10/12.5/15/17.5/20% Legitimacy Gain

### Great Megalith (1 level)

- Available if: not tribal holding; castle, city or temple level 1+; rite has Megalithic Constructions tenet
- Cost: 175.5 Gold
- Build days: 2190
- Active only while: This County must follow a Faith that believes in the significance of Megaliths.
- Barony/county: +1 Religious Taxes /month; +5 Popular Opinion Baseline
- Holder: +10% Monthly Focused Learning Lifestyle Experience, +0.25 Piety /month, +5% Monthly Renown, +10% Naval Speed
- Needs → bonus: 10 Stone → +10% Prosperity growth factor

### Great Tower of Silence (1 level)

- Available if: not tribal holding; castle, city or temple level 1+; rite has Sky Burials doctrine
- Cost: 360 Gold
- Build days: 180
- Active only while: County Faith does not dispose of its dead like this; Liege's Faith allows your people to practice traditional burial without the need for a Tower of Silence; county holder: rite has Sky Burials doctrine
- Barony/county: +10 Popular Opinion Baseline, +10 Plague Resistance, +5 Control Baseline
- Holder: +10 Same Faith Opinion, +10 Zealot Vassal Opinion, +20% Zealot Vassal Tax Contribution, +20% Zealot Vassal Levy Contribution, +1 Piety /month, +20% Legend Spread Chance, +30% Legitimacy Gain

## Mustering Grounds District

General Building Effects; Provides military bonuses to your Ruler; Entire Duchy: Strengthens Stationed Men-at-Arms; Increases Fort Level; Increases Levies

can be replaced by another district.

### Mustering Grounds (4 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Stone Forts. L2: innovation Castle Baileys; holding main building level 2+. L3: innovation Castle Baileys; holding main building level 3+. L4: innovation Royal Armory; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district; +2.5/5/7.5/10% Stationed Men-at-Arms Damage, +2.5/5/7.5/10% Stationed Men-at-Arms Toughness, +5/10/15/20% Levy Size, +1/2/3/4 Additional fort level, -5/-10/-15/-20% Military district district construction time, -5/-10/-15/-20% Walls district district construction time, -5/-10/-15/-20% Border forts district district construction time

### Military Academies (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: -2.5/-3/-3.5/-4.25/-5% Stationed Men-at-Arms Reduced Maintenance, -2.5/-3/-3.5/-4.25/-5% Stationed Men-at-Arms Full Maintenance
- Holder: +2/3/4/5/6 Number of Knights, +4/8/12/16/20% Knight Effectiveness, -10/-15/-20/-25/-30% Men-at-Arms Recruitment Cost, +1/1/2/2/3 Size of Men-at-Arms Regiments

### Marches (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +25/37.5/50/75/100% Supply Limit, +25/37.5/50/75/100% Levy Reinforcement Rate, +25/37.5/50/75/100% Garrison Size, +25/37.5/50/62.5/75% Hostile Raid Time, +5/7.5/10/12.5/15 Defender Advantage, +2/2/4/4/6 Additional fort level, -10/-15/-20/-25/-30 Travel Danger, +7.5/9/10/12.5/15% Holding Taxes in Mountains, +7.5/9/10/12.5/15% Holding Taxes in Desert Mountains, +7.5/9/10/12.5/15% Holding Taxes in Hills

### Siege Works (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/10/15/15/20% Stationed Siege Weapon Siege Progress, +2.5/3.75/5/6.25/7.5 Stationed Siege Weapon Toughness, +2/2/4/4/6 Additional fort level, -0.15/-0.225/-0.3/-0.375/-0.45 Stationed Siege Weapon Reduced Maintenance, -0.15/-0.225/-0.3/-0.375/-0.45 Stationed Siege Weapon Full Maintenance
- Holder: -15/-22.5/-30/-37.5/-45% Siege Weapon Recruitment Cost

### Royal Armory (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +20/25/30/35/40% Levy Size, -2.5/-3.75/-5/-7.5/-10% Stationed Men-at-Arms Reduced Maintenance, -2.5/-3.75/-5/-7.5/-10% Stationed Men-at-Arms Full Maintenance, +2.5/2.5/5/5/7.5% Stationed Men-at-Arms Damage, +2.5/2.5/5/5/7.5% Stationed Men-at-Arms Toughness; [Metalworkers tradition] -10/-12.5/-15/-17.5/-20% Construction gold cost, -10/-12.5/-15/-17.5/-20% Holding construction gold cost, +2.5/2.5/5/5/7.5% Stationed Men-at-Arms Damage, +2.5/2.5/5/5/7.5% Stationed Men-at-Arms Toughness
- Holder: [Metalworkers tradition] +2/2/3/3/4 Prowess, +3/6/9/12/15% Knight Effectiveness

### Jousting Lists (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: -6/-7/-8/-9/-10% Stationed Men-at-Arms Reduced Maintenance, -6/-7/-8/-9/-10% Stationed Men-at-Arms Full Maintenance, +7.5/7.5/15/15/22.5% Stationed Heavy Cavalry Damage, +7.5/7.5/15/15/22.5% Stationed Heavy Cavalry Toughness, +15/15/22.5/22.5/30% Stationed Heavy Cavalry Screen, +15/15/22.5/22.5/30% Stationed Heavy Cavalry Pursuit, +5/5/10/10/15% Stationed Light Cavalry Damage, +5/5/10/10/15% Stationed Light Cavalry Toughness, +10/10/15/15/20% Stationed Light Cavalry Screen, +10/10/15/15/20% Stationed Light Cavalry Pursuit, +7.5/7.5/15/15/22.5% Stationed Elephant Cavalry Damage, +7.5/7.5/15/15/22.5% Stationed Elephant Cavalry Toughness, +5/5/10/10/15% Stationed Camel Cavalry Damage, +5/5/10/10/15% Stationed Camel Cavalry Toughness, +10/10/15/15/20% Stationed Camel Cavalry Screen, +10/10/15/15/20% Stationed Camel Cavalry Pursuit

### Blacksmiths (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: -6/-7/-8/-9/-10% Stationed Men-at-Arms Reduced Maintenance, -6/-7/-8/-9/-10% Stationed Men-at-Arms Full Maintenance, +2.5/2.5/5/5/7.5% Stationed Spearmen Damage, +7.5/7.5/15/15/22.5% Stationed Spearmen Toughness, +2.5/2.5/5/5/7.5% Stationed Heavy Infantry Damage, +7.5/7.5/15/15/22.5% Stationed Heavy Infantry Toughness; [Metalworkers tradition] +25/37.5/50/62.5/75% Supply Limit, +2.5/2.5/5/5/7.5% Stationed Spearmen Damage, +2.5/2.5/5/5/7.5% Stationed Spearmen Toughness, +2.5/2.5/5/5/7.5% Stationed Heavy Infantry Damage, +2.5/2.5/5/5/7.5% Stationed Heavy Infantry Toughness; [Coking innovation] +2.5/2.5/5/5/7.5% Stationed Spearmen Damage, +2.5/2.5/5/5/7.5% Stationed Spearmen Toughness, +2.5/2.5/5/5/7.5% Stationed Heavy Infantry Damage, +2.5/2.5/5/5/7.5% Stationed Heavy Infantry Toughness
- Holder: [Metalworkers tradition] +2/2/3/3/4 Prowess, +–/5/5/8/8% Spearmen Toughness, +–/5/5/8/8% Heavy Infantry Toughness

### Archery Ranges (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: -6/-7/-8/-9/-10% Stationed Men-at-Arms Reduced Maintenance, -6/-7/-8/-9/-10% Stationed Men-at-Arms Full Maintenance, +7.5/7.5/15/15/22.5% Stationed Archers Damage, +1.25/1.25/2.5/2.5/3.75% Stationed Archers Toughness, +10/10/15/15/20% Stationed Skirmishers Screen, +7.5/7.5/15/15/22.5% Stationed Skirmishers Damage, +5/5/10/10/15% Stationed Skirmishers Toughness, +10/10/15/15/20% Stationed Skirmishers Pursuit, +10/10/15/15/20% Stationed Archer Cavalry Screen, +5/5/10/10/15% Stationed Archer Cavalry Damage, +1.25/1.25/2.5/2.5/3.75% Stationed Archer Cavalry Toughness, +10/10/15/15/20% Stationed Archer Cavalry Pursuit

## Ducal Residence District

General Building Effects; Provides bonuses to your Ruler, like Prestige; Entire Duchy: Provides Prosperity Growth; Provides Popular Opinion

can be replaced by another district. Requires: household government.

### Ducal Residence (4 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Manorialism. L2: innovation Manorialism; holding main building level 2+. L3: innovation Vaulting; holding main building level 3+. L4: innovation Exotic Regalia; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +10/30/50/80 Settlement Size Baseline; +1/2/3/4 Popular Opinion Baseline, +2.5/5/7.5/10% Prosperity growth factor
- Holder: +0.1/0.2/0.3/0.4 Prestige /month, +1/2/3/4 Court grandeur baseline add

### Leisure Palace (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +5/7.5/10/12.5/15% Monthly Prestige, +15/20/25/30/35% Stress Loss, +5/10/15/20/25% Owned hostile scheme success chance add, +5/10/15/20/25% Owned personal scheme success chance add

### Royal Garden (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; county holder culture: culture has Garden Architects tradition
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: county holder culture: culture has Garden Architects tradition. L2: district level 2; county holder culture: culture has Garden Architects tradition. L3: district level 3; county holder culture: culture has Garden Architects tradition. L4-5: district level 4; county holder culture: culture has Garden Architects tradition
- Barony/county: +0.7/0.7/1/1/1.3 Civic Taxes /month; +4/4/6/6/8 Popular Opinion Baseline
- Holder: +5/7.5/10/12.5/15% Monthly Prestige, -10/-15/-20/-25/-30% Stress Gain, +4/6/8/10/12 Court grandeur baseline add

### Royal Forest (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.4/0.4/0.6/0.6/0.8 Hinterland Taxes /month; +4/4/6/6/8 Popular Opinion Baseline, +10/15/20/25/30% Prosperity growth factor

### Burial Site (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding; DLC feature Legends of the dead
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +4/4/6/6/6 Popular Opinion Baseline, +5/10/15/20/25 Plague Resistance; [Ancestor Worship tenet] +1/1/2/3/3 Popular Opinion Baseline
- Holder: +0.3/0.4/0.5/0.75/1 Piety /month, +2/3/4/5/6 Court grandeur baseline add, +20/25/30/35/40% Legend Spread Chance, +10/12.5/15/17.5/20% Legitimacy Gain

### Ducal Chase (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.4/0.7/1/1.3/1.6 Hinterland Taxes /month, +5/10/15/20/25 Furs Production, +5/10/15/20/25 Cured Meat Production
- Holder: +–/–/1/1/2 Number of Knights, +–/–/1/1/2 Prowess
- Market: +0.5% Horses Sell Price
- Needs → bonus: 10 Horses → +2% Knight Effectiveness

### Reception Rooms (5 levels)

- Available if: castle, city or temple level 1+; not tribal holding
- Cost: 175.5/247.5/247.5/360/360 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline
- Holder: +1/2/3/4/5 Courtier and Guest Opinion
- Market: +0.5% Comforts Sell Price; [Alcohol Permitted doctrine] +0.5% Alcohol Sell Price
- Needs → bonus: 10 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +1 Courtier and Guest Opinion; 10 Comforts → +1 Courtier and Guest Opinion
