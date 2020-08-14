A user can put CQUI_Settings_Local in whatever folder is the _parent_ of where CQUI.modinfo is located and it will be loaded.  It also will _not_ be updated whenever things are pushed to the Steam Workshop.  

**Note: **A CQUI_Settings_Local file in the mod's parent folder will overwrite any settings of a CQUI_Settings_Local file in the same folder as the mod (i.e. the version of that file that changes every time a new version of the mod is pushed to the Steam Workshop).

This is a snippet from the readme, showing where to put the CQUI_Settings_Local file:

#### Example: CQUI From Steam Workshop Subscription
Place CQUI_Settings_Local.sql in the [SteamFolder]/SteamApps/Workshop/Content/289070 folder

![image](https://user-images.githubusercontent.com/8787640/89610046-6dc5db80-d82e-11ea-87f5-a8f440d81a1f.png)

#### Example: CQUI Downloaded and Placed in Civ VI Mods Folder
Place CQUI_Settings_Local.sql in the "Mods" folder:

![image](https://user-images.githubusercontent.com/8787640/89610526-94384680-d82f-11ea-83a9-4d55540f2055.png)