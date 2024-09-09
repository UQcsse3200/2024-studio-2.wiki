### Placing Objects on Tiles

In the game, the world is built from tiles that form different regions, like the Forest Kingdom, Sky Kingdom, or Ocean Kingdom. Each tile represents a small part of the map and can hold various objects, such as trees, obstacles, or characters.

basic tiles as follow:

1.grass tile:



2.dynamic water tile:

3.sand tile:



4.Further design and modification of the map to make the map more natural. Here shows the patchwork of renderings. Each picture is 9 (3x3) tiles combined together. Different scale map sizes are designed too.The display below is a different drawing of tiles one-third and two-thirds

* grass around water:

![grass around water 1](https://github.com/user-attachments/assets/c1481c23-cd97-448a-a10c-5df97168f5f6)
![grass around water 2](https://github.com/user-attachments/assets/d1bdc935-40c9-4a04-8e22-0e27b9a05b12)



* grass around sand:

![grass around sand 1](https://github.com/user-attachments/assets/3cb17ce3-7e90-498d-8978-d6850cfd8f57)


* sand around grass:

![sand around grass 1](https://github.com/user-attachments/assets/8218d739-33ab-491f-bcfb-6917c2118049)


* sand around water:

![sand around water](https://github.com/user-attachments/assets/76d44877-cdd5-4b03-af5e-4c0b90c09522)


* water around grass:

![water around grass 1](https://github.com/user-attachments/assets/c1767c60-2d64-4e21-b7c4-bb165303eb97)


* water around sand:

![water around sand 1](https://github.com/user-attachments/assets/fbe8b7be-b82a-4aad-8e5f-f2b02df14507)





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