To change the number of slots you have to change bungeecord's config file. When you have opened that you search for
```
  tab_size: 60
```
This value is the number of slots on the tablist of the client. You can set it to any value you want but I recommend the following:

tab_size | columns | rows
---------|---------|-----
20 | 1 | 20
30 | 2 | 15
40 | 2 | 20
60 | 3 | 20
80 | 4 | 20
100 | 5 | 20

*Note:* tab_size > 60 requires client version 1.7.5 or higher. If you 1.8 clients you should set the tab_size to 80.
The values listed above are the most common one's so I recommend using these.

After you've changed the tabsize you should adjust your configuration so that it still looks pretty. This is especially important if the number of columns has changed.