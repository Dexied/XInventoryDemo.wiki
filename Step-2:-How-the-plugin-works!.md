So, the plugin consists of 3 components:

1. **``StorageComponent``** - This component has slots for items. Items are stored in the StorageSlots array. 
2. **``CraftComponent``** -  This component has slots for crafting. The craft queue is stored in the CraftSlots array.
3. **``XInventoryManagerComponent``** - This component contains functions that help you easily configure access to the StorageComponent or CraftComponent.

![line](https://user-images.githubusercontent.com/33525453/172918726-2e0ddb9a-3aae-454d-b579-e4e7b7394e53.png)

There are also objects:

1. **``ItemObject``** - This is the item that is stored in the StorageComponent in the StorageSlots array. 
2. **``CraftObject``** - This is the craft that is stored in the CraftComponent in the CraftSlots array. 