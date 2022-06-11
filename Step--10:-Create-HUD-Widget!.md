
Let's create a new widget and name it ``W_DemoBag``.

* ![image](https://user-images.githubusercontent.com/33525453/173206658-be2e4b95-e4de-46fe-b9a6-2a8b83bff877.png)
* ![image](https://user-images.githubusercontent.com/33525453/173206709-1ef9aa98-146a-4641-a1eb-b621823390e7.png)

![line](https://user-images.githubusercontent.com/33525453/173206717-829d126b-0ce7-4482-85f2-7e7c29f38f16.png)

Now open ``W_DemoHUD``. In the open window add ``CanvasPanel``

![13ss](https://user-images.githubusercontent.com/33525453/173206775-f2f0599c-c0bb-4557-b7b1-99a98d90f696.png)

![line](https://user-images.githubusercontent.com/33525453/173206717-829d126b-0ce7-4482-85f2-7e7c29f38f16.png)

Now find ``W_StoragePanel`` and drag it into the ``CanvasPanel``.

![14s](https://user-images.githubusercontent.com/33525453/173206813-70ff8045-51c2-4269-9dad-af18278d2b5d.png)

![line](https://user-images.githubusercontent.com/33525453/173206717-829d126b-0ce7-4482-85f2-7e7c29f38f16.png)

Check the box next to ``SizeToContent`` to display the panel correctly.

![15s](https://user-images.githubusercontent.com/33525453/173206861-c0e3f2cc-7b63-491b-9a7e-77fd4372856e.png)

![line](https://user-images.githubusercontent.com/33525453/173206717-829d126b-0ce7-4482-85f2-7e7c29f38f16.png)

As you can see there are a lot of settings here, I set these values.

![image](https://user-images.githubusercontent.com/33525453/173206900-e4793bca-bf42-4e8a-80f6-42d20d59b745.png)

![line](https://user-images.githubusercontent.com/33525453/173206717-829d126b-0ce7-4482-85f2-7e7c29f38f16.png)

Great. Let's compile and save everything. 

Now we need to open a blueprint of our character (I will open ``BP_DemoPlayerCharacter`` from this demo project).
You need to add this functionality, so you can show or hide the storage widget

![image](https://user-images.githubusercontent.com/33525453/173207053-53c90482-90ec-4d8a-bb1f-4cdf5f662797.png)

***

If you click on ``Play`` and then click on ``B``, you will have your storage widget open or closed.
![image](https://user-images.githubusercontent.com/33525453/173207108-aa81500a-4ef5-4b24-a8b0-2dd6b57d469e.png)

***

There are several panels in total. Let me tell you about each one.


1. ``W_StoragePanel`` - Needed to display the items from the StorageComponent.
![image](https://user-images.githubusercontent.com/33525453/173207466-8a65cfaa-e467-49b4-8188-b1140ef07762.png)

2. ``W_InventoryDropZone`` - This panel is needed so that you can drop items from the StorageComponent or CraftComponent.
![image](https://user-images.githubusercontent.com/33525453/173207550-784e0304-c937-4461-86be-cdf199be9b8e.png)

3. ``W_CraftCategoriesPanel`` - With this panel you can easily set up categories for crafting. Also, when you select an item for сraft, all panels ``W_CraftItemPanel`` will automatically show that item.
![image](https://user-images.githubusercontent.com/33525453/173207607-4bdb23fc-2734-443f-ba8a-308b49bf8c97.png)

4. ``W_CraftItemPanel`` - This panel displays detailed information about the craft. It automatically changes when the player selects a new item in ``W_CraftCategoriesPanel``.
![image](https://user-images.githubusercontent.com/33525453/173207713-45b3a22c-d143-4ade-b899-8d44b69e337a.png)

5. ``W_CraftQueuePanel`` - This panel displays the сraft queue. You can change the craft queue using drag and drop.
![image](https://user-images.githubusercontent.com/33525453/173207766-3fbd8986-5bc6-41eb-b9e0-9401db665918.png)


***

All these widgets are located in the ``Plugins/XInventory Content/Widgets/`` folder. You can open them and see how they work.  You don't have to use these widgets, but they usually work for most projects.

![image](https://user-images.githubusercontent.com/33525453/173207821-8ec16ab3-f145-4af0-9897-7273e7b8261d.png)


***
