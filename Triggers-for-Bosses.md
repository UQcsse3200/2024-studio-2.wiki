# Overview

Handle the event triggers and event listeners which spawn the boss into the main game (After completing required quests).

# Implementation

### In `KeyboardPlayerInputComponent`, add temporary triggers key press for testing the events which spawns the boss "spawn...Boss".
```java
      case Keys.NUM_1: // TEMPORARY: Press 1 to spawn the land boss
        entity.getEvents().trigger("spawnLandBoss");
        return true;
      case Keys.NUM_2: // TEMPORARY: Press 2 to spawn the water boss
        entity.getEvents().trigger("spawnWaterBoss");
        return true;
      case Keys.NUM_3: // TEMPORARY: Press 3 to spawn the air boss
        entity.getEvents().trigger("spawnAirBoss");
        return true;
```

### In `ForestGameArea`, the listeners "spawn...Boss" is added to listen for event which spawns the boss:
```java
    @Override
    public void create() {
      .
      .
      .
      player.getEvents().addListener("spawnLandBoss", this::spawnKangarooBoss);
      player.getEvents().addListener("spawnWaterBoss", this::spawnWaterBoss);
      player.getEvents().addListener("spawnAirBoss", this::spawnAirBoss);
      .
      .
      .
    }

    private void spawnKangarooBoss() {
        if (!kangarooBossSpawned) {
            Entity kangarooBoss = BossFactory.createKangaBossEntity(player);
            kangarooBoss.getEvents().addListener("spawnJoey", this::spawnJoeyEnemy);
            spawnBossOnMap(kangarooBoss);
            bosses.add(kangarooBoss);
            kangarooBossSpawned = true;
        }
    }

    private void spawnWaterBoss() {
        if (!waterBossSpawned) {
            Entity waterBoss = BossFactory.createWaterBossEntity(player);
            waterBoss.getEvents().addListener("spawnWaterSpiral", this::spawnWaterSpiral);
            spawnBossOnMap(waterBoss);
            bosses.add(waterBoss);
            waterBossSpawned = true;
        }
    }

    private void spawnAirBoss() {
        if (!airBossSpawned) {
            Entity airBoss = BossFactory.createAirBossEntity(player);
            airBoss.getEvents().addListener("spawnWindGust", this::spawnWindGust);
            spawnBossOnMap(airBoss);
            bosses.add(airBoss);
            airBossSpawned = true;
        }
    }
```

### the method `spawnBossOnMap()` determine which location the bosses will spawn in, usually will be around the gate going to the next area, with the exception for the Griffin (final boss) which spawns around the middle of its area.
```java
    private void spawnBossOnMap(Entity entity) {
        GridPoint2 minPos = null;
        GridPoint2 maxPos = null;

        float tileSize = terrain.getTileSize();
        GridPoint2 tileBounds = terrain.getMapBounds(0);
        Vector2 worldBounds = new Vector2(tileBounds.x * tileSize, tileBounds.y * tileSize);

        int minGateX = (int) (worldBounds.x / 2) - 5;
        int maxGateX = (int) (worldBounds.x / 2) + 5;

        // Define spawn areas based on the boss type
        if (entity.getEnemyType() == Entity.EnemyType.KANGAROO) {
            // Spawn near the first barrier
            minPos = new GridPoint2(minGateX, (MAP_SIZE.y / 3 )- 10);
            maxPos = new GridPoint2(maxGateX, (MAP_SIZE.y / 3) - 5);
        } else if (entity.getEnemyType() == Entity.EnemyType.WATER_BOSS) {
            // Spawn near the second barrier
            minPos = new GridPoint2(minGateX, (MAP_SIZE.y / 3 * 2) - 10);
            maxPos = new GridPoint2(maxGateX, (MAP_SIZE.y / 3 * 2) - 5);
        } else if (entity.getEnemyType() == Entity.EnemyType.AIR_BOSS) {
            // Spawn at the top of the map
            minPos = new GridPoint2(minGateX, MAP_SIZE.y - 20);
            maxPos = new GridPoint2(maxGateX, MAP_SIZE.y - 15);
        }

        if (minPos != null) {
            // Generate a random position within the range
            GridPoint2 randomPos = RandomUtils.random(minPos, maxPos);
            // Spawn the entity at the calculated random position
            spawnEntityAt(entity, randomPos, true, true);
        }
    }
```

