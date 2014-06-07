#### One column per server

![bild](http://www.spigotmc.org/attachments/2014-05-09_13-32-46-png.3027/)

```
showTo: all

groupPlayers: NONE

showEmptyGroups: false

groupLines:
- '[ALIGN LEFT]&c>>> {server}({server_player_count}):'
- ' '
- ' '
- '{fillplayers}'

playerLines:
- '{permprefix}{player}{permsuffix}'

morePlayersLines:
- '... and {other_count} others'

tabList:
- '&a>>>>>>>>>>>>'
- '&aWelcome'
- '&a<<<<<<<<<<<<'
- '&a>>>>>>>>>>>>'
- '&a{player}'
- '&a<<<<<<<<<<<<'
- ' '
- ' '
- ' '
- '&2&llobby'
- '&3&lsurvival'
- '&4&lcreative'
- '[COLUMN=0]&2{fillplayers:lobby}'
- '[COLUMN=1]&3{fillplayers:survival}'
- '[COLUMN=2]&4{fillplayers:creative}'
- '[ALIGN BOTTOM]&3------------'
- '&3------------'
- '&3------------'
- '&3and some'
- '&3other text'
- '&3here'

```

#### Two columns lobby server, one column survival server

Nearly same as above, only difference is, this uses two columns for the lobby server

```
showTo: all

groupPlayers: NONE

showEmptyGroups: false

groupLines:
- '[ALIGN LEFT]&c>>> {server}({server_player_count}):'
- ' '
- ' '
- '{fillplayers}'

playerLines:
- '{permprefix}{player}{permsuffix}'

morePlayersLines:
- '... and {other_count} others'

tabList:
- '&a>>>>>>>>>>>>'
- '&aWelcome'
- '&a<<<<<<<<<<<<'
- '&a>>>>>>>>>>>>'
- '&a{player}'
- '&a<<<<<<<<<<<<'
- ' '
- ' '
- ' '
- '&2&llobby'
- '&2&llobby'
- '&4&lsurvival'
- '[COLUMN=0]&2{fillplayers:lobby}'
- '[COLUMN=1]&2{fillplayers:lobby}'
- '[COLUMN=2]&4{fillplayers:survival}'
- '[ALIGN BOTTOM]&3------------'
- '&3------------'
- '&3------------'
- '&3and some'
- '&3other text'
- '&3here'

```