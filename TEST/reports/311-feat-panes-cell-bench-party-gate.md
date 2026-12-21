# TEST 311: feat panes, the Vibration Cell, the bench's equipped items, the party gate (app 42050b2)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, dev logs, saves and scripts are in MAIN_WORK `339d3abc`, `media/screens/test-311/42050b2/` (PROVENANCE.txt).

Received since my last report:
- MAIN 2026-12-21: TEST 310 ACCEPTED. abscan.py stays in tl/ and runs on every save.
- TEST 311 GO, logged in HANDOFF 55de037d.

## Build

- **Shared trees at the start**: HANDOFF fast-forwarded to 55de037d (my log); MAIN_WORK 79681fad. Both = origin and clean.
- **Heads**: app `42050b2`, Lodestar `625beff`, Loom `2428361`, Shelf `645106d`, MAIN_WORK `79681fad`, HANDOFF `d9645ba`, Lens `e449221`, Atlas `0b7cc47`. Every origin contains and equals Coder's head; HANDOFF is ahead by my log.
- **App**: a fresh clone in `builds/test311`, build exit 0, pubspec.lock OK.
- **check_shelf at 645106d**: "39 rules files and 166 standard blueprints, all identical". tester-data ff 5a77e17 -> 645106d.
- **Gate**: `gate.py --at 42050b2` twice, **SENDABLE** both.
  - The first check is **check_shared_trees: PASS**.
  - The same 6 warnings as TEST 310.
  - Tests: "FULL at 42050b2, 6464 tests, 0 failed, 27m09s, run 2026-12-21T10:47:41".
- **Run**: 16 launches (8 per size).
  - endrun: "all 16 launches have their log".
  - live-start = live-end = TEST 310's live-end.
  - No app running at the end.
- **abscan**: every save written or loaded. All 16 saves at the end give 0 hits.

## Setup

- **Steps 1-6**: one scratch package copy, `scratch-311pk`, never the Shelf.
  - workbench-bed gets the Target Assessor (`a_helmet_16`) and the Plasma Projector (`w_brifle_18`).
  - tester-push gets store-bed's Advanced Shock Arm.
- **Fixtures** (fx307; source md5s unchanged, appended events read back in fixtures.txt).
  - From TEST 299's wb-296 / wb-s296 (Jedi Guardian 1, Blaster Rifle worn, Short Sword in config 2):
    - **p1**: Projector, Assessor and Jamoh Hogra's Battle Armor in the bag.
    - **a1**: the Assessor + Weapon Specialization: Blaster Rifle.
    - **a2**: the Assessor + `weapon_specialization_blaster`, K2's Blaster Pistol.
    - **c0**: a Vibration Cell (`u_m_cell_02`) and a Vibroblade.
    - **c1**: c0 + Weapon Focus: Melee Weapons.
    - **r1**: an Accuracy Scope (`u_r_targ_02`).
  - From TEST 292's drep-292 (droid): **d0**, the Advanced Shock Arm in the bag.
- **Step 4**: the cell was fitted at the bench (Melee, Vibroblade, box 2 "Energy Cell", Assemble, OK), then the Vibroblade worn through Equip.
- **Step 5**: the scope was fitted to the worn rifle at the bench (Ranged, Blaster Rifle, box 1 "Targeting", Assemble, OK).
- **Steps 7-8**: a fresh dir per size, Influence Bed, a new game (TEST 301 chargen): Iconi at 1920, Iconis at 1366.
  - One reply per key, each number read from the previous frame.
  - Saved as "inf311" / "infs311", then Exit Game, then Load Game row 2.

## Results (1920 and 1366 alike, read from frames)

| Step | What | Result |
|---|---|---|
| 1 | Plasma Projector pane lists all three rifle feats | PASS |
| 2 | Assessor lists both Specializations; worn with either; refused with neither | PASS |
| 3 | Jamoh's pane lists Medium and Light | PASS |
| 4 | Vibration Cell without and with Weapon Focus: Melee Weapons | PASS |
| 5 | Rifle listed first at the bench; a scope raises attack by 1 at once | **FAIL**: attack stays +4 (finding 1) |
| 6 | Advanced Shock Arm placeholder icon | PASS |
| 7 | influence-bed party gate, a-d | PASS |
| 8 | Load row: leader middle, Mate and Scout left and right with HUD faces | PASS |

1. **Plasma Projector**.
   - The pane, exactly: "Feats Required:", then "Weapon Proficiency -  Blaster Rifle", "Weapon Focus -  Blaster Rifle", "Weapon Specialization -  Blaster Rifle".
   - Refused; the box ends "Weapon Proficiency: Blaster Rifle".
2. **Multi-spectral Target Assessor**.
   - The pane: "Feats Required:", then "Weapon Specialization -  Blaster Pistol", "Weapon Specialization -  Blaster Rifle".
   - With neither feat (p1), the row is red and OK is dim. The box ends "Multi Spectral Target Assessor has no effect: it needs the Weapon Specialization: Blaster Pistol or Weapon Specialization: Blaster Rifle feat.".
   - With only Rifle (a1) or only Pistol (a2): no box, OK lit, and the row then reads "Multi-spectral Target Assessor (Equipped)".
3. **Jamoh Hogra's Battle Armor**.
   - The pane, exactly: "Feats Required:", then "Armor Proficiency -  Medium", "Armor Proficiency -  Light".
   - Refused here; the box ends "Armor Proficiency: Medium".
