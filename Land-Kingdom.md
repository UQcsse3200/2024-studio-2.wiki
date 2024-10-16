## Description
Land Kingdom is the first level each player will enter. Specifically, players will explore different areas of the land, interact with forest creatures, and collect items. The main goal is to complete quests and lead to combat the Final Boss.

Once the Final Boss has been defeated, the fog will disappear and players will be able to travel from Land Kingdom to Ocean Kingdom.

In Land Kingdom, Gameareas represent areas in the game, such as levels or different map scenes. Different types of maps (e.g., forest, sea, sky, etc.) are managed and switched through MapHandler. MapHandler is also responsible for handling the storage and switching of map states, as well as unlocking logic for specific areas such as "water" or "air".


## APIs, code, feature & design used
* APIs

**LibGDX:** Game framework used for graphics, input handling, and sound.

**JSON:** Used to load and configure levels such as terrain types and spawn points.

* Code

**Game Logic:** Written in Java using object-oriented principles.

**Modular Architecture:** Terrain, player, and item components are managed using independent classes to improve scalability.

**MapHandler：** responsible for map switching and map state management, decoupling the dependencies between different maps.

* Feature

** Map switching: ** Support for free switching between multiple maps, such as forest, sea and sky areas.

** Entity Management: **
The GameArea supports generating entities by tile and absolute coordinates (Vector2).

** Map status saving: **
Use the switchMapTo() method to determine whether to save the current map status for future restoration.
The resetMapHandler() method resets all map states.

* Design Principles

**Pixel Art Design:** Custom-made tiles that fit 3x3 grids to create visually consistent maps.

**Seamless Map Transitions:** Ensures smooth movement between different terrain types.



## UML

![image](https://github.com/user-attachments/assets/c9ef485b-3aed-407f-84e0-b4d33e71a69e)


## Testing

**Player Movement Test:** Ensure the player moves correctly across all terrain types.
```java

```

**Inventory Management Test:** Validate that collected items are stored properly and quantities update correctly.
```java

```