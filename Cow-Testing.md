This details the tests run for the creation of a [cow](https://github.com/UQcsse3200/2024-studio-2/wiki/Cow) entity. It tests various features and ensures the correct creation of that NPC. These tests can be located in `NPCFactoryTest.java` and have the name cow in them.

# Testing Plan #

Certainly! Here's the documentation for the cow tests with method names and summaries:

## Testing Plan for Cow Entity

1. **`TestCowCreation`**: Verifies that the `cow` object is not null, ensuring it was created successfully.

2. **`TestCowName`**: Checks if the cow entity has the correct name "Cow" as specified in the configuration.

3. **`TestCowIsEntity`**: Confirms that the cow object is of type `Entity`, verifying its inheritance or implementation.

4. **`TestCowHasPhysicsComponent`**: Ensures the cow entity has a `PhysicsComponent`, which is necessary for physical interactions.

5. **`TestCowHasPhysicsMovementComponent`**: Validates that the cow entity includes a `PhysicsMovementComponent`, which handles its movement physics.

6. **`TestCowHasColliderComponent`**: Verifies that the cow entity has a `ColliderComponent` for collision detection.

7. **`TestCowHasConfigComponent`**: Checks if the cow entity has a `ConfigComponent` to manage its configuration settings.

8. **`TestCowHasCorrectSoundPath`**: Ensures the sound path for the cow is correctly set to "sounds/mooing-cow.wav" in the configuration.

9. **`TestCowHasCorrectBaseHint`**: Confirms that the base hint for the cow is set correctly, matching "Welcome to Animal Kingdom!" and "I am Charlie the Cow."

10. **`TestCowIsFriendly`**: Ensures the cow entity has a `FriendlyNPCAnimationController`, indicating that it is a non-aggressive NPC.

## Movement Tests ##
1. **`TestCowHasAnimation`**: Validates that the cow entity has an idle animation named "float", ensuring visual representation.
2. **`TestCowSetPosition`**: Verifies that the cow entity is placed correctly at the specified position (0,0) and can be moved to that location.


