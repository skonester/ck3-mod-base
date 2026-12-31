---
title: Casus Belli
category: warfare
tags: [war, casus belli, claims, conquest, holy war, subjugation]
game_version: "1.21.2"
dlc: []
sources: [1.21.2 game files]
---

<!-- BEGIN GENERATED casus-belli -->
_Generated from the 1.21.2 game files. Numbers are exact; "varies" means the game computes the value at runtime._

## Full casus belli table

### Civil war

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Independence Faction | `independence_faction_war` | attacker: is leading faction type = Independence Faction; gdp merchant may wage independence war; not is landless adventurer government; if is republic government: highest held title tier >= duchy | attacker: liege = the defender |  |  | yes |
| Liberty Faction | `liberty_faction_war` | attacker: is leading faction type = Liberty Faction | attacker: liege = the defender |  |  | yes |
| Rebellion | `populist_war` | attacker: (is leading faction type = Populist Faction OR is leading faction type = Escalated Peasant Faction) |  |  |  | yes |
| Claimant Faction | `claimant_faction_war` | attacker: is leading faction type = Claimant Faction | attacker joined faction: special title holder = the defender |  |  | yes |
| Depose | `depose_war` |  |  |  |  | yes |
| Rebellion | `refused_liege_demand_war` | attacker: is leading faction type = Liberty Faction | attacker: liege = the defender |  |  | yes |
| Dissolution Faction | `nation_fracturing_faction_war` |  | attacker: liege = the defender |  |  | yes |
| Nomadic Uprising | `nomadic_war` | attacker: is leading faction type = Nomadic Faction |  |  |  | yes |
| War for Civic Liberty | `burgher_war` | attacker: is leading faction type = Civic Autonomy Faction | attacker: joined faction: faction leader = the attacker; any faction county member with (target is same character or above = the defender) |  |  | yes |
| Peasant War | `peasant_war` | attacker: is leading faction type = Peasant Faction; not is landless adventurer government | attacker: joined faction: faction leader = the attacker; any faction county member with (is vassal or below of = the defender) |  |  | yes |
| Install Ruling Regent | `replace_ceremonial_regent_faction_war` | attacker: is leading faction type = Install Ruling Regent Faction | attacker liege = the defender |  |  | yes |
| Restore Ceremonial Monarch | `restore_ceremonial_liege_faction_war` | attacker: is leading faction type = Restore Ceremonial Monarch Faction | attacker liege = the defender |  |  | yes |
| Ceremonial Claimant Faction | `ceremonial_claimant_faction_war` | attacker: is leading faction type = Ceremonial Claimant Faction | attacker joined faction: special title holder = the defender |  |  | yes |
| Imperial Policy Faction | `imperial_policy_faction_war` | attacker: is leading faction type = Imperial Policy Faction | attacker: liege = the defender |  |  | yes |
| Japan refused ritsuryo cb | `japan_refused_ritsuryo_cb` | attacker: liege = the defender; not is japan administrative government | attacker: liege = the defender |  |  | yes |

### Independence

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Independence War | `independence_war` | attacker: gdp merchant may wage independence war; not government has mechanic = Administrative; if is republic government: highest held title tier >= duchy | attacker: liege = the defender | Piety: varies, Prestige: varies |  | yes |
| Independence | `tributary_independence_war` | attacker: gdp merchant may wage independence war; not obedience target = Suzerain | attacker: suzerain = the defender | Prestige: varies |  | yes |

