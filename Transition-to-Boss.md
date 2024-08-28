# Overview
The transition from regular game to boss functionality covers the event from triggering the spawn of the Final Boss (Kanga), the visual/audio effects during the boss chases, up to the point where both characters hitboxes collide thus triggering the cutscene going into combat with the boss.

# Implementation
### Triggering the spawn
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

### Boss Chase
Adding an attribute to specify if NPC entity in class `ChaseTask` and `WanderTask` (used in `AITaskComponent` when creating an NPC)
```java
private final boolean isBoss;

  public ChaseTask(Entity target, int priority, float viewDistance, float maxChaseDistance, boolean isBoss) {
    ...
    this.isBoss = isBoss;
  }
```
The method to create a Boss NPC entity, where `WanderTask` and `ChaseTask` are attached with `isBoss` as `true`
```java
public static Entity createBossNPC(Entity target) {
    AITaskComponent aiComponent =
            new AITaskComponent()
                    .addTask(new WanderTask(new Vector2(2f, 2f), 2f, true))
                    .addTask(new ChaseTask(target, 10, 3f, 4f, true));
    Entity npc =
            new Entity()
                    .addComponent(new PhysicsComponent())
                    .addComponent(new PhysicsMovementComponent())
                    .addComponent(new ColliderComponent())
                    .addComponent(new HitboxComponent().setLayer(PhysicsLayer.NPC))
                    .addComponent(new TouchAttackComponent(PhysicsLayer.PLAYER, 1.5f))
                    .addComponent(aiComponent);

    PhysicsUtils.setScaledCollider(npc, 0.9f, 0.4f);
    return npc;
  }
```
In method `start()` and `stop()` in `ChaseTask`, add conditions to start/stop the effects once the chase started/stopped
```java
public void start() {
    ...
    if (this.isBoss) {
        playTensionSound();
        this.target.getEvents().trigger("startHealthBarBeating");
    }
}
public void stop() {
    ...
    if (this.isBoss) {
        stopTensionSound();
        this.target.getEvents().trigger("stopHealthBarBeating");
    }
}
```
With these two methods to play/stop the tension (heart beating) sound
```java
  void playTensionSound() {
    if (heartbeatSound == null && ServiceLocator.getResourceService() != null) {
      heartbeatSound = ServiceLocator.getResourceService().getAsset(heartbeat, Music.class);
      heartbeatSound.setLooping(true);
      heartbeatSound.setVolume(1.0f);
    }
    if (heartbeatSound != null) {
      ForestGameArea.pauseMusic();
      heartbeatSound.play();
    }
  }

  void stopTensionSound() {
    if (heartbeatSound != null) {
      ForestGameArea.playMusic();
      heartbeatSound.stop();
    }
  }
```
In the `PlayerStatsDisplay` class, add listeners to detect the triggers mentioned
```java
    // Add listener for kanga chase start/stop to trigger beating effect
    entity.getEvents().addListener("startHealthBarBeating", this::startHealthBarBeating);
    entity.getEvents().addListener("stopHealthBarBeating", this::stopHealthBarBeating);
```
Then calls the said methods
```java
  public void startHealthBarBeating() {
    // Stop any existing beating actions
    heartImage.clearActions();
    vignetteImage.clearActions();

    vignetteImage.setVisible(true);

    heartImage.addAction(Actions.forever(
            Actions.sequence(
                    Actions.scaleTo(1.0f, 1.05f, 0.3f), // Slightly enlarge
                    Actions.scaleTo(1.0f, 0.95f, 0.3f)  // Return to normal size
            )
    ));

    vignetteImage.addAction(Actions.forever(
            Actions.sequence(
                    Actions.fadeIn(0.3f), // Fade in for vignette effect
                    Actions.fadeOut(0.3f)  // Fade out for vignette effect
            )
    ));
  }

  public void stopHealthBarBeating() {
    heartImage.clearActions();
    vignetteImage.clearActions();
    vignetteImage.setVisible(false); // Hide vignette when not beating
    heartImage.setScale(1.0f); // Reset to normal scale
  }
```

# Testing Plan

# UML Diagram