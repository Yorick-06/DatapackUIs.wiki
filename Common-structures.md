This page features data structures which are used in many places to avoid unnecessary repetition

# Personalized text
A player-aware text, it can be specified either as a string which supports placeholders and both QuickText and Simplified Text Format or as minecrafts text.
```
"<red>This is an example text shown to %player:name%"
```
or
```
[
  {
    "text": "This is an example text shown to ",
    "color": "red"
  },
  {
    "selector": "@p",
    "color": "red"
  }
]
```

# Executable
An executable is specified as a string which either represents a command or a function. If it starts with a ```/``` it is considered a command, if it does not it is considered a function.
```
"/give @s minecraft:diamond 1"
```
which just executes the command or
```
"ui_example:give_diamond"
```
which executes the function with the id ```ui_example:give_diamond```