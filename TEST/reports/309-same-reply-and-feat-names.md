# TEST 309: the same-reply and feat-names hash (app 2aa4d90)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, dev logs, saves and scripts are in MAIN_WORK `814190bd`, `media/screens/test-309/2aa4d90/` (PROVENANCE.txt).

Received since my last report:
- MAIN 2026-12-21: TEST 308 ACCEPTED. Odd 1 (row indent) goes to Coder; the "Kreia" strip is K2's HUD name bar. Odd 2 is fine. Odd 3 (absolute path in the save) is a real defect for Coder. Odd 4 goes to Coder against K2's load screen. Miss accepted. TEST 309 GO. Logged in HANDOFF 5c98070f.

## Build

- **Shared trees at the start**: HANDOFF 5c98070f (my log) and MAIN_WORK c0c9bd8f, both = origin and clean.
- **Heads**: app `2aa4d90`, Lodestar `9b46ae6`, Loom `fa6dcb1`, Shelf `5a77e17`, MAIN_WORK `c0c9bd8f`, HANDOFF `d1b184e`, Lens `e449221`, Atlas `0b7cc47`. Every origin contains and equals Coder's head (HANDOFF was ahead by my log).
- **App**: a fresh clone in `builds/test309`, build exit 0, pubspec.lock OK.
- **check_shelf at 5a77e17**: "39 rules files and 166 standard blueprints, all identical". tester-data ff 64386e3 -> 5a77e17.
- **Gate**: `gate.py --at 2aa4d90` twice, **SENDABLE** both.
  - The first check is **check_shared_trees: PASS**.
  - 6 warnings each, the same six as TEST 308.
  - Tests: "FULL at 2aa4d90, 6446 tests, 0 failed, 26m40s, run 2026-12-19T19:35:10".
- **Run**: 16 launches (8 per size) on wbtest; endrun "all 16 launches have their log". live-start = live-end = TEST 308's live-end. No app running at the end.

## Setup

- **Steps 1-2**: at each size, a fresh data dir with tester-data packages, launched onto Influence Bed. A new game with TEST 301's chargen (Human Jedi Consular), named Iconb (1920) and Iconbs (1366). I walked Right twice and bumped the Elder. Replies were sent by number key, with a frame 2.5 s after each.
- **Steps 3-6**: one scratch package copy, `scratch-309pk` (bed309.sh), never the Shelf.
  - workbench-bed gets TEST 307's droid target at [4,1] (HP 200) and three authored blueprints on K2 catalogue rows: the Enchanced Shielding Visor (`a_helmet_27`), the Multi-spectral Target Assessor (`a_helmet_16`) and the Plasma Projector (`w_brifle_18`).
  - tester-push gets store-bed's Advanced Shock Arm (`a_shockarm_02`).
- **Fixtures** (fx307.sh; every source md5 unchanged, every appended event read back in fixtures.txt):
  - From TEST 299's wb-296 / wb-s296 (Jedi Guardian 1, no armour feat): **v0** has the visor in the bag; **v1** adds `armour_proficiency_medium`; **p5** has the Plasma Projector, Target Assessor, Vibration Cell and Vibroblade in the bag; **e1 / e2** are TEST 307's belt and belt + visor.
  - From TEST 292's drep-292 / drep-s292 (T3-92 / T3-93, droid Machinist 1, Droid Upgrade 1 only): **d0** has the Advanced Shock Arm in the bag; **d2** adds `droid_upgrade_2`.
  - Every load: md5 before and after the Load click in loads.txt, a frame at the click.

## Results (1920 and 1366 alike, read from frames)

| Step | What | Result |
|---|---|---|
| 1 | "whatever it costs" -> "You trust me now." at the next question | PASS |
| 2 | Scout reply: no "The Scout will hear of this.", one influence line | PASS |
| 3 | Visor pane, refusal without Medium, worn with it | PASS (text below) |
| 4 | Advanced Shock Arm: refusal names "Droid Upgrade Class 2", worn with it | PASS |
| 5 | Vibration Cell note; a blaster with a Specialization gate | Mixed: see finding 1 and below |
| 6 | Stats Defense total only; HUD "belt 1" and "mask 3" | PASS |

