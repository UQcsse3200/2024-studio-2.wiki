The Combat Terrain Factory handles the spawning of the background terrain for Combat Screen. This class is called once the correct kingdom is identified in Combat Area to spawn the appropriate kingdom background i.e. land, water, or air.

## Usage

The methods in this class are called from the Combat Area class as below.

```java

private CombatTerrainFactory combatTerrainFactory; // declare an instance of the terrain factory

public void spawnTerrain() {
        if(kingdomType == KINGDOM.LAND){ // land
          terrain = combatTerrainFactory.createBackgroundTerrainLand(TerrainType.FOREST_DEMO, playerSpawn, MAP_SIZE);
        } else if (kingdomType == KINGDOM.AIR) { // air
           terrain = combatTerrainFactory.createBackgroundTerrainAir(TerrainType.FOREST_DEMO, playerSpawn, MAP_SIZE);
        } else { // water
           terrain = combatTerrainFactory.createBackgroundTerrainWater(TerrainType.FOREST_DEMO, playerSpawn, MAP_SIZE);
        }
        Entity terrainEntity = new Entity();
        spawnEntityAt((terrainEntity.addComponent(terrain)), new GridPoint2(-10, 0), true, true);
}
```

## Prominent Methods

```java
public TerrainComponent createBackgroundTerrainAir(TerrainType terrainType, GridPoint2 playerPosition, GridPoint2 screenSize){...}
```
* Spawns the background terrain when combat occurs in the Sky Kingdom
* Accepts an enum of the terrain type, the player's spawn position, and the size of the screen to scale the image to
* Returns the terrain as an entity to be spawned on the Combat Area prior to spawning of other entities (i.e. player, enemy etc.)

```java
public TerrainComponent createBackgroundTerrainLand(TerrainType terrainType, GridPoint2 playerPosition, GridPoint2 screenSize) {...}
```
* Spawns the background terrain when combat occurs in the Land Kingdom
* Accepts an enum of the terrain type, the player's spawn position, and the size of the screen to scale the image to
* Returns the terrain as an entity to be spawned on the Combat Area prior to spawning of other entities (i.e. player, enemy etc.)

```java
public TerrainComponent createBackgroundTerrainWater(TerrainType terrainType, GridPoint2 playerPosition, GridPoint2 screenSize) {...}
```
* Spawns the background terrain when combat occurs in the Sea Kingdom
* Accepts an enum of the terrain type, the player's spawn position, and the size of the screen to scale the image to
* Returns the terrain as an entity to be spawned on the Combat Area prior to spawning of other entities (i.e. player, enemy etc.)

## Real-time Implementation of Backgrounds

<div align="center">

| Kingdom Type | Image                                                                 |
|--------------|----------------------------------------------------------------------|
| Land         | ![Land Background](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/assets/images/land_background.png) |
| Sea          | ![Sea Background](https://github.com/user-attachments/assets/52d73872-0634-4849-9c3c-0b2eed047a21) |
| Sky          | ![Sky Background](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/assets/images/air_background.png) |

</div>

## Sequence Diagram

![combat terrain factory sequence diagram](https://github.com/user-attachments/assets/496d02f9-4d2b-4f74-9e5b-67bc8cde73c4)

## Class Diagram

![uml2](https://github.com/user-attachments/assets/13ee1fbf-b703-43bc-bb02-cb473bc0cd74)
