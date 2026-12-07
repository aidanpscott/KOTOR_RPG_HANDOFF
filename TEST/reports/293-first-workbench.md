# TEST 293: the first workbench (melee)

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, the four sound captures with their RMS and match tables, both gate outputs, dev logs, fixtures, load logs, the escguard fix and my scripts are in `MAIN_WORK/media/screens/test-293/3d5191c/` (commits `6fff271f` and `161d6206`, with PROVENANCE.txt).

Received since my last report:
- MAIN's acceptance of TEST 292 (logged HANDOFF `5639e7a`), with odd 1 (escguard misses an in-fight picker) handed to me to fix before TEST 293's fight steps.
- The TEST 293 order and its restatement on app `3d5191c` (logged `45159fb` and `cca8dec`).

## Build

- **Heads**: every shared tree was at origin and clean before the gate, and matched MAIN's list: app `3d5191c`, Shelf `68dd4e0`, Lodestar `3ff71a2`, Loom `d81f44b`, Lens `e449221`, Atlas `0b7cc47`. MAIN_WORK was `d43f7eeb` (my TEST 292 media on top of `019d8669`); HANDOFF had my log commits on top of `97e7eee`.
- **App**: main `3d5191c`, a fresh clone in `builds/test293`, built debug through `tool/one_at_a_time.sh` after `tool/env.sh`, exit 0. pubspec.lock md5 `cc6fc42b`, equal to `git show 3d5191c:pubspec.lock` at the start and at the end.
- **Gate**: `scripts/gate.py --at 3d5191c` twice from the project MAIN_WORK. Both runs: SENDABLE (5 warnings), FULL at `3d5191c` 6263 tests 0 failed (run 2026-12-06T09:12:26), FOR TESTER CORE the same. State line 1: `MAIN_WORK d43f7eeb · HANDOFF cca8dec · KOTOR-RPG-APP 3d5191c · Lodestar 3ff71a2 · Loom d81f44b · Shelf 68dd4e0 · Atlas 0b7cc47 · Lens e449221`. Line 2 is the same with HANDOFF `31e5453`.
- **Packages**: tester-data at Shelf `68dd4e0`. check_shelf: 35 rules files and 166 standard blueprints, all identical.
- **Live saves**: I did not take a live-start check for this test. The end check matches TEST 292's end check exactly (the known five differ), so nothing changed.
- **Sizes**: 1920x1080 and 1366x768, with fresh scratch dirs for each. The size was set before the package opened and read back with getwindowgeometry at every launch (`loads.txt`). Every save was a scratch copy in its own data dir, with BEFORE/AFTER md5s and a LOADSHOT frame at every load.
- **Package**: Shelf "Workbench Bed", Soldier, start at (1,1). Characters: Wb-293, Wb-293e (1920); Wb-s293, Wb-s293e (1366).

## The escguard fix (TEST 292 odd 1)

The guard read an in-fight picker as "none" because stray OCR lines sat under the name line. It now accepts any line except the last that ends in "· esc"; only a picker's line ends that way. Replayed over the 342 committed TEST 292 frames, the old and new guards differ on exactly 18 frames. Every one moved from none to picker, and every one is an in-fight picker frame at either size. Mutants: removing the clause brings the misses back; loosening the ending to any line end flips frames that have no picker. I also tried a "next line is short" condition, but its mutant survived on all 342 frames, so I dropped it. Live check on the TEST 292 build: `SENT t2g-s2close ... (esc line above the name, stray lines below)`, picker gone after. TEST 293 had no fight steps and needed no Esc key.

## Sound capture

