---
title: Economic and settlement districts
category: reference
tags: [buildings, economic, guild, market, port, villages, manor houses, housing, patrician]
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

## Guild District

General Building Effects; High Artisan Taxes; Turns raw Goods into Guild Goods, Prosperity, and Taxes; Relies on Merchant imports for its Needs

Track: urban. Unlocked by: Housing District. can be replaced by another district.

### Guild District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L2: innovation Craft Ordinances; holding main building level 2+. L3: innovation Guilds; holding main building level 3+. L4: innovation Bricks; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +10/30/50/80 Settlement Size Baseline, +0.25/0.5/0.75/1 Artisan Taxes /month; [Silk Road Entrepreneurs tradition & Oasis] +1 Building slots for host district; [Expert Artisans tradition] +1 Building slots for host district; [Civic Religion tradition] +2 Building slots for host district
- Needs → bonus: 10 Olive Oil [Civic Religion tradition] → +10 Settlement Size Baseline

### Brewers' Guild (5 levels)

- Available if: not rite has Alcohol Forbidden doctrine
- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.15/0.3/0.45/0.6/0.75 Artisan Taxes /month; [Brewing Culture tradition] +1/2/3/4/5 Popular Opinion Baseline; [Ritual Celebrations tenet] +1/2/3/4/5 Popular Opinion Baseline
- Market: +0.5% Grain Sell Price, +0.5% Fruit Sell Price, +0.5% Honey Sell Price
- Needs → bonus: 30 Grain/Fruit → +40 Beer Production, +0.01 Prosperity growth /month; 30 Honey [Mead Brewing innovation] → +40 Beer Production, +0.01 Prosperity growth /month; 30 Rice [Rice Wine Brewing innovation] → +40 Wine Production, +0.01 Prosperity growth /month

### Weavers' Guild (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: +0.25% Fabric Sell Price, +0.5% Alum Sell Price, +0.5% Dyes Sell Price
- Needs → bonus: 60 Fabric → +80 Textiles Production, +0.01 Prosperity growth /month; 5 Alum/Dyes → +8% Textiles Production, +2% Artisan Taxes

### Carpenters' Guild (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.15/0.3/0.45/0.6/0.75 Artisan Taxes /month, -2/-4/-6/-8/-10% Construction gold cost
- Market: +0.5% Wood Sell Price
- Needs → bonus: 30 Wood → +0.01 Prosperity growth /month

### Butchers' Guild (5 levels)

- Available if: building requirement meat allowed
- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.15/0.3/0.45/0.6/0.75 Artisan Taxes /month
- Market: +0.5% Cattle Sell Price, +0.5% Salt Sell Price
- Needs → bonus: 30 Cattle → +60 Cured Meat Production, +0.01 Prosperity growth /month; 30 Salt → +10% Cured Meat Production, +0.01 Prosperity growth /month

### Builders' Guild (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: +0.5% Wood Sell Price, +0.5% Stone Sell Price, +0.5% Glass Sell Price (from L3)
- Needs → bonus: 30 Wood → -5% Construction time; 30 Stone → -5% Patrician district district construction gold cost, -5% Temple district district construction gold cost, -5% Border forts district district construction gold cost, -5% Walls district district construction gold cost; 30 (from L3) Glass → -5% Patrician district district construction gold cost (from L3), -5% Temple district district construction gold cost (from L3)

### Tanners' Guild (5 levels)

- Available if: not rite has Nothing of the Slain doctrine
- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: +0.5% Cattle Sell Price, +0.5% Salt Sell Price, +0.5% Alum Sell Price, +0.5% Wood Sell Price
- Needs → bonus: 30 Cattle → +60 Leather Production, +0.01 Prosperity growth /month; 30 Salt/Alum → +50% Leather Production, +2% Artisan Taxes; 30 Wood → +10% Leather Production, +2% Artisan Taxes

### Parchment Workshop (5 levels)

- Available if: not rite has Nothing of the Slain doctrine
- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5% Leather Sell Price
- Needs → bonus: 30 Leather [without Nothing of the Slain doctrine] → +60 Books & Paper Production, +0.01 Prosperity growth /month

### Blacksmiths' Guild (5 levels)

- Available if: not region Toledo Bladesmiths
- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: +0.5% Base Metals Sell Price
- Needs → bonus: 5 Base Metals [without Damascus Steel innovation] → +0.01 Prosperity growth /month, +5% Stationed Men-at-Arms Damage, +5% Stationed Men-at-Arms Toughness; 5 Base Metals [Damascus Steel innovation] → +0.01 Prosperity growth /month, +7.5% Stationed Men-at-Arms Damage, +7.5% Stationed Men-at-Arms Toughness

### Bladesmiths of Toledo (5 levels)

- Available if: region Toledo Bladesmiths
- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2; building Guild Workshops II or higher. L3: district level 3; building Guild Workshops II or higher. L4: district level 4; building Guild Workshops III or higher. L5: district level 4; building Guild Workshops IV or higher
- Barony/county: +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: +0.5% Base Metals Sell Price
- Needs → bonus: 5 Base Metals [without Damascus Steel innovation] → +0.01 Prosperity growth /month, +7.5% Stationed Men-at-Arms Damage, +7.5% Stationed Men-at-Arms Toughness; 5 Base Metals [Damascus Steel innovation] → +0.01 Prosperity growth /month, +10% Stationed Men-at-Arms Damage, +10% Stationed Men-at-Arms Toughness

### Silk Weaver's Guild (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: +0.25% Silk Sell Price, +0.5% Alum Sell Price, +0.5% Dyes Sell Price
- Needs → bonus: 10 Silk → +40 Textiles Production, +0.01 Prosperity growth /month; 5 Alum/Dyes → +8% Textiles Production, +2% Artisan Taxes

### Glassmakers' Guild (5 levels)

- Available if: innovation Glassmaking
- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: district level 2. L2: district level 2; innovation Glassmaking. L3: district level 3; innovation Glassmaking. L4-5: district level 4; innovation Glassmaking
- Barony/county: +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: +0.5% Wood Sell Price
- Needs → bonus: 30 Wood → +10 Glass Production, +0.01 Prosperity growth /month

### Goldsmiths' Guild (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +0.02/0.04/0.06/0.08/0.1 Prosperity growth /month, +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: +0.5% Precious Stones Sell Price, +0.5% Precious Metals Sell Price, +1% Jewelry Buy Price
- Needs → bonus: 15 Precious Stones/Precious Metals → +30 Jewelry Production, +0.01 Prosperity growth /month

### Lacquerers' Guild (5 levels)

- Available if: innovation Lacquerware
- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: district level 2. L2: district level 2; innovation Lacquerware. L3: district level 3; innovation Lacquerware. L4-5: district level 4; innovation Lacquerware
- Barony/county: +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: +0.5% Wood Sell Price, +0.5% Dyes Sell Price
- Needs → bonus: 30 Wood → +15 Lacquerware Production, +0.01 Prosperity growth /month; 5 Dyes → +10% Lacquerware Production, +2% Artisan Taxes

### Potters' Guild (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: +0.5% Stone Sell Price, +0.5% Wood Sell Price, +0.5% Dyes Sell Price, +0.5% Salt Sell Price, +0.5% Copper Sell Price
- Needs → bonus: 30 Stone → +15 Ceramics Production, +0.01 Prosperity growth /month; 5 Wood → +5% Ceramics Production, +2% Artisan Taxes; 5 Dyes/Salt/Copper → +8% Ceramics Production, +2% Artisan Taxes

