**XInventoryPickupActor - this actor is necessary so that your item can exist in the world, for example, when you drop item from your XInventoryComponent.**

***

Create a Blueprint from XInventoryPickupActor:

![image](https://github.com/user-attachments/assets/cd59712a-3747-44ee-957f-6792a4e21061)

***

Add StaticMesh as a RootComponent to your Blueprint:

![image](https://github.com/user-attachments/assets/cf3b7e0e-3ab4-4b6d-8294-ce61958cf6e1)

***

Call the OnRep_XInventoryItemObject function and add this code there:

![image](https://github.com/user-attachments/assets/0ec2b9f4-8637-4ab3-8688-0961d47fb392)

As you can see, if this Actor has an XInventoryItemObject, it will automatically load the static mesh

***

Call the OnRep_XInventoryItemObject function on BeginPlay:

![image](https://github.com/user-attachments/assets/641cf8ea-aa8a-44f6-ad0b-2abdd1479dc8)

***

You can also add this code to the ConstructionScript so that you can see in the editor which object will appear in your editor:

![image](https://github.com/user-attachments/assets/81f8eafb-6a6c-4705-9db3-e521df5501a9)

![image](https://github.com/user-attachments/assets/d81ab1e0-ab1d-4614-b2c2-999e432040d6)

***

You can now make interactions with this Pickup actor, such as having the player pick up items that are lying on the ground:

![image](https://github.com/user-attachments/assets/238173b5-969d-41c8-8ab6-ef9a49b931bb)

***