- `PULSE_SINK=wbtest` does nothing. The app plays through miniaudio's ALSA backend (pipewire-alsa), so its stream `alsa_playback.kotor_rpg_app` went to the default sink, the real HDMI output. My launcher now moves the stream to the null sink with `pactl move-sink-input` and prints the move; every capture below was taken after that move.
- The null sink was module 536870917, unloaded at the end. No dev log has a "gui sounds" line, at any launch.
- Method: `parec` on `wbtest.monitor`, s16le 48 kHz stereo, with parec's own PID recorded. Bursts are 50 ms RMS windows above 100. Each burst is named by onset-aligned NCC against the K2 GUI WAVs from the build's sound index (match293.py, plus a tail NCC over the second half). The Upgrade sound starts with the Assemble click, so it is checked separately by its envelope from 160 ms on (upgenv293.py). The empty-bench prompt is checked by subtracting the best-fit open sound and matching what is left (resid293.py, at 48 kHz).
- Bursts line up with my event log at +0.25 to +0.33 s at both sizes. Neither capture has a gap: the 1366 raw is 75.4 s for a 77 s run.

RMS table, steps 2-7 (start s, length, what it is):

| Event | 1920 (w1) | 1366 (s-w1) |
|---|---|---|
| reply 1 opens upgradesel_p | 17.90 300 ms Panel_Added 0.95 | 7.00 300 ms Panel_Added 0.97 |
| hover Vibroblade row | 29.45 50 ms scroll 0.84 | 11.60 50 ms scroll 0.87 |
| hover again | 33.55 50 ms scroll 0.88 | 15.65 50 ms scroll 0.84 |
| click row | 35.75 150 ms click 1.00 | 17.80 200 ms click 1.00 |
| Upgrade Item | 42.60 400 ms click 0.96 | 20.65 350 ms click 0.96 |
| Agrinium row (hover + click) | 51.55 scroll + 51.80 click | 23.80 scroll + 24.00 click |
| Assemble Agrinium | 59.90 1550 ms upgrade r 0.97 | 26.75 1550 ms upgrade r 0.91 |
| Contoured row | 63.60 scroll + 63.85 click | 30.40 scroll + 30.65 click |
| Assemble Contoured (swap) | 72.25 1750 ms upgrade r 0.84 | 33.35 1550 ms upgrade r 0.96 |
| slot and row clicks | click 0.99-1.00 each | click 0.99-1.00 each |
| Assemble 3 | 107.50 1550 ms upgrade r 0.77 | 42.75 1850 ms upgrade r 0.97 |
| Assemble 4 | 116.55 1550 ms upgrade r 0.96 | 52.20 1750 ms upgrade r 0.97 |
| Assemble 5 (edge removed) | 132.20 1750 ms upgrade r 0.97 | 61.60 1550 ms upgrade r 0.83 |
| Cancel | 141.65 300 ms click 0.98 | 65.45 250 ms click 0.97 |
| Close | 149.45 300 ms click 0.98 | 68.70 300 ms click 0.97 |

The full tables are `sound/w1-rms.txt`, `sound/s-w1-rms.txt`, `*-match.txt` and `*-upgenv.txt`. Upgrade-envelope controls on non-Assemble bursts score 0.04-0.08. Short bursts of 50-200 ms right after an Assemble are the upgrade sound's tail crossing the threshold, and they match nothing (0.02-0.20). Assembles 3 and 4 are the edge and then the cell at both sizes. At 1920 I first opened the cell slot by mistake and backed out without assembling (see misses), so its event log has extra slot and row clicks before Assemble 3.

Right-click, Use and opening the Inventory make no sound at either size.

## Results

| Step | 1920 | 1366 |
|---|---|---|
| 1 Footlocker: Search, take all, five items | PASS | PASS |
| 2 Bench menu "Use", terminal text, no create/breakdown line | PASS | PASS |
| 3 Pick upgrade: upgradesel_p opens, terminal closes | PASS | PASS |
| 4 Only Melee lit, only the Vibroblade, hover ticks, Upgrade Item | PASS | PASS |
| 5 Grips: both, no edge/cell; Agrinium + Assemble = upgrade sound; Contoured puts Agrinium back | PASS | PASS |
| 6 Edge in, cell in, edge out (back in the bag) | PASS (a cell-slot detour first, see misses) | PASS |
| 7 Cancel, Back: bench closes; Inventory one Vibroblade row, bag exact | PASS ("Back" is labelled Close) | PASS (same) |
| 8 Empty bench prompt only; scroll full length; no error sound; two Vibroblades = two rows | PASS | PASS |
| 9 Save, quit, load: Vibroblade and fitted parts unchanged | PASS | PASS |

