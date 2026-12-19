# TEST 307: the TEST 305 hash (app 645c69d)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, reading sheets, both gate outputs, dev logs, every fixture save and the driver scripts are in MAIN_WORK `f1c3d2e0`, `media/screens/test-307/645c69d/` (PROVENANCE.txt).

Received since my last report:
- MAIN 2026-12-19: TEST 306 ACCEPTED, no findings. Gates 2-3 were correct to report and leave alone. Odd 1 is the wear gate, odd 3 is ruling (h), odd 2 is item 37 (l), and odd 5 means copies of one save count as one sample. Misses accepted. TEST 307 GO. Logged in HANDOFF f8cb4df.

## Shared trees at the start

- HANDOFF (shared): 02e733c5 = origin, clean. ff to f8cb4df after my log.
- MAIN_WORK (shared): a49f2c6d = origin, clean. Equal to origin, so no report needed. It has since moved on origin to 2b9fd45c (sitting.py) and f1c3d2e0 (my media).

## Build

- **Heads**: app `645c69d`, Lodestar `90e76b3`, Loom `5fbf5e1`, Shelf `d1bcd7c`, MAIN_WORK `a49f2c6d`, HANDOFF `02e733c`, Lens `e449221`, Atlas `0b7cc47`. Every origin contains Coder's head and equals it (HANDOFF was one ahead, with my log).
- **App**: a fresh clone in `builds/test307`, build exit 0, pubspec.lock OK.
- **check_shelf at d1bcd7c**: "39 rules files and 166 standard blueprints, all identical". tester-data packages ff 3377ff6 -> d1bcd7c.
- **Gate**: `gate.py --at 645c69d` twice. **SENDABLE** both, with the same **6** warnings. That is TEST 306's seven less check_docs_mirror: check_citations, audit_docrefs, check_item_names (one of its rows is a_helmet_27, the visor I authored below), check_event_producers, check_player_strings, audit_superseded. Tests line: "FULL at 645c69d, 6409 tests, 0 failed, 26m50s, run 2026-12-18T12:04:41".
- **Scripted first steps**:
  - teststart OK. live-start = TEST 306's live-end; live-end = live-start.
  - 24 launches on wbtest; endrun: "all 24 launches have their log".
  - 24 loads, each with BEFORE md5 = AFTER md5 and frames. No app running at the end.

## Fixture

- **One package copy** (bed307.sh): tester-data at Shelf d1bcd7c, plus ion-vs-droid's droid at [4,1] in the scratch workbench-bed (HP 200).
  - It also has four authored blueprints: TEST 306's Verpine; Gamorrean Gauntlets (`a_gloves_06`); Enhanced Shielding Visor (`a_helmet_27`, a mask: Armor 3, no Dexterity); Echani Accuracy Gloves (`a_gloves_23`).
  - The Shelf was never touched.
- **Every fixture** is TEST 299's wb-296 / wb-s296 (Jedi Guardian, Str 16, Dex 14, no Two-Weapon Fighting feat) plus heavy, light and medium proficiency, with events appended (mk307.sh / fx307.sh, all read back in fixtures.txt).
- **Nothing was fitted on the bench in this test.** The part-fitted events are authored in exactly the shape the TEST 305/306 bench wrote (subject, item, instance `ITEM#N`, part). The panes and fights below show the game reads them as fitted.
  - **wd**: two Blaster Pistols, the Accuracy Scope and Ion Charger fitted on `blaster-pistol#1`; main hand `#1`, off hand the plain `blaster-pistol`. **ws**: the same with the hands swapped.
  - **ml**: Short Sword main, Long Sword off. **mb**: Long Sword main, Short Sword off.
  - **a3**: two Flex Heavy, Heavy Bonded Plates Mark I fitted on `flex-heavy-armor#1`, the plain one worn, a pistol in the main hand. **a3b**: a copy of a3 taken before any load, for the swap.
  - **e1**: Flex + pistol + Frozian Scout Belt. **e2**: e1 + the visor. **e3**: Flex + pistol + Gamorrean Gauntlets. **e4**: Flex + pistol + Echani Accuracy Gloves.
  - **vr**: the Verpine, plus the rifle feat.
  - **kc**: TEST 306 kc's four events, md5 f8a7caee / 07fe16c9, byte-identical to 306's.

## Results (1920 and 1366 alike, read from frames)

| Step | 1920 | 1366 |
|---|---|---|
| 1 parts go with their instance | PASS, swap PASS | PASS, swap PASS |
| 2 balanced | PASS; no bonus with the long sword off | PASS |
| 3 two Flex Heavy | PASS: armor 10, then 11 | PASS |
| 4 accessories | PASS on the fight line, pane and Equip; the sheet shows totals only (finding 1) | same |
| 5 regression | PASS | PASS |

