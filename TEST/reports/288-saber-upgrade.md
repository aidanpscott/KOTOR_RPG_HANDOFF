# TEST 288: the saber upgrade

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, the saves, the dev logs and my scripts are in `MAIN_WORK/media/screens/test-288/86ebfc3/` (see its PROVENANCE.txt).

Received since my last report:
- MAIN's TEST 287 acceptance (logged HANDOFF `61ab6bb`).
- MAIN's TEST 288 order (logged `cfdf5f7`).

## Build

- **Heads**: every shared tree was at origin and clean before the ledger push and the gate. App `86ebfc3`, Shelf `ef11c43`, Lodestar `4c8e3fa`, Loom `2628a2d` and MAIN_WORK `5f80bf9d` matched the order. Shared HANDOFF was `cc5513d`; I fast-forwarded it to my ledger commit `cfdf5f7`. KOTOR-RPG-APP-owner is at `fcf7d0cd` against origin `86ebfc38`; it is the owner's tree, not one I move.
  - MAIN_WORK's origin moved to `feee0864` during the test. My media commit `5d6d6e8a` sits on top of it.
- **App**: main `86ebfc3`, a fresh clone in `builds/test288`, built debug through `tool/one_at_a_time.sh` after `tool/env.sh`. pubspec.lock is unchanged.
- **Gate**: `scripts/gate.py --at 86ebfc3`, run twice from the project MAIN_WORK. Both runs read "SENDABLE — 5 warning(s)", "SENDABLE — tests: FULL at 86ebfc3, 6221 tests, 0 failed" and "FOR TESTER — CORE at 86ebfc3, 6221 tests, 0 failed".
  - Both state lines: "MAIN_WORK 5f80bf9d · HANDOFF cfdf5f7 · KOTOR-RPG-APP 86ebfc3 · Lodestar 4c8e3fa · Loom 2628a2d · Shelf ef11c43 · Atlas 0b7cc47 · Lens e449221".
- **Shelf**: my data dir's packages were fast-forwarded from `3467766` to `ef11c43`. check_shelf: "35 rules files and 165 standard blueprints, all identical".
- **Saves**: new chargen throughout, each character in its own fresh scratch data dir. No save was loaded, so there are no BEFORE/AFTER md5s or LOADSHOT frames. The live saves equal `notes/saves275` apart from the known five, at the start and the end.
- **Window**: the size was set before the package opened and read with getwindowgeometry before the first frame. It read 1920x1080, then 1366x768.

## The 5a655c8 comparison (step 5)

Step 5 needs the purse at 5a655c8. I ran TEST 287's build (`builds/test287`) on scratch dirs whose base-rules match Shelf `3467766` file for file. `starting_items.toml` comes from git, and the twelve items added since are left out. The same Consular was built through the same clicks, once at each size.

## Results

Every step was run at both sizes. Each size had its own fresh scratch dirs (a to e at 1920, g to l at 1366).

| Step | What | 1920 | 1366x768 |
|---|---|---|---|
| 1 | Consular (Acolyte) takes the aptitude, OK: Upgrades with three rows, each with its icon; nothing lit; OK dead | PASS | PASS |
| 2 | Random lights a row and shows its pane, without pressing OK; the lit row changes | PASS | PASS |
| 3 | Back is Standard Gear; OK opens Upgrades; Lens, OK; Inventory holds the Lens and no other upgrade | PASS | PASS |
| 4 | Reopen Equipment, OK, OK: Upgrades opens on the Lens and the step closes unchanged | PASS | PASS |
| 5 | Purchase Gear purse is 295 more than at 5a655c8; buy, close, OK closes without Upgrades | PASS (300 to 595) | PASS (300 to 595) |
| 6 | Sith Inquisitor: steps 1 and 3 | PASS | PASS |
| 7 | Guardian Initiate takes the item: twelve rows (nine crystals, then three upgrades), own icons, no Violet; Bronze in the inventory | PASS | PASS |
| 8 | The same Initiate takes the aptitude: OK gives no Upgrades page | PASS | PASS |

