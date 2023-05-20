# Creating new equipment
To create a new equipment type, you need to add it to the GameConstants/Player.ts
```
export const PlayerEquipment = ["weapon", "armor", "helmet", "ring", "pendant"];
```
**Now you can create equipment of the new type. It is not smart, though, currently, so, you can't have multiple equipment slots of the same type, like two gloves, or several rings.** 

# Creating new items
## Item of existing type
If you want to create new item of the existing type, for example, add new mineral to the existing ones.
1. Add its image to the /public directory. It can be an individual image or an image with a set of icons.
2. Add its description to the corresponding file in the GameConstants folder
```
  {
    name: "Iron",
    description: "The basic crafting necessity",
    image: {
      path: "/minerals/icon47.png",
      x: 0,
      y: 0,
      sizeX: 32,
      sizeY: 32,
    },
  },
```

**You can use new item anywhere in your project**

## Creating new item types
If you want to add an entirely new item type for the new system, there are more steps to be taken:
1. Add new item type to the GameConstants/Interfaces.ts file

![image](https://github.com/SoulDancer27/cultivation-simulator/assets/34806883/5d9107dc-b07a-4b34-999f-38f24f01bc50)

*countable items are all, that can be specified by amount, and do not possess unique stats specific to the item

2. Add images to the /public directory. It can be an individual image or an image with a set of icons
3. Create a corresponding file in the GameConstants directory which declares all of the items of the new type
4. Edit the GameConstants/utils/findItemDescription.ts file so that the game knows how to find new items
5. If you want item to be displayed in the inventory grid properly, you need to add it to the list of inventory grid items in Components/LeftSideBar/PlayerStatsLayout/Inventory/InventoryGrid/InventoryGridItem.tsx, for Countable items you can just use InventoryCountableItem, but for unique items, you would need to implement your own cell with a tooltip. See Components/LeftSideBar/PlayerStatsLayout/Inventory/InventoryGrid/InventoryTreasureItem.tsx for reference
6. Add new filter in the Components/LeftSideBar/PlayerStatsLayout/Inventory/InventoryFilters.tsx

![image](https://github.com/SoulDancer27/cultivation-simulator/assets/34806883/2db483f4-10da-487e-9b5a-7e749294acc7)

**You can use items of the new type in the project**

