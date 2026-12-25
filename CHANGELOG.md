# Changelog

Every released version of [Crew Initiative](https://steamcommunity.com/sharedfiles/filedetails/?id=3852883015), the newest first. Found a bug or have an idea? [Open a report](../../issues/new/choose).

[3.1.0](#310) · [3.0.1](#301) · [3.0.0](#300) · [2.2.4](#224) · [2.2.3](#223) · [2.2.2](#222) · [2.2.1](#221) · [2.2.0](#220) · [2.1.1](#211) · [2.1.0](#210) · [2.0.2](#202) · [2.0.1](#201) · [2.0.0](#200) · [1.2.4](#124) · [1.2.3](#123) · [1.2.2](#122) · [1.2.1](#121) · [1.2.0](#120) · [1.1.3](#113) · [1.1.2](#112) · [1.1.1](#111) · [1.1.0](#110) · [1.0.3](#103) · [1.0.2](#102) · [1.0.1](#101) · [1.0.0](#100)

## 3.1.0

**25 Dec 2026**

### Added

- Your bots on the sonar: every bot of your crew who is away from the submarine - in the water, a cave, a wreck, a station, a ruin - is marked on the navigation terminal, the sonar monitor and the handheld sonar, with his first name and how far off he is. Whoever is close together shares one label. The names can be read everywhere on the display and are stronger towards its edge. Only right beside the submarine there is just the mark, so that the middle doesn't fill up when six of them leave the airlock: point at it or zoom in and the names come out. It makes no noise, creatures don't notice it. In multiplayer only bots within 250 m of your own character are shown: the server doesn't tell your game where the others are. New setting "Show bots on the sonar", on by default; in multiplayer everybody has his own.

- The medical doctor on board now also treats whoever comes home hurt or sick from one of this mod's orders on their own feet, not only the unconscious ones: whoever is below 75 % health, bleeds, or has radiation sickness or an infection, with the medicine in your cabinets, the worst off first. Before, she stayed with one patient until he was done while the others walked about on board and got worse. Whoever is below 50 % doesn't go straight out again on his old order: he waits on board for up to a minute while somebody is treating him or on the way to him. A new order from you sends him out at once. Your own orders to her come first, and it is the switch that was called "Doctor looks after the rescued" (on), now "Doctor treats whoever comes home hurt". Not with Kubek's Advanced AI, which does this in its own way.

- Whoever collapses on board within five minutes after coming home from an order is looked after by the doctor as well, whatever their health bar says. With mods that decide themselves who is unconscious (Neurotrauma), somebody could lie there at 92 % health until they were dead, with the doctor standing idle on board.

- When none of your medics is on her feet on board - your only one lies there unconscious herself, she is still outside, or your crew has none - somebody else steps in: the idle crew member with the most medical skill. He treats the medic first, then whoever else came home or was on one of this mod's orders in the last five minutes and lies there unconscious, with what he can do no harm with. Not where somebody you have told "Rescue" is at work already. He gives a second shot of morphine at once when one alone wouldn't wake them before their air is gone. When a patient's breath runs out he gives CPR, from a medical skill of 25 on: with less he would do more harm than good. As soon as one of your medics is there again and fit enough, she takes over. Same switch.

- Called home with somebody unconscious in her arms, the doctor stays with him once they are on board: CPR and medicine first, her diving suit, tank and bandages go back afterwards. She used to put them away while he died beside her. Whoever was your field medic within the last five minutes counts as a doctor here, whatever their class. When somebody else carries him in, she drops what she is doing and goes to meet the two of them at the airlock, instead of waiting until he has been pulled to the medicine.

### On the way home

- Whoever is on the way home keeps walking or swimming and shoots at enemies in sight while moving. Nobody stops for every fight any more, and nobody goes up to the enemy instead of coming home. On foot they shoot at whoever is ahead of them or right beside them, in the water in every direction. Nobody shoots with one of yours in the line.
- In the water, somebody with a gun turns back when a crewmate without one is attacked behind them.
- Whoever lies unconscious out there when everybody is called home, or passes out on the way, is taken along by the others. They used to be left lying unless somebody was already carrying them.
- Somebody passes out in the water near your submarine, and the others are on board already: one of them goes out once more and fetches them, up to about 30 m; whoever still has medicine in the bag goes first and treats them out there. Only somebody who was out there on an order himself within the last five minutes, is in good shape and isn't needed on board; with a creature there only somebody with a gun. A new order from you always comes first. This works together with Kubek's Advanced AI as well. Before, they died in front of the airlock while the others stood idle inside. Same switch as below.
- With creatures at somebody who lies unconscious in the water, an officer near them stays and shoots until they are off, or until somebody has taken hold of them.
- Whoever pulls an unconscious crewmate home and has nothing to treat them with is relieved by somebody near who has: the field medic swims to the two of them, bandages and takes over.
- Whoever brings home somebody who is bleeding stops for a bandage as soon as nothing is attacking the two of them. With an enemy near at the start there used to be no first aid at all, and the wounded bled to death on the way.
- Called home out of a station, nobody stands around for up to ten seconds first.
- Switch: "Shoot on the way home" (on). Switched off they fight as in 3.0.1.

### Fixed

- Diving suits: with some other mods on, your bots ignored every normal diving suit, and the "Ignore This" mark on the suits came back each time you removed it. Now only suits that can't be refilled (disposable) and broken ones are off limits. If your suits still carry the mark from before, remove it once and it stays off.
- In a fight the gun stays up. When an enemy was out of sight for a moment, behind a rock or a corner, a bot lowered the gun and raised it again, all through a fight in the water and whatever the order. Now he keeps it on that one for up to a second and a half, and for a second when one is down and the next one is about. He still shoots only at what he can see.
- Underwater scooters: whoever goes along with a miner who rides, or only stops for a moment, keeps the scooter in his hands. Officers used to swap scooter and rifle up to twice a second there, and field medics got on and off all the time. A miner swims to the next piece of ore when it is less than 6 m away and keeps the cutter in his hands, whoever rides up to a shut door in a wreck takes the crowbar when he is there, and with something hostile near nobody gets on again before it has been gone for a few seconds.
- Field medics: when somebody lies unconscious outside and nobody else is out there yet, a medic who gets the next trip's order puts on a suit and goes. Before, the bag was packed first.
- A bot no longer loses a gun that fits no pocket (autoshotgun, assault rifle) because he wears a toolbelt or a backpack. Such a gun goes into both hands or onto the back, and the back was taken: so it fell as soon as he needed his hands, at home for the plasma cutter before a mining trip, in a wreck at the first door, where it stayed for good. Now only one of the two goes along: whoever goes out to work leaves the gun in a cabinet, whoever goes out into the water to fight leaves the belt and has room for the gun on his back. He gets it back after the order. Who fights on foot keeps both. (A player's report.)
- Equipment window: scrap, iron, lead and steel can be put into pockets and bags now, as spare ammunition for the scrap cannon. Until now they only went into the cannon itself. They are in the list "On board" with the other ammunition as long as there is a scrap cannon on board or in the loadout. (A player's report.)
- Equipment window: nothing in it moves about any more while you click. The warnings stand in two lines of their own along the bottom, with the buttons that add what is missing. The row of a toolbelt or a backpack keeps its room while there is none, and the line that says what the list "On board" shows stands above the list. Figure, places, pockets and lists used to jump with every warning, bag or place that came or went.
- With a hole in your submarine the crew gets its gear all the same. As soon as a hole to the sea was within five rooms, the game turned back every walk for something on board to whoever had no diving suit on, in dry rooms too: officers set out without a gun or a crowbar, medics without medicine, looters without their tools. What lies in a flooded room is fetched once a suit is on.
- "Clear ruin": the officers are no longer sent home before one of them has been in there. In a ruin without guardians the first looter who swam through its opening was enough for "cleared", and the looters were alone in there when something came.
- "Rescue", told to a bot who is out there: once he has brought one of you home, he goes out again for the next one who lies unconscious out there. He used to stay on board, and the other one was left lying.
- When the field medic goes down herself on your own boat, the ones she had with her, and whoever else has come home or was on one of this mod's orders in the last five minutes and lies unconscious there, are no longer left alone: the medical doctor on board looks after them as after anybody the bots bring home (switch "Doctor treats whoever comes home hurt").
- Our medics counted each shot of morphine twice, because a syringe is a dart for the syringe gun as well. They held back a second shot that would have woken somebody. Out in the water it is now given at once when the first one alone won't do.
- The field medic sees to one of your own crew who is in a bad way before she walks over to a prisoner who can wait.
- Living wrecks whose own guns shoot at people (the thalamus mends and loads them; seven of the game's wrecks have such a gun, some mods' wrecks have four): the crew now knows what those guns see, and what lies hidden behind rock and hull. The way there leads round it, and the officers go in by an opening the guns don't see. Until now they swam straight up to them.
- Nobody stops within sight of such a gun any more: not to be patched up, not to wait for somebody, not to treat anybody. "The field medic is with me and it's quiet" had only looked for creatures.
- When no way in to its brain is out of such a wreck's guns' sight, or they see the door of your own airlock, nobody goes out: the officers say so on the radio and the order ends. It can be worth giving it again later: a loader that stands under water wears out in about seven minutes, and its gun falls silent. One that stands dry goes on until the brain is dead.
- A living wreck whose guns leave only openings unseen from which nobody gets to its brain, because debris lies across the doors in there: nobody goes in any more, the officers say so and the order ends. They used to go in and stay to the end of the round.
- The field medic stays on board, like the looters, until such a wreck's guns are silent. She goes earlier for somebody who lies unconscious in there, if there is a way in to him that the guns don't see. With few diving suits on board the last one is left for her.

### Together with other mods

- Quick guns that fire one round per pull of the trigger (most of those in Enhanced Armaments, and the game's own Boomstick) are fired as fast as they can. They used to go off about three times a second, whatever the gun.
- Whoever has a good deal of radiation sickness (35 %), wherever he got it, comes home and goes on with his order when it has worn off. The same for a looter who waits in a wreck until it is clear again, and he comes home from there with a tank that runs low, too.
- A living wreck with two brains in it: the officers go for the one it lives by. They destroyed the other one, and the wreck never got clear.
- Eggs that are about to hatch in a wreck count as something hostile: the looters wait, and the officers break what they get to. Such a wreck was called clear, and the creatures came out while the looters were at work.
- Beacon stations of other mods where something is switched off between the reactor and the sonar: with the reactor running and the sonar still without power, one of the crew looks for the button or lever, presses it once and sees whether it helped. A power distributor's slider for the sonar he pushes up. A button that has a detonator on its wires as well is left alone.
- The button or lever for that can hang outside on the station's hull: one of the crew swims out to it, presses it and looks what came of it. He used to be sent in again as soon as he was out, and nobody ever got to it.
- In some of those stations doors have no waypoint of their own. The crew stood in front of them; now they are opened like every other one, with the button or by hand.
- On the way home out of such a station: where the way on foot leads through a shut door the crew stood beside, or where the airlock is two rooms and the outer one only a strip at its door, the door is opened now. Three people stood there until the round was over.
- Ladders in stations and boats of other mods: nobody stays standing at the foot of a ladder any more whose lowest point lies at the floor. In a beacon station whoever has "Activate beacon" also gets up through an open hatch the ladder runs through.
- "Activate beacon": whoever doesn't get the fuel rod into the reactor tries it again after 15 and 30 seconds and does the rest meanwhile. Until now three tries within ten seconds were all, and the reactor stayed empty.
- "Activate beacon": upper rooms of a station no path leads to are entered through their own door to the sea.
- Looting a beacon station: what lies in rooms no path leads to is fetched round through the water, by those rooms' own door to the sea. The looters used to stand in front of it, skip it and go on.
- Docked to a beacon station or a wreck of which only a part can be walked to from the docking port: what can be walked to is done on foot, the rest by water as if you weren't docked - in a diving suit, out through your own airlock and in by the station's own door, and home the same way. Whoever was sent there used to skip one cabinet after the other, give his order up, or not get home.
- In some of those stations the walkways end on both sides of a door, or a ladder's way ends at the hatch it runs through. The crew got in while the water stood high enough to swim, and once the pumps had the rooms dry nobody found the way out again. They walk through such a door and climb such a ladder now.
- Wrecks and beacon stations made by others: the crew now measures whether a man fits through a way in. An open door, a hatch or a hole with pieces of the hull lying across it is no way in or out any more, and nobody cuts or pries at such a door. A whole crew swam against one for ten minutes with three free ways in beside it. In the game's own Hemulen wreck that is the hatch in its belly, which only leads into its shell: it stays shut now.
- A way in where somebody got stuck comes last for the next five minutes, for everybody once it has failed twice. The next man used to go for the same one again, and whoever had "Activate beacon" went home instead of trying another.
- Going in by a hatch or a hole from the side: straight in front of its middle first, then in. Three people swam against the edge of a hatch in a station's floor until they gave the order up.
- A wreck whose only way in is the hatch of its docking port is entered through that. They used to say there was no way in, or swam against it.
- Something hostile in a part of a wreck that no opening leads into: the officers leave it and go on, instead of swimming out and in again for minutes.
- Flat boxes some authors put on the outside of a beacon station no longer count as a room. Whoever swam through one took himself for inside, and gave up the reactor from there.
- A diving suit that covers the back as well (the "Deep Diving Operation Suit" of Backpacks): whoever puts it on lays his toolbelt or backpack aside first and has it back after the order. It used to drop on the floor and stay there. Whoever has something on his back takes such a suit only when there is no other.
- Neurotrauma: the needle works now. What sits in no limb, like a collapsed lung, is treated at the chest; before, thirteen needles did nothing at all.
- Neurotrauma: what has done nothing for somebody twice isn't given to him again and again. The medic takes something else, or leaves it for a minute and a half. What nothing helps against no longer keeps her busy either.
- Neurotrauma: whoever is laid out by his heart, his lungs or his breath counts as unconscious, whatever his health says: he is brought home and looked after until he really is awake.
- Neurotrauma: the field medic takes an ambu bag and a few needles along when there are any on board (found by what they do, so another mod's things work too). An ambu bag is no longer taken for a plasma cutter.

## 3.0.1

**24 Dec 2026**

### Fixed

- Equipment window: a bot no longer takes the genes out of his advanced gene splicer when a loadout is chosen for him. They stay in it and keep working. (Genes that already ended up in a cabinet or a pocket: put them back in through his health window.)
- Equipment window: a bot whose tools are in his own toolbelt no longer puts the belt away with all of them and then fetches them out of the cabinet again when the loadout has another bag. What the loadout needs stays with him, the rest goes away with the belt, and afterwards everything is back in it.
- Equipment window: look into a bot's inventory while he is on an order with a chosen backpack, and his own tools no longer go into the cabinet together with that backpack afterwards. He keeps them.
- "Arrest", given for somebody hostile at a friendly station, no longer turns into the question about a raid when he is dead or already in handcuffs before the officers get there.
- After you have said Yes to a raid with too few officers, "Arrest" stays in the command wheel while the first one waits for more, so that you can give it to the others.
- "Overload the reactor": whoever has done it stays on board afterwards. A "Loot outpost" he had been given before took him straight back into the station while its reactor was about to blow.

### Changed

- "Overload the reactor" is there at every abandoned outpost now, not only when a mission wants the reactor gone, and at hostile stations too if the setting "Treat hostile stations like abandoned ones" is on. It works as before: clear the place first, give the order, the bot makes the reactor blow and everybody goes home. Then undock. Not offered at friendly stations, at your own ones or while hostages are still inside, nor where whoever built the station has locked its reactor.
- "Arrest" wears the yellow "!" too while you are docked to a friendly station and the raid setting is on: like "Clear outpost" and "Loot outpost" it would be a raid, and asks before anybody goes.

### Together with other mods

- Miners leave alone what only looks like an ore or a plant. Dynamic Europa and Barotraumatic have pieces with a creature inside that comes out at whoever swims up to them, and some of them never come loose: a miner stayed at such a piece until his air ran low.
- A diving suit without a place for an oxygen tank, as some mods have them, is no longer taken for a trip and no longer offered in the equipment window.

## 3.0.0

**23 Dec 2026**

### New: the equipment window

- You choose what the bots take along. The fourth button at the top left, or the key L, opens the window during a round: on the left the mod's orders, in the middle the bot with what he wears and carries, on the right what lies on board, things of other mods too, the better made ones with the glow the game gives them. Not offered, and never taken along: anything that belongs to a mission or is marked as stolen. Not offered either: grenades, materials, ID cards, and what lies in something set to "Ignore this".
- Click a thing or drag it to its place; right click takes it out. Point at a pocket or at the suit to change what is inside: magazine, battery, flashlight, oxygen tank.
- For the orders that bring things home the hands are a place of their own: for a crate at an outpost, a wreck, a beacon station or a ruin, for a cargo scooter everywhere but at an outpost. Left empty, looters take a crate along by themselves.
- Every order has one setting for everybody and, where you want it, one for a single bot. "Copy to ..." takes it to other orders and bots, "Reset" undoes it. An order you never touch works as before, and "Custom equipment: off" at the top makes everything automatic without losing your settings.
- The window says for how many bots it is enough. It warns when a tool the order needs is missing, or when a fighter gets little ammunition, with a button that adds it.
- Before every trip the bots fetch what you have chosen, full ones first and of those the best made, refill what they have used up and leave out what you left out; a change counts from the next trip on. What isn't on board any more is replaced by the next best of its kind. What a bot lacks he says on the radio and goes all the same; only without a diving suit or its tank he stays on board.
- With equipment chosen he has only that on him: the rest of his pockets and bag, his own things too, waits in the cabinets, and he gets his own back after the order or at the end of the round. A place you leave empty: he keeps his own hat, armor or bag on. Where the way leads through the water he puts on a suit even if you have chosen armor.
- A sign marks what the bots don't use by themselves: syringe guns, flamethrowers, flares, the handheld sonar, a rifle scope, goggles that only show you something, and whatever is of no use to them in another mod. You can still give it to them; what is chosen automatically never has the sign.
- The settings are saved with the campaign; saves from before load as they are. In multiplayer only the host opens the window, and whoever he ticks in there: for everybody else its button is grey.
- A click beside the window shuts it. One click on the info tab's button changes over to that, and back. Crew list and chat on the left go on working while it is open.

### New: alien ruins

- Three new orders: "Clear ruin", "Loot ruin" and "Scan ruin". "Field medic", "Come with me", "Get ready", "Fetch mission items" and "Retreat" work there as at a wreck. "Site" in the command wheel shows a ruin within "Max. distance to wrecks", and the radio says when a mission wants it scanned or cleared.
- The crew rides its scooters inside where there is room. Whoever goes there to loot, to scan or for a mission waits on board while something hostile is near the way over. Everybody takes a plasma cutter along as far as there are any (else a crowbar), and up to eight alien keys: trinkets, curios, ornaments. Keys lying about in the ruin are used too.
- Doors in a ruin are never forced: they are opened with their button - also one somewhere else, or several in the right order - or with a key in their terminal. What lies behind one nobody can open is left; only somebody who is shut in cuts or pries his way out. Keys go into doors first, then into guardian pods, then into currents and gravity spheres on the way. A used one stays there.
- Nobody swims through the reach of a running coil or the middle of a sphere, nor past a live turret until one of them has taken out its power cell: they go round it, or leave what lies behind. Only when nobody gets at that cell do they go through its line after all: on the only way home, to an unconscious crew mate, or after you on "Come with me".
- A gravity sphere's rays make a diver sick. Whoever comes to one with a key to spare switches it off before he swims past; without one he goes round it where he can. At 35 % radiation sickness a bot goes home, and in again once it has worn off.
- The power cell an officer takes out of a turret or a coil goes into his pocket and comes home with him.
- With antirad on board the field medic takes up to three doses along into a ruin and gives one to whoever has 35 % radiation sickness or more, you and herself too.
- Swarm creatures are burned with the plasma cutter, also off a mate they cling to; no shot is wasted on them.
- "Clear ruin": the officers kill the guardians and switch the ruin off the way it is meant: pods with a key, turrets by the power cell in their generator, coils by their cell, a key or a shot at their sensors. Out of ammunition or keys they fetch more and go on. A machine nobody can switch off, or only through a long stretch of a turret's fire, stays on, and they say so.
- "Loot ruin": once nothing hostile is left, the crew brings home what is in the chests, the displays and the guardians' bodies, and breaks the glass vats with the genetic material. What lies behind a shut door or beside a running machine is fetched once the door is open or the machine is out. Artifacts come last, and only in an artifact transport case with a charged battery; without one the crew says so and leaves them.
- "Scan ruin", for the mission: each takes a scanner from the crate, hangs it up at a marked point, stays until it is done and goes on to the next; several share the points. Until the ruin is cleared they wait on board.
- "Fetch mission items" brings the artifact out of a ruin's vault and a missing person's data pad.
- Whoever lies unconscious in a ruin is helped first, and nobody goes home without him.

### New: "Come with me" with a second task

- Three more entries in the Team ring: "Come with me" + Escort, + Mining/Harvesting, + Field medic. He follows you as before, and covers you, mines or treats the wounded when there is a reason for it close by. The miner takes the ore and the plants within 20 m of you while you stay about one spot in the water.

### New: the order "Handcuffs off"

- When somebody of your own crew is in handcuffs - you, another player or a bot - "Handcuffs off" appears in the command wheel. The bot you give it to goes to him, wherever that is, and takes them off. Prisoners keep theirs. Taking a station's handcuffs off costs no reputation.

### Far better: several officers in one place

- In a station, on a raid or on foot in a wreck several officers get on far better side by side. They used to stop on one spot, each in the others' line of fire, nobody shooting. Now the nearest one goes on until his line is free and the others stay behind him, also when the enemy started the fight.
- On "Come with me" against people in a narrow station they no longer crowd round you: two take the enemies' side, the rest the other one; the nearest goes on until his line is free, the others shoot from where they stand.
- Swimming in front of one narrow opening, a creature right behind it, they take turns: one goes to where his line is free and shoots, the others make room behind him. Out of your sight it can still take a while.
- A hostage in the line of fire hardly ever holds everybody up any more: one officer walks on until he has a clear shot.

### New: every order for every class

- Every crew member can take every order now: send a mechanic to clear a wreck, let an officer mine, take an engineer along as the field medic. He arms himself for it and puts the things back afterwards. The gear for the job has to be there, and he is only as good at it as his skills.
- An order given to one crew member - on his own wheel, or picked with a right click - stays with him. From the general wheel it still goes to the class it is made for.
- The setting "Classes keep to their own work" brings the old rule back; it is OFF by default now. A crew member without a gun whose ID card doesn't open the armory says so instead of going in empty-handed.

### New: flashlights

- Whoever goes out on one of the mod's orders gets a flashlight into his gun, if there is one on board and the gun has a place for it. It stays in there and burns whenever he holds the gun; only the battery is changed. Nobody wears one on the head unless you put it there.
- Creatures in the water notice a burning flashlight from farther away. New switch "Use flashlights" (on).

### New: on to the next mining place

- When nothing is left where they are, the miners and their escorts go home together, unload, take full tanks and set off for the next place by themselves, until no ore is left within the search radius of the boat.
- A mining trip is no longer ended by a clock ("I've been out here long enough, heading back"): "Max. time outside" is 0 = no limit by default now. Whoever had changed the number sets it once more.
- Nobody sets out while the boat is under way. When she has stopped they look for work round the place where she lies then.

### New: tanks and better gear

- Before a trip on one of the mod's orders a bot changes a tank at 75 % or less for a full one: in the diving suit, the spare one, the plasma cutter. Used ones are brought to the oxygen generator or a tank shelf to be filled.
- "Spare oxygen tanks per diver" and "Return when oxygen drops below" count for every order out in the water now, not only for miners, cave teams and the field medic: officers and looters stayed out there until the tank was empty. With no full tank left on board they say so and stay.
- Better made oxygen tanks and batteries hold up to 30 % more and are taken first now. So are better made tools, stun batons and stun guns, unless they lie too far away.

### Fixed: mining and caves

- Miners and their escort stay together: a miner who says that he is waiting really waits, the escort stays with the miners he set out with, also with two teams at two places, and brings them home when he has to turn back.
- A mining trip is no longer called off because the escort fights or the medic treats somebody, and nobody waits for a mate you play yourself or have given another order.
- Each kind of ore goes to whoever has a stack of it already, in a toolbelt or backpack too. The last piece cut loose comes home too.
- When an escort goes down, the miners go home, and one of them brings him along if no medic is near. A miner who lies unconscious out there no longer holds up the others trip after trip.
- A miner who waits on board for his cover stands still. He could run against the airlock's sea door until it opened and the sea came in.
- A miner first mines the ore round him, also when the boat has moved meanwhile. And everybody swims home straight to where the boat is now, not past the place where she had been.
- Far from the boat everybody turns round early enough for his air to last, and a cave's gas vents no longer send anybody home with more than half a tank.
- A miner swims over to the ore or the plant he has cut loose and picks it up there. What falls into the depths is left alone, and what nobody can get at isn't chosen again and again.
- A miner in an exosuit puts ore into its ten pockets too. The piezo crystals of the Great Sea are left alone, and so is another mod's ore that fits no pocket.
- Ice: once a block is cut everybody swims on at once, and whoever turns for home short of air or hurt no longer finishes cutting first. Drifting ice is swum round where it is now. The crew keeps a meter and a half away from ice and crystal spikes where there is room, and cuts those in the way.
- Narrow spots: the crew swims straight through instead of left and right in front of them. On the way home nobody presses against a rock's edge or your own boat any more, and whoever is caught in a gap of a hull or rock, or under a wreck's ceiling, gets himself out.
- Out in the water the crew swims round your boat's guns and her propeller instead of getting stuck there. With the engine running, whoever came close to the stern was held against the hull until it stopped. And with "Come with me" beside your boat nobody is given a place right at her plates any more.
- Whoever swims after you, an officer or a miner who keeps moving, or to ore far back in a cave, no longer loses the way for 15 seconds, hangs at a sharp bend or gives up after 20 seconds.
- Several miners spread out, each to a vein of his own. Looters, escorts and medics keep out of the beam of a miner at work, and two miners side by side no longer push each other away.
- Officers fight at once what comes for them or a mate.
- "Clear cave": what one officer has looked at counts for all of them, and they go home together. "Cave's clear" and "Nothing left out here" are only said when it is true, and when nobody can get to the last creatures or eggs, the officer says that.
- "Hunt" and "Clear cave" given to different crew members at the same time: each does his own order. A badly hurt officer stays on board until he is well enough, on an escort too.

### Fixed: "Come with me"

- In a station two of them walk in front of you and the rest behind, at your pace, instead of running, stopping and running again. They no longer run against a wall you stand beside or hang at the head of a ladder.
- A crew mate who stands at a shut door you are walking towards opens it for you. Locked doors, doors set to "Ignore this", your own airlock, a wreck's doors and doors with water or a fire behind them stay shut.
- An assistant with a gun covers you, instead of swimming to the nearest officer.
- A badly hurt follower goes home from a docked station too. One whose air runs low puts his spare tank in, or goes home for a fresh one and comes back.
- Every follower has a bandage of his own, and mechanics, engineers and the captain take their things on the second trip too.
- The medic stays with you and your troop, also when you are down, with a spare tank when you wear a suit. She leaves you only for one of the troop who lies unconscious or for somebody within 30 m of you.
- An unconscious crew mate is brought home by the officers, a mechanic or an engineer too, also when a fight comes in between.
- In singleplayer the order is still on after a level change or a loaded save. Given on a crew member's own wheel it no longer turns into "Escort".

### Fixed: fights

- No more rounds into decks, walls and shut doors at somebody behind them, nor from your boat into the wall of a docked station. An open door no longer counts as a wall: officers take on what they see through it.
- Nobody fights or shoots at a creature through your submarine, a wreck, a station or a rock any more: they swim round it. In open water an officer shoots at a creature right at him instead of only holding the gun.
- A crew member with a creature after him in the open water swims straight to the nearest officer, at full speed.
- Automatic guns: an officer stays on the trigger while the line is free, no more single shots. With one of the crew in the line he holds back as before.
- Fewer hits among the crew: officers mind mates beside the line of a heavy machine gun too, and hold their fire at living wrecks and nest eggs while one of you is in the line. The field medic stands behind every officer who shoots past her.
- "Clear wreck": an officer no longer breaks off a fight for 20 seconds because he has met that creature before, and the second officer in the room fights too.
- A creature inside a wreck or station counts as near: no badly hurt officer waits beside it to be patched up, and nobody gets on his scooter in the middle of a fight. One right in front of the airlock is no longer ignored by the officer coming out.
- Falling back from too many creatures: the crew goes out again as soon as what drove it home is dead and everybody is well. It leaves officers alone who follow you or stand guard.
- The Viperling counts as one of the big ones that are never fought. And a stray shot from a mate no longer turns an assistant against him.
- An officer with two guns uses the one he can shoot with, and keeps the better one as long as there is ammunition for it.
- Whoever can't get at a gun for a moment tries again now, instead of setting out without one. Rubber shells are packed only when there is nothing else. Officers who pack at the same time each get their share. And "There isn't much ammunition on board" no longer comes with a full armory.
- Officers take the helmet together with the gun, instead of going back for it.

### Fixed: wrecks and stations

- "Fetch mission items": the bot opens a wreck's hatches and doors on his way himself, swims a long way round to its end, and takes up a crate again that he put down for a door. He leaves what lies deeper than his suit can take.
- "Fetch mission items", "Loot marked items": things are no longer given up because the bot had to wait or fight in between, or because one creature was in the wreck for a few seconds. With something hostile in there the crew waits on board, or turns round on its way, and sets out by itself once it is clear.
- "Loot corpses": shut doors and hatches of a wreck are opened too, a rock in a cave is swum round, and what doesn't fit into one bot's pockets is left for the others. A body or a cabinet in a wreck's tightest rooms is reached from inside. With something hostile near him or in the wreck he waits on board until it is clear and fetches the rest then.
- "Clear wreck": when nobody can get to the last enemies, or to the brain of a living wreck, the officers say so after about a minute, name the room and come home. "Clear outpost" with several enemies behind doors nobody can open ends after two and a half minutes instead of seven.
- "Clear wreck": officers get at the brain of a living wreck far better: they swim right into its room, look for a free line and shoot it.
- Open ways into wrecks, beacon stations and beaten enemy boats no longer count as walled up beside a slanted wall or a narrow hatch. Nobody hesitates in front of an open hatch any more, and whoever can't get out says so on the radio.
- A wreck's door that doesn't give is tried twice, then the officer goes another way.
- Hardened and dementonite crowbars count as crowbars: bots take them along for a wreck's doors.
- "Clear wreck", "Clear outpost": a badly hurt officer turns round at once, on the way over too, and goes back in with fresh ammunition once he is patched up.
- "Clear wreck" for an officer who is over there already: with a loaded gun he begins at once, instead of trying for minutes to fetch things from your boat. "Escort", "Clear cave", "Hunt" and "Mining/Harvesting" told in there get him out of the wreck. And nobody sets out any more for a wreck the others are through with.
- "Get ready": an officer you then give "Clear wreck" or "Clear outpost" himself really sets out; before, he could stay in the airlock.
- Fixed a crash while officers clear a station. Shut doors in wrecks no longer open by themselves. A bot without a tool who is shut in on his way home pulls the door open by hand, slowly.
- Several looters: nobody's order is over any more ("Nothing left worth taking") while the big things, the ID cards and the safe are still over there. Whoever has nothing to do waits on board and goes out again with the others, also when hostiles are back in the wreck. Two bots no longer set out for the same thing, one who gets stuck tries another way, and nobody waits for minutes for doors nobody can open. And no cabinet is marked "Ignore this" with the big things still in it.
- "Loot wreck" on top of another order: until the wreck is clear and its doors are open the bot goes on with the other one. With "Fetch mission items" as well, a mission's crate comes home first, also when he has a crate of loot in his hands.
- A crate for the loot is always an empty one that lies free on the floor, on board as well as out there: never one with something in it, one off a shelf or one inside anything. After the order it is put back on the floor, empty.
- Bigger things, a rifle for instance, are no longer left behind because of full pockets, and a looter puts his scooter away for them. A crate or a cargo scooter that he puts down at a door or loses in a fight he takes up again, and the scooter keeps its battery. When his order ends, the loot in it is stowed first, by the next free looter if you need him elsewhere.
- A looter whose pockets are full of his own things says so before he sets out, or at the first box or body where nothing fits. Make room or give him a bag within two minutes and he goes by himself, otherwise his order ends. Before, he swam over again and again and never told you why. And nobody calls a place "still crawling with hostiles" any more when it is clear and your boat has only just come back to it.
- "Loot wreck" and "Loot outpost" leave what a mission wants where it is: use "Fetch mission items".
- Out of wrecks and stations, too, an artifact comes home only in an artifact transport case with a charged battery, also one you have marked. Before, a bot carried it in his bare hands, and it burned, shocked or maddened the crew on board. Without a case the crew says so and leaves it.
- The wreck orders stay with the wreck your crew is at, also when the boat comes nearer to another one. A mission's enemy boat is no longer taken for a beaten wreck right after loading.
- Bad air in a dry abandoned station: looters put on a diving suit instead of staying on board.
- When a room burns in a station or a wreck, bots on one of the mod's orders leave it by themselves and wait in front of the fire, instead of walking into it after you, for loot, for first aid or on their way home. With no enemy about, one of them puts it out if he has a fire extinguisher on him or finds one there. Called home, they run through a small one that nobody puts out. New switch "Put out fires in the way" (on).
- Whoever is shut in by the flames runs through them while the fire is small, else he keeps as far away as he can. Whoever lies unconscious in a burning room is pulled into the next one and treated there, as long as the flames haven't reached him.
- After "Retreat" out of a station with enemies left in it, whoever has nothing to shoot goes home past them. Before, he could stay in there.
- Somebody with a flamethrower counts as armed, for "Arrest" and on a raid, and on "Come with me" whoever is near him and has a clear shot takes him on first.
- An officer whose pockets were full of loose shells kept swapping crowbar and gun in his hands and never left the boat. Fixed.
- Raids on friendly stations (off by default): the question comes together with the order, and the raid orders carry a yellow warning sign until you have agreed. With too few officers they say how many guards there are instead of just standing there.
- "Overload the reactor" takes the emptiest fuel rod that is enough, not the most precious one on board.
- Less stutter while bots are in a wreck or a beacon station and the boat is moving, when several set out together, and on big boats with thousands of things on board.

### Fixed: arrest, prisoners, beacon stations and the hull

- "Arrest": with few stun batons on board everybody gets one before anybody gets two. An officer you give something else in the meantime lets go of the man and goes on with the arrest afterwards, and nobody stays for good behind a shut door from his target.
- "Arrest" in a station where people live: nobody is shot there any more. Outnumbered and badly hurt the officers fall back - the same with "Arrest: never shoot to kill" on - and too many guards to take alive is found out before the station turns on you.
- "Bring prisoners to the sub" waits for a "Clear" or "Arrest" that is still going on. Somebody he can't get to is left after about a minute, and he says so. An officer you call away leaves his hostage to the next one. And nobody is put down in your own airlock any more.
- Whoever pulls a prisoner, a dead or an unconscious crew mate along no longer hangs under a stair with him for the rest of the round. And freed hostages do what you tell them, also one who had found no way to the sub.
- Since the game's update of 21 December a hole in your hull some rooms away kept bots in the station you are docked at, officers from bringing prisoners aboard, the field medic from somebody unconscious in the airlock and the welder from his tool. Fixed.
- Beacon stations: medics, followers and whoever fetches marked items get through the doors by themselves, also while there is no power. Nobody shuts the airlock in front of the one behind him any more.
- "Activate beacon": they turn back when something hostile turns up in the station, but not for a creature that only swims past, and a fight no longer makes them give up a repair.
- "Activate beacon": they take a wrench and a screwdriver from your boat along, as they were always meant to: repairs over there no longer depend on what somebody happens to carry, and the tools go back into their cabinet afterwards.
- "Repair hull from outside": short of air or welding fuel the bot comes in for a full tank and goes out again, until the hull is tight or he can do no more. A hole he couldn't get out to is tried again, one behind a docked station isn't given up halfway, "watertight again" is only said when it is true, and he follows the boat when it drifts. Told so out in the water, he comes home for what he lacks and goes on.

### Fixed: first aid and carrying

- CPR works wherever you look. Outside your picture a bot only knelt there, and the crew mate suffocated in his hands. And a field medic who is called away from it no longer drags him along, nor does she leave him on your boat to fill up her bag.
- CPR is given only where the unconscious can breathe: under water he gets a full tank first or is taken home, and on your boat a diving suit with no air left comes off him. Crew without medical training give it only to somebody who lacks nothing but air: with a wounded one every push did more harm than good.
- The wounded come first: a field medic who searches dead creatures leaves them the moment somebody needs her.
- Several of you unconscious and only one field medic: everybody gets first aid before she begins CPR or takes one of them home. She stays with the one she has begun with, on your boat too, unless somebody else would die meanwhile whom she can still save.
- Nobody wastes medicine any more on a crew mate who is turning into a husk already, the doctor on board included, and nobody carries him onto your boat: nothing stops it at that point. And a field medic always takes up to two doses against the infection along, half of what there is on board (with husks near the boat up to six). Before, she had none with her unless husks were close while she packed.
- She goes out for everybody of the crew who lies unconscious out there, not only for those with one of the mod's orders: for you too, also with "Radio call when somebody is down" off.
- The game's order "Heal and Rescue" works out there too: whoever you give it to in the water, a wreck, a beacon station or a ruin treats the crew mate who lies unconscious there, brings him home and, if there is no doctor on board, goes on treating him there.
- With bandits about she gets to the officer on the ground, instead of being drawn into fights.
- A dead or unconscious crew mate is no longer lost on the way home. The medic keeps hold of him when a creature turns up, and fetches him again after a fight or when he has slipped from her hand. When everybody is called home ("Retreat", too many creatures), he is brought along, also when a bite has torn the two apart.
- A crew mate who is being carried is yours as soon as you take hold of him: the bot lets go.
- The airlock and the doors inside the boat wait for the one who is being pulled as well, and nobody stands in front of the airlock for up to 30 seconds with him in his arms, or gets stuck with him in the docking hatch. He is brought all the way to the medical storage, or to a dry room if that one is flooded.
- The field medic also looks after whoever of you lies unconscious in your own airlock. While others want through she takes him out first and treats him in the boat. Everybody else on board stays with the game's own care (or Kubek's Advanced AI).
- Field medics turn for home together with the one they went with, on scooters too.
- Whoever takes an unconscious crew mate home stops his bleeding first, with what the two of them carry, and waits a few seconds for a medic who is nearly there.
- Whoever your bots have brought home unconscious is no longer given up on board: your medical doctor treats him with CPR and with the medicine in your cabinets until he wakes up. Your orders come first. New switch "Doctor looks after the rescued" (on). (Not with Kubek's Advanced AI.)
- No diving suit left for the field medic: she stays on board, looks after whoever she has brought in, and tries again.
- Somebody whose diving suit won't hold at the depth you send him to says so at once and stays on board. Before, he packed for half a minute and then said he couldn't find one. Miners look again every half a minute and leave ore alone that lies too deep for their suit, and officers no longer report a cave clear that they never got to.
- An officer who stops to be patched up by the field medic beside him no longer waits for nothing: she comes at once, instead of going past him to somebody farther off.
- A bot who treats himself on board uses one bandage and lets it work, instead of up to four in a row. Now and then one stopped treating himself for the rest of the round: fixed.

### Fixed: the airlock

- With an escort: the miners wait on board until he is ready, he goes out first and they right behind him.
- Whoever came home with hardly any air left could stand still in or behind the airlock for half a minute. Fixed.
- Too many creatures in front of a team in the airlock: the outer door stays shut. And with a creature inside the boat the officer goes back in to fight it instead of being shut in.
- Coming home the crew no longer stands in the flooded airlock for a minute because somebody bleeds, hangs somewhere outside or has stopped in the doorway.
- The airlock no longer opens to the sea while somebody of your crew - or you - stands in it without a diving suit, or a prisoner is being led through it. A bot who stands there steps into the next room after 10 to 30 seconds, also one you told to wait in the airlock - he stays in that room then. If the boat has no other airlock, those outside are let in all the same when their air runs out, or after a minute when somebody lies there whom nobody helps - never while it is you.
- In the narrow airlocks of Kastrull, Venture and Hemulen the inner door no longer shuts on a bot who has just come in.
- Bots stuck beside the airlock's outer door no longer open it to free themselves and flood the boat.
- An airlock with a broken door, or with its outer door set to "Ignore this", isn't used. If there is no other one, the crew stays on board and says so.
- Undocking while a bot was at the docking hatch no longer leaves it open to the sea. On boats whose docking hatch is in the airlock (Dugong, Wallaby) the airlock works after docking and undocking, and docking the Dugong meanwhile no longer lets the sea into the station.
- The airlock no longer opens again and again for a bot who has been called away, or stays open for one who repairs something in it.
- Workshop boats with something tagged "airlock" on board: bots notice again that they are back home.

### Fixed: scooters and gear

- Two-handed things are back in both hands after a ride on the scooter: plasma cutters, shotguns, rifles, submachine guns.
- Officers with an assault rifle, an autoshotgun or another gun that fits no pocket ride their scooters too, with the gun on their back.
- Beside somebody who swims without a scooter, escorts, second officers, field medics and followers swim too, and ride only to catch up.
- With full pockets a bot no longer lets go of the gun or the scooter in his hands when he picks up one more thing.
- An empty scooter battery is changed between two trips too, and a bot whose scooter was gone when he came for it gets another one later.
- A bot who is called away on his way to a diving suit, a tank or a tool - by a fight or another errand - goes for it again, instead of going without it. And in a diving suit with less than half a tank he no longer says "I can't find a diving suit" beside a shelf full of tanks.
- After an order the gear goes back even when another order, a fight or ore to put away comes in between. Diving suits no longer end up on the floor between two trips, nor does an officer's assault rifle or autoshotgun the moment his order is over.
- What is a bot's own stays his: what you pick up for him while you play him, his own plasma cutter or crowbar, his bandages and magazines when he unloads. What you take out of his inventory out there stays where you put it.
- Nobody swims out with something in his pocket that explodes in water.
- Exosuits: a bot takes one only when no other suit on board holds the depth, looks after its tank and its fuel rod and comes home before either is empty. Thorium and fulgurium rods and the last loose rod on board are left for the reactor. And "Activate beacon" and "Overload the reactor" no longer take the rod out of an exosuit.

### Fixed: orders and the command wheel

- The crew says why it isn't moving: for whom or for what it waits on board, or that somebody on "Come with me" finds no way to you. When several set out, go in or come back together, one says it for all. And the last word of an order fits what happened: what had to stay behind, no diving suit, low air.
- "Follow", "Wait", "Return" and "Come with me" count at once, also for a bot who is out there on one of the mod's orders. Low on air he comes in for a full tank first. Take the order off and he goes on with his job; on "Return" he puts his gear back and stays.
- An order taken off out there, and one of the game's given instead ("Fix Leaks", "Operate Reactor"): the bot comes home first and begins then.
- Whoever you call away no longer holds up the others: they stop waiting for him and take over what he was after.
- An order ends properly when the one who gave it is dead, unconscious or out of earshot.
- "Ignore this" is respected in more places: a wreck's doors and containers, pieces of the hull, a beacon station's wires, reactor and sonar, tools, and the cabinets, lockers and racks of your own boat.
- At vents, the propeller, ice spikes and on ladders the mod only helps bots on its own orders now.
- If you take over a bot the mod is just freeing from a tight spot, you are no longer pushed about.
- With Ctrl held the command wheel opens again in front of a terminal, a pump or a door.
- A ring of the wheel with more than nine entries opens wider; the keys 1 to 9 and 0 pick the first ten.

### Fixed: multiplayer

- Joining a dedicated server with a password again, or after a lost connection, could end with "Client did not properly request authentication". Fixed.
- The chat names the order that was really given, and a finished order leaves everybody's crew list.
- An order of the mod that the game gave to another player goes on to a bot, and "Retreat" works whoever got it.
- Marks, signs on emptied containers and a beacon station's orders, wires and sonar show the same for every player, also for whoever joins a running round. Prisoners are brought to the room of whoever gave the order.
- The raid orders are only on the wheel of whoever may give them, and nobody else cancels the host's open warning.
- Server game mode "Mission": an abandoned station is recognized, so clear, loot, arrest and get ready work there.

### Settings and texts

- At the first start a small hint says that Crew Initiative is on and where its orders are. It comes only once.
- All texts gone through in all 13 languages.
- "Spare magazines" says what an officer takes along, now also in caves, on a hunt and as an escort. The default is 6 instead of 3, because some guns got twice the number before. Whoever had changed the number sets it once more.
- Numbers in the settings can be typed in. What Ctrl + middle click on an item says on the screen is in your language now.
- "Mining speed" counts with the plasma cutter too: below 1 and at 1.25 it did nothing for ore.
- "Put gear back after an order" off: a bot whose order ends out there comes home all the same and keeps his things. "Help bots that get stuck" off: nobody is helped off a ladder either.
- "Bots with orders loot trash cans too" (off by default): nobody leaves an arrest or a patient for a trash can any more.
- "Use underwater scooters" switched off while somebody rides one: he gets off.
- A fault inside one of the mod's orders no longer takes the whole game down: the game goes on, and the bug report has it.
- Bug report: the log of the game before goes in too, and the host's report has his server's log.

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
