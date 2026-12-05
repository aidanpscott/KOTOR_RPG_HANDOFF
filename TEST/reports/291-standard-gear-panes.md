# TEST 291: the Standard Gear panes

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, pane strips, both gate outputs, the dev logs, the Esc-key frames and my scripts are in `MAIN_WORK/media/screens/test-291/07c293e/` (commit `1bb65c72`, with PROVENANCE.txt).

Received since my last report:
- MAIN's acceptance of the Esc-key guard and the TEST 291 order (logged HANDOFF `4cdecec`).

## Build

- **Heads**: every shared tree was at origin and clean before the gate: app `07c293e`, Shelf `0f2d620`, Loom `f72048e`, MAIN_WORK `13f3ccca`, Lodestar `4c8e3fa`, Lens `e449221`, Atlas `0b7cc47`, HANDOFF `4cdecec`. They were checked again before the media push and all were still at origin.
  - The one exception is `KOTOR-RPG-APP-owner`, at `fcf7d0cd`. It is not my tree and I did not touch it.
- **App**: main `07c293e`, a fresh clone in `builds/test291`, built debug through `tool/one_at_a_time.sh` after `tool/env.sh`. pubspec.lock is unchanged (md5 `bd46cf17`), and it checked OK again at the end.
- **Gate**: `scripts/gate.py --at 07c293e`, run twice from the project MAIN_WORK. Both runs read:
  - "SENDABLE — 6 warning(s)";
  - "SENDABLE — tests: FULL at 07c293e, 6250 tests, 0 failed";
  - "FOR TESTER — CORE at 07c293e, 6250 tests, 0 failed".
  - Both state lines: "MAIN_WORK 13f3ccca · HANDOFF 4cdecec · KOTOR-RPG-APP 07c293e · Lodestar 4c8e3fa · Loom f72048e · Shelf 0f2d620 · Atlas 0b7cc47 · Lens e449221".
- **Shelf**: check_shelf: "35 rules files and 166 standard blueprints, all identical".
- **Saves**: new chargen throughout, each character in its own fresh scratch dir, through Tester Push (matched by its full name). No save was loaded, so there are no LOADSHOT frames or BEFORE/AFTER pairs.
  - The live saves equal `notes/saves275` apart from the known five, at the start and at the end.
  - No file under the real data dir's `saves/` changed today.
- **Window**: the size was set before the package opened and read with getwindowgeometry before the first frame: 1920x1080, then 1366x768.
- **Help boxes**: closed by `okhelp290.sh`. **Esc**: only through `esc290.sh`.

## Results

Every class was run at both sizes: 19 organic classes, plus 9 droids covering all four chassis.

| Step | What | 1920 | 1366x768 |
|---|---|---|---|
| 1 | Every Standard Gear row's pane shows the item's own text, no category label, no count in words | PASS (28 characters) | PASS (28 characters) |
| 2 | Scout "Adrenal Stamina", Smuggler "Adrenal Alacrity", each with icon, pane "Attribute Bonus: ..." | PASS | PASS |
| 3 | Consular/Inquisitor upgrade row: "Upgrades" + three options before, the picked item's text after | PASS (both classes) | PASS (both classes) |
| 4 | Droid Repair Kit pane is K2's kit text | PASS (9 droids) | PASS (9 droids) |
| 5 | Credits rows "Credits" / "100" | PASS (all) | PASS (all) |

The characters:
- Organic: Soldier, Scout, Smuggler, Bounty Hunter, Engineer, Marksman, Machinist, Agent, Treasure Hunter, Medic, Brawler, Duelist, Saboteur, Jedi Guardian, Jedi Consular, Jedi Sentinel, Sith Warrior, Sith Assassin, Sith Inquisitor.
- Droids: Astromech Scout, Assassin Smuggler, Battle Bounty Hunter, Remote Engineer, Astromech Machinist, Assassin Agent, Battle Treasure Hunter, Remote Medic, Battle Duelist.
- Each class was confirmed from its class-pick frame or its hub.

Method: `scan291.sh` lights each Standard Gear row in turn, scrolling where the list runs past the box, and frames the list and the pane each time. `TAG-tile.png` holds every row and its pane; `strips/g1..g10.png` are the panes alone.

### Step 1

- No pane on any row, for any class, shows "kit", "repair", "Weapons", "Medical Supplies", "Armor" or "Boots" as a category label. No pane shows a count in words.
- Every pane is the item's own text.
  - Weapons show "Feats Required" and "Damage".
  - The Blaster Carbine, TEST 290's "Weapons" defect, now reads "Feats Required: Weapon Proficiency - Blaster Rifle / Damage: Energy, 1-12".
  - Grenades and mines show their damage, area and save. Medpacs, Antidote Kits and Repair Kits show their K2 text. Clothing shows "Defense Bonus: 0" and its line. Treads, gloves and the rod show their own lines.
- Some category words appear only inside item names, with the item's own text as the pane: "Droid Impact Armor Mark I", "Antidote Kit", "Repair Kit".

