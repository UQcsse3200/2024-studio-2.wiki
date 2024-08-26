This details the tests run for the creation of a [cow](https://github.com/UQcsse3200/2024-studio-2/wiki/Cow) entity. It tests various features and ensures the correct creation of that NPC. These tests can be located in `NPCFactoryTest.java` from lines 87 to 219.

# Testing Plan #
## Creation Tests ##
- `TestCowCreation()`: Tests the creation of a cow and ensures that the cow is not null.
- `TestCowName()`: Tests the cow is properly identified as a cow.
- `TestCowIsEntity()`: Tests that the cow is an entity.
- `TestCowHasPhysicsComponent()`: Tests the cow has a physics component to interact with the world.
- `TestCowHasPhysicsMovementComponent()`: Tests the chow has a physics movement component to interact with the world.
- `TestCowHasColliderComponent()`: Tests the cow has a hitbox and collides with other entities and objects.
- `TestCowHasConfigComponent()`: Tests the cow has a config component to ensure correct stats.
- `TestCowHasCorrectHP()`: Tests the cow has the correct HP (30HP).
- `TestCowHasCorrectBaseAttack()`: Tests the cow has the correct base attack stat (Default for all friendly NPC's should be 0).
- `TestCowHasCorrectSoundPath()`: Tests that the cow has the correct sound path which will indicate the NPC's dialogue use.
- `TestCowHasCorrectBaseHint()`: Tests that the cow's base hint is correct.

## Movement Tests ##
- `TestCowHasAnimation()`: Tests the has a working idle animation.
- `TestCowSetPosition()`: Tests the cow is spawned in the correct location.
