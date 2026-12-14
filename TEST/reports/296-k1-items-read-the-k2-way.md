# TEST 296: the K1 items read the K2 way

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, dev logs, fixtures, the blueprint files, fixture saves, load logs and every driver script are in MAIN_WORK `7b95723d`, under `media/screens/test-296/d4bebc5/` with PROVENANCE.txt (246 files, staged = disk).

Received since my last report:
- MAIN's acceptance of TEST 295 (logged HANDOFF `3020151`).
- The TEST 296 order on app `d4bebc5` (logged `41a8274`).

## Build

- **Heads**: the shared MAIN_WORK was at origin `ba1942b1` and clean before the start. The heads matched MAIN's list: app `d4bebc5`, Shelf `3f5987e`, Lodestar `3ff71a2`, Loom `2cdd120`, Lens `e449221`, Atlas `0b7cc47`.
- **App**: a fresh clone in `builds/test296`, built debug through `tool/one_at_a_time.sh` after `tool/env.sh`, exit 0. pubspec.lock md5 `cc6fc42b` at the start and at the end.
- **Gate**: `scripts/gate.py --at d4bebc5` twice from the project MAIN_WORK. Both runs: state MAIN_WORK ba1942b1 · HANDOFF 41a8274 · KOTOR-RPG-APP d4bebc5 · Lodestar 3ff71a2 · Loom 2cdd120 · Shelf 3f5987e · Atlas 0b7cc47 · Lens e449221. SENDABLE (5 warnings), FULL at `d4bebc5` 6299 tests 0 failed (run 2026-12-07T14:15:26), FOR TESTER CORE the same.
- **Packages**: tester-data moved to Shelf `3f5987e`. check_shelf: 36 rules files and 166 standard blueprints, all identical.
- **Scripted first steps**: live-start equals live-end. framefirst and sxcheck ran in every click helper. Sound was on wbtest from launch at every launch: 12 dev logs, each with exactly one "gui sounds: ready (7)".
- **Species**: `sp296.py` find and check read Human at both sizes.
- **Sizes**: 1920x1080 (`w1*`) and 1366x768 (`s-w1*`), each with fresh scratch dirs.

## Fixture

All scratch copies; the Shelf is untouched. Every md5 is in `fixtures.txt`.
- **Droid**: `mkbed296.sh` puts TEST 294's hostile Test Droid at (5,3) in the chargen dir's own Workbench Bed. Nothing else goes in there.
- **Items**: `fx296.sh` makes a new dir from the chargen dir's packages plus one save. It writes the rows into that dir's own Workbench Bed as Edit Copy generates them, and adds one `item.acquired` each. Edit Copy's generator is Loom's `copyStandard` → `ItemWriter.render`: name, base, catalogue, then damage only where the row's differs from its base type's, and defence = class + the row's Armor N. Every file is named by its base id.
  - **A**: `items/weapons/ion-rifle.item`, Baragwin Ion-X (`g1_w_ionrfl01`, damage "1d10 + 1d10 piercing").
  - **A**: `items/weapons/bowcaster.item`, Zaalbar's (`g_w_bowcstr003`). 1d10 is the base's, so it has no damage line.
  - **A**: `items/weapons/double-bladed-lightsaber.item`, Bastila's (`g_w_dblsbr006`). 2d10 is the base's, so no damage line.
  - **A**: `items/armour/armour-class-7.item`, Heavy Exoskeleton (`g1_a_class8001`, defence "+9" = class 7 + its Armor 2).
  - **V**: `items/weapons/ion-rifle.item`, the Verpine (`w_brifle_29`, damage "1d10 + 1d10 ion + 1d10 vs droid + 2d10 vs droid"), in its own dir.
  - Each file has the same path as a base-rules blueprint. The bag shows the items' own names, so the bed's file won.
