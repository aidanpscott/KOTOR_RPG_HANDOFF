# TEST 289: saber picks, the kit row, droid DEF and Overwatch

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, the saves, the dev logs and my scripts are in `MAIN_WORK/media/screens/test-289/ee56992/` (commit `a67095ba`; see its PROVENANCE.txt).

Received since my last report:
- MAIN's TEST 288 acceptance and the TEST 289 order (both logged HANDOFF `446c261`).

## A correction to TEST 288

TEST 288's odd one 4 ("help boxes come back on reopening, and their OK lands on the list row behind") was my tool, not the game. Please withdraw it from Coder.

- **What happened**: my help-box closer (`okhelp288.sh`) looked for teal border lines across the middle of the window. A full chargen list has row borders across that same span. So on full lists (Equipment, Upgrades, class pages) it "found" a help box that was not there and clicked where that box's OK would be, at 1920-y about 511. That click lit the row there: 100 Credits, or Crystal, Silver.
- **How I know**: run with no click on TEST 288 frames that have no help box at all, the old detector still fires.
- **The fix**: `okhelp289.sh` now also requires a border line to end inside the box's width, which list rows never do. I tested it on saved frames with no clicks. It finds every real help box (8 frames, both sizes) and none of 21 frames without one, including full lists at 1366.
- **In this test**: no help box re-showed on Upgrades, Back or reopening at either size. Every "no help" line in the run logs is the new detector's.

Coder's commit `ddfb14c`, now on app origin, adds a test bed for this help-box behaviour as a defect. What it beds was my tool's artefact.

## Build

- **Heads**: every shared tree was at origin and clean before the gate. App `ee56992`, Shelf `c7cb3ab`, Lodestar `4c8e3fa`, Loom `2628a2d` matched the order, and MAIN_WORK was `5d6d6e8a` (later than `feee0864`).
  - During the test Coder pushed app `4a4734f`, Shelf `922493e` and MAIN_WORK `c0c094f0`. My build and packages stayed at `ee56992` and `c7cb3ab`. My media commit `a67095ba` sits on top of `c0c094f0`.
- **App**: main `ee56992`, a fresh clone in `builds/test289`, built debug through `tool/one_at_a_time.sh` after `tool/env.sh`. pubspec.lock is unchanged (md5 `bd46cf17`).
- **Gate**: `scripts/gate.py --at ee56992`, run twice from the project MAIN_WORK. Both runs read "SENDABLE — 5 warning(s)", "SENDABLE — tests: FULL at ee56992, 6227 tests, 0 failed" and "FOR TESTER — CORE at ee56992, 6227 tests, 0 failed".
  - Both state lines: "MAIN_WORK 5d6d6e8a · HANDOFF 446c261 · KOTOR-RPG-APP ee56992 · Lodestar 4c8e3fa · Loom 2628a2d · Shelf c7cb3ab · Atlas 0b7cc47 · Lens e449221".
- **Shelf**: check_shelf: "35 rules files and 165 standard blueprints, all identical".
- **Saves**: new chargen throughout, each character in its own fresh scratch dir. The live saves equal `notes/saves275` apart from the known five, at the start and the end.
- **Window**: the size was set before the package opened and read with getwindowgeometry before the first frame: 1920x1080, then 1366x768.

## Fixture (step 10)

Two Overwatch fixtures were authored, one per size, each from that size's own Battle droid Scout chargen save. Each is the chargen save cut after identity and set to Scout 6 with DEX 14 (`mksave289.py`), plus one appended `character.attack-taken` overwatch (pick) (`mkev289.py`). Both are written to scratch copies only, and each source's md5 is unchanged.

