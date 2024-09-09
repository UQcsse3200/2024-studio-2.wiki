This details the tests run for the creation of a [lion](https://github.com/UQcsse3200/2024-studio-2/wiki/Lion) entity. It tests various features and ensures the correct creation of that NPC. These tests can be located in `NPCFactoryTest.java` with any of the methods that have 'Lion' in it.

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
- `TestLionHasCorrectSoundPath()`: Tests that the lion has the correct sound path which will indicate the NPC's dialogue use.
- `TestLionHasCorrectBaseHint()`: Tests that the lion's base hint is correct.

## Movement Tests ##
- `TestLionHasAnimation()`: Tests the has a working idle animation.
- `TestLionSetPosition()`: Tests the lion is spawned in the correct location.
