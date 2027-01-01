# RECOMMENDED-01 — The Recommended Picks, Class by Class

**Status: every class RULED (2027-01-01, `PT-2752`).** The owner ruled the Consular, Agent, Bounty Hunter, Brawler, Duelist and Engineer (2026-12-31) and the Jedi Guardian and Jedi Sentinel (2027-01-01), and delegated the other 31 classes' feats, and every class's attacks and skills, to MAIN (2027-01-01); the Agent's and Bounty Hunter's attacks and the Brawler's are the owner's own reviews. `rules/recommended.toml` marks each list RULED.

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
- **Light or dark powers.** The power list follows the damped band: dark on the dark side, light on the light, and a Neutral band by the score, below 50 dark and above 50 light. At exactly 50 the class's own side decides: a Sith class reads its dark list, a Jedi class its light list, at creation and at level-up (MAIN, 2027-01-01, `PT-2752`, ruling 1).
- **The level cap is 30.** The coverage bed (`auto_completes_every_class_to_twenty_test.dart` in the app) walks every class and chassis from 1 to 30 on its ranked lists alone. The ability-reach rule applies (OWNER RULING, 2026-12-31, option (ii)): a level's attribute point goes first to an ability whose +1 reaches a ranked pick that is otherwise out of reach before the next point.

## 2. Base classes

### 2.1 Soldier — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 23, then MAIN's wide-first rest (90 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Toughness, L2 Weapon Focus: Blaster Rifle, L3 Two-Weapon Fighting, L4 Conditioning, L5 Improved Toughness, L6 Weapon Specialization: Blaster Rifle, L7 Close Combat, L8 Advanced Two-Weapon Fighting, L9 Master Toughness, L10 Improved Conditioning, L11 Cautious, L12 Improved Close Combat, L13 Weapon Focus: Melee Weapons, L14 Master Two-Weapon Fighting, L15 Weapon Specialization: Melee Weapons, L16 Master Conditioning, L18 Improved Cautious, L20 Master Close Combat, L22 Blindside, L24 Hardiness, L26 Improved Blindside, L28 Improved Hardiness, L30 Master Cautious.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Power Attack, Charged Shot, Rapid Fire, Cleave, Precise Shot, Critical Strike, Point Blank Shot, Sweep Attack, Staggering Shot, Spray, Guarding Stance, Covering Fire, Dual Strike, Flurry, Overwatch; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Medicine, Awareness, Demolitions, Athletics, Intimidate, Swim, Survival, Alertness, Repair, Security, Slicing, Stealth, Persuade, Acrobatics, Appraise, Archaeology, Beast Handling, Botany, Mysticism, Pilot, Scavenging, Science, Sleight of Hand, Streetwise, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

### 2.2 Scout — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 16, then MAIN's wide-first rest (88 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Toughness, L2 Conditioning, L3 Naturalist, L5 Improved Toughness, L7 Cautious, L9 Improved Conditioning, L11 Nimble, L13 Master Toughness, L15 Improved Naturalist, L17 Mobility, L19 Master Conditioning, L21 Improved Nimble, L23 Gear Head, L25 Improved Cautious, L27 Regenerate Vitality Points, L29 Master Naturalist.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Rapid Fire, Precise Shot, Snap Shot, Point Blank Shot, Staggering Shot, Overwatch, Spray, Quick Attack, Disarming Shot, Covering Fire, Stealthy Shot, Sweep Attack; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Slicing, Demolitions, Repair, Awareness, Acrobatics, Pilot, Scavenging, Survival, Beast Handling, Botany, Swim, Alertness, Medicine, Security, Stealth, Persuade, Sleight of Hand, Mysticism, Appraise, Archaeology, Athletics, Intimidate, Science, Streetwise, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

### 2.3 Smuggler — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 11, then MAIN's wide-first rest (90 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Dueling, L2 Weapon Focus: Blaster, L5 Advanced Dueling, L8 Underworld Connections, L11 Weapon Specialization: Blaster, L14 Master Dueling, L17 Freetrader, L20 Hustler, L23 Improved Freetrader, L26 Improved Hustler, L29 Master Freetrader.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Precise Shot, Sneak Attack, Point Blank Shot, Snap Shot, Quick Attack, Critical Strike, Disarming Shot, Stealthy Shot, Rapid Fire; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Stealth, Demolitions, Security, Awareness, Slicing, Persuade, Pilot, Sleight of Hand, Streetwise, Appraise, Alertness, Medicine, Repair, Acrobatics, Beast Handling, Archaeology, Athletics, Botany, Intimidate, Mysticism, Scavenging, Science, Survival, Swim, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

### 2.4 Jedi Guardian — RULED (owner, 2027-01-01, `PT-2752`, the Guardian review)

- **Feats, RULED (owner, 2027-01-01, `PT-2752`, the Guardian review; MAIN drafted), in this order:** Toughness, Dueling, Weapon Focus: Lightsaber, Advanced Jedi Defense, Improved Toughness, Advanced Dueling, Master Jedi Defense, Weapon Specialization: Lightsaber, Guarded, Empathy, Master Toughness, Well Guarded, Master Dueling, Conditioning, Improved Empathy, Circle of Blades, Regenerate Force Points, Guarded Step, Improved Conditioning, Master Empathy; then MAIN's wide-first rest, the owned level-1 pair last.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Sarlacc Sweep, Feint, Wide Parry, Disarming Slash, Opening Guard, Falling Avalanche, Shien Deflection, Deflecting Slash, Circle of Shelter, Hawk-Bat Swoop, Saber Swarm, Power Attack, Critical Strike, Flurry; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Medicine, Awareness, Persuade, Athletics, Mysticism, Demolitions, Stealth, Repair, Security, Slicing, Intimidate, Swim, Acrobatics, Pilot, Sleight of Hand, Alertness, Appraise, Archaeology, Beast Handling, Botany, Scavenging, Science, Streetwise, Survival, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Powers, forms, attributes and attribute order:** K2's lists on top as drafted, RULED with the class.

### 2.5 Jedi Sentinel — RULED (owner, 2027-01-01, `PT-2752`, the Sentinel review)

