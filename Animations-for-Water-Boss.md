# Overview

The Leviathan (Water) boss is an enemy in the game with animations reflecting four primary states:

- **Wander Animation**: The Leviathan idly moves within its territory when not engaged with the player.
- **Chase Animation**: The Leviathan aggressively chases the player.

<img src="https://github.com/user-attachments/assets/1d380dae-06bd-4e14-8774-8d2f46ceb420" height=150>

Water Spiral animation, which Leviathan shoots toward the player.

<img src="https://github.com/user-attachments/assets/9661ab6c-4f70-4f2b-8b8b-1f0f6df3a747" height=150>


# Implementation

## `WaterBossAnimationController` class
```java
public class WaterBossAnimationController extends Component {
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
public static Entity createWaterBossEntity(Entity target) {
        Entity waterBoss = createBossNPC(target, Entity.EnemyType.WATER_BOSS);
        BaseEnemyEntityConfig config = configs.waterBoss;
        waterBoss.setEnemyType(Entity.EnemyType.WATER_BOSS);

        AnimationRenderComponent animator =
                new AnimationRenderComponent(
                        ServiceLocator.getResourceService().getAsset(config.getSpritePath(), TextureAtlas.class));
        animator.addAnimation("wander", 0.1f, Animation.PlayMode.LOOP);
        animator.addAnimation("chase", 0.1f, Animation.PlayMode.LOOP);

        waterBoss
                .addComponent(animator)
                .addComponent(new WaterBossAnimationController());

        waterBoss.getComponent(AnimationRenderComponent.class).scaleEntity();
        waterBoss.scaleHeight(5.0f);

        return waterBoss;
    }
```

## `WaterSpiralAnimationController` class
```java
public class WaterSpiralAnimationController extends Component {
    AnimationRenderComponent animator;

    @Override
    public void create() {
        super.create();
        animator = this.entity.getComponent(AnimationRenderComponent.class);
        entity.getEvents().addListener("ProjectileMove", this::animateWaterSpiral);
    }

    private void animateWaterSpiral() {
        animator.startAnimation("waterSpiral");
    }
}


```

### Used in `ProjectileFactory` class

```java
public static Entity createWaterSpiral(Entity target) {
    Entity waterSpiral = createBaseProjectile(target);
    BaseEnemyEntityConfig config = configs.waterSpiral;

    AITaskComponent aiTaskComponent = new AITaskComponent();
    aiTaskComponent.addTask(new ProjectileMovementTask(target, 10));

    waterSpiral.addComponent(aiTaskComponent);

    TextureAtlas waterSpiralAtlas = ServiceLocator.getResourceService().getAsset(config.getSpritePath(), TextureAtlas.class);

    AnimationRenderComponent animator = new AnimationRenderComponent(waterSpiralAtlas);
    animator.addAnimation("waterSpiral", 0.1f, Animation.PlayMode.LOOP);

    waterSpiral
            .addComponent(animator)
            .addComponent(new WaterSpiralAnimationController());
    waterSpiral.setScale(3.0f, 3.0f);

    waterSpiral.getComponent(PhysicsMovementComponent.class).changeMaxSpeed(new Vector2(config.getSpeed(), config.getSpeed()));

    return waterSpiral;
  }
```

# Testing Plan

## Visual Testing - https://youtu.be/yU9CXT3zjS0

https://github.com/user-attachments/assets/8cd3d9bb-1fea-43e9-b8b3-2c146fc2736d

# UML Diagram

![waterAnimation](https://github.com/user-attachments/assets/27748513-90a0-4f7e-8631-de394c75dc68)