### Steps 1-7

- **Step 1**: Search reads `search — d20 4 + Awareness 2 + species 2 = 8 · 5 to take` at 1920. The footlocker page lists Vibroblade, Agrinium Grip, Contoured Grip, Mild Devaronian Edge and Ion Cell, followed by "took 5 things" and the Item(s) Received box. The Inventory then holds all five. 1366 is the same.
- **Step 2**: the bench's right-click menu reads `Examine (Science) / Use`. The terminal reads "Workbenches can be used to CREATE, BREAKDOWN, and UPGRADE certain items." The replies are `1 [Use the workbench to upgrade items.]`, `2 [Leave the workbench alone for now.]` and `3 Log out.` There is no create or breakdown line. The Slicing, Spikes, Repair and Parts counters all read 0.
- **Step 3**: reply 1 closes the terminal and opens "Upgrade Workbench / Select Upgrade Item".
- **Step 4**: the tabs are All, Lightsaber, Ranged, Melee and Armor, with Melee lit, and only the Vibroblade is listed. Hovering its row ticks (the scroll sound, see step 8). Picking it and pressing Upgrade Item opens upgrade_p titled "Vibroblade".
- **Step 5**: the Grip list shows Agrinium Grip and Contoured Grip and nothing else. Agrinium + Assemble fits it, shows its icon and plays the upgrade sound. Contoured + Assemble swaps it in; the list then reads Contoured Grip (fitted) and Agrinium Grip, so the Agrinium is back in the bag.
- **Step 6**: the Edge slot lists only the Mild Devaronian Edge, and the Energy Cell slot lists only the Ion Cell. After both are fitted, the Edge slot's list holds the fitted edge; picking it and pressing Assemble empties the slot. The upgrade sound plays on each of these Assembles too.
- **Step 7**: Cancel goes back to upgradesel_p, and its Close button shuts the bench. The Inventory bag holds Agrinium Grip, Frag Grenade, Medpac, Mild Devaronian Edge and one Vibroblade row; the Contoured Grip and Ion Cell are gone because they are fitted. The description is unchanged (known).
- **Save events** (both sizes, same order, all on instance `items/weapons/vibroblade#1`): part-fitted agrinium, part-removed agrinium, fitted contoured, fitted edge, fitted ion-cell, removed edge.

### Step 8

- **Scroll at full length**: every hover burst is one 50 ms window against a 43 ms WAV, with NCC 0.84-0.90 and tail 0.96-1.00 at both sizes. The second half matches as well as the first, so the sound is not a stub.
- **No error sound in steps 2-7**: no burst at either size is named Error. Its best score as runner-up is 0.05 by NCC.
- **Empty bench** (fresh characters Wb-293e / Wb-s293e, footlocker untouched; the equipped Short Sword is not listed, which is known): Use, then reply 1, opens upgradesel_p with an empty list and Upgrade Item dimmed. The capture holds one burst at the open and one at the Close click, nothing else. The open burst is the open sound plus the prompt. After subtracting the best-fit open sound (NCC 0.71 at both sizes), the remainder matches Prompt at 0.97 (tail 0.98) at 1920 and 0.82 (tail 0.82) at 1366. In both captures the prompt starts 47 ms after the open sound. Error and click score 0.00-0.03. Control: the same check on a non-empty bench open gives Prompt 0.08.
- **Two rows**: fixtures `scratch-293w1v` / `scratch-293s-w1v` are copies of the upgraded save with one extra `item.acquired items/weapons/vibroblade` event (md5s in `fixtures.txt`). After loading, the Inventory shows two Vibroblade rows, and so does upgradesel_p. Row 1 holds Contoured and the Ion Cell; row 2 is plain and offers only the Agrinium Grip.

