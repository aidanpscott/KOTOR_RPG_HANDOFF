# TEST 300: the icon slice (and the tooltip hash)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, help-box raw frames, esc290's frames, both gate outputs, dev logs, fixtures, the edited dialogue copies, the saves after play, load logs and the driver scripts are in MAIN_WORK `a6ae3c19`, `media/screens/test-300/b5f25ff/` (355 files, PROVENANCE.txt).

Received since my last report:
- The TEST 300 order (logged HANDOFF `ae49299`, held for its heads) and the go with Coder's heads (logged `d5d9b7e`).
- MAIN's acceptance of the mechanised misses (tl/, MAIN_WORK `08a6601c`). This is the first test run on tl/.

## Build

- **Heads**: app `b5f25ff`, Shelf `c0c09a3`, Lodestar `37f8e35`, Loom `6de51e2`, MAIN_WORK `08a6601c` (on Coder's `7d9ba0d2`), HANDOFF `d5d9b7e` (on Coder's `ee8fabf`). All were at origin and clean at the start.
- **App**: a fresh clone in `builds/test300`, built debug, exit 0. pubspec.lock OK.
- **Gate**: `scripts/gate.py --at b5f25ff` twice from the project MAIN_WORK. Both runs:
  - state MAIN_WORK 08a6601c · HANDOFF d5d9b7e · KOTOR-RPG-APP b5f25ff · Lodestar 37f8e35 · Loom 6de51e2 · Shelf c0c09a3 · Atlas 0b7cc47 · Lens e449221;
  - **SENDABLE**, FULL at b5f25ff, 6322 tests, 0 failed (run 2026-12-15T13:58:07);
  - 6 warnings: check_citations, audit_docrefs, check_item_names, check_event_producers, check_player_strings, audit_superseded. extract_tutorial_icons.py, check_docs_mirror.py and test_docs_mirror_blocks_in_a_sitting.py pass.
- **Packages**: tester-data at Shelf `c0c09a3`. check_shelf: 36 rules files and 166 standard blueprints, all identical.
- **Scripted first steps**:
  - live-start equals live-end; both list the same five known live-save differences as TEST 299.
  - 12 launches, each on wbtest from launch, each with a devlog that has exactly one "gui sounds: ready (7)". endrun: "all 12 launches have their log".
  - Every load has a BEFORE and AFTER md5 (efc7fb84 both times) and its frames.
- **Sizes**: 1920x1080 and 1366x768 (`s-` tags). Every launch has its own fresh dir.

## Fixture

All scratch copies; the live saves and the Shelf are untouched. Every md5 and the save's lines after play are in `fixtures.txt`.

- **Steps 1-3 (a1, s-a1)**: a fresh chargen in Tester Push: Human Jedi Consular, Recommended pages, named Icona / Iconb, then Play.
  - character.created carries `"help":true`.
  - Each save ends with ten help.seen lines, read from the save: equip, inventory, skills, party, journal, map, powers, feats, messages, notes.
- **Step 4**: tester-force-dark (Noxa, md5 efc7fb84), with dlg300.sh SOURCE=story putting a grant on the trooper's "sir-i-did" line.
  - Force Crush: c4, c4b, s-c4, s-c4b (trooper-challenge 97a5fb6d).
  - Force Enlightenment: e4, e4c, s-e4, s-e4b (69793944).
