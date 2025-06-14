There are currently 2 main asset usage flows that can both be used interchangeably: you can either use Godot to import and edit singular external files, or import the RE Engine files directly into the project file system. Both approaches are further described below.

In either case, each RE Engine file has an Asset property that tells the addon where the file belongs to. This can either be a relative path identical to the one you'd see within the game files, meaning no file versions or other suffixes, or a `res://` prefixed path that points to a specific file within the Godot project. This Asset property is used for all import and export features to determine the expected file path.

If you're intending to modify any existing files, they should be kept in the same folder structure as the original files to make import and export easier. You can mark a folder as favorite within Godot for quicker access to get around having to navigate some of the game's overly nested folder structures.

## External import
This is mainly intended for when you only need to edit individual files and for development / research, as it can get a bit clunky to do proper mods with several related files this way, but is also somewhat simpler.

Used from the Godot menu: Project > Tools > RE Engine Assets > Packed file browser or the Import options.

The expected overall flow here is:
- Import the file through the packed file browser or tool menu
- Select the file, choose the import type and press import to fetch and generate the actual file contents from the source file
- Modify the file through Godot for whatever changes you wish to make
- Export the file - this will export the file outside of the project, meaning into the game's natives folder or whichever custom export folders you've defined for the selected game in settings

## Direct import
This is usually the more convenient approach, although it also means you have to copy and duplicate all assets into the project directory.

<details>
<summary>Example images</summary>

![image](https://github.com/user-attachments/assets/4c3ffa6a-9a2b-47b7-9a33-df634ed055bd)
![image](https://github.com/user-attachments/assets/f7049643-6cb7-4437-b206-7bbade316a53)
</details>

Just copy any resource or several resources into the project folder. Ideally you should put them inside a game-specific subfolder defined in an AssetConfig file at the project root so the addon can more easily determine which game it's meant for, although you can individually override the game for each resource as well. 

The original resource will be imported as a special type of read-only resource, with an editable *.tres copy generated right next to it and linked to with the Resource field on the original resource. In the actual folder, you should now have the original file and accompanying .import and .tres/.tscn files depending on the type of resource. Read-only resources will have a special overlay icon to make it more obvious which one it is. Editing this source file will never automatically update the linked editable resource unless you change the game selection or force reimport it, this is to prevent accidental data loss. You can re-import it from the linked resource instead.

The expected overall workflow here is:
- Copy files into the project
- Wait for the import process to finish, this is usually pretty fast aside from .scn and .pfb files that may have their own extra dependencies
- Modify the editable .tres file counterparts through Godot for whatever changes you wish to make
- Export the editable .tres files - export to "Current project" will overwrite the copied source file, or you can export directly to an external folder
- Export the read-only files - this will copy the current file outside of the project, meaning into the game's natives folder or whichever custom export folders you've defined for the selected game in settings. This read-only file will not update unless exported to from the editable file counterpart.
