## Overview ##
The Big Sawfish NPC is a formidable enemy residing in the Water Kingdom. This massive aquatic creature is known for its powerful and aggressive nature, making it a significant challenge for players. It's a big, tanky creature adept at navigating underwater environments, using its strength and defences to overwhelm those who target it.

![bigsawfish](https://github.com/user-attachments/assets/d83886f0-0f65-4741-a823-d1d281d157aa)

## Enemy Stats ##
The Big Saw Fish NPC's stats are defined in an NPC.json file, which is loaded into the game using the FileLoader class.

* Health: 10
* Base Attack: 10
* Base Defense: 15
* Speed: 75
* Experience: 100

## Big Saw Fish NPC Implementation ##
The Big Saw Fish NPC is generated through the EnemyFactory class, which is responsible for creating non-playable character (NPC) entities.

This includes the creation of the Big Saw Fish NPC, complete with texture and animation, utilizing the following stats:
```java

public static Entity createBigsawfishCombatEnemy() {
        BaseEnemyEntityConfig config = configs.bigsawfish;
        Entity bigsawfishEnemy = createCombatNPC(config);
        bigsawfishEnemy.setEnemyType(Entity.EnemyType.BIGSAWFISH);
        
        bigsawfishEnemy
                .addComponent(new TextureRenderComponent("images/bigsawfish_idle.png"));
        bigsawfishEnemy.scaleHeight(90.0f);
        
        return bigsawfishEnemy;
    }
```

Enemy big saw fish NPCs are spawned in `ForestGameTerrain` class through randomisation based on the player's position:
```java
 private void spawnRandomEnemy(Supplier<Entity> creator, int numItems, double proximityRange) {
    GridPoint2 minPos = new GridPoint2(PLAYER_SPAWN.x - 20, PLAYER_SPAWN.y - 20);
    GridPoint2 maxPos = new GridPoint2(PLAYER_SPAWN.x + 20, PLAYER_SPAWN.y + 20);

    for (int i = 0; i < numItems; i++) {
      GridPoint2 randomPos = RandomUtils.random(minPos, maxPos);
      Entity enemy = creator.get();
      spawnEntityAt(enemy, randomPos, true, false);
      enemies.add(enemy);
      enemy.addComponent(new ProximityComponent(player, proximityRange)); // Add ProximityComponent
    }
  }
```

### Sequence Diagram
<img width="1433" alt="image" src="https://github.com/user-attachments/assets/502c57cd-4c10-4855-859c-caf8fd67a221">
<img width="1394" alt="image" src="https://github.com/user-attachments/assets/afb7905b-a4c4-4d95-8e04-f28207c9c593">
