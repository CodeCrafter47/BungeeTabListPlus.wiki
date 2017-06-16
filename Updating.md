This page contains some information you might find helpful when upgrading tablist configuration files from a version before 2.6.0.

In this case upgrading means you have to remove the old files and create new ones. First you need to read the following wiki pages to understand the new config format:

* [Part 1: Overview](Configuration-Basics-Part-1---Overview)
* [Part 2: Tablist configuration file structure](Configuration-Basics-Part-2---Tablist-Configuration-File)
* [Part 3: Header and Footer](Configuration-Basics-Part-3---Header-and-Footer)
* [Part 4: Player sets](Configuration-Basics-Part-4---Player-sets)
* [Part 5: Dynamic Size Tablist](Configuration-Basics-Part-5---Dynamic-Size-Tablist)
* [Part 6: Fixed Size Tablist - Introduction](Configuration-Basics-Part-6---Fixed-Size-Tablist-Introduction)
* [Part 7: Fixed Size Tablist - Adding Players](Configuration-Basics-Part-7---Fixed-Size-Tablist---Adding-Players)
* [Part 8: Fixed Size Tablist - The Table Component](Configuration-Basics-Part-8---Fixed-Size-Tablist---Table)

Here are some additional wiki pages that might be of interest:
* [Example configs](Examples) _Have a look at the examples first to get a feeling for how it looks and what is possible._
* [List of all Components](Components) _Components are the core of the new config format._
* [List of all Placeholders](Placeholders) _All placeholders have been changed._

Some things in 2.6.0 work a lot different than in previous versions of the plugin. Now follows a list of these things and explanations of the mechanics that replace these in version 2.6.0 of the plugin:


Server alias
------------

The `serverAlias` config option no longer works and will be removed in future. You can use the [Custom Placeholder](CustomPlaceholders) mechanism to replace it.

To do so make the following changes to config.yml:

```yaml
customPlaceholders:
  server_alias:
    !switch
    parameters: 1
    expression: "${%0}"
    replacements:
      "creative": "Creative"
      "survival": "Survival"
      "factions": "Factions"
      "sg0": "Minigames"
      "sg1": "Minigames"
      "hidenseek": "Minigames"
      "lobby0": "Lobby"
      "lobby1": "Lobby"
    defaultReplacement: "${%0}"
```

**Note:** If you place the custom placeholder code in config.yml then it is available to all tab lists. You can also place it in the config file of a specific tab list. Then it is only available to that one.

Then you can use the following placeholders:

| Placeholder                     | Description                                |
| ------------------------------- | ------------------------------------------ |
| `${server_alias viewer server}` | Server of the player viewing the tab list. |
| `${server_alias player server}` | Server of a player listed in the tab list. For use in the `playerComponent` |
| `${server_alias server}`        | Alias of the server for use in the `serverHeader` of the _Players by Server_ component. |
| `${server_alias server:lobby}`  | Alias of a specific server.                |


World Alias
-----------

The `worldAlias` config option no longer works and will be removed in future. You can use the [Custom Placeholder](CustomPlaceholders) mechanism to replace it.

To do so make the following changes to config.yml:

```yaml
customPlaceholders:
  world_alias:
    !switch
    parameters: 1
    expression: '${%0 server} . "#" . ${%0 world}'
    replacements:
      "survival#world": "Overworld"
      "survival#world_nether": "Nether"
      "survival#world_end": "The End"
      "survival#farmworld": "Farmworld"
      "minigames#sg": "Survival Games"
      "creative#spawn": "Hello"
    defaultReplacement: "${%0 world}"
```

**Note:** If you place the custom placeholder code in config.yml then it is available to all tab lists. You can also place it in the config file of a specific tab list. Then it is only available to that one.

Then you can use the following placeholders:

| Placeholder             | Description                                                                |
| ----------------------- | -------------------------------------------------------------------------- |
| `${world_alias viewer}` | World of the player viewing the tab list.                                  |
| `${world_alias player}` | World of a player listed in the tab list. For use in the `playerComponent` |

Server Prefix
-------------

The `serverPrefix` config option no longer works and will be removed in future. You can use the [Custom Placeholder](CustomPlaceholders) mechanism to replace it. A benefit of using a custom placeholder for this is that you can have multiple server prefix placeholders if you like.

