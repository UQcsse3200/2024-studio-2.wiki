# Overview

Handle the event triggers and event listeners which spawn the boss into the main game (After completing required quests).

# Implementation

### In `QuestManager`, triggers for the events which spawns the boss "defeat...Boss", and also once the boss is defeated "...BossDefeated".
```java
    public QuestManager(Entity player) {
        player.getEvents().addListener("landBossDefeated",
              () ->  player.getEvents().trigger("defeatLandBoss"));
        player.getEvents().addListener("waterBossDefeated",
                () ->  player.getEvents().trigger("defeatWaterBoss"));
        player.getEvents().addListener("airBossDefeated",
                () ->  player.getEvents().trigger("defeatAirBoss"));
    }
```

### In `ForestGameArea`, the listeners "defeat...Boss" is added to listen for event which spawns the boss:
```java
  @Override
  public void create() {
    .
    .
    .
    player.getEvents().addListener("defeatLandBoss", this::spawnKangarooBoss);
    player.getEvents().addListener("defeatWaterBoss", this::spawnWaterBoss);
    player.getEvents().addListener("defeatAirBoss", this::spawnAirBoss);
    .
    .
    .
  }

  private void spawnKangarooBoss() {
    if (!kangarooBossSpawned) {
      Entity kangarooBoss = BossFactory.createKangaBossEntity(player);
      kangarooBoss.getEvents().addListener("spawnJoey", this::spawnJoeyEnemy);
      spawnEntityOnMap(kangarooBoss);
      enemies.add(kangarooBoss);
      kangarooBossSpawned = true;
    }
  }

  private void spawnWaterBoss() {
    if (!waterBossSpawned) {
      Entity waterBoss = BossFactory.createWaterBossEntity(player);
      waterBoss.getEvents().addListener("spawnWaterSpiral", this::spawnWaterSpiral);
      spawnEntityOnMap(waterBoss);
      enemies.add(waterBoss);
      waterBossSpawned = true;
    }
  }

  private void spawnAirBoss() {
    if (!airBossSpawned) {
      Entity airBoss = BossFactory.createAirBossEntity(player);
      airBoss.getEvents().addListener("spawnWindGust", this::spawnWindGust);
      spawnEntityOnMap(airBoss);
      enemies.add(airBoss);
      airBossSpawned = true;
    }
  }

  private void spawnEntityOnMap(Entity entity) {
    GridPoint2 minPos = new GridPoint2(PLAYER_SPAWN.x - 15, PLAYER_SPAWN.y - 15);
    GridPoint2 maxPos = new GridPoint2(PLAYER_SPAWN.x + 15, PLAYER_SPAWN.y + 15);

    GridPoint2 randomPos = RandomUtils.random(minPos, maxPos);
    // Prevent spawn camping
    while (Math.abs(randomPos.x - PLAYER_SPAWN.x) <= 5 && Math.abs(randomPos.y - PLAYER_SPAWN.y) <= 5) {
      randomPos = RandomUtils.random(minPos, maxPos);
    }

    spawnEntityAt(entity, randomPos, true, true);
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
![uml_boss_trigger](https://github.com/user-attachments/assets/fc5af559-5f01-4cec-ba77-b6ff69801484)