### Apothecaries' Guild (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.15/0.3/0.45/0.6/0.75 Artisan Taxes /month
- Market: +0.5% Comforts Sell Price, +0.5% Luxury Consumables Sell Price
- Needs → bonus: 30 Comforts → +20 Medicaments Production, +0.01 Prosperity growth /month; 15 Luxury Consumables → +20 Incense Production, +0.3 Artisan Taxes /month, +0.01 Prosperity growth /month

### Guild Hall (5 levels)

- Cost: 45/90/180/360/720 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: district level 4; (building Brewers' Guild V OR building Carpenters' Guild V OR building Butchers' Guild V OR building Builders' Guild V OR building Tanners' Guild V OR building Parchment Workshop V OR building Blacksmiths' Guild V OR building Weavers' Guild V OR building Silk Weaver's Guild V OR building Glassmakers' Guild V OR building Goldsmiths' Guild V). L2-5: district level 4
- Barony/county: +0.02/0.04/0.06/0.08/0.1 Prosperity growth /month, +0.45/0.75/1.05/1.35/1.65 Artisan Taxes /month, +10/20/30/40/50 Settlement Size Baseline
- Holder: +0.1/0.2/0.3/0.4/0.5 Prestige /month
- Market: +0.5% Books & Paper Sell Price, +0.5% Luxury Consumables Sell Price (from L3), +0.5% Precious Metals Sell Price (from L4), +0.5% Luxury Items Sell Price (from L5); [without Natural Primitivism tenet or Nothing of the Slain doctrine] +0.5% Clothes Sell Price (from L2); [Nothing of the Slain doctrine] +0.5% Textiles Sell Price (from L2)
- Needs → bonus: 10 Books & Paper → +10% Books Production, +10% Beer Production, +10% Cured Meat Production, +10% Leather Production, +10% Textiles Production, +10% Jewelry Production, +10% Glass Production, +2% Artisan Taxes; 10 (from L2) Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine] → +0.2 Prestige /month (from L2); 10 (from L2) Textiles [Nothing of the Slain doctrine] → +0.2 Prestige /month (from L2); 10 (from L3) Luxury Consumables → +10 Settlement Size Baseline (from L3), +0.02 Growth towards Size Baseline /month (from L3); 10 (from L4) Precious Metals → +0.15 Artisan Taxes /month (from L4); 10 (from L5) Luxury Items → +0.02 Prosperity per Settlement Size Level /month (from L5)

### Carpet Workshop (5 levels)

- Available if: innovation Carpet Weaving
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2; innovation Carpet Weaving. L3: district level 3; innovation Carpet Weaving. L4-5: district level 4; innovation Carpet Weaving
- Barony/county: +0.3/0.525/0.75/0.975/1.2 Artisan Taxes /month
- Market: +0.5% Wool Sell Price
- Needs → bonus: 10 Wool → +1 Court grandeur baseline add, +0.01 Prosperity growth /month

### Notary Office (5 levels)

- Available if: culture has Roman Law tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2; No other notary office exists in the Province: only one Notary Office (in the Bureaucratic District or the Guild District) can be built. L3: district level 3; No other notary office exists in the Province: only one Notary Office (in the Bureaucratic District or the Guild District) can be built. L4-5: district level 4; No other notary office exists in the Province: only one Notary Office (in the Bureaucratic District or the Guild District) can be built
- Barony/county: +5/7.5/10/12.5/15% Artisan Taxes, +1/2/3/4/5 Control Baseline; [Roman Law tradition] +2/4/6/8/10 Popular Opinion Baseline
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Books & Paper → +1% Artisan Taxes

### Court of Law (5 levels)

- Available if: culture has Roman Law tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: No other court of law exists in the Province: only one Court of Law (in the Bureaucratic District or the Guild District) can be built. L3: district level 3; No other court of law exists in the Province: only one Court of Law (in the Bureaucratic District or the Guild District) can be built. L4-5: district level 4; No other court of law exists in the Province: only one Court of Law (in the Bureaucratic District or the Guild District) can be built
- Barony/county: +1/2/3/4/5 Control Baseline; [Equitable tradition] +1/2/3/4/5 Popular Opinion Baseline; [Roman Law tradition] +2/4/6/8/10 Popular Opinion Baseline
- Holder: +4/8/12/16/20% Civic Taxes
- Market: +0.5% Precious Metals Sell Price
- Needs → bonus: 5 Precious Metals → +1 Control Baseline

### Scribe Shop (5 levels)

- Available if: culture has Civic Religion tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Artisan Taxes /month, +20/30/40/50/60 Books & Paper Production; [Block Printing innovation] +0.02/0.02/0.03/0.03/0.04 Growth towards Control Baseline /month, +0.02/0.02/0.03/0.03/0.04 Prosperity growth /month
- Market: +0.5% Dyes Sell Price
- Needs → bonus: 10 Dyes → +0.1 Artisan Taxes /month

### Scholarly Guilds (5 levels)

- Available if: culture has Civic Religion tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +0.01/0.02/0.03/0.04/0.05 Piety /month
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Books & Paper → +0.1 Civic Taxes /month

### Soup Kitchen (5 levels)

- Available if: culture has Civic Religion tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2; No other soup kitchen exists in the Province: only one Soup Kitchen (in the Religious Enclave or the Guild District) can be built. L3: district level 3; No other soup kitchen exists in the Province: only one Soup Kitchen (in the Religious Enclave or the Guild District) can be built. L4-5: district level 4; No other soup kitchen exists in the Province: only one Soup Kitchen (in the Religious Enclave or the Guild District) can be built
- Barony/county: +–/10/15/20/25 Food Supply
- Holder: +0.01/0.02/0.03/0.04/0.05 Piety /month, +5/–/–/–/– Food Supply
- Needs → bonus: 10 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine] → +1 Popular Opinion Baseline; 10 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine & Charity tenet] → +1 Popular Opinion Baseline; 10 Textiles [Nothing of the Slain doctrine] → +1 Popular Opinion Baseline

### Hospitals (5 levels)

- Available if: culture has Civic Religion tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3; No other hospital exists in the Province: only one Hospitals (in the Religious Enclave or the Guild District) can be built. L4-5: district level 4; No other hospital exists in the Province: only one Hospitals (in the Religious Enclave or the Guild District) can be built
- Barony/county: +10/20/30/40/50 Settlement Size Baseline; [Love Thy Neighbour tenet] +2/4/6/8/10 Plague Resistance; +1/2/3/4/5 Plague Resistance, -2/-4/-6/-8/-10 Epidemic travel danger; [Love Thy Neighbour tenet] -3/-5/-7/-8/-10 Travel Danger
- Market: +0.5% Medicaments Sell Price
- Needs → bonus: 10 Medicaments → +2 Plague Resistance, -1 Epidemic travel danger

## Market District

General Building Effects; Increases Commerce Taxes, also increasing Tolls; Provides Prosperity; Attracts Merchants with increased profit, who then supply the Guild District or Patrician District

Track: urban. Unlocked by: Housing District. can be replaced by another district.

### Market District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L2: innovation Coinage; holding main building level 2+. L3: innovation Merchant Law; holding main building level 3+. L4: innovation Promissory Notes; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +20/30/50/60 Settlement Size Baseline, +0.5/0.75/1/1.25 Commerce Taxes /month, +2.5/5/7.5/10% Commerce Taxes, +0.0125/0.025/0.0375/0.05 Prosperity per Settlement Size Level /month

