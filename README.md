# Crew Initiative: bugs, ideas, questions

This is the place for everything about the Barotrauma mod **[Crew Initiative](https://steamcommunity.com/sharedfiles/filedetails/?id=3852883015)**. A free GitHub account is enough.

**No GitHub account?** You can also use the comments and Discussions on the **[Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3852883015)**.

| I want to ... | Go here |
|---|---|
| report a bug | [Bug report](../../issues/new?template=bug_report.yml) |
| suggest something | [Idea](../../issues/new?template=feature_request.yml) |
| know how something works | [FAQ](FAQ.md) |
| talk with other players, show your clips | [Discord server](https://discord.gg/XpCnZ33BjM) |
| ask or talk on Steam | [Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3852883015) (comments & Discussions) |
| read what changed | [Changelog](CHANGELOG.md) |
| get the mod | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3852883015) |

This repository holds no mod files, only the reports.

## Look here first

- **An order is missing from the wheel?** The wheel only shows what makes sense right now: wreck orders near a wreck, mining with ore in range. The setting *What the command wheel shows* can show all orders, always.
- **A bot doesn't do it?** He tells you why over the radio.
- **Where are the settings?** Settings > Mod Settings > Crew Initiative.
- **They should follow you?** Give them *Come with me* (Team ring).
- **They take the wrong gear?** Choose it yourself: the equipment window (the fourth button at the top left, or the key L).
- **They won't touch the friendly station?** On purpose. The two *Raid* settings allow it, they are off by default.

More answers: [FAQ](FAQ.md).

## How to report a bug

1. Right after it happened, press **F3** and type `crewinitiative_bugreport`. You can add a short note: `crewinitiative_bugreport miner stuck at the airlock`.
   The mod packs its log, the round summary and your mod settings into one ZIP and shows in green where it is. On Windows usually here - paste it into the address bar of the Explorer: `%localappdata%\Daedalic Entertainment GmbH\Barotrauma\WorkshopMods\Installed\3852883015`. That is *not* the Steam folder.
2. Open a **[bug report](../../issues/new?template=bug_report.yml)** - or, without a GitHub account, a thread in the Discussions on the [Steam page](https://steamcommunity.com/sharedfiles/filedetails/?id=3852883015) (upload the ZIP somewhere and post the link).
3. Say in one or two sentences what you ordered, what happened and what you expected, and drag the ZIP into the form.

The ZIP shows what your crew was doing at that moment. Without it there is usually no way to find the cause.

**The game crashed?** Attach `CrewInitiative_log.txt` from the same folder instead, together with the crash message.

**Can you make it happen again?** Type `crewinitiative_trace on` first, let it happen, then make the report. If bots take a strange way, type `crewinitiative_nav` before the report: the mod's map of the place goes into the ZIP as well.

**Multiplayer:** the bots think on the server, so the server's report is the one that helps. If you joined somebody's game, please ask the host for it.

## Good to know

- One report per bug, please, and have a look whether it is [already there](../../issues?q=is%3Aissue).
- Other mods: the ZIP lists them for you. Kubek's Advanced AI, Home & Harbor and Enhanced Armaments are tested together with this mod. PathFinding Overhaul does not work together with it. Other mods that change how bots behave can clash.
- Submarines and wrecks from the Workshop: please add the link. Most problems there come from the way the airlock is built.
