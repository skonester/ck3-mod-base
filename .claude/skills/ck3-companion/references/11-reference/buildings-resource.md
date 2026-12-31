---
title: Resource districts
category: reference
tags: [buildings, resource district, production, mines, farms, trade goods]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III game files (common/, localization/) via ck3-mod-base
---

Resource Districts produce trade goods. For each: the main building, then every building chain that fits inside.

_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

How to read an entry: `a/b/c` lists the value at building level 1/2/3 (`–` = none at that level), a single number
applies at every level, and `L3: ...` is what level 3 requires. `[...]` before a modifier is its condition: a terrain, a
government, or the traditions, tenets and doctrines that switch it on. "Needs" are optional trade-good demands filled from
the local market; the bonus after `→` applies while the need is met. A condition in code font is a script
parameter with no named source.

A Resource District works only in the county capital, and only for goods the county has potential for.

## Forestry District

General Building Effects; Wood Production; Provides Hinterland Tax; Additional Production: Glass, Lacquerware & Cured Meat

can be replaced by another district. Requires: has potential for trade good = Wood.

### Forestry (10 levels)

- Available if: has potential for trade good = Wood
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Coppicing; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Wood Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Hinterland Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Wood Production; [Industrious tradition] +10% Wood Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Hinterland Taxes /month
- Market: +0.5% Iron Sell Price (from L2)
- Needs → bonus: 5 (from L2) Iron → +10% Wood Production (from L2), +2% Hinterland Taxes (from L2)

### Charcoal Production (5 levels)

- Available if: non-tribal holding
- Cost: 10/10/15/20/30 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3: district level 5. L4-5: district level 9
- Barony/county: [not government is tribal] +0.15/0.25/0.35/0.45/0.55 Hinterland Taxes /month; [government is tribal] +0.075/0.125/0.175/0.225/0.275 Hinterland Taxes /month
- Needs → bonus: 5 Wood → +0.025 Hinterland Taxes /month

### Forest Glassworks (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1: building Charcoal Production or higher. L2: district level 2; building Charcoal Production II or higher. L3: district level 5; building Charcoal Production III or higher. L4: district level 5; building Charcoal Production IV or higher. L5: district level 9; building Charcoal Production V or higher
- Active only while: building Charcoal Production or higher
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Hinterland Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month
- Needs → bonus: 30 Wood → +5 Glass Production, +0.025 Hinterland Taxes /month

### Firewood Collectors (5 levels)

- Available if: non-tribal holding
- Cost: 10/10/15/20/30 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Hinterland Taxes /month
- Needs → bonus: 10 Wood → +0.2 Growth towards Size Baseline /month

### Lacquerware Workshop (5 levels)

- Available if: non-tribal holding; culture has Lacquerware innovation
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month; [not government is tribal] +0.2/0.4/0.6/0.8/1 Hinterland Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month
- Market: +0.5% Dyes Sell Price
- Needs → bonus: 10 Wood → +10 Lacquerware Production, +0.025 Hinterland Taxes /month; 10 Dyes → +10% Lacquerware Production, +2% Hinterland Taxes

### Hunting Lodges (5 levels)

- Available if: non-tribal holding; building requirement meat allowed
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Hinterland Taxes /month
- Needs → bonus: 10 Wood → +10 Cured Meat Production, +0.025 Hinterland Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Wood; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Wood → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Bowyer's Workshop, Prospectors' Camps, Iron Freeminers, Minor Cotton Fields, Fishing Villages, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Grain Growing District

General Building Effects; Grain Production; Provides Agricultural & Artisan Tax; Additional Production: Beer

can be replaced by another district. Requires: has potential for trade good = Grain.

### Grain Fields (10 levels)

- Available if: has potential for trade good = Grain
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Grain Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Grain Production; [Industrious tradition] +10% Grain Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month
- Market: +0.5% Iron Sell Price, +0.5/0.5/0.5/–/–/–/–/–/–/–% Cattle Sell Price, +0.5% Beasts of Burden Sell Price (from L4)
- Needs → bonus: 5 Iron [Heavy Plow innovation] → +15% Grain Production, +2% Agricultural Taxes; 5 Cattle [without Heavy Plow innovation] → +5% Grain Production, +2% Agricultural Taxes; 5 Beasts of Burden [Heavy Plow innovation] → +5% Grain Production, +2% Agricultural Taxes

### Beer Brewery (5 levels)

- Available if: not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [Brewing Culture tradition] +1/2/3/4/5 Popular Opinion Baseline; [Ritual Celebrations tenet] +1/2/3/4/5 Popular Opinion Baseline
- Market: +0.5% Grain Sell Price
- Needs → bonus: 10 Grain → +10 Beer Production, +0.025 Artisan Taxes /month

### Grain Distillery (5 levels)

- Available if: non-tribal holding; not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Market: +0.5% Grain Sell Price
- Needs → bonus: 10 Grain → +0.1 Artisan Taxes /month

### Straw Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Grain → -2% Villages district district construction gold cost, -2% Manor houses district district construction gold cost, -2% Religious community district district construction gold cost

### Pasta Mill (5 levels)

- Available if: non-tribal holding; building requirement pasta region
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 7. L3-5: district level 9
- Barony/county: +8/16/24/32/40% Grain Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month

### Bran Mill (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +5/10/15/20/25% Grain Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Market: -1/-1.25/-1.5/-1.75/-2% Grain Buy Price

### Grain Stores (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Grain → +0.025 Growth towards Control Baseline /month

### Communal Bread Ovens (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +0.02/0.04/0.06/0.08/0.1 Growth towards Size Baseline /month, +0.02/0.04/0.06/0.08/0.1 Settlement Size when above Baseline /month; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 10 Grain → +2 Popular Opinion Baseline

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Grain; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Grain → +0.1 Barter Goods /month

### Biscuit Bakery (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +100/200/300/400/500 Supply Limit
- Needs → bonus: 10 Grain → -2% Stationed Men-at-Arms Reduced Maintenance, -2% Stationed Men-at-Arms Full Maintenance

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Coopery, Harvest Levy, Seasonal Labor Quarters, Qanats & Windcatchers, Irrigation Network, Reservoirs and Cisterns, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Sheep Rearing District

General Building Effects; Wool Production; Provides Agricultural & Artisan Tax; Additional Production: Textiles, Leather, Cheese, Books & Paper & Medicaments

can be replaced by another district. Requires: has potential for trade good = Wool.

### Sheep Pastures (10 levels)

- Available if: has potential for trade good = Wool
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L1-2: innovation Crop Rotation. L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/120/165/210/250/270/300/330/360/390 Wool Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Wool Production; [Industrious tradition] +10% Wool Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month; [Pastoralism tradition] -0.02 Stationed Light Cavalry Reduced Maintenance, -0.02 Stationed Light Cavalry Full Maintenance, +1/2/3/4/5/6/7/8/9/10% Agricultural Taxes, +1/2/3/4/5/6/7/8/9/10% Levy Size
- Market: [Qiangic pillar or Tibetan pillar] +0.5% Tea Sell Price
- Needs → bonus: 5 Tea [Qiangic pillar or Tibetan pillar] → +5% Wool Production, +5% Cattle Production

### Wool Textiles (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Agricultural Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month
- Market: +0.25% Wool Sell Price, +0.25% Alum Sell Price, +0.25% Dyes Sell Price
- Needs → bonus: 60 Wool → +20 Textiles Production, +0.0125 Artisan Taxes /month; 5 Alum/Dyes → +5% Textiles Production, +0.005 Prosperity growth /month

### Rug Weaving (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3; innovation Carpet Weaving. L3-4: district level 5; innovation Carpet Weaving. L5: district level 9; innovation Carpet Weaving
- Barony/county: +2.5/5/7.5/10/12.5% Hinterland Taxes
- Needs → bonus: 10 Wool → +0.0025 Prosperity per Settlement Size Level below varies /month

### Wool Oil Finishing (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Market: +0.5% Olive Oil Sell Price
- Needs → bonus: 10 Olive Oil → +5% Textiles Production, +0.0125 Artisan Taxes /month

### Ointment Maker (2 levels)

- Available if: non-tribal holding
- Cost: 15/25 Gold
- Build days: 180/270
- Requires: L1-2: district level 5
- Barony/county: [not government is tribal] +0.1/0.2 Agricultural Taxes /month; [government is tribal] +0.05/0.1 Agricultural Taxes /month
- Needs → bonus: 10 Wool → +10 Medicaments Production, +0.025 Agricultural Taxes /month

### Fulling Mill (5 levels)

- Available if: non-tribal holding
- Cost: 25/35/45/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-5: district level 5
- Barony/county: +8/16/24/32/40% Textiles Production, +2/4/6/8/10% Artisan Taxes

### Pastoral Dairy (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Market: +0.5% Salt Sell Price
- Needs → bonus: 5 Salt → +10 Cheese Production, +0.025 Agricultural Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Wool; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Wool → +0.1 Barter Goods /month

### Wool Tannery (5 levels)

- Available if: non-tribal holding; not rite has Nothing of the Slain doctrine; production of trade good type: target = Wool
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.4/0.5/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.2/0.25/0.25 Artisan Taxes /month
- Market: +0.5% Wool Sell Price, +0.5% Wood Sell Price, +0.5% Salt Sell Price (from L2), +0.5% Alum Sell Price (from L2)
- Needs → bonus: 10 Wool → +20 Leather Production, +0.025 Artisan Taxes /month; 10 Wood → +10% Leather Production, +2% Artisan Taxes; 10 (from L2) Salt → +50% Leather Production (from L2), +0.025 Artisan Taxes /month (from L2); 5 (from L2) Alum → +50% Leather Production (from L2), +0.025 Artisan Taxes /month (from L2)

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Paper Workshop, Dyehouse, Seasonal Labor Quarters, Cordwainers, Saddlers, Quilting Workshop, Minor Forestry, Iron Freeminers, Minor Cotton Fields, Fishing Villages, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Cattle Rearing District

