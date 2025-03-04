They are specified in a datapack at ```data/<namespace>/ui/```
# Required fields for all UIs
 and the only required fields are ```type``` and ```title```. ```type``` is one of the following:
- ```chest```
- ```3x3```
- ```anvil```
- ```beacon```
- ```brewing_stand```
- ```crafting```
- ```enchanting_table```
- ```furnace```
- ```grindstone```
- ```hopper```
- ```loom```
- ```merchant```
- ```smithing```
- ```cartography```
- ```stonecutter```

And ```title``` is the title of your menu which is a [Personalized text](Common-structures#Personalized-text).
A simple menu can be created by specifying
```
{
  "type":"3x3",
  "title": "Example menu"
}
```
If this file was placed in ```data/ui_example/ui/3x3.json``` it can be opened with ```/ui @s open ui_example:3x3```

# Optional fields for all UIs

## ```elements``` - default: ```{}```
A map with the slot id as a string as a key and an element id as a value - defaults to an empty map.
```
"elements": {
  "4": "ui_example:simple"
}
```
will place the element with id ```ui_example:simple``` in the 4th slot of the ui

## ```lock_player_inventory``` - default: ```true```
If the player should be prevented from moving items in their inventory.

## ```storage``` - default ```false```
Defines which slots are considered storage, valid options are
```
"storage": false
```
No slots are considered storage and player cannot insert or take items.
```
"storage": true
```
All slots are considered storage and player can take and insert items into all slots.
```
"storage": [0, 1, 2]
```
Only the slots specified in the list are considered storage.
```
"storage": {
  "slots": [0, 1, 2],
  "invert_selection": true
}
```
All slots except the specified are considered storage, if ```invert_selection``` is set to ```false```, it behaves exactly as the previous example

## ```save``` - default ```false```
Defines if and where the contents of the ui should get stored, valid options are
```
"save": false
```
The state of the ui does not get saved.
```
"save": true
```
The content and properties of the ui gets saved to the command storage ```datapack-uis:<player uuid>``` with path as the uis identifier any time an item in the uis storage gets changed and when it closes.
```
"save": {
  "storage_id": "example:custom_storage",
  "path": "ui_state",
  "store_on_update": true
}
```
- ```storage_id``` defines the storage where the ui gets saved
- ```path``` defines a path in the storage where the ui gets saved, path separator is - ```.``` - defaults to ```""```.
- ```store_on_update``` if ```true```, the ui gets saved any time an item in it gets updated, if ```false```, the ui gets saved only after the player closes it - defaults to ```true```.

## ```include_player_inventory``` - default: ```false```
If the players inventory is considered as a part of the ui which can contain elements.

## ```on_close``` - default ```null```
An [Executable](Common-structures#Executable) which runs after the player closes the ui, if the executable is specified as a function the data of the ui (if any) are sent as an argument to that function with keys ```properties``` which is a map containing the properties of the ui and ```Items``` which are the items stored in the slots marked as ```storage```

# UI-specific functions

## ```chest```
Chest has two additional fields
### ```rows``` - required
A required field which takes a number from 1 to 6 and defines how many rows the chest should have.
### ```fill_element``` - default ```null```
Defines a filler element which gets inserted into all empty slots.

## ```merchant```
Has an additional required field ```trades``` which contains a list of trades in the standard minecraft format. If the ui is saveable the progress of the trades gets saved. If the ui is not saveable, the trades can be passed in as an argument to the ui open command.

## ```anvil```
While anvil does not have any fields for its config, when opening the ui with additional data or when the ```on_close``` executable is ran, the data will contain an additonal field called ```input``` which contains the text the player has written into the anvil ui.
