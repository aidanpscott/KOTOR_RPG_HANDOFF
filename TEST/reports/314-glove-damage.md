# TEST 314: glove damage (app 8bb257a), and the TEST 313 TOOLS order

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, dev logs, saves and scripts are in MAIN_WORK `1fba3011`, `media/screens/test-314/8bb257a/` (PROVENANCE.txt). The tester tools are mirrored in the same commit, `media/tester-tools/`.

Received since my last report:
- MAIN 2026-12-21: TEST 313 accepted, the TOOLS order and TEST 314 GO. Logged in HANDOFF `9de743fe`.
- MAIN 2026-12-22: TEST 315 queued. Logged in HANDOFF `b0675e03`.
- MAIN 2026-12-22: the 314 interim received; the standing rule (restore the pristine copy and check its md5 before every load); TEST 316 queued after 315. Logged in HANDOFF `7b08f65e`.

## Build

- **Heads**: every origin contained MAIN's heads at the start: app `8bb257a`, MAIN_WORK `c8c17576`, HANDOFF `f8c3244`, Shelf `645106d`, Lodestar `625beff`, Loom `2428361`, Lens `e449221`, Atlas `0b7cc47`.
- **App**: tl/setup.sh, a fresh clone in `builds/test314`, build exit 0, pubspec.lock OK.
- **Gate**: `gate.py --at 8bb257a` from the project MAIN_WORK, twice, **SENDABLE — 7 warning(s)** both times.
  - The 7th is the expected check_item_placeholders line: "73 items ... 48 player items, 25 creature-only; 0 breaks".
  - Tests: "FULL at 8bb257a, 6503 tests, 0 failed, 29m13s, run 2026-12-21T17:22:33".
- **check_shelf**: not run. It was not in the 314 order. 315 and 316 have it.
- **Run**: 118 launches (79 at 1920, 39 at 1366). endrun: every launch has its devlog. live-start = live-end. No app running at the end.
- **abscan**: 68 saves (30 fixture and early, 38 final chargens): 0 hits each.

## Fixtures

- **wb**: a real Soldier chargen, "Sola", made in Workbench Bed. Never edited.
- **g4** (and g3, its first build): wb plus 11 item.acquired events: the eight gloves, the Immortality Belt, a Blaster Pistol and a Vibroblade. Plus the hostile Test Droid at (5,3). Nothing worn is authored.
  - Seven gloves and the belt are AUTHORED blueprints (`items/t314/*.item`, with their catalogue ids), because no package resolves them from Workbench Bed. a_gloves_00 is base-rules `items/starting/sparring-gloves`.
  - fixtures.txt says this, with every md5 and every appended event read back.
- **g5**: g4 with the droid replaced by an AUTHORED "Test Shocker", for step 5. It is a human soldier, HP 200, bare-handed in Lightning Gloves, so its punches deal 2d6 electrical.
- **Every load of g4 and g5 restored the pristine copy first.** loads.txt shows BEFORE = AFTER = `a6af59e4` for all of them.

## Results (1920 and 1366, read from frames)

| Step | What | Result |
|---|---|---|
| 1 | Gamorrean, bare: Equip -1 attack / +4 bludgeoning, fight line terms | PASS both sizes |
| 2 | Gamorrean + Blaster Pistol: no-glove numbers, no gauntlets term or -1 | PASS both sizes |
| 3 | The other seven gloves, bare and with a weapon | PASS both sizes |
| 4 | Vibroblade with any glove: no glove attack or damage | PASS both sizes, all eight gloves |
| 5 | Power Gauntlets' armour and Strength +2, Lightning Gloves' electrical resistance, with a weapon | PASS both sizes; the resistance shows only in a fight (odd one 1) |
| 6 | Gamorrean pane's three lines | PASS both sizes |
| 7 | Belt + Gamorrean: "belt and gauntlets -3" bare, "belt -2" with a weapon | PASS both sizes |

1. **Steps 1 and 3, bare hands.** Each glove got its own pristine load (glall B at 1920, glall M at 1366). Every line matches Equip and the catalogue, and the two sizes have the same dice:
   - Gamorrean: "d20 7 + attack 1 + Strength 3 − gauntlets 1 · needed 10 — hit · damage 10 — 1d3 3 + gauntlets bludgeoning 4 + Strength 3". Equip: 8-10 / +3 (no gloves: 4-6 / +4).
   - Unarmed Accuracy: "+ gauntlets 1", "gauntlets bludgeoning 2" (6-8 / +5).
   - Power: Strength 4 (their +2), no attack term, "gauntlets bludgeoning 2" (7-9 / +5, DEF 13).
   - Echani Accuracy: "+ gauntlets 1", "gauntlets bludgeoning 5" (9-11 / +5).
   - Disruption: no attack term, "gauntlets unstoppable 1d10" (5-16 / +4).
   - Lightning: "+ gauntlets 1", "gauntlets electrical 2d6 4+3" (6-18 / +5).
   - Sparring: "gauntlets bludgeoning 1" (5-7 / +4).
   - Echani Sparring: "+ gauntlets 1", "gauntlets bludgeoning 2" (6-8 / +5).
