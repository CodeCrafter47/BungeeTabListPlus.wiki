#### Installing the plugin
* stop bungeecord
* download BungeeTabListPlus.jar from [http://www.spigotmc.org/resources/bungeetablistplus.313/](http://www.spigotmc.org/resources/bungeetablistplus.313/)
* drag'n drop BungeeTabListPlus.jar into bungee's plugins folder
* download Yamler from [http://www.spigotmc.org/resources/yamler.315/](http://www.spigotmc.org/resources/yamler.315/)
* drag'n drop Yamler into bungee's plugins folder
* start bungeecord and then stop it again to edit the configuration

#### Editing the configuration
In your plugins folder a new folder has been generated called BungeeTabListPlus. Inside this folder you find a file called config.yml and another folder called tabLists.
If you want you can have a short look into [config.yml](config.yml) now. But the default settings should work fine for the beginning.

#### Changing the way the tablist looks
Now you can look into the _tabLists_ folder. Inside it there is one file called _default.yml_. You should open it now. In this file there is configured how the tablist looks.
```
groupPlayers: SERVER
```
You can set this option either to 'SERVER' or to 'NONE'. Setting it to SERVER will cause the players to be grouped by servers. Setting this to NONE will show also show all players, but unordered.
_______________________
```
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
- '{fillplayers}'
- '[ALIGN BOTTOM]&3------------'
- '&3------------'
- '&3------------'
- '&3and some'
- '&3other text'
- '&3here'
```
This is the layout of the tablist. As you can see, you can use color codes with the &-char. You can find more information about color codes at [http://minecraft.gamepedia.com/Formatting_codes](http://minecraft.gamepedia.com/Formatting_codes). 

This is made for a tablist with 60 slots, resulting in having three columns. As there are 3 columns the first string will be shown left at the first row, the second string center at the first row and the third string right at the first row. The fourth string will be shown left at the second row and so on. 

`{player}` is a variable which will be replaced by the displayname of the player which sees the tablist. You can find more variables [here](variables)

`{fillplayers}` marks the point where the players will be put in. What actually will be put in depends on your settings in `groupPlayers`.

`[ALIGN BOTTOM]` marks that all following strings will be shown at the bottom of the tablist. If you don't like any custom content to be shown at the bottom, you can simply remove the last six strings.

______
**The following is not important if you have set `groupPlayers: NONE`**
```
groupLines:
- '[ALIGN LEFT]&c>>> {server}({server_player_count}):'
- ' '
- ' '
- '{fillplayers}'
```
If you have set `groupPlayers: SERVER` these lines will be inserted at the place of `{fillplayers}`. These lines will be shown one time for every server you have. `[ALIGN LEFT]` marks that the first string will always be in the left column. There are two variables in there: `{server}` will be replaced with the name of the server, `{server_player_count}` will be replaced with the number of players on that server. Here `{fillplayers}` will fill in a list of all players on that server.
________________________