# Caravan

A **caravan** is an actor that represents the company on the road: its money, cargo, crew, mounts and vehicles, routes and goals.

- [The caravan sheet](#the-caravan-sheet)
- [Adding the crew](#adding-the-crew)
- [Putting the crew on the scene](#putting-the-crew-on-the-scene)
  - [Place Crew Members (from the sheet)](#place-crew-members-from-the-sheet)
  - [Gather / Deploy Crew (from the caravan token)](#gather--deploy-crew-from-the-caravan-token)
- [Which one should I use?](#which-one-should-i-use)

---

## The caravan sheet

Create an actor of type **Caravan**. Give **Owner** permission to the players who manage it.

**Header:** company name, motto, financier, wealth (cash + cargo value; hover for details), debt, weekly cost and supply, date, speed, capacity, current location, ETA, destination, extra days tallied, weeks and month (trucking conditions).

**Tabs:**

| Tab | What it holds |
|---|---|
| **Cargo** | The caravan items, split into **sacks** (drag items between them) plus **Passengers** (the crew weight, when counted). **Consume Supplies** spends supply items. Next to it, **Free** shows the space left as whole sacks + stones. |
| **Agents & Helpers** | The crew (characters and NPCs). |
| **Mounts & Vehicles** | Mounts and vehicles; with *Automate Caravan Transport* on, they set the caravan speed and capacity. |
| **Routes** | Trade routes (locations, goods, ETA, investment, risk). |
| **Missions & Goals** | Notes. |
| **Effects**, **Biography** | As on other actors. |

Title bar buttons: **location pin** = [Place Crew Members](#place-crew-members-from-the-sheet) (Referee), **compress** = compact / expanded, **book** = Compendium Browser.

On the default (V2) sheet the layout follows the window width: narrow windows show icon-only tabs and fewer columns. The **compress** button switches between the narrow and the wide size; resizing the window by hand works too.

Related world settings:

- **Count Crew Weight** – the crew's weight is shown as *Passengers* and uses caravan inventory slots.
- **Automate Caravan Transport** – speed and capacity come from the Mounts & Vehicles tab and become read-only in the header. On by default.

---

## Adding the crew

1. Open the caravan sheet and go to the **Agents & Helpers** tab.
2. Drag **characters** or **NPCs** from the Actors sidebar and drop them **on that tab**.

- You need **Owner** permission on the caravan.
- Caravans cannot be added as crew.
- Dropping someone who is already in the crew does not duplicate them.
- The crew is split into **Characters** and **NPCs** sections; the icon next to each name tells them apart.
- Each crew card shows level, cash, life, defense and other stats. Click the **name** to open the actor's sheet; click the **trash** icon to remove them from the crew (the actor itself is not deleted).
- Deleting an actor also removes it from every caravan's crew (done by the Referee's game).
- **Referee:** the **location pin** at the end of each section header places only that group (only the characters, or only the NPCs).

The crew list is what the two placement tools below use.

---

## Putting the crew on the scene

### Place Crew Members (from the sheet)

**Who:** Referee. **Where:** the **location pin** button in the caravan sheet title bar.

1. Open the scene where the crew should appear.
2. Click **Place Crew Members**. The sheet minimizes.
3. Foundry's token placement starts with **all crew members**, characters first: move the mouse and click to place each token (as when you drag actors onto the canvas).
4. The tokens are created from each actor's **prototype token**, and the sheet comes back.

Use it to put the whole crew on any scene, anywhere you want. It does not remove anything and does not need the caravan token.

### Gather / Deploy Crew (from the caravan token)

**Who:** Referee, or a player who **owns the caravan**. **Where:** right-click the **caravan token** on the scene → **Token HUD** → the **people-group** button (*Gather / Deploy Crew*).

One button, chosen automatically:

**Gather** – when **any** crew member is on this scene (deployed earlier, or placed from the sheet):
- The crew tokens are **removed** from the scene and "stored" in the caravan, together with their token data.
- **Only some?** Select those crew tokens first (Shift-click to select several), then click the button on the caravan token. Without a selection, every crew token on the scene is gathered.
- Tokens that are **in an active combat** on this scene are skipped (a message says how many).

**Deploy** – when **no** crew member is on this scene:
- The gathered crew is recreated **around the caravan token**, in a spiral, on the **current scene** (it can be a different scene than the one where they were gathered).
- Crew members that were never gathered are created from their **prototype token**.
- Characters always come before NPCs.
- If a token from the original gather still exists, the deploy stops and asks you to remove it first.

**Players:** the action is executed by the **active Referee**, so a Referee must be online. If none answers within 30 seconds you get *"The caravan crew request timed out. Make sure a Referee is online."*

**If something fails:** the system rolls the change back (nothing is half-gathered). In the rare case that the rollback also fails, the caravan is locked for this action and you will be asked to **reload the world** before trying again.

---

## Which one should I use?

| I want to… | Use |
|---|---|
| Put the whole crew on a scene at positions I choose | **Place Crew Members** (sheet) |
| Put only the characters, or only the NPCs | The **location pin** on the Characters / NPCs section of the crew tab |
| Pack the crew into the caravan while travelling, keeping their tokens as they were | **Gather** (token HUD) |
| Unpack them around the caravan when you arrive | **Deploy** (token HUD, same button) |
| Let a player who owns the caravan do it | **Gather / Deploy** (token HUD) |

## Mounts and vehicles in combat

- **Ride stats**: the mount and vehicle sheet has a *Ride stats* card — life, defense, bonus and damage from the book's ride table at the ride's level (a *sentient* ride uses an NPC table and has morale: Brick Bastions by default for vehicles, the generic creature for mounts, and you can pick any other; a *semi-sentient* ride keeps the ride table and gets the generic table's morale). Compendium rides come with their stats filled. They follow the level and the ride's mods; you can edit them, and the refresh button fills them again from the table.
- **Ride mods**: drop mods from the *Ride Mods* folder of the Mods & Effects compendium on a mount or vehicle (up to its level + 1). Mods marked *cost per capacity* cost their price × the ride's capacity. The *Installed mods* track on its sheet shows how many it has.
- **Deploy / Recall**: the Referee deploys a ride from the flag icon on its transport row, the right-click menu or its sheet, and places its token; it fights as a creature with its ride stats and always the ride's speed, size, capacity, cost and supply (mods included) — change them on the ride. Players who own the caravan click the flag to ask the Referee. Recall it the same way, from its token HUD or by deleting its token; tick *Recall when combat ends* on its sheet to do it automatically. At 0 life the ride is broken and goes back to the caravan: repair it before deploying it again.
- Notched and broken rides show it on their image in the transport rows (right-click: Notched, Broken, Repair).
