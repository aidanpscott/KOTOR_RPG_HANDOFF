# TEST 312: item placeholders (app e9e61ee)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, dev logs, saves and scripts are in MAIN_WORK `879fac7a`, `media/screens/test-312/e9e61ee/` (PROVENANCE.txt).

Received since my last report:
- MAIN 2026-12-21: TEST 311 accepted with step 5 failing (F1 and F2 to Coder; repeat step 5 with a proficient wearer and the refused case once fixed).
- TEST 312 GO, logged in HANDOFF 0b6eba7a.

## Build

- **Heads**: every origin contains MAIN's heads. App origin = `e9e61ee`; MAIN_WORK origin `339d3abc` contains `01d27c59`; HANDOFF contains `273a018`; Shelf `645106d`, Lodestar `625beff`, Loom `2428361`, Lens `e449221`, Atlas `0b7cc47` equal. Shared trees clean; shared HANDOFF fast-forwarded to my log.
- **App**: a fresh clone in `builds/test312`, build exit 0, pubspec.lock OK.
- **check_shelf** (MAIN_WORK scripts/check_shelf.py, Shelf 645106d): "39 rules files and 166 standard blueprints, all identical".
- **Gate**: `gate.py --at e9e61ee` twice, **SENDABLE — 7 warning(s)** both.
  - The 7th is check_item_placeholders: "74 items still draw a marked placeholder (rules/ICONS-TO-CREATE.md), 0 breaks in the mark", as MAIN expected.
  - Tests: "FULL at e9e61ee, 6467 tests, 0 failed, 28m07s, run 2026-12-21T12:18:55".
- **Run**: 8 launches (4 per size). endrun: "all 8 launches have their log". live-start = live-end. No app running at the end.
- **abscan**: every fixture after it was made, the two saves written in the fights, and all six scratch saves at the end: 0 hits everywhere.

## Setup

- **Package copy** `scratch-312pk`, never the Shelf.
  - workbench-bed gets bed311's Assessor and Projector, endar-spire's Marksman Rifle, and an **authored Sniper Rifle** (base `sniper-rifle`, catalogue `a_w_snprrfl01`). No package ships a Sniper Rifle blueprint.
  - tester-push gets store-bed's Advanced Shock Arm and tester-power's Treaded Motivator.
