# Frequently asked questions

For Crew Initiative 2.2.3. Not answered here? [Open a report](../../issues/new/choose).

### The Crew Initiative section of the wheel is empty.

The wheel only shows orders that make sense right now: Mining needs ore in range, Site needs a wreck, abandoned outpost or beacon station in range (also "Activate beacon"), Collect needs corpses, marked items or prisoners, Combat needs a cave, something hostile near the sub or somebody to arrest, Team (Escort, Field medic, Come with me) is for whoever goes along. Nothing around = nothing shown. Want to see everything all the time? Mod settings → *What the command wheel shows*.

### There is a wreck or a cave nearby, but no order for it.

It is probably too far away. The settings *Wreck range* (250 m) and *Cave range* (200 m, up to 600) say how far your crew goes: park closer or raise them. If you chose "only discovered places" under *What the command wheel shows*, your crew has to know of the place first: switch your sonar to active, or come close to it.

### How do I send a team?

"Team" is a group of orders, not a squad. Give each bot his own: miner → Mining, a security officer → Escort, a medic → Field medic. They leave together, stay together and come home together. Open the wheel *on the bot* you want (hover him or his entry in the crew list) - from the general wheel the order goes to whoever fits the job.

### Can they follow me?

Yes, since 2.2.0: give them *Come with me* (Team ring). They go where you go - through the airlock, into caves, wrecks and stations. Security covers you, a medic treats you on the spot, everybody else stays beside you. They need a proper diving suit to go outside. The order stays until you take it off.

### Can they wait for my word before they go in?

Yes, since 2.2.0: *Get ready* (Site ring). The officers arm up, line up at the docking port or the airlock and wait. "Clear outpost", "Clear wreck" or "Arrest" to any one of them sends all of them in.

### What do they do for missions?

Nests and eggs (*Clear cave*, *Clear outpost*), the mission's ore (*Mining*), lost cargo and artifacts (*Fetch mission items*), an abandoned outpost's reactor (*Overload the reactor*). The last two are only in the wheel while a mission asks for them. Alien ruins are not supported yet.

### "That's a job for security, not for me."

Escort, Clear cave, Hunt, Clear outpost / wreck, Arrest and Bring prisoners need a bot with the Security Officer job. Field medic needs a Medical Doctor. Assistants can be given every order; where a real officer or doctor is on the same job, the assistant follows that one.

### How do I mark items for "Loot marked items"?

Ctrl + middle click on an item out there or on a slot of an open container. Marked items glow, and the order shows up under Collect.

### The game warns that the mod might be malware.

That's the game's standard warning for every mod that contains a C# plugin (code instead of just XML). The mod needs code to control the bots. It sends nothing anywhere and touches nothing outside the game - it only writes its own log and bug-report files into the mod's folder.

### A class from another mod can't take an order.

Crew Initiative is built for the game's own jobs and goes by the primary skill of a modded class: weapons = security (fights, Escort, Arrest, Clear ...), medical = the field medic, helm = the captain, mechanical / electrical = mechanic and engineer. Since 2.2.1 a class that is none of these takes every order, like the assistant - it just isn't as good at it as a real officer or doctor.

### Does it work with other bot mods?

- **Kubek's Advanced AI**: tested together, works (it names Crew Initiative as supported).
- **PathFinding Overhaul**: does not work together with this mod - switch one of the two off.
- **ImprovedBots**: not tested together. It has its own orders for looting, its own scooter rules and its own loadouts for the same bots - let only one of the two mods do the looting.

Other mods that change how bots behave can clash.

### Multiplayer?

Yes, since 2.0.0 - the same mod. The server (or the host) needs it enabled, because the bots think on the server. It is a first version. The wheel has the same groups as in singleplayer. The settings are the server's: the host or a player who may manage the server's settings changes them, everybody else sees them. The mod's orders are for bots only - given to another player's character they are taken off again.

### My crew won't go out - "there are too many out there".

