ItemPickupActor - this actor is necessary so that your item can exist in the world, for example, when you drop it from your StorageComponent.

![line](https://user-images.githubusercontent.com/33525453/173057599-ec31b064-3589-4232-a260-e94b63460871.png)

In ContentBrowser, click on Settings and select ShowPluginContent to display the content that is in the plugin

![image](https://user-images.githubusercontent.com/33525453/173058147-99d89ef7-08a8-46ae-9e86-45fab806a0ec.png)

![line](https://user-images.githubusercontent.com/33525453/173057599-ec31b064-3589-4232-a260-e94b63460871.png)

After that, open the Plugins/XInventoryContent/Blueprints folder

![image](https://user-images.githubusercontent.com/33525453/173058322-6cf9505f-a5d0-4974-af4d-ffe6f1a534f7.png)

![line](https://user-images.githubusercontent.com/33525453/173057599-ec31b064-3589-4232-a260-e94b63460871.png)

Now you can see here BP_ItemPickupActor - I made this Actor for you to make it easier to understand how to create your own Pickup actors

![image](https://user-images.githubusercontent.com/33525453/173058561-8a11daf4-a3d0-4702-997a-64938fc7e76a.png)

![line](https://user-images.githubusercontent.com/33525453/173057599-ec31b064-3589-4232-a260-e94b63460871.png)

If you open BP_ItemPickupActor, you will see that there is Event_OnRepItemObject event. This event is called automatically at BeginPlay and when ItemObject changes. As an example, I made it so that after changing the ItemObject we will change the mesh of our PickupActor.

![image](https://user-images.githubusercontent.com/33525453/173058972-a0181aec-4511-4d82-b2c2-55bec5317882.png)

![line](https://user-images.githubusercontent.com/33525453/173057599-ec31b064-3589-4232-a260-e94b63460871.png)

![line](https://user-images.githubusercontent.com/33525453/173057599-ec31b064-3589-4232-a260-e94b63460871.png)

So. Let's create our own ItemPickupActor

* ![image](https://user-images.githubusercontent.com/33525453/173068395-0ad7401e-1d18-4536-a5a4-943060d8c8f7.png)

Let's inherit it from the BP Item Pickup Actor, since it already has a ready-to-use functionality. In the future, you can inherit directly from ItemPickupActor.

* ![image](https://user-images.githubusercontent.com/33525453/173068538-6fc9f0d8-b7b9-4885-8e1e-a0a9338ced05.png)

I will name it BP_DemoItemPickupActor

* ![image](https://user-images.githubusercontent.com/33525453/173068936-6897a990-c51b-42ce-97f8-200efc64e726.png)

![line](https://user-images.githubusercontent.com/33525453/173057599-ec31b064-3589-4232-a260-e94b63460871.png)

Now we need to open our XInventoryManagerComponent (which we created in step 5) and set the default value in ClassDefaults.

* ![image](https://user-images.githubusercontent.com/33525453/173069320-35a45d50-0f46-41c8-beb1-640c69cbb634.png)

* ![image](https://user-images.githubusercontent.com/33525453/173069385-98f22fdc-4090-4f2d-9d60-4059ac6d65a9.png)

In ItemPickupActorClass set our created BP_DemoItemPickupActor
* ![image](https://user-images.githubusercontent.com/33525453/173069435-b326c924-5ce9-47a9-93bf-201230caa6e4.png)


