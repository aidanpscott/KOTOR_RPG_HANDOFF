# ACTION-ECONOMY-01

**What a character can do in a round, and which budget it comes from.**

**Settled.** **Items marked ⚠ are noted for playtest or belong to another workstream; none of them blocks play.**

**Round length: 6 seconds.** *RCR is d20 and uses the same. KOTOR's real-time rounds are 3 seconds, which is why a 6-second stun there is **two rounds** here. ⚠⚠ **CORRECTED AT `PT-2392`** — *this read* “one round” *and contradicted `§171`'s own rule sixteen lines below it: **divide printed seconds by 3**. One sentence divided by six and the other by three, in the same document, about the same quantity.**

**Square size: 2 metres.** *RCR's own unit — d20's 5-foot square converted to metric, which is why every species record reads Speed 10 metres. Every distance in the corpus is already in metres and lands on a clean square count without conversion.*

| | Metres | Squares |
|---|---|---|
| **Movement** | 10 | **5** |
| **Melee reach** | 2 | **1** |
| **Point-blank band** | 4 | **2** |

> **⚠ METRES ARE THE SOURCE'S UNIT; SQUARES ARE THE BOARD'S — `PT-1587`.** RCR speaks in metres and every attested number arrives that way: `PT-1568`'s light radii, `PT-1571`'s perception ranges, the scent bands. **Rules and documents keep metres where the source gave metres, so a citation still matches its folio.**
>
> **⚠ The engine and the screen work in SQUARES ONLY.** Nothing on screen counts metres — `PT-1581` chose Chebyshev *precisely so a player counting squares gets the engine's answer*, and `PT-1519`'s remainder shows squares.
>
> **⚠ And the conversion is exact, which is why it holds.** 20 m darkvision → **10 squares**. 10 m scent → **5**. `PT-1568`'s pinpoint-within-2 m → **exactly one square**, the first RCR distance to land on our grid without a remainder.
>
> **⚠⚠ AND A RULE AUTHORED NATIVELY IN SQUARES MUST SAY SO.** `PT-1576`'s `range = 10` is squares and was never a metre value — **and a number that does not say which it is will be halved by somebody who assumes it was doubled.**

**Moving on the grid — `PT-2750` (owner).** You move one square at a time: up, down, left or right. To reach a diagonal square you move two squares. A creature on a diagonal square next to you is still **adjacent**: you can reach it, flank it, and it can make an attack of opportunity on you. Distances for reach, range and areas are still counted the short way, with a diagonal as one square; only **walking** goes four-way. Every creature moves this way, not only player characters.

**Your map — `PT-2746`.** Your map is what your party has seen. When you enter an area, mark the squares within 5 of each party member that they can see. As you move, mark more. Marked squares stay marked; an area you leave keeps its marks. A terminal or a guide can mark the whole area at once ("fully mapped"). A map note is a named place the adventure marks for you; it appears on your map when its square is marked. Each character keeps their own map. The board itself is never hidden: only the map is.

**Pushes and pulls — `PT-2750` (owner).** A push or a pull is forced movement, not a walk, so it is not four-way. The creature goes straight away from the source (or toward it, for a pull) along the nearest of the eight directions, diagonals included, one square for each square of push. It stops at a wall or a creature, and it never cuts a corner that is blocked on both sides.

> **⚠ WHAT IT REPLACED.** `PT-1588` let a diagonal step cost one square; its adjacency, reach and flanking clauses stand. `PT-1707`'s numpad diagonals are gone, and `PT-1709`'s corner rule now governs sight only — no step cuts a corner because no step is diagonal.

---

## The five budgets

**UI presentation built on top of these, locked separately — see `APP-UI-VISION-01`, `PT-1105`/`PT-1108`.** On-screen slots per budget, contextual targeting, and the dual interaction-style setting are app-side decisions; nothing below changed to accommodate them.

| Budget | Frequency |
|---|---|
| **Move** | Every round, up to your speed, splittable around your Action |
| **Action** | **One per round** |
| **Bonus** | **One per round, only when something grants it** |
| **Gear** | **One per round** |
| **Reaction** | **From the pool — 1 to 3 per encounter** |

**Plus one free interaction per turn.**

---

# 1. Action

**The main thing you do. One per round, and resolving it ends your turn.**

**Ending your turn is a deliberate act** (`PT-1540`, owner ruling). Resolving an action **spends the action** — `§1` is unchanged about the budget. **What changes is that the turn waits for you.** Four of five budgets survive an action — move you have not spent, gear, bonus, reaction — and you may spend them after acting.

> ### As built — §1
>
> **⚠⚠ THE TURN DOES NOT END ITSELF — `PT-1540`.** `TEST 025` found the action pip can never be seen spent: the strike spends the action, ends the turn, runs the enemy's turn and begins a new round inside one keypress. `PT-1517`'s *a spent pip goes grey* is unreachable for it. The pip row exists to say what is left. BG3 answered the affordance: an End Turn button that glows when the budgets are spent and is cancellable (`STUDY 20`).

| Action | What it does |
|---|---|
| **Attack** | **Declare one attack.** It applies to every swing or shot this round. `Strike` and `Shoot` are the defaults. |
| **Use the Force** | **A power targeting an enemy or an ally.** Counts as your declared attack. |
| **Dash** | **Double your movement this round.** |
| **Disengage** | **Your movement provokes no opportunity attacks.** |
| **Dodge** | **Attacks against you take −4 until the start of your next turn**, and you gain +4 on Reflex saves. |
| **Aid** | **An ally's next attack roll or skill check gains +2**, if you can plausibly help. |
| **Hide** | **A Stealth check** against the better of enemy Awareness or Alertness. *(Needs at least one rank in Stealth — `SKILLS-01 §11a`, `PT-2727`.)* |
| **Ready** | **Name a trigger and an action.** When it fires, spend a reaction to take it. **Your turn ends.** |
| **Scan** | **An Awareness or Alertness check** to find what you have missed — a hidden enemy, a trap, a way out. |
| **Slice** | **A Slicing check** against a terminal, droid, or system. |
| **Treat** | **A Medicine check** on a wounded ally within reach **and line of sight** (MAIN, `PT-2752`, 2026-11-06). |
| **Repair** | **A Repair check** on a droid within reach **and line of sight**. |
| **Improvise** | **Anything else the GM allows.** Kick a console, cut a cable, shove someone off a ledge. |

> **⚠ Throwing a grenade is an Attack, not Gear.** **It spends the Attack because treating it as Gear would let a character grenade *and* declare an attack in the same round** — the economy is the whole reason it sits here.
>
> **⚠⚠⚠ AND IT IS NOT AN ATTACK ROLL — `PT-2317`, corrected against the source.** This line read *"it is a ranged attack roll with an area effect"*, and **there is no roll to hit anywhere in either game.** `k_sup_grenade` is the one script every grenade in both K1 and K2 runs, and it does exactly this: place the blast at a LOCATION, take everyone inside a **4-metre — two-square — sphere**, and have each of them roll a save on their own. **TouchAttackRanged** and **GetAttackTarget** — nwscript's only two ways to roll to hit — appear nowhere in it. **A grenade cannot miss; it can only be dodged**, and it is dodged one target at a time.
>
> **⚠ The Attack-versus-Gear classification above is untouched by that correction.** What it costs is an economy decision this document makes; whether it rolls to hit is a fact about the source, and only the second was wrong.

> **⚠ Enemies do not track individual grenade counts** (`PT-2659`). An enemy that can throw grenades always has grenades available. This matches the source: K2 treats NPC consumables as unlimited.

---

# 2. Bonus

**Only when a feature, power, or piece of equipment grants one. You do not have a Bonus by default.**

| Bonus | Granted by |
|---|---|
| **Self-directed Force power** | **A power that targets only you** — Speed, Valor, Battle Meditation on yourself. |
| **Class features** | **Whatever the class chapter grants.** Deferred. |

> **⚠ The Bonus list is short and that is deliberate.** **In 5e a character without a granting feature simply has no Bonus** — and most of what fills it here belongs to the class workstream.

---

# 3. Gear

**One per round. Using a consumable or activating a worn device, on yourself or an ally within reach and line of sight** (MAIN, `PT-2752`, 2026-11-06).

| Gear use | Examples from `baseitems.2da` |
|---|---|
| **Medical** | Medpac · Advanced Medpac · Life Support Pack · Antidote Kit |
| **Combat chemical** | Adrenal Strength · Adrenal Alacrity · Adrenal Stamina · Battle Stimulant |
| **Device** | Energy Shield · Echani Shield · Droid Shield · Stealth Field Generator |
| **Droid** | Repair Kit · Computer Spike · Security Spike *(applied, not used in a check)* |

> **This is the setting's category.** **Blaster-era combat runs on consumables, and `baseitems.2da` carries dozens.** **If each cost an Action nobody would use them; if free they would be spammed.**

**And it gives a character with nothing good to declare something useful to do** — which matters most for the classes with the fewest attack picks.

**⚠ Not Gear:** **throwing a grenade** *(Attack)*, **placing a mine** *(Action — a Demolitions check)*, **using a spike in a Slicing or Security check** *(Action — the check is the action)*.

---

# 4. Reaction

**From the pool. `ATTACKS-01 §10`: 1 to 3 per encounter, by Dexterity modifier or base attack bonus, whichever serves better.**

**Who decides a reaction (MAIN, 2026-10-14, PT-2749 step 3):** the player decides the reactions of the player character and of a companion the player controls; for a companion under the AI, the AI decides. Each reaction has a setting, Always / Ask / Never: under Ask the game pauses and asks, and only for a character the player controls. Force Deflection defaults to Always (the owner, confirming `PT-1055`); the others default to Ask. A stunned creature takes no reactions (`PT-848`, §19.1).

