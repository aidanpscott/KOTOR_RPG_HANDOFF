# INFLUENCE-01 — The Companion Influence System

**Status: SETTLED in shape. Frequency belongs to the package by design.**
**Decision ID: D-AH.**
**Depends on:** `ALIGNMENT-01 v3` (D-AQ, amending D-AF) for bands, hysteresis, and mastery (unchanged from v2; v3 moved only Force costs to the Alignment Step). `FORCE-POOL-01 v2` (D-AG) indirectly, through mastery bonuses.
**Sources:** KOTOR 2 `influence.2da`, `globalcat.2da`, `repadjust.2da`, `repute.2da` — all `source_system: kotor_game`. RCR pp.111, 122–123 via the rulebook extractor.

---

## 1. Why this is authored rather than ported from RCR

**RCR has fame, not affection.**

Reputation (pp.122–123) is a **single global bonus**, gained automatically by level advancement, **never lost**, applied to five named skills — Bluff, Diplomacy, Entertain, Gather Information, Intimidate. It does not vary by who is in the room. **Nothing in RCR stores, modifies, or reads an NPC's disposition toward a character.**

**But RCR does consult that disposition.** p.123's Jango Fett example has Obi-Wan's pre-existing negative feelings flip Jango's Reputation bonus into a penalty on a Bluff check. And the qualifying rule: *a character who doesn't know you from Han Solo can't be influenced by your reputation.*

> **So RCR acknowledges that a specific NPC holds feelings toward a specific character and lets those feelings change a mechanical outcome — it simply never stores them.** Attitude is a GM adjudication used as an input, never a quantity.
>
> **Influence stores what RCR already consults.** It is a gap-filling mechanic rather than an imported one, and that is the argument for it belonging here.

**Three properties of RCR's Reputation carried across as constraints:**

**Mandatory application.** RCR p.122 is explicit: when the GM rules Reputation relevant, the player *must* apply it, including when it hurts. **Influence is mandatory on the same terms.** A companion who distrusts you is more suspicious of your Bluff whether or not you want them to be. Optional influence would be a bonus the player switches on, which is precisely what RCR refuses.

**One number per check.** An infamous character's Reputation is already a signed value that flips by audience — a penalty on Diplomacy, the full bonus on Intimidate where a famous character gets half. A signed influence value does the same work with storage. **Rule: apply Reputation or influence on any single check, never both.** Influence is the more specific quantity and takes precedence where the target is a companion with a tracked value; Reputation covers everyone else.

**Perception, not record.** The Infamy feat applies *whether you actually committed these crimes and evil deeds or not*. **Influence tracks what a companion believes, not what happened.** A companion who did not witness an act is unaffected by it; a companion deceived about an act moves on the deception.

---

## 2. The scale

**Per-companion, 0–100. Every companion starts at 50.**

**Ported.** `influence.2da` carries thirteen companions across three columns — `name`, `tag`, `baseinfluence` — and **every `baseinfluence` is 50 without exception**, including HK-47, Kreia, and Hanharr.

> **The start is a constant; the gradient is the character.** HK-47 does not begin lower than Bao-Dur — he is simply harder to move, and moves on different things. That is a cleaner separation than disposition-varied starting values, because it puts a companion's personality entirely in *what shifts the number* rather than splitting it across two mechanisms.

**Ratified as a design choice rather than adopted as a port.** The mechanics agent flagged that a per-row parameter with no per-row variation looks like an unused hook. **The owner has ruled 50 for all companions on its merits**, so the question of whether KOTOR's uniform value was deliberate or unfinished no longer bears on this system.

**Corrected (MAIN, `PT-2752`, 2026-12-19, Q4).** This paragraph also read the global `000_Kreia_Influence` as a second influence variable, a sign that the table "was not carrying the full weight". It is not one: K2's `c_kreiainfluence` reads it as a once-only flag for Kreia's talk about too many people in the party. The start of 50 rests on `influence.2da` alone, and stands.

### 2.1 Bands

| Range | Band | Opens |
|---|---|---|
| 0–24 | **Hostile** | Refuses personal topics. May leave the party. |
| 25–49 | **Wary** | Basic conversation. No backstory. |
| **50** | **Neutral** | The starting position, exactly 50. Nothing gated. |
| 51–74 | **Trusted** | Personal topics open. |
| 75–89 | **Confidant** | Personal quest chain, full backstory, Jedi training if eligible. |
| 90–100 | **Bonded** | A unique power or feat. **Gate for companion alignment mastery — see §4.3.** |