4. **Vibration Cell on the Vibroblade**.
   - The cell's bench pane: "Feats Required: Weapon Focus -  Melee Weapons".
   - Without the feat (c0): Character Info shows a red line, "Vibration Cell has no effect: it needs the Weapon Focus: Melee Weapons feat. Vibration Cell adds nothing.".
     - Equip shows Damage 5-14 and attack +4.
     - app.log has one line, "⚠ content: `Vibration Cell` needs `Weapon Focus: Melee Weapons`. Vibration Cell adds nothing.", and no "not modelled" line.
   - With the feat (c1): no red line; Character Info lists "Feats: Weapon Focus: Melee Weapons, chosen".
     - Equip shows Damage 6-15 (the cell's +1) and attack +4.
     - app.log gained nothing.
5. **Bench and scope**.
   - The bench opens on Ranged, and "Blaster Rifle" is its only row there, so it is listed first.
   - In Melee the equipped Short Sword is listed before the Vibroblade.
   - After the fit the save holds `item.part-fitted` (accuracy-scope on blaster-rifle#1, worn "weapon_r_1"), and the worn rifle's pane adds "Attack: +1".
   - Equip's config 1 readout:
     - before the fit: attack +4, Damage 4-6;
     - straight after: **attack +4**, Damage 3-14;
     - closed and reopened: the same.
   - See finding 1.
6. **Advanced Shock Arm**: the droid's Utility list shows a dark tile with magenta "PH" and "ADV ARM" for it, not an empty slot.
7. **Party gate** (lists read from the frames):
   - a. "Who will hear of this?" (5) -> "Elder: Word travels. Who will hear of it?" with "1. Scout, come with us." and "2. No one. Ask me again.". No "The Scout is one of us now.".
   - d, before the join: back (2), "whatever it costs" (1); the question now offers "5. You trust me now." and moves "Who will hear of this?" to 6.
     - The Scout reply (4) leads to Word travels: "1. Mate will hear of this.", "2. Scout, come with us.", "3. No one. Ask me again.". No Scout line.
     - app.log: "⚠ influence: characters/scout is not in the party, so the reply elder/scout moved nothing (INFLUENCE-01 §9)".
   - b. "Scout, come with us." (2) -> "Elder: So the Scout walks with you now." with "1. The Scout is one of us now." and "2. No one. Ask me again.".
     - The status line reads "Scout is with you now", and the Scout's red disc turns teal with an S.
   - c. "The Scout is one of us now." (1) back to the question, then "Who will hear of this?" (6): "1. Mate will hear of this.", "2. The Scout is one of us now.", "3. No one. Ask me again.". The recruit reply is gone.
   - d, after the join: back (3), the Scout reply (4) leads to Word travels: "1. The Scout will hear of this.", "2. Mate will hear of this.", "3. The Scout is one of us now.", "4. No one. Ask me again.". No influence line in app.log.
   - Never mind (7) opens one box: "Influence Gained: Mate" and "Influence Gained: Scout".
8. **Save and load**.
   - The saved file: 84 events, 0 abscan hits. The Scout's line reads `{"id":null,"package":"influence-bed","blueprint":"characters/scout","subject":"scout.hall.03"}`.
   - The mark's party is ['k2/po_pfha01', 'k2/po_pmha01', 'k2/po_pmha01'].
   - Load Game, row "2 : inf311": the leader in the middle box, and the same male face in the left and right boxes. That is the face both small HUD portraits show, before the save and after the load.
   - md5s were unchanged across the Load click. The loaded game has Mate and the Scout on the board.

## Findings

1. **Fitting a scope to the worn Blaster Rifle does not raise the attack in Equip** (step 5), at both sizes.
   - Attack reads +4 before the fit, straight after it, and after closing and reopening Equip. The worn rifle's own pane does list "Attack: +1".
   - The Damage figure changed at the fit, from 4-6 to 3-14.
   - The Character sheet (Stats, Character Info) shows no attack figure, so Equip is the only attack I could read.
   - I could not re-equip as a control: this Guardian has no Weapon Proficiency: Blaster Rifle, so the rifle is refused.
2. **After the fit the weapon list holds a second, unfitted "Blaster Rifle"** below "Blaster Rifle (Equipped)", at both sizes.
   - Its pane has no "Attack: +1".
   - Lists from the same source save before any fit (p1, c0) show one rifle.
   - The save gained only the one `item.part-fitted` event.

## Odd ones

1. The fixture Guardian wears the Blaster Rifle without Weapon Proficiency: Blaster Rifle (its "(Equipped)" row is red). The rifle came from chargen's standard equipment.
2. Weapon Focus: Melee Weapons says "+1 attack", but Equip's attack is +4 with and without it (c0 against c1).
3. The Assessor's refusal box spells it "Multi Spectral Target Assessor"; the item is "Multi-spectral".
4. With no feat, the bench fits the cell without a word. The Vibroblade's pane still lists "Damage Bonus: 1, Slashing", while the sheet says the cell adds nothing.
5. Mate and the Scout share the fallback face (po_pmha01). So the load boxes cannot show which one is left and which is right.
6. The placeholder tile has no teal frame like the other icons. Acolyte's Vestments' row in the body list has an empty icon box.
7. c0's Vibroblade reads Damage 5-14, which is 1d10 + 4, beside Strength 16 (+3). This is the same Strength 4 as TEST 309's odd 6.

## Misses

1. At 1920, p1, c0 and r1 were clicked by hand with the coordinates the 1366 script uses (run1366_311g.sh). Every click is framed.
