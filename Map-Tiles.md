### Placing Objects on Tiles

In the game, the world is built from tiles that form different regions, like the Forest Kingdom, Sky Kingdom, or Ocean Kingdom. Tiles are also used to indicate which regions have yet to be unlocked by covering the existing tiles of the areas with an overlaying tile, Fog. Each tile represents a small part of the map and can hold various objects, such as trees, obstacles, or characters.

basic tiles as follow:

**1. grass tile:**

![grass tile](https://github.com/user-attachments/assets/d1228d8f-d3f1-4567-868a-19257bc11b9f)


**2. dynamic water tile:**

![water](https://github.com/user-attachments/assets/42df36d0-3cac-42ef-935d-183f3048988e)



**3. sand tile:**

![sand tile](https://github.com/user-attachments/assets/1bfc7b21-5947-4deb-ac71-2e760c44a977)




**4. Further design and modification of the map to make the map more natural:**
  Here is the combined display of the map. The display is composed of 3x3 tiles, with a total of six combinations. Each combination has three different configurations: one-third, two-thirds, and corner positions.

_* grass around water:_

![grass around water 1](https://github.com/user-attachments/assets/c1481c23-cd97-448a-a10c-5df97168f5f6)
![grass around water 2](https://github.com/user-attachments/assets/d1bdc935-40c9-4a04-8e22-0e27b9a05b12)
![water with grass corner](https://github.com/user-attachments/assets/6bd36c39-7b36-4b56-87dd-1380ff4d4860)



_* grass around sand:_

![grass around sand 1](https://github.com/user-attachments/assets/3cb17ce3-7e90-498d-8978-d6850cfd8f57)
![grass around sand 2](https://github.com/user-attachments/assets/ac1008d7-2965-49b1-8c13-97d08ddd7f24)
![water with grass corner](https://github.com/user-attachments/assets/74b218ec-b062-4250-85e0-65f47b95e1cf)


_* sand around grass:_

![sand around grass 1](https://github.com/user-attachments/assets/8218d739-33ab-491f-bcfb-6917c2118049)
![sand around grass 2](https://github.com/user-attachments/assets/ae032d54-af44-40d5-9315-a3164660a419)
![grass with sand corner](https://github.com/user-attachments/assets/200824ab-7cb4-4d7e-a38c-f4e245aa382b)



_* sand around water:_

![sand around water 1](https://github.com/user-attachments/assets/c6b38e87-9877-4cad-9ad2-eb6e1cef05b4)
![sand around water 2](https://github.com/user-attachments/assets/30348cfb-5020-4c90-8cb2-2797e8b77ef0)
![water with sand corner](https://github.com/user-attachments/assets/75bc5be1-f7ac-4971-b490-9ccaf3cb661e)


_* water around grass:_

![water around grass 1](https://github.com/user-attachments/assets/c1767c60-2d64-4e21-b7c4-bb165303eb97)
![water around grass 2](https://github.com/user-attachments/assets/0403a0b3-61be-4fe4-8d8b-f21fd43bb804)
![grass with water corner](https://github.com/user-attachments/assets/7e5912da-7e03-4c1a-81e9-b7c57173f17b)


_* water around sand:_

![water around sand 1](https://github.com/user-attachments/assets/fbe8b7be-b82a-4aad-8e5f-f2b02df14507)
![water around sand 2](https://github.com/user-attachments/assets/f1277a8e-0a07-430d-a5ae-9f45ae3ea6d6)
![sand with water corner](https://github.com/user-attachments/assets/ebd877d3-efee-4b88-a444-18472a2f0950)


**4.sky tiles

 Here is the combined display of the map. The display is composed of 3x3 tiles, with a total of four combinations. Each combination has three different configurations: one-third, two-thirds

![sky wiki page 1](https://github.com/user-attachments/assets/8541ec02-e2c1-4495-aced-4ea921757659)

![sky wiki page 2](https://github.com/user-attachments/assets/4b7b1b16-0491-421b-a3ea-f800e6757fb4)

_* fog gate:_
![fog-gate](https://github.com/user-attachments/assets/af5942b4-9d5a-44de-8c9b-c846b693b9cf)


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


## Testing
![image](https://github.com/user-attachments/assets/a77e4b35-98ea-4ca4-b671-a39c0fda2e90)


### Populating Landmarks for the Map
Landmarks, such as buildings or points of interest, can be placed on the map to mark important locations. These are stored as coordinates using the Vector2 class. To add a landmark, populate the landmarks list with Vector2 positions that represent world coordinates. 
```java
public void preloadLandmarks() {
    landmarks = new ArrayList<>();
    landmarks.add(new Vector2(500, 800));  // Example
    // ADD MORE
  }

## Handling unlocked regions
To check if players have met the requirements to unlock regions and lift the fog it is checked first whether the trigger of `landBossDefeated`, `waterBossDefeated` or `airBossDefeated`. 



