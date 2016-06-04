There is a folder called `tabLists` and in this folder is one file called default.yml which contains the tablist layout. Seeing this you might wonder why there's a folder if there's only one file in it. This is because you can have multiple tab lists. A second tablist is created by making a copy of default.yml and giving it another name (which has to end with `.yml`). After creating a new file you should edit it. Especially important is to change `showTo` which defines who will see a specific tablist.

#### Explanation of configuration entries

* `showTo: 'all'`

  This defines who will see the tablist. In `default.yml` this is `all` and you shouldn't change it. If you've created a copy of default.yml you should change this. Possible values are:

  Value | Description
  ------|-------------
  `all` | All players will see this tab list
  `player:<name>` | Only one player will see this tab list. You have to replace `<name>` by the name of the player. Example: `showTo: 'player:CodeCrafter47'`. You can also use an uuid (with dashes) instead of the name.
  `players:<name1>,<name2>` | shows a tablist to some players. You can have as many as you want, separate their names by comma.
  `server:<name>` | All players on one specific server will see that tablist. Replace <name> by the name of the server
  `servers:<name1>,<name2>` | same as above but allows for 2 or more servers
  `group:<name>` | All players in a specific permission group will see this tablist. Replace <name> by the name of the group
  `groups:<name1>,<name2>,<name3>` | same as above but allows to have 2 or more groups seeing that tablist
  `1.7` | All players with 1.7 or older clients
  `1.8` | All players with 1.8 or newer clients

* `priority: 1`
  If after checking the `showTo` line multiple tab lists still apply to the player the plugin chooses the one with the highest priority.

* 
  ```
  header:
  - ''
  - '&bW'
  - '&bWe'
  - '&bWel'
  - '&bWelc'
  - '&bWelco'
  - '&bWelcom'
  - '&bWelcome'
  - '&bWelcome'
  - '&bWelcome'
  - '&bWelcome'
  - ''
  - '&6{player}'
  - '&6{player}'
  - '&6{player}'
  - '&6{player}'
  - '&6{player}'
  - '&6{player}'
  - '&6{player}'
  - '&6{player}'
  ```

  Text to show above the tablist. This requires client version 1.8 or higher.

  Multiple lines create an animation. The speed of the animation is configured right below.

* `headerAnimationUpdateInterval: 0.25`

  The interval in seconds after which the header animation is updated.

* 
  ```
  footer:
  - "&eWebsite: &4www.example.com\n&eTeamspeak: &4ts3.example.com"
  ```

  Text to show below the tablist. This requires client version 1.8 or higher.

  Multiple lines create an animation. The speed of the animation is configured right below.

* `footerAnimationUpdateInterval: 0.5`

  The interval in seconds after which the footer animation is updated.

* `shownFooterHeader: true`

  You can use this to disable header/footer if you're using a Bukkit side plugin for that.

* `defaultSkin: MHF_Question`

  Heads in the tab list are a feature which has been added in minecraft version 1.8. You won't see them using older clients.

  You can also set this to the name of a 8x8 pixel .png file you saved in the heads folder, e.g. `colors/blue.png`

  This is the skin used for all heads which don't belong to a player and don't have been set to a other skin(see below). This has to be a valid player name or UUID(faster). You can set this to a name which doesn't belong to player to save bandwidth/ see random skins. See <http://www.reddit.com/r/MinecraftHeads/comments/1m1s0g/official_heads_made_by_mojang_marc/> for cool skins/heads.

* `defaultPing: 0`

  Ping value to use for non player slots which have no other value specified using `[PING=?]`.

* `autoShrinkTabList: false`

  ** This only works for 1.8 or newer clients **

  When enabled the tablist will adjust it's size to the number of players online/ slots used, instead of using the static tab_size set in bungee's config.yml.

  Note that this will mess up the formatting of the tab list and tags like `[ALIGN LEFT]` or `[COLUMN=?]` won't work.

