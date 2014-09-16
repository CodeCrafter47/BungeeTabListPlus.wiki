#### One column per server

![bild](http://www.spigotmc.org/attachments/2014-05-09_13-32-46-png.3027/)

*Note: This is for an older version of BungeeTabListPlus. You can still use it but some of the new config entries are missing!*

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

*Note: This is for an older version of BungeeTabListPlus. You can still use it but some of the new config entries are missing!*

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

#### group players by server for tab_size = 80

![bild](http://pictures.codecrafter47.dyndns.eu/pictures/default.png)

```
# 
# This the default TabList
# It is shown to all users which haven't got another TabList
# 
# Create a copy of this File, name it like you wish
# and change the showTo and some other options
# to create another TabList only shown to some users.
# By doing this you can for example create
# a special TabList for VIPs / Admins or
# create a tabList only shown o one server
# You can find more information on the wiki https://github.com/CodeCrafter47/BungeeTabListPlus/wiki
# 

showTo: all
header: '&bWelcome &6{player}'
footer: '&4play.minecraft.example.com'
shownFooterHeader: true
groupPlayers: SERVER
showEmptyGroups: false
groupLines:
- '[ALIGN LEFT]&9&l>&9 {server}({server_player_count}):'
- '{fillplayers}'
playerLines:
- '{tabName}'
morePlayersLines:
- '... and {other_count} others'
tabList:
- '&2>>>>>>>>>>>>'
- '&aWelcome'
- '&a{player}'
- '&2<<<<<<<<<<<<'
- ' '
- '[ALIGN LEFT]{fillplayers}'
- '[ALIGN BOTTOM]&2============'
- '&2============'
- '&2============'
- '&2============'
- '&2Time: &a{time}'
- '&2Players: &a{players}'
- '&2Balance: &a{balance}'
- '.....'
defaultSkin: 'MHF_ArrowRight'
```

#### Just the global tablist

*works for every tab_size*

![bild](http://pictures.codecrafter47.dyndns.eu/pictures/global.png)

```
# 
# This the default TabList
# It is shown to all users which haven't got another TabList
# 
# Create a copy of this File, name it like you wish
# and change the showTo and some other options
# to create another TabList only shown to some users.
# By doing this you can for example create
# a special TabList for VIPs / Admins or
# create a tabList only shown o one server
# You can find more information on the wiki https://github.com/CodeCrafter47/BungeeTabListPlus/wiki
# 

showTo: all
header: '&bWelcome &6{player}'
footer: '&4play.minecraft.example.com'
shownFooterHeader: true
groupPlayers: NONE
showEmptyGroups: false
groupLines:
- '[ALIGN LEFT]&9&l>&9 {server}({server_player_count}):'
- '{fillplayers}'
playerLines:
- '{tabName}'
morePlayersLines:
- '... and {other_count} others'
tabList:
- '{fillplayers}'
defaultSkin: 'MHF_ArrowRight'
```