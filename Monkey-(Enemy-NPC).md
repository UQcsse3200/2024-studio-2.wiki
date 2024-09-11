## Overview ##
The Monkey NPC is an advanced enemy NPC that is extremely swift and agile enemy, inhabiting the Land Kingdom. It has a speed of 3 units and moves very quickly and erratically, making it a formidable enemy. Its high speed and agility allow it to swiftly evade enemies. To defeat them in combat the player needs to catch them first. However, despite its speed it's health bar is relatively low.

![image](https://github.com/user-attachments/assets/1bc9bb67-163b-4d0a-96a6-8d5c98345eca)

## Special Attack ## 
The monkey has a unique feature implemented during general map exploration gameplay. This special feature is allows it to [throw bananas](https://github.com/UQcsse3200/2024-studio-2/wiki/Banana-Attack-(Monkey-NPC)) at the player, adding an extra layer of challenge to the game and keeping the player entertained. 

## Enemy Stats ## 
Enemy Monkey NPC stats are defined in an NPC.json file which are loaded into the game using the FileLoader class.
* Health : 8
* Base Attack : 2
* Base Defense : 1
* Speed : 3

## Monkey Enemy NPC Implementation ##
The monkey enemy NPC is spawned through the EnemyFactory class, which is responsible for creating non-playable character (NPC) entities.

Creation of monkey enemy NPC, along with texture and animation:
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

