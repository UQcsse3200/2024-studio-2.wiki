## Test Objectives: ##
In Sprint 4, the focus is on finalizing the game by thoroughly testing and validating all major features and functionalities, ensuring a cohesive and polished player experience. This includes comprehensive testing of enemy interactions, animations, and overall game mechanics, along with the integration of user feedback. Key areas of testing will include:
* Verification of enemy stats and behaviors across all NPC types.
* Thorough validation of the `StealTask` functionality, ensuring proper item interactions.
* Testing the animations and interactions defined in the `EnemyFactory`. 
* Visual testing of key game screens, such as `pre-combat cutscenes` and transitions between game states.
* Conducting user testing sessions to gather insights on gameplay experience and usability.

### Features Added ###
- Enemy Stats Validation - Ensure all enemy NPCs have correct stats (health, damage, speed) and that these stats behave as intended during gameplay.

- StealTask Functionality - Verify that the `StealTask` correctly implements the item-stealing behavior for NPCs, ensuring that items are accurately removed from the player's inventory upon interaction.

- Enemy Animation Testing - Validate that all enemy animations (idle, move, attack) function properly in various game contexts and transition smoothly between states.

- EnemyFactory Interactions - Ensure that the EnemyFactory correctly creates enemy instances with appropriate attributes and behaviors, confirming that all interactions work as intended.

- Visual Testing for Pre-Combat Cutscenes - Check that pre-combat cutscenes play correctly, with proper animations, timing, and transitions, ensuring a seamless experience for players.

- User Testing - Conduct sessions to assess player experience, usability, and overall satisfaction with game mechanics, gathering valuable feedback for potential improvements.



## Testing Approach ##
The testing methods for this sprint will encompass a variety of approaches to ensure comprehensive coverage:
- Execution: Running the game to manually observe and test functionalities in real-time.
- Pass/fail (JUnit assertions): Using JUnit assertions for automated tests to validate expected behaviors of game mechanics.
- Visual Inspection: Conducting visual checks on animations, transitions, and overall presentation to confirm that the user interface and gameplay are visually appealing and functioning correctly.


# Test Documentation #

Test cases will be updated and added as necessary to cover the new features and interactions introduced in this sprint, with a focus on ensuring thorough validation of gameplay elements.

## Enemy NPC Creation Testing ##
To verify the proper creation and functionality of enemy NPCs, we performed visual tests by observing their animations, movements, and behavior in the game environment. Each time an NPC was spawned, we ensured that the correct animations were triggered and running smoothly, validating that the visual representation aligned with the expected design. Additionally, we confirmed that the NPCs moved as intended, responding accurately to player actions and environmental stimuli. These visual tests were conducted in various in-game scenarios to ensure consistent performance and behavior across different conditions.

## Shoot Task ##
[View Shoot Task Tests](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/src/test/com/csse3200/game/components/tasks/ShootTaskTest.java) 

These tests ensure the proper functioning of the ShootTask for firing projectiles based on the target's range and elapsed wait time. The ShootTask fires projectiles at a designated target when the entity is within range, and the appropriate amount of time has passed.

### Methods ###
- ```shouldShootWhenInRangeAndWaitTimeElapsed()```
- This test verifies that the ShootTask fires a projectile when the target is within range and the wait time (e.g., 1 second) has elapsed. It mocks the game time and ensures that after enough time has passed, the event handler correctly triggers the "Shoot" event, simulating the firing action.
- ```shouldShootOnlyWhenInDistance()```
- This test ensures that the ShootTask only fires when the target is within a specific distance (range of 5 units). The test checks priority levels based on distance and verifies that no shooting occurs when the target is out of range.

These tests confirm that the ShootTask behaves as expected under various conditions, ensuring that projectiles are fired only when appropriate (i.e., within range and after the wait time).

## Hive Task ##
[View Hive Task Tests](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/src/test/com/csse3200/game/components/tasks/HiveTaskTest.java) 

These tests ensure the proper functioning of the HiveTask, which triggers the "float" event for the hive entity and verifies the task's priority.

### Methods ###
- ```shouldTriggerFloatEvent()```
- This test verifies that the HiveTask triggers the "float" event when the task is started. The event simulates the hive's floating movement. The game time is mocked, and an event listener is added to check if the event is correctly fired when the HiveTask is initiated.

- ```shouldReturnCorrectPriority()```
- This test ensures that the HiveTask returns the correct priority level. In this case, the expected priority for the task is set to 11.

## Enemy Animation in Combat Screen ##
The testing for this implementation focus on verifying that the `CombatAnimationController` correctly switches between the `combat_idle` and `combat_move` animations based on events, ensuring the animations face the appropriate direction for both the player and enemy. Tests also confirm that animals, like the Chicken NPC, are properly created in the `CombatAnimalFactory`, with their animations added and triggered when the entity is spawned in the combat area, ensuring smooth transitions between the idle and move states during combat [Enemy Animation in Combat and visual testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Animal-Animations).
