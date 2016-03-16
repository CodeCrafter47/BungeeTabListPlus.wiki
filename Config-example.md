#### Default config

![](http://pictures.codecrafter47.dyndns.eu/pictures/2016-02-16_16.02.28.png)

```
showTo: all

priority: 1

header:
- '&cWelcome &f{player}'
- '&eW&celcome &f{player}'
- '&eWe&clcome &f{player}'
- '&eWel&ccome &f{player}'
- '&eWelc&come &f{player}'
- '&eWelco&cme &f{player}'
- '&eWelcom&ce &f{player}'
- '&eWelcome &f{player}'
- '&cW&eelcome &f{player}'
- '&cWe&elcome &f{player}'
- '&cWel&ecome &f{player}'
- '&cWelc&eome &f{player}'
- '&cWelco&eme &f{player}'
- '&cWelcom&ee &f{player}'
- '&cWelcome &f{player}'

headerAnimationUpdateInterval: 0.2

footer:
- '&f&oPowered by BungeeTabListPlus'

# The plugin will ignore this option in our case as there is only one line of text in the footer
footerAnimationUpdateInterval: 0.5

shownFooterHeader: true

defaultSkin: colors/dark_gray.png

defaultPing: 1000

autoShrinkTabList: false

tab_size: 60

groupPlayers: SERVER

# You can set this to true to make empty servers appear in the tab list
# Setting this to false prevents empty servers from appearing in the tab list
showEmptyGroups: true

verticalMode: false

groupLines:
- '[ALIGN LEFT][SKIN=colors/yellow.png]&e&n{server}&f&o ({server_player_count}):'
- '{fillplayers}'
- '[ALIGN LEFT][PING=1000]'

playerLines:
- '{tabName}'

morePlayersLines:
- '[SKIN=colors/gray.png][PING=0]&7... and &e{other_count} &7others'

tabList:
- '[SKIN=default/server.png][PING=0]&cServer: &6{server}'
- '[SKIN=default/rank.png][PING=0]&cRank: &6{group}'
- '[SKIN=default/ping.png][PING=0]&cPing: &6{ping}ms'
- '[PING=1000]'
- '[PING=1000]'
- '[PING=1000]'
- '{fillplayers}'
- '[ALIGN BOTTOM][SKIN=colors/gold.png][PING=0]&6=============='
- '[SKIN=colors/gold.png][PING=0]&6=============='
- '[SKIN=colors/gold.png][PING=0]&6=============='
- '[SKIN=default/clock.png][PING=0]&cTime: &6{time}'
- '[SKIN=default/players.png][PING=0]&cPlayers: &6{players}'
- '[SKIN=default/balance.png][PING=0]&cBalance: &6{balance}'

```

#### One column per server

![](http://pictures.codecrafter47.dyndns.eu/pictures/2016-03-15_17.39.03.png)

```
showTo: all

priority: 1

# don't show tab list header / footer
shownFooterHeader: false

defaultSkin: colors/dark_gray.png

defaultPing: 1000

autoShrinkTabList: false

tab_size: 60

groupPlayers: NONE

verticalMode: false

# Here's the place to add prefixes
playerLines:
- '{player}'

morePlayersLines:
- '... and {other_count} others'

tabList:
- '[SKIN=colors/green.png]&a>>>>>>>>>>>>'
- '[SKIN=colors/green.png]&aWelcome'
- '[SKIN=colors/green.png]&a<<<<<<<<<<<<'
- '[SKIN=colors/green.png]&a>>>>>>>>>>>>'
- '[SKIN=colors/green.png]&a{player}'
- '[SKIN=colors/green.png]&a<<<<<<<<<<<<'
- ' '
- ' '
- ' '
- '[SKIN=colors/dark_green.png]&2&llobby'
- '[SKIN=colors/dark_aqua.png]&3&lsurvival'
- '[SKIN=colors/dark_red.png]&4&lcreative'
- '[COLUMN=0]&2{fillplayers:lobby}'
- '[COLUMN=1]&3{fillplayers:survival}'
- '[COLUMN=2]&4{fillplayers:creative}'
- '[SKIN=colors/dark_aqua.png][ALIGN BOTTOM]&3------------'
- '[SKIN=colors/dark_aqua.png]&3------------'
- '[SKIN=colors/dark_aqua.png]&3------------'
- '[SKIN=colors/dark_aqua.png]&3and some'
- '[SKIN=colors/dark_aqua.png]&3other text'
- '[SKIN=colors/dark_aqua.png]&3here'
```

#### Two columns lobby server, one column survival server

Nearly same as above, only difference is, this uses two columns for the lobby server

![](http://pictures.codecrafter47.dyndns.eu/pictures/2016-03-15_17.53.47.png)

```
showTo: all

priority: 1

shownFooterHeader: false

defaultSkin: colors/dark_gray.png

defaultPing: 1000

autoShrinkTabList: false

tab_size: 80

groupPlayers: NONE

verticalMode: false

playerLines:
- '{player}'

morePlayersLines:
- '... and {other_count} others'

tabList:
- '[SKIN=colors/green.png]&a>>>>>>>>>>>>'
- '[SKIN=colors/green.png]&aWelcome'
- '[SKIN=colors/green.png]&a{player}'
- '[SKIN=colors/green.png]&a<<<<<<<<<<<<'
- ' '
- ' '
- ' '
- ' '
- '[SKIN=colors/dark_green.png]&2&llobby'
- '[SKIN=colors/dark_green.png]&2&llobby'
- '[SKIN=colors/dark_aqua.png]&3&lsurvival'
- '[SKIN=colors/dark_red.png]&4&lcreative'
- '[COLUMN=0]&2{fillplayers:spawn}'
- '[COLUMN=1]&2{fillplayers:spawn}'
- '[COLUMN=2]&3{fillplayers:survival}'
- '[COLUMN=3]&4{fillplayers:creative}'
- '[SKIN=colors/dark_aqua.png][ALIGN BOTTOM]&3------------'
- '[SKIN=colors/dark_aqua.png]&3------------'
- '[SKIN=colors/dark_aqua.png]&3------------'
- '[SKIN=colors/dark_aqua.png]&3------------'
- '[SKIN=colors/dark_aqua.png]&3Time: &r{time}'
- '[SKIN=colors/dark_aqua.png]&3Balamce: &r{balance}$'
- '[SKIN=colors/dark_aqua.png]&3Rank: &r{group}'
- '[SKIN=colors/dark_aqua.png]&3Health: &r{health}'
```

#### group players by server for tab_size = 80

![](http://pictures.codecrafter47.dyndns.eu/pictures/default.png)

```
showTo: all

priority: 1

header: '&bWelcome &6{player}'

footer: '&4play.minecraft.example.com'

shownFooterHeader: true

groupPlayers: SERVER

showEmptyGroups: false

defaultSkin: 'MHF_ArrowRight'

defaultPing: 1000

autoShrinkTabList: false

groupLines:
- '[ALIGN LEFT]&9&l>&9 {server}({server_player_count}):'
- '{fillplayers}'

playerLines:
- '{tabName}'

tab_size: 80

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
```

#### Global tab list, dynamic size

![](http://pictures.codecrafter47.dyndns.eu/pictures/2016-03-15_18.03.09.png)

```
showTo: all

priority: 1

header:
- '&cWelcome &f{player}'
- '&eW&celcome &f{player}'
- '&eWe&clcome &f{player}'
- '&eWel&ccome &f{player}'
- '&eWelc&come &f{player}'
- '&eWelco&cme &f{player}'
- '&eWelcom&ce &f{player}'
- '&eWelcome &f{player}'
- '&cW&eelcome &f{player}'
- '&cWe&elcome &f{player}'
- '&cWel&ecome &f{player}'
- '&cWelc&eome &f{player}'
- '&cWelco&eme &f{player}'
- '&cWelcom&ee &f{player}'
- '&cWelcome &f{player}'

headerAnimationUpdateInterval: 0.2

footer:
- '&f&oPowered by BungeeTabListPlus'

footerAnimationUpdateInterval: 0.5

shownFooterHeader: true

autoShrinkTabList: true

groupPlayers: NONE

verticalMode: false

playerLines:
- '{prefix}{insertIfServersDifferent:&7}{rawname}'

morePlayersLines:
- '[SKIN=colors/gray.png][PING=0]&7... and &e{other_count} &7others'

tabList:
- '[SORT=playerServerFirst,serveralphabetically,rank,alphabetically]{fillplayers}'
```

#### Example for using verticalMode

![](http://pictures.codecrafter47.dyndns.eu/pictures/columns.png)

```
showTo: all

header: '&bWelcome &6{player}'

footer: '&4play.minecraft.example.com'

shownFooterHeader: true

defaultSkin: MHF_Question

defaultPing: 0

groupPlayers: NONE

verticalMode: true

tab_size: 80

playerLines:
- '{tabName}'

morePlayersLines:
- '... and {other_count} others'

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

#### Using multiple slots per player

![](http://pictures.codecrafter47.dyndns.eu/pictures/2016-03-15_18.18.03.png)

```
showTo: all

priority: 1

header:
- '&cWelcome &f{player}'
- '&eW&celcome &f{player}'
- '&eWe&clcome &f{player}'
- '&eWel&ccome &f{player}'
- '&eWelc&come &f{player}'
- '&eWelco&cme &f{player}'
- '&eWelcom&ce &f{player}'
- '&eWelcome &f{player}'
- '&cW&eelcome &f{player}'
- '&cWe&elcome &f{player}'
- '&cWel&ecome &f{player}'
- '&cWelc&eome &f{player}'
- '&cWelco&eme &f{player}'
- '&cWelcom&ee &f{player}'
- '&cWelcome &f{player}'

headerAnimationUpdateInterval: 0.2

footer:
- '&f&oPowered by BungeeTabListPlus'

footerAnimationUpdateInterval: 0.5

shownFooterHeader: true

defaultSkin: colors/dark_gray.png

defaultPing: 1000

autoShrinkTabList: false

tab_size: 60

groupPlayers: NONE

verticalMode: false

playerLines:
- '{tabName}'
- '{server}'
- '{ping}ms'

morePlayersLines:
- '[SKIN=colors/gray.png][PING=0]&7... and &e{other_count} &7others'

tabList:
- '[SKIN=default/players.png][PING=0]&cName'
- '[SKIN=default/server.png][PING=0]&cServer'
- '[SKIN=default/ping.png][PING=0]&cPing'
- '[SORT=playerServerFirst,serveralphabetically,rank,alphabetically]{fillplayers}'
- '[ALIGN BOTTOM][PING=1000]'
- '[PING=1000]'
- '[PING=1000]'
- '[SKIN=default/clock.png][PING=0]&cTime: &6{time}'
- '[SKIN=default/players.png][PING=0]&cPlayers: &6{players}'
- '[SKIN=colors/gold.png][PING=0]&cMC-Version: &6{clientVersion}'
```