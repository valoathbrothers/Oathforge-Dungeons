<p align="center">
  <img src="icon.png" width="128" height="128" alt="A skull with blue fire in its eyes above a torchlit barrow">
</p>

<h1 align="center">Oathforge Dungeons · Beta 1.0.2</h1>

<p align="center">
  <strong>Valheim · Black Forest · Solo and experimental co-op</strong><br><br>
  <a href="https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Dungeons/">Thunderstore</a> ·
  <a href="CHANGELOG.md">What’s new</a> ·
  <a href="#compatibility">Compatibility</a> ·
  <a href="https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md">Report a bug</a> ·
  <a href="https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=mod_request.md">Request mod support</a>
</p>

<!-- player-guide -->
> **Multiplayer is experimental and has not been tested live yet.** Beta 1.0.2 includes solo and co-op in one plugin. Install the same version on the host and every guest. If you used the two-file hotfix, [remove the old companion when updating](#updating-to-beta-102).

## Black Forest Burial Chambers, remade

**You came for Surtling cores. Did you pack enough food for a second floor?**

I loved the first few seconds inside a Burial Chamber. The light dropped away, bones rattled behind a door, and I had no idea what was waiting for me. A few chambers later, I knew the routine. Check the short corridors, grab the cores, head home.

I built Oathforge Dungeons to get that first feeling back. Now a torch across the water might be marking a path you can only reach from above. And when you hear bones rattling, look up.

| Valheim · Original Burial Chambers | Oathforge · The Drowned Stair |
| --- | --- |
| ![A skeleton on watch beside yellow mushrooms in a low stone chamber](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/burial-chamber.jpg) | ![A flooded burial hall with a wooden crossing high above a sarcophagus](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/drowned-stair.jpg) |
| ![A torch marking a bend in a narrow stone corridor](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/stone-corridor.jpg) | ![A Viking crossing the timber bridge with a floor map in the corner](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/timber-crossing.jpg) |

*In-game screenshots from separate chambers. The right column shows development builds. Your route will vary.*

## What lies below

- **Every entrance has a history.** Some halls still feel like the Black Forest you know. Others are darker, flooded or downright unsettling. A small tomb might be a quick detour. A massive one is worth packing for.
- **Make your own way back.** Uncover the floor map as you explore, mark a fork you want to revisit and switch between discovered floors. On longer routes, watch for a safe room with a fire, temporary storage and a repair bench.
- **Look beyond the chests.** Check shelves and corners, read what the dead left behind and keep an eye on the floor. Some treasures come with a choice. Take a moment before you say yes.
- **Fight for the vault.** Armed patrols, traps and a guardian stand between you and the best rewards. Each expedition has its own guardian fight. Long routes offer a shortcut home once you win.
- **Come back after two dawns.** Leave mid-expedition and the route stays put. After each of the first three victories, the same theme returns with a fresh layout, a new size roll, tougher enemies and better loot. The fourth victory clears that entrance for good.

> **Empty safe-room storage before the dungeon renews.** Anything you leave in those chests is permanently lost when the layout changes.

## Exploring with friends

Install Beta 1.0.2 on the host and every guest. The host checks **Start Server** and invites friends. Wait for everyone to finish joining, then approach a Black Forest Burial Chamber. Use the key shown at the entrance. If the doorway keeps waiting for matching versions, check that everyone has exactly one copy of the same build.

The party shares the route, enemies, guardian, loot and safe-room supplies. Take only your share. Empty the guardian vault and retrieve stored items before renewal. Shared expeditions wait for a cleared vault, no occupants, no outstanding graves and no unresolved transfers. By default the next expedition becomes available after two dawns.

**Solo and hosted progress are separate, even in the same world.** Leave **Start Server** checked to continue a hosted expedition alone. Uncheck it to resume your solo expeditions. A first hosted visit can look different from a solo visit at the same door. Your solo safe-room supplies stay in solo play.

So far, we’ve tested co-op only offline with simulated players. Back up your world and characters and try a copied world first. Equipment, chest displays and some interactions can differ from solo play. If a transfer stalls, reconnect with the same character and profile. Keep the receipts and avoid repeated withdrawals.

## Updating to Beta 1.0.2

1. Finish item transfers, recover graves and return to the surface before switching modes or updating. Save, log out and close Valheim. Back up characters, the world and each player's BepInEx configuration together.
2. If you used the separate hotfix, disable **OathforgeDungeons.Hosted** in Thunderstore or remove only `OathforgeDungeons.Hosted.dll` from each profile. Update the main mod to **Oathforge_Dungeons 1.0.2**. Keep one copy of `OathforgeDungeons.dll`. Preserve the config folders and your usual world location mods.
3. Resume in the same mode. Your solo records stay in `BepInEx/config/OathforgeDungeons/`. The host keeps shared records in `OathforgeDungeonsParty/`. Each player keeps their own `OathforgeDungeonsIntents/` in the same config directory. Never merge or delete those folders to reset a transfer.

**Old companion warning**

> Co-op extension disabled. This test requires the original Oathforge Dungeons 1.0.1 DLL.

If you see this warning, close Valheim, disable the separate **OathforgeDungeons.Hosted** entry and restart with **Oathforge_Dungeons 1.0.2** enabled. The host and every guest should see `Loading [Oathforge Dungeons 1.0.2]` in the BepInEx log without a second entry for `Oathforge Dungeons Co-op 1.0.1`.

**Going back to Beta 1.0?** Restore the old mod and all three parts of your backup together. Beta 1.0 cannot read the shorter filenames that this update uses on long Windows paths.

If the door still won’t open, keep your dungeon files intact. Very long profile paths can still cause trouble. [Report the issue](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md) with what you saw at the entrance. If `BepInEx/LogOutput.log` contains `Forest contact stopped`, include the first occurrence and the next few lines. Remove personal paths and IDs before posting.

## Compatibility

The optional equipment list below describes solo play. Keep gameplay mods and versions aligned across the party. Support for individual multiplayer mod combinations is still being tested.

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
3. Start solo or [invite friends](#exploring-with-friends). Find a Black Forest Burial Chamber and use the key shown at the entrance. Open your usual map underground to see the floors you’ve explored. Combat continues while the map is open.

The main settings file is `BepInEx/config/oathforge.dungeons.cfg`. If you used the co-op hotfix and still have `oathforge.dungeons.hosted.cfg`, hosted play continues to use those settings. Close the game before editing either file. You can adjust size weights, difficulty, treasure and the wait between expeditions.

## Still in beta

The solo adventure is playable from entrance to vault. Expect occasional bugs, a hitch on entry or frame drops in busy halls. I’ll keep updating the beta frequently as reports come in.

- **[Report a bug](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md)** or leave a comment on an [existing issue](https://github.com/valoathbrothers/Oathforge-Dungeons/issues). Tell me what happened, which chamber you were in and what you did just before it happened.
- **[Request compatibility](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=mod_request.md)** with a link to the mod you’d like to see supported. Tell me what you’d love to find down there and I’ll take a look.

## What’s next

- Improve entry times, frame pacing and how enemies move through tight spaces.
- Add more room layouts, environmental details, secrets and equipment integrations.
- Give the guardians and their followers original models and new ways to fight.
- Test more multiplayer setups and bring solo and co-op features closer together.
- **Reach every biome in Valheim**, with architecture, dangers and rewards that belong in each one.

*Oathforge Dungeons is a free, unofficial Valheim mod by OathBrothers. Iron Gate is unaffiliated with this project.*
