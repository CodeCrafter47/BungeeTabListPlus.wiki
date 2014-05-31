There is a folder called `tabLists` and in this folder is one file called default.yml which contains the tablist layout. Seeing this you might wonder why there's a folder if there's only one file in it. This is because you can have multiple tablists. A second tablist is created by making a copy of default.yml and giving it another name (which has to end with `.yml`). After creating a new file you should edit it. Especially important is to change `showTo` which defines who will see a specific tablist.
_____________________________________________

* `showTo: 'all'`

This defines who will see the tablist. In `default.yml` this is `all` and you shouldn't change it. If you've created a copy of default.yml you should change this. Possible values are:

value | description
------|-------------
`player:<name>` | Only one player will see this tablist. You have to replace `<name>` by the name of the player. Example: `showTo: 'player:CodeCrafter47'`
`players:<name1>,<name2>` | shows a tablist to some players. You can have as many as you want, separate their names by comma.
`server:<name>` | All players on one specific server will see that tablist. Replace <name> by the name of the server
`servers:<name1>,<name2>` | same as above but allows for 2 or more servers
`group:<name>` | All players in a specific permission group will see this tablist. Replace <name> by the name of the group
`group:<name1>,<name2>,<name3>` | same as above but allows to have 2 or more groups seeing that tablist

* `groupPlayers: SERVER`

possible values: `SERVER` or `NONE`

defines whether all players should be listed at ones or whether they should be grouped by server.
If SERVER is chosen, for each server a copy of groupLines will be inserted at the place of {fillplayers} in the tabList

* `showEmptyGroups: false`

This is only effective if `groupPlayers` is set to `SERVER`.

If this is set to false empty servers won't show up in the tablist. If set to true empty servers will also be seen in the tablist.

* **groupLines**
