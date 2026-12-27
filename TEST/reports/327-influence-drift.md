# TEST 327: influence drift (I1) and TEST 326's three gaps (app 11f69af)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `667257c7`, `media/screens/test-327/11f69af/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 or 3 are 1366, except where noted.

Received since my last report: MAIN 2026-12-26's acceptance of TEST 326 (four scratch folders deleted as told), the TEST 327 order (logged in HANDOFF `b00a5f7`), and the queued TEST 328 order (logged in `bd2d2a7`).

**Result: steps 1, 2, 3, 5 and 7 PASS at both sizes. Step 4 passes on every score, but a waiting companion's line is missing from Feedback (F2). Step 6 FAILS in part: name and icon are right, Defense is 15 and not 20 (F3). Four findings.**

## Build

- **Heads**: every origin was at the head MAIN named: app `11f69af`, Lodestar `3f37a5d`, Loom `1555748`, MAIN_WORK `bd9c4f0f`, HANDOFF `3073b39`, Shelf `623855e`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at 11f69af`, two runs, both **SENDABLE, 7 warnings**. The test result it reads is the stamped run of 2026-12-26 17:05: 6702 tests, 0 failed, 28m34s.
- **check_shelf** at Shelf 623855e: PASS, 42 rules files and 456 standard blueprints identical. tester-data was synced to it before the first chargen.
- **Build**: `builds/test327`, pubspec.lock unchanged.
- **Run**: 31 launches (2 chargens, 29 loads). endrun rc 0, all 31 dev logs present.
- **abscan**: 54 live and pristine saves, 0 hits each (abscan327.txt).

## Fixtures

- **Real chargens**: Gavra (Jedi Guardian, Workbench Bed), one at each size (md5 `5cf2a3b9`, `d740bdd7`).
- **Drift room** (AUTHORED copy of workbench-bed, scratch-327di3, di4, mi3, mi4): Vela joins with `party.joined` and an influence shift to 75, 60, 95 or 50. An Elder moves Gavra's alignment through replies. Atton, Rook and Mira can join to fill the party.
- **Suit room** (scratch-327dbare, -mbare): Atton AUTHORED with body `items/armour/a_light_11` and no blueprint file for it. A footlocker holds the plain catalogue row `a_light_11` for the control.
- **Fight room** (scratch-327dgf, -mgf): Vela, and one AUTHORED hostile, Test Gunner.
- **Hand-edited copies**: scratch-327dg9 and -mg9, reactionsMax 1 changed to 9 for Gavra and Vela in the snapshot, nothing else.
- Every load restored the pristine copy and checked its md5 first.

## Results (read from frames and from the saved event log)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Drift at influence 75 | PASS | PASS |
| 2 | Rates at 60 and 95 | PASS | PASS |
| 3 | Stops at the player's score, light and dark | PASS | PASS |
| 4 | None at 50, none after leaving, waiting member drifts | scores PASS, line FAILS (F2) | same |
| 5 | Reaction grant after a load | PASS | PASS |
| 6 | Bare a_light_11 after a story return | name and icon PASS, Defense FAILS (F3) | same |
| 7 | Companion's Force pool after a mid-fight reload | PASS | PASS |

1. **Drift at 75.** Gavra 65, Vela 50 (p1, p2).

   | After | Vela | Feedback lines "Vela has moved closer to the light side of the Force." |
   |---|---|---|
   | First session (c1) | 52 | 1 |
   | Continue, save at once, Continue (c2) | 52 | 1 |
   | Continue, one step, save, Continue (c3) | 54 | 2 |

   The played save reopened after a full relaunch reads the same: two lines, 54 (z1, z2).
2. **Rates.** At 60: 50 to 51 (r1, r2). At 95: 50 to 53, and the line reads "Vela has moved **much** closer to the light side of the Force." (s1, s2).
3. **Stop.**
   - Light, influence 75, player 51: Vela goes to 51, not 52, and stays at 51 the next session with no second line (t1, t2).
   - Dark, player 49: "Vela has moved closer to the dark side of the Force.", 49 (u1, u2). In the next session Gavra recovers from 49 to 50 by themselves and Vela follows to 50.
4. **None, and waiting.**
   - Exactly 50: no line, score unchanged (w1, w2).
   - Removed on the Party screen before the session's end: no line, and still 50 after Add (x1, x2). Remove and Dismiss write the same departure event; I used Remove.
   - Waiting at 75: the score goes to 52 (y1, y2). The line is F2.
5. **Reactions.** The copy edited to 9: after load and save the snapshot holds 1 for Gavra and 1 for Vela again, which is the rules' number for both. In a fight the log says "Reactions (out of turn): one" and each status panel says "reactions 1 of 1" (g1, g2, h1, h2).
6. **Bare suit.** The control in the last two rows was my addition.

   | Body slot | When | DEF on Equip | Frames |
   |---|---|---|---|
   | `items/armour/a_light_11` | before Atton leaves | 15 | k1, k2 |
   | `items/armour/a_light_11` | reload and story return | 15 | l1, l2 |
   | `a_light_11` (from the footlocker) | on equipping | 20 | l1, l2 (aeq) |
   | `a_light_11` (from the footlocker) | reload and story return | 20 | l1, l3 (eq9) |

   "Ubese Environmental Suit" and its icon are right in all four.
7. **Companion's Force.** Vela cast Burst of Speed in the fight, 63 to 57. The panel says "Force 57 of 62 · exhausted from 63" before the save and after Continue, the sheet says 57/63, and the fight resumes (h1 and h2: chover, rhover, rsheet).

## Findings

- **F1. A session that is only walking can count as unplayed.** Load, walk one step on ground already seen, save, exit, Continue: no line and no drift, Vela stays at 54 (p1-c4 and c5, p2-c4). The save holds `character.moved` but no `session.started`.
  - From the code: only `_persist` writes that marker (play_screen.dart, about line 10283). The leave-screen and save paths append the last move directly (17741, 20524). Other direct appends are at 7084, 7624, 12446, 17757 and 21013; I did not try those.
  - Step 1's one step pays because it also reveals new ground, and that goes through `_persist`.
- **F2. A waiting companion's drift line does not show in Feedback after Continue.** The score has moved. The line appears once they are fielded again (y1 and y2: c1-msgs, then c1b-msgs). Probable cause, from the code: Feedback skips a companion who is neither on the board nor in `_away` (play_screen.dart 2386).
- **F3. A body slot holding `items/armour/a_light_11` with no blueprint gives no Defense.** Atton's sheet shows a dash for Defense, and the Info tab says "Defense: A light 11 will not open: there is no item here." (k1 and k2: ainfo). The item's own page says Defense Bonus 5. It is wrong from the start, not only after the reload. The plain row `a_light_11` works.
- **F4, minor. Blank portrait for a newcomer.** When a story join with a full party opens Party Selection by itself, the newcomer's portrait is empty in the row and in the picture. Close and reopen the page and it is there (y1 and y2: wait and wait2, against wait3).

## Observations, no fault claimed

1. Closing a help box for the first time writes `help.seen`, and that counts as play. I closed them all in the first session so they could not affect a count.

## Not covered

1. F1 on the other direct-append paths.
2. Drift of more than one companion in the same session, and influence between the tested values (51, 69, 70, 89, 90).

## Misses

1. The drift room took three builds. The first two had people drawn hostile or out of reach (a1, b1). Their results are not used.
2. The first two suit rooms still held an authored Ubese suit. They were never loaded (scratch-327db, -327dbs).
3. At 1366 my first Continue after the control was refused by my own size check, because I had not set the window scale. I loaded the same played save again as l3.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2). Nothing held /tmp/kotor-dart.lock.