- **Step 4's wielder**: the Soldier is refused Bastila's saber. The Equip list shows it red, and selecting it says "You cannot equip this item. You don't have the prerequisites. Please see the item description. Weapon Proficiency: Lightsaber" (`w1a-main-bastila`). So `mkjedi296.py` makes a Jedi Guardian from the Soldier save: class-added soldier → jedi_guardian, the header class likewise, and the Soldier's two class feats dropped. It loaded with no refusal ("force 17 of 17", "Jedi Guardian 1"), and A was added on top (`w1jb`, `s-w1jb`).
- **Loads**: every load has BEFORE/AFTER md5s and a frame at the Load click.

## Results

All five steps pass at both sizes. Each fight line below is in full, from the frame.

1. **PASS. Baragwin Ion-X.**
   - Pane, after the base lines (Feats, Damage: Ion, 1-10, Range: 28m, Critical Threat: 20-20,x2): exactly "Attack: +3" and "Damage Bonus: 1-10, Piercing". No Ion, vs Droid or Keen line.
   - Equip readout: Attack +6, damage 4-22.
   - 1920 (`w1a-ionx-attack1`): "Baragwin Ion-X Weapon · rolled 18 — d20 16 + attack 1 + Dexterity 2 + weapon 3 − point blank 4 · needed 10 · 1 square, increment 14 — hit · damage 21 — 1d10 10 + 1d10 piercing 9 + Dexterity 2 · 179 left · a shot uses Dexterity, not Strength".
   - 1366 (`s-w1a-ionx-attack1`): "Baragwin Ion-X Weapon · rolled 15 — d20 13 + attack 1 + Dexterity 2 + weapon 3 − point blank 4 · needed 10 · 1 square, increment 14 — hit · damage 14 — 1d10 3 + 1d10 piercing 9 + Dexterity 2 · 186 left · a shot uses Dexterity, not Strength".
   - The item's attack term is weapon 3. Against the droid nothing more rolls.
2. **PASS. Zaalbar's Bowcaster.**
   - Pane: exactly "Attack: +1". Critical Threat 19-20,x2.
   - Equip readout: Attack +4, damage 3-12.
   - 1920 (`w1b-bow-attack1`): "Zaalbar's Bowcaster · rolled 16 — d20 16 + attack 1 + Dexterity 2 + weapon 1 − point blank 4 · needed 10 · 1 square, increment 14 — hit · damage 12 — 1d10 10 + Dexterity 2 · 188 left · a shot uses Dexterity, not Strength".
   - 1366 (`s-w1b-bow-attack1`): "Zaalbar's Bowcaster · rolled 13 — d20 13 + attack 1 + Dexterity 2 + weapon 1 − point blank 4 · needed 10 · 1 square, increment 14 — hit · damage 5 — 1d10 3 + Dexterity 2 · 195 left · a shot uses Dexterity, not Strength".
