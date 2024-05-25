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

Now create a new folder called ``Apple``.

![image](https://user-images.githubusercontent.com/33525453/173162178-6224c135-0643-4655-959f-bef60d1c521d.png)

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

In this folder we will create our new item ``Apple``

***  

* ![image](https://user-images.githubusercontent.com/33525453/173162401-6abc01ab-7907-4de2-940d-017dd06780b4.png)
* ![image](https://user-images.githubusercontent.com/33525453/173162454-87d83eda-bbb1-4bae-bc87-f99197f379a5.png)

I will call this blueprint ``BP_AppleItemObject``

![image](https://user-images.githubusercontent.com/33525453/173162528-86d0edc9-c238-43fc-acb2-45007f61c4d6.png)

Inside this BP_AppleItemObject you can specify ItemCount, Texture, Icon etc.

***

![line](https://user-images.githubusercontent.com/33525453/173147375-65f55488-34fc-43d5-891d-2299922a2dcb.png)

You can also drag the BP_DemoItemPickupActor, which we created in step 7, to the level and specify our BP_AppleItemObject in the settings there.

* ![12s](https://user-images.githubusercontent.com/33525453/173206512-86fda7e6-8252-41ab-a569-0012c015fa50.png)
* ![image](https://user-images.githubusercontent.com/33525453/173206528-8ca42fe0-8354-47e1-9e5d-844f10eff0ba.png)

Now when the game starts, this PickupActor that you moved to the level will store the ItemObject of the apple.

![image](https://user-images.githubusercontent.com/33525453/173206577-a48ffb30-cf8e-4d4e-a24a-2ce441525696.png)


***

Compile all the Blueprints and save them and go to the next step.