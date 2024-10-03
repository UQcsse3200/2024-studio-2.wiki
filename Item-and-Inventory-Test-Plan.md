The documentation details the test plan for both items ([Abstract Item](Abstract-Item)) and [Inventory](Inventory)

# Unit Testing
- The base `AbstractItem` class is extensively unit tested for each method.
- The base `Inventory` class (and hence `InventoryInterface`) is also extensively unit tested per method. This includes testing for [saving inventory state](https://github.com/UQcsse3200/2024-studio-2/wiki/Game-State-Saves).
- The `ConsumableItem` class is extensively unit tested for each method.
- The `AbstractFood` and it's concrete subclasses are tested method-wise.
- The `AbstractPotion` and it's concrete subclasses are tested method-wise.
- The `ItemFactory` and `ItemProximityTask` are tested. In particular, we check that an item triggers the creation a chat overlay when a player is positioned close to it, and does not when far away.
- The `Foods` class is extensively test for each food item. More specifically, each item is tested that it actually adds the right amount of hunger to the player stats.
- The `PlayerInventoryDisplay` class are tested using mockito through unit test cases

# QA Testing
**1. Functionality Testing:**

To test the functionality and UI of the inventory and items we have a planned procedure to test the game feature implemented:
* Run game
* Walk towards items until (expected value is to have a pop-up screen informing player can pick up the item by pressing "P" once player is in pick up range of the item)
* Click on "E" to open the inventory window and click on a few slots (slots will have a click effect but will not do anything)
* Hover mouse over any item in the inventory (expected value is to have a pop-up screen with information on the items description and the items quantity)
* Press "E" again to get back to main screen and on the right side of the screen their should be an inventory hotbar with the top 5 inventory slots
* Hover mouse over any item on the hotbar (expected value is to have a pop-up screen with information on the items description and the items quantity)
* Click on item in the hotbar (expected value is for the item to disappear and the item effect should then be implemented) 
* Access inventory through combat by clicking on the items button. (Expected value is for the inventory to appear with all the items in inventory)
* Use items during Combat (Expected outcome is for the action of using an item become a turn base event)
* Attempt to use defense or attack potions in main game area (Expected outcome: dialogue box will appear stating item can only be used in combat and inventory will prevent player from using it)

**2. Usability Testing:**

* Check that the Inventory display is clear with each item slot being separated properly.
* Test that items are displayed clearly on screen and the pop-up when moving close to the item provides a helpful message.
* Ensure the item uses are considered as a combat move so it will have a turn base effect with the enemy

**3. Performance Testing:**

* Ensure the inventory is toggled without lag, and that items can be rendered and picked up without lag.
* Ensure all slots in the UI of inventory can fit 

# User Testing
### User Test plan:
1. Start the Game
2. Select an animal then start the game
3. Move around using the w,a,s,d keys and pick up items with the keyboard key "p"
4. Pick up 8 items and then click on the keyboard key "e"
5. Close inventory with "e"
6. Run into one of the red animals
7. Use a item from your inventory
- `User Testing` will consist of 5-10 users testing out the game and providing feedback on `Item and Inventory` based on their user experience.


## Video Testing:
### Testing the drag and drop feature 

https://github.com/user-attachments/assets/1e716344-541e-433f-9959-2bc2211daf73


### Testing picking up items and using items. Also tests items that cannot be used outside of combat

https://github.com/user-attachments/assets/27e46ee2-02c7-4ffb-98b6-941a16308bf5

### Testing inventory in Combat 

https://github.com/user-attachments/assets/dd37e474-774d-460f-b116-7d59ee96fd1f



