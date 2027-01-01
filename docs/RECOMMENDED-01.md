# RECOMMENDED-01 — The Recommended Picks, Class by Class

**Status: six classes ruled (2026-12-31): Jedi Consular (§2.6), Agent (§2.8), Bounty Hunter (§2.9), Brawler (§2.10), Duelist (§2.11), Engineer (§2.12).** Every class's lists in `rules/recommended.toml` are drafts until its section below cites the owner's ruling.

## 1. The method (OWNER DIRECTION, 2026-12-31, `PT-2752`)

**RECOMMENDED IS AN ORDER, NOT A LEVEL TABLE (OWNER RULING, 2026-12-31, `PT-2752`).** Each time a pick is due, Recommended takes the first entry of the levelling class's list that the character does not hold and may legally take now (Lodestar `recommend.dart` `walkRanked`). The levels beside each class's picks below are a single-class walk from level 1, an example, never a schedule.

The owner: *"I want to do each by category and each by class because I want to have an active role in kind of determining what these are for each class and how that works."* And: *"the cap is 30 at the end of the day. So I will do 30 of each. And then I'll let you kind of determine the rest."*

- **The categories:**
  - the attribute order (the level-up point);
  - skills;
  - feats, and droid feats where a droid can hold the class;
  - attacks;
  - light powers and dark powers (Force classes);
  - forms (Force classes).
- **The top 30 of each category is the owner's.** Where a category has fewer than 30 entries, he orders all of them.
- **Below 30, the list follows the class's identity** as drafted (`recommended.toml`'s `lists_basis`).
- **Until a class is ruled, its draft stays live.** The draft is K2's own lists on top for the seven classes with a K2 parent (`sol`, `sct`, `scd`, `jgd`, `jsn`, `jcn`, `sas`), then the identity draft. The other 32 classes are identity drafts, PROVISIONAL.
- **The order of review:** Soldier, Scout, Smuggler; then Jedi Guardian, Jedi Sentinel, Jedi Consular; then the prestige classes.
- **What the owner reviews from:**
  - HANDOFF `docs/recommended/classes/<class>.txt`: the current draft's top 30 per category, with a reason for each entry, its source, and the level each pick is owed out to 30.
  - The reference lists beside them, `feats-reference.txt`, `attacks-reference.txt`, `powers-reference.txt` and `forms-reference.txt`.
- **When the owner rules a class:**
  - its top 30 per category goes into `recommended.toml` marked RULED, not PROVISIONAL;
  - a section below records it, citing his ruling by date and `PT-2752`.
- **The feats newly buyable under the Jedi feats as K2 (owner, 2026-12-31) go into the lists like this:**
  - in a ruled list: just above the owned grants at the foot, so the ruled order is unchanged;
  - in a Force class or prestige class read through a K2 column (Jedi Sage `jma`, Sith Sorcerer `sld`, Tech Specialist `tec` and the mirrors) that has no K2 top of its own: at the place K2's `<col>_recom` ranks it, else in the identity draft's order (MAIN ruling 3, 2026-12-31);
  - Finesse: Melee Weapons and Stealth Run in the Soldier and Scoundrel lineage (Soldier, Bounty Hunter, Duelist; Smuggler, Agent, Saboteur, Scoundrel): ranked low, after every feat the class already lists and just above its owned tail; they are not early picks (MAIN ruling 2, 2026-12-31).
- **The level cap is 30.** The coverage bed (`auto_completes_every_class_to_twenty_test.dart` in the app) walks every class and chassis from 1 to 30 on its ranked lists alone. The ability-reach rule applies (OWNER RULING, 2026-12-31, option (ii)): a level's attribute point goes first to an ability whose +1 reaches a ranked pick that is otherwise out of reach before the next point.

## 2. Base classes

### 2.1 Soldier — not yet ruled
### 2.2 Scout — not yet ruled
### 2.3 Smuggler — not yet ruled
### 2.4 Jedi Guardian — not yet ruled
### 2.5 Jedi Sentinel — not yet ruled
### 2.6 Jedi Consular — RULED (owner, 2026-12-31, `PT-2752`, the Consular review)

