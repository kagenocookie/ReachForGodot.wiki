Welcome to the ReachForGodot wiki!

Check out [Asset management](https://github.com/kagenocookie/ReachForGodot/wiki/Asset-management) for a brief rundown of how to get started.
## Setup
<details>
<summary>Setup video</summary>

(note: if you don't have all the assets unpacked, you can use "Open packed file browser" from the menu at 0:55 instead.)

https://github.com/user-attachments/assets/4ac201b6-41ae-46c4-9772-13dbcc10242a
</details>

- Create a fresh godot project anywhere
- Clone or download the `addons/ReachForGodot` folder into it (the file should stay in the same relative folder; the other files in this project are not needed)
- Next, you need to Build the project with the hammer icon in the top right; if it's not available, go under menu: Project > Tools > C# > Create C# solution
    - you may need to modify the default .csproj file for it to compile, adding the following entries (or copying the [csproj file contents from here](https://github.com/kagenocookie/ReachForGodot/tree/master/.gdignore/docs/example.csproj)):
        ```xml
        <PropertyGroup>
            <Nullable>enable</Nullable>
            <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
        </PropertyGroup>

        <ItemGroup>
            <Reference Include="RszTool" HintPath="$(ProjectDir)/addons/ReachForGodot/Plugins/RszTool.dll"></Reference>
        </ItemGroup>
        ```
- Enable the ReachForGodot plugin in Project Settings > Plugins
- Restart the editor (menu: Project > Reload Current Project)
- Configure the blender path in Godot's Editor Settings (filesystem/import/blender/blender_path)
- Configure any relevant Editor Settings > `Reach for Godot/General` and `Reach for Godot/Paths/{game name}`
    - **Game chunk path** and **Rsz Json file** are required for most functionality
    - **File list** and **il2cpp Dump file** are needed for new games that don't have cached data in the repository yet or when there's game updates
    - **File list**, **File Unpacker Executable** and **Pak list** and are needed if you don't have all the assets already extracted and would like them to get auto extracted as needed.
    - Detailed information regarding every available setting is available [here](https://github.com/kagenocookie/ReachForGodot/wiki/Addon-editor-settings)

## Current features
- mesh: automatic import through RE Mesh editor into .glb files (MPLY / composite meshes: currently unsupported); mesh texture import can be toggled through editor settings to speed up the process or save on storage space
- tex: can be imported through RE Mesh editor; not useable directly in Godot yet due to lacking DDS support but the files otherwise convert fine
- pfb files [info](https://github.com/kagenocookie/ReachForGodot/wiki/Prefabs)
- scn files [info](https://github.com/kagenocookie/ReachForGodot/wiki/Scenes)
- rcol files [info](https://github.com/kagenocookie/ReachForGodot/wiki/RCOL)
- mcol files [info](https://github.com/kagenocookie/ReachForGodot/wiki/MCOL-(Mesh-colliders))
- user files
- uvar files
- mdf2 files
- packed file browser GUI, allowing you to extract specific files or folders
- GameObject and component templates for easy data reuse
- some misc resource files are also fully parsed (FOL, CFIL, ...) - see the [AssetConverter](https://github.com/kagenocookie/ReachForGodot/blob/master/addons/ReachForGodot/RszInterop/AssetConverter.cs) for a full list
- other resource files are imported as placeholders so they can be drag-dropped into resource fields but have no actual logic or data to them

### Mapping of engine objects
- `via.Folder` (scn file) => Node (`SceneFolder` or `SceneFolderProxy`)
- `via.GameObject` => Node3D (`GameObject` or `PrefabNode`)
    - Inspector button additions:
        - "Clone GameObject": creates a clone of this gameobject, including fixing all child nodes and their references. Use this instead of Godot's default duplicate feature as that one breaks references
- `via.Component` => Components array inside `GameObject`
    - all components have their full data editable
    - specific components can have additional logic, listed in the next section

### General components support
- `via.Transform`: transforms are transformed to Godot equivalents on the game object node
    - you can move the GameObject nodes directly and the transforms will get updated on export
    - all other Node transforms will be ignored and not transferred over to the game
- `via.render.Mesh`: meshes are imported automatically into an additional mesh Node3D child of the game object with a `__{mesh_name}` prefix
    - meshes can be swapped around by changing the mesh field within the component's data
- `via.render.CompositeMesh`: composite meshes are mapped into several MultiMeshInstance3D nodes
- `via.physics.Colliders`: Basic shape colliders get converted to godot equivalents and can be moved around in 3D. Mesh colliders can only be swapped from the component data with no actual visualization or editing support yet.
- `via.landscape.Foliage`: FOL files (foliage, trees) are parsed and converted to MultiMeshInstance3D nodes

Specific (RE2 RT):
- `app.ropeway.EnemyContextController`: shows the `InitialKind` enemy as a preview mesh
- `app.ropeway.item.ItemPositions`: shows an item/weapon/bullet mesh preview

### Tooling additions
#### Custom search window
The search window can be accessed from the context menu: "Find objects" or with the `ctrl+.` hotkey. This can be used to easily find specific game objects, or to find them by some other parameter like their guid or a component type instead of the name. Could easily be extended with more options in the future.

#### Object templates
The context menu of any SceneFolder or GameObject contains a new entry for Object templates if the selected game has any defined. These serve as a way to easily reuse or create common objects with preset data instead of having to copy from somewhere else or manually setup everything. GameObjects also have a dropdown for component template selection that will create or replace the existing component by whichever component is stored in the template.

Templates are stored as plain Godot .tscn files in `addons/ReachForGodot/{game}/templates/` and `userdata/{game}/templates` and can be added to at any time from an existing object by using the "Templates > Create new ..." context menu options for GameObjects or components. The "Templates > Create" button will store all resources separately so it can seamlessly resolve unimported game resources for sharing on other machines.