# Workflow: Rooms and assets with Adobe Illustrator
With **Errantry**, you can create and position assets to your scenes easily, but with larger scenes this can be time-consuming. For this reason we have created a script for Adobe Illustrator that works together with Errantry enabling fast and efficient workflow between these two applications.

#### Requirements
* **Adobe Illustrator CC or CS6** (we haven't tested this for older versions, they might work just fine)
* **Texture Packer** (free or paid, TP from now on): <https://www.codeandweb.com/texturepacker>. You can also use any other app that creates texture atlases, that provides standard JSON output and PNG images.
* Text editor of your choosing (Notepad++ for example)
* **This [script]()** that you can download and pace into your Illustrator Scripts folder or simply drag to your scene when needed
* **Optionally this [template Texture Packer project]()** if you want to skip setting up the project yourself

You can also download an example package that has one scene with .AI file, exported assets, json files and Texture Packer file with exported texture atlasses **[here]().**

***

### Working in Adobe Illustrator
Save your .AI file at folder with a same name that you intend to call your scene (**livingRoom** for example), well call this the _scene folder_ from now on. It doesn't matter where you keep your scene folders, but having them in one central location that is not inside your actual game or editor folders is preferred.

#### General requirements for the scene in Illustrator
* Maximum size for the room is 2048px x 720px
* Draw the background and each image asset on separate layers
* Always make sure that everything on one layer is grouped
* Make sure your artboard is same size as the room and 0, 0 coordinate on the rulers is at the top left corner

#### Layer Naming
Name the layers as follows, with values in brackets replaced appropriately (ie. '{sceneName}' replaced with '**livingRoom**'):
* {sceneName}**_bg** for the background
* {sceneName}**_**{assetName} for regular assets
* {sceneName}**_doorTo_**{sceneName} for doors
* {sceneName}**_doorTo_**{sceneName}**_closed** for closed doors (optional; but if given, the default door asset above must be present for the open door)

Always make sure that your layers are named correctly.

#### Doors
* The script and the importer will automatically generate doors (or passageways or teleports or anything you want to make to move the character from one scene to another) from one scene to another if the layer name uses the {sceneName}**_doorTo_**{sceneName} notation.
* Note, that if your door is in a different place when open compared to when closed, then both assets must still have identical bounding boxes (same location and size). You can achieve this by creating an empty / transparent shape for both layers that cover the combined size of their bounding boxes. Remember to duplicate it and group them both to their respective doors.

***

### Exporting the assets from the Illustrator
* Make sure that all layers you want to export are visible
* Drag the script to the scene. If you placed the script to your Illustrator Scripts folder and restarted the application, you can also access it from **File -> Scripts**.
The script will automatically slice (export single layers as transparent PNGs) the scene to the scene folder, name single assets with the layer names and write a JSON file with the scene name- This will later tell the editor the names, locations and sizes of your assets.
* If the script produces an error, it will stop at the layer that the problem occurred. Reason for this will be 99% of the time that the layer wasn’t copmpletely grouped.

After the export, you should have all your layers exported as single assets in the scene folder and your background image. Additionally you should have a file named {sceneName}.json.

#### If your assets are larger than your Illustrator artboard
If you used assets larger than your artboard the import will not position them correctly (they are exported completely without cropping).
**In this case do the following:**
* Hide all other layers
* Create an second artboard that covers your asset, but is bound to the bounds of the main artboard
* Export the asset using Save for Web feature (Ctrl+Shift+Alt+S). Choose transparent PNG. Overwrite the previously exported file with this one in the scene folder.
* Now backup the new file, as future exports will again overwrite this if you don't remember to hide the asset before exporting. You can create a folder for these backups within your scene folder.
* Open the {sceneName}.json file in the scene directory in a text editor
* Find the line with your asset and edit the width, height and coordinates to match those of the new artboard relative to the old one (use the upper left corner as the reference point)
* Save the file
* Backup the new JSON file as well, as this is overwritten with future exports
* When you do a new export of the same scene later, the script will overwrite the asset and the line you edited with old ones. Because they are now backed up in their own folder, you can easily copy the edited line and the correctly cropped asset from the backup folder and edit them much faster.

***

### Assembling the texture atlas
Current version of Errantry doesn't yet support automatic texture atlas creation. So for now, you need to use an external tool for it. In this example we use **Texture Packer**.

* First open the Texture Packer GUI using the template file or directly by clicking the TextureAtlasGUI icon in your programs menu (depending on the operating system).
* If you are not using the template file, choose **Json Array** as the data format from the project wizard. Once the project is created, set PNG as the texture format.
* Save the Texture Packer project file (.tps) with filename {sceneName}.tps to the scene folder
* Drag your assets (excluding the background image) to the Texture Packer from your folder view or by click **Add sprites** icon on the top menu of the Texture Packer and choosing the assets.
* If you are using the paid version of the Texture Packer, you are able to enable Trim feature from the Sprites panel on the left. Using this at all situations is recommended for saving disk space. Use Trim mode *Trim* and Pivot point of *Center* as the settings. Leave others at default.
* Adjust the size of the sprite atlas from the **Layout panel** on the left as needed so that all assets fit in. Keep the size of the texture atlas at or below 2048px times 2048px.
* Make sure your data and texture file paths points the scene folder and that the filenames are {roomName}**Atlas.json** for the data file and {roomName}**Atlas.png** for the texture file (ie. for living room livingRoomAtlas.json and livingRoomAtlas.png).
* Press Publish Sprite Sheet. This should write two files to your room folder (the data file and the texture file).

### Note for users of the free version of Texture Packer
If you are using the free version of the Texture Packer you are not able to use the Trim feature and empty pixels in assets can take a lot of room. If all your assets don’t fit to the same atlas, you need to create another atlas for those.

### If all your assets don't fit into one texture
If you need another sprite atlas for additional assets, do the following: 
* Save your project and rename it. You can call this anything, as long as it isn’t named after the scene in the same way.
* Remove the sprites that **did fit** into this project (indicated by being inside the checker board area). Leave those that **didn't fit** (indicated by being in the gray zone outside the checker board area).
* If you exported all sprites at the same time, you can import the ones that didn't fit the main texture atlas with the same importer. You just need to specify a custom atlas for those afterwards.

***

### Importing the assets

* Create a new folder {sceneName} under your project editor/import/rooms/ (like editor/import/rooms/livingRoom)
* Copy the files {sceneName}.json, {sceneName}_bg.png, {sceneName}Atlas.json and {sceneName}Atlas.png to that folder
* Open the Errantry editor and press **Import rooms and assets** from the bottom right corner.
* Now you should have the new scene available

The importer copied the necessary files from import folder to editor/app/img -folder. You can now delete the import folder, as it can cause problems when importing future files.

If all assets that you imported are not in the texture atlas, you now need to add a custom atlases for those.

#### Doors, again
All doors (named {roomName}_doorTo_{roomName} and {roomName}_doorTo_{roomName}_closed) are now a single asset with two predefined animation frames, one for the closed one and one for the open one.

***

### Creating custom atlasses for imported assets


* Copy the additional files to the editor/app/img -folder of the editor (png and json files).
* Open the editor and the click the tab Sprite Atlases in the top bar of the editor
* Invent and write the atlas name here. This can be anything  as long as it's unique.
* Add paths for the spritesheet and json. These should include img/ -folder prefix and the whole path to your files if you used folders (img/{atlas name}.png and img/{atlas name}.json)
* Click Add new
* Navigate to the assets tab and select the room from the filter dropdown where your asset is
* Now select the asset from the dropdown
* At the dropdown “Custom Atlas” select the atlas you just created
* At the Default Frame, write down the name of the asset
* A preview of the asset should now appear and the asset is added to the room