| Reaction | Trigger |
|---|---|
| **Opportunity attack** | **An enemy leaves your melee reach on foot** while you are **aware** of it (§10, the watcher rule). **One `Strike` at no penalty** — no chain applies. Prevented by Disengage. **⚠ Not available to droids** — see below. |
| **Parry** *(chain)* | A melee attack against you. *(Not subject to the watcher rule.)* |
| **Snap Shot** *(chain)* | An enemy steps into your sight or leaves cover; once per enemy per walk. Reflex Fire also answers a Strike or Shoot on a nearby ally. The watcher rule applies (§10). |
| **Overwatch** *(chain)* | Declared on your turn (costs your Action, keeps your Move). Fires BEFORE an enemy that moves or makes a Strike or Shoot in your sight. Not on a power, an item or standing still. A shot to 0 stops the move or attack. 1/2/3 different enemies by tier; Total adds +2 each. The watcher rule applies (§10). |
| **Readied action** | Your named trigger fires. **This is how a ranged character reacts to someone approaching** — see below. |
| **Force Deflection / Force Redirection** | A ranged attack that would hit you. **Costs only the power's Force points** (`PT-2423`). **A deflected bolt goes back** — see below (`PT-2753`). |

> **All of these draw on the same pool.** **A character who spends reactions on opportunity attacks has none left to parry** — which is the decision the single pool exists to create.

**No reaction to a reaction** (MAIN, `PT-2752`, 2026-11-08). A reaction cannot trigger another reaction. A parry-riposte does not provoke a parry; an opportunity attack does not trigger Snap Shot or Overwatch.

**Creatures may hold attack chains** (MAIN, `PT-2752`, 2026-11-08). A creature's blueprint may list attack chains, including reaction chains, and it uses them by the same rules as a player character.

### A deflected bolt goes back (`PT-2753`, owner, 2026-10-16)

| | |
|---|---|
| **The roll** | When you deflect a blaster bolt, roll to hit with it: d20 plus your ranged attack bonus against the target's Defence. Cover and flanking apply as for any ranged attack. |
| **The damage** | On a hit it deals half the weapon's damage roll, rounded down, minimum 1, of the weapon's own damage type. |
| **Who it can hit** | Force Deflection sends it back at the shooter. Force Redirection lets you choose any enemy within the shooter's weapon range of you, in sight. |
| **The cost** | Nothing beyond the deflection's own Force points: no action, no reaction. |
| **A target already down** | No roll. |

> ### As built — §4 deflected bolt
>
> **The settings:** Under Ask, Redirection's question lists each target with the return shot's chance, shooter first. Under Always, and for a companion under the AI, it goes back at the shooter.

### `Ready` is the ranged answer, and nobody has used it

**Opportunity attacks trigger on an enemy *leaving* melee reach. Nothing triggers on an enemy *closing*.**

> **That is deliberate and it is D&D's own line.** **Entering reach provokes nothing without a specific feat** — 5e's Polearm Master, and 2024 removed even that. **Ranged characters do not get opportunity attacks; melee gets zone control and ranged gets range.**

**A character who wants to shoot an approaching enemy uses `Ready`.** **Name the trigger, spend the reaction when it fires.** **`§1`.**

**And `Guarded Step` is our Polearm Master** — a feat that grants an opportunity attack when an enemy moves to flank you.

**⚠ `Ready` has been available in six scenarios and no character has used it once.** **That is a discoverability problem, not a rules gap.**

### Droids cannot make opportunity attacks

**An opportunity attack is one `Strike`. `Strike` is melee. Melee is closed to every droid chassis.**

> **So a droid with a reaction allowance and no reaction chain has no legal way to spend it.**

**A droid that should be able to react must hold `Snap Shot` or `Overwatch`.** **Those are the only two reaction chains open to any chassis.**

**⚠ Found in play, not in review.** **A scenario printed five reaction uses across four enemy droids and not one was spendable under any circumstance.**

**⚠ A character with Dexterity +0 and base attack bonus +0 has no reactions at all**, including opportunity attacks. **That is a Consular, and it reads correctly.**

---

# 5. Free interaction

**One per turn, and it costs nothing.**

**Draw or stow a weapon, or switch to a second loadout** · **Open or close an unlocked door** · **Drop something you are holding** · **Pick up one item within reach** · **Hand an item to an adjacent ally** · **Speak** — a sentence or two, not a speech

**A second interaction in the same turn costs your Action.**

**Equipping is refused in combat** (`PT-2046`, restated at `PT-2708`). Drawing, stowing and switching a loadout are free interactions (above); changing any other equipment — armour, headgear, gloves, belts, implants — is not available during a fight.

---

# 6. Rulings that needed argument

## 6.1 Force powers cost the Action

**Every Force power costs your Action. There is no exception.**

> **Including self-buffs.** **An earlier ruling made them a Bonus because none was ever cast in sixty rounds of testing — but the cause was a bad duration conversion, not the cost.** **See `PLAYTEST-RULINGS-01 §C24`.**

**Durations convert by rounds, not seconds.** **KOTOR runs 3-second rounds; divide printed seconds by 3.** **Force Valor is 7 rounds, Burst of Speed 12, the Energy Resistance chain 40.**

**At those durations a buff pays for itself across a long fight and does not across a short one** — **which is the decision the power is meant to pose.**

### A self-buff does not end your turn

**`ATTACKS-01 §2` ends your turn when you resolve your declaration. A self-buff is the exception.**

> **You may move after casting one.** **Everything else — an attack, an offensive power, a heal, a power on an ally — still ends the turn.**

**It costs your Action, so you do not also attack.** **What you keep is the movement.**

**Which is the KOTOR image exactly: a Jedi raises a barrier at the door and then walks through it.** **Without this you must move first and cast second, and a character who buffs is rooted for a round in a game where position decides flanking, cover, and reach.**

## 6.2 Cover

~~Nothing in the corpus mentions cover, and blaster combat is built on it.~~ *(Superseded: cover is now ruled — `PT-2664`, `PT-2665`.)*

**Cover is a property of position, gained by moving. It is not an action.** Cover is tile-authored: a tile's cover tier is set by the map author, not calculated by geometry (`PT-2664`).

**Defensive bonus** (being behind cover):

| Cover | Defence | Reflex saves |
|---|---|---|
| **Half** — a low wall, a console, a corner | **+2** | **+1** |
| **Three-quarters** — a doorway, a pillar, a crouching position behind a barricade | **+5** | **+2** |
| **Total** | **cannot be targeted** by attacks that need line of sight | — |

**Offensive bonus** (firing from cover, ranged attacks only, `PT-2664`):

| Cover you fire from | Attack bonus |
|---|---|
| **Half** | **+1** |
| **Three-quarters** | **+2** |
| **Total** | **You peek out: drop to Three-Quarters cover for that one attack only, then revert.** Attack bonus +2 (as Three-Quarters). |

### 6.2 The closed corner (`PT-1703`, `PT-2665`)

**No line of sight across a closed corner.** A wall on each side of a corner blocks the diagonal through it. A creature adjacent to you across a closed corner cannot be attacked, flanked, or provoked — there is no line. The same rule applies to every reader that asks whether one creature can see or reach another: attacks, flanking (§8), Quick Attack's ally-in-position (`ATTACKS-05`), Cleave's clockwise list, the reach ring, Combination, and opportunity attacks (§10).

**Line of sight for a melee strike is judged from the square you strike from, after your move** (MAIN, `PT-2752`, 2026-11-07). A wall a fist can walk round is walked round; a walk that would end with no line takes no step.

