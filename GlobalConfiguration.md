Some global options can be configured in config.yml. Here's a list of all options with detailed description:

* `tablistUpdateInterval: 1.0`

  This is the time in seconds after which the tablist will updated to all players. You can also use values below 1, for example 0.1 will update the tablist 10 times per second. Setting this to -1 will disable periodical updates of the tablist. Default value ist 1.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**
  
* `updateOnPlayerJoinLeave: true`

  Whether the tablist should be updated when a player joins or leaves the network. Setting this to false can improve performance on big servers. Default is true but you might want to change this depending on your setup.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**
  
* `updateOnServerChange: true`

  Whether the tablist should be updated when a player switches the server. Setting this to false can improve performance on big servers. Default is true but you might want to change this depending on your setup.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**
  
* `charLimit: -1`

  This allows you to limit the number of characters shown in a slot. You can use this to avoid text too long for a slot.

  Color codes do not count as a character; -1 means unlimited. I recommend you don't change this.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**
  
* `permissionSource: AUTO`

  Allows you to decide where from BungeeTabListPlus should take information like nicknames prefix, suffix and group.

  | value | description |
  | ------| ----------- |
  AUTO | take the best source
  BUKKIT | take information from bukkit/vault
  BUNGEEPERMS | take information from bungeeperms
  BUNGEE | take group from bungee, prefix from config.yml

  For most use cases auto is the best option so I recommend you don't change this.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**

* `showPlayersInGamemode3: true`

  Whether players which are in spectator mode should be shown in the tab list.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**
  
* `checkForUpdates: true`

  If enabled BungeeTabListPlus will automatically check whether an update is available. You can see whether an update is available by typing `/btlp`. You have to download and install the update yourself.
  
* `notifyAdminsIfUpdateAvailable: true`

  If this is enabled and the above is enabled, admins will get chat messages telling them that a new version of BungeeTabListPlus is available for download.
  
* `automaticallySendBugReports: true`

  If this is set to true and the plugin encounters an issue a bug report is sent automatically.
  
* **Server alias**
  
  ```
  serverAlias:
    server1: Spawn
    server2: Creative
    server3: PvP
  ```
  You can define Nicknames for your servers here. These will be used by the {server} variable. This might be useful if you don't want your players to see the internal server name from bungeecord's config (server1 in the example). Instead they will see the nickname defined here (server1 replaced by Spawn). You can also use color codes for example &c is red.

  If two servers have the same alias the plugin will group the together if it's configured to group players by server.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**

* **World alias**
  
  ``` 
  worldAlias:
    spawn:world: PvP
    spawn:hub: Spawn
    server2:world: Creative 
  ```
  Works similar to serverAlias. Alias are defined per server and world.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**

* **Server prefixes**
  
  ```
  serverPrefixes:
    SkyBlock: '&8(&dS&8)'
    Minigames: '&8(&bM&8)'
  ```
  You can set per server prefixes here. The prefixes can be used by using the {serverPrefix} variable.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**

* **Prefixes**
  
  ``` 
  prefixes:
    default: ''
    vip: '&b[VIP]'
    admin: '&c[A] ' 
  ```
  This allows you to set prefixes for players without using BungeePerms or a Bukkit side permission plugin. You can assign a prefix to a permission group.

  Even if BungeePerms is installed or prefixes from a Bukkit side permission plugin is available the plugin will preferably use the prefixes defined here.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**

* `pingDelay: -1`
  This is only relevant for the {onlineState} variable which shows whether a server of your network is currently online or offline. To know whether a server is online or offline the plugin needs to periodically ping all your servers. You can choose the interval (in seconds) it does so here. To disable the feature set `pingDelay` to -1.

* `online-text: '&2 ON'`
  This is only relevant for the {onlineState} variable which shows whether a server of your network is currently online or offline. This defines the replacement for the {onlineState} variable if the server is online.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**

* `offline-text: '&c OFF'`
  This is only relevant for the {onlineState} variable which shows whether a server of your network is currently online or offline. This defines the replacement for the {onlineState} variable if the server is offline.
  
  **This option has been removed as of BungeeTabListPlus version 2.8.0.**

* **Fake players**
  
  ```
  fakePlayers:
  - Herobrine
  - Notch
  ```
  In this part of the config you can define a list of "fake" players. They will randomly appear on the tab list. Per default this is an empty list and you should't change it.

  To disable fake players set it to the following(default):
  ```
    fakePlayers: []
    ```

* **Excluded servers**
  
  ```
  excludeServers:
  - server2
  - server7
  ```
  You can list some servers here which you want to use their own (the Bukkit side) tablist. I recommend not to list any of your servers here if you don't know what you are doing. All players which are on one of the servers listed here will not see the tab list provided by this plugin and will instead see the local tablist of the server they are on.

* **Hidden servers**
  
  ```
  hiddenServers:
  - server3
  - server9
  ```
  Servers which you wish to hide from the global tab list.

  Note that this is different from excludeServers above. This hides all players on the hidden servers from appearing on the tablist, whereas excluded servers' players are still on the BungeeTabListPlus tablist, but they do not see the global tab list

* **Hidden players**
  
  ```
  hiddenPlayers:
  - CodeCrafter47
  - d9935dff-9702-404b-9d44-8efd35b0928d
  ```
  Players which you which to be permanently hidden from the tab list. You can also use uuids here. Note that players with the `bungeetablistplus.seevanished` permission will still see these hidden players in their tab list.

* `time-zone: Europe/Berlin`
  This is the time zone to use for the {time} variable. It can be full name like `America/Los_Angeles` or a custom id like `GMT+8`.

* **Custom placeholders**
  
  ```yaml
  customPlaceholders:
    ...
  ```
  See [Custom Placeholders](CustomPlaceholders).