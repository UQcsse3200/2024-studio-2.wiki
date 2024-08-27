# Overview
The transition from regular game to boss functionality covers the event from triggering the spawn of the Final Boss (Kanga), the visual/audio effects during the boss chases, up to the point where both characters hitboxes collide thus triggering the cutscene going into combat with the boss.

# Usage
Listener to detect the event triggering the spawn of Kanga Boss
```java
    // Add listener for event which will trigger the spawn of Kanga Boss
    ServiceLocator.getEventService().globalEventHandler.addListener("spawnKangaBoss", this::spawnKangarooBoss);
    // Initialize the flag when creating the area
    kangarooBossSpawned = false;
```
which then calls the method to spawn the boss, with a flag to check whether it has spawned already to prevent multiple spawn of the boss
```java
  private void spawnKangarooBoss() {
    if (!kangarooBossSpawned) {
      // Create entity
      Entity kangarooBoss = NPCFactory.createKangaBossEntity(player);
      // Create in the world
      spawnEntityAt(kangarooBoss, KANGAROO_BOSS_SPAWN, true, true);
      // Set flag to true after Kanga Boss is spawned
      kangarooBossSpawned = true;
    }
  }
```



# Testing Plan

# UML Diagram