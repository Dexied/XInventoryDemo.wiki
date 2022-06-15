XInventoryInterface is needed so that the XInventoryManagerComponent can interact with the StorageComponent or CraftComponent. You can use this interface to create your own rules, such as whether or not a player can use a specific StorageComponent.

So let's open your character or pawn again. Then click on ClassSettings.

![image](https://user-images.githubusercontent.com/33525453/172955298-3813e17f-627d-4098-8dab-e9ba6b29699d.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

Now add XInventoryInterface to the right side of the Details panel.

![image](https://user-images.githubusercontent.com/33525453/172955541-bcb42297-9d4f-4724-a77f-f4f3ea016749.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

After that click on Compile and then on Save.

![image](https://user-images.githubusercontent.com/33525453/172955633-e2f0cedf-4ab1-4168-86a6-30e242bfcec0.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

Great, now you can see the list of functions you need to override in your character or pawn

![image](https://user-images.githubusercontent.com/33525453/172955872-a0978a1a-67a9-47f5-bfde-a52fe3ecb631.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

**``IsCanUseStorage``**  -  This function determines whether this character or pawn can use this StorageComponent. As an example, let's say that our character can use the BP_BagStorageComponent that we made and added.

* ![image](https://user-images.githubusercontent.com/33525453/172956507-a1eba15d-c167-4be2-9c41-d084b703c4ce.png)

* ![image](https://user-images.githubusercontent.com/33525453/172956620-e6c2c764-9b6e-49a0-a1a6-a1fae3d5b0e9.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

**``GetStorageComponents``**  - This function will allow XInventoryManagerComponent to get StorageComponents.

* ![image](https://user-images.githubusercontent.com/33525453/172957228-248d0915-ceba-4200-bbdb-d4f73e2a625b.png)

* ![image](https://user-images.githubusercontent.com/33525453/172957338-106f6f79-637c-4a48-b260-a83cf2ad93d6.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

**``GetStorageComponent``**  - This function will allow XInventoryManagerComponent to get StorageComponent.

* ![image](https://user-images.githubusercontent.com/33525453/172957444-283b6323-587b-40fb-b0b4-ddb368f96d25.png)

* ![image](https://user-images.githubusercontent.com/33525453/172957504-5123445e-bb0b-4616-a9f9-ed08617d704f.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

**``GetDropItemRotation``**  - indicate the rotation of the item when it will drop from storage

* ![image](https://user-images.githubusercontent.com/33525453/172958233-f7e3514e-a4cb-4809-a7c6-cc7bef29b59e.png)

* ![image](https://user-images.githubusercontent.com/33525453/172958404-98878c05-4adf-4975-b75d-0672ed5c6193.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

**``GetDropItemLocation``**  - indicate the location of the item when it will drop from storage

* ![image](https://user-images.githubusercontent.com/33525453/172958465-ce9db7a2-a239-4617-8249-43eac8f71206.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

**``IsCanUseCraft``** **``GetCraftComponents``** **``GetCraftComponent``** **``GetDropCraftRotation``** **``GetDropCraftLocation``** - these functions are identical to the previous functions, only made for CraftComponent.

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

**``GetXInventoryManagerComponent``**  - this function is for easier access to the XInventoryManagerComponent, for example when you want to get this component inside a widget.

![image](https://user-images.githubusercontent.com/33525453/172958812-b19b5d20-4605-4ff9-9564-eecc914713ab.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

**``IsSkinIDAvailable``**  - This function is used in some places. For example, when you call Server_CraftItem from XInventoryManagerComponent, this function will indicate if a certain SkinID is available to the player. Enable ``ReturnValue`` output variable.

![image](https://user-images.githubusercontent.com/33525453/173716359-06e5e2c5-e98a-48e2-8e4a-0d275172faa9.png)


