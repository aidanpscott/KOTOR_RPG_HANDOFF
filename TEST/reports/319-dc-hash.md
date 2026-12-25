# TEST 319: the D/C hash and TEST 318's fixes (app 2cefe58)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `e3a4f36e`, `media/screens/test-319/2cefe58/`. Frame names are given in brackets; w1, w1v, w1x and f1 are 1920, w2, w2v and f2 are 1366.

Received since my last report: MAIN 2026-12-24's acceptance of TEST 318 with rulings, and MAIN 2026-12-24's TEST 319 order (logged in HANDOFF `dc3d3d1`).

**Result, the same at both sizes: steps 2, 4 and 6 to 11 PASS. Steps 1, 3 and 5 each FAIL in one part: the previewed part's name is not shown, the Character sheet does not name the emitter, and a crystal's own pane still prints a property twice.**

## Build

- **Heads**: every origin contains the heads MAIN named: app `2cefe58`, Shelf `43fe67e`, MAIN_WORK `9bc8a42d`, HANDOFF `ac1b972`, Lodestar `2058877`, Loom `2943379`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at 2cefe58`, four runs. Runs 1 and 2 said DO NOT SEND because of me (Miss 1). Runs 3 and 4 said **SENDABLE, 7 warnings**: 6615 tests, 0 failed, 27m25s.
- **check_shelf** at Shelf 43fe67e: PASS, 42 rules files and 456 standard blueprints identical. tester-data has 0 diffs against it.
- **Build**: `builds/test319`, pubspec.lock unchanged.
- **Run**: 9 launches (2 chargens and 7 loads), 5 at 1920 and 4 at 1366. endrun: "all 9 launches have their log".
- **abscan**: 22 live and pristine saves, 0 hits each (abscan319.txt).

## Fixtures

- **Real chargen** (chg319.sh): Gavra, a Jedi Guardian, made at 1920 and again at 1366.
- **Bench room** (scratch-319dw, -319mw): Gavra's save in a copy of workbench-bed. AUTHORED: a Vibration Lens, Crude Phobium Emitter and Inertial Inhibitor in footlocker (3,2); Vela (Jedi Consular 6, no gear), who joins through dialogue; Bram (Soldier 4, Gamorrean Wargloves and Inertial Inhibitor), in the save by one party.joined; Dressa, a merchant with four sabers and a Vibroblade.
- **Played saves**, written through Options after play: scratch-319dwv and -319mwv under Vela, scratch-319dwg and -319mwg2 under Gavra. scratch-319mwg is a second Vela save (Miss 4).
- **Fight** (scratch-319df, -319mf): the played Gavra saves with an AUTHORED Test Gunner at (5,3).
- **Loads**: every load restored the pristine copy and checked its md5 first (loads.txt, fixtures.txt).

## Results (read from frames)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | OK: the part's icon in its box; the pane shows the saber with Defense Bonus: 1 | PASS | PASS |
| 1 | OK: the part's name | **FAIL** | **FAIL** |
| 1 | Leave without Assemble, reopen: box empty, the saber's own pane | PASS | PASS |
| 2 | Red gate line before Assemble | PASS | PASS |
| 3 | Defence 1 higher when wielded, nothing when only carried | PASS | PASS |
| 3 | The sheet names "Expert Deflection Emitter 1" | **FAIL** | **FAIL** |
| 3 | The fight's Defence | PASS | PASS |
| 4 | Fencing Emitter and Kunda Lens reported; a penalty lowers Defence | PASS | PASS |
| 5 | Each property once on the fitted saber | PASS | PASS |
| 5 | Each property once on the crystals' own panes | **FAIL** | **FAIL** |
| 6 | Companion's Equip page before a slot is picked | PASS | PASS |
| 7 | Saber colours: footlocker, buy list, sell list | PASS | PASS |
| 8 | Inventory's portrait block, Vela then Gavra | PASS | PASS |
| 9 | Control after a reload: Vela, and Gavra | PASS | PASS |
| 10 | Breakdown list | PASS | PASS |
| 11 | A companion's Armor on gauntlets and belt | PASS | PASS |

1. **Preview** (s1-ok, s1-leave, s1-reopen). After OK the Emitter box shows the emitter's icon, the pane shows the Lightsaber with "Defense Bonus: 1" and "Blaster Bolt Deflection: +4", and the button reads Assemble. The name is Finding 1.
2. **Gate line** (vb-prev): "Vibration Cell has no effect: it needs the Weapon Focus: Melee Weapons feat." in red, with Assemble not yet pressed.
3. **Defence** (eq-list, eq-ls-on, sheet1, f1-t*, f2-t2-7). DEF 15 with the upgraded saber carried and 16 with it wielded, on Equip and on the sheet. The fight's line: "Defense base 10 + Dexterity 2 + armor 1 + Expert Deflection Emitter 1 + class 2 = 16". At 1366 the gunner's shot at her read "needed 16", a miss. The sheet is Finding 2.
4. **Other parts** (em-fencing, em-crude, ln-*, eq-*). Worn values are Gavra's DEF, 15 without a part:

| Part | Defense line | Other lines | DEF worn |
|---|---|---|---|
| Expert Deflection Emitter | Defense Bonus: 1 | Blaster Bolt Deflection: +4 | 16 |
| Fencing Emitter | Defense Bonus: 1 | Blaster Bolt Deflection: -2; Damage Bonus: 1, Energy | 16 (read at 1366 only, Miss 3) |
| Synthesized Kunda Lens | none | Blaster Bolt Deflection: +1 | not worn |
| Vibration Lens | Defense Bonus: -1 | Attack: -1; Damage Bonus: 1-8, Energy | 14 |
| Crude Phobium Emitter | Defense Bonus: -3 | On Hit Properties: Slow DC 14 25% for 2 Rounds | 12 |

   A penalty does lower Defence.
5. **Crystals** (cr-jen, cr-jen-prev, cr-rub, cr-rub-prev). On the fitted saber each property prints once: Rubat "Damage Bonus: 1, Energy" and "Attack: +1"; Jenruax "Blaster Bolt Deflection: +5" and "Damage Bonus: 2, Energy". With an emitter fitted too, the saber has two deflection lines, +4 and +5, one from each part. The crystals' own panes are Finding 3.
6. **No-gear page** (v-eq): "No equipment is recorded for Vela — a companion is a blueprint in the roster and carries none" and "You cannot equip or remove an item from this slot." are both at the top of the list box, clear of the head slot, Config 2's left hand and Switch Weapons.
7. **Colours** (f32-box, store, sell-ls, sell-weap): Lightsaber blue, Double-Bladed red, Short green in all three places.
8. **Inventory** (v-inv, g-inv): Vela's portrait, name and class with Vela in control; Gavra's after switching back. Other pages are Finding 5.
9. **Reloads** (w1v-play, w1v-named-play, f1-play and the w2v, f2 frames): both the Auto Save row and the named "vela" row load under Vela. Gavra's save loads under Gavra. All were written after play.
10. **Breakdown** (bd-all, bd-weap, bd-arm, bd-misc): no Training Lightsaber and no wielded Lightsaber. The Inertial Inhibitor and Advanced Stabilizer Gloves are under Armor.
11. **Bram** (bram-eq, bram-sheet, f1-t*, f2-t1-7): DEF 14 on Equip and on the sheet. The fight's line: "Defense base 10 + Dexterity 1 + gauntlets 3 = 14".
   - The term's name is the item type, "gauntlets", not "Gamorrean Wargloves". Its value is 3.
   - Only the best counts: the belt's 1 is not added. Gavra wearing the same belt with the emitter saber also stays at 16.

## Findings

1. **After OK the previewed part's name shows nowhere** (step 1; s1-ok, w1-s1-hover). The box has the icon, the label under it still says "Emitter", the panel below is empty and hovering shows nothing. workbench_screen.dart:481 fills only LBL_TITLE (the item) and LBL_SLOTNAME (the slot); LBL_PROPERTY is never filled.
2. **The Character sheet shows Defence as a bare total** (step 3; sheet1, sheet1-info). It reads 16 and names no term, on Stats or on Character Info. "Expert Deflection Emitter 1" is named only in the fight's line. If the order meant the fight's line, step 3 passes.
3. **A crystal's own pane still prints a property in two wordings** (step 5; cr-jen, cr-rub). Jenruax: "Blaster Bolt Deflection: +5" and "Blaster Deflection: +5", "Damage Bonus: 2, Energy" and "Damage: +2". Rubat: "Damage Bonus: 1, Energy" and "Damage: +1". The new rule in partLines (item_description.dart:80) is used for fitted parts only. I did not check whether K2's own pane repeats them too.
4. **The store buys the saber Gavra is wielding, and she keeps it** (outside the steps; sell-pick, sell-done, sold-eq, both sizes). The sell list offers it as "1 (replaces Lightsaber)". Selling it took credits from 100 to 595, and it was still in her hand with DEF 16. The sell list and the sale read `_carriedItems` (play_screen.dart, about 2690 to 2770); breakdown reads `_unwornBag`. store_screen.dart is not in this hash's diff, so it is probably older.
5. **Journal, Messages, Party Selection and Map show Gavra's portrait block with Vela in control** (outside the steps; w1x-v-*, w2-v-*, both sizes). Equip, Inventory, Character, Abilities and Options show Vela's. The four pages pass `_me?.handle` (play_screen.dart 3144, 3234, 3259, 24357), where the Inventory now passes `_activeTag ?? _me?.handle`.

## Odd ones

1. **With Vela in control the Inventory marks Gavra's gear as Equipped**, under Vela's portrait.
2. **Vela joining writes "Vela reached level 2." to "level 6."** in the Messages log.
3. **Visas Marr's Lightsaber is in Gavra's bag but not on the sell list.** I did not look up why.
4. **Party Selection shows no portrait for Bram** in the row or the frame, while the footer has it. Bram is my authored companion, so it may be the fixture.

## Misses

1. **Gate runs 1 and 2 said DO NOT SEND because of me.** I pushed the order's log line and did not fast-forward the shared HANDOFF. After an ff-only to dc3d3d1, runs 3 and 4 were SENDABLE.
2. **At 1920 I looted (3,2) before (1,2)**, and Bram blocked the way back. I led with Bram and then switched to Gavra again.
3. **At 1920 I fitted the Fencing Emitter to Visas Marr's Lightsaber**, which Gavra can't wield, so its worn value was read at 1366 only.
4. **At 1366 my first "asgavra" save was made with Vela still in control**, because Options was still open. I kept it, switched to Gavra and saved again as "gavra2".
5. **At 1920 no "needed 16" was read.** Both of the gunner's shots were natural 20s, and Gavra fell in round 2.
6. **Three 1366 frames are named one row off**: w2-eq-db-on shows the Blaster Pistol, w2-eq-sh-on the Lightsaber and w2-eq-tr-on the Short Lightsaber. The values above are read from the right frames.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- At 20:47 /tmp/kotor-dart.lock was held by Coder's live test run: PID 997610 (bash, parent 997547), cwd kotor-coder/t307/KOTOR-RPG-APP, running test/zz_debug_fits_test.dart. That is a normal run, so I left it alone.

## Tools

- No tl/ script changed. chg319, mkfx319, s319, sv319, fight319, load319, hold319, u319, media319 (.sh) and px319, stack319, sheet319 (.py) are in the media folder's scripts/.