**Forty points from the ported start to Bonded, uniform for every companion.** A disposition-varied start would have made that distance different per companion; the uniform start makes the gate a flat cost and puts the difficulty entirely in the gradient.

---

## 3. What moves it

**Four tiers, and packages declare a tier rather than a number** — the same interface as `ALIGNMENT-01 v2 §2.4`'s story shifts, for the same reasons.

| Tier | What it is | Shift |
|---|---|---|
| **1** | A passing remark; a small courtesy or slight | ±1 |
| **2** | A choice they noticed and cared about | ±3 |
| **3** | A decision that defined you in their eyes | ±6 |
| **4** | Something they will never forget | ±10 |

**A package author writes "tier-3 influence, Bao-Dur." The rules pack owns what tier 3 is worth.** Authors get a four-word vocabulary instead of a number line, every package stays consistent with every other, difficulty scaling multiplies one table, and an improvising AI GM makes the identical decision an author makes.

**A package may override with a raw value for a genuinely singular moment**, but the tier is the default interface.

**The witnessed-action shape is the right template**, and it is available: `repadjust.2da` is Neverwinter Nights' witnessed-action reputation engine, inherited into both games and **entirely zeroed** — four action rows (Attack, Theft, Kill, Help) against per-witness columns, every cell 0.00. The system is unused, but its shape — per-action magnitudes conditioned on who observed — is exactly what influence events need, and it corroborates the perception-not-record rule from §1.

---

## 4. Alignment coupling

**Influence above the starting value pulls a companion's alignment toward the player's.**

### 4.1 Trigger and rate

**Checked once at the end of each session.** Not per choice — per-choice drift is farmable by repetition.

| Influence | Drift per session toward the player |
|---|---|
| 50 and below | **0** |
| 51–69 | 1 |
| 70–89 | 2 |
| 90–100 | 3 |

**Below the starting value nothing happens.** A companion at baseline does not drift; influence must be *earned* above 50 before alignment moves at all. That threshold falls out of the ported start rather than being imposed.

### 4.2 Not farmable, by construction

**Drift halts at the player's own position.** A companion never overshoots past the player.

To park a companion on a mastery threshold, **the player must sit on that threshold themselves** — which costs them the alignment position they were trying to gain an edge on. **No anti-farming rule is required.**

### 4.3 Companion mastery gates on influence 90

**A companion reaching Deep Light or Deep Dark gains a class-appropriate attribute bonus, losable on exit — the same terms the player is on.**

**But it additionally requires influence at Bonded (90+).**

> **Without the gate, a party accumulates roughly +8 in attributes with no player decision after the influence was banked.** Drift is automatic; the choices that earned it happened sessions earlier.
>
> **With the gate, the cap falls out of the opportunity budget rather than being imposed.** Four companions at Bonded requires an influence density most packages will not have, so the exposure is bounded by a constraint that already exists for other reasons.

### 4.4 Hysteresis applies to companions exactly as to players

**Per `ALIGNMENT-01 v2 §1.2`**, with the directional statement — movement away from Neutral changes band immediately at the threshold; movement toward Neutral requires three points past it.

> **This must be stated directionally, not as a symmetric deadband.** A symmetric implementation blocks band *entry* as well as exit: a companion drifting up to 86 stays Committed Light because 86 falls inside the extended range, and with the player parked at 87 the companion is stuck below mastery permanently. **The symmetric reading silently disables mastery gain by drift.**
>
> Found by the mechanics agent mid-analysis. Their earlier "zero flips" result was the symptom — a system that never enters a band never leaves one either.

---

## 5. Reverse pull — opt-in, and it is a fourth atonement route

**KOTOR 2 is one-directional: the player pulls companions, never the reverse.** Modelling two-way drift found it destructive — the party converges to a single alignment value in every configuration tested, individual arcs cease to exist after roughly 25 sessions, and a player attempting a distinctive alignment is punished in proportion to how distinctive it is (a Deep Light character among a dark party is dragged 48 points).

**So the reverse pull is neither automatic nor absent. It is the player's choice.**