### Step 2

- Scout: row "Adrenal Stamina" with its icon. Pane "Attribute Bonus: Constitution +4 / Duration: 120 secs / A shot of this enhancer ...".
- Smuggler: row "Adrenal Alacrity" with its icon. Pane "Attribute Bonus: Dexterity +4 / Speed: Movement +20% / Duration: 120 secs ...".
- The Bounty Hunter's Adrenal Stamina row is the same.

### Step 3

Jedi Consular and Sith Inquisitor, at both sizes:
- **Before the pick**: the row and the pane title read "tier-1 saber upgrade". The pane reads "Upgrades / Deflection Emitter / Synthesized Kunda Lens / Discharge Energy Cell".
- **The pick**: Equipment OK stays disabled until a Profession Bonus row is lit. OK then opens the "Upgrades" page. I touched Synthesized Kunda Lens and pressed Back.
- **After the pick**: the row reads "Synthesized Kunda Lens" with its icon. The pane reads "Special: Upgrade Item, Lightsaber / The kunda stone has numerous practical applications ...".

Frames: `jco-`, `sin-`, `s-jco-` and `s-sin-` with `up0..up7`, `pb0` and `pb1`.

### Step 4

Every droid's Repair Kit pane, on all four chassis and at both sizes, reads: "Included are the basic tools needed to repair a droid that has been damaged in combat. Basic kits repair 15 vitality points + INT modifier + user's skill in Repair." The organic Machinist's Repair Kit is the same.

### Step 5

- Every Credits row reads "100 Credits", with the pane "Credits / 100".

### The Esc-key guard, live

No step of this test needed an Esc, so I made two deliberate calls at 1366. They are the first two lines ever written to `esc.log`:
- `18:49:30 REFUSED t291-gear-184929801: no picker or box in the frame (none: el — . — sd ——, CHARACTER GENERATION EQurPheENT)`. This was on the droid Medic's Equipment page.
- `18:50:09 SENT t291-box-185007447 (box: OK at 1920-y 598)`. This was on the Skills "You have not spent all of your skill points ... continue?" box, raised by pressing OK with 10 points left.

The Esc was sent, but it did not close the box (see the odd ones).

## Findings

None against the order. All five steps pass at both sizes.

## Odd ones

1. **Esc does not close the unspent skill points box.** esc290.sh SENT on it, and the box was still up 1.2 s and about 9 s later, now with OK lit. The guard's "box: OK at 1920-y 598" is the Cancel button's line, so the guard reads this two-button confirm as a help box. A SENT line is therefore not proof that anything closed. I cleared the box with OK. Frames: `esc/t291-box-*-before/after.png`, `esc-box-later.png`.
2. **Droid Medic Standard Gear includes Medpac ×4 and an Advanced Medpac.** Both panes say "They cannot be used by droids". The droid Profession Bonus also offers Medpac ×2.
3. **Marksman Rifle** has no icon, and its pane has no "Feats Required" line (only "Damage: Energy, 1-10 / Critical Threat: 19-20").
4. **Organic Machinist's grenade** reads "frag grenade" in lower case in the row and pane title, with no count. Soldier and Saboteur show "Frag Grenade" ×2. The Machinist droid shows "Frag Grenade".
5. **Saboteur's Minor Frag Mine** pane has an empty "Save :" line.
6. **The upgrade row before the pick** is named "tier-1 saber upgrade", in lower case and with no icon.
7. **The Machinist droid has two separate Repair Kit rows** (×1 and ×2).
8. **No icon** on Recording Rod, Sparring Gloves, Dockworker's Treads and Credits. Treads and Credits are blank everywhere.

## Misses (all mine, all re-run)

1. **okhelp's one-end rule clicked Cancel on the two-button unspent box.** This stalled the Duelist and the Saboteur at Skills. I added `unspent291.py`, which detects that box so the driver presses OK. The re-runs due2 and sab2 pass.
2. **The Force chargen did not press Add Feat**, which stalled the Sith Assassin at Feats. I added the feat loop to chgG291; sas2 passes.
3. **No Voice step for the Assassin and Battle chassis at first.** I added it and re-ran those droids from fresh dirs.
4. **At 1366, scrot frames the whole 1920 screen**, so my finders were mis-scaled until I added window cropping. The affected dirs were cleared and re-run.
5. **At 1366 one wheel step scrolls two rows.** So s-med became a Brawler (valid as a Brawler) and s-dme picked a Brawler, which droids cannot take. I re-ran them as s-med2 (Medic) and s-dme2 (Remote droid Medic), with the class frames checked.
6. **unspent291 read the box as "not shown" once Esc had lit its OK.** The pixel test is tied to the unlit look. The frame shows the box still up.

## State

- App stopped by its recorded PID. The live saves are unchanged.
- The dev logs show only the Xvfb "DRI3 error" warning, 67 of 67.
- Media is on MAIN_WORK at `1bb65c72`, with audit_paths clean (360 scripts). The shared MAIN_WORK was fast-forwarded to it.
