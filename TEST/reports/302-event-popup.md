# TEST 302: the event popup

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, comparison sheets, esc290's frames, both gate outputs, dev logs, fixture saves, the edited dialogue copies and the driver scripts are in MAIN_WORK `f7b9bd61`, `media/screens/test-302/0f434b6/` (417 files, PROVENANCE.txt). The Esc guard changes are mirrored in `media/tester-tools` in the same commit.

Received since my last report:
- MAIN's acceptance of TEST 301, with the rulings on its odd ones and misses, the Esc ruling and the TEST 302 GO with Coder's heads (logged HANDOFF `0c81ea2`).

## Build

- **Heads**: app `0f434b6`, Shelf `c0c09a3`, Lodestar `37f8e35`, Loom `6de51e2`, Lens `e449221`, Atlas `0b7cc47`, MAIN_WORK `257a8b2e` (mine, on Coder's `3479044b`), HANDOFF `0c81ea2` (mine, on Coder's `6e5d688`). Every origin contains Coder's head.
- **App**: a fresh clone in `builds/test302`, built debug, exit 0. pubspec.lock OK.
- **Gate**: `scripts/gate.py --at 0f434b6` twice from the project MAIN_WORK. Both runs:
  - state MAIN_WORK 257a8b2e · HANDOFF 0c81ea2 · KOTOR-RPG-APP 0f434b6 · Lodestar 37f8e35 · Loom 6de51e2 · Shelf c0c09a3 · Atlas 0b7cc47 · Lens e449221;
  - **SENDABLE**, FULL at 0f434b6, 6333 tests, 0 failed (run 2026-12-16T11:31:39);
  - 6 warnings, the same six as TESTs 300 and 301: check_citations, audit_docrefs, check_item_names, check_event_producers, check_player_strings, audit_superseded.
- **Scripted first steps**:
  - teststart made an empty devlog folder.
  - live-start equals TEST 301's live-end, and live-end equals live-start.
  - 18 launches, each on wbtest from launch, each with its devlog. endrun: "all 18 launches have their log".
  - 17 loads, each with a BEFORE and AFTER md5 (all equal) and its frames. The 18th launch (s-b1) had no load (see misses).
- **Sizes**: 1920x1080 and 1366x768 (`s-` tags). Every load has its own fresh dir. Drivers source tl/env.sh.

## Fixture

All scratch copies; the live saves and the Shelf are untouched. Every md5, every dialogue edit and the save's lines after each talk, read back from the save, are in `fixtures.txt`.

- **Steps 1-3, 5-7**: tester-force-dark (Noxa, `efc7fb84` before and after; alignment from three tier-5 dark shifts, so about 5 before the batch, and no move clamps). dlg302.sh gives the trooper's "sir-i-did" line (reply 3) an effect list. [Leave.] then ends the talk.
  - b1 (and s-b1r, b6): `character.xp-awarded` 500, `alignment-shifted` tier 3 dark, tier 1 light.
  - b2: XP 500, tier 3 light, tier 1 dark.
  - b3: tier 2 light only. b4: tier 2 dark and tier 2 light (equal moves, 2 and 2).
  - b5: `quest.flag-set` (quest "q", flag "f", the shape the_event_popup_test.dart uses; endar-spire has no quests) and `item.acquired` credits 25.
  - b7: twelve `item.acquired`, eleven Endar Spire weapons and robes, and Clothing.
- **Step 4**: Pazaak Ten (tester-pazaak, `a69727ac`, 442 credits). A friendly game for credits at the shown wager (40), the ten side cards, then Stand on every turn until the match is lost. The save holds `pazaak.ended` result lost, wager 40, and `item.lost` credits 40.
- **Step 8**: a fresh copy of tester-force-dark (m1, s-m1).

## Results

Everything below is read from frames. Sizes are in 1080 terms. popm302.py measures the frame by its long teal lines, the icons as blobs in the icon column, and the words' rows. The same tool reads k2-pazaak/22 as (770,483)-(1148,596), 379x114, the box MAIN gave.

