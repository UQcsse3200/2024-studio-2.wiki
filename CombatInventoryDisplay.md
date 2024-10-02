# Overview
The `CombatInventoryDisplay` class is a component of the ui entity in the [CombatScreen](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Screen) class. Moreover, it is an extension of the abstract `InventoryDisplay` class.

The CombatInventoryDisplay is a way of representing the player's inventory (from the main game) in a combat scenario, allowing items to be used in combat.

# Use
Clicking the "Items" button from the [CombatButtonDisplay](https://github.com/UQcsse3200/2024-studio-2/wiki/CombatButtonDisplay) toggles the inventory display.

# Differences to InventoryDisplay
The CombatInventoryClass differs to its parent InventoryDisplay class in the following ways:
- **No Hotbar** - the CombatInventoryClass does not have a hotbar for combat logistic and UI purposes.
- **Item Usage** - a major difference of the CombatInventoryClass to its parent is the logic of the `useItem` function. When `useItem` is called in an instance of CombatInventoryClass, an `"itemClicked"` event is triggered. This allows the [CombatActions](https://github.com/UQcsse3200/2024-studio-2/wiki/CombatActions) and [CombatManager](https://github.com/UQcsse3200/2024-studio-2/wiki/CombatManager) classes to handle item usage as if it was a combat move, limiting one item to be used per turn and any relevant sequencing to occur properly.

# Display
![Screenshot 2024-10-02 at 10 05 52 pm](https://github.com/user-attachments/assets/866cbed0-af50-427a-9e68-dc68e59be77d)
