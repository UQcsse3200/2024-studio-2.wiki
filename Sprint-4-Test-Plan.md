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

- EnemyFactory Interactions - Ensure that the `EnemyFactory` correctly creates enemy instances with appropriate attributes and behaviors, confirming that all interactions work as intended.

- Visual Testing for Pre-Combat Cutscenes - Check that `Precombat cutscenes` play correctly, with proper animations, timing, and transitions, ensuring a seamless experience for players.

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

## Steal Task ##
[View Steal Task Tests](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/src/test/com/csse3200/game/components/tasks/StealTaskTest.java) 

These tests ensure the proper functioning of the StealTask for collecting items around the map. The StealTask remove items at a designated target when the entity is within range, and the appropriate amount of time has passed.

### Methods ###
- ```testStartStealTask()```
- This test verifies that the StealTask initiates the stealing behavior correctly when an NPC approaches an item. It checks whether the task correctly identifies the target item and whether the NPC moves toward it to execute the steal action. Additionally, the test confirms that after the steal action is completed, the NPC resumes its previous state or behavior as intended. Assertions will be made to ensure that the item's state is updated (i.e., removed from the game or inventory) and that the NPC returns to its original position.

- ```testReturnToOriginalPosition()```
- This test ensures that the StealTask accurately returns the NPC to its original position after successfully stealing an item. It verifies that the NPC tracks its initial position before engaging in the stealing action. After the steal action is performed, the test checks if the NPC moves back to this recorded position without deviations. This test is crucial for maintaining consistent NPC behavior and ensuring that movement mechanics work as expected.

- ```testStealingMultipleItems()```
- This test assesses the capability of the StealTask to handle scenarios where multiple items are available for stealing. It verifies that the NPC can successfully steal items in succession without failure or erroneous behavior. The test checks whether the NPC correctly identifies each item, approaches, and executes the steal action, then returns to its original position after each item is taken. Assertions will also ensure that the game state reflects the removal of each stolen item from the environment or player's inventory, confirming that the task can effectively manage multiple interactions in a single session.

These tests confirm that the StealTask behaves as expected under various conditions, ensuring that pigeon steal item only when appropriate (i.e., within range and after the wait time).

## Hive Task ##
[View Hive Task Tests](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/src/test/com/csse3200/game/components/tasks/HiveTaskTest.java) 

These tests ensure the proper functioning of the HiveTask, which triggers the "float" event for the hive entity and verifies the task's priority.

### Methods ###
- ```shouldTriggerFloatEvent()```
- This test verifies that the HiveTask triggers the "float" event when the task is started. The event simulates the hive's floating movement. The game time is mocked, and an event listener is added to check if the event is correctly fired when the HiveTask is initiated.

- ```shouldReturnCorrectPriority()```
- This test ensures that the HiveTask returns the correct priority level. In this case, the expected priority for the task is set to 11.

## Precombat Cutscene ##
The [Precombat Cutscene Visual Test](https://github.com/UQcsse3200/2024-studio-2/wiki/Precombat-Cutscene-Testing) ensures that the precombat cutscene runs smoothly, displaying all intended animations, transitions, and visual effects. This test verifies that the cutscene triggers correctly when the player enters a combat area, with animations for both enemy NPCs and the player character playing fluidly. Key elements include checking the timing and synchronization of animations with audio cues, assessing camera angles, and ensuring that visual effects enhance immersion. Finally, the test confirms that the cutscene transitions back into gameplay without glitches, positioning the player character correctly for the ensuing combat. This validation is crucial for maintaining the game's overall quality and narrative flow.
