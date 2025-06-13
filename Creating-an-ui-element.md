They are specified in a datapack at ```data/<namespace>/ui_element/```

# Required fields for all elements.
The only required fields are ```type``` and ```display```. ```type``` type is one of the following:
- ```simple```
- ```toggle``` 
- ```dynamic```

And ```display``` defines how your element is displayed. It can either be ```static``` or ```animated```

## Static display
A static display stack can be defined in three ways

### Specifying an item id
```
"display": "minecraft:diamond"
```

### Specifying a stack
```
"display": {
  "id": "minecraft:diamond",
  "components": [
     //any component can be added here (enchantments, durability, custom texture...)
  ]
}
```
Name and lore should be specified by using the "name" and "lore" fields in the element itself rather than adding them to the stack as components.

### Specifying a head texture id
```
"display": "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvMjEyYjU4Yzg0MWIzOTQ4NjNkYmNjNTRkZTFjMmFkMjY0OGFmOGYwM2U2NDg5ODhjMWY5Y2VmMGJjMjBlZTIzYyJ9fX0="
```
will get displayed as a player head with the provided texture.

## Animated display
Animated display is specified as a map, which containts
- ```stacks``` a list of static displays to cycle between
- ```interval``` the interval between switching a stack (in ticks - 20ticks = 1 second)
- ```random``` optional, default ```false``` - if the items should be cycled randomly or in the order they were specified

# Optional fields for all elements
## ```name``` - default ```null``` (minecrafts name gets used)
A [Personalized text](Common-structures#Personalized-text) which should be displayed as the items name. In the case of an animated display this gets shared across all stacks.

## ```lore``` - default ```[]```
A list of [Personalized text](Common-structures#Personalized-text) which should be displayed as the items name. In the case of an animated display this gets shared across all stacks.

## ```on_click``` - default ```null```
Defines what to do whe a player clicked this element, valid options are:

### Just specifying an [Executable](Common-structures#Executable)
This executable gets executed any time the button is clicked.

### Specifying a ```ClickHandler```
Click handler contains multiple fields
- ```refresh``` (default ```false```) if this element should be refreshed after the executable has finished - keep in mind that if you specify the command ```/execute ... run function <function:id>``` the element will get updated after the command finishes, not after the function finishes.
- Any [ClickType](https://github.com/Patbox/sgui/blob/1.21.4/src/main/java/eu/pb4/sgui/api/ClickType.java) as a key and an [Executable](Common-structures#Executable) as a value to be run only when the specified button was clicked.
- ```default``` (default ```null```) an [Executable](Common-structures#Executable) which should be ran if the clicked button does not have an executable specified.

# Type-specific fields

## Toggle
Toggle is an implementation of a toggle button. The only required field is ```tag``` which is the tag which keeps the state of the button. (the state can be checked/updated with the ```/tag``` command)

Additonal optional fields are:
- ```enabled_display``` allows you to specify an alternative display for when this button is enabled, if not specified the ```display``` field gets used
- ```enabled_name``` allows you to specify an alternative name for when this button is enabled, if not specified the ```name``` field gets used
- ```enabled_lore```allows you to specify an alternative lore for when this button is enabled, if not specified the ```lore``` field gets used
- ```button``` specifies the button which is used to toggle the button, if not specified all clicks toggle the button. Accepted value is any [ClickType](https://github.com/Patbox/sgui/blob/1.21.4/src/main/java/eu/pb4/sgui/api/ClickType.java)

## Dynamic
Dynamic has only one extra field ```alternative_elements```. The field is a map which contains a ```predicate``` or a ```string``` as a key and an ui element as a value. When the element gets updated, all specified alternative elements get checked. The currently displayed element gets replaced with the first element where the player has the tag (if the key was a string) or the player passes the predicate (if the key was a predicate) or the main element if the player does not meet any requirements for the alternatives.