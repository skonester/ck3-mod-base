---
title: Trade goods, categories and expertise
category: reference
tags: [trade, trade goods, prices, expertise, tolls, market]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III game files (common/, localization/) via ck3-mod-base
---

Every trade good with base price and category, the merchant expertise track per category, and trade constants. For how trade works see [Trade and economy](../02-realm-and-succession/trade-and-economy.md).

_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

## Trade goods

| Good | Base price | Basic | Need category | Other categories | Counties with potential |
|---|---|---|---|---|---|
| Grain | 0.04 | yes | Cereals | Basic Food, Crops, Agricultural Goods, Seasonal Goods, Rural Goods, Common Goods, Staple Goods, Farmed Resource Goods | 590 |
| Millet | 0.023 | yes | Cereals | Basic Food, Crops, Agricultural Goods, Seasonal Goods, Rural Goods, Common Goods, Staple Goods, Farmed Resource Goods | 633 |
| Rice | 0.045 | yes | Cereals | Basic Food, Crops, Agricultural Goods, Seasonal Goods, Rural Goods, Common Goods, Staple Goods, Farmed Resource Goods | 319 |
| Cured Meat | 0.06 | yes | Meats | Basic Food, Rural Goods, Guild Goods, Staple Goods | made in buildings only |
| Fish | 0.04 | yes | Meats | Basic Food, Common Goods, Staple Goods | 878 |
| Cheese | 0.048 | no | Comforts | Basic Food, Staple Goods | made in buildings only |
| Fruit | 0.023 | no | Comforts | Basic Food, Agricultural Goods, Seasonal Goods, Common Goods, Staple Goods, Farmed Resource Goods | 579 |
| Olive Oil | 0.035 | no | Comforts | Staple Goods, Farmed Resource Goods | 144 |
| Honey | 0.03 | no | Comforts | Seasonal Goods, Forest Resource Goods, Rural Goods, Staple Goods | 1084 |
| Tea | 0.04 | no | Comforts | Luxury, Agricultural Goods, Seasonal Goods, Staple Goods, Exotic Resource Goods | 123 |
| Horses | 0.048 | yes | Beasts of Burden | Agricultural Goods, Rural Goods, Staple Goods, Farmed Resource Goods | 682 |
| Cattle | 0.04 | yes | Beasts of Burden | Agricultural Goods, Seasonal Goods, Rural Goods, Common Goods, Staple Goods, Farmed Resource Goods | 1181 |
| Silver | 0.105 | yes | Precious Metals | Minerals, Rural Goods, Fine Goods | 46 |
| Gold | 0.118 | yes | Precious Metals | Minerals, Rural Goods, Fine Goods | 41 |
| Iron | 0.075 | yes | Base Metals | Minerals, Rural Goods, Fine Goods | 126 |
| Copper | 0.06 | yes | Base Metals | Rudimentary Weapons, Minerals, Rural Goods, Fine Goods | 68 |
| Beer | 0.068 | yes | Alcohol | Guild Goods, Staple Goods | made in buildings only |
| Wine | 0.068 | yes | Alcohol | Agricultural Goods, Seasonal Goods, Staple Goods, Farmed Resource Goods | 224 |
| Gems | 0.1 | no | Precious Stones | Minerals, Rural Goods, Fine Goods | 29 |
| Amber | 0.075 | no | Precious Stones | Minerals, Fine Goods | 36 |
| Ivory | 0.07 | no | Precious Stones | Luxury, Forest Resource Goods, Fine Goods | 74 |
| Jade | 0.11 | no | Precious Stones | Minerals, Rural Goods, Fine Goods | 9 |
| Wood | 0.03 | yes | Carpentries | Rudimentary Weapons, Forest Resource Goods, Rural Goods, Common Goods, Staple Goods | 2275 |
| Hemp | 0.03 | yes | Carpentries | Agricultural Goods, Seasonal Goods, Rural Goods, Common Goods, Staple Goods, Farmed Resource Goods | 396 |
| Wool | 0.028 | no | Fabric | Agricultural Goods, Seasonal Goods, Rural Goods, Common Goods, Staple Goods, Farmed Resource Goods | 1575 |
| Cotton | 0.04 | no | Fabric | Crops, Agricultural Goods, Seasonal Goods, Rural Goods, Staple Goods, Farmed Resource Goods | 228 |
| Flax | 0.023 | no | Fabric | Crops, Agricultural Goods, Seasonal Goods, Rural Goods, Common Goods, Staple Goods, Farmed Resource Goods | 370 |
| Textiles | 0.1 | no | Clothes | Guild Goods, Fine Goods | made in buildings only |
| Furs | 0.054 | no | Clothes | Forest Resource Goods, Common Goods, Fine Goods | 392 |
| Leather | 0.068 | no | Clothes | Fine Goods | made in buildings only |
| Sugar | 0.09 | no | Luxury Consumables | Crops, Luxury, Agricultural Goods, Seasonal Goods, Fine Goods, Farmed Resource Goods | 126 |
| Spices | 0.095 | no | Luxury Consumables | Luxury, Agricultural Goods, Seasonal Goods, Fine Goods, Exotic Resource Goods | 132 |
| Ceramics | 0.068 | no | Luxury Items | Luxury, Guild Goods, Fine Goods, Crafted Resource Goods | 106 |
| Glass | 0.11 | no | Luxury Items | Guild Goods, Fine Goods | made in buildings only |
| Jewelry | 0.16 | no | Luxury Items | Luxury, Guild Goods, Fine Goods | made in buildings only |
| Lacquerware | 0.068 | no | Luxury Items | Luxury, Guild Goods, Fine Goods | made in buildings only |
| Silk | 0.11 | no | Luxury Items | Luxury, Agricultural Goods, Fine Goods, Exotic Resource Goods | 69 |
| Incense | 0.093 | no | Incense | Luxury, Agricultural Goods, Seasonal Goods, Guild Goods, Fine Goods, Exotic Resource Goods | 181 |
| Medicaments | 0.08 | no | Medicaments | Luxury, Agricultural Goods, Seasonal Goods, Guild Goods, Fine Goods, Exotic Resource Goods | 205 |
| Stone | 0.023 | yes | Stone | Minerals, Common Goods, Staple Goods | 853 |
| Salt | 0.08 | no | Salt | Minerals, Rural Goods, Fine Goods | 238 |
| Alum | 0.11 | no | Alum | Minerals, Rural Goods, Fine Goods | 19 |
| Dyes | 0.08 | no | Dyes | Fine Goods, Crafted Resource Goods | 200 |
| Books & Paper | 0.055 | no | Books | Luxury, Fine Goods | made in buildings only |

