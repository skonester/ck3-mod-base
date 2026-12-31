---
title: Great districts, trade posts and entrepôts
category: reference
tags: [buildings, great district, grand cathedral, great plaza, trade post, entrepot, kontor]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III game files (common/, localization/) via ck3-mod-base
---

District slots outside the normal set: Great Districts (raised through Great Projects), Trade Posts (owned by merchants and republics in other rulers' counties) and Entrepôts.

_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

How to read an entry: `a/b/c` lists the value at building level 1/2/3 (`–` = none at that level), a single number
applies at every level, and `L3: ...` is what level 3 requires. `[...]` before a modifier is its condition: a terrain, a
government, or the traditions, tenets and doctrines that switch it on. "Needs" are optional trade-good demands filled from
the local market; the bonus after `→` applies while the need is met. A condition in code font is a script
parameter with no named source.

## Great districts

### Capital Temple Complex

#### Capital Temple Complex (5 levels)

- Active only while: county holder: is mandala government
- Barony/county: +50/100/150/200/250 Settlement Size Baseline, +10% Stationed Men-at-Arms Damage, +15/25/35/40/–% Levy Size, +15/25/35/50/–% Garrison Size, +0.2/0.4/0.5/0.5/0.75 Religious Taxes /month; +0.1/0.15/0.2/0.3/0.4 Prosperity growth /month, +10/20/25/30/35% Religious Taxes, +50% Levy Size (from L5), +50% Garrison Size (from L5)
- Holder: +1/1/2/3/4 Domain Limit, +1/3/5/7/10 Court grandeur baseline add, +1/2/8/16/28 Maximum Vassal Limit, +1/2/3/5/7 Maximum Domain Limit, +0.1/0.15/0.2/0.25/0.35 Character capital county monthly control change add /month, +–/–/15/20/30% Diplomatic Range
- Market: [Arabic pillar or Eastern Roman pillar or Chinese pillar or Israelite pillar or 6 others] +1.5% Incense Sell Price; [Akan pillar or Dravidian pillar or Frankish pillar or Goidelic pillar or 7 others] +1.5% Gold Sell Price; [Balto-Finnic pillar or Berber pillar or Central Germanic pillar or Hmongic pillar or 13 others] +1.5% Silver Sell Price; [Burman pillar or Indo-Aryan pillar] +1.5% Gems Sell Price; [Samhanic pillar] +1.5% Ceramics Sell Price; [Tai pillar or Ainuic pillar] +1.5% Lacquerware Sell Price; [Baltic pillar or West Slavic pillar] +1.5% Amber Sell Price; [Brythonic pillar or Central African pillar or Buyeo pillar or Qiangic pillar or 5 others] +1.5% Copper Sell Price; [East African pillar or Phoenician pillar or Nivkh pillar] +1.5% Ivory Sell Price; [Austronesian pillar] +1.5% Spices Sell Price; [Tibetan pillar] +1.5% Medicaments Sell Price
- Needs → bonus: 5 Stone → +10 Settlement Size Baseline; 5 Incense [Arabic pillar or Eastern Roman pillar or Chinese pillar or Israelite pillar or 6 others] → +1 Popular Opinion Baseline; 5 Gold [Akan pillar or Dravidian pillar or Frankish pillar or Goidelic pillar or 7 others] → +1 Popular Opinion Baseline; 5 Silver [Balto-Finnic pillar or Berber pillar or Central Germanic pillar or Hmongic pillar or 13 others] → +1 Popular Opinion Baseline; 5 Gems [Burman pillar or Indo-Aryan pillar] → +1 Popular Opinion Baseline; 5 Ceramics [Samhanic pillar] → +1 Popular Opinion Baseline; 5 Lacquerware [Tai pillar or Ainuic pillar] → +1 Popular Opinion Baseline; 5 Amber [Baltic pillar or West Slavic pillar] → +1 Popular Opinion Baseline; 5 Copper [Brythonic pillar or Central African pillar or Buyeo pillar or Qiangic pillar or 5 others] → +1 Popular Opinion Baseline; 5 Ivory [East African pillar or Phoenician pillar or Nivkh pillar] → +1 Popular Opinion Baseline; 5 Spices [Austronesian pillar] → +1 Popular Opinion Baseline; 5 Medicaments [Tibetan pillar] → +1 Popular Opinion Baseline

### The Great Wall

#### The Great Wall (1 level)

- Barony/county: +1 Fort level, +10% Hostile Raid Time, +2 Defender Advantage

### The Great Wall

#### The Great Wall (1 level)

- Barony/county: +5 Fort level, +50% Hostile Raid Time, +5% Stationed Men-at-Arms Toughness, +8 Defender Advantage

### The Great Wall

#### The Great Wall (1 level)

- Barony/county: +5 Fort level, +50% Hostile Raid Time, +5% Stationed Men-at-Arms Toughness, +8 Defender Advantage

### The Great Wall

#### The Great Wall (1 level)

- Barony/county: +5 Fort level, +50% Hostile Raid Time, +5% Stationed Men-at-Arms Toughness, +8 Defender Advantage

### Romanesque Grand Cathedral

#### Romanesque Grand Cathedral (3 levels)

- Active only while: has spiritual fulfillment type = Christian fulfillment; is ecclesiastical government
- Barony/county: +10/30/60 Settlement Size Baseline, +10 Books & Paper Production; +10/20/30% Prosperity growth factor, +10/15/20 Control Baseline, +10/15/20% Religious Taxes
- Holder: +0.25/0.5/0.75 Piety /month, +10/15/20 Zealot Vassal Opinion
- Market: -1% Books & Paper Buy Price, +1% Jewelry Sell Price
- Needs → bonus: 5 Jewelry [without Asceticism tenet] → +0.1 Religious Taxes /month

### Great Plaza District

General Building Effects; Increases Settlement Size; Provides Civic Taxes; Provides Commerce and Urban Taxes; Provides Prosperity; Provides Popular Opinion; Only available in the Republic's Capital

#### Great Plaza District (4 levels)

- Barony/county: +1/2/3/4 Building slots for host district, +1/2/3/4 Control Baseline
- Needs → bonus: 10 Books & Paper → +0.25 Civic Taxes /month

#### Grand Basilica (5 levels)

- Available if: culture has Civic Religion tradition
- Barony/county: +0.4/0.7/1/1.3/1.6 Civic Taxes /month
- Holder: +0.01/0.02/0.04/0.08/0.16 Renown /month
- Market: +0.5/0.75/1/1.25/1.5% Books & Paper Sell Price
- Needs → bonus: 10 Incense → +2% Monthly Piety; 10 Luxury Items [without Asceticism tenet] → +10 Settlement Size Baseline; 5 Luxury Items [Asceticism tenet] → +5 Settlement Size Baseline

#### Communal Loggia (5 levels)

- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +2/4/6/8/10 Trade Capacity
- Needs → bonus: 10 Comforts → +0.2 Urban Taxes /month

#### Hall of Statutes (5 levels)

- Barony/county: +2/4/6/8/10 Popular Opinion Baseline
- Needs → bonus: 10 Books & Paper → +2 Popular Opinion Baseline

#### Great Council Chamber (5 levels)

- Barony/county: +0.2/0.4/0.6/0.8/1 Civic Taxes /month, +4/8/12/16/20% Civic Taxes
- Needs → bonus: 10 Textiles → +4% Civic Taxes

#### Public Debt Office (5 levels)

- Barony/county: +4/8/12/16/20% Urban Taxes, +0.005/0.01/0.015/0.02/0.025 Prosperity per Settlement Size Level /month
- Holder: +2/4/6/8/10% Mercenary Hire Duration, +–/–/–/1/2 Mercenary Limit
- Needs → bonus: 5 Precious Metals → -3% Mercenary Hire Cost

#### Civic Hospital (5 levels)

- Barony/county: +2/4/6/8/10 Plague Resistance; +0.1/0.1/0.2/0.2/0.3 Growth towards Popular Opinion Baseline /month
- Market: +0.5/0.75/1/1.25/1.5% Medicaments Sell Price
- Needs → bonus: 10 Medicaments → +0.2 Civic Taxes /month

#### Public Weigh House (5 levels)

- Barony/county: +0.2/0.4/0.6/0.8/1 Commerce Taxes /month
- Holder: +2/4/6/8/10 Trade Competitiveness
- Market: +0.75% Trade Goods Sell Price
- Needs → bonus: 5 Iron → +0.2 Commerce Taxes /month

#### Civic Clock Tower (5 levels)

- Requires: L1: innovation Urbanization
- Barony/county: +0.02/0.04/0.06/0.08/0.1 Growth towards Size Baseline /month
- Holder: +2/4/6/8/10% Monthly Prestige
- Needs → bonus: 5 Copper → +2% Growth towards Size Baseline /month

#### Civic Ward (5 levels)

- Barony/county: -10% Construction time, -3/-6/-9/-12/-15% Patrician district district construction gold cost, -3/-6/-9/-12/-15% Entertainment district district construction gold cost
- Market: +0.5/0.75/1/1.25/1.5% Stone Sell Price, +0.5/0.75/1/1.25/1.5% Wood Sell Price

#### League Chapter House (5 levels)

- Barony/county: +0.1/0.2/0.3/0.4/0.5 Commerce Taxes /month
- Market: +0.5/0.75/1/1.25/1.5% Glass Sell Price, +0.5/0.75/1/1.25/1.5% Ceramics Sell Price, +0.5/0.75/1/1.25/1.5% Jewelry Sell Price
- Needs → bonus: 5 Luxury Items [without Asceticism tenet] → +0.1 Commerce Taxes /month; 2 Luxury Items [Asceticism tenet] → +0.05 Commerce Taxes /month

#### Podestà's Residence (5 levels)

- Barony/county: +0.025/0.05/0.075/0.1/0.125 Growth towards Control Baseline /month
- Holder: +2/4/6/8/10 House Opinion
- Market: +0.5/0.75/1/1.25/1.5% Sugar Sell Price, +0.5/0.75/1/1.25/1.5% Spices Sell Price
- Needs → bonus: 5 Luxury Consumables [without Asceticism tenet] → +15 Settlement Size Baseline; 2 Luxury Consumables [Asceticism tenet] → +7.5 Settlement Size Baseline

#### Fountains (5 levels)

- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +1/2/3/4/5 Plague Resistance, +2/4/6/8/10% Prosperity growth factor
- Market: +0.5/0.75/1/1.25/1.5% Grain Sell Price, +0.5/0.75/1/1.25/1.5% Millet Sell Price, +0.5/0.75/1/1.25/1.5% Rice Sell Price

#### Patron Saint Sanctuary (5 levels)

- Barony/county: +1/2/4/6/8 Popular Opinion Baseline
- Holder: +0.02/0.04/0.06/0.08/0.1 Piety /month
- Market: +0.5/0.75/1/1.25/1.5% Incense Sell Price
- Needs → bonus: 10 Incense → +0.01 Piety /month; 10 Wine [Transubstantiation tenet or Communion tenet & without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +2 Popular Opinion Baseline

### The Forbidden City

#### The Forbidden City (1 level)

- Available if: not tribal holding
- Build days: 2190
- Requires: innovation Public Works
- Barony/county: +30% Civic Taxes
- Holder: +10 Court grandeur baseline add, +10% Monthly Renown, +1 Diplomacy per Level of Influence, +5 Courtly Vassal Opinion, +10% Monthly Influence; [government uses governor efficiency] +4% Governor Efficiency in the Realm
- Market: +1% Silk Sell Price, +1% Lacquerware Sell Price, +1% Ceramics Sell Price
- Needs → bonus: 5 Silk/Lacquerware [without Asceticism tenet] → +0.05 Prestige /month; 5 Ceramics → +4% Prosperity growth factor

## Trade posts

### Trade Post District

Patrician Owner; Provides Trade and Domicile bonuses; Access to local Culture's Men-at-Arms; Can negotiate Alliance with the County Holder; Can start Trade Routes from this Holding; May use the Conquer Trade County Casus Belli; Local Effects; Provides County Control; Provides Commerce Taxes; Relies on Merchant imports for some of its Needs

#### Trade Office (4 levels)

- Cost: 50/100/200/400 Gold
- Build days: 90
- Barony/county: +1/2/4/6 Building slots for host district; +5/10/15/20% Commerce Taxes
- Holder: +0.1/0.15/0.2/0.25 Domicile Income /month, +2/4/6/8 Trade Competitiveness

#### Kontor (3 levels)

- Available if: in some cases: trade post owner: is hanseatic league member
- Cost: 50/75/125 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3
- Active only while: in some cases: trade post owner: is hanseatic league member
- Barony/county: +5/10/15% Prosperity growth factor, -5/-10/-15% Construction gold cost, +0.0005/0.001/0.0015 Trade Goods Sell Price
- Holder: +1/3/5 Trade Competitiveness, +1/2/3% Trade Capacity

#### Arsenal (3 levels)

- Available if: in some cases: trade post owner: gdp is trade league member
- Cost: 50/75/125 Gold
- Build days: 90
- Requires: L1: in some cases: trade post owner: gdp league can build arsenals. L2: district level 2; in some cases: trade post owner: gdp league can fortify arsenals. L3: district level 3; in some cases: trade post owner: gdp league can build great arsenals
- Active only while: in some cases: trade post owner: gdp is trade league member
- Barony/county: +2/5/8% Stationed Men-at-Arms Damage, +1/2/3 Stationed Men-at-Arms Control
- Holder: +1 Number of Knights, +5/10/15% Knight Effectiveness, +1/2/4% Levy Size, +1 Trade Competitiveness per Knight (from L2), +1 Max Men-at-Arms Regiments (from L3)

#### League Treasury (3 levels)

- Available if: in some cases: trade post owner: gdp is trade league member
- Cost: 50/75/125 Gold
- Build days: 90
- Requires: L1: in some cases: trade post owner: gdp league can build arsenals. L2: district level 2; in some cases: trade post owner: gdp league can fortify arsenals. L3: district level 3; in some cases: trade post owner: gdp league can build great arsenals
- Active only while: in some cases: trade post owner: gdp is trade league member
- Barony/county: +1/3/5% Prosperity growth factor
- Holder: +0.1/0.2/0.3 Urban Income /month, +0.01/0.02/0.03 Character capital county monthly prosperity growth add /month, +1% Monthly Income from Trade (from L2)

#### Consulate (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +1/2/3/4/5 Monthly Focused Diplomacy Lifestyle Experience
- Needs → bonus: 10 Luxury Items → +1 Popular Opinion Baseline, +0.05 Domicile Prestige /month

#### Recruitment Office (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: -3/-6/-9/-12/-15% Men-at-Arms Recruitment Cost

#### Office of Foreign Stipendiaries (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +1 Mercenary Limit, -3/-6/-9/-12/-15% Mercenary Hire Cost, +–/–/–/5/10% Mercenary Hire Duration

#### Counting House (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Commerce Taxes /month
- Holder: +1/1/2/2/3% Monthly Income from Trade
- Needs → bonus: 10 Books & Paper → +0.15 Domicile Income /month

#### Treasurer's Office (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Commerce Taxes /month
- Holder: +2/3/4/5/6% Domicile Income
- Needs → bonus: 5 Precious Metals → +1 Control Baseline, +0.05 Domicile Prestige /month

#### Watchtower (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Fort level; +1/2/3/4/5 Control Baseline
- Holder: +0.1/0.15/0.2/0.25/0.3 Domicile Income /month, +2/4/6/8/10% Men-at-Arms Damage, +1/2/3/4/5% Men-at-Arms Toughness

#### Shipyard (5 levels)

- Available if: is coastal
- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: is coastal
- Barony/county: +1/2/3/4/5% Prosperity growth factor
- Holder: +1/1/2/2/3 Route Length
- Market: +0.25/0.5/0.75/1/1.25% Fish Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Fish Buy Price, +0.25/0.5/0.75/1/1.25% Hemp Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Hemp Buy Price
- Needs → bonus: 10 Carpentries → +0.1 Commerce Taxes /month, +1 Trade Capacity

#### Merchant Guesthouse (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month
- Holder: +1/1/2/2/3 Route Length
- Market: +0.25/0.5/0.75/1/1.25% Books & Paper Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Books & Paper Buy Price, +0.25/0.5/0.75/1/1.25% Sugar Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Sugar Buy Price, +0.25/0.5/0.75/1/1.25% Dyes Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Dyes Buy Price
- Needs → bonus: 10 Olive Oil [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] → +0.1 Domicile Income /month; 10 Tea [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] → +0.1 Domicile Income /month; 10 Fruit [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] → +0.1 Domicile Income /month; 10 Honey [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] → +0.1 Domicile Income /month; 10 Cheese [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] → +0.1 Domicile Income /month

#### Warehouse (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25 Settlement Size Baseline
- Holder: +1/2/3/4/5 Trade Capacity
- Market: +0.25/0.5/0.75/1/1.25% Stone Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Stone Buy Price, +0.25/0.5/0.75/1/1.25% Wood Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Wood Buy Price

#### Store Cells (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Control Baseline
- Holder: +0.05/0.1/0.15/0.2/0.25 Domicile Prestige /month
- Market: +0.25/0.5/0.75/1/1.25% Ceramics Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Ceramics Buy Price, +0.25/0.5/0.75/1/1.25% Glass Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Glass Buy Price, +0.25/0.5/0.75/1/1.25% Jewelry Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Jewelry Buy Price, +0.25/0.5/0.75/1/1.25% Lacquerware Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Lacquerware Buy Price
- Needs → bonus: 5 Precious Metals → +0.1 Urban Taxes /month, +0.1 Domicile Income /month

#### Grain Bins (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5% Growth towards Size Baseline /month
- Market: +0.25/0.5/0.75/1/1.25% Grain Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Grain Buy Price, +0.25/0.5/0.75/1/1.25% Millet Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Millet Buy Price, +0.25/0.5/0.75/1/1.25% Rice Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Rice Buy Price
- Needs → bonus: 10 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +10 Settlement Size Baseline, +0.1 Domicile Income /month; 10 Luxury Consumables [Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +10 Settlement Size Baseline, +0.1 Domicile Income /month

#### Cellar (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline
- Holder: +1/2/3/4/5 Trade Capacity
- Market: +0.25/0.5/0.75/1/1.25% Beer Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Beer Buy Price, +0.25/0.5/0.75/1/1.25% Wine Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Wine Buy Price, +0.25/0.5/0.75/1/1.25% Fruit Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Fruit Buy Price
- Needs → bonus: 3 Cereals → +10 Food Supply, +0.05 Domicile Piety /month

#### Preserve Room (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25 Settlement Size Baseline
- Holder: +2/4/6/8/10% Stress Loss
- Market: +0.25/0.5/0.75/1/1.25% Salt Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Salt Buy Price, +0.25/0.5/0.75/1/1.25% Cured Meat Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Cured Meat Buy Price, +0.25/0.5/0.75/1/1.25% Cheese Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Cheese Buy Price, +0.25/0.5/0.75/1/1.25% Olive Oil Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Olive Oil Buy Price, +0.25/0.5/0.75/1/1.25% Honey Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Honey Buy Price

#### Loom Hall (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Commerce Taxes /month
- Holder: +0.1/0.15/0.2/0.25/0.3 Commerce Income /month
- Market: +0.25/0.5/0.75/1/1.25% Flax Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Flax Buy Price, +0.25/0.5/0.75/1/1.25% Wool Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Wool Buy Price, +0.25/0.5/0.75/1/1.25% Cotton Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Cotton Buy Price, +0.25/0.5/0.75/1/1.25% Silk Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Silk Buy Price, +0.25/0.5/0.75/1/1.25% Textiles Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Textiles Buy Price
- Needs → bonus: 5 Fabric → +0.1 Commerce Taxes /month, +0.05 Domicile Prestige /month

#### Tanners' Stables (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: -1/-2/-3/-4/-5% Construction gold cost
- Holder: +1/2/3/4/5% Travel Speed, +1/2/3/4/5% Travel Safety
- Market: +0.25/0.5/0.75/1/1.25% Cattle Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Cattle Buy Price, +0.25/0.5/0.75/1/1.25% Horses Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Horses Buy Price, +0.25/0.5/0.75/1/1.25% Furs Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Furs Buy Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.25/0.5/0.75/1/1.25% Leather Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Leather Buy Price
- Needs → bonus: 10 Beasts of Burden → +0.1 Commerce Taxes /month, +1 Trade Capacity

#### Forge Yard (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +2/4/6/8/10% Commerce Taxes
- Holder: +2/3/4/5/6% Domicile Income
- Market: +0.25/0.5/0.75/1/1.25% Iron Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Iron Buy Price, +0.25/0.5/0.75/1/1.25% Copper Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Copper Buy Price, +0.25/0.5/0.75/1/1.25% Gold Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Gold Buy Price, +0.25/0.5/0.75/1/1.25% Silver Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Silver Buy Price

#### Gem Exchange (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5% Prosperity growth factor
- Holder: +0.05/0.1/0.15/0.2/0.25 Domicile Prestige /month, +1/1/2/2/3 Republican Ruler Opinion
- Market: +0.25/0.5/0.75/1/1.25% Alum Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Alum Buy Price, +0.25/0.5/0.75/1/1.25% Amber Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Amber Buy Price, +0.25/0.5/0.75/1/1.25% Jade Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Jade Buy Price, +0.25/0.5/0.75/1/1.25% Gems Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Gems Buy Price, +0.25/0.5/0.75/1/1.25% Ivory Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Ivory Buy Price
- Needs → bonus: 5 Precious Stones → +0.1 Commerce Taxes /month, +0.1 Domicile Income /month

#### Apothecary Guild (5 levels)

- Cost: 50/75/125/200/300 Gold
- Build days: 90
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +2/4/6/8/10 Plague Resistance
- Market: +0.25/0.5/0.75/1/1.25% Spices Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Spices Buy Price, +0.25/0.5/0.75/1/1.25% Incense Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Incense Buy Price, +0.25/0.5/0.75/1/1.25% Medicaments Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Medicaments Buy Price, +0.25/0.5/0.75/1/1.25% Tea Sell Price, -0.25/-0.5/-0.75/-1/-1.25% Tea Buy Price
- Needs → bonus: 10 Medicaments → +1 Popular Opinion Baseline, +2% Domicile Income

## Entrepôt

### Entrepôt District

General Building Effects; Acts as an Entrepôt for resale of Trade Goods; Buildings determine which Trade Goods can be resold; Cannot be constructed

#### Entrepôt District (4 levels)

- Cost: 300/600/900/1200 Gold
- Build days: 180/240/300/360
- Requires: L2: innovation Coinage; Requires level 2 of the Holding District. L3: innovation Merchant Law; Requires level 3 of the Holding District. L4: innovation Promissory Notes; Requires level 4 of the Holding District
- Barony/county: +1/2/3/4 Building slots for host district, +20/40/60/80 Settlement Size Baseline

#### Aromatic Entrepôt (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.5% Spices Sell Price, +0.5% Tea Sell Price, +0.5% Sugar Sell Price, +0.5% Incense Sell Price
- Needs → bonus: 5 Spices → +5 Resells Spices; 5 Tea → +5 Resells Tea; 5 Sugar → +5 Resells Sugar; 5 Incense → +5 Resells Incense

#### Mercers' Entrepôt (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.5% Silk Sell Price, +0.5% Textiles Sell Price, +0.5% Ceramics Sell Price, +0.5% Glass Sell Price
- Needs → bonus: 5 Silk → +5 Resells Silk; 5 Textiles → +5 Resells Textiles; 5 Ceramics → +5 Resells Ceramics; 5 Glass → +5 Resells Glass

#### Additive Entrepôt (5 levels)

- Cost: 60/120/240/480/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.5% Salt Sell Price, +0.5% Dyes Sell Price, +0.5% Alum Sell Price
- Needs → bonus: 5 Salt → +5 Resells Salt; 5 Dyes → +5 Resells Dyes; 5 Alum → +5 Resells Alum

#### Fabric Entrepôt (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.5% Cotton Sell Price, +0.5% Furs Sell Price
- Needs → bonus: 5 Cotton → +5 Resells Cotton; 5 Furs → +5 Resells Furs

#### Jewelers' Entrepôt (5 levels)

- Cost: 120/240/480/720/1080 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.5% Jewelry Sell Price, +0.5% Ivory Sell Price, +0.5% Gold Sell Price, +0.5% Silver Sell Price, +0.5% Amber Sell Price, +0.5% Jade Sell Price
- Needs → bonus: 5 Jewelry → +5 Resells Jewelry; 5 Ivory → +5 Resells Ivory; 5 Gold → +5 Resells Gold; 5 Silver → +5 Resells Silver; 5 Amber → +5 Resells Amber; 5 Jade → +5 Resells Jade