### Step 9

- 1920: saved slot "upg293" (wb-293.sav `ab7366e1`, marks `b3f14487`), Exit Game, then OK, then relaunched and loaded the "2 : upg293" row by hand. BEFORE and AFTER both `ab7366e1` / `b3f14487`. The Inventory is unchanged, and the bench shows Contoured in Grip, the Ion Cell in Energy Cell and an empty Edge slot.
- 1366: saved slot "upgs293" (wb-s293.sav `fa376b3e`, marks `e1ddafc6`), then the same steps. BEFORE and AFTER both `fa376b3e` / `e1ddafc6`, and the Inventory and bench match 1920.

## Odd ones

1. **The sound went to the real speakers.** PULSE_SINK is ignored (ALSA path, see Sound capture). Anyone else capturing has to move the stream by hand.
2. The terminal has a third reply, `3 Log out.`, which the order did not mention.
3. The button the order calls "Back" is labelled "Close".
4. The slots on screen are Grip, Energy Cell, Edge, left to right; the order lists them as grip, edge, cell.
5. The upgrade sound plays on the swap (Contoured over Agrinium) and on the removal (edge out), as well as on a plain fit.
6. In the first `item.part-fitted` event, `item` is the blueprint `items/weapons/vibroblade`; in every later event it is `items/weapons/vibroblade#1`. `instance` is `#1` throughout. This happens at both sizes.
7. Exit Game, then OK, returns to the package main menu; the app keeps running.
8. After the load, the visit to the bench autosaved into the loaded file (1920 `ab7366e1` to `339f7185`, 1366 `fa376b3e` to `fd0e686d`). That is the expected autosave ruled in TEST 292; the two-row fixtures were built from these rewritten files.
9. The load list names a slot as "2 : upg293", while my load matcher reads the character name, so the named slot was picked by hand both times (LOADSHOT frames `loadclick-w1-upg293`, `loadclick-s-w1-upgs293`).
10. On the empty bench the Melee tab is still lit even though the list is empty (both sizes).
11. At 1366 the player portrait shows "?".
12. On the quit confirm, OCR read the OK label as "ook"; I clicked it at the position I had framed.

## Misses

1. **At 1920 I opened the cell slot when I meant the edge.** I misread the slot order and picked the Ion Cell in the Energy Cell slot, then backed out without assembling. After that I fitted the edge, then the cell, then took the edge out, as ordered. At 1366 there was no detour. Both runs end with the same fitted parts and the same bag.
2. **Unscaled clicks at 1366.** When I started step 9, SX/SY were unset in that shell, so three clicks went to 1920 positions. Two fell outside the window; one selected the Short Sword row in the Inventory, which changes nothing. I framed before the next click, saw it, and redid them scaled. I should have framed before the first click (the miss 2 family).
3. **parec PID.** In my first capture I recorded setsid's PID, not parec's, and stopped parec by its own PID afterwards. It is now `nohup ... & PA=$!`.
4. **Context menu.** My first clicks to close the bench's context menu landed inside the menu box. A map tile outside it closes the menu.
5. **A wrong claim, corrected.** Mid-test I believed the 1366 raw had gaps from the sink suspending, because I compared it to the wrong run length. The run was 77 s and the raw 75.4 s; the bursts line up with the events.
6. **An instrument that wasn't measuring.** My first residual script decimated to 12 kHz and found the prompt at only 0.36-0.41, against 0.90 from the earlier inline check. The box decimation shifts the phase of a bright sound. At 48 kHz the script gives 0.97 / 0.82, and the control stays at 0.08.
7. No live-saves start check (see Build).

## State

TEST 293 is filed. The app is stopped by its PID and the null sink is unloaded. The scratch dirs scratch-293{w1,w1v,w1e,s-w1,s-w1v,s-w1e} stay under ~/kotor-tester. MAIN_WORK `161d6206` holds the media and the shared MAIN_WORK is fast-forwarded. The escguard fix is live in my run/.
