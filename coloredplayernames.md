In each tablist you define(the default one is config.yml) the is an entry called `playerLines`. By changing it you can change the way player names get formatted in the tablist. Per default it looks like follows:
```
playerLines:
- '{player}'
```
The part we want to change is `'{player}'`. Changing that is quite easy: For example `'&c{player}'` will color all player names red. But that will only work on a simple setup without any other plugins. The `{player}` variable which we use to insert the players name uses the display name - and the display name gets modified by other plugins(nickname plugins, chat plugins, etc).

Player name
-----------
Because there are many variables for inserting a player name which are different from each other here is an overview:

Variable | Description
-------- | -----------
`{rawname}` | the username the player chose when he/she bought minecraft. Free from any color codes and other modifications.
`{player}` or `{name}` | if the bukkit-part of this plugin is installed this variable uses the display name from bukkit. That's the name used in the chat. If the information from bukkit is not available it uses the display name from BungeeCord. That's the one shown in the GLOBAL tablist if you don't use a tablist plugin like BungeeTabListPlus or ProxyTabList.
`{tabName}` |  if the bukkit-part of this plugin is installed this variable uses the playerlist name from bukkit. That's the name used in the tablist of bukkit. If the information from bukkit is not available it uses the display name from BungeeCord. That's the one shown in the GLOBAL tablist if you don't use a tablist plugin like BungeeTabListPlus or ProxyTabList.

`{rawname}` is always a good choice if you don't need nick names. Colored names can be achieved using prefixes.

Example:
```
playerLines:
- '&c{rawname}'
```
This will color all names in red. Without exceptions.

Prefixes
--------
Prefixes are a good way to get colored names in the tablist. To use prefixes there's a variable. Use it as follows:
```
playerLines:
- '{prefix}{rawname}'
```

Actually there are a lot of prefix variables available, depending on your preference:

Variable | Description
-------- | -----------
`{prefix}` | This is the default. From where the prefix is take depends on the `permissionSource` option in `config.yml`.
`{config_prefix}` | Prefix as defined in `config.yml`, depends on the value of `permissionSource` to determine from where to get the group information for the player
`{vault_prefix}` | Prefix from Vault
`{vault_group}` | will be replaced by the group from Vault
`{vault_primary_group_prefix}` | primary group prefix from vault
`{bungeeperms_prefix}` | Prefix from BungeePerms
`{bungeeperms_primary_group_prefix}` | prefix of the primary group from BungeePerms
`{bungeeperms_player_prefix}` | prefix set for the player
`{prefixColor}` | First two characters of `{prefix}`
`{prefixFormat}` | First four characters of `{prefix}`
`{serverPrefix}` | As configured in `config.yml`. Look for the `serverPrefixes` option there.

You may also use any other player name variable here but I chose `{rawname}` to avoid conflicts that may come up with other plugins when using one of the others. In most cases the others are working too but in a few cases there might be ugly bugs like duplicate prefixes etc.

The `{prefix}` variable will be replaced by the prefix from config.yml. The prefixes are defined per group. That means you should have a group based permission plugin. If you have BungeePerms installed groups will be taken from there in favour. If you have the bukkit-part of this plugin installed the group information for each player is taken from bukkit/vault. Otherwise the groups from bungee's config are used(I don't recommend that).

In the case that for one group there isn't a prefix in config.yml the plugin will look for a prefix in bungeeperms first, if there's no success it will take the prefix from bukkit/vault and if that's not possible the prefix variable will be replaced by an empty string.

You can change the behaviour from where BungeeTabListPlus takes group and prefix information by changing `premissionSource` in config.yml.

In some cases you only want to have a color and not a complete prefix. In this case the `{prefixColor}` variable can be used. It uses the first two characters of the prefix assuming they are a color code:
```
playerLines:
- '{prefixColor}{rawname}'
```