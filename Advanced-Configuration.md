There is a folder called `tabLists` and in this folder is one file called default.yml which contains the tablist layout. Seeing this you might wonder why there's a folder if there's only one file in it. This is because you can have multiple tablists. A second tablist is created by making a copy of default.yml and giving it another name (which has to end with `.yml`). After creating a new file you should edit it. Especially important is to change `showTo` which defines who will see a specific tablist.

####Explanation of configuration entries

* `showTo: 'all'`

This defines who will see the tablist. In `default.yml` this is `all` and you shouldn't change it. If you've created a copy of default.yml you should change this. Possible values are:

value | description
------|-------------
`player:<name>` | Only one player will see this tablist. You have to replace `<name>` by the name of the player. Example: `showTo: 'player:CodeCrafter47'`
`players:<name1>,<name2>` | shows a tablist to some players. You can have as many as you want, separate their names by comma.
`server:<name>` | All players on one specific server will see that tablist. Replace <name> by the name of the server
`servers:<name1>,<name2>` | same as above but allows for 2 or more servers
`group:<name>` | All players in a specific permission group will see this tablist. Replace <name> by the name of the group
`group:<name1>,<name2>,<name3>` | same as above but allows to have 2 or more groups seeing that tablist

* `groupPlayers: SERVER`

possible values: `SERVER` or `NONE`

defines whether all players should be listed at ones or whether they should be grouped by server.
If SERVER is chosen, for each server a copy of groupLines will be inserted at the place of {fillplayers} in the tabList

* `showEmptyGroups: false`

This is only effective if `groupPlayers` is set to `SERVER`.

If this is set to false empty servers won't show up in the tablist. If set to true empty servers will also be seen in the tablist.

* **groupLines**

```
groupLines:
- '[ALIGN LEFT]&c>>> {server}({server_player_count}):'
- ' '
- ' '
- '{fillplayers}'
```

This is only effective if `groupPlayers` is set to `SERVER`.

`{fillplayers}` will be replaced with the list of all players on that server here.

These lines will be inserted ones for every server at the position of `{fillplayers}` in `tabList`.

* **playerLines**

```
playerLines:
- '{permprefix}{player}{permsuffix}'
```
at the place of `{fillplayers}` these lines will be filled in ones for every player.

* **morePlayersLines**

```
morePlayersLines:
- '... and {other_count} others'
```

These lines happen to be used if there isn't enough space for all players an some (`{other_count}`) have to be left out. if you dont want to use those set it to
```
morePlayersLines: []
```

* **tabList**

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
This is the main layout of a tablist. 

`{fillplayers}` is the point where the players will be filled in (depending on the setting of `groupLines`). You don't have to use `{fillplayers}` at all, or you can use it multiple times. You think it doesn't make sense filling in the same players twice? Well thats right but you can use `{fillplayers:<server>}` were you replace <server> by the name of one of your servers (e.g. `{fillplayers:lobby}`) and it will fill in all players which are on that server (this is independent of the setting of `groupPlayers`).
There is also `{fillplayers:<group>}` which does fill in all players from a specific permission group.

`[ALIGN BOTTOM]` tells BungeeTabListPlus that this slot and all following should be at the bottom of the tablist. You can leave this it you don't want anything to be displayed at the bottom of the tablist. This should only be there once.