**Step 1: dark the larger. PASS at both sizes.**
- The rows are packed in this order: "Experience Points (XP) Received: 500" (XP icon), "Dark Side Points Gained" (red), "Light Side Points Gained" (teal), "Net Dark Side Shift" (red).
- Icons: round, 32 wide, 24 from the frame's left, rows 37 apart (36.6 / 38.0 at 1366).
- Words: at 124 from the frame's left.
- Frame: 490x224, centred (959.5 of 960); 1366: 489.4x225.
- OK: 166 below the frame's top, 16 under the last line, 20 above the foot.
- No popup while the talk was open (reply3 frames). It shows 0.6 s after [Leave.].
- Beside the Kreia photo (sheets/cmp-step1-dark.png): the same row order, round icons, words in one column, and OK under the last row. K2 also shows the "Kreia" name tab and two influence rows, which our game has no source for.

**Step 2: light the larger. PASS at both sizes.**
- The same rows, with "Net Light Side Shift" and the teal icon in row 4 (sheets/cmp-step2-light.png).
- The same measures as step 1.

**Step 3: light only, and equal. PASS at both sizes.**
- b3: one row, "Light Side Points Gained" (teal), and no Net row. Frame 378x114, the same box as the pazaak one.
- b4 (2 and 2): "Dark Side Points Gained" and "Light Side Points Gained", and no Net row. Frame 378x150.
- At 1366: the same rows, 379.7x112.5 and 379.7x149.1.

