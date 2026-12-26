# TEST 325: story departures, the leaving line and bare catalogue rows (app 9d77a84)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `0d62d119`, `media/screens/test-325/9d77a84/`. Frame names are given in brackets. w1, p1 and o1 are 1920; w2, p2, r2, s2 and o2 are 1366.

Received since my last report: MAIN 2026-12-26's acceptance of TEST 324 with rulings (logged in HANDOFF `6064393`), and MAIN 2026-12-26's TEST 325 order (logged in `c09c554`).

**Result: steps 1, 2, 4 and 5 PASS at 1920 and at 1366. Step 3 FAILS in part at both sizes: Feedback is right every time, but the play line shows "has left the party." for the Dismiss action only, not for a story departure and not for Remove on the Party screen.**

## Build

- **Heads**: every origin contains the head MAIN named. App `9d77a84`, MAIN_WORK `b1000bb5`, Shelf `623855e`, Lodestar `83da439`, Loom `3e10abb`, Lens `e449221` and Atlas `0b7cc47` were the latest; HANDOFF was at my own log commit on top of `3cc39ef`.
- **Gate**: `gate.py --at 9d77a84`, two runs, both **SENDABLE, 7 warnings**. The test result it reads is the stamped run of 2026-12-26 09:24: 6675 tests, 0 failed, 28m12s.
- **check_shelf** at Shelf 623855e: PASS, 42 rules files and 456 standard blueprints identical.
- **Rules the app played**: tester-data was synced to 623855e and compared before the first chargen.
- **Build**: `builds/test325`, pubspec.lock unchanged.
- **Run**: 11 launches (2 chargens, 9 loads). endrun rc 0, all 11 dev logs present.
- **abscan**: 20 live and pristine saves, 0 hits each (abscan325.txt).

## Fixtures

- **Real chargens**: Gavra (Jedi Guardian, Workbench Bed), one at each size.
- **Bench room** (scratch-325dw, -mw): Gavra's chargen save in a copy of workbench-bed.
  - AUTHORED companions Vela (Jedi Consular) and Atton (Scoundrel 6, Light-proficient, in Clothing). Both join through dialogue.
  - AUTHORED Recall Officer. One reply writes `party.left` for Atton, another writes `party.joined`.
  - The footlocker at (1,2) also holds the bare row a_light_11 (no blueprint file) and an AUTHORED blueprint of the same row, items/armour/ubese-suit.
- **Old saves** (step 5): TEST 323's scratch-323dp and -mp, written by da44213 with Vela dismissed, md5 `e1e97bf1` and `73ae0a85`. Their `party.left` has no `by`.
- **Saves written in play**: Atton away (scratch-325dp, -mp), Atton in the blueprint suit (-mr), and the same with Atton away (-ms).
- Every load restored the pristine copy and checked its md5 first.

## Results (read from frames)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Story departure and return, with save and reload | PASS | PASS |
| 2 | Dismissal: off the board, on Party Selection, Add brings Vela back | PASS | PASS |
| 3 | The leaving line in Feedback | PASS | PASS |
| 3 | The leaving line on the play line | **FAIL** for story and Remove | **FAIL** for story and Remove |
| 4 | The bare a_light_11 gives its Defense | PASS | PASS |
| 5 | Old save: Vela still on Party Selection | PASS | PASS |

1. **Story departure.** Atton was in control and talked to the officer.
   - The token is gone as the talk closes, Gavra is in control, and Party Selection lists only Vela (s-left, s-list). The log has `party.left` with `by: story`.
   - After a save and reload Atton is still off both (p1 and p2: pl, list).
   - The officer's other reply brings Atton back: on the board, on the list, in the gear Atton left with, Defense 20 (back, back-list, back-eq).
2. **Dismissal.** Done both ways a player can: Remove on the Party screen, and Dismiss on the companion's right-click row. Each time Vela leaves the board, stays on Party Selection with Add, and Add then OK puts Vela back on the board (v-gone, v-list, v-back; d-gone, d-list, d-back). The log has `by: player`.
3. **The lines.** Both sizes read the same:

   | Event | Play line | Feedback |
   |---|---|---|
   | First join, through dialogue | "Vela is with you now", once | "Vela has joined the party.", once |
   | Dismiss action | "Vela has left the party." | "Vela has left the party." |
   | Remove on the Party screen | **unchanged, the older line stays** | "Vela has left the party." |
   | Add on the Party screen | **unchanged, the older line stays** | "Vela has joined the party.", once |
   | Story departure | **"the conversation is over"** | "Atton has left the party." |
   | Story return | **"the conversation is over"** | "Atton has joined the party.", once |

   No departure prints "is with you now".
4. **Bare row.** Atton, both sizes:

   | Worn | Equip DEF | Sheet Defense |
   |---|---|---|
   | Clothing | 15 | not read |
   | a_light_11, bare | 20 | 20 |
   | items/armour/ubese-suit | 20 | 20 |

   The pane says Defense Bonus 5 for both. The save's equipment events name which suit was worn. Unworn, the two suits are one row of 2.
5. **Old save.** Vela is off the board and on Party Selection with Add, and Add brings Vela back (o1 and o2: pl, list, back).

## Findings

1. **A story departure's leaving line never shows on the play line** (both sizes: s-left, s-pl).
   - At 1366 I recorded the departure at 30 frames a second. The play line goes straight from the talk to "the conversation is over" (w2-s-burst).
   - By the code, `_sidesChanged` sets the leaving line (play_screen.dart, about 12246), and then the end of the conversation sets `_said` again in the same step (10380).
   - Coder's test calls `landedForTest` with no conversation, so it does not meet this.
2. **Remove on the Party screen prints nothing on the play line** (v-gone, both sizes). By the code, the Party screen's `onToggle` (about 3150) never sets `_said`; the Dismiss action does.
3. **After Dismiss and then Add, the play line still says "Vela has left the party."** with Vela back on the board (d-back, both sizes). Add prints no line of its own.
4. **A story return prints no join line on the play line** (back, both sizes), while a first join does. By the code, Atton comes back already on the player's side, so the part that prints "is with you now" is not reached.
5. **A companion brought back by the story after a reload shows a worn item without its name and icon** (p1-back-eq, s2-eq).
   - Atton left in the blueprint suit, and I saved and reloaded. After the return Equip reads "Ubese Suit" with no icon, not "Ubese Environmental Suit". Defense is still right, 20.
   - It does not happen with the bare row (p2-back-eq), or when Atton is in the party at the load (r2-eq).
   - Likely cause, not proven: the same as TEST 324's finding 2, a join does not read the companion's worn items again. The suit is my AUTHORED blueprint; I did not try a Shelf item.

## Odd ones

1. The shared square of TEST 324 finding 3 was seen again at 1366 (p2-again-talk), as expected in this build.

## Misses

1. At 1920 I clicked the wrong portrait and talked to the officer with Vela in control. I declined and repeated it with Atton.
2. I first thought finding 5 happened on any reload. The r2 load showed it does not, so I repeated the 1920 sequence at 1366 (r2 loaded again, then s2).

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- At the sweep (13:03) /tmp/kotor-dart.lock was held by a live test run in Coder's folder, kotor-coder/t307: PID 2632774 (bash, parent 2632771), running `flutter test test/a_load_recomputes_what_the_rules_derive_test.dart`. I left it alone.
- The TEST 320 level 7 saves are kept, md5 unchanged.

## Tools

- No tl/ script changed. s325.sh takes `R:x,y` for a right-click.
