# SDM Text Enrichers – User Reference

This document lists all clickable text shortcuts (enrichers) available in your Foundry VTT world.
Type these patterns anywhere that supports rich text (journals, chat, item descriptions, etc.) – they will automatically turn into interactive buttons.

## Save Roll

**Pattern:**
`[[save <target> <STAT>]]`, `[[save <difficulty> <STAT>]]` or `[[save request <difficulty> <STAT>]]`
Optional custom label: `[[save 12 tho]]{Resist fear}`

- `<target>` – Exact target number (e.g., `15`)
- `<difficulty>` – One of: `veryEasy`, `easy`, `standard`, `hard`, `veryHard` (or with spaces: `very easy`, `hard`…). A shift of −4, −2, 0, +2 or +4 to the actor’s own save target
- `<STAT>` – Three‑letter ability code: `str`, `end`, `agi`, `cha`, `aur`, `tho`
- `request` – Posts a save-request card to the owners of the targeted tokens (else selected tokens, else the assigned character); characters pick an ability on the card, NPCs roll automatically

**Examples:**
`[[save 15 agi]]` → Button: “Save 15 Agility”
`[[save hard end]]` → Button: “Save Hard Endurance”
`[[save 12 tho]]{Resist fear}` → Button: “Resist fear”
`[[save request hard end]]{Resist the gas}` → Button: “Resist the gas”

**Action:** Rolls a saving throw using the user’s assigned character (or first selected token) against the given target or difficulty. With `request`, the owners of the targeted tokens get the system’s save card instead.

---

## Condition

**Pattern:**
`[[condition <id> [rounds] [save [ability] [difficulty]]]]` or `[[condition remove <id>]]`
Optional custom label: `[[condition burning 3]]{Catch fire}`

- `<id>` – Status condition id (e.g., `burning`, `poison`, `stun`, `prone`; the same ids as the conditions on the Token HUD)
- `<rounds>` (optional) – Number of rounds it lasts (omitted or `0`: until removed)
- `save [ability] [difficulty]` (optional) – Each target saves first (ability code and difficulty as above); a failed save puts the condition on, and characters get a save-request card
- `remove` – Removes the condition instead of applying it

**Examples:**
`[[condition burning]]` → Button: “Apply Burning”
`[[condition burning 3 save end hard]]` → Button: “Apply Burning · 3 rounds”
`[[condition remove burning]]` → Button: “Remove Burning”

**Action:** Applies or removes the condition on the targeted tokens, else the selected tokens, else the user’s assigned character. A save carries the condition’s rounds and difficulty.

---

## Corruption Roll

**Pattern:**
`[[corruption roll]]` or `[[corruption roll]]{custom text}`

**Examples:**
`[[corruption roll]]` → Button: “Roll Corruption”
`[[corruption roll]]{Test the taint}` → Button: “Test the taint”

**Action:** Performs a corruption roll for the selected actor.

---

## Defeat Roll

**Pattern:**
`[[defeat roll]]` or `[[defeat roll]]{custom text}`

**Examples:**
`[[defeat roll]]` → Button: “Roll Defeat”
`[[defeat roll]]{Check morale}` → Button: “Check morale”

**Action:** Performs a defeat roll for the selected actor.

---

## Dice Management (hero_dice, blood_dice, tourist_dice)

**Pattern:**
`[[give <amount> <dice_type>]]` or `[[take <amount> <dice_type>]]`
Optional custom label: `[[give 1 hero_dice]]{My button}`

- `<amount>` – Number of dice to add or remove
- `<dice_type>` – One of: `hero_dice`, `blood_dice`, `tourist_dice`

**Examples:**
`[[give 2 hero_dice]]` → Button: “+2 Hero Dice”
`[[take 1 blood_dice]]{Spend Blood}` → Button: “Spend Blood”

**Action:** Adds or removes the specified dice resource from the selected actor. A chat summary is posted.

---

## Rollable Table (with optional ability/modifier)

**Pattern:**
`[[table <ref> <ability?> <modifier?>]]{custom text?}`

- `<ref>` – A RollTable UUID (`RollTable.xxx`), `@UUID[RollTable.xxx]`, a world table id, or its name (quote names with spaces: `"Random Encounters"`)
- `<ability>` (optional) – Three‑letter ability code (`str`, `end`, `agi`, `cha`, `aur`, `tho`) – adds actor’s current ability value to the roll (an NPC adds its bonus)
- `<modifier>` (optional) – A signed number like `+2` or `-1` – added to the roll
- Custom label can be added with `{...}` after the closing `]]`

