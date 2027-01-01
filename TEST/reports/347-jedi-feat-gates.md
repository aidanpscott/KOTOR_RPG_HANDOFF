# TEST 347: the new Jedi feats and their level gates, by hand (app 75d2e51)

Real game on my Xvfb `:2`. App 75d2e51 and Shelf 7b25665: both checked before the start, both equal to origin and to the order. This report is text only. Frames, logs, saves and scripts are in MAIN_WORK `e00034cf`, `media/screens/test-347/75d2e51/`. Frame names are in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366; creation frames begin with d (1920) or m (1366).

Received since my last report: 1. TEST 346 ACCEPTED, with rulings and a HOLD (logged at `279eb65`). 2. TEST 347 GO (logged at `cb9ef2b`).

**Result: every gate works as ordered, at 1920 and 1366. 320 readings, 0 differ from what is expected. One defect, found beside the order: entering Jedi Weaponmaster lists Weapon Focus: Lightsaber twice on the character sheet.**

## How it was read

The Feats page also draws tiers a character cannot take yet, in red. So "offered" means that Add Feat lights when that square is picked. At every level I clicked every row's square and read its name, then read each tier of the Jedi chains. No Auto and no Recommended. Expected values come from the order, not from the rule files.

"At every level" has a limit: a class has a Feats page only at its feat levels. The Guardian's are 1, 3, 4, 6, 7, 9. The Sentinel's are 1, 3, 6. The Soldier has one at each level. I added three runs so that no gate went untested:

- The Sentinel went to 6, not 4. At 4 there is no Feats page, so stopping there would not have tried the level 4 gate on Weapon Specialization.
- A second Guardian (B) took neither Weapon Focus nor Empathy, to test "only once held".
- The first Guardian (A) also took Weaponmaster at 7 and 8 from her level 6 save. That class has a Feats page at 8, so Master Jedi Defense could be seen at exactly 8.

## Steps

| Step | 1920 | 1366 |
|---|---|---|
| 1 Guardian to 9, the gates | PASS | PASS |
| 1 Weaponmaster at 6 | PASS, allowed | PASS, allowed |
| 2 Grants | PASS | PASS |
| 3 Sentinel | PASS (to 6) | PASS (to 6) |
| 4 Soldier to 4 | PASS, Empathy offered | PASS, Empathy offered |
| 5 Table | below | the same |

**Step 1, the gates.** Guardian A took Weapon Focus: Lightsaber at 1, Empathy at 3, Advanced Jedi Defense at 4, Weapon Specialization: Lightsaber at 6, Regenerate Force Points at 7 and Master Jedi Defense at 9. Guardian B, without Focus and Empathy, was never offered Weapon Specialization or Improved Empathy, up to 7. Master Jedi Defense was closed at 6 and 7 with Advanced held, open at 8 (as Weaponmaster) and open at 9.

**Step 1, Weaponmaster.** With six Guardian levels and Weapon Focus held, the class can be picked for level 7. Its row is teal, the pane shows no prerequisites, and OK is lit. OK opens the level-up hub headed "Jedi Weaponmaster, Level 7" (GH1-l7-probe, GH1-l7-probe-hub, GW2-l7-probe). Alignment was Neutral (50). The two refusals, each with OK greyed:

| Case | The Class page says |
|---|---|
| Guardian A, five Guardian levels | "Prerequisites: Any Force base class 6" (GH1-l6-probe, GW2-l6-probe) |
| Guardian B, six levels, no Weapon Focus | "Prerequisites: Weapon Focus: Lightsaber" (BR1-l7-probe, BR2-l7-probe) |

**Step 2.** The character sheet, Character Info tab, under "Feats". At level 1 it reads "Jedi Sense, granted" (GW1-s1-i, GW2-s1-i). At level 2 it also reads "Force Sensitive, granted" (GW1-s2-i, GW2-s2-i). The level 2 hub opens with a box that names Force Sensitive (GW1-l2-hub-box). On the Feats grid both are drawn as held.

**Step 3.** Weapon Focus: Lightsaber is offered to the Sentinel at 1. Weapon Specialization: Lightsaber is not offered at 1, 3 or 6, and she held Focus from 1 on (SN1-l6-f-weapon_specialization_lightsaber). Its square is on the grid, red.

**Step 4.** The Soldier's grid has no row for lightsaber proficiency, Focus or Specialization, and none for Jedi Defense, at 1, 2, 3 or 4. Empathy is offered from 1. He bought it at 2, and bought Improved Empathy at 4, where it opens.

## Defect

