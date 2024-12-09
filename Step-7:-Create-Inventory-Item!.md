To create an item, you must create a Blueprint from XInventoryItemObject:

![image](https://github.com/user-attachments/assets/fd13a7f4-141c-4133-83f7-eb3895d3fdcb)

***

Then create a Blueprint from the XInventoryItemData:

![image](https://github.com/user-attachments/assets/f02d942e-b6dc-45a1-a0f2-80d4871f527d)

***

![image](https://github.com/user-attachments/assets/333b1100-cfa9-4389-834d-81953c05e857)

I usually create two base classes from which items will then be inherited!

For example:

* ResourcesItemObject (This is a blueprint from XInventoryItemObject)
* * * * RockItemObject (This is a blueprint from ResourcesItemObject)
* * * * WoodItemObject (This is blueprint from ResourcesItemObject)

* ResourcesItemData (This is a blueprint from XInventoryItemData)
* * * RockItemData (This is data asset from ResourcesItemData)
* * * WoodItemData (This is data asset from ResourcesItemData)

![image](https://github.com/user-attachments/assets/329b9cd3-ba0c-4b11-b5d0-84d73a3cc9c3)

***
