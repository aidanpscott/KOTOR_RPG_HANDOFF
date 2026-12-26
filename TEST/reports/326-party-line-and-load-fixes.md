# TEST 326: retest of TEST 324's and TEST 325's fixes, F6 to F10 (app 1d59c3d)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `6e873145`, `media/screens/test-326/1d59c3d/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: MAIN 2026-12-26's acceptance of TEST 325 with rulings (logged in HANDOFF `26c0856`), and MAIN 2026-12-26's TEST 326 order (logged in `32f0ebe`).

**Result: all nine steps PASS at 1920 and at 1366. All eight findings from TEST 324 and TEST 325 are fixed. No new finding.**

## Build

- **Heads**: every origin was at the head MAIN named: app `1d59c3d`, Lodestar `74a5899`, Loom `a2863b0`, MAIN_WORK `d2e72122`, HANDOFF `a8857aa`, Shelf `623855e`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at 1d59c3d`, two runs, both **SENDABLE, 7 warnings**. The test result it reads is the stamped run of 2026-12-26 15:11: 6688 tests, 0 failed, 28m17s.
- **check_shelf** at Shelf 623855e: PASS, 42 rules files and 456 standard blueprints identical.
- **Rules the app played**: tester-data was synced to 623855e and compared before the first chargen.
- **Build**: `builds/test326`, pubspec.lock unchanged.
- **Run**: 26 launches (2 chargens, 24 loads). endrun rc 0, all 26 dev logs present.
- **abscan**: 52 live and pristine saves, 0 hits each (abscan326.txt).

## Fixtures

- **Real chargens**: Gavra (Jedi Guardian, Workbench Bed), one at each size.
- **Old saves**, copied unchanged:
  - TEST 320's level 7 saves, md5 `4af5f0f3` and `c788df3d` checked first (scratch-326do, -mo).
  - TEST 324's save with Rook on Gavra's square, md5 `a3cc14d2` (scratch-326ds, -ms). It was made at 1366. TEST 324's 1920 save has them on different squares, so I loaded the 1366 one at both sizes.
- **Rooms**: Gavra's chargen save in copies of workbench-bed.
  - AUTHORED Rook (Soldier 4) in AUTHORED Clothing (scratch-326dr, -mr), and the same Rook with no authored Clothing in the package, so the Clothing is the Shelf's own (scratch-326dc, -mc).
  - TEST 325's room with AUTHORED Vela, Atton and Recall Officer (scratch-326dw, -mw).
  - One AUTHORED hostile, Test Gunner (scratch-326df, -mf).
- **Hand-edited copies**: only `autosave.world.json` was changed. Each changed value is in fixtures.txt.
- Every load restored the pristine copy and checked its md5 first.

## Results (read from frames)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Snapshot maximum | PASS | PASS |
| 2 | Bench Clothing of a companion who just joined | PASS | PASS |
| 3 | No shared square | PASS | PASS |
| 4 | Story departure's leaving line | PASS | PASS |
| 5 | Remove prints the leaving line | PASS | PASS |
| 6 | Dismiss, then Add prints the join line | PASS | PASS |
| 7 | Story return prints the join line | PASS | PASS |
| 8 | Returning gear after a reload | PASS | PASS |
| 9 | Force maximum after a mid-fight reload | PASS | PASS |

1. **Snapshot maximum.** Vela, level 7, unrested. Both sizes read the same:

   | Save | Play line | Sheet | Frames |
   |---|---|---|---|
   | As saved (40, max 44) | "Vela: 40 of 46" | 40/46 | o1, o2 |
   | Max edited to 45 | "Vela: 40 of 46" | 40/46 | a1, a2 |
   | Current edited to 60 | no vitality shown | 46/46 | b1, b2 |

   The play line leaves out a character at full vitality, so the clamp is read from the sheet.
2. **Bench Clothing.** Rook joined, took control and went straight to the bench, with no bag or footlocker opened before. The list shows Blaster Rifle and Clothing at once, for the authored Clothing (r1 and r2: b-list) and for the Shelf's (c1 and c2: b-list).
3. **Shared square.**
   - Gavra on (2,2), Rook on (2,3), so Gavra's square is the nearest one to the bench: Rook walks round and stops on (1,1) (r1 and r2: q3, q5).
   - Gavra on (1,1), Rook beside on (0,1), TEST 324's case: Rook stops on (1,0) (r1-g1, g2; t2-step, bench, after).
   - Rook in control, stepping onto Gavra: refused, "Gavra is standing there", and Rook does not move (r1-e2, e3; t2-step).
   - TEST 324's stacked save loads with Gavra on (1,1) and Rook on (0,1) (s1, s2). The next save holds those squares and reloads with them (t1, t2).
4. **Story departure.** The play line reads "Atton has left the party.", and still does after a visit to the Messages log. Feedback has the same line once. "the conversation is over" does not appear (w1 and w2: s-left, s-pl, s-msgs).
5. **Remove.** "Vela has left the party." (w1 and w2: v-gone).
6. **Dismiss, then Add.** "Vela has left the party.", then "Vela has joined the party." (w1 and w2: d-gone, d-back). Add after Remove prints the join line too (v-back).
7. **Story return.** "Atton has joined the party." on the play line, and once in Feedback (p1 and p2: back, back-msgs).
8. **Returning gear.** The log says Atton left wearing items/armour/ubese-suit. After the reload and the story return, Equip shows "Ubese Environmental Suit (Equipped)" with its icon in the row and in the body slot. DEF is 20, the same as before Atton left (w a-ub2, p back-eq); the sheet also reads Defense 20 (p1-back-sheet, 1920 only).
9. **Force maximum.** Gavra cast Force Aura, then started the fight and hit once.

   | | Play line |
   |---|---|
   | Before the save (f1, f2) | "force 11 of 16 (max 17)" |
   | Reloaded in the fight (q1, q2) | "force 11 of 16 (max 17)", "the fight resumes — round 1, Gavra's turn" |
   | Snapshot edited to maximum 25, ceiling 24 (n1, n2) | "force 11 of 16 (max 17)", sheet 11/17 |

   An unedited save reads 17 whether or not the fix works, because the snapshot also holds 17. The edited copy is the one that shows the maximum comes from the rules.

## Not covered

1. F6 also keeps the reaction grant from the rules. The order did not ask for it and I did not test it.
2. Step 8 was done with the authored suit only, not with the bare catalogue row.
3. The Force check is on Gavra's own pool, not a companion's.

## Misses

1. In the first 1920 step test and the first 1366 one, Gavra had already followed Rook and was not on the square I pressed toward. Those frames (r1-step-key, r1-step-click, r2-e2, r2-g1) prove nothing. The refusal was then read with Gavra beside Rook (r1-e2, t2-step).
2. At 1920 I took no frame of the bench open in the (0,1) case, only of the board after it. At 1366 there is one (t2-bench).

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2). Nothing held /tmp/kotor-dart.lock.
- The TEST 320 and TEST 323 saves I was told to keep have the same md5s as before.

## Tools

- New in the media folder's scripts/: mkfx326.sh takes EDIT to change values in a save's room snapshot and records each change; fedit326.py is step 9's edit.
