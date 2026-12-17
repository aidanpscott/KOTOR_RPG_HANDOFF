# TEST 303: popup fixes, gate cite, ranged hash 1, O9

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, sheets, both gate outputs, dev logs, fixture saves, the edited copies and the driver scripts are in MAIN_WORK `a785aafc`, `media/screens/test-303/221fd2a/` (PROVENANCE.txt).

Received since my last report:
- MAIN 2026-12-17: the ka-eq-body cause and fix ACCEPTED (eqbody.sh is the Equip driver from now on); the MISS order on writes into shots/<TN>/; the TEST 303 GO.

## The write fix (MISS order)

MAIN_WORK `b8b58b9d`, `media/tester-tools`:
- tl/env.sh makes `shots/t$TN` and stops unless it is a writable folder. It also defines `wr()`, a checked append.
- fx.sh, rl.sh, ld1.sh, esc290.sh, okhelp.sh and fx301.sh check every write into the folder and stop on a failed one. fx.sh writes its fixtures.txt line before it moves the new dir into place.
- selftest.sh section 8 has six cases: a missing folder is made; a file in its place stops; a read-only folder stops; an fx control run; fx stops on an unwritable fixtures.txt and leaves nothing; ld1 stops on an unwritable loads.txt with no relaunch and no click.
- selftest: 56 PASS. Five broken copies (B1-B5) all fail it. B5 (no -d/-w check) survived until I added the read-only case.

## Build

- **Heads**: app `221fd2a`, Lodestar `262757b`, Shelf `2d7f1db`, Loom `6de51e2`, Lens `e449221`, Atlas `0b7cc47`. MAIN_WORK `b8b58b9d` (mine, on Coder's `ff3dfd7d`), HANDOFF `e5bb4a6` (mine, on Coder's `96391db`). Every origin contains Coder's head.
- **App**: a fresh clone in `builds/test303`, exit 0. pubspec.lock OK.
- **check_shelf at 2d7f1db**: 37 rules files and 166 standard blueprints, all identical. I fast-forwarded tester-data's packages clone from c0c09a3 to 2d7f1db.
- **Gate**: `scripts/gate.py --at 221fd2a` twice from the project MAIN_WORK. Both runs gave **DO NOT SEND** with one blocking failure, `check_engine_pin.py` (Loom pins Lodestar `37f8e35`; Lodestar main is `262757b`).
  - Tests line: "FULL at 221fd2a, 6345 tests, 0 failed, 25m33s, run 2026-12-16T22:28:45". **It cites the 22:28 FULL, as expected.**
  - 6 warnings, the same six as TEST 302.
  - This is the same class as TEST 299 F3 (the Loom lock), which was ruled right to run past, so I ran the test.
- **Scripted first steps**: teststart made an empty devlog folder. live-start equals TEST 302's live-end, and live-end equals live-start. 15 launches on wbtest; endrun: "all 15 launches have their log". 15 loads, each BEFORE md5 = AFTER md5, with frames.
- **Sizes**: 1920x1080 and 1366x768 (`s-` tags), fresh dirs per load, drivers source tl/env.sh.

## Fixture

Scratch copies only; every md5 is in `fixtures.txt`.
- b7, b5 (+ s-): tester-force-dark `efc7fb84`; endar-spire trooper-challenge's "sir-i-did" line edited (b7: twelve item.acquired; b5: quest.flag-set quest "q" flag "f" + credits 25).
- p1 (+ s-): pazaak-ten `a69727ac`.
- w1, ja: wb-296 `a31ae7bc`; s-w1, s-ja: wb-s296 `3143efa8`; ka `2b87398e`, s-ka `a678782d`.
- Step 4d: w1d (HP 30), w1e (HP 200) and s-w1e (HP 200), made from the post-fit saves (w1 `ac1c35e9`, s-w1 `0cdc09ad`). ion-vs-droid's droid-target was added to the scratch workbench-bed at [4,1] (a01-bench `696a1988` -> `f3dc9dee`).

## Results

| Step | 1920 | 1366 |
|---|---|---|
| 1 b7 batch | PASS | PASS |
| 2 pazaak loss | PASS | PASS |
| 3 b5 | PASS | PASS |
| 4a bench tabs | PASS | PASS |
| 4b slots | PASS | PASS |
| 4c scope +1 | PASS | PASS |
| 4d ion / massive | vs droid 1d4 PASS; no confirmed critical | PASS: confirmed critical with massive 2 |
| 4e grip refused | no grip offered (only visible refusal) | same |
| 5 O9 ja/ka | PASS | PASS |

