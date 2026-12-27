# TEST 328: Heed, the reverse pull (I2) (app 59587f8, which contains 80ff743)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `8155b024`, `media/screens/test-328/59587f8/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: nothing new. The TEST 328 order was logged in HANDOFF `bd2d2a7`.

**Result: steps 1, 2, 3, 5 and 7 PASS at both sizes. Step 4 FAILS in part: a waiting companion can be heeded, but the player can be moved the wrong way (F1). Step 6 FAILS in part: Heed is in the right place, but the player's name and portrait cover it (F2).**

## Which build, and why not 80ff743

- Coder pushed I3 (app `59587f8`, Lodestar `e651c0c`, Loom `90e1616`) after the order was written. The order says to use the latest origin that contains the named heads, so I played `59587f8`.
- `gate.py --at 80ff743` now says **DO NOT SEND** (12 blocking failures, 4 checks crashed), twice. Its test stamp cannot be cited, because that run used Lodestar cc79a0b and the shared tree is now at e651c0c.
- Between the two hashes the app's `lib` differs by one line, the band a dialogue gate reads. Heed's code is the same.
- The two chargens were made with a build of `80ff743`, before I read that gate result. Everything after them was played on `59587f8`.

## Build

- **Heads**: app `59587f8`, Lodestar `e651c0c`, Loom `90e1616`, MAIN_WORK `667257c7`, HANDOFF `f5360d9`, Shelf `623855e`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at 59587f8`, two runs, both **SENDABLE, 7 warnings**: 6717 tests, 0 failed, 28m56s, run 2026-12-26 20:10.
- **check_shelf** at Shelf 623855e: PASS, 42 rules files and 456 standard blueprints identical. tester-data was synced first.
- **pubspec.lock**: the build rewrote one line, dropping the quote marks around Lodestar's hash. The hash is the same. My md5 check fails on it.
- **Run**: 14 launches (2 chargens, 12 loads). endrun rc 0, all 14 dev logs present.
- **abscan**: 20 live and pristine saves, 0 hits each (abscan328.txt).

## Fixtures

- **Real chargens**: Gavra (Jedi Guardian, Workbench Bed), one at each size (md5 `8dbdc585`, `158ee875`).
- **Room** (AUTHORED copy of workbench-bed): Vela joins with `party.joined` and an influence shift of 25 or 24. An Elder moves Gavra's alignment by story shifts, and can bring Atton at influence 75, or Atton, Rook and Mira to fill the party.
- **Vela's alignment**: default 50 (scratch-328dh, -mh), AUTHORED 20 (-dhd, -mhd), AUTHORED 80 (-dhw, -mhw).
- Every load restored the pristine copy and checked its md5 first.

## Results (read from frames and from the saved event log)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Heed at 75 | PASS | PASS |
| 2 | Once per session per companion | PASS | PASS |
| 3 | The three refusals | PASS | PASS |
| 4 | A waiting companion | can be heeded PASS, direction FAILS (F1) | same |
| 5 | Add and Remove after Heed | PASS | PASS |
| 6 | Layout | position PASS, covered FAILS (F2) | same |
| 7 | Toward dark | PASS | PASS |

1. **Heed.** The line shows under Add and once in Feedback, the arc on the player's sheet moves with the score, and Vela stays at 50.

   | Player before | Vela | Line | Player after | Frames |
   |---|---|---|---|---|
   | 35 | 50 | "You have moved closer to the light side of the Force." | 36 | c h1, s0, s1 |
   | 65 | 50 | "You have moved closer to the dark side of the Force." | 64 | a h1, s0; a2-s1, a1-c1 |

2. **Once per session** (a1, a2).
   - Second press: "You have already heeded Vela this session.", no move (h2).
   - Save, exit, Continue: Heed works again, 64 to 63 (s2h1), then refuses again (s2h2).
   - Atton, at 75, is heeded in the same session, 63 to 62 (ath, l).
3. **Refusals.** Nothing moved and no event was written in any of them.
   - Influence 74: "Vela is not close enough to you to sway you." (b h1).
   - After Vela left: "Vela is not travelling with you." (a l-heed). I used Remove and OK, not the Dismiss action.
   - Player and Vela both at 50: "Vela stands where you do in the Force." (c same).
4. **Waiting.** Vela AUTHORED at 80, party full, Gavra at 65, so Heed should move Gavra toward the light (w1, w2).

   | When | Vela | Line says | Gavra |
   |---|---|---|---|
   | First session (h1) | waiting | dark | 65 to 64 |
   | After Continue (h2) | waiting | dark | 64 to 63 |
   | Next session, after Add (h4) | fielded | light | 63 to 64 |

   Vela's sheet reads 77 at the end (w2-z-vela), so Vela was on the light side of Gavra throughout.
5. **Add after Heed.** With the line showing, the button goes Remove, Add, Remove and the slot count follows (a add1, add2). Remove and OK then took Vela out of the party (a l-rem, l-ok).
6. **Layout.** Heed is right of Select Behavior and inside the page. See F2.
7. **Toward dark.** Vela AUTHORED at 20, Gavra 65: the line says dark, 64, Vela stays at 20 (e h1, s0, s1).

## Findings

- **F1. Heeding a waiting companion can move the player the wrong way.** The table in step 4 shows it. Probable cause, from the code: `_alignmentStandingOf` (play_screen.dart, about line 2297) looks for the companion on the board or in `_away`. A waiting one is in neither, so it returns the default 50, without the authored start or any drift.
  - By the same code, a player at exactly 50 would be told a waiting companion "stands where you do", whatever that companion's score. I did not play that case.
- **F2. The Heed button is covered.** The player's name and class ("Gavra", "Jedi Guardian 1") are drawn over the label, so "Heed" cannot be read, and the portrait covers the button's right end (a1-party, a1-hov, a2-hov). It does take clicks, on the label and at its left edge.

## Observations, no fault claimed

1. Heed's line under Add is small and dark red, the same as a refusal, also when the pull worked.
2. After OK, a "Dark Side Points Gained" or "Light Side Points Gained" box opens over the play screen.
3. Once Vela has left the party, the earlier line "Vela has moved closer to the light side of the Force." is gone from Feedback (a l-msgs). This looks like TEST 327's F2.
4. An influence shift in the same reply as a join is dropped when the party is full, because the newcomer is not fielded. The code does this on purpose and logs it. An author could be caught by it.

## Not covered

1. Heed during a fight or while the party is locked.
2. The Dismiss action itself (see step 3).
3. I3's band hysteresis, which is in this build but was not ordered.

## Misses

1. My first waiting fixture gave Vela the influence while the party was already full, so it was dropped (observation 4). Runs f1 and f2 prove nothing about step 4; w1 and w2 replace them.
2. In a1 the box in observation 2 took the clicks meant for the next part, so the 64 there is read after Continue (a1-c1), when Vela had already drifted to 52. a2-s1 has the reading straight after Heed.
3. I started w1's load a few seconds before f2 had ended. f2's last two clicks were refused, and f2 had ended before w1 finished loading.
4. In w1 and w2, frames s1 to s4 marked "v" show Atton or Rook, the first portrait, not Vela.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2). Nothing held /tmp/kotor-dart.lock.
