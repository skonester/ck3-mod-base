---
title: Trade and economy
category: realm-and-succession
tags: [trade, economy, markets, trade goods, trade routes, distribution, districts, settlement size, prosperity, taxes, needs, monopoly, tolls, roads]
game_version: "1.21.2"
dlc: []
sources:
  - Crusader Kings III 1.21.2 game files and in-game encyclopedia via ck3-mod-base
  - Official 1.20.0 to 1.21.2 patch notes
---

Since 1.21 "Florin" the economy runs on **trade goods**. Districts and buildings produce goods and need goods, a **Market** pools both,
and **Trade Routes** move surpluses between Markets. All of this is in the free patch. Playing a Merchant or a Republic with the new
mechanics requires Silk & Silver.

## The loop in one paragraph

Each county has **potential** goods. A Resource District turns one of them into **Production**, which goes to the local Market. Buildings
in the Market have **Needs**; meeting a Need switches on a bonus. What is left after local Needs is a **Surplus**, which routes can carry
elsewhere. Needs are always optional: an unmet Need costs nothing except the missed bonus. The one exception is **food**, see below.

## County and holding stats

| Stat | What it does | How it moves |
|---|---|---|
| **Prosperity** (0-100, per county; replaces Development) | More taxes (up to +25% at 100), +150 Supply Limit per point, higher Sell Prices, faster innovations | 100 Prosperity Growth = +1. Spreads from the most prosperous neighbor at 0.1 per point of difference. Raised by the Steward task Increase Prosperity in County, which suffers a penalty as Prosperity rises; era innovations push that penalty back |
| **Settlement Size** (level 0-10, per holding) | More standard district slots, levies, urban tax, faster building | Drifts by a base 0.2 a month toward its Baseline. 100 points per level; the unmodified Baseline is 150 |
| **Control** (0-100, per county) | Low Control cuts taxes and levies and invites County Corruption | Drifts by a base 0.1 a month toward its Baseline, which is **35** before modifiers. Control above the Baseline decays |
| **Popular Opinion** (-100 to 100, per county) | Unhappy counties join Peasant or Populist Factions | Drifts by a base 0.5 a month toward its Baseline |

Three of the four are now **baseline** systems. A one-off boost fades; only raising the Baseline lasts. Control Baseline comes from
buildings (above all the Walls District), stationed Men-at-Arms (each regiment type has its own Control value, see
[Men-at-Arms](../11-reference/men-at-arms.md)), laws and perks. The Marshal's task only speeds up the climb *to* the Baseline and clears Corruption.

### Growing or staying small

- **Big settlements**: more district slots and urban, artisan and commerce income. In return they lose Popular Opinion, Control and Plague
  Resistance, and need far more food (1,100 at level 10).
- **Small settlements**: taxed on fields, forests and mines, with none of those penalties. Staying small is a valid end state.
- **Food Supply**: the holding's main building needs food (mainly Cereals and Meats) that grows with Settlement Size. A shortfall lowers the
  Settlement Size Baseline by 1 per missing point and hurts Popular Opinion, so the settlement slowly shrinks until it can feed itself.
- **Housing District** raises the Baseline a lot and unlocks the urban districts (Market, Guild, Port and others). **Villages District**
  unlocks Manor Houses and other rural ones. See [Districts](../11-reference/districts.md).

## Tax categories

Holding income is split into categories, and most bonuses now name one: Agricultural, Mining, Hinterland, Urban, Artisan, Commerce, Maritime,
Civic, Religious and Tribal Taxes. "Holding Taxes" bonuses cover a holding's income as a whole. Stack one or two categories that match the districts you build.

## Markets

- A Market usually covers one duchy. Its **Market Capital** is normally the de jure ducal capital, and whoever holds that county is the **Market Owner**.
- The Market Owner can create Distribution Routes, commission merchants, grant Monopolies, and set the **Market Toll** (0 to 5% in steps of 1%).
  Tolls are charged on every sale. The owner, their direct vassals, tributaries and clients do not pay. High tolls drive merchants elsewhere.
- **Market Priority** decides who gets scarce goods: the Market Capital first, then the rest of its county, then other counties by the Settlement
  Size of their capital. Inside a holding, drag districts and buildings into the order you want them supplied.
- Sell and Buy Prices rise with **Market Prosperity**, the average of its counties.