General Building Effects; Cattle Production; Provides Agricultural & Artisan Tax; Additional Production: Cured Meat, Cheese & Leather

can be replaced by another district. Requires: has potential for trade good = Cattle.

### Cattle Pastures (10 levels)

- Available if: has potential for trade good = Cattle
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Cattle Production; [without Fish Allowed doctrine or All Meat Forbidden doctrine or Nothing of the Slain doctrine] +10/20/30/40/50/60/70/80/90/100 Cured Meat Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Cattle Production; [Industrious tradition] +10% Cattle Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month; [Pastoralism tradition] -0.02 Stationed Light Cavalry Reduced Maintenance, -0.02 Stationed Light Cavalry Full Maintenance, +1/2/3/4/5/6/7/8/9/10% Agricultural Taxes, +1/2/3/4/5/6/7/8/9/10% Levy Size
- Market: [Qiangic pillar or Tibetan pillar] +0.5% Tea Sell Price; +0.5% Cereals Sell Price (from L2)
- Needs → bonus: 5 Tea [Qiangic pillar or Tibetan pillar] → +5% Wool Production, +5% Cattle Production; 10 (from L2) Cereals → +10 Cattle Production (from L2), +0.025 Agricultural Taxes /month (from L2)

### Cheesemaker (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Market: +0.5% Salt Sell Price
- Needs → bonus: 5 Salt → +10 Cheese Production, +0.025 Agricultural Taxes /month

### Cheese Cave (5 levels)

