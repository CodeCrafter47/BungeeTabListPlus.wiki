A _player set_ is a named subset of your players. Player sets are used by the 
 plugin to display players and player counts in the tab list.

Player sets are configured in the tab list configuration file. A simple _player
 set_ containing all players can be created like this:
 
```yaml
playerSets:
  all_players: # Name of the player set
    filter: all # Include all players
```

Now you could use the _player set_ to display the number of players on your 
 server in the footer of the tab list:
```yaml
footer:
- '&7Total players:&f ${playerset:all_players size}'
```

As you can see from the example the `${playerset:all_players size}` placeholder
 is used to display the number of players in the _player set_. This works the
 same for all _player sets_: The `${playerset:<name> size}` placeholders
 displays the number of players in a particular _player set_.

### Players on a Specific Server

Let's create a _player set_ that only contains players on a specific server. For
 this example it is assumed that there is a server called `lobby`.
 
```yaml
playerSets:
  all_players:
    filter: all
  lobby:
    filter: ${player server} == "lobby"
```

Now that isn't too difficult. Let's create a _player set_ for a `survival`
 server too:
 
```yaml
playerSets:
  all_players:
    filter: all
  lobby:
    filter: ${player server} == "lobby"
  survival:
    filter: ${player server} == "survival"
```

Let's use these to display server player counts in the footer:
```yaml
footer:
- |-
  &7Total players:&f ${playerset:all_players size}
  Lobby: ${playerset:lobby size} | Survival: ${playerset:survival size}
```

Another common use case is a player set that contains all players on the same server as the person looking at the tab list.
Let's add a player set called `same_server` that does exactly that.

```yaml
playerSets:
  all_players:
    filter: all
  lobby:
    filter: ${player server} == "lobby"
  survival:
    filter: ${player server} == "survival"
  same_server:
    filter: ${player server} == ${viewer server}
```

Now a word on using [Placeholders](Placeholders) in the `filter` of a _player 
 set_. You usually want to use `player` variant of the placeholder when creating
 a condition that a player must fulfill to be part of the player set.

### Selecting Players by Group

Last but not least we create a _player set_ that contains all admins. For this
 example all players in either that `admin` or `owner` permission group are
 considered admins:
 
```yaml
playerSets:
  all_players:
    filter: all
  lobby:
    filter: ${player server} == "lobby"
  survival:
    filter: ${player server} == "survival"
  same_server:
    filter: ${player server} == ${viewer server}
  admins:
    filter: ${player vault_primary_group} == "admin" or ${player vault_primary_group} == "owner"
```

To increase readability the complex filter can be split up over multiple lines:
 
```yaml
playerSets:
  all_players:
    filter: all
  lobby:
    filter: ${player server} == "lobby"
  survival:
    filter: ${player server} == "survival"
  admins:
    filter: |-
      ${player vault_primary_group} == "admin"
      or ${player vault_primary_group} == "owner"
```

You could create a player set that contains all non-admins the same way, by listing all the groups, however a better way is to create a filter that says "everyone except admins" by replacing `==` with `!=` and `or` with `and`.

```yaml
  admins:
    filter: |-
      ${player vault_primary_group} == "admin"
      or ${player vault_primary_group} == "owner"
  non_admins:
    filter: |-
      ${player vault_primary_group} != "admin"
      and ${player vault_primary_group} != "owner"
```

### Hidden Players

The `playerSets` section of the configuration allows you to configure whether or not to include hidden players for each player set.

```yaml
playerSets:
  all_players:
    filter: true
    hiddenPlayers: VISIBLE_TO_ADMINS
  all_players_without_hidden:
    filter: true
    hiddenPlayers: INVISIBLE
  all_players_with_hidden:
    filter: true
    hiddenPlayers: VISIBLE
  lobby:
    filter: ${player server} == "lobby"
    hiddenPlayers: VISIBLE_TO_ADMINS
  survival:
    filter: ${player server} == "survival"
    hiddenPlayers: VISIBLE_TO_ADMINS
```

The hiddenPlayers option is optional. It can be set to the following values:

| Value       | Description                                   |
| ----------- | --------------------------------------------- |
| `VISIBLE`   | Hidden players are shown on the tab list.     |
| `VISIBLE_TO_ADMINS` | Players with the `bungeetablistplus.seevanished` permission can see hidden players. This option is the default. |
| `INVISIBLE` | Hidden players do not appear on the tab list. |

### Further examples

Here are some more examples for player sets:

```yaml
playerSets:
  # Player set containing all players on a specific server and world:
  survival_nether:
    filter: |-
      ${player server} == "survival"
      and ${player world} == "world_nether"
  minigames: # This player set contains players on three different servers
    filter: |-
      ${player server} == "kitpvp"
      or ${player server} == "bedwars"
      or ${player server} == "survivalgames"
  same_server:
    filter: ${player server} == ${viewer server}
  other_server:
    filter: ${player server} != ${viewer server}
```

--------------------------------------------------------------------------------

Next: [Configuration Basics Part 5 - Dynamic Size Tablist](Configuration-Basics-Part-5---Dynamic-Size-Tablist)