### Day Market (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Commerce Taxes /month, +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.5/0.75/1/1.25/1.5% Comforts Sell Price, +0.5/0.75/1/1.25/1.5% Salt Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5/0.75/1/1.25/1.5% Clothes Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine] +0.5/0.75/1/1.25/1.5% Meats Sell Price

### Livestock Market (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Commerce Taxes /month, +4/8/12/16/20% Agricultural Taxes
- Market: +0.5/0.75/1/1.25/1.5% Beasts of Burden Sell Price, +0.5/0.75/1/1.25/1.5% Cereals Sell Price, -1/-2/-3/-4/-5% Beer Buy Price, -1/-2/-3/-4/-5% Cured Meat Buy Price

### Fabric Market (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Commerce Taxes /month, +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.5/0.75/1/1.25/1.5% Fabric Sell Price, -1/-2/-3/-4/-5% Textiles Buy Price

### Tailors' Shops (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.5/0.5/0.5/0.5/1.5% Alum Sell Price, +0.5/0.75/1/1.25/1.5% Textiles Sell Price, +0.25/0.25/0.25/0.25/0.5% Dyes Sell Price
- Needs → bonus: 60 Textiles → +0.4 Artisan Taxes /month; 5/–/5/5/5 Alum → +2.5/–/2.5/2.5/2.5% Artisan Taxes; 60/–/60/60/60 Dyes → +2.5/–/2.5/2.5/2.5% Artisan Taxes; –/60/–/–/– Alum/Dyes → +–/2.5/–/–/–% Artisan Taxes

### Merchant Lodgings (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Commerce Taxes /month, +10/20/20/20/20 Settlement Size Baseline
- Needs → bonus: 10 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.1 Commerce Taxes /month; 10 Comforts → +10 Settlement Size Baseline

### Money Changers (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 5 Precious Metals/Precious Stones → +4% Commerce Taxes, +4% Urban Taxes

### Market Court (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.05/0.1/0.15/0.2/0.25 Control Monthly Change /month, +2/4/6/8/10% Commerce Taxes; [Equitable tradition] +1/2/3/4/5 Popular Opinion Baseline; [Roman Law tradition] +2/4/6/8/10 Popular Opinion Baseline
- Needs → bonus: 10 Books & Paper → +0.1 Commerce Taxes /month

### Wholesale Market (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +2/4/6/8/10% Commerce Taxes
- Market: +0.5/0.75/1/1.25/1.5% Wood Sell Price, +0.5/0.75/1/1.25/1.5% Stone Sell Price, +0.5/0.75/1/1.25/1.5% Alum Sell Price, +0.5/0.75/1/1.25/1.5% Iron Sell Price, +0.5/0.75/1/1.25/1.5% Copper Sell Price, +0.5/0.75/1/1.25/1.5% Silver Sell Price, +0.5/0.75/1/1.25/1.5% Gold Sell Price, +0.5/0.75/1/1.25/1.5% Gems Sell Price, +0.5/0.75/1/1.25/1.5% Amber Sell Price, +0.5/0.75/1/1.25/1.5% Ivory Sell Price, +0.5/0.75/1/1.25/1.5% Jade Sell Price, +0.5/0.75/1/1.25/1.5% Wool Sell Price, +0.5/0.75/1/1.25/1.5% Flax Sell Price, +0.5/0.75/1/1.25/1.5% Cotton Sell Price, +0.5/0.75/1/1.25/1.5% Silk Sell Price, +0.5/0.75/1/1.25/1.5% Books & Paper Sell Price

### High Street Market (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +0.4/0.7/1/1.3/1.6 Commerce Taxes /month
- Market: +0.5/0.75/1/1.25/1.5% Luxury Items Sell Price, +0.5/0.75/1/1.25/1.5% Luxury Consumables Sell Price

### Caravanserai (5 levels)

- Available if: building caravanserai requirement; barony trade market trade market capital = Barony
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Commerce Taxes /month, +5/10/15/20/25% Commerce Taxes, +10/20/30/40/50 Settlement Size Baseline; -2/-4/-6/-8/-10 Travel Danger
- Market: +0.2% Comforts Sell Price
- Needs → bonus: 10 Comforts → +0.01 Prosperity growth /month

## Port District

General Building Effects; Greatly increases Settlement Size; High Maritime Taxes; Only available in coastal County Capitals

Track: urban. Unlocked by: Housing District or Tribal Holding District. can be replaced by another district. Requires: port district; if holding Tribe: culture has Seafarers tradition or Coastal Warriors tradition.

### Port District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L2: if not culture has Maritime Mercantilism tradition or Monsoon Merchants tradition: innovation Astrolabe; holding main building level 2+. L3: if culture has Maritime Mercantilism tradition or Monsoon Merchants tradition: innovation Astrolabe; holding main building level 2+; otherwise: innovation Merchant Law; holding main building level 3+. L4: if culture has Maritime Mercantilism tradition or Monsoon Merchants tradition: innovation Merchant Law; holding main building level 3+; otherwise: innovation Pilot Books; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +50/70/80/100 Settlement Size Baseline, +0.25/0.5/0.75/1 Maritime Taxes /month, -1 Plague Resistance, -1 Additional fort level; [Seafarers tradition] +1 Building slots for host district, +3 Stationed Men-at-Arms Control; [Dexterous Fishermen tradition or Coastal Warriors tradition] +5/10/15/20% Stationed Men-at-Arms Toughness; [Maritime Way of Life tradition] -2% Stationed Men-at-Arms Full Maintenance

### Shipyards (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: [Monsoon Merchants tradition] +10 Settlement Size Baseline; +0.02/0.04/0.06/0.08/0.1 Prosperity growth /month
- Market: +0.5% Carpentries Sell Price, +0.5% Flax Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5% Leather Sell Price; [Nothing of the Slain doctrine] +0.5% Hemp Sell Price
- Needs → bonus: 10 Carpentries/Flax → +0.2 Maritime Taxes /month; 10 Leather [without Nothing of the Slain doctrine] → +0.2 Maritime Taxes /month; 10 Hemp [Nothing of the Slain doctrine] → +0.2 Maritime Taxes /month

### Wharf (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: [Monsoon Merchants tradition] +10 Settlement Size Baseline; +25/50/70/80/100 Settlement Size Baseline
- Market: +0.5% Carpentries Sell Price, +0.5% Flax Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5% Leather Sell Price; [Nothing of the Slain doctrine] +0.5% Hemp Sell Price
- Needs → bonus: 10 Carpentries/Flax → +0.1 Maritime Taxes /month; 10 Leather [without Nothing of the Slain doctrine] → +0.1 Maritime Taxes /month; 10 Hemp [Nothing of the Slain doctrine] → +0.1 Maritime Taxes /month

### Victualing Quarter (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: [Monsoon Merchants tradition] +10 Settlement Size Baseline; +4/8/12/16/20% Siege Phase Time, +200/400/600/800/1000 Supply Limit
- Market: +0.5% Cereals Sell Price, +0.5% Salt Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine] +0.5% Meats Sell Price
- Needs → bonus: 10 Cereals/Salt → +0.2 Maritime Taxes /month; 10 Meats [without Vegetarians tradition & without Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine] → +0.2 Maritime Taxes /month

