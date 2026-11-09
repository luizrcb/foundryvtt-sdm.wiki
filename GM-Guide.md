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

The XP is added to each character's **Player XP** field. A chat message lists the before → after values.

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
