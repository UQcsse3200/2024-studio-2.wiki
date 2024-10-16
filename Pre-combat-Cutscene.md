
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