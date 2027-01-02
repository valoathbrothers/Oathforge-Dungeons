# Installing and updating Oathforge Dungeons

[Mod overview](README.md) · [Changelog](CHANGELOG.md) · [Report a problem](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md)

**Multiplayer is experimental.** Beta 2.1.1 passed offline checks and still needs in-game testing. A guest connected and rejoined a dedicated server in an earlier build. Simultaneous host-and-friend play is still untested.

## First install

Use [Thunderstore](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Dungeons/) with [BepInExPack Valheim](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/). For a manual install, copy the package’s `BepInEx/plugins/OathforgeDungeons` folder into your profile’s `BepInEx/plugins` directory. Look for one `Loading [Oathforge Dungeons 2.1.1]` line in the log.

## Before you update

1. Finish transfers, recover graves inside older solo dungeons with the previous version, and return to the surface. Save and close Valheim and stop the server.
2. Back up the world, characters and matching `BepInEx/config` folders together, including local player configurations. Different profiles can share saves. Keep your existing world, building, structural support and equipment mods installed.
3. Install **2.1.1** on all machines. Keep one `OathforgeDungeons.dll`. Remove the obsolete `OathforgeDungeons.Hosted.dll` if you installed that early hotfix.
4. Return as the original Viking. Your active route, unclaimed loot and saved supplies carry forward. Existing shelter supplies now appear together across floors.

Keep `OFDWorld`, `OFDTrees`, `OFDBooks` and older `OathforgeDungeons`, `OathforgeDungeonsParty` and `OathforgeDungeonsIntents` folders under `BepInEx/config`. When moving a world, take its matching dungeon data. To roll back, restore the previous mod, world, characters and configuration together.

**Coming from a version with separate solo and hosted histories?** Resolve any owner prompts as the original Viking in solo or player-hosted play before starting a dedicated server. Compare both summaries and cancel if neither looks right. The unused history remains on disk. An imported solo refuge with supplies stays private for that expedition.

If you see **Dungeon backup needs review**, stop using that dungeon. Keep both `.party` and `.party.old` and report the issue. Never merge or delete individual records to dismiss a warning.

## Refreshing older dungeons

**Why didn’t I get a prompt?** The question depends on the content saved in your dungeons. Beta 2.1.1 uses the same room library as 2.0 and 2.1. An older expedition that still uses a pre-2.0 layout may qualify. A new world, current halls and entrances you’ve only seen from outside won’t trigger it.

**Who chooses?** The solo player or local host chooses once for the world, on the surface and out of combat. Guests share that decision. Dedicated servers honor an existing choice saved with the world’s dungeon data. Without one, they keep normal progression.

**What happens if I choose Yes?** The change takes effect when you return to an eligible entrance. Your dungeon keeps its theme, earned victories and relic ownership.

| Dungeon when you choose | What happens next |
| --- | --- |
| Cleared Tier I–III | The next safe visit advances one tier, even if the usual wait hasn’t ended. |
| Completed Tier IV | You can play one bonus visit at Tier IV. Clear it and the hall retires again. |
| Unfinished | Finish the current route first. The usual cooldown applies after clears I–III. A Tier IV clear can receive its bonus visit. |

If a hall hasn’t refreshed, collect the vault loot, empty the shared shelter chest, finish transfers, recover graves and have everyone leave before returning. Equipment already in personal recovery stays there.

**What happens if I choose No?** Normal progression continues. The same update won’t ask again. A future major dungeon update may offer another choice.

## Shelters and renewal

- **Storage** · Each expedition has its own chest. The host can set **Shelters → Shared slots** from 1 to 96. The default is 48. Lowering it keeps existing stacks.
- **Transfers** · Drag across, right-click for a quick move or select a quantity. **Deposit All** leaves equipped gear on you. Select worn gear separately to confirm removal. **Take All** respects weight and free backpack space. Bound, quest and unsupported items stay with you. Restore missing item mods and their matching configuration to reclaim affected gear.
- **Repair** · Repair one item or all eligible gear. The bench cannot craft or upgrade equipment.
- **Renewal** · Empty the guardian vault, recover graves, finish transfers and leave. After two world dawns by default, a successful renewal clears ordinary supplies. Equipment and items with special saved data go to the depositor’s personal recovery chest inside that entrance. They stay until collected, even if the new route has no shelters. The dungeon journal announces when the hall is ready. The fourth victory ends normal renewals.
- **Co-op** · Match the game, dungeon and gameplay mods across the server and all players. The party shares the route, guardian, remaining loot and new shelter storage. Pins, exploration and relics are personal. If a transfer stalls, reconnect once as the same Viking and check both inventories before retrying.

## Optional mods

- [Epic Loot](https://thunderstore.io/c/valheim/p/RandyKnapp/EpicLoot/) adds eligible enchantments and rarity previews. Warfare, Armory, Wizardry, ValheimArmory, SouthsilArmor, MagicPlugin and RtDLegends can supply eligible gear. A mod’s presence does not unlock its entire catalog.
- [Oathforge Performance](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Performance/) and [Oathforge Startup](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Startup/) are recommended for larger packs. Busy halls and entry can still cause frame drops.
- More World Locations AIO was present in solo tests. We have not tested every custom location. Avoid Max Dungeon Rooms and mods that resize, replace, regenerate or reset the same chambers.

When [reporting a bug](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md), include your versions, dungeon, mode and what happened. Remove personal paths, player IDs and server details from logs.
