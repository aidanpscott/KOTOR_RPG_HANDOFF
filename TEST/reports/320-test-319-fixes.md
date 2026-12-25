# TEST 320: TEST 319's fixes (app 1527acf)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `623aca76`, `media/screens/test-320/1527acf/`. Frame names are given in brackets. w1, l1, l3, r1 and d1 are 1920; w2, l2, r2 and d2 are 1366. d is the droid.

Received since my last report: MAIN 2026-12-24's acceptance of TEST 319 with rulings (logged in HANDOFF `536730e`), and MAIN 2026-12-25's TEST 320 order (logged in `6721ea9`).

**Result: all seven steps PASS at 1920 and at 1366. Two new findings outside the steps, both about a companion after a level-up.**

## Build

- **Heads**: every origin contains the heads MAIN named: app `1527acf`, Shelf `a35bbc0`, MAIN_WORK `e8d814df`, HANDOFF `e78a220`, Lodestar `2058877`, Loom `2943379`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at 1527acf`, two runs, both **SENDABLE, 7 warnings**: 6626 tests, 0 failed, 27m26s.
- **check_shelf** at Shelf a35bbc0: PASS, 42 rules files and 456 standard blueprints identical.
- **Build**: `builds/test320`, pubspec.lock unchanged.
- **Run**: 16 launches (6 chargens, two of them stopped, and 10 loads), 9 at 1920 and 7 at 1366. endrun: "all 16 launches have their log".
- **abscan**: 34 live and pristine saves, 0 hits each (abscan320.txt).
- **Rules the app played**: the first 1920 loads (w1, l1) ran on Shelf 43fe67e's base-rules, not a35bbc0's (Miss 1). Everything else in the results ran on a35bbc0's.

## Fixtures

- **Real chargens**: Gavra, a Jedi Guardian, and T3-47, an Astromech Scout, each made at 1920 and again at 1366.
- **Bench room** (scratch-320dw, -320mw; droid -320dd, -320nd): the chargen save in a copy of workbench-bed. AUTHORED in footlocker (1,2): Pinpoint Scope Mark I, K1's Jenruax, Sparring Gloves, Echani Sparring Gloves, Fortitude Package (a_imp1_02), Droid Optimized Interface. In (3,2): a second Blaster Pistol. Gavra's room also has Vela (Jedi Consular 6, a Lightsaber and Advanced Stabilizer Gloves), who joins through dialogue; Bram (Soldier 4, Gamorrean Wargloves and Inertial Inhibitor), in the save by one party.joined; and Dressa, a merchant.
- **Level-up** (scratch-320dx, -320mx): the played saves, plus AUTHORED experience for Vela and the Cybernetic Implantation feat for Gavra.
- **Loads**: every load restored the pristine copy and checked its md5 first (loads.txt, fixtures.txt). Vela's level 7 saves were reloaded at both sizes (r1, r2).

## Results (read from frames)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | The slot-name bar names the picked part, or the slot with nothing or None | PASS | PASS |
| 2 | K2's Jenruax and Rubat panes: each property once | PASS | PASS |
| 3 | The store leaves the worn pistol alone | PASS | PASS |
| 4 | Journal, Messages, Party Selection, Map: the portrait of whoever is in control | PASS | PASS |
| 5 | A companion's Inventory: their worn kit, then the bag | PASS | PASS |
| 6 | One join line, no run of levels; a later level is announced | PASS | PASS |
| 7 | A droid can't wear the gloves or the implant; an organic can | PASS | PASS |

1. **Slot bar** (p-boxes, p-ok, p-none, p-ok2, p-box3, p-rem, s-ok).
   - Pistol: "Targeting" with nothing picked, "Pinpoint Scope Mark I" after OK, "Targeting" again after None. The second box reads "Broadening Chamber Mark I".
   - Lightsaber: "Expert Deflection Emitter".
   - None over a fitted scope reads "Targeting". So does a pistol reopened with its scope already fitted (p-fitted): the bar names a new pick only.
2. **Crystals** (jen-a, jen-b, rubat).
   - K2's Jenruax: "Blaster Bolt Deflection: +5" and "Damage Bonus: 2, Energy", once each.
   - Rubat: "Damage Bonus: 1, Energy" and "Attack: +1", once each. The Attack line comes after "Special: Upgrade Item, Lightsaber".
   - **K1's Jenruax still repeats.** It has the same two lines, then one run-on paragraph: "Special: Upgrade Item, Lightsaber Damage: +2 Blaster Deflection: +5 The refined form of Opila, ...".
3. **Store** (sell-all, sell-weap1, sell-weap2, sell-pick, sell-done, sold-eq, sold-inv). The worn pistol and worn gloves are not listed. With a second pistol in the bag it is offered once, cost 55, "In Inventory 2 (replaces Blaster Pistol)". Selling it took credits from 100 to 155, and the worn one is still in hand and marked (Equipped).
4. **Portraits** (v-jour, v-msgs, v-party, v-map, then g-jour, g-msgs, g-party, g-map): Vela's portrait, name and class on all four, and Gavra's on all four after switching back.
5. **Inventory** (b-inv, v-inv, v-inv-w, g-inv). Bram: Gamorrean Wargloves and Inertial Inhibitor. Vela: Advanced Stabilizer Gloves and Lightsaber, with the bag's own copies as separate plain rows. Gavra's worn pistol, robe, treads and Echani gloves are not in either list, and come back as (Equipped) in Gavra's own.
6. **Messages** (v-msgs, l1-msgs, l2-msgs, l1-msgs2, l2-msgs2): "Bram has joined the party." and "Vela has joined the party.", with no level lines, also after a save and reload. After the level-up in play: "Vela reached level 7.", once.
7. **Wearers** (d1-hands, d1-impl, d2-hands, d2-impl; l3-hands, l3-sg-on, l3-impl-on, w2-hands-on1, w2-hands-on2, l2-impl-on).
   - T3-47 carries both pairs of gloves and the Fortitude Package, and Equip offers none of them. The Droid Optimized Interface is offered in Hands and in Implant (N3), and was worn in Implant.
   - Gavra wears both pairs of gloves. The Fortitude Package is refused for the missing Cybernetic Implantation feat (impl-pick); with the feat it goes on, and Fortitude reads +6.

## Findings (both outside the steps, both sizes, and still there after a reload)

1. **A companion's Force pool does not grow with a level.** Vela reads 63/63 at level 6 and still 63/63 at level 7 (l1-v-sheet7, l2-v-sheet7, r1-sheet, r2-sheet). By the rule in Lodestar pools.dart, level 6 is 12 + 8 + 5x5 + 3x6 = 63 and level 7 is 12 + 8 + 6x5 + 3x7 = 71. `_companionForcePoolFor` (play_screen.dart:17864) passes `pc.level`, the blueprint's level, where `_companionClassLevelFor` has the current one. The cause is from reading the code; I did not test a change.
2. **After the level-up Vela's Vitality reads 44 of 44 on the play view's line and 40/44 on the Character sheet** (r1-p0 and r1-sheet, r2-p0 and r2-sheet). One of them is wrong; I did not work out which.

## Odd ones

1. **Only one pick is held at a time in Upgrade.** With the scope picked and not yet assembled, picking a Broadening Chamber in the next box emptied the scope's box and dropped its Keen line (w2-p-ok1b, w2-p-ok2). Seen at 1366; at 1920 the scope was already assembled. The code keeps a single pick, so this follows from TEST 318's R1. I don't know what K2 does.
2. **The chargen's own Training Lightsaber sells for 0**, and shows "In Inventory 0" while it is in the bag (sell-tr1). It and the footlocker's Training Lightsaber are two rows.
3. **The Inventory's Armor tab does not list gloves or belts** (w1-v-inv-a), while the workbench's breakdown list puts them under Armor.

## Misses

1. **The first 1920 pass ran on old rules.** My tester-data packages, which every scratch is copied from, were one Shelf commit behind, and I had checked only the Shelf clone.
   - The droid showed it: it could wear both pairs of gloves (dr1 frames, void).
   - The difference is a35bbc0's own change: the eight wearer lines in items.toml, and the interface's slot in equipment.toml.
   - I synced the rules and replayed step 7 at 1920, both halves. Steps 1 to 6 at 1920 were not replayed, since neither change touches them. The whole 1366 pass ran on the right rules. load320.sh now refuses a fixture whose base-rules differ from the Shelf's.
   - Three of the four finished chargens (both of Gavra's, and the droid's at 1920) were also made on the old rules. The fixtures built from them have the right ones.
2. **Two droid chargens stopped because of my script.** At 1920 I typed a name an astromech can't have; at 1366 the screen reader misread "Equipment". Both were run again from the start.
3. **A few clicks landed on the wrong page** (l2 in Personal Notes, w2's first v-inv behind a help box). I redid them, and the frames named above are the right ones.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- At 07:59 /tmp/kotor-dart.lock was held by Coder's live test run: PID 1351342 (bash, parent 1351340), cwd kotor-coder/t307/KOTOR-RPG-APP, running flutter test -j 3 test test_archive. That is a normal run, so I left it alone.

## Tools

- No tl/ script changed. The 320 scripts are in the media folder's scripts/. New: pkgsync320.sh (syncs and checks base-rules) and chgdr320.sh (a droid chargen).