- **Feats, RULED (re-ruled by MAIN with the Jedi feats, 2026-12-31), in this order:** Empathy, Toughness, Regenerate Force Points, Advanced Jedi Defense, Loremaster, Improved Empathy, Master Jedi Defense, Advanced Loremaster, Conditioning, Master Empathy, Linguist; then Dueling, Advanced Dueling, Improved Conditioning, Regenerate Vitality Points, Improved Linguist, Grand Loremaster; then MAIN's wide-first order for the rest.
  - Why: the owner's ruling of 2026-12-31 (the Jedi feats as K2) made Regenerate Force Points, Advanced and Master Jedi Defense and Empathy's three tiers buyable, so the four picks the first ruling gave the scholar go back to the Jedi feats. This replaces the first ruling's order (Dueling, Toughness, Conditioning, …).
  - His owned Weapon Proficiency: Blaster and Melee Weapons (classes.toml `starting_proficiencies`) are last.
  - No entry sits above its prerequisite: Advanced Jedi Defense after the Jedi Defense he holds from level 1, Master Jedi Defense after Advanced, Improved and Master Empathy after Empathy, Advanced Loremaster after Loremaster.
  - A single-class walk takes the 11 at levels 1, 3, 6, 9, 12, 15, 18, 21, 24, 27, 30 (the coverage bed, 2026-12-31, light and dark, 8s and normal). That is an example, not a schedule.
- **Powers and forms, RULED, unchanged:** K2's `light_recom`, `dark_recom` and suggested forms on top, as before.
- **Attacks, skills, attributes and attribute order, RULED, unchanged.**
### 2.7 The other base classes — not yet ruled

### 2.8 Agent — RULED (owner, 2026-12-31, `PT-2752`, the Agent review)

**The owner approved MAIN's feat draft and left the rest of the Agent's lists to MAIN.** The Agent takes 15 feats in a career. His list opens with the owner's 15 in this order; under the tier floors (FEATS-LIBRARY-01, owner 2026-12-31) a single-class walk from level 1 takes them at these levels:

| Single-class walk (example) | Feat | Level | Feat | Level | Feat |
|---|---|---|---|---|---|
| 1 | Linguist | 12 | Improved Hustler | 21 | Master Hustler |
| 3 | Hustler | 13 | Weapon Focus: Blaster | 24 | Weapon Specialization: Blaster |
| 6 | Underworld Connections | 15 | Master Linguist | 25 | Improved Perceptive |
| 7 | Improved Linguist | 18 | Improved Cautious | 27 | Master Cautious |
| 9 | Cautious | 19 | Perceptive | 30 | Loremaster |

- **Feats (organic), RULED.** The owner's 15 in this order, then MAIN's wide-first rest: every remaining tier 1 in the class's identity order, then every tier 2, then every tier 3. The four level-1 grants (Weapon Proficiency: Blaster, Blaster Rifle, Melee Weapons; Armour Proficiency: Light) come last, since they are owned. 85 entries. Source: the owner's ruling, then MAIN.
- **Feats (droid), RULED under the owner's delegation.** MAIN's wide-first order, 61 entries, with what the droid kit grants moved to the end as owned: the class's Weapon Proficiency: Blaster and Blaster Rifle at 1, and the Droid Upgrade and Plating Proficiency tiers (1, 7, and 13 where the chassis is open). Blaster Integration stays in place: it is granted at 1 to Astromech and Remote only, and is a pick for Assassin and Battle droids. Source: MAIN.
- **Attacks, RULED, unchanged.** The identity draft. Each tier carries its own level, so the gates space the tiers out (at level 1 only tier 1s are open). Source: MAIN.
- **Skills, attributes and attribute order, RULED, unchanged.** Skills: the role's four first (Streetwise, Persuade, Slicing, Security; MAIN, 2026-11-23), then derived. Attributes: INT 16, DEX 14, CON 14, CHA 12, the rest 10. Order: INT first. Source: the 2026-11-23 table (MAIN), unchanged.
- **The walk, level by level, is in HANDOFF `docs/recommended/classes/agent.txt`.**

### 2.9 Bounty Hunter — RULED (owner, 2026-12-31, `PT-2752`, the Bounty Hunter review)

- **Feats, RULED, in this order:** Weapon Proficiency: Wrist-Mounted, Hardiness, Weapon Focus: Wrist-Mounted, Weapon Focus: Blaster Rifle, Perceptive, Weapon Specialization: Wrist-Mounted, Tenacity, Weapon Specialization: Blaster Rifle, Improved Hardiness, Close Combat, Improved Tenacity, Improved Perceptive, Improved Close Combat, Master Tenacity, Spotter, Master Hardiness.
  - Then MAIN's wide-first rest.
  - **No Toughness** (not his identity): its three tiers are at the bottom, above only the six owned grants.
