# TEST 304: armour hash 2

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, sheets, both gate outputs, dev logs, fixture saves and the driver scripts are in MAIN_WORK `c6af9ba9`, `media/screens/test-304/1a4eebb/` (PROVENANCE.txt).

Received since my last report:
- MAIN 2026-12-17: TEST 303 ACCEPTED; misses 2 and 4 go into the README; TEST 304 GO (logged HANDOFF `66159ca`). README: MAIN_WORK `f3fd5020`, media/tester-tools/README.txt, "UI notes".

## Build

- **Heads**: app `1a4eebb`, Shelf `a4d519b`, Loom `009ff8c`, Lodestar `262757b`, Lens `e449221`, Atlas `0b7cc47`. MAIN_WORK `f3fd5020` (mine, on `a34f5c62`), HANDOFF `66159ca` (mine, on `1781e3f`). Every origin contains Coder's head.
- **App**: a fresh clone in `builds/test304`, exit 0. pubspec.lock OK.
- **check_shelf**: "38 rules files and 166 standard blueprints, all identical"; the installed shelf is at a4d519b. I fast-forwarded tester-data's packages clone from 2d7f1db to a4d519b.
- **Gate**: `gate.py --at 1a4eebb` twice. **SENDABLE** both times, with the same six warnings. Tests line: "FULL at 1a4eebb, 6359 tests, 0 failed, 28m17s, run 2026-12-17T08:27:23".
- **Scripted first steps**: teststart OK. live-start = TEST 303's live-end; live-end = live-start. 11 launches on wbtest; endrun: all 11 have their log. 11 loads, each BEFORE md5 = AFTER md5.

## Fixture

- **Character**: Wb-296 / Wb-s296, Jedi Guardian 1, **Dexterity 14, modifier +2**. Bare Defence on the sheet is 14 (fight line: base 10 + Dexterity 2 + class 2).
- **a1, s-a1**: TEST 299's wb-296 / wb-s296 plus `armour_proficiency_heavy`, `_light` and `_medium` (class 9 needs all three). Packages from tester-data at a4d519b. The footlocker gives 16 things, the box fits them, and the list includes Flex Heavy Armor, Heavy Bonded Plates Mark I and Flexible Underlay Mark I.
- **kc, s-kc, s-kc2**: TEST 301's kc events (Jamoh Hogra's Battle Armor worn, Medium + Light). md5 `f8a7caee` / `07fe16c9`, byte-identical to TEST 301's kc saves.
- **Fight copies**: a1p (plain armour), a1u (plates + underlay) and kcd (Jamoh), plus the s- copies. Each is the live save copied mid-run, with ion-vs-droid's droid (HP 200) added at [4,1]. The droid has no attack, so no enemy line shows our Defence. **I read Defence from our own HUD line**, "Defense base ... = N".

Expected Defence by MAIN's formula: 10 + 9 + 1 + min(2, 3) = 22. The game also adds the class bonus of 2 (the bare 14 shows it), so the game's sum is 24.

## Results (both sizes alike)

