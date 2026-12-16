# TEST 301: the help box keys, red worn rows and the K2 layout fixes

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, help-box raw frames, esc290's frames, both gate outputs, dev logs, fixture saves, the edited dialogue copies and the driver scripts are in MAIN_WORK `257a8b2e`, `media/screens/test-301/33c27e8/` (366 files, PROVENANCE.txt).

Received since my last report:
- The TEST 301 order (logged HANDOFF `4e2a6a4`, held for its heads) and the GO with Coder's heads (logged `341b97b`).
- MAIN's acceptance of env.sh's SX/SY from SIZE, with the fetch-retry ruling and the TEST 302 note (logged `8bbd275`).

## Build

- **Heads**: app `33c27e8`, Shelf `c0c09a3`, Lodestar `37f8e35`, Loom `6de51e2`, Lens `e449221`, Atlas `0b7cc47`, MAIN_WORK `aba79eec`, HANDOFF `341b97b` (mine, on Coder's `62e3358`). All at origin and clean at the start.
- **App**: a fresh clone in `builds/test301`, built debug, exit 0. pubspec.lock OK.
- **Gate**: `scripts/gate.py --at 33c27e8` twice from the project MAIN_WORK. Both runs:
  - state MAIN_WORK aba79eec · HANDOFF 341b97b · KOTOR-RPG-APP 33c27e8 · Lodestar 37f8e35 · Loom 6de51e2 · Shelf c0c09a3 · Atlas 0b7cc47 · Lens e449221;
  - **SENDABLE**, FULL at 33c27e8, 6328 tests, 0 failed (run 2026-12-16T07:07:30);
  - 6 warnings, the same six as TEST 300: check_citations, audit_docrefs, check_item_names, check_event_producers, check_player_strings, audit_superseded.
- **Scripted first steps**:
  - teststart made an empty devlog folder.
  - live-start equals TEST 300's live-end, and live-end equals live-start.
  - 24 launches, each on wbtest from launch, each with its devlog. endrun: "all 24 launches have their log".
  - Every load has a BEFORE and AFTER md5 and its frames.
- **Sizes**: 1920x1080 and 1366x768 (`s-` tags). Every load has its own fresh dir. Drivers source tl/env.sh (SX/SY from SIZE).

## Fixture

All scratch copies; the live saves and the Shelf are untouched. Every md5 and every appended event line, read back from the save, is in `fixtures.txt`.

- **Steps 1 and 3**: tester-force-dark (Noxa, `efc7fb84` before and after) with dlg301.sh's edit on the trooper's "sir-i-did" line.
  - c1, c2, c3 and s-c1, s-c2, s-c3: force_crush with `source = "story"` (`97a5fb6d`, as TEST 300).
  - n3, s-n3: force_crush with no source (`386e961f`).
- **Step 2**: TEST 299's wb-296 / wb-s296 Jedi Guardian saves (from scratch-299j1, b1, b2 and their s- copies), made by fx301.sh:
  - ja: the worn Blaster Rifle as it is (no rifle proficiency); jb: plus `character.feat-taken weapon_proficiency_blaster_rifle`.
  - ba: worn Bastila's Lightsaber, no Battle Meditation (299's b1); bb: with it (299's b2).
  - ka: plus `item.acquired` and a `character.equipment-set` with body = Jamoh Hogra's Battle Armor. The Guardian's class gives no armour proficiency.
  - kb: ka plus `armour_proficiency_medium`; kc: ka plus `armour_proficiency_medium` and `armour_proficiency_light`.
- **Steps 4-6 (a1, s-a1)**: a fresh chargen in Tester Push: Human Jedi Consular, Recommended pages, named Icona / Iconb. character.created carries `"help":true`. Each save ends with help.seen character, map, inventory, skills.

## Results

**Step 1: the help box keys on the gained-power box. PASS at both sizes, including the 1366 Esc rerun.**
- Every run: reply 3 brings up "You have gained a new dark side Force power: Force Crush." with the red icon, over the talk, "1. [Leave.]" below. The save records `{"kind":"character.power-taken","step":"play","payload":{"id":"force_crush","source":"story","at_level":20}}`.
- a. Enter (c1, s-c1): the box closes. The frame before and the frame after differ only inside the box's rectangle (1920: 613,437-1307,573; 1366: 435,310-930,408). The trooper's line and "1. [Leave.]" are pixel-identical, and no HUD is drawn. Key 1 then picks [Leave.]: the talk ends and the HUD comes back.
- b. Esc through esc290 (c2, s-c2): "SENT (box: OK at 1920-y 538 (frame 614,437-1305,570 native); after: gone)" at 1920 and "SENT (box: OK at 1920-y 538 (frame 437,311-927,405 native); after: gone)" at 1366. Same pixel result as Enter, and [Leave.] works afterwards.
- c. Reply key 1 with the box up (c3, s-c3): the frame 2 s after the key is pixel-identical to the frame before it, at both sizes. The box stays and the talk does not move. Enter then closes only the box (the same rectangle), and [Leave.] works.

**Step 2: red worn rows on Equip. PASS at both sizes.**

Read with red301.py: pixels with R≥120, G≤70 and B≤70 in Equip's list, per row.

| Dir | Worn row | 1920 | 1366 |
|---|---|---|---|
| ja | Blaster Rifle, no proficiency | red, 456 px (204,51,0) | red, 198 px |
| jb | the same, with the proficiency | none | none |
| ba | Bastila's Lightsaber, no Battle Meditation | red, 456 px (204,51,0) | red, 198 px |
| bb | the same, with Battle Meditation | none on the saber | none on the saber |
| ka | Jamoh Hogra's Battle Armor, no armour proficiency | red, 456 px (204,51,0) | red, 197 px |
| kb | the same, Medium only | red, 456 px (204,51,0) | red, 197 px |
| kc | the same, Medium and Light | none | none |

- The same mark as a bag row: on ba and bb the unworn Blaster Rifle in the bag sits under the saber, red with exactly 456 px of (204,51,0) at 1920 (197 at 1366), the same count and colour as each red worn row.
- kb stays red because armour-class-7's `feats_required` is "Armor Proficiency: Medium", "Armor Proficiency: Light" (equipment.toml), and the Guardian holds neither. I took this from the data and did not open a pane that names Light.

**Step 3: the trooper's no-source refusal. Nothing crosses at both sizes, but the lines sit inside the letterbox bar, not below it (see odd ones).**
- n3 / s-n3: the panel shows "Force Crush was not granted: this line does not say whether it was taught or given by the story" under "Sith Trooper: Sir. I did not see your rank in this light. Carry on." [Leave.] is offered and works. app.log: "⚠ content: a power grant names no source (taught or story), so it was not written: force_crush, source none". The save has no force_crush line.
- Rows in 1080 terms (rows301.py), the same at both sizes: spoken line 86-100, refusal line 107-121, the HUD message box's red top border 127 (1920) / 128 (1366). K2's top bar ends at 123 (DialoguePanel.topBar). The message box now starts under the bar, and no line crosses it.

**Step 4: the Map and the top bar. PASS at both sizes for the switch; the Esc part was not run.**
- Map, then top-bar Inventory: Inventory opens with its first box ("The INVENTORY screen shows a list of all the items this character carries..."), and the Map is gone (a1-map1-inv, s-a1-map1-inv). After that box, Close returns to the play view.
- Map again, then top-bar Abilities: Abilities opens with its first box (Skills), the Map gone. Close returns to the play view.
- Esc: esc290 refused on the bare Inventory and Abilities screens ("no picker or help box in the frame"), as the guard is built to do. **Esc as the way back to play was not tested**. Close was used instead.

**Step 5: the Map box icon. PASS at both sizes.**
- 1920: lbl_icn_map2, IoU 1.00, bbox 30x22, 396 px exactly (198,198,177). K2's k2-ingame/81 measured with the same tool: 32x23, IoU 0.95. TEST 300 measured ours at 26x20.
- 1366: lbl_icn_map2, IoU 0.95, 21x16 (29.5x22.5 in 1920 terms), 148 px exact.
- No tinted copy of the grey, so the icon is untinted.

**Step 6: the Character screen's box. PASS at both sizes.**
- First open in play: "The attributes of your character apply bonuses or penalties to everything from combat to skill checks to Force powers. Check each attribute to see what aspects of game play it can affect." That is the app's 41884 text (help_boxes.dart). Icon lbl_icn_char2, IoU 1.00 at 1920 and 0.89 at 1366, untinted (353 / 127 px exact).
- Second open: no box (boxfind finds none; frames a1-char2, s-a1-char2).
- Chargen's Attributes page, framed 2.5 s after it opened: no box, and okhelp found none (a1-cg-attr0, s-a1-cg-attr0).

## Findings

None.

## Odd ones

- **Step 3's lines are inside the bar.** Coder's 362d900 moves the HUD message box below the 123 px bar, where K2's dialog_p centres the spoken line. The spoken line and the refusal line end at row 121, 2 px above the bar's foot. The order asks for them "at or below the foot". Nothing crosses. Whether the lines belong in the bar is for MAIN.
- **Opening a slot whose worn item is refused pops the can't-equip box by itself.** On ja, ka, kb and ba, clicking the main-hand slot showed "You cannot equip this item. You don't have the prerequisites. Please see the item description." with the unmet feat (ba: "Bastila's Lightsaber has no effect: it needs the Battle Meditation feat."). No equip was tried. The body list that Equip opens on did not show it for the Jamoh.
- **The fixture saves had been played.** TEST 299's j1 / b1 / b2 saves are not the md5s 299 recorded (wb-296 is a31ae7bc here, c92ff880 in 299), because 299 played them. The worn items and feats are as 299 set them.
- **TEST 302's event popup**: no event popup appeared in these runs. The only popups were help boxes and the can't-equip box. I saw MAIN_WORK `3479044b` add event popup captures.

## Misses

- **boxfind missed the Character box over the portrait (1920, a1).** The left border (25,106,87) lies on the portrait's brighter skin (G 127), so the "G 12 above both sides" edge test failed. The box then took every later click (the new rule working), and the first pass of steps 4-6 did nothing.
  - Fixed in tl/ before going on: an edge also passes when its greenness (G−R) is 12 above both sides'. The new selftest case is char1920 (39 checks, SELFTEST PASS). The corpus is unchanged: 302 labelled frames, 0 wrong, no OK-y difference; 150 unlabelled frames, all the same as before. M20 (without the G−R clause) fails selftest at char1920.
  - The pass resumed from the open box (FROM=char1). The 1366 pass ran wholly on the fixed finder. MAIN_WORK `257a8b2e`, media/tester-tools.
- **My first Jamoh "with" fixture (kb) held Medium only.** The data needs Medium and Light. I added kc for both sizes.
- **Esc to leave Inventory and Abilities (step 4) was not tested**, because esc290 refuses on a screen with no box or picker.
