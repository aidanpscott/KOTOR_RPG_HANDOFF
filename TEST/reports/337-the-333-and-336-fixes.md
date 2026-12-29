# TEST 337: the TEST 333 and 336 fixes, V1-V2, W1-W5, R1 (app 7bfc73e)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `f0dd8b62`, `media/screens/test-337/7bfc73e/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: 1. TEST 336 ACCEPTED, with rulings. 2. TEST 337 GO. The order is logged in HANDOFF `2394862`.

**Result: V2, W2, W3, W5 and R1 PASS at 1920 and 1366. V1 still FAILS at level 1 (Defect 1, cause found). W1 passes for the maximum, but a wounded companion now heals for free (Defect 2), and a wounded player loses vitality (Defect 3). W4 works, but its line is hard to read (Defect 4).**

## Defects

**Defect 1. V1 is not fixed at level 1. The cause is a different one: the board gives a level 1 Consular 8 vitality instead of 6.** Cato, Consular 1, CON 10, the +2 CON mask (`a_helmet_17`), the same at both sizes (VA1, VA2):

| Moment | Read | Should be |
|---|---|---|
| chargen, Basic Info (dc-hub-powers) | 6/6 | 6/6 |
| on the board | **8/8** | 6/6 |
| mask on | 9/9 | 7/7 |
| Continue, Continue, a full relaunch, mask still on | **8/8** | 7/7 |
| mask off | **7/7** | 6/6 |
| Continue | **7/8** | 6/6 |

- Cause, from a trace build of 7bfc73e (VD1; the four trace lines are in dbg337-trace-patch.txt): `_playerCombatant()` builds Cato right, 6/6 bare and 7/7 with the mask. It then calls `_restore(me)` while `_me` is still null, so `mine` is false and Cato is treated as a companion. `_companionVitalityMax('Cato')` finds a record, because a chargen Jedi's own log has events with `subject: "Cato"` (the crystal colour). That record has no class, so it falls back to a d8 at level 1: 8. As 8 is more than 6 or 7, the maximum is raised to 8, and `_conApplied` stays at 12.
- Why only level 1: at level 2 the class gives 10, which is more than 8, so the wrong 8 is never used (VF1). Read from the code, not played: any player whose right maximum is below 8 would be raised to 8.
- The bed misses it because its log has no event with the player's name as `subject`.

**Defect 2. A wounded companion wearing a CON item heals 6 at each rebuild, with no rest.** Vela, Consular 6, AUTHORED wound (25 left), the same at both sizes:

| Moment | Mask on (M1, M2) | No mask, control (MC1, MC2) |
|---|---|---|
| before | 25/40 | 25/40 |
| mask on | 31/46 | |
| Annex | 31/46 | 25/40 |
| a fight there (the log writes 31) | 31/46 | |
| back in the first room | **37/46** | 25/40 |
| Continue | **43/46** | 25/40 |
| quick load | **46/46** | 25/40 |

- The current that is read back already holds the mask's 6, and `_followConstitution` adds 6 again on every rebuilt combatant.
- Before the fight the message panel says "Vela: 25 of 46" while the sheet says 31/46.
- I have not checked whether an earlier build does this. In TEST 336 the maximum fell back to 40, and Vela was not wounded.

**Defect 3. A wounded player wearing a CON item loses 5 at the next area, for good.** Cato, Consular 5, AUTHORED wound (10 left), the same at both sizes (VC1, VC2): 10/22, mask on 15/27, next area **10/27**, back, two Continues and a quick load 10/27, mask off **5/22**, Continue 5/22. The points the mask adds to the current are not written to the log, so the next fold reads the old 10. It should be 15/27 throughout and 10/22 at the end.

**Defect 4. The line Auto stops with is drawn on the wooden frame, not on the black panel.** "Level 5 needs your choice — feats" is under Back, as asked, but in thin teal capitals over the brown frame, below the panel's edge. It is hard to read at both sizes (S1-ok1-c, S2-ok1-c).

## For a ruling

**Question 1. A rest fills to 51 of 52, not 52 of 52.** The order says a rest fills to 52/52. The game says "you rest a day · Force 16 → 51 of 51 · ceiling still 51 of 52 — rest does not restore it". Coder's bed says the same, and it is how it worked before. A night of meditation does restore it: "ceiling 51 → 52 · Force 52 of 52". I passed the step on that basis.

## Steps

| Step | 1920 | 1366 |
|---|---|---|
| 1 V1, level 1 | **FAIL, Defect 1** (VA1) | **FAIL, Defect 1** (VA2) |
| 1 V1, levels 2, 5 and 15 | PASS (VB1, VE1, VO1) | PASS (VB2, VE2, VO2) |
| 2 V2, menus and talks | PASS (G1) | PASS (G2) |
| 3 W1, Vela's maximum | PASS (M1, MR1) | PASS (M2, MR2) |
| 3 W1, Vela's current when wounded | **FAIL, Defect 2** (M1) | **FAIL, Defect 2** (M2) |
| 4 W2, the ceiling | PASS, see Question 1 (X1, XB1, Y1, P1, LV1) | PASS, see Question 1 (X2, Y2, P2, LV2) |
| 5 W3, the night's line | PASS (NM1) | PASS (NM2) |
| 6 W4, Auto's stop line | PASS, but Defect 4 (S1, F1, R1) | PASS, but Defect 4 (S2, F2, R2) |
| 7 W5, the granted feats box | PASS (T1, F1) | PASS (T2, F2) |
| 8 R1, companion drift | PASS (D1, H1) | PASS (D2, H2) |
| 9 Sneeve | skipped | skipped |

**Step 1.** Before, mask on, two Continues, mask off, Continue:

