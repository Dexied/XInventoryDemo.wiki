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


If you move the BP_DemoItemPickupActor to a level, you will see these settings:

![image](https://user-images.githubusercontent.com/33525453/202835049-0755b538-dfc1-4021-a445-e6e999310c2a.png)

![image](https://user-images.githubusercontent.com/33525453/202835053-d47d2f1a-6535-4aab-9371-57415b3564e0.png)

Here you can specify which item will be in this PickupActor, and you can also specify InitAttributes that will set this item's default values.  InitAttributes will automatically find the variable named PropertyName and then set the value, if possible. 