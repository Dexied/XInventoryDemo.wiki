So, the plugin consists of 3 components:

1. **``XInventoryComponent``** - This component has slots for items. Items are stored in the XInventoryItemObjects array. 
3. **``XInventoryManagerComponent``** - This component is used by the player to call inventory functions! This component must necessarily be in the player (Pawn or Character)!

![line](https://user-images.githubusercontent.com/33525453/172918726-2e0ddb9a-3aae-454d-b579-e4e7b7394e53.png)

There are also objects:

1. **``XInventoryItemObject``** - This is the item that is stored in the XInventoryComponent in the XInventoryItemObjects array. 
2. **``XInventoryItemData``** - DataAsset of subject data that does not change in runtime! This is also used to save memory! 
3. **``XInventoryLootData``** - DataAsset that can generate items (XInventoryItemObject)! For example you want to make loot drop based on drop chance!

4. **``XInventoryHealthItemObject``** - a new object was added in version **``5.8``**. This is an object inherited from XInventoryItemObject that stores replicated ItemHealth and MaxItemHealth variables. By default, it can't be combined with other items (but you can override the function). Perfect for items like weapons or clothing!