BungeeTabListPlus has many variables to provide dynamic content for the tablist. In general there are three types of variables: player-bound, server-bound and independent variables.
#####player-bound variables:
These are replaced for the viewing player in most cases, only exception is `playerLines` where these variables are replaced for the respective player

variable | description
---------|------------
`{name}`,`{player}` | the display-name of the player
`{rawname}` | the real username of the player (bypasses nickname plugins)
`{prefix}` | will be replaced by the prefix from bungeeperms, if available, otherwise with the one configured in [config.yml](config.yml)
`{suffix}` | will be replaced by the suffix from bungeeperms ,if available, otherwise with an empty string
`{displayprefix}` | will be replaced by the displayprefix from bungeeperms ,if available, otherwise with an empty string
`{ping}` | the ping of the player (in milliseconds)
`{group}` | permission group of the user. If a player has multiple groups this will be replaced with his main-group
`{UUID}` | the UUID of a player

#####server-bound variables
In `groupLines` these variables are replaced for the respective server, in `playerLines` for the server of the respective player, otherwise they are replaced for the server of the viewing player

variable | description
---------|------------
`{server_player_count}` | number of players on the server
`{server}` | name of the server

#####independant variables

variable | description
---------|------------
`{player_count}`, `{gcount}`, `{players}` | number of players connected to bungeecord
`{players:<server>}` | number of players on <server>; you have to replace <server> with the name of one of your servers
`{time}` | current time in format HH:mm:ss
`{date}` | date in format dd.MM.yyyy
`{second}`, `{seconds}` , `{sec}` | seconds
`{minute}`, `{minutes}` , `{min}` | minutes
`{hour}`, `{hours}` | hours
`{day}`, `{days}` | days
`{month}`, `{months}` | month (in numbers)
`{year}`, `{years}` | current year (four numbers)