**Step 1** (b7):
- 1920: frame 408x232 at (756,423)-(1163,654), centred. 8 text lines, the last 9 px above OK. OK 840-1079 (240). Stripe 0 yellow px; app.log flutter error/overflow 0.
- 1366: frame 407.8x232.0 at 1080 scale, OK 171 native = 240.5, last line 9.8 above OK, stripe 0, app.log 0.
- The footlocker's 13-item Received box also grew to fit.

**Step 2** (p1 vs pazaak/22):
- 1920: frame from (770,483), 379x114. OK side edges 839-1078 = 240 on row 557, height 39. Words 17 above OK. Fill (8,10,10). Icon 794-825 x 501-532, the same as K2.
- 1366: frame from 770.6 at 1080 scale. OK 171 native (240.5), height 39.4, words 16.9 above, fill (8,10,10).
- Still off from K2 (sheets/cmp-step2-p1-vs-k2.png):
  - the frame corner radius: K2 reaches x=770 after 8 rows, ours after 4;
  - the OK's rounded ends: K2 reaches 839 after 11 rows, ours after 5; OK straight line ours 841-1076, K2 844-1073;
  - K2's fill is see-through over the scene (0,5,5)/(8,10,10)/(0,0,0); ours is flat (8,10,10);
  - the words box: ours 894-1049, K2 894-1047.

**Step 3** (b5), both sizes:
- One row, "Credits Received: 25"; no Journal row.
- app.log: `⚠ content: a quest line names the quest "q", which this package does not have: no Journal entry was shown`.
- verify: `⚠ verify: Endar Spire — In the conversation "trooper-challenge", the line "sir-i-did" names the quest "q", which this package does not have: nothing can show in the Journal for it.`

**Step 4** (w1 / s-w1):
- Footlocker: search 6 vs 13; "took 13 things".
- Baseline Equip, pistol in hand: attack +3, damage 3-10.
- a: the bench opens on Ranged (lit) listing only Blaster Pistol. Melee lists only Vibroblade. All, Lightsaber and Armor are dimmed, and a click on All is pixel-identical at both sizes.
- b: box 1 (left) Targeting lists only the Accuracy Scope; box 2 (middle) Firing Chamber only the Broadening Chamber; box 3 (right) Power Pack only the Ion Charger. This matches 31/32/33 by TEST 293's melee layout.
- c: the scope pane says "Attack: +1". After fitting, Equip attack is +4 (from +3) at both sizes.
- d: the charger pane says "Damage Bonus vs Droid: 1-4, Ion"; the chamber pane says "Massive Criticals: 2". All three parts fitted, Equip +4, 3-10.
  - Every hit: "1d8 N + vs droid 1d4 N + Dexterity 2". 1920: w1d HP 30; w1e HP 200 over 40 rounds, 22 hits, one natural 20 not confirmed.
  - 1366, s-w1e r14: "rolled 20 ... hit · threat confirmed: rolled 19 ... damage 19 — 2d8 6+3 + vs droid 2d4 3+1 + Dexterity 2×2 × 2 critical + massive 2 · 76 left" (s-w1e-r14.png).
- e: no ranged box ever lists a grip, though the bag holds Agrinium, Contoured, Basket Hilt and Zabrak grips. That is the only refusal visible.

**Step 5** (O9, eqbody.sh), ja (main hand) and ka (body), both sizes:
- open: no box; red row; OK grey.
- Down: focus on None, OK teal, no box. Up onto the row: the box opens (1366: (292,313)-(616,466)).
- Cancel, then reopen: no box. A click on the row: the box opens.

## Findings

1. The fight line never says "ion". The charger pane says "Damage Bonus vs Droid: 1-4, Ion", but the line only says "vs droid 1d4" (TEST 294's Verpine line said "1d10 ion + 1d10 vs droid").
2. The upgradesel pistol pane does not show the fitted parts.
3. item.part-fitted events name the item two ways. The first says "items/weapons/blaster-pistol"; the second and third say "items/weapons/blaster-pistol#1".

## Odd ones

1. The droid's last line shows negative HP: "-5 left · dies" (1920), "-2 left · dies" (1366).
2. Both endar devlogs say "⚠ content: your record names no weapon".
3. On a confirmed critical the vs-droid die is doubled too (2d4). I am reporting it, not judging it.
4. A droid out of a fight says "walk into them to act"; a bump starts the fight.

## Misses

1. My `| head -1` on fx303 closed the pipe; wr failed and fx removed the ka fixture. That was the new check working. I reran without head and logged all 12 fixtures.
2. A click on None in the Equip overview did nothing; you have to open the slot first.
3. A pgrep -f wait loop matched its own shell. I stopped it and waited on the output file.
4. End Turn alone skipped the attack; you have to pick slot 1 (Shoot) and then the droid.
