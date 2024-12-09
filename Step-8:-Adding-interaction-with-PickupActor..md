First, let's create an interface that helps us interact with objects more easily.

Create new blueprint from ``Blueprint Interface``

![image](https://user-images.githubusercontent.com/33525453/174564219-6a5693c7-c3ad-40ab-be71-cc3e9243fb53.png)

![line](https://user-images.githubusercontent.com/33525453/174564331-fbeea3a0-6623-4a11-8638-13c2958674f8.png)

I will name it ``BP_DemoInteractionInterface``

![image](https://user-images.githubusercontent.com/33525453/174564504-3f1a30dd-3988-41f8-aa58-a10521fa653f.png)

![line](https://user-images.githubusercontent.com/33525453/174564331-fbeea3a0-6623-4a11-8638-13c2958674f8.png)

Open created interface and add function here. I will name this function ``OnPlayerInteractWithActor``

![image](https://user-images.githubusercontent.com/33525453/174564683-69ba6c14-f32e-4096-a793-8d5fda137af2.png)

![line](https://user-images.githubusercontent.com/33525453/174564331-fbeea3a0-6623-4a11-8638-13c2958674f8.png)

Then add input in this function. This function will be of type ``BP_DemoPlayerCharacter``, since we want to pass information about our character.

![image](https://user-images.githubusercontent.com/33525453/174564862-d622c2dc-9296-4c47-89b2-c3bdcd7ef2fd.png)

![line](https://user-images.githubusercontent.com/33525453/174564331-fbeea3a0-6623-4a11-8638-13c2958674f8.png)


Now open our character blueprint ``BP_DemoPlayerCharacter`` and create events. Note that the second function is RPC and is called on the server (RunOnServer).

![image](https://user-images.githubusercontent.com/33525453/174566079-25100a0a-d917-4785-a034-29d9f5a204b7.png)

![line](https://user-images.githubusercontent.com/33525453/174564331-fbeea3a0-6623-4a11-8638-13c2958674f8.png)

Now let's make it so that when we press the 'F' button we try to pick up an object.

* ![image](https://user-images.githubusercontent.com/33525453/174569228-cfe553bc-89c1-41dd-a9e7-dd73722f083d.png)

* ![image](https://user-images.githubusercontent.com/33525453/174566884-5c6bce6f-b471-48f6-b64c-0a491b1093e9.png)

![line](https://user-images.githubusercontent.com/33525453/174564331-fbeea3a0-6623-4a11-8638-13c2958674f8.png)

Now open our ItemPickupActor that we created in step 7 and go into ClassSettings there.
 
* ![image](https://user-images.githubusercontent.com/33525453/174567382-09b23a42-a588-4c0e-aacf-beb854fe5343.png)

Here you need to add your ``BP_DemoInteractionInterface`` in the ``Details`` panel

* ![image](https://user-images.githubusercontent.com/33525453/174567612-10588dae-d936-4d8a-80cd-018b03cb9611.png)

After that, click the ``Compile`` button

![image](https://user-images.githubusercontent.com/33525453/174567911-3306f66c-7d62-4cca-8ef1-5d3ba1d76879.png)

![line](https://user-images.githubusercontent.com/33525453/174564331-fbeea3a0-6623-4a11-8638-13c2958674f8.png)

Great, now let's override the function here from the interface ``OnPlayerInteractWithActor``

* ![image](https://user-images.githubusercontent.com/33525453/174568306-a460a29f-d686-4485-bd4c-7b682156d9d2.png)

* ![image](https://user-images.githubusercontent.com/33525453/174568418-2f602866-c921-4873-be9e-d52f03b328d8.png)

![line](https://user-images.githubusercontent.com/33525453/174564331-fbeea3a0-6623-4a11-8638-13c2958674f8.png)

Now we need to add Item from the ``ItemPickupActor`` to the ``StorageComponent`` that is in our player.

* ![image](https://user-images.githubusercontent.com/33525453/174568925-87fe95be-1dc4-4b10-b282-334bc55a8c61.png)

![line](https://user-images.githubusercontent.com/33525453/174564331-fbeea3a0-6623-4a11-8638-13c2958674f8.png)

Great, now compile and save everything. Now you can pick up items by pressing the "F" button