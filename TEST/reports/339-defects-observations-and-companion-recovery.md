# TEST 339: TEST 337's four defects, TEST 338's three observations, R1 as re-ruled (app 2ffb68d)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `c53f379e`, `media/screens/test-339/2ffb68d/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: 1. TEST 338 ACCEPTED, with rulings. 2. TEST 339 GO. The order is logged in HANDOFF `1ed4066`.

**Result: E1, E2, E3, E4, E6 and R1 PASS at 1920 and 1366. E7 FAILS at both: the item is refused, but the ordered line never shows (Defect 1). Step 8 is skipped. One new small defect on the companion's level-up page (Defect 2).**

## Defects

**Defect 1. E7: the player never sees "You do not have the proficiencies required to equip that item."** The same at both sizes, for the player and a companion (EE1, E2):

| Item | What the box says |
|---|---|
| Consciousness Helm | "You cannot equip this item. You don't have the prerequisites. Please see the item description. **Consciousness Helm has no effect: it needs the Armor Proficiency: Medium feat.**" |
| Military Suit | "You cannot equip this item. You don't have the prerequisites. Please see the item description. Armor Proficiency: Medium" |

- Clicking the red row brings the box up. OK is dimmed. A click on it and a double-click on the row change nothing, and no other text appears.
- Cause, read from the code: the new line is in `_refuseEquip`, which `_commitEquip` calls. `EquipScreen._leave` returns before `onCommit` when the held item has a `blockedWhy`, so a red row never gets that far. The box's second line is `blockedWhy` itself, from `_wearBlockedWhy` (play_screen.dart:20010), which still calls `plainRefusal`.
- The beds pass because they call the commit directly.

**Defect 2. A companion's level-up page shows the six ability scores without worn gear.** Vela wears the +2 CON helm: the sheet says Constitution 16 (+3), the level-up page 14 (+2) (KK1-c2-s, KK1-q-l3; KM2-c2-s, KM2-q-l3). Vitality, Defense and saves on the same page do count the helm. Read from the code: `_levelUpSummary` uses `_scoreWithGear` for the player and the bare record for a companion (play_screen.dart:3938). The order did not list the scores, so step 5 still passes.

## Steps

| Step | 1920 | 1366 |
|---|---|---|
| 1 E1, level 1 vitality | PASS (VA1) | PASS (VA2) |
| 2 E2, wounded Vela and the CON helm | PASS (M1) | PASS (M2) |
| 3 E3, wounded Cato and the CON helm | PASS (C1) | PASS (CN2, C2) |
| 4 E4, Auto's stop line | PASS (Z1) | PASS (Z2) |
| 5 E6, a companion's level-up page | PASS (KK1) | PASS (KM2) |
| 6 E7, the refusal's words | **FAIL, Defect 1** (EE1) | **FAIL, Defect 1** (E2) |
| 6 E7, the red row can't be put on | PASS (EE1) | PASS (E2) |
| 7 R1, companion recovery | PASS (RR1) | PASS (R2) |
| 8 E5, the nightly | skipped | skipped |

**Step 1.** Cato, chargen Consular 1, CON 10, green crystal (its `saber-colour` event names Cato as subject). The same at both sizes: 6/6 on the board, helm on 7/7, Continue 7/7, full relaunch 7/7, quick load 7/7, helm off 6/6, Continue 6/6.

**Step 2.** Vela, Consular 6, AUTHORED wound. The same at both sizes:

| Moment | Sheet and message panel |
|---|---|
| before | 25/40 |
| helm on | 31/46 |
| Annex; in a fight there; after it; back in the first room | 31/46 each |
| Continue; quick load | 31/46 each |
| helm off; Continue | 25/40 each |
| a rest | 40/40 |

The message panel shows no number once Vela is unhurt; the rest's line says "Vela vitality 25 → 40 of 40".

**Step 3.** Cato, Consular 5, AUTHORED wound: 10/22, helm on 15/27, Annex, back, Continue and quick load 15/27, helm off 10/22, Continue 10/22 (C1, with a fight in the Annex as well; CN2, without one). In C2 the Annex Dummy hit Cato for 1 in that fight, so it reads 14/27 from there and 9/22 with the helm off, which is right.