| Step | 1920 | 1366 |
|---|---|---|
| 1 Armor filter | PASS | PASS |
| 2 boxes | PASS | PASS |
| 3 plain | PASS (24, with class 2) | PASS |
| 4 plates | Armor +1 as stated; Defence unchanged 24 (the plates' Dexterity -2) | same |
| 5 underlay | Defence unchanged (applies: modifier ≤ 3); **Max Dex never reads +4** | same |
| 6 pane | no parts shown (TEST 303 finding 2) | same |
| 7 Jamoh on kc | **29** (TEST 301: 25) | **29** (TEST 301: 25) |

**Step 1.** The Armor tab lists only Flex Heavy Armor. Melee lists only Vibroblade; Ranged only Blaster Pistol. Clicks on All and Lightsaber change no pixel (frame pairs identical at both sizes).

**Step 2.** The armour's Upgrade view has two boxes, left and right, and nothing in the middle. A click where a middle box would be changes no pixel.
- The left box reads **Overlay** and lists only Heavy Bonded Plates Mark I.
- The right box reads **Underlay** and lists only Flexible Underlay Mark I.
- The scope and the charger appear in neither.
- I am reading left as 31 and right as 32 by the melee layout (31 left, 32 right). There is no box 33.

**Step 3, plain.**
- The pane (bench and Equip) reads "Feats Required: Armor Proficiency - Heavy · Defense Bonus: 10 · Max Dexterity Bonus: +3".
- Equip DEF and the Character sheet both read 24 (14 bare).
- Fight line: "Defense base 10 + Dexterity 2 + armor 10 + class 2 = 24".
- The sheet matches MAIN's formula plus the class bonus of 2.

**Step 4, plates.**
- The plates' pane reads "Defense Bonus: 2 · Dexterity: -2 · Special: Upgrade Item, Heavy Armor".
- After fitting, the sheet shows Dexterity 12 (+1) and Defense 24; Equip DEF is 24.
- Fight line: "Defense base 10 + Dexterity 1 + armor 11 + class 2 = 24".
- So the armour's part goes up by 1 (10 → 11), as stated, but the plates' Dexterity -2 lowers the modifier by 1. **Defence does not rise.**

**Step 5, underlay.**
- The underlay's pane reads "Special: Upgrade Item, Heavy Armor" and the flavour text. No Max Dex line.
- After fitting, the armour's pane still reads "Max Dexterity Bonus: +3" on both the bench and Equip. **Max Dex never reads +4.**
- The Dexterity modifier is now +1, below 3, so no Defence change applies. Sheet, Equip DEF and the fight line all stay at 24 ("Dexterity 1 + armor 11").
- The save holds both `item.part-fitted` events.

**Step 6.** eqbody.sh: the body cell's pane shows "Defense Bonus: 10 · Max Dexterity Bonus: +3" and no fitted parts. That is TEST 303 finding 2.

**Step 7, Jamoh on kc.**
- Pane: "Armor Proficiency - Medium · Defense Bonus: 11 · Max Dexterity Bonus: +2 · Immunity: Critical Hits · Strength: +1".
- Sheet: Strength 17, Dexterity 14 (+2), **Defense 29**. Equip DEF 29.
- Fight line: "Defense base 10 + Dexterity 2 + **armor 15** + class 2 = 29".
- TEST 301's frames of the same save show DEF **25** at both sizes (kc-eq0, s-kc-eq0).
- 25 would be 10 + 2 + **11** + 2, the "11 from the armour" MAIN expects. The game counts 15.

## Findings

1. **Jamoh Hogra's armour counts 15, not 11.** Its pane says Defense Bonus 11, and the item's own data says `defence = "+11"` on armour-class-7 (whose own defence is +7). The fight line counts "armor 15", and the sheet reads 29 against TEST 301's 25. The extra 4 equals 11 - 7, so it may be the armour's own Armor counted again on top of a Defense Bonus that already includes it. That is a guess from the arithmetic; I have not read the code. Both sizes. The Flex armour, which has no defence override, counts right (9 + 1 = 10).
2. **Max Dex never reads +4** with the underlay fitted. The armour pane stays at +3 on the bench and in Equip, and the underlay's own pane shows no Max Dex stat (the plates' pane does show its Defense Bonus and Dexterity). With modifier +1 I cannot see whether the cap itself became 4.

## Odd ones

1. Step 4's "Defence rises by 1" does not happen on this character. The Armor term rises by 1, but the plates' Dexterity -2 takes the modifier from +2 to +1. If the plates' -2 is right, 24 is right.
2. The Flex pane's "Feats Required" names only Heavy, while class 9's data needs Heavy, Light and Medium.
3. MAIN's step 3 formula leaves out the class bonus of 2, which the game adds (the bare 14 shows it).
4. With the Blaster Rifle in hand and no rifle proficiency, the fights attack "unarmed". The fight copies share one seed, so their rolls repeat. I used them only for the Defence line.

## Misses

1. run1366_304.sh called cs.sh for s-kc's Character sheet outside env.sh. The guard refused all three clicks ("SX=unset"), so no s-kc sheet frame was taken. I made s-kc2 (the same md5, a fresh dir) and read its sheet with kcch304.sh, which sources env.sh.
2. eqbody.sh's Close leaves Equip's overview open. My first kc Character click landed in Equip, so I closed once more.
3. The first a1p fight ran with ocrline304.py missing. The frames were taken but not OCR'd; I read them from the frames.
