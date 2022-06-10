Items usually consists of 4 files

* **``ItemObject``** - This object usually stores replicated values, such as Item SkinID, Item Count, Iteam Health and other.

* **``ItemData``** - This object stores immutable information, such as MaxCombineCount, ItemTexture, ItemMesh and others. This object is also stored inside ItemObject, in the variable ItemData.

* **``CraftObject``** - This object is responsible for crafting the item. Here you can specify the necessary ingredients for ItemObject crafting.

* **``ItemPickupActor``** -  This actor is necessary so that the ItemObject can be in the world (for example, so that it can be picked up by the player).