**Examples:**
`[[table 123e4567-e89b-12d3-a456-426614174000]]` → Button: “Roll Table”
`[[table abc123 str]]` → Button: “Roll Table STR”
`[[table "Random Encounters" agi +2]]{Acrobatics mishap}` → Button: “Acrobatics mishap”

**Action:** Resolves the table by UUID, id or world table name, rolls its formula plus the ability value (if given) and the numeric modifier, then draws a result and outputs it to chat.

---

## Cash Management

**Pattern:**
`[[give <amount> cash]]` or `[[take <amount> cash]]`
Optional custom label: `[[give 50 cash]]{Pocket money}`

- `<amount>` – Positive integer (cash units)

**Examples:**
`[[give 100 cash]]` → Button: “Give 100 cash” (green icon)
`[[take 20 cash]]{Pay toll}` → Button: “Pay toll” (red icon)

**Action:** Adds or removes cash from the selected actor’s inventory. Cash is stored as “gear” items with unit `cash`. A chat summary is posted.

---

## Player Experience

**Pattern:**
`[[give <amount> xp]]` or `[[give <amount> experience]]`
Optional custom label: `[[give 200 xp]]{Level up reward}`

- `<amount>` – Positive integer

**Examples:**
`[[give 150 xp]]` → Button: “Give 150 XP”
`[[give 300 experience]]{Quest completion}` → Button: “Quest completion”

**Action:** Adds the specified XP to the selected actor’s `player_experience` field (or `experience` for non‑characters). A chat summary is posted.

---

## Damage and Healing

**Pattern:**
`[[damage <expression> [type]]]` or `[[healing <expression>]]`
Optional custom label: `[[damage 2d6+4 fire]]{Fire trap}`

- `<expression>` – Any valid dice expression (e.g., `2d6+4`, `1d8`, `3d10`)
- `<type>` (optional, damage only) – Damage type: `blunt`, `slashing`, `piercing`, `fire`, `cold`, `electric`, `acid`, `radiant`, `necrotic`, `poison`, `psychic`, `sonic` or `stuckforce`

**Examples:**
`[[damage 2d6+4]]` → Button: “Damage 2d6+4”
`[[damage 2d6+4 fire]]` → Button: “Damage 2d6+4 (Fire)”
`[[healing 1d8]]{Potion}` → Button: “Potion”

**Action:** Rolls the damage or healing expression, posts a damage card and applies it to the targeted tokens, else the selected tokens, else the user’s assigned character (unless a caravan). A typed damage goes through the target’s resistance; the card keeps each applied line with an Undo. Only tokens the user owns are changed (the Referee changes all).

---

## Award (Combine XP, Cash and Dice)

**Pattern:**
`[[award <xp>xp <cash>cash]]`, `[[award <xp>xp]]`, `[[award <cash>cash]]`, `[[award <amount> <dice_type>]]`
Optional custom label: `[[award 100xp 50cash]]{Quest reward}`

- `<xp>` – Amount of XP to give
- `<cash>` – Amount of cash to give
- `<dice_type>` – One of: `hero_dice`, `blood_dice`, `tourist_dice`

**Examples:**
`[[award 100xp 50cash]]` → Button: “Award 100 XP + €50”
`[[award 100xp 50cash 1 hero_dice]]` → Button: “Award 100 XP + €50 + 1 Hero Die”
`[[award 75cash]]{Bounty}` → Button: “Bounty”
`[[award 70xp]]` → Button: “Award 70 XP”

**Action:** Awards XP, cash and the listed dice resources to the user’s assigned character (or first selected token) in a single click. Each resource posts its own chat summary. Caravans receive only the cash.

---

## General Notes

- Single-actor enrichers act on the **user’s assigned character** or, if the user has none, on the **first selected token** (see [Player Guide → Set your main character](Player-Guide#1-set-your-main-character)).
- Damage/healing, conditions and save requests act on the **targeted tokens**, else the selected tokens, else the assigned character.
- If no valid actor is found, a warning is shown.
- Custom labels (`{your text here}`) replace the default button text but keep the same icon.
- Spaces inside `[[ ... ]]` are flexible – you can use extra whitespace for readability.
- Commands ignore letter case, and clicking either the icon or the text activates the link.