- **Feats, RULED (owner, 2027-01-01, `PT-2752`, the Sentinel review; MAIN drafted), in this order:** Toughness, Conditioning, Stealth Run, Advanced Jedi Defense, Weapon Focus: Lightsaber, Perceptive, Master Jedi Defense, Regenerate Force Points, Gear Head, Nimble, Improved Toughness, Empathy, Adept Gear Head, Improved Perceptive, Master Toughness; then MAIN's wide-first rest, the owned level-1 pair last.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Deflecting Slash, Wide Parry, Feint, Disarming Slash, Circle of Shelter, Saber Pierce, Contentious Opportunity, Guided Strike, Draw Closer, Opening Guard, Sarlacc Sweep; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Stealth, Slicing, Security, Medicine, Acrobatics, Mysticism, Streetwise, Alertness, Persuade, Awareness, Demolitions, Repair, Pilot, Sleight of Hand, Appraise, Archaeology, Athletics, Beast Handling, Botany, Intimidate, Scavenging, Science, Survival, Swim, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Powers, forms, attributes and attribute order:** K2's lists on top as drafted, RULED with the class.

### 2.6 Jedi Consular — RULED (owner, 2026-12-31, `PT-2752`, the Consular review)

- **Feats, RULED (re-ruled by the owner with the Jedi feats, the second review, 2026-12-31: MAIN drafted, the owner chose Empathy first and approved; credit corrected 2027-01-01, `PT-2752`), in this order:** Empathy, Toughness, Regenerate Force Points, Advanced Jedi Defense, Loremaster, Improved Empathy, Master Jedi Defense, Advanced Loremaster, Conditioning, Master Empathy, Linguist; then Dueling, Advanced Dueling, Improved Conditioning, Regenerate Vitality Points, Improved Linguist, Grand Loremaster; then MAIN's wide-first order for the rest.
  - Why: the owner's ruling of 2026-12-31 (the Jedi feats as K2) made Regenerate Force Points, Advanced and Master Jedi Defense and Empathy's three tiers buyable, so the four picks the first ruling gave the scholar go back to the Jedi feats. This replaces the first ruling's order (Dueling, Toughness, Conditioning, …).
  - His owned Weapon Proficiency: Blaster and Melee Weapons (classes.toml `starting_proficiencies`) are last.
  - No entry sits above its prerequisite: Advanced Jedi Defense after the Jedi Defense he holds from level 1, Master Jedi Defense after Advanced, Improved and Master Empathy after Empathy, Advanced Loremaster after Loremaster.
  - A single-class walk takes the 11 at levels 1, 3, 6, 9, 12, 15, 18, 21, 24, 27, 30 (the coverage bed, 2026-12-31, light and dark, 8s and normal). That is an example, not a schedule.
- **Powers and forms, RULED, unchanged:** K2's `light_recom`, `dark_recom` and suggested forms on top, as before.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Guided Strike, Draw Closer, Wide Parry, Feint, Deflecting Slash, Circle of Shelter, Disarming Slash, Opening Guard; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Persuade, Medicine, Mysticism, Archaeology, Science, Xenology, Alertness, Repair, Awareness, Slicing, Stealth, Security, Demolitions, Scavenging, Survival, Acrobatics, Appraise, Athletics, Beast Handling, Botany, Intimidate, Pilot, Sleight of Hand, Streetwise, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes and attribute order, RULED, unchanged.**

### 2.7 The other base classes — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

The owner, 2027-01-01: *"Go through with the rest of the classes for feats ... I'll approve everything."* MAIN's lists, PT-2752 parts 1 to 3, verbatim.

