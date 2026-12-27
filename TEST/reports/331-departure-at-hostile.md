# TEST 331: departure at Hostile, Heed in a fight, fights from a player's line, long names (app 396b6c6)

Real game on my Xvfb `:2`, Loom on a temporary Xvfb `:3`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `a58d6cd9`, `media/screens/test-331/396b6c6/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: TEST 330 accepted with two rulings, and this order (logged in HANDOFF `57ea053`). TEST 332 arrived during the run; it is logged as queued (`6b0691a`) and not started.

**Result: steps 1 to 9 and 11 PASS at 1920 and 1366. Step 10 FAILS at both sizes (F1).**

## Finding

**F1. A companion who turned Hostile just before a mid-scene quit never leaves (step 10).**

- **Played**: Vela at 50. The Elder's reply takes 30 (to 20, Hostile) and the talk goes on. I ended the app there, by its PID, because the top bar is hidden during a talk and there is no Exit. The shift is in the save.
- **After Continue**: Vela is still in the party, as ordered (X cont, p1).
- **Next conversation**, ended with "Nothing.": Vela stays. Still on the board and on Party Selection, no leaving line in Feedback, no `party.left` in the save (X b-ok, p2, s1).
- **Next fight**, from a fresh copy of the same save: the Elder dies, Vela stays, the same four readings (Y x, p2, s1).
- **Expected**: the order says Vela leaves at the end of the next conversation or fight. INFLUENCE-01 §13 says "the next scene's end reads from the older start".
- **Cause, read in the code, not proved by a change**: the start of the scene is `_sceneStart` in the app's `lib/play/play_screen.dart`, which lives in memory only. After Continue the next scene sets a new start (`_sceneStart ??= _log.length`, lines 10133 and 14910). Lodestar's `hostileDepartures` (`lib/src/influence.dart`) wants a band that was not Hostile at the start, and by then it already is. By that code Vela would stay until they leave Hostile and enter it again.

## Build

- **Heads**: app `396b6c6`, Lodestar `6489c85`, Loom `29cd33f`, MAIN_WORK `cb862d14`, HANDOFF `cf706ea`, Shelf `623855e`, Lens `e449221`, Atlas `0b7cc47`. Each was the latest origin at the start.
- **Gate**: `gate.py --at 396b6c6`, two runs, both **SENDABLE, 7 warnings**: 6745 tests, 0 failed, 28m31s, run 2026-12-27 09:27.
- **check_shelf** at Shelf 623855e: PASS, 42 rules files and 456 standard blueprints identical. tester-data was synced first.
- **pubspec.lock**: 62 resolved packages unchanged, Lodestar at `6489c85`. The file's md5 did not change this time.
- **Run**: 36 app launches (4 chargens, 32 for loads and relaunches). endrun rc 0, all 36 dev logs present.
- **abscan**: 36 live and pristine saves, 0 hits each (abscan331.txt).

## Fixtures

- **Real chargens**, one of each at each size: Gavra (Jedi Guardian 1; md5 `e048b53e`, `e5ef78db`) and Bastila Shan Revanchista (Soldier 1; `170cc6e4`, `6e2f667d`). All on Workbench Bed.
- **Rooms** (AUTHORED copies of workbench-bed). Vela is placed with role = "companion" and wears `a_light_11`. An Elder (12 VP) has the replies.
  - Steps 1, 2, 5, 10: lost 30; lost 20; lost 30 and the talk goes on; lost 30 with `encounter.began`; `encounter.began` only.
  - Steps 3, 4: Vela with `story_bound = true`, a reply gated band = "hostile", and a reply that joins with `story_bound = false` and then takes 30.
  - Steps 6, 7: a reply that gives 25 influence and moves Gavra to 65, a fight reply, a `party.locked` reply.
  - Step 11: Atton and Rook, one with `a_light_11` and one with `items/armour/a_light_11`, and a second room with the forms swapped.
- Every load restored the pristine copy and checked its md5 first.

## Results (read from frames and from the saved event log)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Departure at Hostile | PASS | PASS |
| 2 | Control at Wary | PASS | PASS |
| 3 | Story-bound stays | PASS | PASS |
| 4 | Story-bound cleared by a join | PASS | PASS |
| 5 | A talk that becomes a fight | PASS | PASS |
| 6 | Fight from a player's line | PASS | PASS |
| 7 | Heed in a fight, Heed when locked | PASS | PASS |
| 8 | Long names | PASS | PASS |
| 9 | Loom | PASS | PASS |
| 10 | Quit mid-scene | **FAIL** | **FAIL** |
| 11 | Attacks on both armour forms | PASS | PASS |

1. **Departure** (D). Play line "the conversation is over · Vela has left the party.", the same sentence in Feedback. Vela is off the board and Party Selection is empty. The bag shows the same five rows before and after, with no Ubese suit. The save has `party.left` with by = "influence". All of it holds after save and Continue.
2. **Control** (C, A1). Lost 20 (to 30, Wary): Vela stays, no leaving line. A second lost 20 in the next talk (to 10): Vela leaves.
3. **Story-bound** (V). Vela stays after lost 30. The band = "hostile" reply is absent before the shift and shown after it.
4. **Freed** (J). "Vela has joined the party. · Vela has left the party.", then off the board, with `party.left` in the save.
5. **Talk into fight** (G). The fight starts at once, Vela stays through it and strikes the killing blow. After it: "... dies · Vela has left the party.", the Feedback line, the same bag. The "Influence Lost: Vela" box waits until the fight is over.
6. **Player's line** (T f-act0). The closing reply with only `encounter.began` starts the fight with the Elder.
7. **Heed** at influence 75.

   | Case | Line | Alignment | Frames |
   |---|---|---|---|
   | in the fight | "That cannot be done while there are enemies nearby.", red | stays 65, no shift in the save | T h |
   | after the fight | "You have moved closer to the dark side of the Force.", teal | 65 to 64 | T h2 |
   | party locked, no fight | the same, teal; Remove is grey | 65 to 64 | L h |

8. **Names** (N). On Party Selection "Bastila Shan Revanchista" is whole, on one line, smaller, right of Select Behavior with a small gap. On Equip and Inventory it is whole at normal size.
9. **Loom** (loom- frames, loom-packages/).
   - New Creature: ticked writes `story_bound = true`; not ticked writes no line (checked at 1920).
   - The wizard has a box for each field, four for a join and three for a shift. The file holds `{ kind = "party.joined", subject = "vela.bench.11", from = "characters/vela", role = "companion", story_bound = false }` (true at 1366) and `{ kind = "companion.influence-shifted", companion = "characters/vela", side = "lost", tier = 4 }`.
11. **Armour** (P, W). On their turns Atton and Rook both read "Defense base 10 + Dexterity 1 + armor 5 + class 2 = 18" in both forms. The Elder's attacks on Atton are the same line for line with the plain form and the path form: at 1920 an 18 hits and 14 misses, at 1366 a 21 hits and 17 misses.

## Observations, no fault claimed

1. During a conversation, a click on the board walks the player away and the talk stays open (Q1 a-act, a-mid).
2. Loom's wizard, with the shift's required boxes left empty, writes the reply without the effect and says nothing (wiz1366).
3. In Loom, "+" at conversations right after Write goes back to the "new-conversation" tab that is still open, showing the one just written.
4. At 1366 Heed's lines nearly touch the rule under them, about one pixel apart (T2 h, L2 h). In the same size the initiative portraits lie over the top edge of the board (G2 a-act).
5. The grey scrollbar of TEST 330 is still there while the Messages Log scrolls, now also seen at 1366 (P2 log2, W2 log2). Coder's fix is in TEST 332's build.

## Not covered

1. An attack on Rook. The Elder never chose Rook, so I swapped the forms between Atton and Rook instead (step 11).
2. Quitting in the middle of a fight. Step 10 quit in a conversation only.

## Misses

1. A wrapped reply moved the rows, so A1 clicked "lost 20" for "lost 30", and S1 clicked step 4's reply. D1 and V1 replace them; A1 counts for step 2.
2. An extra OK click walked Gavra off in R1, K1 and Q1. T1, L1 and X1 replace them. The same click voids the fight half of X1 and X2, which Y1 and Y2 cover.
3. F1 (the run, not the finding) left the Influence Lost box open over the checks. G1 replaces it.
4. My first Loom wizard try at 1366 clicked above the shift's boxes. wiz1366b replaces it.

## Machine

- After the run no app, Loom, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2). The temporary Xvfb `:3` is stopped.
- /tmp/kotor-dart.lock was held at 11:50 by Coder's mutation run: PID 43389 (`one_at_a_time.sh flutter test`, in kotor-coder/t307/KOTOR-RPG-APP), parent 34279 (`mut.py`). I left it alone.
