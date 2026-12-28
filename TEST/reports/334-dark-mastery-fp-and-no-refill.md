# TEST 334: Dark Mastery's +30 FP and the Force refill fix (app d739f2d)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `e7bf9b78`, `media/screens/test-334/d739f2d/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: the addition on a companion's held Force pool, with app `1bafb24` (logged in HANDOFF `aaa3b94`). It came when this test had finished playing on d739f2d, so it runs next as TEST 335. This test's own order is the addition to TEST 333 (logged in `ee9f138`).

**Result: steps 1 to 5 PASS at 1920 and 1366. The Force refill is gone. Step 6: the +30 is there, and Vela's current rises with it (reported, not failed). Step 7: the score can differ across a reload, and I found when.**

## Reported, not failed

**R1 (step 6). Vela's current Force jumps with the maximum when the bond is made, before any fight.** 45/45 becomes 75/75 on the sheet right after the talk. The fight's start therefore has nothing left to fill: 75/75 before it, and 75 of 75 in the readout on Vela's turn.

**R2 (step 7). 14 reloads as 14 or as 17, depending on where the session began.**

| Case | Reached in play | After Continue | After a full relaunch |
|---|---|---|---|
| All shifts in one session, from 50 (G) | Deep Dark (14), 22/52 | Deep Dark (14), 22/52 | the same |
| At 15, Continue, then the tier 1 shift (GT) | Deep Dark (14), 22/52, line shown | **Committed Dark (17), 22/22**, line gone | the same |

- **Cause, read in the code** (`alignmentFrom` in Lodestar's `alignment.dart`): a session that closes with no dark power used gives +3 toward 50, but only if the score was below 50 when that session began. The recovery is added before the session's story shifts. Case G began at 50, so nothing was due.
- A Continue closes the session at once, and the marker is saved with the next event.
- MAIN has since passed on the owner's ruling that a session ends at a rest, not at a reload. These numbers are the old rule, as observed.
- Under the old rule a single dark act that reaches Deep Dark is undone by the next Continue, together with the 30 Force.

## Build

- **Heads**: app `d739f2d`, Shelf `c880590`, Lodestar `12ed8cf`, Loom `a9eee9f`, Lens `e449221`, Atlas `0b7cc47`. MAIN_WORK and HANDOFF had moved on to `0e8bf5a4` and `88fbb02`, plus my own TEST 333 commits.
- **The app's main is already at `1bafb24`** (19:18, the companion pool and one alignment score across a session). I stayed on d739f2d as ordered, so nothing here tests that commit. TEST 335 does.
- **Gate**, `gate.py --at d739f2d`: 6796 tests, 0 failed, 29m30s, run 2026-12-27 18:30. Three runs:

  | Run | Verdict | Why |
  |---|---|---|
  | 1 | DO NOT SEND | the app checkout, and my own TEST 333 pushes left the shared trees behind for some minutes |
  | 2 | DO NOT SEND | "no app checkout at ... .no-checkout-at-d739f2d75": the shared app tree is at 1bafb24, and the gate needs a tree at the gated hash |
  | 3 | **SENDABLE, 7 warnings** | `KOTOR_APP_ROOT` set to my clean clone at d739f2d |

- **check_shelf** at Shelf c880590: PASS, 42 rules files and 456 standard blueprints identical. tester-data was synced to c880590 before the first chargen.
- **pubspec.lock**: 62 resolved packages unchanged, Lodestar at `12ed8cf`, md5 unchanged (`68081b50`).
- **Run**: 26 app launches, 19 of them loads of a case. endrun rc 0, all 26 dev logs present.
- **abscan**: 69 saves, 0 hits each (abscan334.txt).

## Fixtures

- **Real chargens**, one at each size: Cato, Jedi Consular 1 (md5 `7c4a3a5b`, `731d50ca`). Attributes set by hand: STR 16, DEX 10, CON 10, INT 14, WIS 10, CHA 15.
- **Rooms** (AUTHORED copies of workbench-bed): an Elder whose replies each carry one alignment or influence shift; a Practice Dummy with 1 vitality; a Veteran Dummy of challenge 9 for the level-up; Vela (Jedi Consular 6) AUTHORED at alignment 10; a second area, "Annex", behind a door.
- **Belt**: an AUTHORED `item.acquired` for `a_belt_30` (+2 WIS), put on through Equip.
- Every load restored the pristine copy and checked its md5 first.

## Results (read from frames and from the saved event log)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Dark Mastery +30 FP | PASS | PASS |
| 2 | No refill, nothing spent | PASS | PASS |
| 3 | No refill, after spending | PASS | PASS |
| 4 | Control: rest | PASS | PASS |
| 5 | Real level-up | PASS | PASS |
| 6 | Bonded dark companion | +30 there, R1 | the same |
| 7 | Alignment across a reload | R2 | the same |

1. **+30 FP** (A). Neutral 22/22. Deep Dark (14): 22/52, "Dark Mastery: +30 FP" at LBL_FORCEMASTERY. After Continue the same. Rest: 52/52. One light tier 5 leaves Deep Dark: 22/22, the line gone, and the same after Continue.
2. **Nothing spent** (BB, BC), and 3. **after Force Aura** (C). Each row was done in turn, in this order:

   | Moment | Step 2 | Step 3 |
   |---|---|---|
   | start | 22/22 | 22/22, then 16/22 spent |
   | belt on | 22/23 | 16/23 |
   | in a fight, and after it | 22/23 | 16/23 |
   | in the Annex, and back | 22/23 | 16/23 |
   | quit and Continue | 22/23 | 16/23 |
   | quick save, a step, quick load | 22/23 | 16/23 |

4. **Rest** (D). Belt on 22/23, rest 23/23, after Continue 23/23.
5. **Level-up** (E). One kill gives 3000 XP, and the wizard was clicked through by hand to level 2: 22/22 to 22/29. The Annex, Continue, a quick load and a fight all keep 22/29.
6. **Vela** (F), Deep Dark (10). At influence 50: 45/45. At 90, Bonded: 75/75, "Dark Mastery: +30 FP" on Vela's sheet, 75 of 75 in the fight's readout. See R1.
7. **Alignment** (G, GT). See R2.

## Observations, no fault claimed

1. Force Aura lowers the ceiling by 1, so the readout says "16 of 21 (max 22)". With the belt on it says "16 of 21 (max 23)": the maximum rises, the ceiling stays at 21. The sheet shows 16/23.

## Not covered

1. The +30 FP together with a WIS bonus.
2. A companion whose Force was spent before the bond, so whether a fight's start alone would refill it.

## Misses

1. I pushed TEST 333 while gate run 1 was going, which made two of its checks fail.
2. B1's stray OK click walked Cato off the square, and BB1's door said "that way is shut" because my package did not list the Annex. BC has the whole step; BB1's other rows stand.
3. GS left a help box over the sheet and lost its second talk. GT replaces it.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- /tmp/kotor-dart.lock had no holder at 22:03.
