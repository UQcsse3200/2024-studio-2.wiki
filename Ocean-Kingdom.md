
<img width="1274" alt="Screenshot 2024-10-17 at 12 51 18 PM" src="https://github.com/user-attachments/assets/4fcb6f09-a87e-497e-b102-b660468e3a55">


## Description
Ocean Kingdom is the second level after defeating the First Final Boss is defeated. Likewise, players will explore different areas, interact with ocean creatures, and collect items. The main goal is to complete quests and lead to combat the second Final Boss.

Once the Final Boss has been defeated, the fog will disappear and players will be able to travel from Ocean Kingdom to either Land Kingdom or Air Kingdom.

In Ocean Kingdom, Gameareas represent areas in the game, such as levels or different map scenes. Different types of maps (e.g., forest, sea, sky, etc.) are managed and switched through MapHandler. MapHandler is also responsible for handling the storage and switching of map states, as well as unlocking logic for specific areas such as "water" or "air".


## APIs, code, features & design used
**APIs**

* LibGDX: Game framework used for graphics, input handling, and sound.

* JSON: Used to load and configure levels such as terrain types and spawn points.

**Code**

* Game Logic: Written in Java using object-oriented principles.

* Modular Architecture: Terrain, player, and item components are managed using independent classes to improve scalability.

* MapHandler: responsible for map switching and map state management, decoupling the dependencies between different maps.

**Features**

* Map switching: Support for free switching between multiple maps, such as forest, sea and sky areas.

* Entity Management: 
The GameArea supports generating entities by tile and absolute coordinates (Vector2).

* Map status saving: 
Use the switchMapTo() method to determine whether to save the current map status for future restoration.
The resetMapHandler() method resets all map states.

**Design Principles**
* Pixel Art Design: Custom-made tiles that fit 3x3 grids to create visually consistent maps.

* Seamless Map Transitions: Ensures smooth movement between different terrain types.

Pixel Art can be found [here:](https://github.com/UQcsse3200/2024-studio-2/wiki/Map-Tiles):


## UML

![image](https://github.com/user-attachments/assets/b25ea2bb-b5b6-4e7c-bfa4-9ea73f3439c5)

## Testing
**Check if Game Area is initialised**
```java
@Test
void testInitialisation() {
        assertNotNull(forestGameArea, "ForestGameArea should be initialised");
    }

```

**Check if Entities Spawn**
```java
@Test
  void shouldSpawnEntities() {
    TerrainFactory factory = mock(TerrainFactory.class);

    GameArea gameArea =
        new GameArea() {
          @Override
          public void create() {}

          @Override
          public Entity getPlayer() {
            return null;
          }

          @Override
          public void unloadAssets() {
          }

          @Override
          public void pauseMusic() {
            // TODO Auto-generated method stub
            throw new UnsupportedOperationException("Unimplemented method 'pauseMusic'");
          }

          @Override
          public void playMusic() {
            // TODO Auto-generated method stub
            throw new UnsupportedOperationException("Unimplemented method 'playMusic'");
          }

          @Override
          public List<Entity> getEnemies() {
            // TODO Auto-generated method stub
            throw new UnsupportedOperationException("Unimplemented method 'getEnemies'");
          }
        };

    ServiceLocator.registerEntityService(new EntityService());
    Entity entity = mock(Entity.class);

    gameArea.spawnEntity(entity);
    verify(entity).create();

    gameArea.dispose();
    verify(entity).dispose();
  }
```
**Testing Tiles**
```java
    @Test
    public void testGetName() {
        assertEquals("TestTile", tile.getName());
    }

    @Test
    public void testGetTexture() {
        assertNotNull(tile.getTexture());
    }

    @Test
    public void testGetEdgeTiles() {
        assertEquals(2, tile.getEdgeTiles().size());
    }

    @Test
    public void testGetCentre() {
        assertEquals("CentreTile", tile.getCentre());
    }
}
```

**Testing Tile Config**
```java
 @Test
    void testForestMapTilesInitialization() {
        // ensure the number of forestMapTiles is not null and greater than 0
        assertNotNull(ForestTileConfig.getForestMapTiles(), "forestMapTiles should not be null");
        assertTrue(ForestTileConfig.getForestMapTiles().length > 0, "forestMapTiles should contain at least one tile configuration");

        // check the property of each tile
        for (TileConfig tile : ForestTileConfig.getForestMapTiles()) {
            assertNotNull(tile.id, "Tile ID should not be null");
            assertNotNull(tile.fp, "File path should not be null");
            assertNotNull(tile.edges, "Edges should not be null");
            assertNotNull(tile.centre, "Centre should not be null");
        }
    }
}
```