* `tab_size: 60`

  Size of the tab list.

  Possible values:

  tab_size | columns | rows
  ---------|---------|-----
  20 | 1 | 20
  30 | 2 | 15
  40 | 2 | 20
  60 | 3 | 20
  80 | 4 | 20

  __Important:__ If you have 1.7 or older clients this should match the tab_size configured in BungeeCords config.yml. See [Howto: change the number of slots in the tablist](https://github.com/CodeCrafter47/BungeeTabListPlus/wiki/Howto:-change-the-number-of-slots-in-the-tablist) for more information on how to change the size of the tab list.

* `groupPlayers: SERVER`

  possible values: `SERVER` or `NONE`

  defines whether all players should be listed at ones or whether they should be grouped by server.

  If SERVER is chosen, for each server a copy of `groupLines` will be inserted at the place of `{fillplayers}` in the tabList

* `showEmptyGroups: false`

  This is only effective if `groupPlayers` is set to `SERVER`.

  If this is set to false empty servers won't show up in the tablist. If set to true empty servers will also be seen in the tablist.

* `verticalMode: false`

  Setting this to true will cause the tablist to be filled top-to-bottom first. This allows for awesome new designs.

* 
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

* 
  ```
  playerLines:
  - '{permprefix}{player}{permsuffix}'
  ```

  This allows you to change the way players are listed. These lines will be filled in ones for every player.

* 
  ```
  morePlayersLines:
  - '... and {other_count} others'
  ```

  These lines happen to be used if there isn't enough space for all players an some (`{other_count}`) have to be left out. if you don't want to use those set it to
  ```
  morePlayersLines: []
  ```

* 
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

#### Filling in players

There are many ways players can be filled in:

| | description |
|----------------|--------------------|
| `{fillplayers}` | In groupLines: fills in all players on the respective server;</br>In the tabList- section: when groupPlayers is none, it will fill in all players, when groupPlayers is SERVER it will fill in the groupLines one time for each server you have (servers with the same alias name are treated as one single server) |
| `{fillplayers:<group>}` | `<group>` has to be replaced by the name of one permission group; fills in all players which have that permission group as main group; when user in groupLines it will fill in all players which have that group and are on the respective server |
`{fillplayers:<group1>,<group2>}` | same as above, but fills in all players which are either in group1 or in group2
`{fillplayers:<group>,<server>}` | fills in all players which are in `<group>` and on `<server>`. Should not be used in groupLines
`{fillplayers:<server>}` | `<server>` has to be replaced by the name of one of your servers; fills in all players which are on that server; Should not be used in groupLines; Instead of simply naming a server you can also use `server#world` which will only fill in players which are on the given server and in the given world
`{fillplayers:<server1>,<server2>}` | `<server1>` and `<server2>` should be replaced by the names of two of your servers. Will fill in all players which are either on server1 or on server2; Should not be used in groupLines; Instead of simply naming a server you can also use `server#world` which will only fill in players which are on the given server and in the given world
`{fillplayers:currentserver}` | will fill in all players which are on the same server as the viewer; should not be used in groupLines
`{fillbukkitplayers}` | will fill in the list of players retrieved from the bukkit/spigot server the viewer is on. This way it allows to use bukkit-side tabcolor plugins. **Note:** this can not be used in groupLines

By writing `[MAXPLAYERS=11]` at the before {fillplayers} you can limit the maximum number of players that is shown.

You can use `[MINSLOTS=X]` in front of {fillplayers} to make the plugin add empty slots after the players until the players and the empty slots fill at least `X` slots.

#### Sorting players

Per default the players will be filled in, in a more or less random order. But you can change this, so that for example player with higher ranks will be filled in first, or so that players will be ordered alphabetically.

To do so you have to add `[SORT=<rule>]` before `{fillplayers}`. You have to replace `<rule>` by one of the following rules:

Rule | Description
------|-----------
`adminFirst` | will fill in players with higher ranks first
`adminLast` | use this in case the above sorts the players the wrong way
`youFirst` | will fill in the player that views the tablist first
`alphabetically` | will fill in the players in an alphabetic order
`teamfirst` | players which are in the same team as the player who sees the tablist appear at the top
`teams` | players by teams alphabetically
`factionfirst` | players which are in the same faction as the player who sees the tablist appear at the top
`factions` | players by faction alphabetically
`worldName` | players by the name of the world they are playing on alphabetically
`playerWorldFirst` | players which are in the same world as the player who sees the tablist appear at the top
`serverAlphabetically` | players by the name of the server they are playing on alphabetically
`playerServerFirst` | players which are in the same server as the player who sees the tablist appear at the top
`AFKLast` | players which are afk appear at the end

You can combine multiple sorting rules by comma-separating them: `[SORT=adminFirst,youFirst]` will attempt to order player by rank first, but if two players have the same rank the second rule is used: So if two players have same rank but one of them is the viewer of the tablist so the viewer will see himself being filled in before the other player. Actually both players see a tablist where the players are ordered differently.

#### Alignment of slots

By using alignment tags you can force some slots to allways be in the same column. You put these at the beginning of one slot.

Alignment tag | Description
-----------|-------------
`[ALIGN LEFT]` | will force this slot to be in the left column. When used to `{fillplayers}` the first player will be in the left column, the other players follow left-to-right, up-to-down
`[ALIGN RIGHT]` | will force this slot to be in the right column. When used to `{fillplayers}` the same as above applies
`[COLUMN=?]` | replace `?` with a number. **Important:** 0 is the left column! will force a slot to allways be in the specified column. when used to `{fillplayers}` the first player will be put in that column and the other players follow below it. So all players will be in the same column.
`[ROW=?]` | if verticalMode is set to true you can't use any of the above alignment tags. Instead you have to use this. 0 is the topmost slot, 1 is the one below, ....

#### Setting the ping of a slot

You can manually set a slot to have a specific ping (does not work for player slots). To do so add `[PING=?]` at the beginning of the slot. `?` has to be replaced by a number representing the ping in milliseconds. '-1' is no connection and 0 to 149 is full connection.

#### Changing the head/skin of a slot

You change the head beneath the text of a slot manually by adding `[SKIN=Herobrine]` at the beginning of the slot. You can use any valid username or UUID. UUIDs are faster. See <http://www.reddit.com/r/MinecraftHeads/comments/1m1s0g/official_heads_made_by_mojang_marc/> for cool skins/heads.

You can also use custom images. To use a custom image place an 8x8 pixel .png file in the heads folder. Then use `[SKIN=myImage.png]`