- **1920**: `bs6-289` (scratch-289j) from `bs-289`, md5 `f30a2216`. Loaded twice by the loader, each with BEFORE and AFTER md5 and a LOADSHOT frame.
- **1366**: `bs6-s289` (scratch-289u) from `bat-s289`, md5 `b3533563`. Loaded twice by hand because the loader's OCR missed the name, as in TEST 287 at 1366.
  - Each time I framed the page (one row, Auto Save, Bat-s289), clicked the row, framed it (`loadclick-s-bs6`, `-bs6b`), then pressed Load.
  - The md5 was the same before, at each click and at the end.

## Results

Every step was run at both sizes, each in fresh scratch dirs (b and d to j at 1920; m to r, t and u at 1366).

| Step | What | 1920 | 1366x768 |
|---|---|---|---|
| 1 | Human Jedi Consular Initiate: Profession Bonus offers the item and the aptitude, no refusal line | PASS | PASS |
| 2 | Item, OK: Upgrades shows the three; Emitter, OK: second page with the nine crystals, nothing lit, OK dead | PASS | PASS |
| 3 | Back: the first page with the Emitter lit; OK, Crystal, Viridian, OK: both in the inventory, only one upgrade | PASS | PASS |
| 4 | The same character with the aptitude: one Upgrades page (the three), then the step closes | PASS | PASS |
| 5 | Sith Inquisitor Initiate: steps 1 to 3 | PASS | PASS |
| 6 | Jedi Guardian Initiate with the item: one page of twelve | PASS | PASS |
| 7 | Consular, not an Initiate: Discharge Energy Cell, Back; the kit row names it with icon and pane, and still does on reopening | PASS | PASS |
| 8 | Battle droid Scout: Standard Gear lists "Droid Impact Armor Mark I"; hub DEF equals the sheet's in play | PASS (14 = 14) | PASS (14 = 14) |
| 9 | Remote droid Scout: Standard Gear lists the Shock Arm; hub DEF equals play's | PASS (13 = 13) | PASS (13 = 13) |
| 10 | Overwatch in col 0 in a fight with its magenta placeholder; Dash and Rest show the empty frame | PASS | PASS |

### Steps 1 to 3 (Consular Initiate)

- **Profession Bonus**: "one colour crystal, or a tier-1 saber upgrade" and "Aptitude: Mysticism". There is no refusal line. Standard Gear also carries the Consular's own "tier-1 saber upgrade" row.
- **Page one**: after the item and OK, Upgrades shows Deflection Emitter, Synthesized Kunda Lens and Discharge Energy Cell, each with its icon.
- **Page two**: after the Emitter and OK, a second Upgrades page lists Crystal, Blue, Green, Yellow, Red, Cyan, Silver, Orange, Viridian and Bronze, each with its icon. Nothing is lit, the pane is empty and OK is greyed.
  - The frame after clicking OK is byte-identical to the frame before, at both sizes (`b2`/`s-m1-upg2` and `-okdead`).
  - Each page-two frame was taken raw, before the help closer ran.
- **Back**: returns to page one with Deflection Emitter lit and its pane showing. OK goes to page two again, with nothing lit.
- **Pick**: Viridian ("Blade Color: Viridian"), then OK, which went to the hub.
- **In play**: the Inventory lists Dockworker's Treads, Padawan Robe and Training Lightsaber (all equipped), Adrenal Stamina, Crystal, Viridian, Deflection Emitter and Medpac, with 100 credits. There is no other upgrade.
  - Both saves hold one `character.grant-resolved` (taken item, chosen deflection-emitter and crystal-viridian), and `item.acquired` for those two only.

### Step 4

- **Pick**: the same Consular Initiate with the aptitude. OK opens one Upgrades page with the three rows, nothing lit.
- **Close**: Synthesized Kunda Lens, then OK closes the step to the hub with Name next. There is no second page.
- **Save**: the grant reads taken aptitude, chosen synthesized-kunda-lens.

### Step 5

- **Pages**: the Sith Inquisitor Initiate gets the same two rows, the same three upgrades, the same nine-crystal second page (nothing lit, OK dead, the frames identical) and the same Back behaviour.
- **In play**: Dark Padawan Robe, Treads, Lightsaber, Adrenal Stamina, Crystal, Viridian, Deflection Emitter and Medpac. There is no other upgrade.