| Level | Vitality |
|---|---|
| 2 | 10/10, 12/12, 12/12, 12/12, 10/10, 10/10 |
| 5 | 22/22, 27/27, 27/27, 27/27, 22/22, 22/22 |
| 15 | 62/62, 77/77, 77/77, 77/77, 62/62, 62/62 |

**Step 2.** The dummy's menu closed when the talk opened, and a click where it used to stay did nothing. Vela's action row closed the same way. After the talk Examine rolled as before: "examine Practice Dummy — d20 17 + Xenology 4 + Intelligence 2 = 23".

**Step 3.** The maximum read 46 in the Annex, in and after a fight, back, after Continue, a quick load and a rest. Rest straight after the wound: "Vela vitality 31 → 46 of 46", Continue 46/46, mask off 40/40, Continue 40/40 (MR).

**Step 4.** "16 of 51 (52)" is current 16, ceiling 51, maximum 52.

| Moment | +30 (X) | WIS belt (Y) | Vela, Bonded +30 (P) | Played level 2 (LV1 / LV2) |
|---|---|---|---|---|
| start | 22 | 22 | 45 | 22 |
| cast | 16 of 21 (22) | 16 of 21 (22) | 36/45 | 16 of 21 (22) / 11 of 20 (22) |
| maximum raised | 16 of 51 (52) | 16 of 22 (23) | 36/75 | 16 of 28 (29) / 11 of 27 (29) |
| Continue | the same | the same | the same | the same |
| rest | 51 of 51 (52) | 22 of 22 (23) | 74/75 | 28 of 28 (29) / 27 of 27 (29) |
| belt off | | 21 of 21 (22) | | |

- LV2 took two casts, so its ceiling is 2 down. Level 2 was reached by a kill and clicked through by hand.
- Vela's ceiling is not shown before the rest. The rest line reads "Vela Force 36 → 74 of 74".

**Step 5.** Cato at 14, Deep Dark, Force 52/52, light declared, a fight, then the night: 18, Committed Dark. The line: "you meditate the night · ceiling 52 → 22 · Force 22 of 22". The readout says 22 of 22, also after Continue.

**Steps 6 and 7.**

| Case | What happened |
|---|---|
| Smuggler 4, level 5 waiting (S) | box; OK; stops, "level 5 needs your choice — feats" under Back; Back, then Cancel: the board says it too |
| Smuggler 3, levels 4 and 5 waiting (F) | box for level 4; OK takes level 4; box for level 5; OK; stops with the same line |
| Smuggler 2 (R) | box; OK; stops, "level 3 needs your choice — attacks" |
| Smuggler 3, level 4 waiting (T) | box; OK takes the level: "level 4 — Smuggler" |

The box stayed for more than 7 seconds each time, and the save held no new level until OK. Back opens the Class page, which does not show the line; its Cancel leads to the board.

**Step 8.** Vela starts at 50, influence 75:

| Moment | Dark player (D) | Light player (H) |
|---|---|---|
| first rest | 48 | 52 |
| a fight, Continue | 48 | 52 |
| second rest | 46 | 54 |
| a rest straight after, then Continue | 46 | 54 |
| one more act, rest | 44 | 56 |

**Step 9.** No screen in the app shows a world's region: `WorldRecord.region` is read and never used. In the synced rules Sneeve reads "Mid Rim".

## Build

- **Heads**: app `7bfc73e`, Lodestar `3da636e`, Loom `205728d`, Shelf `be0f120`, Atlas `a75f6f7`, MAIN_WORK `93011231`, HANDOFF `93dd6fc`, Lens `e449221`: the latest origin of each, and the ones ordered.
- **Gate**: `gate.py --at 7bfc73e`, two runs, both **SENDABLE**: 6829 tests, 0 failed, 48m51s, run 2026-12-28 17:40. ARCHIVE green at 7bfc73e.
- **check_shelf** at Shelf be0f120: PASS, 42 rules files and 456 standard blueprints identical. tester-data's base-rules were synced to be0f120 before the first chargen.
- **pubspec.lock**: 62 resolved packages unchanged, md5 unchanged (`020f6034`).
- **Run**: 49 app launches: 4 chargens, 43 loads of a case (2 of them on the trace build) and 2 relaunches inside a case. endrun rc 0, all 49 dev logs present.
- **abscan**: 193 saves, 0 hits each (abscan337.txt).

## Fixtures

- **Real chargens**, two at each size: Cato (Consular, CON 10, WIS 10) and Vess (Smuggler).
- **Rooms** (AUTHORED copies of workbench-bed), 17 at each size: Vela at alignment 50 or 10, an Elder whose replies move alignment and influence, Practice Dummies with 1 vitality, a Veteran Dummy worth 3000 XP, a second area, "Annex".
- **AUTHORED on the saves**: Force Shock, the belt (`a_belt_30`), the mask with Medium armour proficiency, Cato's levels 2, 5 and 15, Vess's levels 2 to 4 with the XP for the waiting ones, and the two wounds.
- Every load restored the pristine copy and checked its md5 first.

## Not covered

1. A wound taken in play with a CON item on: both wounds are AUTHORED events. Defect 2's fight did write its own result.
2. Defects 2 and 3 on earlier builds.
3. Defect 1 with another class. The code says it depends on the maximum, not on the class.

## Misses

1. X1's night of meditation was refused, because no side was chosen. XB1 replaces it, and X2 has the side chosen.

## Machine

- After the run no app, flutter, dart, ffmpeg or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- /tmp/kotor-dart.lock had no holder at 00:17.
- The trace build is in my folder, `builds/dbg337`. It was used for the diagnosis only (VD1, VF1), and it is not pushed.
