# Overview
The transition from the regular game to boss functionality includes the implementation of transitions for three specific bosses: **Leviathan (Water Boss)**, **Griffin (Air Boss)**, and **Kanga (Land Boss)**. The event starts from triggering the spawn of the respective boss, visual/audio effects during boss chases, and ends with the cutscene-triggered combat. Each boss has a unique transition with thematic elements based on their environment.

## **Kanga (Land Boss):**
- **Visuals**: Outback scenery, grassy terrain, and a looming sunset with Kanga towering against the horizon.
- **Audio**: Booming tension with heartbeats, reflecting the impending challenge.

![final_boss_kangaroo_idle](https://github.com/user-attachments/assets/672ba2ba-5f23-456c-bfdd-8a86e2061f1b)
## **Leviathan (Water Boss):**
- **Visuals**: Oceanic background with crashing waves and Abyssdrake rising from the depths.
- **Audio**: Tension sound and heartbeats, matching the watery environment.

![water_boss_idle](https://github.com/user-attachments/assets/009bb281-8f53-4b18-8a95-4843aec5553e)

## **Griffin (Air Boss):**
- **Visuals**: Sky-high scene with floating clouds and Skylash soaring majestically.
- **Audio**: Airy soundscapes with the sound of flapping wings and heartbeats.

![air_boss_idle](https://github.com/user-attachments/assets/d2a64e14-f579-4212-b46b-1a10175145b2)

# Implementation
## Triggering the spawn
In class `ForestGameArea`, add a listener to detect the event triggering the spawn of each bosses
```java
    // Add listener for event which will trigger the spawn of a Boss
    player.getEvents().addListener("spawnLandBoss", this::spawnKangarooBoss);
    player.getEvents().addListener("spawnWaterBoss", this::spawnWaterBoss);
    player.getEvents().addListener("spawnAirBoss", this::spawnAirBoss);
    // Initialise the flag when creating the area
    landBossSpawned = false;
    airBossSpawned = false;
    waterBossSpawned = false;
```
which then calls the method to spawn the boss, with a flag to check whether it has spawned already to prevent multiple spawn of the boss
```java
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

### Currently, the task which trigger the spawn of Kanga: to walk, and to attack (press spacebar)
![image](https://github.com/user-attachments/assets/3eb43bdd-441f-4d0c-955f-b9da3cf987c8)

### After completing the required tasks, the Kanga Boss will spawn
![image](https://github.com/user-attachments/assets/a2287590-645e-47d8-a458-2fd44e5096dd)


## Boss Chase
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
### The visual effects include the screen corners dimming and health bar beating.
![image](https://github.com/user-attachments/assets/dd3b3bc0-ee54-40ae-beb9-e8076e4d4cfe)

## Triggering combat
In `PlayerActions` class, add a listener to listen to the trigger to start combat
```java
entity.getEvents().addListener("startCombat", this::startCombat);
```
which calls this method which will determine whether to go into a cutscene first before the actual combat if that enemy is a boss
```java
  public void startCombat(Entity enemy){
    AITaskComponent aiTaskComponent = enemy.getComponent(AITaskComponent.class);
    PriorityTask currentTask = aiTaskComponent.getCurrentTask();

    if ((currentTask instanceof WanderTask && ((WanderTask) currentTask).isBoss() ||
            (currentTask instanceof ChaseTask  && ((ChaseTask) currentTask).isBoss()))) {
      currentTask.stop();
      game.addBossCutsceneScreen(enemy);
    } else {
      game.addCombatScreen(enemy);
    }
  }
```
if `addBossCutsceneScreen(enemy)` is called, the screen will go transitioned into the screen from `BossCutsceneScreen` class, which after 3 seconds will transition into to the combat screen.
```java
public class BossCutsceneScreen extends ScreenAdapter {
    private static final float CUTSCENE_DURATION = 3.0f; // Cutscene lasts for 3 seconds
    private float timeElapsed = 0;
    private boolean transition;
    ...

    public void render(float delta) {
        if (!isPaused) {
            physicsEngine.update();
            ServiceLocator.getEntityService().update();
            renderer.render();

            timeElapsed += delta;
            if (timeElapsed >= CUTSCENE_DURATION && !transition) {
                transition = true;
                logger.info("Cutscene finished, transitioning to combat screen");
                // dispose();
                game.setScreen(new CombatScreen(game, oldScreen, oldScreenServices, enemy));
            }
        }
    }

    private void createUI() {
        // animate the cutscene
    }
    ...
}
```
### The cutscene shows an animation of the Boss NPC sprite, with its name sliding from the sides of the screen.

![kanga](https://github.com/user-attachments/assets/09d33d41-b792-483b-b5de-c593f00c1f14)

![Abyss](https://github.com/user-attachments/assets/86c97de2-814a-47e8-8db1-9b7e31c29e5f)

![Griph](https://github.com/user-attachments/assets/2c8ca1dd-935f-4c7f-a497-5681910649df)

# Testing Plan
Testing ensures that the functionalities being developed work as expected, which roughly includes:
- Triggering the boss spawn correctly
- Starting/Stopping audio/visual effects at the right time
- Transitioning into cutscene and combat works correctly

## Code Coverage & Reliability Report

### Code Coverage Summary:
- **Line Coverage**: 76.0% - This measures how much of the executable code has been tested. Uncovered lines are mainly tied to graphical rendering, where visual confirmation is more reliable than automated testing.

### Bugs and Vulnerabilities:
- **Bugs**: 0 - No bugs have been identified in the code.
- **Vulnerabilities**: 0 - No security vulnerabilities were detected, ensuring the system is secure.

### Maintainability:
- **Code Smells**: 7 - These refer to areas in the code that could be improved for readability, maintainability, or efficiency. However, they do not negatively impact the performance or functionality of the game.


## Visual Testing - https://youtu.be/yU9CXT3zjS0

https://github.com/user-attachments/assets/8cd3d9bb-1fea-43e9-b8b3-2c146fc2736d

# UML Diagram
<img width="1102" alt="image" src="https://github.com/user-attachments/assets/475e2ff7-5a88-4e99-8070-990e96afec95">