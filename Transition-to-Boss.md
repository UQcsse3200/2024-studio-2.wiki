# Overview
The transition from regular game to boss functionality covers the event from triggering the spawn of the Final Boss (Kanga), the visual/audio effects during the boss chases, up to the point where both characters hitboxes collide thus triggering the cutscene going into combat with the boss.

# Implementation
## Triggering the spawn
In class `ForestGameArea`, add a listener to detect the event triggering the spawn of Kanga Boss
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
### After completing the required quest, the Kanga Boss will spawn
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
      ((ChaseTask) currentTask).stop();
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
        logger.debug("Creating cutscene UI");
        Stage stage = ServiceLocator.getRenderService().getStage();

        // Create black bars
        Texture topBarTexture = new Texture("images/black_bar.png");
        Texture bottomBarTexture = new Texture("images/black_bar.png");
        Texture enemyImageTexture = new Texture("images/final_boss_kangaroo_idle.png");

        Image topBar = new Image(topBarTexture);
        Image bottomBar = new Image(bottomBarTexture);

        topBar.setSize(Gdx.graphics.getWidth(), Gdx.graphics.getHeight() / 6f);
        bottomBar.setSize(Gdx.graphics.getWidth(), Gdx.graphics.getHeight() / 6f);

        topBar.setPosition(0, Gdx.graphics.getHeight() - topBar.getHeight());
        bottomBar.setPosition(0, 0);

        BitmapFont defaultFont = new BitmapFont();
        defaultFont.getData().setScale(2.0f);

        // Create label style with the font
        Label.LabelStyle labelStyle = new Label.LabelStyle();
        labelStyle.font = defaultFont;
        labelStyle.fontColor = Color.BLACK;

        Label enemyNameLabel = new Label("Kanga", labelStyle);
        enemyNameLabel.setAlignment(Align.center);

        Image enemyImage = new Image(enemyImageTexture);

        // Animate enemy name label (flash effect)
        enemyNameLabel.addAction(
                Actions.sequence(
                        Actions.alpha(0f),
                        Actions.repeat(5,
                                Actions.sequence(
                                        Actions.fadeIn(0.2f),
                                        Actions.fadeOut(0.2f)
                                )
                        ),
                        Actions.fadeIn(0.2f) // Finally, keep it visible
                )
        );

        // Centered positions
        float centerX = (Gdx.graphics.getWidth() - 500) / 2f;
        float centerY = (Gdx.graphics.getHeight() - 500) / 2f;

        // Initial positions for sliding animations
        enemyImage.setPosition(0, centerY); // Start from off-screen left
        enemyNameLabel.setPosition(Gdx.graphics.getWidth(), centerY - 80); // Start from off-screen right

        // Animate enemy image (slide-in effect)
        enemyImage.addAction(
                Actions.sequence(
                        Actions.moveTo(centerX, centerY, 2f, Interpolation.pow5Out)
                )
        );

        // Animate enemy name label (slide-in effect)
        enemyNameLabel.addAction(
                Actions.sequence(
                        Actions.moveTo(centerX + 250, centerY - 80, 2f, Interpolation.pow5Out)
                )
        );

        // Table layout for positioning
        Table table = new Table();
        table.setFillParent(true);
        table.center();
        table.add(enemyImage).width(500).height(500);
        table.row();
        table.add(enemyNameLabel);

        // Add actors to stage
        stage.addActor(topBar);
        stage.addActor(bottomBar);
        stage.addActor(table);
    }
    ...
}
```
### The cutscene shows an animation of the Boss NPC sprite, with its name sliding from the sides of the screen.
![image](https://github.com/user-attachments/assets/af8cde7c-9d14-4183-add8-50fe8256c60c)

# Testing Plan
The testing done will determine and ensure that the functions work as expected:
- the boss spawn correctly
- audio/visual effects start and stop at the right time
- the transition into combat works correctly, for both base NPC and Boss NPC enemies

# UML Diagram