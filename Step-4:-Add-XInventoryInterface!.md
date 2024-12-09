XInventoryInterface is needed so that the XInventoryManagerComponent can interact with the StorageComponent or CraftComponent. You can use this interface to create your own rules, such as whether or not a player can use a specific StorageComponent.

So let's open your character or pawn again. Then click on ClassSettings.

![image](https://user-images.githubusercontent.com/33525453/172955298-3813e17f-627d-4098-8dab-e9ba6b29699d.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

Now add XInventoryInterface to the right side of the Details panel.

![image](https://user-images.githubusercontent.com/33525453/172955541-bcb42297-9d4f-4724-a77f-f4f3ea016749.png)

***

After that click on Compile and then on Save.

![image](https://user-images.githubusercontent.com/33525453/172955633-e2f0cedf-4ab1-4168-86a6-30e242bfcec0.png)

![line](https://user-images.githubusercontent.com/33525453/172955363-a61a87c2-ca90-41f9-9da7-0343e5c1d1ec.png)

Great, now you can see the list of functions you need to override in your character or pawn

![image](https://github.com/user-attachments/assets/93575454-be6b-430d-830e-04a4982e46ae)

***

**``IsCanUseStorage``**  -  This function determines whether this character or pawn can use this StorageComponent. As an example, let's say that our character can use the BP_BagStorageComponent that we made and added. 

Example:

![image](https://github.com/user-attachments/assets/0197557f-2adb-4731-945a-80327fe32614)



***

**``GetXInventoryComponents``**  - This function will allow XInventoryManagerComponent to get StorageComponents.

Example:

![image](https://github.com/user-attachments/assets/9bc1d1ca-55b6-488a-8b33-30207a06a5d0)

***

**``GetDropItemRotation``**  - indicate the rotation of the item when it will drop from storage

* ![image](https://user-images.githubusercontent.com/33525453/172958233-f7e3514e-a4cb-4809-a7c6-cc7bef29b59e.png)

* ![image](https://user-images.githubusercontent.com/33525453/172958404-98878c05-4adf-4975-b75d-0672ed5c6193.png)

***

**``GetDropItemLocation``**  - indicate the location of the item when it will drop from storage

* ![image](https://user-images.githubusercontent.com/33525453/172958465-ce9db7a2-a239-4617-8249-43eac8f71206.png)

***


