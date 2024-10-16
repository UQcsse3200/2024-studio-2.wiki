## Description
OceanKingdom is a 2D ocean exploration game. Players explore different areas of the ocean, interact with sea creatures, and collect items. The main goal is to complete missions and gather resources while exploring seamlessly connected ocean regions.

## APIs, code, feature & design used
* APIs

**LibGDX:** Game framework used for graphics, input handling, and sound.

**JSON:** Used to load and configure levels such as terrain types and spawn points.

* Code

**Game Logic:** Written in Java using object-oriented principles.

**Modular Architecture:** Terrain, player, and item components are managed using independent classes to improve scalability.

**MapHandler：** responsible for map switching and map state management, decoupling the dependencies between different maps.

* Feature

Map switching: Support for free switching between multiple maps, such as forest, sea and sky areas.

*Entity Management: 
The GameArea supports generating entities by tile and absolute coordinates (Vector2).

Map status saving: 
Use the switchMapTo() method to determine whether to save the current map status for future restoration.
The resetMapHandler() method resets all map states.

* Design Principles

**Pixel Art Design:** Custom-made tiles that fit 3x3 grids to create visually consistent maps.

**Seamless Map Transitions:** Ensures smooth movement between different terrain types.


## UML

![image](https://github.com/user-attachments/assets/b25ea2bb-b5b6-4e7c-bfa4-9ea73f3439c5)

## Testing
* Unit Testing

**Player Movement Test:** Ensure the player moves correctly across all terrain types.

**Inventory Management Test:** Validate that collected items are stored properly and quantities update correctly.

* Visual Testing




## Summary
OceanKingdom is a simple, fun game with basic exploration and resource collection mechanics. It focuses on seamless movement between areas, player interactions, and completing tasks. With basic physics, rendering, and background music, it offers a lightweight gaming experience.

