# Hive Enemy

<img width="372" alt="image" src="https://github.com/user-attachments/assets/5be3cdda-c976-4aaf-80ae-8f78ac67bea6">

The **Hive enemy** is a non-playable entity that spawns and releases swarms of bees to chase and attack the target, typically a player. It features predefined AI tasks that control the behavior of the bees, making them actively seek out and engage the target. 

### Key Features:
- **Defensive Structure**: The Hive acts as a base that spawns bees to attack the target.
- **Bee Swarms**: The primary method of offense, where the bees continuously chase and attempt to damage the target.
- **Floating Animation**: The Hive has a unique floating animation, providing it with a distinct visual presence.

# Example of Usage

### Calling in ForestGameArea.java
java```generator = () -> ProjectileFactory.createHive(player);
       spawnHive(generator, 5, 0.1, 1);```

### Spawn Hive
`public static Entity createHive(Entity target) {`
    `BaseEnemyEntityConfig config = configs.hive;`

    `AnimationRenderComponent animator =`
            `new AnimationRenderComponent(`
                    `ServiceLocator.getResourceService().getAsset(config.getSpritePath(), TextureAtlas.class));`
    `animator.addAnimation("float", 0.1f, Animation.PlayMode.LOOP);`

    `Entity hive = createBaseProjectile(target, config, 2f, animator, new HiveAnimationController());`

    `hive.getComponent(AITaskComponent.class).addTask(new HiveTask(target));`
    `hive.setEnemyType(Entity.EnemyType.HIVE);`

    `return hive;`
  `}`
The bees and the hive create a challenging dynamic where players must deal with both the entity and its aggressive swarm, requiring strategic responses to overcome.