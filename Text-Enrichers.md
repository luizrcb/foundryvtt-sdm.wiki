# SDM Text Enrichers – User Reference

This document lists all clickable text shortcuts (enrichers) available in your Foundry VTT world.
Type these patterns anywhere that supports rich text (journals, chat, item descriptions, etc.) – they will automatically turn into interactive buttons.

## Save Roll

**Pattern:**
`[[save <DC> <STAT>]]` or `[[save <DC> <STAT>]]{custom text}`

- `<DC>` – Target number (e.g., `15`)
- `<STAT>` – Three‑letter ability code: `str`, `end`, `agi`, `cha`, `aur`, `tho`

**Examples:**
`[[save 15 agi]]` → Button: “Save 15 Agility”
`[[save 12 tho]]{Resist fear}` → Button: “Resist fear”

**Action:** Rolls a saving throw using the selected actor’s ability modifier against the given DC.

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
`[[table <uuid> <ability?> <modifier?>]]{custom text?}`

- `<uuid>` – Full UUID of a RollTable document (e.g., `Scene.xxx.Table.yyy`)
- `<ability>` (optional) – Three‑letter ability code (`str`, `end`, `agi`, `cha`, `aur`, `tho`) – adds actor’s current ability value to the roll
- `<modifier>` (optional) – A signed number like `+2` or `-1` – added to the roll
- Custom label can be added with `{...}` after the closing `]]`

**Examples:**
`[[table 123e4567-e89b-12d3-a456-426614174000]]` → Button: “🎲 Roll Table”
`[[table abc123 str]]` → Button: “🎲 Roll Table STR”
`[[table abc123 agi +2]]{Acrobatics mishap}` → Button: “Acrobatics mishap”

**Action:** Rolls the table’s formula, adds the ability value (if given) and the numeric modifier, then draws a result from the table and outputs it to chat.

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
`[[damage <expression>]]` or `[[healing <expression>]]`
Optional custom label: `[[damage 2d6+4]]{Fire trap}`

- `<expression>` – Any valid dice expression (e.g., `2d6+4`, `1d8`, `3d10`)

**Examples:**
`[[damage 2d6+4]]` → Button: “Damage 2d6+4”
`[[healing 1d8]]{Potion}` → Button: “Potion”

**Action:** Rolls the damage or healing expression, shows the result in chat, then applies the value to the selected actor (damage reduces health, healing restores it).

---

## Award (Combine XP and Cash)

**Pattern:**
`[[award <xp>xp <cash>cash]]` or `[[award <xp>xp]]` or `[[award <cash>cash]]`
Optional custom label: `[[award 100xp 50cash]]{Quest reward}`

- `<xp>` – Amount of XP to give
- `<cash>` – Amount of cash to give

**Examples:**
`[[award 100xp 50cash]]` → Button: “Award 100 XP + 50 cash”
`[[award 75cash]]{Bounty}` → Button: “Bounty”
`[[award 70xp]]` → Button: “Award 70 XP”

**Action:** Awards both XP and cash to the selected actor in a single click. Each resource posts its own chat summary.

---

## General Notes

- All enrichers act on the **user’s assigned character** or, if the user has none, on the **first selected token** (see [Player Guide → Set your main character](Player-Guide#1-set-your-main-character)).
- If no valid actor is found, a warning is shown.
- Custom labels (`{your text here}`) replace the default button text but keep the same icon.
- Spaces inside `[[ ... ]]` are flexible – you can use extra whitespace for readability.
