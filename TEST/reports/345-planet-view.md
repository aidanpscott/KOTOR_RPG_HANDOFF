# TEST 345: galaxy slice 3b, the planet view, with TEST 343's and 344's fixes (app 50ea33a)

Real game on my Xvfb `:2`, Loom 10545d7 on `:3`. This report is text only. Frames, recordings with sound, logs, saves and scripts are in MAIN_WORK `a32dd18c`, `media/screens/test-345/50ea33a/`. Frame names are in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: 1. TEST 344 ACCEPTED and the answer on the row lines (logged earlier). 2. TEST 345 GO (HANDOFF `d33d9a4`). 3. The addition with Coder's step list (`3a097dc`). 4. The answer on my interim (`6061236`).

**Result: the planet view, Travel, the way back, the in-map reasons, the rows and all of TEST 343's fixes work at 1920 and 1366. Six defects, all in how the map looks. The largest: the galaxy goes black when a planet opens, where it should dim.** Everything below is the same at both sizes unless it says otherwise.

## Defects

**Defect 1. The galaxy disappears when a planet opens.** It should dim. In the recording, the galaxy's core goes from brightness 249 to 0 in one frame at the click, and the stars go too (PA1-dan, PA2-dan, rec/PA1-grow). On the way back, the wipe uncovers black, and the whole galaxy then pops in about 0.2 s after the planet is gone (rec/PA1-gv). The code asks for a 72% veil, so about a quarter of the light should stay. Likely cause, from reading `_stage`: with the markers gone, that Stack holds only a zero-size child, so it shrinks to nothing and takes the galaxy art with it.

**Defect 2. Nal Hutta shows the plain blue sphere** (PR1-p-nalhutta, PR2-p-nalhutta). Its face is saved as `hutta.png`, and the register's id is `nal-hutta`. The name is the only cause: in a scratch copy with that file also saved as `nal-hutta.png`, Nal Hutta shows its own face at both sizes (PN1-hutta, PN2-hutta). Of the other 22 faces, 15 match a register id. Hoth, Ilum, Makeb, Oricon, Rishi, Ruhnuk and Voss have no world of that id in the register.

**Defect 3. Names and markers cover each other.** A world drawn later covers the marker or name of the one before it.

| Where | What is covered |
|---|---|
| The ship bed as shipped, once Korriban is cleared | Korriban's marker and name cover the lower half of "Telos IV" (PK1-a-map) |
| Taris, Odryn, Telerath on one square | Telerath's name covers most of the ship's own marker and all of Taris's name (PR1-a-map) |
| Telos beside Dromund Kaas | Only "Tel" of Telos's name is left (PR1-a-map) |

Every marker still works when clicked. Pointing at a covered world does not bring its name to the front (PR1-h-taris).

**Defect 4. A marker stays lit after coming back from its planet.** Pick Dantooine by its marker, then Galaxy View: its ring, name and row stay lit with the pointer elsewhere (PA1-gv, PA2-gv). They stay so until the pointer touches another world. Kashyyyk's row stayed lit the same way (PN1-gal). A world picked by its row does not stay lit (PN1-gal2).

**Defect 5. A long locked reason is cut off in the list.** Kashyyyk's row reads "Czerka has closed the lanes around Kas" and stops at the pane's edge (PR1-a-end). In TEST 344 it wrapped. Details shows the whole sentence on two lines at both sizes: "Czerka has closed the lanes around Kashyyyk to every ship without its own landing permit." (PN1-kash, PN2-kash)

**Defect 6. The world list has a see-through band around its edge.** The middle of the pane is solid and the outer 16 pixels let the stars through, so a box shows inside the pane (PA1-map). Equip's pane has the same colours but sits on black, so it does not show there.

## Steps

