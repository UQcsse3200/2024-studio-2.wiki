This details the tests run for the creation of a [snake](https://github.com/UQcsse3200/2024-studio-2/wiki/Snake-Testing) entity. It tests various features and ensures the correct creation of that NPC. These tests can be located in `NPCFactoryTest.java` from lines 633 to 764.

# Testing Plan #
## Creation Tests ##
- `TestSnakeCreation()`: Tests the creation of a snake and ensures that the snake is not null.
- `TestSnakeName()`: Tests the snake is properly identified as a snake.
- `TestSnakeIsEntity()`: Tests that the snake is an entity.
- `TestSnakeHasPhysicsComponent()`: Tests the snake has a physics component to interact with the world.
- `TestSnakeHasPhysicsMovementComponent()`: Tests the chow has a physics movement component to interact with the world.
- `TestSnakeHasColliderComponent()`: Tests the snake has a hitbox and collides with other entities and objects.
- `TestSnakeHasConfigComponent()`: Tests the snake has a config component to ensure correct stats.
- `TestSnakeHasCorrectHP()`: Tests the snake has the correct HP (30HP).
- `TestSnakeHasCorrectBaseAttack()`: Tests the snake has the correct base attack stat (Default for all friendly NPC's should be 0).
- `TestSnakeHasCorrectSoundPath()`: Tests that the snake has the correct sound path which will indicate the NPC's dialogue use.
- `TestSnakeHasCorrectBaseHint()`: Tests that the snake's base hint is correct.

 ## Movement Tests ##
- `TestSnakeHasAnimation()`: Tests the has a working idle animation.
- `TestSnakeSetPosition()`: Tests the snake is spawned in the correct location.
