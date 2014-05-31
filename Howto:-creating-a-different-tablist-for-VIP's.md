First you need VIP's. Create a group called VIP, if you haven't done that already. You should give this group some permissons as you like and add some players to it. If using bungeeperms you might set a prefix like `&b[VIP]&r`.

Second step: go into your plugins folder, open the BungeeTabListPlus folder, open the tabLists folder.
Now you make a copy of `default.yml` and name it `vip.yml`. Actually you can give it every name you want to, as long as it has the ending `.yml`.

Now you open `vip.yml` and edit. The most important thing is to change `showTo: all` into `showTo: 'group:VIP'`. After you've done that you can change the design so that it looks like a VIP tablist.

Restart bungeecord or use the `/BungeeTabListPlus reload` command and voilà, you've created a special tablist for VIP's. 