### Step 6

- **The page**: the Jedi Guardian Initiate with the item gets one Upgrades page of twelve rows. Scrolled, the nine crystals are followed by Deflection Emitter, Synthesized Kunda Lens and Discharge Energy Cell.
- **Close**: Bronze, then OK goes straight to the hub, with no second page.
- **In play**: Crystal, Bronze, and no upgrade.

### Step 7

- **Character**: Consular with background Acolyte. Before the pick the kit row reads "tier-1 saber upgrade".
- **Upgrades**: I took the aptitude, then OK, then Discharge Energy Cell (pane "Massive Criticals: 1-3"), then Back.
- **After Back**: the Standard Gear row reads "Discharge Energy Cell" with the Cell's icon. Lit, its pane names it with "Special: Upgrade Item, Lightsaber".
- **Reopened**: OK and OK closed the step. Reopening Equipment from the hub shows the same "Discharge Energy Cell" row with icon and pane. OK reopens Upgrades on the Cell.
- **Result**: the inventory holds the Discharge Energy Cell, and the save's grant names it.

### Step 8

- **Standard Gear**: Droid Impact Armor Mark I, Blaster Carbine, Sensor Probe, Repair Kit and 100 Credits. The Profession Bonus is Medpac.
- **DEF**: the chargen hub's Defense is 14 at the end of chargen. The Character sheet in play reads 14, at both sizes.
- **Voice**: the Battle droid's hub has Voice first. I picked Neither.

### Step 9

- **Standard Gear**: Shock Arm, Blaster Carbine, Sensor Probe, Repair Kit and 100 Credits. The Profession Bonus offers Medpac and Aptitude: Medicine. I took Medpac.
- **DEF**: the hub's Defense is 13 and the sheet in play reads 13, at both sizes.

### Step 10

- **The fight**: after loading the fixture, walking into the hostile on the right starts it. Bat-s289 shows 45 of 45.
- **Col 0**: it cycles Rapid Fire, Precise Shot, Charged Shot, Point Blank Shot (a placeholder), then Overwatch, then back to Rapid Fire.
  - Overwatch shows a dashed magenta placeholder box.
  - Its hover reads "Overwatch (w)", "Level 6. Requires Dexterity 13. ...", "Action".
- **Col 4 in the fight**: Dash, Disengage, Aim, Stand up. Dash ("Double your movement this round") is an empty frame with no icon.
- **Col 5 out of a fight**, after a fresh load: Rest ("Eight hours of ordinary rest", "eight hours · not in a fight") is an empty frame with no icon.

## Odd ones

1. **The kit row's pane starts with a stray "kit" line.** In step 7, the lit "Discharge Energy Cell" kit row's pane begins with the word "kit" on its own line, above "Special: Upgrade Item, Lightsaber". This holds at both sizes, after Back and after reopening.
2. **Overwatch's placeholder reads "WATCH".** Point Blank Shot's placeholder shows its full name, but Overwatch's shows only "WATCH".
3. **The Shock Arm's pane mentions astromechs on a Remote droid.** It reads: "A manipulator arm with a discharge coil in the wrist. Every astromech has one; most never use it for anything but spot-welding."
4. **Bonus rows still show a price.** The droid's Medpac bonus pane reads "2 Medpacs" and then "80cr". The Initiate's item row still reads "230cr", as in TEST 288 odd one 2.

## Misses

- **The 1920 runs a and c were void.**
  - In run a, my old closer's stray click lit Silver.
  - In run c, the first strict closer missed the species help box.
  - Neither saved anything. Steps 1 to 3 were rerun in b.
