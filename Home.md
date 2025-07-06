Welcome to the ReachForGodot wiki!

Check out [Asset management](https://github.com/kagenocookie/ReachForGodot/wiki/Asset-management) for a brief rundown of how to get started.
## Setup
<details>
<summary>Setup video</summary>

https://github.com/user-attachments/assets/09653d5c-56af-48a2-a894-573f5f822813
</details>

- Create a fresh godot project anywhere
- Download the `addons/ReachForGodot` folder into it (the file should stay in the same relative folder; the other files in this project are not needed)
- Next, you need to Build the project with the hammer icon in the top right; if it's not available, go under menu: Project > Tools > C# > Create C# solution
- Modify the default .csproj file so it can compile properly, copy the [example .csproj file](https://github.com/kagenocookie/ReachForGodot/blob/master/.gdignore/docs/example.csproj). You can modify the RootNamespace setting if you want.
- Enable the ReachForGodot plugin in Project Settings > Plugins
- Restart the editor (menu: Project > Reload Current Project)
- Configure the blender path in Godot's Editor Settings (`FileSystem/Import/Blender/Blender Path`) or the override path in `Reach for Godot/General/Blender Override Path`
- Configure any relevant Editor Settings > `Reach for Godot/General` and `Reach for Godot/Paths/{game name}`
    - **Game chunk path** setting is required for most functionality, represents the path in which raw assets are to be extracted
    - **Game path** are needed if you don't have all the assets already extracted and would like them to get auto extracted as needed. The addon can read files directly from the PAK files without extraction for some features.
    - Detailed information regarding every available setting is available [here](https://github.com/kagenocookie/ReachForGodot/wiki/Addon-editor-settings)

## Current features
- mesh: automatic import through RE Mesh editor into .glb files (MPLY / composite meshes: currently unsupported); mesh texture import can be toggled through editor settings to speed up the process or save on storage space
- tex: imported through RE Mesh editor
- pfb files [info](https://github.com/kagenocookie/ReachForGodot/wiki/Prefabs)
- scn files [info](https://github.com/kagenocookie/ReachForGodot/wiki/Scenes)
- rcol files [info](https://github.com/kagenocookie/ReachForGodot/wiki/RCOL)
- mcol files [info](https://github.com/kagenocookie/ReachForGodot/wiki/MCOL-(Mesh-colliders))
- efx files [info](https://github.com/kagenocookie/ReachForGodot/wiki/EFX---VFX)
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