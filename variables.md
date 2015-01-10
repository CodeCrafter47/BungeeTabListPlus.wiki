BungeeTabListPlus has many variables to provide dynamic content for the tablist. In general there are three types of variables: player-bound, server-bound and independent variables.
#####player-bound variables:
These are replaced for the viewing player in most cases, only exception is `playerLines` where these variables are replaced for the respective player

variable | description
---------|------------
`{name}`,`{player}` | the display-name of the player. It uses the one from bukkit/vault if available, otherwise it uses the one from bungee.
`{rawname}` | the real username of the player (bypasses nickname plugins)
`{tabName}` | the playerListName from bukkit/vault
`{prefix}` | will be replaced by the prefix from the config, from bungeeperms or from bukkit/vault. The plugin looks for a prefix in all three locations in this order and uses the first prefix it finds. You can change the behaviour in [config.yml](config.yml)
`{prefixColor}` | will be replaced by the two first characters of the prefix assuming this is a colour code.
`{suffix}` | will be replaced by the suffix from bungeeperm, or from bukkit/vault. The plugin looks for a suffix in those two locations in this order and uses the first suffix it finds. You can change the behaviour in [config.yml](config.yml)
`{displayprefix}` | will be replaced by the displayprefix from bungeeperms ,if available, otherwise with an empty string
`{ping}` | the ping of the player (in milliseconds)
`{group}` | permission group of the user. If a player has multiple groups this will be replaced with his main-group
`{UUID}`, `{uuid}` | the UUID of a player
`{health}` | health of a player
`{world}` | name of the world the player is in
`{level}` | exp level
`{balance}` | money a player has (taken from vault)
`{factionsWhere}` | name of the faction that has claimed the territory the player is in
`{factionName}` | name of the faction the player is in
`{factionMembersOnline}` | number of faction members online
`{currency}` | currency name singular
`{currencyPl}` | currency name plural
`{playerPoints}` | playerpoints support
`{insertIfGamemode3:&7}` | inserts the given string if the player is in suspector mode
`{insertIfHidden:&b&m}` | inserts the given string if the player is hidden (this way you could mark hidden players with a different color instead of hiding them completely)
`{insertIfServersSame:&f}` | inserts the given text if the player is on the same server as the player which sees the tablist

#####server-bound variables
In `groupLines` these variables are replaced for the respective server, in `playerLines` for the server of the respective player, otherwise they are replaced for the server of the viewing player

variable | description
---------|------------
`{server_player_count}` | number of players on the server
`{server_rplayer_count}` | same as above but for users of RedisBungee
`{server}` | name of the server
`{internalServerName}` | same as above but does not check serverAlias.
`{serverPrefix}` | inserts the prefix for the server as configured in config.yml

#####independant variables

variable | description
---------|------------
`{player_count}`, `{gcount}`, `{players}` | number of players connected to bungeecord
`{rplayers}` | number of players connected to a RedisBungee network
`{players:<server>}` | number of players on <server>; you have to replace <server> with the name of one of your servers
`{rplayers:<server>}` | number of players on <server> (with RedisBungee API); you have to replace <server> with the name of one of your servers
`{time}` | current time in format HH:mm:ss
`{time:<format>}` | time in the given format. for example `{second}` is the same as `{time:ss}`
`{date}` | date in format dd.MM.yyyy
`{second}`, `{seconds}` , `{sec}` | seconds
`{minute}`, `{minutes}` , `{min}` | minutes
`{hour}`, `{hours}` | hours
`{day}`, `{days}` | days
`{month}`, `{months}` | month (in numbers)
`{year}`, `{years}` | current year (four numbers)
`{color}` | this variable inserts a random color code that changes every second.
`{color:GREEN,RED}` | inserts a green or a red color code. switches every second. You can spezify as many colors as you want. The following colors are available: BLACK, DARK_BLUE, DARK_GREEN, DARK_AQUA, DARK_RED, DARK_PURPLE, GOLD, GRAY, DARK_GRAY, BLUE, GREEN, AQUA, RED, LIGHT_PURPLE, YELLOW, WHITE, MAGIC, BOLD, STRIKETHROUGH, UNDERLINE, ITALIC, RESET
`{onlineState:<server>}` | shows whether a server is online. This requires some additional configuration in config.yml.


