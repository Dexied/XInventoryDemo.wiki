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

With the parent class, you can then define the type of your item:

![image](https://github.com/user-attachments/assets/53c45d70-553a-4464-ae9b-5908fb06e8a9)


***

Create some items from BP_ResourceItemObject, for example I made Cloth and Wood

![image](https://github.com/user-attachments/assets/4ba8ff47-a465-49d6-9762-d9a8b228beb0)

***

Create a DataAsset from BP_ResourcesItemData:

![image](https://github.com/user-attachments/assets/fd95640f-00ce-4a69-8502-e80a13fd8d7a)

![image](https://github.com/user-attachments/assets/d780ad41-1035-4c67-8ff4-fecdc68f9372)

![image](https://github.com/user-attachments/assets/36c0ef85-70d3-47bd-85f9-33fcfeb634e1)

***

Open BP_WoodItemObject and BP_ClothItemObject Blueprints and specify your DataAssets (BP_WoodItemData, BP_ClothItemData) 

![image](https://github.com/user-attachments/assets/30d39705-fd23-469f-abc4-bccb24280274)

![image](https://github.com/user-attachments/assets/399b0bcc-cb78-43e2-90a6-344a74cfbcb6)

***

Open BP_WoodItemData and BP_ClothItemData and specify item name, texture, mesh and other settings:

![image](https://github.com/user-attachments/assets/896497e3-63c2-421c-8b06-48c62b4c282d)

![image](https://github.com/user-attachments/assets/05ecd512-ce58-48ea-8fd4-b0640ef6ea68)

***

Now if you move your Blueprint Pickup Actor to a level and specify InitXInventoryItemObjectClass, you will see your model!

![image](https://github.com/user-attachments/assets/1a21d5b5-6c26-4ce4-90e0-4132712fa34e)

***

You can also specify InitAttributes in your PickupActor on a level, such as ItemCount! Attributes automatically find variables and set values in them before BeginPlay! 

![image](https://github.com/user-attachments/assets/bd245cd6-e18a-4a46-83d5-2862877c7de6)

***

In your XInventoryItemObject Blueprint you can change some rules, like whether objects can be combined, or what should happen after combining items, etc! By default, items can be combined if their classes are the same!

![image](https://github.com/user-attachments/assets/8847a28b-7949-429c-b9f9-5c7685282259)
