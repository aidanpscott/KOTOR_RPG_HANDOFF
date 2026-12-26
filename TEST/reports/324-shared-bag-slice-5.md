# TEST 324: shared party bag slice 5 (the workbench), D-C and S1 (app 4004a13)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `bfe7d96e`, `media/screens/test-324/4004a13/`. Frame names are given in brackets. o1, x1, y1, w1, p1, f1 and r1 are 1920; o2, x2, y2, w2, p2 and f2 are 1366; z1 to z3 are the cause check, 1920 only.

Received since my last report: MAIN 2026-12-26's acceptance of TEST 323 with rulings and the TEST 324 order, one message (logged in HANDOFF `40cd979`).

**Result: steps 1, 3 and 4 PASS at 1920 and at 1366. Step 2 PASSES for Mate and FAILS for the old Vela save at both sizes: it reads 40 of 44, not 40 of 46. The cause is found and shown: the save's own room snapshot holds the old maximum and overwrites the right one on load. Two findings outside the steps.**

## Build

- **Heads**: every origin is at the head MAIN named: app `4004a13`, MAIN_WORK `c2152a0b`, HANDOFF `f176305`, Shelf `623855e`, Lodestar `83da439`, Loom `3e10abb`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at 4004a13`, two runs, both **SENDABLE, 7 warnings**. The test result it reads is the stamped run of 2026-12-26 01:31: 6671 tests, 0 failed, 28m08s.
- **check_shelf** at Shelf 623855e: PASS, 42 rules files and 456 standard blueprints identical.
- **Rules the app played**: tester-data was synced to 623855e and compared before the first chargen.
- **Build**: `builds/test324`, pubspec.lock unchanged.
- **Run**: 21 launches (4 chargens, 17 loads). endrun rc 0, all 21 have their dev log with one "gui sounds: ready (7)" line.
- **abscan**: 30 live and pristine saves, 0 hits each (abscan324.txt).

## Fixtures

- **Real chargens**: Gavra (Jedi Guardian, Workbench Bed) and Dorn (Soldier, tester-xp-bed), each at 1920 and at 1366.
- **Old saves**: copies of TEST 320's two level 7 saves, md5 `4af5f0f3` and `c788df3d` checked before the first load (scratch-324do, -mo). The originals are untouched, checked again at the end.
- **Bench room** (scratch-324dw, -mw): Gavra's chargen save in a copy of workbench-bed.
  - AUTHORED: Rook, a level 4 Soldier who joins through dialogue wearing created/blaster-rifle and Clothing; merchant Dressa; one skill event that gives Gavra Repair 20.
  - The footlocker at (1,2) also holds loadout/jedi-robe, both Long Swords and both Vibroswords (weapons/ and created/).
- **Saves written in play**: Rook's rifle with the scope fitted (reloaded as scratch-324dp, -mp, and with an AUTHORED Test Gunner added as -df, -mf); Mate at level 3 (reloaded as -dy, -my).
- **Cause check**: scratch-324dz, the Vela save with one number edited by hand, see finding 1.
- Every load restored the pristine copy and checked its md5 first.

## Results (read from frames)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | The workbench with a companion in control | PASS | PASS |
| 2 | Mate, override 60: 60, 67, 74 | PASS | PASS |
| 2 | The TEST 320 level 7 Vela save: 40 of 46 | **FAIL, 44** | **FAIL, 44** |
| 3 | Two unworn Jedi Robes are one row of 2 | PASS | PASS |
| 4 | Two Training Lightsabers are one Equip row of 2; weapon pairs stay two rows | PASS | PASS |

1. **Workbench.** Both sizes read the same.
   - With Gavra in control the bench lists Gavra's items and not Rook's rifle. With Rook in control it lists Rook's Blaster Rifle and not Gavra's worn lightsaber or robe (w1: g and r frames; w2 the same).
   - Fitting Accuracy Scope Mark I (Attack +1): it leaves the Inventory, and Rook's Equip attack goes from +6 to +7 (r-eq0, r-eq1, r-inv0, r-inv1). The log has item.part-fitted for Rook.
   - After a save and reload it is still fitted and Equip reads +7 (p1 and p2: eq1, boxes).
   - Taken out: Equip reads +6 and the scope is back in the Inventory (eq2, inv2). The log has item.part-removed for Rook.
   - In a fight the roll names it, the scope being the "weapon 1" term:

   | | Line |
   |---|---|
   | 1920 (f1) | "Rook: Blaster Rifle · rolled 18 — d20 15 + attack 4 + Dexterity 2 + weapon 1 − point blank 4" |
   | 1366 (f2-hit1) | "Rook: Blaster Rifle · rolled 22 — d20 19 + attack 4 + Dexterity 2 + weapon 1 − point blank 4", hit |
2. **Companion maximum.** Mate (Soldier, Constitution 12, override 60), levelled twice in play. Current stays 60.

   | | Sheet | Play line |
   |---|---|---|
   | Level 1 | 60/60 | "Mate: 60 of 60" in the fight |
   | Level 2 | 60/67 | "Mate: 60 of 67" |
   | Level 3 | 60/74 | "Mate: 60 of 74" |
   | Level 3, saved and reloaded | 60/74 | "Mate: 60 of 74" |

   Vela, level 7, unrested: "Vela: 40 of 44" and 40/44 on the sheet; the rest says 40 → 44 of 44. Expected 46. See finding 1.
3. **Jedi Robes.** The two robes are starting/ and loadout/.

   | | Rows |
   |---|---|
   | Equip, one worn | two rows, the worn one and the other |
   | Equip, none worn | one row of 2 |
   | Inventory | one row of 2 |
   | Sell list | one row, In Inventory 2, cost 55 |
   | Breakdown | one row, In Inventory 2, Component Value 35 |
4. **Pairs.** Two unworn Training Lightsabers with the class crystal are one Equip row of 2, one Inventory row of 2, and one sell row (In Inventory 2, cost 82). With one worn, the other is its own row. The Long Swords and the Vibroswords are two rows each in Equip, the Inventory and the sell list (13 and 66, In Inventory 1 each).

## Findings

1. **An old save's room snapshot overwrites the companion's right maximum** (step 2's failure, both sizes).
   - The new rule itself is right. The same save run through the app's own test harness at 4004a13, with prints added in a throwaway copy, gives "raised=46", 40/46 and "Vela: 40 of 46" (diag324.txt). The harness opens the room without the save's snapshot.
   - The save's `gavra.marks/autosave.world.json`, written by 1527acf, holds Vela as current 40, max 44, in both saves.
   - `_resumeWorld` (play_screen.dart:13790) calls `restoreCombatant` for everyone in the room, after `_restore` has worked out 46. `restoreCombatant` (Lodestar combatant_state.dart:98) takes the maximum from the snapshot.
   - Shown in the game: I changed only that 44 to 45 in a copy of the save. The app then read "Vela: 40 of 45" (z3-play1).
   - Mate passes because the new build wrote Mate's snapshot with 74 in it.
   - By the code, the same would happen to any saved maximum after a rule change. I did not test other cases.
2. **A freshly joined companion's worn Clothing is missing from the bench list** (both sizes: w2-r-pick; at 1920 r1-list1 and r1-list2).
   - Rook has just joined and is in control. The bench lists the Blaster Rifle but not the Clothing Rook wears. After a part is fitted the Clothing appears (w2-r-asm). At 1920 it was there from the start in the run where a footlocker was opened after Rook joined (w1-r-list).
   - Likely cause, not proven: the bench finds an item's type through the rows the last bag read learned (`_benchFilterOf`, play_screen.dart:2808; `_rowOf`, 4797), and joining does not read the bag again.
   - The Clothing is my AUTHORED blueprint. I did not try a Shelf item.
3. **A companion sent to the bench can stop on the square where the player stands** (both sizes: w2-r-end; at 1920 r1-sq0 to r1-sq3). Rook walked to the bench and ended on Gavra's own square. At 1366 it was still so after a save and reload (p2-play1).

## Odd ones

1. The one-tile lane blocked Gavra again at 1920, this time with Rook in it. It is already on the K2 list.

## Misses

1. **y1 was loaded twice**: the first sheet frame showed Dorn, not Mate, because of an extra portrait click.
2. **f2 was loaded twice**: at first the gunner and Gavra acted before Rook, and my click on the target missed.
3. **The cause check took three tries.** z1 ran on an unedited copy, because the pristine folder is read-only and my edit failed. z2 never launched, because the load guard refused a copy whose hash did not match; the z2 frame still shows z1. z3 is the real check.
4. The first run of the harness diagnostic failed on a mistake in my script. The second is the one reported.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- At the sweep /tmp/kotor-dart.lock was held by a live test run in Coder's folder, kotor-coder/t307: PID 2410849 (bash, parent 2410847), running `flutter test -j 3 test test_archive`. I left it alone.

## Tools

- **endrun** compares dates and times now, as asked: rl.sh writes the date and epoch on every launch line, and endrun compares that with the test start. A line without a date fails. selftest PASS, 140 lines; mutants M45 to M47 each killed at their own check. Pushed in MAIN_WORK `59e79c66`.
- New in the media folder's scripts/: subj324.py lists one character's log events, snapvit324.py lists the vitality in a save's room snapshot.
