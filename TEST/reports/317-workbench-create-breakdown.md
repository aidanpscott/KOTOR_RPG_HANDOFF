# TEST 317: the K2 workbench: create, breakdown, upgrade (app 1f92263)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `56cf975f`, `media/screens/test-317/1f92263/`. Frame names are given in brackets; d1, d14 and f1 are 1920, n1, n14 and g1 are 1366.

Received since my last report: MAIN 2026-12-24's TEST 317 order (logged in HANDOFF `718ad58`) and MAIN 2026-12-24's correction, no watchdog (logged in `e1cb48c`).

**Result: steps 0 to 14 PASS at both sizes, and so do B12 and B13.** One count differs from the order: the Medpac row is 4, not 2, because the chargen kit already holds 2 (step 1).

## Build

- **Heads**: every origin contains the heads MAIN named: app `1f92263`, Shelf `a5d4987`, Lodestar `2058877`, Loom `2943379`, MAIN_WORK `b5af0306`, HANDOFF `b5d4b91`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at 1f92263`, run twice, gave **SENDABLE, 7 warnings** both times: 6591 tests, 0 failed, 26m49s.
- **check_shelf** at Shelf a5d4987: PASS, "42 rules files and 456 standard blueprints, all identical". tester-data has 0 diffs against it.
- **Build**: `builds/test317`.
- **Run**: 12 launches, 7 at 1920 and 5 at 1366. endrun: "all 12 launches have their log".
- **abscan**: every live and pristine save, 0 hits each.

## Fixtures

- **Real chargens** (chg317.sh): Gavra, a Jedi Guardian, background Acolyte, made at 1920 (scratch-317dg) and again at 1366 (scratch-317ng). Skill points went to Repair 2 and Medicine 4 by hand, not Recommended, which buys Demolitions and Stealth; the script does this.
- **Totals from the sheet, both sizes: R (Repair) = 4, M (Medicine) = 5.**
- **Played saves** (scratch-317dg14, scratch-317ng14): the save written after steps 1 to 13, reloaded for step 14.
- **Fight copies** (scratch-317f1, scratch-317f1n): the same chargen saves, with an AUTHORED Test Gunner (blaster pistol, 200 HP) at (5,3) in the bed's own copy. fixtures.txt has the md5s.
- **Loads**: every load restored the pristine copy and checked its md5 first (tl/ld1.sh, loads.txt). Two early loads were lost (Misses 1).

## Results (read from frames)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 0 | Demolitions, Stealth, Security 0 / 0 at 0 ranks; Repair keeps its bonus; no Color Crystal line on chargen's saber pane | PASS | PASS |
| 1 | Components 30, Chemicals 20, Medpacs one row, Frag Grenade, Long Sword | PASS, Medpac 4 | PASS, Medpac 4 |
| 2 | Opens on Other, Total Components 30, unpicked names blue | PASS | PASS |
| 3 | Long Sword: cost 2, Repair (1), "Repair (4)"; 30 to 28, In Inventory 2 | PASS | PASS |
| 4 | Beige rows above R, none above R + 8, red skill, refusal box, nothing made | PASS | PASS |
| 5 | One row of 2; no confirm; 28 to 29 | PASS | PASS |
| 6 | Opens on All, six boxes, None first except Color, Violet fitted, icon violet | PASS | PASS |
| 7 | Violet saber breaks down, crystal lost; fitted Vibroblade refused | PASS | PASS |
| 8 | None + Assemble returns the edge; None on an empty box does nothing | PASS | PASS |
| 9 | Heavy Bonded Plates Mark III grey; Assemble fits nothing, no message | PASS | PASS |
| 10 | Atton's Ribbed Jacket refused, "Useable By: Atton" | PASS | PASS |
| 11 | Worn sword its own row, the other two one row with a 2; no count for one | PASS | PASS |
| 12 | Lab opens on Health, Chemicals 20; "Demolitions (0)"; Medpac 20 to 0 | PASS | PASS |
| 13 | Frag Grenade value 10, 0 to 10; Close goes to the world | PASS | PASS |
| 14 | Played save reloaded: same counts, made items and fitted part | PASS | PASS |
| B12 | "Strength 3 (two-handed)" and "Strength 1 (off hand)" | PASS | PASS |
| B13 | Regeneration +1 at the start of the wearer's own turn | PASS | PASS |

Step by step (the same at both sizes unless it says otherwise):

0. **Chargen and sheet** (dg-look-*, ng-look-*, d1-sk-*, n1-sk-*): Demolitions, Stealth and Security read Bonus 0, Total Rank 0, and 0 on the play sheet. Repair at 0 ranks read +2 / 2. The Training Lightsaber's pane on chargen's Equipment page was read from top to bottom and has no "Color Crystal" line (eg-itemlook, eg-itemlook2, ng-itemlook, ng-itemlook2).
1. **Footlocker (4,2)** (inv1): Components 30, Chemicals 20, Frag Grenade and Long Sword as ordered. The footlocker's own list shows Medpac 2; the bag shows one row of 4, because Gavra's kit starts with 2.
2. **Create opens on Other** (create0): Total Components 30. The 12 rows match the prediction from the rules data, in order and in colour. Colours are listed below.
3. **Long Sword** (create-ls, create-ls-made): Component Cost 2, "Skill Required to Create: Repair (1)", "Repair (4)" in the normal colour. Total Components went from 30 to 28, In Inventory from 1 to 2.
4. **Armor tab** (armor0, armor-beige, armor-refused, armor-ok): 19 rows, all as predicted. No level is above its skill + 8. The box reads "Your skill is too low to create this item." Total Components stays 28 and OK closes the box.
5. **Breakdown, Weapons** (bd-pick, bd-done): one row, In Inventory 2, Component Value 1 = max(1, floor(2 x 4 / 20)). One sword left, 28 to 29, no confirm box.
6. **Upgrade** (upg0, sab-*, upg-after): boxes Power Crystal, Color, Power Crystal on the left and Lens, Emitter, Energy Cell on the right. The pane has no "Color Crystal" line after Violet.
7. **Breakdown with parts** (bd-vib-ref, bd-sab-done, s14-inv2): the refusal box has the ordered text word for word, and the Vibroblade stays. The violet Lightsaber is worth 9 and took Components from 29 to 38. No Violet crystal is in the bag afterwards. The Blue one is there, because it came out when Violet was fitted.
8. **None** (s8-removed, s8-gripafter): the edge went back to the list; None on the empty Grip box changed nothing.
9. **Overlay** (s9-pick, s9-tried): Heavy Bonded Plates Mark I and Mark III, and Flexible Underlay Mark I in the other box, are grey. Assemble left the box empty with no message.
10. **Jacket** (eq-jacket-ok): "You cannot equip this item. You don't have the prerequisites. Please see the item description. Atton's Ribbed Jacket needs to be Atton."
11. **Three swords** (s11-three, s11-list, eq-main1): before wearing one, the row shows 3. With one worn, the worn row stands alone and the other row shows 2. With one carried there is no count.
12. **Lab** (lab0, lab-mine, lab-med-made): Medpac cost 20, Total Chemicals 20 to 0, Medpacs 4 to 5. "Demolitions (0)" is in red. The 7 Health and 6 Mines rows match the prediction at 1920, and 1366 lists the same rows.
13. **Lab breakdown** (lab-frag, lab-frag-done): 10 = floor(40 x 5 / 20). Total Chemicals went from 0 to 10.
14. **Played save** (s14-* against d14-*, n14-*): saved through Options as "after", then loaded in a fresh app. Four Inventory views before and after differ by 0 pixels at each size: Components 34, Chemicals 10, Long Sword worn + 2, Medpac 5. The Ion Cell is still in the Vibroblade's Energy Cell box (upgvib).

**B12** (f1-r*-a, g1-r*-a), from 1366 round 2: "damage 8 — 2d10 3+2 + Strength 3 (two-handed)" and "off-hand: ... damage 15 — 2d10 8+6 + Strength 1 (off hand)". The 1920 lines name the same two terms.

**B13** (Zeison Sha Gloves worn): vitality after the gunner's shot, then at Gavra's turn.
- 1920: 9 to 10, 7 to 8, 8 to 9, 4 to 5, 5 to 6, 6 to 7.
- 1366: 5 to 6, 6 to 7, 7 to 8, 8 to 9, 1 to 2, 2 to 3.
- No line of text says that she healed; only the number moves.

**Colours measured at 1920 (step 2):**

| What | RGB |
|---|---|
| Unpicked name | (0,188,251), as ordered |
| Beige name and beige border | (131,131,106), as ordered |
| Too-low skill, red | (204,51,0), as ordered |
| Grey part (step 9) | (153,154,139), as ordered |
| Border of a blue row | (29,119,99) |
| Normal skill text | (47,196,165) |
| List and right pane fill | (9,36,31) |
| Inner pane band | (9,47,47) |
| Pane outline | (26,109,92) |
| Page ground | (0,15,24) |
| Blue bars | (0,115,155) |

At 1366 every letter's pixels are smoothed, so text never reaches the full colour. The strongest pixels were blue (1,177,234), beige (122,124,100), red (187,49,3) and normal (44,181,153). The beige border is exact there, (131,131,106).

## Findings

1. **The parts list still draws over the boxes** (TEST 316 Finding 2, both sizes). On the Lightsaber the rows cross the top boxes' outlines, and a long list also crosses the fitted colour crystal's icon (sab0, sab-L1).

## Odd ones

1. **Items missing from breakdown.** Blaster Pistol and both Training Lightsabers are not listed. The catalogue gives the Blaster Pistol an AddCost (100 in K1, 25 in K2) and the Training Lightsaber none. Visas Marr's Lightsaber is left out too, as a plot item.
2. **Visas Marr's Lightsaber is listed for upgrade**, though its description says "Not Upgradeable".
3. **"Item(s) Received" leaves out Components and Chemicals**, and their rows don't get the orange "new" border in the Inventory.
4. **The box comes late.** Items made at the bench are announced only on leaving it ("Item(s) Received: Long Sword").
5. **The button stays on Assemble** after None on an empty box, or after a grey part. OK comes back only with Cancel or another box.
6. **Two Training Lightsabers** (kit and footlocker) list as two rows, while two Long Swords stack.
7. **Advanced Stabilizer Gloves are under breakdown's Misc**, not Armor.
8. **Footlocker names and icons** (TEST 316 odd 3 again): "Double Bladed Lightsaber", "Visas Marrs Lightsaber" and "Kunda Lens" have no icons. Lightsaber and Short Lightsaber have yellow icons there, and blue and green ones in the bag and at the bench.
9. **Zeison Sha Gloves**: the pane shows only "Constitution: +2", not Regeneration. Vitality stays 12 of 12 with them worn.
10. **Defeat text at 1366** (g1-r7-b, g1-defeat). Gavra fell in round 7. The status line reads "Test Gunner: 65 of 200 — in your campaign, Bench Room left you at 65 · Gavra: 0 of 12": the gunner's vitality is told as mine. The defeat box says "no save to go back to — this run was never saved", though I had loaded the run from Load Game. That save has no quick or manual mark, which is what the code checks.
11. **Dockworker's Treads** show the placeholder tile.
12. **workbench-bed's package.toml notes are out of date**: cost / 10, half yield, a disabled Create, the old box order, and Assemble as the way to take a part out.

## Misses

1. **Two loads were lost** (launches 073245 and 073454). My 110 s timeout cut the first before it finished. The second loaded, but its unit then ended and took the app with it. load317.sh now keeps the app in its own unit. loads.txt has one BEFORE without an AFTER for this.
2. **The first 1366 chargen stopped at the skills page** (mg, 07:57:46, no save written). My reader of the green rows (tl/cgrow.py) found 3 of 8 rows at 1366. I fixed it and ran the chargen again as ng.
3. **The first 1920 chargen framed only the top of the saber pane.** I made a second one (eg, scratch-317eg) to frame the rest. It was used only for that.
4. **B13's glove and B12's weapon came from one fight per size**, so each is one sequence of dice.

## Machine

- **Before the correction**: I looked for the owner's settings at 07:16. The owner had not logged out: CLAUDE_CODE_TMPDIR was empty and /tmp was 16 GB. There was no watchdog, and none is expected now.
- **Compile lock**: flutter_tester PID 153343, an orphan of Coder's about 6 hours old, held /tmp/kotor-dart.lock. I told Coder, who stopped it; about 2 minutes lost.
- **At the end**: no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2). At 08:32 /tmp/kotor-dart.lock was held by Coder's live test run: PID 403602, cwd kotor-coder/t307/KOTOR-RPG-APP, parent PID 403542 (its launching shell, under the systemd user manager). That is a normal run, so I left it alone.

## Tools

- tl/cgrow.py reads the 1366 skills page. tl/chg.sh takes SKILLADD, SKILLLOOK and ITEMLOOK. tl/findpkg.sh takes FROMEND. selftest has a new section 11s; mutants M38 to M41 are killed. The full selftest gives 135 PASS in 46 s. The mirror is MAIN_WORK `24129675`.
- run/: chg317, mkfx317, s317, p317, sv317, fight317, load317, media317 (.sh), and px317, pred317, stack317 (.py). They are in the media folder's scripts/.
