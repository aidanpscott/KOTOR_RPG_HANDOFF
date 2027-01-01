# FEAT-SCHEDULE-01 — Feats per Level

**Source: `featgain.2da`, KOTOR 2, rows 1–30.** `source_system: kotor_game`.

**All fifteen classes. `_bon` is zero on every row for every class in both games** — **bonus feats are granted through `feat.2da`'s `_granted` schedule, not here.**

> **⚠ The level-20 verification line was removed. It asserted Guardian 11 four lines below a table saying 14, and it predated `PT-77` and `PT-84`.** **Re-derive rather than trusting a stated reconciliation. `PT-86`.**

**⚠ This document is the authority on feat counts, and the ceiling is level 30, not 20.** **Owner decision.** **Any document quoting a twenty-level figure is quoting a stopping point rather than a maximum.**

| Class | L20 | **L30** | | Class | L20 | **L30** |
|---|---|---|---|---|---|---|
| **Soldier** | 18 | **23** | | Weaponmaster | 11 | **16** |
| **Scout** | 11 | **16** | | Jedi Master | 7 | **11** |
| **Smuggler** | 8 | **11** | | Watchman | 10 | **15** |
| **Guardian** | 13 | **20** | | Marauder *(K2's own class; ours, the Sith Marauder, differs: 10/15, Totals below; noted 2027-01-01, PT-2752)* | 11 | **16** |
| **Consular** | 7 | **11** | | Sith Lord | 7 | **11** |
| **Sentinel** | 10 | **15** | | Assassin *(K2's own class; ours, the Sith Assassin, differs: 10/15, left column and Totals below; noted 2027-01-01, PT-2752)* | 7 | **10** |
| **Marksman** | 12 | **18** | | **Machinist** | 8 | **11** |
| **Engineer** | 10 | **16** | | **Bounty Hunter** | 13 | **16** |
| **Sith Warrior** | 13 | **20** | | | | |
| **Sith Assassin** | 10 | **15** | | | | |
| **Sith Inquisitor** | 7 | **11** | | | | |
| **Sith Battlemaster** | 12 | **18** | | | | |
| **Agent** | 10 | **15** | | | | |
| **Treasure Hunter** | 11 | **16** | | | | |
| **Medic** | 8 | **11** | | | | |
| **Brawler** | 14 | **18** | | | | |
| **Duelist** | 10 | **15** | | **Tech Specialist** *(prestige; ⚠ corrected 7 to 8, MAIN, 2027-01-01, PT-2752, ruling B: K2 k2_featgain.2da tec_reg (feats at 1, 2, 5, 8 … 29), this document's level table and feat_levels all give 8 by 20 and 11 by 30; the 7 of 2026-08-24, PT-140, was an error)* | 8 | **11** |
| | | | | **Smuggler** | 8 | **11** |

> **⚠ THREE L20 CELLS CORRECTED — MAIN, 2026-12-31 (`PT-2752`, "the at-20 disagreement": the latest ruling wins).** The Bounty Hunter's 11, the Medic's 7 and the Brawler's 12 (set 2026-08-23 under `PT-68` and 2026-08-24 under `PT-140`) are now 13, 8 and 14: CLASSES-STANDARD-PHB's progression tables, drafted later on 2026-08-24, give those counts; `feat_levels` is read from them (`PT-2752`, TEST 191 gap 5, 2026-10-22); and the owner's ruling of 2026-12-31 (the missing feat levels) kept that documented 1–20. The L30 totals were never in question.

> **The Soldier's 23 is the ceiling. The Assassin's 10 is the floor.**

**⚠ K1 differs.** **Rows 1–20 are not identical between the games.** **K1 gives the Guardian 9 and the Sentinel 7**; K2 raised both. **Everything below is K2's.**

---

## Prestige classes read from their own class level

> **Every prestige column has a 1 at row 1.** **`jwm`, `jma`, `jwa`, `sma`, `sld`, `sas`, and `tec` all grant a feat immediately, with no empty leading rows.**

**So a Weaponmaster's schedule is counted from Weaponmaster level 1, not from character level.** **A character who enters at level 15 begins the column from the top.**

**That was an open question with nothing in the corpus recording it either way. Closed.**

---

## The table

**Bold marks a level where a feat is gained. The number is the running total.**

| Lv | Soldier | Scout | Smuggler | Guardian | Consular | Sentinel | Marksman | Engineer | Tech Spec | Weaponmstr | Jedi Master | Watchman | Marauder | Sith Lord | Assassin | Sith Warrior | Sith Assassin | Sith Inquisitor | Sith Battlemaster |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** | **1** |
| **2** | **2** | **2** | **2** | **1** | 1 | 1 | 1 | 1 | **2** | **2** | 1 | 1 | **2** | 1 | 1 | **1** | 1 | 1 | 1 |
| **3** | **3** | **3** | 2 | **2** | **2** | **2** | **2** | **2** | 2 | **3** | **2** | **2** | **3** | **2** | 1 | **2** | **2** | **2** | **2** |
| **4** | **4** | 3 | 2 | 3 | 2 | 2 | 2 | 2 | 2 | 3 | 2 | 2 | 3 | 2 | **2** | 3 | 2 | 2 | 2 |
| **5** | **5** | **4** | **3** | **3** | 2 | 2 | 3 | **3** | **3** | **4** | 2 | 2 | **4** | 2 | 2 | **3** | 2 | 2 | 3 |
| **6** | **6** | 4 | 3 | 4 | **3** | **3** | **4** | **4** | 3 | 4 | **3** | **3** | 4 | **3** | 2 | 4 | **3** | **3** | **4** |
| **7** | **7** | **5** | 3 | **5** | 3 | **4** | 4 | 4 | 3 | **5** | 3 | **4** | **5** | 3 | **3** | **5** | **4** | 3 | 4 |
| **8** | **8** | 5 | **4** | 5 | 3 | 4 | 5 | 4 | **4** | 5 | 3 | 4 | 5 | 3 | 3 | 5 | 4 | 3 | 5 |
| **9** | **9** | **6** | 4 | **6** | **4** | **5** | **5** | **5** | 4 | **6** | **4** | **5** | **6** | **4** | 3 | **6** | **5** | **4** | **5** |
| **10** | **10** | 6 | 4 | 7 | 4 | 5 | 6 | 5 | 4 | 6 | 4 | 5 | 6 | 4 | **4** | 7 | 5 | 4 | 6 |
| **11** | **11** | **7** | **5** | **7** | 4 | 5 | 7 | **6** | **5** | **7** | 4 | 5 | **7** | 4 | 4 | **7** | 5 | 4 | 7 |
| **12** | **12** | 7 | 5 | 8 | **5** | **6** | **7** | **7** | 5 | 7 | **5** | **6** | 7 | **5** | 4 | 8 | **6** | **5** | **7** |
| **13** | **13** | **8** | 5 | **9** | 5 | **7** | 8 | 7 | 5 | **8** | 5 | **7** | **8** | 5 | **5** | **9** | **7** | 5 | 8 |
| **14** | **14** | 8 | **6** | 9 | 5 | 7 | 8 | 7 | **6** | 8 | 5 | 7 | 8 | 5 | 5 | 9 | 7 | 5 | 8 |
| **15** | **15** | **9** | 6 | **10** | **6** | **8** | **9** | **8** | 6 | **9** | **6** | **8** | **9** | **6** | 5 | **10** | **8** | **6** | **9** |
| **16** | **16** | 9 | 6 | 11 | 6 | 8 | 10 | 8 | 6 | 9 | 6 | 8 | 9 | 6 | **6** | 11 | 8 | 6 | 10 |
| **17** | 16 | **10** | **7** | **11** | 6 | 8 | 10 | **9** | **7** | **10** | 6 | 8 | **10** | 6 | 6 | **11** | 8 | 6 | 10 |
| **18** | **17** | 10 | 7 | 12 | **7** | **9** | **11** | **10** | 7 | 10 | **7** | **9** | 10 | **7** | 6 | 12 | **9** | **7** | **11** |
| **19** | 17 | **11** | 7 | **13** | 7 | **10** | 11 | 10 | 7 | **11** | 7 | **10** | **11** | 7 | **7** | **13** | **10** | 7 | 11 |
| **20** | **18** | 11 | **8** | 13 | 7 | 10 | 12 | 10 | **8** | 11 | 7 | 10 | 11 | 7 | 7 | 13 | 10 | 7 | 12 |
| **21** | 18 | **12** | 8 | **14** | **8** | **11** | **13** | **11** | 8 | **12** | **8** | **11** | **12** | **8** | 7 | **14** | **11** | **8** | **13** |
| **22** | **19** | 12 | 8 | 15 | 8 | 11 | 13 | 11 | 8 | 12 | 8 | 11 | 12 | 8 | **8** | 15 | 11 | 8 | 13 |
| **23** | 19 | **13** | **9** | **15** | 8 | 11 | 14 | **12** | **9** | **13** | 8 | 11 | **13** | 8 | 8 | **15** | 11 | 8 | 14 |
| **24** | **20** | 13 | 9 | 16 | **9** | **12** | **14** | **13** | 9 | 13 | **9** | **12** | 13 | **9** | 8 | 16 | **12** | **9** | **14** |
| **25** | 20 | **14** | 9 | **17** | 9 | **13** | 15 | 13 | 9 | **14** | 9 | **13** | **14** | 9 | **9** | **17** | **13** | 9 | 15 |
| **26** | **21** | 14 | **10** | 17 | 9 | 13 | 16 | 13 | **10** | 14 | 9 | 13 | 14 | 9 | 9 | 17 | 13 | 9 | 16 |
| **27** | 21 | **15** | 10 | **18** | **10** | **14** | **16** | **14** | 10 | **15** | **10** | **14** | **15** | **10** | 9 | **18** | **14** | **10** | **16** |
| **28** | **22** | 15 | 10 | 19 | 10 | 14 | 17 | 14 | 10 | 15 | 10 | 14 | 15 | 10 | **10** | 19 | 14 | 10 | 17 |
| **29** | 22 | **16** | **11** | **19** | 10 | 14 | 17 | **15** | **11** | **16** | 10 | 14 | **16** | 10 | 10 | **19** | 14 | 10 | 17 |
| **30** | **23** | 16 | 11 | 20 | **11** | **15** | **18** | **16** | 11 | 16 | **11** | **15** | 16 | **11** | 10 | 20 | **15** | **11** | **18** |

---

## Four more columns, authored rather than read — `PT-2490`, `PT-2553`, `PT-2560`, `PT-2577`

**Sith Warrior, Sith Assassin, Sith Inquisitor and Sith Battlemaster carry no column in the real K2 table above them, and never will** — the first three are this project's own base-class roster (`CLASS-ROSTER-01 §2`), not playable classes in the source game at all, and the fourth is `CLASS-ROSTER-01`'s own renamed prestige slot (`§4`: *"Sith Harbinger renamed Sith Battlemaster"*), not a straight rename of any real K2 class either. Each column is derived rather than invented outright:

    Sith Inquisitor    an EXACT mirror of Jedi Consular's own real cadence —
                        same rate (Specialist), same hit die (d6), and the
                        totals already matched (7/11), so no construction
                        was needed at all.
    Sith Warrior        an EXACT mirror of Jedi Guardian's own real cadence
                        — same rate (Combat), same hit die (d10). Level for
                        level, identical to Guardian's own column above,
                        landing at 13/20.
    Sith Assassin       an EXACT mirror of Jedi Sentinel's own real cadence
                        — same rate (Middle), same hit die (d8). Level for
                        level, identical to Sentinel's own column above,
                        landing at 10/15.

**⚠⚠⚠ CORRECTED AT `PT-2577`.** All three base Sith classes were re-verified directly against the shelf's own `classes.toml` and confirmed to genuinely mirror their Jedi counterpart's `rate` and hit die — but two of the three, Warrior and Assassin, did not actually mirror the FEAT SCHEDULE itself: earlier versions of this section built each from a phase-shifted or sparser variant of its Jedi sibling's cadence, calibrated to land on a total (14/20, 8/12) that a now-superseded summary table had separately declared, rather than copying the real cadence directly the way Inquisitor's column already did. **The standing principle is that base Sith classes mirror their Jedi counterparts** — Aaron restated it directly rather than leaving it implicit — so the calibrated totals were the error, not the mirror. Both columns are now literal copies of their Jedi sibling's own real featgain.2da-derived cadence, exactly as Inquisitor's always was.

### Sith Battlemaster — the fourth, and genuinely different in kind

**No ruled total existed anywhere to calibrate against, unlike the other three — the real open question `PT-2560` named.** Two candidate real-data mirrors were checked and one was ruled out by measurement rather than assumed:

**⚠ RULED OUT: K2's own real prestige `Assassin` column.** `CLASS-ROSTER-01 §4` traces Battlemaster's NAME to `Sith Harbinger`, and the real featgain.2da `Assassin` column (`d8`, three-quarters BAB per `k2_classes.2da`) sat unrouted after `PT-2551`'s asset sweep — a tempting fit by elimination (five of K2's six real prestige names already map 1:1 onto this project's roster; Assassin is the one left over). **Checked directly against `classes.json` rather than assumed: Battlemaster's own authored stat block is `d10`, full BAB, Combat rate — the real Assassin's `d8`, three-quarters BAB profile does not match at all.** The naming lineage and the mechanical shape point two different directions; the mechanical shape is what a feat schedule has to agree with.

**⚠ USED INSTEAD: Sith Battlemaster's own true mechanical twins, already in this table.** `d10`, full BAB, Combat rate is EXACTLY Jedi Weaponmaster's and Sith Marauder's own shape (`classes.json`: both `d10`) — and this document already states, in its own words, that classes of this shape share one cadence: *"Weaponmaster and Marauder run the Guardian's rhythm"* (`§ Eight schedules`). Sith Battlemaster gets that same real, already-extracted K2 cadence exactly — `[1, 2, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23, 25, 27, 29]`, 11/16 — not phase-shifted or otherwise altered, because nothing about its profile differs from the two classes that already carry it.

> **⚠⚠ SUPERSEDED (owner, 2026-10-23, `PT-2752`): the Battlemaster runs the Marksman's 18 by the prestige rhythm rule below. The premise above did not hold on the shelf: the Battlemaster is `full` BAB, the Weaponmaster `three-quarters`.** **Its column in `## The table` carries the Marksman's values (MAIN, `PT-2752`, 2026-11-07).**

---

## Eight schedules, fifteen classes

**Most classes share a cadence exactly.**

| Schedule | Classes | Feats by 30 |
|---|---|---|
| **1, 2, 3, then every odd** | **Scout · Guardian · Weaponmaster · Marauder** | **16** |
| **Every level to 16, then every other** | **Soldier** | **23** |
| **1, 3, 6, 7, 9, 12, 13, 15, 18, 19…** | **Sentinel · Watchman** | **15** |
| **1, 3, 5, 6, 9, 11, 12, 15, 17, 18…** | **Engineer** | **16** |
| **1, 3, then every third** | **Consular · Jedi Master · Sith Lord** | **11** |
| **1, 3, 5, 6, 8, 10, 11, 13, 15, 16…** | **Marksman** | **18** |
| **1, 2, then every third** | **Smuggler · Machinist · ⚠ Saboteur** | **11** |
| **Every third from 1** | **Sith Assassin** | **10** |

> **The prestige classes inherit their base class's rhythm.** **Weaponmaster and Marauder run the Guardian's. Jedi Master and Sith Lord run the Consular's.** **A character who prestiges does not change how often they gain feats.**

**Two exceptions.** **The Watchman matches the Sentinel — its own base class — which is consistent.** **The Assassin does not match anything**: a flat feat every three levels from 1, and **the only class in either game with a perfectly regular cadence.**


#### ⚠⚠ PRESTIGE FEAT RHYTHM, AS DATA — owner ruling, 2026-10-23 (`PT-2752`), the latest decision

**One rule: a class whose feats are written only as a total takes the rhythm of the base-class column with the same total** — 15 is the Sentinel's, 16 is `1, 2, 3, then every odd` (the Scout's, which the Force prestige classes already run), 18 is the Marksman's. **A class documented in part keeps its documented levels and takes the rhythm after them** (`after 20`). The totals are `PT-644`'s (set to each class's rate peers, `audit_bands.py`). **The Sith Marauder runs the Sentinel's 15 (it continues the Sith Assassin, which mirrors the Sentinel — `PT-216`) and the Sith Battlemaster the Marksman's 18 (`PT-216`'s Combat-rate total), superseding `PT-2560`'s 16, whose premise — the same die, BAB and rate as the Weaponmaster — was wrong on BAB and rate.** Read by `extract_classes.py`; a rhythm column whose length is not its total is refused. **⚠⚠ THE MISSING FEAT LEVELS — OWNER RULING, 2026-12-31 (`PT-2752`, delegated to MAIN).** Five base classes were documented to 20 and then only as totals at 25 and 30, so a character was offered fewer feats than his class table promised (Bounty Hunter 15 of 16, Brawler 16 of 18, Duelist 12 of 15, Treasure Hunter 13 of 16, Medic 10 of 11). Each keeps its documented 1–20 and takes, after 20, the levels named below (`after 20 at …`): the Duelist the Sentinel's, the Treasure Hunter the Scout's and the Medic the Smuggler's ("1, 2, then every third"), which their 1–20 already are; the Bounty Hunter and the Brawler, whom no base rhythm fits, theirs spaced evenly in the open stretches. Each matches its class table's totals at 25 and 30.

```
rhythm 15: jedi_sentinel
rhythm 16: scout
rhythm 18: marksman
agent: 15 after 20
pirate: 15 after 20
bounty_hunter: 16 after 20 at 25, 28, 30
brawler: 18 after 20 at 22, 25, 28, 30
duelist: 15 after 20 at 21, 24, 25, 27, 30
treasure_hunter: 16 after 20 at 21, 23, 25, 27, 29
medic: 11 after 20 at 23, 26, 29
sith_marauder: 15
sith_battlemaster: 18
commando: 18
juggernaut: 18
blademaster: 18
gunslinger: 16
sharpshooter: 16
operative: 16
shadow_hunter: 16
officer: 16
shock_trooper: 16
beast_master: 15
droid_master: 15
scoundrel: 15
```

---

## Totals

| Class | at 20 | **at 30** |
|---|---|---|
| **Soldier** | 18 | **23** |
| **Scout** | 11 | **16** |
| **Smuggler** | 8 | **11** |
| **Guardian** | **13** | **20** | **⚠ CORRECTED — `PT-2589`. Was `11`/`16`, stale against the re-derived verification figure `## The table` (above, line 16) already carries — this row never inherited it.** |
| **Consular** | 7 | **11** |
| **Sentinel** | 10 | **15** |
| **Marksman** | 12 | **18** |
| **Engineer** | 10 | **16** |
| **Tech Spec** *(8 confirmed, MAIN, 2027-01-01, PT-2752, ruling B: K2 k2_featgain.2da tec_reg, the level table and feat_levels give 8 by 20)* | 8 | **11** |
| **Weaponmstr** | 11 | **16** |
| **Jedi Sage** | 7 | **11** | **⚠ was `Jedi Master`; the class was cut and the line moved — `PT-215`** |
| **Watchman** | 10 | **15** |
| **Marauder** | 11 | **16** | **K2's own column. ⚠ Our Sith Marauder runs the Sentinel's 15 (owner, 2026-10-23, `PT-216`): see PRESTIGE FEAT RHYTHM, AS DATA** |
| **Sith Sorcerer** | 7 | **11** | **⚠ was `Sith Lord` — `PT-215`** |
| **Assassin** | 7 | **10** | **K2's own real prestige class — not `Sith Assassin`, in the table below, which is ours.** |

**⚠⚠ ADDED — `PT-2589`. This project's own four Sith classes, mirroring their Jedi counterparts — real source-game classes above are not.** None of the fifteen K1/K2 classes this table otherwise lists are ours; **Sith Warrior, Sith Inquisitor, Sith Assassin and Sith Battlemaster are**, and they were never added here when they were authored, which is the gap this closes. Figures from `## The table` (above, lines 21–24), which already carried them correctly — only this summary had fallen behind.

| Class *(ours)* | at 20 | **at 30** |
|---|---|---|
| **Sith Warrior** | 13 | **20** | **mirrors Guardian — `PT-2577`, `PT-2578`** |
| **Sith Inquisitor** | 7 | **11** | **mirrors Consular** |
| **Sith Assassin** | 10 | **15** | **mirrors Sentinel — `PT-2577`, `PT-2578`. Not `Assassin`, above: K2's own real prestige class differs (7/10).** |
| **Sith Battlemaster** | ~~11~~ **12** | ~~16~~ **18** | ~~mirrors Weaponmaster — `PT-2560`, `PT-2572`~~ **⚠ the Marksman's 18 (owner, 2026-10-23, `PT-216`): see PRESTIGE FEAT RHYTHM, AS DATA** |

> **The Soldier gets more than twice the Consular at every level** — **23 against 11 by level 30.** **No Force powers, fewest skill points, feats instead.**

---

## What this settles about our own schedules

**`ATTACKS-01 §11.6` provisionally assigned Soldier and Guardian to the Combat attack rate, Scout and Sentinel to Middle, Smuggler and Consular to Specialist.**

**K2's feat table mostly agrees and corrects one thing.**

**The Guardian is not a middling feat class.** **K1's 9 read that way; K2's 11 puts it level with the Scout and Weaponmaster.** **Our top-rate assignment is right.**

**⚠ But the Scout is on the same schedule as the Guardian — 16 feats by 30 — while our attack rates put it a tier below.** **And the Sentinel at 15 sits just under both.**

> **The source groups Scout, Guardian, Weaponmaster, and Marauder as one class of character. Our attack schedule splits them across two rates.**

**⚠ And the Machinist runs the Smuggler's schedule exactly** — 11 feats — **where `SKILLS-01` gives it 6 base skill points against the Smuggler's 8.** **A different skill class, an identical feat class.**

**All of it belongs to the class workstream. Recorded here so it is not rediscovered.**
