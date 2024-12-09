Open your HUD Widget and add XInventoryPanel to it:

![image](https://github.com/user-attachments/assets/16236f23-fa78-4a96-9488-357a26aea49d)

***

In the XInventoryPanel settings, you must specify XInventoryComponentTag! This is the same Tag you specified in your Player Character/Pawn in XInventoryComponent!

![image](https://github.com/user-attachments/assets/d3b175bc-601e-4036-8f17-34f90194c809)

Therefore, it is important to specify a different Tag in the XInventoryComponent you add to the player. The widget will automatically find the XInventoryComponent depending on the Tag you specified! If you want to specify an XInventoryComponent manually for a specific XInventoryPanel widget, you must call the RebuildWithXInventoryComponent function from XInventoryPanel!

![image](https://github.com/user-attachments/assets/a69efcba-a315-49c8-b76b-fc4d9ec2739f)

***

There are several panels in total. Let me tell you about each one.


1. ``W_XInventoryPanel`` - Needed to display the items from the XInventoryComponent.
![image](https://user-images.githubusercontent.com/33525453/173207466-8a65cfaa-e467-49b4-8188-b1140ef07762.png)

2. ``W_XInventoryDropZone`` - This panel is needed so that you can drop items from the XInventoryComponent.
![image](https://user-images.githubusercontent.com/33525453/173207550-784e0304-c937-4461-86be-cdf199be9b8e.png)


***

All these widgets are located in the ``Plugins/XInventory Content/Widgets/`` folder. You can open them and see how they work.  You don't have to use these widgets, but they usually work for most projects.

![image](https://github.com/user-attachments/assets/4b663807-abcc-4691-8530-e4d99ceb8650)

***