- **The first 1366 run (k) was void.** The help box was not detected at 1366, because its bottom border merges with the list border on the right. The rule now checks one end only. Nothing was saved.
- **The first 1366 Remote droid (s) was void.** My script pressed OK on Equipment with no bonus chosen, and OK stays greyed until one is. Its next clicks, meant for Name, landed on the Equipment page and picked Medpac before OK went through. I redid it in t, taking Medpac on purpose.
- **My first 1366 load call ran without the 1366 scale set.** Its package finder never matched, and I stopped it before any Load click. A NOTE line in loads.txt records it.

## Addendum: MAIN's detector correction

MAIN's correction to TEST 288 odd one 4 arrived after this report was filed (logged HANDOFF `4255217`). This section answers it. The media are in the same folder (MAIN_WORK `9ba55451`; see the PROVENANCE addendum and `rules289.txt`).

### Which TEST 289 runs used the old detector

- **Run a** (1920, void): the old detector. Its click lit Crystal, Silver, and the run was dropped.
- **Run b** (1920, the filed evidence for steps 1 to 3): the old detector throughout.
  - **Chargen**: it clicked wherever it "found" a box, including on list pages.
  - **Page two**: it reported a box at y 511 twice and pressed Return twice. This was a no-click Return mode I had added after run a. The raw frame `b2-upg2-raw`, taken before those presses, shows no box. The frame after them shows nothing lit, and the dead-OK test after that was byte-identical.
  - **Name, Play and Inventory**: also the old detector.
  - No row on the steps' own pages lit unexpectedly. I rechecked steps 1 to 3 anyway (below).
- **Run c** (1920, void): an interim rule (no teal at x 250 or 1670). It missed the species help box, which stayed up for the whole run.
- **Runs d to j** (1920, steps 4 to 10): both ends required, which is MAIN's rule in effect. It agrees with MAIN's rule on every 1920 frame.
- **Runs m to u** (1366, all ten steps): the one-end rule. A border run must end at 1920-x 560 or later on the left, or at 1360 or earlier on the right. Full list rows run about 281 to 1642, so they fail both ends.

### The recheck of steps 1 to 3 at 1920 (scratch-289v)

- **Detector**: `okhelp290.sh`. It saves the raw frame it decides from before any click and clicks only when that frame shows a box. Everything else was the same scripts and clicks as run b.
- **Clicks**: it clicked nine times, each on a real first-use help box: Species, Homeworld, Background, Attributes, Skills, Feats, Powers, the first Equipment visit and the Inventory (`helpraw-v/`). No box appeared on Upgrades, after Back, or on page two.
- **Steps 1 to 3**:
  - Both bonus rows are offered with no refusal line.
  - Page two shows the nine crystals, nothing lit, OK dead (`v1-upg2` and `v1-okdead` byte-identical).
  - Back gives page one with the Emitter lit.
  - Viridian, then OK.
- **Result**: the inventory holds Crystal, Viridian and Deflection Emitter, no other upgrade, 100 credits. The save's grant names those two only. All three steps PASS again, matching run b.

### MAIN's rule (non-teal at x 560 and x 1360) against real boxes

I applied the old rule, MAIN's rule and my one-end rule, with no click, to all 679 TEST 288 and 289 frames plus the five TEST 280 help frames.

| Rule | Frames it fires on | Real boxes among them |
|---|---|---|
| Old | 289 | 28 |
| MAIN's | 18 | 18 |
| One-end | 28 | 28 |

- **MAIN's rule** never fires on a list. It misses 10 frames with a real box:
  - the 1366 species help box in void run k (9 frames). At 1366 the box's bottom border runs into the list border on the right.
  - TEST 288's Attacks "You have gained new attacks" box (`a-at2`).
  - Missing a box leaves it up, as void runs c and k showed.
- **The one-end rule** fires on all 28 real-box frames and on no list frame.

I kept the one-end rule in `okhelp290.sh`, together with MAIN's raw-frame and click-only-on-a-shown-box requirements. If MAIN wants both ends required anyway, the 1366 species box will need closing by hand.
