# LootBox Class
The LootBox class is a consumable item that generates items based on a specified loot table. It allows players to open the loot box, triggering a random selection of items according to the configured number of rolls.

## Overview
The LootBox class extends the ConsumableItem class, inheriting basic item properties and behaviors. The primary functionality of the LootBox is to generate items from a loot table, which can then be added to the player's inventory or dropped nearby, based on the player's inventory space.

## Constructor
LootBox(BaseLootTable lootTable, int rolls, Entity player)

### Parameters:
lootTable (BaseLootTable): Represents the loot table used for generating items.
rolls (int): The number of rolls performed when opening the loot box, determining the quantity of items received.
player (Entity): The player entity to which the loot box items will be added.
Methods
List<AbstractItem> open()
Description: Opens the loot box and returns a list of randomly selected items based on the specified number of rolls.
Returns: A list of AbstractItem objects generated from the loot table.
void useItem(ItemUsageContext context)
Description: Consumes one instance of the loot box and adds the generated items to the player's inventory. This method triggers the addition of new items to the player's inventory and updates the player's UI to show the newly obtained items.
Parameters:
context (ItemUsageContext): The context in which the item is being used, typically including information about the entity using the item.
Exceptions:
Throws ConsumedException if the loot box has already been fully consumed and has no remaining uses.
Code Details
The useItem method is the core of the LootBox class's functionality, handling the logic for consuming the loot box, generating items, and adding them to the player's inventory. It checks if there is space in the player's inventory before adding the items; if there is no space, the items are dropped near the player. Additionally, it triggers events to update the inventory UI and display the newly acquired items.

The LootBox class also integrates with the game's event system and the PlayerInventoryDisplay component to manage item visibility and interactions, ensuring a seamless user experience when opening loot boxes.

Example Usage
To create a LootBox:

``BaseLootTable lootTable = new CustomLootTable(); // Replace with actual loot table implementation``
``Entity player = new Entity(); // Replace with actual player entity``
``LootBox lootBox = new LootBox(lootTable, 3, player);``
``To use the loot box:``

``ItemUsageContext context = new ItemUsageContext(player);``
``try {``
    ``lootBox.useItem(context);``
``} catch (ConsumedException e) {``
    ``System.out.println("Loot box is already consumed!");``
``}``
