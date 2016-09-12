```yaml
playerSets:
  global:
    filter: "true"
    hiddenPlayers: VISIBLE_TO_ADMINS
  lobby:
    filter: |-
      ${player server} == "lobby"
    hiddenPlayers: VISIBLE_TO_ADMINS
  survival:
    filter: |-
      ${player server} == "survival"
    hiddenPlayers: VISIBLE_TO_ADMINS
  creative:
    filter: |-
      ${player server} == "creative"
    hiddenPlayers: VISIBLE_TO_ADMINS
```
A player set is a subset of all players on your network. Player sets are used by the plugin to display players and 
 player counts in the tab list.

See [Expression Syntax](Expressions) for more information about expressions used for the filter.

The hiddenPlayers option is optional. It can be set to the following values:

| Value       | Description                                   |
| ----------- | --------------------------------------------- |
| `VISIBLE`   | Hidden players are shown on the tab list.     |
| `VISIBLE_TO_ADMINS` | Players with the `bungeetablistplus.seevanished` permission can see hidden players. This option is the default. |
| `INVISIBLE` | Hidden players do not appear on the tab list. |

For example if you want to show all players on the same server as the player viewing the tab list then you first create
 a player set:

```yaml
playerSets:
  ...
  currentServer:
    filter: '${player server} == ${viewer server}'
    hiddenPlayers: VISIBLE_TO_ADMINS
```

Now you can use that player set in a component to display a list of all players in the player set:

```yaml
components:
- !players
  playerSet: currentServer
  playerComponent: {text: "${player vault_prefix}${player name}", icon: "${player skin}", ping: "${player ping}"}
  morePlayersComponent: {text: "... and ${other_count} others", icon: "default/players.png", ping: 0}
```
  
To just display the number of players in the player set you can use the `${playerset:currentServer size}` placeholder.
