#### One column per server

![bild](https://www.spigotmc.org/attachments/2014-05-09_13-32-46-png.3027/)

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

####Gray out players on other servers

*tab_size = 60*

![bild](http://pictures.codecrafter47.dyndns.eu/pictures/sameserver.png)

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

# Defines to which players this tabList applies
# No effect in the default tabList
# possible values:
# 'Player:<Name>' for specific Player
# 'Players:<player1>,<player2>' for multiple Players
# 'Server:<Server>' for all Players on that Server
# 'Servers:<server1>,<server2>' for all Players which are on These Servers
# 'group:<group>' for all players within that permission group
# 'groups:<group1>,<group2>' same with multiple groups
# '1.7' for all players with client version 1.7 or below
# '1.8' for all players with client version 1.8 or above
# 'all' for all players
showTo: all
# This text will be shown above the tablist
header: '&bWelcome &6{player}'
# This text will be shown below the tablist
footer: '&4play.minecraft.example.com'
# whether to shown header/footer or not. You should set this to false if you wan to use a bukkit/spigot side plugin for that.
shownFooterHeader: true
# The skin shown for non-players
# leave empty for default skins
defaultSkin: MHF_Question
# ping value tu use for non-player slots, 
# used if no other value is specified using [PING=?]
defaultPing: 0
# if true player skin is shown beneath name, otherwise default skin
showCorrectPlayerSkins: true
# how Players should be grouped
# You can use 'SERVER' or 'NONE'
groupPlayers: NONE
# Whether to Show Groups with no Players
# not effective if groupPlayers=NONE
showEmptyGroups: false
# If enabled slots are filled top-to-bottom instead of left-to-right
verticalMode: false
# This is how a group looks in the tabList
# Use {fillplayers} at the point where you
# wish the players to be listet
# not effective if groupPlayers=NONE
# You can also use {fillplayers:<group>}
groupLines:
- '[ALIGN LEFT][SKIN=MHF_ArrowRight]&9&l>&9 {server}({server_player_count}):'
- '{fillplayers}'
# This allows you to change the way players are listet
# You can also use multiple slots to displaye additional information
playerLines:
- '&7{insertIfServersSame:&f}{rawname}'
# These lines are shown if there's not enough space
# for all players upon the tabList
morePlayersLines:
- '... and {other_count} others'
# And here finally is the tabList
# Use {fillplayers} at the point where
# you want the players to be shown.
# You can also use {fillplayers:<group>} or {fillplayers:<server>}
# Use [ALIGN BOTTOM] to state that the folowing
# lines should be shown at the bottom of the tabList
# You can also use [ALIGN LEFT]
# You can use Variables to display dynamic content
# more information at https://github.com/CodeCrafter47/BungeeTabListPlus/wiki
tabList:
- '&2>>>>>>>>>>>>'
- '&aWelcome'
- '&2<<<<<<<<<<<<'
- '&2>>>>>>>>>>>>'
- '&a{player}'
- '&2<<<<<<<<<<<<'
- ' '
- ' '
- ' '
- '{fillplayers}'
- '[ALIGN BOTTOM]&2============'
- '&2============'
- '&2============'
- '&2Time: &a{time}'
- '&2Players: &a{players}'
- '&2Balance: &a{balance}'
```

####Example for using verticalMode

*tab_size = 80*

![bild](http://pictures.codecrafter47.dyndns.eu/pictures/columns.png)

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

# Defines to which players this tabList applies
# No effect in the default tabList
# possible values:
# 'Player:<Name>' for specific Player
# 'Players:<player1>,<player2>' for multiple Players
# 'Server:<Server>' for all Players on that Server
# 'Servers:<server1>,<server2>' for all Players which are on These Servers
# 'group:<group>' for all players within that permission group
# 'groups:<group1>,<group2>' same with multiple groups
# '1.7' for all players with client version 1.7 or below
# '1.8' for all players with client version 1.8 or above
# 'all' for all players
showTo: all
# This text will be shown above the tablist
header: '&bWelcome &6{player}'
# This text will be shown below the tablist
footer: '&4play.minecraft.example.com'
# whether to shown header/footer or not. You should set this to false if you wan to use a bukkit/spigot side plugin for that.
shownFooterHeader: true
# The skin shown for non-players
# leave empty for default skins
defaultSkin: MHF_Question
# ping value tu use for non-player slots, 
# used if no other value is specified using [PING=?]
defaultPing: 0
# if true player skin is shown beneath name, otherwise default skin
showCorrectPlayerSkins: true
# how Players should be grouped
# You can use 'SERVER' or 'NONE'
groupPlayers: NONE
# Whether to Show Groups with no Players
# not effective if groupPlayers=NONE
showEmptyGroups: false
# If enabled slots are filled top-to-bottom instead of left-to-right
verticalMode: true
# This is how a group looks in the tabList
# Use {fillplayers} at the point where you
# wish the players to be listet
# not effective if groupPlayers=NONE
# You can also use {fillplayers:<group>}
groupLines:
- '[ALIGN LEFT][SKIN=MHF_ArrowRight]&9&l>&9 {server}({server_player_count}):'
- '{fillplayers}'
# This allows you to change the way players are listet
# You can also use multiple slots to displaye additional information
playerLines:
- '{tabName}'
# These lines are shown if there's not enough space
# for all players upon the tabList
morePlayersLines:
- '... and {other_count} others'
# And here finally is the tabList
# Use {fillplayers} at the point where
# you want the players to be shown.
# You can also use {fillplayers:<group>} or {fillplayers:<server>}
# Use [ALIGN BOTTOM] to state that the folowing
# lines should be shown at the bottom of the tabList
# You can also use [ALIGN LEFT]
# You can use Variables to display dynamic content
# more information at https://github.com/CodeCrafter47/BungeeTabListPlus/wiki
tabList:
- '&lPlayer Info'
- ''
- '[SKIN=LordBart2000]&6&lCurrent Ping'
- '[SKIN=LordBart2000]&b{ping}ms'
- ' '
- '&6&lBalance'
- '&b{balance} {currency}'
- ' '
- '&6&lDate'
- '&b{month}/{day}/{year}'
- ' '
- '[SKIN=Olaf_C][ROW=18]&6&lServer Time'
- '[SKIN=Olaf_C]&b{hours}:{minute}'
- '[ROW=0]&2&l&nLobby'
- '[MAXPLAYERS=19]{fillplayers:spawn}'
- '[ROW=0]&b&l&nSurvival'
- '[MAXPLAYERS=19]{fillplayers:survival}'
- '[ROW=0]&c&l&nCreative'
- '[MAXPLAYERS=9]{fillplayers:creative}'
- '[ROW=10]&c&l&nMinigames'
- '[MAXPLAYERS=9]{fillplayers:uhc}'
```