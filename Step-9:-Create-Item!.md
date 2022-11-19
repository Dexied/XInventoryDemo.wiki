So first, let's create a folder for our object. So first, let's create a folder for our items. I'm going to call this folder "Items".

![image](https://user-images.githubusercontent.com/33525453/173147066-309a3a50-7282-4369-bf89-1fa361e16b50.png)

After that I will create another folder inside this folder and name it "Food".

![image](https://user-images.githubusercontent.com/33525453/173147324-99dd4ed3-1d25-4208-9678-84db1db5f5f2.png)

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

Now open the "Food" folder and create two new Blueprints inside. 

The first Blueprint we will inherit from ItemObject.

* ![image](https://user-images.githubusercontent.com/33525453/173147580-d2ef5f7e-aaf9-4bc0-b8af-4c430bb117a8.png)

* ![image](https://user-images.githubusercontent.com/33525453/173147641-08c0b409-e6da-48f8-ad76-4ff84bd1341b.png)

I will call this blueprint "BP_FoodItemObject".

![image](https://user-images.githubusercontent.com/33525453/173147735-a638f20a-b308-49e4-b672-2d199fdfa6c6.png)

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

**REMOVED IN 5.1. All data is now stored in ItemObject.**

Now create a second blueprint here, which will be inherited from ItemData.

* ![image](https://user-images.githubusercontent.com/33525453/173147949-95c929fb-6a89-41cf-98bd-daba34a1e812.png)

* ![image](https://user-images.githubusercontent.com/33525453/173148008-f7413bdd-b37d-4ee3-ad27-55713f698a24.png)

I will call this Blueprint "BP_FoodItemData"

![image](https://user-images.githubusercontent.com/33525453/173148054-f342baba-c93c-449b-920c-ef791f4e5ef2.png)

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

Now open BP_FoodItemObject and create a function inside that will come in handy in the future.

I will call this function "GetCurrentFoodItemData"

* ![image](https://user-images.githubusercontent.com/33525453/173154022-d048db9b-2b5d-423f-b61f-3f5878ee9645.png)

* ![image](https://user-images.githubusercontent.com/33525453/173154097-6c830ee3-73c4-49b6-a41b-90a48bf4ef70.png)

***
For example: in the future, you can quickly get information about your Food item.

![image](https://user-images.githubusercontent.com/33525453/173154644-c29d23b0-7996-446e-89c9-e8e4b921d4f1.png)

***

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

Now let's open the blueprint ``BP_FoodItemData``. Inside we add a variable ``FoodPerUse`` which will be of type ``integer``.

![image](https://user-images.githubusercontent.com/33525453/173155849-ce509d63-ec9c-415c-a6d5-2ad0b33d5975.png)

***
For example, you can now quickly access this value using the previous function.

![image](https://user-images.githubusercontent.com/33525453/173156067-9171375e-9bf8-44e3-abb5-e1dc5df26fc7.png)

***

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

Now create a new folder called ``Apple``.

![image](https://user-images.githubusercontent.com/33525453/173162178-6224c135-0643-4655-959f-bef60d1c521d.png)

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

In this folder we will create our new item ``Apple``

***  

* ![image](https://user-images.githubusercontent.com/33525453/173162401-6abc01ab-7907-4de2-940d-017dd06780b4.png)
* ![image](https://user-images.githubusercontent.com/33525453/173162454-87d83eda-bbb1-4bae-bc87-f99197f379a5.png)

I will call this blueprint ``BP_AppleItemObject``

![image](https://user-images.githubusercontent.com/33525453/173162528-86d0edc9-c238-43fc-acb2-45007f61c4d6.png)

***

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

Now create a new blueprint from ``BP_FoodItemData``

* ![image](https://user-images.githubusercontent.com/33525453/173205431-0d0ca580-e123-4da4-9287-38f30bad5e68.png)

* ![image](https://user-images.githubusercontent.com/33525453/173205459-e6c63b64-bbd2-48d1-934d-8b94939bd7e3.png)

i  will name it ``BP_AppleItemData``

![image](https://user-images.githubusercontent.com/33525453/173205499-f41f4cb6-a645-40e6-b57b-b1643ee5de16.png)

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

You should have two files. 

![image](https://user-images.githubusercontent.com/33525453/173205646-393d08f7-f2b5-4d9c-b392-8b7202d09ae8.png)

In ``BP_AppleItemData`` you must set the default settings. Let's open it.  In the open window, click ClassDefaults and you will see the settings in the "Details" panel

* ![image](https://user-images.githubusercontent.com/33525453/173205732-fb135c2a-a99f-439f-9626-480f765fef8c.png)

* ![image](https://user-images.githubusercontent.com/33525453/173205856-59639d6a-27c4-4a55-bac9-e686e41d70c8.png)

***
I'm going to set values like this.

![image](https://user-images.githubusercontent.com/33525453/173205845-14a9ab85-97fc-4a28-afd4-bafdc7238680.png)

***

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

Now create a new DataAsset in the same folder

* ![image](https://user-images.githubusercontent.com/33525453/173206057-ff4be3ee-e8ad-44ba-9b10-c3d46f5a9377.png)

* ![image](https://user-images.githubusercontent.com/33525453/173206097-a7cc0131-0ba2-49be-894e-7fb1024028e2.png)

I will name it ``BP_AppleItemData_Default``

![image](https://user-images.githubusercontent.com/33525453/173206108-e12905e5-a887-486e-b675-bad4c6e3b8bd.png)

***
You should now have three files

![image](https://user-images.githubusercontent.com/33525453/173206116-46cba5c3-0a94-4153-9b13-3a31fb1978a2.png)

***

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

Now let's open the ``BP_AppleItemObject`` blueprint and click to ClassDefaults.

![image](https://user-images.githubusercontent.com/33525453/173206225-d9e12c17-6aa8-41eb-b29c-44577a1863a2.png)

You will see settings like this.

![image](https://user-images.githubusercontent.com/33525453/173206248-d2f82907-ea07-449e-9dda-9a597450ad37.png)

Let's add our DataAsset here.

![image](https://user-images.githubusercontent.com/33525453/173206269-214798c8-003e-483f-871e-ebbc6ed90261.png)

Now change ``None`` to ``0``, because only numbers can be here. This field is responsible for the skin ID. 

![image](https://user-images.githubusercontent.com/33525453/173206300-d7453eb4-fc39-48b6-8f92-2505a32106e4.png)

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

***
As an example, you can access this data in the future in this way!

![image](https://user-images.githubusercontent.com/33525453/173206367-822045e5-947e-4e64-acee-3fe1a0cef059.png)

***

You can also drag the BP_DemoItemPickupActor, which we created in step 7, to the level and specify our BP_AppleItemObject in the settings there.

* ![12s](https://user-images.githubusercontent.com/33525453/173206512-86fda7e6-8252-41ab-a569-0012c015fa50.png)
* ![image](https://user-images.githubusercontent.com/33525453/173206528-8ca42fe0-8354-47e1-9e5d-844f10eff0ba.png)

Now when the game starts, this PickupActor that you moved to the level will store the ItemObject of the apple.

![image](https://user-images.githubusercontent.com/33525453/173206577-a48ffb30-cf8e-4d4e-a24a-2ce441525696.png)


***

Compile all the Blueprints and save them and go to the next step.