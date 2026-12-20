# Changelog

Every released version of [Crew Initiative](https://steamcommunity.com/sharedfiles/filedetails/?id=3852883015), the newest first. Found a bug or have an idea? [Open a report](../../issues/new/choose).

[2.2.4](#224) · [2.2.3](#223) · [2.2.2](#222) · [2.2.1](#221) · [2.2.0](#220) · [2.1.1](#211) · [2.1.0](#210) · [2.0.2](#202) · [2.0.1](#201) · [2.0.0](#200) · [1.2.4](#124) · [1.2.3](#123) · [1.2.2](#122) · [1.2.1](#121) · [1.2.0](#120) · [1.1.3](#113) · [1.1.2](#112) · [1.1.1](#111) · [1.1.0](#110) · [1.0.3](#103) · [1.0.2](#102) · [1.0.1](#101) · [1.0.0](#100)

## 2.2.4

**Chinese – 20 Dec 2026**

### New

- **Simplified and Traditional Chinese (简体中文 / 繁體中文)** - every text of the mod: orders, radio lines and settings. 13 languages now. Machine translated and not checked by a native speaker yet; corrections are welcome.
- Whoever still has a separate Chinese translation patch for this mod switched on may see its texts instead - switch it off, it isn't needed any more.

Server and players need the same version.

## 2.2.3

**Hotfix: Arrest – 19 Dec 2026**

### Fixed

- **Arrest** - officers who carried a gun with ammunition (always after "Get ready") kept switching between the gun and the stun baton and shot at the people they were meant to take alive. This was in every version since 2.2.0. Now they only use stun weapons while they are taking somebody alive, and arrests are over much faster. The gun still comes out when an officer is badly hurt, as before.

Server and players need the same version.

## 2.2.2

**Hotfix: coming home while the boat moves, scooters – 19 Dec 2026**

### Fixed

- **Coming home while the boat moves** - a bot waited where the airlock had been when he set out for home, so the airlock did not open for him. He hung in the water until his order was taken off and given again. Now he waits in front of the door wherever the boat is.
- **Scooters** - a bot with full pockets lost his scooter when he drew a weapon or a tool out of his belt. It goes into his toolbelt or backpack now, and one that falls all the same is picked up again as soon as there is room.

Server and players need the same version.

## 2.2.1

**Hotfix: classes from other mods, Arrest and scooters – 19 Dec 2026**

### Changed

- **Classes from other mods** - a class the mod can't place now takes every order, like the assistant: Escort, Clear, Arrest, Field medic, all of them. Before, it was refused. A class is placed by its primary skill: weapons = security, medical = the doctor, helm = the captain, mechanical / electrical = mechanic and engineer. A class that can be placed keeps to its own work; a mechanic or engineer from another mod now finds "Activate beacon", "Repair hull" and "Overload the reactor" in the wheel too.

### Fixed

- **Arrest** - a bot without a melee weapon of his own said there was no stun weapon although stun batons were on board, and the order ended. He takes one now.
- **Arrest** - whoever took a shotgun along often left without spare batteries for his stun baton.
- **Scooters** - a weak battery no longer stays in the scooter when it is put back; it ran down over the rounds. The bot puts a charged one in and brings the weak one to a charging dock or the sub's batteries. On a long order it is swapped between two trips.

Server and players need the same version.

## 2.2.0

**The Missions Update – 18 Dec 2026**

The mod is simply called **Crew Initiative** now (it was "Crew Initiative – Expeditions").

### New

- **New order: Come with me** (Team ring, any crew member) - the bot goes where *you* go: on board, out through the airlock, into caves, wrecks, beacon stations and docked stations. Security covers you and doesn't chase. A medic comes along as your field medic. If somebody goes down and no medic is near, one of them bandages him and brings him home. Whoever is low on air or badly hurt says so, goes home and comes back when he is fit. The order stays until you take it off. In multiplayer each player has his own followers.
- **New order: Get ready** (Site ring, security and assistants) - the officers arm up, line up at the docking port, or at the airlock for a wreck, and *wait*. "Clear outpost", "Clear wreck" or "Arrest" to any one of the crew is the word to go: everybody who stands ready goes in with him.
- **New order: Fetch mission items** (Collect ring, only while a salvage mission has something in range) - the crates of lost cargo, the terminal in a wreck, an artifact. For an artifact the bot takes an artifact transport case and batteries from your sub. A wreck with something hostile in it has to be cleared first. Not in alien ruins.
- **New order: Overload the reactor** (Site ring, only at an abandoned outpost whose mission wants the reactor destroyed; mechanics, engineers, assistants) - clear the station first. The bot sets the reactor to blow, calls everybody out and comes home. Then undock.
- **Nest missions** - "Clear cave" goes to the cave with the nest, clears it, destroys the eggs and comes home.
- **Eggs in abandoned outposts** - "Clear outpost" destroys them too when the mission asks for it.
- **Mineral missions** - the miners take the mission's ore first and say so when there is enough of it.
- **Beaten enemy submarines count as wrecks** - clear them, loot them. Beaten means it lies still and is badly flooded, or nobody of its crew is on his feet any more. One that still fights is left alone.
- **One line over the radio** when a mission's goal comes into range. What was brought home for a mission is marked "Ignore this" until the round ends.
- **The wheel says how far away a place is.**
- **New settings** - *What the command wheel shows* (everything in range as before, only places your crew has discovered, always all orders, or the old wheel), *The team stays together*, *Extra care for crewmates against creatures*, *Cave range* (200 m, up to 600), wild plants on the mineral scanner.
- **Two more languages** - Japanese and Korean. Machine translated - tell me what reads wrong.

### Changed

- **Into a station together** - officers gear up, line up at the docking port and go in as a group, as they already did for wrecks and caves.
- **Many creatures in a station** - the officers stay together and let them come instead of each running after one of his own.
- **The better made weapon** is taken first (good, excellent, masterwork). Rocket and grenade launchers are never fetched.
- **In a fight on foot** the one in front ducks when somebody behind him shoots.
- **Way home from a cave** - the team swims home together and waits for whoever falls behind.

### Fixed

- **Friendly fire** - much less of it. The officers look at the line of fire all the time now and hold their fire for crewmates, hostages and station people. Nobody stands in the beam of a plasma cutter any more.
- **Stutter** - the game hitched every second while bots were in the water and your sub was moving.
- **Scooters** - the crew really rides them now, in narrow caves and flooded wrecks too. A bot who goes without one says why.
- **Far caves** - bots find their way there and back. The whole team takes the same way.
- **Air** - everybody turns for home in time: the distance to the boat counts now, not only how full the tank is.
- **Black smokers** in the abyss - the crew swims round the hot water over them. It burned everybody who swam through.
- **Field medic** - looks after the living before bringing home a body, keeps behind security, and takes more of the husk cure along.
- **Officers shut in** inside a wreck pry the door on their way out open.
- **Beacon stations** - on the station Asumus the sonar sometimes stayed off although the power was back.
- **Guns with a launcher under the barrel** - the crew finds and reloads their magazines now. Before, it only looked for grenades.
- **Repair hull from outside** finds holes in sloping pieces of the hull too.

Everything from 2.1.1 is in it as well. Thanks to Cattoblasta, Whiskey Fool and Samurai Doge for their reports and ideas.

Server and players need the same version.

## 2.1.1

**Hotfix: rescue, medic and security – 17 Dec 2026**

### Fixed

- **Rescue** - the doors on the way to your boat are opened for freed hostages. Before, they often stayed behind in the cleared station because they could not open them.
- **Field medic** - medicine that doesn't stack no longer fills every pocket; one kind takes two pockets at most. Medicine that would hurt the patient when it goes wrong is only used by somebody skilled enough for it.
- **Husk infection** - the field medic gives the cure earlier, before it is too late.
- **Security** - officers with a gun that is too heavy for them no longer freeze with the trigger held down and shoot their own crew.
- **Creatures on board** - unarmed officers fetch their guns first, unless the creature is right at them. Officers no longer leave without a gun because it could not be reached for a moment.
- **Clear wreck** - a wreck with nothing alive in it is no longer "cleared" at once. The officers go in and open its shut doors first.
- **Automatic retreat** - everybody gets their order back once they are on board and it is quiet again. A retreat you order yourself stays a retreat.

Server and players need the same version.

## 2.1.0

**Hull repair, assistants and scooters – 16 Dec 2026**

### New

- **New order: Repair hull from outside** (Site ring, shows while your hull has a leak; mechanics, engineers, assistants). The bot takes a welding tool and a diving suit, goes out through the airlock and welds your *outer* hull from the water side - every damaged piece up to full health, one after the other, leaking ones first. He comes in early when the tool is empty, his air runs low or something hostile comes near.
- **Assistants can be given every order** - clear cave, hunt, escort, arrest, bring prisoners, clear outpost / wreck, field medic, mining, beacon, looting. Where a real officer or doctor is on the same job, the assistant follows that one. They shoot worse than security - don't send them alone against a swarm.
- **Looting talents work for the bots** - Gene Harvester and Bloody Business (monster corpses), Scrap Savant (wreck containers), Scavenger (containers outside your sub). The bot now opens the corpse or container first, so the talent triggers, and what it adds is looted with the rest.
- **Scooters in caves** - the crew rides there too now. They get off only right in front of an ice spike, crystal spike or exploding mushroom, cut it, and are back on the scooter a second later.
- **Raiding a friendly station** - off by default. Two settings: *Raid: loot friendly stations* and *Raid: attack friendly stations*. With one on, "Clear outpost", "Loot outpost" and "Arrest" also work at a friendly station, and a warning asks once per station (Yes / No) before anybody sets out. Looting is theft by the game's rules; an attack turns the station's guards and whoever is armed against you, the other dwellers are left alone, and every wound costs reputation. Your own stations are never touched. On a server only the host can order a raid.
- **Spare oxygen tanks per diver** (0-4, default 1). A miner heading for a cave and the field medic take one more.
- **Less radio chatter** (off by default): the routine lines are left out. Warnings, refusals and results are always said.
- **More settings for the host**, every default as before: hunt radius, how careful "too many" is, classes keep to their own work, only admins give the mod's orders (server), prisoners are searched on board, arrest never shoots to kill.
- **Mining from where the bot is**: the order given to somebody who is already out in the water searches round him, not round the sub.
- **Four more languages**: Spanish (both of the game's Spanish settings), French, Polish and Turkish. Not checked by native speakers - tell me what reads wrong.

### Changed

- **Settings page**: the game's normal font instead of the small one; long labels break into a second line instead of shrinking.
- One button per job at stations: "Clear outpost" and "Loot outpost" stand for every station (abandoned, or friendly with a raid setting on).
- The classes keep to their work: security, doctors and the captain refuse "Mine minerals", "Activate beacon" and "Repair hull" (mechanics, engineers and assistants do them). A setting switches that off.
- Mining: the search radius is 200 m by default (was 150; a value you set yourself is kept).
- "Fall back from too many" looks at the ammunition: officers with nothing left to shoot count for much less, so a team with empty guns falls back sooner - and swims home instead of knifing a swarm.
- Close combat without ammunition: an officer goes at what bites him instead of backing away, and a blow swung within the weapon's reach lands.

### Fixed

- **A crash** when a security officer geared up and a weapon from another mod was on board whose magazine slot has no list of what fits.
- **Boats with the airlock hatch in the roof** (the Orca): the whole team got caught on the hatch's rim for 10-20 seconds, going out and coming home.
- **Hosts: settings that went back to their old values** - settings changed during a multiplayer session are written to disk at once now.
- **Disposable diving suits** were only left alone in an English game - in every other language a bot could put one on and die in it. They are recognised in every language now.
- **Frozen doors at beacon stations**: a door the mod held open for a bot did not react to your button for as long as the order ran. It is given back as soon as the bot is through.
- **Scooters, loot corpses**: a bot carried his scooter but never got on right beside the boat. And when another mod puts his scooter away between two trips, he takes one again at once.
- **Wrecks with something docked to them** (a wrecked shuttle, a second hull part - common in wrecks from other mods) were not found by the wreck orders.
- Mining: a miner could stand in the gear step for the rest of the round when the game dropped his tank fetch at the wrong moment (rare).
- **Recover lost cargo missions**: looters sometimes emptied the mission's crate and left it in the wreck. They never take anything out of a mission's crate now: it comes home closed, or it stays where it is for you to fetch.
- **Loot marked items**: bots no longer stop behind your own airlock on the way home, doors can't be marked any more, and a marked crate is put down when the shelf is full.
- **Damaged and flooded beacon stations** hardly ever came on: the bots hung in front of a junction box, at a machine they couldn't reach or at a part on the station's roof. They weld the hull first now, share out the cut wires, and leave what can't be reached.
- **Stutter** while a mining team swam through a big cave area far from the boat is mostly gone.
- **Bots caught on an edge in the water** - under a gun on the hull (Humpback), at wreck walls, at hatches nobody can get into: they swim clear and take another way.
- Bots left behind in a station or wreck: the way home is tried again instead of given up after the first time, and they climb out of a half flooded shaft.
- A badly hurt officer waits on board to be treated instead of running against doors.
- **Beacon stations with power**: the crew uses the station's airlock like one now - sea door shut, pumped dry, then the inner door - so the station stays dry. Looting a running beacon station works, and bots no longer get left behind inside (a shut hatch pressed by three bots at once, a duct block clamping one).
- **Looting abandoned stations and wrecks**: long waits in front of shut doors and at targets that can't be reached are gone.
- Doors the mod opens and holds slide open at their own speed instead of snapping.
- Walking over into a docked station: the crew takes the first room behind the docking port instead of a dead end beside it.

Server and players need the same version.

## 2.0.2

**Hotfix: the miner's tanks – 14 Dec 2026**

Two reports, both fixed. Nothing else changed.

- **The plasma cutter ran empty and the miner stayed at the ore** (thanks, Whiskey Fool). He now puts a spare tank into the cutter out there. With none left he says so over the radio, goes back to the sub for a fresh tank and heads out again.
- **The miner didn't change his own oxygen tank** (thanks, ARTEM-nik). With a spare tank on him he now swaps it in and mines on instead of turning home.

## 2.0.1

**Hotfix: the multiplayer wheel – 13 Dec 2026**

### Fixed (multiplayer)

- An order from a group with only ONE entry left - for example "Arrest" alone under Combat, "Bring prisoners to the sub" alone under Collect, or the field medic alone under Team - was lost: it looked given for a moment and was gone again, with nothing said. The wheel now shows that order itself, and it arrives.
- Mining and Retreat are no longer refused by the server when a player's wheel shows them (e.g. with "Always show all orders" switched on).
- The Site group only lists what is really there (outpost / wreck / beacon station).

### New

- Setting "Never fight the big ones" (on by default). Switched off, Moloch, Watcher, Giant Spineling and the rest of that list are targets like any other creature. Leave "Fall back from too many" on if you do - a Watcher can still wipe a team of four.

Server and players need the same version - update both. Singleplayer behaves as in 2.0.0 apart from the new setting.

## 2.0.0

**The Multiplayer Update – 13 Dec 2026**

The biggest update so far.

### New

- **Multiplayer (first version).** The mod now also runs on a server – the same Workshop item, no second mod. The server needs the mod enabled, because the bots think there. The wheel has the same groups as in singleplayer and only shows what makes sense right now. The mod's settings are the server's: the host, or a player who may manage the server's settings, changes them – everybody else sees them. Marks for "Loot marked items" are shared by all players. The mod's orders are for bots only, never for another player's character. Please report what you see.
- **The wheel has a fifth entry: Combat** – Clear cave, Hunt and Arrest. "Team" is now Escort and Field medic only.
- **New order "Retreat".** In the wheel while somebody is on one of the mod's orders: every order of the mod is taken off the whole crew, everybody out there comes home and puts his gear back.
- **Underwater scooters.** A bot going out on one of the mod's orders takes a scooter from the sub when there is one (and a charged battery cell for it), rides it across open water and puts it back afterwards. Not enough for everybody: the first of the group take them and wait for the ones who swim. Looters take the cargo scooter and fill its hold. Setting, on by default.
- **New order "Hunt".** Security goes out and hunts down everything hostile in the open water within 80 m of the sub - never into wrecks or caves. Nothing left: home, the order ends. In the wheel under Combat while something hostile is near.
- **Thalamus wrecks.** "Clear wreck" knows the thalamus: the officers fight the cells off and go for the brain. They stay out of the fire of its guns; with your sub parked inside their reach nobody goes out - the officer tells you to move the boat. **Not supported yet: the R-29 wreck while its thalamus is alive.**
- **Beacon stations without a reactor** (KeilaJoa) are switched on at their lever and switch. **Not supported yet: Hissihiss, the station with the lift** - the order ends with a radio line.
- **Ice in front of a hatch** is cut away before going in.
- **The big ones are never attacked** - Moloch, Bone Thresher, Crawler Broodmother, Giant Spineling, Golden Hammerhead, Hammerhead Matriarch, Watcher, Latcher, Charybdis, Endworm and their kind. An officer who sees one says so.
- **Fall back from too many** (setting, on by default). Far more creatures out there than the security on the mod's orders can take on: nobody goes out, the team waits on board for up to two minutes and leaves once it has been quiet for ten seconds. A team that is already out gets the retreat. One of the big ones counts as too many by itself when it is within 25 m or after one of the crew.
- **Intruders first** (setting, on by default). While a creature is alive inside your sub, nobody on the mod's orders leaves through the airlock, and security on those orders fights it first.
- **Arrest: not against too many** (setting, on by default). More than three hostile humans on their feet per officer: nobody goes in, said over the radio. More than one and a half: the guns come out at 60 % health instead of 25 %.
- **Arrest: whom an officer goes for.** A target of his own first, one who is down before one on his feet, then whoever is fighting one of the crew, one with a gun before one without, one in his own room, then the nearest by the way there.
- **Arrest in stations with owners:** dwellers who attack your crew can be arrested too; nobody is shot there.
- **Clear outpost gives up on somebody it cannot reach** and says where he is, instead of waiting for ever; shut doors round him are opened first (abandoned outposts). The loot order then ends with a radio line as well.
- **Dangerous things:** nothing that reacts with water (sodium, potassium, lithium) goes out in a bot's pockets; nitroglycerin is never dropped.
- **Loot corpses only while it is quiet** - a looter waits on board while something hostile swims near (security goes all the same).
- **Diving suits:** the stronger suit first, the broken one never; the combat diving suit and the slipsuit are left for security.
- **A husk infection is treated on board** by the infected crew member himself when nobody else does.
- **New setting** "Treat stations of a hostile faction like abandoned outposts" (off by default).
- **Fixed: the miner took the tank out of his plasma cutter** for his diving suit when his air ran low and then couldn't cut any ore. The cutter's tank is left alone now.
- **The team loots dead creatures in caves on the way** (setting, on by default) – nobody swims out alone for a body afterwards.

### Docked stations

- **Field medics no longer put on diving suits and swim out** when their officer fights somebody in your airlock room (seen in a real game during an arrest at a docked outpost).
- **No diving suit and no scooter for a walk** through the docking port; the walk home aims at the room at the port, and the abandoned outpost's shut doors on the way are opened.
- **The field medic comes home** from the docked station when the operation is over, takes medicine from your own sub only, and no longer starts anew at every prisoner the officer delivers.
- **An arrest reaches somebody inside your own airlock** and somebody in the other of two docked subs.
- Loot corpses in a docked beacon station walks over instead of leaving through the sea airlock.

### Fighting

- Rubber shells and other stun rounds are only taken when there is nothing else; a gun with spare ammunition on board comes before one with only its magazine.
- **The team reaches the enemy together.** On "clear cave" nobody swims ahead and fights alone any more – the officers stay together and look back for their field medic.
- **Front and line.** Two officers on one enemy: the better gun stays behind, the other holds the front. A crew mate with only a knife fights from the side instead of standing in the line of fire.
- **Knife and crowbar actually hit** – the crew goes right up to the enemy before striking.
- **Downed husks are finished where they lie** so they don't get up again.
- **A badly hurt officer falls back to his mates**, not alone through the enemy.
- No more shots through walls at point-blank range; no more circling next to an enemy without attacking it.
- **Security no longer loads grenades or explosive rounds by itself** – an officer fired a 40 mm grenade at a husk three metres away inside a wreck.
- **"Activate beacon" no longer walks into a station with something hostile inside** – "clear it first".

### Field medic

- **A full bag:** a stack each of bandages / plastiseal, saline / blood packs and morphine – the better one if you have it. Several medics share. What you put into his inventory yourself is simply used.
- **Only the field medic carries medicine** – security and miners no longer take bandages.
- **He treats what he can first** instead of dragging a downed crew mate off because of one thing he has nothing for.
- Dragging somebody home through the water no longer slips every moment, and he no longer hangs on a dropped gun while his mate lies out cold.

### Mining and caves

- **The next group of ore close by is mined too**, also a little beyond the search radius.
- **The way home out of a cave:** no more pressing against a wall and wandering off through the vents.
- **Narrow passages** are no longer taken for solid rock. The iceberg sealing a cave is cut at once.
- **The nearest ore first** – by the way to swim. Ores are cut from where the beam reaches. Ice spikes always first, with more distance.

### Doors, hatches, airlocks, beacon stations

- **Station doors and hatches: the button first, always** – by hand only when the button does nothing. One set of door rules for every order.
- **Subs whose only doors to the sea are docking hatches** (R-29, Camel, Remora, Selkie, some mod subs): the crew now gets out and in.
- **Activate beacon:** only one crew member puts a fuel rod in.
- **Diving suits: the tank first** – no more running about for air in a suit already on.
- The whole team uses the same airlock; coming home, it opens earlier.

### Also new

- **Marked items show an icon**; Ctrl + middle click no longer opens the command wheel.
- **New setting "Security falls back below this health (%)"** (default 35).
- **A new settings page** - sections, two columns, and every automatic feature has its own switch.
- **Your own orders stay.** In singleplayer, taking control of a bot for a moment no longer takes the mod's order off him.
- After a retreat an officer on his way home only fights what comes for him - he no longer goes after a creature far off.

### Big mod packs

- Security and medic jobs from job mods are accepted. **Neurotrauma:** no blood packs from the field medic (blood types), saline instead. **Enhanced Armaments:** magazines are counted right.
- **Kubek's Advanced AI:** both mods now also work together on a server.

### Other

- **Simplified Chinese** now comes from gaowe's translation mod [Crew Initiative AI汉化补丁](https://steamcommunity.com/sharedfiles/filedetails/?id=3853833683) – thank you, gaowe! The mod's own machine translation is removed.

## 1.2.4

**Hotfix: trash cans – 13 Dec 2026**

- **Trash-can looting is now off by default.** The crew no longer walks into a docked outpost on its own. Want it? Switch "Bots loot trash cans when docked at an outpost" on in the mod's settings. If you had the mod installed before, please check the switch – your stored setting may still say on.
- **Fixed: the crew could walk into a station nobody lives in.** With the switch on, they now only go where friendly NPCs live, nothing hostile is inside and the air is breathable. Before, a derelict base from another mod could count as a normal outpost – the crew went in and died. Thanks to MoonShi for the report.

## 1.2.3

**Nobody is left behind – 12 Dec 2026**

### Field medic

- **A crew mate lying unconscious is not left behind.** On the run or with something hostile about, the field medic grabs a mate who is out cold within 12 m and takes him along to the sub (before: only when it was quiet). Not when the medic is nearly down himself.
- **Going out for somebody who is down: at once.** No tidying the pockets, no packing the bag first – suit, air, out.
- On board with the patient out in the water: he goes out through the airlock first instead of looking for a way from inside.

### Other

- The mod now comes with a **LICENSE.txt**: all rights reserved; compatibility mods that work with Crew Initiative at runtime are welcome (they must require this mod and name it), re-uploads and copies of its files or code are not.

## 1.2.2

**Beacon stations – 12 Dec 2026**

### Beacon stations

- **Stations whose only door to the sea is their docking hatch** (e.g. Taskumatti): the crew found no way in when you weren't docked. An undocked station's docking hatch is now simply its door – opened by hand, used as the way in and out.
- **Looting a station that is running again:** it pumps its airlock dry and the inner hatch has no button on the diver's side – the looter hung in the shaft and gave the loot up. Shut doors on his way: he goes to the door, presses its button, and pulls it open by hand if that does nothing.
- **Locked in on the way out:** the door to the sea is only opened from the airlock itself, the inner doors go back to the station first, and the shut door between him and the way out is opened like the others.
- **The outer door is shut behind him on the way in, too** – a station without its own automatic kept taking in water.
- Out of your airlock the crew now swims to a wreck or station at once, no more wobbling beside the hull.
- "Loot wreck / station" only takes bodies within 8 m of the site. Bodies further out belong to "Loot corpses".
- "Activate beacon" is only in the wheel with the station in range, like its clear / loot orders.

### Changed

- **The order icons now look like Barotrauma's own:** the same dark disc and ring as the game's order icons, no glow. The motifs are unchanged.
- **New setting "Always show all orders in the wheel"** (off by default) – for everyone who took the wheel's filter for a bug.
- Clear wreck: the officers go over together (one waits up to 45 s for the other gearing up).
- New radio calls: "not much ammunition" when the sub has too little, "nothing left in my bag" from the field medic.
- The field medic turns back with his officer when the officer goes back to work.
- The miner swims out of vents / spikes before he waits for his escort.
- No diving mask from a bot's own pockets on the mod's orders either.

### Fixes

- **Side by side with Kubek's Advanced AI 3.5.7 in the command wheel:** the Crew Initiative section and his Ore Run section are both there (before, one could push the other out).
- **An officer out of ammunition kept backing away with the empty gun** instead of using his knife – now he goes for the melee weapon.
- An officer could drop "clear cave" or "clear wreck" in the middle of the job to treat somebody.
- Arrest: a target further than 20 m away – the officer walks up to him first.

## 1.2.1

**Preview picture – 12 Dec 2026**

Only a new preview picture on the Workshop.

## 1.2.0

**The Prisoner Update – 12 Dec 2026**

### New order: Arrest

- **Security takes hostile humans alive** (wheel: Team → Arrest) – in a site you are docked to, or on your own sub. Stun baton in each hand, handcuffs on as soon as the target is down. A handcuffed enemy counts as dealt with for your crew, the turrets and missions.
- Gear from your sub first: helmet, body armor, a gun for emergencies (holstered), two stun weapons, handcuffs shared between the officers, four spare batteries.
- Every officer goes for his own target. Out of handcuffs or batteries, he fetches more.
- Below 25 % health an officer fights for real – an arrest is never worth an officer.
- Outpost dwellers and hostages are never arrested.

### New order: Bring prisoners to the sub

- **Hostages** (wheel: Collect, security): once the place is clear, a bot takes their handcuffs off and sends them to your sub. They go to the room you stood in when you gave the order.
- **The people you arrested** are brought in too: each one gets a shot of **paralyzant** (keep some on board – a few doses per prisoner), then they are dragged to your sub, over ladders as well. One bot per prisoner.
- **Searched at the end:** once everybody is on board, the officers take everything off the prisoners – except handcuffs, ID card and headset – and put it into your cabinets (never anything stolen).
- **Prisoners keep still and are kept alive:** an arrested one in handcuffs doesn't run, fight or slip his cuffs, and a medic with the Field medic order stops his bleeding and treats him when he is critical – in the station and on your sub.

### Teams stay together

- The miner waits for his escort, officers on "clear cave" follow one leader, the officer waits for his field medic, and the team goes home together.

### Field medic

- **Works in docked abandoned outposts now** (he did nothing there before).
- Gives **CPR** to a crew mate who is out cold and short of air, and goes to somebody unconscious also under fire.
- Puts one of his spare oxygen tanks into the suit of a crew mate who is out cold with an empty tank.
- Careful where humans shoot: stays behind his officer.
- Packs his bag before he leaves (tools and syringe gun stay on board).
- **The last one standing:** when his officer goes down he takes the officer's gun and ammunition and fights; without a gun he fights on with baton or knife as long as the officer is alive. If he can't fight at all he swims home – shooting on the way if he has a gun.
- **Brings the unconscious home:** nothing hostile about and nothing in his bag that helps – he drags the crew mate through the airlock to your medical storage and treats him there.
- Stays with his patient instead of picking a new one every second. Hands a borrowed gun back at once.
- "Someone is down" radio call when a crew member lies unconscious out there and no field medic is out.

### Security

- **Patched up on the spot:** a hurt officer (below 35 %) with a field medic next to him and nothing hostile near stays where he is and goes on at 70 % – no more swimming home and out again. Cave, escort, wreck and outpost.
- Leaves stun baton, handcuffs and loose batteries on board for trips into the water (cave, escort, wreck). "Arrest" still takes them.
- **No diving masks on any order.** A mask you put into a bot's inventory yourself stays with him. Mind stations with bad air.
- No shooting through rock or ice, cutting ice isn't broken off for a creature behind it, and the plasma cutter is never used as a weapon.
- Out of ammunition: goes straight at the enemy with the knife and strikes.
- Clear cave: camouflaged creatures (mantis) count, and the officer turns back when something shows up on his way home.
- Clear wreck: no more hanging at a door while a creature swims about outside; no chasing creatures away from the wreck.

### Caves, wrecks, airlock

- Ice between the miner and his ore is cut at once. Level hazards (vents, slowing plants) are avoided where possible.
- Leaving a wreck: the exit is chosen over the whole wreck; through the wreck when that is much shorter than round it.
- Nobody leaves the airlock while the sub is moving faster than 1.5 km/h.

### Fixes

- A looter stayed standing in a docked outpost when his job ended there.
- "Wreck's clear" although the officer never got there.
- Security no longer picks up fired bullets.
- Crash when a field medic let go of a body he was taking home.
- An officer could stand still for 20 s instead of fighting an enemy far off.
- ID cards and headsets stay on bodies (an ID is still taken where a safe needs it).

**New translations:** Brazilian Portuguese, Russian and Simplified Chinese (machine-made – corrections welcome).

New icons for Arrest, Prisoners, Escort and Team.

## 1.1.3

**11 Dec 2026**

### Crash fixed

- **The game could crash when a security officer picked up a fired harpoon / shot again** (clear cave, escort). Fixed.

### Caves

- **Bots find their way into and through caves much better.** No more hovering in a tunnel with nothing in sight.
- **Ice sealing a cave is cut** by a bot with a plasma cutter when there is no way round. In 1.1.2 "clear cave" could hang in front of the iceberg.
- Two officers on "clear cave" no longer wait up to a minute for each other before going out.
- A field medic who gets no diving suit stays on board (and says so) instead of holding up the team at the airlock.

## 1.1.2

**11 Dec 2026**

The biggest update so far: the crew finds its way much better - round your sub, in caves and inside wrecks.

### New: the crew finds its way

- **Better ways everywhere** - round rock, ice and hulls, and inside wrecks and beacon stations, mod wrecks too.
- **Inside a wreck** bots reach creatures and doors in torn-open parts they couldn't get to before, and open a shut door on their way first.
- **On the way home** they swim round hulls and rock the short way – no more long detours under the sub's belly.

### New: the mining team shares the work

- **The companions carry the ore.** Escort officers and field medics take the minerals the miner has cut loose; he goes straight on to the next one and only picks up himself when their bags are full.
- The escort keeps to his miner in cave tunnels instead of losing him round a bend.

### Security

- **Always shooting – also while swimming.** No more pausing with a clear shot.
- **Out of the line of fire:** a medic, or an officer fighting with his knife, steps aside for the one with the gun.
- No more shooting at walls or through the hull; backs off into open water instead of a dead end.
- **Helps crew mates:** a creature attacking one of your crew comes before the doors.
- Two officers no longer work on the same door or wait for each other at one.

### Field medic

- **Stays with security and heals, also under attack** – no more running away.
- Heals earlier (below 70 %), treats husk infections and takes the cure along when husks are around.
- One medic per officer. The field medic order goes to a medic or to nobody.

### Every order

- **No more swimming home in the middle of an order**.
- Order cancelled out there: the bot comes home by our own way and puts his gear away.
- Clear cave finishes instead of chasing a creature it can't reach forever.
- Loot corpses / loot wreck: a thing that doesn't fit is skipped, the rest is taken.
- Airlock: bots going out don't wait for the pump when nobody is coming in.
- Diving suits go back into a suit locker; all taken = dropped there.
- Old oxygen tanks and empty magazines are kept, not dropped in the water.

### Fixes

- Heavy frame drops during "clear wreck".
- Red console error and lost looters when a body despawned.

### Known

- With the sub parked right under a wreck, looters can hang for a few seconds in the narrow gap on the way home.
- Some mod subs whose airlock the bots don't find (e.g. the Tern).

## 1.1.1

**Fixes from your reports – 10 Dec 2026**

Thanks for all the feedback on the Expedition Update!

### Security stays on board unless you send it out

- **Calls for help, rescue and recovery are gone.** Security no longer leaves the sub on its own – the officer at the guns stays at the guns, and no more radio loop with officers going round in circles outside.
- Your orders decide who goes out: give an **escort** along when the team needs protection.
- Still there: officers already in the water (escort, clear cave, clear wreck...) attack creatures near them and near the crew, and crew attacked out there swim to the nearest officer.
- The setting is now called **Security radar outside**.

### Field medic

- Goes out in the same airlock cycle as the officer, and follows him straight into a wreck.
- Stays with a hurt officer on his way home – treats him and drags him in if he goes down – until he's on board.

### Wrecks: faster trips

- The way out of a wreck is measured through its rooms, not through walls – no more swimming off the wrong way and ending up on top of the wreck.

### Getting home

- Bots come home through the airlock they went out through. An outer door that won't open (e.g. a docking hatch on some mod subs) is skipped instead of waited at.

### Fewer clashes with Kubek's Advanced AI – your orders win

- "Bots with orders help looting trash cans" is now **off by default** – a bot at the reactor or the guns stays there.
- The help for stuck bots and the "close the outer door behind them" helper only look after bots on Crew Initiative orders – bots doing the game's or another mod's jobs are left alone.

## 1.1.0

**The Expedition Update – 10 Dec 2026**

Crew Initiative now does one thing and does it properly: **expeditions**. Mining, wrecks, beacon stations, abandoned outposts, caves, corpses. Everything the bots did on board is gone. **For the ship, use Kubek's Advanced AI** – KAIO runs the ship, Crew Initiative runs the expeditions, and the two don't overlap. New name: **Crew Initiative – Expeditions**.

### New command wheel

- **Four entries instead of seven**, in teal, with new icons: **Mining/Harvesting**, **Site**, **Collect**, **Team**.
- **Only what makes sense right now** – nothing to mine, no mining; no wreck in range, no wreck orders. A group with one option left is given with one click.
- **Site** shows one option per place with its own icon: clear / loot the **abandoned outpost**, the **wreck** or the **beacon station** in range, and **activate beacon**. Docked at an outpost with a wreck nearby? You pick.
- An order given to the wrong crew member (e.g. field medic on a security officer) goes to someone who can do it.

### Beacon stations

- **Activate beacon** – docked or not: he swims over, gets the doors open (button first, by hand if there's no power), wires, repairs, fuel rod, reactor, sonar – then comes straight home and reports on the radio when the beacon is up.
- **Clear and loot beacon stations** like an abandoned outpost – never cut open like a wreck. Doors are opened one at a time, like an airlock. Loot it first, then activate it.

### Abandoned outposts and looting

- Security clears it, then everyone loots: normal loot first, then the big things (planter boxes, ammo boxes), last the ID cards and the safe.
- **Loot corpses** now also takes the bodies inside wrecks and beacon stations (once nothing hostile is alive in there).
- The way home out of a wreck is the opening that leads home, not just the nearest one – no more bots stuck on top of a wreck.
- Looters carry a **metal crate from your sub** (never one in the deconstructor, set to "Ignore", or with mission cargo / stolen goods inside).
- **Nothing stolen is ever touched** – nothing that would cost you reputation, not even a crate with such a thing in it.
- Loot is put away into the cabinets on board (pockets first, toolbelt/backpack only when full), and the looter with the ID card opens the safe.
- New order **Loot marked items**: **Ctrl + middle click** marks single items anywhere out there (water, caves, wrecks, stations, open containers) – the bot fetches them and puts them away.

### Stuck bots

- A bot that makes no progress gets a new path or frees himself; when nothing helps he gives that move up and says so on the radio. No teleporting.
- **Docking ladders**: bots no longer let go of the ladder in a docking shaft, and the mod now pauses with the game (it used to shake bots off the ladder while the console or menu was open).

### Security, caves, mining

- Security shoots even with another enemy in front of the target and right up close, backs off from enemies coming at him in melee, and only uses his melee weapon when he's out of ammo. Empty magazines stay in his inventory.
- **The mining team stays together**: miner, escort and field medic go out through the airlock in one cycle and come back together; the miner waits on board for his escort. Crew under attack hide behind the officer, not in his line of fire.
- **Field medic**: follows the officer's footsteps through caves and comes back the way he came; carries bandages, blood packs and morphine plus a spare oxygen tank.
- Clear cave: harpoons and loot collected right after a fight, "cave's clear" right after the last kill, two officers go out and come back together.
- Officers fire from further away (~18 m).
- Mining: the cutter is refuelled every trip, no more circling an ore, no more swimming into ice spikes.

### Removed – use Kubek's Advanced AI for these

Automatic reactor fuel, hull/device repair and wall welding, tidying/sorting/refilling, diving gear off on board, the on-board medic and the fire command. Self-care and gear return after our orders stay.

## 1.0.3

**9 Dec 2026**

Mining with an escort works as a real team now, plus smarter repairs and security. Thanks for all the reports! Still EXPERIMENTAL.

### Mining team (miner + escort)

- **They go out together** – the miner waits on board until his escort has his gear, even if you give the escort order a moment later. One airlock cycle for both, the escort leaves the airlock first.
- **They come back together** – the team gathers outside the airlock and goes in in one cycle; nobody is left outside.
- **No more waiting in the airlock** – the inner door opens as soon as the outer door is shut; the pump keeps pumping meanwhile.
- **No more "dancing" in front of the airlock door** and no more hanging on the hull above it – they go straight in through the open door.
- **Ice spikes** – the miner cuts every ice spike on his way with the plasma cutter (never through rock). The escort never swims into them: he waits until the miner has cut them.
- **Under attack** – the miner swims to his escort instead of fleeing in any direction.
- The escort no longer grabs the diving suit the miner was going for.

### Security

- **Harpoons are picked up again** – when nothing hostile is near, officers out in the water collect their fired harpoons/spears and reload or carry them.
- **Fire command shoots ice spikes** – with no creature to shoot at, the gunner fires at ice spikes in range (also the long ones on the walls that damage the sub) until they break.
- **Gunners help with repairs** – nothing to shoot at and nothing hostile near the sub: the gunner fixes leaks and runs back to his gun as soon as something shows up.

### Repairs

- **Hull first** – while a leak into a room is open, mechanics/engineers/assistants fix the leaks before repairing devices.
- **Doors are opened** – a bot fixing a leak opens a closed door that's between him and the leak (own sub only, never airlock doors or doors set to "Ignore").
- Wall welding only picks wall sections that can be reached from the room next to them (no more glitching at unreachable walls).
- Bots hanging on a ladder (e.g. in a ballast tank) free themselves – now every bot, not only on Crew Initiative orders.

## 1.0.2

**9 Dec 2026**

- **Crash with game version 1.15.38.1 fixed.**
- **Leaks are fixed completely**, by every bot who has or can get a welding tool, also holes in the outer shell with no room behind them. The diving suit goes on before a leak in a flooding room and comes off again afterwards.
- **Automatic repairs work again** (before, they only looked at damage somebody had reported).
- **Reactor:** the fuel rod swap no longer hangs, a spent rod never goes back in, and somebody on board takes over while the engineer is outside.
- **Fire command** goes on after a gun ran out of ammunition.
- **Mining:** ice is only cut when it really blocks the way, no long detours to ore a few metres away, "Max. minerals per trip" is 60 by default (was 12).
- **The escort stays with his miner** and no longer waits inside ice spikes or vents.
- **Airlock:** nobody waits outside while it is being pumped, it is no longer left open when bots go out, and subs with the airlock door right beside the docking port (Dugong) work.
- **Diving suits** are no longer left on the floor after an order.
- **Bots keep their own equipment** - whatever they have at the start of the round.
- **Wrecks:** no more detours round the outside to a door that can be reached inside.
- **Bug reports:** `crewinitiative_bugreport` packs everything into one ZIP.

## 1.0.1

**8 Dec 2026**

- **Automatic repairs without an order:** mechanics, engineers and assistants on board fix leaks and broken devices.
- **Loot corpses for everyone** - a direct entry in the wheel, any job; also dead enemies inside the sub.
- **"Ignore" is respected everywhere**, mission cargo and anything stolen or not yours is never touched.
- **Gear goes back where it came from** after every order; loot goes where it belongs and nothing is dropped on the floor.
- **Orders end by themselves:** mining when nothing is left within reach, escort when nobody is mining any more.
- **Doors:** bots close the outer airlock door behind them, at beacon stations too.
- **Caves:** bots take the entrance and the tunnels instead of searching along the outer rock.
- **Reactor:** a low fuel rod is always swapped for a fresh one, so the reactor keeps as many as it had.
- **Stuck bots:** somebody hanging on a ladder lets go and finds his way again; no more swimming all the way round the sub; nobody stays in the airlock after looting corpses.
- Orders no longer show twice in the crew list.

## 1.0.0

**First release (experimental) – 8 Dec 2026**

Your bot crew finally does the jobs outside on their own – on your orders. Singleplayer only, tested on the Mule.
Open the command wheel on a bot → the gold **Crew Initiative** section. Some entries open a second ring; the Security and Medic groups only show for those jobs. Nothing is forced: every feature is an order you can use or not.

### Orders

- **Mine minerals** – out through the airlock, ores with the plasma cutter and plants by hand, everything into the toolbelt/backpack and into a container at home. Spare oxygen tanks, cuts ice in the way, comes back along its own trail.
- **Abandoned outpost ▸ Clear / Loot** – security clears a docked abandoned outpost, then everyone else loots it.
- **Wreck & beacon ▸ Clear / Loot / Activate beacon** – security swims over, forces the doors and kills everything; looters bring the loot home; engineers repair a dead beacon, fuel and start its reactor and switch the sonar to active.
- **Security ▸ Fire command** – one officer per order mans a turret and fires at creatures, enemy subs and wrecks, nearest threat first, and reloads himself.
- **Security ▸ Escort** – an officer gears up when the miners go out, swims a little ahead, shoots whatever gets close and comes back with them.
- **Security ▸ Clear cave** – kills everything in the nearest cave (searches it when nothing is in sight), cuts ice in the way, comes back.
- **Medic ▸ On board** – sparing treatment: only what's really needed, the cheapest thing that works, one dose and then wait. Always keeps a full, mixed medical bag.
- **Medic ▸ Field medic** – treats on board; when security goes out, follows a few metres behind, stops bleeding, keeps people alive, drags the unconscious home and loots the corpses afterwards.
- **Medic ▸ Loot corpses** – every dead enemy in the water round the sub, emptied one after another, the loot put away. Ends when all are looted.

### Automatic – no order needed

- **Reactor** – a fuel rod running low (9 %, setting) is swapped for a fresh one, top priority.
- **Trash cans** at normal outposts are searched while docked.
- **Security radar** – officers in the water attack creatures within 30 m and anything going for a crew mate.
- **Calls for help** – crew attacked outside call on the radio; up to 2 officers come to help, also into caves. Unarmed crew swim to the nearest officer. *(removed in 1.1.1)*
- **Recovery** – after a fight security brings the unconscious and the dead back in and picks up lost gear. *(removed in 1.1.1)*
- **First-aid kit** – miners and security carry 2 bandages and stop their own bleeding.
- **Tidying up** – bots without an order keep the sub in order: free toolbelt on, empty suits/masks/cutters filled, things put where they belong. Their own equipment is never touched. *(removed in 1.1.0 – Kubek's Advanced AI runs the ship)*
- **Bags first** – loot and ore go into the toolbelt/backpack; gear lost in the water is picked up again.
- **Hazards** – propellers and oxygen-draining vents are avoided or crossed quickly; disposable diving suits are never used.

### Rules the mod keeps

Never touches your own or bought outposts, never costs reputation, no teleporting, wreck doors are visibly forced or cut open.