To do so make the following changes to config.yml:

```yaml
customPlaceholders:
  server_prefix:
    !switch
    parameters: 1
    expression: "${%0}"
    replacements:
      "creative": "[C]"
      "survival": "[S]"
      "factions": "[F]"
    defaultReplacement: ""
```

**Note:** If you place the custom placeholder code in config.yml then it is available to all tab lists. You can also place it in the config file of a specific tab list. Then it is only available to that one.

Then you can use the following placeholders:

| Placeholder                     | Description                                 |
| ------------------------------- | ------------------------------------------- |
| `${server_prefix viewer server}` | Prefix of the server of the player viewing the tab list. |
| `${server_prefix player server}` | Prefix of the server of a player listed in the tab list. For use in the `playerComponent` |
| `${server_prefix server}`        | Prefix of the server for use in the `serverHeader` of the _Players by Server_ component. |
| `${server_prefix server:lobby}`  | Prefix of a specific server.               |


Prefixes in config.yml
----------------------

The `prefix` config option no longer works and will be removed in future. You can use the [Custom Placeholder](CustomPlaceholders) mechanism to replace it.

To do so make the following changes to config.yml:

```yaml
customPlaceholders:
  # ...
  custom_prefix:
    !switch
    parameters: 1
    expression: ${%0 vault_primary_group}
    replacements:
      "admin": "&c[A]&f"
      "mod": "&b[M]&f"
      "vip": "&b[V]&f"
    defaultReplacement: "&7"
```

**Note:** If you place the custom placeholder code in config.yml then it is available to all tab lists. You can also place it in the config file of a specific tab list. Then it is only available to that one.

Then you can use the following placeholders:

| Placeholder                     | Description                                                           |
| ------------------------------- | --------------------------------------------------------------------- |
| `${custom_prefix viewer}` | Prefix of the player viewing the tab list.                                  |
| `${custom_prefix player}` | Prefix of a player listed in the tab list. For use in the `playerComponent` |


The `{onlineState}` Placeholder
-------------------------------

The `{onlineState}` placeholder has been replaced with `${server online}` and `${server:<name> online}`. However the se either evaluate to `true` or `false`, so in most cases directly using them makes no sense. There are two ways how to replace them.

### Variant 1: Using a custom placeholder

You can create a custom placeholder like this:

```yaml
customPlaceholders:
  # ...
  online_state:
    !conditional
    parameters: 1
    condition: ${%0 online}
    true: "&aOnline"
    false: "&cOffline"
```

**Note:** If you place the custom placeholder code in config.yml then it is available to all tab lists. You can also place it in the config file of a specific tab list. Then it is only available to that one.

Then you can use `${online_state server:<name>}` to get whether a specific server is online and there is `${online_state server}` for use in the `serverHeader` of the _Players by Server_ component.

Here's an example of how to use that in your config:

![](images/online-state-1.png)
```yaml
showTo: "all"
priority: 10

type: FIXED_SIZE

showHeaderFooter: false

# Here's our custom placeholder
customPlaceholders:
  online_state:
    !conditional
    parameters: 1
    condition: ${%0 online}
    true: "&aOnline"
    false: "&cOffline"

defaultIcon: colors/dark_gray.png
defaultPing: 1000
size: 60
playerSets:
  global:
    filter: "true"
components:
- {text: "&cServer: &6${viewer server}", icon: "default/server.png", ping: 0}
- {text: "&cRank: &6${viewer vault_primary_group}", icon: "default/rank.png", ping: 0}
- {text: "&cPing: &6${viewer ping}ms", icon: "default/ping.png", ping: 0}
- !players_by_server
  playerSet: global
  serverHeader:
  - {text: "", icon: "colors/dark_gray.png", ping: 1000}
  - {text: "", icon: "colors/dark_gray.png", ping: 1000}
  - {text: "", icon: "colors/dark_gray.png", ping: 1000}
  - {text: "&e&n${server}", icon: "colors/yellow.png", ping: 0}
  - {text: "&e${online_state server}", icon: "colors/yellow.png", ping: 0} # Here we use it
  - {text: "&e${server_player_count} Players", icon: "colors/yellow.png", ping: 0}
  includeEmptyServers: true
  playerComponent: {text: "${player name}", icon: "${player skin}", ping: "${player ping}"}
  morePlayersComponent: {text: "&7... and &e${other_count} &7others", icon: "colors/gray.png", ping: 0}
  minSize: 48
  maxSize: 48
- {text: "", icon: "colors/dark_gray.png", ping: 1000}
- {text: "", icon: "colors/dark_gray.png", ping: 1000}
- {text: "", icon: "colors/dark_gray.png", ping: 1000}
- {text: "&6=============", icon: "colors/gold.png", ping: 0}
- {text: "&6=============", icon: "colors/gold.png", ping: 0}
- {text: "&6=============", icon: "colors/gold.png", ping: 0}
- {text: "&cTime: &6${time H:mm:ss}", icon: "default/clock.png", ping: 0}
- {text: "&cPlayers: &6${playerset:global size}", icon: "default/players.png", ping: 0}
- {text: "&cBalance: &6${viewer vault_balance}", icon: "default/balance.png", ping: 0}
```

