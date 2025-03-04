## /ui \<player\> open \<ui\>
Opens the specified ui for that player.

## /ui \<player\> open \<ui\> \<data\>
Opens the specified ui for that player with additional data, if the ui is saveable, the data argument is ignored and the stored data are used instead. The data are specified in the nbt format, valid keys are:
- ```Items``` list of items to be placed in the ```storage``` slots, stored in the same format as any other minecraft inventory (chest, dropper..). Keep in mind that the specified ```Slot``` does not refer to the position in the ui, but to the position relative of other slots marked as ```storage```.
- ```propeties``` a list of properties to open the ui with, stored as a map with the property name as the key and the property value as the value. A list of all properties and their purpose can be found [here](https://github.com/Patbox/sgui/blob/1.21.4/src/main/java/eu/pb4/sgui/api/ScreenProperty.java). Or you can use the /ui <player> property <property> command which will suggest a list of all properties.

## /ui \<player\> close
Closes the opened ui of the player - only works for uis registered by this mod.

## /ui \<player\> property \<property\> get
Gets the value of the property from the players currently opened ui - only works for uis registered by this mod.
A list of all properties and their purpose can be found [here](https://github.com/Patbox/sgui/blob/1.21.4/src/main/java/eu/pb4/sgui/api/ScreenProperty.java).

## /ui \<player\> property \<property\> set \<value\>
Sets the value of the property for the players currently opened ui - only works for uis registered by this mod.
A list of all properties and their purpose can be found [here](https://github.com/Patbox/sgui/blob/1.21.4/src/main/java/eu/pb4/sgui/api/ScreenProperty.java).