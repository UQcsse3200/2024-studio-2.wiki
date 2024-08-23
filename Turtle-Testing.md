This details the tests run for the creation of a turtle entity. It tests various features and ensures the correct creation of that NPC. These tests can be located in `NPCFactoryTest.java` from lines 498 to 629.

# Testing Plan #
## Creation Tests ##
- `TestTurtleCreation()`: Tests the creation of a turtle and ensures that the turtle is not null.
- `TestTurtleName()`: Tests the turtle is properly identified as a turtle.
- `TestTurtleIsEntity()`: Tests that the turtle is an entity.
- `TestTurtleHasPhysicsComponent()`: Tests the turtle has a physics component to interact with the world.
- `TestTurtleHasPhysicsMovementComponent()`: Tests the chow has a physics movement component to interact with the world.
- `TestTurtleHasColliderComponent()`: Tests the turtle has a hitbox and collides with other entities and objects.
- `TestTurtleHasConfigComponent()`: Tests the turtle has a config component to ensure correct stats.
- `TestTurtleHasCorrectHP()`: Tests the turtle has the correct HP (30HP).
- `TestTurtleHasCorrectBaseAttack()`: Tests the turtle has the correct base attack stat (Default for all friendly NPC's should be 0).

## Movement Tests ##
- `TestTurtleHasAnimation()`: Tests the has a working idle animation.
- `TestTurtleSetPosition()`: Tests the turtle is spawned in the correct location.

## Interaction Tests ##
- `TestTurtleGetInitialHintLevel()`: Tests the turtle's hint system by getting the initial hint level from which the hints cycle from.
- `TestUpdateTurtleHint()`: Tests the hint levels change so the same hint is displayed one after another.
- `TestTurtleHintIsNotNull()`: Tests the hint exists.