### Step 1

- **Character**: Human, Female, Jedi Consular, Taris (Upper City, Security), Slave, Acolyte.
- **Profession Bonus**: the rows are "Jedi Robe — Regenerate Force Points: 1" and "Aptitude: Mysticism". I took the aptitude and pressed OK.
- **Upgrades page**: it opens with Deflection Emitter, Synthesized Kunda Lens and Discharge Energy Cell, each with its own icon. Nothing is lit and the pane is empty.
- **OK**: greyed. The frame after clicking it is identical to the frame before (both sizes; frames `a1-upg`/`a1-okdead`, `s-a-upg`/`s-a-okdead`).
- **Panes**: each row's pane shows when it is lit. The Emitter and the Lens show "Special: Upgrade Item, Lightsaber" and a description. The Cell shows "Massive Criticals: 1-3" and no description in view (see Odd ones).

### Step 2

Each Random lit one row and showed its pane, and the page stayed open. OK became live but was not pressed for me.

| Press | 1920 | 1366 |
|---|---|---|
| 1 | Discharge Energy Cell | Synthesized Kunda Lens |
| 2 | Deflection Emitter | Deflection Emitter |
| 3 | Deflection Emitter | Discharge Energy Cell |
| 4 | Synthesized Kunda Lens | Deflection Emitter |
| 5 | Deflection Emitter | Discharge Energy Cell |

### Step 3

- **Back**: this lands on Standard Gear.
- **OK**: Upgrades opens again with the last Random result lit (Deflection Emitter at 1920, Discharge Energy Cell at 1366).
- **Pick**: I touched Synthesized Kunda Lens and pressed OK.
- **In play**: Inventory lists Dockworker's Treads, Padawan Robe and Training Lightsaber (all three equipped), Adrenal Stamina, Medpac and Synthesized Kunda Lens. There is no other upgrade, and 100 credits. Both saves hold `synthesized-kunda-lens` and no other upgrade item.

### Step 4

- **Order**: I ran it from the hub, after step 3's pick and before Name/Play; in-play inventory was read after step 4.
- **Reopen**: Equipment reopens with the aptitude still lit.
- **OK**: opens Upgrades with Synthesized Kunda Lens lit and its pane showing. No help box was on either Upgrades reopen, so nothing of mine selected it.
- **OK again**: closes to the hub with Name next.

### Step 5

- **Purse**: 5a655c8 reads Credits 300 and 86ebfc3 reads 595, at both sizes, so +295.
- **Kit row at 5a655c8**: "tier-1 saber upgrade" is greyed. At 86ebfc3 it is live.
- **Buy**: a Medpac costs 40, leaving 555.
- **Close**: the Equipment page reads Purchase Gear (Medpac, 555 Credits) and Profession Bonus.
- **OK**: with the aptitude lit, OK goes straight to the hub with no Upgrades page.
- **In play**: Medpac and 555 credits. The save has no upgrade.

### Step 6

- **Character**: Sith Inquisitor, Acolyte. Its Standard Gear has the same "tier-1 saber upgrade" row (Dark Padawan Robe in place of the Padawan Robe), and the Profession Bonus offers "Dark Jedi Robe — Regenerate Force Points: 1" and the aptitude.
- **Upgrades**: the same three rows, nothing lit, OK dead.
- **Back, OK**: Back goes to Standard Gear, and OK reopens Upgrades with nothing lit.
- **Pick**: Lens, then OK, then the hub.
- **In play**: the Inventory holds the Synthesized Kunda Lens and no other upgrade, with 100 credits.

### Step 7

