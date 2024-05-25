Items usually consists of 4 files

* **``ItemObject``** - This object usually stores replicated values, such as Item SkinID, Item Count, Iteam Health and other.

* **``CraftObject``** - This object is responsible for crafting the item. Here you can specify the necessary ingredients for ItemObject crafting.

* **``ItemPickupActor``** -  This actor is necessary so that the ItemObject can be in the world (for example, so that it can be picked up by the player).

* **``CraftPickupActor``** -  This actor is necessary so that the CraftObject can be in the world (for example, so that it can be picked up by the player).

![image](https://user-images.githubusercontent.com/33525453/173150334-24744fed-3116-4c54-9be1-12748ae833c5.png)

![line](https://user-images.githubusercontent.com/33525453/173145473-acfffbce-218a-4ca0-912f-504e5cb3dae9.png)

Usually you must initially create categories of items (for example: weapons, clothing, food, water, resources). Then the items will look like this


![line](https://user-images.githubusercontent.com/33525453/173145473-acfffbce-218a-4ca0-912f-504e5cb3dae9.png)

**In UE5.1 it will look like this**

* ItemObject
* * WeaponItemObject
* * *  KnifeWeaponItemObject
* * * *  YellowKnifeWeaponItemObject
* * * *  RedKnifeWeaponItemObject
* * *  SwordWeaponItemObject
* * * *  YellowSwordWeaponItemObject
* * *  AxeWeaponItemObject

* * ClothingItemObject
* * * HatClothingItemObject
* * * ShoesClothingItemObject
* * * * RedShoesClothingItemObject
* * * * BlueShoesClothingItemObject