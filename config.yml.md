config.yml is the main configuration of the plugin
* `tablistUpdateIntervall: 5`

This is the time in seconds after which the tablist will resend to all players. You can also use values below 1, for example 0.1 will update the tablist 10 times per second. Setting this to -1 will disable continous updates of the tablist. Default value ist 5.
* `updateOnPlayerJoinLeave: true`

Whether the tablist should be updated when a player joins or leaves the network. Setting this to false can improve performance on big servers. Default is true but you might want to change this depending on your setup.
* `updateOnServerChange: true`

Whether the tablist should be updated when a player switches the server. Setting this to false can improve performance on big servers. Default is true but you might want to change this depending on your setup.
* `useScoreboardToBypass16CharLimit: true`

Setting this to true allows you to have more than 16 characters per Slot. Per default this is set to true and I recommend not changing this. This option is compatible with most other scoreboard plugins.
This works by creating a team for every slot which contains the text as prefix and suffix. Even thought teampackets are bigger than playerlistpackets, this shouln't increase you network traffic, since with this option less packets have to be send.
WARNING: if you are running the 1.8 protocol-build of bungeecord this setting is always enabled.
* `charLimit: -1`

This allows you to limit the number of characters shown in a slot. You can use this to avoid text too long for a slot.
Color codes do not count as a character; -1 means unlimited.
* `permissionSource: AUTO`

Allows you to decide where from BungeeTabListPlus should take information like nicknames prefix, suffix and group.
value | description
------|-----------
AUTO | take the best source
BUKKIT | take information from bukkit/vault
BUNGEEPERMS | take information from bungeeperms
BUNGEE | take group from bungee, prefix from config.yml
* `sendPing: true`

Whether the players ping should be updated on the tablist. Setting this to false will cause the ping to be full for all players. You might want to set this to false to reduce network traffic. I recommend setting this to true.
* `checkForUpdates: true`

If enabled BungeeTabListPlus will automatically check whether an update is available. You can see whether an update is available by typing `/btlp`. You have to download and install the update yourself.
* `notifyAdminsIfUpdateAvailable: true`

If this is enabled and the above is enabled, admins will get chat messages telling them that a new version of BungeeTabListPlus is available for download.

* serverAlias
```
serverAlias:
  server1: Spawn
  server2: Creative
  server3: PvP
```
You can define Nicknames for your servers here. These will be used by the {server} variable. This might be useful if you don't want your players to see the internal server name from bungeecord's config (server1 in the example). Instead they will see the nickname defined here (server1 replaced by Spawn). You can also use colorcodes for example &c is red.

* worldAlias
```
worldAlias:
  spawn:world: PvP
  spawn:hub: Spawn
  server2:world: Creative
```
Works similar to serverAlias. Alias are defined per server and world.

* prefixes
```
prefixes:
  default: ''
  vip: '&b[VIP]'
  admin: '&c[A] '
```
This allows you to set prefixes for players without using bungeeperms. You can asign a prefix to a permission group. These prefixes will be used if bungeeperms is not installed, or a user doesn't get a prefix from bungeeperms.

* excludeServers
```
excludeServers:
- server2
- server7
```
You can list some servers here which you want to use their own (the bukkit side) tablist. I recommend not to list any of your servers here if you don't know what you are doing. All players which are on one of the servers listed here will not see the tablist provided by this plugin and will instead see the local tablist of the server they are on.
* `autoExcludeServers: false`

When setting this to true BungeeTabListPlus attempts to automatically detect servers which have a modified tablist. Players on these servers will not see the tablist provided by this plugin and instead see the tablist provided by bukkit/spigot. This is set to false by default since it could be accidentially triggered by other tablist-modifiyng plugins like essentials nicknames / prefixes. You should only change this if you know what you are doing.
WARNING: This feature is not available on 1.8 protocol-builds of bungeecord.
* `pingDelay: -1`

Intervall (in seconds) at which to ping all the servers of the network to ckeck whether they're online. This is needed for the `{onlineState:SERVER}` variable. If you want to use that variable you have to set this to a positive value (e.g. 10). If you don't use that variable disable that feature by setting this config entry to -1.
* online text
```
online:
  text: '&2 ON'
```

This is the replacement for the `{onlineState:SERVER}` variable if the respective server is online.
* offline text
```
offline:
  text: '&c OFF'
```

This is the replacement for the `{onlineState:SERVER}` variable if the respective server is offline.

* `showPlayersInGamemode3: true`

Whether players in suspector mode should appear on the tablist.

* serverPrefixes
```
serverPrefixes:
  Minigames: '&8(&bM&8)'
  SkyBlock: '&8(&dS&8) '
```

You can use this to give prefixes to players based on the server they are connected to. The prefixes are inserted using the `{serverPrefix}` variable.