## Trade routes

| Route | Who | Goods | Pays |
|---|---|---|---|
| **Distribution** | Dukes and above | Basic goods only, up to 2 Markets | No gold; fills your own Needs. 1 / 2 / 3 / 4 routes at duke / king / emperor / hegemon, more from the Bailiwick and Ducal Staple districts |
| **Profit** | Merchants and republican rulers | Any good, up to 6 per route | Gold: buy where there is a Surplus, sell where there is a Need |
| **Commission** | A landed ruler hires a merchant | One chosen good, for a limited time | The ruler pays the merchant up front. One per merchant |

Since 1.21.2 landed rulers can switch on **Automate Routes** to let the game run Distribution Routes. While it is on you cannot edit them by hand.

Profit Routes start at 1 route, length 10 baronies, capacity 35, 3 Markets, 1 good, and Competitiveness 10. Company or Consortery buildings, laws and Trade
Expertise raise each of these. **Market Share** is your Competitiveness divided by everyone's for that good, so an uncontested good gives you 100%.

**Roads** level up the more trade uses them, from tier 0 to 5, and lengthen routes while improving every barony they cross.

## Monopolies

A Monopoly lets only its owner buy and sell a Goods Category in a Market. A *Complete* Monopoly covers every good. An *Exploitative* Monopoly lets the owner buy
Production before local Needs are served. Merchants buy them from the Market Owner with Monopolize Trade. If the owner stops trading the goods for 30 days
the Monopoly goes *Dormant* and is easier to break.

## Advice for landed rulers

**Inferred:** from the rules above, not from community testing.

1. Match the Resource District to what your own buildings need before chasing price. Local supply has no route limits.
2. Try to hold your Market Capital county. It is served first and controls tolls, monopolies and distribution.
3. Raise Control Baseline before growing a city: level 5 alone costs 25 Control and 12 Popular Opinion Baseline.
4. Only one duchy district fits in a duchy, so pick it for the whole duchy's specialty.
5. Do not replace a Resource District casually. The old extraction buildings are lost with no refund.

## Related pages

[Districts](../11-reference/districts.md) · [Trade goods](../11-reference/trade-goods.md) · [Merchant government](government-merchant.md) ·
[Republic government](government-republic.md) · [Economy glossary](../12-game-concepts/concepts-economy.md)

<!-- BEGIN GENERATED economy-tables -->
_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

## Data tables

### Settlement Size levels

| Level | Name | Food need | Extra standard district slots | Other modifiers |
|---|---|---|---|---|
| 0 | Insignificant | 0 | 0 | -20% Artisan Taxes, +100% Construction time, +50% District construction time |
| 1 | Hamlet | 50 | 1 | -5% Growth towards Size Baseline /month, +100% Construction time, +50% District construction time |
| 2 | Village | 100 | 1 | -10% Growth towards Size Baseline /month, +0.1 Urban Taxes /month, +90% Construction time, +45% District construction time, -2 Plague Resistance, -2 Popular Opinion Baseline, -5 Control Baseline |
| 3 | Town | 150 | 2 | -15% Growth towards Size Baseline /month, +0.2 Urban Taxes /month, +80% Construction time, +40% District construction time, -4 Plague Resistance, -6 Popular Opinion Baseline, -15 Control Baseline |
| 4 | Large Town | 250 | 2 | +2% Cereals Sell Price, +2% Meats Sell Price, +2% Comforts Sell Price, +1% Carpentries Sell Price, -20% Growth towards Size Baseline /month, +0.3 Urban Taxes /month, +65% Construction time, +32.5% District construction time, -6 Plague Resistance, -9 Popular Opinion Baseline, -20 Control Baseline |
| 5 | City | 350 | 3 | +4% Cereals Sell Price, +4% Meats Sell Price, +4% Comforts Sell Price, +2% Carpentries Sell Price, -25% Growth towards Size Baseline /month, +0.4 Urban Taxes /month, +50% Construction time, +25% District construction time, -8 Plague Resistance, -12 Popular Opinion Baseline, -25 Control Baseline |
| 6 | Major City | 450 | 3 | +6% Cereals Sell Price, +6% Meats Sell Price, +6% Comforts Sell Price, +3% Carpentries Sell Price, -30% Growth towards Size Baseline /month, +0.5 Urban Taxes /month, +45% Construction time, +22.5% District construction time, -10 Plague Resistance, -15 Popular Opinion Baseline, -35 Control Baseline |
| 7 | Great City | 600 | 4 | +9% Cereals Sell Price, +9% Meats Sell Price, +9% Comforts Sell Price, +4.5% Carpentries Sell Price, -35% Growth towards Size Baseline /month, +0.6 Urban Taxes /month, +35% Construction time, +17.5% District construction time, -12 Plague Resistance, -18 Popular Opinion Baseline, -45 Control Baseline |
| 8 | Metropolis | 750 | 4 | +12% Cereals Sell Price, +12% Meats Sell Price, +12% Comforts Sell Price, +6% Carpentries Sell Price, -40% Growth towards Size Baseline /month, +0.7 Urban Taxes /month, +20% Construction time, +10% District construction time, -14 Plague Resistance, -21 Popular Opinion Baseline, -60 Control Baseline |
| 9 | Grand Metropolis | 900 | 5 | +15% Cereals Sell Price, +15% Meats Sell Price, +15% Comforts Sell Price, +7.5% Carpentries Sell Price, -45% Growth towards Size Baseline /month, +0.8 Urban Taxes /month, +10% Construction time, +5% District construction time, -16 Plague Resistance, -23 Popular Opinion Baseline, -70 Control Baseline |
| 10 | World City | 1100 | 5 | +20% Cereals Sell Price, +20% Meats Sell Price, +20% Comforts Sell Price, +10% Carpentries Sell Price, -50% Growth towards Size Baseline /month, +1 Urban Taxes /month, +10% Urban Taxes, +10% Civic Taxes, +10% Artisan Taxes, -20 Plague Resistance, -25 Popular Opinion Baseline, -85 Control Baseline |

