# TEST 344: galaxy slice 3a, the full-screen galaxy map (app f75e301)

Real game on my Xvfb `:2`. This report is text only. Frames, recordings with sound, logs, saves and scripts are in MAIN_WORK `d0e7b800`, `media/screens/test-344/f75e301/`. Frame names are in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: TEST 343 ACCEPTED with rulings, and TEST 344 GO in the same message (logged in HANDOFF `2f05607`).

**Result: all 8 steps work at 1920 and 1366. Three defects, all in how the map shows worlds. The markers follow their formula exactly, but the formula turns the canon grid about a quarter turn, so MAIN should rule on it.**

## To rule

**A. The markers are turned about a quarter turn anticlockwise from the canon grid.** On a canon map, north is up. Here north points left and east points up.

| World | Square | From the core on a canon map | From the core on our map |
|---|---|---|---|
| Dantooine | L-4 | straight up | left, slightly below |
| Taris | N-7 | up and right | left and above, equally |
| Telos | Q-4 | up and right | above and left |
| Korriban | R-5 | up and right | above, slightly left |

Each marker is where `galaxy.json` puts it (Taris 1119,518; Dantooine 1017,585; Telos 1085,431; Korriban 1123,398, at 1920x1080). The cause is in `extract_galaxy_art.py`: the art is turned 28 degrees for looks and then leaned 50, and the grid goes through both. Coder's note calls the placement provisional. To keep canon directions, the grid would need its own turn, separate from the art's.

**B. Picking the ship's own world or a locked world closes the map**, and the reason shows in the message box on the board (MB1-a-own, MR1-a-row). Nobody travels and the log has no jump, so step 7 passes. The order says it "goes nowhere". If the map should stay open there, that is a change. The line has no full stop: "The ship is already at Taris".

## Defects

**Defect 1. The marker names and the lit markers are hard to read on the galaxy.** The names are pale grey over pale cream and green. Taris's name almost disappears, and at 1366 most names do (MA1-a-map, MA2-a-map). The ring of the ship's own world is cream, so it is the faintest ring on the map. Pointing at any marker turns it cream too, so it gets harder to see, not easier (MA1-h-tel).

**Defect 2. Two worlds on one grid square sit exactly on top of each other, and only the last one can be used from the map.** I added Peragus as a locked world. It shares Q-4 with Telos. Pointing there lights Peragus only, and clicking says "The fuel depot turns ships away.", so Telos cannot be reached by its marker (MR1-a-hq4, MR1-c-q4). Telos's row still works. The ship bed as shipped has no such pair. In the register 249 of 301 worlds share a square with another; among tier 1 worlds the shared squares are Taris, Odryn and Telerath; Tatooine and Rodia; Peragus and Telos.

**Defect 3. The sector line shows a note meant for us.** Manaan, Nal Hutta, Arkania, Tython, Lehon and Kalee read "(none stated — Essential Atlas appendix)" (MR1-a-end). 58 worlds in the register have that text as their sector. A world with no sector should have no sector line.

## Steps

| Step | 1920 | 1366 |
|---|---|---|
| 1 Opening | PASS (MA1) | PASS (MA2) |
| 2 Layout | PASS (MA1-a-map) | PASS (MA2-a-map) |
| 3 Rows | PASS, see Defect 3 (MA1, MR1) | PASS, see Defect 3 (MA2, MR2) |
| 4 Markers | PASS as built, see A and Defects 1, 2 | the same |
| 5 Sounds | PASS (MA1, MC1) | PASS (MA2, MC2) |
| 6 Exit | PASS (MA1) | PASS (MA2) |
| 7 Jumps | PASS, see B (MB1, MR1) | PASS, see B (MB2, MR2) |
| 8 Korriban | PASS (MK1) | PASS (MK2) |

**Step 1.** Right-click, Use, "Plot a course.". The old list does not appear. Measured from recordings at 30 frames a second: black for about 0.5 s, then a fade of about 0.4 s, at both sizes. The open sound starts with the black.

**Step 2.** Every part is where the order says, and at the same places scaled at 1366.

**Step 3.** The plain ship bed has two regions: Outer Rim Territories, then Sith heartland once Korriban is cleared. For the full order I declared ten locked worlds out of order in a copy. They came out as Outer Rim Territories, Core Worlds, Mid Rim, Inner Rim, Hutt Space, Colonies, Expansion Region, Deep Core, Unknown Regions, Wild Space, as ruled. The list scrolls with the wheel, and a long reason wraps to three lines. Locked names are dim, open ones K2 blue, and the ship's own row is lit with "the ship is here".

**Step 5.** Sounds were recorded on the null sink and matched against K2's own files.

| Action | Sound |
|---|---|
| Map opens | gui_open |
| Pointer onto a marker, a row or a button | gui_scroll |
| Click on a marker or a row; Galaxy View | gui_click |
| Exit Map; Escape | gui_close |

Galaxy View does nothing else, as expected. A jump plays the click only, with no close sound.

**Step 6.** Exit Map and Escape behave the same at both sizes: the map is gone in one frame and the HUD comes back over about 0.3 s. After each, an arrow key moves Gale a square and another moves them back.

**Step 7.**
- Dantooine's marker: "The ship arrives at Dantooine after 2 days · Dantooine Landing · saved".
- Telos's row, from Dantooine: "The ship arrives at Telos IV after 1 day · Telos Landing · saved".
- Taris's marker, from Telos: "The ship arrives at Taris · Taris Landing · saved".
- The next map marks the new world as the ship's own each time.
- Locked: Peragus's row says "The fuel depot turns ships away." and Coruscant's marker says "The docks are full.". The log has no jump.

**Step 8.** Before the officer, Korriban is in neither place. After "Clear me for Korriban." it is in the list under Sith heartland, "3 days", and on the map. Its marker lands on Korriban Landing after 3 days, and the next map marks it as the ship's own.

## Observations

1. **Taris has no status line when the ship is elsewhere**, because its jump takes 0 days. Every other row has three lines (MB1-c-map).
2. **The sector and status lines are small and dim**, about 8 pixels at 1366, and dimmer still on the lit row (MA2-a-map).

## Build and checks

- Heads used: app f75e301, Lodestar 3a9d998, Loom b9cbf97, Lens 90999eb, Shelf 656a274, Atlas a75f6f7. MAIN_WORK started at cb0f1a8f.
- check_shelf: 42 rules files and 456 standard blueprints, all identical.
- gate --at f75e301: SENDABLE twice (gate344-1, gate344-2), 7 warnings, FULL 6931 tests with 0 failed.
- 62 resolved packages unchanged by the build.
- 2 real chargens (Gale, a Consular, one per size), 12 launches, every one with its log, endrun rc 0. Every load restored its pristine copy. abscan: 18 saves, 0 hits.
- My Escape guard now recognises the map by its two buttons. It finds the map at both sizes and still refuses the board and the terminal. Its self-test passes.
- After-run sweep: of mine, only tester-xvfb2 and tester-xsettings2 are running. The Dart lock was held by Coder's `flutter test` in `app-auto`, not mine.
- AUTHORED, in scratch copies only: the ten locked worlds and their reasons.

## Not covered

- An arrival line during a talk. It did not come up by itself in these steps.
- A locked world in a real package: the ship bed has none.