- **Step 5 (n5, s-n5)**: the same with force_crush and no source (386e961f, the same edit as TEST 299's g9).

How the icons were read (all from frames):
- **icon300.py** finds the icon by K2's icon grey (198,198,177) in the box's centre column. It matches the icon's shape against every lbl_icn_*2 and lbl_i?side asset in the build.
  - Control: on K2's own k2-ingame/81 frame it reads lbl_icn_map2 at 0.95, with char2 next at 0.68.
  - On a strref-0 box it finds nothing.
- **side300.py** reads the gained-power icon by colour. lbl_idside is pure red (255,0,0) and lbl_ilside is K2 teal (54,199,168); the two share one shape.

## Results

**Step 1: the Map box icon. PASS at both sizes.**
- The Map box shows K2's grey house with an N above its text.
- icon300 match: lbl_icn_map2, IoU 0.97 at 1920 and 0.93 at 1366.
- Colour counts:

| Frame | Pixels exactly (198,198,177) | Next most common colours |
|---|---|---|
| Ours, 1920 (a1-map-box) | 244 | box background only |
| Ours, 1366 (s-a1-map-box) | 94 | box background only |
| K2 k2-ingame/81 | 158 | (197,197,176) and the background |

- There is no tinted copy, so the icon is untinted.

**Step 2: the boxes with a tutorial.2da row. PASS at both sizes.** The same at 1920 and 1366:

| Box | Icon shown | IoU at 1920 / 1366 |
|---|---|---|
| Chargen Attributes (41884) | lbl_icn_char2 | 0.93 / 0.94 |
| Chargen Skills (41885) | lbl_icn_abi2 | 0.86 / 0.89 |
| Chargen Feats (41886) | lbl_icn_abi2 | 0.86 / 0.89 |
| Chargen Powers (41887) | lbl_icn_abi2 | 0.86 / 0.89 |
| Inventory (42136) | lbl_icn_inv2 | 0.84 / 0.95 |
| Abilities, Skills tab (42533) | lbl_icn_abi2 | 0.86 / 0.89 |
| Abilities, Powers tab (42535) | lbl_icn_abi2 | 0.86 / 0.89 |
| Abilities, Feats tab (42534) | lbl_icn_abi2 | 0.86 / 0.89 |
| Party Selection (47886) | lbl_icn_prty2 | 0.89 / 0.92 |
| Journal (41882) | lbl_icn_que2 | 0.84 / 0.84 |
| Messages (41880) | lbl_icn_que2 | 0.84 / 0.84 |
| Map (41881) | lbl_icn_map2 | 0.97 / 0.93 |

- Chargen: Attributes shows char2, and Skills, Feats and Powers show abi2.
- Every icon is drawn in (198,198,177).
- No box appeared on the Character, Forms or Options screens.

**Step 3: our own boxes and Equip. PASS at both sizes.**
- The chargen Species, Origin, Background and Equipment boxes, Personal Notes (strref 0) and the Equip box (49018) show no icon.
- In each, the text starts at the box's top edge, with no empty frame where an icon would be. icon300 finds nothing in any of them.

**Step 4: the gained-power box. Icons PASS at both sizes. Enter PASS at both sizes. Esc PASS at 1920, BLOCKED at 1366.**
- Force Crush (c4, c4b, s-c4, s-c4b):
  - The box reads "You have gained a new dark side Force power: Force Crush."
  - Its icon is pure red (255,0,0): 210 pixels exact at 1920 and 64 at 1366, matching lbl_idside's shape.
  - The save records `{"kind":"character.power-taken","step":"play","payload":{"id":"force_crush","source":"story","at_level":20}}`.
- Force Enlightenment (e4, e4c, s-e4, s-e4b):
  - The box reads "You have gained a new light side Force power: Force Enlightenment."
  - Its icon is teal (54,199,168): 226 pixels exact at 1920 and 64 at 1366, matching lbl_ilside.
  - The save records `{"kind":"character.power-taken","step":"play","payload":{"id":"force_enlightenment","source":"story","at_level":20}}`.
- Enter closes the box on c4, c4b, s-c4 and s-c4b, but it also ends the conversation (finding 1).
- Esc:
  - On e4 (1920), esc290 SENT ("box: OK at 1920-y 535; after: gone"). Only the box closed: the conversation stayed with [Leave.] offered, and [Leave.] then ended it.
  - At 1366, esc290 REFUSED twice on s-e4 and s-e4b ("no picker or help box in the frame"), so no Esc was sent. The guard reads box rows only from 1920-y 380 down, and at 1366 this box is drawn at about 1920-y 218. On s-e4b it also refused the box left over after the talk. **The 1366 Esc check was not run.**

**Step 5: a grant with no source. PASS at both sizes.**
- n5 and s-n5 show no box.
- The panel says "Force Crush was not granted: this line does not say whether it was taught or given by the story".
- The trooper goes on ("Sir. I did not see your rank in this light. Carry on."), and [Leave.] is offered and works.
- app.log: "⚠ content: a power grant names no source (taught or story), so it was not written: force_crush, source none".
- The save has no force_crush line; it ends at `{"kind":"dialogue.node-reached","step":"play","payload":{"conversation":"trooper-challenge","node":"sir-i-did"}}`.

**Step 6: the tooltip hash checks (HANDOFF `4cb074b` STATE.md, "The tooltip hash").**
1. **check_docs_mirror blocks in a sitting and warns otherwise. PASS.**
   - The real script on the shared trees: "current 76 · stale 0 · forked 0", exit 0 both with and without PUSH_SITTING=1. The mirror is current, so nothing is stale here to block.
   - In a scratch copy (MAIN_WORK without .git or media, plus HANDOFF/docs), I added one line to rules/EQUIPMENT-01.md. The real script then printed "⚠⚠ STALE EQUIPMENT-01.md 2 line(s) the mirror lacks", "stale 1", and exited 1.
   - Coder's bed `test_docs_mirror_blocks_in_a_sitting.py`: "4 runs, 0 failure(s)". It covers the gate entry: BLOCK with PUSH_SITTING=1 and WARN without.
2. **The hover box under keys and a full-screen layer. PASS at both sizes, on the portrait hover.**
   - The pointer was moved once, to 1810,1000 (1920 coords). It read x:1810 y:1000 at 1920 and x:1288 y:711 at 1366 before every frame (a1p-hover.txt, s-a1p-hover.txt). Keys, 2.5 s apart:

   | Frame | After | Hover box (Name, "Jedi Consular · 1", Vitality, Force) |
   |---|---|---|
   | h0 | the move | shown |
   | h1 | Shift | still shown |
   | h2 | M (the Map, full screen) | hidden |
   | h3 | M again (Map closed) | back |
   | h4 | a 2 s wait | still shown |

   - I did not test the Overwatch question or Options as the covering layer. Options opens only by a click, which would move the pointer.
3. **K2's feedback icons**: covered by steps 2 and 4.

## Findings

1. **Enter on the gained-power box also ends the conversation.**
   - On c4 and c4b (1920) and on s-c4 and s-c4b (1366), the frame just before Enter shows the box with "1. [Leave.]" offered below it.
   - The frame 1.5 s after one Return shows the box gone, the conversation gone and the HUD back. [Leave.] was never pressed.
   - Esc (e4) closes only the box.
2. **The gained-power box does not take the keyboard, and it outlives the conversation.**
   - With the box up, the reply key "1" picks [Leave.] under it. The conversation ends, and the box stays over the play screen and HUD. It was still there 3 s later (e4c at 1920; s-e4 and s-e4b at 1366).
   - On e4c, esc290 then closed it (SENT, after: gone).

## Odd ones

- **The Map screen stays drawn after another top-bar icon is clicked.** Reproduced at both sizes, frames a1-abi2, a1-closed, s-a1-abi2 and s-a1-mapclose.
  - From the Map, clicking Abilities in the top bar left the Map on screen (two tries at 1920).
  - Clicking Close then showed the Abilities screen, not the play screen.
  - At 1366, the Powers, Feats and Forms tab clicks made in that state showed only the Map. Redone after Close, they worked.
- **The Map icon is smaller than K2's.** Ours spans about 26x20 px at 1920; K2's 81 house spans about 32x23 px (the same 1920 frame size).
- **No hover box on the board's enemy tokens.** The pointer was held on the Push Yard token at 1368,306 (1920) for over 2 s at both sizes and nothing appeared. The portrait hover works.
- **The refusal line is drawn across the status box (the "Noxa" box)**, as in TEST 299.
- **The Character screen has no first-time box.** tutorial.2da's Enter_Attribute_Screen (41884) is used only by the chargen Attributes box.

## Misses

- **Esc on the gained-power box at 1366 was not tested.** My Esc guard cannot see this box at 1366. Fixing the guard's band is for MAIN to rule on, since it is the guard MAIN set on 12-05.
- **okhelp290 did not see the Abilities (Skills) box at 1366**, as in TEST 298. The next three top-bar clicks went to the open box. I closed it by its OK at 1920-y 637 and redid Party, Journal and Map; the frames that count are the second set.
- **fin300 does not know chargen's Upgrades page.** The Jedi's Equipment OK leads to an Upgrades page, so fin's later clicks landed on it, harmlessly. I finished both chargens with the same hand sequence: row 1, OK, Name, the name, OK, bio OK, Play. That repeated sequence was not scripted.
- **tl/rl.sh's first devlog.sh of a new test saves the previous test's app log into the new test's folder.** shots/t300/devlog/143109.log is TEST 299t's log. It is not in the media.
