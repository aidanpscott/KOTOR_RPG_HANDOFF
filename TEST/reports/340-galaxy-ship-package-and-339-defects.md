# TEST 340: the ship package (first galaxy test), and TEST 339's two defects (app 6e4ace0)

Real game on my Xvfb `:2`, Loom fcf4ab8 on `:3`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `33920939`, `media/screens/test-340/6e4ace0/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: 1. TEST 340 GO. The order is logged in HANDOFF `8f4c904`.

**Result: steps 1 to 7 PASS at 1920 and 1366, so both TEST 339 defects are fixed. Step 8: the enemy's CON item passes, the nightly had not run yet, and the non-feat gates refuse correctly but show one new defect (Defect 1).**

## Defect

**Defect 1. An item refused for alignment or class sends the player to a description that does not give the reason.** The box says "Please see the item description." Same at both sizes, for Cato; the Dark robe was also tried on Vela (E1, E2: pd-p, pa-p, pt-p, pg-p, vd-p).

| Item (Cato is neutral, a Jedi Consular) | Refused for | What the description says about it |
|---|---|---|
| Aleema Keto's Robe | Dark Side only | nothing; "Feats Required: Jedi Defense" |
| Arca Jeth's Robe | Light Side only | nothing; "Feats Required: Jedi Defense" |
| Nikto Soldier Gloves | Soldier only | nothing |
| Atton's Ribbed Jacket (control) | Atton only | "Useable By: Atton" |

- Robes, read from the code: the Shelf row has the line ("Restricted to: Dark Side" in `pane`), but the body-item branch at `item_description.dart:315` keeps only listed line kinds, and "Restricted to" is not among them.
- Gloves: the Shelf row has no such line. A search of items.toml finds no class line in the pane or text for Kubaz Scoundrel Gloves and Freedon Nadd's Blaster either (the blaster does state Dark Side), and no alignment line for Qel-Droma Robes and the Circlet of Saresh in row g_i_mask22 (row a_helmet_25 has it). I did not open those in the game.

## Steps

| Step | 1920 | 1366 |
|---|---|---|
| 1 New Game starts aboard at (30,24) | PASS (dg-play, GA1) | PASS (mg-play, GA2) |
| 2 Galaxy map and workbench reachable | PASS (GA1, GD1, GX1) | PASS (GA2, GD2, GX2) |
| 3 Ramp, landing, Save and Continue | PASS (GA1) | PASS (GA2) |
| 4 Every square and wall | PASS (GT1) | PASS (GT2) |
| 5 Loom Verify | PASS (loom-verify19) | PASS (loom-verify13) |
| 6 The red row | PASS (E1) | PASS (E2) |
| 7 Level-up scores | PASS (K1) | PASS (K2) |
| 8a The nightly | not run yet | not run yet |
| 8b Non-feat gates | refused; Defect 1 (E1) | refused; Defect 1 (E2) |
| 8c Enemy in a CON item | PASS (N1, P1) | PASS (N2, P2) |

**Step 1.** Gale, a real chargen in Galaxy Ship Bed at each size. Positions in this report are read from the quick save.

**Step 2.** 37 steps from boarding to beside the map (20,5), 41 more to beside the workbench (26,30).
- Walking into the map: "the Galaxy Map is in the way". The workbench: "the Workbench is in the way". Neither moves the character.
- A left or right click opens a menu with one entry, "Examine (Science)", greyed as "20 squares away" from boarding.
- Examine, beside it, rolls: "examine Galaxy Map — d20 15 + Science 0 + Intelligence 2 = 17 what a total tells you is not ruled yet". The workbench gives the same line with its own name.

**Step 3.** East onto the ramp: Taris Landing (2,1); Continue: still (2,1). North onto (2,0): the ship at (30,24); Continue: still (30,24).

**Step 4.** The ship has 468 floor squares: 465 to walk, the two fixtures and the ramp. A script walked them with the arrow keys and pressed into every wall, the hull edge and both fixtures from each square beside them. The quick save gave the position 243 times on each run.

| | 1920 | 1366 |
|---|---|---|
| Squares stood on | 465 of 465 | 465 of 465 |
| Presses into a wall, the edge or a fixture that held | 407 of 407 | 407 of 407 |
| Position checks that matched | 243 of 243 | 243 of 243 |

Against K2's Hawk, from memory only (I did not open K2 or its files): the cockpit, main hold, the two far side rooms, the ramp room, the workbench room and the aft corridor are where I expect them, and I saw no room missing or shut off.

**Step 5.** "No problems found." Verify says nothing about the worlds when they are right. As a control, a scratch copy with two faults put in gives "2 problems." at both sizes: `[[worlds]] names "telosx", which is no world in the register.` (it suggests telos, telerath) and `[[worlds]] shows "korriban" and does not let it be picked, and gives no locked line to say why.` Loom changed no file of the package.

**Step 6.** Cato (Consular 1) and Vela (Consular 2, from Equip's footer), neither with Armor Proficiency: Medium.
- Consciousness Helm: the box shows only "You cannot equip this item. You don't have the prerequisites. Please see the item description." The description beside it says "Feats Required: Armor Proficiency - Medium".
- OK is grey. A click on it and a double-click on the row change nothing, and the slot stays empty.
- Blaster Pistol for the off hand, with a Training Lightsaber (Cato) or a Vibroblade (Vela) in the main hand: only "You cannot equip this weapon while an incompatible weapon is equipped in your other hand."
- Control: a Vibrosword in Cato's off hand goes on.
- "has no effect" is in none of the Equip frames I read, nor in the message log.

**Step 7.** Vela, Consular 2 with a level waiting. The same at both sizes:

| | Sheet | Level Up page |
|---|---|---|
| Bare | CON 14 (+2), vitality 25/40 | CON 14 (+2), 25/40 |
| Helm on | CON 16 (+3), 27/42 | CON 16 (+3), 27/42 |

The other five scores match as well.

**Step 8.**
- 8a: the first nightly that could cover 6e4ace0 is 12-30 03:00. My gate runs were 12-29 16:54 and 17:00.
- 8b: the Shelf has alignment, class, character and gender gates, and none on an ability score. All four items tried show the same box as step 6 and cannot be put on.
- 8c: AUTHORED Soldiers. The maximums below were the same before and after Continue, at both sizes.

| Pair | Bare | Worn | Difference |
|---|---|---|---|
| Level 3, CON 10, +2 CON helm (+1) | 18 | 21 | 3 = 3 x 1 |
| Level 5, CON 11, +3 CON belt (+2) | 28 | 38 | 10 = 5 x 2 |
| Level 5, CON 10, +3 CON belt and +2 CON gloves | 28 | 33 | 5 = 5 x 1: only the best bonus counts, so CON is 13 |

## Observations

1. **The figure trails far behind the character.** Left held for 2 seconds along the corridor moved the character 29 squares at once, to (1,26). The figure had covered about 3 squares when the key was released and about 13 some 7 seconds later (GI1-h0 to h9, GI2). It walks about 2 squares a second. The game acts on the real position, so "the Galaxy Map is in the way" appeared while the figure was still in the main hold (GA1-map1). Small rooms hide this. I did not test an older build.
2. **Builder names show in play.** The board labels every arrival point ("boarding", "pilot", "aboard_1" to "aboard_8", "ramp"), and the message panel says "Taris Landing — arrived at ramp" and "The Ship — arrived at boarding".
3. **The Examine line tells the player "what a total tells you is not ruled yet".** At three lines the message panel also covers the top of the cockpit, the "pilot" square included (GX1-m-x, GX2-m-x).
4. **The ship is drawn small.** The whole ship is fitted to the board, so a square is about 14 pixels at 1920 and 10 at 1366, and the labels are hard to read.

## Build and checks

- Heads used: app 6e4ace0, Lodestar 23204a0, Loom fcf4ab8, Shelf 7b18b99, Atlas a75f6f7, Lens e449221. MAIN_WORK started at 955632fb and HANDOFF at fe6085c.
- base-rules synced to Shelf 7b18b99 before the first chargen. check_shelf: 42 rules files and 456 standard blueprints, all identical.
- gate --at 6e4ace0 twice: SENDABLE. 62 resolved packages unchanged by the build.
- 6 real chargens, 30 launches, every one with its log, endrun rc 0. Every load restored its pristine copy. abscan: 40 saves, 0 hits.
- After-run sweep: of mine, only tester-xvfb2 and tester-xsettings2 are running. The Dart lock was held by Coder's `flutter test` in `app-auto` (pid 3911462), not mine.
- AUTHORED: the workbench rooms, Vela, the dummies and Soldiers, and the items, levels and wounds added to Cato's saves. The ship package is the Shelf's own.

## Not covered

- The nightly at the gate, a class stop line on Auto, and a gender gate.
- Dantooine's and Telos's landings: nothing leads to them until travel is built.
- Companions aboard: the package has none.