#### Marksman — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 18, then MAIN's wide-first rest (88 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Weapon Focus: Blaster Rifle, L3 Toughness, L5 Weapon Specialization: Blaster Rifle, L6 Tenacity, L8 Improved Toughness, L10 Close Combat, L11 Improved Tenacity, L13 Master Toughness, L15 Spotter, L16 Regenerate Vitality Points, L18 Improved Close Combat, L20 Master Tenacity, L21 Improved Spotter, L23 Cautious, L25 Weapon Focus: Blaster, L26 Improved Cautious, L28 Weapon Specialization: Blaster, L30 Master Close Combat.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Power Attack, Precise Shot, Snap Shot, Charged Shot, Overwatch, Point Blank Shot, Rapid Fire, Critical Strike, Guarding Stance, Staggering Shot, Disarming Shot, Cleave, Covering Fire, Sweep Attack, Parry; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Repair, Awareness, Demolitions, Acrobatics, Sleight of Hand, Intimidate, Scavenging, Alertness, Slicing, Security, Pilot, Stealth, Appraise, Archaeology, Athletics, Beast Handling, Botany, Medicine, Mysticism, Persuade, Science, Streetwise, Survival, Swim, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Machinist — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 11, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Gear Head, L2 Weapon Proficiency: Assault Cannons, L5 Adept Gear Head, L8 Weapon Focus: Assault Cannons, L11 Cautious, L14 Master Gear Head, L17 Weapon Specialization: Assault Cannons, L20 Improved Cautious, L23 Freetrader, L26 Improvisation, L29 Master Cautious.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`; re-ranked by MAIN, ruling 4, the same day):** the ranked chains in this order: Charged Shot, Covering Fire, Spray, Staggering Shot, Overwatch, Point Blank Shot, Disarming Shot; then wide-first by tier; Power Attack at the bottom, as no usable pick on the normal spread. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Repair, Awareness, Demolitions, Appraise, Pilot, Sleight of Hand, Scavenging, Alertness, Medicine, Slicing, Stealth, Security, Archaeology, Botany, Science, Xenology, Acrobatics, Athletics, Beast Handling, Intimidate, Mysticism, Persuade, Streetwise, Survival, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Treasure Hunter — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 16, then MAIN's wide-first rest (88 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Loremaster, L2 Naturalist, L3 Freetrader, L5 Advanced Loremaster, L7 Linguist, L9 Improved Naturalist, L11 Improved Freetrader, L13 Grand Loremaster, L15 Improvisation, L17 Improved Linguist, L19 Master Naturalist, L21 Hardiness, L23 Master Freetrader, L25 Improved Improvisation, L27 Master Linguist, L29 Improved Hardiness.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`; re-ranked by MAIN, ruling 4, the same day):** the ranked chains in this order: Point Blank Shot, Precise Shot, Quick Attack, Snap Shot, Staggering Shot, Disarming Shot, Critical Strike, Covering Fire, Parry, Charged Shot; then wide-first by tier; Sweep Attack at the bottom, as no usable pick on the normal spread. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Archaeology, Xenology, Science, Appraise, Botany, Demolitions, Pilot, Mysticism, Survival, Beast Handling, Awareness, Alertness, Repair, Security, Slicing, Acrobatics, Athletics, Intimidate, Medicine, Persuade, Scavenging, Sleight of Hand, Stealth, Streetwise, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Medic — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 11, then MAIN's wide-first rest (88 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Empathy, L2 Naturalist, L5 Improved Empathy, L8 Toughness, L11 Master Empathy, L14 Improved Naturalist, L17 Conditioning, L20 Master Naturalist, L23 Improvisation, L26 Improved Conditioning, L29 Improved Improvisation.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Covering Fire, Snap Shot, Staggering Shot, Guarding Stance, Point Blank Shot, Disarming Shot, Overwatch, Precise Shot; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Medicine, Appraise, Botany, Science, Slicing, Xenology, Persuade, Alertness, Awareness, Mysticism, Scavenging, Survival, Archaeology, Demolitions, Repair, Security, Acrobatics, Athletics, Beast Handling, Intimidate, Pilot, Sleight of Hand, Stealth, Streetwise, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Saboteur — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 11, then MAIN's wide-first rest (90 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Cautious, L2 Gear Head, L5 Improved Cautious, L8 Adept Gear Head, L11 Master Cautious, L14 Hardiness, L17 Master Gear Head, L20 Improvisation, L23 Improved Hardiness, L26 Improved Improvisation, L29 Master Hardiness.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Spray, Covering Fire, Staggering Shot, Charged Shot, Overwatch, Disarming Shot, Stealthy Shot, Sneak Attack; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Demolitions, Slicing, Scavenging, Repair, Security, Sleight of Hand, Stealth, Awareness, Appraise, Archaeology, Botany, Science, Xenology, Acrobatics, Pilot, Alertness, Athletics, Beast Handling, Intimidate, Medicine, Mysticism, Persuade, Streetwise, Survival, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Sith Inquisitor — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 11, then MAIN's wide-first rest (95 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Toughness, L3 Hustler, L6 Regenerate Force Points, L9 Advanced Jedi Defense, L12 Loremaster, L15 Improved Hustler, L18 Master Jedi Defense, L21 Advanced Loremaster, L24 Conditioning, L27 Master Hustler, L30 Linguist.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Vornskr's Ferocity, Staccato Assault, Guided Strike, Draw Closer, Feint, Hawk-Bat Swoop, Disarming Slash, Sarlacc Sweep; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Persuade, Streetwise, Archaeology, Science, Slicing, Xenology, Mysticism, Alertness, Medicine, Repair, Awareness, Stealth, Security, Demolitions, Beast Handling, Acrobatics, Appraise, Athletics, Botany, Intimidate, Pilot, Scavenging, Sleight of Hand, Survival, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Sith Warrior — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 20, then MAIN's wide-first rest (96 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Toughness, L3 Weapon Focus: Lightsaber, L4 Tenacity, L6 Advanced Jedi Defense, L7 Improved Toughness, L9 Weapon Specialization: Lightsaber, L10 Master Jedi Defense, L12 Improved Tenacity, L13 Dueling, L15 Master Toughness, L16 Regenerate Vitality Points, L18 Advanced Dueling, L19 Master Tenacity, L21 Hustler, L22 Conditioning, L24 Master Dueling, L25 Hardiness, L27 Improved Hustler, L28 Improved Conditioning, L30 Regenerate Force Points.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Power Attack, Sarlacc Sweep, Hawk-Bat Swoop, Saber Swarm, Feint, Falling Avalanche, Vornskr's Ferocity, Staccato Assault, Cleave, Disarming Slash, Critical Strike, Shien Deflection, Opening Guard, Sweep Attack; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Athletics, Intimidate, Persuade, Mysticism, Survival, Awareness, Medicine, Demolitions, Stealth, Repair, Security, Slicing, Swim, Beast Handling, Streetwise, Acrobatics, Alertness, Appraise, Archaeology, Botany, Pilot, Scavenging, Science, Sleight of Hand, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Sith Assassin — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 15, then MAIN's wide-first rest (95 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Cautious, L3 Elusive, L6 Stealth Run, L7 Advanced Jedi Defense, L9 Weapon Specialization: Lightsaber, L12 Improved Cautious, L13 Master Jedi Defense, L15 Nimble, L18 Regenerate Force Points, L19 Blindside, L21 Master Cautious, L24 Improved Nimble, L25 Toughness, L27 Improved Blindside, L30 Hustler.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Critical Strike, Sneak Attack, Saber Pierce, Contentious Opportunity, Feint, Hawk-Bat Swoop, Staccato Assault, Quick Attack, Stealthy Shot, Vornskr's Ferocity, Disarming Slash; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Stealth, Security, Acrobatics, Sleight of Hand, Mysticism, Streetwise, Survival, Alertness, Demolitions, Persuade, Awareness, Slicing, Medicine, Repair, Pilot, Appraise, Archaeology, Botany, Science, Xenology, Athletics, Beast Handling, Intimidate, Scavenging, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Powers (dark), corrected 2027-01-01 (MAIN's queue, the powers prerequisite check):** four powers moved above the powers that need them (Force Whirlwind above Force Wave, Force Contagion above Force Plague, Force Resistance above Force Immunity, Force Stun above Force Stasis); `scripts/check_recommended_order.py` now checks every power list.
- **Attributes, attribute order and forms:** as drafted, RULED with the class.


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
- **Attacks, RULED (owner, 2027-01-01, `PT-2752`, the Agent attack review):** the owner's 31 picks in order, then the rest wide-first, tier 1s, 2s, 3s.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Streetwise, Persuade, Slicing, Security, Appraise, Repair, Science, Xenology, Stealth, Intimidate, Awareness, Alertness, Archaeology, Botany, Demolitions, Acrobatics, Pilot, Sleight of Hand, Athletics, Beast Handling, Medicine, Mysticism, Scavenging, Survival, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes and attribute order, RULED, unchanged.** Attributes: INT 16, DEX 14, CON 14, CHA 12, the rest 10. Order: INT first. Source: the 2026-11-23 table (MAIN), unchanged.
- **The walk, level by level, is in HANDOFF `docs/recommended/classes/agent.txt`.**

