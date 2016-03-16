config.yml is the main configuration of the plugin
* `tablistUpdateIntervall: 1.0`

  This is the time in seconds after which the tablist will resend to all players. You can also use values below 1, for example 0.1 will update the tablist 10 times per second. Setting this to -1 will disable periodical updates of the tablist. Default value ist 1.
* `updateOnPlayerJoinLeave: true`

  Whether the tablist should be updated when a player joins or leaves the network. Setting this to false can improve performance on big servers. Default is true but you might want to change this depending on your setup.
* `updateOnServerChange: true`

  Whether the tablist should be updated when a player switches the server. Setting this to false can improve performance on big servers. Default is true but you might want to change this depending on your setup.
* `useScoreboardToBypass16CharLimit: true`

  This is relevant for 1.7 and older minecraft clients.

  Setting this to true allows you to have more than 16 characters per Slot. Per default this is set to true and I recommend not changing this. This option is compatible with most other scoreboard plugins.
* `charLimit: -1`

  This allows you to limit the number of characters shown in a slot. You can use this to avoid text too long for a slot.

  Color codes do not count as a character; -1 means unlimited. I recommend you don't change this.
* `permissionSource: AUTO`

  Allows you to decide where from BungeeTabListPlus should take information like nicknames prefix, suffix and group.

  | value | description |
  | ------| ----------- |
  AUTO | take the best source
  BUKKIT | take information from bukkit/vault
  BUKKITPERMISSIONSEX | take information from bukkit/pex
  BUNGEEPERMS | take information from bungeeperms
  BUNGEE | take group from bungee, prefix from config.yml

  For most use cases auto is the best option so I recommend you don't change this.
* `showPlayersInGamemode3: true`

  Whether players which are in spectator mode should be shown in the tab list.
* `checkForUpdates: true`

  If enabled BungeeTabListPlus will automatically check whether an update is available. You can see whether an update is available by typing `/btlp`. You have to download and install the update yourself.
* `notifyAdminsIfUpdateAvailable: true`

  If this is enabled and the above is enabled, admins will get chat messages telling them that a new version of BungeeTabListPlus is available for download.
* `automaticallySendBugReports: true`

  If this is set to true and the plugin encounters an issue a bug report is sent automatically.
* ```
  serverAlias:
    server1: Spawn
    server2: Creative
    server3: PvP
  ```
  You can define Nicknames for your servers here. These will be used by the {server} variable. This might be useful if you don't want your players to see the internal server name from bungeecord's config (server1 in the example). Instead they will see the nickname defined here (server1 replaced by Spawn). You can also use color codes for example &c is red.

  If two servers have the same alias the plugin will group the together if it's configured to group players by server.

* ``` 
  worldAlias:
    spawn:world: PvP
    spawn:hub: Spawn
    server2:world: Creative 
  ```
  Works similar to serverAlias. Alias are defined per server and world.

* ```
  serverPrefixes:
    SkyBlock: '&8(&dS&8)'
    Minigames: '&8(&bM&8)'
  ```
  You can set per server prefixes here. The prefixes can be used by using the {serverPrefix} variable.

* ``` 
  prefixes:
    default: ''
    vip: '&b[VIP]'
    admin: '&c[A] ' 
  ```
  This allows you to set prefixes for players without using BungeePerms or a Bukkit side permission plugin. You can assign a prefix to a permission group.

  Even if BungeePerms is installed or prefixes from a Bukkit side permission plugin is available the plugin will preferably use the prefixes defined here.

* `pingDelay: -1`
  This is only relevant for the {onlineState} variable which shows whether a server of your network is currently online or offline. To know whether a server is online or offline the plugin needs to periodically ping all your servers. You can choose the interval (in seconds) it does so here. To disable the feature set `pingDelay` to -1.

* `online-text: '&2 ON'`
  This is only relevant for the {onlineState} variable which shows whether a server of your network is currently online or offline. This defines the replacement for the {onlineState} variable if the server is online.

* `offline-text: '&c OFF'`
  This is only relevant for the {onlineState} variable which shows whether a server of your network is currently online or offline. This defines the replacement for the {onlineState} variable if the server is offline.

* ```
  fakePlayers:
  - Herobrine
  - Notch
  ```
  In this part of the config you can define a list of "fake" players. They will randomly appear on the tab list. Per default this is an empty list and you should't change it.

  To disable fake players set it to the following(default):
  ```
    fakePlayers: []
    ```

* ```
  excludeServers:
  - server2
  - server7
  ```
  You can list some servers here which you want to use their own (the Bukkit side) tablist. I recommend not to list any of your servers here if you don't know what you are doing. All players which are on one of the servers listed here will not see the tab list provided by this plugin and will instead see the local tablist of the server they are on.

* ```
  hiddenServers:
  - server3
  - server9
  ```
  Servers which you wish to hide from the global tab list.

  Note that this is different from excludeServers above. This hides all players on the hidden servers from appearing on the tablist, whereas excluded servers' players are still on the BungeeTabListPlus tablist, but they do not see the global tab list

* ```
  hiddenPlayers:
  - CodeCrafter47
  - d9935dff-9702-404b-9d44-8efd35b0928d
  ```
  Players which you which to be permanently hidden from the tab list. You can also use uuids here. Note that players with the `bungeetablistplus.seevanished` permission will still see these hidden players in their tab list.

* `autoExcludeServers: false`

  When setting this to true BungeeTabListPlus attempts to automatically detect servers which have a modified tablist. Players on these servers will not see the tablist provided by this plugin and instead see the tablist provided by bukkit/spigot. This is set to false by default since it could be accidentally triggered by other tablist-modifying plugins like essentials nicknames / prefixes. You should only change this if you know what you are doing.

  **Important:** This feature only works for 1.7 and older minecraft clients.
  **Important:** This feature is not available on 1.8 protocol-builds of BungeeCord.

* `time-zone: Europe/Berlin`
  This is the time zone to use for the {time} variable. It can be full name like `America/Los_Angeles` or a custom id like `GMT+8`.