### Variant 2: Using the conditional component

This method has the advantage that you can also change icon and ping of slot in which you display the information.

![](images/online-state-2.png)

Make the following changes to your tab list config:

```yaml
components:
- ...
- !conditional
  condition: ${server:survival online}
  true: {text: "&6Survival: &aOnline", icon: "colors/green.png", ping: 0}
  false: {text: "&6Survival: &cOffline", icon: "colors/red.png", ping: -1}
- !conditional
  condition: ${server:creative online}
  true: {text: "&6Creative: &aOnline", icon: "colors/green.png", ping: 0}
  false: {text: "&6Creative: &cOffline", icon: "colors/red.png", ping: -1}
```


`{prefixColor}`, `{prefixFormat}`, `{suffixColor}` and `{suffixFormat}`
-----------------------------------------------------------------------

| Old Placeholder  | New Placeholder            |
| ---------------- | -------------------------- |
| `{prefixColor}`  | `${player vault_prefix 2}` |
| `{prefixFormat}` | `${player vault_prefix 4}` |
| `{suffixColor}`  | `${player vault_suffix 2}` |
| `{suffixFormat}` | `${player vault_suffix 4}` |


`{insertIfGamemode3:&7}`
------------------------

You can use a custom placeholder to easily replace that one. Example:
```yaml
customPlaceholders:
  # ...
  spectator_mode_prefix:
    !conditional
    condition: '${player gamemode} == 3'
    true: '&7&o' # spectator mode
    false: '' # some other game mode
```


`{insertIfAFK:...}` and `{insertIfNotAFK:...}`
----------------------------------------------

You can use a custom placeholder to easily replace these ones. Example:
```yaml
customPlaceholders:
  afk_tag:
    !conditional
    parameters: 1
    condition: ${%0 essentials_afk}
    true: '[AFK]'
    false: ''
```

Then you can use `${afk_tag player}` and `${afk_tag viewer}` in your config.


`{insertIfHidden:...}`
----------------------

You can use a custom placeholder to easily replace that one. Example:
```yaml
customPlaceholders:
  # ...
  hidden_player_prefix:
    !conditional
    condition: '${player is_hidden}'
    true: '&b&o' # The player is hidden
    false: '' # The player is not hidden
```

Then you can use `${hidden_player_prefix}` in your config.


`{insertIfServersSame:...}` and `{insertIfServersDifferent:...}`
----------------------------------------------------------------

You can use a custom placeholder to easily replace these ones. Example:
```yaml
customPlaceholders:
  # ...
  other_server_prefix:
    !conditional
    condition: '${viewer server} == ${player server}'
    true: '&f' # player's on the same server
    false: '&7' # player's on another server
```

Then you can use `${other_server_prefix}` in your config.


The `{color}` Placeholder
-------------------------

The color placeholder was replaced with a random color that changed every second. You can repalce it using an [Animated Component](Components).

The `{players:<server>}` Placeholder
------------------------------------

To display a player count you need to create a player set that contains the players you want to count.

Example:
```yaml
playerSets:
  ...
  lobby:
    filter: |-
      ${player server} == "lobby"
```
Then you can use the `${playerset:lobby size}` placeholder.