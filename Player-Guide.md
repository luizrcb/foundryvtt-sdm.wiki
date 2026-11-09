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

The new character sheet has two sizes; the **compress** button in the title bar toggles between the compact and the expanded layout.

---

## 3. The character sheet

### Play mode and edit mode

The **gear** button in the title bar toggles **Edit Mode / Play Mode**.

- **Play mode:** labels and icons roll; values used during play (life, current ability scores, cash, revenue…) stay editable.
- **Edit mode:** change base values: ability base scores, player and character XP, save target, power cost, attack configuration, and (new sheet) name, species and profile fields.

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

- **Melee, Ranged, Fantascience, Oldtech** – click to roll that attack. In **Edit Mode** the gear icon on each attack opens its configuration: **default ability** and **favorite skill**. On the new sheet the attack icon takes the colour of its configured ability.
- **Defeat** and **Corruption** roll on their tables.

### Life, defense and money

- **Life** current / maximum. Borrowed and temporary life appear when enabled.
- **Defense**: physical, mental and social, plus the **save target**.
- **Revenue, expense, wealth and debt**. Wealth is calculated; hover it to see cash, inventory value and total.

---

## 4. Rolling

Clicking a roll usually opens a dialog where you can add modifiers, choose advantage/disadvantage, etc. Results go to the chat.

- **Shift + click** – roll immediately, skipping the dialog. (The client setting *Reverse Shift key* inverts this: rolls skip the dialog by default and Shift opens it.)
- **Ctrl + click** – blind roll to the Referee.

Weapons and powers in your inventory can be rolled directly: hover the item image, it turns into a **d20** – click it.

---

## 5. Hero Dice

Hero Dice are shown on the sheet (current / maximum).

**After a roll** – to improve a roll already in the chat:

1. Click **Use Hero Dice** on the chat card.
2. Choose how many dice to spend and the mode:
   - **Increase** – boost the result;
   - **Decrease** – suppress the result (dice floor at 1 and never explode).
3. The Hero Dice result is posted and your Hero Dice are reduced.

The dice are spent from **your main character** (see [section 1](#1-set-your-main-character)). Tourist Dice, when enabled, can be spent the same way.

**From the sheet** (click on the Hero Dice):

- **Left-click** – roll Hero Dice for **healing**.
- **Right-click** – spend Hero Dice **without rolling**, adding them to the shared **Bonus Hero Dice pool**. The pool is added to the next Hero Dice roll anyone makes, and then resets.

Blood Dice and Tourist Dice, when enabled for a character, have their own counters and buttons.

---

## 6. Items, traits and burdens

The inventory has three columns:

- **Items** – limited item slots (e.g. `[4/12]`).
- **Traits** – limited trait slots.
- **Burdens** – usually empty. When you carry more items or traits than you can, the extra go here and give penalties (up to 20 burdens). Some burdens are their own thing (afflictions, curses…).

Row controls:

- **Image** – for weapons and powers, hover → d20 → roll.
- **Name** – opens the item. **Right-click** the row for more options.
- **Shield** – equip / unequip.
- **Arrows** – transfer the item to another actor (character or caravan).
- **Arrow next to a container** – open/close the container.
- Labels such as **RE 7** (replenish) or charges `(2/12)` show item resources.

Drag items from the sidebar, the compendiums or the Compendium Browser onto the sheet. Drag within the sheet to reorder or to put items in containers.

---

## 7. Compendium Browser

Open it from the **book** button in the sheet title bar, or with **Ctrl+Shift+B**.

- Tabs by category (All Items, Weapons, Armors, Wards, Powers, Traits, Transport).
- Search by name, description, features and categories.
- Filters in the sidebar; active filters appear as chips above the results (click **×** to remove one, or **Clear filters**).
- **Sort by** name, cost, size or source.
- **Click** a card to open the item, **drag** it onto a sheet to add it, **right-click** to view or share it in the chat.

---

## 8. Dice Oracles

The **dice** button in the **Token Controls** (left toolbar) opens the Dice Oracles. Players and the Referee can use it. See [GM Guide → Dice Oracles](GM-Guide#dice-oracles).