### Customs House (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: [Monsoon Merchants tradition] +10 Settlement Size Baseline; +5/10/15/20/25% Maritime Taxes
- Market: +0.5/0.75/1/1.25/1.5% Carpentries Sell Price, +0.5/0.75/1/1.25/1.5% Flax Sell Price, +0.5/0.75/1/1.25/1.5% Grain Sell Price, +0.5/0.75/1/1.25/1.5% Salt Sell Price, +0.5/0.75/1/1.25/1.5% Books & Paper Sell Price, +0.5/0.75/1/1.25/1.5% Comforts Sell Price, +0.5/0.75/1/1.25/1.5% Luxury Items Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5/0.75/1/1.25/1.5% Leather Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine] +0.5/0.75/1/1.25/1.5% Meats Sell Price; [Alcohol Permitted doctrine] +0.5/0.75/1/1.25/1.5% Alcohol Sell Price
- Needs → bonus: 10 Books & Paper → +5% Maritime Taxes

### Sailors' Taverns (5 levels)

- Available if: not rite has Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: [Monsoon Merchants tradition] +10 Settlement Size Baseline; +0.4/0.7/1/1.3/1.6 Maritime Taxes /month, -1/-2/-3/-4/-5 Control Baseline, +0.04/0.08/0.12/0.16/0.2 Growth towards Size Baseline /month
- Market: +0.5% Comforts Sell Price; [Alcohol Permitted doctrine] +0.5% Alcohol Sell Price
- Needs → bonus: 10 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.04 Growth towards Size Baseline /month; 10 Comforts → +0.04 Growth towards Size Baseline /month

### Foreign Trade Quarter (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: [Monsoon Merchants tradition] +10 Settlement Size Baseline; +0.0125/0.025/0.0375/0.05/0.0625 Prosperity per Settlement Size Level /month, +0.25/0.5/0.75/1/1.25 Maritime Taxes /month
- Market: +0.5% Luxury Items Sell Price
- Needs → bonus: 5 Luxury Items → +1% Cultural Acceptance Gain

### Maritime Court (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: [Monsoon Merchants tradition] +10 Settlement Size Baseline; +5/10/15/20/25 Control Baseline, +0.025/0.05/0.075/0.1/0.125 Growth towards Control Baseline /month
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Books & Paper → +5 Control Baseline

## Patrician District

General Building Effects; Increases Settlement Size; Provides some Popular Opinion; Relies on Merchant imports for its Needs

Track: urban. Unlocked by: Housing District. can be replaced by another district.

### Patrician District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: province size level >= 5; innovation Communal Government. L2: province size level >= 5; innovation Communal Government; holding main building level 2+. L3: province size level >= 5; innovation Urbanization; holding main building level 3+. L4: province size level >= 5; innovation Renaissance Thought; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +50/100/110/120 Settlement Size Baseline, +0.0187/0.0375/0.0563/0.075 Prosperity per Settlement Size Level /month; [Palace Politics tradition or Court Machinations tradition] +1 Building slots for host district
- Needs → bonus: 5 Luxury Consumables [without Asceticism tenet] → +1 Popular Opinion Baseline; 5 Furs [Baltic pillar or Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or 16 others & without Nothing of the Slain doctrine] → +0.01 Prosperity growth /month; 5 Silk [Arabic pillar or Austronesian pillar or Burman pillar or Eastern Roman pillar or 16 others] → +0.01 Prosperity growth /month; 5 Textiles [Akan pillar or Berber pillar or Central African pillar or East African pillar or 15 others] → +0.01 Prosperity growth /month

### Reception Suites (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +1.5/2.5/4/5/6% Monthly Prestige
- Market: +0.5% Silk Sell Price, +0.5% Jewelry Sell Price, +0.5% Ceramics Sell Price
- Needs → bonus: 5 Silk/Ceramics [without Asceticism tenet] → +0.03 Prestige /month; 2 Silk/Ceramics [Asceticism tenet] → +0.015 Prestige /month; 5 Jewelry [without Asceticism tenet] → +0.1 Civic Taxes /month; 2 Jewelry [Asceticism tenet] → +0.05 Civic Taxes /month

### Confectionaries (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.0075/0.015/0.0225/0.03/0.0375 Prosperity per Settlement Size Level /month, +1/2/3/4/5 Popular Opinion Baseline
- Market: +0.5% Sugar Sell Price, +0.5% Ceramics Sell Price
- Needs → bonus: 5 Sugar [without Asceticism tenet] → +1 Popular Opinion Baseline; 2 Sugar [Asceticism tenet] → +0.5 Popular Opinion Baseline; 5 Ceramics [without Asceticism tenet] → +0.1 Urban Taxes /month; 2 Ceramics [Asceticism tenet] → +0.05 Urban Taxes /month

### Wine Cellars (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.0075/0.015/0.0225/0.03/0.0375 Prosperity per Settlement Size Level /month, +2.5/5/7.5/10/12.5% Urban Taxes
- Holder: [Alcohol Forbidden doctrine] -0.02/-0.04/-0.06/-0.08/-0.1 Piety /month
- Market: +0.5% Wine Sell Price, +0.5% Spices Sell Price
- Needs → bonus: 10 Wine → +0.1 Urban Taxes /month; 5 Spices → +0.1 Urban Taxes /month

### Fine Tailors (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +20/40/60/80/100 Settlement Size Baseline, +10/15/20/25/35% Civic Taxes
- Market: +0.5% Luxury Consumables Sell Price, +0.5% Luxury Items Sell Price
- Needs → bonus: 5 Luxury Consumables/Luxury Items [without Asceticism tenet] → +0.1 Civic Taxes /month; 2 Luxury Consumables/Luxury Items [Asceticism tenet] → +0.05 Civic Taxes /month

### Confraternity Hall (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +20/40/60/80/100 Settlement Size Baseline
- Market: +0.5% Luxury Consumables Sell Price, +0.5% Luxury Items Sell Price
- Needs → bonus: 5 Luxury Consumables → +10 Food Supply; 5 Luxury Items [without Asceticism tenet] → +0.1 Civic Taxes /month; 2 Luxury Items [Asceticism tenet] → +0.05 Civic Taxes /month

### Family Chapels (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +5/10/15/20/25% Baron Piety Contribution
- Holder: +2/4/6/8/10% Monthly Piety
- Market: +0.5% Jewelry Sell Price, +0.5% Incense Sell Price, +0.5% Glass Sell Price
- Needs → bonus: 5 Jewelry/Glass → +1% Monthly Piety; 10 Incense → +0.05 Baron Piety Base Contribution

### Patrician Audience Halls (5 levels)

- Available if: is administrative government
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +2/4/6/8/10% Monthly Influence, +5/10/15/20/25% Governor Trait Experience Gain
- Market: +0.5% Silk Sell Price, +0.5% Incense Sell Price, +0.5% Books & Paper Sell Price
- Needs → bonus: 5 Silk → +1% Monthly Influence; 10 Incense → +1% Monthly Influence; 10 Books & Paper → +1% Governor Trait Experience Gain

### Funerary Complexes (5 levels)

- Available if: faith religion = Islam
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline; +0.05/0.1/0.15/0.2/0.25 Baron Piety Base Contribution
- Market: +0.5% Jewelry Sell Price, +0.5% Incense Sell Price
- Needs → bonus: 5 Jewelry → +0.05 Baron Piety Base Contribution; 10 Incense → +2 Popular Opinion Baseline

### Garden Calligraphy Houses (5 levels)