- **Fixtures** (fx307, appended events read back in fixtures.txt):
  - **p1** (TEST 299's wb-296, Jedi Guardian; it already wears the Acolyte's Vestments and Dockworker's Treads from chargen): the Sparring Gloves, Marksman Rifle, Sniper Rifle, a second Acolyte's Vestments, Projector, Assessor, Jamoh's armour and Vibroblade in the bag.
  - **d1** (TEST 292's drep-292, droid Machinist): the arm and the Treaded Motivator in the bag. The arm was refused: "Advanced Shock Arm has no effect: it needs the Droid Upgrade Class 2 feat".
  - **d2** = d1 + `droid_upgrade_2`. Both worn through Equip, then a fight in the Push Yard.
- **Chargen**: a fresh dir per size, Workbench Bed, Human Brawler with the Acolyte background (the Brawler's array carries the Sparring Gloves and Dockworker's Treads; Acolyte grants the Vestments).

## Results (1920 and 1366, read from frames)

| Step | What | Result |
|---|---|---|
| 1 | PH tile with the name in every list; in the teal frame | **PARTLY**: tiles drawn everywhere in play, but no row frame in the Equip and Inventory lists (finding 1) |
| 2 | Advanced Shock Arm: Utility list and combat bar, before and after use | PASS (list tile has no frame, as finding 1) |
| 3 | Real-art items unchanged against TEST 311 | PASS |
| 4 | Chargen's Equipment step shows the same tiles | **FAIL**: blank icon boxes (finding 2) |
| 5 | ICONS-TO-CREATE "Items with no icon (74)" holds the items seen | PASS |

1. **Step 1, the tiles.**
   - **Equip squares**: the body square (Acolyte's Vestments), the boots square (Dockworker's Treads), the droid's Motivator square (Treaded Motivator) and the droid's Utility square (Advanced Shock Arm) each draw the whole tile, dashed magenta border, "PH" and the name, inside the square's teal frame. Both sizes.
   - **Equip lists** (hands: Sparring Gloves; weapons: Marksman Rifle, Sniper Rifle; body: Acolyte's Vestments; boots: Dockworker's Treads; Utility: Advanced Shock Arm; Motivator: Treaded Motivator) and the **Inventory**: "PH" and the name are drawn, but the row's icon frame is not. Finding 1.
   - **Workbench lists** (Ranged: Marksman, Sniper; Armor: both Vestments): the whole tile with its dashes, inside the teal row frame. Real-art rows there have no icon frame either, so they match.
2. **Step 2, the Advanced Shock Arm.**
   - Utility list: the PH tile, no frame (finding 1). Utility square: the tile in its frame.
   - Combat bar, droid's turn: column 3 cycles grenade, Advanced Shock Arm, blank. The arm shows the whole tile in the column's teal frame. Pixel match against `ph_a_shockarm_02.png`: mean difference 2.4 (the Sniper Rifle's asset, as a control: 12.5).
   - Picked: "Advanced Shock Arm — 1 Quickstep · 2 Walled · 3 Blocked · 4 Crate Dummy · esc". Key 1:
     - 1920: "Advanced Shock Arm at Quickstep — Fortitude d20 14 + fortitude 2 vs 11 · 1d6 6 · saved, half · 3 damage", Quickstep 200 -> 197.
     - 1366: "... Fortitude d20 11 + fortitude 2 vs 11 · 1d6 3 · saved, half · 1 damage", Quickstep 200 -> 199.
   - After use: column 3's tile is dimmed (spent), and the action circle shows the full tile.
3. **Step 3.** The icon boxes of the Blaster Rifle, Plasma Projector, Vibroblade, Assessor and Jamoh's armour against TEST 311's frames (p1-wcell, c0-wlist, p1-hcell, p1-bcell and their s- copies):
   - 1920: identical except the Blaster Rifle (max 9 of 255; 0 pixels over 24).
   - 1366: max 15, 0 pixels over 24 (the rows land on fractional pixels at this size).
4. **Step 4.** Chargen's Equipment step, Standard Gear: the **Sparring Gloves**, **Dockworker's Treads** and (Profession Bonus) **Acolyte's Vestments — Saves: Will +2** rows have empty icon boxes. Each box is one flat colour, with no magenta, after a 6 s wait and with the row selected. Clothing, Adrenal Strength and Medpac draw their art. Purchase Gear is the same: the Dockworker's Treads, Sparring Gloves and **Marksman Rifle** rows are blank. No Sniper Rifle is offered. Both sizes. Finding 2.
5. **Step 5.** MAIN_WORK origin `339d3abc`, "Items with no icon (74)": 74 rows, and every item seen is listed: Sparring Gloves `a_gloves_00`, Marksman Rifle `a_w_mrksmnrfl01`, Sniper Rifle `a_w_snprrfl01`, Acolyte's Vestments `a_robe_acolyte`, Treaded Motivator `a_motiv_01`, Advanced Shock Arm `a_shockarm_02`, Dockworker's Treads `a_boots_01`.

## Findings

1. **List placeholders lose the row's icon frame.**
   - In the Equip lists and the Inventory, a PH tile is drawn where the frame should be. At the tile's left edge 1920 draws the tile's grey (24,24,24), where TEST 311's frame for the same equipped Vestments row was (124,124,112).
   - Real-art rows in the same lists keep their teal, orange (refused) or grey (equipped) frames (p1-wlist: the Blaster Rifle and Projector orange, the Vibroblade teal, the Marksman and Sniper tiles frameless under orange row bars).
   - At 1920 the list tiles also lose the dashed magenta border: only the "PH" letters are magenta (6 pixels). A few dashes show at the bottom edge of the Marksman and Sniper tiles in the Inventory. At 1366 the list tiles show their dashes, but still no frame.
2. **Chargen draws no placeholder** on the Standard Gear rows, the Profession Bonus row or the Purchase Gear rows (step 4).
   - A pointer from reading the code only, not proven: those rows call `_iconOf`, which goes through `itemIconByName` (equipment_screen.dart lines 579, 630, 718, 760). Only the catalogue-pick rows call `_iconOfRow`, which Coder's bed reads with `iconOfRowForTest`.

## Odd ones

1. The Sniper Rifle (`a_w_snprrfl01`) has a base type and a placeholder, but no package ships a blueprint for it, and chargen does not offer it. I authored one to see its tile.
2. The Training Lightsaber (`a_w_trnsbr01`, on the no-icon list) draws a blue lightsaber picture, not a PH tile, in chargen's Purchase Gear.
3. The Inventory shows the worn Acolyte's Vestments and the bag copy as one row, "(EQUIPPED)" with a count of 2. The bench's Armor tab lists them as two rows.
4. Chargen's Purchase Gear list: at 1366 two rows (Lightsaber, Blaster Carbine) show below the Bowcaster; at 1920 the list stopped scrolling with the Bowcaster as the last visible row. Not checked further.
5. The fight queue's first slot draws a small "PH MOVE" placeholder tile (a HUD action, not an item).
6. The app writes the event log into the loaded save as play goes on (equips, the grenade used). Seen at 1366: the save's md5 went from d6f332c9 to a2d7a8bb before any Save click. abscan of it: 0 hits.
7. TEST 292's 1366 droid (T3-93) starts the fight at "2 of 7".

## Misses

1. **check_shelf**: my first call ran `python3` on an empty path (the script is in MAIN_WORK, not the Shelf repo) and exited 0 without checking anything. Caught while writing PROVENANCE, then run properly: pass.
2. **1920 fight**: after picking the arm, I clicked the hostile on the map instead of pressing its number, which fired the Blaster Pistol (a miss). Redone on the droid's next turn with key 1.
3. **1366 fight**: one bare cs.sh call refused (SX not exported), so column 3 stayed on the grenade, and my "pick" threw a Frag Grenade that downed my own droid. Reloaded the save (md5 before and after recorded) and redone with c312.sh only.
4. **chgE312.sh** drifted at Origin on this hub (the button rows no longer match its clicks), so Background and the later steps were not done. Finished by hand at 1920, and by chg312h.sh (the same clicks) at 1366.
