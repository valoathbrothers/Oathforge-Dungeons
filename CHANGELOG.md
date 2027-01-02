# Oathforge Dungeons

## Beta 2.1.1 · Return to older halls

**Multiplayer is experimental.** This patch passed offline checks. Live testing is still pending. Install 2.1.1 on all machines and [back up your saves and configuration](UPGRADING.md) first.

- Added a one-time [refresh choice](UPGRADING.md#refreshing-older-dungeons) for solo players and hosts when a major update applies to older dungeons. Routine patches skip the prompt.
- Choosing **Yes** reopens completed halls at the next difficulty and grants one bonus visit to retired Tier IV halls. Active runs keep their route until cleared.
- Refresh waits for everyone to leave, all transfers to settle, graves to be recovered and the vault and shelter to be emptied. Personal recovery gear stays available.
- Added the [before-and-after comparison](README.md#back-into-the-black-forest) and [Yrsa teaser](README.md#a-first-look-at-beta-25) to the Thunderstore guide.

## Beta 2.1 · Shelters and repairs

**Multiplayer is experimental.** Beta 2.1 was tested in solo play.

- **Linked storage.** All shelters and the preparation room in one expedition share a chest. Supplies from older saves appear together. The default is 48 slots.
- **Easier transfers.** See both inventories, drag items across, split stacks, or use **Deposit All** and **Take All**. Bulk deposits skip worn gear. Withdrawals respect carry weight, backpack space and reserved equipment slots.
- **Equipment recovery.** Compatible modded items keep their maker, condition and enchantments. When a dungeon renews, collect remaining gear from your personal chest inside that entrance. Ordinary supplies expire on renewal. Updating alone does not clear storage.
- **Repair All.** Mend eligible equipped and carried gear together, or repair just the selected item. The bench remains repair-only.

[See the new chest and bench](README.md#new-in-21--one-chest-across-floors) · [Preview Beta 2.5](README.md#a-first-look-at-beta-25)

## Beta 2.0 · Seven ways into the Black Forest

**Multiplayer is experimental.** A single guest fought, looted and reconnected on a local dedicated server. Simultaneous host-and-friend play through Start Server remains untested. Use **2.0.0** everywhere.

### Four new dungeons

- Two new Burial Chamber themes join the original three. Explore a family grave beneath the roots in **Rootbound Cairn** and face the scales in **Bronze Tribunal**.
- Two Greydwarf dens have their own entrances. Look for amber in a split tree at **Resinheart Hollow** or follow an answering knock into **Hushstone Warren**.
- The host can search suitable clearings on previously explored land. Disable **Greydwarf entrances → Survey explored forest** before loading to restrict new searches to fresh terrain. Existing entrances remain.

### More to discover

- All seven themes draw from 210 room and stair designs. The generator considers recent layouts when choosing a new route. The four size ranges are unchanged.
- Added moving crossings, ladders, hidden mechanisms and inscriptions you can read while staying in control. New themes have their own puzzles, guardians, furnishings, motion and sounds.
- Added 16 relics for 28 total. Collect four per theme and attune your favorites to carry their powers above ground in the same world.

### Before you update

Back up the world, characters and matching `BepInEx/config` folders together. Keep your existing world, structure and equipment mods installed. Recover any grave in an old solo dungeon before upgrading. Follow the [upgrade guide](https://github.com/valoathbrothers/Oathforge-Dungeons/blob/4ad0a7fd867f7cb87f336bd969393ad3139d32d3/README.md#updating-to-beta-20) if moving from a split solo and hosted version.

Entered dungeons keep their saved layout and supplies. An unentered burial site can draw a new theme. Empty temporary refuge storage before the next normal renewal. Installing the update does not renew a dungeon.

### In development for Beta 2.5

[Meet Yrsa, Keeper of the Last Bell](https://github.com/valoathbrothers/Oathforge-Dungeons#a-first-look-at-beta-25). Her new fight in the Drowned Stair will bring a hooked chain, a bronze bell and an arena that changes at half health. The new encounter is a preview only in this release.

## Beta 1.5 · The Forgotten Ways

**Multiplayer is experimental.** A single guest has fought and looted on a local dedicated server. Simultaneous play with a host and friend remains untested. Install **1.5.0** on every machine and keep only one copy of `OathforgeDungeons.dll`.

### Explore

- Added a dungeon journal, hidden rooms, environmental stories, theme-specific events and a reason to look twice at a chest.
- Gave the three burial traditions distinct architecture, furnishings and puzzles. Follow clues through the hall to find the reward.
- Added 12 world-bound relics in three grades. Attune them from the inventory to carry their effects above ground. Later expeditions improve the odds of a rare find.

### Fight and loot

- Improved guard pursuit, patrols, ambushes and specialist roles. Guardians now fight in larger arenas with magic and recurring waves of helpers.
- Connected trap controls to visible hazards, made ordinary finds easier to pick up and improved chest audio. Loose equipment warns you before you accept its curse.
- Expanded optional equipment support including Wizardry. Vanilla equipment remains available without extra gear mods.

### Continue your expedition

- One world now keeps one expedition per entrance whether you play alone or host. Personal relics, pins and private storage retain their owners.
- Improved recognition of existing Burial Chambers and return paths. Doors nobody has entered can draw a new theme when future updates expand the selection.
- Added awakening notices after the two-dawn wait. The fourth victory is permanent.
- Spread more entry work across frames and reduced repeated setup. Some stutters and frame drops remain, especially in large modpacks.

### Before updating

Back up the world, characters and each player's `BepInEx/config` together. Disable the old standalone Hosted companion if present. Keep your previous dungeon folders and modded item providers. If two old histories exist, the world owner chooses which to continue. Installing the update preserves an ongoing expedition. **Temporary refuge storage is still lost on the next normal renewal.**

## Beta 1.0.2 · Explore together

**Multiplayer is experimental and has not been tested live yet.** Back up your world, characters and BepInEx configuration before updating.

- Added experimental co-op to the main plugin. Install the same version for the host and every guest. Check **Start Server** to host, then invite your party.
- Removed the need for a separate hosted plugin. **Remove the old `OathforgeDungeons.Hosted.dll` when upgrading** and keep one copy of the new `OathforgeDungeons.dll`.
- Preserved the 1.0.1 solo entrance fixes and the previous hotfix’s separate hosted saves, transaction records and settings. Continue in the same mode to resume the same expeditions.
- Verified solo refuge storage and recovery of a pending shared vault claim in offline tests with simulated players.

## Beta 1.0.1 · Burial Chamber entrances

- Fixed a Windows file path problem that could leave you outside a Burial Chamber and stop other entrances from responding for the rest of the session.
- You can retry an interrupted first visit when the mod confirms the original entrance and verifies that no dungeon progress was saved there. Existing expeditions keep their progress.
- Looking at a chamber in god or ghost mode no longer disables entrances for the session. Turn those modes off to enter.

Thanks to the player who [reported the issue](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/1) and tested with Dungeons alone. We reproduced the problem with and without More World Locations. The fix completed 51 round trips at 35 distinct entrance locations across two world seeds in Windows single-player tests.

**Before updating**, close the game and back up your character, world and `BepInEx/config/OathforgeDungeons/` folder together. Keep that backup if you need to roll back. Beta 1.0 cannot read the shorter filenames used on long paths.

## Beta 1.0

The first public beta remakes the Black Forest’s Burial Chambers.

- Explore themed tombs from Small to Massive, with multi-level routes, new scenery, moving gates and ambient sound.
- Reveal floor maps as you go, place markers and find protected stops on longer expeditions.
- Search for loose loot, inspect chest contents and choose individual items or take everything. Eligible Epic Loot enchantments appear before you claim an item.
- Face armed groups, pressure traps and a two-stage guardian fight at the vault. Long expeditions include a return shortcut.
- Revisit a cleared entrance after two dawns by default. Each renewal keeps its theme, changes the route and raises the stakes. The fourth victory is final.
- Discover compatible gear from seven optional equipment mods. Vanilla equipment works on its own.
- Adjust dungeon size, enemies, treasure and renewal timing in the BepInEx configuration.

**Beta notes**  
Multiplayer may work with the mod installed, but we haven’t tested Beta 1.0 in multiplayer. The remade dungeons activate only in single-player with **Start Server** off.

Back up your saves and dungeon records together. Empty safe-room storage before renewal. Entry hitches, frame drops and other bugs are possible. Please [report issues or request mod support](https://github.com/valoathbrothers/Oathforge-Dungeons/issues/new/choose).