**A player at influence 75+ with a companion may, once per session, accept ±1 toward that companion's alignment.** Bounded, reversible, and it costs a session's shift rather than an arc. Accepting every session for twenty sessions moves a player 20 points — a full band and a half.

### 5.1 The reason this matters more than it looks

> **A dark-side character who keeps accepting the pull from a light-side companion, and swings far enough, has been redeemed by a relationship rather than by deeds.**

**That is a fourth atonement route**, alongside meditation, the heroic act forgoing its reward, and dramatic heroism. It is slow, it requires sustained closeness to someone on the other side, and **it is the only route that depends on another character rather than on the redeemed character's own actions.**

**It is also the most Star Wars version of redemption there is.** Vader does not atone through good works; he is pulled back by his son.

**Record it in `ALIGNMENT-01`'s atonement section**, not only here. An atonement route documented solely in the influence system will not be found by someone reading about redemption.

---

## 6. Frequency belongs to the package

**The rules pack states no frequency and enforces no cap.**

Whether influence is a specialisation or a checklist is a property of the **campaign package**, not of the system. A dense package lets a party max everyone; a sparse one forces them to choose. That is deliberate — it hands package authors real control over the texture.

**What the rules pack publishes instead is the calibration**, so the choice is informed rather than accidental:

| Influence moments per session | What influence becomes |
|---|---|
| ~1 | Barely moves. One companion reaches Confidant across a campaign. |
| **~2** | **Specialisation.** Two reach Bonded, three reach Confidant, everyone moves somewhere. |
| ~3 | Loose specialisation. Three or four reach Bonded. |
| ~5+ | Checklist. Everyone maxes; the choice disappears. |

**~2 is the reference density** — the figure the system was balanced against, in the way a module states an assumed number of encounters per day. Not binding. An author writing at five should know they have departed from it deliberately.

**Density and magnitude interact and the guidance must say so.** A package with five moments per session that are mostly tier 1 behaves like a sparse package with tier-3 moments. An author counting moments alone can believe they are at reference density while their magnitudes have put them somewhere else.

### 6.1 The improvising GM needs a calibration instruction, not a rule

**For an AI running the session, a soft guideline is weaker than it would be with a human GM.** Almost any choice can be read as an influence moment if you are looking for one, and an improvising model will find them everywhere.

**The GM prompt should carry a target, not a cap:** *treat influence moments as roughly one per major scene, not one per exchange.*

**That belongs in the GM prompt, not the rules pack.** It is a calibration instruction for improvisation, and packages override it by declaring their own moments explicitly.

---

## 7. What the source settled and what is authored

| Element | Status |
|---|---|
| Who participates | **Ported.** Thirteen companions, droids included. |
| Starting value | **Ported, and independently ratified.** Uniform 50. |
| Scale bounds | Inferred 0–100. Not stated in the file. |
| Bands and thresholds | **Authored.** No band table in the source. K2's conversations gate on windows instead: `c_influence_bet` (lower ≤ influence ≤ upper, both inclusive), `c_influence_gt` (>) and `c_influence_lt` (<); 124 such conditions across its 973 dialogues, mostly symmetric about 50 (10–90, 30–70, 20–80, 25–75). |
| Shift magnitudes | **Authored, by owner ruling** (`PT-2752`, 2026-12-19, Q3): ±1, ±3, ±6, ±10, plus the raw override. K2's `a_influence_inc` / `a_influence_dec` take a size (Param2: low, medium, high) and set `nInfluenceLow`, `nInfluenceMedium` and `nInfluenceHigh`, all to 8, before `ModifyInfluence(nNPC, ±8)`: the sizes were the intent, and the equal values are not ported. |
| Alignment drift rate | **Authored.** Nothing in the source. |
| Frequency | **Delegated to the package.** |

**`influence.2da` is a registry, not a system.** It declares who participates and where they begin; everything mechanical is engine-side or scripted, which is what the `globalcat.2da` reaction counters already suggested.

**One structural note:** the roster includes mutually exclusive companions — Hanharr and Mira cannot both join a playthrough, and the Handmaiden and Disciple are gender-gated. The table lists all thirteen possibilities rather than a party. **For this port, the influence roster is a property of the campaign, not of the party that actually forms.**

---

## 8. Open

