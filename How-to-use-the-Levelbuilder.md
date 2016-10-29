# How to use the levelbuilder.
## Starting the levelbuilder
1. navigate to the root folder of the project and run 'runLevelbuilder.py'. You can also run the file via cli by with the command **_py runLevelbuilder.py_**
2. A commandpromt will open (or be reused) asking you to enter the desired levelwidth.

    `width: `
2. Next you will be asked  to enter the desired levelheight.

    `height: `
3. The Levelbuilder will open with the desired size.

## Using the levelbuilder
The levelbuilder has 3 modes which can beselected with the menubar.
### The Gameobject Mode
The first mode _**Gameobject Mode**_ opens a sidebar were you can set the item for the field you clicked last.
You first have to select a Gameobject type.
After this you will see multiple default values you can edit to customize the mob.
You can also customize it with some custom code if you want.
In the exported version this code will be called like this:

`gameObject.CustomCode`

After you edited everything **DO NOT FORGET TO CLICK THE SAVE BUTTON!**
### The Mob Mode
The secound mode _**Mob Mode**_ opens a sidebar were you can set the mob for the field you clicked last.
You first have to select a mob type.
After this you will see multiple default values you can edit to customize the mob.
You can also customize it with some custom code if you want.
In the exported version this code will be called like this:

`gameObject.CustomCode`

After you edited everything **DO NOT FORGET TO CLICK THE SAVE BUTTON!**

### The Wall Mode
When you click a field in Wall Mode you will change it´s solid state.

### Other Features
* When you rightclick a field you will change it´s solid state.
* When you tripple-rightclick a field you will set the playerspawn to this position

## Exporting
To export your level click the export option in the menubar and select a filename and save the file to the resources/maps folder.
To empower the game to load the level you have to add it to the `__init__.py` file in this folder by adding the following entry.

`from resources.maps.[YourFileName] import *`

**When deleting a level it is important to remove the corresponding entry!**