- Available if: non-tribal holding; (terrain Mountains OR terrain Desert Mountains)
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3; building Cheesemaker or higher. L3-4: district level 5; building Cheesemaker or higher. L5: district level 9; building Cheesemaker or higher
- Barony/county: +5/10/15/20/25% Cheese Production; [not government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month; [government is tribal] +0.025/0.05/0.075/0.1/0.125 Agricultural Taxes /month

### Butchery (5 levels)

- Available if: building requirement meat allowed
- Cost: 10/10/15/20/30 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Agricultural Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month
- Market: +0.5% Salt Sell Price
- Needs → bonus: 30 Cattle → +30 Cured Meat Production, +0.025 Agricultural Taxes /month; 30 Salt → +10% Cured Meat Production, +0.025 Agricultural Taxes /month

### Melting House (5 levels)

- Available if: non-tribal holding; building requirement meat allowed
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Growth towards Size Baseline /month
- Needs → bonus: 10 Cattle → +0.02 Agricultural Taxes /month

### Manure Piles (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: +2/4/6/8/10% Agricultural Taxes; +2/4/6/8/10% Agricultural Goods Production

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Cattle; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Cattle → +0.1 Barter Goods /month

### Cattle Tannery (5 levels)

- Available if: non-tribal holding; not rite has Nothing of the Slain doctrine; production of trade good type: target = Cattle
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.4/0.5/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.2/0.25/0.25 Artisan Taxes /month
- Market: +0.5% Cattle Sell Price, +0.5% Wood Sell Price, +0.5% Salt Sell Price (from L2), +0.5% Alum Sell Price (from L2)
- Needs → bonus: 10 Cattle → +20 Leather Production, +0.025 Artisan Taxes /month; 10 Wood → +10% Leather Production, +2% Artisan Taxes; 10 (from L2) Salt → +50% Leather Production (from L2), +0.025 Artisan Taxes /month (from L2); 5 (from L2) Alum → +50% Leather Production (from L2), +0.025 Artisan Taxes /month (from L2)

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Seasonal Labor Quarters, Cordwainers, Saddlers, Minor Forestry, Iron Freeminers, Minor Cotton Fields, Fishing Villages, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Cotton Growing District

General Building Effects; Cotton Production; Provides Agricultural & Artisan Tax; Additional Production: Textiles & Books & Paper

can be replaced by another district. Requires: has potential for trade good = Cotton.

### Cotton Fields (10 levels)

- Available if: has potential for trade good = Cotton
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L1-2: innovation Crop Rotation. L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +50/85/120/155/190/230/265/300/335/370 Cotton Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Cotton Production; [Industrious tradition] +10% Cotton Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Cotton Textiles (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Agricultural Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month
- Market: +0.25% Cotton Sell Price, +0.25% Alum Sell Price, +0.25% Dyes Sell Price
- Needs → bonus: 40 Cotton → +20 Textiles Production, +0.0125 Artisan Taxes /month; 5 Alum/Dyes → +5% Textiles Production, +0.005 Prosperity growth /month

### Wickmaker (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 10 Cotton → +0.025 Artisan Taxes /month

### Cottonseed Mill (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +5/10/15/20/25% Cotton Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Cotton → +0.025 Agricultural Taxes /month

### Mixed Fabric Weaver (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 7. L3-5: district level 9
- Barony/county: +8/16/24/32/40% Textiles Production; [not government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month; [government is tribal] +0.025/0.05/0.075/0.1/0.125 Artisan Taxes /month
- Needs → bonus: 5 Silk → +0.02 Prestige /month; 10 Flax/Wool → +0.015 Artisan Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Cotton; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Cotton → +0.1 Barter Goods /month

Shared buildings that also fit here: Quilting Workshop, Naphtha Pit, Prospectors' Camps, Paper Workshop, Dyehouse, Seasonal Labor Quarters, Qanats & Windcatchers, Irrigation Network, Reservoirs and Cisterns, Minor Forestry, Iron Freeminers, Fishing Villages, Silver Freeminers, Gold Freeminers, Copper Freeminers, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Quarry District

General Building Effects; Stone Production; Provides Mining Tax

can be replaced by another district. Requires: has potential for trade good = Stone.

### Quarry (10 levels)

- Available if: has potential for trade good = Stone
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Prospecting; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Deep Mining; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +80/130/180/230/280/330/380/430/480/530 Stone Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Mining Taxes /month; [Mountaineer Ruralism tradition & Mountains] +40% Stone Production; [Industrious tradition] +20% Stone Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Mining Taxes /month

### Stonemasons (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Mining Taxes /month
- Needs → bonus: 10 Stone → -2% Walls district district construction gold cost, -2% Temple district district construction gold cost, -2% Border forts district district construction gold cost

### Stone Statue Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Mining Taxes /month
- Needs → bonus: 10 Stone → +0.02 Prestige /month

### Millstone Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +2/4/6/8/10% Mining Taxes
- Needs → bonus: 10 Stone → +0.025 Mining Taxes /month

### Whetstone Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 10 Stone → +0.025 Mining Taxes /month

### Mortar Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 7. L3-5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 10 Stone → -1% Construction gold cost, -1% District construction gold cost

### Grindstone Maker (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.05/0.1/0.15/0.2/0.25 Mining Taxes /month; [government is tribal] +0.025/0.05/0.075/0.1/0.125 Mining Taxes /month
- Needs → bonus: 10 Stone → +2% Artisan Taxes

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Stone; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Stone → +0.1 Barter Goods /month

### Quarry Port (5 levels)

- Available if: non-tribal holding; is coastal county
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +5/10/15/20/25% Stone Production, +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: -1/-1.25/-1.5/-1.75/-2% Stone Buy Price

Shared buildings that also fit here: Naphtha Pit, Tunneler's Guild, Prospectors' Camps, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Fishing District

General Building Effects; Fish Production; Provides Maritime Tax

can be replaced by another district. Requires: has potential for trade good = Fish.

### Fishery (10 levels)

- Available if: has potential for trade good = Fish
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Astrolabe; holding main building level 2+. L5-6: innovation Merchant Law; holding main building level 3+. L7-10: innovation Pilot Books; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Maritime Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Maritime Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Fish Production; [Fish potential] +60/105/150/195/240/285/330/375/420/465 Fish Production; [Industrious tradition] +10% Fish Production, +10% Gems Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Maritime Taxes /month; [Dexterous Fishermen tradition] +0.025/0.05/0.075/0.1/0.125/0.15/0.175/0.2/0.225/0.25 Maritime Taxes /month
- Market: [Taiga] +1% Salt Sell Price; [Baltic pillar or Balto-Finnic pillar or Central Germanic pillar or North Germanic pillar or 2 others] +1% Salt Sell Price
- Needs → bonus: 10 Salt [Taiga] → +10% Fish Production, +2% Maritime Taxes; 10 Salt [Baltic pillar or Balto-Finnic pillar or Central Germanic pillar or North Germanic pillar or 2 others] → +10% Fish Production, +2% Maritime Taxes, -0.5% Fish Buy Price

### Fish Oil Putrefaction Vats (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1: district level 3. L2: district level 4. L3: district level 5. L4: district level 7. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 10 Fish → +0.025 Maritime Taxes /month

### Glue Boiling Cauldrons (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +2/4/6/8/10% Books Production, +2/4/6/8/10% Carpentries Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Maritime Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Maritime Taxes /month
- Needs → bonus: 10 Fish → +0.01 Maritime Taxes /month

### Pearl Fishery (5 levels)

- Available if: non-tribal holding; pearl fishing banks county
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +25/50/75/100/125 Gems Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Maritime Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Maritime Taxes /month

### Garum Vats (5 levels)

- Available if: non-tribal holding; cultural pillar Eastern Roman
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1: district level 5. L2: district level 6. L3: district level 7. L4: district level 8. L5: district level 9
- Holder: +0.02/0.04/0.06/0.08/0.1 Prestige /month
- Needs → bonus: 10 Fish → +0.025 Artisan Taxes /month

### Fish Saltery (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Maritime Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Maritime Taxes /month
- Market: +0.5% Salt Sell Price
- Needs → bonus: 10 Salt → +10% Fish Production, +2% Maritime Taxes

### Netmakers (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Maritime Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Maritime Taxes /month
- Market: +0.5% Hemp Sell Price
- Needs → bonus: 10 Hemp → +8% Fish Production, +0.015 Maritime Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Fish; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Fish → +0.1 Barter Goods /month

### Fisherman's Levy (5 levels)

- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +55/90/125/160/195 levies; +50/100/150/200/250 Supply Limit
- Needs → bonus: 10 Fish → +5% Levy Reinforcement Rate, +0.025 Maritime Taxes /month

Shared buildings that also fit here: Walrus Hunting Camp, Naphtha Pit, Prospectors' Camps, Coopery, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Vineyard District

General Building Effects; Wine Production; Provides Agricultural Tax

can be replaced by another district. Requires: not rite has Alcohol Forbidden doctrine; has potential for trade good = Wine.

### Vineyards (10 levels)

- Available if: not rite has Alcohol Forbidden doctrine; has potential for trade good = Wine
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L1-2: innovation Crop Rotation. L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Wine Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Wine Production; [Industrious tradition] +10% Wine Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Beam Press (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: +8/16/24/32/40% Wine Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month

### Vinegar Stores (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Wine → +0.025 Agricultural Taxes /month

### Wine Distillery (5 levels)

- Available if: non-tribal holding; not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 7. L3-5: district level 9
- Barony/county: [not government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month; [government is tribal] +0.025/0.05/0.075/0.1/0.125 Artisan Taxes /month
- Needs → bonus: 10 Wine → +10 Medicaments Production, +0.025 Artisan Taxes /month

### Tartar Collector (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month; [government is tribal] +0.025/0.05/0.075/0.1/0.125 Agricultural Taxes /month
- Needs → bonus: 10 Wine → +10 Alum Production, +0.025 Artisan Taxes /month

### Barter Warehouses (5 levels)

- Available if: not rite has Alcohol Forbidden doctrine; production of trade good type: target = Wine; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Wine [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.1 Barter Goods /month

### Long-Term Wine Storage (5 levels)

- Available if: non-tribal holding; not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 10 Wine [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +1 Popular Opinion Baseline

### Soldiers' Feast Hall (5 levels)

- Available if: not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +2.5/5/7.5/10/12.5% Stationed Men-at-Arms Damage
- Needs → bonus: 10 Wine [without Alcohol for the Highborn doctrine or Alcohol Forbidden doctrine] → +0.025 Agricultural Taxes /month

Shared buildings that also fit here: Syrup Boiling Vats, Naphtha Pit, Prospectors' Camps, Coopery, Seasonal Labor Quarters, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Olive Growing District

General Building Effects; Olive Oil Production; Provides Agricultural & Artisan Tax; Additional Production: Medicaments

can be replaced by another district. Requires: has potential for trade good = Olive Oil.

### Olive Groves (10 levels)

- Available if: has potential for trade good = Olive Oil
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L1-2: innovation Crop Rotation. L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Olive Oil Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Olive Oil Production; [Industrious tradition] +10% Olive Oil Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Soapworks (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +2/4/6/8/10 Plague Resistance
- Needs → bonus: 10 Olive Oil → +0.015 Artisan Taxes /month

### Olive Mill (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +3/6/9/12/15% Agricultural Taxes
- Market: +0.5% Stone Sell Price
- Needs → bonus: 10 Stone → +5% Olive Oil Production, +2% Agricultural Taxes

### Oil Apothecary (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month
- Needs → bonus: 10 Olive Oil → +10 Medicaments Production, +0.025 Artisan Taxes /month

### Chandlery (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Growth towards Size Baseline /month
- Needs → bonus: 10 Olive Oil → +0.01 Artisan Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Olive Oil; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Olive Oil → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Coopery, Growers' Levy, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Rice Growing District

General Building Effects; Rice Production; Provides Agricultural & Artisan Tax; Additional Production: Beer & Textiles

can be replaced by another district. Requires: has potential for trade good = Rice.

### Rice Fields (10 levels)

- Available if: has potential for trade good = Rice
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: if not culture has Rice Cultivators tradition or Intensive Farming tradition: innovation Heavy Plow; holding main building level 2+. L5-6: if culture has Rice Cultivators tradition or Intensive Farming tradition: innovation Heavy Plow; holding main building level 2+; otherwise: innovation Advanced Mills; holding main building level 3+. L7-10: if culture has Rice Cultivators tradition or Intensive Farming tradition: innovation Advanced Mills; holding main building level 3+; otherwise: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Rice Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Rice Production; [Industrious tradition] +10% Rice Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month; [Rice Cultivators tradition or Intensive Farming tradition] +10% Prosperity growth factor, +50% Rice Production; [Champa Rice innovation & Wetlands] +5% Prosperity growth factor, +15% Rice Production

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Rice; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Rice → +0.1 Barter Goods /month

### Rice Winery (5 levels)

- Available if: not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3; Your Culture requires the Rice Wine Brewing Innovation. L3-4: district level 5; Your Culture requires the Rice Wine Brewing Innovation. L5: district level 9; Your Culture requires the Rice Wine Brewing Innovation
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Agricultural Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month
- Market: +0.5% Ceramics Sell Price
- Needs → bonus: 10 Rice → +10 Wine Production, +0.025 Agricultural Taxes /month; 5 Ceramics → +5% Wine Production, +2% Agricultural Taxes

### Straw Weaving (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Market: +0.25% Alum Sell Price, +0.25% Dyes Sell Price
- Needs → bonus: 10 Rice → +5 Textiles Production, +0.0125 Artisan Taxes /month; 5 Alum/Dyes → +5% Textiles Production, +0.005 Prosperity growth /month

### Thatchers' Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Needs → bonus: 10 Rice → -2% Villages district district construction gold cost, -2% Religious community district district construction gold cost, -2% Manor houses district district construction gold cost

### Bran Mill (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +5/10/15/20/25% Rice Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Market: -1/-1.25/-1.5/-1.75/-2% Rice Buy Price

### Husk Warehouse (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: +0.02/0.04/0.06/0.08/0.1 Growth towards Size Baseline /month; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month

### Fine Flour Mills (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 10 Rice → +0.025 Agricultural Taxes /month

### Rice Confectionary (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 10 Rice → +0.025 Artisan Taxes /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Coopery, Harvest Levy, Seasonal Labor Quarters, Qanats & Windcatchers, Irrigation Network, Reservoirs and Cisterns, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Millet Growing District

General Building Effects; Millet Production; Provides Agricultural Tax; Additional Production: Wood

can be replaced by another district. Requires: has potential for trade good = Millet.

### Millet Fields (10 levels)

- Available if: has potential for trade good = Millet
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Millet Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Millet Production; [Industrious tradition] +10% Millet Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Double-Cropping Fields (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: +5/10/15/20/25% Cotton Production, +5/10/15/20/25% Sugar Production, +5/10/15/20/25% Grain Production, +5/10/15/20/25% Fruit Production, +5/10/15/20/25% Rice Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month

### Sorghum Stalk Builders (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Hinterland Taxes /month
- Needs → bonus: 10 Millet → +5 Wood Production, +0.01 Prosperity growth /month

### Millet Distillery (5 levels)

- Available if: non-tribal holding; not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Millet → +0.1 Agricultural Taxes /month

### Fodder Stores (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Millet → -0.02 Stationed Light Cavalry Reduced Maintenance, -0.02 Stationed Light Cavalry Full Maintenance, -0.02 Stationed Heavy Cavalry Reduced Maintenance, -0.02 Stationed Heavy Cavalry Full Maintenance

### Millet Brewery (5 levels)

- Available if: not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Millet → +10 Beer Production, +0.025 Agricultural Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Millet; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Millet → +0.1 Barter Goods /month

### Millet Granaries (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +100/200/300/400/500 Supply Limit
- Needs → bonus: 10 Millet → +0.02 Growth towards Size Baseline /month, +0.02 Settlement Size when above Baseline /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Harvest Levy, Seasonal Labor Quarters, Qanats & Windcatchers, Irrigation Network, Reservoirs and Cisterns, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Mining District

General Building Effects; Minerals Production; Provides Mining & Artisan Tax; Additional Production: Jewelry

can be replaced by another district. Requires: (has potential for trade good = Iron OR has potential for trade good = Copper OR has potential for trade good = Gold OR has potential for trade good = Silver OR has potential for trade good = Gems OR has potential for trade good = Alum OR has potential for trade good = Jade OR has potential for trade good = Salt; any county province with (has building with flag = Special mine salt)).

### Mine (10 levels)

- Available if: (has potential for trade good = Iron OR has potential for trade good = Copper OR has potential for trade good = Gold OR has potential for trade good = Silver OR has potential for trade good = Gems OR has potential for trade good = Alum OR has potential for trade good = Jade OR has potential for trade good = Salt; any county province with (has building with flag = Special mine salt))
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Prospecting; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Deep Mining; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district; [not government is tribal] +0.175/0.35/0.525/0.7/0.875/1.05/1.225/1.4/1.575/1.75 Mining Taxes /month; [government is tribal] +0.0875/0.175/0.2625/0.35/0.4375/0.525/0.6125/0.7/0.7875/0.875 Mining Taxes /month; [Iron potential] +30/60/90/180/240/300/360/420/480/540 Iron Production; [Copper potential] +30/60/90/120/150/180/210/240/270/300 Copper Production; [Gold potential] +25/50/75/100/125/150/200/240/260/280 Gold Production; [Silver potential] +25/50/75/100/125/150/200/240/260/280 Silver Production; [Gems potential] +25/50/75/100/125/150/200/240/260/280 Gems Production; [Jade potential] +12/24/36/48/60/72/84/96/108/120 Jade Production; [Alum potential] +80/130/180/230/280/330/380/430/480/530 Alum Production; [Salt potential] +80/130/180/230/280/330/380/430/480/530 Salt Production; [Industrious tradition] +10% Minerals Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Mining Taxes /month
- Market: +0.5% Beasts of Burden Sell Price (from L2)
- Needs → bonus: 10 (from L2) Beasts of Burden → +5% Minerals Production (from L2), +2% Mining Taxes (from L2)

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Iron; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Iron → +0.1 Barter Goods /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Copper; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Copper → +0.1 Barter Goods /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Gold; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Gold → +0.1 Barter Goods /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Silver; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Silver → +0.1 Barter Goods /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Gems; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Gems → +0.1 Barter Goods /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Alum; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Alum → +0.1 Barter Goods /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Jade; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Jade → +0.1 Barter Goods /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Salt; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Salt → +0.1 Barter Goods /month

### Bronze Artisans (5 levels)

- Available if: non-tribal holding; production of trade good type: target = Copper
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building Mine or higher
- Barony/county: [not government is tribal] +0.3/0.4/0.5/0.6/0.7 Artisan Taxes /month; [government is tribal] +0.15/0.2/0.25/0.3/0.35 Artisan Taxes /month
- Needs → bonus: 5 Copper → +0.01 Prosperity growth /month, +0.05 Artisan Taxes /month

### Bell Foundry (3 levels)

- Available if: non-tribal holding; production of trade good type: target = Copper
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L1: district level 3. L2: district level 5. L3: district level 9
- Active only while: building Mine or higher
- Barony/county: [not government is tribal] +0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 5 Copper → +0.01 Prosperity growth /month, +0.05 Artisan Taxes /month

### Artillery Works (3 levels)

- Available if: non-tribal holding
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L1: building gunpowder; (building Bell Foundry III or higher OR building Powder Mills III or higher). L2-3: building gunpowder
- Barony/county: [not government is tribal] +0.1 Artisan Taxes /month; [government is tribal] +0.05 Artisan Taxes /month
- Needs → bonus: 15 Copper → +20% Stationed Siege Weapon Siege Progress

### Mint (5 levels)

- Available if: non-tribal holding; (production of trade good type: target = Copper OR production of trade good type: target = Silver OR production of trade good type: target = Gold)
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1: mint building unlock early medieval; No other mint exists in the Province: only one Mint (in the Mining District) or State Mint (in the Bureaucratic District) can be built. L2-3: innovation Banking; No other mint exists in the Province: only one Mint (in the Mining District) or State Mint (in the Bureaucratic District) can be built. L4-5: innovation Promissory Notes; No other mint exists in the Province: only one Mint (in the Mining District) or State Mint (in the Bureaucratic District) can be built
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 5 Copper → -1% Stationed Men-at-Arms Reduced Maintenance; 5 Silver → -1% Stationed Men-at-Arms Full Maintenance, +0.05 Civic Taxes /month; 5 Gold → +0.1 Civic Taxes /month

### Jewelers' Workshops (5 levels)

- Available if: non-tribal holding; (has potential for trade good = Gold OR has potential for trade good = Silver OR has potential for trade good = Gems OR has potential for trade good = Jade)
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +0.02/0.04/0.06/0.08/0.1 Prosperity growth /month; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Market: +0.5% Precious Stones Sell Price, +0.5% Precious Metals Sell Price
- Needs → bonus: 15 Precious Stones/Precious Metals → +20 Jewelry Production, +0.05 Artisan Taxes /month

### Blast Furnace (5 levels)

- Available if: non-tribal holding; has potential for trade good = Iron
- Cost: 130/185/260/350/460 Gold
- Build days: 180/270/365/730/1095
- Requires: L1: district level 6; innovation Blast Furnaces. L2: district level 7; innovation Blast Furnaces. L3: district level 8; innovation Blast Furnaces. L4: district level 9; innovation Blast Furnaces. L5: district level 10; innovation Blast Furnaces
- Barony/county: +20/40/60/80/100% Iron Production; [not government is tribal] +0.5/0.6/0.7/0.8/0.9 Mining Taxes /month; [government is tribal] +0.25/0.3/0.35/0.4/0.45 Mining Taxes /month

### Wind Furnace (5 levels)

- Available if: non-tribal holding; has potential for trade good = Iron
- Cost: 130/185/260/350/460 Gold
- Build days: 180/270/365/730/1095
- Requires: L1: district level 3; innovation Wootz Steel. L2: district level 4; innovation Wootz Steel. L3: district level 6; innovation Wootz Steel. L4: district level 8; innovation Wootz Steel. L5: district level 10
- Barony/county: +20/40/60/80/100% Iron Production; [not government is tribal] +0.5/0.6/0.7/0.8/0.9 Mining Taxes /month; [government is tribal] +0.25/0.3/0.35/0.4/0.45 Mining Taxes /month

### Weaponsmith (5 levels)

- Available if: non-tribal holding; production of trade good type: target = Iron
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Mining Taxes /month
- Market: +0.5% Iron Sell Price
- Needs → bonus: 5 Iron → +5% Stationed Men-at-Arms Damage, +0.05 Mining Taxes /month

### Harness Forge (5 levels)

- Available if: (production of trade good type: target = Iron OR production of trade good type: target = Copper)
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Mining Taxes /month
- Needs → bonus: 5 Base Metals → +2.5% Stationed Heavy Infantry Damage, +2.5% Stationed Heavy Infantry Toughness

### Alum Apothecary (5 levels)

- Available if: non-tribal holding; production of trade good type: target = Alum
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month
- Market: +0.5% Alum Sell Price
- Needs → bonus: 10 Alum → +10 Medicaments Production, +0.025 Artisan Taxes /month

### Tool Smithy (5 levels)

- Available if: non-tribal holding; (production of trade good type: target = Iron OR production of trade good type: target = Copper)
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2-5: district level 2
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Mining Taxes /month
- Market: +0.5% Base Metals Sell Price
- Needs → bonus: 5 Base Metals → +5% Stationed Men-at-Arms Damage, +5% Stationed Men-at-Arms Toughness, +0.05 Mining Taxes /month

Shared buildings that also fit here: Naphtha Pit, Tunneler's Guild, Iron Freeminers, Minor Forestry, Minor Cotton Fields, Fishing Villages, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Salt Harvesting District

General Building Effects; Salt Production; Provides Mining Tax

can be replaced by another district. Requires: has potential for trade good = Salt; no county province with (has building with flag = Special mine salt).

### Salt Works (10 levels)

- Available if: has potential for trade good = Salt
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Prospecting; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Deep Mining; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Salt Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Mining Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Salt Production; [Industrious tradition] +10% Salt Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Mining Taxes /month
- Market: -2% Salt Buy Price (from L3)
- Needs → bonus: 10 (from L2) Wood → +5% Salt Production (from L2), +2% Mining Taxes (from L2)

### Pan-Smith (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Mining Taxes /month
- Needs → bonus: 5 Iron → +5% Salt Production, +2% Mining Taxes

### Salt Taxation Office (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Civic Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month
- Needs → bonus: 10 Salt → +0.025 Civic Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Salt; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Salt → +0.1 Barter Goods /month

### Sack & Basket Weavers (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: -2% Salt Buy Price
- Needs → bonus: 10 Hemp → +0.002 Prosperity growth /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Amber Harvesting District

General Building Effects; Amber Production; Provides Hinterland Tax; Additional Production: Medicaments

can be replaced by another district. Requires: has potential for trade good = Amber.

### Amber Works (10 levels)

- Available if: has potential for trade good = Amber
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Prospecting; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Deep Mining; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +40/75/115/150/190/225/300/360/390/420 Amber Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Hinterland Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Amber Production; [Industrious tradition] +10% Amber Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Hinterland Taxes /month
- Market: -2% Amber Buy Price

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Amber; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Amber → +0.1 Barter Goods /month

### Bead Turner (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Holder: +0.02/0.04/0.06/0.08/0.1 Piety /month
- Needs → bonus: 10 Amber → +0.015 Hinterland Taxes /month

### Amber Oil Maker (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Hinterland Taxes /month
- Needs → bonus: 10 Amber → +5 Medicaments Production, +0.01 Prosperity growth /month

### Amber Carver (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 10 Amber → +0.02 Hinterland Taxes /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Silk Growing District

General Building Effects; Silk Production; Provides Agricultural & Artisan Tax; Additional Production: Textiles & Books & Paper

can be replaced by another district. Requires: has potential for trade good = Silk.

### Mulberry Groves (10 levels)

- Available if: has potential for trade good = Silk
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Craft Ordinances; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Silk Production; [not government is tribal] +0.2/0.4/0.6/0.8/1/1.2/1.4/1.6/1.8/2 Agricultural Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Silk Production; [Industrious tradition] +10% Silk Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Silk Textiles (10 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L2-4: district level 2. L5-8: district level 5. L9-10: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1/1.2/1.4/1.6/1.8/2 Agricultural Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month
- Market: +0.75% Silk Sell Price, +0.75% Alum Sell Price, +0.75% Dyes Sell Price
- Needs → bonus: 10 Silk → +20 Textiles Production, +0.0125 Artisan Taxes /month; 5 Alum/Dyes → +5% Textiles Production, +0.005 Prosperity growth /month

### Mulberry Paper Mill (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month
- Needs → bonus: 10 Silk → +20 Books & Paper Production, +0.025 Artisan Taxes /month

### Floss Spinnery (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month

### Pupae Grinder (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +2/4/6/8/10% Agricultural Taxes, +5/7.5/10/12.5/15% Silk Production

### Half-Silk Weavery (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 10 Fabric → +0.025 Artisan Taxes /month; 10 Silk → +0.02 Prestige /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Silk; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Silk → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Paper Workshop, Dyehouse, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Furrier District

General Building Effects; Furs Production; Provides Hinterland & Artisan Tax; Additional Production: Leather

can be replaced by another district. Requires: has potential for trade good = Furs.

### Trapping Grounds (10 levels)

- Available if: has potential for trade good = Furs
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Coppicing; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Furs Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Hinterland Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Furs Production; [Industrious tradition] +10% Furs Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Hinterland Taxes /month

### Fur Trading Post (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Hinterland Taxes /month
- Needs → bonus: 10 Fabric/Salt → +2% Furs Production, +0.015 Hinterland Taxes /month; 5 (from L3) Silver → +2% Furs Production (from L3), +0.015 Hinterland Taxes /month (from L3)

### Musk Processing Shop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Hinterland Taxes /month
- Needs → bonus: 10 Furs → +10 Incense Production, +0.025 Hinterland Taxes /month

### Smokehouse (5 levels)

- Available if: non-tribal holding; building requirement meat allowed
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Hinterland Taxes /month
- Needs → bonus: 10 Furs → +10 Cured Meat Production, +0.025 Hinterland Taxes /month; 10 Salt → +5% Cured Meat Production, +0.015 Hinterland Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Furs; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Furs → +0.1 Barter Goods /month

### Furriers (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Needs → bonus: 10 Furs → +0.01 Prosperity growth /month

### Noble Hunting Lodges (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: +2.5/5/7.5/10/12.5% Stationed Heavy Infantry Damage
- Holder: +0.02/0.04/0.06/0.08/0.1 Prestige /month
- Needs → bonus: 10 Furs → +0.02 Prestige /month

### Trackers' Lodge (5 levels)

- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Hinterland Taxes /month; +2.5/5/7.5/10/12.5% Stationed Skirmishers Damage
- Needs → bonus: 10 Furs → +10% Stationed Skirmishers Pursuit, +10% Stationed Skirmishers Screen

### Fur Tannery (5 levels)

- Available if: non-tribal holding; not rite has Nothing of the Slain doctrine; production of trade good type: target = Furs
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.4/0.5/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.2/0.25/0.25 Artisan Taxes /month
- Market: +0.5% Furs Sell Price, +0.5% Wood Sell Price, +0.5% Salt Sell Price (from L2), +0.5% Alum Sell Price (from L2)
- Needs → bonus: 10 Furs → +20 Leather Production, +0.025 Artisan Taxes /month; 10 Wood → +10% Leather Production, +2% Artisan Taxes; 10 (from L2) Salt → +50% Leather Production (from L2), +0.025 Artisan Taxes /month (from L2); 5 (from L2) Alum → +50% Leather Production (from L2), +0.025 Artisan Taxes /month (from L2)

Shared buildings that also fit here: Walrus Hunting Camp, Naphtha Pit, Prospectors' Camps, Cordwainers, Saddlers, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Spice Growing District

General Building Effects; Spices Production; Provides Agricultural Tax; Additional Production: Medicaments

can be replaced by another district. Requires: has potential for trade good = Spices.

### Spice Plantation (10 levels)

- Available if: has potential for trade good = Spices
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Craft Ordinances; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +40/60/80/100/120/140/160/180/200/240 Spices Production; [not government is tribal] +0.2/0.4/0.6/0.8/1/1.2/1.4/1.6/1.8/2 Agricultural Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Spices Production; [Industrious tradition] +10% Spices Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Spice Apothecary (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month
- Needs → bonus: 10 Spices → +10 Medicaments Production, +0.025 Artisan Taxes /month

### Comfit Maker (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month
- Needs → bonus: 5 Sugar → +5% Spices Production, -0.4% Spices Buy Price

### Garbler Office (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Market: -1/-2/-3/-4/-5% Spices Buy Price
- Needs → bonus: 10 Spices → +0.025 Artisan Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Spices; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Spices → +0.1 Barter Goods /month

### Compound Powder Grinder (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month, +5/10/15/20/25% Spices Production
- Market: -1/-1.25/-1.5/-1.75/-2% Spices Buy Price

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Plantation Levy, Seasonal Labor Quarters, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Tea Growing District

General Building Effects; Tea Production; Provides Agricultural Tax

can be replaced by another district. Requires: has potential for trade good = Tea.

### Tea Plantation (10 levels)

- Available if: has potential for trade good = Tea
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Craft Ordinances; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Tea Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Tea Production; [Industrious tradition] +10% Tea Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month
- Needs → bonus: 10 (from L2) Wood → +5% Tea Production (from L2), +2% Agricultural Taxes (from L2)

### Charcoal Burners (5 levels)

- Available if: non-tribal holding; not building Tea House or higher
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Hinterland Taxes /month
- Needs → bonus: 10 Wood → +5% Tea Production, +0.015 Hinterland Taxes /month

### Jar Packing Workshops (5 levels)

- Available if: non-tribal holding; not building Tea House or higher
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: -5% Tea Buy Price
- Needs → bonus: 5 Ceramics → +0.015 Agricultural Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Tea; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Tea → +0.1 Barter Goods /month

### Tea Stalls (5 levels)

- Available if: non-tribal holding; not building Tea House or higher
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1: not building Tea House or higher. L2: district level 2; not building Tea House or higher. L3-4: district level 5; not building Tea House or higher. L5: district level 9; not building Tea House or higher
- Barony/county: +1/2/3/4/5 Popular Opinion Baseline
- Needs → bonus: 10 Tea → +1 Popular Opinion Baseline

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Growers' Levy, Seasonal Labor Quarters, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Dyemaking District

General Building Effects; Dyes Production; Provides Agricultural Tax

can be replaced by another district. Requires: has potential for trade good = Dyes.

### Dye Works (10 levels)

- Available if: has potential for trade good = Dyes
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Craft Ordinances; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Dyes Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Dyes Production; [Industrious tradition] +10% Dyes Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Lake Pigment Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 10 Dyes → +5% Books & Paper Production, +0.025 Artisan Taxes /month; 5 Alum → +2% Artisan Taxes

### Dyeing Pits (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 10 Dyes → +0.025 Artisan Taxes /month; 10 Fabric → +20 Textiles Production, +0.0125 Artisan Taxes /month; 5 Alum → +5% Textiles Production, +0.025 Artisan Taxes /month

### Packing Warehouse (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Market: -1/-1.25/-1.5/-1.75/-2% Dyes Buy Price
- Needs → bonus: 10 Hemp → +5% Dyes Production, +0.015 Agricultural Taxes /month

### Illumination Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 7. L3-5: district level 9
- Holder: +0.02/0.04/0.06/0.08/0.1 Prestige /month
- Needs → bonus: 10 Dyes → +20 Books & Paper Production, +0.025 Artisan Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Dyes; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Dyes → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Ivory Hunting District

General Building Effects; Ivory Production; Provides Hinterland Tax

can be replaced by another district. Requires: has potential for trade good = Ivory.

### Elephant Forests (10 levels)

- Available if: has potential for trade good = Ivory
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Coppicing; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Ivory Production; [not government is tribal] +0.2/0.4/0.6/0.8/1/1.2/1.4/1.6/1.8/2 Hinterland Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Hinterland Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Ivory Production; [Industrious tradition] +10% Ivory Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Hinterland Taxes /month

### Sacred Elephant Compound (5 levels)

- Available if: non-tribal holding; (county faith religion = Hinduism OR county faith religion = Buddhism OR county faith religion = Jainism)
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Active only while: (county faith religion = Hinduism OR county faith religion = Buddhism OR county faith religion = Jainism)
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Religious Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Religious Taxes /month
- Needs → bonus: 10 Ivory → +0.02 Piety /month

### War-Elephant Compound (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Civic Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Civic Taxes /month
- Needs → bonus: 10 Ivory → +2.5% Stationed Elephant Cavalry Damage, +2.5% Stationed Elephant Cavalry Toughness

### Labor Elephant Pens (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Hinterland Taxes /month
- Needs → bonus: 10 Ivory → -2% Temple district district construction gold cost, -2% Mandala district district construction gold cost, -2% Religious community district district construction gold cost, -2% Villages district district construction gold cost, -2% Walls district district construction gold cost, -2% Urban housing district district construction gold cost

### Ivory Carvers (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 10 Ivory → +0.05 Prosperity growth /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Ivory; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Ivory → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Sugar Growing District

General Building Effects; Sugar Production; Provides Agricultural & Artisan Tax

can be replaced by another district. Requires: has potential for trade good = Sugar.

### Sugar Plantation (10 levels)

- Available if: has potential for trade good = Sugar
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L1-2: innovation Crop Rotation. L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +40/60/80/100/120/140/160/180/200/240 Sugar Production; [not government is tribal] +0.2/0.4/0.6/0.8/1/1.2/1.4/1.6/1.8/2 Agricultural Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Sugar Production; [Industrious tradition] +10% Sugar Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Sugar Distillery (5 levels)

- Available if: non-tribal holding; not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Market: +0.5% Sugar Sell Price
- Needs → bonus: 10 Sugar → +0.1 Artisan Taxes /month

### Confectionery (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 10 Sugar → +0.025 Artisan Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Sugar; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Sugar → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Plantation Levy, Seasonal Labor Quarters, Qanats & Windcatchers, Irrigation Network, Reservoirs and Cisterns, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Incense Harvesting District

General Building Effects; Incense Production; Provides Agricultural Tax

can be replaced by another district. Requires: has potential for trade good = Incense.

### Incense Plantation (10 levels)

- Available if: has potential for trade good = Incense
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Craft Ordinances; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Incense Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Incense Production; [Industrious tradition] +10% Incense Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Compound Perfumery (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 10 Incense → +0.025 Artisan Taxes /month

### Sorting and Packaging Warehouse (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +10/15/20/25/30% Incense Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month

### Distillation Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 5 Spices → +8% Incense Production, +0.025 Artisan Taxes /month; 5 Glass → +0.025 Artisan Taxes /month

### Cosmetic Shop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 10 Incense → +0.015 Artisan Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Incense; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Incense → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Seasonal Labor Quarters, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Medicinal Plant Harvesting District

General Building Effects; Medicaments Production; Provides Artisan Tax

can be replaced by another district. Requires: has potential for trade good = Medicaments.

### Medicinal Gardens (10 levels)

- Available if: has potential for trade good = Medicaments
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Craft Ordinances; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Medicaments Production; [not government is tribal] +0.2/0.4/0.6/0.8/1/1.2/1.4/1.6/1.8/2 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Artisan Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Medicaments Production; [Medicinal Herbalists tradition] +10% Artisan Taxes; [Industrious tradition] +10% Medicaments Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Artisan Taxes /month

### Apothecary (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Needs → bonus: 10 Medicaments → +0.02 Artisan Taxes /month

### Theriac Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: -1/-1.25/-1.5/-1.75/-2% Medicaments Buy Price
- Needs → bonus: 10 Honey → +3% Medicaments Production, +0.015 Artisan Taxes /month; 5 Spices → +3% Medicaments Production, +0.015 Artisan Taxes /month

### Perfumery (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 10 Medicaments → +10 Incense Production, +0.025 Artisan Taxes /month

### Stupefactives Apothecary (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 7. L3-5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 10 Medicaments → +2 Popular Opinion Baseline, +0.025 Artisan Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Medicaments; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Medicaments → +0.1 Barter Goods /month

### Local Hospital (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +1/2/3/4/5 Plague Resistance
- Needs → bonus: 10 Medicaments → +5 Settlement Size Baseline, +2.5% Stationed Men-at-Arms Reinforcement Rate

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Seasonal Labor Quarters, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Local Pottery, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Ceramics Making District

General Building Effects; Ceramics Production; Provides Artisan Tax; Additional Production: Glass

can be replaced by another district. Requires: has potential for trade good = Ceramics.

### Pottery Works (10 levels)

- Available if: has potential for trade good = Ceramics
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Craft Ordinances; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Ceramics Production; [not government is tribal] +0.2/0.4/0.6/0.8/1/1.2/1.4/1.6/1.8/2 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Artisan Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Ceramics Production; [Industrious tradition] +10% Ceramics Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Artisan Taxes /month
- Needs → bonus: 5 (from L8) Salt → +5% Ceramics Production (from L8), +0.025 Artisan Taxes /month (from L8)

### Charcoal Burners (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.5% Wood Sell Price
- Needs → bonus: 10 Wood → +5% Ceramics Production, +0.015 Artisan Taxes /month

### Glazeworks (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Market: +0.5% Dyes Sell Price
- Needs → bonus: 10 Dyes → +5% Ceramics Production, +0.02 Artisan Taxes /month

### Luxury Ceramics Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month
- Market: +1% Ceramics Sell Price
- Needs → bonus: 5 Ceramics → +1 Court grandeur baseline add

### Dragon Kiln (5 levels)

- Available if: non-tribal holding; culture has Dragon Kilns innovation
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month
- Market: +0.5% Wood Sell Price
- Needs → bonus: 30 Wood → +5% Ceramics Production, +0.03 Artisan Taxes /month

### Tile Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: +0.005/0.01/0.015/0.02/0.025 Prosperity per Settlement Size Level /month
- Market: +0.5% Ceramics Sell Price
- Needs → bonus: 10 Ceramics → -2% Urban housing district district construction gold cost, -2% Patrician district district construction gold cost, -2% Temple district district construction gold cost, -2% Bureaucratic district district construction gold cost, -2% Household district district construction gold cost

### Fritware Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Market: +0.5% Ceramics Sell Price
- Needs → bonus: 10 Ceramics → +5 Glass Production, +0.02 Artisan Taxes /month

### Pipe-Making Shops (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month; [government is tribal] +0.025/0.05/0.075/0.1/0.125 Artisan Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Ceramics; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Ceramics → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Beehives, Horse Grazing.

## Hemp Growing District

General Building Effects; Hemp Production; Provides Agricultural & Artisan Tax; Additional Production: Textiles

can be replaced by another district. Requires: has potential for trade good = Hemp.

### Hemp Fields (10 levels)

- Available if: has potential for trade good = Hemp
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L1-2: innovation Crop Rotation. L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Hemp Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Hemp Production; [Industrious tradition] +10% Hemp Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Hemp Thatching (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 10 Hemp → -2% Villages district district construction gold cost, -2% Religious community district district construction gold cost, -2% Manor houses district district construction gold cost

### Ropeworks (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Market: -1% Hemp Buy Price
- Needs → bonus: 10 Hemp → +0.015 Artisan Taxes /month

### Hemp Weaving (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Market: +0.25% Alum Sell Price, +0.25% Dyes Sell Price
- Needs → bonus: 10 Hemp → +5 Textiles Production, +0.0125 Artisan Taxes /month; 5 Alum/Dyes → +5% Textiles Production, +0.005 Prosperity growth /month

### Naval Supplies (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Needs → bonus: 10 Hemp → +2% Maritime Taxes

### Breaking Mill (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: +8/16/24/32/40% Hemp Production, +2/4/6/8/10% Agricultural Taxes

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Hemp; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Hemp → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Bowyer's Workshop, Prospectors' Camps, Seasonal Labor Quarters, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Flax, Beehives, Horse Grazing.

## Flax Growing District

General Building Effects; Flax Production; Provides Agricultural & Artisan Tax; Additional Production: Textiles & Books & Paper

can be replaced by another district. Requires: has potential for trade good = Flax.

### Flax Fields (10 levels)

- Available if: has potential for trade good = Flax
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L1-2: innovation Crop Rotation. L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +50/85/120/155/190/230/265/300/335/370 Flax Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Flax Production; [Industrious tradition] +10% Flax Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Linen Textiles (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Agricultural Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month
- Market: +0.25% Flax Sell Price, +0.25% Alum Sell Price, +0.25% Dyes Sell Price
- Needs → bonus: 40 Flax → +20 Textiles Production, +0.0125 Artisan Taxes /month; 5 Alum/Dyes → +5% Textiles Production, +0.005 Prosperity growth /month

### Linseed Press (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Flax → +5% Cattle Production, +0.05 Agricultural Taxes /month

### Varnishing Workshop (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5; building Linseed Press or higher. L5: district level 9; building Linseed Press or higher
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Needs → bonus: 10 Flax/Carpentries → +0.025 Artisan Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Flax; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Flax → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Paper Workshop, Dyehouse, Seasonal Labor Quarters, Qanats & Windcatchers, Irrigation Network, Reservoirs and Cisterns, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Beehives, Horse Grazing.

## Apiary District

General Building Effects; Honey Production; Provides Agricultural & Artisan Tax; Additional Production: Beer & Medicaments

can be replaced by another district. Requires: has potential for trade good = Honey.

### Apiaries (10 levels)

- Available if: has potential for trade good = Honey
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L3-4: innovation Coppicing; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Honey Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Honey Production; [Industrious tradition] +10% Honey Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Honey Apothecary (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month
- Needs → bonus: 10 Honey → +10 Medicaments Production, +0.025 Artisan Taxes /month

### Beeswax Works (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Growth towards Size Baseline /month
- Needs → bonus: 10 Honey → +0.025 Artisan Taxes /month

### Mead Brewery (5 levels)

- Available if: not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1: Your Culture requires the Mead Brewing Innovation. L2: district level 2; Your Culture requires the Mead Brewing Innovation. L3-4: district level 5; Your Culture requires the Mead Brewing Innovation. L5: district level 9; Your Culture requires the Mead Brewing Innovation
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [Brewing Culture tradition] +1/2/3/4/5 Popular Opinion Baseline; [Ritual Celebrations tenet] +1/2/3/4/5 Popular Opinion Baseline
- Market: +0.5% Honey Sell Price
- Needs → bonus: 10 Honey → +10 Beer Production, +0.025 Artisan Taxes /month

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Honey; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Honey → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Coopery, Growers' Levy, Seasonal Labor Quarters, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Horse Grazing.

## Fruit Harvesting District

General Building Effects; Fruit Production; Provides Agricultural & Artisan Tax; Additional Production: Beer

can be replaced by another district. Requires: has potential for trade good = Fruit.

### Orchards (10 levels)

- Available if: has potential for trade good = Fruit
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L1-2: innovation Crop Rotation. L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Fruit Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Fruit Production; [Industrious tradition] +10% Fruit Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month

### Fruit Distillery (5 levels)

- Available if: non-tribal holding; not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Market: +0.5% Fruit Sell Price
- Needs → bonus: 10 Fruit → +0.1 Artisan Taxes /month

### Cider Brewery (5 levels)

- Available if: not rite has Alcohol Forbidden doctrine
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-2: district level 3. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [Brewing Culture tradition] +1/2/3/4/5 Popular Opinion Baseline; [Ritual Celebrations tenet] +1/2/3/4/5 Popular Opinion Baseline
- Market: +0.5% Fruit Sell Price
- Needs → bonus: 10 Fruit → +10 Beer Production, +0.025 Artisan Taxes /month

### Drying Terraces (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +5/10/15/20/25% Fruit Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Market: -1/-1.25/-1.5/-1.75/-2% Fruit Buy Price

### Preserved Fruit Workshops (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Fruit → +5 Food Supply, +0.025 Agricultural Taxes /month; 5 (from L3) Sugar → +0.05 Artisan Taxes /month (from L3)

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Fruit; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Fruit → +0.1 Barter Goods /month

Shared buildings that also fit here: Syrup Boiling Vats, Naphtha Pit, Prospectors' Camps, Coopery, Growers' Levy, Seasonal Labor Quarters, Qanats & Windcatchers, Irrigation Network, Reservoirs and Cisterns, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Horse Grazing.

## Horse Rearing District

General Building Effects; Horses Production; Provides Agricultural Tax

can be replaced by another district. Requires: has potential for trade good = Horses.

### Horse Pastures (10 levels)

- Available if: has potential for trade good = Horses
- Cost: 15/25/40/60/90/135/200/300/450/675 Gold
- Build days: 180/270/365/730/1095/1095/1095/1095/1095/1095
- Requires: L1-2: innovation Crop Rotation. L3-4: innovation Heavy Plow; holding main building level 2+. L5-6: innovation Advanced Mills; holding main building level 3+. L7-10: innovation Putting-Out System; holding main building level 4+
- Barony/county: +1/1/2/2/3/3/4/4/4/4 Building slots for host district, +60/105/150/195/240/285/330/375/420/465 Horses Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5/0.6/0.7/0.8/0.9/1 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25/0.3/0.35/0.4/0.45/0.5 Agricultural Taxes /month; [Mountaineer Ruralism tradition & Mountains] +25% Horses Production; [Industrious tradition] +10% Horses Production, +0.025/0.025/0.025/0.025/0.05/0.05/0.05/0.05/0.075/0.075 Agricultural Taxes /month; [Pastoralism tradition] -0.02 Stationed Light Cavalry Reduced Maintenance, -0.02 Stationed Light Cavalry Full Maintenance, +1/2/3/4/5/6/7/8/9/10% Agricultural Taxes, +1/2/3/4/5/6/7/8/9/10% Levy Size; [Horse Breeders tradition] +0.025/0.05/0.075/0.1/0.125/0.15/0.175/0.2/0.225/0.25 Agricultural Taxes /month

### Warhorse Training (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Horses → -0.02 Stationed Light Cavalry Reduced Maintenance, -0.02 Stationed Light Cavalry Full Maintenance, -0.02 Stationed Heavy Cavalry Reduced Maintenance, -0.02 Stationed Heavy Cavalry Full Maintenance, +2.5% Stationed Light Cavalry Damage, +2.5% Stationed Heavy Cavalry Damage, +2.5% Stationed Archer Cavalry Damage

### Stud Farm (5 levels)

- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Grain → +8% Horses Production, +2% Agricultural Taxes

### Barter Warehouses (5 levels)

- Available if: production of trade good type: target = Horses; is wanua government
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Active only while: building requirement wanua
- Needs → bonus: 10 Horses → +0.1 Barter Goods /month

Shared buildings that also fit here: Naphtha Pit, Prospectors' Camps, Minor Forestry, Minor Cotton Fields, Fishing Villages, Iron Freeminers, Silver Freeminers, Gold Freeminers, Copper Freeminers, Salt Collectors, Minor Alum Mine, Gem Freeminers, Minor Jade Mine, Stonecutters, Ivory Camp, Local Dyes, Murex Fisheries, Spice Gardens, Tea Gardens, Fruit Gardens, Small Winery, Small Sugar Plantations, Herb Gardens, Minor Silk Plantation, Minor Grazing, Minor Grain Farms, Sheep Grazing, Amber Collectors, Trappers, Olive Orchard, Small Millet Fields, Rice Paddies, Incense Harvesters, Local Hemp, Local Flax, Horse Grazing.

## Shared resource district buildings

### Naphtha Pit (5 levels)

- In: all resource districts
- Available if: non-tribal holding; naphta county
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +10/20/30/40/50 Medicaments Production, +5/7.5/10/12.5/15% Stationed Men-at-Arms Siege Progress; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Mining Taxes /month

### Bowyer's Workshop (5 levels)

- In: Forestry District, Hemp Growing District
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Hinterland Taxes /month
- Needs → bonus: 10 Carpentries → +2.5% Stationed Archers Damage

### Prospectors' Camps (3 levels)

- In: 28 of 29 resource districts
- Available if: non-tribal holding; culture has Ancient Miners tradition
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Prospecting. L3: innovation Advanced Mills
- Barony/county: [not government is tribal] +0.2/0.4/0.6 Mining Taxes /month; [government is tribal] +0.1/0.2/0.3 Mining Taxes /month

### Iron Freeminers (3 levels)

- In: all resource districts
- Available if: has potential for trade good = Iron; not building Mine or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Prospecting. L3: innovation Advanced Mills
- Barony/county: +25/50/75 Iron Production; [not government is tribal] +0.1/0.2/0.3 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15 Mining Taxes /month

### Minor Cotton Fields (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Cotton; not building Cotton Fields or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +15/30/45 Cotton Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Fishing Villages (3 levels)

- In: all resource districts
- Available if: has potential for trade good = Fish; not building Fishery or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Astrolabe. L3: innovation Merchant Law
- Barony/county: +20/40/60 Fish Production; [not government is tribal] +0.1/0.2/0.3 Maritime Taxes /month; [government is tribal] +0.05/0.1/0.15 Maritime Taxes /month
- Needs → bonus: 10 Salt [Taiga] → +10% Fish Production, +2% Maritime Taxes; 10 Salt [Baltic pillar or Balto-Finnic pillar or Central Germanic pillar or North Germanic pillar or 2 others] → +10% Fish Production, +2% Maritime Taxes, -0.5% Fish Buy Price

### Silver Freeminers (3 levels)

- In: all resource districts
- Available if: has potential for trade good = Silver; not building Mine or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Prospecting. L3: innovation Advanced Mills
- Barony/county: +10/20/30 Silver Production; [not government is tribal] +0.1/0.2/0.3 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15 Mining Taxes /month

### Gold Freeminers (3 levels)

- In: all resource districts
- Available if: has potential for trade good = Gold; not building Mine or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Prospecting. L3: innovation Advanced Mills
- Barony/county: +10/20/30 Gold Production; [not government is tribal] +0.1/0.2/0.3 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15 Mining Taxes /month

### Copper Freeminers (3 levels)

- In: all resource districts
- Available if: has potential for trade good = Copper; not building Mine or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Prospecting. L3: innovation Advanced Mills
- Barony/county: +10/20/30 Copper Production; [not government is tribal] +0.1/0.2/0.3 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15 Mining Taxes /month

### Salt Collectors (3 levels)

- In: 26 of 29 resource districts
- Available if: has potential for trade good = Salt; not building Mine or higher; not building Salt Works or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Prospecting. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Salt Production; [not government is tribal] +0.1/0.2/0.3 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15 Mining Taxes /month

### Minor Alum Mine (3 levels)

- In: all resource districts
- Available if: has potential for trade good = Alum; not building Mine or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Prospecting. L3: innovation Advanced Mills
- Barony/county: +10/20/30 Alum Production; [not government is tribal] +0.1/0.2/0.3 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15 Mining Taxes /month

### Gem Freeminers (3 levels)

- In: all resource districts
- Available if: has potential for trade good = Gems; not building Mine or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Prospecting. L3: innovation Advanced Mills
- Barony/county: +10/20/30 Gems Production; [not government is tribal] +0.1/0.2/0.3 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15 Mining Taxes /month

### Minor Jade Mine (3 levels)

- In: all resource districts
- Available if: has potential for trade good = Jade; not building Mine or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Prospecting. L3: innovation Advanced Mills
- Barony/county: +10/20/30 Jade Production; [not government is tribal] +0.1/0.2/0.3 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15 Mining Taxes /month

### Stonecutters (3 levels)

- In: 26 of 29 resource districts
- Available if: has potential for trade good = Stone; not building Quarry or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Prospecting. L3: innovation Advanced Mills
- Barony/county: +25/50/75 Stone Production; [not government is tribal] +0.1/0.2/0.3 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15 Mining Taxes /month

### Ivory Camp (3 levels)

- In: 27 of 29 resource districts
- Available if: has potential for trade good = Ivory; not building Elephant Forests or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Coppicing. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Ivory Production; [not government is tribal] +0.1/0.2/0.3 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15 Hinterland Taxes /month

### Local Dyes (3 levels)

- In: all resource districts
- Available if: has potential for trade good = Dyes; not building Dye Works or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Craft Ordinances. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Dyes Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Murex Fisheries (5 levels)

- In: all resource districts
- Available if: building murex fisheries requirement
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-3: not has county modifier = Backwater. L4: not has county modifier = Backwater; innovation Craft Ordinances. L5: not has county modifier = Backwater; innovation Advanced Mills
- Barony/county: +10/15/20/25/30 Dyes Production; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Maritime Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Maritime Taxes /month
- Holder: [government is administrative] +0.5/1/1.5/2/3 Influence /month

### Spice Gardens (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Spices; not building Spice Plantation or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Craft Ordinances. L3: innovation Advanced Mills
- Barony/county: +10/20/30 Spices Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Tea Gardens (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Tea; not building Tea Plantation or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Craft Ordinances. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Tea Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Fruit Gardens (3 levels)

- In: all resource districts
- Available if: has potential for trade good = Fruit; not building Orchards or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Fruit Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Small Winery (3 levels)

- In: 28 of 29 resource districts
- Available if: not rite has Alcohol Forbidden doctrine; has potential for trade good = Wine; not building Vineyards or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Wine Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Small Sugar Plantations (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Sugar; not building Sugar Plantation or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +10/20/30 Sugar Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Local Pottery (3 levels)

- In: 23 of 29 resource districts
- Available if: has potential for trade good = Ceramics; not building Pottery Works or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Craft Ordinances. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Ceramics Production; [not government is tribal] +0.1/0.2/0.3 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15 Artisan Taxes /month

### Herb Gardens (3 levels)

- In: 28 of 29 resource districts
- Available if: (has potential for trade good = Medicaments OR culture has Medicinal Herbalists tradition); not building Medicinal Gardens or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Craft Ordinances. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Medicaments Production; [not government is tribal] +0.1/0.2/0.3 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15 Artisan Taxes /month

### Minor Silk Plantation (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Silk; not building Mulberry Groves or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Craft Ordinances. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Silk Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Minor Grazing (3 levels)

- In: 27 of 29 resource districts
- Available if: has potential for trade good = Cattle; not building Cattle Pastures or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Cattle Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Minor Grain Farms (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Grain; not building Grain Fields or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L1: innovation Crop Rotation. L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Grain Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Sheep Grazing (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Wool; not building Sheep Pastures or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +15/30/45 Wool Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Amber Collectors (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Amber; not building Amber Works or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Prospecting. L3: innovation Advanced Mills
- Barony/county: +10/20/30 Amber Production; [not government is tribal] +0.1/0.2/0.3 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15 Hinterland Taxes /month

### Trappers (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Furs; not building Trapping Grounds or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Coppicing. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Furs Production; [not government is tribal] +0.1/0.2/0.3 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15 Hinterland Taxes /month

### Olive Orchard (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Olive Oil; not building Olive Groves or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Olive Oil Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Small Millet Fields (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Millet; not building Millet Fields or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L1: innovation Crop Rotation. L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Millet Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Rice Paddies (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Rice; not building Rice Fields or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L1: innovation Crop Rotation. L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Rice Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Incense Harvesters (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Incense; not building Incense Plantation or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Craft Ordinances. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Incense Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Local Hemp (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Hemp; not building Hemp Fields or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Hemp Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Local Flax (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Flax; not building Flax Fields or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +15/30/45 Flax Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Beehives (3 levels)

- In: 26 of 29 resource districts
- Available if: has potential for trade good = Honey; not building Apiaries or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Coppicing. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Honey Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Horse Grazing (3 levels)

- In: all resource districts
- Available if: has potential for trade good = Horses; not building Horse Pastures or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Heavy Plow. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Horses Production; [not government is tribal] +0.1/0.2/0.3 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15 Agricultural Taxes /month

### Coopery (5 levels)

- In: Grain Growing District, Fishing District, Vineyard District, Olive Growing District, Rice Growing District, Apiary District, Fruit Harvesting District
- Available if: non-tribal holding; (production of trade good type: target = Wine OR production of trade good type: target = Beer OR production of trade good type: target = Fish OR production of trade good type: target = Olive Oil)
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.03/0.04/0.05/0.06/0.07 Artisan Taxes /month; [government is tribal] +0.015/0.02/0.025/0.03/0.035 Artisan Taxes /month
- Market: +0.5% Wood Sell Price
- Needs → bonus: 10 Wood → +5% Wine Production, +5% Beer Production, +5% Fish Production, +5% Olive Oil Production, +5% Honey Production, +2% Artisan Taxes

### Harvest Levy (5 levels)

- In: Grain Growing District, Rice Growing District, Millet Growing District
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +55/90/125/160/195 levies; +50/100/150/200/250 Supply Limit
- Needs → bonus: 10 Cereals → +5% Levy Reinforcement Rate, +0.025 Agricultural Taxes /month

### Seasonal Labor Quarters (5 levels)

- In: 16 of 29 resource districts
- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: +10/15/20/25/30% Seasonal Goods Production, -0.01/-0.01/-0.015/-0.02/-0.025 Growth towards Size Baseline /month, +3/6/9/12/15% Agricultural Taxes

### Qanats & Windcatchers (5 levels)

- In: Grain Growing District, Cotton Growing District, Rice Growing District, Millet Growing District, Sugar Growing District, Flax Growing District, Fruit Harvesting District
- Available if: non-tribal holding; culture has Irrigation Experts tradition
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1: innovation Heavy Plow; not terrain Floodplains; not terrain Wetlands; not terrain Taiga; not terrain Forest; not terrain Jungle. L2: district level 2; not terrain Floodplains; not terrain Wetlands; not terrain Taiga; not terrain Forest; not terrain Jungle. L3-4: district level 5; not terrain Floodplains; not terrain Wetlands; not terrain Taiga; not terrain Forest; not terrain Jungle. L5: district level 9; not terrain Floodplains; not terrain Wetlands; not terrain Taiga; not terrain Forest; not terrain Jungle
- Barony/county: +0.02/0.04/0.05/0.06/0.08 Prosperity growth /month, +25/30/40/45/50% Cereals Production, +25/30/40/45/50% Cotton Production, +25/30/40/45/50% Flax Production, +25/30/40/45/50% Sugar Production; [Dryland Dwellers tradition or Irrigation Experts tradition] +2/4/6/8/10% Agricultural Taxes, -0.02 Stationed Light Cavalry Reduced Maintenance, -0.02 Stationed Camel Cavalry Reduced Maintenance; [Waterworks innovation] +1/2/3/4/5% Agricultural Taxes

### Irrigation Network (5 levels)

- In: Grain Growing District, Cotton Growing District, Rice Growing District, Millet Growing District, Sugar Growing District, Flax Growing District, Fruit Harvesting District
- Available if: non-tribal holding; not culture has Irrigation Experts tradition; (terrain Desert OR terrain Drylands OR terrain Desert Mountains)
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1: innovation Heavy Plow. L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +0.01/0.02/0.03/0.04/0.05 Prosperity growth /month, +12.5/15/20/22.5/25% Cereals Production, +12.5/15/20/22.5/25% Cotton Production, +12.5/15/20/22.5/25% Flax Production, +12.5/15/20/22.5/25% Sugar Production; [Dryland Dwellers tradition or Irrigation Experts tradition] +2/4/6/8/10% Agricultural Taxes, -0.02 Stationed Light Cavalry Reduced Maintenance, -0.02 Stationed Camel Cavalry Reduced Maintenance; [Waterworks innovation] +1/2/3/4/5% Agricultural Taxes

### Reservoirs and Cisterns (5 levels)

- In: Grain Growing District, Cotton Growing District, Rice Growing District, Millet Growing District, Sugar Growing District, Flax Growing District, Fruit Harvesting District
- Available if: non-tribal holding; tropical seasons region
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1: innovation Heavy Plow. L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +0.02/0.04/0.05/0.06/0.08 Prosperity growth /month, +25/30/40/45/50% Cereals Production, +25/30/40/45/50% Cotton Production, +25/30/40/45/50% Flax Production, +25/30/40/45/50% Sugar Production; [Hydraulic Builders tradition] +2/4/6/8/10% Agricultural Taxes; [Waterworks innovation] +1/2/3/4/5% Agricultural Taxes

### Minor Forestry (3 levels)

- In: 28 of 29 resource districts
- Available if: has potential for trade good = Wood; not building Forestry or higher
- Cost: 15/25/40 Gold
- Build days: 180/270/365
- Requires: L2: innovation Coppicing. L3: innovation Advanced Mills
- Barony/county: +20/40/60 Wood Production; [not government is tribal] +0.1/0.2/0.3 Hinterland Taxes /month; [government is tribal] +0.05/0.1/0.15 Hinterland Taxes /month

### Paper Workshop (5 levels)

- In: Sheep Rearing District, Cotton Growing District, Silk Growing District, Flax Growing District
- Available if: non-tribal holding; production of trade good type: target = Textiles
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month
- Market: +0.5% Textiles Sell Price
- Needs → bonus: 10 Textiles → +20 Books & Paper Production, +0.025 Artisan Taxes /month

### Dyehouse (5 levels)

- In: Sheep Rearing District, Cotton Growing District, Silk Growing District, Flax Growing District
- Available if: non-tribal holding; production of trade good type: target = Textiles
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.2/0.4/0.6/0.8/1 Artisan Taxes /month; [government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month
- Market: +0.5% Dyes Sell Price, +0.5% Alum Sell Price
- Needs → bonus: 10 Dyes → +8% Textiles Production, +1% Artisan Taxes; 5 Alum → +8% Textiles Production, +1% Artisan Taxes

### Cordwainers (5 levels)

- In: Sheep Rearing District, Cattle Rearing District, Furrier District
- Available if: non-tribal holding; not rite has Nothing of the Slain doctrine; production of trade good type: target = Leather
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: -5/-10/-15/-20/-25% Leather Production, +0.01/0.02/0.03/0.04/0.05 Growth towards Size Baseline /month; [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month

### Saddlers (5 levels)

- In: Sheep Rearing District, Cattle Rearing District, Furrier District
- Available if: non-tribal holding; not rite has Nothing of the Slain doctrine; production of trade good type: target = Leather
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Artisan Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month
- Market: [Flesh Alone doctrine or No Dietary Restrictions doctrine or Temperate Clergy doctrine or Fasting Elect doctrine or 2 others] +0.5% Leather Sell Price
- Needs → bonus: 10 Leather [without Nothing of the Slain doctrine] → +2.5% Stationed Light Cavalry Toughness, +2.5% Stationed Heavy Cavalry Toughness, +2.5% Stationed Archer Cavalry Toughness, +0.02 Artisan Taxes /month

### Quilting Workshop (5 levels)

- In: Sheep Rearing District, Cotton Growing District
- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.05/0.1/0.15/0.2/0.25 Artisan Taxes /month; [government is tribal] +0.025/0.05/0.075/0.1/0.125 Artisan Taxes /month
- Needs → bonus: 10 Fabric → +2.5% Stationed Spearmen Toughness, +2.5% Stationed Skirmishers Toughness

### Tunneler's Guild (5 levels)

- In: Quarry District, Mining District
- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Mining Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Mining Taxes /month
- Needs → bonus: 10 Wood → +5% Stationed Siege Weapon Siege Progress

### Walrus Hunting Camp (5 levels)

- In: Fishing District, Furrier District
- Available if: walrus ivory county
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +20/40/60/80/100 Ivory Production; [Fish potential] +0.1/0.2/0.3/0.4/0.5 Maritime Taxes /month; [Furs potential] +0.1/0.2/0.3/0.4/0.5 Hinterland Taxes /month

### Syrup Boiling Vats (5 levels)

- In: Vineyard District, Fruit Harvesting District
- Available if: non-tribal holding
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L1-4: district level 5. L5: district level 9
- Barony/county: [not government is tribal] +0.1/0.2/0.3/0.4/0.5 Agricultural Taxes /month; [government is tribal] +0.05/0.1/0.15/0.2/0.25 Agricultural Taxes /month
- Needs → bonus: 10 Fruit [Fruit potential] → +0.025 Agricultural Taxes /month; 10 Wine [Wine potential] → +0.025 Agricultural Taxes /month

### Growers' Levy (5 levels)

- In: Olive Growing District, Tea Growing District, Apiary District, Fruit Harvesting District
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +55/90/125/160/195 levies; +50/100/150/200/250 Supply Limit
- Needs → bonus: 10 Comforts → +5% Levy Reinforcement Rate, +0.025 Agricultural Taxes /month

### Plantation Levy (5 levels)

- In: Spice Growing District, Sugar Growing District
- Cost: 15/25/40/60/90 Gold
- Build days: 180/270/365/730/1095
- Requires: L2: district level 2. L3-4: district level 5. L5: district level 9
- Barony/county: +55/90/125/160/195 levies; +50/100/150/200/250 Supply Limit
- Needs → bonus: 10 Luxury Consumables → +5% Levy Reinforcement Rate, +0.025 Agricultural Taxes /month