- **All 16 picks are reached** (the missing feat levels, owner ruling 2026-12-31, FEAT-SCHEDULE-01: 25, 28 and 30 after his documented 1–20). A single-class walk (example) takes them at 1, 3, 4, 6, 7, 8, 10, 11, 13, 14, 16, 18, 20, 25, 28, 30: Master Tenacity at 25, Spotter at 28, Master Hardiness at 30.
- **Feats (droid), RULED:** MAIN's wide-first order, Toughness's three last, the droid kit's grants after them as owned.
- **Attacks, skills, attributes and attribute order, RULED, unchanged.**

### 2.10 Brawler — RULED (owner, 2026-12-31, `PT-2752`, the Brawler review)

- **Feats, RULED, in this order:** Toughness, Dueling, Conditioning, Improved Toughness, Elusive, Advanced Dueling, Tenacity, Master Toughness, Blindside, Improved Conditioning, Master Dueling, Improved Elusive, Hustler, Nimble, Guarded, Hardiness, Perceptive, Guarded Step.
  - Then Improved Tenacity, Master Conditioning, Improved Blindside and Master Tenacity, then MAIN's wide-first rest.
  - He holds no level-1 weapon or armour proficiencies: `class_proficiency_map.py` has no Brawler row.
- **All 18 picks are reached** (the missing feat levels, owner ruling 2026-12-31, FEAT-SCHEDULE-01: 22, 25, 28 and 30 after his documented 1–20). A single-class walk (example) takes them at 1, 2, 4, 5, 6, 8, 9, 10, 11, 13, 14, 15, 16, 20, 22, 25, 28, 30: Guarded at 22, Hardiness at 25, Perceptive at 28, Guarded Step at 30.
- **The owner's direction for every class (the Brawler review):** use more of the feat catalogue. Once the core chains are done, later picks open new chains that fit, rather than finishing every Master.
- **Attacks, skills, attributes and attribute order, RULED, unchanged.** Organic only.

### 2.11 Duelist — RULED (owner, 2026-12-31, `PT-2752`, the Duelist review)

- **Feats, RULED, in this order:** Dueling, Weapon Focus: Melee Weapons, Advanced Dueling, Elusive, Weapon Specialization: Melee Weapons, Master Dueling, Nimble, Improved Elusive, Guarded Step, Mobility, Improvisation, Linguist, Improved Nimble, Guarded, Master Elusive.
  - Then MAIN's wide-first rest.
  - **Two-Weapon Fighting's three at the bottom** (a second blade is the thing the class refuses), above only the six owned grants.
- **All 15 picks are reached** (the missing feat levels, owner ruling 2026-12-31, FEAT-SCHEDULE-01: 21, 24, 25, 27 and 30 after his documented 1–20). A single-class walk (example) takes them at 1, 3, 6, 7, 9, 12, 13, 15, 18, 19, 21, 24, 25, 27, 30: Improvisation at 21, Linguist at 24, Improved Nimble at 25, Guarded at 27, Master Elusive at 30.
- **Feats (droid), RULED:** MAIN's wide-first order, Two-Weapon Fighting's three last, the droid kit's grants after them.
- **The owner's direction for every class (the Duelist review):** shared chains only where they truly fit. A class's later picks lean on its own key abilities and class skills.
- **Attacks, skills, attributes and attribute order, RULED, unchanged.**

### 2.12 Engineer — RULED (owner, 2026-12-31, `PT-2752`, the Engineer review)

- **Feats, RULED, in this order:** Gear Head, Cybernetic Implantation, Adept Gear Head, Freetrader, Advanced Cybernetic Implantation, Improvisation, Master Gear Head, Improved Freetrader, Naturalist, Master Cybernetic Implantation, Improved Improvisation, Perceptive, Master Freetrader, Linguist, Master Improvisation, Improved Perceptive.
  - Then MAIN's wide-first rest.
  - No combat feats in the 16: the class that does something instead of fighting badly.
  - His owned Weapon Proficiency: Blaster (K2's Expert Droid grant, `class_proficiency_map.py`) is last.
  - A single-class walk (example) takes the 16 at 1, 3, 5, 6, 9, 11, 12, 15, 17, 18, 21, 23, 24, 27, 29, 30.
- **Feats (droid), RULED:** MAIN's wide-first order, the droid kit's grants last.
- **Attacks, skills, attributes and attribute order, RULED, unchanged.**

## 3. Prestige classes — not yet ruled
