# Extra placeholders added by this mod
## datapack-uis:attribute \<attribute:id\>
Displays the value of the entity attribute.
```
<gray>Player %player:name% has <red>%datapack-uis:attribute minecraft:max_health%</red> max health.
```

## datapack-uis:score \<scoreboard name\>
Displays the score of the entity for the provided scoreboard.
```
<gray>Player %player:name% has <green>%datapack-uis:score points%</green> points.
```
## datapack-uis:tag \<tag\> \<text\> & datapack-uis:no_tag \<tag\> \<text\>
Displays text based on if the player has or does not have the provided tag, otherwise returns nothing. (tags assigned with the ```/tag``` command)
```
<gray>Player %player:name% is a <bold><yellow>%datapack-uis:tag hider HIDER%</yellow><red>%datapack-uis:no_tag hider SEEKER%</red>.
```