1. **Parts go with their instance.**
   - wd Equip: **main +2, off -1** (Attack Modifier).
     - Main pane: "Balanced: +2/+0 vs. two-weapon penalty if used in the off hand", "**Attack: +1**", "**Damage Bonus vs Droid: 1-4, Ion**".
     - Off pane: the Balanced line only, with no Attack and no vs-droid line.
   - Main line: "Blaster Pistol · rolled 13 — d20 15 + attack 1 + Dexterity 2 + **weapon 1** − dual-wield 4 + small offhand bonus 2 − point blank 4 · needed 9 ... hit · damage 9 — 1d8 4 + **vs droid ion 1d4 3** + Dexterity 2" (wd-r4).
   - Off-hand line, same frame: "off-hand: Blaster Pistol · rolled 12 — d20 17 + attack 1 + Dexterity 2 − dual-wield 4 − point blank 4 ... hit · damage 8 — 1d8 6 + Dexterity 2".
   - All 7 off-hand lines at 1920 have no "weapon 1" and no "vs droid ion". Every main-hand line keeps "+ weapon 1", and every main-hand hit keeps "+ vs droid ion 1d4 N".
   - 1366 s-wd: Equip +2 / -1, the same panes. Main hits "1d8 7 + vs droid ion 1d4 2", "1d8 8 + vs droid ion 1d4 4"; the off-hand lines carry no parts.
   - **Swapped (ws)**: Equip **main +1, off +0**.
     - The plain main pane has no parts; the fitted off pane has Attack +1 and vs Droid 1-4, Ion.
     - Main lines: "+ attack 1 + Dexterity 2 − dual-wield 4 + small offhand bonus 2 − point blank 4", with no weapon 1 and no ion.
     - Off-hand lines: "+ attack 1 + Dexterity 2 + **weapon 1** − dual-wield 4 − point blank 4". Off-hand hits read "1d8 5 + **vs droid ion 1d4 3**", "1d8 4 + vs droid ion 1d4 3" and "1d8 3 + vs droid ion 1d4 2". **The parts follow the fitted pistol.**
     - 1366 s-ws is the same (off-hand ion 1d4 4 and 1d4 2).
2. **Balanced.**
   - Pistol pair (wd): the main line has "**− dual-wield 4 + small offhand bonus 2**", and the off line has "− dual-wield 4" with nothing added. Equip's main-hand attack includes it: +2 = 1 + 2 + weapon 1 − 4 + 2.
   - Both pistols' panes, and the Short Sword's, show the Balanced line. **The Long Sword's pane has no Balanced line.**
   - **Long Sword in the off hand (ml)**: main "Short Sword · ... + attack 1 + Strength 3 − dual-wield 4 · needed 9"; off "Long Sword · ... + attack 1 + Strength 3 − dual-wield 4". **No bonus.** Equip +0 / +0.
   - **Short Sword in the off hand (mb)**, as a melee control: main "Long Sword · ... − dual-wield 4 + small offhand bonus 2"; off "− dual-wield 4". Equip **main +2, off +0**.
   - **Dual-wield penalty numbers**: **4 on each hand** in every pair (pistol/pistol, short/long, long/short). The main hand nets −2 when the off hand is balanced; the off hand stays −4. The off-hand damage reads "Strength (off hand) 1" (half of +3).
   - 1366: the same lines and Equip numbers for s-wd, s-ml and s-mb.
3. **Two Flex Heavy.**
   - a3 body list: "Flex Heavy Armor (Equipped)" pane "Defense Bonus: **10**, Max Dexterity Bonus: +3". The bag's "Flex Heavy Armor" pane reads "Defense Bonus: **11**, Max Dexterity Bonus: +3, Dexterity: -2".
   - a3 worn: DEF 24, sheet 24, HUD "Defense base 10 + Dexterity 2 + **armor 10** + class 2 = 24".
   - a3b swap: Equip, body, row 3 (pane 11), then OK. The save's body is now `items/armour/flex-heavy-armor#1`. The list again shows the worn row as pane 11 and the other as 10.
   - After the swap: sheet Dexterity 12 (+1), DEF 24, sheet 24, HUD "Defense base 10 + Dexterity 1 + **armor 11** + class 2 = 24". The armor term goes 10 -> 11. The total stays 24 because the plates' Dexterity -2 costs one point.
   - 1366: the same (s-a3 armor 10 = 24, s-a3b armor 11 = 24).
