<p align="center">
  <img src="icon.png" width="128" height="128" alt="A skull with blue fire in its eyes above a torchlit barrow">
</p>

<h1 align="center">Oathforge Dungeons · Beta 1.0.1</h1>

<p align="center">
  <strong>Valheim · Black Forest · Tested in single-player</strong><br><br>
  <a href="https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Dungeons/">Thunderstore</a> ·
  <a href="CHANGELOG.md">What’s new</a> ·
  <a href="#compatibility">Compatibility</a> ·
  <a href="https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md">Report a bug</a> ·
  <a href="https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=mod_request.md">Request mod support</a>
</p>

<!-- player-guide -->
> **Beta 1.0.1 fixes a Burial Chamber entrance bug on Windows.** If a door showed an entry prompt but left you outside, try that same door again after updating. You can keep your world. [Read the update instructions](#updating-from-beta-10) before you install.

## Black Forest Burial Chambers, remade

**You came for Surtling cores. Did you pack enough food for a second floor?**

I loved the first few seconds inside a Burial Chamber. The light dropped away, bones rattled behind a door, and I had no idea what was waiting for me. A few chambers later, I knew the routine. Check the short corridors, grab the cores, head home.

I built Oathforge Dungeons to get that first feeling back. Now a torch across the water might be marking a path you can only reach from above. And when you hear bones rattling, look up.

| Valheim · Original Burial Chambers | Oathforge · The Drowned Stair |
| --- | --- |
| ![A skeleton on watch beside yellow mushrooms in a low stone chamber](images/burial-chamber.jpg) | ![A flooded burial hall with a wooden crossing high above a sarcophagus](images/drowned-stair.jpg) |
| ![A torch marking a bend in a narrow stone corridor](images/stone-corridor.jpg) | ![A Viking crossing the timber bridge with a floor map in the corner](images/timber-crossing.jpg) |

*In-game screenshots from separate chambers. The right column shows development builds. Your route will vary.*

## What lies below

- **Every entrance has a history.** Some halls still feel like the Black Forest you know. Others are darker, flooded or downright unsettling. A small tomb might be a quick detour. A massive one is worth packing for.
- **Make your own way back.** Uncover the floor map as you explore, mark a fork you want to revisit and switch between discovered floors. On longer routes, watch for a safe room with a fire, temporary storage and a repair bench.
- **Look beyond the chests.** Check shelves and corners, read what the dead left behind and keep an eye on the floor. Some treasures come with a choice. Take a moment before you say yes.
- **Fight for the vault.** Armed patrols, traps and a guardian stand between you and the best rewards. Each expedition has its own guardian fight. Long routes offer a shortcut home once you win.
- **Come back after two dawns.** Leave mid-expedition and the route stays put. After each of the first three victories, the same theme returns with a fresh layout, a new size roll, tougher enemies and better loot. The fourth victory clears that entrance for good.

> **Empty safe-room storage before the dungeon renews.** Anything you leave in those chests is permanently lost when the layout changes.

## Updating from Beta 1.0

1. Close Valheim. Back up your character, world and the entire `BepInEx/config/OathforgeDungeons/` folder together. The folder is in your mod profile and holds your dungeon progress.
2. Update Oathforge Dungeons in that profile. Keep your usual world location mods in place and make sure only one copy of `OathforgeDungeons.dll` is installed.
3. Load the same world with **Start Server** unchecked and try the original entrance. If the first visit was interrupted before a dungeon was saved, the mod checks the doorway’s identity before letting you retry.

**Going back to Beta 1.0?** Restore the old mod and all three parts of your backup together. Beta 1.0 cannot read the shorter filenames that this update uses on long Windows paths.

If the door still won’t open, keep your dungeon files intact. Very long profile paths can still cause trouble. [Report the issue](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md) with what you saw at the entrance. If `BepInEx/LogOutput.log` contains `Forest contact stopped`, include the first occurrence and the next few lines. Remove personal paths and IDs before posting.

## Compatibility

**Multiplayer may work with the mod installed, but remains untested.** The remade dungeons activate only in single-player. To explore them, leave **Start Server** unchecked when you load your world. We tested solo play on Windows.

| Mod | How it works |
| --- | --- |
| [BepInExPack Valheim](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/) | The only required mod. You can play with vanilla equipment. |
| [Oathforge Performance](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Performance/) and [Oathforge Startup](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Startup/) | Recommended together for smoother play and shorter startup times, especially in large modpacks. Results vary by setup. |
| [Epic Loot](https://thunderstore.io/c/valheim/p/RandyKnapp/EpicLoot/) | Optional enchantments and rarity previews for eligible gear. |
| More World Locations AIO | Black Forest Burial Chambers opened in our solo tests with version 5.5.0 installed. This update covers Valheim’s three original entrance types. Dungeons added by other mods were outside the test. |
| Warfare, Armory, Wizardry, ValheimArmory, SouthsilArmor, MagicPlugin and RtDLegends | The mod detects supported equipment automatically. Eligible items can appear in loot or on guards. |

Rewards stay within Black Forest progression. Your discoveries, installed versions and each mod’s settings affect what can turn up. A guard’s equipment stays with the guard.

**Avoid combining this beta with Max Dungeon Rooms or other mods that replace, resize, regenerate or reset the same Burial Chambers.** Disable overlapping features before starting. These combinations are unsupported and may interfere with layouts or saved progress.

## Before you set out

Find [Oathforge Dungeons on Thunderstore](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Dungeons/). The [GitHub page](https://github.com/valoathbrothers/Oathforge-Dungeons) hosts the field guide, [changelog](https://github.com/valoathbrothers/Oathforge-Dungeons/blob/main/CHANGELOG.md) and issue tracker.

1. Back up your character and world. Try the beta on a separate save first. A new mod profile alone still shares Valheim saves.
2. Install **BepInExPack Valheim** and **Oathforge Dungeons** in the same profile. For a manual install, copy the package’s `BepInEx/plugins/OathforgeDungeons` folder into `BepInEx/plugins`. Keep only one copy of the DLL.
3. Start a solo world and find a Black Forest Burial Chamber. Use the key shown at the entrance. Open your usual map underground to see the floors you’ve explored. Combat continues while the map is open.

The settings file is `BepInEx/config/oathforge.dungeons.cfg`. Close the game before editing it. You can adjust size weights, difficulty, treasure and the wait between expeditions. Back up the entire `BepInEx/config/OathforgeDungeons/` folder alongside your saves. Return to the surface and recover your gear and graves before removing the mod.

## Still in beta

The solo adventure is playable from entrance to vault. Expect occasional bugs, a hitch on entry or frame drops in busy halls. I’ll keep updating the beta frequently as reports come in.

- **[Report a bug](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md)** or leave a comment on an [existing issue](https://github.com/valoathbrothers/Oathforge-Dungeons/issues). Tell me what happened, which chamber you were in and what you did just before it happened.
- **[Request compatibility](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=mod_request.md)** with a link to the mod you’d like to see supported. Tell me what you’d love to find down there and I’ll take a look.

## What’s next

- Improve entry times, frame pacing and how enemies move through tight spaces.
- Add more room layouts, environmental details, secrets and equipment integrations.
- Give the guardians and their followers original models and new ways to fight.
- Bring friends into the same dungeon once shared progress and recovery are ready.
- **Reach every biome in Valheim**, with architecture, dangers and rewards that belong in each one.

*Oathforge Dungeons is a free, unofficial Valheim mod by OathBrothers. Iron Gate is unaffiliated with this project.*
