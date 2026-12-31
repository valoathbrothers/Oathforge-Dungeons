# Oathforge Dungeons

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
