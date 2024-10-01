# Overview

The Griffin (Air) boss is an enemy in the game with animations reflecting it flying:

<img src="https://github.com/user-attachments/assets/980ab641-f70f-4487-888c-3c1c7a0e8705" height=150>

Gust of Wind, which Griffin shoots toward player while flying away.

<img src="https://github.com/user-attachments/assets/5956aa29-5b80-4254-9d1d-69fe4b3b6f8f" height=150>

# Implementation


## `AirBossAnimationController` class
```java
public class AirBossAnimationController extends Component {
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
public static Entity createAirBossEntity(Entity target) {
        Entity airBoss = createBossNPC(target, Entity.EnemyType.AIR_BOSS);
        BaseEnemyEntityConfig config = configs.airBoss;
        airBoss.setEnemyType(Entity.EnemyType.AIR_BOSS);

        AnimationRenderComponent animator =
                new AnimationRenderComponent(
                        ServiceLocator.getResourceService().getAsset(config.getSpritePath(), TextureAtlas.class));
        animator.addAnimation("wander", 0.1f, Animation.PlayMode.LOOP);
        animator.addAnimation("chase", 0.1f, Animation.PlayMode.LOOP);

        airBoss
                .addComponent(animator)
                .addComponent(new AirBossAnimationController());

        airBoss.getComponent(AnimationRenderComponent.class).scaleEntity();
        airBoss.scaleHeight(6.0f);

        return airBoss;
    }
```

## `WindGustAnimationController` class
```java
public class WindGustAnimationController extends Component {
    AnimationRenderComponent animator;

    @Override
    public void create() {
        super.create();
        animator = this.entity.getComponent(AnimationRenderComponent.class);
        entity.getEvents().addListener("ProjectileMove", this::animateWaterSpiral);
    }

    private void animateWaterSpiral() {
        animator.startAnimation("windGust");
    }
}
```

### Used in `ProjectileFactory` class

```java
public static Entity createWindGust(Entity target) {
    Entity windGust = createBaseProjectile(target);
    BaseEnemyEntityConfig config = configs.windGust;

    AITaskComponent aiTaskComponent = new AITaskComponent();
    aiTaskComponent.addTask(new ProjectileMovementTask(target, 10));

    windGust.addComponent(aiTaskComponent);

    TextureAtlas windGustAtlas = ServiceLocator.getResourceService().getAsset(config.getSpritePath(), TextureAtlas.class);

    AnimationRenderComponent animator = new AnimationRenderComponent(windGustAtlas);
    animator.addAnimation("windGust", 0.1f, Animation.PlayMode.LOOP);

    windGust
            .addComponent(animator)
            .addComponent(new WindGustAnimationController());
    windGust.setScale(5.0f, 5.0f);

    windGust.getComponent(PhysicsMovementComponent.class).changeMaxSpeed(new Vector2(config.getSpeed(), config.getSpeed()));

    return windGust;
  }
```

# Testing Plan

## Visual Testing - https://youtu.be/yU9CXT3zjS0

https://github.com/user-attachments/assets/8cd3d9bb-1fea-43e9-b8b3-2c146fc2736d


# UML Diagram
![airAnimation](https://github.com/user-attachments/assets/c7cf604c-acd8-494e-a210-ebecacae5f33)
