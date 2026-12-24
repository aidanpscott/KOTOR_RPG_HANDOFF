# TEST 318: the Q1/Q2 hash (app c3d16cd)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `3797580c`, `media/screens/test-318/c3d16cd/`. Frame names are given in brackets; b1, f1, v1 and c1 are 1920, b2, f2, v2 and c2 are 1366. A trailing r (v1r, c1r) is the played save reloaded.

Received since my last report: MAIN 2026-12-24's acceptance of TEST 317 (logged in HANDOFF `4515769`) and MAIN 2026-12-24's TEST 318 order (logged in `b4b3669`).

**Result: steps 1, 3 and 5 to 11 PASS at both sizes. Step 4 FAILS in part. Step 2 passes except that OK does not fit the part by itself; Assemble does.**

## Build

- **Heads**: every origin contains the heads MAIN named: app `c3d16cd`, MAIN_WORK `f3e5c68a`, Shelf `bdf3ba9`, HANDOFF `78ed4ad`, Lodestar `2058877`, Loom `2943379`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at c3d16cd`, run twice, gave **SENDABLE, 7 warnings** both times: 6602 tests, 0 failed, 27m15s.
- **check_shelf** at Shelf bdf3ba9: PASS, "42 rules files and 456 standard blueprints, all identical". tester-data has 0 diffs against it.
- **Build**: `builds/test318`.
- **Run**: 16 launches (4 chargens and 12 loads), 8 at each size. endrun: "all 16 launches have their log".
- **abscan**: every live and pristine save, 0 hits each.

## Fixtures

- **Real chargens** (chg318.sh), each made at 1920 and again at 1366: Sola, a Soldier, held on the Equipment page to read the purse, and Gavra, a Jedi Guardian (Repair 4, Medicine 5).
- **Fight** (scratch-318df, -318mf): Gavra's save plus an AUTHORED Test Gunner (blaster pistol, 200 HP) at (5,3), and Force Deflection AUTHORED as a power of hers.
- **Vestments** (scratch-318dv, -318mv): Sola's save unchanged. The footlocker at (1,2) also holds a second Acolyte's Vestments, Sparring Gloves, Heavy, Knight Robe, Zeison Sha and Belt.
- **Companions** (scratch-318dc, -318mc): two AUTHORED blueprints with no gear. Vela (Jedi Consular 6) joins through dialogue in play. Mira (Jedi Sentinel 3) is in the save by one bare AUTHORED party.joined, with no seed, the shape of the Q2 defect.
- **Played saves**: scratch-318dvs, -318mvs, -318dcs and -318mcs, written through Options after play and reloaded in a fresh app.
- **Loads**: every load restored the pristine copy and checked its md5 first (loads.txt). fixtures.txt has the md5s.

## Results (read from frames)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Failed deflection on the fight line; ceiling down 1, max stays | PASS | PASS |
| 2 | List replaces the boxes, no outlines; Cancel changes nothing | PASS | PASS |
| 2 | OK returns with the pick fitted | DIFFERS, see below | DIFFERS |
| 3 | Blue text and borders on the bench and Lab, teal on Equip and Inventory | PASS | PASS |
| 4 | The deflect line shows | PASS | PASS |
| 4 | Every property once | **FAIL** | **FAIL** |
| 5 | Footlocker rows: names and pictures | PASS | PASS |
| 6 | Both Vestments remain through 7 swaps, a save and a reload | PASS | PASS |
| 7 | Marked placeholder in the footlocker, Equip and Inventory | PASS | PASS |
| 8 | With a slot picked: no-gear line first, no overlap | PASS, see Finding 3 | PASS |
| 9 | Companion's sheet, Repair and powers match her blueprint | PASS | PASS |
| 10 | Vibroblade text the same in the purse and in play | PASS | PASS |
| 11 | Long Sword as in TEST 317 | PASS | PASS |

Step by step (the same at both sizes unless it says otherwise):

1. **Failed deflection** (f1-turn3, f1b-turn2, f2-turn5). At 1920: "Test Gunner: Blaster Pistol · rolled 16 — d20 15 + attack 1 + Dexterity 0 · needed 15 — rolled 10 — d20 7 + attack 1 + Strength 2 · needed 16 — not deflected — hit · damage 1 — 1d8 1 · 11 left". The Force readout went from "17 of 17" to "11 of 16 (max 17)". After a second one it read "5 of 15 (max 17)". At 1366 the line is the same with other dice, and the readout also went to "11 of 16 (max 17)". With Force 5 no deflection was tried (seen at 1920).
2. **A box's list** (boxes, list1, list1-pick, list1-cancel, ok1, ok1-leave, reopen, asm1).
   - The list covers the whole left side, with no box outlines over it. Cancel returns to the boxes with nothing changed.
   - **OK returns to the boxes with the part held, not fitted.** The box stays empty, the part's text is in the pane and the button reads Assemble. Leaving there fits nothing. Pressing Assemble fits it.
   - workbench_screen.dart (lines 30 and 443) describes this on purpose, from the K2 session: pick, then Assemble. If so, the order's wording is what differs, not the app.
3. **Colours**: table below.
4. **Deflection lines** (list1-pick, lens, jenruax, fencing, pane1 to pane4). Exact wording:
   - Expert Deflection Emitter "Blaster Bolt Deflect Increase: +4"; Synthesized Kunda Lens "Blaster Bolt Deflect Increase: +1"; Crystal, Jenruax "Blaster Bolt Deflect Increase: +5"; Fencing Emitter "Blaster Bolt Deflect Decrease: -2".
   - What fails is in Findings 1 and 2.
5. **Footlockers** (f32-box, f42-box, f12-box): every visible row has its name and a picture: "Visas Marr's Lightsaber", "Double-Bladed Lightsaber", "Synthesized Kunda Lens".
6. **Vestments** (body1, sw1 to sw7, inv-armor, v1r-inv0, v2r-inv-armor). The swaps, in order: Flex Heavy, Vestments, the other Vestments, None, Heavy, Knight Robe, Vestments. While one pair is worn, the list has an Equipped row and a plain row; otherwise it has one row with a 2. Both pairs are there after the reload.
7. **Placeholders**: Acolyte's Vestments, Sparring Gloves, Heavy, Knight Robe, Zeison Sha and Belt all show the magenta tile with their name. No row was blank. In the Inventory I framed the armour rows at both sizes and the Belt at 1920; the Sparring Gloves were read in the footlocker only.
8. **No-gear line** (mira-body, vela-body, vela-hand): "no equipment is recorded for Vela — a companion is a blueprint in the roster and carries none" is the first paragraph, and "nothing equipped in this slot" is below it with a gap.
9. **Companions** (mira-*, join0, vela-*, c1r-vela-sheet, c2r-vela-sheet). Everything I read matches the blueprints:
   - Mira, opened first after the load: level 3, 11/15/12/10/14/13, vitality 30, Repair 7, Force Valor and Stun Droid; Repair 7 in the bench's talk panel.
   - Vela, opened right after joining: level 6, 12/13/14/10/16/11, vitality 40, Repair 9, Medicine 3 (+3), Force Stun, Burst of Speed and Force Push; Repair 9 in the talk panel and "Repair (9)" at the bench. Her sheet is the same after the reload.
   - Mira's Security 4 was not opened.
10. **Purse** (ds-purse-vibro, ms-purse-*, bd-vibro): Feats Required, Damage Physical 1-10, 19-20x2, Balanced +2/+0 and the prose are word for word the same.
11. **Long Sword** (create-ls, create-made, bd-long): Component Cost 2, Repair (1), the same 12 Other rows, 30 to 28, In Inventory 1 to 2, breakdown value 1. Nothing about it changed. Around it, breakdown now also lists the Blaster Pistol and the carried Training Lightsaber, which TEST 317 odd 1 reported missing.

**Colours measured (step 3), 1920:**

| What | RGB |
|---|---|
| Current Skill, values, row names | (0,188,251), as ordered |
| Descriptions | (0,186,245) |
| Borders | (0,114,155), as ordered |
| Bars | (0,115,155) |
| Pane fill, inner band, page ground | (0,35,46), (0,45,64), (0,15,24) |
| Beige rows | (131,131,106) |
| Too-low skill | (204,51,0) |
| Equip and Inventory lines, text, description | (29,119,99), (47,196,165), (46,194,161) |

No teal is left on create, breakdown, upgrade, the boxes or the Lab, and no blue is on Equip or the Inventory. The description's (0,186,245) is the description font's own strongest pixel; the code's note says K2's frame 038 measures the same. At 1366 the letters are smoothed: descriptions peak at (0,186,245) and Current Skill's values at (0,174,232). Border and fills are exact there.

## Findings

1. **A fitted crystal's properties print twice, in two wordings** (step 4; pane2, pane3, jenruax, rubat).
   - Short Lightsaber with Jenruax: "Blaster Bolt Deflect Increase: +5", "Damage Bonus: 2, Energy", "Damage: +2", "Blaster Deflection: +5".
   - Lightsaber with Rubat: "Damage Bonus: 1, Energy", "Damage: +1", "Attack: +1".
   - The crystals' own panes in the list do the same. partLines (item_description.dart:74) joins the pane lines and the text's lines, and drops a repeat only when the words are the same.
   - It is a text fault only: worn, the Lightsaber with Rubat counts the damage once (6-20).
2. **An emitter's "Defense Bonus: 1" is lost** (step 4; list1-pick, pane1, eqA, eqB). The Expert Deflection Emitter and the Fencing Emitter each show it on their own pane. The fitted saber's pane does not, and DEF stays 15 with that Lightsaber worn. partLines leaves out every "Defense Bonus" line because an armour part's bonus folds into the armour's own; a lightsaber has none to fold into. Whether K2 adds it to the wearer's Defense I did not check.
3. **On a companion's Equip page, before a slot is picked, two red lines run behind the slots** (mira-eq2, both sizes). The no-gear line passes behind the head slot, which hides part of "Mira — a companion". "You cannot equip or remove an item from this slot." passes behind Config 2's left hand. Step 8 as ordered passes; this is the page before it.

## Odd ones

1. **Lightsaber, Double-Bladed and Short Lightsaber are yellow in the footlocker** and blue, red and green in the bag and at the bench (TEST 317 odd 8's second half).
2. **Two Long Swords, two texts**: the purse's says "but still effective in the right hands", the bench's "but effective in the right hands". They are two catalogue rows (g_w_lngswrd01 and w_melee_02).
3. **Current Skill is an empty heading** until a row is picked (c1-mira-create).
4. **The Inventory opened with Vela in control shows Gavra** and Gavra's gear (c1-vela-inv).
5. **After a reload Gavra is in control**, though I saved with Vela in control (c1r-first, c2r-first).
6. **Vela's sheet reads Experience 15000, Needed 6000.** It looks like the amount still to earn (level 7 at 21000). I did not compare it with K2.
7. **The defeat status line** now reads "Gavra: 0 of 12 · force 5 of 15 (max 17) · the party fell here".

## Misses

1. **After closing Purchase Gear in the chargens**, the Equipment page was left in purchase mode. I pressed Recommended to get the standard gear back before going on, at both sizes.
2. **In c1 I clicked Vela and then (2,2) first.** A click does not start a talk, and (2,2) is walled in by the footlockers, the bench and Vela, so "there is no way there" is right. I walked to (1,3) and stepped into her.
3. **Step 1 is one short sequence of dice per size**: two failed deflections at 1920 and one at 1366.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- At 15:41 /tmp/kotor-dart.lock was held by Coder's live mutant run: PID 696162 (dart, parent 696123) and its two clang children, cwd under kotor-coder/t307/KOTOR-RPG-APP, started by gen_mutants.py. That is a normal run, so I left it alone.

## Tools

- tl/chg.sh takes HOLDEQ=1: it waits on the Equipment page so the purse can be driven by hand. selftest has a new section 11h; mutants M42 to M44 are killed. The full selftest gives 137 PASS in 46 s. The mirror is MAIN_WORK `a359dc41`.
- run/: chg318, mkfx318, s318, sv318, fight318, load318, hold318, u318, media318 (.sh), and px318, stack318 (.py). They are in the media folder's scripts/.