**Step 4.** Vess, Smuggler 4, all ten ranked feats held (AUTHORED). Auto stops on Feats. On the hub "Level 5 needs your choice — feats" is on the black panel, in the left column under the facts (Z1-hubz, Z2-hubz). After Back, the Class page shows it in its own box between the class list and the class's name (Z1-back, Z2-back). It is easy to read at both sizes. No level was taken.

**Step 5.** Vela, Consular 2 with a level waiting, wounded. The level-up page against the sheet:

| | Bare: sheet, page | Helm on: sheet, page |
|---|---|---|
| Vitality | 25/40, 25/40 | 27/42, 27/42 |
| Defense | 13, 13 | 14, 14 |
| Fortitude | +5, 5 | +6, 6 |
| Reflex | +3, 3 | +3, 3 |
| Will | +3, 3 | +3, 3 |

The portrait and the name are Vela's own. The page writes the saves without a plus sign, as the player's page does.

**Step 6.** Cato (Light only) and Vela (Light only), each with the Consciousness Helm on Head and the Military Suit on Body. All rows are red, and neither OK nor a double-click puts anything on. The slots are unchanged and the save has no equip event.

**Step 7.** Vela began at 60. Cato declares the dark side, takes a light and a dark act in one talk (65, back to 50) and Vela's influence goes to 75. Every rest closes a session with one talk in it. The same at both sizes:

| Rest | 1 | 2 | 3 | 4 | 5 | 6 | 7 | Continue | 8 | influence to 50, 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Vela | 58 | 56 | 54 | 52 | 50 | 50 | 50 | 50 | 50 | 53 | 56 | 59 | 60 | 60 |

Cato reads 50 at every rest.

**Step 8.** Skipped. The next nightly is on 2026-12-30 at 03:00, so none has run at 2ffb68d. For what it is worth, both gate runs print "ARCHIVE last green at 2ffb68d, run 2026-12-29T10:58:27" and no UNTRUSTED or RED line; that is the FULL's archive part.

## Build

- **Heads**, all as ordered: app `2ffb68d`, Lodestar `2af8230`, Loom `feba114`, MAIN_WORK `599fa3c4`, HANDOFF `67975c0`, Shelf `959ccb8`, Atlas `a75f6f7`, Lens `e449221`.
- **Gate**: `gate.py --at 2ffb68d`, two runs, both **SENDABLE**: 6848 tests, 0 failed, 44m03s, run 2026-12-29 10:58.
- **check_shelf** at Shelf 959ccb8: PASS, 42 rules files and 456 standard blueprints identical. tester-data's base-rules were synced to 959ccb8 before the first chargen.
- **pubspec.lock**: 62 resolved packages unchanged, md5 `9f92b2ea` before and after.
- **Run**: 25 app launches: 4 chargens, 19 case loads and 2 relaunches in step 1. endrun rc 0, all 25 dev logs present. Leftover sweep: nothing of mine but tester-xvfb2 and tester-xsettings2.
- **abscan**: 82 saves, 0 hits each (abscan339.txt).

## Fixtures

- **Real chargens**, two at each size: Cato (Consular, CON 10, WIS 10) and Vess (Smuggler).
- **Rooms** (AUTHORED copies of workbench-bed) with an Elder, Practice Dummies, a Veteran Dummy worth 3000 XP, a second area "Annex", and Vela.
- **AUTHORED on the saves**: the helm, the suit, both wounds, Armor Proficiency: Medium where the helm is worn, Cato's levels 2 to 5 in step 3, Vess's levels 2 to 4, XP and ten feats in step 4.
- **Played**: every equip, area change, fight, rest, talk, alignment and influence change.
- Every load restored the pristine copy and checked its md5 first.

## Not covered

1. A stop line on the Class page from a class stop (a companion or player whose Auto can't choose a class); only the Feats stop was played.
2. A gate that is not a feat (Light Side only, an ability score, a frame).
3. E1's enemy fix (an enemy's maximum is its placement's) was only seen in passing: the dummies read 1 of 1.

## Misses

All mine, none in the app; the runs named here are not counted as results.
- K1 and K2: my room left Vela 3000 XP short of a level, so there was no Level Up. KK1 and KM2 replace them.
- R1: the points box had three lines, my click missed its OK, and the box held every key after that. RR1 replaces it.
- E1: on Cato's Body list my click took the robe, not the suit. EE1 replaces it.