That is the setting *Fall back from too many*: far more creatures near the sub than the security on the mod's orders can take on, or one of the big ones (Moloch, Golden Hammerhead, Watcher, Endworm ...) right at the boat. The team waits on board for up to two minutes and leaves once it is quiet. Give more security officers an order, move the boat, or switch the setting off. The same idea, each with its own switch: *Intruders first* (a creature inside your sub comes before any trip) and *Arrest: not against too many* (more than three hostile humans per officer - nobody goes in).

### They won't fight the huge thing.

On purpose: Moloch, Endworm, Charybdis and their kind wipe out a team. The setting *Never fight the big ones* switches that off - then they are targets like any other creature. Leave *Fall back from too many* on if you do.

### Can the crew rob or attack a friendly station?

Only if you switch it on: two settings, *Raid: loot friendly stations* and *Raid: attack friendly stations*, both off by default. With one on, "Clear outpost", "Loot outpost" and "Arrest" also work at a friendly station, and a warning asks once (Yes / No) before anybody sets out. Looting there is theft by the game's rules; an attack turns the station's guards (and whoever is armed) against you, and every wound costs reputation. The other dwellers are left alone. A station of your own is never touched. On a server only the host can order a raid.

### The crew talks too much over the radio.

Switch on *Less radio chatter*: the routine lines (setting out, back on board ...) are left out. Warnings, refusals and results are still said.

### How many oxygen tanks do they take along?

One spare by default; the setting *Spare oxygen tanks per diver* goes from 0 to 4. A miner heading for a cave and the field medic take one more. A spare tank also refuels the plasma cutter out there.

### My officers swim home in the middle of a fight.

They are out of ammunition and there are more creatures than they can take with a blade - *Fall back from too many* calls everybody home. Give them more rounds, or change *"Too many": how careful*.

### My security officer / doctor refuses to mine.

The classes keep to their work: security fights, doctors heal, mechanics and engineers (and assistants) mine, start beacons and weld the hull. The setting *Classes keep to their own work* switches that off.

### How do I get the hull repaired from outside?

"Repair hull from outside" is in the Site ring while your outer hull has a leak. Give it to a mechanic, an engineer or an assistant; he needs a welding tool with fuel and a diving suit on board. He welds every damaged piece of the outer hull to full health, one after the other, and comes in when something hostile comes near - use it when it is quiet out there. Walls between rooms are not his job.

### Do looting talents work when a bot loots?

Yes, since 2.1.0: Gene Harvester and Bloody Business (monster corpses), Scrap Savant (containers in wrecks) and Scavenger (containers outside your sub). Give the order to the bot who has the talent - the medic for corpses, the mechanic for wrecks.

### A door at a beacon station doesn't react to its button.

While a bot of the mod is right at a door without power, he holds it open, and it ignores the button for those seconds. Since 2.1.0 it is given back as soon as he is through (before, it stayed held until the whole order was over).

### The bots don't ride their scooters.

Since 2.2.0 they ride nearly all the time in the water, in caves and flooded wrecks too. They get off when something hostile is near, right in front of ice spikes, crystal spikes and exploding mushrooms, and to work. A bot who goes without one says why over the radio. A plain scooter needs a free inventory slot, and a charged battery cell has to be in it or on board. If another bot mod puts the scooter away when the bot is back on board, he takes one again for the next trip.

### Does it work with submarines from other mods?

Usually yes - the mod finds the way out from how the sub is built, not from its name. If the crew won't leave or doesn't find its way back in on a certain sub, send the sub's name and a bug report.

### Not supported yet.

Alien ruins, boarding an enemy submarine that still fights (a beaten one counts as a wreck), the beacon station with the lift (Hissihiss), and the R-29 wreck while its thalamus is alive.

### Something doesn't work.

Press **F3** right after it happened, type `crewinitiative_bugreport` and [send the ZIP with a bug report](../../issues/new/choose). The console shows in green where the ZIP is, on Windows usually `%localappdata%\Daedalic Entertainment GmbH\Barotrauma\WorkshopMods\Installed\3852883015` (not the Steam folder). How it works step by step: [README](README.md).

### The game crashed.

Then you can't type that command any more. Attach the file `CrewInitiative_log.txt` to the bug report instead (it lies in the folder named above), together with the crash message. It holds what the crew did last and the list of your enabled mods.
