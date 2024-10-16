## Triggering combat
In `PlayerActions` class, add a listener to listen to the trigger to start combat
```java
entity.getEvents().addListener("startCombat", this::startCombat);
```
which calls this method which will goes into the pre-combat cutscene
```java
  public void startCombat(Entity enemy) {
    // Stop player movement
    stopWalking();
    // Goes into the pre-combat cutscene
    game.addPreCombatCutsceneScreen(player, enemy);
  }
```

the screen will go transitioned into the screen from `PreCombatCutsceneScreen` class, which after 3 seconds will transition into to the combat screen.
```java
public class PreCombatCutsceneScreen extends ResizableScreen {
    private static final float CUTSCENE_DURATION = 3.0f; // Cutscene lasts for 3 seconds
    private float timeElapsed = 0;
    private boolean transition;
    ...

    @Override
    public void render(float delta) {
      if (!isPaused) {
        physicsEngine.update();
        ServiceLocator.getEntityService().update();
        renderer.render();

        timeElapsed += delta;
        if (timeElapsed >= CUTSCENE_DURATION && !transition) {
          transition = true;
          logger.info("Cutscene finished, transitioning to combat screen");

          // Stop the cutscene music before transitioning
          AudioManager.stopMusic();

          game.setScreen(new CombatScreen(game, oldScreen, oldScreenServices, player, enemy));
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

<img width="1238" alt="image" src="https://github.com/user-attachments/assets/18e5ac0b-4795-4526-b112-43ee76d0f995">

### For Land enemy NPCs:



https://github.com/user-attachments/assets/3da206c3-8cc0-4351-a4cd-a009a058dfce




### For Underwater enemy NPCs:


https://github.com/user-attachments/assets/331a775d-883a-46a1-a8ac-b66d4bd0a972




### For Sky enemy NPCs:

https://github.com/user-attachments/assets/e032f0cb-0a7f-4105-b9e2-f562f062c9f9