### Claim

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Claim | `claim_cb` |  |  | Piety: varies, Prestige: varies |  | yes |
| Unify The House | `fp3_unify_house_cb` | is house head; (uses house unity government OR perk Bound by Blood); is independent ruler; not is landless adventurer government | any vassal or below with (house = the attacker's house; primary title tier >= county) | Prestige: varies |  | yes |
| Ancestral Claim on | `mythical_ancestor_war` | is alive; has variable list = Legendary claims; ce1 heroic track perks >= 2; not is landless adventurer government | attacker top liege != the defender's top liege | Piety: varies, Prestige: varies |  | yes |

### Conquered

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| County Conquest | `county_conquest_cb` | can use conquest cbs; not is landless adventurer government | attacker top liege != the defender's top liege; not all of (attacker: is nomadic government; defender: is nomadic government) | Piety: varies, Prestige: varies |  | yes |
| Duchy Conquest | `duchy_conquest_cb` | can use conquest cbs; not is landless adventurer government | attacker top liege != the defender's top liege; not all of (attacker: is nomadic government; defender: is nomadic government) | Piety: varies, Prestige: varies |  | yes |
| Ducal Conquest | `ducal_conquest_cb` | perk Ducal Conquest; not can use conquest cbs; not is merchant government; not is landless adventurer government; not is nomadic government; not is republic government |  | Piety: varies, Prestige: varies |  | yes |
| Laudabiliter Conquest | `ireland_laudabiliter_conquest_cb` | attacker house: has house modifier = Laudabiliter | attacker top liege != the defender's top liege | Piety: varies, Prestige: varies |  | yes |
| Nomadic County Quarrel | `nomadic_conquest_cb` | is nomadic government; has realm law flag = Access to nomadic county conquest | attacker top liege != the defender's top liege; defender: is nomadic government; has realm law flag = Access to nomadic county conquest | Prestige: varies |  | yes |
| Nomadic Duchy Quarrel | `nomadic_conquest_duchy_cb` | is nomadic government; has realm law flag = Access to nomadic duchy conquest | attacker top liege != the defender's top liege; defender: is nomadic government | Prestige: varies |  | yes |
| Varangian Adventurer | `fp1_varangian_adventurer_conquest` | innovation Varangian Adventurers; not era Early Medieval or later; trait Ambitious and at least 2 of (trait Greedy; trait Brave; trait Arrogant; trait Camp) and = all realm county with (title province: region Northern Europe); not is landless adventurer government | not innovation Varangian Adventurers; >=2 sub realm duchy with (defender: completely controls the player controlled duchy); defender: not character is land realm neighbor = the attacker | Piety: varies, Prestige: varies |  | yes |
| Iberian Reclamation | `fp2_expel_interloper` | any character struggle with (involvement = Involved; is struggle type = Iberian Struggle; has struggle phase parameter = Unlocks iberian reclamation casus belli); not is landless adventurer government | no character struggle with (involvement = Involved; is struggle type = Iberian Struggle); fp2 iberian reclamation involved county | Piety: varies, Prestige: varies |  | yes |
| Mediterranean Conquest | `fp2_mediterranean_conquest_cb` | attacker: is landed; has house modifier = Masters of the Mediterranean; completely controls Mallorca; completely controls Sardinia; completely controls Sicily; not is landless adventurer government | attacker top liege != the defender's top liege | Prestige: varies |  | yes |
| Legendary Adventure | `legendary_adventure` | Unlocked via decision; highest held title tier >= duchy; not is landless adventurer government | >=2 sub realm kingdom with (defender: completely controls the player controlled kingdom); not is liege or above of = the attacker; defender: not character is land realm neighbor = the attacker | Piety: varies, Prestige: varies |  | yes |
| Demand Fealty | `leg_demand_fealty_cb` | attacker: has character modifier = Fealty Demanded; not is landless adventurer government | defender highest held title tier < the attacker's highest held title tier | Piety: varies, Prestige: varies |  | yes |
| County Expansion | `expansion_cb` | (government has mechanic = Administrative OR has house modifier = Rulers of the Black Sea); not is landless adventurer government; not is celestial government | attacker top liege != the defender's top liege | Influence: varies, Prestige: varies |  | yes |
| Duchy Expansion | `duchy_expansion_cb` | government has mechanic = Administrative; vassal contract has flag = Admin duchy expansion unlocked; not is landless adventurer government | attacker top liege != the defender's top liege | Influence: varies, Prestige: varies |  | yes |
| Naval County Expansion | `naval_expansion_cb` | (government has mechanic = Administrative OR has house modifier = Rulers of the Black Sea); any sub realm county with (is coastal county); not is landless adventurer government; not is celestial government | attacker top liege != the defender's top liege | Influence: varies, Prestige: varies |  | yes |
| Naval Duchy Expansion | `naval_duchy_expansion_cb` | government has mechanic = Administrative; any sub realm county with (is coastal county); vassal contract has flag = Admin naval duchy expansion unlocked; not is landless adventurer government; not is celestial government | attacker top liege != the defender's top liege | Influence: varies, Prestige: varies |  | yes |
| Imperial Expedition | `imperial_expedition_cb` | liege: has diarchy active parameter = Diarch can request access to the Imperial Expedition Casus Belli from their Liege, earning lands that they can keep or turn over for large amounts of Influence; is diarch of target = Liege; not is landless adventurer government | attacker top liege != the defender's top liege | Piety: varies, Prestige: varies |  | yes |
| Pillaging Foray | `ep3_pillaging_foray` | not is landless adventurer government | (character is land realm neighbor = the attacker OR character is land realm neighbor = the attacker's liege); (not has truce = the attacker's liege OR not is vassal or below of = the attacker's liege); not is liege or above of = the attacker | Influence: 30 |  | yes |
| Seize Imperial Duchy | `greek_anarchy_cb` | top liege = E byzantium.holder and e latin empire: any in de jure hierarchy with (tier <= kingdom); any held title with (tier <= empire; (empire = Byzantine Empire OR empire = Latin Empire)); e byzantium: any in de jure hierarchy with (tier <= kingdom) | attacker: not top liege = the defender's top liege; not liege = the defender; defender: any realm county with ((empire = Byzantine Empire OR empire = Latin Empire)); if top liege = E byzantium.holder: defender: any realm county with (empire = Latin Empire) | Piety: varies, Prestige: varies |  | yes |
| Seize Peripheral Duchy | `admin_barbarian_conquest_cb` | not is landless adventurer government; is landed | defender: government has mechanic = Administrative; attacker: ALL FALSE: top liege = the defender's top liege; liege = the defender | Piety: varies, Prestige: varies |  | yes |
| Sōryō Conquest | `japan_soryo_conquest_county_landless_cb` | with the All Under Heaven DLC; not is landed; government is japanese; tgp soryo or bushido | is landed; highest held title tier >= county; government is japanese | Prestige: varies |  | yes |
| Sōryō Conquest | `japan_soryo_conquest_county_cb` | with the All Under Heaven DLC; is landed; tgp soryo or bushido |  | Prestige: varies |  | yes |
| Imperial County Pacification | `japan_imperial_expansion_cb` | japan imperial expansion cb allowed for character | japan imperial expansion cb allowed against character | Prestige: varies |  | yes |
| Proclaim a Commune | `trade_league_commune_cb` | gdp is assembly head; gdp is trade league head | attacker: ALL FALSE: top liege = the defender's top liege; liege = the defender; defender: not is republic government; in some cases: not is member of confederation = the attacker's confederation | Prestige: varies |  | yes |
| Enforce a Monopoly | `trade_league_monopoly_cb` | gdp is assembly head; gdp is trade league head; gdp league can enforce monopolies | attacker: ALL FALSE: top liege = the defender's top liege; liege = the defender; defender: in some cases: not is member of confederation = the attacker's confederation; any sub realm county with (gdp league monopoly cb target valid trigger: leader = the attacker) | Prestige: varies |  | yes |
| Trade War | `trade_league_trade_war_cb` | gdp is assembly head; gdp is trade league head | defender: gdp is trade league head; in some cases: not is member of confederation = the attacker's confederation; gdp league trade war target valid trigger: leader = the attacker | Prestige: varies |  | yes |
| Conquer Trade County | `trade_county_conquest_cb` | gdp is assembly head | attacker: liege != the defender; defender: any sub realm county with (county trade post province: in some cases: (trade post owner = the attacker OR trade post owner liege = the attacker)) | Prestige: varies |  | yes |

### De jure

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| De Jure | `de_jure_cb` | attacker: innovation Divine Right; not is landless adventurer government; not is nomadic government | attacker: has de jure claim on = the defender; defender: not target is liege or above = the attacker; attacker: not target is liege or above = the defender | Piety: varies, Prestige: varies |  | yes |
| Individual De Jure County | `individual_county_de_jure_cb` | attacker: innovation Casus Belli; not is nomadic government | attacker: has de jure claim on = the defender; defender: not target is liege or above = the attacker; attacker: not target is liege or above = the defender | Piety: varies, Prestige: varies |  | yes |
| Individual De Jure Duchy | `individual_duchy_de_jure_cb` | attacker: innovation Casus Belli; not is nomadic government | attacker: has de jure claim on = the defender; defender: not target is liege or above = the attacker; attacker: not target is liege or above = the defender | Piety: varies, Prestige: varies |  | yes |
| Imperial Reconquest | `imperial_reconquest_cb` | attacker: is roman emperor excluding byzantium | defender: not target is liege or above = the attacker; attacker: not target is liege or above = the defender |  |  | yes |
| Dismantle Pretender | `dismantle_holy_pretender_cb` |  | defender: not target is liege or above = the attacker; attacker: not target is liege or above = the defender |  |  | no |
| Dismantle Pretender | `dismantle_byz_pretender_cb` |  | defender: not target is liege or above = the attacker; attacker: not target is liege or above = the defender |  |  | no |
| Rescue House Members | `fp3_free_house_member_cb` | is house head; (uses house unity government OR perk Bound by Blood); not is landless adventurer government | any prisoner with (house = the attacker's house) | Prestige: varies |  | yes |
| Expand Dominance | `de_jure_cb_nomadic` | attacker: is nomadic government; highest held title tier >= duchy | defender: not target is liege or above = the attacker; attacker: not target is liege or above = the defender | Prestige: varies |  | yes |
| Imperial Reconquest of Japan (De Jure) | `japan_imperial_reconquest_cb` | japan imperial reconquest cb allowed for character | japan imperial reconquest cb allowed against character | Prestige: varies |  | yes |

### Religious

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Dissolve Empire | `dissolve_empire_war` | rite has Central doctrine; empire faith gate enabled; not trait Excommunicated | defender: trait Excommunicated; highest held title tier = empire; faith = the attacker's faith; rite has Central doctrine; in some cases: efg contested empire grace period elapsed; attacker: not liege = the defender; not trait Excommunicated | Piety: varies |  | yes |
| Minor Holy | `minor_religious_war` | attacker faith: not rite has Unreformed doctrine; not rite has Pacifism tenet or Dharmic Pacifism tenet; not is landless adventurer government; not is nomadic government; not is celestial government | attacker: ALL FALSE: top liege = the defender's top liege; liege = the defender; is valid religious war target trigger: target = the defender | Piety: varies |  | yes |
| Holy | `religious_war` | attacker faith: not rite has Unreformed doctrine; not rite has Pacifism tenet or Dharmic Pacifism tenet; not is nomadic government; not is celestial government | attacker: ALL FALSE: top liege = the defender's top liege; liege = the defender; is valid religious war target trigger: target = the defender | Piety: varies |  | yes |
| Major Holy | `major_religious_war` | attacker faith: not rite has Unreformed doctrine; not is nomadic government; not is celestial government | religious war faith hostility; attacker: ALL FALSE: top liege = the defender's top liege; liege = the defender; is valid religious war target trigger: target = the defender | Piety: varies |  | yes |
| Excommunication | `excommunication_war` |  | defender: trait Excommunicated; faith = the attacker's faith; rite has Central doctrine; attacker: not liege = the defender; not trait Excommunicated |  |  | yes |
| Great Holy War | `directed_great_holy_war` | suitable faith for directed ghw; attacker = This.religious head | attacker rite: is hostile enough for holy war trigger: rite = the defender's rite |  |  | no |
| Humiliation War | `pam_humiliation_cb` | is landed | defender: uses church authority government; faith = the attacker's faith; is landed; (has higher or equal authority trigger: authority = Church; character = the attacker OR piety level < the attacker's piety level); is clerical appointment valid base trigger: candidate = the defender; top liege = the defender's top liege; in some cases: not attacker faith religious head = the defender | Piety: varies |  | yes |
| Challenge Head of Faith | `pam_challenge_hof_cb` | attacker: is landed; pam can use challenge hof cb | defender: is landed; faith = the attacker's faith; attacker: not target is liege or above = the defender | Piety: 250 |  | yes |
| Depose Challenger Head of Faith | `pam_antiking_cb` | is landed; highest held title tier >= kingdom; religion = Christianity; not pam is antipope sponsor | pam can target antiking cb | Piety: 100 |  | yes |
| Investiture Conflict | `pam_investiture_conflict_cb` | attacker: is landed; pam can use investiture conflict cb | defender: is landed; pam valid investiture conflict target | Piety: 100 |  | yes |

### Event

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Invasion | `norman_conquest_cb` |  | faith religion = the attacker's faith religion |  |  | yes |
| Invasion | `norwegian_invasion_cb` |  | faith religion = the attacker's faith religion |  |  | yes |
| Invasion | `sons_of_lothbrok_invasion_cb` |  | attacker top liege != the defender's top liege |  |  | yes |
| Azariqa Rebellion | `azariqa_rebellion_cb` |  |  |  |  | yes |
| Raiktor's Claim | `raiktor_claim_cb` |  |  |  |  | yes |
| Raiktor's "Claim" | `raiktor_conquest_cb` |  |  |  |  | yes |
| Viking Adventurer | `fp1_scandi_adventurer_conquest` |  |  |  |  | yes |
| Diarch Seizure | `diarch_vassalisation_cb` |  |  |  |  | yes |
| Remove Regent | `remove_regent_cb` |  | attacker: any liege or above with (has active diarchy; diarch = the defender; has diarchy active parameter = Power Sharing is a Regency) |  |  | yes |
| Sponsored Conquest | `fp3_turkic_invasion_cb` |  |  |  |  | yes |
| Nomadic Invasion | `fp3_seljuk_invasion_cb` |  | is landed |  | 3650 | yes |
| Zanj Rebellion | `fp3_zanj_rebellion_war` |  |  |  |  | no |
| Sponsored Administrative War | `influence_war_cb` | government has mechanic = Administrative; not is landless adventurer government | attacker top liege != the defender's top liege |  |  | yes |
| Assassin Dissolution | `ep3_hasan_assassin_war` |  |  |  |  | yes |
| Resist Capture | `ep3_laamp_apprehend_adventurer_cb` |  |  |  |  | yes |
| Domination War | `domination_cb` |  |  | Prestige: varies |  | no |
| Great War of Defiance | `mpo_great_war_of_defiance_cb` |  | is landed; any character situation with (any participant group with (participant group type = Nomad rulers capital)); is nomadic government; highest held title tier >= empire |  |  | no |

### Invasion

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Migrate to Pannonia | `hungarian_migration_cb` | culture = Mogyër; rite has Unreformed doctrine | defender: any realm county with (title province: region Hungary) |  |  | yes |
| Invasion | `invasion_war` | (is tribal government OR is nomadic government OR rite has Warmongering tenet or Pursuit of Power tenet OR has mandala invasion cb); not is landless adventurer government | attacker top liege != the defender's top liege | Piety: varies, Prestige: varies |  | yes |
| Clan Invasion | `clan_invasion_war` | uses house unity government; not all of (has house unity parameter = Unity disable invasions) | attacker top liege != the defender's top liege | Piety: varies, Prestige: varies |  | yes |
| Mongol Invasion | `mongol_invasion_war` | prestige level >= 1; without the Khans of the Steppe DLC | attacker top liege != the defender's top liege | Piety: varies, Prestige: varies |  | yes |
| Mongol Realm Invasion | `mongol_realm_invasion_war` | prestige level >= 1 | defender top liege != the attacker; attacker top liege != the defender's top liege | Piety: varies, Prestige: varies |  | yes |
| Pax Romana | `pax_romana_invasion_war` | is roman emperor excluding byzantium; is administrative government; any owned story with (type = Ep3 story cycle restoring rome); prestige level >= 1 | attacker: top liege != the defender's top liege | Piety: varies, Prestige: varies |  | yes |
| Adventurer Invasion | `ep3_laamp_adventurer_county_invasion` | ep3 adventurer invasion allowed for character; defender highest held title tier >= county | ep3 adventurer landless allowed against character | Piety: varies, Prestige: varies |  | yes |
| Adventurer Invasion | `ep3_laamp_adventurer_duchy_invasion` | ep3 adventurer invasion allowed for character; defender highest held title tier >= duchy | ep3 adventurer landless allowed against character | Piety: varies, Prestige: varies |  | yes |
| Adventurer Invasion | `ep3_laamp_adventurer_kingdom_invasion` | ep3 adventurer invasion allowed for character; defender highest held title tier >= kingdom | ep3 adventurer landless allowed against character | Piety: varies, Prestige: varies |  | yes |
| Adventurer Invasion | `ep3_laamp_adventurer_empire_invasion` | ep3 adventurer invasion allowed for character; defender highest held title tier >= empire | ep3 adventurer landless allowed against character | Piety: varies, Prestige: varies |  | yes |
| Raid for Captives Contract | `ep3_laamp_raid_contract_cb` | any character active contract with (task contract type = Laamp raid contract) | attacker: any character active contract with (task contract type = Laamp raid contract; var:task contract target = the defender) |  |  | yes |
| Border Raid against the Roman Empire | `ep3_roman_empire_border_war` | (h roman empire: is title created OR h eastern roman empire: is title created OR any player with (any owned story with (type = Ep3 story cycle restoring rome))); top liege: no owned story with (type = Ep3 story cycle restoring rome); not is roman emperor excluding byzantium | is landed; top liege: (any owned story with (type = Ep3 story cycle restoring rome) OR is roman emperor excluding byzantium) | Prestige: 750 |  | yes |
| Peasant Uprising | `ep3_laamp_peasant_war` | is landless adventurer government; has variable list = War supported counties list | attacker: any in list with (variable = War supported counties list) |  |  | yes |
| Overrun Kingdom | `mpo_nomad_invasion_cb` | is independent ruler; is nomadic government |  | Piety: varies, Prestige: varies |  | yes |
| Overrun Kingdom | `mpo_nomad_duchy_invasion_cb` | is independent ruler; is nomadic government |  | Piety: varies, Prestige: varies |  | yes |
| Greatest of Khans' Onslaught | `mpo_gok_onslaught_cb` | any owned story with ((story type = The Greatest of Khans OR story type = Story mongol invasion)); with the Khans of the Steppe DLC | attacker top liege != the defender's top liege | Piety: varies, Prestige: varies |  | yes |

### Subjugation

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Dissolve the Hanse | `dissolve_the_hanse_cb` | is independent ruler; highest held title tier >= duchy; with the Silk & Silver DLC | confederation: leading title holder = the defender; attacker: not is member of confederation = the defender's confederation | Piety: varies, Prestige: varies |  | yes |
| Subjugation | `tribal_subjugation_cb` | (is tribal government OR pam is antipope and doctrine Temporal OR doctrine Dharmic); not is landless adventurer government; not government has mechanic = Administrative | defender: no held title with (is holy order); attacker: (faith = the defender's faith OR is tribal government and defender: is tribal government OR doctrine Temporal and (faith religious head = the attacker and defender faith religious head = the attacker's faith religious head OR pam is antipope and rite = the defender's rite) OR doctrine Dharmic and defender faith: doctrine Dharmic OR faith religion = Islam and house head = the attacker and defender faith religion = Islam) | Prestige: varies, Piety: varies |  | yes |
| Bring Under Tribute | `make_tributary_cb` | can have tributaries; is landed | defender: is independent ruler; is landed; not cannot be vassal or liege government | Prestige: varies, Piety: varies |  | yes |
| Sovereignty War | `sovereignty_cb` | attacker: is landed; is nomadic government | defender: is landed; is nomadic government; defender: not target is liege or above = the attacker; attacker: not target is liege or above = the defender | Prestige: varies |  | yes |
| Bloc Expansion | `japan_install_bloc_member_cb` | with the All Under Heaven DLC; is landed; highest held title tier >= county; tgp soryo or bushido | is landed; highest held title tier >= county; top liege = the attacker's top liege; government is japanese; in some cases: house house confederation != the attacker's house house confederation | Prestige: varies |  | yes |
| Enforce Administrative Integration | `japan_demand_administrative_cb` | is japan administrative government; top liege: is japan administrative government; not tgp is ceremonial liege | is landed; is japan feudal government; top liege = the attacker's top liege; not is liege or above of = the attacker | Prestige: varies |  | yes |
| Eradicate Rival House | `eradicate_house_cb` | otherwise: any house relation with ((has house relation level = Quarrel OR has house relation level = Rivalry OR has house relation level = Feud)) | is landed; not is vassal or below of = the attacker; not is liege or above of = the attacker | Prestige: varies |  | yes |
| Establish Sōryō Administration | `japan_establish_soryo_administration_cb` | with the All Under Heaven DLC |  |  |  | yes |
| - Bloc Supremacy War | `japan_bloc_war_cb` | with the All Under Heaven DLC; tgp soryo or bushido; is house head; house house confederation leading house = House; any held title with (is noble family title) | tgp soryo or bushido; is house head; house house confederation leading house = House; not house house confederation = the attacker's house house confederation; no character war with (using cb = - Bloc Supremacy War; attacker: is participant in war = the war temp); (+1 more conditions in script) | Prestige: varies |  | yes |

### Guelph ghibelline

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Displace Opposing Ruler | `displace_guelph_ghibelline_ruler_cb` | with the Silk & Silver DLC; (is guelph and in some cases: defender: not var:primary gg displacement title = the courtier check's var:displaced gg primary title OR is ghibelline and in some cases: defender: not var:primary gg displacement title = the courtier check's var:displaced gg primary title) | is landed; not gg phase is pre gg; gg first and second are opposite sides trigger: first = the attacker; second = the defender; defender highest held title tier <= the attacker's highest held title tier | Piety: varies, Prestige: varies |  | yes |
| Reinstate Aligned Ruler | `reinstate_guelph_ghibelline_ruler_cb` | with the Silk & Silver DLC; (is guelph and in some cases: defender: var:primary gg displacement title = the courtier check's var:displaced gg primary title OR is ghibelline and in some cases: defender: var:primary gg displacement title = the courtier check's var:displaced gg primary title) |  | Piety: varies, Prestige: varies |  | yes |
| Dissolve Lombard League | `dissolve_lombard_league_cb` | with the Silk & Silver DLC; is ghibelline leader | is confederation member; confederation confederation type = Lombard League | Piety: varies, Prestige: varies |  | yes |

### Religious disorganised

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Raid for Captives | `flowery_war_cb` | rite has Human Sacrifice tenet; no prisoner with (has character modifier = Designated Human Sacrifice) |  | Piety: varies |  | yes |

### Religious script only

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Great Holy War | `undirected_great_holy_war` |  |  |  |  | no |
| Crusader War for Imperial Claim | `crusading_claim_cb` |  |  |  |  | yes |

### Involvement

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Struggle Clash | `county_struggle_cb` | not is landless adventurer government | (attacker house: (has house modifier = Domination Hostility OR has house modifier = Faith Hostility OR has house modifier = Cultural Hostility) OR attacker: any character struggle with (involvement = Involved; is struggle type = Iberian Struggle; is secondary character involvement either trigger: char = the defender)) | Piety: varies, Prestige: varies |  | yes |
| Border Raid | `fp2_border_raid` | any character struggle with (involvement = Involved; has struggle phase parameter = Unlocks border raid casus belli); not is landless adventurer government | any character struggle with (involvement = Involved; has struggle phase parameter = Unlocks border raid casus belli); (character is land realm neighbor = the attacker OR character is land realm neighbor = the attacker's liege) | Piety: varies, Prestige: varies |  | yes |
| Install Loyalist | `fp3_install_loyalist_cb` | trait Supporter of Caliphal Authority; opinion: target = D sunni.holder; not is landless adventurer government | is landed; not trait Supporter of Caliphal Authority | Piety: varies | 180 | yes |

### Vassalization

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Vassalization | `vassalization_cb` | (is guelph or ghibelline OR perk Forced Vassalage OR any character struggle with (involvement = Involved; has struggle phase parameter = Unlocks forced vassalization casus belli) OR trait Conqueror); not is landless adventurer government; not is merchant government; if is republic government: trait Conqueror | attacker highest held title tier > the defender's highest held title tier; attacker: if is guelph or ghibelline: gg first and second are opposite sides trigger: first = the attacker; second = the defender; defender: if attacker: not perk Forced Vassalage and attacker: not trait Conqueror and not is guelph or ghibelline: any character struggle with (involvement = Involved); no held title with (is holy order) | Piety: varies, Prestige: varies |  | yes |
| - Vassalization War (Dynastic Cycle) | `silk_road_vassalization_cb` | with the All Under Heaven DLC; dynastic cycle: has participant group parameter = Dynastic cycle hegemon unlocks external casus belli | defender: any character situation with (situation type = The Silk Road); not is landless adventurer government; not is herder government | Piety: varies, Prestige: varies |  | yes |

### Artifact

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Artifact | `artifact_war` | has any artifact claim; not is landless adventurer government | attacker: (any personal claimed artifact with (artifact war claimable artifact) OR any house claimed artifact with (artifact war claimable artifact; artifact owner: in some cases: house != the attacker's house)) | Prestige: varies |  | yes |
| Holy Relic Reclamation | `reclaim_relic_artifact_war` | highest held title tier >= duchy; not is landless adventurer government |  | Prestige: varies |  | yes |

### Migration

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Migration War | `migration_cb` | is nomadic government |  |  |  | no |

### Humiliation

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Humiliation War | `humiliation_cb` | is nomadic government; is landed | defender: is nomadic government; is landed; not law Unrestricted Dominance; (attacker: mpo lower nomad authority trigger: character = the defender OR defender: is gurkhan) | Prestige: varies |  | yes |
| Retaliation War | `retaliation_cb` | government allows = Obedience; has variable list = Retaliation cb var list; is landed | defender: is nomadic government | Prestige: varies |  | yes |

### Celestial

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Seize Hegemonic County | `china_seize_county_cb` | not is independent ruler; top liege: holds China; dynastic cycle: (has participant group parameter = Dynastic cycle vassal internal wars allowed and not is celestial government OR has participant group parameter = Dynastic cycle vassal seize cb and (not is celestial government OR vassal contract has flag = Celestial military appointment)) | attacker: if is celestial government: attacker top overlord != the defender's top overlord; otherwise: attacker top overlord = the defender's top overlord | Prestige: varies |  | yes |
|  | `china_hegemon_seize_county_cb` | (holds China OR holds Commission); dynastic cycle: has situation top phase parameter = Dynastic cycle hegemon unlocks external casus belli | defender: not is landless adventurer government; not is herder government | Prestige: varies |  | yes |
| Seize Hegemonic Duchy | `china_seize_duchy_cb` | not is independent ruler; top liege: holds China; dynastic cycle: (has participant group parameter = Dynastic cycle vassal internal wars allowed and not is celestial government OR has participant group parameter = Dynastic cycle vassal seize cb and (not is celestial government OR vassal contract has flag = Celestial military appointment)) | attacker: if is celestial government: attacker top overlord != the defender's top overlord; otherwise: attacker top overlord = the defender's top overlord | Prestige: varies |  | yes |
|  | `china_hegemon_seize_duchy_cb` | (holds China OR holds Commission); dynastic cycle: has situation top phase parameter = Dynastic cycle hegemon unlocks external casus belli | defender: not is landless adventurer government; not is herder government | Prestige: varies |  | yes |
| Seize the Mandate of Heaven | `claim_the_mandate_cb` | is independent ruler; any neighboring top liege realm owner with (holds China); not all of (any owned story with (story type = Story mongol invasion)) | holds China | Piety: varies, Prestige: varies |  | yes |
| Chinese Consolidation War | `chinese_consolidation_cb` | dynastic cycle: situation current phase = Division; not all of (any owned story with (story type = Story mongol invasion)); any character to title neighboring and across water empire with (hegemony = China) |  | Piety: varies, Prestige: varies |  | yes |
| Chinese Consolidation War | `chinese_reunification_cb` | dynastic cycle: not situation current phase = Division; dynastic cycle: participant group type = Hegemon ruler |  | Piety: varies, Prestige: varies |  | yes |
| China Grand Campaign | `grand_campaign_kingdom_invasion_cb` | any great project with (great project type = Grand campaign project; great project owner = own top liege; holds Commission) | any great project with (great project type = Grand campaign project; great project owner = H china.holder; any in list with (variable = Grand campaign titles; top overlord != H china.holder)) | Prestige: varies |  | yes |

### Merchant seize realm

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Seize Realm County | `seize_realm_county_cb` | gdp merchant seize realm allowed for character; defender highest held title tier >= county | gdp merchant allowed against character | Prestige: varies |  | yes |
| Seize Realm Duchy | `seize_realm_duchy_cb` | gdp merchant seize realm allowed for character; defender highest held title tier >= duchy | gdp merchant allowed against character | Prestige: varies |  | yes |
| Seize Realm Kingdom | `seize_realm_kingdom_cb` |  | gdp merchant allowed against character | Prestige: varies |  | yes |

### Mandala

| Casus belli | Key | Attacker must | Target must | Declaration cost | Truce days | White peace |
|---|---|---|---|---|---|---|
| Plunder for Contribution | `mandala_plunder_cb` | with the All Under Heaven DLC; is mandala government; has house head parameter = Can use plunder for contribution cb; is house head | is mandala government | Piety: varies |  | yes |
| Raze Capital Temple Complex | `mandala_raze_capital_structure_cb` | with the All Under Heaven DLC; is mandala government; has mandala capital | is mandala government; is landed; has unruined mandala capital | Piety: varies |  | yes |
<!-- END GENERATED casus-belli -->
