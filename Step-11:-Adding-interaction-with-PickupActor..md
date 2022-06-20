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

* ![image](https://user-images.githubusercontent.com/33525453/174566852-c1e3fb1c-a452-46dd-b59d-48f17a871d0e.png)

* ![image](https://user-images.githubusercontent.com/33525453/174566884-5c6bce6f-b471-48f6-b64c-0a491b1093e9.png)

![line](https://user-images.githubusercontent.com/33525453/174564331-fbeea3a0-6623-4a11-8638-13c2958674f8.png)



 