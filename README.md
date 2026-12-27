# 2AM addons

2AM is a set of addons for **World of Warcraft: Forever**: its own world map and minimap, routes that walk the real terrain, a leveling guide that is planned for your character, and a handful of smaller tools for bags, gear, training and group play.

This repository holds the builds. Each release is one zip with every addon in it.

## Install

1. Download the zip from the [latest release](../../releases/latest).
2. Extract it into `World of Warcraft/_forever_/Interface/AddOns`. The zip's top-level folders are the addons.
3. Restart the game. After a later update that adds no new addon, `/reload` is enough.

To update, extract the new zip over the old folders.

## First steps in game

| Type | What it does |
|---|---|
| `/2am menu` | Opens 2AM's menu: the things you do most, as buttons. |
| `/2am settings` | Opens the settings window. Every module has a page. |
| `/2am steps` | Shows what to set up once so that 2AM works at its best. |
| `/2am help` | Lists every command. |

Every addon in the pack except **2AM** itself is optional. To leave one out, untick it in the game's AddOns list.

## What is in the pack

| Addon | In one line |
|---|---|
| **2AM** | The core: routes, travel, party tools, dungeons, tooltips, settings. Everything else builds on it. |
| **2AM World Map** | 2AM's map inside the game's world map window. |
| **2AM Minimap** | 2AM's map in the minimap's place, and one hub for other addons' minimap buttons. |
| **2AM Route tracker** | The steps of your route under the quest tracker, with an arrow and a compass. |
| **2AM Search** | A search bar on the world map. |
| **2AM Guides** | Plays a leveling route planned for your character, alone or as a party. |
| **2AM Bank** | What every character of yours has in bags and bank, and a bag sort. |
| **2AM Auctions** | Remembers auction prices and shows them on item tooltips, keeps shopping lists, and tells you when your auctions are undercut. |
| **2AM Gear** | Your equipment sets side by side, and a set for each spec. |
| **2AM Training manual** | What you can learn now and later, from whom, for how much, and the way there. |
| **2AM Spell ranks** | Warns when an action button casts a lower rank than you know. |
| **2AM Group loot** | A bar under each roll frame: who picked what, and who won. |
| **2AM Chat** | The chat window in 2AM's look. |
| **2AM RestedXP bridge** | Lets 2AM's route follow a RestedXP guide. |
| 2AM_Nav0, 2AM_Nav1, 2AM_Nav2991 | The walking maps, one per continent. Loaded when a route needs them. |

## 2AM (the core)

**Routes that follow the ground**

- A route to any place walks the real terrain: around cliffs, through caves and buildings, floor by floor.
- It knows flight masters, boats, zeppelins, the Deeprun Tram, lifts and portals, and counts their time. It picks the faster way.
- A route can have several stops. Add a stop, let 2AM put it where it costs the least time, sort the stops, or clear the route. `/2am route` lists them, and `/2am route export` and `import` pass a route on as a line of text.
- `/2am nearest <kind>` routes you to the nearest innkeeper, banker, mailbox or other service.
- Route settings: keep to roads, avoid enemy towns and camps, avoid areas above your level, prefer the tram to a flight.

**Quests**

