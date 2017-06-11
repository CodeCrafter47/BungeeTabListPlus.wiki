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

Now a word on using [Placeholders](Placeholders) in the `filter` of a _player 
 set_. You usually want to use `player` variant of the placeholder when creating
 a condition that a player mus fulfill to be part of the player set.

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

--------------------------------------------------------------------------------

Next: [Configuration Basics Part 5 - Dynamic Size Tablist](Configuration-Basics-Part-5---Dynamic-Size-Tablist)