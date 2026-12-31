---
title: Family, Marriage and Guardianship
category: character-mechanics
tags: [marriage, betrothal, divorce, concubines, fertility, children, inheritance, inbreeding, bastards, education, guardians, wards, adoption]
game_version: "1.21.2"
dlc: [Tours & Tournaments]
sources: [1.21.2 game files]
---

Marriage, children, education, guardians and adoption. Numbers come from the 1.21.2 game files. Related pages: Alliance, [marriage doctrines](../03-religion-and-culture/doctrines.md#marriage-doctrines), [traits list](traits-list.md), [dynasty](dynasty.md), [game rules](../00-meta/game-rules.md).

## Quick answers

| Question | Answer |
|---|---|
| Marriage age | 16 for everyone; younger characters can only be betrothed |
| Does a marriage give an alliance? | Yes, if the couple are close enough kin to the two rulers. Concubinage never does |
| Whose house do children join? | The father's; the mother's in a matrilineal marriage |
| When can women have children? | Ages 16 to 45 |
| When to pick an education focus | Age 6 |
| When are personality traits gained? | Ages 9, 11 and 13 |
| Wards per guardian | 2 |
| When does education finish? | Age 16 |

## Family terms

- **Close family:** parents, grandparents, children, grandchildren, siblings.
- **Extended family:** cousins, uncles, aunts, nephews, nieces.

Base opinion between relatives: parents and children +50, spouses +25, siblings +25. Concubines get no bonus.

## Marriage

### Betrothal

A betrothal is used when either person is under 16. With Tours & Tournaments, adults can also be betrothed while a promised Grand Wedding is pending. It can create the same alliance as a marriage. A betrothal times out at age 17.

Breaking one without a proper reason costs Prestige, set by the highest title of the rejected person or of the relative arranging their marriage:

| Baron | Count | Duke | King | Emperor | Hegemon |
|---|---|---|---|---|---|
| 35 | 75 | 150 | 350 | 750 | 1,500 |

The Prestige loss applies when the match involved your close family or dynasty, or carried an alliance. The rejected side also gets a -30 opinion of you that decays over 10 years. Breaking a promised Grand Wedding has its own, harsher penalties.

### Lineality

In a normal (patrilineal) marriage children join the father's house. In a matrilineal marriage they join the mother's. If you play a woman, or are marrying off a daughter whose children must stay in your dynasty, choose matrilineal. See [who the AI accepts](#why-the-ai-says-no-or-yes) for how much it dislikes the wrong lineality.

### Prestige and Renown from marriage

- One-time Prestige depends on the spouse's dynasty Level of Splendor: -100 at the lowest level, 0 at the next, then +100 more for each level. Merchants use a better scale that starts at +100.
- Marrying above your rank adds 100 per title tier of difference (50 for merchants).
- A dynasty member married to a ruler also earns your **dynasty** monthly Renown by that ruler's tier: baron 0.1, count 0.2, duke 0.4, king 0.8, emperor 1.6, hegemon 3.2. It gives nothing if that ruler is a vassal under someone of your own dynasty.

### Several spouses and concubines

The faith's Marriage Type doctrine decides this: Monogamous, Polygamous, or Concubines (up to 3). Rulers of the last two are expected to keep a minimum number:

| | Unlanded | Baron | Count | Duke | King | Emperor | Hegemon | Penalty for each one missing |
|---|---|---|---|---|---|---|---|---|
| Spouses (Polygamous) | 0 | 1 | 1 | 2 | 3 | 4 | 4 | -0.5 Piety a month |
| Concubines | 0 | 0 | 0 | 1 | 2 | 3 | 3 | -0.1 Prestige a month |

Concubines can be set aside at will and bring no alliance. Secondary spouses and concubines have half fertility.

### Divorce

Marriage ends by death or divorce. The Divorce doctrine sets the rule:

- **Disallowed:** never.
- **Must be Approved:** needs the spiritual Head of Faith, or your House Head if there is none.
- **Always Allowed:** costs Piety (base 100).

### Who can marry whom

The Consanguinity doctrine decides which relatives may marry, from Lineal Prohibition (nobody of the same dynasty) to Unrestricted. The full list is in [doctrines](../03-religion-and-culture/doctrines.md#marriage-doctrines). Same-sex marriage is off by default and needs a [game rule](../00-meta/game-rules.md).

## Why the AI says no (or yes)

Hover over the acceptance value in game for the live breakdown. The main factors:

### Raises acceptance

| Factor | Effect |
|---|---|
| Strong hook / weak hook | +200 / +100 |
| Soulmates / lovers | +100 / +25 or more |
| Clan contract Marriage Favor | +100 |
| Intimidated by you / cowed by you (when they are not the one marrying you) | +75 / +150 |
| Promising Prospects perk | +50 for yourself, +25 for others |
| Surveyor perk, target in the same realm | +50 for yourself, +25 for others |
| You are their liege | +40 to +60 |
| AI wants the alliance | Base +40, less if you rank below them |
| Promising a Grand Wedding (Tours & Tournaments) | +40, +25 more if you have hosted a magnificent one |
| Glory dynasty legacy | +30 |
| Spending Influence | +25 |
| Higher title tier in the closest family | 5 per tier of difference |
| Dynasty Level of Splendor | 5 per level |
| Same language | +5 |

### Lowers acceptance

| Factor | Effect |
|---|---|
| Forbidden by consanguinity, or same-sex where unsupported | -1000 |
| Wrong lineality for a ruler or first heir | -100, or -1000 if they are of the faith's dominant gender |
| Wrong lineality for second heir / third heir / other dynasty member | -60 / -30 / -20 (-10 for others under equal gender law) |
| Has abandoned a spouse | -150 |
| Isolationist tradition | -100 |
| Afraid to marry you personally because of dread | -50 to -150 |
| Just widowed / claimant / at war | -50 each |
| House feud | -25 |
| Lowborn | -20 |
| Asking for their own hand | -15 |
| Different faith | -10, worse with hostility; Evil faiths are effectively blocked |
| Rite divergence at 15 / 30 / 45 / 50 / 75 | -5 / -10 / -20 / -30 / -50 |
| Difficulty Hard / Very Hard (alliance matches) | -20 / -35 |

**Inferred:** when a match is refused, first try the other lineality, then a different child (third or later heirs are much easier than first heirs), then a hook.

## Having children

### Chance of pregnancy

Average the two parents' fertility and multiply by 4.75 to get the percentage chance on each check. It is never below 1% or above 25%. Base fertility is 50%, before traits and other modifiers.

| Age | up to 25 | 26–30 | 31–35 | 36–40 | 41–45 | 46–50 | 51–60 | 61–70 | 71+ |
|---|---|---|---|---|---|---|---|---|---|
| Women | ×1.0 | ×0.9 | ×0.7 | ×0.5 | ×0.33 | none | none | none | none |
| Men | ×1.0 | ×1.0 | ×1.0 | ×0.9 | ×0.8 | ×0.8 | ×0.7 | ×0.6 | ×0.5 |

Other changes:

- Mother: -5 percentage points for every earlier child.
- Secondary spouse or concubine: ×0.5.
- Neither parent is a ruler: ×0.85.
- Close relatives: ×0.9, unless the faith has divine marriage.
- First child of a primary couple with a ruler: +0.3.

Pregnancy lasts 280 days and shows after 60. The base chance of twins is 2%, higher for mothers aged 25 to 35 (+2%) or with twins in the family (+5% if the mother has had them, +3% for the grandmother). 49% of births are girls.

### Limit on living children

The limit uses the higher title tier of the two parents:

| Unlanded | Baron | Count | Duke | King | Emperor | Hegemon |
|---|---|---|---|---|---|---|
| 1 | 1 | 2 | 3 | 5 | 5 | 8 |

Add 2 if either parent is a ruler, 2 for players, and 2 for each extra spouse or concubine. There is a 50% chance the limit is 1 lower.

### Inheriting congenital traits

A child can have a trait (active) or silently carry it (inactive) and pass it on.

| Parents | Child has it | Otherwise carries it |
|---|---|---|
| Both have it | 80% | 150% (certain unless reduced) |
| One has it, the other carries it | 50% | 100% |
| One has it | 25% | 75% |
| Both carry it | 10% | 50% |
| One carries it | 2% | 25% |

For traits with levels (such as Quick, Intelligent, Genius), a trait inherited from both parents has a 50% chance to move up a level.

### Inbreeding

The game looks back 4 generations for shared ancestors. The chance of the inbred trait is the parents' relatedness × 0.3. The chance of Pure-Blooded is relatedness × 0.03, ten times smaller. If both parents are Pure-Blooded, their children are immune to birth defects.

### Bastards

Children born outside marriage are bastards and cannot inherit titles. The Bastardry doctrine decides whether they can be legitimized (with House or Dynasty Head approval), never legitimized, or are not treated as bastards at all. A bastard who gains a title or has children founds a new dynasty.

## Education

### Timeline

| Age | What happens |
|---|---|
| About 3 | Childhood trait |
| 6 | Education focus can be set |
| 9, 11, 13 | One personality trait each time (small random chance of a fourth) |
| 16 | Education trait, based on points earned |

### Picking a focus

Match the focus to the childhood trait where you can. A match adds 20 to the success weight; a mismatch takes 20 away.

| Focus | Good childhood traits | Bad childhood trait |
|---|---|---|
| Diplomacy | Charming, Curious | Bossy |
| Martial | Rowdy, Bossy | Curious |
| Stewardship | Bossy, Pensive | Charming |
| Intrigue | Charming, Rowdy | Pensive |
| Learning | Pensive, Curious | Rowdy |

Changing the focus later keeps only half the points, so decide early.

### How points are earned

There is one roll per birthday, 10 by age 16; missed years are caught up. Each success gives 2 points. A roll weighs success (base 60) against failure (base 40), so an unmodified roll succeeds 60% of the time.

| Adds to success | Weight |
|---|---|
| Educator's skill in the focus | skill × 0.4 |
| Educator's Learning | Learning × 0.2 |
| Bright educator (three intellect levels) | +5 / +10 / +15 |
| Bright child (three intellect levels) | +10 / +15 / +20 |
| Matching childhood trait | +20 (mismatch -20) |
| Storyteller tradition | +10 |

| Adds to failure | Weight |
|---|---|
| No educator | +20 |
| Slow child (three levels) | +10 / +15 / +20 |
| Inbred child | +20 |
| Slow educator (three levels) | +5 / +10 / +15 |

The educator is the guardian. With no guardian, the Court Tutor (or Court Guru) is used.

### Bonus points at 16

| Source | Points |
|---|---|
| University | 60% +2, 40% +3 |
| Kin dynasty legacy, second perk | 60% +2, 40% +3 |
| Court Tutor or Guru | +2 or +3, and a small chance of +4 with top aptitude |
| Domicile education buildings | +1 to +5 by level |
| Raised in a monastic order's court | +2 to +4 |

Some cultural traditions, a Confucian education and patronage can add more.

### Result

| Points | Education level |
|---|---|
| 7 or less | 1 |
| 8–12 | 2 |
| 13–17 | 3 |
| 18 or more | 4 |

Level 5 is a 50% chance on top of level 4. It needs the fifth Legitimacy dynasty legacy, or an estate or other domicile that unlocks it.

**Inferred:** ten perfect rolls give 20 points and an average child gets about 12, so level 4 usually needs a strong guardian, a matching childhood trait, and at least one or two bonus sources.

## Guardians and wards

- A guardian must be a physically able adult and can have **2 wards** at most. A child has one guardian at a time.
- Guardian and ward can live in different courts.
- Guardians tend to pass on their own **personality traits**. They pass on **culture** or **faith** only if you tick that option; it is likely to work on young children and unlikely on older ones.
- The Pedagogy perk (Learning) improves a guardian's results from the ward's age of 8.
- Entrusting a close relative to another ruler raises that ruler's opinion of you.

| Interaction | Use |
|---|---|
| Educate Child | Assign a guardian to a child you are responsible for |
| Offer Ward | Ask someone else to educate your child |
| Offer Guardianship | Offer to educate someone else's child |
| Remove Guardian | End the arrangement |
| Make Child Learn Language | Needs a Court Tutor |

The Educate Child window can also send the child to university, for gold.

| AI acceptance factor | Effect |
|---|---|
| Strong / weak hook | +200 / +100 |
| Guardian has your own child as a ward | +100 |
| You are their liege | +50 to +100 |
| Child would go to a foreign court | -100 |
| Guardian would come from a foreign court | -75 |
| Child would go to a vassal's court | -50 |

**Inferred: choosing a guardian.** For your heir, look for high skill in the focus, good Learning, a good intellect trait, and personality traits you want the child to have. Educating the heir yourself lets you influence their personality, but going against your own traits can cost stress. Avoid a guardian of another culture or faith who might be set to convert the child.

## Adoption

The Adopt interaction adds a child to your house. You must be an adult and meet **one** of these:

- Compassionate trait.
- Unmarried and homosexual or asexual.
- Low fertility and no children.
- Adoptionism tenet (your faith's, or your own).
- A culture that allows adoption.
- Married to someone of the same sex.
- You are seeking an heir (event or story status).
- The Adoption game rule is set to Always Allowed.

If married, you generally need to be the spouse whose house children join. The child must not be an adult, a ruler, a ruler's close or extended relative, or already in your house. The game rule can also disable adoption.

| Cost | Amount |
|---|---|
| Prestige | 150 (300 without a dynasty) |
| Renown | 75, scaled up in later eras; only with a dynasty, none for same-sex couples |
| Piety | 0 for a same or Righteous faith, 100 for Astray, 150 for Hostile or Evil |

Everything is free with a culture that has free adoption, or with the Always Allowed rule. Adventurers and merchants have their own versions of the interaction.

## See also

- Alliance: what a marriage alliance does
- [Doctrines](../03-religion-and-culture/doctrines.md): marriage, divorce, bastardry and consanguinity rules
- Interactions: the wider interaction menu
- [Court](../02-realm-and-succession/court.md): Court Tutor and other positions
- Succession: which child inherits
