# TEST 330: retest of the nine findings of TEST 327 and 328 (app d391351)

Real game on my Xvfb `:2`, Loom on a temporary Xvfb `:3`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `c4dac396`, `media/screens/test-330/d391351/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: TEST 329 accepted with two rulings and the pubspec.lock instruction, and this order (all logged in HANDOFF `59af458`).

**Result: all eight steps PASS at 1920 and 1366. No new finding.**

## Build

- **Heads**: app `d391351`, Lodestar `6b893c7`, Loom `74b26b7`, MAIN_WORK `12b76b26`, HANDOFF `c912fc9`, Shelf `623855e`, Lens `e449221`, Atlas `0b7cc47`. Each was the latest origin at the start.
- **Gate**: `gate.py --at d391351`, two runs, both **SENDABLE, 7 warnings**: 6728 tests, 0 failed, 28m18s, run 2026-12-26 23:45.
- **check_shelf** at Shelf 623855e: PASS, 42 rules files and 456 standard blueprints identical. tester-data was synced first.
- **pubspec.lock**: the setup script now compares every package's version, hash and resolved ref before and after the build, and only records the file's md5. 62 packages unchanged, Lodestar at `6b893c7`. The md5 did not change this time. The check passes on TEST 329's rewritten lock file and fails when a ref is changed. Selftest of the scripts: PASS.
- **Run**: 18 app launches (2 chargens, 16 loads). endrun rc 0, all 18 dev logs present.
- **abscan**: 20 live and pristine saves, 0 hits each (abscan330.txt).

## Fixtures

- **Real chargens**: Gavra (Jedi Guardian, Workbench Bed), one at each size (md5 `50764204`, `b95e19a9`).
- **Rooms** (AUTHORED copies of workbench-bed):
  - Steps 1, 2, 5a, 7: Vela at alignment 80. An Elder shifts Gavra's alignment, brings Atton, Rook and Mira, and calls Vela back.
  - Steps 4, 5b: the same room, Vela at the default 50.
  - Step 6: Atton with body `items/armour/a_light_11`, Rook with `a_light_11`, all other stats the same. No blueprint file for the suit exists anywhere.
  - Step 8: TEST 329's room with larger shifts and a "trusted" gate.
- **Loom**: two copies of workbench-bed that differ only in Vela's conversation, plus name and id (loom-packages/).
- Every load restored the pristine copy and checked its md5 first.

## Results (read from frames and from the saved event log)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Heed with a waiting companion | PASS | PASS |
| 2 | Heed's button and lines | PASS | PASS |
| 3 | Loom's warning | PASS | PASS |
| 4 | Walking-only sessions | PASS | PASS |
| 5 | Feedback lines stay | PASS | PASS |
| 6 | Path-form suit | PASS | PASS |
| 7 | Newcomer's portrait | PASS | PASS |
| 8 | Large band jumps | PASS | PASS |

1. **Waiting companion.** Vela joined at influence 75, was removed, three others filled the party, and the Elder called Vela back, so Vela joined waiting.

   | Player before | Line | Player after | Vela's sheet | Frames |
   |---|---|---|---|---|
   | 65 | "You have moved closer to the light side of the Force." | 66 | 80 before waiting | W h1, s0, s1 |
   | 50 | the same | 51 | 80, fielded after Heed in the same session | V h1, s1 |

   After the next Continue Vela's sheet reads 78, two points of drift toward 66 (W c1b).
2. **Button and lines** (W hov, h1, h2, party). Heed is the right half of Add's row, and its label reads in full. Name, class and portraits are clear of it, also with a full party. The move's line is teal, "You have already heeded Vela this session." is red. Both stay clear of the rule below them.
3. **Loom Verify.** Neither package has a problem counted against it ("No problems found.").
   - One line (loom-together): "Warning, vela. In the conversation "vela", the line "join" brings characters/vela into the party and moves their influence. If the party is full they join waiting, out of the party, and the shift is dropped (INFLUENCE-01 §9); move the shift to a later line."
   - Two lines (loom-apart): no warning.
4. **Walking only.** Influence 75, player 65 (P). The first step revealed new ground, so the later three are the test.

   | Session | Left by | In the save | Vela after Continue | Frame |
   |---|---|---|---|---|
   | step on seen ground | save, exit | session.started, then character.moved | 54 to 56, one more line | c3 |
   | step on seen ground | save, exit | the same | 56 to 58, one more line | c4 |
   | step on seen ground | exit without saving | the same | 58 to 60, one more line | c5 |
5. **Feedback.**
   - Waiting: "Vela has moved closer to the dark side of the Force." is there after Continue while Vela still waits (W c1).
   - Leaving: Vela (Dismiss on the token's menu) and Atton (Remove on Party Selection) each had one drift line. Both lines remain after they left, and after save and Continue (T s2, c2).
6. **Suit.** Atton (path form) and Rook (plain form) agree everywhere.
   - Before any fight, right after joining: "Ubese Environmental Suit", DEF 18 on Equip and Defense 18 on the sheet (B aeq, req, rsh, sh2).
   - On each one's turn in a fight: "Defense base 10 + Dexterity 1 + armor 5 + class 2 = 18" (B w1 to w4).
   - The Elder's attacks on Atton: 15 and 16 miss and 18 hits at 1920, 17 misses and 18 hits at 1366 (B log frames).
7. **Portrait.** Party Selection opens by itself. Vela's portrait is in the row from the first frame, and in the large picture as soon as the row is picked (N open0, pick). The page opens with Atton, the first row, picked.
8. **Band jumps** (H).

   | Shift | Replies shown |
   |---|---|
   | to 95 | bonded, greater 74 |
   | 95 to 73 | confidant |
   | back to 95 | bonded, greater 74 |
   | 95 to 72 | trusted |
   | 72 to 10, then 10 to 73 (my addition) | none of the four; then trusted, not confidant |

## Observations, no fault claimed

1. While the Messages Log is scrolled with the mouse wheel at 1920, a grey scrollbar shows beside the teal one (B1 log61 to log63). It is gone when scrolling stops.
2. The order says to dismiss from the sidebar. In the code, Dismiss is only in the token's right-click menu (`_openMenu`, reached from the board's tiles), so I used that.

## Not covered

1. An attack on Rook. The Elder never chose Rook, so Rook's armour in the fight is read from Rook's own Defense line only.
2. The two rulings of TEST 329 (Heed refused in a fight, a fight from a player's line), which Coder has not built yet.

## Misses

1. Q1, my first try at step 5b, left Party Selection's help box open, so Remove never happened. T1 replaces it. Q1's Dismiss half agrees with T1.
2. G1, my first try at step 8, left the "Influence Gained" box open, so its gate frames are void. H1 replaces it.
3. In B1 my first six End Turn clicks landed below the button (u1 to u6).

## Machine

- After the run no app, Loom, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2). The temporary Xvfb `:3` is stopped.
- /tmp/kotor-dart.lock was held at about 09:05 by a FULL of Coder's: PID 3893615 (`one_at_a_time.sh flutter test`), run from kotor-coder/t307/KOTOR-RPG-APP. I left it alone.
