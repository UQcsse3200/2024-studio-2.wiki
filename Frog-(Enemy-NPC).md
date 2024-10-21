## Overview ##
The Frog NPC is a slower enemy NPC that inhabits the Land Kingdom, that is easier to run away from and avoid - suitable for newer players who are getting used to the game and surviving enemy NPCs. With a speed of 0.5 units, it moves at a pace, making it one of the slower enemies in the kingdom. 

![image](https://github.com/user-attachments/assets/61e3c35f-0080-4c00-aebb-9a6184275ad6)

## Enemy Stats ##
Enemy frog NPC stats are defined in an NPC.json file which are loaded into the game using the FileLoader class. 
* Health : 15
* Base Attack : 2
* Base Defense : 1
* Speed : 0.5

## Frog Enemy NPC Implementation ## 
Like the other enemy NPCs, the frog enemy NPC is spawned through the EnemyFactory class, which is responsible for creating non-playable character (NPC) entities. 

Create new frog enemy NPC:
```java
Entity frog = createBaseEnemy(playerEntity, EnemyType.FROG);
```

Creation of frog enemy NPC, along with texture and animation: 
```java
 public static Entity createFrog(Entity target) {
    Entity frog = createBaseEnemy(target, EnemyType.FROG);
    BaseEntityConfig config = configs.frog;

    AnimationRenderComponent animator =
            new AnimationRenderComponent(
                    ServiceLocator.getResourceService().getAsset("images/frog.atlas", TextureAtlas.class));
    animator.addAnimation("angry_float", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("float", 0.1f, Animation.PlayMode.LOOP);

    frog
            .addComponent(new CombatStatsComponent(config.health, config.baseAttack))
            .addComponent(animator)
            .addComponent(new FrogAnimationController());

    frog.getComponent(AnimationRenderComponent.class).scaleEntity();
    frog.getComponent(PhysicsMovementComponent.class).changeMaxSpeed(new Vector2(config.speed, config.speed));

    return frog;
  }
```
Enemy frog NPCs are spawned in `ForestGameTerrain` class through randomisation based on the player's position:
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
<img width="1082" alt="image" src="https://github.com/user-attachments/assets/175c7be6-a8d8-4ccc-816a-a4d54cbfda56">
<img width="1082" alt="image" src="https://github.com/user-attachments/assets/e218f893-3d31-47ae-a234-a75e67450e18">

