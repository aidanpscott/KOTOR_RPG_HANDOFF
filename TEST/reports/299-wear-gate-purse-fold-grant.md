# TEST 299: the wear gate, the purse, the fold and the grant

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, help-box raw frames, both gate outputs, dev logs, fixtures, the authored blueprints and dialogue copies, fixture saves, load logs and the driver scripts are in MAIN_WORK `a42df835`, under `media/screens/test-299/fe0346e/` (see PROVENANCE.txt there; 455 files, staged = disk).

Received since my last report:
- MAIN's acceptance of TEST 298, with the note to record every authored event line from the save itself (logged HANDOFF `c48e3ea`).
- The TEST 299 order (logged `bddf97f`) and the go with Coder's heads (logged `4398be9`).

## Build

- **Heads**: app `fe0346e`, Shelf `c0c09a3`, Lodestar `37f8e35`, MAIN_WORK `65561566`, HANDOFF `9552e4d` (plus my log commit), Loom `9bd3755`, Lens `e449221`, Atlas `0b7cc47`. All were at origin and clean at the start.
- **App**: a fresh clone in `builds/test299`, built debug, exit 0. pubspec.lock OK. The app pins Lodestar `37f8e35`.
- **Gate**: `scripts/gate.py --at fe0346e` twice from the project MAIN_WORK. Both runs:
  - state MAIN_WORK 65561566 · HANDOFF 4398be9 · KOTOR-RPG-APP fe0346e · Lodestar 37f8e35 · Loom 9bd3755 · Shelf c0c09a3 · Atlas 0b7cc47 · Lens e449221;
  - **DO NOT SEND**, with one blocking failure, `check_engine_pin.py`. Run alone, it says "Loom is pinned behind Lodestar", lock `4228a09c0ef3`, main `37f8e3551b94`;
  - FULL at fe0346e, 6320 tests, 0 failed (run 2026-12-15T12:05:09); FOR TESTER CORE the same;
  - 6 warnings: check_citations, audit_docrefs, check_item_names, check_event_producers, check_player_strings, audit_superseded.
  - Every head in the state line was origin's. The block comes from the Loom lock, not from any tree of mine, and the app under test does not pin through Loom. I went ahead on that basis, as with TEST 219's shared-tree block.
- **At the end**: every shared tree was at origin and clean. HANDOFF `4cb074b`, MAIN_WORK `9eb1c2a9`, the app `6e39ea4` and Loom `6de51e2` had moved on during the run.
- **Packages**: tester-data fast-forwarded to Shelf `c0c09a3`. check_shelf: 36 rules files and 166 standard blueprints, all identical.
- **Scripted first steps**: live-start equals live-end. framefirst and sxcheck ran in every click helper. Sound was on wbtest from launch at every launch: all 20 load launches have the sndcheck line in loads.txt. 15 dev logs are kept, each with exactly one "gui sounds: ready (7)". The first nine 1920 logs were lost (see Misses).
- **Species**: Human at both sizes.
- **Sizes**: 1920x1080 and 1366x768 (`s-` tags). Every step and every fight has its own fresh dir.

## Fixture

All scratch copies; the live saves and the Shelf are untouched. Every md5 and every authored event line is in `fixtures.txt`, printed from the save by `evdump299.py` as soon as it was written.