1. **Same reply.** The first list is the four replies and "5. Never mind.", with no gated reply (`a-s1-talk`). Straight after "1. I will help you, whatever it costs." the very next question reads: 1-4 as before, "**5. You trust me now.**", "6. Never mind." (`a-s1-kind`, `s-a-s1-kind`).
2. **The Scout.** After "4. The Scout would agree with me." the list is unchanged; "The Scout will hear of this." is not in it (`a-s2-scout`). app.log gained exactly one line:
   `⚠ influence: characters/scout is not in the party, so the reply elder/scout moved nothing (INFLUENCE-01 §9)`
   I sent the Scout reply a second time: again no "heard" reply, and again exactly one line (`a-s2-scout2`). Each launch's devlog holds two influence lines, one per Scout reply. Never mind then gives the popup "Influence Gained: Mate" only.
3. **Enhanced Shielding Visor** (the K2 name "Enchanced").
   - The pane, exactly: "**Feats Required:**" then "**Armor Proficiency -  Medium**" (two spaces after the dash), then "Defense Bonus: 3", three "Damage Immunity: 15% vs." lines (Electrical, Energy, Ion), "Restricted: not useable by Wookiees" and the prose (`v0-visor-pane`).
   - **Without Medium (v0)**: the row has a red border; selecting it shows "You cannot equip this item. You don't have the prerequisites. Please see the item description. **Armor Proficiency: Medium**", and OK stays dim.
   - **With Medium (v1)**: no red border, no box; OK takes it, the head cell shows the visor, and the list reads "Enchanced Shielding Visor (Equipped)". DEF 17 (`v1-ok`, `v1-list2`).
4. **Advanced Shock Arm** on the droid.
   - Equip opens on the Utility list. The overview's rows can't be selected until the Utility cell is clicked.
   - **d0 (Droid Upgrade 1)**: the row has a red border; the box ends "**Droid Upgrade Class 2**"; OK dim. The pane reads "Feats Required:" / "Droid Upgrade Class 2" and then the authored prose (`d0-pane`).
   - **d2 (with Droid Upgrade 2)**: no border and no box. OK takes it, and the list reads "Advanced Shock Arm (Equipped)" above "Shock Arm" (`d2-ok`, `d2-list2`).
5. **Feat names on two more panes.**
   - **Vibration Cell** (`u_m_cell_02`). Inventory pane and the bench's part pane, exactly: "**Feats Required:**" / "**Weapon Focus -  Melee Weapons**", "Special: Upgrade Item, Melee", "Damage Bonus: 1, Slashing", prose (`p5-cell`, `p5-bench-cell`).
     - The text "(Weapon Focus: Melee Weapons)" appears in **app.log only**. Fitted to the Vibroblade, the moment the fight opens:
       `⚠ content: Vibration Cell: Use Limitation Feat (Weapon Focus: Melee Weapons) is not modelled`
     - It is on no pane: not the Vibroblade's after fitting (`p5-bench-ok`: "Weapon Proficiency -  Melee Weapons ... Damage Bonus: 1, Slashing") and not the fight line. The 1366 strike hit: "Vibroblade · rolled 15 — d20 11 + attack 1 + Strength 3 · needed 9 — hit · damage 6 — 1d10 1 + slashing 1 + Strength 4 · 194 left" (`s-p5-f-strike1`). The cell's slashing 1 is applied with no note.
   - **No blaster pistol in items.toml has a Weapon Specialization gate.** The rifle and the helmet below are the only items with a blaster Specialization gate.
     - **Plasma Projector** (`w_brifle_18`; feats_required Proficiency, Focus, Specialization: Blaster Rifle), exactly: "**Feats Required:**" / "**Weapon Proficiency -  Blaster Rifle**", "Damage: Energy, 1-12", "Range: 28m", "Critical Threat: 19-20,x2", "Attack: -1", "Damage Bonus: 1-12, Energy", "Keen", prose. Refusal: "... **Weapon Proficiency: Blaster Rifle**". No Specialization anywhere on screen: finding 1.
     - **Multi-spectral Target Assessor** (`a_helmet_16`; feats_required Spec: Blaster Pistol, Spec: Blaster Rifle), exactly: "**Feats Required:**" / "**Weapon Specialization -  Blaster Pistol**", "Attack: +3", "Skills: Awareness +4", "Restricted: not useable by Wookiees", prose. Refusal: "... **Weapon Specialization: Blaster Pistol**" (`p5-assessor`).