**Weapon Focus: Lightsaber is listed twice after entering Jedi Weaponmaster.** The sheet reads "Weapon Focus: Lightsaber, chosen" and, further down, "Weapon Focus: Lightsaber, granted" (WM1-w-i3, WM2-w-i3). The save holds both records. The class requires the feat and also grants it, so this meets every Weaponmaster. The box at entry also announces it as new (WM1-w7-feats-box). From reading `_focusOf`, the +1 attack is counted once; I did not fight to prove it. Jedi Watchman and Sith Marauder grant the same feat, so a character who already bought it should see the same. Not played.

## Observation

**The class reason is missing from "Prerequisites".** When only the class bars a feat, the lines name things the character already has. The Sentinel at 6 reads "Weapon Focus: Lightsaber, Character Level 4" for Specialization and meets both. The Soldier at 4 reads "Character Level 4" for Stealth Run (SO1-l4-f-stealth_run). At 1, both Finesse feats read "None" for him and are red. The allowed classes are named only in the description ("Open to the Jedi Guardian, ..."). The Soldier's grid also draws Regenerate Force Points, Stealth Run and both Finesse feats in red, while the lightsaber and Jedi Defense rows are left out.

**The rules moved while I tested.** The heads are now app a07eaa2 and Shelf d5b7e6d. MAIN_WORK `c1ac47b2` opens Stealth Run and Finesse: Melee Weapons to the Soldier, and both to other classes too. So the Soldier's Stealth Run row below holds for 7b25665 only. The app changed in one test file alone, so the defect above should still be there. I have not played the new heads.

## Step 5: every reading

The same at both sizes. "Held" means already taken, so not offered again. As a Weaponmaster, Guardian A is not offered Improved Empathy or Stealth Run: that class is not in either feat's own "Open to" line.

