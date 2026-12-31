---
name: ck3-companion
description: 'Crusader Kings III (CK3) reference and modding help grounded in the actual 1.21.2 game files, not general knowledge. Use for ANY CK3 modding task (writing, fixing, porting or balancing traits, events, decisions, interactions, buildings, laws, governments, casus belli, men-at-arms, religions, cultures, titles, history, GUI, localization) and any gameplay question, even when the user doesn''t say "CK3": crown authority, vassals, factions, succession, governments, schemes, council, faiths, rites, tenets, trade goods, districts, prosperity, traditions, warfare, decisions, artifacts, dynasties, DLC content and achievements. Look numbers, script keys and requirements up in the game files instead of guessing. Skip: Steam pricing, other Paradox games (EU4, HOI4, Stellaris), real history, PC troubleshooting.'
---

# CK3 1.21.2

**The game files are the source of truth.** Look the answer up in them. Don't answer from memory: religion (1.20) and the economy (1.21) were rebuilt, so what you remember is probably out of date.

## 1. The game files

This skill lives in the `ck3-mod-base` repo and uses its files. `REPO` is the repo root, three folders above this skill's folder. `GAME` is `REPO/base/game`.

- **Version:** check `REPO/base/.ck3-version.json`. If it is newer than 1.21.2, the tables in `references/` are out of date: use `GAME` only.
- **Read only:** never edit anything under `REPO/base`. Mod changes go in the user's mod folder, normally `Documents/Paradox Interactive/Crusader Kings III/mod/<mod>/`, in the path they give you.
- Images, sounds and other binary files in `GAME` are placeholders. For the real ones, use the installed game.

## 2. Look it up

1. Pick the folder from the map below.
2. Find the script key. If you only have the in-game name, search `GAME/localization/english/` for the text; the key is on the left of the colon.
3. Read that key's block. Follow named numbers into `common/script_values/` and capitalised constants into `common/defines/`.
4. For how a file type works, read the `_*.info` file in its folder. It lists every field the game accepts.
5. Search the whole of `GAME` for the key to see what else uses it.

Answer with the real value and the file it came from.

## 3. When modding

- Copy a working 1.21.2 vanilla entry of the same kind and change it. Don't write syntax from memory.
- Before using an effect, trigger, modifier or scope, search `GAME` for a real use of it. If vanilla never uses it and no `.info` file lists it, tell the user you couldn't confirm it.
- To port an old mod, compare each overridden file with the 1.21.2 vanilla file. Keep the mod's intended change and take everything else from vanilla.
- Do what was asked, in the files named. No extra features.
- To update a mod from an older version, read the change reports first. They list removed and renamed keys, changed script and a migration checklist:
  - `REPO/README.md`: 1.19.0.6 → 1.20.0.2 and 1.20.0.2 → 1.20.1.1
  - `REPO/1.21.md`: 1.20.0.2 → 1.21.0
  - `REPO/1.21.1.1.md`: 1.21.0 → 1.21.1.1
  - `REPO/1.21.2.md`: 1.21.1.1 → 1.21.2
- Official patch notes: `REPO/base/release-notes/`.

## 4. Map of the game files

Paths are inside `GAME`.

### Characters

| Topic | Folder |
|---|---|
| Traits | `common/traits/` |
| Lifestyles, focuses, perks | `common/lifestyles/`, `common/focuses/`, `common/lifestyle_perks/` |
| Marriage, education, adoption, all right-click interactions | `common/character_interactions/` |
| Schemes | `common/schemes/` |
| Hooks, secrets, relations | `common/hook_types/`, `common/secret_types/`, `common/scripted_relations/` |
| Opinion modifiers | `common/opinion_modifiers/` |
| Artifacts | `common/artifacts/`, `common/inspirations/` |
| Activities | `common/activities/` |
| Travel | `common/travel/` |
| Dynasty, house, legacies | `common/dynasties/`, `common/dynasty_houses/`, `common/dynasty_legacies/`, `common/dynasty_perks/`, `common/house_unities/`, `common/house_relation_types/`, `common/house_aspirations/` |
| Historical characters | `history/characters/` |
| Names and titles of address, nicknames | `common/flavorization/`, `common/nicknames/` |

### Realm

| Topic | Folder |
|---|---|
| Governments | `common/governments/` |
| Laws, succession | `common/laws/`, `common/law_groups/`, `common/succession_election/`, `common/succession_appointment/` |
| Vassal contracts, stances, tax slots | `common/subject_contracts/`, `common/vassal_stances/`, `common/tax_slots/` |
| Factions | `common/factions/` |
| Titles, de jure, who holds what | `common/landed_titles/`, `history/titles/` |
| Council | `common/council_positions/`, `common/council_tasks/` |
| Court positions, royal court | `common/court_positions/`, `common/court_types/`, `common/court_amenities/` |
| Regency, co-rulers | `common/diarchies/` |
| Legitimacy, legends, epidemics | `common/legitimacy/`, `common/legends/`, `common/epidemics/` |
| Domiciles, camps, contracts | `common/domiciles/`, `common/task_contracts/` |
| Struggles, situations, story cycles | `common/struggle/`, `common/situation/`, `common/story_cycles/` |
| Alliances, blocs, leagues | `common/confederation_types/` |

### Economy and map

| Topic | Folder |
|---|---|
| Buildings, districts, holdings | `common/buildings/`, `common/districts/`, `common/holdings/` |
| Trade, goods, roads | `common/trade/`, `common/trade_tasks/`, `common/roads/` |
| Terrain, province setup | `common/terrain_types/`, `common/province_terrain/`, `history/provinces/`, `map_data/` |
| Great projects | `common/great_projects/` |

### Religion and culture

| Topic | Folder |
|---|---|
| Religions, faiths, rites, doctrines, tenets | `common/religion/`, `common/spiritual_fulfillment/` |
| Holy orders | `common/holy_orders/` |
| Puppets | `common/puppets/` |
| Cultures, traditions, innovations | `common/culture/`, `history/cultures/` |

### War

| Topic | Folder |
|---|---|
| Casus belli | `common/casus_belli_types/`, `common/casus_belli_groups/` |
| Men-at-Arms | `common/men_at_arms_types/` |
| Combat effects, knight and commander events | `common/combat_effects/`, `common/combat_phase_events/` |
| Raids | `common/raids/` |
| Accolades | `common/accolade_types/` |
| Wars at game start | `history/wars/` |

### Rules and scripting

| Topic | Folder |
|---|---|
| Global constants (combat, fertility, opinion, AI, limits) | `common/defines/` |
| Named numbers used by other scripts | `common/script_values/` |
| Static modifiers | `common/modifiers/` |
| Valid modifier keys and their format | `common/modifier_definition_formats/` |
| Reusable effects, triggers, modifiers | `common/scripted_effects/`, `common/scripted_triggers/`, `common/scripted_modifiers/`, `common/scripted_lists/` |
| When things fire | `common/on_action/` |
| Decisions | `common/decisions/` |
| Events | `events/` |
| Achievements | `common/achievements/` |
| Game rules | `common/game_rules/` |
| Bookmarks | `common/bookmarks/` |
| Interface | `gui/`, `common/scripted_guis/` |
| Text and tooltips | `localization/english/`, `common/customizable_localization/` |

## 5. Quick tables

`references/` has tables already built from the 1.21.2 files (traits, buildings, laws, casus belli, tenets, cultures, Men-at-Arms and more). They're faster for "what does X do" and "list all X". See `references/INDEX.md`. For script keys and code, always use the game files.