### In `CombatManager`, checking for combat ends to trigger the appropriate event
```java
    /**
     * Checks if combat has ended by evaluating the health of both the player and the enemy.
     * Triggers events based on whether the player has won or lost the combat.
     */
    private void checkCombatEnd() {
        if (playerStats.getHealth() <= 0) {
            if (enemy.getComponent(CombatStatsComponent.class).isBoss()) {
                this.getEntity().getEvents().trigger("bossCombatLoss", enemy);
                GameState.resetState();
                SaveHandler.delete(GameState.class, "saves", FileLoader.Location.LOCAL);
            } else {
                this.getEntity().getEvents().trigger("combatLoss");
                //Clear inventory/other normal death events
            }
            // nullifyCombatDialogueListener(); // remove the listener added for animation syncing
        } else if (enemyStats.getHealth() <= 0) {
            if (enemy.getComponent(CombatStatsComponent.class).isBoss()) {
                entity.getEvents().trigger("bossCombatWin", enemy);
            } else {
                this.getEntity().getEvents().trigger("combatWin", enemy);
            }
            // nullifyCombatDialogueListener(); // remove the listener added for animation syncing
        }
    }
```

### In 'CombatAction', listen to event `bossCombatWin` and `bossCombatLoss`
```java
  public void create() {
      entity.getEvents().addListener("bossCombatWin", this::onBossCombatWin);
      entity.getEvents().addListener("bossCombatLoss", this::onBossCombatLoss);
  }

  private void onBossCombatWin(Entity bossEnemy) {
    logger.info("Switching back to main game after defeating kangaroo boss.");

    if (bossEnemy.getEnemyType() == Entity.EnemyType.KANGAROO) {
      entity.getEvents().trigger("landBossDefeated");
    } else if (bossEnemy.getEnemyType() == Entity.EnemyType.WATER_BOSS) {
      entity.getEvents().trigger("waterBossDefeated");
    } else if (bossEnemy.getEnemyType() == Entity.EnemyType.AIR_BOSS) {
      entity.getEvents().trigger("airBossDefeated");
    }

    // Reset player's stamina.
    manager.getPlayer().getComponent(CombatStatsComponent.class).setStamina(100);
    this.manager.getPlayer().getEvents().trigger("defeatedEnemy",this.manager.getEnemy());
    // For CombatStatsDisplay to update
    entity.getEvents().trigger("onCombatWin", manager.getPlayerStats());

    // For CombatButtonDisplay DialogueBox
    entity.getEvents().trigger("endOfBossCombatDialogue", bossEnemy, true);
    int enemyExp = bossEnemy.getComponent(CombatStatsComponent.class).getExperience();
    manager.getPlayer().getComponent(CombatStatsComponent.class).addExperience(enemyExp);
  }

  private void onBossCombatLoss(Entity enemy) {
    logger.info("Returning to main game screen after combat loss.");

    // For CombatButtonDisplay DialogueBox
    entity.getEvents().trigger("endOfBossCombatDialogue", enemy, false);
  }
```

# UML Diagrams

## Sequence Diagram
### Spawning Land Boss
![ForestGameArea_spawnKangarooBoss](https://github.com/user-attachments/assets/6ac2a81e-5880-41af-91e5-844126d0d59f)

### Spawning Water Boss
![ForestGameArea_spawnWaterBoss](https://github.com/user-attachments/assets/75fe1ae7-16c3-4cb3-9e38-b4cd3d7161e6)

### Spawning Air Boss
![ForestGameArea_spawnAirBoss](https://github.com/user-attachments/assets/944adecf-f409-4313-8c09-11169f3add5a)

## Class Diagram
![uml_boss_trigger](https://github.com/user-attachments/assets/fc5af559-5f01-4cec-ba77-b6ff69801484)