**⚠⚠⚠ AS BUILT (MAIN, `PT-2752`, 2026-11-05, TEST 231's finding; `PT-2665`).** One reader, `canSee`, on every attack. A player's strike with no line is refused on the hover and on the click in K2's words (strref 1433, K1 and K2: "You cannot target a creature you cannot see or do not have a line of sight to."), asked of the square the strike would stand on, so a wall a fist can walk round is walked round, a walk that would end with no line takes no step, and no Action or declaration goes. An enemy chooses among those it sees, and one whose move loses the line makes no strike. Opportunity and provoked strikes ask the same reader. **Adjacent is not always seen:** `canSee` blocks a diagonal across a closed corner (`PT-1703`), so that one strike is refused too.

**⚠⚠⚠ EVERY "ADJACENT" ASKS THE SAME QUESTION (MAIN, `PT-2752`, 2026-11-06, after TEST 232; `PT-1703`, `PT-2665`).** Adjacent across a closed corner is no line, for everyone. A flanker needs a line to the target (`§8`). So does an ally for Quick Attack's position (`ATTACKS-05`). The red reach ring draws what the strike allows, so it leaves out a square across a closed corner. Cleave's list, Combination, the punch and the opportunity watchers ask the same question. A creature not yet in the fight reads as its click acts: K2's 1433 sentence on the hover as on the click where there is no line, and otherwise the walk and the strike, as for any creature. The ring also leaves out walls and squares off the board. A creature joins by contact only with a line. A concealed creature reads nothing on the hover, and a click on its square does what a click on an empty square does and gives no sentence. Treat and Repair ask the same question: no line, no Treat (all MAIN, `PT-2752`, 2026-11-06).

**Aligns with `SKILL-RESOLUTION-01`'s ±2 / ±5 / ±10 modifier ladder.**

> **Blaster combat is built on cover and nothing in the corpus mentioned it.** **Making it positional rather than an action means it costs movement, which is the correct price** — and it gives the GM something concrete to describe about a room.

**⚠ Two things cover interacts with and neither is settled.** **Whether `Covering Fire` should let an ally move without losing cover**, and **whether a lightsaber's Form II barrier-cutting removes cover** — *`Stabbing Strike` cuts through a bulkhead, and a bulkhead is cover.*

## 6.2a Range — `PT-163`

**⚠ `PT-160` recorded that no range rules existed. That was wrong: `§13` had the bands, the flanking reach and the wield taxonomy.**

**What did not exist was everything below — a penalty for distance, a point-blank rule, a grenade range and an outer ceiling.** **`§13` answers *how far can this weapon reach*; this section answers *what happens at each distance*.**

### The source model

**KOTOR gives every ranged weapon a maximum: **pistols 24 m, rifles 28 m**.** **Verified against `EQUIPMENT-01` — eight ranged weapons, two distinct values, no others.**

**And KOTOR 2 applies penalties in two places:** *shooting past your weapon's range, and shooting an enemy who is in melee at point blank.*

**⚠ A straight port does nothing.** **A KOTOR corridor is about 4 metres and a room about 15.** **Every indoor encounter sits inside both weapons' maximum, so the number never fires.**

### The expansion: the printed range is an *increment*, not a ceiling

| Distance | | |
|---|---|---|
| **Within one increment** | **24 m** pistol · **28 m** rifle · **16 m** sidearm | **no penalty** |
| **Each further increment** | to 48 / 56 / 32, then 72 / 84 / 48 | **cumulative −2 attack** |
| **Beyond three increments** | past 72 / 84 / 48 m | **cannot be attempted** |

**⚠ `SKILL-RESOLUTION-01`'s ±2 / ±5 / ±10 ladder is the warrant for −2 per step**, and three increments is the RCR shape compressed — **the source's ten-increment ceiling is meaningless at a table where a long room is 20 metres.**

> **Which makes the printed number do work at every distance instead of at one.**

### Point blank — the rule the source has and we did not

**⚠ In KOTOR a melee attacker gets `+10` against a ranged attacker at point blank, and the ranged attacker gets a `+10` close-proximity bonus back.** **Players noticed those cancel and asked why the rule exists.**

**Ours does not cancel:**

> ⚠ **The Point Blank Shot chain, in position, waives this −4** (the owner, `PT-2752`, 2026-11-06).

> **Firing a ranged weapon while adjacent to an enemy is at **−4**.** **The Reaction axis is the answer — `Snap Shot` fires as they close, before they are adjacent.**

**⚠ And `Close Combat` now has a definition.** **It read *"+1 attack at short range"* with short range undefined.** **Short range is within one increment. The feat is a specialist's answer to the `−4`, and it stacks against it rather than against nothing.**


### ⚠ And the melee-against-ranged bonus did not exist either

**`FEATS-LIBRARY-01`'s `Close Combat` reduces *"the usual +6"* an enemy gets for engaging a ranged fighter in melee.** **Grepped: that `+6` is written nowhere.**

> **A feat that reduces a bonus, and the bonus was never stated.** **Same defect as the range gap and found in the same pass.**

**Stated now, and it is the other half of the point-blank rule:**

    firing a ranged weapon while adjacent to an enemy      −4 attack
    attacking an adjacent enemy who holds a ranged weapon  +2 attack

**⚠ Not `+6`.** **The source's `+10` was cancelled by a `+10` and did nothing; a `+6` on top of the `−4` is a `10`-point swing on one axis, which is outside `SKILL-RESOLUTION-01`'s whole modifier ladder.**

**`+2` and `−4` is a 6-point swing and it is decisive without being absurd.**

**⚠ `Close Combat` is repriced against the real number.** **Its tiers reduce the enemy's bonus from `+2` to `+1` to `0`, rather than from a `+6` that never existed.**


### ⚠ Point blank is 4 metres, not 5, and the increments in squares

**`§9` sets a square at 2 metres and `§587` records that every distance in the corpus lands cleanly on one.**

**⚠ `ATTACKS-04`'s `Point Blank Shot` and two `Spray` tiers use **4 metres** — 2.5 squares (`Sweeping Fire`'s row reads 10 metres, 5 squares, and the row wins: `ATTACKS-04`; MAIN, `PT-2752`, 2026-11-05).** **They do not land cleanly and they are the only distances in the corpus that do not.**

**Corrected to 4 metres — two squares.** **`PT-165`.**

**Which also settles what *point blank* means, because two rules used two definitions:**

    adjacent            1 square    2 m    the −4 firing penalty
    point blank         2 squares   4 m    Point Blank Shot, Spray

> **⚠ Adjacent and point blank are different distances and both were in the corpus unstated.** **Adjacent is *in melee with you*. Point blank is *close enough that they cannot react*.**

**Point Blank measures from where the shot is fired, and the Dexterity loss applies to that attack only** (MAIN, `PT-2752`, 2026-11-07).

**The increments, in squares:**

    pistol   12 squares   no penalty   |  to 24  −2  |  ⚠ ceiling first
    rifle    14 squares   no penalty   |  to 28  −2  |  ⚠ ceiling first

> **⚠⚠ CORRECTED at `PT-1599`.** This table restated `§13.1`'s bands **in the same section that says `§13.1` is the authority and "this section does not restate them"** — and restated them **wrong.** `11` was the RAW `maxattackrange`, not the snapped 24; and `23`/`34` were **halved tier by tier rather than once.** `PT-1589`'s defect, surviving in the corpus rather than in the code.
>
> **⚠ AND THE THIRD RUNG IS UNREACHABLE.** `§:297`'s **24-square ceiling** bites before three increments do for everything but a short-band weapon, where they tie exactly. **The ladder is written as three rungs and is, in squares, two.**

**⚠ 11 and 14 squares against a map that `§551` says is ten to fifteen across.** **One increment covers a typical encounter, which is why the penalty tiers only fire outdoors or across a hangar — and that is correct.**


### ⚠ The bands are `§13.1`'s and always were — `PT-171`

**`PT-166` derived 16 / 24 / 28 from `baseitems.2da` and recorded it as a finding.**

> **⚠ `§13.1` already had those three bands, already snapped, from a previous session.**

**What `PT-166` actually did was bring `EQUIPMENT-01` into line with `§13`** — **worth doing, because `EQUIPMENT-01` carried the raw source values while `§13` carried the snapped ones and neither referenced the other.**

**⚠ `§13.1` is the authority on bands. This section does not restate them.**

**⚠ And check 20 rewrote the *source* column of the table that used to be here**, turning `17 → 16` into `16 → 16`. **A grid-alignment pass cannot tell a live distance from a historical one. Noted in `PT-171`.**

### ⚠ Amended against `baseitems.2da` — `PT-168`

**`PT-163` through `PT-166` were built from `EQUIPMENT-01`'s eight weapon rows because `baseitems.2da` was not in holdings. It is now.**

**`EQUIPMENT-01` was faithful.** **`maxattackrange` carries exactly four values across both games — **17, 23, 25, 28** — and K1 and K2 agree on every weapon.**

**Two things the file has that we did not:**

#### The hard ceiling is 50 metres

    maxrange = 50   on every ranged weapon in the file

**⚠ That is the source's own outer limit and it is not the same number as `maxattackrange`.** **A weapon engages at 23 and cannot reach past 50.**

**Which validates the increment reading rather than replacing it:** **50 is roughly two increments for a pistol and just under two for a rifle.** **Our three-increment ceiling is more generous than the source and the `−2` steps are the price.**

**⚠ Snapped to 48 metres — 24 squares — and stated as the absolute maximum for any ranged attack regardless of increments.**

#### ⚠ And the damage verification passed, against the right game

**Diffed all 24 `EQUIPMENT-01` weapons against both files.** **Against K2, ten disagreed — every one exactly one die step low.**

**Against K1, every weapon matches exactly.**

> **⚠ `EQUIPMENT-01 §105` records the choice and the reason:** *"K1's numbers make a cleaner system. A vibrosword is 2d6, so a K1 lightsaber sits exactly one die step above it. K2's 2d10 is two steps, which widens the gap between a Jedi and everyone else for no reason our port needs."*

**A consistent ten-weapon offset that looks like error and is a decision with its reasoning on file.**

**⚠ Worth stating because the next reader with `k2_baseitems.2da` open will find the same ten and reach for a fix.**

#### Grenades have a throw range and we never had one

    maxattackrange 25   on twelve grenades and the rocket

**⚠ `§53` rules that throwing a grenade is an Attack rather than Gear, and no rule said how far.**

> **Grenade throw range is **24 metres** — twelve squares — and it does not take range increments.** **You can throw it that far or you cannot.**

**A thrown object has an arm behind it rather than a barrel, and the source gives every grenade one value instead of a ladder.**

**⚠ And this is why `PT-166`'s collapse of 25 into 24 was more consequential than it looked.** **25 is the most common `maxattackrange` in the file — thirteen items — and twelve of them are grenades.** **The Blaster Carbine shares a number with the grenades by coincidence, not by design.**


### ⚠ Map size is now a balance lever, and nothing says so — `PT-170`

**Derived. Speed is 10 m — five squares a round. A pistol increment is twelve squares and a rifle's fourteen.**

**`SCENARIOS-01`'s maps are a 5-wide corridor twelve long, and encounters open six squares apart.**

> **⚠ On a map that size the increment ladder never fires. Nothing is ever far enough away.**

**What fires indoors is the point-blank half:**

    −4 firing while adjacent      constantly
    +2 attacking an adjacent
       enemy holding a ranged     constantly
    point blank, 4 m              often
    increment ladder              almost never
    grenade range, 24 m           never limits

**⚠ That is not a defect but it changes what range *is*.** **It is a property of the encounter rather than of the round.**

#### What it means for a GM

**A corridor makes rifles and pistols identical and rewards closing.** **A hangar, a canyon or a landing platform makes the ladder fire and rewards staying back.**

> **⚠ Encounter size is the dial that decides whether a ranged specialist is a specialist.**

**The `Sharpshooter` was built on *one shot, lined up* because outranging was not a thing that happened — `PT-160`.** **It happens on a map fifteen squares across and does not happen on one eight across.**

**⚠ A GM who never builds a room bigger than twelve squares has quietly cut a class.** **Stated here because no gamemaster document exists to state it in.**

**Rough shape, authored:**

    ≤ 8 squares      a corridor. Melee and point blank decide it.
    9–14 squares     a room. Everyone is inside one increment.
    15–24 squares    a hall or a hangar. The −2 tier fires for pistols.
    25+ squares      outdoors. The full ladder fires and the 48 m ceiling matters.

**⚠ Not a rule. A dial with its positions labelled, so a GM turning it knows what they are turning.**

### What this unblocks

**`Master Spotter` — *"within half their weapon's maximum range"* — now resolves: half of one increment.**
**⚠ The `Sharpshooter` can be revisited.** **`PT-160` built it on *one shot, lined up* because outranging was not a thing that happened. It is now.**

