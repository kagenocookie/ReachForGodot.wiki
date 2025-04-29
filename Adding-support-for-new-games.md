The addon needs some data for features to work correctly, most of them are available from already public data like the RSZ dumps, but this tool needs the data to be as correct as possible for a good experience.

Steps:
- Generate the il2cpp dump json with REFramework ingame
- Add an enum entry in `addons\ReachForGodot\Enums.cs` if the game is not registered yet
- Configure all the game specific editor path settings - chunk path, il2cppdump, rsz json, file list, pak list
- Setup the full repository build of this project
- If the game is completely new or got a major update, menu: Tools > Reach for Godot Dev -> Extract file formats
- It's recommended to do this with the console-enabled Godot exe or launched through a debugger (vscode) so you can see the current progress
- Create the game's AssetConfig through the menu
- Select the AssetConfig at the project root in the editor and press the "Build all RSZ data" button
    - This will attempt to read all RSZ related files (scn, pfb, rcol) and figure out the types to the best of its ability, can take a while
- Watch for any `"Found duplicate rsz instance reference"` error messages - these should be fixed, otherwise displayed and exported data will be wrong
    - Usually just letting it fully run and restarting the editor will fix most of them
    - Cross-reference any suggested changes with the il2cpp data / Object explorer / ingame instance values - (personal suggestion: C# output of [REFDumpFormatter](https://github.com/kagenocookie/REFDumpFormatter), RSZ fields tend to be in the same order as the get + set properties)
    - Make sure it's the right field that's detected as duplicated, sometimes it could be reporting on the wrong one
    - There are some very rare cases where duplicate references are actually correct (mostly in older games), in which case they should be added to the [whitelist](https://github.com/kagenocookie/ReachForGodot/blob/master/addons/ReachForGodot/Utils/ReaGETools.cs#L203)
    - Most of the time, the suggested RSZ patch edit is correct - just add it manually to the rsz_patches.json file
- After all duplicates are manually resolved, reopen the editor and execute the RSZ Build button again just in case
- Commit and PR the generated game_config data