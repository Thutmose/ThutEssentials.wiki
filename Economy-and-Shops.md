# How to make and use Sign Shops in the economy section of ThutEssentials

![sample selling item shop](https://media.discordapp.net/attachments/243868012329959424/689589312249004111/unknown.png?width=526&height=702)

## Basic Shop Layout

A shop consists of at minimum 3 object, and at maximum 5.

### The three required objects are as follows:

1)  An item frame
2)  An item in said frame - this item will be what the shop tries to buy/sell (unless is set to recycle)
3)  A sign below said frame

This sign will control the type of shop, as well as the number of items used, and the amount of currency per transaction.

### The lines on the sign are read as follows:

1)  Shop tag, these are defined below
2)  The number of items to buy/sell
3)  whatever you want can be on this line
4)  The amount of currency for this transaction

### If your shop is not an infinite shop, it will require the following

-  A chest or other inventory to buy/sell from
-  Optionally a second sign to point towards that chest (this can be removed after making the shop)

The formatting on the second sign, is the relative coordinates of the chest from it, in the example screenshot, the sign has `0,-1,0`, which points directly below it, which is where the chest is located. If this sign is not present when the shop is created, the chest will be looked for directly below the sign.

## Creating a shop

To create a shop, first rename a stick (or any other object with no right-click function) to `Shop` (for a player shop or `InfShop` (for an infinite shop). This stick can then be used to right click an item frame to attempt to make the sign below it into a shop.

If your stick's name contains `noTag`, then any nbt data on the items will be ignored for the transaction

## Types of shops

-  `Buy` - this shop will buy specific items from the player
-  `Sell` - this shop will sell items from the player
-  `Recycle` - this shop will buy any items from the player

## Sign First lines tags for shops

-  `Buy` shops are default, so if nothing else matches, it will be a Buy shop
-  `Sell` must have their first line match one of the entries in `sellTags` in the config file
-  `Recylce` must match an entry in `recycleTags` in the config file

If your config file does not have those lists, then it is for an older version, and you must use `Sell` or `Recycle`.