3. **PASS. Heavy Exoskeleton.**
   - Pane (Inventory and Equip): Feats Required: Armor Proficiency - Medium, "Defense Bonus: 9", "Max Dexterity Bonus: +2", then exactly "Constitution: +1" and "Strength: +2".
   - Character sheet, the same at both sizes (`*-sheet-bare`, `*-sheet-exo`):

     | | Strength | Constitution | Defense | Will |
     |---|---|---|---|---|
     | Bare (Acolyte's Vestments, Defense Bonus 0) | 16 (+3) | 14 (+2) | **12** | +3 |
     | Exoskeleton worn | 18 (+4) | 15 (+2) | **21** | +1 |

   - Will drops because the Vestments' "Saves: Will +2" comes off with them.
   - The fight's Defense line with the suit on reads "Defense base 10 + Dexterity 2 + armor 9 = 21".
4. **PASS. Bastila's Lightsaber.**
   - Pane: Feats Required: Weapon Proficiency - Lightsaber, "Damage: Energy, 2-20", "Critical Threat: 20-20,x2", then the description. No property line at all.
   - Jedi Guardian Equip readout: Attack +1, damage 5-23.
   - Each attack swings twice, main and off-hand, at dual-wield −3.
   - 1920 (`w1jb-attack2`, after two misses on attack 1): "Bastila's Lightsaber · rolled 18 — d20 17 + attack 1 + Strength 3 − dual-wield 3 · needed 10 — hit · damage 15 — 2d10 4+8 + Strength 3 · 185 left / off-hand: Bastila's Lightsaber · rolled 6 — d20 5 + attack 1 + Strength 3 − dual-wield 3 · needed 10 — miss".
   - 1366 (`s-w1jb-attack1`): "Bastila's Lightsaber · rolled 12 — d20 11 + attack 1 + Strength 3 − dual-wield 3 · needed 10 — hit · damage 12 — 2d10 1+8 + Strength 3 · 188 left / off-hand: Bastila's Lightsaber · rolled 12 — d20 11 + attack 1 + Strength 3 − dual-wield 3 · needed 10 — hit · damage 16 — 2d10 5+8 + Strength 3 · 172 left".
   - No enhancement, vs-dark-side or stun term. The dev log has no Battle Meditation or limitation line.
5. **PASS. Control: the Verpine.**
   - Pane: exactly as TEST 295, "Damage Bonus: 1-10, Ion", "Damage Bonus vs Droid: 1-10", "Damage Bonus vs Droid: 2-20", "Enhancement Bonus: +2" (Critical Threat 20-20,x2).
   - Equip readout: Attack +5, damage 6-24.
   - 1920 (`w1v-attack1`): "Verpine Droid Disintegrator · rolled 17 — d20 16 + attack 1 + Dexterity 2 + weapon 2 − point blank 4 · needed 10 · 1 square, increment 14 — hit · damage 36 — 1d10 10 + 1d10 ion + 1d10 vs droid + 2d10 vs droid + 2 9+3+8+2 2 + Dexterity 2 · 164 left · a shot uses Dexterity, not Strength".
   - 1366 (`s-w1v-attack1`): "Verpine Droid Disintegrator · rolled 14 — d20 13 + attack 1 + Dexterity 2 + weapon 2 − point blank 4 · needed 10 · 1 square, increment 14 — hit · damage 29 — 1d10 3 + 1d10 ion + 1d10 vs droid + 2d10 vs droid + 2 9+7+2+4 2 + Dexterity 2 · 171 left · a shot uses Dexterity, not Strength".
   - Both vs-droid terms roll.

**Samples.** Each size's Soldier fights came from one save, so each replayed one seed: 1920 1552237111 (d20 16 on every first shot) and 1366 1332876339 (d20 13). That makes two samples per weapon across the sizes. The Jedi fights had seeds 1637930687 and 377044803.

## Findings

None.

## Odd ones

1. **Off-hand Strength on the double-bladed saber.** The off-hand swing adds the full Strength 3 to damage (1366: "2d10 5+8 + Strength 3"), the same as the main hand. I report it in case the off-hand should take half. I have not checked it against K2.
2. **Battle Meditation not checked.** Bastila's row carries "Use Limitation Feat (Battle Meditation)" and lists Battle Meditation in `feats_required`. The app checks only Weapon Proficiency: Lightsaber, so a level-1 Jedi Guardian without Battle Meditation wields it, with no note in the dev log. This fits the order's "no property line". Noted for MAIN's call.
3. **Rifle kept on the authored Jedi.** The Blaster Rifle stays "Equipped" on the authored Jedi, who has no rifle proficiency. This comes from my fixture: the Soldier's `character.equipment-set` replays. It is not a chargen path.

## Misses

1. The `shots/t296/devlog` dir did not exist at the first launch, so the copy of the previous app.log failed. That log was TEST 295's leftover, not one of this test's. I made the dir before the next launch. All 12 of this test's dev logs are kept.
2. For the 1920 bowcaster I first reloaded `w1a` (`w1a2`). That replayed the log the app had appended during the first session: the Exoskeleton worn and the Ion-X fight (save md5 bbb5673d → 700c3b0c). I caught it from DEF 21 and redid the fight from a fresh copy (`w1b`, bbb5673d). After that every fight had its own fresh dir. The `w1a2-*` frames are not evidence.
3. The owner paused me mid-load on `w1v`, before any Load click. loads.txt records it as INTERRUPTED, and the save's md5 was unchanged. w1v was then loaded in full.
