This details the tests run for the creation of a [cow](https://github.com/UQcsse3200/2024-studio-2/wiki/Cow) entity. It tests various features and ensures the correct creation of that NPC. These tests can be located in `NPCFactoryTest.java` and have the name cow in them.

# Testing Plan #

1. **`TestFishCreation`**: Verifies that the `fish` object is not null, ensuring it was created successfully.

2. **`TestFishName`**: Checks if the fish entity has the correct name "Fish" as specified in the configuration.

3. **`TestFishIsEntity`**: Confirms that the fish object is of type `Entity`, verifying its inheritance or implementation.

4. **`TestFishHasPhysicsComponent`**: Ensures the fish entity has a `PhysicsComponent`, which is necessary for physical interactions.

5. **`TestFishHasPhysicsMovementComponent`**: Validates that the fish entity includes a `PhysicsMovementComponent`, which handles its movement physics.

6. **`TestFishHasColliderComponent`**: Verifies that the fish entity has a `ColliderComponent` for collision detection.

7. **`TestFishHasConfigComponent`**: Checks if the fish entity has a `ConfigComponent` to manage its configuration settings.

8. **`TestFishHasCorrectSoundPath`**: Ensures the sound path for the fish is correctly set to "sounds/FishBubble.wav" in the configuration.

9. **`TestFishHasCorrectBaseHint`**: Confirms that the base hint for the fish is set correctly, matching "Welcome to Animal Kingdom!" and "I am Finny the Fish."

10. **`TestFishIsFriendly`**: Ensures the fish entity has a `FriendlyNPCAnimationController`, indicating that it is a non-aggressive NPC.

## Movement Tests ##
1. **`TestFishHasAnimation`**: Validates that the fish entity has an idle animation named "float", ensuring visual representation.
2. **`TestFishSetPosition`**: Verifies that the fish entity is placed correctly at the specified position (0,0) and can be moved to that location.

## Visual Testing ##
![Visual Fish Inspection](https://github.com/user-attachments/assets/ddc96489-9ab4-4302-a191-bd3c01e9aafc)
