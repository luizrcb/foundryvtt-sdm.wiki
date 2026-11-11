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
- **[Experience, levels and upgrades](#experience-levels-and-upgrades)** and **[Animated items](#animated-items)** – see below.
- **Clickable rewards** in journals with [Text Enrichers](Text-Enrichers) (`[[give 2 hero_dice]]`, `[[award 100xp 50cash]]`…).

> 💡 Players' features act on **their assigned character first, then their selected token**. Make sure each player has a character assigned (Game Settings → Users, or see [Player Guide → Set your main character](Player-Guide#1-set-your-main-character)). As Referee you usually have no assigned character, so **select the token** before using a chat button or enricher.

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
| **Quick d6** | 1d6 | fast yes/no with nuance |
| **Bell Curve 2d6** | 2d6 | most results are "middle of the road" |
| **d10 Oracle** | 1d10 | more varied answers |
| **2d10 Fate** | 2d10 | fate-style answers |
| **2d12 Order & Chaos** | yellow d12 − teal d12 | order vs chaos, from −11 to +11, with a grade |
| **Skilled d20** | 1d20 | when a character's skill matters (use the modifier) |

4. Optional: **modifier** and **roll mode** (normal, advantage = roll twice and keep the highest, disadvantage = keep the lowest).
5. Roll. The chat card shows the dice, the **outcome**, a short **description** and, for some oracles, a **grade**. Results above or below the table are clamped to its first/last entry (the card says so).

The last oracle you used is remembered for next time.

---

## Experience, levels and upgrades

- **Only the Referee edits XP fields** (Player XP, character XP, NPC XP, hallmark XP). Players spend XP with **Invest XP** on their sheet.
- **Levels are derived from XP**: characters and hallmarks always; NPCs gain levels when their XP reaches the next level. Hallmark and NPC levels cannot be typed in (mount and vehicle levels still can).
- **NPCs** level up with the table they were created from (the generic table when there is none). Click the **cog** next to an NPC's level to see or change it; **Custom** means no table: levelling up only changes the level and you update the other values. The **Level Up** button (NPC title bar) also raises the NPC's XP to the new level. NPCs created at a level (random NPC, spawned from an item) start with that level's XP; above level 9 they get the maximum XP and only the Level Up button takes them higher. Hover an NPC's XP to see what it needs for the next level.
- **Level-up upgrades**: every level a character or hallmark gains leaves an upgrade for the player to choose (pulsing ↑ badge). Characters already above level 0 when this was added start counting from their current level.
- **Hallmark material costs**: XP pays for a hallmark upgrade ("the XP is the price"). If you want the material cost too (€5 × level for damage, €10 × level for defense, mod cost × number of mods or the item's cost if higher for a mod), have **Charge material cost** ticked when the upgrade is chosen; it is unticked by default. The chat and the progress history say whether it was paid, so a wrong choice can be undone and chosen again.
- **Undo**: open a character's **progress history** (clock button next to the level, or on a hallmark's sheet for just that hallmark). Entries are grouped by what they changed: the character, each hallmark, each pet. Each group has its own **Undo latest**, so undoing a hallmark upgrade doesn't touch the character or a pet. The Player XP, money (hallmark material cost) or pending upgrade comes back, and a removed level takes away the upgrades it gave that were not chosen yet. A pet goes back to the stats it had before that investment (level, life, defense, damage...); its current wounds stay. Donations are not undone here: the player who received one gives it back from their own history, while they still have that XP.
- **Character generator**: never gives the same trait twice. The first repeat improves what the character has instead (a skill goes up one rank, a trait becomes an expert skill), once per character.

---

## Animated items

Some items come to life. Give the item the **animated** feature (Features tab) and an **Animation** tab appears. Only the Referee edits it and animates the item.

**Animation tab**

| Field | Use |
|---|---|
| **NPC Table** | The table used for the creature's stats and level-ups (generic by default). **Custom**: no table, you set every value |
| **When animated** | **Walks away**: the item leaves the inventory (greyed out, no weight, unequipped). **Energy**: it stays in the inventory and keeps counting weight |
| **Level** | The creature's level, set by you. For a hallmark it is the hallmark's level (shown, not editable) |
| **Creature damage** (weapons only) | **Weapon**: the creature uses the weapon's damage, and a versatile weapon gives it a readied *Versatile damage* weapon. **Creature**: the damage below. **Automatic**: the weapon, except with the custom table |
| **Charges to animate** (items with charges) | Charges spent every time it is animated, e.g. a whip that spends one of its three souls. 0 = free. Without enough charges the item cannot be animated. The charge is the price: the creature does not wear the item, and every charge spent brings it back with full life |
| **Creature** | Life, defense, morale, bonus, damage, initiative, capacity, size and speed. **Fill from table** sets them from the table at the creature's level; if you never edited them, the first animation fills them |

**Turn back into the item when the combat ends**: tick it in the Animation tab and the creature is deanimated when the combat it fights in ends.

**Players** can click **Ask to animate** (Animation tab or right-click the item). You get a prompt to approve; approving animates the item and you place the token.

**Use an existing NPC**: drop an NPC from the sidebar or a compendium on the Animation tab. It becomes the item's creature (compendium NPCs are imported into the *Animated Items* folder), and its table and stats fill the tab. NPCs not made from a generator table use the **Custom** table.

**Animate** (Animation tab, or right-click the item in the inventory):

1. The creature is an NPC named after the item, owned by the character's players, in the **Animated Items** actor folder. It is created the first time and reused afterwards.
2. Place its token on the current scene (linked token, the players control it).

**Deanimate** (Animation tab, right-click the item, or the **box** button on the creature token's HUD): its tokens are removed from every scene and its life and stats go back to the item. The NPC stays in the folder for the next time.

**What the creature gets from the item**:
- a **notched** or **running low** item comes to life with at most half its life;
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

At **0 life** the creature falls and turns back into the item automatically. A **broken** or **run out** item cannot be animated until it is repaired or recharged (right-click in the inventory). Repairing or recharging the item heals its creature back to full life. The item never gets better on its own.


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
- Actor values derived during preparation (computed defense, max life…) are not ready yet when effects apply; stored values (level, abilities) are.

**Errors.** A reference that can't be resolved is left as it is (Foundry does not apply that change) and the browser console shows the effect, the reference and a hint.

## Powers on regular items

Any gear can hold a list of powers with the **album** feature, not only power albums:

- Adding the *album* feature gives the item an **Album** tab with **3** power slots (editable there). Drag powers onto the item sheet to add them.
- The **Projector** mod adds the *album* feature and **+1** power slot (repeatable). Removing the mod removes them.
- In the inventory, the image keeps the item's own roll (a weapon's damage, a power album's powers). The extra rolls of its features show as icons next to the name: a **sword** for the damage of a non-weapon with the *weapon* feature, a **book** for the powers of gear with the *album* feature.
- The item's tooltip lists its powers, and an animated item takes them along.
- In the **Album** tab: click a power in the list to see it, **d20** (on hover) to use it, **drag** to reorder or to take it out of the album (onto the sidebar, an actor or another album), **↑/↓ or W/S** to move between powers. The header has the level (− / +, from 0), duplicate, extract (Referee) and delete.