- Right-click a quest (in the log, the tracker, or on the map) to route to it. The stop moves as the quest moves on, and goes when you hand the quest in.
- **Turn In Quests** (in 2AM's menu, or `/2am turnin`) routes you to the turn-in of every finished quest in your log, in a short order.
- An enemy's tooltip says how often it drops the quest item you still need, and how sure that number is.
- A quest's tooltip says how far each party member is with it.

**Party**

- **Go to** a party member: `/2am go <name>`, or the entry in the party frame's right-click menu. The route follows them as they move.
- **Meet**: pick a meeting place, or let 2AM look for one that is fair to everyone by travel time. `/2am meet`.
- **Lead Party**: your route's stops go to each member who chooses to follow, and their own 2AM finds their way. `/2am lead`.
- Party members' 2AM addons tell each other what these features need (level, a meeting's place, a route's stops). The settings have a switch for each. `/2am sync` shows what is sent and heard.

**Dungeons**

- The entrance of every dungeon and raid is on the maps, with its level.
- A dungeon has a map of its own, floor by floor.

**Look**

- Two themes: **Modern** (in Standard, Blue and Rose) and **Forever**, which uses the game's own font and art.

## 2AM World Map

- A detailed painted map inside the game's world map window, with the terrain at every zoom.
- Place names, the dark over places you have not explored, and a breadcrumb that names the map you are looking at.
- Your route drawn on the map, and a right-click menu on any spot or icon to route there.
- `/2am find` finds you on the open map. Other addons' map icons can be shown or hidden.

## 2AM Minimap

- 2AM's map under the game's own minimap icons. It can pan and zoom past what the game allows.
- A square minimap, if you want one.
- Other addons' minimap buttons gathered in one hub, in the order you choose.

## 2AM Route tracker

- The steps of the route under way, under the quest tracker or wherever you drag them: walk here, fly there, take this boat, each with its time.
- **The arrow** points to the route's next turn. **The compass** above it points straight at where the current step ends, and names the stop after it. Drag either to move it. `/2am arrow`, `/2am compass`.

## 2AM Search

A search bar on the world map. Type anything: quests, items and every way to come by them, mobs and people, herbs, veins and chests, recipes, zones and places, flight masters, dungeons, party members, and services by any word for them (`inn`, `repair`, `mailbox`). The map glides to the nearest place of what you pick and marks it.

## 2AM Guides

2AM Guides plays a leveling route that was planned for your own character: your level, your quest log, your flight paths, what is in your bags.

**How it works**

1. In game, type `/2am guides export` and copy the text.
2. Paste it into the 2AM web planner. It plans a route to the level you ask for.
3. Copy the route, type `/2am guides import` in game, and paste it.

**While you play**

- A step list, a marker for each coming step on the map and minimap, and the arrow to the current step.
- Quests on the route are accepted and turned in for you at the NPC. Hold Shift to do it yourself.
- It never picks a quest reward for you: where there is more than one, it stops and you choose.
- Each step says what it wants and where: which mobs, which item and how many you have, how long a timed quest gives you.
- A hand-in that needs goods from your bags (a cloth donation, for one) says what to bring and counts what you have.
- The list has a button that scrolls back to your step.

**As a party**

- One member exports for the whole party (`/2am guides export party`) and the planner makes one route for everyone.
- Paste a route while you are in a group and it is offered to the others. Each one is asked, and takes it with one click.
- The step list shows each member's portrait on the step that member is on.
- A step you have finished but your party still needs stays in your way, and says it is the party's.
- An escort quest is not accepted for you in a group, so the whole party can start it together.

**What it records**

2AM Guides writes down how the route goes as you play: kills and loot, quest progress, travel times, what trainers and vendors offer. This is what makes the next plans better. It is kept under a random key, never a character's name, in the addon's saved data on your computer. It leaves your computer only inside an export that you copy yourself, and the planner asks before it sends any of it on. `/2am telemetry` says what the log holds.

## 2AM Bank

- Remembers what each of your characters has in bags and bank. A window shows it (`/2am bank show`, or the button by the bags), `/2am bank <item>` says who has an item, and item tooltips say how many you own.
- **Sort Bags by Price** puts your bags in order of what a vendor pays for one of each item, the most valuable first. It only moves items. Nothing is sold.
- At a vendor, each only once you turn it on: sell the junk in your bags, and repair. `/2am junk <item link>` marks an item as junk.

## 2AM Gear

- Your equipment sets side by side, without putting any of them on: what they share and where they differ.
- Change a piece of a set from the page, also in a set you are not wearing. See what changed since you saved, with Undo and Save.
- A set for each of your two specs: put on with the spec, and the spec taken with the set.
- A tab on the character window, or `/2am gear`.

## 2AM Training manual

- What your character can learn now and later: every rank of your class's spells by level, and each of your professions' ranks and recipes by skill.
- For each one: who teaches or sells it, where they stand, and what it costs.
- A route through the fewest trainers and vendors that have everything you can learn now.
- A tab on the game's spellbook and profession window, or `/2am training`.

## 2AM Spell ranks

- A warning sign on an action button whose spell, or the spell its macro casts, is a lower rank than the highest you know.
- `/2am ranks` lists them in the chat. Right-click a sign to keep that spell at its rank on purpose.

## 2AM Group loot

- A slim bar under each group-loot roll frame: how many picked Need, Greed or Pass, and who is still picking. After the roll: who won, and how.
- Unfold it for a row per member. It stays for a time you set, or until the next roll.
- It reads the game's own loot lines, so it works in every client language and for party members without 2AM.

## 2AM RestedXP bridge

If you use a RestedXP guide, 2AM's route goes to that guide's current step, with the walk, the flight and their times. It loads only when RestedXP is installed.

## 2AM Auctions

- Remembers the prices it sees at the auction house, from a scan or from any search, and shows them on item tooltips.
- Shopping lists, a Browse page of everything the house held at its last scan, posting just under the lowest price, and a note when your auctions are undercut.
- A tab on the game's auction window.

## 2AM Chat

The chat window in 2AM's look: the tabs on a bar, the typing line as a bar, and the chat's buttons beside it.

## For addon authors

Your addon can send 2AM's route somewhere, follow what the route is doing, and ask how far a walk is. [API.md](API.md) has every function, with examples.

## Credits

2AM is free software under the GPL-3.0. It builds on data from Efficient Games (EG Link output, https://efficient.games, licensed under CC BY 4.0, https://creativecommons.org/licenses/by/4.0/; adapted), QuestieDB (GPL-3.0), CMaNGOS classic-db (GPL-3.0), Shortest Path Forever (GPL-3.0), InFlight (MIT) and OpenMap (MIT), with ideas from Starfall Trail (MIT) and AVR (GPL-3.0); it bundles Ace3 (BSD) and the Inter font (SIL OFL 1.1). The full credits and licences are in `2AM/CREDITS.txt` in the download. World of Warcraft and its content are Blizzard Entertainment's.