## Categories and Trade Expertise bonuses

Merchants gain expertise (levels 1-100) per category.

| Category | Can be a need | Goods | Expertise bonuses |
|---|---|---|---|
| Rudimentary Weapons |  | Copper, Wood |  |
| Basic Food |  | Grain, Millet, Fruit, Cured Meat, Fish, Cheese, Rice |  |
| Minerals |  | Iron, Copper, Alum, Amber, Silver, Jade, Gold, Gems, Salt, Stone |  |
| Crops |  | Rice, Grain, Millet, Sugar, Cotton, Flax |  |
| Luxury |  | Silk, Books & Paper, Sugar, Incense, Medicaments, Ceramics, Lacquerware, Ivory, Spices, Tea, Jewelry |  |
| Agricultural Goods |  | Rice, Grain, Millet, Hemp, Sugar, Cotton, Flax, Fruit, Wool, Cattle, Horses, Spices, Wine, Tea, Silk, Medicaments, Incense |  |
| Seasonal Goods |  | Grain, Millet, Rice, Wool, Cotton, Flax, Sugar, Spices, Hemp, Fruit, Cattle, Honey, Wine, Tea, Medicaments, Incense |  |
| Forest Resource Goods |  | Honey, Wood, Furs, Ivory |  |
| Rural Goods |  | Wood, Wool, Cotton, Flax, Hemp, Cured Meat, Salt, Cattle, Honey, Rice, Horses, Grain, Millet, Iron, Alum, Jade, Gold, Silver, Copper, Gems |  |
| trade_category_fruit_hemp |  | Fruit, Hemp |  |
| Guild Goods |  | Beer, Cured Meat, Textiles, Jewelry, Glass, Lacquerware, Ceramics, Medicaments, Incense |  |
| Common Goods |  | Fruit, Rice, Grain, Millet, Flax, Fish, Wool, Wood, Furs, Hemp, Cattle, Stone |  |
| Fine Goods |  | Silver, Gold, Iron, Copper, Gems, Amber, Ivory, Jade, Salt, Textiles, Furs, Leather, Alum, Dyes, Ceramics, Glass, Jewelry, Lacquerware, Silk, Sugar, Spices, Incense, Books & Paper, Medicaments |  |
| Staple Goods |  | Grain, Millet, Rice, Cured Meat, Fish, Cheese, Fruit, Olive Oil, Honey, Tea, Beer, Wine, Stone, Wool, Cotton, Flax, Horses, Cattle, Wood, Hemp |  |
| Farmed Resource Goods |  | Grain, Millet, Rice, Cattle, Horses, Wool, Cotton, Flax, Hemp, Fruit, Sugar, Wine, Olive Oil |  |
| Exotic Resource Goods |  | Silk, Spices, Tea, Incense, Medicaments |  |
| Crafted Resource Goods |  | Dyes, Ceramics |  |
| Alcohol | yes | Beer, Wine | per level: +0.1% Alcohol Sell Price; every 5 levels: -0.25% Trade Goods Buy Price, -15% Alcohol Trade Expertise Gain; every 10 levels: +1% Owned personal scheme success chance add; every 25 levels: +5% Monthly Focused Intrigue Lifestyle Experience |
| Comforts | yes | Cheese, Fruit, Olive Oil, Honey, Tea | per level: +0.1% Comforts Sell Price; every 5 levels: -0.25% Trade Goods Buy Price, -15% Comforts Trade Expertise Gain; every 10 levels: -10 Personal Scheme Phase Length days faster per Scheme Phase; every 50 levels: +1 Max Personal Schemes |
| Cereals | yes | Grain, Millet, Rice | per level: +0.1% Cereals Sell Price; every 5 levels: -0.375% Alcohol Buy Price, -15% Cereals Trade Expertise Gain; every 10 levels: +2 Trade Capacity; every 25 levels: +3% Trade Capacity |
| Meats | yes | Cured Meat, Fish | per level: +0.1% Meats Sell Price; every 5 levels: -0.375% Comforts Buy Price, -15% Meats Trade Expertise Gain; every 10 levels: +2 Trade Capacity, +1% Monthly Income from Trade; every 25 levels: +5% Monthly Focused Stewardship Lifestyle Experience |
| Beasts of Burden | yes | Horses, Cattle | per level: +0.1% Beasts of Burden Sell Price; every 5 levels: -0.375% Cereals Buy Price, -0.375% Meats Buy Price, -15% Beasts of Burden Trade Expertise Gain; every 10 levels: +2% Travel Speed, +1 Route Length; every 25 levels: +5% Route Length, +5% Monthly Focused Wandering Lifestyle Experience |
| Salt | yes | Salt | per level: +0.1% Salt Sell Price; every 5 levels: -0.375% Meats Buy Price, -15% Salt Trade Expertise Gain; every 10 levels: +2 Trade Competitiveness; every 25 levels: +3% Monthly Income from Trade |
| Clothes | yes | Textiles, Furs, Leather | per level: +0.1% Clothes Sell Price; every 5 levels: +0.05 Domicile Income /month, -15% Clothes Trade Expertise Gain; every 10 levels: +1% Monthly Income from Trade; every 25 levels: +5% Monthly Focused Diplomacy Lifestyle Experience |
| Fabric | yes | Wool, Cotton, Flax | per level: +0.1% Fabric Sell Price; every 5 levels: -0.375% Clothes Buy Price, -15% Fabric Trade Expertise Gain; every 10 levels: +2 Trade Capacity; every 25 levels: +0.25 Domicile Income /month |
| Dyes | yes | Dyes | per level: +0.1% Dyes Sell Price; every 5 levels: -0.375% Clothes Buy Price, -15% Dyes Trade Expertise Gain; every 10 levels: +4 Trade Competitiveness; every 25 levels: +3% Trade Competitiveness |
| Alum | yes | Alum | per level: +0.1% Alum Sell Price; every 5 levels: -0.375% Dyes Buy Price, -15% Alum Trade Expertise Gain; every 10 levels: +2% Trade Competitiveness; every 25 levels: +5% Domicile Income |
| Stone | yes | Stone | per level: +0.1% Stone Sell Price; every 5 levels: -0.375% Beasts of Burden Buy Price, -15% Stone Trade Expertise Gain; every 10 levels: -2% Domicile Building Construction Cost, -2% Construction gold cost, +1 Trade Capacity; every 25 levels: +2% Trade Capacity |
| Carpentries | yes | Wood, Hemp | per level: +0.1% Carpentries Sell Price; every 5 levels: -0.375% Stone Buy Price, -15% Carpentries Trade Expertise Gain; every 10 levels: -2% Domicile Building Construction Cost, -2% Construction gold cost, +1 Trade Capacity; every 25 levels: +2 Route Length |
| Base Metals | yes | Iron, Copper | per level: +0.1% Base Metals Sell Price; every 5 levels: -0.375% Carpentries Buy Price, -15% Base Metals Trade Expertise Gain; every 10 levels: +0.25% Trade Competitiveness per Knight, -2% Domicile Building Construction Cost; every 25 levels: +5% Monthly Focused Martial Lifestyle Experience; every 50 levels: +1 Size of Men-at-Arms Regiments |
| Luxury Items | yes | Ceramics, Glass, Jewelry, Lacquerware, Silk | per level: +0.1% Luxury Items Sell Price; every 5 levels: -0.375% Dyes Buy Price, -15% Luxury Items Trade Expertise Gain; every 10 levels: +0.06 Domicile Prestige /month; every 25 levels: +0.1 Renown /month |
| Precious Stones | yes | Gems, Amber, Ivory, Jade | per level: +0.1% Precious Stones Sell Price; every 5 levels: -0.375% Luxury Items Buy Price, -15% Precious Stones Trade Expertise Gain; every 10 levels: +0.04 Renown /month; every 25 levels: +5% Monthly Renown |
| Precious Metals | yes | Silver, Gold | per level: +0.1% Precious Metals Sell Price; every 5 levels: -0.375% Precious Stones Buy Price, -15% Precious Metals Trade Expertise Gain; every 10 levels: +2% Domicile Income; every 25 levels: +1% Monthly Income from Trade |
| Medicaments | yes | Medicaments | per level: +0.1% Medicaments Sell Price; every 5 levels: -0.375% Comforts Buy Price, -15% Medicaments Trade Expertise Gain; every 10 levels: +1% Owned hostile scheme success chance add, +2 Trade Competitiveness; every 25 levels: +0.05 Health |
| Incense | yes | Incense | per level: +0.1% Incense Sell Price; every 5 levels: -0.375% Medicaments Buy Price, -15% Incense Trade Expertise Gain; every 10 levels: +0.06 Domicile Piety /month; every 25 levels: +5% Monthly Focused Learning Lifestyle Experience |
| Luxury Consumables | yes | Sugar, Spices | per level: +0.1% Luxury Consumables Sell Price; every 5 levels: -0.375% Alcohol Buy Price, -15% Luxury Consumables Trade Expertise Gain; every 10 levels: +0.06 Domicile Prestige /month; every 25 levels: +0.1 Renown /month |
| Books | yes | Books & Paper | per level: +0.1% Books Sell Price; every 5 levels: -0.375% Dyes Buy Price, -15% Books Trade Expertise Gain; every 10 levels: +1% Monthly Income from Trade; every 25 levels: +3% Monthly Lifestyle Experience |

