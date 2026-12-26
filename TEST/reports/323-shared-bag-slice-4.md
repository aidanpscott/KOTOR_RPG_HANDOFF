# TEST 323: shared party bag slice 4, and the TEST 322 fixes (app da44213)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `4caf2bef`, `media/screens/test-323/da44213/`. Frame names are given in brackets without their tag: o1, q1, x1, w1, v1 and p1 are 1920; o2, q2, x2, v2 and p2 are 1366.

Received since my last report: MAIN 2026-12-25's acceptance of TEST 322 with rulings (logged in HANDOFF `a730e5e`), and MAIN 2026-12-25's TEST 323 order (logged in `38fb015`).

**Result: steps 1 and 3 to 9 PASS at 1920 and at 1366. Step 2 is numbers only, as ordered: the companion's maximum stays 60 through both levels. Three findings outside the steps, two of them about story departures.**

## Build

- **Heads**: every origin is at the head MAIN named: app `da44213`, Shelf `623855e`, Lodestar `83da439`, Loom `3e10abb`, MAIN_WORK `6a3d5a03`, HANDOFF `f33a777`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at da44213`, two runs, both **SENDABLE, 7 warnings**. The test result it reads is the stamped run of 2026-12-25 21:25: 6659 tests, 0 failed, 28m14s.
- **check_shelf** at Shelf 623855e: PASS, 42 rules files and 456 standard blueprints identical.
- **Rules the app played**: tester-data was synced to 623855e and compared before the first chargen.
- **Build**: `builds/test323`, pubspec.lock unchanged.
- **Run**: 16 launches (4 chargens, 12 loads). One load was an extra, see Misses.
- **Dev logs**: all 16 launches have their log with one "gui sounds: ready (7)" line. endrun itself ends with rc 1, because the run passed midnight and it compares clock times only. I checked the file times instead: none is older than the test start.
- **abscan**: 32 live and pristine saves, 0 hits each (abscan323.txt).

## Fixtures

- **Real chargens**: Gavra (Jedi Guardian, Workbench Bed) and Dorn (Soldier, tester-xp-bed), each at 1920 and at 1366.
- **Old saves**: copies of TEST 320's level 7 and level 6 saves, unrested, md5 checked first (scratch-323do, -mo, -dq, -mq). The TEST 320 originals are untouched.
- **Bench room** (scratch-323dw, -dv, -mv): Gavra's chargen save in a copy of workbench-bed.
  - Footlocker (1,2) also holds loadout/jedi-robe, both Long Swords and both Vibroswords (weapons/ and created/), a created/ Blaster Rifle, a Pinpoint Scope Mark I, a Marksman Rifle and a Sniper Rifle. It also has the bare catalogue rows a_boots_10, a_boots_12 and a_light_11 (the Ubese suit), and AUTHORED Clothing and Light Combat Suit.
  - AUTHORED: companions Vela and Atton (join through dialogue), merchant Dressa, a Recall Officer whose reply writes `party.left` for Atton, and one skill event that gives Gavra Repair 20.
- **Saves written in play**: Vela away (scratch-323dp, -mp), reloaded for step 6; Atton gone (-ds, -ms), scanned only.
- **Loads**: every load restored the pristine copy and checked its md5 first.

## Results (read from frames)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Old saves show one Vitality pair, a rest fills both | PASS | PASS |
| 2 | Maximum of a companion with a high blueprint vitality, two levels | numbers | numbers |
| 3 | The bag's Jedi Robe is offered and swaps | PASS | PASS |
| 4 | Long Sword and Vibrosword pairs keep their own rows; selling one keeps the other | PASS | PASS |
| 5 | The footlocker's lightsaber takes the class colour and stacks | PASS | PASS |
| 6 | Story departure and Party screen departure, with save and reload | PASS | PASS |
| 7 | Atton's Ubese suit is teal | PASS | PASS |
| 8 | Assemble, box names on hover, a filled box's part | PASS | PASS |
| 9 | Breakdown values of the four moved items | PASS | PASS |

1. **Old saves.** Level 7: "Vela: 40 of 44" in play and 40/44 on the sheet; the rest says "Vela vitality 40 → 44 of 44" and the sheet then reads 44/44. Level 6: 40/40 on the sheet, and the rest says "Nothing needed mending". The play line prints no pair for a member at full vitality, so level 6 is read on the sheet only.
2. **Companion maximum.** Mate (Soldier, Constitution 12, blueprint override 60), levelled twice in play from one real fight:

   | | Sheet | Play | Class figure |
   |---|---|---|---|
   | Level 1, before | 60/60 | "Mate: 60 of 60" in the fight | 11 |
   | Level 2 | 60/60 | no pair (full) | 18 |
   | Level 3 | 60/60 | no pair (full) | 25 |

   The maximum never rises. Both sizes read the same.
3. **Jedi Robes.** The bag's robe is offered in teal under the worn one, and putting it on returns the other to the bag. Two unworn robes read:

   | | Rows |
   |---|---|
   | Equip | **two rows** (against the ruling of one row of 2) |
   | Inventory | one row of 2 |
   | Store | one row, In Inventory 2, cost 55 |
4. **Weapon pairs.** Two rows each in Equip, in the Inventory and on the sell list, In Inventory 1 each: Long Swords 13, Vibroswords 66. I sold created/vibrosword and weapons/long-sword; the log names those full paths, and the other of each stayed (s-ls-left, s-vs-left).
5. **Footlocker lightsaber.** The colourless Training Lightsaber takes the crystal-blue of Gavra's class. With the kit's unequipped: one Inventory row of 2, one sell row, In Inventory 2, cost 82. Equip lists the two as two rows, although both are the same blueprint and hold the same crystal.
6. **Departures.** The bag was compared by pixels: Weapons, Armor and the first page of All.
   - **Party screen, Vela**: the bag is unchanged. Vela comes back wearing the robe, gloves and Lightsaber, Defense 16. The same after a save with Vela away and a reload (p1 and p2: inv, eq).
   - **Story, Atton**: Atton leaves wearing the Light Combat Suit, Vibroblade and pistol, and the bag is unchanged (d-inv). The log holds no item event for it.
   - Findings 1 and 2 are about what the screen shows after the story departure.
7. **Atton's body list** (a-body). Teal: Ubese suit, Light Combat Suit, Clothing, Atton's Ribbed Jacket. Red: Jedi Robe, Flex Heavy Armor.
8. **Upgrade boxes** (Blaster Rifle). The button reads Assemble. Hovering names Targeting, Firing Chamber and Power Pack, and moving away empties the bar (b-h1 to b-away). With the scope fitted, hovering its box shows "Pinpoint Scope Mark I" in the bar and "Keen" in the property box, and moving away empties both (b-g1, b-g2). Right after a fit, moving away shows the picked box again and not an empty bar; the code says that is intended.
9. **Breakdown at Repair 20**, same at both sizes:

   | Item | Component Value |
   |---|---|
   | a_boots_10, Mandalorian Battle Greaves | 325 |
   | a_boots_12, Jedi Traveller's Boots | 400 |
   | Marksman Rifle | 20 |
   | Sniper Rifle | 40 |

## Findings

1. **After a story departure, the first Add on the Party screen does not bring the companion back** (both sizes: d-left, e-add, e-back).
   - Atton's token stays on the board after leaving, now red, and Atton stays on the Party list.
   - Add, then OK: the Party screen counts Atton as in the party, but there is no portrait and the token stays red.
   - Remove, OK, Add, OK does bring Atton back, in the gear Atton left with (1920: f-back, g-back, g-eq; 1366: h-b1, h-b2, h-eq2).
   - By the code, `_bringTheParty` (play_screen.dart:12424) skips anyone still on the board, and a story departure does not take them off it. The Party screen's own Remove does.
   - Whether a companion who left by the story should still be on the Party list is a question for MAIN.
2. **The play line says "Atton is with you now" when Atton has just left** (d-left, both sizes). `_sidesChanged` (play_screen.dart:12165) runs for joins and for departures and prints the joining line for both (12215).
3. **The Ubese suit gives no Defense when worn.** Its pane says Defense Bonus 5.
   - Atton: Equip shows 15, the same as in Clothing; the Light Combat Suit gives 18. Both sizes.
   - Gavra, 1920 only: 14, against 15 in the robe.
   - The Character sheet's Defense reads "—" for both (1920 only).
   - My suit is the bare row a_light_11 with no blueprint file. By the code, `_openItemIn` (attack.dart:1002) opens blueprint files only, so this is the likely cause; I did not prove it. I found no Shelf container or store that carries a bare row, so a player may not meet it today.

## Odd ones

1. **A companion can block the player in a one-tile lane.** At 1920 Vela and Atton followed Gavra into my room's left column and closed it: "Vela is with you — there is no way past without walking round". Taking control of Vela and walking out cleared it.

## Misses

1. **One extra load at 1920**: my load script did not pass Dorn's package, so it opened the wrong one and found no save. Fixed and loaded again.
2. **The first bench room** had the Recall Officer on the bottom row, blocking it. I moved the officer and replayed the footlockers. Step 3's swap at 1920 was read in the first room (w1), the rest in the second (v1).
3. **My first hover frames were empty** because my frame script parks the pointer in a corner before each frame. The hovers were repeated with the pointer left in place.
4. **Some clicks at 1920 went to the wrong member**, because the portrait order changes with the member shown. I put the gear right before the steps that needed it.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- At the sweep /tmp/kotor-dart.lock was held by a live test run in Coder's folder: PID 2130039 (bash, parent 2130037), kotor-coder/t307, scope kotor-tests-2130006, running `flutter test -j 3`. I left it alone.

## Tools

- No tl/ script changed. The 323 scripts are in the media folder's scripts/. New: s323.sh takes `M:x,y=NAME`, which hovers and frames without moving the pointer, and invcmp323.py compares the Inventory frames by pixels.
