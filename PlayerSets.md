A player set is a subset of all players on your network. Player sets are used by the plugin to display players and player counts in the tab list.


Configuring Player Sets
-----------------------

Player sets are configured in the tab list configuration file. Here's an example of how to configure player sets:

```yaml
playerSets:
  global: # Contains all players
    filter: "true"
    hiddenPlayers: VISIBLE_TO_ADMINS
  # All players, except for hidden players
  global_without_hidden:
    filter: "true"
    hiddenPlayers: INVISIBLE
  # All players, always contains hidden players.
  global_with_hidden:
    filter: "true"
    hiddenPlayers: VISIBLE
  # Now a player set for each server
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
  # Player set containing all players on the same server as the player viewing the tab list:
  currentserver:
    filter: |-
      ${player server} == ${viewer server}
  # Player set containing all players on a specific server and world:
  survival_nether:
    filter: |-
      ${player server} == "survival"
      and ${player world} == "world_nether"
  # Player set containing all admins:
  admins:
    filter: |-
      ${player vault_primary_group} == "admin"
      or ${player vault_primary_group} == "owner"
```

See [Expression Syntax](Expressions) for more information about expressions used for the filter.

The hiddenPlayers option is optional. It can be set to the following values:

| Value       | Description                                   |
| ----------- | --------------------------------------------- |
| `VISIBLE`   | Hidden players are shown on the tab list.     |
| `VISIBLE_TO_ADMINS` | Players with the `bungeetablistplus.seevanished` permission can see hidden players. This option is the default. |
| `INVISIBLE` | Hidden players do not appear on the tab list. |


Displaying Player Counts
------------------------

Player counts are displayed using the `${playerset:<name> size}` placeholder. Assuming the player sets are configured as above then you can use e.g. `${playerset:global size}` to display number of players on your network, `${playerset:survival size}` to display the number of players on the survival server, `${playerset:currentserver size}` to display the number of players on the same server as the player viewing the tab list and `${playerset:admins size}` to display the number of staff players online.

Example how to display player counts in the tab list footer:
```yaml
footer:
- |-
  &6Total: &f${playerset:global size} &7&l| &6Staff: &f${playerset:admins size}
  &6Lobby: &f${playerset:lobby size} &7&l| &6Survival: &f${playerset:survival size} &7&l| &6Creative: &f${playerset:creative size}
```
![](http://pictures.codecrafter47.dyndns.eu/pictures/2016-09-26_11.55.09.png)


Displaying Players
------------------

### DYNAMIC_SIZE config

Displaying players in a DYNAMIC_SIZE config is very easy.

The `playerSet` option is used to select which players to display on the tab list:
```yaml
playerSet: global
```
The `global` or `currentserver` player sets (assuming they are configured as described above) would make good candidates, but you can use whatever player set you like.


### FIXED_SIZE config

To display players in a FIXED_SIZE config you need to use either the `!players` or `!players_by_server` component. You can find more about the differences between the two components [here](Components).

Both components offer a `playerSet` option to select which players to display. So you either have
```yaml
!players
playerSet: ...
...
```
or
```yaml
!players_by_server
playerSet: ...
...
```

Now an example showing all players on the same server as the player viewing the tab list using the `!players` component:

```yaml
# Configure the currentserver player set
playerSets:
  ...
  currentserver:
    filter: '${player server} == ${viewer server}'
    hiddenPlayers: VISIBLE_TO_ADMINS

# Add the !players component
components:
- !players
  playerSet: currentserver
  playerComponent: "${player vault_prefix}${player name}"
  morePlayersComponent: {text: "... and ${other_count} others", icon: "default/players.png", ping: 0}
```