4. **Accessories.**
   - **Frozian Scout Belt** (e1):
     - Belt pane: "**Defense Bonus: 1**, Skills: Stealth +3, Dexterity: +3". Dexterity 17 (+3), within the Flex's cap of 3.
     - DEF 26, sheet Defense 26.
     - Fight HUD: "Defense base 10 + Dexterity 3 + **armor 10 + belt 1** + class 2 = 26".
   - **Two Armor accessories** (e2: belt 1 + visor 3):
     - Visor pane "Defense Bonus: 3".
     - HUD "Defense base 10 + Dexterity 3 + armor 10 + **mask 3** + class 2 = 28", with no belt term. **Only the best counts.** Sheet 28.
   - **Gamorrean Gauntlets** (e3):
     - Pane "Attack: -1, Damage Bonus: 4, Bludgeoning".
     - Character Info, in red: "**Attack: -1 gauntlets**". Equip main +2.
     - Lines: "Blaster Pistol · rolled 9 — d20 11 + attack 1 + Dexterity 2 **− gauntlets 1** − point blank 4".
   - **Echani Accuracy Gloves** (e4):
     - Pane "Attack: +1, Damage Bonus: 5, Bludgeoning, Dexterity: +1".
     - Character Info "**Attack: +1 gauntlets**". Equip +4.
     - Lines "+ attack 1 + Dexterity 2 **+ gauntlets 1** − point blank 4".
   - e3 and e4 Defence 24 (no Armor on either glove).
   - 1366: the same numbers and words (HUDs 26 / 28 / 24 / 24, sheets the same, "Attack: -1 gauntlets" / "Attack: +1 gauntlets", Equip +2 / +4).
   - The sheet: see finding 1.
5. **Regression.**
   - Jamoh on kc: pane "Medium; Defense Bonus 11; Max Dex +2; Immunity: Critical Hits; Strength +1". DEF 25, sheet 25, HUD "Defense base 10 + Dexterity 2 + armor 11 + class 2 = 25" at both sizes.
   - Verpine (vr r2): "rolled 18 — d20 17 + attack 1 + Dexterity 2 + enhancement 2 − point blank 4 ... hit · damage 38 — 1d10 4 + ion 1d10 8 + vs droid ion 1d10 5 + vs droid ion 2d10 7+10 + enhancement 2 + Dexterity 2". Its lines are identical to TEST 306's rf (odd 4).
   - 1366 s-vr r2: damage 33 — 1d10 5 + ion 1d10 4 + vs droid ion 1d10 3 + vs droid ion 2d10 10+7 + enhancement 2 + Dexterity 2.

## Findings

1. **The Character sheet does not name the accessory's Armor; only the fight line does.**
   - MAIN's step and EQUIPMENT-01 §5.7 say "the sheet and the fight line name it by its kind".
   - The Stats tab shows only the total (Defense 26 with the belt, 28 with belt and visor). Character Info lists feats and, for the gloves, the attack ("Attack: -1 gauntlets"), but no Defence terms. Clicking the Defense row opens nothing (e2-ch-def).
   - So "belt 1" and "mask 3" appear on the fight HUD only. The sheet names no Defence term of any kind, armour included. It may be that no sheet breakdown was ever meant, and the rule's "sheet" means the total.

## Odd ones

1. The Gamorrean Gauntlets pane (K2's text) says "They have no practical effect when wielding a weapon", yet their -1 applies to the pistol. That is the §5.7 fold working as written; I report it only because the pane says otherwise.
2. The visor's pane reads "Feats Required: Armor Prof Medium", where body armour reads "Armor Proficiency - Medium". Its name is K2's "Enchanced Shielding Visor", which check_item_names already holds as a warning.
3. Step 3's Defence total does not move on the swap (24 -> 24), because Mark I's Dexterity -2 offsets the +1. The armor term itself moves 10 -> 11, as asked.
4. Replayed seed: vr's lines are identical to TEST 306 rf's (38, 31, 30), and ml/mb share d20 sequences. Each fixture is one sample.
5. OCR of the status box is weak at 1366. The 1366 lines in this report were read from the frames themselves.

## Misses

1. a3b at 1920: I opened Character without okhelp, so the help box swallowed the fight script's clicks. I closed it, framed the sheet and redid the fight. The bad frames are kept in `a3b-bad-help-popup/`.
2. kc: my first copy came from TEST 306's played scratch save (md5 4d7c6ddf). I deleted it before any load and rebuilt kc from the 299 source with 306's four events (f8a7caee / 07fe16c9).
3. wd at 1920: my second hand-click went to the open main list, not the off-hand cell, so wd-offlist duplicates wd-mainlist. wd-offlist2 is the off hand's pane. do307.sh cancels between the two from then on.
4. Piping fx307 through `head -1` broke mkev's pipe and stopped two kc builds. Nothing was written (the script removes its dir on failure).

## State

- Report HANDOFF (this commit); media MAIN_WORK `f1c3d2e0`; TESTER-STATE updated.
- Scripts in `~/kotor-tester/run`: bed307, fx307 (adds FIT), mk307, do307 / do307a / do307e, run1366_307, ocrbox307, sheet307.