### 2.9 Bounty Hunter — RULED (owner, 2026-12-31, `PT-2752`, the Bounty Hunter review)

- **Feats, RULED, in this order:** Weapon Proficiency: Wrist-Mounted, Hardiness, Weapon Focus: Wrist-Mounted, Weapon Focus: Blaster Rifle, Perceptive, Weapon Specialization: Wrist-Mounted, Tenacity, Weapon Specialization: Blaster Rifle, Improved Hardiness, Close Combat, Improved Tenacity, Improved Perceptive, Improved Close Combat, Master Tenacity, Spotter, Master Hardiness.
  - Then MAIN's wide-first rest.
  - **No Toughness** (not his identity): its three tiers are at the bottom, above only the six owned grants.
- **All 16 picks are reached** (the missing feat levels, owner ruling 2026-12-31, FEAT-SCHEDULE-01: 25, 28 and 30 after his documented 1–20). A single-class walk (example) takes them at 1, 3, 4, 6, 7, 8, 10, 11, 13, 14, 16, 18, 20, 25, 28, 30: Master Tenacity at 25, Spotter at 28, Master Hardiness at 30.
- **Feats (droid), RULED:** MAIN's wide-first order, Toughness's three last, the droid kit's grants after them as owned.
- **Attacks, RULED (owner, 2027-01-01, `PT-2752`, the Bounty Hunter attack review):** the owner's 31 picks in order, then the rest wide-first, tier 1s, 2s, 3s.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Survival, Streetwise, Intimidate, Athletics, Pilot, Stealth, Scavenging, Demolitions, Alertness, Awareness, Acrobatics, Sleight of Hand, Appraise, Archaeology, Beast Handling, Botany, Medicine, Mysticism, Persuade, Repair, Science, Security, Slicing, Swim, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes and attribute order, RULED, unchanged.**

### 2.10 Brawler — RULED (owner, 2026-12-31, `PT-2752`, the Brawler review)

- **Feats, RULED, in this order:** Toughness, Dueling, Conditioning, Improved Toughness, Elusive, Advanced Dueling, Tenacity, Master Toughness, Blindside, Improved Conditioning, Master Dueling, Improved Elusive, Hustler, Nimble, Guarded, Hardiness, Perceptive, Guarded Step.
  - Then Improved Tenacity, Master Conditioning, Improved Blindside and Master Tenacity, then MAIN's wide-first rest.
  - He holds no level-1 weapon or armour proficiencies: `class_proficiency_map.py` has no Brawler row.
- **All 18 picks are reached** (the missing feat levels, owner ruling 2026-12-31, FEAT-SCHEDULE-01: 22, 25, 28 and 30 after his documented 1–20). A single-class walk (example) takes them at 1, 2, 4, 5, 6, 8, 9, 10, 11, 13, 14, 15, 16, 20, 22, 25, 28, 30: Guarded at 22, Hardiness at 25, Perceptive at 28, Guarded Step at 30.
- **The owner's direction for every class (the Brawler review):** use more of the feat catalogue. Once the core chains are done, later picks open new chains that fit, rather than finishing every Master.
- **Attacks, RULED (owner, 2027-01-01, `PT-2752`, the Brawler attack review):** the ranked chains in this order: Combination, Body Blow, Uppercut, Inside Reach, Clinch, Pounce (Cathar), Claw (Cathar), Sweep Attack, Echani Strike (with Echani Combat Training), Guarding Stance, Power Attack, Quick Attack, Critical Strike, Disarming Strike, Parry, Flurry, Cleave; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Athletics, Intimidate, Acrobatics, Streetwise, Alertness, Awareness, Swim, Appraise, Archaeology, Beast Handling, Botany, Demolitions, Medicine, Mysticism, Persuade, Pilot, Repair, Scavenging, Science, Security, Sleight of Hand, Slicing, Stealth, Survival, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes and attribute order, RULED, unchanged.** Organic only.

### 2.11 Duelist — RULED (owner, 2026-12-31, `PT-2752`, the Duelist review)

- **Feats, RULED, in this order:** Dueling, Weapon Focus: Melee Weapons, Advanced Dueling, Elusive, Weapon Specialization: Melee Weapons, Master Dueling, Nimble, Improved Elusive, Guarded Step, Mobility, Improvisation, Linguist, Improved Nimble, Guarded, Master Elusive.
  - Then MAIN's wide-first rest.
  - **Two-Weapon Fighting's three at the bottom** (a second blade is the thing the class refuses), above only the six owned grants.
- **All 15 picks are reached** (the missing feat levels, owner ruling 2026-12-31, FEAT-SCHEDULE-01: 21, 24, 25, 27 and 30 after his documented 1–20). A single-class walk (example) takes them at 1, 3, 6, 7, 9, 12, 13, 15, 18, 19, 21, 24, 25, 27, 30: Improvisation at 21, Linguist at 24, Improved Nimble at 25, Guarded at 27, Master Elusive at 30.
- **Feats (droid), RULED:** MAIN's wide-first order, Two-Weapon Fighting's three last, the droid kit's grants after them.
- **The owner's direction for every class (the Duelist review):** shared chains only where they truly fit. A class's later picks lean on its own key abilities and class skills.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Quick Attack, Parry, Critical Strike, Disarming Strike, Guarding Stance, Power Attack, Sweep Attack, Flurry, Precise Shot, Point Blank Shot; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Acrobatics, Athletics, Intimidate, Persuade, Streetwise, Awareness, Alertness, Pilot, Sleight of Hand, Stealth, Appraise, Archaeology, Botany, Demolitions, Repair, Science, Security, Slicing, Xenology, Beast Handling, Medicine, Mysticism, Scavenging, Survival, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes and attribute order, RULED, unchanged.**

### 2.12 Engineer — RULED (owner, 2026-12-31, `PT-2752`, the Engineer review)