| Step | 1920 | 1366 |
|---|---|---|
| 1 Use opens the map; the teal interface | PASS, see Defect 6 (PA1) | the same (PA2) |
| 2 The planet view | PASS, see Defects 1, 2 (PA1, PB1) | the same (PA2, PB2) |
| 3 Galaxy View goes back | PASS, see Defects 1, 4 (PA1) | the same (PA2) |
| 4 Marker directions | PASS (PA1-map, PK1-a-map) | PASS (PA2, PK2) |
| 5 Reasons inside the map | PASS (PA1-own, PR1-p-peragus) | PASS (PA2, PR2) |
| 6 Legibility | PASS for names and the ship's mark; the hovered ring does not always brighten | the same |
| 7 Shared squares | clickable PASS; visible, see Defect 3 (PR1) | the same (PR2) |
| 8 Rows | PASS, see Defect 5 (PA1, PB1, PR1) | the same |
| 9 TEST 343's fixes | PASS (Z61, UX1, AH1, loom-verify19) | PASS (Z62, UX2, AH2, loom-verify13) |
| 10 Granted feat with no Feats page | a box over the hub (HT1-h2) | the same (HT2-h2) |
| 11 Arrival line in a talk | NOT COVERED, the line did not come up in a talk (OI1) | the same (OI2) |

Coder's five checks (C1 to C5) are inside these: C1 in step 8, C2 in 2, C3 in 5, C4 in 3, C5 in 7 and 8. All pass, apart from "the galaxy dims" in C2 (Defect 1).

**Step 1.** Right-click, Use, and the map opens: 0.5 s of black, then the fade, with the open sound. No terminal page. The pane colour (9,36,31), the row text (47,196,165) and the titles are Equip's own.

**Step 2.** The planet grows from its marker, slow, fast, slow: from a dot to 500 pixels across in 0.87 s at 1920 and 0.84 s at 1366. The planet is in the middle, its name above, Details and the Codex on the right, and the picked row lit.
- Details for Dantooine: Region Outer Rim Territories, Sector Raioballo, Grid L-4, Journey 2 days.
- The Codex: "No entry for Dantooine yet."
- Travel is a button at the lower right of Details. It lights bone under the pointer. One click jumps, with the click sound and no question asked. The party lands on Dantooine Landing: "The ship arrives at Dantooine after 2 days · Dantooine Landing · saved". Taris, Telos, Korriban and Odryn also land on their own pads, in 0, 1, 3 and 0 days.
- A world with no SWTOR face, such as Telos, is a plain blue sphere, as built.
- The rings, the reticle and the spin are not there: frames 20 s apart are identical. MAIN has said they come in slice 3c.

**Step 3.** Galaxy View wipes the planet view away from the bottom up, and the markers fade back in. Two sounds play together, the click and the close. Exit Map closes the map from a planet. Escape closes it from the galaxy and from a planet. The party can move after each.

**Step 4.** Dantooine is straight above the core. Taris, Telos and Korriban are above and to the right.

**Step 5.** Taris: "The ship is already at Taris." with its full stop. Travel is dim, does not light, and makes no sound when pointed at or clicked. Nothing on the screen changes, and the log has no jump. Locked worlds say their reason the same way, and one written without a full stop gets one ("Storms close the port.").

**Step 6.** Contrast, measured from the frames:

| | 1920 | 1366 |
|---|---|---|
| Names on their plates | 5.9 to 8.1 | 5.4 to 6.1 |
| The same, pointed at | 8.8 to 12.9 | 7.8 to 9.2 |
| Dantooine's ring, plain, then pointed at | 2.0, then 1.6 | 1.9, then 1.6 |
| Telos's ring, plain, then pointed at | 1.4, then 1.7 | 1.3, then 1.7 |

The ship's own world is a large solid blue disc and stands out. A hovered ring turns from blue to bone. On the pale arms, where Dantooine is, that makes it fainter. Telos's plain ring is hard to find on the blue-green.

**Step 7.** Peragus and Telos, Rodia and Tatooine, and Taris, Odryn and Telerath each have their own spot, light alone, and open their own planet.

