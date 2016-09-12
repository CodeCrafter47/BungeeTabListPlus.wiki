There is a folder called `tabLists` and in this folder is one file called default.yml which contains the tablist layout. Seeing this you might wonder why there's a folder if there's only one file in it. This is because you can have multiple tab lists. A second tablist is created by making a copy of default.yml and giving it another name (which has to end with `.yml`). After creating a new file you should edit it. Especially important is to change `showTo` which defines who will see a specific tablist and `priority` which is used to determine which tab list a player will see if multiple tab lists match.

#### General options

These options are available in every config file.

##### Select which players see the tab list

* `showTo: <Expression>`

  Together with the `priority` option this is used by the plugin to determine which tab list each player should see. If no tab list matches a player then he will see the local tab list of the Minecraft server he is connected to.
  
  Examples:
  ```yaml
  # This tab list is shown to all players.
  showTo: 'all'
  
  # This tab list can only seen by a specific player
  showTo: '${viewer name} == "CodeCrafter47"'.
  
  # Show the tab list to all players on server "survival" in world "world_nether"
  showTo: '${viewer server} == "survival" and ${viewer world} == "world_nether"'
  
  # Show the tab list to players with a specific permission
  showTo: '${viewer permission tablist.vip} == true'
  
  # Create a tab list the is visible on only some of your servers
  showTo: '${viewer server} == "survival" or ${viewer server} == "plotworld" or ${viewer server} == "creative"'
  ```

* `priority: 1`
  If after checking the `showTo` option multiple tab lists still apply to the player the plugin chooses the one with the highest priority.
  
##### Configure the header and footer

* `shownFooterHeader: true`

  You can use this to disable header/footer if you're using a Bukkit side plugin for that.
  
  If you set this to false you can ignore the four options below.

* **Header**
  
  ```
  header:
  - ''
  - '&bW'
  - '&bWe'
  - '&bWel'
  - '&bWelc'
  - '&bWelco'
  - '&bWelcom'
  - '&bWelcome'
  - '&bWelcome'
  - '&bWelcome'
  - '&bWelcome'
  - ''
  - '&6${viewer name}'
  - '&6${viewer name}'
  - '&6${viewer name}'
  - '&6${viewer name}'
  - '&6${viewer name}'
  - '&6${viewer name}'
  - '&6${viewer name}'
  - '&6${viewer name}'
  ```

  Text to show above the tablist. This requires client version 1.8 or higher.

* `headerAnimationUpdateInterval: 0.25`

  The interval in seconds after which the header animation is updated.

* **Footer**
  
  ```
  footer:
  - "&eWebsite: &4www.example.com\n&eTeamspeak: &4ts3.example.com"
  ```

  Text to show below the tablist. This requires client version 1.8 or higher.

* `footerAnimationUpdateInterval: 0.5`

  The interval in seconds after which the footer animation is updated.

* **Custom placeholders**
  
  ```yaml
  customPlaceholders:
    ...
  ```
  See [Custom Placeholders](CustomPlaceholders).

* **Player sets**
  
  ```yaml
  playerSets:
    global:
      filter: "true"
      hiddenPlayers: VISIBLE_TO_ADMINS
    ...
  ```
  See [Player sets](PlayerSets).

##### Tab list type option

* `type: FIXED_SIZE`
  
  This can be set to `FIXED_SIZE` or `DYNAMIC_SIZE`.
  
  The `FIXED_SIZE` option gives you a tab list (with fixed size) that looks a bit like the pre 1.8 tab list. It allows
   for custom slots to display additional information to the player.
  
  The `DYNAMIC_SIZE` option is a bit like the vanilla tab list. It changes its size to adjust to the amount of players
   online. However it does not allow for custom slots.

#### `FIXED_SIZE` specific tab list options

* `size: 60`

  Size of the tab list.

  Possible values:

  | Size | Columns | Rows |
  | ---- | ------- | ---- |
  | 20   | 1       | 20   |
  | 30   | 2       | 15   |
  | 40   | 2       | 20   |
  | 60   | 3       | 20   |
  | 80   | 4       | 20   |

  __Important:__ If you have 1.7 or older clients this should match the tab_size configured in BungeeCords config.yml.

* `defaultIcon: "colors/dark_gray.png"`

  Icons in the tab list are a feature which has been added in Minecraft version 1.8. You won't see them using older 
   clients. This option is used to set the icon for all slots which are not used by any of the components configured below.
  
  You have two options:

  1. You can set this to the name of a 8x8 pixel .png file you saved in the heads folder, e.g. `colors/blue.png`

  2. Set it to a player name or uuid. You can set this to a name which doesn't belong to player to save bandwidth/ see random skins. See <http://www.reddit.com/r/MinecraftHeads/comments/1m1s0g/official_heads_made_by_mojang_marc/> for cool skins/heads.

* `defaultPing: 1000`

  This option is used to set the ping for all slots which are not used by any of the components configured below.

* **Components**
  
  ```yaml
  components: <List of components>
  ```
  
  The components are used to configure the actual content of the tab list. There are different components available for
   creating custom slots, adding players, creating animations, adding dynamic content, and a lot of other stuff. You can 
   find a [list of all components with detailed explanations here](Components).
  
  Here's a simple example:
  ```yaml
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
    - {text: "&e&n${server}&f&o (${server_player_count}):", icon: "colors/yellow.png", ping: 0}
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

#### `DYNAMIC_SIZE` specific tab list options

 * `playerSet: global`
   
   Selects which players will be added to the tab list.
   
 * `playerOrder: "vaultGroupInfo,alphabetically"`
   
   Determines the order of the players in the tab list. [More info](PlayerOrder)
   
 * `playerComponent: {text: "${player name}", icon: "${player skin}", ping: "${player ping}"}`
   
   Determines how a player will be presented in the tab list. Usually you will want to set this to `{text: "${player name}", icon: "${player skin}", ping: "${player ping}"}`, eventually adding a prefix. This can be set to a list of basic components to use more than one slot per player.