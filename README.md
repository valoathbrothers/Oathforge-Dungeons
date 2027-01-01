<p align="center">
  <img src="icon.png" width="128" height="128" alt="A skull with blue fire in its eyes above a torchlit barrow">
</p>

<h1 align="center">Oathforge Dungeons · Beta 1.5</h1>

<p align="center">
  <strong>Valheim · Black Forest · Solo and experimental co-op</strong><br><br>
  <a href="https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Dungeons/">Thunderstore</a> ·
  <a href="CHANGELOG.md">What’s new</a> ·
  <a href="#compatibility">Compatibility</a> ·
  <a href="https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md">Report a bug</a> ·
  <a href="https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=mod_request.md">Request mod support</a>
</p>

<!-- player-guide -->
> **Beta 1.5 · The Forgotten Ways**  
> **Multiplayer is experimental.** A single guest has fought and looted on a local dedicated server. Two people playing together through **Start Server** have not been tested. Back up your world, characters and BepInEx configuration [before updating](#updating-to-beta-15).

## Black Forest Burial Chambers, remade

**You came for Surtling cores. Did you pack enough food for a second floor?**

I loved the first few seconds inside a Burial Chamber. The light dropped away, bones rattled behind a door, and I had no idea what was waiting for me. A few chambers later I knew the routine. Check the short corridors, grab the cores, head home.

I built Oathforge Dungeons to get that first feeling back. Now the torch across the water might mark a passage you can only reach from above. And when you hear bones rattling, look up.

| Valheim · Original Burial Chambers | Oathforge · The Drowned Stair |
| --- | --- |
| ![A skeleton on watch beside yellow mushrooms in a low stone chamber](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/burial-chamber.jpg) | ![A flooded burial hall with a wooden crossing high above a sarcophagus](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/drowned-stair.jpg) |
| ![A torch marking a bend in a narrow stone corridor](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/stone-corridor.jpg) | ![A Viking crossing the timber bridge with a floor map in the corner](https://raw.githubusercontent.com/valoathbrothers/Oathforge-Dungeons/main/images/timber-crossing.jpg) |

*In-game screenshots from separate chambers. The right column shows development builds. Your route will vary.*

## What’s new in The Forgotten Ways

| Where you wake the dead | What to look for |
| --- | --- |
| **The Oarsmith’s Wake** | Count the oars beside the funeral boat. Someone left a place for a missing member of the crew. |
| **The Drowned Stair** | Hanging graves and high-water marks tell a story. Look closely before you trust the crossing. |
| **The Unsealed Watch** | A row of sentries faces a gap in the memorial. The missing name matters. |

Each tradition has its own architecture, puzzle and events. Follow clues into hidden rooms, look for loot on shelves and listen for patrols. Some chests have more than treasure inside. Loose equipment sparkles for a reason. Read the warning before you take it.

- **Keep a relic from the depths.** Collect 12 relics in Common, Rare and Legendary grades. A better find upgrades your best copy. Open the **Relics** tab in your inventory and attune one while sheltered and out of combat. Find four distinct relics to open a second slot and eight for a third. Their bonuses travel above ground with that Viking in the same world.
- **Plan your way back.** Use your normal map underground to uncover floors and set personal pins. Check the dungeon journal for your discoveries. On longer expeditions, look for a refuge with a fire, temporary storage and a repair bench. The bench only repairs gear.
- **Watch the approach.** Patrols pursue, guards raise alarms and specialists fight at range. Trace a trap to its control before stepping onto a plate. Beyond the mist, the guardian has a larger arena, magic and waves of reinforcements.
- **Claim the vault.** Win the fight and collect the vault loot. Long routes have a shortcut back to the entrance. Leave an unfinished dungeon and the route stays put.

## Returning after a victory

The first three victories each unlock another expedition after **two world dawns** by default. Watch for the awakening notice. The theme stays, the route changes, the size can change and the defenders get tougher. Later visits offer better rewards. **The fourth victory clears that entrance for good.**

Renewal waits for an empty guardian vault, everyone to leave, outstanding graves to be recovered and pending item transfers to settle.

> **Empty the refuge chest before renewal.** Anything left in temporary storage is lost when the new layout takes over. Installing this update does not count as a renewal.

## Updating to Beta 1.5

1. Finish pending item transfers and return to the surface. **Recover any grave in an old solo dungeon using the previous version first.** That visit cannot be converted while its grave is outstanding. Save and close Valheim. Back up your world, characters and the matching `BepInEx/config` folders together, including each player’s local configuration. A different mod profile can still share Valheim saves.
2. Install **Oathforge_Dungeons 1.5.0**. Keep one `OathforgeDungeons.dll` per installation. Remove the old standalone `OathforgeDungeons.Hosted.dll` if you used the hotfix. Keep your existing configuration, world location mods and item providers.
3. Return as the original Viking. An unfinished visit keeps its layout, remaining loot and stored supplies. Try a fresh chamber or wait for a normal renewal to see all the new features.
4. If you played both solo and hosted at the same door on an older version, the world owner may need to **choose which expedition to continue**. Read both summaries. Cancel if neither looks right. The other history stays on disk for recovery.
5. A previous solo visit with stored supplies or a Viking still inside can also require confirmation. **Resolve any owner prompt as the original Viking in solo or player-hosted play first.** A dedicated server cannot answer it. If moving to a server, bring the world and its matching dungeon configuration together.

Keep the old `OathforgeDungeons`, `OathforgeDungeonsParty` and `OathforgeDungeonsIntents` folders alongside the new `OFDWorld` and `OFDBooks` data under `BepInEx/config`. Never merge or delete these files to reset a transfer. If a reward is unavailable, restore its item mod and retry with the same Viking and profile. To roll back, restore the previous mod, world, characters and matching configuration together.

## Exploring with friends

Install the same build on the host, every guest and any dedicated server. Match your gameplay mods. Check **Start Server** to host and invite friends. For solo play, leave it unchecked. Approach a Black Forest Burial Chamber and use the key displayed at its entrance.

The world now keeps **one expedition per entrance** across solo and hosted play. A friend can finish a puzzle you started. The party shares the route, enemies, guardian, remaining loot and new refuge storage. An imported solo refuge with supplies stays private for that expedition. Personal pins, map exploration and relics stay with their owner. If a withdrawal stalls, reconnect once with the same character and check your inventory before trying again.

An entrance you have only spotted can draw a new theme when a future update expands the selection. As soon as anyone enters successfully, that theme belongs to the site for the rest of the world’s history.

## Compatibility

| Mod | How it works |
| --- | --- |
| [BepInExPack Valheim](https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/) | The only required mod. You can play with vanilla equipment. |
| [Oathforge Performance](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Performance/) and [Oathforge Startup](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Startup/) | Recommended together for smoother play and shorter startup times, especially in large modpacks. Results vary by setup. |
| [Epic Loot](https://thunderstore.io/c/valheim/p/RandyKnapp/EpicLoot/) | Optional enchantments and rarity previews for eligible gear. |
| More World Locations AIO | We entered all three original Burial Chamber entrance types in solo tests with version 5.5.0. Custom dungeons from other mods are outside that test. |
| Warfare, Armory, Wizardry, ValheimArmory, SouthsilArmor, MagicPlugin and RtDLegends | Supported items are detected automatically. Eligibility varies by mod, recipe and progression. A missing provider can keep a saved reward sealed until you restore it. |

Rewards stay within Black Forest progression. Your discoveries, installed versions and each mod’s settings affect what can turn up. A guard’s equipment stays with the guard.

**Avoid combining this beta with Max Dungeon Rooms or other mods that replace, resize, regenerate or reset the same Burial Chambers.** Disable overlapping features before starting. These combinations are unsupported and may interfere with layouts or saved progress.

## Installation and feedback

Use [Thunderstore](https://thunderstore.io/c/valheim/p/OathBrothers/Oathforge_Dungeons/) or copy the package’s `BepInEx/plugins/OathforgeDungeons` folder into your profile’s `BepInEx/plugins` directory. The log should show `Loading [Oathforge Dungeons 1.5.0]` once. [Read the changelog](https://github.com/valoathbrothers/Oathforge-Dungeons/blob/main/CHANGELOG.md).

**This is a beta.** Entry can hitch and busy halls can cost frames, particularly with large modpacks. Try a copied world first. I’ll keep improving performance, compatibility and combat as reports come in.

- [Report a bug](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=bug_report.md) or comment on an [existing issue](https://github.com/valoathbrothers/Oathforge-Dungeons/issues). Include your versions, whether you played solo, hosted or joined, the chamber and what happened. Remove personal paths, player IDs and server details from any log excerpt.
- [Request mod support](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new?template=mod_request.md) with a link to the mod and what you’d like to find underground.

## What’s next

The next Black Forest update will focus on more distinct room designs, two new skeleton traditions and two Greydwarf dungeons with their own entrances. I also want to give guardians original character models and bring dungeons to **every biome in Valheim**, each with its own architecture, dangers and rewards.

*Oathforge Dungeons is a free, unofficial Valheim mod by OathBrothers. Iron Gate is unaffiliated with this project.*