| Item | Status |
|---|---|
| ~~**Companion mastery bonus values**~~ | Settled from K2's own table (`ALIGNMENT-01-v3 §4.1`) and built for companions in I5 (§14). |
| ~~**What "leaving the party" means at Hostile**~~ | Ruled and built in I4 (§13): automatic at the end of the conversation or fight in which her band entered Hostile; a story-bound companion stays. |
| **Whether influence applies to non-companion NPCs** | This system tracks companions. RCR's Jango Fett case is about any NPC. Whether a recurring non-companion NPC can carry an influence value is undecided. |

---

## 9. The first slice, as built (MAIN, `PT-2752`, 2026-12-19)

| Piece | Shape |
|---|---|
| **The number** | Not stored. `influenceFrom(log, companion)` folds the log: 50 at the start, each shift applied in order, held to 0–100 after every step. **Permanent** (Q7), like alignment (`PT-1279`). |
| **Who** | A companion is named by its **blueprint path**, `characters/kreia` (Q5): the same `from` its `party.joined` carries. |
| **The event** | `companion.influence-shifted`: `companion`, `side` (`gained` or `lost`), and either `tier` (1–4, §3) or `by` (a raw whole number above 0, §3's override). Never both. |
| **How a line moves it** | A conversation line's `effect`: `{ kind = "companion.influence-shifted", companion = "characters/kreia", side = "gained", tier = 2 }`. Loom's conversation wizard offers it as "Influence". |
| **Presence** (Q6) | The engine drops a shift for a companion who is not in the party at that moment (`PARTY-01` L102: a companion left behind builds nothing), and the app writes one `app.log` line naming the companion and the line. Loom's verify advises an author whose line can run with the companion absent; advice, not a fault. It also warns when one line both joins a companion and shifts her influence (TEST 328 H5): with the party full she joins waiting, which is not present, so the shift is dropped. |
| **Gates** (Q9) | `influence = { companion = "characters/kreia", band = "trusted" }` (the §2.1 bands: hostile, wary, neutral, trusted, confidant, bonded), or K2's windows: `between = [30, 70]` (both inclusive), `greater = 59`, `less = 51`. One of the four per term. The line after a reply reads the influence that reply just moved (`influenceOnto`), so a shift opens or closes the next line's gated replies at once. |
| **What the player sees** | Only K2's two Status Summary rows, `Influence Gained: <name>` (48607) and `Influence Lost: <name>` (48608): one row per companion per direction, a gain and a loss both shown, never netted, in `statussummary_p`'s order after Net Shift. **No number anywhere and no sheet line** (Q9): K2 never shows it. Two companions in one batch waits on K2-SESSION-LIST 40 (f). |
| **Not yet** | ~~Drift (§4.1)~~ (built in I1, §10), ~~departure at Hostile~~ (built in I4, §13), ~~the mastery gate (§4.3)~~ (built in I5, §14), ~~reverse pull (§5)~~ (built in I2, §11), the check modifier (§1, Q10), and ~~band hysteresis (Q8)~~ (built in I3, §12). |

## 10. Drift, as built (I1; MAIN, `PT-2752`, 2026-12-26)

| Piece | Shape |
|---|---|
| **When** | At each `session.started` that closes a played session (one that does not open the log or follow another marker, `PT-2432`). Completed sessions only: the session being played pays nothing until a rest closes it (OWNER RULING 1, 2026-12-27: a session ends at a rest; reloading alone never starts one, `ALIGNMENT-01-v3` §2.6). No event of its own; the companion's alignment fold derives it (`driftPullsFor`, `alignmentFrom`'s `pulls`). |
| **Who** | A companion on the roster at that marker, fielded or waiting. One who has left (Dismiss, Remove, a story departure) does not drift. |
| **How far** | §4.1's rate from her influence at the marker: 0 at 50 and below, 1 at 51-69, 2 at 70-89, 3 at 90-100. Drift's own bands, built as written. |
| **Toward** | The player's own score at the end of that session, and never past it (§4.2). Either direction. |
| **Not a shift** | No Wisdom resistance, no Neutral reduction. Hysteresis on her alignment bands (§4.4) applies as to every move of the score. |
| **What the player sees** | One Feedback line per move, at the marker: "<name> has moved closer to the light side of the Force." (K2's degree and side, our frame, as for every companion alignment move). Her sheet's arc shows the moved score. Feedback is a log (TEST 327 H7): a waiting companion's line is written when it happens, and a line once written stays after she leaves. |
| **A session's marker** | A rest writes it, after its night, when anything was played since the last (OWNER RULING 1, 2026-12-27, replacing TEST 327 H6's marker on a sitting's first write). Walking is play, so walking then resting pays drift once; a quit and Continue pays nothing. |
| **Her alignment, wherever she is** | One reader for every roster member, fielded, elsewhere or waiting (TEST 328 H1): her own file's start, her own Wisdom, her drift. Her sheet, Heed and Feedback all ask it. The members out of the field are read by the same reader as the rest of the party, at each room load and after each join or departure. |

## 11. Reverse pull, as built (I2; the owner's pick, MAIN, `PT-2752`, 2026-12-26)

| Piece | Shape |
|---|---|
| **Where** | **Heed**, a button on Party Selection for the picked companion, on Add's row: K2's Add row is split in two, Add keeping its left edge and Heed its right (TEST 328 H2: on the bottom row the portrait footer's name and class drew over it). It acts at once, not on OK: it is no party change. Its line shows under Add while she stays picked; Add is unaffected. A refusal is drawn in the refusal's red, a move in the page's own teal, at the one size the room between Add's border and the bar line allows (TEST 328 H3). |
| **Who** | A companion on the roster, fielded or waiting, at influence 75 or more (§5's "75+", Confidant's floor). One who has left is refused. |
| **How often** | Once per session per companion: a session runs from the last `session.started`, which a rest writes (OWNER RULING 1, 2026-12-27), so a quit and Continue does not offer it again and a rest does. Another companion's pull does not spend hers. |
| **What it writes** | The player's own story shift of tier 1 (`ALIGNMENT-01-v3 §2.4`, one point) toward her score, with her tag as `source`: `character.alignment-shifted { tier = 1, side, source }` (`reversePull`). The player's move, never her slice. Not resisted by Wisdom, as no story shift is. Where she stands with the player there is no side, and it is refused. |
| **What the player sees** | Under Add, and in Feedback, the player's own move line (K2's 1471). The refusals, ours: "<name> is not travelling with you.", "<name> is not close enough to you to sway you.", "You have already heeded <name> this session.", "<name> stands where you do in the Force." |
| **Wording** | **Provisional.** K2's `dialog.tlk` has no string for accepting a companion's pull (searched: influence, sway, counsel, guidance, heed, learn from, accept). 1073 "Accept" would read as Add's twin, so "Heed" is ours, after 80030's "heed my advice". On K2-SESSION-LIST, item 63. |
| **The atonement route** | `ALIGNMENT-01-v3 §3.0` already records it as the fourth route (§5.1's instruction). |

## 12. Band hysteresis, as built (I3; MAIN, `PT-2752`, 2026-12-26, Q-A)

| Piece | Shape |
|---|---|
| **The margin** | Three points, from `ALIGNMENT-01-v3 §1.2` (D-AQ, 2026-10-11), the latest of the three documents that state one (INFLUENCE-ORDERS and INFLUENCE-TASK-REVISED, both 2026-08-22, say two). |
| **The rule** | Directional, never a symmetric deadband (§1.2): moving away from Neutral changes band at the threshold; moving toward Neutral changes it three points past. Confidant is entered at 75 and left at 72; Bonded entered at 90, left at 87; Hostile entered at 24, left at 27; Wary entered at 49. A fall of several bands stops at the first band whose margin still holds (Bonded 95 to 73 is Confidant). |
| **Beside Neutral** | Neutral is the one value 50, so the two boundaries beside it carry no margin (three past 51 or 49 lands on the other side): Trusted is left at 50, Wary at 50, and a move across Neutral takes the raw band at once. A default of CODER's, not separately ruled. |
| **Where it lives** | `influenceStandingFrom(log, companion)`: the raw value (held to 0-100 after each step, as before) and the damped band the path leaves her in. Folded every read, never stored. `influenceBand(value)` stays the raw band. |
| **Who reads the damped band** | A gate's `band` term (dialogue_run, through the view's `influenceOf`). Popup rows and the sheet would read it too, but today neither shows a band: the popup names Gained and Lost only, and there is no sheet line (Q9). Whatever later shows a band reads `influenceStandingFrom(...).band`. |
| **Who reads the raw value** | The numeric windows (`between`, `greater`, `less`), drift's rate (§10) and Heed's 75 (§11): all numeric windows (MAIN). At raw 74 after 75, her band is Confidant and Heed is refused. |

## 13. Departure at Hostile, as built (I4; the owner, MAIN, `PT-2752`, 2026-12-26)

| Piece | Shape |
|---|---|
| **When** | Automatic. At the end of a conversation or fight, a party member whose damped band (§12) entered Hostile during it leaves. A conversation that starts a fight is one scene with that fight, so she fights it out and leaves when it is over (PT-656 ③: nobody vanishes mid-combat). A fight that no conversation started is its own scene. |
| **Who** | A fielded member (`partyIn`): only she can be shifted (§9, presence). Her band at the scene's start was not Hostile and is Hostile at its end. So one a story join brought back while still Hostile stays until she leaves the band and enters it again: the story join is the reconciliation. |
| **How it is written** | `party.left` with `by = "influence"`, through the one writer, and K2's 1424 line ("<name> has left the party.") after the scene's own line. She leaves the board, and Party Selection does not offer her (as one the story took, TEST 323 F1) until a package's story join puts her back. |
| **Her gear** | What she wears goes with her: it is her record's, never the bag's, so nothing is moved. The bag stays the party's. A story join brings her back wearing it. |
| **Story-bound** | `story_bound = true` in her blueprint's `[character]` (`AUTHORED-CHARACTER-01 §2f`; the owner's example is Kreia in a K2 campaign) and she never leaves by influence: her band stays Hostile and she stays. A package sets or clears it at a join, `story_bound = true` or `false` on the `party.joined` effect; a join that says nothing keeps what she was. Loom writes both: the creature form's story-bound tick, and the join's fourth box in the conversation wizard. |
| **Where it lives** | Lodestar `hostileDepartures(log, sceneStart:, storyBound:)`, `storyBoundIn(log, tag, blueprint:)` and `openSceneStart(log)`. The scene's start is the log's, never memory (MAIN, `PT-2752`, 2026-12-27, TEST 331 Q1): a conversation, or a fight when no scene is open, writes `scene.began` (campaign, engine-written, `EVENT-KINDS-01`); the scene's end reads departures from the open `scene.began` and writes `scene.ended`. |
| **A quit mid-scene** | Built (MAIN, `PT-2752`, 2026-12-27, TEST 331 Q1; it was CODER's unbuilt default, and TEST 331 F1 found a Hostile companion staying for good). A scene opened and never closed (its `scene.began` with no `scene.ended`, a session marker between them or not) stays open across a load. Opening a save is no scene's end. The next scene's end, a conversation's or a fight's, reads from that open start and one `scene.ended` closes both, so she leaves then. |

## 14. A companion's mastery, as built (I5; MAIN, `PT-2752`, 2026-12-26, Q-C)

| Piece | Shape |
|---|---|
| **When** | Her own alignment's damped band (§12's rule on `ALIGNMENT-01-v3 §1.2`) is Deep Light or Deep Dark **and** her influence's damped band is Bonded. Bonded is entered at 90 and left at 87, so 88 still holds it. It ends the moment either fails, and comes back when both hold again. |
| **What** | The player's table (`ALIGNMENT-01-v3 §4.1`) on her classes, the latest Force class deciding: +3 STR, WIS or CON at Deep Light; +3 DEX for the Sentinel line at Deep Dark; the Guardian line's dark +1d8 rider (D1); the Consular line's dark +30 FP on her Force maximum (D2). |
| **Where it shows** | Her combatant carries it beside the worn bonuses (`masteryBonus`, `masteryRiders`), so the fight rolls it; her sheet's scores and K2's line in `LBL_FORCEMASTERY`. A Constitution change moves her vitality as a worn one does, by her own level. |
| **Who** | Every party member on the roster: fielded, elsewhere, or waiting on the bench. |
| **Her derived maxima** | Her Force pool reads her scores as worn and mastered (`scoreOf`), so a mastered WIS moves her maximum at once and it falls back when mastery ends (MAIN, `PT-2752`, 2026-12-27, TEST 332 Q6, F6). Her vitality follows a Constitution change through the one recompute path the player's uses. |
| **Where it lives** | Lodestar `companionMasteryFor(band:, influenceBand:, classIds:)`. The app derives it from the log (her alignment slice, her influence by her blueprint), once per log length, never stored, and sets it on her combatant as events land and before each frame. |

