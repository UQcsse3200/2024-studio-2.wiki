This details the tests run for the creation of a lion entity. It tests various features and ensures the correct creation of that NPC. These tests can be located in `NPCFactoryTest.java` from lines 224 to 356.

# Testing Plan #
## Creation Tests ##
- `TestLionCreation()`: Tests the creation of a lion and ensures that the lion is not null.
- `TestLionName()`: Tests the lion is properly identified as a lion.
- `TestLionIsEntity()`: Tests that the lion is an entity.
- `TestLionHasPhysicsComponent()`: Tests the lion has a physics component to interact with the world.
- `TestLionHasPhysicsMovementComponent()`: Tests the chow has a physics movement component to interact with the world.
- `TestLionHasColliderComponent()`: Tests the lion has a hitbox and collides with other entities and objects.
- `TestLionHasConfigComponent()`: Tests the lion has a config component to ensure correct stats.
- `TestLionHasCorrectHP()`: Tests the lion has the correct HP (30HP).
- `TestLionHasCorrectBaseAttack()`: Tests the lion has the correct base attack stat (Default for all friendly NPC's should be 0).

## Movement Tests ##
- `TestLionHasAnimation()`: Tests the has a working idle animation.
- `TestLionSetPosition()`: Tests the lion is spawned in the correct location.

## Interaction Tests ##
        - `TestLionGetInitialHintLevel()`: Tests the lion's hint system by getting the initial hint level from which the hints cycle from.
        - `TestUpdateLionHint()`: Tests the hint levels change so the same hint is displayed one after another.
        - `TestLionHintIsNotNull()`: Tests the hint exists.