| Character | Level | Feat | Offered | Expected |
|---|---|---|---|---|
| Guardian A | 1 | Weapon Focus: Lightsaber | yes | yes |
| Guardian A | 1 | Weapon Specialization: Lightsaber | no | no |
| Guardian A | 1 | Advanced Jedi Defense | no | no |
| Guardian A | 1 | Master Jedi Defense | no | no |
| Guardian A | 1 | Regenerate Force Points | no | no |
| Guardian A | 1 | Empathy | yes | yes |
| Guardian A | 1 | Improved Empathy | no | no |
| Guardian A | 1 | Stealth Run | no | no |
| Guardian A | 3 | Weapon Focus: Lightsaber | held | held |
| Guardian A | 3 | Weapon Specialization: Lightsaber | no | no |
| Guardian A | 3 | Advanced Jedi Defense | no | no |
| Guardian A | 3 | Master Jedi Defense | no | no |
| Guardian A | 3 | Regenerate Force Points | no | no |
| Guardian A | 3 | Empathy | yes | yes |
| Guardian A | 3 | Improved Empathy | no | no |
| Guardian A | 3 | Stealth Run | no | no |
| Guardian A | 4 | Weapon Focus: Lightsaber | held | held |
| Guardian A | 4 | Weapon Specialization: Lightsaber | yes | yes |
| Guardian A | 4 | Advanced Jedi Defense | yes | yes |
| Guardian A | 4 | Master Jedi Defense | no | no |
| Guardian A | 4 | Regenerate Force Points | yes | yes |
| Guardian A | 4 | Empathy | held | held |
| Guardian A | 4 | Improved Empathy | yes | yes |
| Guardian A | 4 | Stealth Run | yes | yes |
| Guardian A | 6 | Weapon Focus: Lightsaber | held | held |
| Guardian A | 6 | Weapon Specialization: Lightsaber | yes | yes |
| Guardian A | 6 | Advanced Jedi Defense | held | held |
| Guardian A | 6 | Master Jedi Defense | no | no |
| Guardian A | 6 | Regenerate Force Points | yes | yes |
| Guardian A | 6 | Empathy | held | held |
| Guardian A | 6 | Improved Empathy | yes | yes |
| Guardian A | 6 | Stealth Run | yes | yes |
| Guardian A | 7 | Weapon Focus: Lightsaber | held | held |
| Guardian A | 7 | Weapon Specialization: Lightsaber | held | held |
| Guardian A | 7 | Advanced Jedi Defense | held | held |
| Guardian A | 7 | Master Jedi Defense | no | no |
| Guardian A | 7 | Regenerate Force Points | yes | yes |
| Guardian A | 7 | Empathy | held | held |
| Guardian A | 7 | Improved Empathy | yes | yes |
| Guardian A | 7 | Stealth Run | yes | yes |
| Guardian A | 9 | Weapon Focus: Lightsaber | held | held |
| Guardian A | 9 | Weapon Specialization: Lightsaber | held | held |
| Guardian A | 9 | Advanced Jedi Defense | held | held |
| Guardian A | 9 | Master Jedi Defense | yes | yes |
| Guardian A | 9 | Regenerate Force Points | held | held |
| Guardian A | 9 | Empathy | held | held |
| Guardian A | 9 | Improved Empathy | yes | yes |
| Guardian A | 9 | Stealth Run | yes | yes |
| Guardian B | 1 | Weapon Focus: Lightsaber | yes | yes |
| Guardian B | 1 | Weapon Specialization: Lightsaber | no | no |
| Guardian B | 1 | Advanced Jedi Defense | no | no |
| Guardian B | 1 | Master Jedi Defense | no | no |
| Guardian B | 1 | Regenerate Force Points | no | no |
| Guardian B | 1 | Empathy | yes | yes |
| Guardian B | 1 | Improved Empathy | no | no |
| Guardian B | 1 | Stealth Run | no | no |
| Guardian B | 3 | Weapon Focus: Lightsaber | yes | yes |
| Guardian B | 3 | Weapon Specialization: Lightsaber | no | no |
| Guardian B | 3 | Advanced Jedi Defense | no | no |
| Guardian B | 3 | Master Jedi Defense | no | no |
| Guardian B | 3 | Regenerate Force Points | no | no |
| Guardian B | 3 | Empathy | yes | yes |
| Guardian B | 3 | Improved Empathy | no | no |
| Guardian B | 3 | Stealth Run | no | no |
| Guardian B | 4 | Weapon Focus: Lightsaber | yes | yes |
| Guardian B | 4 | Weapon Specialization: Lightsaber | no | no |
| Guardian B | 4 | Advanced Jedi Defense | yes | yes |
| Guardian B | 4 | Master Jedi Defense | no | no |
| Guardian B | 4 | Regenerate Force Points | yes | yes |
| Guardian B | 4 | Empathy | yes | yes |
| Guardian B | 4 | Improved Empathy | no | no |
| Guardian B | 4 | Stealth Run | yes | yes |
| Guardian B | 6 | Weapon Focus: Lightsaber | yes | yes |
| Guardian B | 6 | Weapon Specialization: Lightsaber | no | no |
| Guardian B | 6 | Advanced Jedi Defense | yes | yes |
| Guardian B | 6 | Master Jedi Defense | no | no |
| Guardian B | 6 | Regenerate Force Points | yes | yes |
| Guardian B | 6 | Empathy | yes | yes |
| Guardian B | 6 | Improved Empathy | no | no |
| Guardian B | 6 | Stealth Run | held | held |
| Guardian B | 7 | Weapon Focus: Lightsaber | yes | yes |
| Guardian B | 7 | Weapon Specialization: Lightsaber | no | no |
| Guardian B | 7 | Advanced Jedi Defense | held | held |
| Guardian B | 7 | Master Jedi Defense | no | no |
| Guardian B | 7 | Regenerate Force Points | yes | yes |
| Guardian B | 7 | Empathy | yes | yes |
| Guardian B | 7 | Improved Empathy | no | no |
| Guardian B | 7 | Stealth Run | held | held |
| Guardian A as Weaponmaster | 7 | Weapon Focus: Lightsaber | held | held |
| Guardian A as Weaponmaster | 7 | Weapon Specialization: Lightsaber | held | held |
| Guardian A as Weaponmaster | 7 | Advanced Jedi Defense | held | held |
| Guardian A as Weaponmaster | 7 | Master Jedi Defense | no | no |
| Guardian A as Weaponmaster | 7 | Regenerate Force Points | yes | yes |
| Guardian A as Weaponmaster | 7 | Empathy | held | held |
| Guardian A as Weaponmaster | 7 | Improved Empathy | no | no |
| Guardian A as Weaponmaster | 7 | Stealth Run | no | no |
| Guardian A as Weaponmaster | 8 | Weapon Focus: Lightsaber | held | held |
| Guardian A as Weaponmaster | 8 | Weapon Specialization: Lightsaber | held | held |
| Guardian A as Weaponmaster | 8 | Advanced Jedi Defense | held | held |
| Guardian A as Weaponmaster | 8 | Master Jedi Defense | yes | yes |
| Guardian A as Weaponmaster | 8 | Regenerate Force Points | held | held |
| Guardian A as Weaponmaster | 8 | Empathy | held | held |
| Guardian A as Weaponmaster | 8 | Improved Empathy | no | no |
| Guardian A as Weaponmaster | 8 | Stealth Run | no | no |
| Sentinel | 1 | Weapon Focus: Lightsaber | yes | yes |
| Sentinel | 1 | Weapon Specialization: Lightsaber | no | no |
| Sentinel | 1 | Advanced Jedi Defense | no | no |
| Sentinel | 1 | Master Jedi Defense | no | no |
| Sentinel | 1 | Regenerate Force Points | no | no |
| Sentinel | 1 | Empathy | yes | yes |
| Sentinel | 1 | Improved Empathy | no | no |
| Sentinel | 1 | Stealth Run | no | no |
| Sentinel | 3 | Weapon Focus: Lightsaber | held | held |
| Sentinel | 3 | Weapon Specialization: Lightsaber | no | no |
| Sentinel | 3 | Advanced Jedi Defense | no | no |
| Sentinel | 3 | Master Jedi Defense | no | no |
| Sentinel | 3 | Regenerate Force Points | no | no |
| Sentinel | 3 | Empathy | yes | yes |
| Sentinel | 3 | Improved Empathy | no | no |
| Sentinel | 3 | Stealth Run | no | no |
| Sentinel | 6 | Weapon Focus: Lightsaber | held | held |
| Sentinel | 6 | Weapon Specialization: Lightsaber | no | no |
| Sentinel | 6 | Advanced Jedi Defense | yes | yes |
| Sentinel | 6 | Master Jedi Defense | no | no |
| Sentinel | 6 | Regenerate Force Points | yes | yes |
| Sentinel | 6 | Empathy | held | held |
| Sentinel | 6 | Improved Empathy | yes | yes |
| Sentinel | 6 | Stealth Run | yes | yes |
| Soldier | 1 | Weapon Focus: Lightsaber | no, not on the grid | no |
| Soldier | 1 | Weapon Specialization: Lightsaber | no, not on the grid | no |
| Soldier | 1 | Advanced Jedi Defense | no, not on the grid | no |
| Soldier | 1 | Master Jedi Defense | no, not on the grid | no |
| Soldier | 1 | Regenerate Force Points | no | no |
| Soldier | 1 | Empathy | yes | yes |
| Soldier | 1 | Improved Empathy | no | no |
| Soldier | 1 | Stealth Run | no | no |
| Soldier | 2 | Weapon Focus: Lightsaber | no, not on the grid | no |
| Soldier | 2 | Weapon Specialization: Lightsaber | no, not on the grid | no |
| Soldier | 2 | Advanced Jedi Defense | no, not on the grid | no |
| Soldier | 2 | Master Jedi Defense | no, not on the grid | no |
| Soldier | 2 | Regenerate Force Points | no | no |
| Soldier | 2 | Empathy | yes | yes |
| Soldier | 2 | Improved Empathy | no | no |
| Soldier | 2 | Stealth Run | no | no |
| Soldier | 3 | Weapon Focus: Lightsaber | no, not on the grid | no |
| Soldier | 3 | Weapon Specialization: Lightsaber | no, not on the grid | no |
| Soldier | 3 | Advanced Jedi Defense | no, not on the grid | no |
| Soldier | 3 | Master Jedi Defense | no, not on the grid | no |
| Soldier | 3 | Regenerate Force Points | no | no |
| Soldier | 3 | Empathy | held | held |
| Soldier | 3 | Improved Empathy | no | no |
| Soldier | 3 | Stealth Run | no | no |
| Soldier | 4 | Weapon Focus: Lightsaber | no, not on the grid | no |
| Soldier | 4 | Weapon Specialization: Lightsaber | no, not on the grid | no |
| Soldier | 4 | Advanced Jedi Defense | no, not on the grid | no |
| Soldier | 4 | Master Jedi Defense | no, not on the grid | no |
| Soldier | 4 | Regenerate Force Points | no | no |
| Soldier | 4 | Empathy | held | held |
| Soldier | 4 | Improved Empathy | yes | yes |
| Soldier | 4 | Stealth Run | no | no |

## Checks

- Gate at 75d2e51: SENDABLE twice, 8 warnings, FULL 6985 tests, 0 failed. check_shelf: 42 rules files and 456 blueprints identical.
- Eight real character creations, four at each size. Every load was restored from its pristine copy with its md5. 19 launches, each with its log. 51 saves scanned, 0 hits.
- Authored, on scratch copies only: the experience for the levels. Nothing else. Skill points were left unspent.
- Guardian A at 1920 was stopped once at level 6 by a fault in my script, and carried on from her own level 5 save. The first 1366 Soldier scan missed one row (Blaster Rifle proficiency); I read it from the frame, and it is the same as at 1920.
- Sound went to a null sink on every launch.
- Left out of the media to keep it small: the hub, Powers and Attacks frames of each level, and the single frames of feats the order does not name. Their feat readings are in the .json files.
- After the run: nothing of mine left but the display. Nobody held the Dart lock.
