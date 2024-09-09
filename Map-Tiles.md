### Placing Objects on Tiles

In the game, the world is built from tiles that form different regions, like the Forest Kingdom, Sky Kingdom, or Ocean Kingdom. Each tile represents a small part of the map and can hold various objects, such as trees, obstacles, or characters.

basic tiles as follow:

1.grass tile:

![grass tile](https://github.com/user-attachments/assets/885ccb48-090d-41b8-bf30-2e6164d478f8)

2.dynamic water tile:

![water](https://github.com/user-attachments/assets/b7da640f-0056-48e5-9af8-3fcc48e191d3)

3.sand tile:

![full sand tile](https://github.com/user-attachments/assets/cc68b36b-a324-41d4-80d9-bf367d2163bc)


4.Further design and modification of the map. Designed the intersection of the map, the following are the good renderings (3x3)
![aee771e521900be863b6be13c3f2bbf](https://github.com/user-attachments/assets/acd3f96a-2f4a-42f2-982b-05d01aa23ace)






#### How to Place Objects on Specific Tiles

1. **Identify the Tile's Position**:  
   Tiles are located using grid coordinates (e.g., (x, y)). These coordinates map the tile’s position in the world. The tiles size and orientation (orthogonal, isometric, or hexagonal) determine how the grid coordinates are converted to world coordinates.

   
   ```java
   GridPoint2 tilePos = new GridPoint2(5, 3);  // Example tile position

2. **Convert the Tile Position to World Position**:
    Use the TerrainComponent to convert the grid position into the corresponding world position, which is needed to place objects correctly.
    ```java
    Vector2 worldPos = terrainComponent.tileToWorldPosition(tilePos);

3. **Placing the Object**:
    After converting the position, create the entity (e.g., a tree, obstacle, or enemy) and place it on the desired tile

    Entity tree = ObstacleFactory.createTree();
    spawnEntityAt(tree, tilePos, true, false);

### Handling Different Objects

#### Static Objects (trees, rocks)
Static objects, such as trees or rocks, are placed on tiles in a similar way by creating the object and positioning it on the map.

    Entity rock = ObstacleFactory.createRock();
    spawnEntityAt(rock, new GridPoint2(4, 2), true, false);

#### Dynamic Objects (enemies, NPCS)
Dynamic objects, such as enemies or NPCs, can also be placed on tiles. For example, placing an enemy on a tile would look like this,

    
    GridPoint2 enemyTilePos = new GridPoint2(8, 6);  // Tile position
    Entity ghost = NPCFactory.createGhost(player);  // Create the ghost entity
    spawnEntityAt(ghost, enemyTilePos, true, true);  // Place the ghost

### Tile and Terrain Interaction
Tiles can also affect gameplay depending on the terrain type. For example, moving onto a water tile could slow down the player's movement,

    if (currentTileType == TileType.WATER) {
        playerEntity.getComponent(MovementComponent.class).setSpeed(WATER_SLOW_SPEED);
    }