**⚠ Still blocked: the `Pirate`'s dogfighting. That is ship rules, not range.**

---

## ⚠ SUPERSEDED — the gap `PT-160` recorded, kept for the record

**`PT-160`. Grepped `ACTION-ECONOMY-01`, `ATTACKS-01` and `ATTACKS-04` for maximum range, range penalties, short and long range. Nothing.**

**The only ranges in the corpus are two numbers on equipment lines — blaster rifle 28 m, blaster pistol 24 m — and nothing consumes them.**

> **⚠ There is no penalty for shooting at distance, no maximum beyond which you cannot, and no benefit to being far away.** **A rifle's 28 metres is a fact about the weapon that changes nothing.**

**Two written rules assume a system that does not exist:**

**`FEATS-LIBRARY-01`'s `Master Spotter`** — *"within half their weapon's maximum range."*
**`Close Combat`** — *"+1 attack at short range"*, with short range undefined.

### ⚠ It has now blocked two classes

**The `Pirate`'s dogfighting has no ship rules — `FINDINGS-27 §3.5`.**
**The `Sharpshooter` cannot be built on *outranging people* because outranging is not a thing that happens.**

**⚠ Both were built on what the archetype has *instead*, and both should be revisited when range exists.**

**Recorded here rather than in a class document, because it is a combat-system gap and the next class to want it will be the third.**

---

## 6.3 What a dying character can do

**⚠ SUPERSEDED BY `PT-559`. `E-2` gave the thresholds as *disabled at 0 wounds, dying from −1 to −9, dead at −10* — that was the TWO-POOL system.** **One pool now: disabled at 0, dying from −1, dead at `−Constitution`, and the negative band does not exist on `Easy`.** **Nothing says what a dying character may do on their turn.**

**Nothing. They lose ⚠ 1 VITALITY per round until stabilised — `PT-559`.** **A Medicine check by an ally stops the bleed.**

**⚠ WHEN THE FIRST POINT GOES — `PT-2752` (MAIN, 2026-10-25, after TEST 204).** The loss is for a round spent dying: a character who was dying when a round began loses 1 at that round's end; a character who falls during a round loses nothing at that round's end and loses the first point at the end of the next. A creature felled by a round's last blow has spent no round dying. *(This refines, and does not overturn, the order approved at `PT-2041`: at a boundary a tick, such as a poison, still lands before the dying countdown is judged, for anyone already dying.)*

---

# 7. Two weapons

> **There is no off-hand swing in this game, and dual-wielding does not add attacks to a chain.**

## 7.1 What holding two weapons does

**Your attacks alternate hands, starting with the primary.**

| Declaration | One weapon | Two weapons *or a double-blade* |
|---|---|---|
| **`Strike`** · **`Shoot`** | 1 | **2** — P O |
| **Flurry · Rapid Fire** *(all tiers)* | **3** | **4** — P O P O |
| **Saber Swarm** *(Ataru, all tiers)* | **4** | **5** — P O P O P |
| **Dual Strike** | 2 | 2 — **P O** |
| **Everything else** — Power, Precision, Position, Control, Support | 1 | **2** — P O |

> **A second weapon adds one attack to any declaration.** **What it does not do is change a Velocity chain's own count** — **Flurry is three swings whether you hold one blade or two; the second weapon adds a fourth.**

**⚠ `PT-9` previously ruled the opposite — that only `Strike` and `Shoot` gained an attack — and said this table would be corrected to match. It was revised the other way instead.**

> **`PT-42` settles it in favour of this table, because it is KOTOR's** — **a second weapon there grants one extra attack whatever you queued, and Power Attack's bonus applies to all of them.**

**`§7.5` is rewritten to agree.**

**A Velocity chain with two weapons or a double-blade swings P O P O** (primary, off, primary, off), each swing with its own weapon's dice (MAIN, `PT-2752`, 2026-11-04). A target that falls stops the rest. *(Was: P P P O.)*

