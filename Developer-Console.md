The developer console is a separate window that opens when you start Dead Rising and allows you to use text commands to change game behavior. This is mostly a research tool to help me reverse engineer the game and inspect various objects as I test new features. But there are some commands that general users might find useful while playing the game or testing their mods.

## Enabling the developer console
The developer console can be enabled from the Settings dialog in the DeadRisingEx launcher:

[[https://github.com/grimdoomer/DeadRisingEx/blob/master/Images/settings.png]]

When you start the game with the developer console enabled a command prompt-looking window will open up when Dead Rising starts. This is the developer console and where you will type in all of the console commands you use. It is recommended to run the game in windowed mode in order to make Alt+Tab'ing to the console window easier. Eventually the console window will be changed to render in-game so there will be no need to Alt+Tab to a secondary window, but this is a future feature that is not yet complete.

[[https://github.com/grimdoomer/DeadRisingEx/blob/master/Images/consolewindow.png]]

## Console commands
Below is a list of console commands, what they do, and what parameters they take. When using the console commands it is important to note that some of these commands can crash your game if used incorrectly. These are intended for research purposes so avoid using them if you are afraid of losing any unsaved game progress.

Some console commands take parameters which are outlined in <> brackets, optional parameters are outlined in [] brackets. When typing the command into the developer console do not include the brackets.

* [spawn_item](#spawn-item)
* [spawn_object](#spawn-object)

### Spawn Item
`spawn_item <item id>`

Spawns the specified item at the player's position. For a list of spwnable item ids please see [[Item IDs|Item IDs]]. Not all items are spawnable using the spawn_item command, for things like vehicles and npcs you will need to use spawn_object instead.

### Spawn Object
`spawn_object <object name> [archive path]`

Spawns the specified object at the players position. The object name parameter is the name of the class object you want to spawn, ex: uVehicleOm09. For a list of object names you can use with this command please see [[Object IDs|Object IDs]]. When using an object name from this list you do **not** need to use the archive path parameter.

The archive path parameter is the archive file path for the object. For example, the archive file path for the red car is arc\rom\om\om0009\om0009. This parameter is intended to be used for objects **not** listed in the link above and is needed to spawn objects that are not loaded in the current area. Spawning an object that has not been loaded can cause the game to crash.

Any object that inherits uSnatcherModel can be spawned using this command.