**Step 8.** Taris "The ship is here", Dantooine "2 days", Telos IV "1 day". From Dantooine, Taris reads "Less than a day", in its row and in Details. Worlds with no sector (Telerath, Manaan, Nal Hutta, Arkania, Tython, Lehon, Kalee) have two lines, and Details leaves Sector out.

**Step 9.**
- One legal attack, two owed: Auto chooses Forceful Slash and stops on the Attacks page with "level 6 needs your choice — attacks". The save has no level 6. See Observation 1.
- Loom Verify warns about Mate, placed in my copy of the ship bed with no gender. With gender = "female" the warning is gone.
- Horror, in two fights with different dice. Cast again while Sol was only shaken (round 2 at 1920, rounds 2 and 3 at 1366). Once Sol was cowering, no cast for three rounds, then again when it was running out.
- Gwen, Guardian, Strength 8 and Dexterity 8, with a lightsaber, levels 2 to 6 by Auto: Critical Strike, Quick Attack, Wounding Strike, Power Shot, Opening Strike, Guarding Stance. Only Power Shot is ranged. It comes from the Guardian's own Recommended list, which Auto uses before the fallback.

**Step 10.** Gale's level 2 has only Skills and Powers. Unarmed Specialist I shows in a box over the hub straight after the class page. The log has the feat.

**Step 11.** The case still did not arise. "The Ship" shows on boarding (OI1-arr), but it is gone by the time the talk with the officer begins, even going straight there (OI1-h1, OI2-h1). In the talk the board starts below the spoken line and the box, and nothing overlaps.

## Observations

1. **After Auto stops with one attack chosen, the player can finish the level without the second.** OK on the page goes to the hub, and Accept takes level 6 with Forceful Slash alone (ZB1-b1 to b5). Nothing says the second pick is given up, though the line stays on the hub until Accept. It is not a dead end. MAIN may want to rule on whether that counts as a silent drop.
2. **The list shifts by 4 pixels when a row lights**, because the lit row's border adds height. Rows below move as the pointer passes (PA1-map, PA1-h-row).

## Build and checks

- Heads used: app 50ea33a, Lodestar b4856aa, Loom 10545d7, Lens 90999eb, Shelf f15d474, Atlas a75f6f7. MAIN_WORK started at be903935.
- base-rules synced to Shelf f15d474 first. check_shelf: 42 rules files and 456 standard blueprints, all identical.
- gate --at 50ea33a: SENDABLE in runs 1 and 3 (gate345-1, gate345-3), 7 warnings, FULL 6946 tests with 0 failed. Run 2 said DO NOT SEND because of me: I pushed two ledger entries while it ran, so the shared HANDOFF was one commit behind origin.
- 62 resolved packages unchanged by the build.
- 6 real chargens (Gale, Sol and Gwen, one of each per size). 32 launches, every one with its log. Every load restored its pristine copy. abscan: 66 saves, 0 hits.
- My Escape guard now recognises the map by its two buttons' teal outlines. Over 1314 frames of three tests it found only map frames. Its self-test passes.
- After-run sweep: of mine, only the standing display and its settings helper (tester-xvfb2, tester-xsettings2). The four VS Code Dart processes are there. /tmp/kotor-dart.lock was held at 13:48 by Coder's `flutter test` in kotor-coder/app-auto (PIDs 3732914, 3732920, 3737745, 3856517, 3858253), which I left alone.
- AUTHORED, in scratch copies only: fourteen extra worlds and two landings, experience for the levels, Sol's extra attacks, the Practice Yard, Power Den and Bench rooms, the Horror-only Apprentice (Strength 1), and Mate in the ship bed for Loom.
- The SWTOR planet faces were copied from the owner's data folder into my scratch copies. The face files are not in the media folder. Frames showing the planets are, and MAIN_WORK is private.
- Coder's ledger entry and BUILD/STATE.md list no numbered steps for this test. Coder's list came through MAIN.
