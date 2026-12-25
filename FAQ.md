# Frequently asked questions

For Crew Initiative 3.1.0. Click a question to open it. Not answered here? Ask on the [Discord server](https://discord.gg/XpCnZ33BjM) or [open a report](../../issues/new/choose).

**A bot doesn't do it?** He tells you why over the radio - read the radio first. What every order does: [All orders](#all-orders).

[The wheel](#the-wheel) · [Orders](#orders) · [They won't ...](#they-wont-) · [Settings and other mods](#settings-and-other-mods) · [Not supported yet](#not-supported-yet) · [Something doesn't work](#something-doesnt-work) · [All orders](#all-orders) · [Good to know](#good-to-know)

## The wheel

<details><summary><b>The Crew Initiative section of the wheel is empty, or an order is missing.</b></summary>

The wheel only shows orders that make sense right now: Mining needs ore in range, Site needs a wreck, abandoned outpost, beacon station or alien ruin in range (also "Activate beacon"), Collect needs corpses, marked items or prisoners, Combat needs a cave, something hostile near the sub or somebody to arrest, Team (Escort, Field medic, Come with me) is for whoever goes along. Nothing around = nothing shown. Want to see everything all the time? Mod settings → *What the command wheel shows*.

</details>

<details><summary><b>There is a wreck, a ruin or a cave nearby, but no order for it.</b></summary>

It is probably too far away. The settings *Max. distance to wrecks* (250 m, counts for alien ruins too) and *Max. distance to caves* (200 m, up to 600) say how far your crew goes: park closer or raise them. If you chose "only discovered places" under *What the command wheel shows*, your crew has to know of the place first: switch your sonar to active, or come close to it.

</details>

## Orders

<details><summary><b>Who can do what?</b></summary>

Since 3.0.0 every class takes every order, as long as he has what it needs - a suit, a gun, a plasma cutter. An order from the general wheel goes to the class it is made for; give it on the bot himself if you want somebody else. A class from another mod counts by its primary skill there: weapons = security, medical = the field medic, helm = the captain, mechanical / electrical = mechanic and engineer.

He refuses, "That's a job for security, not for me"? Then the setting *Classes keep to their own work* is on - yours, or in multiplayer the host's. It is off by default.

</details>

<details><summary><b>How do I send a team?</b></summary>

"Team" is a group of orders, not a squad. Give each bot his own: miner → Mining, a security officer → Escort, a medic → Field medic. They leave together, stay together and come home together. Open the wheel *on the bot* you want (hover him or his entry in the crew list). Several officers in one place: the nearest one goes on, the others stay behind him.

</details>

<details><summary><b>Can they follow me?</b></summary>

Yes: give them *Come with me* (Team ring). They go where you go, at your pace - through the airlock, into caves, wrecks, ruins and stations - and whoever stands at the door in front of you opens it. Security covers you, a medic treats you on the spot, everybody else stays beside you. They need a proper diving suit to go outside. The order stays until you take it off.

</details>

<details><summary><b>Can I see where they are?</b></summary>

Yes, on every sonar: the navigation terminal, the sonar monitor and the handheld one show each bot who is away from the sub, with first name and distance. It makes no noise, and creatures don't notice it. In multiplayer only within 250 m of your own character: the server doesn't tell your game where the others are. Setting: *Show bots on the sonar*.

</details>

<details><summary><b>What happens when I call them home?</b></summary>

They keep walking or swimming and shoot at what is in sight on the way. Whoever lies unconscious out there is taken along by the others. If somebody passes out in the water within about 30 m of your sub and the others are on board already, one of them goes out again and fetches them. Setting: *Shoot on the way home*.

</details>

<details><summary><b>Can they wait for my word before they go in?</b></summary>

Yes: *Get ready* (Site ring). They arm up, line up at the docking port or the airlock and wait. "Clear outpost", "Clear wreck", "Clear ruin" or "Arrest" to any one of them sends all of them in.

</details>

<details><summary><b>What do they take along? Can I choose it?</b></summary>

On their own: full oxygen tanks and charged batteries for every trip, a flashlight in the gun, the better made tool first.

Since 3.0.0 you can choose it: the equipment window, the fourth button at the top left or the key L (only during a round). You choose from what is on board. What you choose counts for everybody on that order, or for one bot only, from the next trip on. With equipment chosen a bot has only that on him, the rest waits in the cabinets. What you don't touch they pick on their own, as before. *Custom equipment: off* at the top switches all of it off, your settings are kept. In multiplayer the host sets it, and whoever he allows to.

</details>

<details><summary><b>How do they get on in an alien ruin?</b></summary>

Put plasma cutters, underwater scooters and your alien keys (trinket, curio, ornament) on board: they take them along, and use the keys they find in there too. Doors open by their button or with a key; they don't force their way in. A guardian pod goes out with a key only, a turret by the power cell from its generator, a current or a gravity sphere with a key. No key, no way: they say so and leave it. The glass vats with the genetic material are broken open. An artifact, from anywhere, comes home only in an artifact transport case with a charged battery.

</details>

## "They won't ..."

<details><summary><b>My crew won't go out.</b></summary>

- **"I can't find a diving suit"**: there is none left on board.
- **"My diving suit won't hold at that depth"**: the ordinary one takes 4,000 m, and your crew stays 500 m clear of that. For deeper places have a combat or an abyss suit on board.
- **"There are no full oxygen tanks left"**: the tank he has wouldn't last there and back, and there is no better one on board. Have the oxygen generator fill some, or buy more.
- **"More than we can handle"**: that is the setting *Fall back from too many* - far more creatures near the sub than the security on the mod's orders can take on, or one of the big ones (Moloch, Golden Hammerhead, Watcher, Endworm ...) right at the boat. The team waits on board for up to two minutes and leaves once it is quiet. Give more security officers an order, move the boat, or switch the setting off. The same idea, each with its own switch: *Intruders first* (a creature inside your sub comes before any trip) and *Arrest: not when badly outnumbered* (more than three hostile humans per officer - nobody goes in).

</details>

<details><summary><b>They stop in front of a fire.</b></summary>

On purpose. With a fire extinguisher at hand one of them puts it out (setting *Put out fires in the way*), without one they wait or go round it.

</details>

<details><summary><b>They won't fight the huge thing.</b></summary>

On purpose: Moloch, Endworm, Charybdis and their kind wipe out a team. The setting *Never fight the big creatures* switches that off - then they are targets like any other creature. Leave *Fall back from too many* on if you do.

</details>

<details><summary><b>My officers swim home in the middle of a fight.</b></summary>

They are out of ammunition and there are more creatures than they can take with a blade - *Fall back from too many* calls everybody home. Give them more rounds, or change *Fall back from too many: caution*.

</details>

<details><summary><b>They won't touch the friendly station. Can they rob or attack one?</b></summary>

On purpose - it costs reputation. Two settings allow it, *Raid: loot friendly stations* and *Raid: attack friendly stations*, both off by default. With one on, "Clear outpost", "Loot outpost" and "Arrest" also work at a friendly station, and a warning asks once (Yes / No) before anybody sets out. Looting there is theft by the game's rules; an attack turns the station's guards (and whoever is armed) against you, and every wound costs reputation. The other dwellers are left alone. A station of your own is never touched. On a server only the host can order a raid.

</details>

<details><summary><b>The bots don't ride their scooters.</b></summary>

Since 2.2.0 they ride nearly all the time in the water, in caves, flooded wrecks and ruins too. They get off when something hostile is near, right in front of ice spikes, crystal spikes and exploding mushrooms, and to work. A bot who goes without one says why over the radio. A plain scooter needs a free inventory slot, and a charged battery cell has to be in it or on board. If another bot mod puts the scooter away when the bot is back on board, he takes one again for the next trip.

</details>

## Settings and other mods

<details><summary><b>Where are the settings?</b></summary>

Settings > Mod Settings > Crew Initiative. Hover a setting for what it does.

</details>

<details><summary><b>The crew talks too much over the radio.</b></summary>

Switch on *Less radio chatter*: the routine lines (setting out, back on board ...) are left out. Warnings, refusals and results are still said.

</details>

<details><summary><b>How many oxygen tanks do they take along?</b></summary>

One spare by default; the setting *Spare oxygen tanks per diver* goes from 0 to 4. A miner heading for a cave and the field medic take one more. A spare tank also refuels the plasma cutter out there.

</details>

<details><summary><b>Multiplayer?</b></summary>

Yes - the same mod. The server (or the host) needs it enabled, because the bots think on the server. The wheel has the same groups as in singleplayer. The settings are the server's: the host or a player who may manage the server's settings changes them, everybody else sees them. The mod's orders are for bots only - given to another player's character they are taken off again.

</details>

<details><summary><b>The game warns that the mod might be malware.</b></summary>

That's the game's standard warning for every mod that contains a C# plugin (code instead of just XML). The mod needs code to control the bots. It sends nothing anywhere and touches nothing outside the game - it only writes its own log and bug-report files into the mod's folder.

</details>

<details><summary><b>Can I add it to a running campaign?</b></summary>

Yes. Switch it on in the mod list and load your save. The game puts a warning next to the save because its mod list has changed - that is normal, it loads all the same. Keep a copy of the save to be safe.

</details>

<details><summary><b>Load order?</b></summary>

It doesn't matter where Crew Initiative stands in your mod list: it only adds its own orders, texts and code and overrides nothing from the game or from other mods. For your other mods the game's own rule counts: when two of them change the same thing, the one higher up in the list wins.

- **With Kubek's Advanced AI:** load Lua For Barotrauma first, as Kubek's page says. Crew Initiative may stand above or below.
- **A patch for another mod** goes above the mod it patches.
- **Multiplayer:** the server's list counts, whoever joins gets it in the same order.

</details>

<details><summary><b>Which other mods fit?</b></summary>

You need none of them.

- **Tested together, work:** Kubek's Advanced AI (it names Crew Initiative as supported), Home & Harbor and Enhanced Armaments. Kubek's mod looks after the work on board by itself, so give your crew no standing orders there - only this mod's orders for outside. With Enhanced Armaments the bandits carry submachine guns and assault rifles: send more officers into a station, in good armor.
- **Tried, no trouble found so far, but not over a whole campaign:** Barotraumatic, Improved Husks, Backpacks, 32x Stack, The Iroh. Dynamic Europa too, but not every mission of it.
- **Wrecks and beacon stations of other mods:** about nine out of ten from Shipwrecks Extended, New Wrecks For Barotrauma, Beacons Extended and ADV Beacon Stations worked when tried one by one. In the others the crew didn't get in, or the station didn't go on air.
- **Should work:** submarines, weapons, creatures and classes from other mods. Not every one was tried - tell me if one makes trouble. The mod finds the way out of a sub from how it is built, not from its name; if the crew won't leave a certain one or doesn't find its way back in, send its name with a bug report.
- **Neurotrauma, only partly:** the field medic stops bleeding, uses needles and an ambu bag when you have some on board, and brings the fallen home, but gives no blood and can't operate.
- **ImprovedBots, only partly** and not tested together: it has its own orders for looting, its own scooter rules and its own loadouts for the same bots - let only one of the two mods do the looting.
- **PathFinding Overhaul** does not work together with this mod - switch one of the two off.

Other mods that change how bots walk, fight or carry things can clash.

</details>

## Not supported yet

Boarding an enemy submarine that still fights (a beaten one counts as a wreck), the beacon station with the lift (Hissihiss), and the R-29 wreck while its thalamus is alive.

## Something doesn't work

Press **F3** right after it happened, type `crewinitiative_bugreport` and [send the ZIP with a bug report](../../issues/new/choose) - which order, which sub, what went wrong. The console shows in green where the ZIP is, on Windows usually `%localappdata%\Daedalic Entertainment GmbH\Barotrauma\WorkshopMods\Installed\3852883015` (not the Steam folder). It shows what your crew was doing at that moment; without it there is usually no way to find the cause. How it works step by step, also without a GitHub account: [README](README.md).

**The game crashed?** Then you can't type that command any more. Attach the file `CrewInitiative_log.txt` to the bug report instead (it lies in the folder named above), together with the crash message. It holds what the crew did last and the list of your enabled mods.

**Multiplayer?** The bots think on the server: the host's report is the one that helps.

**A question, an idea?** [Here](../../issues/new/choose), or in the comments and Discussions on the [Steam page](https://steamcommunity.com/sharedfiles/filedetails/?id=3852883015), as you like.

## All orders

Grouped as in the command wheel. You only see the ones that make sense right now.

**Team**

- **Come with me** - they go where you go and cover you.
- **Come with me + Escort, + Mining/Harvesting, + Field medic** - the same with a second job on the way: he fights for you, mines or treats.
- **Escort** - goes out with the miners and guards them.
- **Field medic** - goes out with the others, treats on the spot and drags the fallen home.

**Mining/Harvesting**

Ore and plants, through cave tunnels too; ice in the way is cut. Your mission's ore first. Every kind of ore goes to whoever has it already. Nothing left there? They unload, take full tanks and go on to the next place by themselves.

**Site**

- **Clear outpost, wreck, beacon station, ruin** - they fight whatever is hostile in there.
- **Loot outpost, wreck, beacon station, ruin** - once it is clear, room by room; what is useful comes home.
- **Activate beacon** - repairs the station and starts its reactor and its sonar. Have a fuel rod on board.
- **Scan ruin** - sets up the mission's scanners, one place after the other.
- **Get ready** - they arm up and wait at the door for your word.
- **Repair hull from outside** - welds your sub's outer hull, only there while it leaks. It takes a welding tool with fuel and a diving suit on board. He welds every damaged piece to full health, one after the other, and comes in when something hostile comes near - use it when it is quiet out there. Walls between rooms are not his job.
- **Overload the reactor** - the one of an abandoned outpost, with or without a mission. Clear the place first; then everybody back to the sub, and undock.

**Combat**

- **Clear cave** - whatever is hostile in there, nests and eggs too.
- **Hunt** - whatever is hostile in the open water round your sub.
- **Arrest** - stun and handcuff, nobody has to die. Have stun weapons and handcuffs on board.

**Collect**

- **Loot corpses** - what the dead have on them: round your sub, and in a wreck or beacon station once it is clear.
- **Loot marked items** - you mark them with Ctrl + middle click, on an item out there or on a slot of an open container. Marked items glow.
- **Bring prisoners to the sub** - whoever you arrested, and the people a mission wants out of there.
- **Fetch mission items** - what a mission wants brought home.

**Retreat**

Calls everybody back at once. Beside it, only while somebody of your own crew wears handcuffs, you included: **Handcuffs off** - a bot goes there and takes them off.

## Good to know

<details><summary><b>What do they do for missions?</b></summary>

Nests and eggs (*Clear cave*, *Clear outpost*), the mission's ore (*Mining*), lost cargo and artifacts (*Fetch mission items*), an abandoned outpost's reactor (*Overload the reactor*), an alien ruin to clear or to scan (*Clear ruin*, *Scan ruin*). "Fetch mission items", "Overload the reactor" and "Scan ruin" are only in the wheel while a mission asks for them.

</details>

<details><summary><b>Do looting talents work when a bot loots?</b></summary>

Yes, since 2.1.0: Gene Harvester and Bloody Business (monster corpses), Scrap Savant (containers in wrecks) and Scavenger (containers outside your sub). Give the order to the bot who has the talent - the medic for corpses, the mechanic for wrecks.

</details>

<details><summary><b>A door at a beacon station doesn't react to its button.</b></summary>

While a bot of the mod is right at a door without power, he holds it open, and it ignores the button for those seconds. Since 2.1.0 it is given back as soon as he is through (before, it stayed held until the whole order was over).

</details>

<details><summary><b>Which languages?</b></summary>

English, German, Russian, Spanish (Spain and Latin America), French, Polish, Turkish, Brazilian Portuguese, Japanese, Korean, Simplified and Traditional Chinese - the last four machine translated. **Chinese / 中文:** built in now (简体 + 繁體), no other mod needed / 已内置中文，无需其他模组.

</details>

<details><summary><b>May I upload it again, or build on it?</b></summary>

All rights reserved: no re-uploads, no copies (`LICENSE.txt` in the mod's folder). Compatibility mods that require this mod are welcome.

</details>