> ### As built — §7.1
>
> Built (TEST 225's finding): the P O P O swing order is now the engine's alternation.

### Velocity does not scale with tier

**Flurry, Rapid Fire, and Saber Swarm grant the same number of attacks at every tier. The tiers reduce the penalty.**

> **This is KOTOR's shape.** **Flurry there gives +1 attack at tier 1, tier 2, and tier 3 alike** — **−4/−2, then −2/−1, then nothing at all.**
>
> **An earlier draft had the tiers grant three, four, and five attacks. That made Power and Precision unplayable**: both apply their bonus to every attack, and one enhanced swing cannot compete with five ordinary ones. **The imbalance was ours, not inherited.**

**And there are no iterative attacks.** **A character with attack bonus +20 still makes one base attack.** **In KOTOR, extra attacks come only from dual-wielding, a Velocity declaration, and Force Speed. Ours matches.**

**Ataru is the exception at four**, and it pays two Force points per use for it.

## 7.2 What it costs

**Every attack that round takes the dual-wield penalty.**

| | Penalty |
|---|---|
| **Two weapons, no feat** | **−4** |
| **Two-Weapon Fighting** | **−3** |
| **Advanced Two-Weapon Fighting** | **−2** |
| **Master Two-Weapon Fighting** | **−1** |

**Never zero** — the principle every attack chain follows.

> **The feat chain is what makes dual-wielding viable.** **At −4 with no feat it is a bad trade; at −1 it is a good one.**

### A balanced off-hand weapon (MAIN, `PT-2752`, 2026-12-18, TEST 305 D2)

**A balanced weapon in the off hand lowers the main hand's penalty by 2, and the off hand's by nothing.** K2's own words: a Small weapon's pane says *"Balanced: +2/+0 vs. two-weapon penalty if used in the off hand"* (dialog.tlk 42145), and each Two-Weapon Fighting feat says *"Use of a "balanced" weapon in the off hand can further reduce the attack penalty by 2/0"* — main hand / off hand (1128, 1134, 1255). **Balanced is `baseitems.2da`'s `weaponsize` 2**: the short sword, the vibroblade, every pistol and the short lightsaber. The main hand's line names it as K2's feedback does: `− dual-wield 4 + small offhand bonus 2`.

**Never zero still holds**: the main hand's penalty with the bonus stops at −1, so it is +1 with Advanced Two-Weapon Fighting and nothing with Master. *(K2's own feats reach 0 and +2 on the main hand; ours stop at −1, as `§7.6`'s table does.)* **A double-bladed weapon gets none**: `§7.6`'s reduced table is its balance.

## 7.2a Off-hand damage adds half Strength — `PT-2727`

**⚠⚠ A weapon in the off hand adds HALF the Strength modifier to damage, rounded down.** **The main hand keeps the whole modifier.** *Owner ruling, 2026-10-03; K2 and d20 both do this — Onjo's Short Lightsaber reads `+1` where his main-hand Lightsaber reads `+3` at Strength 17.*

    main hand      weapon dice + Strength modifier
    off hand       weapon dice + half the Strength modifier, rounded down      (+3 → +1, +2 → +1, +1 → 0, +5 → 2)

- **A penalty is not halved.** A Strength modifier of `−3` is `−3` in either hand — the same reasoning as `§7.4`'s *"a penalty is not multiplied"* (`PT-2338`). *(Stated choice: the ruling says "half the modifier"; softening a weakness in the off hand has no clearer rationale than worsening it in two hands.)*
- **Strength only.** A ranged off-hand weapon still adds its **Dexterity** in full (`EQUIPMENT-01`, `PT-340`).
- **⚠ NOT EXTENDED.**

> ### As built — §7.2a
>
> Built once: `damageTerms(offHand: true)`, so the Equip readout, the strike line and every roll agree. `§7.4` already gives a two-handed weapon `1.5×` Strength (`PT-2222`, `PT-2338`) and is unchanged. No other d20 Strength rule is built by this ruling.

## 7.3 What it buys

**One extra attack on `Strike` and `Shoot`.**

**And two damage profiles** *(the off-hand one adds half Strength — `§7.2a`, `PT-2727`).* **Alternating hands means each attack uses that weapon's dice, its upgrades, and its crystal.** *A vibrosword primary and a short-blade offhand deal different damage on alternating strikes; two lightsabers carry two crystals.*

## 7.4 Two-handed weapons

**A one-handed weapon held in both hands, with an empty off hand, adds **1.5× your Strength modifier** to damage, rounded down** — a wielding choice, not a weapon property (`PT-2222`: *"holding a one-handed weapon in both hands, with an empty off-hand, trading the off-hand attack for `1.5×` Strength to damage"*). **A double-bladed weapon never gets it (`§7.6`), and neither does a custom weapon (`EQUIPMENT-01 §16`).**

**⚠⚠⚠ A PENALTY IS NOT MULTIPLIED — `PT-2338`.** **The grip amplifies a bonus
and leaves a negative modifier at its own value**: a Strength modifier of `−3`
is `−3` on a two-handed swing, not `−4` and not `−5`.

> **⚠⚠ THE SENTENCE ABOVE WAS WRITTEN WITH THE BONUS CASE IN VIEW and was read
> literally against the other one.** *"A two-handed grip making someone's own
> weakness worse by 50% has no clear rationale the way amplifying a strength
> does."* 3.5 multiplies the bonus and is silent on the penalty, and the
> silence was inherited rather than decided.

**⚠ AND IT IS LIVE, NOT HYPOTHETICAL.** `droid-remote` carries `−4 Strength`
and four species carry `−2`, so a bought `11` lands on `9` — the same ordinary
case `abilityModifier`'s own note names.

**⚠⚠ THE THREE READINGS AGREE AT `−1` AND NOWHERE ELSE BELOW IT**, which is
why this needed stating rather than leaving to whoever next read the line:

    modifier −1    truncate −1 · round down −2 · bonus only −1
    modifier −3    truncate −4 · round down −5 · bonus only −3

> **Without this a two-handed vibrosword is strictly worse than two blades** — fewer attacks, no second damage profile, and no compensating benefit. **The 1.5× is 3.5's own answer and RCR inherits it.**

## 7.5 Which declarations get the second attack

**Every declaration except the ones listed below.** **A second weapon adds one attack, appended to whatever your declaration already gives you.**

**Velocity chains keep their own count and gain the extra on top** — **Flurry is three swings, four with two weapons.**

**These do not involve the offhand at all:**

| | Why |
|---|---|
| **Disarming Strike · Disarming Shot** | **An opposed roll, not a volume of blows.** A dual-wielder does not disarm twice. |
| **Sweep Attack · Staggering Shot** | One knockdown, one stagger. |
| **Covering Fire · Guarding Stance** | Neither deals damage. |
| **Parry · Snap Shot · Overwatch** | **Reactions.** They come from the pool, and the pool is not per hand. |
| **Sneak Attack** *(an attack chain, `PT-193`, `PT-198`)* | **The dice attach to the first attack of your declaration, once.** |
| **The Spread chains** — Cleave · Spray · Sarlacc Sweep | **A sweep is one motion.** **Every attack is made with the primary weapon.** |
| **Rancor's Reach · Sustained and Total Overwatch** | Same — **primary only.** |

> **`Sneak Attack` is the one worth stating explicitly.** **3.5 applies sneak damage to every qualifying attack**, which would double it for a dual-wielder. **Ours does not: the dice are the declaration's, once.**

## 7.6 Double-bladed weapons

> **A double-bladed weapon counts as wielding two weapons.** **Alternating hands, the dual-wield penalty applies, and Two-Weapon Fighting reduces it.**

**The source is explicit.** *"A double bladed lightsaber gives you an off-hand attack — for all intents and purposes it acts like dual wielding two sabers, and should be treated the same."* *"Dual bladed weapons count as two weapons and using them gives a penalty to your attack value."*

**A double-bladed weapon alone swings its main end, then its off end, on every declaration that takes the off hand (`§7.5`)**, the player's and a creature's alike, with the −3 / −2 / −1 / −1 above (MAIN, `PT-2752`, 2026-11-03). **Each end adds the whole Strength modifier**: one profile, both ends, and `§7.2a`'s half is for *a weapon in the off hand*, which a double-blade's second end is not. *(Was: the second end never swung; an ordinary attack was one swing.)*

> ### As built — §7.6
>
> Built (MAIN, `PT-2752`, 2026-11-03): the double-blade's two-swing pattern.

### Three differences from carrying two separate weapons

| | Two weapons | Double-bladed |
|---|---|---|
| **Penalty** | −4 / −3 / −2 / −1 | **−3 / −2 / −1 / −1** |
| **Damage** | **Two profiles** — each weapon's own die | **One profile**, both ends |
| **Upgrades** | **Two crystal or upgrade sets** | **One set, applied to every attack** |

**The reduced penalty is the source's own.** **A double-bladed weapon is *balanced*, which in KOTOR lowers the off-hand penalty the way a balanced off-hand weapon does.** **Floored at −1, like everything else.**

> **The trade is breadth against consistency.** *"If you use a double-bladed lightsabre with a particularly good upgrade crystal, its effect applies to all your attacks instead of only to half of them."* **Two sabers give you two crystals and a weaker off-hand; a double gives full damage on both ends and one crystal that always applies.**

### Two knock-on rulings

**No 1.5× Strength.** **§7.4 gives two-handed weapons 1.5× Strength to damage. A double-bladed weapon does not get it** — it is getting a second attack instead. **3.5 rules the same way.**

**Dual Strike uses its one-handed mode.** **Two swings, not one swing with damage rolled twice** — **because a double-blade is two weapons, not one large one.**

### Which weapons

**`weaponwield` 3, excluding polearms.** **Double-bladed sword · double-bladed vibrosword · double lightsaber.** *The Force Pike and quarterstaff are also `weaponwield` 3 and are **reach** weapons, not double weapons — see §15.2.*

---

## 7.7 Riposte

**A riposte is made with the primary weapon.** *The parry was made with it; the counter comes off the same blade.*

## 7.8 One thing worth knowing about Two-Pronged Attack

**Dual-wielding, its two swings are P then O.** **So the automatic critical threat lands on the offhand weapon.**

> **Which means an offhand weapon carrying the better crystal or upgrade is the correct build for that chain.** **Deliberate, and worth stating so nobody discovers it by accident.**

**⚠ And it does not apply to a double-bladed weapon**, since both ends share one upgrade set. **A double-wielder gets the auto-threat on the same weapon they always use** — simpler, and slightly worse.

---

# 8. Flanking

**Flanking exists. It gives +2 to attack rolls.** A shooter flanks too, within half its weapon's range (`§13.2`). ⚠ The ally must be able to strike the target: across a closed corner there is no line and no flank (MAIN, `PT-2752`, 2026-11-06; `§6.2`).

> **⚠ CORRECTED (2026-10-14, MAIN after TEST 179).** This line said *"It is melee only."* `PT-4` (*"Ranged flanking uses the same test. A shooter within half weapon range whose position negates a melee ally's is flanking"*) and `PT-171` (2026-08-24, `§13` *"held"*) are later decisions than this section's text (the 2026-08-22 import), and the later decision wins. One of the pair stands adjacent to the enemy; the other stands on the same line through the enemy, on the far side, within 1 square in melee or within half its weapon's range when it shoots. Grenades still never flank (`§13.3`).

**You flank when you and an ally are adjacent to the same enemy on opposite sides.** **Both of you get the bonus.**

### Why +2 and not advantage

**5e's optional rule grants advantage, and the community consensus is that it is too strong.** *"Advantage effectively conveys the equivalent of +4 to the affected roll. That's a hefty bonus, and maybe too much for flanking."*

**The reported failure is specific:** *"It cheapened all of the features that granted sneak attack, made advantage too common, and lessened impact of AC such that it wasn't worth any opportunity costs anymore."*

> **We have no advantage mechanic — we are d20 with modifiers — so the question does not arise in that form.** **+2 is what 3.5 and Pathfinder use, RCR is d20 3.x-derived, and it is what most tables house-rule 5e back down to.**

### What flanking does not do

> **Flanking does not make a target unaware.**

**`Killer's Instinct` fires on an unaware target — one that cannot see you.** **A flanked enemy sees you perfectly well; it simply cannot watch both of you.**

**And flanking does not enable the `Sneak Attack` chain.** **That chain is gated on Stealth 6 / 12 / 18 (`PT-197`), and its dice land only on a target unaware of you (`§19.5`).**

> **3.5 lets flanking enable a rogue's sneak attack, and that is exactly the coupling the research warns about.** **Our three triggers stay distinct: `from Stealth`, `unaware`, and `has not yet acted`.** **Flanking is a fourth thing and it is worth +2.**

### It does not stack

**Three allies surrounding one enemy still grant +2, not +6.**

### ⚠ Flanking is cheap and that is a known problem

**The research names it:** *"There is no real cost to getting a flank"* — **because moving *around* a target does not provoke an opportunity attack; only moving *away* does.**

**Ours inherits that.** **A character can circle freely once they are in reach.**

**⚠ Worth watching in playtest.** **If flanking turns out to be free +2 every round for every melee character, the fix is to make movement within a threatened area provoke** — which is a real rule change and should not be made pre-emptively.

---

# 9. Initiative and surprise

## Initiative

**d20 + Dexterity modifier, rolled once per encounter. No re-rolls.**

**A tie breaks on the higher total initiative modifier; if still tied, the tied creatures roll again** (RCR, `PT-1422`).

> ### As built — §9 initiative
>
> **`PT-1422` — A TIE BREAKS ON DEXTERITY, THEN ON TAG.** The tag is the app's deterministic tiebreak: permanent, unique, never reassigned (`PT-1331`), replayable. `APP-UI-VISION-01` requires "one shared, objective order, identical on every player's screen."

**⚠ CLOSED. No class modifies initiative. `PT-96`.**

> **`PT-74` answered it by refusing.** ***"A flat initiative bonus is a different feat and every class wants it."***

**The Smuggler's slot is filled by `Quickdraw`, which was written specifically to be the conditional version** — **useless in an ambush, useless at range, useless against something that was always going to attack you.**

**⚠ And the Scout had the better claim on a flat bonus, which is the argument for giving it to nobody.** **Its feature is `Terrain Sense`, built on the saves that actually distinguish it.**

## Surprise

**A surprised character takes no action in round 1.** **No move, no Action, no Bonus, no Gear, and no reactions until their first turn would have ended.**

**Determined by the ambushing side's Stealth against the better of the other side's Awareness or Alertness**, per `SKILL-RESOLUTION-01 §4`.

> **This is 5e's 2014 rule.** **2024 softened it to disadvantage on initiative; ours uses the older, harsher version.**

**⚠ An earlier version said *acts last in the first round and cannot use reactions*. Both halves were inert in play.**

**S6 ran four ambushes and surprise changed nothing in any of them.** **The Smuggler won initiative on his own roll, so acting last cost the patrol nothing.** **And the troopers held no reaction chain, so `ATTACKS-01 §12.7` left them opportunity attacks only — which a ranged ambusher never provokes.**

> **Four printed reaction uses, none spendable, surprised or not.** **A surprise rule whose two effects are "lose a position you were not going to hold" and "lose a reaction you could not spend" is decorative.**

**The stealth attack chains do not duplicate this.** **An earlier draft had *Silenced Shot* cost the target its first turn; that was cut during the replacement pass, and surprise is now a system rule rather than an attack rider.**

---

# 10. Opportunity attacks

**They exist. They are universal. They draw on the reaction pool.**

### Facing (the owner and MAIN, `PT-2752`, 2026-11-11)

**Every creature starts the encounter facing a direction.** The GM sets it when placing the creature, and the default is the map's south. Player characters start facing the way they entered and keep their facing between sessions.

**A creature faces the way it last moved, and turns to face whatever it attacks.** When a conversation starts, the creature speaking and the character it speaks with turn to face each other. A creature that hasn't turned sees all round. Being pushed or knocked down doesn't turn it.

### The watcher rule (the owner and MAIN, `PT-2752`, 2026-11-11, extended 2026-11-13)

**A creature can make a reaction only against a mover it can see at that moment.** That means:

- a clear line of sight without full concealment,
- the mover not in its blind spot,
- the mover not hidden from it,
- the creature not distracted,
- and the mover within its **perception range**.

**Perception range** is the same rule for everyone — player characters and companions included: **10 squares** unless the creature or character has a longer one (the owner, `PT-2752`, 2026-11-13). A reaction also needs its own reach: a pistol's Snap Shot at 23 squares needs both the pistol's range and a perception range of 23 or more.

**A creature that can't see you is unaware of you** (`§19.5`), so a creature attacked from its blind spot is unaware and Sneak Attack applies.

This covers: **opportunity attacks**, **Throw Down's provoked strike** (`ATTACKS-07`), **Snap Shot and Interdiction**, **Overwatch and its tiers**, and **Reflex Fire**. **Parry is unchanged** — it answers a melee attack against you, not movement you see.

**Trigger:** an enemy **leaves your melee reach on foot** while you are **aware of them** (the owner, `PT-2752`, 2026-11-11).
**Line of sight is checked from the square the mover leaves, not the one they reach** (MAIN, `PT-2752`, 2026-11-06). A step that starts across a closed corner provokes nothing (§6.2). A step that ends out of your sight still provokes if you had a line where it started. The declared Inside Reach walk provokes no enemy when the declared strike will follow at the walk's end (MAIN, `PT-2752`, 2026-11-07; `ATTACKS-07`).
**Effect:** one **`Strike`** at no penalty. **No chain applies.**
**Prevented by:** the **Disengage** action, or **not being perceived** by the creature.

**Who threatens (MAIN, 2026-10-14, after TEST 180):** a creature holding a ranged weapon makes no opportunity attacks; one with empty hands threatens with its fists or its natural weapons. *(`§4`'s line: ranged characters do not get opportunity attacks; melee gets zone control and ranged gets range.)*

> **A character with Dexterity +0 and base attack bonus +0 makes none at all.** **That is a Consular, and it reads correctly.**

**Confused creatures (`PT-2442`):** while confused, a creature's former allies treat it as an enemy for opportunity attacks, and it treats them the same way. Opportunity attacks follow the same side-switch as the rest of targeting.

**Because they come from the pool they compete with Parry, Snap Shot, and Overwatch.** **A character who spends reactions swatting runners has none left to turn a blade.** Opportunity attacks are uncapped — the pool limits only how many chain uses (Parry, Snap Shot, Overwatch) a character gets per encounter (`§4`). An opportunity attack does not trigger another reaction (`§4`: no reaction to a reaction).

---

# 11. What remains open

**None of these blocks play.**

| Item | Where it belongs |
|---|---|
| **Which Force powers are marked Bonus** | Force workstream — a per-power pass on `PARTITION-01` |
| **Class initiative modifiers** | Class workstream |
| **Whether `Covering Fire` preserves an ally's cover** | Playtest |
| **Whether Form II's barrier-cutting removes cover** | Playtest |
| **Whether flanking is too cheap** | Playtest — the fix, if needed, is making movement within a threatened area provoke |

---

# 12. Flanking feats

**Five, in `FEATS-LIBRARY-01`.**

| Feat | Availability | Effect |
|---|---|---|
| **Blindside** → Improved → Master | **Universal organic** | Flanking grants **+3 / +4 / +5** instead of +2 |
| **Kill Box** → Improved → Master | **Assassin and Battle droids** | Same numbers |
| **Guarded** | **Universal organic** | **Enemies gain no flanking bonus against you** |
| › **Well Guarded** | **Heavy Armour Proficiency *or* the Resilience form** | **+1 Defence per adjacent enemy beyond the first**, max **+3** |
| ›› **Circle of Blades** | **The Resilience form** | Max **+5**, and **enemies adjacent to you do not grant flanking to each other against your allies** |
| **Spotter** → Improved → Master | **Universal organic** | One adjacent ally counts as flanking with you → all adjacent allies → allies at range within their weapon's range |
| **Guarded Step** | **Universal organic, single tier** | An enemy moving into a flanking position provokes an opportunity attack; **if it hits, their movement ends immediately.** Costs a reaction. |

### Why the Guarded chain gates the way it does

> **A Smuggler can stop being flanked. A Soldier in heavy plate can become harder to surround. Only a Jedi holding Resilience can shut down flanking for the whole party.**

**Soresu is the only form whose identity is *not being beaten*.** **Ferocity runs at Defence −4 rising to −6** — a Juyo duellist holding Circle of Blades would be simultaneously the hardest and easiest person in the room to hit.

**And the two gates on Well Guarded are genuinely alternative paths.** **Armour blocks Force powers**, so a Jedi cannot take the heavy-armour route and a Soldier cannot take the Soresu one. **Each gets there their own way.**

**The benefit is live only while the gate is met.** **A Jedi who switches out of Resilience loses it until they switch back** — which makes the form switch a real tactical decision, exactly as `ATTACKS-06` intends.

### Guarded Step patches a known defect

**Flanking is cheap because circling does not provoke** — only moving *away* does. **`Guarded Step` makes it cost something, for one character.**

> **A feat that fixes a systemic weakness for whoever takes it is a good feat.** **If flanking turns out to be too cheap in playtest, this is the model for the general fix.**

---

# 13. Ranged flanking and weapon range

**Source: `baseitems.2da`, K1 and K2.** *Range values are identical across both games on every weapon row.* `source_system: kotor_game`.

## 13.1 The bands

| Band | `maxattackrange` | Squares | Weapons |
|---|---|---|---|
| **Short** | **16 m** | **8** | Ion Blaster · Sonic Pistol |
| **Medium** | **24 m** | **12** | Blaster Pistol · Heavy Blaster · Hold-Out Blaster · Disruptor Pistol |
| | **24 m** | **12** | Blaster Carbine |
| **Long** | **28 m** | **14** | Blaster Rifle · Ion Rifle · Bowcaster · Disruptor Rifle · Sonic Rifle · Repeating Blaster · Heavy Repeating Blaster |

## 13.2 A ranged attacker flanks within **half** their weapon's range

| Band | Flanking reach | Squares *(2 m)* |
|---|---|---|
| **Short** | **8 m** | **4** |
| **Medium** | **12 m** | **6** |
| **Carbine** | **12 m** | **6** |
| **Long** | **14 m** | **7** |

> **Full range does not gate anything.** **28 m is fourteen squares, and a typical encounter map is ten to fifteen across** — a rifle user would flank from almost anywhere, and the rule would be decorative.
>
> **`prefattackdist` is 20 for every direct-fire weapon**, so the source's own preferred engagement distance does not distinguish them either.

**Half range gives four to seven squares.** **A real positioning constraint that still makes a rifle better at it than a hold-out blaster** — and it means a pistol user has to close to within four squares to flank at all.

**You may still shoot at full range. You simply do not flank beyond half.**

## 13.3 Grenades do not flank

**`maxattackrange` 24 m, but `maxrange` — actual projectile travel — is 10 m, and `prefattackdist` is 0.5.**

> **The engine walks the thrower to near-melee before lobbing.** **A grenade is an area weapon with no angle**, and flanking is about angle. **No grenade or thrown explosive grants or benefits from flanking.**

## 13.4 Two findings for other workstreams

**The Wrist Launcher has no `maxattackrange` at all.** **It is a launcher slot, not a fireable weapon** — the Rocket, its ammunition, carries 24 m attack range and 20 m travel. **Relevant when the Bounty Hunter class is built**, since `Weapon Proficiency: Wrist-Mounted` is assigned there.

**`weaponwield` distinguishes one-handed from two-handed at the data level.** **4 = one hand *(all pistols)*, 5 = two hands *(all rifles)*, 6 = special *(repeating blasters)*.** **`weaponsize` 2 = Small, 4 = Large.**

> **This settles which weapons can be dual-wielded without a separate ruling.** **`weaponwield` 1, 2, and 4 are one-handed and may be paired. 3, 5, and 6 are two-handed and may not.** **Two pistols yes; two rifles no; two vibroblades yes; two Force Pikes no.**
>
> **⚠ A MIX OF RANGED AND MELEE IS NOT A PAIR — `PT-2731` item 2, read in K2.** **One-handed does not mean pairable with every other one-handed weapon: K2 refuses a pistol (`weaponwield` 4) beside a one-handed blade (1 or 2), in either order, with the box *"You cannot equip this weapon while an incompatible weapon is equipped in your other hand."* The combination is refused. Two of a kind pair; an empty other hand blocks nothing.**

**And `weaponwield` 6 is resolved: it is the heavy autofire category, exactly two items in both games.**

> **In K1 it gated `WEAPON_PROF_HEAVY_WEAPONS`, feat row 42. In K2 that feat was cut — `XXXX_WEAPON_PROF_HEAVY_WEAPONS` — and heavy weapons folded under rifle proficiency.**
>
> **We reinstated it.** **`Weapon Proficiency: Assault Cannons` → Focus → Specialization in `FEATS-LIBRARY-01` is K1's heavy-weapon ladder restored**, and **`weaponwield` 6 is what it gates.**

### Double-bladed weapons — see §7.8

**They are `weaponwield` 3, so they cannot be paired with anything — but they function as two weapons.** **Confirmed against the source and ruled.**

---

# 14. Distances already in the corpus

**Every one was written in metres and lands cleanly on a 2-metre square.**

| Rule | Metres | Squares | Where |
|---|---|---|---|
| **Movement, Medium creature** | 10 | **5** | species records |
| **Melee reach** | 2 | **1** | — |
| **Point Blank Shot band** | 4 | **2** | `ATTACKS-04` — `PT-165` |
| **Guarding Stance radius** | ~~3~~ 4 | **2** | `ATTACKS-05` *(MAIN, `PT-2752`, 2026-11-07, under `PT-165`; row change for Coder)* |
| **Bulwark radius** | ~~5~~ 4 | **2** | `ATTACKS-05` *(MAIN, `PT-2752`, 2026-11-07, under `PT-165`; row change for Coder)* |
| **Reflex Fire — ally protected** | ~~5~~ 4 | **2** | `ATTACKS-04` *(MAIN, `PT-2752`, 2026-11-07, under `PT-165`; row change for Coder)* |
| **Suppressing Fire radius** | ~~5~~ 4 | **2** | `ATTACKS-04` *(MAIN, `PT-2752`, 2026-11-07, under `PT-165`; row change for Coder)* |
| **Covering Barrage radius** | 10 | **5** | `ATTACKS-04` |
| **Lockdown splash** | ~~3~~ 4 | **2** | `ATTACKS-04` *(MAIN, `PT-2752`, 2026-11-07, under `PT-165`; row change for Coder)* |
| **Draw Closer pull** | 10 | **5** | `ATTACKS-06` |
| **Draw Closer push** | 4 | **2** | `ATTACKS-06` *(corrected at `PT-2752`: the push is Draw Closer's, at the document's 4 metres; Pushing Slash inherits it)* |
| **Disarmed weapon lands within** | ~~3~~ 4 | **2** | `ATTACKS-05` *(MAIN, `PT-2752`, 2026-11-07, under `PT-165`; row change for Coder)* |
| **Grenade travel** | 10 | **5** | `baseitems.2da` |

> ~~⚠ Several land on an odd metre and straddle two squares.~~ **Settled: all snap to 4 m — 2 squares** (`PT-165`; MAIN, `PT-2752`, 2026-11-07). Six rows (Guarding Stance, Bulwark, Reflex Fire, Suppressing Fire, Lockdown splash, Disarmed weapon) go from 3 or 5 to 4. *(Row changes for Coder.)*

---

# 15. Reach weapons

**A reach weapon threatens 2 squares — 4 metres. An ordinary weapon threatens 1.**

> **At 2-metre squares, one square is already a long lunge for a vibroblade.** **A Force pike is a polearm and should reach further than a sword.**

## 15.1 What reach changes

**You may attack a target 2 squares away** without moving.

**You threaten a larger area for opportunity attacks.** **An enemy leaving *either* square provokes** — which is the real value, and it is why reach weapons are a positioning tool rather than a damage one.

**You still do not flank at 2 squares.** **§8 requires adjacency whatever your reach** — a pike user standing back does not make the target turn its head.

**⚠ And nothing covers the classic reach drawback.** **In 3.5 a reach weapon cannot attack an adjacent target**, which is what balances the threatened area. **Ours does not import that** — worth watching in playtest, because without it a pike is strictly better than a sword.

## 15.2 Which weapons have reach — authored, because the data has none

> **`baseitems.2da` carries no reach column in either game.** *Searched all 62 headers: no `reach`, `threat`, `threatrange`, or `meleedist`.* **Every melee weapon has identical geometry — a Stun Baton and a Force Pike have the same engagement values.**

**Reach is not a data-layer concept in KOTOR.** **It is entirely ours to author, and `weaponwield` is the closest proxy the source offers.**

### `weaponwield`, decoded

| Value | Meaning | Members |
|---|---|---|
| *(empty)* | Thrown or deployed | All grenades · Wrist Launcher · Rocket |
| **1** | One-handed, Tiny | **Stun Baton only** |
| **2** | One-handed, standard | Swords · vibroblades · **lightsaber · short lightsaber** |
| **3** | **Two-handed staff or double** | **Quarterstaffs · Force Pike · double-bladed weapons · double lightsaber** |
| **4** | One-handed ranged | All six blaster pistols |
| **5** | Two-handed ranged | All rifles · bowcaster · carbine |
| **6** | **Two-handed ranged, heavy autofire** | **Repeating Blaster · Heavy Repeating Blaster only** |

### The ruling

**Reach belongs to polearms, not to everything in `weaponwield` 3.**

| Reach — threatens 2 squares | No reach |
|---|---|
| **Force Pike** · **Quarterstaff** | Everything else, including **all double-bladed weapons and the double lightsaber** |

> **`weaponwield` 3 conflates two different things.** **A Force Pike is a polearm; a double-bladed lightsaber is two blades on one shaft.** **The first reaches further. The second reaches exactly as far as a normal blade and simply has two of them.**

**No lightsaber has reach, whatever its configuration.** **Giving Jedi a larger threatened area on top of the lightsaber roster would compound.**

---

# 16. Resolution order

**When one declaration produces several attacks, resolve them one at a time.**

> **Roll the attack. If it hits, roll its damage. Then move to the next attack.**

**Do not roll every attack first and then every damage.** **Multi-die damage is rolled together** — 2d6 is two dice at once, not two separate rolls.

### Why the order is a rule and not a preference

**Korr declares Barrage: five strikes, each doing 2d6 + 4 on a hit.**

**Resolving attack-by-attack and resolving in batches produce the same *expected* outcome and different *actual* ones**, because they consume randomness in a different order.

> **At a table with physical dice that does not matter.** **In a seeded engine, in a replay, or when two GMs run the same encounter, it decides the result.**

**`ENGINE-SHAPES-01` makes the engine event-sourced with seeded RNG.** **A replay that resolves in a different order than the original produces a different fight from the same seed.** **This rule is what makes the seed mean something.**

### Order within a round

**Attack rolls, saves, opposed rolls, and skill checks all draw d20.** **They resolve in the order they arise, and initiative order breaks simultaneity.**

**AN OPPOSED ROLL: A TIE GOES TO THE DEFENDER (MAIN, `PT-2752`, 2026-11-04).** **One rule for every opposed roll.**

**Each die type draws independently.** *A character wielding a vibrosword and a blaster in the same round draws d6 for one and d8 for the other; the two do not interleave.*

---

# 17. What remains open

**None of these blocks a playtest.**

| Item | Where it belongs |
|---|---|
| **How odd-metre radii round** — 4 m and 4 m on a 2 m square | **A ruling. §14.** |
| **Whether reach weapons can attack adjacent targets** | Playtest — 3.5 says no, we did not import it |
| **Whether flanking is too cheap** | Playtest |
| **Which Force powers are marked Bonus** | Force workstream |
| **Class initiative modifiers** | Class workstream |

**And three that block one:**

| Blocker | Needs |
|---|---|
| **Weapon damage dice and type** | **`baseitems.2da`** |
| **Armour Defence bonus and maximum Dexterity** | **`baseitems.2da`** |
| **Ability score generation** | **A ruling.** *RCR uses 4d6-drop-lowest; KOTOR uses point buy.* |

**Everything else is written.** **`CLASS-TABLES-BASE` covers Soldier, Scout, and Smuggler; `CLASS-TABLES-JEDI` covers the three Jedi classes.** **Machinist needs `k2_classes.2da`.**

---

# 18. Two acquisition rulings

**Both surfaced from playtest reports and neither was stated anywhere.**

## 18.1 Grants do not consume picks

**`ATTACKS-01 §11.6` says class grants sit on top of attack picks. The same holds for feats.**

> **⚠ A class no longer grants attacks — `PT-89` replaced them with four credits the player spends.** **What remains free: a racial feat, a class-granted feat, and the four credits themselves.**

> **A racial feat, a class-granted feat, and a class-granted attack are all free. None spends a pick.**

**So `Blaster Integration` and `Environmental Sealing` on an Astromech cost nothing. Neither does `Killer's Instinct` on a Smuggler.**

## 18.2 Weapon and armour proficiency

**Every class is proficient with the weapons and armour its concept requires, granted free at 1st level.**

> **Nothing in the corpus said so, and the consequence was absurd: no pregen carried a proficiency, so Korr could not legally draw his own vibrosword.**

| Class | **Recommended opening** — `PT-89` |
|---|---|
| **Soldier** | All weapons · Light, Medium, and Heavy armour |
| **Scout** | Blasters, blaster rifles, melee weapons · Light and Medium armour |
| **Smuggler** | Blasters, melee weapons · Light armour |
| **Machinist** | Blasters, melee weapons · Light armour |
| **Jedi Guardian · Sith Warrior** | Lightsabers, blasters, melee weapons · **light and medium armour** |
| **Jedi Sentinel · Jedi Consular · Sith Assassin · Sith Inquisitor** | Lightsabers, blasters, melee weapons · **light armour** |
| **Bounty Hunter** | **All weapons · light and medium armour** — **⚠ Row added; the table had nine rows for ten classes. `PT-107`** |
| **Marksman** | Blasters, blaster rifles · light and medium armour |
| **Engineer** | Blasters · light armour |

**A character may still buy proficiency in anything their class does not grant** — that is what the ladders in `FEATS-LIBRARY-01` are for.

> **⚠ REVERSED by owner ruling. `PT-144`.** **Force classes are granted armour: the two `Combat`-rate ones — Jedi Guardian and Sith Warrior — take light and medium; the other four take light.**

**⚠ This touches a stated rule rather than a gap.** **`EQUIPMENT-01 §5.2` records that armour blocks Force powers and that robes have no Dexterity cap.** **That rule is unchanged — what changes is that a Force character is now *proficient* with armour and may make the trade knowingly.**

**Proficiency is permission, not obligation.** **A Guardian in medium plate still cannot use Force powers while wearing it; the difference is that they no longer have to spend a feat to find that out.**

**⚠ And it makes `PT-128`'s unresolved grant moot.** **`sas`, `sma` and `jwa` carried `Armour Proficiency: Light` and `sld`, `jma` and `jwm` did not — a split that stratified by nothing.** **Every Force class now has it.**

---

# 19. Conditions

**`RULES-01-v2 §7` governs; this section summarises for play reference.**

**Each of these was defined inside whichever entry first needed it, then referenced by four or five others as though it were general.** **This is the general definition. Where an entry scales one of them, it says so in its own text.**

## 19.1 Stunned

> **A stunned character loses their Action, their Bonus and their Gear, and keeps their Move.** *(Corrected 2026-10-26: this read "loses their full turn — no Action, no Bonus, no Gear, no movement", against `RULES-01-v2 §7`. The owner ruled for `PT-2167` under `PT-2752`: the Move is kept, so a stunned creature can still get out of the way.)*
>
> **They may not use reactions while stunned.**
>
> **And attacks against them ignore their Dexterity bonus to Defence.**

**A fresh stun on an already-stunned target refreshes it. The count restarts from the newest hit.**

**A stunned character does not lose a readied action already declared.**

**Being easier to hit is KOTOR's own behaviour** and it is what makes a stun worth its save DC. **It is also the difference between stunned and surprised.**

### A saved stun becomes Slowed

> **A successful save against a stun does not negate it. The target is Slowed for the same duration instead.**

**This is the source's own rule and it is stated on every stun power it has.** **`Force Stun`: *"A successful Fortitude save… means the target is slowed for the duration instead of stunned."*** **`Force Stasis` and `Force Stasis Field` say the same.**

**It applies to every stun in the system** — **Force powers, `Critical Strike`, `Precise Shot`, and anything added later.**

> **A stun is never wasted. You either lose your turns or you get slow.**

**And the interaction with `§19.3` is the reason to have it.** **A Slowed enemy's `Jedi Hunter` range halves, so an enemy who saves against a stun aimed at protecting your Jedi still stops chasing her.** **The power redirects him either way.**

### Durations

| Source | Seconds | **Rounds** |
|---|---|---|
| **`Critical Strike` · `Precise Shot`** — weapon riders | — | **1** |
| **`Force Push`** | 3 | **1** |
| **`Force Wave`** | 6 | **2** |
| **`Force Stun`** | 9 | **3** |
| **`Force Stasis`** · `Stun Droid` · `Disable Droid` · `Destroy Droid` | 12 | **4** |

**Converted at `PT-24`'s rate — printed seconds divided by 3.**

**The weapon riders stay at one round deliberately.** **A rider on an attack should not match a power that costs an Action and Force points.**

## 19.2 Surprised

> **A surprised character takes no action in the first round at all**, and **may not use reactions until their first turn would have ended.**
>
> **They are not easier to hit.**

**The reactions clause is the point of the condition.** **You were surprised because you failed to react.**

**But surprise is a failure of attention, not of balance.** **A surprised soldier still has his shield up and his feet under him — he simply has not started shooting yet.** **`Sneak Attack` is what rewards attacking someone who cannot see you, and it is a separate condition.**

## 19.3 Slowed

**Source: `FORCE-POWERS-01`, `Force Slow`.** *"The victim suffers a −2 penalty to Defense, Reflex saves, and attack rolls."* **Duration 30 seconds — 10 rounds under `PT-24`.**

> **−2 to Defence, Reflex saves, and attack rolls.**
> **Movement is halved, rounded down.**
> **And because `TARGETING-01`'s middle proximity band is *your own movement*, that band halves with it.**

**The last clause is ours and it is the interesting one.**

**A slowed trooper who cannot close on the Jedi stops trying.** **He deals with whoever is actually in front of him** — **which is what a soldier who has just realised he is too slow to reach the swordsman would do.**

> **No clause and no cross-reference.** **The band is his movement, so halving one halves the other.**

> **So `Force Slow` becomes a targeting tool as well as a debuff.** **Cast on the enemies converging on your Jedi, it sends them back to the rest of the party.**

**And it gives a Consular something to do that is not damage** — **which the playtest found she badly needed.**

## 19.5 Unaware

> **A character is unaware of you if they cannot perceive you.**
>
> **You are Hidden from them** — a successful Stealth check, and you have not revealed yourself.
> **You are in their blind spot** — a creature with a blind spot (e.g. the Sith Trooper's 120°) does not perceive what is behind it (`PT-2246`–`PT-2248`, `PT-2455`).
> **They are Stunned.**
> **They are Paralysed** — anything that applies `paralysed`, K2's *"otherwise immobilized"*. *Owner, 2026-10-29 (`PT-2752`).*
> **They are blinded or otherwise cannot see.**
>
> **A Precognition holder is never unaware** (`FEATS-LIBRARY-01`).

**There is no separate rear-attack bonus** (the owner, `PT-2752`, 2026-11-11). Attacking from a creature's blind spot grants unaware status — Sneak Attack's extra dice — not an additional attack or damage bonus beyond that. Jedi Defense has no front arc.

> **⚠⚠ THE EXTRA DICE ARE NOT MULTIPLIED ON A CRITICAL** — MAIN, 2026-10-29 (`PT-2752`): precision damage, as in K2 (*"The extra damage is
> not multiplied in the case of a critical hit"*, `feat.2da` row 60) and the d20 rule. **Killer's Instinct, Sneak Attack and Stealthy Shot all
> add their dice once.**

> ### As built — §19.5
>
> Lodestar's `unawareOf` is the one reader and `DamageRider` the unmultiplied dice.

**Attacking reveals you**, so it fires once per approach unless you hide again.

**Attacks against an unaware character ignore their Dexterity bonus to Defence.**

### What is deliberately not unaware

**Surprised. Prone. Slowed. Flanked. A target that has simply not acted yet.**

> **That last one was `Quick Attack`'s condition until `PT-333` moved it from timing to position.** *(~~and always was~~ superseded; MAIN, `PT-2752`, 2026-11-06.)*

**And surprised stays out on purpose.** **`§19.2` says a surprised character is not easier to hit** — **if surprise made you unaware it would strip Dexterity and quietly reverse that.** **A surprised soldier still has his feet under him; he has not started shooting yet.**

**⚠ ~~Facing is not a criterion.~~ SUPERSEDED IN PART (the owner and MAIN, `PT-2752`, 2026-11-11): since `PT-2246`–`PT-2248` and `PT-2455`, a creature has a facing and may have a blind spot (e.g. the Sith Trooper's 120°), which the perception system reads — a creature doesn't notice what's in its blind spot.** What still holds from `PT-2`: **there is no rear-attack bonus, and no front arc on Jedi Defense.** Attacking from a creature's blind spot works through perception: the creature is unaware, so Sneak Attack applies (`§19.5`). **An earlier version of `Killer's Instinct` said *"you are in Stealth, behind it, or it is blinded"* — the middle clause is now reachable through the blind spot.**

### The same test runs in reverse

**A character unaware of you cannot see what you are holding or casting.**

> **So a Stunned trooper does not trigger `Jedi Hunter`, and neither does one you are Hidden from.** **`TARGETING-01 §3.1`.**

**One definition serves the stealth feats and the targeting rules, which is the point of defining it centrally.**

## 19.4 Prone

**Five documents referenced it. One defined it, for itself.**

> ~~**A prone character takes +2 damage from melee attacks, and standing costs half their movement.**~~

**⚠ SUPERSEDED ON BOTH POINTS (MAIN, `PT-2752`, 2026-11-04): standing costs the Action, and prone carries no number of its own (`RULES-01-v2`:525, `PT-2366`). `Sweep Attack`'s +2/+4/+6 are that chain's own (`ATTACKS-05`).**

**Nothing else.** **No Defence penalty, no attack penalty.** **A prone rifleman shoots from the floor at full effect** — **which is correct, and it is why knockback against a shooter is worth little.**

~~**`Sweep Attack`'s chain now reads as a scaling of a general condition** rather than a private rule: **its tiers raise the save DC and add its own riders on top of this.**~~ **⚠ Corrected (MAIN, `PT-2752`, 2026-11-04): the rows win. `Sweep Attack` resolves on an opposed attack roll, not a save (`ATTACKS-05`); its tiers raise that roll, +3 and +6.**

## Knockback is 3 squares, not 2

~~**Base speed is 10 metres — 5 squares.** **Standing costs half of that, rounded up under `§14`: 3.**~~ ⚠ Superseded (§19.4, MAIN, `PT-2752`, 2026-11-04): standing now costs the Action, not half movement.

~~| Pushed | Movement left after standing | Squares to re-close | Result |~~
~~|---|---|---|---|~~
~~| **2** | 2 | 2 | **re-closes and attacks** |~~
~~| **3** | 2 | 3 | **turn denied** |~~

*(Table superseded: its columns rest on the half-movement standing cost.)*

**A knockback that also knocks prone** (Power Attack's Reflex save, `ATTACKS-05`): the target stands at the cost of its Action (§19.4). **A knockback that does not knock prone** (Hammer Blow, Haymaker — `ATTACKS-07`): it costs the target nothing beyond the move.

**`Force Push` pushes 2 squares (4 metres), one fewer than this knockback, and in S4 it still denied the Dark Jedi two full turns.** *(Reason line corrected at `PT-2752`: it said three squares "matches" Force Push; the 3 stands.)* **It was the only Force power either Jedi cast in twenty rounds, and the movement denial is why.**

**⚠ Applies to melee enemies only, and that is a narrow buff by design** — **thirty-one enemy combatants across seven scenarios and three of them were melee.** **Being pushed three squares does not break a rifleman's line of sight or exceed his range.**

---

---

---

# 20. Who an enemy attacks

> **`TARGETING-01` governs.** **Two gates — reach, sight, and whether they are still standing — then a score.**

**This section previously carried a complete scoring model of its own.** **`TARGETING-01` was later written as a ladder, independently, by someone who did not know this existed.** **The two contradicted each other on the sign of persistence and both were live.**

**They are now one document.** **The scoring table and its load-bearing −3 came from here; `Jedi Hunter`, the duellist preference, and the visibility test came from the ladder and became modifiers.**

**⚠ Recorded rather than quietly deleted.** **`TARGETING-01 §7` holds the full comparison, because the failure mode — building the same system twice and shipping both — is one the gate cannot catch.**

---

# 21. Piloting in bad conditions

**Storms, ash, ion interference, heavy weather, and anything else that makes a vehicle harder to read.**

> **−4 on Pilot checks made in bad conditions.**

**The GM calls when conditions are bad.** **It is one number rather than a scale, because a table does not need a weather system.**

**⚠ `Nikto, Pale` ignore it entirely.** **`Weather Sense` — they read weather the way other species read a room.**