- **Feats, RULED, in this order:** Gear Head, Cybernetic Implantation, Adept Gear Head, Freetrader, Advanced Cybernetic Implantation, Improvisation, Master Gear Head, Improved Freetrader, Naturalist, Master Cybernetic Implantation, Improved Improvisation, Perceptive, Master Freetrader, Linguist, Master Improvisation, Improved Perceptive.
  - Then MAIN's wide-first rest.
  - No combat feats in the 16: the class that does something instead of fighting badly.
  - His owned Weapon Proficiency: Blaster (K2's Expert Droid grant, `class_proficiency_map.py`) is last.
  - A single-class walk (example) takes the 16 at 1, 3, 5, 6, 9, 11, 12, 15, 17, 18, 21, 23, 24, 27, 29, 30.
- **Feats (droid), RULED:** MAIN's wide-first order, the droid kit's grants last.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Covering Fire, Staggering Shot, Point Blank Shot, Overwatch, Spray, Disarming Shot, Snap Shot, Charged Shot, Precise Shot, Guarding Stance, Quick Attack; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Repair, Slicing, Security, Awareness, Appraise, Science, Pilot, Alertness, Demolitions, Archaeology, Botany, Xenology, Medicine, Mysticism, Scavenging, Survival, Acrobatics, Athletics, Beast Handling, Intimidate, Persuade, Sleight of Hand, Stealth, Streetwise, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes and attribute order, RULED, unchanged.**

## 3. Prestige classes — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

A prestige class's walk starts at its entry level on the bed's base class; the feats it already holds on entry are skipped.

#### Commando — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 18, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Weapon Proficiency: Assault Cannons, L3 Weapon Focus: Assault Cannons, L5 Toughness, L6 Weapon Specialization: Assault Cannons, L8 Close Combat, L10 Improved Toughness, L11 Tenacity, L13 Improved Close Combat, L15 Master Toughness, L16 Blindside, L18 Improved Tenacity, L20 Master Close Combat, L21 Improved Blindside, L23 Spotter, L25 Cautious, L26 Improved Spotter, L28 Improved Cautious, L30 Master Tenacity.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Rapid Fire, Charged Shot, Precise Shot, Spray, Overwatch, Staggering Shot, Covering Fire, Point Blank Shot, Snap Shot, Disarming Shot; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Demolitions, Athletics, Intimidate, Alertness, Awareness, Survival, Appraise, Archaeology, Botany, Repair, Science, Security, Slicing, Xenology, Swim, Medicine, Mysticism, Scavenging, Acrobatics, Beast Handling, Persuade, Pilot, Sleight of Hand, Stealth, Streetwise. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Droid Master — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 15, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Gear Head, L3 Spotter, L6 Adept Gear Head, L7 Cybernetic Implantation, L9 Improved Spotter, L12 Master Gear Head, L13 Advanced Cybernetic Implantation, L15 Improvisation, L18 Master Spotter, L19 Guarded, L21 Improved Improvisation, L24 Master Cybernetic Implantation, L25 Guarded Step, L27 Master Improvisation, L30 Freetrader.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Covering Fire, Staggering Shot, Overwatch, Snap Shot, Point Blank Shot, Spray, Disarming Shot; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Repair, Slicing, Science, Security, Xenology, Appraise, Archaeology, Awareness, Botany, Demolitions, Acrobatics, Alertness, Athletics, Beast Handling, Intimidate, Medicine, Mysticism, Persuade, Pilot, Scavenging, Sleight of Hand, Stealth, Streetwise, Survival, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Gunslinger — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 16, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Two-Weapon Fighting, L2 Weapon Proficiency: Blaster, L3 Weapon Focus: Blaster, L5 Close Combat, L7 Advanced Two-Weapon Fighting, L9 Weapon Specialization: Blaster, L11 Improved Close Combat, L13 Master Two-Weapon Fighting, L15 Mobility, L17 Master Close Combat, L19 Elusive, L21 Guarded Step, L23 Improved Elusive, L25 Underworld Connections, L27 Hustler, L29 Master Elusive.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Rapid Fire, Snap Shot, Point Blank Shot, Precise Shot, Staggering Shot, Disarming Shot, Overwatch, Covering Fire; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Sleight of Hand, Acrobatics, Streetwise, Alertness, Intimidate, Awareness, Pilot, Stealth, Beast Handling, Persuade, Medicine, Mysticism, Scavenging, Survival, Athletics, Swim, Appraise, Archaeology, Botany, Demolitions, Repair, Science, Security, Slicing, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Officer — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 16, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Spotter, L2 Linguist, L3 Weapon Proficiency: Blaster Rifle, L5 Weapon Focus: Blaster Rifle, L7 Improved Spotter, L9 Blindside, L11 Improved Linguist, L13 Weapon Specialization: Blaster Rifle, L15 Master Spotter, L17 Improved Blindside, L19 Guarded, L21 Master Linguist, L23 Hustler, L25 Master Blindside, L27 Guarded Step, L29 Improved Hustler.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Covering Fire, Precise Shot, Staggering Shot, Snap Shot, Overwatch, Point Blank Shot, Disarming Shot, Guarding Stance; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Persuade, Intimidate, Alertness, Awareness, Streetwise, Medicine, Beast Handling, Mysticism, Scavenging, Survival, Athletics, Swim, Appraise, Archaeology, Botany, Demolitions, Repair, Science, Security, Slicing, Xenology, Acrobatics, Pilot, Sleight of Hand, Stealth. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Shadow Hunter — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 16, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Cautious, L2 Weapon Proficiency: Melee Weapons, L3 Weapon Focus: Melee Weapons, L5 Blindside, L7 Improved Cautious, L9 Weapon Specialization: Melee Weapons, L11 Improved Blindside, L13 Mobility, L15 Master Cautious, L17 Master Blindside, L19 Elusive, L21 Guarded, L23 Improved Elusive, L25 Nimble, L27 Guarded Step, L29 Improved Nimble.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Sneak Attack, Critical Strike, Quick Attack, Stealthy Shot, Disarming Strike, Sweep Attack, Power Attack, Parry; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Stealth, Acrobatics, Athletics, Streetwise, Alertness, Awareness, Pilot, Sleight of Hand, Intimidate, Swim, Beast Handling, Persuade, Medicine, Mysticism, Scavenging, Survival, Appraise, Archaeology, Botany, Demolitions, Repair, Science, Security, Slicing, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Juggernaut — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 18, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Toughness, L3 Guarded, L5 Tenacity, L6 Improved Toughness, L8 Guarded Step, L10 Conditioning, L11 Improved Tenacity, L13 Master Toughness, L15 Improved Conditioning, L16 Weapon Proficiency: Melee Weapons, L18 Weapon Focus: Melee Weapons, L20 Master Tenacity, L21 Weapon Specialization: Melee Weapons, L23 Master Conditioning, L25 Regenerate Vitality Points, L26 Hardiness, L28 Dueling, L30 Improved Hardiness.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Guarding Stance, Power Attack, Sweep Attack, Cleave, Parry, Disarming Strike, Charged Shot, Critical Strike; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Athletics, Intimidate, Survival, Swim, Awareness, Alertness, Medicine, Mysticism, Scavenging, Appraise, Archaeology, Botany, Demolitions, Repair, Science, Security, Slicing, Xenology, Acrobatics, Beast Handling, Persuade, Pilot, Sleight of Hand, Stealth, Streetwise. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Beast Master — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 15, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Naturalist, L3 Hardiness, L6 Improved Naturalist, L7 Spotter, L9 Improved Hardiness, L12 Master Naturalist, L13 Improved Spotter, L15 Toughness, L18 Master Hardiness, L19 Mobility, L21 Improved Toughness, L24 Master Spotter, L25 Weapon Proficiency: Blaster Rifle, L27 Weapon Focus: Blaster Rifle, L30 Conditioning.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Precise Shot, Point Blank Shot, Staggering Shot, Snap Shot, Rapid Fire, Covering Fire, Quick Attack, Sweep Attack; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Beast Handling, Survival, Botany, Xenology, Athletics, Awareness, Appraise, Archaeology, Demolitions, Repair, Science, Security, Slicing, Persuade, Streetwise, Alertness, Medicine, Mysticism, Scavenging, Intimidate, Swim, Acrobatics, Pilot, Sleight of Hand, Stealth. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Scoundrel — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 15, then MAIN's wide-first rest (90 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Blindside, L3 Close Combat, L6 Improved Blindside, L7 Mobility, L9 Improved Close Combat, L12 Master Blindside, L13 Cautious, L15 Master Close Combat, L18 Improved Cautious, L19 Elusive, L21 Master Cautious, L24 Improved Elusive, L25 Underworld Connections, L27 Nimble, L30 Master Elusive.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Snap Shot, Point Blank Shot, Sneak Attack, Quick Attack, Critical Strike, Precise Shot, Disarming Shot, Stealthy Shot; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Stealth, Sleight of Hand, Streetwise, Persuade, Security, Appraise, Acrobatics, Pilot, Beast Handling, Archaeology, Awareness, Botany, Demolitions, Repair, Science, Slicing, Xenology, Alertness, Athletics, Intimidate, Medicine, Mysticism, Scavenging, Survival, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Tech Specialist — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 11, then MAIN's wide-first rest (86 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Cybernetic Implantation, L2 Improvisation, L5 Advanced Cybernetic Implantation, L8 Improved Improvisation, L11 Gear Head, L14 Master Cybernetic Implantation, L17 Master Improvisation, L20 Adept Gear Head, L23 Cautious, L26 Master Gear Head, L29 Improved Cautious.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Covering Fire, Staggering Shot, Charged Shot, Overwatch, Disarming Shot, Spray, Point Blank Shot; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Repair, Slicing, Security, Science, Demolitions, Appraise, Medicine, Awareness, Stealth, Archaeology, Botany, Xenology, Acrobatics, Alertness, Athletics, Beast Handling, Intimidate, Mysticism, Persuade, Pilot, Scavenging, Sleight of Hand, Streetwise, Survival, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Sharpshooter — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 16, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Weapon Proficiency: Blaster Rifle, L2 Weapon Focus: Blaster Rifle, L3 Perceptive, L5 Spotter, L7 Weapon Specialization: Blaster Rifle, L9 Improved Perceptive, L11 Cautious, L13 Improved Spotter, L15 Master Perceptive, L17 Improved Cautious, L19 Master Spotter, L21 Toughness, L23 Master Cautious, L25 Mobility, L27 Improved Toughness, L29 Nimble.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Precise Shot, Snap Shot, Overwatch, Staggering Shot, Disarming Shot, Stealthy Shot, Charged Shot, Covering Fire; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Awareness, Alertness, Stealth, Athletics, Survival, Repair, Appraise, Archaeology, Botany, Demolitions, Science, Security, Slicing, Xenology, Medicine, Mysticism, Scavenging, Acrobatics, Pilot, Sleight of Hand, Intimidate, Swim, Beast Handling, Persuade, Streetwise. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Operative — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 16, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Cautious, L2 Gear Head, L3 Linguist, L5 Improved Cautious, L7 Adept Gear Head, L9 Cybernetic Implantation, L11 Master Cautious, L13 Master Gear Head, L15 Improvisation, L17 Advanced Cybernetic Implantation, L19 Improved Improvisation, L21 Nimble, L23 Master Improvisation, L25 Improved Nimble, L27 Master Cybernetic Implantation, L29 Master Nimble.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Stealthy Shot, Sneak Attack, Precise Shot, Snap Shot, Disarming Shot, Quick Attack, Staggering Shot, Critical Strike; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Stealth, Security, Slicing, Streetwise, Alertness, Awareness, Appraise, Archaeology, Botany, Demolitions, Repair, Science, Xenology, Acrobatics, Pilot, Sleight of Hand, Beast Handling, Persuade, Medicine, Mysticism, Scavenging, Survival, Athletics, Intimidate, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Shock Trooper — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 16, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Weapon Proficiency: Blaster Rifle, L2 Weapon Focus: Blaster Rifle, L3 Guarded, L5 Perceptive, L7 Weapon Specialization: Blaster Rifle, L9 Guarded Step, L11 Improved Perceptive, L13 Conditioning, L15 Spotter, L17 Improved Conditioning, L19 Master Perceptive, L21 Toughness, L23 Improved Spotter, L25 Master Conditioning, L27 Improved Toughness, L29 Master Spotter.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Covering Fire, Staggering Shot, Snap Shot, Rapid Fire, Guarding Stance, Overwatch, Precise Shot, Spray, Disarming Shot; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Alertness, Acrobatics, Athletics, Demolitions, Awareness, Intimidate, Swim, Appraise, Archaeology, Botany, Repair, Science, Security, Slicing, Xenology, Medicine, Mysticism, Scavenging, Survival, Pilot, Sleight of Hand, Stealth, Beast Handling, Persuade, Streetwise. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Blademaster — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 18, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Dueling, L3 Weapon Proficiency: Melee Weapons, L5 Weapon Focus: Melee Weapons, L6 Advanced Dueling, L8 Weapon Specialization: Melee Weapons, L10 Mobility, L11 Master Dueling, L13 Elusive, L15 Nimble, L16 Improved Elusive, L18 Guarded, L20 Improved Nimble, L21 Master Elusive, L23 Guarded Step, L25 Master Nimble, L26 Blindside, L28 Toughness, L30 Improved Blindside.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Quick Attack, Parry, Critical Strike, Flurry, Disarming Strike, Guarding Stance, Power Attack, Sweep Attack, Cleave; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Acrobatics, Athletics, Intimidate, Alertness, Awareness, Survival, Swim, Medicine, Mysticism, Scavenging, Pilot, Sleight of Hand, Stealth, Appraise, Archaeology, Botany, Demolitions, Repair, Science, Security, Slicing, Xenology, Beast Handling, Persuade, Streetwise. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Pirate — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 15, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Hustler, L3 Freetrader, L6 Weapon Proficiency: Blaster, L7 Weapon Focus: Blaster, L9 Two-Weapon Fighting, L12 Improved Hustler, L13 Improved Freetrader, L15 Advanced Two-Weapon Fighting, L18 Weapon Specialization: Blaster, L19 Master Hustler, L21 Hardiness, L24 Master Freetrader, L25 Master Two-Weapon Fighting, L27 Improved Hardiness, L30 Underworld Connections.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Rapid Fire, Point Blank Shot, Dual Strike, Quick Attack, Power Attack, Snap Shot, Cleave, Disarming Shot, Critical Strike; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Pilot, Intimidate, Streetwise, Athletics, Appraise, Scavenging, Alertness, Swim, Medicine, Mysticism, Survival, Acrobatics, Sleight of Hand, Stealth, Beast Handling, Persuade, Archaeology, Awareness, Botany, Demolitions, Repair, Science, Security, Slicing, Xenology. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Jedi Weaponmaster — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 16, then MAIN's wide-first rest (91 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Weapon Specialization: Lightsaber, L2 Advanced Jedi Defense, L3 Toughness, L5 Dueling, L7 Master Jedi Defense, L9 Improved Toughness, L11 Advanced Dueling, L13 Tenacity, L15 Master Toughness, L17 Master Dueling, L19 Improved Tenacity, L21 Regenerate Force Points, L23 Conditioning, L25 Master Tenacity, L27 Improved Conditioning, L29 Guarded.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Falling Avalanche, Shien Deflection, Hawk-Bat Swoop, Saber Swarm, Feint, Sarlacc Sweep, Vornskr's Ferocity, Staccato Assault, Disarming Slash, Wide Parry, Power Attack, Critical Strike; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Athletics, Acrobatics, Mysticism, Awareness, Alertness, Intimidate, Demolitions, Medicine, Persuade, Stealth, Repair, Security, Slicing, Swim, Scavenging, Survival, Pilot, Sleight of Hand, Appraise, Archaeology, Botany, Science, Xenology, Beast Handling, Streetwise. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Jedi Watchman — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 15, then MAIN's wide-first rest (95 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Stealth Run, L3 Perceptive, L6 Advanced Jedi Defense, L7 Improved Perceptive, L9 Cautious, L12 Master Jedi Defense, L13 Master Perceptive, L15 Improved Cautious, L18 Regenerate Force Points, L19 Conditioning, L21 Master Cautious, L24 Toughness, L25 Improved Conditioning, L27 Improved Toughness, L30 Mobility.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`; re-ranked by MAIN, ruling 4, the same day):** the ranked chains in this order: Deflecting Slash, Circle of Shelter, Guided Strike, Draw Closer, Wide Parry, Feint, Opening Guard, Disarming Slash, Stealthy Shot, Sneak Attack; then wide-first by tier; Saber Pierce, Contentious Opportunity at the bottom, as no usable pick on the normal spread. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Stealth, Security, Slicing, Streetwise, Awareness, Alertness, Persuade, Medicine, Demolitions, Repair, Appraise, Archaeology, Botany, Science, Xenology, Acrobatics, Pilot, Sleight of Hand, Beast Handling, Mysticism, Scavenging, Survival, Athletics, Intimidate, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Jedi Sage — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 11, then MAIN's wide-first rest (93 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Advanced Jedi Defense, L3 Master Jedi Defense, L6 Loremaster, L9 Empathy, L12 Advanced Loremaster, L15 Linguist, L18 Grand Loremaster, L21 Improved Empathy, L24 Conditioning, L27 Improved Linguist, L30 Master Empathy.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Guided Strike, Draw Closer, Deflecting Slash, Circle of Shelter, Wide Parry, Feint; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Mysticism, Archaeology, Science, Xenology, Persuade, Medicine, Repair, Awareness, Slicing, Stealth, Security, Demolitions, Appraise, Botany, Alertness, Scavenging, Survival, Beast Handling, Streetwise, Acrobatics, Athletics, Intimidate, Pilot, Sleight of Hand, Swim. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Sith Marauder — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 15, then MAIN's wide-first rest (91 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Two-Weapon Fighting, L3 Advanced Jedi Defense, L6 Advanced Two-Weapon Fighting, L7 Weapon Specialization: Lightsaber, L9 Toughness, L12 Master Two-Weapon Fighting, L13 Master Jedi Defense, L15 Tenacity, L18 Improved Toughness, L19 Improved Tenacity, L21 Regenerate Vitality Points, L24 Master Toughness, L25 Master Tenacity, L27 Blindside, L30 Improved Blindside.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** the ranked chains in this order: Vornskr's Ferocity, Staccato Assault, Hawk-Bat Swoop, Saber Swarm, Dual Strike, Falling Avalanche, Shien Deflection, Critical Strike, Feint, Sarlacc Sweep; then wide-first by tier. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Athletics, Intimidate, Acrobatics, Survival, Awareness, Alertness, Medicine, Demolitions, Persuade, Stealth, Repair, Security, Slicing, Swim, Mysticism, Scavenging, Pilot, Sleight of Hand, Appraise, Archaeology, Botany, Science, Xenology, Beast Handling, Streetwise. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Sith Battlemaster — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 18, then MAIN's wide-first rest (85 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Dueling, L3 Toughness, L5 Advanced Dueling, L6 Blindside, L8 Improved Toughness, L10 Master Dueling, L11 Tenacity, L13 Improved Blindside, L15 Master Toughness, L16 Spotter, L18 Improved Tenacity, L20 Master Blindside, L21 Guarded, L23 Improved Spotter, L25 Conditioning, L26 Master Tenacity, L28 Guarded Step, L30 Improved Conditioning.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`; re-ranked by MAIN, ruling 4, the same day):** the ranked chains in this order: Falling Avalanche, Hawk-Bat Swoop, Vornskr's Ferocity, Feint, Sarlacc Sweep, Disarming Slash, Opening Guard, Saber Swarm, Staccato Assault, Shien Deflection, Deflecting Slash, Power Attack, Critical Strike, Cleave; then wide-first by tier; Saber Pierce at the bottom, as no usable pick on the normal spread. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Intimidate, Persuade, Athletics, Mysticism, Alertness, Awareness, Swim, Medicine, Scavenging, Survival, Beast Handling, Streetwise, Appraise, Archaeology, Botany, Demolitions, Repair, Science, Security, Slicing, Xenology, Acrobatics, Pilot, Sleight of Hand, Stealth. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

#### Sith Sorcerer — RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`)

- **Feats, RULED:** MAIN's opening of 11, then MAIN's wide-first rest (93 entries). A single-class walk (MAIN's, an example, not a schedule): L1 Advanced Jedi Defense, L3 Master Jedi Defense, L6 Linguist, L9 Hustler, L12 Loremaster, L15 Improved Hustler, L18 Advanced Loremaster, L21 Conditioning, L24 Master Hustler, L27 Improved Conditioning, L30 Grand Loremaster.
- **Attacks, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`; re-ranked by MAIN, ruling 4, the same day):** the ranked chains in this order: Vornskr's Ferocity, Staccato Assault, Feint, Sarlacc Sweep, Wide Parry, Disarming Slash, Opening Guard, Hawk-Bat Swoop; then wide-first by tier; Guided Strike, Draw Closer at the bottom, as no usable pick on the normal spread. An entry not yet usable (its ability, trait, form or chain cap) is passed over until it is.
- **Skills, RULED (owner, by delegation to MAIN, 2027-01-01, `PT-2752`):** every character skill, K2's method: Mysticism, Archaeology, Science, Intimidate, Persuade, Xenology, Repair, Medicine, Awareness, Slicing, Stealth, Security, Demolitions, Appraise, Botany, Alertness, Scavenging, Survival, Athletics, Swim, Beast Handling, Streetwise, Acrobatics, Pilot, Sleight of Hand. Cross-class costs 2; an odd point left over is saved and carries to the next level.
- **Attributes, attribute order, powers and forms:** as drafted, RULED with the class.

## 4. What the 1–30 walks show (the coverage bed, 2027-01-01, `PT-2752`)

These are findings for MAIN and the owner, not rulings. The bed walks every class single-class from 1 to 30, 8s and normal, light and dark.

- **Feats.** Every base class takes its opening in order. Every prestige class takes its opening in order once the feats it holds on entry are set aside, except the Jedi Sage and Sith Sorcerer: Master Jedi Defense needs character level 8, so it is passed at class level 1 (character 7) and taken at class level 3. A prestige class entered at 7 reaches only part of its opening by 30 (the Scoundrel 12 of 15, the Commando 14 of 16).
- **Attacks: the chain cap.** The Soldier (15 ranked chains, cap 14) never enters Overwatch, the Smuggler (9, cap 8) never Rapid Fire, the Marksman (15, cap 14) never Parry. Prestige classes walked from the Soldier reach the cap too: the Commando, Officer, Shock Trooper and Sharpshooter (Disarming Shot), the Shadow Hunter (Sneak Attack, Stealthy Shot, Parry), the Scoundrel (Sneak Attack, Disarming Shot, Stealthy Shot), the Blademaster (Flurry, Disarming Strike) and the Pirate (Snap Shot, Disarming Shot).
- **Attacks: abilities, traits and forms.** MAIN re-ranked five of these (ruling 4, 2027-01-01): the Sorcerer's Guided Strike and Draw Closer, the Watchman's Saber Pierce and Contentious Opportunity, the Battlemaster's Saber Pierce, the Machinist's Power Attack and the Treasure Hunter's Sweep Attack go to the bottom of their lists; on the re-run walk the Sorcerer enters Wide Parry at 7 (was 11), the Watchman's picks change from 16 on, and the other three walks are unchanged. The moved chains still never come. Passed for good on the normal spread, before ruling 4: the Machinist's Power Attack and the Treasure Hunter's Sweep Attack (Str 12); the Medic's Snap Shot (Dex 12), Disarming Shot and Overwatch (Dex 13); the Scout's Stealthy Shot (Stealth 6 is never reached); the Brawler's Pounce and Claw (Cathar) and Echani Strike (trait); the Watchman's Saber Pierce and Contentious Opportunity and the Battlemaster's Saber Pierce (Form II); the Sorcerer's Guided Strike and Draw Closer (Form VI). A Force class's form-gated chains come when its forms do.
- **The Agent.** Stealth reaches 6 at 14, 12 at 18 and 18 at 21 (Stealth is ninth in his skills). On 8s his Stealth stays 0 through 30 (his skill points run out before his ninth skill), so Stealthy Shot never comes; Snap Shot needs Dex 12, Disarming Shot and Overwatch Dex 13, so all five of his level-1 picks differ from the normal spread's.
- **Attack picks after 20** (MAIN Ruling A, 2027-01-01): every rated class reads CLASS-ATTACKS-01 §3's per-level table for 21–30. No class stops for a gap in the schedule; the only late stops are droids with nothing left to buy (Astromech and Remote from 23, Battle and Assassin at 30).
- **Level 1.** Combat-rate classes take 6 attack picks at level 1, the others 5.