## Market toll levels

| Toll level | Fields |
|---|---|
| None | Route owner toll rate: 0, Market owner toll rate: 0 |
| Minimal | Route owner toll rate: 0.01, Market owner toll rate: 0.01 |
| Low | Route owner toll rate: 0.02, Market owner toll rate: 0.02 |
| Medium | Route owner toll rate: 0.03, Market owner toll rate: 0.03 |
| High | Route owner toll rate: 0.04, Market owner toll rate: 0.04 |
| Very High | Route owner toll rate: 0.05, Market owner toll rate: 0.05 |

## Trade settings (defines)

| Setting | Value |
|---|---|
| Base competitiveness | 10.0 |
| Base max trade route length | 10 |
| Base max trade routes | 1 |
| Base max commission routes | 1 |
| Max distribution routes per tier | 0 0 0 1 2 3 4 |
| Base max trade markets on route | 3 |
| Max trade markets on distribution route | 2 |
| Base max trade goods on route | 1 |
| Max trade goods on route cap | 6 |
| Base trade capacity | 35 |
| Trade route stop side switch margin | 0.2 |
| Trader aptitude level breakpoints | 5 8 13 21 |
| Buy price scalar | 0.95 |
| Sell price scalar | 1.0 |
| Buy price prosperity baseline | 50.0 |
| Buy price prosperity above baseline mult | 0.0 |
| Buy price prosperity below baseline mult | 0.003 |
| Sell price prosperity baseline | 0.0 |
| Sell price prosperity above baseline mult | 0.005 |
| Sell price prosperity below baseline mult | 0.0 |
| Max recommended goods | 5 |
| Recommended goods to show on map | 2 |
| Top goods by surplus count | 3 |
| Needs to show in holding tooltip | 8 |
| Base trade post limit | 2 |
| Trade category base monthly xp gain | 15 |
| Trade category base monthly xp decline | 15 |
| Trade category xp level threshold | 150 |
| Trade route value change notification threshold | 0.05 |
| Trade route profit history months | 36 |
| Trade route income cause min share of change | 0.01 |
| Change toll level cooldown | 36 |
| Default toll exception duration | 10 |
| Default toll level | 3 |
| Min distribution route tier | duchy |
| Max commission idle time | 3 |
| Commission route refresh interval | 5 |
| Min merchant marriage candidates | 3 |
| Monopoly grace period days | 30 |
| Monopoly dormancy delay days | 30 |
