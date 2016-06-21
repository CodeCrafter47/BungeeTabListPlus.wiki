BungeeTabListPlus has many variables to provide dynamic content for the tablist.

In addition to the variable below you can use all the placeholders provided by [PlaceHolderAPI](https://www.spigotmc.org/wiki/placeholderapi-placeholders/) if installed.

Variable | Description
---------|------------
`{name}`,`{player}` | the display-name of the player. It uses the one from bukkit/vault if available, otherwise it uses the one from bungee.
`{rawname}` | the real username of the player (bypasses nickname plugins)
`{tabName}` | the playerListName from bukkit/vault
`{prefix}` | will be replaced by the prefix from the config, from BungeePerms or from bukkit/vault. The plugin looks for a prefix in all three locations in this order and uses the first prefix it finds. You can change the behaviour in [config.yml](config.yml)
`{bungeeperms_prefix}` | will be replaced by the prefix from BungeePerms
`{bungeeperms_suffix}` | will be replaced by the suffix from BungeePerms
`{bungeeperms_group}` | will be replaced by the group from BungeePerms
`{bungeeperms_primary_group_prefix}` | prefix of the primary group from BungeePerms
`{bungeeperms_player_prefix}` | prefix set for the player
`{clientVersion}` | Minecraft version the player uses
`{config_prefix}` | will be replaced by the prefix from the config
`{prefixColor}` | will be replaced by the two first characters of the prefix assuming this is a colour code.
`{prefixFormat}` | will be replaced by the two four characters of the prefix.
`{suffix}` | will be replaced by the suffix from BungeePerms, or from bukkit/vault. The plugin looks for a suffix in those two locations in this order and uses the first suffix it finds. You can change the behaviour in [config.yml](config.yml)
`{suffixColor}` | will be replaced by the two first characters of the suffix assuming this is a colour code.
`{suffixFormat}` | will be replaced by the two four characters of the suffix.
`{displayprefix}` | will be replaced by the displayprefix from bungeeperms ,if available, otherwise with an empty string
`{ping}` | the ping of the player (in milliseconds)
`{group}` | permission group of the user. If a player has multiple groups this will be replaced with his main-group
`{uuid}` | the UUID of a player
`{health}` | health of a player
`{maxHealth}` | maximum health of a player
`{posX}` | x coordinate of the player
`{posY}` | y coordinate of the player
`{posZ}` | z coordinate of the player
`{XP}` | xp of the player
`{totalXP}` | total xp of the player
`{playerPoints}` | points from the PlayerPoints plugin
`{tps}` | tps of the server
`{tps:<server>}` | tps of a specific server, only works if a player is connected to that server
`{world}` | name of the world the player is in
`{level}` | exp level
`{team}` | the scoreboard team the player is part of
`{balance}` | money a player has (taken from vault)
`{balance2}` | money a player has (taken from vault), for big numbers it shows e.g. 10k instead of 10000
`{factionsWhere}` | name of the faction that has claimed the territory the player is in
`{factionName}` | name of the faction the player is in
`{factionMembers}` | number of members the faction has
`{onlineFactionMembers}` | number of faction members online
`{factionPower}` | The power of the faction the player is in
`{factionsPlayerPower}` | The power of the player
`{factionRank}` | The players rank inside the faction
`{SimpleClans_ClanName}` | clan name
`{SimpleClans_ClanMembers}` | number of members the clan has
`{SimpleClans_OnlineClanMembers}` | number of clan members which are online right now
`{SimpleClans_ClanTag}` | clan tag
`{SimpleClans_ClanTagLabel}` | clan tag label
`{SimpleClans_ClanColorTag}` | color tag
`{MVWorldAlias}` | world alias from Multiverse
`{vault_prefix}` | will be replaced by the prefix from Vault
`{vault_suffix}` | will be replaced by the suffix from Vault
`{vault_group}` | will be replaced by the group from Vault
`{vault_primary_group_prefix}` | primary group prefix from Vault
`{vault_player_prefix}` | player prefix from vault
`{currency}` | currency name singular
`{currencyPl}` | currency name plural
`{playerPoints}` | playerpoints support
`{insertIfGamemode3:&7}` | inserts the given string if the player is in spectator mode
`{insertIfAFK:[AFK]}` | inserts the given string if the player is afk
`{insertIfNotAFK:...}` | inserts the given string if the player is not afk
`{insertIfHidden:&b&m}` | inserts the given string if the player is hidden (this way you could mark hidden players with a different color instead of hiding them completely)
`{insertIfServersSame:&f}` | inserts the given text if the player is on the same server as the player which sees the tablist
`{insertIfServersDifferent:<text>}` | inserts the given text if the player is on a different server than the player which sees the tablist
`{server_player_count}` | number of players on the server
`{server_rplayer_count}` | same as above but for users of RedisBungee
`{server}` | name of the server
`{internalServerName}` | same as above but does not check serverAlias.
`{serverPrefix}` | inserts the prefix for the server as configured in config.yml
`{player_count}`, `{gcount}`, `{players}` | number of players connected to bungeecord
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