- **Character**: Human Jedi Guardian, background Initiate.
- **Standard Gear**: no saber-upgrade row.
- **Profession Bonus**: "one colour crystal, or a tier-1 saber upgrade" and "Aptitude: Mysticism". I took the item and pressed OK.
- **The twelve rows**:
  - Crystal, Blue; Crystal, Green; Crystal, Yellow; Crystal, Red; Crystal, Cyan; Crystal, Silver; Crystal, Orange; Crystal, Viridian; Crystal, Bronze.
  - Then Deflection Emitter, Synthesized Kunda Lens, Discharge Energy Cell.
  - Each has its own icon (the crystals coloured). There is no Violet row.
- **Pick**: I picked Bronze (pane "Blade Color: Bronze") and pressed OK.
- **In play**: the inventory holds "Crystal, Bronze", with 100 credits. Both saves hold `crystal-bronze`.

### Step 8

- **Choice**: the same Guardian Initiate, with the aptitude taken.
- **OK**: goes straight to the hub, with no Upgrades page.
- **In play**: Treads, Robe, Lightsaber, Adrenal Strength and Medpac, with no crystal and no upgrade.

## The kit row before and after a pick (as asked)

- **Consular and Inquisitor**: the Standard Gear row reads "tier-1 saber upgrade" (lower case, no icon) before the pick. After picking the Lens it reads exactly the same, at both sizes (frames `a1-equip`, `a4-equip`, `s-a4-reequip`). It never names the chosen upgrade.
- **Guardian Initiate**: the Profession Bonus row reads "one colour crystal, or a tier-1 saber upgrade" before and after picking Bronze (`d7-reequip`).

## Odd ones

1. **The kit row never shows the pick.** After the Lens is chosen, Standard Gear still reads "tier-1 saber upgrade", in lower case and with no icon. Every other kit row is title case with an icon. The Initiate's bonus row likewise keeps its generic text after Bronze.
2. **The Initiate's item row shows a price.** Its pane reads "one colour crystal, or a tier-1 saber upgrade" and then "230cr", at both sizes (`d7-item`, `s-d7-item`). No other kit or bonus row I touched shows a price.
3. **The Discharge Energy Cell pane differs from the other two.** It shows "Massive Criticals: 1-3" under "Upgrade Item, Lightsaber" with no description in view. The Emitter and the Lens show a description and no stat line. I did not scroll the pane, so whether a description sits below is not known. The Emitter's text reads "optimzied" (the spelling as shown).
4. **Help boxes come back on reopening.** A first-use help box appears on the Equipment page again when you come back from Upgrades with Back, and again when Equipment is reopened from the hub. One also appears on the Initiate's Upgrades page. Clicking its OK also lands on the list row behind (100 Credits, or Crystal, Silver). That row is lit afterwards, though the choice that matters stayed made each time. The help OK also landed on rows on several chargen pages, which is how my first scripted run went wrong (see Misses).
5. **Recommended leaves a Jedi Guardian's choices unfinished.** On Skills it left 4 points unspent. On Attacks, after one column of picks, one attack was left that it then filled. There is also a granted-feat box (Force Jump). These are outside this order; I spent the points on Acrobatics.

## Misses

- **The first scripted Consular on 5a655c8 was void.** The skill-bonus page's help OK had already selected Awareness, and my script clicked Awareness again, deselecting it. Every later click was one page off, and the character came out a Scout. I stopped it and relaunched; the rerun matched the hand-made Consular. I changed the script to skip the row click when a help box closed.
- **The first 1366 Consular was void.** The species wheel scrolls further at 1366, and the script picked Kel Dor. Nothing was saved. I reran in a fresh dir with the Human row set for 1366.
- **On the 1920 step 3 return, my help closer lit 100 Credits.** I took the aptitude again before OK, so step 3 went on with the same choice.
- **The Initiate's Upgrades reopen at 1920 is not clean evidence.** On reopening it after Bronze, a help box's OK landed on or near the Bronze row. So that frame doesn't show on its own that the page opened on the pick. Step 4 asks this only of the Consular, whose reopen had no help box, at both sizes.
