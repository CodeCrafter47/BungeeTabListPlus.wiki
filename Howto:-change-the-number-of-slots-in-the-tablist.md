1.7 and older clients:
======================

To change the number of slots you have to change bungeecord's config file. When you have opened that you search for
```
  tab_size: 60
```

1.8 and newer clients:
======================

The size of the tab list is configured per tab list. Edit the `tab_size` option in default.yml and the other files in the `tabLists` folder.

Possible values:
================
`tab_size` represents the number of slots on the tablist of the client. You can set it to any value you want but I recommend the following:

tab_size | columns | rows
---------|---------|-----
20 | 1 | 20
30 | 2 | 15
40 | 2 | 20
60 | 3 | 20
80 | 4 | 20
100 | 5 | 20

**Note:** For 1.8 clients the maximum tab_size is 80.
The values listed above are the most common one's so I recommend using these.

After you've changed the tabsize you should adjust your configuration so that it still looks pretty. This is especially important if the number of columns has changed.