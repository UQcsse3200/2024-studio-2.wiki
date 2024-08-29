# Introduction

The game will make use of saving and loading for various features, including settings, stats, progression and inventory. This data will be stored in data structs in GameState, and saving and loading will be handled by SaveHandler.


## Key Components
* [**GameState**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/GameState.java) - Contains all non run-shared save file data structs as members.
* [**Achievements**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/Achievements.java) - Contains all run-shared save file data structs as members.
* [**SaveHandler**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/SaveHandler.java) - Handles saving and loading of GameState as JSON files.
* [**Quests Struct**](../blob/main/source/core/src/main/com/csse3200/game/gamestate/data/Quests.java) - Serializes quest data to and from JSON.
# Usage

Add your data struct as a static field in GameState/Achie
vements and instantiate it:
``` Java
public class GameState {
    public static EnvironmentVariables env = new EnvironmentVariables();
}
```

To save all fields in GameState:
``` Java
  SaveHandler.save(GameState.class, "saves");
```
Save files are currently saved to "<projectlocaldir>/assets/", consistent with the libgdx local file default.

To load all fields in GameState:
``` Java
  SaveHandler.load(GameState.class, "saves");
```

To clear saves:
``` Java
  SaveHandler.delete(GameState.class, "saves");
```

If data that you add is non-primitive (eg. ArrayList), you may need to manually serialize the class by implementing JSON.Serialize. Please see [here](https://libgdx.com/wiki/utils/reading-and-writing-json) for more information.

# Unit Testing
- The base `AbstractItem` class is extensively unit tested for each method.
- The base `Inventory` class (and hence `InventoryInterface`) is also extensively unit tested per method.
- The `ConsumableItem` class is extensively unit tested for each method.
- The `AbstractFood` and it's concrete subclasses are tested method-wise.
- The `AbstractPotion` and it's concrete subclasses are tested method-wise.
- The `ItemFactory` and `ItemProximityTask` are tested. In particular, we check that an item triggers the creation a chat overlay when a player is positioned close to it, and does not when far away.


# QA Testing
**1. Functionality Testing:**

To test the functionality and UI of the inventory and items we have a planned procedure to test the game feature implemented:
* Run game
* Walk towards items until (expected value is to have a pop-up screen informing player can pick up the item by pressing "P" once player is in pick up range of the item)
* Click on "E" to open the inventory window and click on a few slots (slots will have a click effect but will not do anything)

**2. Usability Testing:**

* Check that the Inventory display is clear with each item slot being separated properly.
* Test that items are displayed clearly on screen and the pop-up when moving close to the item provides a helpful message.

**3. Performance Testing:**

* Ensure the inventory is toggled without lag, and that items can be rendered and picked up without lag.

# UML Diagram

> <img width="699" alt="uml" src="https://github.com/user-attachments/assets/b538fc1c-beb9-445f-8f2c-f8c8f2b89ea3">