- **Step 1 (j1, s-j1)**: TEST 296's Jedi Guardian `wb-296` / `wb-s296`, made by mkjedi296.py (md5 `c92ff880` / `8ed9c0a1`). The Blaster Rifle is worn in weapon_r_1 and the character has no rifle proficiency. The hostile Test Droid is in the dir's own Workbench Bed.
- **Step 2 (b1, s-b1; b2, s-b2)**: the same Jedi, plus:
  - `bastila.item` (Bastila's Lightsaber, base double-bladed-lightsaber, `g_w_dblsbr006`, md5 `36900ba8`);
  - `item.acquired`;
  - a `character.equipment-set`, the save's last map with `weapon_r_1` = `items/weapons/bastila`.
  - b2 also has `{"kind":"character.power-taken","step":"play","payload":{"id":"battle_meditation"}}`.
- **Step 3 (f1, s-f1)**: TEST 296's Soldier with `flat-blade.item` (base short-sword, damage "1d6 + 2", `2917f2f2`).
- **Step 4 and 6 (p4, s-p4; sol, s-sol)**: fresh chargen in Tester Push. p4 is a Marksman with Skills left unspent (SKQ=1, the question framed), the Standard Gear scanned, then finished and Equip opened. sol is a Soldier with the Standard Gear scanned.
- **Step 5 (o5, s-o5)**: `onjo-bed.sav` as it is (`fb87f36c` before and after).
- **Step 7 (m7, s-m7c)**: Store Bed `boot-rich.sav` as it is (`75816e16`).
- **Step 8 (r1, s-r1)**: `tester-force-dark.sav` (Noxa, dark Jedi Consular 20) plus `item.acquired items/armour/star-forge-robes`. `star-forge-robes.item` (base robe-5, `g_a_mstrrobe07`, the light side robes, `2050fed1`) is in the dir's endar-spire.
- **Step 9**: `tester-force-dark.sav` with the trooper's "sir-i-did" line edited.
  - g9, s-g9: force_crush with no source (`386e961f`).
  - h9, s-h9: force_crush with `source = "story"` (`97a5fb6d`).
- **Loads**: 20 load launches, each with BEFORE and AFTER md5s and a frame at the Load click. Two s-m7 entries are not loads; loads.txt notes both.

## Results

**Step 1: wb-296's Jedi with the Blaster Rifle. Sheet and fight PASS at both sizes; the Equip row is not red (Finding 1).**
- **Fight**: unarmed, with no rifle swing. At 1920: "unarmed · rolled 10 — d20 6 + attack 1 + Strength 3 · needed 10 — hit · damage 4 — 1d3 1 + Strength 3 · 196 left". At 1366: "unarmed · rolled 15 … damage 6 — 1d3 3 + Strength 3 · 194 left".
- **Character sheet, Character Info tab**, in red: "Blaster Rifle has no effect: it needs the Weapon Proficiency: Blaster Rifle feat."
- **Equip, main hand**: the rifle's row reads "Blaster Rifle (Equipped)" in teal, not red, with no red border. Its pane's "Feats Required: Weapon Proficiency - Blaster Rifle" is teal too.

**Step 2: Bastila's Lightsaber on the Guardian. PASS at both sizes.**
- **Without Battle Meditation (b1, s-b1)**:
  - the sheet says, in red, "Bastila's Lightsaber has no effect: it needs the Battle Meditation feat.";
  - the fight is unarmed ("unarmed · rolled 10 … damage 4 — 1d3 1 + Strength 3" at 1920, "damage 6 — 1d3 3 + Strength 3" at 1366).
- **With Battle Meditation (b2, s-b2)**: no note on the sheet, and the saber is swung with both blades.
  - 1920: "Bastila's Lightsaber · rolled 18 — d20 17 + attack 1 + Strength 3 − dual-wield 3 · needed 10 — hit · damage 15 — 2d10 4+8 + Strength 3 · 185 left", with an off-hand swing.
  - 1366: main hand "damage 12 — 2d10 1+8 + Strength 3 · 188 left"; off-hand "damage 16 — 2d10 5+8 + Strength 3 · 172 left".

**Step 3: the Flat Blade. PASS at both sizes.**
- The Equip pane ends "Damage Bonus: 2", after "Balanced: +2/+0 vs. two-weapon penalty if used in the off hand".
- Fight, 1920: "Flat Blade · rolled 20 … hit · damage 10 — 1d6 4 + bonus 2 + Strength 4 · 190 left".
- Fight, 1366: "damage 7 — 1d6 1 + bonus 2 + Strength 4 · 193 left".

**Step 4: the chargen purse. PASS at both sizes.**
- The Marksman Rifle's Standard Gear pane starts "Feats Required:" then "Weapon Proficiency - Blaster Rifle", then "Damage: Energy, 1-10". TEST 291's started "Damage: Energy, 1-10".
- In play, Equip > main hand: "Feats Required: Weapon Proficiency - Blaster Rifle / Damage: Energy, 1-10 / Critical Threat: 19-20,x2".
- I compared the pane areas pixel by pixel with TEST 291's tiles (difference over 40).
  - Marksman: only the Marksman Rifle pane differs. Clothing, Hold Out Blaster, Adrenal Stamina, Medpac, Dockworker's Treads and 100 Credits are identical, at 1920 and 1366.
  - Soldier: every pane TEST 291 framed is identical at both sizes: Clothing, Blaster Rifle, Short Sword, Adrenal Strength, Frag Grenade, Medpac, Dockworker's Treads, 100 Credits.

**Step 5: the can't-equip box. PASS at both sizes.**
- "You cannot equip this item. You don't have the prerequisites. Please see the item description." with "Armor Proficiency: Medium".
- 1920: 14 px after "item." and 13 px after "prerequisites.", against 13 px word gaps.
- 1366: 10 px and 9 px, against 9–10 px word gaps.

**Step 6: the Skills question. PASS at both sizes: one space.**
- "You have not spent all of your skill points. These will be saved and you may spend them the next time you gain a level. Do you wish to continue?"
- 1920: 13 px after "points." and 13 px after "level.", against 12–13 px word gaps. TEST 298 measured 25 px.
- 1366: 10 px and 9 px, against 9 px word gaps. TEST 298 measured 18 px.

**Step 7: the Store Bed's quick-fix merchant. All three for sale at both sizes; the Strong Gas Mine does not read "3.3 m" (Finding 2).**
- Deadly Sonic Mine: "Secondary: DEX -4 for 30 secs", "Area of Effect: 3.3 m radius", "Save :" once ("DC30 for half damage and to negate DEX loss").
- Devastating Sonic Mine: "DEX -6 for 30 secs", "3.3 m radius", "Save :" once ("DC35 …").
- Strong Gas Mine: "every 6 secs" and "Save:" once ("DC25 for no effect"), but "Duration: 36sec" and "Area of Effect: 3.3m radius". The pane has no space before "m": the "3.3m" letters touch, while Deadly's "3.3 m" has a 12 px gap.

**Step 8: the Star Forge Robes on a Jedi Consular. PASS at both sizes.**
- "You cannot equip this item. You don't have the prerequisites. Please see the item description. Star Forge Robes has no effect: it needs to be Light Side."
- No feat is named in the box. The pane still lists "Feats Required: Jedi Defense". Every Jedi class's starting_proficiencies include jedi_defense, so Noxa has it.

**Step 9: a dialogue power grant with no source. PASS at both sizes.**
- **g9, s-g9**: after reply 3 the panel shows "Force Crush was not granted: this line does not say whether it was taught or given by the story". The trooper goes on ("Sir. I did not see your rank in this light. Carry on."), and [Leave.] is offered and works.
  - app.log: "⚠ content: a power grant names no source (taught or story), so it was not written: force_crush, source none".
  - The save after play has no force_crush line. The dialogue lines end at `{"kind":"dialogue.node-reached","step":"play","payload":{"conversation":"trooper-challenge","node":"sir-i-did"}}`.
- **h9, s-h9 (control)**: "You have gained a new dark side Force power: Force Crush."
  - The save recorded `{"kind":"character.power-taken","step":"play","payload":{"id":"force_crush","source":"story","at_level":20}}`.
- **TEST 298's missing e1 line**, read now from its media save: `{"kind":"character.power-taken","step":"play","payload":{"id":"force_enlightenment","source":"story","at_level":20}}`.

## Findings

1. **A worn item the wearer cannot use is not marked red on Equip.** On j1 / s-j1, the worn Blaster Rifle reads "Blaster Rifle (Equipped)" in teal, with no red border, even though the sheet says it has no effect. On b1 the worn Bastila's Lightsaber is the same, while the unworn Blaster Rifle below it does get the red border. The order expected the rifle "in red with the unmet feat". At both sizes.
2. **"3.3 m" does not hold for the Strong Gas Mine.** Its pane reads "Duration: 36sec" and "Area of Effect: 3.3m radius". This is the installed K2 `dialog.tlk` string word for word ("…Duration: 36sec\n\nArea of Effect: 3.3m radius\n\nSave:\nDC25 for no effect…"), and the same as base-rules items.toml. The two sonic mines read "3.3 m". So the order's expectation, not the app, differs from the installed text.
3. **The gate reads DO NOT SEND at fe0346e** for check_engine_pin: Loom's lock is behind Lodestar main (4228a09 against 37f8e35). By the end of the run Loom had moved to `6de51e2`.

## Odd ones

- Bastila's Lightsaber's Equip pane lists only "Feats Required: Weapon Proficiency - Lightsaber". It does not list Battle Meditation, although items.toml's feats_required has both and the sheet names Battle Meditation.
- In the trooper conversation, the reply line and the not-granted notice are drawn across the top status box (the "Noxa" box), at both sizes.
- The Skills question box is translucent; the Skills pane text behind it shows through, as in TEST 298.
- The Marksman Rifle row has no icon, in chargen and on Equip; TEST 291's frames show the same.
- At 1366, findpkg needed a smaller scroll step (STEP=15) to find Store Bed.
- I did not load d-blade-bait.sav; MAIN's note on its Contraband Blade was taken as information, not a step.

## Misses

- **Nine dev logs lost**: `shots/t299/devlog` did not exist, and rl299's copy failed silently. The logs of j1, b1, b2, f1, o5, r1, g9, h9 and m7 (all 1920) are gone. Each of those launches does have its sndcheck "on wbtest from launch" line in loads.txt. The folder was made before the p4 launch, and every log since is kept.
- **A false load at 1366 (s-m7)**: findpkg did not find Store Bed, no save scan came, and ld1299's wait fell through and clicked anyway. A package with 0 saves ended up open. loads.txt has an AFTER line for it, with a note that it was not a load. ld1299 now stops when no scan line appears (s-m7b stopped correctly), and s-m7c loaded with STEP=15.
- **A partial dir**: fx299's first run broke on the apostrophe in "Bastila's" after it had made scratch-299b1. I removed that dir and made b1 again.
- **My own wait**: one wait used `pgrep -f` and would have matched itself. I stopped it before it did anything and waited on the PID instead.
