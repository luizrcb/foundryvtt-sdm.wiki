# Player Guide

Everything a player needs to use the WTF system in Foundry.

- [1. Set your main character](#1-set-your-main-character)
- [2. Choose your sheet](#2-choose-your-sheet)
- [3. The character sheet](#3-the-character-sheet)
- [4. Rolling](#4-rolling)
- [5. Hero Dice](#5-hero-dice)
- [6. Items, traits and burdens](#6-items-traits-and-burdens)
- [7. Compendium Browser](#7-compendium-browser)
- [8. Dice Oracles](#8-dice-oracles)
- [9. Experience and leveling up](#9-experience-and-leveling-up)

---

## 1. Set your main character

Several features act on **"your" character** without asking which one: using Hero Dice from the chat, the buttons created by [Text Enrichers](Text-Enrichers), and others. The system finds that character in this order:

1. **The character assigned to your user** (User Configuration).
2. If you have no assigned character: **the first token you have selected** on the scene.

So you have two ways to play:

- **Recommended:** assign your main character once. It is always used, no token selection needed.
- **Or:** leave it empty and **select a token you own** on the scene before clicking the button.

> ⚠️ If you have an assigned character, it is used **even if you have another token selected**. To act with another character (for example a hireling), remove the assigned character or ask the Referee.

**How to assign it:**

1. In the **Players** list (bottom left of the screen), right-click your name.
2. Choose **User Configuration**.
3. In the **Character** tab, select your character and save.

The Referee can also do this for you in **Game Settings → Users**.

If nothing is found you will see an error like *"No character selected"*.

---

## 2. Choose your sheet

The system has two character sheets:

- **WTF Character Sheet V2** – the default sheet, focused on resources (abilities, Hero Dice, items, traits, burdens).
- **WTF Actor Sheet** – the classic sheet. Same rules and buttons, different layout.

To switch: open the character sheet → **⋮** menu in the title bar → **Configure Sheet** → pick the sheet. NPCs, caravans and items also use the V2 sheet by default and can switch back to the classic one the same way.

The new character sheet has two sizes; the **compress** button in the title bar toggles between the compact and the expanded layout. It opens compact. The classic character and caravan sheets also start compact, and remember your choice in your browser for each sheet: it only changes your own view, not what other players see.

---

## 3. The character sheet

### Play mode and edit mode

The **gear** button in the title bar toggles **Edit Mode / Play Mode**.

- **Play mode:** labels and icons roll; values used during play (life, current ability scores, cash, revenue…) stay editable.
- **Edit mode:** change base values: ability base scores, player and character XP, save target, power cost, attack configuration, your **tags** (see below), and (new sheet) name, species and profile fields.

**Tags** under your name say what your character *is* — machine, animal, vampire, undead, ghost, plant, and 251 more in the list, or any word you type. Tags your traits give show in italics (they go away when you remove the trait). In play mode they are only shown; edit mode adds and removes them. They matter when you use a consumable aimed at a kind of creature (only targets with one of its tags are affected — see the Referee's guide).

### Abilities

Each ability (STR, END, AGI, CHA, AUR, THO) has two values:

- **current** (left, editable) – it goes down when you take ability damage;
- **maximum** (right, grey) – base + bonuses. Hover it to see the breakdown.

Click the **ability label** to make an ability check. Each **icon** next to it makes a different roll:

| Icon | Roll |
|---|---|
| Ability icon (fist, heart, runner, clover, splotch, cloud) | Saving throw with that ability |
| Masks (CHA) | Reaction roll |
| Gauge (END) | Group chase roll |

### Attacks, Defeat and Corruption

- **Melee, Ranged, Fantascience, Oldtech** – click to roll that attack. The dialog's **With** list picks what you attack with: a readied weapon or power, a power trait (traits are always readied), an album's selected power, or **Unarmed Damage**, which fits any of the four attacks (close in melee — fists; short in the others — something thrown, a gesture, a device at hand) (left on —, the attack works as before). It sets the range warning and shows in the roll's title; if your target is one zone beyond its range, the dialog suggests disadvantage (you can change it). After the roll, the chat card has a **Roll damage** (or **Roll power**) button for that item; if you spend hero dice on the attack, the hero dice result has the button too. Rolled natural 20s in a row? The button shows the multiplier (×2, ×4…) and the damage dialog starts with it. Hero dice that bump a die to 20 count as natural 20s, so the hero dice result's button can show a bigger multiplier. In **Edit Mode** the gear icon on each attack opens its configuration: **default ability**, **favorite skill** and **favorite weapon or power** (preselected while it's readied; without one, the dialog suggests a readied item that fits the attack and reaches your target). On the new sheet the attack icon takes the colour of its configured ability.
- A ranged weapon with a **melee mode** (a gun that works as a club) is listed in a **Melee** attack as "Gun (club)": swing it with its melee damage, no ammo spent. Its damage dialog from the sheet has a **Melee (club)** button too.
- **Defeat** and **Corruption** roll on their tables. A corruption roll is 2d6 plus your Aura and any trait's bonus — *Glowing Skeleton* adds 3 × its rank (+3 at rank 1) — and your burdens count against it.

### Life, defense and money

- **Life** current / maximum. Borrowed and temporary life appear when enabled. On the map, temporary life is a blue segment after life on the token's life bar; the Token HUD has a small blue box to change it (a number sets it, +N / −N changes it), and the combat tracker shows it as "+N". The **bed** icon next to the label is a week of rest: regain all life, fully restore one ability, or remove one burden (the Referee confirms).
- **Dead**: when the character dies, the life card becomes a *Dead* card — click **Roll relife** to choose how they come back (body, head, jewel or shattered husk). The portrait turns grey with a skull and a red *Dead* badge sits by the name until they are back.
- **Defense**: physical, mental and social, plus the **save target**.
- **Speed** (right of *Defense*): how many zones you cross per round — Normal is 1 zone, Slow 1 zone every 2 rounds. Hover it for the meaning; it turns red when something slows you. Change it in Edit Mode. See [Movement and range zones](GM-Guide#movement-and-range-zones).
- **Revenue, expense, wealth and debt**. Wealth is calculated; hover it to see cash, inventory value and total.

---

### Portrait and token

Changing the character's image or name also changes its token's image and name (the prototype token), as long as they were the same before. A token with its own art or name keeps it. Tokens already on a scene are not changed.

### Playing a weapon and its bearer

You play two characters: the weapon (the mind) and its bearer (the body). Once your Referee pairs them, play from the **bearer**: its sheet and token roll the weapon's charisma, aura and thought, and attack with the weapon's form (a copy in its inventory). Cast the weapon's powers and spend its XP from the **weapon**'s sheet — the bar at the top of either sheet opens the other. When the bearer dies, another character can carry you: drop them on the weapon's sheet.

### After death

When your character dies, the chat may offer **Continue as…**: pay for relife, or go on as what death left — a **ba-zombie** (your body walks), an **echo** (only your personality, in an object someone carries) or an **Ultra** (a body-hopping spirit). You keep your level and XP, and roll how death changed you.

## 4. Rolling

Clicking a roll usually opens a dialog where you can add modifiers, choose advantage/disadvantage, etc. Results go to the chat. Roll cards show a title with what went into the roll (ability, skill, modifiers), the total with its dice (click it for the breakdown), and the outcome against the target or save target in a colored strip. The main action (Roll damage) is the filled button; Use Hero Dice sits in the card's footer. Damage cards have buttons to apply the damage to your targeted tokens (or, with none targeted, the selected ones): full, half, double, or as healing — only tokens you own; the Referee applies to the others. With *Apply damage automatically* on (the Referee's choice), damage rolled from the Roll damage button of an attack that hit — or with a token targeted — is applied to that target at once; the card says so and you (or the Referee) can Undo it.

**Damage types** — Your weapon's damage and your powers' rolls can say what they are: blunt, slashing, piercing, fire, cold, electric, acid, radiant, poison, sonic, psychic, stuckforce (*radiation is radiant*). The card shows it (`1d8 · Slashing`), the *Roll damage* button of an attack too, and the line of what was applied says "4 fire damage applied to Goblin". A target that resists the type takes less (half), only the roll's minimum, or nothing at all — or twice as much; the card's numbers and its Undo already come with the final amount, and your attack card's *Resistances* chip shows what the enemy resists. Your readied gear, your traits and your effects can resist types too: on an item's **Effects** tab, *Immune*, *Minimum*, *Half* and *Double* take a type or a group (*physical*: blunt, slashing, piercing; *energy*: fire, cold, electric, acid) — see the Referee's guide.

d20 roll dialogs (attacks, ability checks, saves, relife, group chase) have a **Bonus / penalty** row under the Modifier with the book's typical modifiers: **+1 / −1** (tiny), **+3 / −3** (moderate, as much as a skill), **+6 / −6** (significant), **+1d6 / −1d6** (random, for muddled situations) and **Adv / Dis** (advantage / disadvantage) — bonuses on the first line, penalties under them. A click fills the Modifier (or the roll mode); another click clears it. The Referee decides which applies.

Roll dialogs show **what will be rolled** at the top (attacks, ability checks, damage, powers, saves, reaction, corruption, defeat, group chase, relife and NPC morale) (for a versatile weapon one line per hand; for a power, the overcharge too; for reaction, one per button), and it changes as you pick options: a damage boost that replaces or adds damage shows there before you pay it.

- **Shift + click** – roll immediately, skipping the dialog. (The client setting *Reverse Shift key* inverts this: rolls skip the dialog by default and Shift opens it.)
- **Ctrl + click** – blind roll to the Referee.

Messages that not everyone sees say so: **Blind** (only the Referee sees the result), **Referee only** or **Private** — in a card's title, or next to the sender's name on other messages. Public messages show nothing.

Weapons and powers in your inventory can be rolled directly: hover the item image, it turns into a **d20** – click it.

**Range:** target an enemy (hover its token and press `T`) before rolling an attack, weapon damage or power: the dialog shows which zone it is in (close, short, medium, long) and warns if your weapon or power doesn't reach. Attack dialogs also list your readied weapons and powers that reach it. The ruler icon in your token's HUD (right-click the token) shows the zones around you on the map, and dragging your token colors the path by how many rounds the move takes. In combat, if the path leaves an enemy's reach, the ruler warns you ("leaves Bob's reach"): moving away carelessly can give that enemy a free attack, so go around or tell the Referee you withdraw carefully. It also warns when you step into the reach of an enemy with a reach weapon: it strikes first.

**Areas:** attacking with an item that has an area (a grenade, a blast) asks you to place the area first: move it (it snaps to grid intersections and shows the squares it covers; a cone or line points from your token in one of eight directions), click to place it, then the attack is rolled. Everyone on those squares is checked against your attack (or saves, for areas resolved by a save), the hits become your targets, and **Roll damage** on that card hits all of them at once. **Reposition area** places it again. Using a consumable with an area asks you to place it first.

**Zones at a glance:** hold **Z** to see the zones around your selected token (or your character's token); let go and they disappear. Change or remove the key in the system's Client Settings menu; hovering the zones button in the Token HUD shows it.

---

## 5. Hero Dice

Hero Dice are shown on the sheet (current / maximum).

**After a roll** – to improve a roll already in the chat:

1. Click **Use Hero Dice** on the chat card.
2. Choose how many dice to spend and the mode:
   - **Increase** – boost the result;
   - **Decrease** – suppress the result (dice floor at 1 and never explode).
3. The Hero Dice result is posted and your Hero Dice are reduced.

**Initiative**: every initiative card of the round (your group's roll, the enemies', a single roll) has **Use Hero Dice** until the round's first turn ends — raise yours, or lower theirs with *Decrease*. The new total goes to everyone that roll set (a group keeps its order), and the tracker re-sorts.

Every roll card keeps its own **Use Hero Dice** button — an attack and the use that follows it are changed independently — and a card keeps it until its dice are changed: the result card then takes over, and more dice can be spent on it, acting on the dice as the previous ones left them.

**Save requests**: when something lets you save against a condition, a card asks you to roll, with a button per ability (★ the suggested one) and a difficulty list (Standard by default). If the Referee says the save is easier or harder, pick it in the list before you roll; the save card shows the difficulty you rolled at.

**Natural 20** (if the Referee turns it on): a natural 20 on an ability check, save or attack gives a Hero Die — to you, or to every player's character — up to the maximum. The card says "+1 hero die".

The dice are spent from **your main character** (see [section 1](#1-set-your-main-character)). Tourist Dice, when enabled, can be spent the same way.

**From the sheet** (click on the Hero Dice):

- **Left-click** – roll Hero Dice for **healing**. The card's **Heal** button gives the life to your character (the Referee can undo it); the −N / ½ / ×2 / heal buttons apply the result to the targeted tokens (or the selected ones) instead.
- **Right-click** – spend Hero Dice **without rolling**, adding them to the shared **Bonus Hero Dice pool**. The pool is added to the next Hero Dice roll anyone makes, and then resets.

Blood Dice and Tourist Dice, when enabled for a character, have their own counters and buttons.

---

## 6. Items, traits and burdens

The inventory has three columns:

- **Items** – limited item slots (e.g. `[4/12]`).
- **Traits** – limited trait slots.
- **Burdens** – usually empty. When you carry more items or traits than you can, the extra go here and give penalties (up to 20 burdens). Some burdens are their own thing (afflictions, curses…).

Row controls:

- **Image** – for weapons, powers and power albums, hover → d20 → roll (readied items).
- **Hand icon** (readied items only) – **Use** a consumable: it applies to your targeted tokens (or the selected ones, or yourself), restores what it restores and sends the effects its Use actions name (remove them from the effects list when they end). Hover the icon to see what it does.
  - A **golem**'s trait Use encodes a **skill lemma**: type the activity you observed and "Lemma: <activity>" goes to your inventory (one slot). While you carry it you are skilled (+3) in it — it shows with your skills in every roll — and it can't be improved. Any gear can grant a skill like this (skill chips, manuals).
  - A **trait with a Use** (Fleshburn, Bone Affinity, Enthrall Human…) has the hand icon too: it costs your life (never below 1), hero dice or ability points, as it says, and its uses counter limits it. It is never used up.
- **Flame** – the item is lighting your token; click to put it out. A light source that isn't lit shows a faded flame: click it to light it (also from the flame button on your token's HUD or the item's right-click menu).
  - To leave a lit item where you stand (a torch on the floor), right-click it → **Leave it here (on the map)**, or use the flame on your token's HUD. With Item Piles it becomes a pile that keeps shining and anyone can pick it up; otherwise its image marks the spot, its row in your inventory turns grey (it weighs nothing while there), and **Pick up** on your token's HUD brings it back when you're next to it. It comes back lit and costs nothing — only lighting it does.
- **Counters** (e.g. *Kills 2*) – click for +1, right-click for −1; right-click the item to reset them. An **hourglass** and a number: it is cooling down, back in that many rounds or turns (also in the effects panel).
- **Paw** – you are in this item's form (a shapeshifter's trait). Right-click the item → **Take form** / **End form**, or use the paw on your token's HUD.

Your character can also have counters of its own (Effects tab → add counter); they appear as chips under your name in the header: click for +1, right-click for −1.
- **Sword / book icons** – extra rolls an item's features add: a **sword** rolls the damage of a non-weapon with the *weapon* feature (e.g. a power album that is also a weapon), a **book** opens the powers of gear with the *album* feature (e.g. a sword with the Projector mod).
- **Name** – opens the item. **Right-click** the row for more options.
- **Shield** – equip / unequip.
- **Hands** – the hand count in the inventory header is what your readied gear takes of the hands you have (edit your own hands in Edit Mode; it turns red when over). Two-handed weapons take 2, shields 1, and what you hold while using it 1 (a lantern, a tool, a book, a lens; a musical instrument 2); equipping over the limit offers to unequip just what's needed, and keeping it suggests disadvantage on your attacks and damage. An unreadied two-handed item shows a 2H tag.
- **Arrows** – transfer the item to another actor (character or caravan).
- **Arrow next to a container** – open/close the container.
- Labels such as **RE 7** (replenish) or charges `(2/12)` show item resources. A battery icon means **running low** (one use left: the next use runs it out) or **run out** (recharge or replenish it first). Hover an item to see its stats and the start of its description. A **starting kit** shows how many items are left to unpack, e.g. `(3)`.
- A **ghost** icon marks an [animated item](GM-Guide#animated-items) that is currently a creature on the scene. If it walked away, its row is **greyed out** and it does not count weight until it comes back. An item that can be animated shows a **faded ghost** before its charges: click it (or right-click → **Ask to animate**) to ask the Referee.
- A **pulsing ↑ badge** on a hallmark item means it has a [level-up upgrade](#choosing-level-up-upgrades) to choose.
- **Right-click** an item inside a container → **Remove from Container** takes it out (same as dragging it to an empty spot).

**Features tab** (item sheet): the features are locked so you don't tick one by mistake; click the pencil to change them. It locks again when you click it or change tab.

Drag items from the sidebar, the compendiums or the Compendium Browser onto the sheet. Drag within the sheet to reorder or to put items in containers.

**Pets** are items (gear or trait) linked to an NPC or character: drop the actor on the pet item's sheet. A pet from the compendium (e.g. Pet Bird) comes with its creature: when you add it to your character, the Referee's game brings in your own copy of the creature (Pets folder, you own it, friendly) and links it. An actor dropped from a compendium is brought in the same way. Deleting the pet item deletes that copy and its tokens, unless another item still uses it; pets you linked by hand are never deleted.

---

## 7. Compendium Browser

Open it from the **book** button in the sheet title bar, or with **Shift+B** (change the key, or remove it, in the system's Client Settings menu or in Configure Controls).

- Tabs by category (Items, Weapons, Armors, Wards, Powers, Traits, Transport).
- Search by name, description, features and categories.
- Filters in the sidebar; active filters appear as chips above the results (click **×** to remove one, or **Clear filters**).
- **Sort by** name, cost, size or source.
- Search runs when you press **Enter**, click the search button or leave the field (not while typing).
- **Click** a card to open the item, **drag** it onto a sheet to add it, **right-click** to view or share it in the chat. The Referee's right-click also has **Add to selected token**: name, image and a price (the item's cost, editable; empty is free) taken from that actor's cash.

---

## 8. Dice Oracles

The **dice** button in the **Token Controls** (left toolbar), or **Dice Oracles** in the WTF tab of the sidebar, opens the Dice Oracles. Players and the Referee can use it. The answer is the card's heading, and on every oracle higher is better. For **Skilled d20**, put your ability or skill in the modifier. See [GM Guide → Dice Oracles](GM-Guide#dice-oracles).

---

## 9. Experience and leveling up

### Player XP and character XP

- **Player XP** is the experience you earned and have not spent yet. The Referee gives it (for example with *Give Experience* or `[[award 300xp]]`).
- **Character XP** is what your character has, and it sets the **level**. Hover it to see how much XP is missing for the next level.
- Players cannot type in XP fields (Player XP, character XP, NPC XP, hallmark XP). Only the Referee can. You spend XP by **investing** it.

### Investing XP

Click the **↑ circle** next to **Player XP** on your character sheet. Choose:

| Invest in | What happens |
|---|---|
| **Character** | Character XP goes up; at each new level the character gains 4 life and 1 Hero Die |
| **A hallmark item** | The hallmark's XP goes up and its level follows it |
| **A pet** | NPCs linked by your pet items, or NPCs you own. They level up with their NPC table |
| **Another player** (donate) | The XP goes into **their Player XP**, for them to invest |

Each target shows its level and how much XP it needs to level up. Every investment is recorded in the chat.

Investing in something you do not own (a donation, or a pet owned by someone else) is applied by the Referee, so a Referee must be online.

### Choosing level-up upgrades

Every level your character or one of your hallmarks gains leaves an **upgrade to choose**: a pulsing **↑ badge** appears next to the level (and on the hallmark in your inventory). Choose it whenever you want; the badge counts how many are waiting. Click it:

**Character** – pick one:

1. **A new trait, power or pet**: drag a trait (powers and pets too; a power or pet item is gained as a trait) from a compendium, the sidebar or another sheet into the dialog, tick **Random trait**, or type the name of a **brand new one** and pick its type (Trait, Power or Pet). It is created empty; open it afterwards to write its description, or link the pet's NPC.
2. **Improve a trait**: skilled → expert → master (up to builder if the Referee enabled the extended skill ranks). A plain trait counts as skilled, so it becomes an **expert** skill. Gear that grants a skill is listed too when it can be improved (a manual; never a lemma).
3. **+1 to an ability score**.

**Hallmark** – pick one:

1. **+1 to every damage die** (weapons): `2d4` becomes `2d4+2`. Material cost: **€5 × item level**.
2. **+1 defense** (armor, shields, wards). Material cost: **€10 × item level**.
3. **A mod as the upgrade**: drag a mod from the **Mods & Effects** compendium (or from another item). The item gains it as its level upgrade, so it **does not use a mod slot** (it is listed with the hallmark's upgrades). Material cost: **mod cost × number of mods on the item**, or the item's cost if higher. If the item cannot take that kind of mod, or the cost is charged and there is not enough cash, nothing is spent.
4. **A new item feature**: pick one of the features the item does not have yet (e.g. glowing).
5. **A new trait**: give it a name and a description, e.g. *Lich-bane: double damage against liches*. It is added to the item as an effect, so the Referee can give it real changes later.
6. **A power**: drag a power in. It goes into the item's album (the album gains a slot; an item without an album gets one with a single slot).

The hallmark's sheet lists everything it gained (click a trait to read its description); hovering the hallmark star in the inventory shows the same list. Undoing an upgrade in the progress history removes only what that upgrade added.

XP pays for the upgrade. The material cost is only taken from your character's cash when **Charge material cost** is ticked (unticked by default; the Referee decides). The chat and your progress history say whether it was paid.

### Progress history

The **clock** button next to the **Level** lists every XP investment and every upgrade chosen by your character, its hallmarks and pets, grouped by what changed (a hallmark's sheet has its own clock button). If something was chosen by mistake, ask the Referee: they undo each group on its own, latest entry first, and the XP, money or upgrade comes back.

Player XP someone **donated** to you shows under **Donations received**. Click **Give back** to return it to them, as long as you still have that XP in your pool.

Weapon and defense upgrades are kept in an effect called **Hallmark upgrades** on the item; the base damage field is locked while it is active, as with any field changed by an effect.


## 10. Vision

The **glasses** button in your token's HUD opens the Vision menu: what your token sees, and what it senses.

- **Vision** — **Basic Vision** (your own eyes) or any look your effects and your form give you: heat, electromagnetic, echolocation, darkvision, the seismic look… A look brings its own sense with it.
- **Senses** — the ones without a look of their own (blood, blindsight, tremors, see all, sense all…) as switches. A sense that is off doesn't count in attacks either: an invisible or hidden creature keeps its advantage over you.

Your choice is per token and remembered. Several effects can give you vision at once; the menu lists all of their looks. When an effect ends, the token falls back to the look the other effects ask for, or to its own.

The same senses find hidden things on the map: a rune, a hidden door or an area that only appears for whoever finds it with one of them (the Referee marks them in their sheets).
