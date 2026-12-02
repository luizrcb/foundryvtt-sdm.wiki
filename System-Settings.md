# System Settings

Open **Game Settings** (gear icon in the sidebar) → **Configure Settings** → **When Time Fades** in the left list. The system has two menus:

| Menu | Scope | Who |
|---|---|---|
| [Client Settings](#client-settings) | client | everyone |
| [World Settings](#world-settings) | world | Referee |

Two more menus there are the Referee's: **Add WTF animations** (the [visual effects](GM-Guide#visual-effects) presets, with the list of effects modules) and **FXMaster looks** ([FXMaster](GM-Guide#fxmaster): particles, flashes and weather).

- **Client** settings are per user and per browser: each player sets their own.
- **World** settings are shared and only the Referee sees and changes them. They are one window with tabs: [Rules](#rules), [Characters](#characters), [Combat & movement](#combat--movement), [NPCs](#npcs), [Systems](#systems), [Caravan & money](#caravan--money) and [Advanced](#advanced). Each tab has sections (click a section's title to collapse it). **Save** stores every tab; **Reset** only resets the tab in view.
- ⟳ means the world (or the client, for client settings) **reloads** when the value changes.

---

## Client Settings

Each user's own preferences.

| Setting | Default | What it does |
|---|---|---|
| **Reverse Shift Key** | off | Normally clicking a roll opens the roll dialog and **Shift+click** rolls immediately. When on, it is the opposite: clicks roll immediately and **Shift+click** opens the dialog. |
| **Chromatype** ⟳ | teal | Your accent colour for the whole interface: input underlines, active tabs, highlights, scroll bars, the pause icon… (29 colours, listed alphabetically in your language). The dot next to it shows the colour you picked. Also used by the *WTF: Chromatype Dice* theme in Dice So Nice; the dice button rolls a d20 and a d6 in that colour only on your screen. |
| **Dice So Nice Chromatype Color** ⟳ | same | A different colour just for your 3D dice. *Same* uses your Chromatype. The dice button previews it. |
| **Hero Dice color** ⟳ | black | Dice So Nice style for Hero Dice. The dice button rolls a d6 to preview it. |
| **Blood Dice color** ⟳ | crimson | Dice So Nice style for Blood Dice. The dice button rolls a d6 to preview it. |
| **Tourist Dice color** ⟳ | green | Dice So Nice style for Tourist Dice. The dice button rolls a d6 to preview it. |
| **Oracle Dice color** ⟳ | oracle | Dice So Nice style for the Dice Oracles. The dice button previews it. |
| **Play Level Up Sound Effect** | off | Play a sound when one of your characters levels up (the sound is chosen in [World Settings → Characters](#characters)). |
| **Lasting effects** | on | Loops for lingering areas and rings for visible auras, on your screen (heavier on weak machines). See [Visual effects](GM-Guide#visual-effects). |
| **Effect intensity** | Full | *Full*; *Reduced* (no damage flashes, no aura rings); *Off*. Sounds follow Sequencer's own settings. |
| **Ambient area sounds** | off | A soft repeating sound while a lingering area lasts, on this client (needs PSFX). |
| **Measure to targets (hold)** | M | Hold the key to draw a line, with its distance, from your selected token (or your main character's token) to each targeted token. With no key it is off. |

The dice colours only matter if the **Dice So Nice!** module is active.

---

## World Settings

### Rules

**Core rules**

| Setting | Default | What it does |
|---|---|---|
| **Enable Lucky Seven** | off | A natural **7** is highlighted so the Referee can grant a benefit or bonus, even if the roll fails. |
| **Hero die on a natural 20** | Off | A character's natural 20 on an ability check, save or attack gives 1 Hero Die, up to the maximum: to **the roller**, or to **all players** (each player's assigned character, added by the Referee's game). Results changed by Hero Dice never give one. |
| **Default Max Powers** ⟳ | 12 | How many powers a **power album** can store by default. Each album can override it. |
| **Optional Hard Limit Rule** ⟳ | on | Caps the total bonus that can be added to a d20 roll. |
| **Hard Limit Value** ⟳ | 13 | The maximum bonus on d20 rolls when the hard limit rule is on. |
| **Default Hero Dice** ⟳ | d6 | Hero Dice size for every character that does not set its own (d4, d6, d8, d10, d12 or d20). |
| **Healing House Rule** | off | When rolling Hero Dice for **healing**, roll twice and keep the highest result. |

**Skills**

| Setting | Default | What it does |
|---|---|---|
| **Skill Rank Increment** ⟳ | 3 | Bonus per skill rank (Trained = +3, Expert = +6, …). Individual skills can use custom steps. |
| **Use extra skill ranks** ⟳ | off | Adds a 4th and a 5th skill rank. |

### Characters

**Baselines** — starting values for **new characters**.

| Setting | Default |
|---|---|
| **Initial Save Value** ⟳ (target number for saving throws) | 13 |
| **Base Defense** ⟳ (physical) | 7 |
| **Base Mental Defense** ⟳ | 7 |
| **Base Social Defense** ⟳ | 7 |
| **Base Item Slots** ⟳ | 7 |
| **Base Trait Slots** ⟳ | 7 |
| **Base Burden Slots** ⟳ | 20 |

**Player permissions**

| Setting | Default | What it does |
|---|---|---|
| **Can reroll character** ⟳ | on | Shows the **reroll character** button (recycle icon) in the title bar of character sheets for players. The Referee always has it. |
| **Can drag pet items to scene** | on | Players can drag **pet** items from their sheet onto the scene to place the pet's token. |
| **Can draw areas** | on | Shows **Draw an area** to players, in the WTF tab and in the token controls. |

**Audio**

| Setting | Default | What it does |
|---|---|---|
| **Level Up Sounds Effect** | system sound | The sound played when a character levels up (for users who turned on *Play Level Up Sound Effect* in their [Client Settings](#client-settings)). |

### Combat & movement

**Encounter**

| Setting | Default | What it does |
|---|---|---|
| **Use Group Initiative Tiebreaker** | off | Adds a decimal to group initiative rolls so two groups never tie. |
| **Group Players with Friendly Tokens on Group Initiative** | on | Player characters and friendly tokens roll initiative as one group. |
| **Reroll Group Initiatives Every Round** | on | Group initiative is rolled again at the start of each round. |
| **Initiative Formula** ⟳ | `2d6 + @abilities.agi.current + @initiative_bonus` | Initiative roll for characters. |
| **Automate conditions** | off | Conditions act on their own (damage over time, lost turns, durations, defense penalties, slowed lowers speed, defeat roll, advantage / disadvantage in the roll dialog). See [Conditions](GM-Guide#conditions). |
| **Hide enemy defense from players on attack cards** | off | Players don't see the target's defense or how much the attack hit or missed by, when the target isn't an ally. You still see them. |
| **Apply damage automatically** | off | Damage rolled with a token targeted, or from the *Roll damage* button of an attack that hit, is applied to that target at once (by the Referee's game when the player doesn't own it). The card says how much went where, with an *Undo* for whoever rolled and the Referee. |

**Movement & range zones**

How far each zone reaches, in feet or meters, and the optional helpers on the map. See [Movement and range zones](GM-Guide#movement-and-range-zones).

| Setting | Default | What it does |
|---|---|---|
| **Distance unit** | Feet (ft) | Feet or meters for every zone number and the scene settings; new scenes get 5 ft or 1.5 m squares. Changing it converts every scene in feet or meters and the zone numbers (5 ft ↔ 1.5 m, 10 ft ↔ 3 m…): the zones cover the same squares, only the numbers change. Numbers typed in the scales table in the same save are not kept: reopen the menu after switching. |
| **Default zone scale** | Battlemap (d20) | Used by scenes that don't pick their own scale (scene configuration, Grid tab). For theater of the mind or large outdoor maps, *On foot* is the book's standard. |
| **Target's zone in the roll dialog** | on | With a token targeted, attack, damage and power dialogs show the target's zone and warn when the weapon or power doesn't reach; a Melee attack only reaches close (beyond it the dialog says so). No penalty is applied: disadvantage is only preselected. |
| **Free attack warning on the ruler** | on | In combat, while a token is dragged, the ruler label warns when the path leaves an enemy's close zone (any other disposition is an adversary; same disposition are allies), or enters the close zone of an adversary with reach (it strikes first). No chat message. |
| **Free attack note to the Referee** | off | On a token's own turn, moving out of an enemy's close zone whispers the Referee that the enemy may make a free attack; once per enemy per turn; also when it closes in on an adversary with reach. |
| **Ruler colored by rounds** | on | Dragging a token colors the path green (this round), yellow (next round) or red (3+ rounds) at the token's speed. |
| **Zones button in the Token HUD** | on | A ruler button in the Token HUD shows the zones around the token, only to the user who clicked. |

The **Zone scales** table below them sets where close, short and medium end, in the distance unit, for battlemap (d20), indoors, underground, forest, on foot, mounted, vehicles, ships and air / fast craft. **Reset** restores the defaults.

### NPCs

**NPC settings**

| Setting | Default | What it does |
|---|---|---|
| **Base Morale Formula** ⟳ | `2d6` | Morale roll for NPCs. |
| **Base Reaction Formula** ⟳ | `2d6` | Reaction roll (CHA icon on the character sheet). |
| **NPC Initiative Formula** ⟳ | `2d6 + @bonus` | Initiative roll for NPCs. |
| **NPC extras: special attacks / oddities / powers / possessions table** | NPC Extras Tables compendium | Roll tables the NPC generator draws extras from (their results link items). Put your own table's UUID to customize. |
| **Hide unowned actors' life from players** | off | Players don't see the life of actors no player owns — on the token, in the HUD, in the combat tracker and in the damage and healing cards. You still see it. |
| **Table view** | off | Your screen also hides what players don't see (unowned life, enemy defenses on attack cards), for a screen shared with the table. Your client only (also a keybinding, unbound by default). |

**NPC generator**

| Setting | Default | What it does |
|---|---|---|
| **NPC variability (generator)** | none | Default variability in the NPC generator: low (life ±10%, ±1 to defense, bonus and morale) or high (life ±25%, ±2, damage die one step up or down), plus an optional archetype. The NPC keeps this individual profile on top of its table, also when it levels up. None hides these options. |
| **Unlinked NPC token variability** | none | Unlinked tokens of NPCs without a profile roll their own when placed on a scene. NPCs with a profile are individuals: their tokens copy them. Hold **Shift** while dropping to skip it. |
| **Random archetype on unlinked NPC tokens** | off | Those tokens also get a random archetype. |
| **NPC extras in the generator** | on | The NPC generator offers rolled extras. Off: the option is hidden. |
| **NPCs with natural light enter lit** | on | An NPC with a light trait is lit when its token is placed (needs Item lights). |

### Systems

Switches for optional systems. Data on items and actors is kept and comes back when a system is turned on again.

| Setting | Default | What it does |
|---|---|---|
| **Automate power cost** | on | Characters pay a power's cost when casting it: life, or ability points by choice (1 point = 1 life). Life at 0 opens the defeat roll. See [Power cost](GM-Guide#power-cost). |
| **Roll triggers** | on | Items, traits and burdens react to roll results. Off: the triggers section is hidden and nothing fires (triggers are kept). |
| **Counters** | on | Items and actors keep counters. Off: counters are hidden and not reset automatically (values are kept). |
| **Damage boost** | on | Weapons can be boosted by paying a resource. Off: the boost section and roll option are hidden, mandatory boosts aren't paid (item settings are kept). |
| **Item lights** | on | Gear with the light category or glowing lights its bearer's token, and powers can create light. Off: nothing lights a token, the light controls are hidden everywhere (Token HUD, menus, item and power sheets, the *Light presets* table) and lights that are on go out (item settings are kept). |
| **Auras** | on | Effects can radiate from their token as auras. Off: no aura applies (the aura settings on effects are kept). |
| **Visual effects** | on when Sequencer is active | Attacks, powers, areas, consumables, hazards and auras animate with Sequencer and Automated Animations. Off: nothing plays, also with the modules installed (visual settings are kept. See [Visual effects](GM-Guide#visual-effects)). |
| **Play misses** | on | A missed attack plays Automated Animations' miss version. |
| **Continue after death** | on | A character who dies gets *Continue as…* in the chat: relife, or a ba-zombie, an echo or an Ultra. See [After death](GM-Guide#after-death). |
| **Condition filters** | off | Token Magic FX filters for a few conditions: outline for invisible/hidden, distortion for confused/mad, flames for burning, fumes for poisoned/nauseated, red glow for bleeding. Needs Token Magic FX; the active Referee applies them. |

**Light presets**

Under the switches, a **Light presets** table shows: how the *torch*, *lantern*, *candle* and *glow* presets light a token (for [light items and light powers](GM-Guide#light-from-items)). For each: bright and dim radius (grid squares), color, color intensity, animation, speed and animation intensity. *Custom* lights keep their own settings. The table is hidden while **Item lights** (above) is off. Lights already lit keep their look until they are put out and lit again. **Reset** restores the defaults.

| Preset | Bright / dim | Color | Animation |
|---|---|---|---|
| Torch | 4 / 8 | #ff9329 | torch (speed 5, intensity 5) |
| Lantern | 6 / 12 | #ffc46b | torch (speed 2, intensity 2) |
| Candle | 1 / 2 | #ffb15c | torch (speed 4, intensity 3) |
| Glow | 4 / 8 | #bfe3ff | pulse (speed 2, intensity 2) |

### Caravan & money

**Caravan** — see also the [Caravan](Caravan) page.

| Setting | Default | What it does |
|---|---|---|
| **Count Crew Weight** ⟳ | on | The crew's weight is shown as **Passengers** in the Cargo tab and uses caravan inventory slots. |
| **Enable integration with the calendar modules** | off | Links the caravan date, week and month to **Calendaria** or **Seasons & Stars**. The date, weeks and month fields in the caravan header become read-only and follow the calendar. |
| **Automate Caravan Transport** | on | Caravan **capacity** and **speed** are calculated from the mounts and vehicles in the *Mounts & Vehicles* tab, and those header fields become read-only. Off: you set them by hand. |

**Money**

| Setting | Default | What it does |
|---|---|---|
| **Currency name** | cash | Name given to new cash items (Give/Take Cash, cash enrichers…). Changing it renames the money already in inventories that still has the old name, and the Item Piles currency. |
| **Currency image** | system coin icon | Image for new cash items. Changing it updates the money that still has the old image, and the Item Piles currency. |
| **Currency Weight** ⟳ | standard | How much space cash takes: **standard** – €250 = 1 stone; **weightless** – cash takes no item slots; **single stone** – every cash item takes 1 stone. |

### Advanced

| Setting | Default | What it does |
|---|---|---|
| **Display Categories tab in Item sheets** ⟳ | off | **Use at your own discretion.** Shows a *Categories* tab on item sheets (Referee only) to classify items for the Compendium Browser. Meant for maintaining compendium data. |
| **Display Visual theme in Item sheets** | on | Shows the *Visual theme* field on gear, trait and power sheets (the Referee only; players never see it). Off for tables that don't use per-item looks. See [Visual effects](GM-Guide#visual-effects). |
| **Display Sound in Item sheets** | on | Shows the *Sound* field (a PSFX path) on those sheets, the Referee only. |

---

## Settings without a menu

These values exist but are **not** in any menu. Most are internal state:

| Setting | What it is |
|---|---|
| Escalator die value / position | Current value of the escalator die and where its counter is shown. |
| Bonus Hero Dice pool | The shared pool filled by right-clicking Hero Dice on a sheet. Resets after use. |
| Last oracle | The last Dice Oracle you picked (remembered per user). |
| Initial settings configured | Marks that the first-time setup below already ran. |

The following **rule formulas** are also registered without a menu, so today they always use their defaults:

| Formula | Default |
|---|---|
| Saving throw base roll | `1d20x` |
| Group chase | `1d20x` |
| Re-life | `1d20x` |
| Corruption | `2d6` |
| Defeat | `2d6` |
| Group check: show individual rolls | on |

### First-time setup

The first time a Referee loads a new world with this system, a few **core Foundry settings** are adjusted once:

- Combat tracker: tracked resource = **life**, **skip defeated** on, **turn marker** on (by disposition, spinning).
- **Left-click release** on, **chat bubbles pan** off, **token auto-rotate** off.

You can change them back afterwards in the Core settings; they are not applied again.

### Grid Diagonals

The system's default for Foundry's core **Grid Diagonals** setting (*Configure Settings → Core*) is **Alternating 1 / 2 / 1**: diagonal steps count 1, 2, 1, 2… squares (5 / 10 / 5 ft). It is only a default: worlds that picked a value keep it. Range zones, the ruler and movement, auras, lines on a perfect diagonal and the area range warning follow whichever rule is set; circles, squares, rings and cones keep their round shapes (true distance).