- Available if: (is celestial government OR is meritocratic government OR is japan administrative government); culture has Ephemeral Grace tradition or Scholar Officials tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Holder: +2/4/6/8/10% Monthly Influence, +1/2/3/4/5% Monthly Prestige
- Market: +0.5% Books & Paper Sell Price, +0.5% Ceramics Sell Price, +0.5% Dyes Sell Price, +0.5% Tea Sell Price
- Needs → bonus: 10 Books & Paper → +1% Monthly Influence; 5 Ceramics/Dyes → +1% Monthly Prestige; 10 Tea → +1% Monthly Prestige

### Garden Complex (5 levels)

- Available if: culture has Garden Architects tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline
- Holder: +0.01/0.02/0.03/0.04/0.05 Prestige /month, +2/4/6/8/10% Stress Loss
- Market: +0.5% Comforts Sell Price
- Needs → bonus: 10 Comforts → +2% Stress Loss

### Writing Offices (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +3/6/9/12/15 Control Baseline
- Market: +0.5% Books & Paper Sell Price
- Needs → bonus: 10 Books & Paper → +5% Monthly Control per Settlement Size Level below varies /month

### Menageries (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline
- Market: +0.5% Fruit Sell Price, +0.5% Cereals Sell Price
- Needs → bonus: 10 Fruit/Cereals → +0.1 Growth towards Popular Opinion Baseline /month

### Perfume Street (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +0.05/0.1/0.15/0.2/0.25 Prosperity growth /month, +2/4/6/8/10 Popular Opinion Baseline
- Market: +0.5% Incense Sell Price
- Needs → bonus: 10 Incense → +1 Popular Opinion Baseline

### Fortified Compounds (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +1 Additional fort level, +20/40/60/80/100 Settlement Size Baseline

## Housing District

General Building Effects; First in the Urban District line; Focuses on Settlement Size growth; Provides Urban, Artisan, and Commerce Taxes; Unlocks more Standard Districts slots; Only available in the County Capital or a City Holding

Track: urban. can be replaced by another district.

### Housing District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L2: innovation Public Works; holding main building level 2+. L3: innovation Urbanization; holding main building level 3+. L4: innovation Bricks; holding main building level 4+
- Barony/county: +1/2/3/4 Building slots for host district, +50/100/110/120 Settlement Size Baseline, +0.1/0.2/0.3/0.4 Growth towards Size Baseline /month; [Silk Road Entrepreneurs tradition & Oasis] +1 Building slots for host district; [City Keepers tradition] +1 Building slots for host district; [Hidden Cities tradition & Jungle] +1 Building slots for host district
- Market: [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] +1.5% Olive Oil Sell Price; [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] +1.5% Tea Sell Price; [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] +1.5% Fruit Sell Price; [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] +1.5% Honey Sell Price; [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] +1.5% Cheese Sell Price
- Needs → bonus: 10 Clothes [without Natural Primitivism tenet or Nothing of the Slain doctrine] → +0.1 Growth towards Size Baseline /month; 10 Textiles [Nothing of the Slain doctrine] → +0.1 Growth towards Size Baseline /month; 10 Olive Oil [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] → +1 Popular Opinion Baseline; 10 Tea [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] → +1 Popular Opinion Baseline; 10 Fruit [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] → +1 Popular Opinion Baseline; 10 Honey [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] → +1 Popular Opinion Baseline; 10 Cheese [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] → +1 Popular Opinion Baseline

