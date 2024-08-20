# Inventory

## Overview
The `Inventory` class and `InventoryInterface` manage a player's item collection in the game. They handle adding, removing, and using items, as well as checking inventory status. In future this InventoryInterface can be generalised to model all containers (e.g. chests etc.) in the game and the current `Inventory` class can be abstracted as a base class for all containers (ie `useItem` would be moved to a concrete subclass, since a general container would not support this functionality).

The `InventoryManager` class handles functionality for sorting an inventory by name, item code and category. In future, it will also allow for multi-level sorting, categorisation of items and searching through items.

## InventoryInterface

**Package:** `com.csse3200.game.inventory`

### Methods:
- `int getCapacity()`: Returns the total capacity of the inventory.
- `int numFreeSlots()`: Returns the number of free slots.
- `boolean isFull()`: Checks if the inventory is full.
- `boolean hasItem(int itemCode)`: Checks if an item with the specified code is in the inventory.
- `int getIndex(int itemCode)`: Retrieves the index of an item with the specified code.
- `AbstractItem getAt(int index)`: Retrieves the item at the specified index.
- `void deleteItem(int itemCode)`: Deletes an item with the specified code.
- `void deleteItemAt(int index)`: Deletes the item at the specified index.
- `void clearInventory()`: Clears all items from the inventory.
- `void useItem(int itemCode, ItemUsageContext context)`: Uses an item with the specified code.
- `void useItemAt(int index, ItemUsageContext context)`: Uses the item at the specified index.
- `void add(AbstractItem item)`: Adds an item to the inventory.
- `void addAt(int index, AbstractItem item)`: Adds an item to a specific index in the inventory.

## Inventory Class

**Package:** `com.csse3200.game.inventory`

The `Inventory` class implements `InventoryInterface`, providing the core functionality for managing items within the player's inventory.

## InventoryManager class

**Package:** `com.csse3200.game.inventory`

### Methods:
- `List<AbstractItem> sortBy(String sortCriteria)`: sorts items in the inventory according to the given sortCriteria