**Step 4: pazaak loss. PASS at both sizes.**
- One row, "Credits Lost: 40" with the credits icon, centred.
- 1920 frame (771,483)-(1148,596), 378x114, against k2-pazaak/22's (770,483)-(1148,596), 379x114.
- 1366 frame 270x80 native (379.7x112.5).
- Icon 32 high (31 wide at 1920), 24 from the left, 18 below the top: the same as K2.
- Lost by play: two sets to the opponent, Stand every turn. The match's end then the talk ("Up for another?" / "Not now." / [Leave.]) then the popup.
- Differences beside pazaak/22 (sheets/cmp-step4-pazaak.png):
  - frame 1 px narrower (our left edge at 771, K2's at 770);
  - the words 2 px lower (rows 514-522 against K2's 512-520), so 15 above OK against K2's 17;
  - OK narrower. By its side edges ours spans 844-1075 (232x39), K2's 839-1078 (240x39). The rows match (538-539 and 575-576 in both).
  - our backdrop fill (0,12,10) against K2's (8,10,10).

**Step 5: quest step with credits. PASS at both sizes.**
- Row 1 "Journal Entry Added" (Journal icon), row 2 "Credits Received: 25" (credits icon), packed (37 apart). OK 16 under the last line.
- Frame 378x150; at 1366 379.7x149.1.

**Step 6: OK hover, Enter, Esc. PASS at both sizes.**
- At rest the OK border is (29,119,99) and the words (47,196,165). That is K2's pazaak/22 OK exactly for the border; K2's words are (49,196,165).
- Pointer on OK at 0.5 and 1.5 s: border and words lit (196,196,176); at 1366 (192,192,172).
- Pointer off: back to (29,119,99) / (47,196,165) (sheets/cmp-step6-hover-*.png).
- Enter closed the popup (b1, s-b1r).
- Esc through esc290: SENT, after: gone, on b6 and s-b2. The first try, on b2, was refused because the guard did not know the popup then (see misses).
- The owner's Kreia photo shows its hovered OK with a white border and grey words. It is a phone photo, so I did not compare colours.

**Step 7: a long item list. FAIL at both sizes (finding 1).**
- The words "Item(s) Received:" and the twelve names wrap, but the box does not hold them.
- Flutter's debug stripe "BOTTOM OVERFLOWED BY 54 PIXELS" is drawn across the list (39 at 1366).
- The last two lines run down over OK and through its "OK" word.
- The frame widens to 408 (1366: 407.8).

**Step 8: TEST 301 step 4's Esc, on the widened guard. PASS at both sizes.**
- Map, then top-bar Inventory, then esc290: "SENT (menu: top bar, 7 teal buttons and 1 lit; after: gone)", and the next frame is the play view.
- Map, then top-bar Abilities, then esc290: the same.
- The guard refused on the play screen before and after.

## Findings

**1. A long Received list overflows its box and runs over OK (step 7, both sizes).**
- b7: twelve items received in one batch. At 1920 the popup draws "BOTTOM OVERFLOWED BY 54 PIXELS" (39 at 1366) in Flutter's yellow-and-black stripe across the list.
- The list's last two wrapped lines ("Rifle, Blaster Carbine, Jedi" / "Robe, Clothing") are drawn over OK, through its word. Nothing in app.log says so.
- Frames b7-pop.png, s-b7-pop.png, sheets/cmp-step7-long-list.png. The batch is in fixtures.txt. The order asked for the list to wrap inside the 96-high box with OK below it.

## Odd ones

1. **A long list widens the frame.** The b7 frame widens to 408, though the list wraps anyway (Coder's PROVISIONAL item 40 (c): a row longer than the frame widens it).
2. **The Journal row shows for a quest flag the package does not have.** b5's flag names quest "q" in a package with no quests, the shape Coder's own test uses. That is what I could reach here; a real quest step was not run.
3. **The overflow is not logged.** It is drawn, but app.log and the scratch dir have no "overflowed" line.
4. **Unpushed shared-tree commits (both trees).** The shared HANDOFF has the same: `9df2e19` (18:46) is not on origin, and it sits under my report commit. After my MAIN_WORK push, the shared MAIN_WORK did not fast-forward. It holds two commits by another session, not on origin: `15b6fe67` (ranged weapon slots) and `c540af40` (MAIN's log of the popup slice and TEST 301, 17:34). My `f7b9bd61` sits on origin's `257a8b2e`, so the next push from that tree needs a pull first. I left it as it was.

## Misses

1. **The Esc guard did not know the popup.** On b2 at 1920, esc290 REFUSED ("no picker, help box or top bar"). I added a popup clause to tl/escguard.py, backed by a new tl/popfind.py:
   - the popup is found by its frame: a closed teal (29,119,99) rectangle holding one centred OK, 200-260 wide, 30-45 high and 14-26 above the foot;
   - esc290 takes "popup" before, "none" after, as SENT;
   - then b6 and s-b2 sent and closed the popup.

   This goes past the ruling, which named help box frames and the top bar only, so I ask MAIN to accept or undo it.
   - Selftest: 48 checks, SELFTEST PASS. Popup at 1920, at 1366, and at 1366 with the pointer on the lit OK: sends. Popup with its OK blanked, and moved 250 px right: refuses.
   - Mutants, on copies, each failing at its own check:
     - M23 no popup clause;
     - M24 no OK needed;
     - M25b OK not centred;
     - M26 the lit test back at 180 (the 1366 lit OK is (170,172,154) once scaled).
   - Two tries were dropped, because a mutant showed that the code they added was never tested:
     - a frame-centre test (M25 survived: the OK's centring refuses the same frames);
     - a bottom-line coverage search (M27 survived). I had blamed the pointer for breaking OK's line; the 1366 miss was the lit threshold only.
2. **The ruled top-bar clause.** As ordered:
   - selftest cases: Inventory 1920 and Map 1366 send; play 1366 and a conversation at 1920 refuse;
   - the broken copy without the top-bar check (M21) fails on both refusals; M22 (no clause) fails on the sends.
   - The old panel1366 case, the 1366 inventory description panel, now sends as a menu. It is still not read as a box.
   - Corpus rerun on the final guard against TEST 301's copy: 452 frames, 59 changed, all none→menu (54 labelled N, 5 unlabelled). I looked at all 59; each is a menu with K2's top bar. No box verdict changed.
3. **My first pazaak reader missed the set box.** At `0f434b6` the box's border is a darker brown (77,66,37) than TEST 256's, so the reader read the open box as the table. It clicked Stand 118 times on the first set's box; the box takes all input, so nothing changed. I widened the reader (brown border, dark inside), checked it on TEST 256's frames at both sizes, and went on from the open box. The stuck frames are kept (PROVENANCE says which).
4. **The 1366 runner was stopped once.** I had left out the pazaak ending. s-b1's dir had one launch with no load, so s-b1r is a fresh copy.
5. **popm302 measures OK by its straight top line** (226-228 wide). The side edges give 232, which is the number to use beside K2's 240.

## State

MAIN_WORK `f7b9bd61`, HANDOFF (this report and TESTER-STATE). No app running. Neither shared tree fast-forwarded, and both are clean. Each holds another session's unpushed commits, which my pushes now sit beside: MAIN_WORK `15b6fe67` and `c540af40`; HANDOFF `9df2e19` (18:46, "ranged hash 1 and O9 at app 103e137") (odd one 4). Idle for MAIN's reply.