6. **Regression (TEST 307's e1 / e2).**
   - Stats shows only "Defense 26" (e1) and "Defense 28" (e2).
   - The fight HUD: "Defense base 10 + Dexterity 3 + armor 10 + **belt 1** + class 2 = 26" and "Defense base 10 + Dexterity 3 + armor 10 + **mask 3** + class 2 = 28". The same at 1366 (`sheets/s6-hud-1920`, `-1366`).

## Findings

1. **The Plasma Projector's pane names its first feat, Weapon Proficiency, and never its Specialization gate.**
   - The pane prints only `feats_required`'s first entry, turned to K2's dash form (item_description.dart: "ONLY THE FIRST"). For `w_brifle_18` that is "Weapon Proficiency -  Blaster Rifle".
   - Shelf's own K2 extract for the same row disagrees: `pane_feat = "Weapon Specialization -  Blaster Rifle"`, which gen_base_rules.py reads from the item's `.uti` (extract_item_pane.py). The app does not read it once `feats_required` is present.
   - So step 5's "Weapon Specialization: …" shows only on the Assessor, a helmet, whose first entry happens to be a Specialization. Which feat K2's own pane prints for the Projector needs a K2 look.

## Odd ones

1. The Target Assessor's own Shelf row has `pane_feat = "Weapon Specialization -  Blaster Rifle"`, but its pane shows Blaster Pistol (the first of `feats_required`). This is the same split as finding 1.
2. The three Vibration Cell rows (Mark I-III) still carry `[[items.gates]] feat = "Weapon Focus Melee Weapons"`, the old spelling, beside the new `feats_required`. I did not see this on screen.
3. The Advanced Shock Arm row has no icon in the Utility list (an empty icon box, at d0 and d2); the Shock Arm has one.
4. The bench's Ranged tab lists the Plasma Projector, whose own description begins "Not Upgradeable". It does not list the equipped Blaster Rifle.
5. "The Scout will hear of this." is gated on an influence the Scout can never have, so the step can't tell a working gate from a gate that is always false.
6. The 1366 strike's damage reads "Strength 4", where its attack reads "Strength 3" (Strength 16). I did not look into why.

## Misses

1. **1920, step 2's Never mind**: my script sent key 7, but the list has six replies, so nothing happened and the popup check found no popup. I sent 6 by hand, with the same frames (`a-s2-popup`, `a-s2-closed`). 1366 ran with 6.
2. **1920, d0**: my first row click came while Equip was on the overview (Close, not Cancel/OK), so it did nothing (the first `d0-pane` frame, overwritten). After a click on the Utility cell, the same row gave the pane and the box.
3. **1920 v0, d0 and p5 were clicked by hand** with the coordinates the scripts use, to learn the rows. The 1366 pass ran them as scripts (do309eq, do309p).

## State

- Report: this file, plus TESTER-STATE.
- Media: MAIN_WORK 814190bd, `media/screens/test-309/2aa4d90` (310 files, tracked = on disk, PROVENANCE.txt). audit_paths clean. push 0, ls-remote = HEAD.
- My clones clean. No app running.