### Burgage Plots (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +2/4/6/8/10% Artisan Taxes
- Market: +0.5% Stone Sell Price, +0.5% Luxury Consumables Sell Price
- Needs → bonus: 10 Stone → +10 Settlement Size Baseline; 5 Luxury Consumables → +1% Artisan Taxes, +10 Settlement Size Baseline; 10 Alcohol [Hedonism tenet & without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +1 Popular Opinion Baseline

### Noble Townhouses (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline
- Market: +0.5% Luxury Consumables Sell Price, +0.5% Luxury Items Sell Price, +0.5% Dyes Sell Price; [Alcohol Permitted doctrine] +0.5% Alcohol Sell Price
- Needs → bonus: 5 Luxury Consumables [without Asceticism tenet] → +0.01 Prosperity growth /month, +10 Settlement Size Baseline; 2 Luxury Consumables [Asceticism tenet] → +0.005 Prosperity growth /month, +5 Settlement Size Baseline; 5 Luxury Items [without Asceticism tenet] → +0.1 Urban Taxes /month, +10 Settlement Size Baseline; 2 Luxury Items [Asceticism tenet] → +0.05 Urban Taxes /month, +5 Settlement Size Baseline; 10 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.1 Urban Taxes /month; 5 Dyes → +0.05 Urban Taxes /month

### Civic Works (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/20/30/40/50 Settlement Size Baseline, +0.2/0.4/0.6/0.8/1 Civic Taxes /month
- Market: +0.5% Stone Sell Price
- Needs → bonus: 10 Stone → +0.01 Prosperity growth /month

### Foreigners' Quarter (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Artisan Taxes /month
- Holder: +1/2/3/4/5 Different Culture Opinion
- Market: +0.5% Comforts Sell Price, +0.5% Luxury Consumables Sell Price
- Needs → bonus: 10 Comforts → +10 Settlement Size Baseline; 5 Luxury Consumables → +0.01 Prosperity growth /month

### Cereal Stockpile (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Agricultural Taxes /month, +10/20/30/40/50 Settlement Size Baseline
- Market: +0.5% Cereals Sell Price
- Needs → bonus: 10 Cereals [without Flesh Alone doctrine] → +1 Popular Opinion Baseline, +10 Settlement Size Baseline; 10 Meats [Flesh Alone doctrine] → +1 Popular Opinion Baseline, +10 Settlement Size Baseline

### Communal Wells (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +20/40/60/80/100 Settlement Size Baseline

### Suburb (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2; district Walls District. L3: district level 3; district Walls District. L4-5: district level 4; district Walls District
- Barony/county: +20/40/60/80/100 Settlement Size Baseline, -1/-2/-3/-4/-5 Control Baseline
- Market: +0.5% Carpentries Sell Price, +0.5% Comforts Sell Price; [Alcohol Permitted doctrine] +0.5% Alcohol Sell Price
- Needs → bonus: 10 Carpentries → +0.05 Growth towards Size Baseline /month; 10 Comforts → +10 Settlement Size Baseline; 10 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +1 Popular Opinion Baseline; 10 Incense [Household Gods tenet] → +1 Popular Opinion Baseline

### Travelers' Inns (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.005/0.01/0.015/0.02/0.025 Prosperity per Settlement Size Level /month; -5/-10/-15/-20/-25 Travel Danger
- Market: +0.5% Comforts Sell Price; [Ritual Hospitality tenet] +0.5% Salt Sell Price
- Needs → bonus: 10 Comforts → +0.05 Growth towards Size Baseline /month; 10 Salt [Ritual Hospitality tenet] → +1 Popular Opinion Baseline

## Manor Houses District

General Building Effects; Provides Agricultural Taxes; Provides County Control; Relies on Merchant imports for some of its Needs

Track: rural. Unlocked by: Villages District. can be replaced by another district. Requires: innovation Manorialism.

### Manor Houses District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L1: innovation Manorialism. L2: innovation Manorialism; holding main building level 2+. L3: innovation Land Grants; holding main building level 3+. L4: innovation Agronomy; holding main building level 4+
- Barony/county: +40/55/70/85 levies; +1/2/3/4 Building slots for host district, +5/10/15/20% Agricultural Taxes, -10 Settlement Size Baseline; [Saharan Traders tradition & Oasis] +1 Building slots for host district
- Market: [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] +0.5% Olive Oil Sell Price; [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] +0.5% Tea Sell Price; [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] +0.5% Fruit Sell Price; [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] +0.5% Honey Sell Price; [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] +0.5% Cheese Sell Price; [government is feudal] +0.5% Horses Sell Price; [government is japan feudal] +0.5% Horses Sell Price
- Needs → bonus: 5 Olive Oil [Eastern Roman pillar or Frankish pillar or Iberian pillar or Israelite pillar or 6 others] → +0.1 Agricultural Taxes /month; 5 Tea [Burman pillar or Chinese pillar or Samhanic pillar or Buyeo pillar or 6 others] → +0.1 Agricultural Taxes /month; 5 Fruit [Akan pillar or Arabic pillar or Austronesian pillar or Berber pillar or 16 others] → +0.1 Agricultural Taxes /month; 5 Honey [Baltic pillar or Central African pillar or East Slavic pillar or Ugro-Permian pillar or 3 others] → +0.1 Agricultural Taxes /month; 5 Cheese [Balto-Finnic pillar or Brythonic pillar or Central Germanic pillar or Goidelic pillar or 8 others] → +0.1 Agricultural Taxes /month; 5 Stone → -2.5% District construction gold cost; 5 Horses [government is feudal] → -0.1 Stationed Light Cavalry Reduced Maintenance, -0.1 Stationed Light Cavalry Full Maintenance, -0.1 Stationed Heavy Cavalry Reduced Maintenance, -0.1 Stationed Heavy Cavalry Full Maintenance; 5 Horses [government is japan feudal] → -0.1 Stationed Light Cavalry Reduced Maintenance, -0.1 Stationed Light Cavalry Full Maintenance, -0.1 Stationed Heavy Cavalry Reduced Maintenance, -0.1 Stationed Heavy Cavalry Full Maintenance

### Tower (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Active only while: building manor tower requirement
- Barony/county: +40/55/70/85/100 levies; +1 Fort level, +0.025/0.05/0.075/0.1/0.125 Growth towards Control Baseline /month
- Needs → bonus: 5 Stone → +1 Fort level

### Hunting Grounds (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month, +10/20/30/40/50 Furs Production
- Needs → bonus: 3 Iron → +5 Food Supply; 5 Carpentries → +0.1 Hinterland Taxes /month

### Kitchens (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Agricultural Taxes /month, +200/400/600/800/1000 Supply Limit
- Needs → bonus: 5 Cattle [without Vegetarians tradition & without Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine] → +5 Food Supply; 5 Comforts [Vegetarians tradition & without Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine] → +5 Food Supply; 5 Comforts [Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine & without Fish Allowed doctrine] → +5 Food Supply; 5 Fish [Fish Allowed doctrine] → +5 Food Supply; 5 Salt → -2% Stationed Men-at-Arms Reduced Maintenance, -2% Stationed Men-at-Arms Full Maintenance; 5 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → -2% Stationed Men-at-Arms Reduced Maintenance, -2% Stationed Men-at-Arms Full Maintenance

### Lord's Chamber (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +2/3/4/5/6 Control Baseline, +0.025/0.05/0.075/0.1/0.125 Growth towards Control Baseline /month
- Holder: [government is administrative] +0.05/0.1/0.15/0.2/0.25 Influence /month
- Needs → bonus: 5 Carpentries → +0.1 Civic Taxes /month; 5 Luxury Consumables → +2% Baron Tax Contribution

### Study (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +1/2/3/4/5 Control Baseline, +2.5/5/7.5/10/12.5% Civic Taxes
- Needs → bonus: 5 Books & Paper → +1 Control Baseline; 5 Luxury Items [without Asceticism tenet] → +0.1 Civic Taxes /month; 2 Luxury Items [Asceticism tenet] → +0.05 Civic Taxes /month

### Buying Agent's Chamber (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.0025/0.005/0.0075/0.01/0.0125 Prosperity per Settlement Size Level below varies /month
- Market: +0.5/0.75/1/1.25/1.5% Stone Sell Price, +0.5/0.75/1/1.25/1.5% Carpentries Sell Price, +0.5/0.75/1/1.25/1.5% Iron Sell Price, +0.5/0.75/1/1.25/1.5% Salt Sell Price, +0.5/0.75/1/1.25/1.5% Luxury Consumables Sell Price, +0.5/0.75/1/1.25/1.5% Horses Sell Price, +0.5/0.75/1/1.25/1.5% Wine Sell Price, +0.5/0.75/1/1.25/1.5% Books & Paper Sell Price, +0.5/0.75/1/1.25/1.5% Luxury Items Sell Price; [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5/0.75/1/1.25/1.5% Clothes Sell Price; [Alcohol Permitted doctrine] +0.5/0.75/1/1.25/1.5% Alcohol Sell Price

### Reeve's Office (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +40/55/70/85/100 levies; +0.6/1.2/1.8/2.4/3% Monthly Control per Settlement Size Level below varies /month, +5/10/15/20/25% Levy Size, +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month
- Needs → bonus: 5 Horses → +2 Stationed Men-at-Arms Control; 3 Iron → +5% Levy Size

### Parlor (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Holder: +0.1/0.2/0.3/0.4/0.5 Prestige /month, +1/2/3/4/5% Legitimacy Gain; [Alcohol Forbidden doctrine] -0.02/-0.04/-0.06/-0.08/-0.1 Piety /month
- Needs → bonus: 5 Luxury Consumables [without Asceticism tenet] → +1 Guest Opinion; 5 Comforts [Asceticism tenet] → +1 Guest Opinion; 5 Wine → +0.1 Prestige /month

### Retinue Barrack (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +40/55/70/85/100 levies; +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month, +2.5/5/7.5/10/12.5% Stationed Spearmen Damage, +2.5/5/7.5/10/12.5% Stationed Spearmen Toughness
- Needs → bonus: 5 Carpentries → +2.5% Stationed Spearmen Toughness

## Villages District

General Building Effects; First in the Rural District line; Thrives at low Settlement Size; Main source of Agricultural, Hinterland, or Mining Taxes; Needs easy to meet Basic Trade Goods; Produces some Trade Goods based on Potential Production

Track: rural. can be replaced by another district.

### Villages District (4 levels)

- Cost: 50/100/200/300 Gold
- Build days: 180/240/300/360
- Requires: L2: holding main building level 2+. L3: holding main building level 3+. L4: holding main building level 4+
- Barony/county: +40/55/70/85 levies; +2/3/4/5 Building slots for host district, +5/10/15/20% Agricultural Taxes, +5/10/15/20% Hinterland Taxes, +5/10/15/20% Mining Taxes; [Agrarian tradition or Intensive Farming tradition] +1 Building slots for host district; [Agrarian tradition] +10% Stationed Men-at-Arms Reduced Maintenance, +10% Stationed Men-at-Arms Full Maintenance; [Collective Lands tradition] +2.5/5/7.5/10% Stationed Men-at-Arms Toughness, +2.5/5/7.5/10% Stationed Men-at-Arms Damage, -10 Control Baseline; [Polders tradition & Plains & coastal] +1 Building slots for host district; [Polders tradition & Farmlands & coastal] +1 Building slots for host district; [Polders tradition & Wetlands & coastal] +1 Building slots for host district; [Polders tradition & Floodplains & coastal] +1 Building slots for host district; [Amharic Highlanders tradition or Hill Dwellers tradition & Hills] +1 Building slots for host district, +2/4/6/8 Defender Advantage, +1 Stationed Men-at-Arms Control; [Mountain Homes tradition or Himalayan Settlers tradition & Mountains] +1 Building slots for host district, +2.5/5/7.5/10% Stationed Men-at-Arms Toughness; [Forest Wardens tradition or Forest Folk tradition & Forest] +1 Building slots for host district; [Forest Wardens tradition or Forest Folk tradition & Taiga] +1 Building slots for host district; [Jungle Dwellers tradition & Jungle] +1 Building slots for host district; [Dryland Dwellers tradition or Irrigation Experts tradition & Desert] +1 Building slots for host district; [Dryland Dwellers tradition or Irrigation Experts tradition & Drylands] +1 Building slots for host district; [Saharan Traders tradition & Oasis] +1 Building slots for host district; [Desert Travelers tradition & Desert] +1 Stationed Camel Cavalry Control; [Wetlanders tradition & Wetlands] +1 Building slots for host district; [Wetlanders tradition & Floodplains] +1 Building slots for host district
- Market: +0.2% Textiles Sell Price; [Central African pillar or Sahelian pillar or Senegambian pillar or Guinean Uplander pillar] +0.5% Salt Sell Price
- Needs → bonus: 5 Carpentries → -3% Villages district district construction gold cost; 3 Textiles → +0.02 Agricultural Taxes /month, -0.2% Agricultural Goods Buy Price; 5 Salt [Central African pillar or Sahelian pillar or Senegambian pillar or Guinean Uplander pillar] → +2% Agricultural Taxes

### Meadowlands and Pastures (5 levels)

- Available if: (has potential for trade good = Cattle OR has potential for trade good = Wool OR has potential for trade good = Horses)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month, +0.0025/0.005/0.0075/0.01/0.0125 Prosperity per Settlement Size Level below varies /month, -5/-7.5/-10/-12.5/-15 Settlement Size Baseline; [Cattle potential] +15/30/45/60/75 Cattle Production, +10/15/20/25/30 Cheese Production; [Wool potential] +15/30/45/60/75 Wool Production, +10/15/20/25/30 Cheese Production; [Horses potential] +15/30/45/60/75 Horses Production
- Market: [Qiangic pillar or Tibetan pillar] +0.5% Tea Sell Price
- Needs → bonus: 5 Tea [Qiangic pillar or Tibetan pillar] → +5% Wool Production, +5% Cattle Production

### Farming Fields (5 levels)

- Available if: (has potential for trade good = Rice OR has potential for trade good = Millet OR has potential for trade good = Grain OR has potential for trade good = Cotton OR has potential for trade good = Hemp OR has potential for trade good = Flax)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month, +0.0025/0.005/0.0075/0.01/0.0125 Prosperity per Settlement Size Level below varies /month, -5/-7.5/-10/-12.5/-15 Settlement Size Baseline; [Rice potential] +15/30/45/60/75 Rice Production, -0.1% Rice Buy Price; [Millet potential] +15/30/45/60/75 Millet Production, -0.1% Millet Buy Price; [Grain potential] +15/30/45/60/75 Grain Production, -0.1% Grain Buy Price; [Cotton potential] +15/30/45/60/75 Cotton Production, -0.1% Cotton Buy Price; [Hemp potential] +15/30/45/60/75 Hemp Production, -0.1% Hemp Buy Price; [Flax potential] +15/30/45/60/75 Flax Production, -0.1% Flax Buy Price
- Market: +0.2% Beasts of Burden Sell Price
- Needs → bonus: 5 Beasts of Burden → +5% Cereals Production, +5% Cotton Production, +5% Hemp Production, +5% Flax Production, +0.1 Agricultural Taxes /month

### Communal Plantations (5 levels)

- Available if: (has potential for trade good = Sugar OR has potential for trade good = Spices OR has potential for trade good = Fruit OR has potential for trade good = Wine OR has potential for trade good = Incense OR has potential for trade good = Tea)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month, +0.0025/0.005/0.0075/0.01/0.0125 Prosperity per Settlement Size Level below varies /month, -5/-7.5/-10/-12.5/-15 Settlement Size Baseline; [Sugar potential] +15/30/45/60/75 Sugar Production, -0.1% Sugar Buy Price; [Spices potential] +15/30/45/60/75 Spices Production, -0.1% Spices Buy Price; [Fruit potential] +15/30/45/60/75 Fruit Production, -0.1% Fruit Buy Price; [Wine potential] +15/30/45/60/75 Wine Production, -0.1% Wine Buy Price; [Incense potential] +15/30/45/60/75 Incense Production, -0.1% Incense Buy Price; [Tea potential] +15/30/45/60/75 Tea Production, -0.1% Tea Buy Price
- Market: +0.2% Beasts of Burden Sell Price
- Needs → bonus: 5 Beasts of Burden → +5% Sugar Production, +5% Spices Production, +5% Fruit Production, +5% Wine Production, +5% Incense Production, +5% Tea Production, +0.1 Agricultural Taxes /month

### Communal Woodlands (5 levels)

- Available if: (has potential for trade good = Wood OR has potential for trade good = Honey)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month, +0.0025/0.005/0.0075/0.01/0.0125 Prosperity per Settlement Size Level below varies /month, -5/-7.5/-10/-12.5/-15 Settlement Size Baseline; [Wood potential] +15/30/45/60/75 Wood Production, -0.1% Wood Buy Price; [Honey potential] +15/30/45/60/75 Honey Production, -0.1% Honey Buy Price
- Needs → bonus: 3 Iron → +10% Wood Production, +10% Honey Production, +0.1 Hinterland Taxes /month

### Pit Mines (5 levels)

- Available if: (has potential for trade good = Iron OR has potential for trade good = Copper OR has potential for trade good = Gold OR has potential for trade good = Silver OR has potential for trade good = Gems OR has potential for trade good = Alum OR has potential for trade good = Jade OR has potential for trade good = Salt OR has potential for trade good = Stone)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Mining Taxes /month, +0.0025/0.005/0.0075/0.01/0.0125 Prosperity per Settlement Size Level below varies /month, -5/-7.5/-10/-12.5/-15 Settlement Size Baseline; [Iron potential] +5/10/15/20/25 Iron Production, -0.1% Iron Buy Price; [Copper potential] +5/10/15/20/25 Copper Production, -0.1% Copper Buy Price; [Gold potential] +2/5/7/8/10 Gold Production, -0.1% Gold Buy Price; [Silver potential] +2/5/7/8/10 Silver Production, -0.1% Silver Buy Price; [Gems potential] +2/5/7/8/10 Gems Production, -0.1% Gems Buy Price; [Alum potential] +10/20/30/40/50 Alum Production, -0.1% Alum Buy Price; [Jade potential] +2/5/7/8/10 Jade Production, -0.1% Jade Buy Price; [Salt potential] +10/20/30/40/50 Salt Production, -0.1% Salt Buy Price; [Stone potential] +15/30/45/60/75 Stone Production, -0.1% Stone Buy Price
- Market: +0.2% Carpentries Sell Price
- Needs → bonus: 5 Carpentries → +5% Minerals Production, +0.1 Mining Taxes /month

### Village Market (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Civic Taxes /month
- Needs → bonus: 5 Comforts → +1 Popular Opinion Baseline; 5 Horses [Horses potential] → +0.03 Commerce Taxes /month, -0.2% Horses Buy Price; 5 Cattle [Cattle potential] → +0.03 Commerce Taxes /month, -0.2% Cattle Buy Price; 5 Silver [Silver potential] → +0.03 Commerce Taxes /month, -0.2% Silver Buy Price; 5 Gold [Gold potential] → +0.03 Commerce Taxes /month, -0.2% Gold Buy Price; 3 Iron [Iron potential] → +0.03 Commerce Taxes /month, -0.2% Iron Buy Price; 5 Copper [Copper potential] → +0.03 Commerce Taxes /month, -0.2% Copper Buy Price; 5 Wood [Wood potential] → +0.03 Commerce Taxes /month, -0.2% Wood Buy Price; 5 Hemp [Hemp potential] → +0.03 Commerce Taxes /month, -0.2% Hemp Buy Price; 5 Wool [Wool potential] → +0.03 Commerce Taxes /month, -0.2% Wool Buy Price; 5 Cotton [Cotton potential] → +0.03 Commerce Taxes /month, -0.2% Cotton Buy Price; 5 Flax [Flax potential] → +0.03 Commerce Taxes /month, -0.2% Flax Buy Price

### Village Butcher (5 levels)

- Available if: building requirement meat allowed
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month, +–/–/0.1/0.2/0.3 Artisan Taxes /month
- Market: +0.2% Cattle Sell Price
- Needs → bonus: 10 Cattle → +15 Cured Meat Production, +15 Leather Production, +0.01 Prosperity growth /month

### Blacksmiths Forge (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: if not culture has Metalworkers tradition: building Farming Villages II or higher. L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Artisan Taxes /month
- Needs → bonus: 5 Base Metals → +10% Rural Goods Production, +0.01 Prosperity growth /month

### Communal Mill (5 levels)

- Available if: (has potential for trade good = Grain OR has potential for trade good = Millet OR has potential for trade good = Rice)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: district level 2; production of trade good category type: target = Cereals. L2: district level 3; production of trade good category type: target = Cereals. L3-5: district level 4; production of trade good category type: target = Cereals
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month, +4/8/12/16/20% Agricultural Taxes; [Grain potential] +15/30/45/60/75 Grain Production; [Millet potential] +15/30/45/60/75 Millet Production; [Rice potential] +15/30/45/60/75 Rice Production
- Market: +0.2% Beasts of Burden Sell Price, +0.2% Stone Sell Price
- Needs → bonus: 5 Stone → +10% Cereals Production, +4% Agricultural Taxes; 5 Beasts of Burden → +5% Cereals Production, +4% Agricultural Taxes

### Roadside Inn (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: district level 2. L2: district level 3. L3-5: district level 4
- Barony/county: -5/-7.5/-10/-12.5/-15 Settlement Size Baseline, +0.2/0.4/0.6/0.8/1 Civic Taxes /month, -2/-4/-6/-8/-10 Travel Danger
- Market: +0.2% Comforts Sell Price; [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] +0.2% Alcohol Sell Price
- Needs → bonus: 5 Comforts → +0.2 Civic Taxes /month; 5 Alcohol [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +1 Popular Opinion Baseline

### Bailiff's House (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: district level 3. L2-5: district level 4
- Barony/county: +0.05/0.1/0.15/0.2/0.25 Growth towards Control Baseline /month, +4/8/12/16/20% Agricultural Taxes, +4/8/12/16/20% Hinterland Taxes, +4/8/12/16/20% Mining Taxes
- Needs → bonus: 3 Iron → +1 Control Baseline

### Village Granaries (5 levels)

- Available if: not rite has Flesh Alone doctrine
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1: district level 3. L2-5: district level 4
- Barony/county: +4/8/12/16/20% Agricultural Taxes, -5/-7.5/-10/-12.5/-15 Settlement Size Baseline
- Market: +0.2% Cereals Sell Price
- Needs → bonus: 5 Cereals → -2% Stationed Men-at-Arms Full Maintenance

### Village Hunter (5 levels)

- Available if: building requirement meat allowed; (culture has Forest Wardens tradition or Forest Folk tradition and (terrain Forest OR terrain Taiga) OR culture has Bush Hunting tradition or Jungle Dwellers tradition and terrain Jungle OR culture has Land of the Bow tradition and is riverside province OR culture has Prolific Hunters tradition)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +10/15/20/25/30 Cured Meat Production, +2/4/6/8/10% Stationed Archers Damage, +2/4/6/8/10% Stationed Skirmishers Damage; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [Furs potential] +10/15/20/25/30 Furs Production

### Turbary Common (5 levels)

- Available if: culture has Polders tradition or Wetlanders tradition; (terrain Wetlands OR terrain Floodplains)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; -2/-4/-6/-8/-10% Construction gold cost

### Caravanserai (5 levels)

- Available if: building caravanserai requirement; barony trade market trade market capital = Barony
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.2/0.4/0.6/0.8/1 Commerce Taxes /month, +5/10/15/20/25% Commerce Taxes, +10/20/30/40/50 Settlement Size Baseline; -2/-4/-6/-8/-10 Travel Danger
- Market: +0.2% Comforts Sell Price
- Needs → bonus: 10 Comforts → +0.01 Prosperity growth /month

### Castello (5 levels)

- Available if: culture has Contado tradition
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +1/1/2/2/3 Additional fort level, +5/6/7/8/10 Control Baseline, +2/4/6/8/10% Agricultural Taxes, +2/4/6/8/10% Farmed Resource Goods Production; [Wine potential] +2/4/6/8/10 Wine Production; [Olive Oil potential] +2/4/6/8/10 Olive Oil Production
- Market: +0.2% Stone Sell Price
- Needs → bonus: 10 Stone → +0.025 Growth towards Control Baseline /month

### Village Council (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-5: district level 4
- Barony/county: +0.0025/0.005/0.0075/0.01/0.0125 Prosperity per Settlement Size Level below varies /month
- Market: +0.2% Comforts Sell Price
- Needs → bonus: 5 Comforts → +1 Popular Opinion Baseline

### Terrace Gardens (5 levels)

- Available if: (culture has Amharic Highlanders tradition or Hill Dwellers tradition and terrain Hills OR culture has Mountain Homes tradition or Himalayan Settlers tradition and terrain Mountains)
- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +20/40/60/80/100 Food Supply, +5/10/15/20/25% Prosperity growth factor

### Village Weaver (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L1-2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.2% Fabric Sell Price, +0.2% Dyes Sell Price; [Central Germanic pillar or Frankish pillar or Latin pillar or West Germanic pillar] +0.5% Alum Sell Price
- Needs → bonus: 10 Fabric → +5 Textiles Production; 3 Alum [Central Germanic pillar or Frankish pillar or Latin pillar or West Germanic pillar] → +3% Textiles Production, +3% Fabric Production; 5 Dyes → +5% Textiles Production

### Village Militia (5 levels)

- Cost: 30/60/120/240/480 Gold
- Build days: 180/270/365/1095/1825
- Requires: L2: district level 2. L3: district level 3. L4-5: district level 4
- Barony/county: +40/55/70/85/100 levies; +2.5/5/7.5/10/12.5% Stationed Spearmen Damage
- Market: +0.2% Comforts Sell Price
- Needs → bonus: 5 Comforts → +5% Levy Size
