# Implementation

## In `ForestGameArea`, the listeners "defeat...Boss" is added to listen for event which spawns the boss:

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