### Road tiers

| Road tier | Baronies it crosses | Trade routes along it | Travelers | Armies / characters |
|---|---|---|---|---|
| 1 | +0.1 Commerce Taxes /month, -2 Travel Danger, +0.02 Prosperity growth /month | +5% Route Length | +5% Travel Speed | +10% Army Movement Speed |
| 2 | +0.2 Commerce Taxes /month, -4 Travel Danger, +0.04 Prosperity growth /month | +10% Route Length | +10% Travel Speed | +10% Army Movement Speed |
| 3 | +0.3 Commerce Taxes /month, -6 Travel Danger, +10 Settlement Size Baseline, +0.06 Prosperity growth /month | +15% Route Length | +15% Travel Speed | +15% Army Movement Speed |
| 4 | +0.4 Commerce Taxes /month, -8 Travel Danger, +15 Settlement Size Baseline, +0.08 Prosperity growth /month | +20% Route Length | +20% Travel Speed | +20% Army Movement Speed |
| 5 | +0.5 Commerce Taxes /month, -10 Travel Danger, +20 Settlement Size Baseline, +0.1 Prosperity growth /month | +25% Route Length | +25% Travel Speed | +25% Army Movement Speed |

### Trade League cohesion

| Cohesion | Leader gets | Members get | Unlocks |
|---|---|---|---|
| 20 | +5 Trade Competitiveness | +2 Trade Competitiveness | Trade league can request monopolies; Trade league can set focused category |
| 45 | +10 Trade Competitiveness, -0.25% Trade Goods Buy Price | +5 Trade Competitiveness | Trade league can request monopolies; Trade league can build arsenals; Trade league can set focused category; Trade league can wage trade wars |
| 70 | +6% Trade Capacity, +15 Trade Competitiveness, -0.5% Trade Goods Buy Price, +1 Trade Routes | +4% Trade Capacity, +8 Trade Competitiveness, -0.2% Trade Goods Buy Price | Trade league can request monopolies; Trade league can build arsenals; Trade league can set focused category; Trade league unlocks casus bellis |
| 95 | +12% Trade Capacity, +20 Trade Competitiveness, -1% Trade Goods Buy Price, +1 Trade Routes | +8% Trade Capacity, +10 Trade Competitiveness, -0.4% Trade Goods Buy Price, +1 Trade Routes | Trade league can request monopolies; Trade league can build arsenals; Trade league can set focused category; Trade league unlocks casus bellis |
<!-- END GENERATED economy-tables -->
