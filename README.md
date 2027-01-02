<p align="center">
  <img src="icon.png" width="128" height="128" alt="A skull with blue fire in its eyes above a torchlit barrow">
</p>

<h1 align="center">Oathforge Dungeons · Beta 2.0</h1>

<p align="center">
  <strong>Valheim · The Black Forest · Solo and experimental co-op</strong><br><br>
  <a href="https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Dungeons/">Get the mod</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="#updating-to-beta-20">Upgrade guide</a> ·
  <a href="#compatibility">Compatibility</a> ·
  <a href="https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md">Report a bug</a>
</p>

<!-- player-guide -->
**Five Burial Chamber themes. Two Greydwarf dens. Twenty-eight relics to bring back into the daylight.**

You know the sound of a skeleton behind a door. What do you do when the stone knocks back?

I used to head into Burial Chambers for Surtling cores. After a few trips I could guess what was around the next corner. I built Oathforge Dungeons to make me stop and listen again.

In **Beta 2.0**, follow a broken balance beam into a court of the dead, or leave the burial mounds behind and look for amber shining through a split in a tree. The Greydwarfs have been busy beneath the forest floor.

> **Multiplayer is experimental.** One guest has fought, looted and reconnected on a local dedicated server. A host and friend playing together through Start Server remain untested. [Back up your world, characters and configuration before updating](#updating-to-beta-20).

## Four new places to get lost

| Look for | Once inside |
| --- | --- |
| **Rootbound Cairn** · Burial Chamber | Pine roots hold a family grave together. Follow the bindings and watch for a path above you. |
| **Bronze Tribunal** · Burial Chamber | The scales still move in this abandoned court. Listen for the moment a weight drops. |
| **Resinheart Hollow** · Greydwarf den | A split in a tree leads down among cups of amber sap. The keeper fights with pitch. |
| **Hushstone Warren** · Greydwarf den | A cleft in the rock hides a second hollow. Strike a sounding stone and listen for the answer. |

**Oarsmith’s Wake, The Drowned Stair and The Unsealed Watch** return with more ways through. All seven themes draw from **210 room and stair designs**, 30 per theme. A route can run from eight rooms to eighty. Look for moving panels, ladders and crossings. A shortcut you miss on the way down might be obvious from the other side.

**Already explored your forest?** A burial entrance nobody has entered can draw a new theme. An expedition already in progress keeps its route. The two dens have their own entrances and can appear on suitable dry ground in previously explored forest. Buildings, wards and other locations can leave too little space. To limit new den searches to fresh terrain, the host can turn off **Greydwarf entrances → Survey explored forest** before loading the world.

## A first look at Beta 2.5

**Yrsa, Keeper of the Last Bell** · The Drowned Stair

*The chain goes quiet just before the bell rings.*

![Yrsa in the Drowned Stair with a hooked chain, a bronze bell and a circle of turquoise light at her feet](images/yrsa-keeper-of-the-last-bell.jpg)

*In-game development screenshot. This new boss fight is in development for Beta 2.5 and is not included in Beta 2.0.*

I’m building a fight that changes each time the Stair awakens. Yrsa casts a hooked chain across the hall. When she lifts the bell, look for a break in the wave.

I’m working on smoother swings, short lunges through water and a sound for every link pulled tight. At half health, the plan is for water to spread across the stone, the lights to dim and the music to rise. Then you’ll hear her voice.

## Black Forest Burial Chambers, remade

| Valheim · Original Burial Chambers | Oathforge · The Drowned Stair |
| --- | --- |
| ![A skeleton on watch beside yellow mushrooms in a low stone chamber](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/burial-chamber.jpg) | ![A flooded burial hall with a wooden crossing high above a sarcophagus](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/drowned-stair.jpg) |
| ![A torch marking a bend in a narrow stone corridor](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/stone-corridor.jpg) | ![A Viking crossing the timber bridge with a floor map in the corner](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/timber-crossing.jpg) |

*In-game screenshots from separate chambers. The right column shows development builds. Your route will vary.*

### What to pack and what to bring home

- **Bring food for the trip back.** Uncover floors on your map, leave personal pins and check the dungeon journal. Long expeditions have refuges with a fire, temporary storage and a repair bench. Massive expeditions give you a place to prepare at the start.
- **Listen before opening a chest.** Patrols can raise an alarm, some chests can fight back and loose equipment can carry a curse. Follow a trap to its control before stepping onto the plate.
- **Find the relic hidden in each expedition.** Each theme has four. Open **Relics** in your inventory while sheltered and out of combat. Find four distinct relics to unlock a second slot and eight to unlock a third. A better grade upgrades the one you own. Bonuses work above ground with that Viking in the same world.
- **Defeat the guardian and claim the vault.** Long routes have a shortcut back to the entrance. If you need to leave before the fight, your unfinished route stays put.

## Returning after a victory

After each of the first three clears, wait **two world dawns** by default. The same theme returns with a new route, a chance of a different size, tougher defenders and better rewards. Watch for the awakening notice. **The fourth victory clears that entrance for good.**

Renewal waits for the party to empty the guardian vault, recover outstanding graves, finish item transfers and leave the dungeon.

> **Empty the refuge chest before renewal.** Anything left in temporary storage is lost when the new layout takes over. Updating the mod does not trigger a renewal.

## Updating to Beta 2.0

1. Finish transfers and return to the surface. **Recover any grave in an old solo dungeon using the previous version first.** Save, close Valheim and stop the server. Back up the world, characters and matching `BepInEx/config` folders together, including local player configurations. Different profiles can share Valheim saves.
2. Install **Oathforge_Dungeons 2.0.0** on every machine. Keep one `OathforgeDungeons.dll` per installation. Remove the old standalone `OathforgeDungeons.Hosted.dll` if you used that hotfix. Keep your world, building, structural support and item mods installed. Removing a support mod can damage existing structures as the world loads.
3. Return as the original Viking. Existing visits retain their layout, remaining loot and stored supplies. Try a fresh entrance for the new designs.
4. Moving from an older split solo and hosted version? If two histories exist, the owner may need to choose one. Check both summaries. Cancel if neither looks right. The other history stays on disk for recovery.
5. An older solo visit with stored supplies or a Viking still inside may require confirmation. **Resolve owner prompts as the original Viking in solo or player-hosted play first.** A dedicated server cannot answer them. Move the world and its matching dungeon configuration together.

Keep `OFDWorld`, `OFDTrees`, `OFDBooks` and any older `OathforgeDungeons`, `OathforgeDungeonsParty` and `OathforgeDungeonsIntents` folders under `BepInEx/config`. If you see **Dungeon backup needs review**, stop using that dungeon, keep both `.party` and `.party.old` and [report the issue](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md). Never merge or delete individual records to clear a warning. To roll back, restore the previous mod, world, characters and configuration together.

## Exploring with friends

Match the dungeon version and gameplay mods on the host, all guests and any dedicated server. Check **Start Server** to host, or leave it unchecked to play alone. Approach a Burial Chamber or den and use the key displayed at its entrance.

The party shares the route, enemies, guardian, remaining loot and new refuge storage. An imported solo refuge with supplies stays private for that expedition. Personal pins, exploration and relics stay with their owner. If a withdrawal stalls, reconnect once with the same Viking and check your inventory before trying again.

## Compatibility

| Mod | How it works |
| --- | --- |
| [BepInExPack Valheim](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/) | The only required mod. Vanilla equipment works on its own. |
| [Oathforge Performance](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Performance/) and [Oathforge Startup](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Startup/) | Recommended for larger modpacks. Performance varies by setup. |
| [Epic Loot](https://thunderstore.io/c/valheim/p/RandyKnapp/EpicLoot/) | Optional enchantments and rarity previews for eligible equipment. |
| More World Locations AIO | Earlier solo tests with version 5.5.0 covered all three original Burial Chamber entrance types. Custom dungeons from other mods were outside that test. |
| Warfare, Armory, Wizardry, ValheimArmory, SouthsilArmor, MagicPlugin and RtDLegends | Supported items are detected automatically. Eligibility depends on the mod, recipe and progression. Restore a missing provider to reclaim a saved reward. |

Rewards stay within Black Forest progression. A guard’s equipment stays with the guard.

**Avoid Max Dungeon Rooms and mods that replace, resize, regenerate or reset the same Burial Chambers.** Overlapping changes are unsupported and may interfere with layouts or saved progress.

## Installation and feedback

Use [Thunderstore](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Dungeons/) or copy the package’s `BepInEx/plugins/OathforgeDungeons` folder into your profile’s `BepInEx/plugins` directory. Check for one `Loading [Oathforge Dungeons 2.0.0]` line in the log. [Read the changelog](https://github.com/valoathbrothers/Oathforge-Dungeons/blob/main/CHANGELOG.md).

**This is a beta.** Entry can hitch and busy halls can cost frames, particularly with large modpacks. Try a copied world first.

- [Report a bug](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md) or comment on an [existing issue](https://github.com/valoathbrothers/Oathforge-Dungeons/issues). Include your versions, the dungeon name, what happened and whether you played solo, hosted or joined. Remove personal paths, player IDs and server details from logs.
- [Request mod support](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=mod_request.md) with a link to the mod and what you’d like to find underground.

After Yrsa, I want to give each dungeon its own original boss and bring these adventures to **every biome in Valheim**.

*Oathforge Dungeons is a free, unofficial Valheim mod by OathBrothers. Iron Gate is unaffiliated with this project.*
