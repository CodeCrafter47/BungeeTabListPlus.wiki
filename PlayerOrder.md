All components which insert players to the tab list allow for setting a `playerOrder` option. This can be used to
 specify the order of the players in the tab list.

**Example 1:** Sorts players alphabetically
```yaml
!players
playerSet: global
playerOrder: "alphabetically"
...
```

The `playerOrder` option is set to the comparison rule to use.

**Example 2:** Sorts players by permission rank and players of the same rank alphabetically
```yaml
!players
playerSet: global
playerOrder: "vaultGroupInfo,alphabetically"
...
```

The `,` operator can be used to chain as many different comparison rules as you like.

**List of all comparison rules:**

| Rule                     | Description                                                                                |
| ------------------------ |------------------------------------------------------------------------------------------- |
| `vaultGroupInfo`         | will fill in players with higher ranks first, using info from Vault                        |
| `vaultGroupInfoReversed` | use this in case the above sorts the players the wrong way, using info from Vault          |
| `vaultPrefix`            | sorts players by their prefix alphabetically                                               |
| `bungeePermsGroupInfo`   | will fill in players with higher ranks first, using info from BungeePerms                  |
| `bungeePermsGroupInfoReversed` | use this in case the above sorts the players the wrong way, using info from BungeePerms |
| `bungeeCordGroups`       | will fill in players with higher ranks first, using info from BungeeCords config.yml       |
| `bungeeCordGroupsReversed` | use this in case the above sorts the players the wrong way, using info from BungeeCords config.yml |
| `youFirst`               | will fill in the player that views the tablist first                                       |
| `alphabetically`         | will fill in the players in an alphabetic order                                            |
| `teamfirst`              | players which are in the same team as the player who sees the tablist appear at the top    |
| `teams`                  | players by teams alphabetically                                                            |
| `factionfirst`           | players which are in the same faction as the player who sees the tablist appear at the top |
| `factions`               | players by faction alphabetically                                                          |
| `worldName`              | players by the name of the world they are playing on alphabetically                        |
| `playerWorldFirst`       | players which are in the same world as the player who sees the tablist appear at the top   |
| `serverAlphabetically`   | players by the name of the server they are playing on alphabetically                       |
| `playerServerFirst`      | players which are in the same server as the player who sees the tablist appear at the top  |
| `AFKLast`                | players which are afk appear at the end                                                    |
| `connectedFirst`         | players displayed in the order they joined the server                                      |
| `connectedLast`          | same as the above, but the player who joined last is displayed first                       |
| `LuckPermsGroupInfo`     | Players ordered by ranks from LuckPerms. |
| `LuckPermsGroupInfoReversed` | Players ordered by ranks from LuckPerms. Order is reversed |
