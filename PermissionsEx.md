Integrating with PermissionsEx
==============================


Prerequisites
-------------
For BungeeTabListPlus to be able to hook into PermissionsEx you need to meet the
 following requirements:

 1. A __recent__ version of PermissionsEx is required.
 2. You need to install a __recent__ version of Vault on __all__ your Spigot/ Bukkit
    servers.
 3. You need to install BungeeTabListPlus_BukkitBridge on __all__ your Spigot/ Bukkit servers.
 4. In [config.yml](config.yml) set `permissionSource` to `BUKKIT`.

After that BungeeTabListPlus should be able to get permission information, group
 information and prefix/ suffix information from PermissionsEx.

You can use the following placeholders to display that information:

Placeholder | Explanation
 :---: | -----------
`{group}`<br />or<br />`{vault_group}`   | The primary group of a player. Read below for more information about how PermissionsEx determines the primary group of a player.  <br />It can be used either in the `playerLines` section of the config if you want to display the group of every player in the tab list, or in the `tabList` section if you just want to inform every player about hist own group.
`{prefix}`<br />or<br />`{vault_prefix}`   | The prefix of a player.  <br />It is intended to be used in the `playerLines` section of the config.
`{suffix}`<br />or<br />`{vault_suffix}`   | The suffix of a player.  <br />It is intended to be used in the `playerLines` section of the config.


The primary group
-----------------
All the placeholders above depend on PermissionsEx to pick the correct primary
 group. If you only assign one group to a player then you won't have any problems.
 But often it is required to assign multiple groups to a player. In these cases
 it often happens that the plugin doesn't choose the group you want as primary
 group. To fix this it is important to know how PermissionsEx determines the
 primary group of a player.

PermissionsEx chooses the primary group using the following rules:

 1. If you set the weight property of your groups, then groups with lower weight
    will take priority over groups with higher weight. The group with the lowest
    weight will be the primary group.
 2. If the weight property is not set, then the group which has been added first
    will be the primary group.

I strongly recommend you use the weight property to handle group priorities if
 you require to assign multiple groups to a player. Additionally if you want the
 players in the tab list to be sorted by the permission groups from PEX it is
 absolutely required that the weight property is set.


Sorting players in the tab list
-------------------------------
BungeeTabListPlus can sort players in the tab list based on the information from
 PermissionsEx. For this to work it is mandatory that you set the weight
 property for all your groups.

To sort the players BungeeTabListPlus will take the weight of the primary group
 of the player and then make players with lower weight appear above players with
 higher weight.

To enable sorting players using permission information edit `default.yml` and
 add `[sort=adminFirst]` to the `{fillplayers}` line in the `tabList` section. To
 do this in the provided default configuration you need to replace
```
- '{fillplayers}'
```
with
```
- '[sort=adminFirst]{fillplayers}'
```