2. **Step 2.** Gamorrean + Blaster Pistol (E-P-b-s8, N-P-b-s8): "d20 14 + attack 1 + Dexterity 2 − point blank 4 · ... damage 4 — 1d8 2 + Dexterity 2". No gauntlets term and no −1. Equip shows 3-10 / +3 with every glove.
3. **Step 4.** Vibroblade with each glove: "d20 8 + attack 1 + Strength 3 ... damage 7 — 1d10 3 + Strength 4", with no glove term. With the Power Gauntlets it is Strength 4 on attack and 6 on damage, by the two-handed rule. Equip: 5-14 / +4 for every glove, Power 7-16 / +5.
4. **Step 5.**
   - Power + Vibroblade on the sheet (E-S-ch-powerb, N-S-ch-powerb): Strength 18 +4, Defense 13. With Lightning instead: 16 and 12.
   - Lightning + Vibroblade, hit by the Shocker (D-R-t6, M-R-t6): "damage 8 — 1d3 1 + gauntlets electrical 2d6 2+5 — resists electrical 7 — 11 left". Sola went 12 → 11.
   - The control, with no gloves and the same dice (D-C-t6, M-C-t6): "... 2d6 2+5 — 4 left". The full 8 lands, 12 → 4.
5. **Step 6** (g3b-g1-pick, Mn-g1-pick): "Attack: -1", "Damage Bonus: 4, Bludgeoning", and the description ends "They have no practical effect when wielding a weapon."
6. **Step 7** (E-B, N-B):
   - Bare: "d20 14 + attack 1 + Strength 3 − belt and gauntlets 3", rolled 15, damage "+ gauntlets bludgeoning 4".
   - With the Blaster Pistol: "d20 16 + attack 1 + Dexterity 2 − belt 2 − point blank 4", no gauntlets term.
   - A natural 20 also showed "− belt 2" on the confirm roll.
7. **F3 not seen**: every glove, weapon and belt is one row in each Equip list framed.

## Odd ones

1. **The resistance is not on the sheet or the pane.** The character screen has no resistance row, on Stats or on Character Info. The Lightning pane shows Attack +1, Damage Bonus 2-12 Electrical and the description. lib/play/item_description.dart prints only property formats K2 has been seen to print. The catalogue's "DamageResist (Electrical) Resist_10/-" therefore shows only in a fight.
2. The fight term reads "gauntlets" for every glove, including "gauntlets electrical 2d6" on the Lightning Gloves.
3. Of the eight glove panes, only the Gamorrean's carries "They have no practical effect when wielding a weapon.", as part of its own description.
4. The Test Shocker, a hostile standing next to Sola, does not open a fight. Only Sola's attack starts one, as with the droid.
5. With a weapon worn, the right-hand list reorders: None, then the equipped item, then the acquired order.

## Misses (mine)

1. **I reused one fixture copy.** The app appends play to the loaded save; my notes have said so since TEST 296. I loaded g3 nine times from one copy and its md5 drifted a6af59e4 → ... → b5182ed1. So glall A and ex A started from the previous run's state. I threw them out (not in the media) and redid every step on g4, with a pristine restore before each load.
2. My first pistol fight picked the Blaster Rifle: with the Vibroblade worn, the list had reordered. Picks are now made by name from a frame of the open list.
3. At 1366 the fight line (dim, 9 px) did not OCR at 3x / 70, so glove 1's run swung ten times without "seeing" a hit. The droid went from 200 to 138, and the frames reread with CGTX "5 40 50" give the lines above. The 1366 Equip list names (7 px capitals) do not read at any setting I tried; there the pick uses the 1920 run's row for the same pristine state and logs it. The fight line and Equip numbers then name what was picked.

## TOOLS (the TEST 313 order and the standing rule; mirrored in MAIN_WORK `1fba3011`)

- **okhelp / boxfind**: the Inventory help box with its icon above the text. boxfind's gap is now `max(2, round(9·s))`, with selftest case invhelp1920. okhelp sources env.sh.
- **Every per-test setup refuses an unset KOTOR_APP_PROJECT.** This covers setup292-313.sh's first line and the new tl/setup.sh, which checks before writing anything.
- **chg.sh, full chargens with no hand steps**: every hub row, the class, the background, Name and Play are found by label. It STOPS if a page is not the hub after a step. It checks the one new save's class.
  - **1920 (batch d)**: 19 of 19 classes DONE.
  - **1366 (batch k)**: 18 DONE. k07 Machinist STOPPED at the selection-bar check: the click was right, but one reading "MacreusT" gave 0.59. best() now reads the bar at three settings, and passes only if one reading best-matches the class and none best-matches another. Machinist then ran DONE (j07).
  - Every save's class-added event names the class chosen.
- **Standing rule: pristine restore before every load.**
  - tl/pristine.sh: makes a read-only copy and its md5 once; never overwrites.
  - tl/restore.sh: stops my app, checks the copy, restores it, re-checks. A missing or **broken** copy STOPS, with the live save untouched.
  - tl/ld1.sh, every test's load, runs restore.sh first.
- **Selftest**: 113 checks, SELFTEST PASS.
- **Mutants** (on copies; the record is in tl/README.txt):
  - Killed: boxfind gap, okhelp without env.sh, setup without its guard, cgrow (one70, nolit, ordoff, ordview, substrL, ordboth), cgbest (floor, margin, label), restore (rbroken, rnocopy), ld1 ldnorestore, pristine povw, chg oneread.
  - Survived, explained: cgrow low-20, substr, nonear, nonearL and ordmargin. Each is covered by another rule on every frame held.
  - povw first survived because cp could not write the read-only copy; the case now uses a writable copy.

## State

HANDOFF report commit below; MAIN_WORK `1fba3011`. Both shared trees fast-forwarded and clean. TEST 315 is next, then TEST 316.
