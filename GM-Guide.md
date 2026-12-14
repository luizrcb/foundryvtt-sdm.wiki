# Referee (GM) Guide

The Referee tools live in the **Token Controls** (the first group of the left toolbar, the one with the person icon). Four tools are only visible to the Referee; **Dice Oracles** is available to everyone.

| Tool | Icon | Who |
|---|---|---|
| [Give Hero Dice](#give-hero-dice) | d6 | Referee |
| [Give/Take Cash](#givetake-cash) | € | Referee |
| [Give Experience](#give-experience) | double arrow up | Referee |
| [Group Check](#group-check) | people carrying a box | Referee (players roll in it) |
| [Dice Oracles](#dice-oracles) | dice | Everyone |

All of them post a summary to the chat so the table can see what changed.

Other Referee helpers:

- **Actors tab → Create Random Character / Create Random NPC** buttons, at the top of the Actors directory.
- **Caravan tools** – see [Caravan](Caravan).
- **[Experience, levels and upgrades](#experience-levels-and-upgrades)**, **[Animated items](#animated-items)**, **[Auras](#auras)** and **[Areas](#areas)** – see below.
- **[A weapon and its bearer](#a-weapon-and-its-bearer)** and **[After death](#after-death)** – two characters for one path, and going on after dying.
- **[The WTF tab](#the-wtf-tab)** in the sidebar: time, weather, the Referee's buttons and tools in one place.
- **[Import content](#import-content)** (WTF tab): book text pasted in, items, powers, traits and creatures out.
- **Clickable rewards** in journals with [Text Enrichers](Text-Enrichers) (`[[give 2 hero_dice]]`, `[[award 100xp 50cash]]`…).

> 💡 Players' features act on **their assigned character first, then their selected token**. Make sure each player has a character assigned (Game Settings → Users, or see [Player Guide → Set your main character](Player-Guide#1-set-your-main-character)). As Referee you usually have no assigned character, so **select the token** before using a chat button or enricher.

---

## The WTF tab

The **WTF** tab in the sidebar (the WTF logo, before Settings) gathers the system's buttons. The Referee sees all of them; players only the ones they can use.

- **Time** (Referee) — **New day** moves world time one day forward: day counters reset, and doses and timed effects count the day. **New week** moves it a week and everyone (characters and NPCs) rests. **New session** resets the counters that reset each session and gives every player character 1 hero die. Each asks first.
- **Weather** (Referee, optional) — with **Gambit's FXMaster** active, a dropdown sets FXMaster's weather on the scene you're viewing (rain, fog, blizzard, ashfall…; *Clear* removes it). It is hidden while **Calendaria** is active, since Calendaria (with the WTF companion module) keeps the weather, and can be turned off in [FXMaster looks](#fxmaster).
- **Referee** — Give Hero Dice, Give/Take Cash, Give Experience, Group Check, [Import content](#import-content).
- **Tools** — **Draw an area** (players too, when *Can draw areas* is on) and **Dice Oracles** (everyone).

---

## Import content

**Import content** (WTF tab, Referee) turns text copied from the books into world items and actors.

1. Pick what the text is: weapon, armor, ward, gear, consumable, implant, starting kit, power, trait, burden, ride (mount or vehicle), mount, vehicle, creature, or creatures in text (`violet detectives (L2, educated)`). A pasted table that names its kind ("→ Weapons: VLG p68") picks it for you.
2. Choose **one** or **many** (a whole table) and the world folder they go to (new or existing).
3. Paste and **Read**. The preview lists each row with what was read (damage, range, armor, size, cost, features…) and a ⚠ for what to check (a guessed name, a local price, no cost). Rename rows, untick the ones you don't want, and switch a row's kind (a ward in an armor table, a mount in a ride table).
4. **Create**.

It reads both layouts of the books — stats at the end of the row (Our Golden Age, Vastlands) and stats right after the name (UVG 2E) — copied flowing or in columns, several tables pasted together (even on one line) and rows whose number was lost. Local prices (₧, albs, mlbs) use their euro price.

| Kind | What it reads |
|---|---|
| Weapons | Damage (`*` explodes: `x` in Foundry; versatile `1d6/1d8`), range, size, features, damage type (from the features, what it is — "sonic blaster" — or the text), triggers ("stuns on natural 20", "save or …"), boosts ("spend 1 life to deal +1d6"), *Damage against* creature tags ("double damage to fairies and cats": `fairy`, `cat` — tags are always singular), [melee mode](#melee-mode) ("works as a club (1d8) in melee"), oldtech and fantascience from the text |
| Armor and wards | Value and type (a 2E shield is light armor), powered, cumbersome, golem armor, abbreviations (`Ar +2`, `wrd +4`), resistances ("electrical immunity", "resist energy attacks"), conditions it keeps off its bearer ("prevents blindness") |
| Gear | Size, restricted ("illegal"), area, glowing, a Use that costs life and keeps the item ("spend 1 life and 5 minutes to…"), quantity ("sold in packs of 10"); rows that heal or cure become consumables |
| Consumables | Life and abilities (a choice when it restores both), cures, overdose, duration, doses as charges ("contains 3.75 cups": 3), who it is for ("feeds a vampire": *Targets* `vampire`; "not for constructs": *Except*) |
| Starting kits | A kit of 1 stone with 10 packed items per sack the book gives |
| Implants | Augments; one with damage is also a weapon |
| Rides | Level, capacity, speed, supply, weekly cost; mount or vehicle by its words and supply (grazing, necromancy, pulled by animals), cart and sled, golem, solar, sentient, flying, water, all-terrain |
| Powers, traits, creatures | 1E and 2E powers; trait bonuses as effects, paid uses and once-per counters; creature stat blocks with their special abilities as traits |

What it can't tell stays in the description (flavor, conditional bonuses, life an item holds). Check the ⚠ rows before creating.

---

## Give Hero Dice

Manage Hero Dice (and Blood or Tourist Dice) for several characters at once.

1. Click **Give Hero Dice**.
2. Tick the characters (all characters in the world are listed; *Select all characters* toggles them all).
3. Choose the resource: **Hero Dice**, **Blood Dice** or **Tourist Dice**.
4. Click one of the buttons:
   - **Set to 0** – empty the pool;
   - **+1 Die** / **−1 Die** – add or remove one die (never below 0 or above the maximum);
   - **Set to Max** – refill to each character's maximum.

A chat message lists the before → after values for each character.

---

## Give/Take Cash

Give or charge money to characters **and caravans**.

1. Click **Give/Take Cash**.
2. Tick the targets (characters and caravans are listed; *Select all characters* ticks every character).
3. Enter the **Amount**.
4. Optional: **Split Total Evenly** – the amount is divided between the targets (remainders go to the first ones). Without it, **each** target gets the full amount.
5. Click **Give Money** or **Charge Money**.

How cash is stored: as **cash items** in the inventory (gear with unit *cash*), in stacks of up to **2,500** each. Giving money fills existing stacks first and creates new ones as needed; charging removes from the stacks and deletes empty ones. If a target does not have enough money, it is skipped and a warning is shown.

The name and image of new cash items come from the world settings (*currency name* and *currency image*).

---

## Give Experience

Distribute experience to characters.

1. Click **Give Experience**.
2. Tick the characters (all are ticked by default).
3. Enter **XP to Give** and click **Distribute XP**.

The XP is added to each character's **Player XP** field. A chat message lists the before → after values. Players then spend it with **Invest XP** (see [Player Guide → Experience and leveling up](Player-Guide#9-experience-and-leveling-up)).

---

## Group Check

Run one roll for the whole party and collect the results in a single window. Players see the same window and roll their own characters.

**Setting up (Referee):**

1. Click **Group Check**.
2. Choose the **roll type**:
   - **Ability** – pick the ability;
   - **Saving throw** – default target 13;
   - **Custom** – any formula;
   - **Table** – pick a roll table from the world or the compendiums.
3. Set the **target number** (DC), the **modifier**, the **roll mode** and an optional **description** ("what is this roll about").
4. **Hide Target Number** (eye toggle) – players do not see the DC.
5. Tick the **characters** that take part (**Select All / Unselect All** help) and click **Request Check**. The players are notified and the window opens for them. **Notify Players** sends the notification again.

**During the check:**

- Each player clicks **Roll** for their own character (owners only). The Referee can roll for anyone.
- **Re-roll** (Referee) rolls a character again.
- **HERO** button next to a result – spend Hero Dice on it once (owners or Referee). Not available for table rolls.
- **Make Easier / Make Harder** lower or raise the DC by 2 at any time.
- **Force All** rolls every character that has not rolled yet.

**Outcome per character** (when a DC is set):

| Result | Outcome |
|---|---|
| total **above** the DC | Success (SAVE) |
| total **equal** to the DC | Sacrifice (SACRIFICE) |
| total **below** the DC | Failure (DOOM) |

When everyone has rolled, **Post Results** sends the summary to the chat. **Reset** (asks for confirmation) clears the check and closes the players' windows. The world setting *Show Individual Rolls* controls whether each roll is shown.

---

## Dice Oracles

Ask the dice a yes/no or "how does it go?" question. Available to **everyone** from the Token Controls.

1. Click **Dice Oracles**.
2. Type the **question** (optional; it appears in the chat card).
3. Pick the oracle:

| Oracle | Dice | Use |
|---|---|---|
| **Quick d6** | 1d6 | fast yes/no: 1 exceptional no, 2–3 no, 4–5 yes, 6 exceptional yes |
| **Bell Curve 2d6** | 2d6 | most answers are mild; 7 is mixed |
| **d10 Oracle** | 1d10 | yes/no with unusual twists; 5–6 mixed |
| **2d10 Fate** | 2d10 | shades of no and yes around a mixed 11 |
| **2d12 Order & Chaos** | yellow d12 − teal d12 | order vs chaos, from −11 to +11, with a grade |
| **Skilled d20** | 1d20 | when a character's skill matters: put the ability or skill in the modifier. A bare roll is harsh (15% *Nay and woe*, 5% *Yea and more*); skill makes it safer and great results likelier |

4. Optional: **modifier** and **roll mode** (normal, advantage = roll twice and keep the highest, disadvantage = keep the lowest).
5. Roll. The chat card shows the dice and the **answer** as its heading (yes, no, mixed…), with how likely it was below it. On every oracle **higher is better**. Results above or below the table are clamped to its first/last entry (the card says so). An oracle's card has no damage buttons.

The last oracle you used is remembered for next time.

---

## Experience, levels and upgrades

- **Only the Referee edits XP fields** (Player XP, character XP, NPC XP, hallmark XP). Players spend XP with **Invest XP** on their sheet.
- **Levels are derived from XP**: characters and hallmarks always; NPCs gain levels when their XP reaches the next level. Hallmark and NPC levels cannot be typed in (mount and vehicle levels still can).
- **NPCs** level up with the table they were created from (the generic table when there is none). Click the **cog** next to an NPC's level to see or change it (the **Post-Mortal** table: life 10 at level 1 and +5 per level, defense 7, morale 11, bonus and damage growing slowly — the compendium's post-mortals, Broken Shell and Raised Dead use it, and any undead you make can); **Custom** means no table: levelling up only changes the level and you update the other values. The **Level Up** button (NPC title bar) also raises the NPC's XP to the new level. NPCs created at a level (random NPC, spawned from an item) start with that level's XP; above level 9 they get the maximum XP and only the Level Up button takes them higher. Hover an NPC's XP to see what it needs for the next level. Its readied armor adds to the defense, as for characters.
- **Tags from the table**: an NPC made from a table comes tagged for what it is — the *Humans of the Pananthropy* table gives `human`, *Post-Mortal* gives `undead` and `post-mortal` — so a consumable, a trigger or a *Damage against* finds them without tagging each one by hand.
- **NPC variability** (optional, *World Settings → NPCs*): an NPC can have an individual profile on top of its table — life as a percentage, defense / bonus / morale offsets, damage die steps and an archetype (Brute: +25% life, −1 defense, +1 damage step; Agile: +2 defense, −15% life; Elite: +20% life, +1 defense, bonus and morale; Weak: the opposite; Coward: −3 morale; Fearless: +3 morale). The NPC generator rolls it (variability none / low / high and archetype), unlinked tokens of NPCs without one can roll their own when placed (Shift skips), and every level up applies it again. Life and defense stay at 1 or more, morale between 2 and 12. The cog next to the level shows the profile; its **Change** dialog rolls a new one (the stats apply now, the current life is kept up to the new maximum) or removes it (the current stats stay; from the next level up the NPC follows the table). The name on the token takes the profile — its archetype and an adjective that fits it, after the name in pt-BR and before it in English — the sheet shows a profile badge, and the profile is read from the sheet by the actor's name (which follows the token's).
- **NPC traits**: each NPC table rolls one of its six traits; they are items in the *NPC Traits* compendium, some with an effect to turn on while it applies (Teamwork, Tactical, Rockblood, Evasive, Frenzy) or a counter (Feedback, Once Again).
- **NPC extras**: the NPC generator's *Extras* (none, by level — 0–2 maybe one, 3–6 one, 7+ two — or 1–3) adds special attacks (35%), oddities (35%), powers no higher than half the NPC's level (15%) and possessions (15%). Attacks: natural weapons whose roll triggers poison, knock down, grab, stun, burn… the target — each with its [damage type](#damage-types-resistances-and-tags) (claws cut, needle teeth pierce, a shock lash is electric, fire breath burns), so a target's resistance applies — fitting weapons of the compendium, and attacks from the corruption tables. Oddities: traits such as Bioluminescent, Armored Hide, Regenerates, fitting character traits and trait items (their effects meant for characters do nothing on NPCs; the description guides you), and corruption mutations (Carapace, Secondary Form, Alien Organ…) — some oddities resist damage types (Fire-Eater: half fire; Cold Blooded: double cold; Gelatinous: half blunt). Possessions: the strange items. They come from the *NPC Extras Tables* compendium; to use your own, put your roll tables' UUIDs in the NPC settings (their results must link items). The *NPC extras in the generator* setting hides the option.
- **Natural light**: an NPC with a light trait (e.g. Bioluminescent) is lit when its token is placed, if *Item lights* and *NPCs with natural light enter lit* are on.
- **Level-up upgrades**: every level a character or hallmark gains leaves an upgrade for the player to choose (pulsing ↑ badge). Characters already above level 0 when this was added start counting from their current level.
- **Hallmark material costs**: XP pays for a hallmark upgrade ("the XP is the price"). If you want the material cost too (€5 × level for damage, €10 × level for defense, mod cost × number of mods or the item's cost if higher for a mod), have **Charge material cost** ticked when the upgrade is chosen; it is unticked by default. The chat and the progress history say whether it was paid, so a wrong choice can be undone and chosen again.
- **Undo**: open a character's **progress history** (clock button next to the level, or on a hallmark's sheet for just that hallmark). Entries are grouped by what they changed: the character, each hallmark, each pet. Each group has its own **Undo latest**, so undoing a hallmark upgrade doesn't touch the character or a pet. The Player XP, money (hallmark material cost) or pending upgrade comes back, and a removed level takes away the upgrades it gave that were not chosen yet. A pet goes back to the stats it had before that investment (level, life, defense, damage...); its current wounds stay. Donations are not undone here: the player who received one gives it back from their own history, while they still have that XP.
- **Character generator**: never gives the same trait twice. The first repeat improves what the character has instead (a skill goes up one rank, a trait becomes an expert skill), once per character.

---

## Conditions

The token status list holds the WTF conditions, taken from what the game's texts mention (item features such as *blinding*, *confusing*, *entangling*, *fearsome*, *petrifying*, *slumber*, *mad*; the defeat roll; items, traits and powers). Hover a condition in the Token HUD or the effects panel for its rule.

| Condition | Rule |
|---|---|
| Dead | Out of the game: needs relife |
| Unconscious | Can't act or move; attacks against it have advantage. From the defeat roll: until the end of the fight |
| Asleep | Can't act; attacks against it have advantage; wakes when hurt |
| Stunned | Loses its next turn (or an action); attacks against it have advantage |
| Paralyzed | Can't move or act; attacks against it have advantage |
| Confused | Disadvantage on its actions for one round |
| Mad | A character is unplayable until treated |
| Nauseated | Disadvantage on strength, endurance and agility rolls |
| Slowed | Half movement (speed −1), −2 defense |
| Weakened | Deals half damage |
| Blinded | Can't see for one round; its attacks have disadvantage |
| Deafened | Can't hear |
| Frightened | Humans test morale, animals flee |
| Prone | Its attacks have disadvantage; melee against it advantage, ranged disadvantage |
| Grabbed | Immobilized; a save or some work to get free |
| Invisible | Its attacks have advantage, attacks against it disadvantage (unless they see invisible) |
| Petrified | Can't move or act |
| Poisoned | Disadvantage on attacks and ability rolls |
| Bleeding | −1 life each round until bandaged |
| Burning | −1d4 life each round until put out |
| Corroded | −1 defense until repaired |
| Flying | Moves over obstacles and out of reach |
| Hidden | Unseen until it acts: its attacks have advantage, attacks against it disadvantage (unless they see invisible); seen once it attacks |
| Surprised | Loses its first turn; attacks against it have advantage until then |
| Controlled | Charmed or commanded: acts as someone else orders |
| Charmed | Won't attack the charmer (and only that: it no longer shields it from others); takes their words as reasonable. Ends when the charmer harms it |
| Sees invisible | Invisible and hidden creatures get no advantage against it, and it attacks them without disadvantage. Its tokens also get the [*See the invisible*](#vision-from-effects) sense — with no range of its own, so the whole scene — while it lasts: invisible tokens show on the map for it, and so do objects marked *See the invisible* ([Senses on objects](#senses-on-objects)); another sense that perceives the invisible counts the same, within its range |

Conditions act on their own: bleeding and burning take life at the start of the turn; stunned, paralyzed, unconscious, asleep, petrified and surprised post that they lose the turn (surprised then ends); a hidden attacker loses Hidden when it attacks; grabbed and frightened get a reminder; stunned, blinded and confused last a round unless you set a duration; asleep wakes when hurt; corroded and slowed lower defense (slowed also lowers [speed](#movement-and-range-zones) by 1); the defeat roll knocks out (7) or stuns (8–11); and the roll dialog preselects advantage or disadvantage (the player can change it). Where the game's texts say nothing, the rules follow common tabletop conventions.

**Item features put conditions on.** An attack made with an item (the dialog's *With*) that hits shows a button for each condition its features cause: *blinding* (blinded, 1 round), *confusing* (confused, 1 round), *slumber* (asleep), *entangling* (grabbed, if the target's save fails), *petrifying* (petrified, if the save fails), *mad*, *heat* (burning, if flammable and the save fails) and *fearsome* (an NPC tests its morale, a character is frightened). Anyone who sees the card can press them; targets they don't own are changed by the Referee's game.

**More item features.** Subdual and mercy add their bonus to the target's defeat rolls; atrophy deals 1 ability point (the card asks which); a frag weapon explodes on a kill. A *vital* weapon takes life from its user on each use (1 by default, a number or formula); *draining* gives temporary life that stacks and never heals real life. *Cavalry* suggests double damage while charging, *attuned* holds its triggers until the item is a hallmark, *slow* acts last, and a readied *sunder* shield can negate an attack (and ends broken).

**Saves against conditions.** *Entangling*, *petrifying* and *heat* (and triggers whose Condition or Effect action has **save** ticked; an effect without a condition suggests Endurance) let the target save first: an NPC rolls its save at once (in your game if the player doesn't own it); a character gets a save request card with a button per ability — Endurance is suggested for the body, Aura for madness, fear, confusion and sleep — that its player or you click to roll. The save card says whether the condition stuck; a failure puts it on. A save equal to its target succeeds only by losing something valuable: nothing is put on, and you click **Sacrificed** (avoided) or **No sacrifice** (put on) on the card. Hero dice that change the result (up or down) put it on, take it off, or ask for the sacrifice again on the new card; the old card's buttons go. Gear with *entangling*, *petrifying* or *heat* has a **Save difficulty** field (Very easy: target −4, Easy: −2, Standard, Hard: +2, Very hard: +4, or **Target**: a number you type) used by its feature buttons. A character's save request card has the difficulty list (Standard by default, and the target box for *Target*), for you and for the character's player: tell them the difficulty and they pick it and roll, or change it yourself (everyone sees your change; a player's pick counts when they roll). The save is rolled at what the list says, and the save card shows that difficulty, so an easier pick is in the chat. Other players see the difficulty only when it isn't Standard.

**Declared actions.** The book's actions have their own conditions in the Token HUD: **Charging** (its attack has advantage, attacks against it too), **Careless** (attacks with advantage; attacking it notes it may counterattack), **Furious** (attacks against it have advantage), **Defending** and **Protected** (attacks against it have disadvantage), **In cover** (ranged attacks against it have disadvantage), **Suppressed** (its attacks and ability checks have disadvantage) and **Ready attack** (attacking it notes it strikes when its trigger happens). **Sprinting** adds one movement zone a round; **Disengaging** is a careful retreat (no free attack while it moves up to its speed); **Fleeing** provokes a free attack with a bonus, and foes with guns may attack too. They always preselect the roll dialog's advantage / disadvantage, with a line saying why — the player can change it. In combat they last until the start of the token's next turn (Foundry marks them expired; rewinding the combat brings them back) and the combat tracker shows them as chips; when the combat ends your game deletes the conditions that expired during it.

**Next roll.** The dice button in the Token HUD gives the token's next roll, or the next attack against it, a bonus or penalty (+1, +3, +6, +1d6, Adv / −1, −3, −6, −1d6, Dis). The roll dialog starts with it filled in and the roll uses it up; the button's dialog lists the pending ones (✕ removes one).

**Immunities.** Gear (while readied) and traits can list conditions their bearer is **immune to** (Effects tab). Putting one of those on the actor — Token HUD, triggers, feature buttons, effects — is refused and the chat says why. Compendium examples: Nasal Filters (nauseated), Chaos Skeleton (bleeding, poisoned), Hypermobile Joints (grabbed), Rationalised (frightened).

**Ending conditions.** Remove them in the Token HUD, by a trigger's Condition action set to *take off*, by a consumable's **Cures** (see *Counters, consumables, boosts and triggers*), or with a week of rest (short-term ones).

## Damage types, resistances and tags

**Damage types** are optional. A weapon's **Damage** row, a power's **Roll formula** row and an NPC's own **Damage** (in its header) each have a **Type**: blunt, slashing, piercing, fire, cold, electric, acid, radiant, poison, sonic, psychic, stuckforce. **Radiation is radiant as a damage type** (the texts keep saying radiation): a hard-radiation weapon (*Radiothermal Horn*) and the *Radiation Ghost*'s close aura (1 damage each round) are radiant, and *UV Lotion* and *Hardened* take half of it, *Sealed* ignores it while the suit is whole. Beyond the usual d20/OSR set is **stuckforce**, the setting's solidified force (*forçafixa* in Portuguese), which *Cut the Sky*'s planes and the hard-light blades deal. **Thunder** is electric here, and **sonic** is sound; **poison** is damage, and a toxin that asks for a save still uses the poisoned condition. Empty is the default and changes nothing — no type is checked against the target. A weapon or a power also has **Ignores** (none, resistances, immunities, or both): a blade that cuts through resistances still stops at an immunity, and the other way round.

The type shows on the damage card and on an area's card, in the *Roll damage* button and the attack dialog's *With* list ("Goblin Cleaver (short, 1d8, Slashing)"), in the line of what was applied ("4 fire damage applied to Goblin (Half)"), in the NPC's own damage in that list ("Damage (1d8 Slashing)") and on the caravan crew's damage. How it looks and sounds is in [Visual effects](#visual-effects).

**Resistances** are set on the item — Effects tab, gear while readied and traits — and on active effects: four rows, **Immune**, **Minimum**, **Half** and **Double**, each a list of damage types and groups. Groups cover several types: **physical** (blunt, slashing, piercing) and **energy** (fire, cold, electric, acid). *Minimum* is the roll's minimum: 1 per die plus the fixed bonuses (2d6+3 is 5). When more than one applies to a type the most protective wins — Immune > Minimum > Half > Double.

Actors have no resistances of their own: an actor resists what its readied gear, its traits and its effects say (the older `resistant` feature, with a type in its value, still counts as Half). The attack card's *Resistances* chip lists them; there is no field on the sheet. For a creature, it is its **traits** that carry them — the compendium's NPC extras *Fire-Eater* (half fire), *Cold Blooded* (double cold) and *Gelatinous* (half blunt) are drawn for generated NPCs, and *Smoldering Touch* takes double from fire. A creature's own **damage** has a type too (an NPC's Attack → Damage: a spider bites piercing, a wraith's touch is necrotic), and so does a ride's attack.

It is applied wherever damage lands, once: the damage card's buttons and right-click menu, an area's buttons and *Apply to all*, damage applied automatically, an aura's *Damage each round*, a lingering area, a hazard and a splash. The order is the multiplier first (½, ×2, critical), then the resistance, then Bystander's level. The line of what was applied says the type and the mode, and the **Undo** gives back exactly what was applied.

**Only against hazards** (an item's Effects tab, and the effect sheet): its resistances and condition immunities count only against hazards — [hazard regions](#hazards), lingering areas and auras' damage each round — and show as "(hazards)" in the list. A sealed suit keeps out radiation and gas around it, not a laser or a poisoned blade: *Sealed* is set this way (radiant and poison damage, poisoned and nauseated).

**Creature tags** are what an actor is: machine, animal, vampire, undead, ghost, plant, robot, ooze… On the character and NPC sheets they sit under the name (the whole width of the sheet); on a trait they are in its header. Type a tag and press Enter; the list offers 257 known tags in six axes — nature, body, state, material, culture, role — alphabetical in the game's language, and any other word is kept as typed. A trait's tags count for whoever bears it: they show in italics on the actor and are removed only from the trait. The NPC extras that turn a creature into something carry theirs (Chaos Skeleton, Undying, Deathless, Living Skull and Rises Again: undead; Vampiric Metabolism: vampire; Swarm Body: swarm; the corruption mutations: corrupted), so a generated NPC is recognised for what it is. On a character sheet the tags are read only in play mode; **edit mode** adds and removes them. The trait and NPC sheets are editable for their owner.

Consumables use them: **Targets** (in the *Use* section) takes one or more tags, and a Use only reaches targets with one of them — the others are named in a warning and left alone, and with nobody left nothing is used (no dose, no charge, nothing spent). Healmachine is for machines, Injectable Fodder for pack animals and Synthetic Blood for vampires.

**Where tags act**: a consumable's **Targets** (who it is for) and **Except** (who it never reaches, even among those); an item's *Damage against* (the multiplier applies against a target with the tag); a roll trigger's **Targets**; an aura's **Affects → Tags** and an area's **Only tags** (the hazard a lingering area leaves on its region keeps them). For macros, `game.sdm.api.tags` has `of(actor)`, `hasAny(actor, tags)`, `label(slug)` and `vocabulary()`. In the compendium: the *Zunkwaffel Wandgun*'s knockout only hits the undead, the *Control Choke* reaches humans (never wizards) and the *Portable EM Pulser* golems and synthetics.

**Bestiary peoples** (compendium, the **Extra** folder): each people of the Bestiary has a `0.` trait that says what it is, what it resists and what it weighs — a Cat Lord a tenth of a human (1 stone, the same as the *Small Actor* effect), a Quarterling a quarter (2.5 stones), a Half-Ling or a Fetish half (5), a Skeleton 3, the Golem path and its Undying Synthetic 2 sacks, a Radiation Ghost and an Ultra weightless (the ghost's close aura deals 1 radiant damage a round — radiation is radiant —, and resistance applies), an Autofac 5 sacks, a Vech 20, the Synthetic golem 2 — and some carry less (a cat and a quarterling 2 item slots fewer: the inventory header shows the smaller number). Its tags are what the system reads: a machine consumable reaches the Autofac, the Vome and the Vech, a cure for the undead reaches the Post-Mortal and every halfling (the Quarterling, the Orange Half-Ling, the Orangelander) is a `ling`, and the five Rainbowlander origins are `human`. The numbered traits in each folder are the book's PC options — the Cat Lord's telepathy, ventriloquism, enthralling gaze and narcotic bite; the Marmotfolk's insulated fur, bone affinity, bone sickness and scars; the Quarterling's little body and leather hide; the Spectrum Satrap's sealed suit, crystal bodies, endosymbionts and light magic; the Ultra's borrowed bodies, astral walking and cannot-die; the Vome's upgrades; the Synthetic golem's Expert System and Hunted.

## Melee mode

A ranged weapon can be used another way in close combat — a gun swung as a club, a beam-spear's blade. Its sheet's **Melee mode** (Weapon section) has the melee **damage**, its **type** (blank: none) and what it is **used as** ("club").

- In a **melee** attack the weapon is listed as "RLD Revolutionary (club)", close, with that damage: an ordinary melee attack (melee ability and bonuses, no range warning). Its card's **Roll damage** rolls the melee damage and type, with no usage roll, area, splash or weapon features.
- Ranged attacks use the weapon as before.
- Rolling its damage from the sheet, the dialog has a **Melee (club)** button besides the normal roll.

Compendium: **Hunting Lance** (1d8 as a spear in melee, no charge). The [importer](#import-content) reads "works as a club (1d8) in melee", "its bayonet (1d6) in melee" and "in melee it deals 1d8".

## Hands

A character and a piece of gear each have **hands**: the inventory header shows how many hands the readied gear takes, of the hands the actor has (a hand icon and "2 / 2", red when over; the actor's hands are edited in edit mode, an NPC's always). Gear takes hands by its type and features (or the number set on it) — a weapon 1, a two-handed weapon 2, a shield 1, and what is held while it is in use 1 (a lantern, a lens, a map, a tool, a tome or flask; a musical instrument 2); worn, implanted, planted, packed, thrown or self-acting gear takes none, and natural weapons, Unarmed Damage and implants take none — and nothing takes more than 99. An unreadied two-handed item shows a 2H tag (2M in pt-BR). The item's sheet shows the number in *Inventory*; when a feature fixes it (*hands free*, *two handed*, *implant*, a natural weapon, Unarmed Damage) the field is disabled.

Equipping over the limit asks to unequip only what is needed — what is armed first when a weapon or shield comes in, the other gear first when you reach for a tool, a book or a lantern (hallmarks and a paired weapon's mirror last); keeping it marks the count red and the attack and damage dialogs suggest disadvantage. An object (NPC) can have 0 hands.

Natural weapons count as unarmed: readied *spiked* armor hurts them, and the *From: unarmed* triggers see them. In the compendium, shields take one hand and the two-handed weapons (crossbow, rib bow, jezail, fold-field array and the mounted projectors) take two; so does what is held — the Astral Compass, lanterns, the Oculars, the Multi-Auto Tool, the tomes and the Glass Skull, 47 items in all — and the Musical Instrument takes two, while the Sable Kite, animated, takes none. The Extra folders hold the arms and hands extras (8 traits and 7 augments) and effects for eyes, hide, resistances and regeneration.

## Movement and range zones

The book measures distance in zones, not squares: **close** (here, melee), **short** (there, 1 round to reach), **medium** (over there, 2 rounds) and **long** (off-stage, 3+ rounds — reaching it is a chase, see *Group Chase*). How far a zone reaches depends on the scene, so the system keeps **zone scales**:

| Scale | Use it for | Close / short / medium up to | Grid (per square) | Zones in squares | Map that shows them all | Tokens |
|---|---|---|---|---|---|---|
| **Battlemap (d20)** — default | Tactical d20-style maps: dungeons, taverns, skirmishes on a 5 ft grid | 5 / 30 / 60 ft (1.5 / 9 / 18 m) | 5 ft (1.5 m) | adjacent / 6 / 12 | 25–40 squares | person 1×1, horse 2×2 |
| **Indoors** | Houses, ship interiors, crypts, labs: rooms joined by doors | 5 / 20 / 50 ft (2 / 6 / 15 m) | 5 ft (1.5 m) | adjacent / 4 / 10 | 20–30 squares | person 1×1 |
| **Underground** | Tunnels, sewers, caves with long corridors | 5 / 25 / 80 ft (2 / 8 / 25 m) | 5 ft (1.5 m) | adjacent / 5 / 16 | 30–40 squares | person 1×1 |
| **Forest** | Woods, jungle, thick brush: trees cut sight lines | 10 / 30 / 100 ft (3 / 10 / 30 m) | 5 ft (1.5 m) | 2 / 6 / 20 | 30–40 squares | person 1×1 |
| **On foot** (the book) | Fights on foot outdoors: towns, fields, ruins, deserts; sketch maps and theater of the mind | 10 / 30 / 130 ft (3 / 10 / 40 m) | 5–10 ft (1.5–3 m) | 2 / 6 / 26 (5 ft) or adjacent / 3 / 13 (10 ft) | 30–50 squares | person 1×1 |
| **Mounted** | Riders, beasts, cyber centaurs: running fights across plains | 15 / 90 / 450 ft (5 / 30 / 150 m) | 10–15 ft (3–5 m) | adjacent / 6–10 / 30–50 | 40–60 squares | rider 1×1, person ½ |
| **Vehicles** (the book) | Autogolems, cars, hovergolems: road chases, the vehicular action zones | 30 / 150 / 600 ft (10 / 50 / 200 m) | 30 ft (10 m) | adjacent / 5 / 20 | 30–50 squares | vehicle 1×1, person ¼ |
| **Ships** | Sailing ships, barges, slow boats: naval actions | 30 / 90 / 450 ft (10 / 30 / 150 m) | 30 ft (10 m) | adjacent / 3 / 15 | 30–40 squares | ship 1×2 or 2×3, boat 1×1 |
| **Air / fast craft** | Airships in battle, aircraft, speedboats | 60 / 300 / 1500 ft (20 / 100 / 500 m) | 60 ft (20 m) | adjacent / 5 / 25 | 40–60 squares | craft 1×1 |
| **None (travel map)** | Overland maps: pointcrawls, regions, the caravan's journey (e.g. a grand map of the Grasslands) | — | any | — | — | — |

The square size in **pixels** doesn't matter for zones: set it to your map art (most battlemaps use 70–150 px; Foundry's default is 100). What matters is the scene's **grid distance** (feet or meters per square): close should be about 1–2 squares, so adjacent means melee. Token sizes below 1 (½, ¼) keep a person from taking up 30 ft (10 m) at vehicle scale; a big token reaches further, since distances are measured edge to edge, between the spaces the tokens occupy. A 2×2 token's close ring is the whole ring of squares around its space (the corners included under 5–10–5 diagonals), and a rectangle uses its real width and height. For a fight that moves from on foot to mounted, change the scene's scale when the chase starts.

**None (travel map)** turns the zones off on that scene: the ruler keeps Foundry's colors, and there is no range check, free attack warning or note, or Zones button. Zones measure seconds of action, not days of travel; travel goes through the caravan's speed and routes, and fights on the way go to a battle scene or stay narrative.

Beyond medium is long. A zone is both a range (a short-range weapon reaches the short zone) and movement (short is one round away), so scales shrink for obstacles and tight places but grow only with how fast the fight moves: a desert or a city crossed on foot is **On foot** — its long sight lines are the long zone, which has no end. Edit the numbers and pick the world default in [World Settings → Combat & movement](System-Settings#combat--movement).

**Per scene:** open the scene's configuration, **Grid** tab, *Zones (WTF)*: pick a scale (or leave the world default) and, if the scene needs it, type a different number for close, short or medium (empty uses the scale's value, shown in grey). Under the list it says what the scale is for, the grid it suits, how many squares each zone is on this scene's grid, and warns in red when the grid doesn't suit the scale. Numbers are in the world's **distance unit**; the system converts them to the scene's grid units (ft, m, mi, km, yd). New scenes start with a 5 ft (or 1.5 m) square.

**Feet or meters:** the *Distance unit* setting (Zones menu) is feet by default, the grid the system always used. Switching it converts every scene in feet or meters (5 ft ↔ 1.5 m, 10 ft ↔ 3 m, 15 ft ↔ 5 m, 30 ft ↔ 10 m, 60 ft ↔ 20 m; other sizes at 1 ft = 0.3 m), the zone scales table and each scene's zone numbers. The zones cover the same squares either way; only the numbers on screen change. Scenes in other units (miles, km) are left alone.

**Speed** (character and NPC sheets) is zones per round: Normal 1, Fast 2, Very fast 3, Slow 1 every 2 rounds, Very slow 1 every 3, Very very slow 1 every 4. A single step faster is twice the practical movement (Fast goes twice as far as Normal), so the compendium keeps Fast and above for creatures that really outpace a person: people, servants and most constructs are Normal, birds and quick beasts Fast, hounds and hunters Very fast. Mounts, vehicles and the caravan have a scale of their own. Slowed lowers it by 1. The ruler counts distance proportionally inside each zone: a Normal token reaches the edge of short in one round, a Slow one gets halfway there in one round and all the way in two; beyond medium every further medium-sized stretch counts as one more zone. Moving is never blocked: the zones inform, the Referee decides. In combat a move is measured by what its path costs — terrain and the movement action included (climbing costs more), a teleport nothing —, the **fly** action lifts the token out of the ground's reach, and enemies are counted along every segment of the path, not only where it ends.

Optional helpers (each can be turned off in World Settings → Combat & movement):

- **Target's zone in the roll dialog** — target a token (hover it and press `T`) and open an attack, weapon damage or power dialog: it shows "Target Bob · medium · ~18 m" and warns when the weapon or power doesn't reach or a thrown weapon goes beyond short. One zone beyond the item's range, or a thrown weapon beyond short, suggests a penalty: disadvantage is preselected and the **Bonus / penalty** row highlights −1, −3, −6 and −1d6 — picking one of them puts the roll mode back to normal. The book leaves the size of a modifier to you. When the target is out of reach (two or more zones beyond, or Melee beyond close) the Roll buttons get a warning icon and a red line says the attack shouldn't be rolled unless you allow it; they still work. A physical attack with no line of effect (a wall or a closed door between the two tokens, see [Line of effect](#areas)) shows the same, but a player's Roll buttons don't roll at all; yours still do, warned. Mental and social attacks ignore walls. A Melee attack only reaches close whatever the item (a bow can bash at close): with the target farther away the dialog says so (disadvantage preselected in case you allow it). The attack dialog's **With** list picks the weapon, power or album power the attack is made with — the preview shows its damage (or power roll) and range; a power's range that isn't a zone ("touch", "a day's march") is shown as written and never checked, it's your call — (broken items and run-out ones that don't work run out aren't listed; the attack's favorite, else a suggestion that fits the attack and reaches the target; fantascience needs a power or a fantascience item, oldtech an oldtech item or a power — neither suggests a plain weapon; melee and ranged don't suggest fantascience or oldtech weapons (they can still be picked); gear with the *album* feature is also listed as its selected power); the out-of-range warning uses that item's range: one zone beyond suggests **disadvantage** (preselected in the attack dialog, changeable), two or more zones beyond says it doesn't reach (disadvantage still preselected, and the Roll button warns), and a thrown weapon beyond short also suggests disadvantage. Left on —, the attack works as before. Traits are always readied: power traits are in the list. **Unarmed Damage** is listed for every attack: close range in melee, short in the others; it's suggested only when nothing else fits. NPC attacks start on the NPC's own **Damage** (its sheet's value) instead of a suggestion; their readied items can be picked too. **Item features on attacks** (the chosen item's): *clumsy* suggests disadvantage and *armor piercing* advantage against a heavily armored target: one wearing readied heavy or golem armor, characters and NPCs alike (a high defense alone doesn't count — it may be agility; armor items on NPCs don't change their defense, which already counts their protection, but they do mark them as armored), with a note in the dialog. On the card: *backfiring* (natural 1) and *vorpal* (natural 20) notes; on a hit, a button for each condition the item's features cause (blinding, confusing, slumber, entangling, petrifying, mad, heat, fearsome — see [Conditions](#conditions); a blinding critical notes it may be permanent); *burdening* → a **Burden target** button on a hit (gives it a burden item); an unarmed attack on readied *spiked* armor → a **Take 1d3 damage** button for the attacker. Condition buttons work for anyone (targets they don't own go through you); the others for you or the owner of whoever they affect. An item's own **attack bonus** (from its effects and mods, e.g. Blood Drinker, a *Precision* mod; shown on its sheet) is added to attacks made with it, and only to those; bonuses on the character (traits, burdens) count for every attack. Fantascience and oldtech weapons are used through those two attacks, so melee and ranged don't suggest them. The attack's card gets a **Roll damage** / **Roll power** button for the chosen item, or the NPC's own damage (also on a character's hero dice result). On consecutive natural 20s the button carries the critical multiplier (×2 for one 20, doubled for each more: ×4, ×8…) and the damage dialog starts with it selected; the player can still change it. Hero dice that bump a d20 to 20 make natural 20s too: the hero dice result's button counts them, and only the chosen weapon or power fires its attack triggers — other weapons and powers stay quiet; other gear, traits and burdens still watch the attack. The dialog also lists what the attacker has **readied** that reaches the target and what doesn't (weapons — no range counts as close —, powers with a range, the selected power of an album; unarmed is left out, it fits any attack). No penalty is applied.
- **Free attack warning on the ruler** (on) — in combat, while a token is dragged, the ruler label warns when the path leaves the close zone of an enemy: "⚠ leaves Bob's reach (free attack if careless)". The player sees it before dropping the token, so they can go around or say they withdraw carefully; the rule is about disengaging *carelessly*, so you rule on it. With **Disengaging** on, only a move beyond the token's speed warns (that far is fleeing); **Fleeing** warns of a free attack with a bonus. Any other disposition is an adversary (friendly, neutral, hostile or secret); tokens of the same disposition are allies. Hidden tokens only count when you (the Referee) move a token, so a player's ruler never reveals them; defeated tokens are left out. Weapons with the *reach* feature don't change this: reach means striking first in close combat, not reaching further. **Reach** has its own warnings: moving **into** the close zone of an adversary holding a readied reach weapon warns "⚠ enters Bob's reach (it strikes first)" on the ruler (and in the GM note, when on); and a **melee** attack on an adversary with reach whose turn hasn't come yet this round notes in the dialog and on the card that it strikes first — resolve its attack before this one. Neither shows when the attacker / mover has reach too, or the reach wielder can't act (stunned, asleep…). Combatants holding a readied reach weapon show a reach badge (↔) in the combat tracker, and in tracker modules that tag combatants with their id (carousel or dock trackers). Conditions change it, following their own rules: an adversary that is **dead, unconscious, asleep, stunned, paralyzed, petrified or mad** can't take the free attack, so there's no warning; a **flying** token gets out of reach of an adversary that doesn't fly. When the attack is harder the warning says why: the adversary **blinded, poisoned, prone, confused or nauseated**, or the token moving away **invisible** (unless the adversary has *Eerie Sense*) → "Bob attacks with disadvantage: …" (it's the adversary's free attack that has disadvantage, never the token moving away); the adversary **frightened** → "may not attack" — for an NPC, "its morale decides" (characters have no morale: the player and you decide). A token with the NPC trait **Springer** is reminded it provokes no free attack when it jumps away after attacking. The GM note uses the same rules. No chat message.
- **Free attack note to the Referee** (off) — on a token's own turn, moving out of an enemy's close zone whispers you that the enemy may make a free attack; once per enemy per turn, nothing for moves outside the token's turn (e.g. you repositioning NPCs).
- **Ruler colored by rounds** — dragging a token colors its path by the rounds the move takes at its speed: green this round, yellow next round, red 3+ rounds.
- **Zones button in the Token HUD** — the ruler icon in the left column shows the zones around the token (close green, short yellow, medium orange), measured the same way as the target's zone. Only you see them; they follow the token and go away when it is released. Gridless scenes and very large scales get rings.
- **Show zones (hold)** — each user can hold a key (Z by default) to see the zones of their selected token, or of their main character's token on the scene; releasing it hides them. The key is set in the system's Client Settings menu (or Configure Controls); with no key it is off. The Token HUD's zones button names the key on hover.

Distances are measured from the edge of one token's space to the other's (the nearest occupied squares), with the scene's grid and diagonal rule: a big token reaches further, and its close ring goes around its whole space (a corner-adjacent square counts as close under 5–10–5). A token narrower in one direction uses its real width and height, not its larger side. On a gridless scene the distance is the gap between the tokens' edges and the rings grow around the token's shape.

## Linked and unlinked tokens

On character and NPC sheets (not a token's own sheet), a small **link** icon next to the name shows whether the actor's prototype token is **linked** (closed link: every token is the actor itself, and what happens on the scene changes the sheet) or **unlinked** (broken link: each token placed is its own copy, good for repeated enemies). It turns red on a character that isn't linked, which is almost always a mistake. Hover it for the explanation; **Shift+click** switches it, for the tokens you place from then on (tokens already on scenes keep theirs). Only the Referee sees it.

## Pets from compendiums

A pet item in a compendium can come ready to use: unlock the compendium and drop a **compendium** actor (NPC or character) on the pet item (a world actor is refused there). Only the link is kept; the item keeps its name and description, and takes the actor's image only if it still has the default paw icon. When a copy of the item joins an actor, your game (the active Referee) imports its own copy of the creature into the **Pets** folder, owned by that actor's owners, with a linked token (friendly for characters), and points the item at it. If no Referee is online, it happens when one logs in. Deleting the item deletes that copy and its tokens unless another item still uses it (moving it to another actor keeps it). Pet Bird and Vicious Bird come linked.

## Animated items

Some items come to life. Give the item the **animated** feature (Features tab) and an **Animation** tab appears. The item's owner configures it; animating is the Referee's (see *Players* below).

**Animation tab**: two cards. *Animation* says how it comes to life (when animated, what it costs, turn back after combat); *Creature* says who it becomes (the NPC — drop one on the tab —, its table, level and stats).

| Field | Use |
|---|---|
| **NPC Table** | The table used for the creature's stats and level-ups (generic by default). **Custom**: no table, you set every value |
| **When animated** | **Walks away**: the item leaves the inventory (greyed out, no weight, unequipped). **Energy**: it stays in the inventory and keeps counting weight |
| **Level** | The creature's level, set by you. For a hallmark it is the hallmark's level (shown, not editable) |
| **Creature damage** (weapons only) | **Weapon**: the creature uses the weapon's damage, and a versatile weapon gives it a readied *Versatile damage* weapon. **Creature**: the damage below. **Automatic**: the weapon, except with the custom table |
| **Charges to animate** (items with charges) | Charges spent every time it is animated, e.g. a whip that spends one of its three souls. 0 = free. Without enough charges the item cannot be animated. The charge is the price: the creature does not wear the item, and every charge spent brings it back with full life. An item that keeps its uses in a counter (see *Item uses* below) spends those instead |
| **Usage roll to animate** (items with replenish) | Each animation is a use of the item: a usage roll (natural 13 running low, at or under the replenish score run out); an item already running low animates one last time and runs out. Like charges, that is the price: the creature comes back with full life and does not wear the item |
| **Creature** | Life, defense, morale, bonus, damage, initiative, capacity, size (a number and its unit: the creature's own size, not how much room the item takes) and speed. **Fill from table** sets them from the table at the creature's level; if you never edited them, the first animation fills them |

**Linked token** (on by default): the creature's token is linked to its actor. Off, each token placed is a creature of its own (unlinked); deanimating takes life and stats back from the token.

**Turn back into the item when the combat ends**: tick it in the Animation tab and the creature is deanimated when the combat it fights in ends. Deleting the creature's last token also turns it back into the item.

**Players** can click **Ask to animate** (Animation tab or right-click the item). You get a prompt to approve; approving animates the item and you place the token. Players whose Foundry role can **create and delete tokens** see **Animate** instead: they place the token themselves and your game animates the item there without asking (you must be connected, viewing that scene). Players ask you to deanimate from the item's right-click or the creature's Token HUD. Placing a token can be cancelled with right-click or Esc before anything is spent.

**Use an existing NPC**: drop an NPC from the sidebar or a compendium on the Animation tab. It becomes the item's creature: a copy in the *Animated Items* folder (from the sidebar or a compendium alike; the NPC you dropped is never changed), and its table and stats fill the tab. NPCs not made from a generator table use the **Custom** table. An item that already comes linked to a compendium NPC (e.g. Soul Siphon Spear → Spear Snake) imports its own copy the first time it is animated; only the link changes, the item keeps its attributes. To ship such an item ready to use, unlock its compendium and drop a compendium NPC on the item's Animation tab: it fills the tab and stores only the link (a world NPC can't be linked there).

**Animate** (Animation tab, or right-click the item in the inventory):

1. The creature is an NPC named after the item, owned by the character's players, in the **Animated Items** actor folder. It is created the first time and reused afterwards.
2. Place its token on the current scene (linked token, the players control it).

**Deanimate** (Animation tab, right-click the item, or the **box** button on the creature token's HUD): its tokens are removed from every scene and its life and stats go back to the item. The NPC stays in the folder for the next time.

**What the creature gets from the item**:
- a worn item comes to life with at most half its life (walking: **notched**; energy: **running low**);
- the weapon (versatile damage) and power copies it gets take no slots;
- each item **feature** becomes a trait of the creature (with its rules text);
- a **glowing** item sheds light like a torch;
- the **effects the item gives its bearer** also work on the creature (mods and hallmark upgrades stay on the item).

**Armor and wards**: an animated armor (or ward, or an item with those features) adds its armor/ward bonus to the creature's defense, on top of the table or Animation tab defense. The bonus stays on top after level-ups and follows the item's upgrades.

**Powers**: an animated power, power album or gear with the *album* feature gives the creature a copy of it (refreshed every time it is animated), so the creature can use its own powers.

**Levels**: the creature never levels up on its own (no XP, no Level Up button). When the item's level goes up (hallmark XP or the Animation tab), the creature goes up too.

**Wear**: the creature's life wears the item down.

| Creature life | Walks away | Energy |
|---|---|---|
| Half or less | notched | running low |
| 0 | broken (unequipped) | run out |

Wear follows the mode only: a walking item is never marked running low by its creature, nor an energy item notched. Repairing (walking) or recharging (energy) is what heals the creature.

Deleting the item also removes its creature (tokens and actor), unless another item still uses it. At **0 life** the creature falls and turns back into the item automatically. A **broken** or **run out** item cannot be animated until it is repaired or recharged (right-click in the inventory). Repairing or recharging the item heals its creature back to full life. The item never gets better on its own.


## Auras

An active effect can be an **aura**: tick **Aura** on the effect's sheet (actor effects, and item effects given to the bearer). It radiates from its actor's tokens to the tokens in reach; each one inside gets a copy of the effect (marked with the aura icon, "Aura from Bob" on hover), removed when it leaves.

| Option | What it does |
|---|---|
| **Reach** | A zone band of the scene (close, short, medium, from the scene's zone scale), or a reach of its own in **spaces** (squares or hexes beyond the token's edge: 1 = the spaces next to it). It is drawn along the grid, following the scene's *Grid Diagonals* (equidistant: a square; alternating: rounder) |
| **Affects** | Allies (same disposition), enemies or everyone; and **Tags**: only the tokens with one of them (a holy aura and the undead) |
| **Applies to its actor too** | Off: the aura's own changes don't apply to its actor, only to the tokens around |
| **Values from the source** | @actor / @item references are read on the source (the Soldier's charisma), not on the one who gets it |
| **Stacks / Best aura by** | When several auras with the same name reach a token and don't stack, only the one with the highest value applies: the *Best aura by* formula worked out on each aura's source (e.g. `@actor.abilities.cha.current`: the source with the most charisma wins), or, empty, the sum of the effect's change values |
| **Light** / **Light animation** | The source token sheds light (not those who get the aura): its reach (dim to the edge, bright half), a light preset, or custom (bright / dim in spaces); its color is the aura's. It follows the aura (combat only, off, removed) |
| **Spends** | Nothing; *each round* (its item spends one at the start of every combat round); or *when it fires* (once in a round its damage each round hurt someone). It spends the item's usage roll, uses, charges, else one of its quantity; when the item runs out the aura goes off until it is recharged |
| **Blocked by walls**, **Only in combat**, **Show its reach**, **Color** | Walls that block movement stop it; only while its token is in a started combat; the region shown to everyone (otherwise only on the Regions layer) |

Each source token gets a region (on the Regions layer) that moves with it. Your game does the work, on the scenes people are on; a hidden token radiates nothing. **Auras** can be turned off in World Settings → Systems, and they stay off while the Aura Effects module is active (you get a warning).

**Soldier**: its *Ally Defense Bonus* is an aura — allies next to the Soldier add its charisma to their defense, the best Soldier only.

**Damage each round** (any effect): a formula dealt at the start of each combat round, either to the tokens in its aura (Glowing Skeleton's *Radiant Bones*, switched on by hand) or to the last foe its actor attacked, hit or miss (*Irresistible*). Its **Damage type** says what it is (blank: the type of the item the effect is on); each target resists it on its own. It works with a combat not linked to a scene too, and leaves alone tokens at 0 life or defeated.

**Active while** (any effect): *always*, *hurt* (below max life), *below half life* or *at 0 life*; otherwise the effect doesn't apply, and it comes back by itself as life changes (Rockblood: double defense below half life).

**Dice in effect values**: a change written as dice (`1d6`, `2d4x`) is rolled once when the effect lands on an actor — Use, a trigger, an aura's copy or by hand — with the dice shown and a chat line ("Boost Defense Field: rolled 4 (1d6)"); the effect keeps that number. Field Glove: +1d6 defense until the end of the next round.

**Heal each turn** (any effect): life at the start of each of its actor's turns in combat — a formula (`1d6`, `@actor.level`) rolled by your game, the life card naming the effect. **Not while** lists conditions that stop it that turn (the chat says so). It doesn't heal at 0 life or defeated; standing inside an area or aura, it heals whoever is there (allies-only included). *Regenerates* (NPC extras): 1d6 each turn, not while burning or corroded.

An actor's own auras are in its **Effects** tab (they don't apply to it, but they're its to edit or delete). The **effects panel** shows the auras an actor radiates (round border: solid when it also applies to its actor, dashed when only to the others) and those it receives ("Aura from …"); hovering an aura also shows the start of its description; your right-click removes an effect there, but not a received aura — it comes back while the token is inside: remove or disable the source's aura instead.

**Splash** (weapons): more creatures than the target, once per attack, hit or miss — a button on the attack card compares the attack with each one's defense (natural 1 misses all, natural 20 hits all; a tie gets **Sacrificed** / **No sacrifice** for you) and applies the damage to those hit. Before anything is rolled its squares show on the map and a dialog lists who it reaches (hit, tie, miss): confirm or cancel; the damage lands once the dice finish rolling. **Shape**: around the target (adjacent), a cone from the attacker (you place it: a cleave), a line or a cone behind the target (continuing the attack: a piercing shot, a blast through), with a size (small / medium / large or Across) and **Affects**. **Damage**: a formula, the weapon's damage or half of it. The target and the attacker are never included (Mouth of the Void: 1d6 around the target).

## Areas

Items with the **area** feature have a size (small, medium, large), a **Shape** (circle, square, cone, line, ring — a wall one square thick — or around the user — a burst around its token, nothing to place), **Affects** (everyone, enemies only, allies only — by disposition, so no friendly fire when set), **Only tags** (just the creatures with one of them, for a blast against the undead) and **Vehicle size**. Sizes follow the item, not the scene, in 1.5 m (5 ft) squares (other grid scales convert by meters): the book's area table mixed with the d20 grid rules, checked against the book's numbers of targets (a few / some / many).

| | Small | Medium | Large |
|---|---|---|---|
| Circle, square (across) | 2 (4 squares) | 6 (32) | 10 (80) |
| Ring (across, wall 1 thick) | 3 (8) | 7 (24) | 13 (48) |
| Cone (length) | 3 (7) | 6 (24) | 11 (71) |
| Line (length, 1 wide) | 4 | 12 | 24 |

**Width** (lines and rings; gear, powers, album powers and *Draw an area*, in the world unit; empty: one square): a line becomes a band that many squares wide (straight; on the diagonal, staircases side by side; with Shift, the squares the band covers more than half of), an even width leaning to the cursor's side; a ring's wall gets thicker inward, keeping its outside size. While placing a cone or line the guide is only an outline, measured by the grid (its label shows the full length): the squares lit up are exactly the ones it hits.

On a perfect diagonal a line covers as many squares as its length allows by the world's *Grid Diagonals* rule: 3 / 8 / 16 with alternating 1 / 2 / 1 (the system's default), 4 / 12 / 24 with equidistant.

Vehicle weapons: circles ~10 / 50 / 150 m across, rings three times and cones and lines five times as long. **Across** replaces the length.

On square grids an area is made of squares: those it covers more than half of, or whose middle it covers (a 4 × 4 circle leaves out its corner squares). Cones and lines are fixed patterns instead (below), unless placed freely with Shift. Any token on one of those squares is inside. Gridless and hex scenes use the shape itself and the tokens' centers.

- **Attacks**: rolling an attack (or a power) with an area asks you to place the area first, then rolls. The area follows the cursor (wheel rotates, click places, right-click or Esc cancels the roll, nothing is paid); cones and lines start at the attacker's token and point at the cursor. The card compares the attack with every defense inside (hit, miss, critical, force or fail) and targets the hits, so condition buttons act on them. A tie (attack equal to the defense) gets **Sacrificed** / **No sacrifice** for you: a sacrifice makes it a hit, added to the hits and to the damage (when nobody was hit before, the card gets its damage or power roll button then; a power with no roll is used on the one sacrificed).
- **Reposition area** on the card places the area again (the old one goes) and checks who is inside again; hero dice on the attack check everyone again with the new total.
- **Resolved by** an attack or a **save**: with a save, everyone inside is asked for it (the **Save** ability, or their choice; its difficulty), NPCs at once and characters with their request card; the area card shows each result. **Passed save**: *avoids it* (no damage, no effects), *half damage* (rounded up) or *shorter effects* (1 round). A failed save gets the full damage and the item's effects; a tie gets the usual sacrifice buttons. A consumable's Use posts the area card: its Harm by each save, while Life and cures go to everyone.
- **Damage**: the area card's **Roll damage** rolls once for the whole area, on the tokens targeted when you click it (the card targets the hits; Shift+T adds or removes). With *Apply damage automatically* every token hit takes it (a line and an Undo each); otherwise a button per token hit applies its share. *Bystander* takes its level off. Hero dice on that damage correct every token.
- **Consumables** with an area (grenades): Use places the area first, and the tokens inside are its targets (each one asked for its save).
- **Powers** (and each power of an album) have **Area** and **Shape**: attacks with them place the area like weapons, and the power's card has **Place area** — a card lists who is inside and has a button per token to apply the power's roll.
  - Attacking with such a power places the area once: **Roll power** on the area card rolls the power's formula (damage or healing) with a damage and a heal button per token hit, without placing the area again. A power that rolls nothing just happens after the attack, on those hit (or everyone inside, for a save).
- **Lingers** (gear and powers) with **Rounds**: the area stays on the map and whoever stands in it has the item's effects (not its mods, nor those it gives its bearer), following **Affects**; in combat it goes after its rounds (0: until removed). It uses the Auras automation.
  - **Damage each round** (none, the item's damage — a weapon's damage, a power's roll, a consumable's Harm — or a formula), **Also on entering** and a **Condition** with its rounds: placing the area puts a [Hazard](#hazards) on its region, with the area's save and the item's damage type (so a fire wall burns less on something that resists fire). Those it just hit aren't hit again for entering; next round they are, if still inside.
  - **Light** (none, its reach, torch, lantern, candle, glow): the area sheds light while it lasts — reach lights up to its edge (bright to half), with the item's light color and animation when set; the presets as configured in the light settings. When it follows its user, the user's token lights up instead. Removing the area turns it off.
  - An effect of the item with *Damage each round* (to the tokens in its aura) also hurts whoever is in the lingering area at the start of each round: a wall of fire (a line or ring), burning ground. **Follows the user** ties the area to its user's token (a blessing around you).
- **Across**: a size of its own in feet or meters (two squares on a 5 ft grid: 10), instead of small / medium / large.
- The power's area card has a damage and a heal button per token (a healing wave). Consumables: **Life** in an area heals everyone inside (a healing splash), **Harm** hurts them (Bystander takes its level off), effects go to each one (with saves).
- **Range**: a circle or square whose center is beyond the item's range (its zone, measured with the world's Grid Diagonals rule like the other range checks) gets a warning, also on the card; nothing blocks it. Circles and squares always snap to grid intersections; rings to the middle of a square (around a creature), their wall closed at the diagonals so nobody slips through; the squares they cover show while you place them. Cones and lines point in one of eight directions (the nearest to the cursor) as fixed patterns, with Foundry's outline and measurements as a guide: from the side of the attacker's token when straight, from its corner when diagonal. A line is one row of squares (a staircase on the diagonal, as many steps as its length allows by the world's *Grid Diagonals* rule — the guide ends where its squares end); a cone is as wide as it is far (rows of 1, 3, 3, 5, 5…; diagonal: a fan from the corner). Click places it, right-click or Esc cancels.
- **Free placement (Shift)**: hold **Shift** while placing on a square grid (as for Foundry's own "don't snap"). Cones and lines aim at any angle, starting where the aim leaves the user's token. Circles, squares and rings go anywhere (no snapping), and the wheel rotates squares. The squares that count still show live: a cone, circle, square or ring takes the squares it covers more than half of or whose middle it covers; a free line takes every square its middle passes through, but not one it only grazes at a corner (a clean staircase at any angle), and ends where its length does by the world's *Grid Diagonals* rule, like a line aimed without Shift. Walls still block. Release Shift to go back to the patterns and snapping.
- **Line of effect**: areas don't go through walls that block movement (closed doors included). A square is in the area only when nothing blocks the line from the area's origin to it: the middle of a circle, square or ring; the user's token for cones, lines and around the user. A circle centered right on a wall reaches both sides — place it one intersection over. Splashes too (around the target: no wall between them). **Attacks** need it only when physical: a weapon or power attack that targets physical defense, from just inside the attacker's token to the target's body. In a player's game a wall (a closed door included) between the two tokens stops the roll — the dialog shows *No line of effect* and the Roll buttons don't roll; the Referee's still roll, warned (a window, a crack: the Referee may allow it). Mental and social attacks pass through walls, and an attack with an area is the area's own check.
- **Applying the damage**: the area card has a button per token hit (its share, Bystander and saves counted; powers also heal) and **Apply to all** / **Heal all** (no −N / ½ / ×2 / heal row there); what was applied stays on the card with an **Undo**. Players apply only to tokens they own; you apply to all. A card with nobody inside says why when *Affects* is set ("Nobody inside (enemies only)").
- **Draw an area** (scene controls, Tokens layer): pick a shape and a size (it remembers your last shape, size, width and color; **Color** picks the area's color, your user color the first time) and place it, with no item, roll or card (cones, lines and around the user start at the selected token). The same button's **Remove drawn areas** removes them (yours; the Referee removes everyone's on the scene).
  - The Referee also has **Hazard** fields there: **When** (entering, turn start, round start), **Damage** (a formula), **Damage type**, **Heal each round** (life instead of damage), **Affects** (everyone, hostile, friendly), **Condition** and **Uses** (blank or 0: unlimited). With damage, healing or a condition the area gets a [Hazard](#hazards) (no save by default; edit the behavior on the region for more).
- The area stays on the map: **Remove area** on the card, or delete it on the Regions layer. Players' areas are created by them (the *Create Regions* permission, on by default for players) or by your game.

## Visual effects

Optional. With **Sequencer** and **Automated Animations** active, attacks, powers, area attacks, consumables, splashes, hazards, lingering areas, auras, damage and healing, deploy/recall and left lights animate by themselves. **JB2A** (free or Patreon) supplies the animations. Without those modules nothing loads or plays, and the system plays exactly as before.

**Install** — Add-on Modules: Sequencer, JB2A (free), Automated Animations. Optional: **PSFX — Peri's Sound Effects** (free sounds), **Token Magic FX** (condition filters) and **Gambit's FXMaster** ([particles, flashes and weather](#fxmaster)). The *WTF animations* window (Settings → *Add WTF animations*) starts with a **Modules** list: each one active, installed but off, or not installed, with what WTF uses it for and a link.

**Presets** — On the Referee's first load with AA, *Add WTF animations* offers to merge the system's presets into AA's global menu (Settings → Configure Settings → *Add WTF animations* runs it again). It adds 260 entries for the compendium's weapons, powers, consumables, acting gadgets and areas, with English and Portuguese names; entries the Referee already has or changed are kept. Every power and acting gadget has a hand-picked animation. A newer pack updates only the WTF entries the Referee didn't change; **Reset WTF presets** removes them and imports the current pack again. After compendium changes, `npm run build:animations` rebuilds the pack and `tools/animation-review.csv`. AA's own menus (the *Automated Animations* button on an item sheet, or its global menu) change any animation.

**Per-item look and sound** — Besides the theme, an item's sheet has a **Sound** field (a PSFX path or an SSE group/id; empty: its theme/weapon sound; typing suggests PSFX's own paths and, when installed, SSE's groups and ids, and any path still works). An item's **Visual theme** is the source of truth: with one set, the system plays its theme cast/impact (and its area's theme burst) and does not hand the item to AA, so a preset can't override it; the Sound field still wins over the theme's sound. With no theme, AA's preset plays, else a theme guessed from the name (homebrew items and album powers included). Gear, traits and powers have both fields, and only the Referee sees them (World Settings → Advanced hides them from the Referee too).

**Theme** — Items have a **Visual theme** (fire, cold, acid, poison, electric, radiant, necrotic, psychic, void, healing, physical, tech, nature); powers have one too (Pyreball says fire). Empty: the item's [damage type](#damage-types-resistances-and-tags) when it has a look of its own (a gun typed radiant, a mace typed electric — the physical types keep the weapon's look), else guessed from the item's categories, name and description, in English and Portuguese names alike. An area, an aura and a lasting effect take the type of the item they came from. The theme chooses the animation and sound; a lingering area or an aura can name its own Sequencer **Animation** path in its sheet.

**When damage animates** — Once, when the damage is applied, never on the roll: an item's own damage, an area's share (each token it was applied to), an aura's damage each round, a lingering area, a hazard and a splash. Rolling damage only rolls dice and posts the card.

**Areas** — An area is one animation over it, not one per square, masked to the placed region so it stops at the area's edge. Circle, square and ring go through AA with the area's shape; cones, lines and around-the-user get one Sequencer burst.

**Generic attacks** — Unarmed attacks and NPC attacks without a weapon or power item get a standard animation by attack type: close (unarmed strike), ranged, fantascience (energy, with a hum), oldtech (a bolt of light, with a crackle — Long Ago machinery, never gunfire) and magitech (laser). Magielectronic weapons use the tech look.

**Sound rules** — *Configure sounds* (Game Settings → When Time Fades, Referee): every default sound the system picks has a row — damage taken (each type), each weapon kind, each theme's cast and impact, and the moments (deploy, recall, rides and vehicles, light, sparkle, healing, the noosphere, forms, summon, raise, dismiss, item condition) — with its default as the placeholder, a play button, and *Restore all*. **Rules** above the table are the Referee's own, checked in order before the defaults: moment, attack, band, damage type, weapon kind and features, creature tags and the sound (PSFX paths and SSE groups suggested), the first match winning over the fixed table, each with a preview. The sections fold (the rules open, the defaults closed), the body scrolls and the footer stays. PSFX supplies the defaults (its selector is hidden for now and PSFX is preselected under the hood); SSE, when installed manually, can be named in a rule or an item's *Sound* field but is never chosen automatically. Sound needs Sequencer and what the rules say (a PSFX entry, an SSE group, a file or nothing); without them everything is silent.

**Sounds** — With **PSFX** active, weapons swing and shoot, powers cast, areas burst, splashes hit, damage and healing sound (by the source's theme), and deploy/recall, lights and auras have their own sounds. The Referee's sound rules can override any of these or add a custom rule; cues play for the whole table (Foundry's positional audio), even when no token is selected. **Sequencer's own** per-player *Enable sounds* and *Sound volume* control them. Without PSFX and without a rule, everything is silent. A hit sounds like its **damage type**: slashing, piercing (a thrust), acid (a splash), poison (a spray), sonic (a thunderclap), stuckforce (the thud of a force bolt), radiant (a crackling beam) and necrotic (a cold, ghostly touch) each have their own; blunt, fire, cold, electric and psychic use their theme's. An item's own Sound, then the sound rules, then its Visual theme, come first.

**Photosensitivity** — With Foundry's *Photosensitivity Mode* on (Core settings, per player), a warning names the system's effects that still flash on that screen and where to turn them down: *Effect intensity* (Reduced drops damage flashes and aura rings), *Condition filters* and FXMaster's *Moments* (the Referee's).

**Condition filters** — Optional (off) and needs **Token Magic FX**: outline for invisible/hidden, distortion for confused/mad, flames for burning, fumes for poisoned/nauseated, red glow for bleeding. The active Referee's game applies them.

**Troubleshooting** — *Add WTF animations* has **Test animation** (selected token) to check AA → JB2A → Sequencer in one click: each click plays a random preset of the pack that this client's JB2A has (a preset AA can't resolve falls back to the generic attacks), the notification names it, and it plays a sound cue — the item's own with PSFX, else a generic impact or cast. `game.sdm.api.visuals.status()` reports modules, settings, imported entries, broken/missing paths and the last error.

**Client options** — *Lasting effects* (area loops and aura rings; heavier on weak machines) and *Effect intensity* (full, reduced — no damage flashes, no aura rings — or off) are in Client Settings. *Play misses* (world) plays AA's miss version.

**For macros** — Every moment is announced as a Foundry hook on the game where it resolved: `sdm.attack`, `sdm.power`, `sdm.use`, `sdm.damage`, `sdm.splash`, `sdm.areaPlaced`, `sdm.areaRemoved`, `sdm.hazard`, `sdm.damageApplied`, `sdm.auraEnter`, `sdm.auraLeave`, `sdm.deploy`, `sdm.recall`, `sdm.lightLeft`, `sdm.lightPickedUp`, `sdm.noosphereEnter`, `sdm.noosphereLeave`, `sdm.summon`, `sdm.dismiss` (payloads: actor, token, item, targets, hits, region, message…). `game.sdm.api.visuals.importPresets()` merges the pack again.

### FXMaster

Optional, with **Gambit's FXMaster**. It adds to the system's animations, never in their place. **Settings → Configure Settings → FXMaster looks** (Referee) sets what plays; its sections fold on their title.

| Section | What it does |
|---|---|
| **Looks** | Particles while things last, by their damage type's theme: **Hazards**, **Lingering areas**, **Placed areas** and **Visible auras**, each *Off*, *Always* or *Without animations* (only while the system's visual effects are off, so two loops don't stack: the default for areas and auras, which already have one; hazards default to *Always*). **Noösphere**: a look on every Noösphere level (a violet drift by default). **Density**: light, normal or heavy |
| **Moments** | A short flash on the whole scene: **critical hits**, **heavy hits** (a shake when one hit takes half a creature's life), **area bursts** and, off by default, **every hit** |
| **Themes** | Each visual theme's look and flash: fire embers and a fiery tint, cold frost, poison toxic fog, electric and tech sparks and lightning, necrotic darkness, psychic violet haze… 17 looks and 10 flashes to choose from |
| **Weather** | The weather picker in [the WTF tab](#the-wtf-tab) (hidden while Calendaria is active) |

A **hazard** has its own **Look** (in its behavior, under *Damage type*): by its damage type, none, or any of the looks. A region where you added your own FXMaster behaviors is left alone. Looks and flashes are scene effects: your game plays them, and players' rolls send their moments to you.

## Hazards

**Hazard** (*Perigo*) is a region behavior for traps and damaging zones, no item needed: draw a region (Regions layer, or **Draw an area**), open it, add the **Hazard** behavior — or set it right in **Draw an area**.

| Setting | What it does |
|---|---|
| **Events** | On entering, at the start of the token's turn and/or at the start of the round |
| **Damage** | A formula rolled each time it fires (blank: none); Bystander takes its level off. The roll goes to the chat for you only (3D dice); right-click the message → *Reveal to everyone* to show it |
| **Damage type** | What that damage is (blank: no type). Whoever resists it takes less — see [Damage types, resistances and tags](#damage-types-resistances-and-tags). A lingering item area takes its item's type |
| **Heal each round** | Life given back instead of damage, on the same events (no resistance, no save, no condition) |
| **Condition** / **Condition rounds** | Put on whoever it fires on, for some rounds in combat (0: until removed) |
| **Save** | Each one saves first (NPCs at once, characters on their request card), with the ability (or their choice) and difficulty; **Passed save**: avoids it, half damage, or the condition for 1 round. A tie gets the sacrifice buttons; hero dice correct the result |
| **Affects** | Everyone, hostile, friendly or neutral tokens (enemies / allies: of whoever placed an item's area; with nobody placing it, the hostile and the friendly tokens) |
| **Uses** | It switches off after that many triggers (0: unlimited; a trap that fires once: 1) |

It fires every time one of its events happens, until its uses run out. In combat a token is hit at most once per round by each hazard; outside combat every entry hits again. Tokens at 0 life or defeated aren't hit. Your game resolves it. Lingering areas of items with damage or a condition each round get one automatically (see Areas).

**Clear regions** (GM macro, Macros compendium, or `sdm.api.gm.clearRegions()`): deletes every region of the scene and level you're viewing — placed and drawn areas, hazards — with their behaviors, after asking. Aura regions stay (the auras would draw them again).

**Colonist**: drop up to five creatures on the trait's sheet (the hexad); *Night with the hexad* gives each one temporary life equal to the colonist's level (NPCs have temporary life too: on their sheet when on, on the token's life bar and in the Token HUD). **Expert Friends** stays manual: give the pet or sidekick a skill trait at the expert rank.

**Defense in effects**: use `system.defense_bonus` for characters and NPCs alike (an NPC adds it to the defense you typed; its sheet shows the total beside the input). `system.mental_defense_bonus` and `system.social_defense_bonus` work on both too: NPCs, with a single defense, meet mental and social attacks with it plus those bonuses.

## References in active effects

A change value in an active effect (on an item or on the actor) can use values from the actor and its items, alone or inside an expression such as `2 * @item.skill.rank`.

| Reference | Value |
|---|---|
| `@actor.<path>` | The actor the effect applies to (the item's owner for item effects), e.g. `@actor.level` |
| `@item.<path>` | The item the effect is on, always that item itself, e.g. `@item.armor.value` |
| `@items.<identifier>.<path>` | The actor's items with that identifier, of any type, e.g. `@items.dodge.skill.rank` |
| `@items.<type>:<identifier>.<path>` | The same, only items of that type: `gear`, `trait`, `burden`, `mount` or `vehicle`, e.g. `@items.trait:weapon.skill.rank` |
| `@items.<id>.<path>` | One exact item of the actor by its ID, e.g. `@items.R5RqwX63u33zzC8S.armor.value` (`@items.gear:R5RqwX63u33zzC8S…` also works and checks the type) |

**Paths.** `system.` is optional: `@item.skill.rank` and `@item.system.skill.rank` are the same. The path is looked up on the document first, so for a field that also exists on the document write `system.` explicitly: `@item.type` is the item type (`gear`, `trait`…), `@item.system.type` is the subtype (`weapon`, `power`…). The same goes for `name`, `img` and `flags`.

**Identifier.** The item's name in lowercase, without accents, number prefixes or spaces ("1 - Esquiva Ágil" → `esquiva-agil`). Items imported from a translated compendium use their original English name ("Besta" → `crossbow`), so effects work in every language. Otherwise it follows the item's name when renamed. The item's **Effects** tab shows its reference (with its type) and a copy button. For an item's ID, use Foundry's copy UUID button and keep the last part (`Actor.…Item.R5RqwX63u33zzC8S` → `R5RqwX63u33zzC8S`).

**How `@items` picks the value.**
- All the actor's items count: readied or not, inside containers, broken or run out.
- Items without the requested field are ignored.
- When several items match, the **highest** number is used (or the first text). When none matches, the value is **0**.
- Items are prepared before the actor, so a value already includes the item's own mods and upgrades.

**Where it works.**
- A sidebar or compendium item has no actor: only `@item` resolves there; `@actor` and `@items` resolve once the item is on an actor.
- On a caravan, `@actor` is the caravan and `@items` its cargo (not the crew's items).
- Actor values the system calculates after effects apply are not ready yet: `defense`, `mental_defense`, `social_defense`, `armor`, `ward`, slots taken, wealth, and a caravan's capacity and speed. An effect reading one gets the stored value, not the one on the sheet, and the console warns about it. Use what they are made from: abilities (`@actor.abilities.agi.current`), `@actor.defense_bonus`, `@actor.level`. Stored values (level, abilities, counters, life) are fine.

| Valid | Not as expected |
|---|---|
| `@actor.level`, `@actor.abilities.cha.current`, `@actor.life.max`, `@actor.counters.kills.value`, `@actor.defense_bonus` | `@actor.defense`, `@actor.armor`, `@actor.item_slots_taken`, `@actor.wealth` |

**Errors.** A reference that can't be resolved is left as it is (Foundry does not apply that change) and the browser console shows the effect, the reference and a hint.

## Compendium powers

- **Levels** follow the books, the newest edition first (Vastlands Guidebook, then the Magitecnica Codex, then UVG 2e): the UVG 2e and Magitecnica Codex 2 powers are level 2. A power you convert from an OSR spell takes **twice the spell's level** (a cantrip is 1): Fireball (3) → Pyreball 6, Hold Person (2) → Hlod Person 4.
- **Roll** and **Overcharge roll** hold dice only (`1d8`, `2d4x` for exploding dice, `{2d4,2d4,2d4}` for three at once, `@level + 2`); a power with no overcharge roll can't be overcharged from the roll dialog.
- **Areas from their text**, resolved by attack against each defense: Pyreball (a circle 10 across), Yellow Cloud (a 9 m square) and Green Haven (a 7 m circle), both lingering, Thornstone Obelisk (a ring around the tree), Cut the Sky and Gem Bomb (small circles). Across is in the world's unit (meters).
- **Overcharged area** (powers and album powers): a bigger size and/or its own Across when overcharged — Gem Bomb overcharged is 10 across (like Pyreball), Cut the Sky 4.5. Casting overcharged places it; its card, *Place area* and *Reposition* keep it.
- **Weapon's Eternal Purpose** (Vastlands Guidebook): its six powers are in the *Weapon Trait* folder — Sense Allegiance, Viridian Sun, Caustic Purification, Lay In Wires, Cut the Sky, Ha-Ka-Ba Short Circuit (level 2, short, one, instant).

## Powers on regular items

Any gear can hold a list of powers with the **album** feature, not only power albums:

- Adding the *album* feature gives the item an **Album** tab with **3** power slots (editable there). Drag powers onto the item sheet to add them.
- The **Projector** mod adds the *album* feature and **+1** power slot (repeatable). Removing the mod removes them.
- In the inventory, the image keeps the item's own roll (a weapon's damage, a power album's powers). The extra rolls of its features show as icons next to the name: a **sword** for the damage of a non-weapon with the *weapon* feature, a **book** for the powers of gear with the *album* feature.
- The item's tooltip lists its powers, and an animated item takes them along.
- In the **Album** tab: click a power in the list to see it, **d20** (on hover) to use it, **drag** to reorder or to take it out of the album (onto the sidebar, an actor or another album), **↑/↓ or W/S** to move between powers. The header has the level (from 0), duplicate, extract (Referee) and delete.

## Rest and recovery

**Rest (one week)**: the bed icon next to the life label (characters and NPCs) opens the weekly rest. Each week removes one affliction or insult — pick one:

- **Regain all missing life**;
- **Fully restore one missing ability score** (only abilities below full are listed; characters);
- **Remove one burden** — "terms and conditions apply": when a player picks it, the Referee is asked to confirm before the burden is deleted.

Options with nothing to recover are greyed out, and a chat line records what was recovered.

The week of rest also **ends short-term conditions** put on the actor: stunned, confused, nauseated, slowed, weakened, blinded, deafened, frightened, prone, asleep, unconscious, grabbed, bleeding, burning, poisoned, hidden and surprised. The dialog lists them under a checkbox, ticked by default (untick it if the story keeps one), and the chat line adds "No longer: …". Dead (relife), mad (treatment), corroded (repair), petrified, invisible and flying stay, and so does any condition given by an item the actor carries. A character who only has conditions to shake off can rest too. With the API, pass `clearConditions: false` to keep them. Macros and modules can rest an actor with `game.sdm.api.rest(actorOrUuid)` (opens the dialog) or `game.sdm.api.rest(actor, { choice: 'life' })`, `{ choice: 'ability', ability: 'str' }`, `{ choice: 'burden', burdenId }`.

**Faster recovery**: the consumables compendium has the book's restoratives — *Healing Unguent* (1d6 life), *Restorative Tonic* (1 ability point; removing a burden instead is up to you), *Medical Pack* (2d6 life or 1d3 ability points) and *Full Heal Treatment* (all life and ability points — a clinic service, weightless, bought and used in town). The portable *Full-Heal Kit* restores all missing life; the limb or organ it rebuilds is a burden you remove by hand. The rarer options (repair parasites, oldtech replacements, divine blessings, relife, augments, builder mods) are narrative. The existing *Full-Heal Kit* is the limb-regeneration item: it rebuilds a lost limb (more organs with upgrades), so removing that burden is up to you; it doesn't restore life or ability points. In a consumable's restore fields, `full` means all missing life or every ability back to full.

## Power cost

Casting a power costs **power cost × level** (the character's *Power Cost*, 2 by default), doubled when overcharged, minus the character's power cost bonus (at least 1; level 0 powers are free). Characters pay it when they cast:

- The cast dialog shows the cost, with **Pay the cost** (ticked; untick to track it by hand) and a small field per ability for the **ability points** to spend — any abilities, in any mix (1 point = 1 life). Life pays the rest, temporary life first. If life can't cover the rest, or an ability doesn't have those points, the cast is cancelled with a warning and nothing is spent.
- Casting with Shift (no dialog) pays it all with life; if life isn't enough, use the dialog to add ability points.
- **Attacking with a power** (a power, power trait or album power chosen in the attack dialog's *With*) casts it: the cost is paid on the attack, hit or miss, with the same cost box in the attack dialog (shown while a power is chosen). **Roll power** on that attack's card (or its hero dice result) then costs nothing more; overcharging there pays only the difference.
- **Overcharging from an attack**: with a power that can be overcharged chosen in *With*, the attack dialog has **Overcharge** (hover: its overcharged cost). It casts the power overcharged: the overcharged cost is paid on the attack, its bigger area is placed, the attack is titled *(overcharge)*, and the card's power roll is the overcharged one at no extra cost.
- **Not paying on the attack**: *Pay the cost* unticked on the attack stays unticked on its power roll (single and area cards, Shift too); ticking it then pays the whole cost. Paid on the attack, the power roll's dialog has no *Pay the cost* checkbox (only what overcharging adds is paid).
- **A power with no roll** posts a card like the others: its name, chips for its ability, level, cost, range, target, duration and *overcharged*, its description folded under them, and the *Dangerous* pill when it applies.
- Life can drop to **0**: the defeat roll opens right after the cast.
- A chat line says what was paid. NPCs don't pay.
- The dialog warns in red when casting is dangerous: a power marked dangerous, a cost above the caster's level, or (when only overcharging is) an overcharge cost above it.

## Resources: usage rolls and charges

The rulebook's resources rules are tracked on the item (the battery icons on its inventory row):

- **Usage roll** (items with replenish): rolled when the item is used — weapon attacks, casting a power from it (its own power or its album), **Use**, lighting — or from the item's right-click *Usage roll* when you ask for one. A **natural 13** is always *running low* (one use left), even with replenish 13 or higher; a roll **at or under** the replenish score is *run out*. The use itself happens first. A weapon whose replenish isn't spent by attacking (e.g. it only fuels a glow) can untick *Usage roll on attacks* next to its replenish score.
- **Running low = one use left**: using an item that is already running low is its last use — it is marked *run out* with no roll (a chat line says so).
- **Charges** (items without replenish): the last charge of several is *running low*; a consumable at 0 charges is *run out* (on other items charges may count something else, so 0 is left alone). Adding charges back (right-click) clears it, except that 1 charge left of several stays running low. **Recharge** fills the charges and clears running low / run out.
- **Item uses from a counter** (gear, Effects tab, under the counters): an item can keep its uses in one of its counters instead of charges. *Uses left* counts down (each use takes 1; none left at 0; Recharge fills it to the counter's maximum); *uses spent* counts up (each use adds 1; none left at its maximum; Recharge sets it back to its reset value). Use, lighting and animating spend it, with the same marks as charges: one use left of several is *running low*, none left is *run out*, and getting uses back — the counter reset (after combat, each round or turn), +1 or Recharge — clears them. Items with replenish keep the usage roll. Renaming the counter keeps the link.
- A broken or run-out item can't roll, be used or be lit until it is repaired or recharged. Exception: a weapon (or an item with the weapon feature) with **Damage when run out** ticked keeps rolling its damage while run out — e.g. a spear whose charges power animating and healing is still a plain spear — with no usage roll; its powers, Use, lighting and animating stay blocked until it is recharged.
- Spending the last charges or uses (Use, lighting, animating) marks the item *run out*.
- **Quantity**: a **consumable weapon** with no replenish, charges or uses (darts, a flarestick) spends one of its quantity on each attack (the damage roll that follows doesn't spend again). The last one thrown stays at 0, *run out*, so the attack card can still roll its damage, then it's removed; after a miss it stays at 0 until it gets more (getting more clears *run out*). A trigger's *Charges* action can also spend, add or set an item's quantity (spare ammo on a reload).

## Light from items

Readied gear with the **light** category or **glowing** (feature or category) lights its bearer's token. A **trait** can light too, without any category or feature: pick a preset in its *Light* field (none by default); it lights for free and the player lights and puts it out whenever they want. It's an optional system: **Item lights** in World Settings → Systems turns it off (no lights, no light controls anywhere, and the lights that are on go out). Light it from the flame button on the Token HUD (a small list appears when several items can light) or from the item's right-click menu; put it out the same way, or click the flame on its inventory row. The light is an effect on the actor (shown in the Effects tab): the token's own light settings come back when it goes out, and the light follows the character to other scenes. Only one light at a time — lighting another item puts the first out.

- **Look**: the item's *Light* field picks a preset — *Auto* (torch for the light category, glow for glowing gear), torch, lantern, candle, glow, or *custom* (bright and dim radii in grid squares, color, animation, its speed and intensity, 0–10). Changing it while lit updates the light. The presets themselves (radii, color, color intensity, animation, speed, animation intensity) are set in **World Settings → Systems**, under *Light presets*; lights already lit keep their look until relit.
- **Cost**: lighting rolls the usage roll for items with replenish (a natural 13 = running low, at or under the score = run out; an item already running low has one use left, so lighting it runs it out with no roll) or spends one charge (running low on the last, run out at 0). Items with neither — lamps, glowing gear — light for free. The light stays on for that lighting. A **consumable** light item with none of them (a torch, a flarestick) **burns up**: one of its quantity goes when its light goes out (put out, a flare ends, another item lit, unreadied; the last one removes the item); left on the map or turned off with the *Item lights* setting, it doesn't. Throwing a lit one (an attack) takes the light with it. Its Use button is hidden when its Use does nothing else — lighting is its use; a light item with a Use of its own keeps both.
- **Powers**: a power (or an album power) with a *Light* preset other than *None* lights the caster's token when cast, until it is put out from the Token HUD flame or the Effects tab. It costs nothing beyond the cast and replaces any other light.
- **Out**: a broken, run-out or uncharged item can't be lit; breaking it, marking it run out, unreadying or deleting it puts its light out.
- **Leave it here**: a lit item in hand can be left on the token's square (the Token HUD light palette, or the item's right-click menu). With Item Piles it goes into a pile whose token sheds the item's light (it moves with the pile and goes with it); whoever picks it up gets it back readied and lit. Without Item Piles an ambient light and the item's image mark the square under the token; the item stays in the inventory greyed, with a pin (it takes no slots and can't be lit), and **Pick up** on the owner's token HUD, on or next to it, removes both and brings the item back lit. Leaving and picking it up spend nothing — only lighting does; the chat says who left or picked up what (Item Piles posts its own pick-ups).

## Vision from effects

Foundry's effects can't change a token, so the **Vision** tab of an effect (any effect that reaches an actor: a trait's, a readied item's, a power's, a consumable's, a form's) does it: tick **Gives vision**, then

| Setting | What it does |
|---|---|
| **Vision mode** | Basic, darkvision, monochromatic, tremorsense (the *seismic* look), light amplification, echolocation, heat or electromagnetic (blank: the token's own) |
| **Range (spaces)** | How far the tokens see, in squares or hexes (blank: their own range) |
| **Senses** | Feel tremors, see the invisible, sense invisibility, see all, sense all, echolocation, heat, electromagnetic, blindsight and blood sense — up to the range, or the whole scene when there is none. See the invisible, sense invisibility, see all, sense all, echolocation, heat, electromagnetic, blindsight and blood sense (a wound) also count in attacks like *Sees invisible*: no disadvantage attacking an invisible or hidden creature within the range, and no advantage for it against this one (feel tremors doesn't: flying or still creatures) |

While the effect is on, your game gives its actor's tokens (linked: on every scene) that vision; when no effect gives any, each token gets its own sight and senses back. Several at once: the longest range wins, with its mode, and the senses add up. A form can take its NPC's token vision (*Takes its* → **vision**). Seeing the invisible is one of these senses; the *Sees invisible* condition gives the same one, for the whole scene (and changes rolls). Compendium: EM Scanner Goggles (electromagnetic, 12), Dark-Vision Goggles (darkvision, 12 spaces, while readied), Twilight Shades (light amplification, 12), Octarine Oil (Use: light amplification and sense invisibility, removed by hand), Eerie Sense (sense all, 6), Alter Self (*Low-Light Vision*: switch it on in the Effects tab when the wizard picks it).

**A sense with a look of its own.** Some senses bring a look: echolocation (cyan sonar, it hears the shapes), heat (bodies with a temperature — constructs, golems, automatons, robots, androids and crystal have none; a machine only with a *Thermal: None* effect), electromagnetic (a running current glows bright and metal is a thin contour; flesh has no signal) and feel tremors (the seismic look, magenta waves). The effect shows it whenever it picks no vision mode; the look never draws what its sense doesn't find (a construct in heat vision, a body of flesh in electromagnetic). The *Vision mode* list picks any of the system's looks for an effect that gives no sense.

**The token's vision menu.** The glasses button in the Token HUD opens it: the looks the effects and the form give the token and its own **Basic Vision**, plus the senses without a look of their own as switches. A look brings its own sense (and Basic Vision drops it); the other senses stay as switched. A switched-off sense stops counting in attacks too. The choices are per token and remembered; when a granted look's source is gone the token falls back to the look the effects ask for (or its own).

## Senses on objects

A **tile** (its *Sentidos* tab), a **normal door** (the *Sentidos* fieldset in the wall's config; a secret door stays yours), a **drawing** (its *Sentidos* tab) and an **aura's area** (the *Sentidos* row on the effect's Aura) can say which senses find them. Marked, they are drawn only for the clients whose tokens find them with one of the senses, within its range — in plain sight or not. None ticked: everyone sees them.

The cue is the sense's mark: the tile keeps the outline or glow of the sense, the drawing gets a soft box in its colour, the door a ring around its control, and an aura's area is its own cue. The colours: blood dark red, heat orange, electromagnetic green-cyan, echolocation cyan, tremor magenta, blindsight white, see the invisible green.

**See the invisible** is one of the senses: a rune, a door or an area marked with it is *invisible ink* — only a sight that sees the invisible finds it (the *See the invisible* sense, from an effect or from the *Sees invisible* condition).

Two caveats. A door's wall still blocks movement and light for everyone; the gate is the control (the icon and its ring), so a door you don't sense is a plain wall and can't be clicked. And an aura's area being hidden doesn't stop the aura — it still applies to whoever is inside.

The Referee sees every gated object with no token selected (to edit the map); with a token selected, sees through that token, as with the tiles.

## The Noösphere

The **Noösphere** is the mental plane, built on Foundry's **Scene Levels**: a level over the same room with its own background, walls and lights, whose tokens are apart from the material world, the **Hylosphere**.

**Setting it up** — open a level's sheet and tick **This level is the Noösphere** (it gets a violet look). **Mirrors the level** picks the floor this echo sits over: each floor can have its own echo, or one echo on *Any floor* serves the whole scene.

**Who can enter** — an effect with **Opens the Noösphere** (effect sheet) lets its bearer in while it is on: Noösphere Native, Dreamwalker, Noösphere Priest, Holy Diver, Noömagus, the Noöjack and the Cordwood jumpsuit; Access Noötree grants it for 10 minutes. You can move anyone. An effect marked **Only in the Noösphere** switches on when its bearer enters and off when it leaves (Noösphere Native's defense).

**Entering and leaving** — the brain button in the Token HUD (every selected token of the floor moves together: into its floor's echo, and back), Token Action HUD's *Other* group, a trigger or Use action (*Noösphere*), or `game.sdm.api.noosphere` (`enter`, `leave`, `toggle`). Right-click the Noösphere mark in the effects panel to leave.

**Seeing across** — tokens see their own plane. The senses **Sees the Noösphere** and **Sees the Hylosphere** ([Vision from effects](#vision-from-effects); the Noösphere Goggles and All-Seeing Eye give the first) show the other plane's tokens ghosted and violet, labelled above them. With a token selected you see through its senses; with nothing selected, both planes. **Switch plane** toggles your own view.

**The mind's rules** — in the plane attacks are mental and the abilities are Charisma, Aura and Thought: Strength, Endurance and Agility (and the physical defense) fade on the sheet, and the Token HUD shows mental defense. A Dreamwalker uses the better of CHA/STR, AUR/END and THO/AGI. A token on one plane can't target one on the other.

## Counters, consumables, boosts and triggers

**Counters** (item Effects tab): anything an item keeps count of. Each has a name, a value, an optional maximum, the value it resets to and *Reset after combat*. On the inventory row, click a counter for +1 and right-click for −1; right-click the item → **Reset counters**. Effects read them as `@item.counters.<key>.value` (the key is shown next to the counter; renaming the counter renames the key; effects that used the old key are not changed, and you get a warning to update them), e.g. Death Hunger: `@item.skill.rank * @item.counters.kills.value`. **Also reset** each round or each turn resets it during combat — at the start of every round, or at the start of its owner's turn — for once-per-round / once-per-turn abilities (Burner, Swift, Devastator, Slayer, Fighting Woman or Man); **on rest** resets it when its owner rests, **each day** when the game date changes (a calendar module, or Foundry's own time), **each session** when you click **New session** (Actors sidebar, or `game.sdm.api.newSession()`), which also gives 1 hero die to every player character. Once-per-session/day/scene traits carry a *Used* counter (max 1): Personal Daimon, Informant and Legal Immunity reset each session, Hexad Member, Ducky and Old Friend's Head each day, the others by hand (right-click → Reset counters). A counter marked **Hero die** can be recharged by spending one (right-click the item → *Recharge with a hero die*). **Cooldown**: in combat, a counter comes back to its reset value N **rounds** (or its owner's **turns**) **after each use** or **after it runs out** — an hourglass shows what is left, and it's back at once when the fight ends (a weapon with "re 3": its uses counter with a cooldown of 3 rounds after it runs out). What is cooling down shows on its chip (hourglass and number) and in the effects panel (the item's image, faded, with what is left). A weapon usable every few rounds: a counter *Ready* (value, max and reset 1, cooldown N rounds after each use) and a roll trigger on its attacks (*every roll*: counter Ready −1). It reminds; it doesn't stop the attack.

**Once abilities** (an item's counters section, *Once ability*): abilities the system runs, used up when the item's *Used* counter reaches its maximum.

| Once ability | What happens | Compendium |
|---|---|---|
| **Second Chance** | A character falling to 0 life falls to 1 instead | Second Chance |
| **Fake Out** | A character falling to 0 life is asked (its player, or you) whether to spend a hero die: the blow didn't connect | Fake Out |
| **Recast** | The character's power cards get a **Recast** button: cast that power again for free | Recast |

All three recharge with a hero die.

Characters, NPCs and caravans have **counters** of their own, managed at the top of the actor's Effects tab. They show as chips under the actor's name (click +1, right-click −1) and effects read them as `@actor.counters.<key>.value`.

**Use** (consumables; not the caravan's Consume Supply): tick the **consumable** feature in the item's **Features** tab and set what it restores (the formula fields appear in the item header, like other feature values) (life and/or ability points, as formulas such as `2d6` or `2d8 + @level`). **Use** (hand icon on the row, or right-click) applies it to the targeted tokens, else the selected ones, else the user's character; when the item has more than one option — restore life, restore an ability (and which), grant temporary life — the user ticks which ones this use does (only the first starts ticked). Its effects don't come along by themselves: only an **Effect** action in its Use sends one to the targets (with a save and a duration); mods, auras and effects that change the item stay on it.

More consumable fields, all optional:

| Field | What it does | Example |
|---|---|---|
| **Abilities** | Which abilities the ability restore can pick: any, only **physical** (strength, endurance, agility) or only **mental** (charisma, aura, thought); with `full` it restores only that group | Violet City Healotion (physical), Cat Coffee (all mental) |
| **Temporary life** | A formula (an option, like the restores): an effect named after the item turns the target's temporary life on and raises it by that much, for as long as *Effects last* (or until removed); when it ends the temporary life goes back down. Doses stack | `1d8` |
| **Harm** | Life it costs whoever takes it, every time (not an option; temporary life takes it first). Its **Type** says what the damage is, so the target's resistance applies | `1d3`: throwing up; Sump Adder Venom: 1d4 poison |
| **Cures** | Conditions it removes from its targets, every time (only those put on the actor, not those its items give) | a bandage: bleeding; an antidote: poisoned |
| **Rest** | Every use is a rest for its targets: the rest dialog opens for each one (for the Referee on targets the user doesn't own) | Red Nutrislurry |
| **Purge** | Every use removes the effects of other consumables from its targets | — (Cerebral Purge does it as a trigger) |
| **Replenishes** | A single-use replenisher: Use recharges one item picked then (anything, a consumable or dose, a small item of 1 stone or less, a weapon, or a machine: vehicles and oldtech) among the targets' items with something to give back — run out, running low, spent charges, a uses counter not full, counters that recharge (a reset rule, cooldown or hero die) or that count down from full. Charges and uses are refilled, the marks cleared, those counters reset; nothing that fits: it isn't used up | Microbattery (small item), Nanoammo (weapon), Omnibattery (anything), Power Cube (machine), all single-use; Dose Base (a consumable's charges); Omnibatteries (small item) and Nulla Charger (anything) with their usage roll |
| **Goes on** | Its effects go on an **item** instead of the targets: anything, a weapon, armor, a machine or a small item, picked among the targets' items on Use. They change that item (oil on a blade, a charm on armor) and last *Effects last* (rounds with combat, minutes to weeks with world time; blank: the effect's own, or until removed); their roll triggers work as the item's | — |
| **Not used up** | Use spends only what it costs — Harm, a usage roll, charges or uses — never the item itself | Field Glove |
| **On the user only** | Its targets are the user, whoever is targeted | Field Glove |
| **Needs another target** | Never on the user, who is always left out: it needs a token targeted (or selected) other than the user; with none, nothing is used and nothing is spent | poisons, control items |
| **Targets** | Who it is for, by [creature tags](#damage-types-resistances-and-tags): only targets with one of them are reached, the others are named in a warning, and with nobody left nothing is used or spent | Healmachine (machines), Injectable Fodder (pack animals), Synthetic Blood (vampires) |
| **Overdose** | A condition (or one of the item's effects, which then isn't one of its normal effects) the target saves against once it took more than the free doses in the period (per day, per week, or ever); the save's ability and difficulty; **escalating** makes each dose beyond one step harder. Doses are counted on each target | You Go (petrified: easy save from the 2nd can a day, then harder), Injectable Fodder (carnivorous zombie: easy save past one dose a week) |
| **Roll table** | Drop a table: it is drawn every time the item is used | strange beliefs, vision dreams |
| **Effects last** | Rounds, minutes, hours, days or weeks: the copied effects are removed when that time passes (game time or combat turns). An effect with its own duration keeps it; empty = until removed by hand | Black Light Lotus: charisma for 1 day |

Hovering the Use icon shows all of this. Using it spends the usage roll for replenish items (see *Resources* above; charges are left alone), a charge for items with charges (at 0 it has run out), otherwise one of its quantity. Targets the user does not own are changed by the Referee's client.

**Use actions** (the Use section, *Actions*): the same action list as triggers (condition, effect, counters, charges, power, light, life, ability damage, purge, roll, hero dice, animate, table, summon, create item), run on the Use's targets every time the item is used. Handy when a consumable does something the fields above don't cover, without setting up a trigger.

**Damage boost** (weapons, Effects tab): pay a cost (life, an ability or hero dice; fixed or a formula) for a damage multiplier, extra damage and/or a different damage formula (*Damage becomes*: Swagger Stick pays 1 life to roll 1d12 instead of 1d4). The damage roll dialog offers it; *Every roll* makes it mandatory. A **cost of 0** makes it free: a situational bonus the player ticks, with a *When* note shown on the option and the roll (Stakehammer ×2 vs vampires, Shipgun ×3 vs unarmored targets, Wire-Ghoul Hammer-Axe ×2 vs heavily armored enemies; the Bane Coat mod adds a free ×2 — edit its note for the bane). It can also be paid with the item's **charges** (or uses) or a **usage roll**, and raise the damage dice some **steps** (d4 → d6 → d8 → d10 → d12 → d20, up to a limit). **Lasts**: *each roll* (as above), or a temporary boost — **Empower** (the item's right-click menu and item actions) pays it once and damage rolls get it free for some **rounds** or **until the next attack** (a missed attack uses it up); the dialog shows it ticked, already paid.

**Damage against** (gear and traits, Effects tab): a multiplier and what it applies against — conditions or, in **Contra tags**, [creature tags](#damage-types-resistances-and-tags). Damage from that item (or, for a trait, from its bearer) is multiplied against a target with one of those conditions or tags; the damage dialog suggests it and says why ("Stabber: ×2 against surprised", "Stakehammer: ×2 against vampire"). Stabber, Stakehammer (×2 against vampires) and Plantation Pick (×4 against vomes) have it set.

**Counter values in amounts.** The amount fields of consumables (life, abilities, temporary life, harm), damage boosts (cost, extra, damage becomes) and triggers (value, counter step, charges, cost) take a number or a formula that can read counters and other values with the same references as effects: `@item.counters.<key>.value` (the item's own counter), `@actor.counters.<key>.value`, `@actor.level`, `@items.<type>:<identifier>.<path>`. In dice, put the reference in parentheses for the number of dice — `(@item.counters.hits.value)d6` — or write it after the d for the faces — `1d@actor.level`. A reference that isn't a number counts as 0, with a warning. References are read at the moment they're used, so they follow the counters: a trigger's *ask first* question and the boost option in the damage dialog show the current amount ("pay 3d6 life"), and the dice are rolled when the cost is paid. Trigger values (the number a condition compares with) are read without dice; the counter's reference is shown next to it in the Effects tab, ready to copy.

| Example | Field |
|---|---|
| `@item.counters.kills.value` | Boost **extra**: +1 damage per kill |
| `(@item.counters.hits.value)d6` | Boost **damage becomes** |
| `@actor.level` | Trigger value: counter *value ≥* your level |
| `@item.counters.skulls.value` | Trigger **charges** amount: one charge per skull |
| `(@item.counters.doses.value)d4` | Consumable **life** |
| `1 + @overcharged` | Trigger **summon** count: one more when the power was overcharged (`@overcharged` is 1 then, else 0; any trigger formula) |

**Roll triggers** (gear, traits and burdens, Effects tab): what happens on a roll result. The chat card lists the ones that fire. **Targets** (under the trigger) limits it to targets with one of those [creature tags](#damage-types-resistances-and-tags) — a hit against the undead — and leaves it out otherwise. Rolls not tied to an item (attacks, saves, ability checks, defeat) check the actor's readied gear and all its traits and burdens.

- **Roll:** *Attack* (the attacker's readied gear, traits and burdens are checked; pick which attacks fire it — any, melee, ranged, fantascience or oldtech — and **From**, by what the attack is made with (the attack dialog's **With**): *from this item* (default: on a weapon or power, attacks made with it or with nothing chosen; on other gear, traits and burdens, any attack), *from any item*, *from the item…* (one item, by its identifier) or *unarmed* (Unarmed Damage). So a trait can fire on "a ranged attack with the Rifle" or "an unarmed melee attack"), *Save* or *Ability check* (any ability, or one), *Defeat*, *Damage* (that item's damage roll), *Power* (a power item's roll; on an album, optionally only the power with that name — attacks too: an attack trigger with a power name fires only for attacks made with the album while that power is selected), *Usage roll* (that item's usage roll, wherever it happens) *Counter* (one of the item's own counters, or one of **the character's** counters — traits, burdens and readied gear can watch those) or *Charges* (the item's charges). Conditions — value =, ≥, ≤, *full* (its maximum), *empty* (0), *goes up*, *goes down*, *changes*: *value =* fires when the value lands on the number, *≥* and *≤* fire on every change while they are true (tick **once** to fire only when they become true), *full* and *empty* when they are reached, and the other three on every change. Tick **× change** to multiply the trigger's add and spend actions by how much it changed (+2 kills → +2 charges).
- **From** (damage, power and usage rolls): *this item* (the default), *any item* on the same actor, or *one item*, picked from the actor's items. A trait or a readied item can then react to another item's rolls, e.g. a trait that fires on Blood Drinker's damage. Items are found by their name, so the trigger keeps working on copies and in compendiums; triggers on other gear only fire while it is readied (traits and burdens always).
- **Kill**, **Death**, **Hit by an attack** (events, no condition): *Kill* fires on the killer's readied gear, traits and burdens when a creature it attacked last dies (its actions act on the one killed); *Death* on the dying actor's when it gets the dead status, or an NPC reaches 0 life (characters roll for defeat first; its actions act on those next to its token); *Hit by an attack* on the target's when an attack card hits it, area hits too (filtered by the attack's kind; its actions act on the attacker). Your game keeps who attacked whom last from the attack cards: damage without an attack card has no killer. Death Hunger and I Am Legion count their kills; Shatter hurts those next to it; Tactical adapts when hit.
- **Use** (consumables): fires every time the item is used, with or without a usage roll (no condition: it always fires). **From** works as for damage: this item, any item or one item, so a trait can react to any consumable its bearer uses. Its actions act on the Use's targets, before the item is spent.
- **Condition:** the list shows only the conditions that fit the roll. Attacks, saves, ability checks and defeat: natural = / ≥ / ≤ (the face of the die rolled), total = / ≥ / ≤, *success* / *failure* (saves at or above the target, defeat above 6, attacks against a target). Damage and power: total = / ≥ / ≤, a die shows a number, all dice max, all dice min, matching dice. Usage: result = / ≥ / ≤, *running low* (natural 13), *runs out*. Usage triggers act after the item is marked, so a *runs out* trigger can recharge it (Glass Cannon: pay 3 life to reload); the last use of a running-low item also fires *runs out*. Counters and charges: see above.
- **Always:** fires on every roll of that kind (attacks, saves, ability checks, defeat, damage, power) — for example, every damage roll of a weapon applies a condition.
- **Hero dice:** when hero dice improve an attack, ability check or save, its triggers are checked again on the new result; those that match now but didn't on the roll fire on the hero dice card (a die bumped to 20 counts as natural).
- **No target:** when a trigger with a Condition or Effect action on targets fires and the roll had no target, its row gets a **<condition> → targeted tokens** button: target the token (`T`) and click it to apply that Condition / Effect (with its save, difficulty and duration). Its other actions are not repeated.
- **Save difficulty:** a Condition or Effect action with **save** ticked has a difficulty: *Very easy* (target −4), *Easy* (−2), *Standard*, *Hard* (+2), *Very hard* (+4) or *Target* (a number). The save card shows the moved target and a chip; a tie (sacrifice) is at the moved target.
- **Cost** (optional): paid before the actions, once each time the trigger fires — *life*, an ability's current score or *hero dice*, a number or a formula (blank is 1). Tick **ask first** to let the player who set it off choose ("Pay 1d4 Aura?"); it asks for chained triggers too. Declined, or not enough of the ability or hero dice, the actions are skipped and the chat says so (life can always be paid).
- **Actions when it fires** (optional): draw a **roll table** (drop it on the field), put one of the item's **effects on the targeted tokens or on the roller** as a temporary effect (keep that effect disabled on the item so the bearer doesn't get it; tick **save** to let each target save first), or **on an item** — this one, one by name, or *a weapon / an item, picked then* among the targets' (else the roller's) — for a duration or until removed (it changes that item, its triggers join the item's, and `@overcharged` in them is read as the cast was: Imbue Edge), put a **condition** of the Token HUD list on the targeted tokens or on the roller or take it off them (*put on* / *take off*; *if …*: only on targets that already have another condition — a second strike; set how long it lasts, a number or a formula such as `1d6` (rounds, or minutes to weeks of world time, which a calendar module advances; blank = until removed); tick **save** to let each target save first, with the ability suggested to characters; no effect needed on the item; targets you don't own are handled by the Referee's game), make the **item** notch, break, run low, run out, repair one step, repair fully or recharge, change one of its **counters** or one of the character's (add, set to a value, or reset), **spend, add or set charges** on this item or another (or the uses of its uses counter; never below 0 or above the maximum, with the usual running low / run out marks) — or its **quantity** (spending the last one removes the item), **use a power** (a power item or an album, this item or another on the actor; for an album, the power's name or blank for its selected power: the cast dialog opens and the cost is paid, or tick *free* to cast at once with no cost), **use a consumable** (its Use action, spending a usage roll, a charge or one of its quantity) **light**, put out, toggle or **flare** an item's **light** (a flare lights it for a set time, 1 round by default, then it goes out on its own; the light rules apply; hidden when *Item lights* is off), **heal or damage** the targeted tokens or the roller (a number or formula; temporary life takes damage first), lower an **ability** of the targets or the roller (a number or formula; *choose*: the roller picks it; characters only), **purge** the targets or the roller of consumables, **roll** a formula to chat, give the roller **hero dice** (a negative number takes them; between 0 and the maximum), **animate / deanimate** an animated item (this one or another on the actor; players go through the usual request), or **summon** creatures (see [Summoning](#summoning)). Actions can set off other triggers (a counter, a power's roll…), up to a short chain of 3. **Ask between**: triggers with the same name there are one choice — the roller picks one (by its text) and only that one runs; those whose summon count comes to 0 aren't offered, so `1 - @overcharged` / `@overcharged` counts split a normal cast from an overcharged one that asks.

**Mods with triggers**: an item mod (an effect with *Is Item Mod*) can carry its own roll triggers; while it is installed and enabled they work as the item's, so an "on hit" mod works on whatever weapon it's put on. Atrophic (1 ability damage, the attacker chooses), Stunning (stunned 1 round, save), Crippling (slowed, save; a second strike on a slowed target immobilizes it for 1d6 rounds, save — its *if slowed* trigger comes first) and Saboteur (prone, hard save) are set up. Set them in the mod's effect sheet, **Triggers** tab: the same editor as the item's.

**Seeing an item's mods**: mod effects have a puzzle-piece mark in the item's and the actor's Effects tabs (hover: a mod or a hallmark upgrade, off, the start of its description). On the item sheet the installed-mods track names the mod in each slot (hover) and lists the mods under it (click one to open it; hallmark upgrades dashed, switched-off ones struck through). Mods gained as hallmark upgrades open to their description in the hallmark's list.

**Single-use and caught powers**: a power (in an album or as an item) can be marked **Single use** (an hourglass marks it in the inventory — on an album, when it holds one — and on the cards that cast it or attack with it); after it is used, its user is asked to remove it (from the album, or the power item is deleted). The chat card of a cast power has a **Catch** handle: drag it onto an item with an album (e.g. the Dead God Tooth) to store the power; caught powers arrive single use.

## Skills from gear

Any gear can **grant a skill** (its sheet's **Skill** card): a golem's skill lemma, a skill chip, a manual.

- **Skill** (blank: the item's name), **rank** (skilled +3, expert, master), an **extra bonus**, and **active when** carried or only readied.
- While active, the skill is listed with the skills in every roll dialog.
- **Can be improved**: a level-up can raise its rank (a manual you study). Off, it never can (a lemma, a chip).
- **Removing it** (any gear): what removing it takes, said in the chat when the item is removed from an actor ("Removing a skill lemma takes 10 minutes").

**Create item** (a roll trigger or Use action): drop an item; the one who rolled gets a copy. Its **name** can ask for one: `Lemma: {name}` asks, and the answer also names the skill the item grants (blank: the item's own name).

Compendium: the **0. Golem** trait's Use creates "Lemma: <activity>", a **Skill Lemma** (Trait Items) in an inventory slot — skilled, can't be improved, removing it takes 10 minutes.

## Uses on traits

A trait can have a **Use** (*Has a Use*, on its sheet), paid with its bearer's own resources — **life** (keeping at least 1), **hero dice** (characters only) or **ability points**, each a formula — and limited by its own uses counter. It is never used up, never runs out or runs low; a Use that only costs something is still a Use. Its passive effects stay on; its other effects are what the Use gives. It is used from the trait's row (the hand icon) or its menu, and from Token Action HUD's *Trait Uses* group.

Compendium: **Fleshburn** (1d6 − 1 life: Fast for a day), **Bone Affinity** (1 life: a stone's worth of bone shaped for an hour), **Enthrall Human** (a human target is controlled, hard Aura save), **0. Golem** (a [skill lemma](#skills-from-gear) for an activity you observed).

## Shapeshifting (forms)

A **form** is an effect with **Form** ticked (the effect sheet's *Form* tab): while the effect is on, its creature — a character or an NPC — takes the form, and goes back when it ends. It starts however the effect turns on: a consumable's Use or a trigger copying it onto targets (with a save, through the usual flow), a power, or switching it on by hand.

| Setting | What it does |
|---|---|
| **Shown name**, **Token image**, **Scale**, **Size** (squares), **Portrait too** | The tokens' look while in the form (empty: unchanged) |
| **Becomes** | Drop an NPC: its image, name and size when those are empty, and its attacks and traits when *Grants* is empty. **Takes its** (each a checkbox, all on): **life** as temporary life when no formula is set below, **defense** and **speed** instead of the user's own (its own bonuses don't add), **attack bonus** (an NPC in the form) **damage** (a natural attack while in the form) and **vision** (its token's: see *Vision from effects*) |
| **Stats** (no NPC dropped) | The form's own **Defense**, **Speed**, **ability scores** and **bonus** over the creature's (blank: the creature's own, or no change; ability scores for characters, so slots and defense follow them; the bonus for NPCs) |
| **Tags** | What the creature is while in the form (animal, undead…): they count for consumables, auras and attacks that reach by tag, and go when it ends |
| **Grants** | Drop items (claws, a bite, a trait): added while it lasts, no slots, marked on the sheet. **Their uses**: fresh each time, or remembered from the last time. With none dropped and an NPC in *Becomes*, its attacks and traits are listed (**From the creature**): untick those the form shouldn't give. Granted items belong to the form: they can't be given, traded or dropped, and players can't delete them |
| **Keeps** | Everything; the mind only (own weapons, armor and wards set aside; **own powers** usable or set aside); or nothing (all own gear set aside). Set-aside gear stays in the inventory, unreadied and faded |
| **Temporary life** | A number or formula on the user, taken before life; **ends when it runs out** optional. What is left goes when the form ends |

The effect's own changes can still add to the numbers (a +2 bonus, −2 defense). The values from *Becomes* and *Stats* are taken when the form starts: edit the effect, then take the form again. The sheet shows a banner with the form, its temporary life and **End form**; forms show in the effects panel, and the combat tracker shows the form's image and name. Ending — switched off, deleted, expired, temporary life gone or End form — puts the look, gear and items back. A duration counts from when the form is taken (in combat, on its user's turns). One form at a time: a new one ends the old. Taking or leaving one plays a sound (local, via PSFX). Your game does the work (you must be connected).

**A trait that shapeshifts**: put the form effect on the trait (or a hide, a mask) with *Transfer to actor* and switched off. The item's right-click menu and item actions (Token Action HUD) have **Take form** (a picker when it has several) and **End form**; a paw by its name while its form is on. The token's HUD has a **paw** too: it ends the current form, or takes one of the actor's forms. When a form from an item runs out, the effect is switched off, ready to be taken again.

## A weapon and its bearer

The Weapon path is two characters: the **weapon** (the hero: charisma, aura, thought) and its **bearer** (the sidekick: strength, endurance, agility). Each has its own XP, level, life, hero dice and traits.

1. **The weapon**: a character with **0. Weapon** — its *Weapon body* effect makes it 1 stone, takes away strength, endurance and agility (0 and faded) and its item slots, and gives one more pet slot. Drag its **Weapon Form** from *Trait Items → Weapon Form* (no slot, readied) and edit the damage if the d6 gave a variant (a rod 2d10, a jade spear 1d10, a shovel 1d6). For a Ring or a Tooth set the body to 1 soap, for a Great Weapon to 3 stones, on the effect.
2. **The bearer**: a character with **0. Bearer** (no charisma, aura or thought: 0 and faded) and the bearer table's strength, endurance, agility, level and life.
3. **Pair them**: drag the bearer from the Actors sidebar onto the **weapon's** sheet and confirm.

Paired:

- Each borrows what the other has: the bearer's mind is the weapon's, the weapon's body is the bearer's — live, shown *From …* (not editable there), used for checks, saves and defenses. Spending or losing a borrowed ability changes it on the one that has it (*Demolisher* spends the bearer's strength). Borrowed strength and thought give no item or trait slots.
- The weapon has a pet item for the bearer; the bearer has a **copy of the form**, readied, weighing its size: it attacks with it (its own strength or agility, the form's damage and triggers — Ur Gun's critical on 13). Edit the form on the weapon's sheet; the copy follows. It can't be deleted while they're paired (you can).
- The pair spends the item's resources as one: charges, uses, counters and quantity changed on the bearer's copy change the weapon's item.
- A bar on each sheet — *Bears Ur Gun* / *Borne by Kesh* — opens the other; so does the link by the bearer's form copy.
- **Corruption**: a paired weapon's corruption dialog has *Channel it onto …*: the card is the bearer's.
- **Another carrier**: drop any character on the weapon's sheet and the pairing moves (the old bearer's copy goes). An ordinary character keeps its own mind and lends its body. The drop needs someone who owns both — you, if the carrier belongs to another player.
- Deleting the bearer's pet item ends the pairing; deleting either actor leaves the other on its own, back to its 0 and faded effects.

**Faded abilities** are any effect's: `system.abilities.<key>.faded` (override, true) fades the ability on the sheet and makes a paired character borrow it.

## After death

The setting splits a person into body (ha), soul (ka) and personality (ba). With **Continue after death** on (*World Settings → Systems*), a character who gets the dead condition gets a **Continue as…** button in the chat. Its owner picks:

| Choice | What is left | What it does |
|---|---|---|
| **Relife** | — | The paid relife roll (body, head, jewel, shattered husk) |
| **Ba-zombie** | body + personality | *0. Ba-Zombie*: undead, post-mortal, immune to bleeding and poisoned; heals only by necromancy, oils, stitches and repairs |
| **Echo** | personality, in an anchor | *0. Echo*: no body (0 and faded, weightless, no items, one more pet slot). Pair it with whoever carries its anchor (drop them on its sheet), as a weapon and its bearer |
| **Ultra** | soul + personality | *0. Ultra*: body-hopping, cannot die |

A remnant keeps its level, XP, traits and items, gets its trait (Traits → **Death**), loses the dead and unconscious conditions, gets full life and rolls **This Returned Is Changed** (1d8). A 1 adds **Marked by the Rotting God** (Burdens): its *Marks* counter climbs through the seven marks with every new mark. Raise Dead, Animate Corpse and Supplicate the Rotting God don't roll the table on their own: roll it from the compendium.

## Summoning

The **Summon** action (roll triggers, mod triggers and consumable Use actions) brings creatures next to the one who rolled. Drop an **NPC** on its field, or a **roll table** whose results are NPCs (one draw per creature). Then:

- **How many**: a number or a formula (`1d4`).
- **Level**: a number or a formula (`@level`); blank keeps the creature's own. A higher level raises it by its NPC table.
- **Rounds**: how long they last in a fight; 0 = until dismissed. Outside a fight they stay until dismissed.
- **Up to**: how many from this item and summoner at once (blank: no limit); beyond it a warning, and only the room left is summoned.
- **Nearby / by hand**: nearby takes the nearest free squares around the summoner (not through walls, not on other tokens); by hand places each one (right-click skips it).
- **Gone at 0 life**: they leave when the summoner drops to 0 life.

- **Raise a targeted fallen one first**: a targeted fallen NPC (0 life or defeated) gets up instead — full life, on the summoner's side, owned by the summoner's players, with its own stats, items and morale, marked *Raised* (by whom, with what); dismissed, it is left as it was before (its life, owners and side, defeated or not). None targeted: the creature dropped here is summoned (if any). Tick **it rises as this creature** and the body becomes the creature instead: it appears on the corpse's square and the corpse token goes (Animate Corpse: a post-mortal zombie); dismissed, the corpse is back where it lay. A fallen character can't be raised this way, nor an NPC marked **Unraisable** (the NPC extra, or any effect setting `flags.sdm.unraisable` to `true`). Either one stops the power before it is cast — on the attack made with it or on its power roll — with a warning, and nothing is paid. A count that comes to 0 turns the whole action off, raising too.

A power summons with a *Power* trigger on *Always* (or on a result); a consumable with a Use action. **Compendium**: *Animate Corpse* turns the targeted corpse into a **Post-Mortal** zombie, or brings one (slow, as the book's clumsy dead; the Boneworked is fast, a Broken Shell very slow); overcharged, it asks: a higher-level one (level 2, or the wizard's if higher), or a specialized one from the **Post-Mortal Subtypes** table (Ancestor, Boneworked, Dieseler, Grateful Undead, Hive-Corpse, Infectious, Oozing, Smoker, Vessel, Wire-Ghoul — each with its NPC extras: Deathless, Rises Again (1-in-6 returns as a **Broken Shell**), Diesel Heart, Hive Link, Infectious Bite, Smoldering Touch…). *Raise Dead* raises the targeted corpse or brings a **Raised Dead**. Swap in your own creatures by dropping them on the powers' triggers. The summoner needs a token on the scene. Your game makes the creatures (you must be connected): each NPC is copied once per level into a **Summons** folder, and its tokens are unlinked, on the summoner's side and owned by the summoner's players. Change the NPC and the next summon brings its copy up to date (stats, token, items, effects). Summoned creatures carry a *Summoned* effect with its own icon (on the token, in the Effects tab and the effects panel: by whom, with what, how long) and a mark next to their name on the sheet. In a running fight they join it and roll initiative. The card lists who came and the rolls for how many and the level, with **Target** and **Dismiss all**; the Token HUD of a summoned token has **Dismiss** (you, and the players who own it or its summoner). Costs use what the item already has: uses, charges, the power's cost, a trigger cost.

## Item Piles

[Item Piles](https://github.com/fantasycalendar/FoundryVTT-ItemPiles) works with the system on its own (version 3.3.1 or later recommended for Foundry v14); the old *Item Piles: WTF* companion module is no longer needed — if it is still active, the system leaves the setup to it and reminds you to disable it.

- **Money** is the currency: gear whose size is in cash. Its name and image follow the *Currency name* and *Currency image* settings, also when you change them later (Item Piles keeps its own copy; the system updates it).
- **Loot** is gear; traits and burdens can't be dropped or traded. Items stack by name, type and size unit; quantity is the item's quantity and price its cost.
- Players looking at a merchant's item see its description.
- An item dropped on the map keeps its effects on: an item with an aura radiates it from the pile. Picking it up keeps them on, so the aura goes on radiating from whoever picked it up (readying or unreadying it afterwards switches them as usual). Items lying in a pile since before this version need to be dropped again once. A pile created by dropping any item takes its dropper's disposition (their token on the scene), so an aura for allies helps the dropper's side; change the pile token's disposition to change that. Your game sets it, so you need to be connected; dropping onto an existing pile changes nothing.
- Item Piles applies the system's setup the first time, and again only when the system's setup changes; what you adjust in Item Piles' own settings stays otherwise.

## Token Action HUD and the item API

**Token Action HUD SDM** (0.7.0 or later) has an **Item actions** group in the inventory: the item's usage roll, add / remove a charge, recharge, recharge with a hero die, animate / deanimate (players: request), deploy / recall a ride and the hallmark upgrade. Item rows are marked when single use, lit, upgradable or giving the current form (a paw), and consumables show what their Use does on hover. From 0.8.0, a **Forms** group (Inventory) ends the current form or takes one of the actor's forms; existing HUD layouts may need *Reset layout* to show it.

Modules and macros get the same through `game.sdm.api.items`: `actions(item)` (a list of `{ id, label, icon, run }`), `markers(item)` (`{ singleUse, lit, upgrade, form }`) and `describeUse(item)` (the Use tooltip text).

Forms through `game.sdm.api.forms`: `current(actor)` (`{ effect, name, img }` or null), `available(actor)` (the switched-off form effects it can take), `take(effect)` and `end(actor)`.
