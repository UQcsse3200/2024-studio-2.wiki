## Overview

There are currently 2 animation states in combat: IDLE and MOVE.

- IDLE animations are started automatically when entities are added to the Combat Screen.

- MOVE animations are started when the player clicks on one of the Move buttons (Attack, Guard, Sleep, or Items). MOVE animations are stopped (and replaced with the IDLE animation) when a combat turn is being processed by the UI (i.e. after combat dialogue boxes close, Move buttons reshown, and the next turn begins).

An example of IDLE and MOVE animations are shown for Enemy Frog animations through [video testing](https://drive.google.com/file/d/1-NpkyGH5KSC7mT0JVqRv5ah-tRltjlW1/view?usp=drive_link)

## Implementation

### `CombatAnimationController` class

This class is responsible for switching between combat animations and the direction they are facing. (The player placed on the left side of the combat screen and therefore faces Right, while the Enemy/Boss faces Left). This centralized animation controller for all combat screen animal animations requires that `combat_idle` and `combat_move` be defined in the respective atlas file.

```java
/**
 * This class listens to events relevant to an entity's state in combat and plays the animation when one
 * of the events is triggered.
 */
public class CombatAnimationController extends Component {
    AnimationRenderComponent animator;

    @Override
    public void create() {
        super.create();
        // Get the AnimationRenderComponent associated with the entity and store it in the animator field
        animator = this.entity.getComponent(AnimationRenderComponent.class);
        entity.getEvents().addListener("idleLeft", this::animateIdleLeft);
        entity.getEvents().addListener("idleRight", this::animateIdleRight);
        entity.getEvents().addListener("moveLeft", this::animateMoveLeft);
        entity.getEvents().addListener("moveRight", this::animateMoveRight);
    }

    private void animateIdleLeft() {
        animator.setFlipX(true);
        animator.startAnimation("combat_idle");
    }

    private void animateIdleRight() {
        animator.setFlipX(false);
        animator.startAnimation("combat_idle");
    }

    private void animateMoveLeft() {
        animator.setFlipX(true);
        animator.startAnimation("combat_move");
    }

    private void animateMoveRight() {
        animator.setFlipX(false);
        animator.startAnimation("combat_move");
    }
}
```
### Animations are added in the `CombatAnimalFactory` class

This class is responsible for creating the entities of animals for displaying in the Combat Screen. It defines a function `createCombatBaseEnemy()` that is to be used by other functions to create animal-specific enemy entities. An example is shown below for creating the Chicken enemy in `createChickenCombatEnemy()`.

```java
/**
 * Factory to create display entities in the Combat Screen with predefined components.
 *
 * <p>Each NPC entity type should have a creation method that returns a corresponding entity.
 * Predefined entity properties can be loaded from configs stored as json files which are defined in 
 * "NPCConfigs".
 */
public class CombatAnimalFactory {
    private static final NPCConfigs configs =
            FileLoader.readClass(NPCConfigs.class, "configs/enemyNPCs.json");

    /**
     * Creates a base Combat NPC to be used by more specific NPC creation methods.
     *
     * @return entity
     */
    public static Entity createCombatBaseEnemy() {
        Entity entity =
                new Entity()
                        .addComponent(new PhysicsComponent())
                        .addComponent(new ColliderComponent());

        PhysicsUtils.setScaledCollider(entity, 0.9f, 0.4f);
        return entity;
    }

    /**
     * Creates chicken enemy as entity for combat display
     *
     * @return entity
     * */
    public static Entity createChickenCombatEnemy() {
        Entity chickenEnemy = createCombatBaseEnemy();
        BaseEnemyEntityConfig config = configs.chicken;
        chickenEnemy.setEnemyType(Entity.EnemyType.CHICKEN);

        TextureAtlas chickenAtlas = ServiceLocator.getResourceService().getAsset(config.getSpritePath(), TextureAtlas.class);
        AnimationRenderComponent animator = new AnimationRenderComponent(chickenAtlas);

        animator.addAnimation("combat_idle", 1.0f, Animation.PlayMode.LOOP);
        animator.addAnimation("combat_move", 0.1f, Animation.PlayMode.LOOP);

        chickenEnemy
                .addComponent(animator)
                .addComponent(new CombatAnimationController());

        chickenEnemy.scaleHeight(90.0f);

        return chickenEnemy;
    }
```
which is then used by specific spawn functions when the `CombatArea` is created, such as
```java
    /** The following functions spawn chicken, monkey, and frog entities as NPC's for static combat
     */
    private void spawnChicken() {
        Entity enemyDisplay = CombatAnimalFactory.createChickenCombatEnemy();
        spawnEntityAt(enemyDisplay, new GridPoint2(800, 328), true, true);
        this.enemyDisplay = enemyDisplay;
    }
```

## UML Diagram
![image](https://github.com/user-attachments/assets/fa9e28fc-1eeb-4465-bee8-e21a1fcdfb6a)

