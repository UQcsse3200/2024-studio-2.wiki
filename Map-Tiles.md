### Placing Objects on Tiles

In the game, the world is built from tiles that form different regions, like the Forest Kingdom, Sky Kingdom, or Ocean Kingdom. Each tile represents a small part of the map and can hold various objects, such as trees, obstacles, or characters.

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
    
    
    ```java
    Entity tree = ObstacleFactory.createTree();
    spawnEntityAt(tree, tilePos, true, false);

### Handling Different Objects

#### Static Objects (trees, rocks)
Static objects, such as trees or rocks, are placed on tiles in a similar way by creating the object and positioning it on the map.
    ```java
    Entity rock = ObstacleFactory.createRock();
    spawnEntityAt(rock, new GridPoint2(4, 2), true, false);

#### Dynamic Objects (enemies, NPCS)
Dynamic objects, such as enemies or NPCs, can also be placed on tiles. For example, placing an enemy on a tile would look like this,

    
    ```java
    GridPoint2 enemyTilePos = new GridPoint2(8, 6);  // Tile position
    Entity ghost = NPCFactory.createGhost(player);  // Create the ghost entity
    spawnEntityAt(ghost, enemyTilePos, true, true);  // Place the ghost

### Tile and Terrain Interaction
Tiles can also affect gameplay depending on the terrain type. For example, moving onto a water tile could slow down the player's movement,
    ```java
    if (currentTileType == TileType.WATER) {
        playerEntity.getComponent(MovementComponent.class).setSpeed(WATER_SLOW_SPEED);
    }