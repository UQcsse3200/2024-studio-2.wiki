# Overview

The Kanga (Land) boss is an enemy in the game with animations reflecting two primary states:

- **Wander Animation**: The Kanga idly moves within its territory when not engaged with the player.

<img src="https://github.com/user-attachments/assets/a5b56c1d-9a23-4780-9e06-b04b5db2cac3" height=150>

- **Chase Animation**: The Kanga aggressively chases the player.

<img src="https://github.com/user-attachments/assets/bc1007cb-5c1e-448b-b3af-d94ca1b41bab" height=150>

Kanga boss also has the special ability to spawn little Joeys to attack the player.

<img src="https://github.com/user-attachments/assets/08e6d7d1-6725-4728-b2d3-0b72af1a32ed" height=150>


# Implementation

## `KangaBossAnimationController` class

```java
public class KangaBossAnimationController extends Component {
    AnimationRenderComponent animator;

    @Override
    public void create() {
        super.create();
        animator = this.entity.getComponent(AnimationRenderComponent.class);
        entity.getEvents().addListener("wanderLeft", this::animateWanderLeft);
        entity.getEvents().addListener("wanderRight", this::animateWanderRight);
        entity.getEvents().addListener("chaseLeft", this::animateChaseLeft);
        entity.getEvents().addListener("chaseRight", this::animateChaseRight);
    }

    private void animateWanderLeft() {
        animator.setFlipX(true);
        animator.startAnimation("wander");
    }

    private void animateWanderRight() {
        animator.setFlipX(false);
        animator.startAnimation("wander");
    }

    private void animateChaseLeft() {
        animator.setFlipX(true);
        animator.startAnimation("chase");
    }

    private void animateChaseRight() {
        animator.setFlipX(false);
        animator.startAnimation("chase");
    }
}
```

### Used in `BossFactory` class

```java
    public static Entity createKangaBossEntity(Entity target) {
        Entity kangarooBoss = createBossNPC(target, Entity.EnemyType.KANGAROO);
        BaseEnemyEntityConfig config = configs.kangarooBoss;
        kangarooBoss.setEnemyType(Entity.EnemyType.KANGAROO);

        AnimationRenderComponent animator =
                new AnimationRenderComponent(
                        ServiceLocator.getResourceService().getAsset(config.getSpritePath(), TextureAtlas.class));
        animator.addAnimation("wander", 0.1f, Animation.PlayMode.LOOP);
        animator.addAnimation("chase", 0.1f, Animation.PlayMode.LOOP);

        kangarooBoss.addComponent(animator)
            .addComponent(new KangaBossAnimationController());

        kangarooBoss.getComponent(AnimationRenderComponent.class).scaleEntity();
        kangarooBoss.scaleHeight(4.0f);

        return kangarooBoss;
    }
```

## `JoeyAnimationController`
```java
public class JoeyAnimationController extends Component {
    AnimationRenderComponent animator;

    @Override
    public void create() {
        super.create();
        // Get the AnimationRenderComponent associated with the entity and store it in the animator field
        animator = this.entity.getComponent(AnimationRenderComponent.class);
        entity.getEvents().addListener("spawnStart", this::animateSpawn);
        entity.getEvents().addListener("wanderLeft", this::animateWanderLeft);
        entity.getEvents().addListener("wanderRight", this::animateWanderRight);
        entity.getEvents().addListener("chaseLeft", this::animateChaseLeft);
        entity.getEvents().addListener("chaseRight", this::animateChaseRight);
    }

    private void animateSpawn() {
        animator.startAnimation("spawn");
    }

    private void animateWanderLeft() {
        animator.setFlipX(true);
        animator.startAnimation("wander");
    }

    private void animateWanderRight() {
        animator.setFlipX(false);
        animator.startAnimation("wander");
    }

    private void animateChaseLeft() {
        animator.setFlipX(true);
        animator.startAnimation("chase");
    }

    private void animateChaseRight() {
        animator.setFlipX(false);
        animator.startAnimation("chase");
    }
}
```

### Used in `EnemyFactory` class

```java
public static Entity createJoey(Entity target) {
    Entity joey = createBaseEnemy(target, EnemyType.JOEY);
    BaseEnemyEntityConfig config = configs.joey;
    joey.setEnemyType(Entity.EnemyType.JOEY);

    AnimationRenderComponent animator =
            new AnimationRenderComponent(
                    ServiceLocator.getResourceService().getAsset(config.getSpritePath(), TextureAtlas.class));
    animator.addAnimation("wander", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("chase", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("spawn", 1.0f, Animation.PlayMode.NORMAL);

    joey.addComponent(animator)
        .addComponent(new JoeyAnimationController());

    joey.getComponent(AnimationRenderComponent.class).scaleEntity();

    return joey;
  }
```

# Testing Plan

## Visual Testing - https://youtu.be/yU9CXT3zjS0

https://github.com/user-attachments/assets/8cd3d9bb-1fea-43e9-b8b3-2c146fc2736d

# UML Diagram

![kangaAnimation](https://github.com/user-attachments/assets/003b1fbe-ee12-4bd6-8d0a-b3f843a1566c)