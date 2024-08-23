This details the tests run for the creation of a snake entity. It tests various features and ensures the correct creation of that NPC. These tests can be located in `NPCFactoryTest.java` from lines 633 to 764.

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

 ## Movement Tests ##
- `TestSnakeHasAnimation()`: Tests the has a working idle animation.
- `TestSnakeSetPosition()`: Tests the snake is spawned in the correct location.

## Interaction Tests ##
- `TestSnakeGetInitialHintLevel()`: Tests the snake's hint system by getting the initial hint level from which the hints cycle from.
- `TestUpdateSnakeHint()`: Tests the hint levels change so the same hint is displayed one after another.
- `TestSnakeHintIsNotNull()`: Tests the hint exists.