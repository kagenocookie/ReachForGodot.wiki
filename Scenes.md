Import the scene file you wish to edit; best to start with whichever the root scene equivalent is for the game and go from there to the level scenes, e.g. `appdata/maincontents.scn.20` for DD2. The newly created packed scene will just be an empty placeholder file initially, open it and click on the root node and use the import options in the inspector panel to import the actual contents.

![godot_gYzgeHAUbq](https://github.com/user-attachments/assets/43eb41b8-a809-4bce-a5ff-e79f47bac774)

## Import options
There are several import options to choose from so you don't need to wait for the whole game to convert:
- Placeholders: will generate the absolute minimal structure with only gameobjects owned by the scene, with no components, and only placeholders for any subfolders.
- Import just his scene: will fully generate everything inside this scene and only make placefolders for subfolders. This is recommended for anything that contains a lot of subfolders like the main / root scenes
- Import missing objects: will import everything within this scn file as well as all subfolders that don't exist yet, but anything that's already in the tree will be left untouched; _Bear in mind that this will take a while if done on the root scene and the editor will probably not like it as godot isn't quite optimized for open world data streaming and huge node trees - prefer to use the previous two options for individual scn files linking to a lot of content_
- Discard and reimport: The tree will be reset and everything reimported, but meshes and other assets will be kept and reused
    - Force reimport: will import and replace all existing data, any meshes and other assets will also be reimported instead of reused

## Tooling additions
- [Object template system](https://github.com/kagenocookie/ReachForGodot/wiki#object-templates)
- Node context menu additions:
    - "Reposition camera to center" will reposition to camera to the center of the folder's detected bounds
    - "Toggle proxy subfolders" will toggle the visibility state of all subfolder proxy nodes
    - "Make/revert child scenes editable" will toggle the "editable children" setting of all folders below it. This makes it possible to edit linked scenes within the context of where it's actually used
- Inspector button additions:
    - Import and export buttons
    - "Recalc bounds": will recalculate the folder's AABB bounds for the repositioning feature
    - "Add/Remove proxy": will swap this folder with a proxy node or reverse the operation
    - "Save child scene changes": for folders with "Editable Children" enabled, will overwrite the source scene with whatever changes were done to it

## Notes
- nested scn files can be imported using a proxy node system and linked through PackedScenes, to mitigate editor performance dying due to having too much stuff loaded at once. The threshold of child node count at which a proxy node is created by default can be configured from the editor settings
    - to make the proxy folder's contents show, use the Show Linked Folder checkbox or use the Toggle subfolders context menu item
- except when doing Placeholders import, all prefabs and gameobjects linked from scn files will automatically be imported
- the "Reposition to scene center" context menu item will move the editor camera to the center of a scene's bounds since positions aren't always centered around (0,0,0)
    - this is mainly a concern with the open world games (DD2, MHWs) since they're all over the coordinate system
    - if the button isn't working, check the "Known Bounds" value - if it's all 0, try opening the scene file directly in editor, as well as the "Recalc bounds" button to make the values properly reflect. If it's still all 0, it might just not have any visual nodes inside it or it wasn't fully imported
