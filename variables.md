BungeeTabListPlus has many variables to provide dynamic content for the tablist. In general there are three types of variables: Player-bound, Server-bound and Independent variables.
#####Player-bound variables:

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

