## Overview ##
The Monkey NPC is an advanced enemy NPC that is extremely swift and agile enemy, inhabiting the Land Kingdom. It has a speed of 3 units and moves very quickly and erratically, making it a formidable enemy to avoid. Its high speed and agility allow it to rapidly close the distance to its target and catch them off guard, before they initiate combat. However, they are also weaker with a low amount of health.

![image](https://github.com/user-attachments/assets/1bc9bb67-163b-4d0a-96a6-8d5c98345eca)

## Enemy Stats ## 
Enemy Monkey NPC stats are defined in an NPC.json file which are loaded into the game using the FileLoader class.
* Health : 8
* Base Attack : 2
* Base Defense : 1
* Speed : 3

## Monkey Enemy NPC Implementation ##
The monkey enemy NPC is spawned through the EnemyFactory class, which is responsible for creating non-playable character (NPC) entities.

Example creation of a monkey enemy NPC, along with texture and animation:
```java

public static Entity createMonkey(Entity target) {
    Entity monkey = createBaseEnemy(target, EnemyType.MONKEY);
    BaseEntityConfig config = configs.monkey;

    AnimationRenderComponent animator =
            new AnimationRenderComponent(
                    ServiceLocator.getResourceService().getAsset("images/monkey.atlas", TextureAtlas.class));
    animator.addAnimation("run_down", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("run_up", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("run_left", 0.1f, Animation.PlayMode.LOOP);
    animator.addAnimation("run_right", 0.1f, Animation.PlayMode.LOOP);
    //implement other monkey enemy NPC movement animation

    monkey
            .addComponent(new CombatStatsComponent(config.health, config.baseAttack))
            .addComponent(animator)
            .addComponent(new MonkeyAnimationController());

    monkey.getComponent(AnimationRenderComponent.class).scaleEntity();
    monkey.getComponent(PhysicsMovementComponent.class).changeMaxSpeed(new Vector2(config.speed, config.speed));

    return monkey;
  }

```

