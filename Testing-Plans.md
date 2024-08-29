## Testing Plan

This wiki outlines the testing plan for the Snake mini-game, detailing the testing approach, the files involved, and specific classes that require visual checks rather than traditional unit testing.

### Testing Approach

#### 1. **Unit Testing**
   - **Objective**: Ensure that individual components of the Snake mini-game function as expected in isolation.
   - **Tools**: JUnit for automated testing of core game logic.
   - **Scope**: Focuses on testing the fundamental elements such as the apple, snake, grid, and score mechanisms.

#### 2. **UI/Visual Checks**
   - **Objective**: Confirm that the visual elements and interactions within the game screens work correctly.
   - **Scope**: Includes verifying screen transitions, button functionality, and visual feedback based on user actions.

### Testing Files

Below are the key testing files used for unit testing various components of the Snake mini-game:

1. **AppleTest.java**  
   [26/08]  
   - Tests the functionality of the apple component, ensuring proper behavior when the snake interacts with it.  
   [View Source](https://github.com/UQcsse3200/2024-studio-2/blame/main/source/core/src/test/com/csse3200/game/components/minigame/snake/AppleTest.java)

2. **SnakeGameTest.java**  
   [28/08]  
   - Validates the core game mechanics, including the interaction between the snake and game objects.  
   [View Source](https://github.com/UQcsse3200/2024-studio-2/blame/main/source/core/src/test/com/csse3200/game/components/minigame/snake/SnakeGameTest.java)

3. **SnakeTest.java**  
   [27/08]  
   - Tests the behavior of the snake, particularly its movement and collision detection.  
   [View Source](https://github.com/UQcsse3200/2024-studio-2/blame/main/source/core/src/test/com/csse3200/game/components/minigame/snake/SnakeTest.java)

4. **GridCellTest.java**  
   [17/08]  
   - Ensures the grid cells function correctly, particularly their interaction with the snake and other objects.  
   [View Source](https://github.com/UQcsse3200/2024-studio-2/blame/main/source/core/src/test/com/csse3200/game/components/minigame/GridCellTest.java)

5. **GridTest.java**  
   [17/08]  
   - Validates the grid structure and its role in the game's mechanics.  
   [View Source](https://github.com/UQcsse3200/2024-studio-2/blame/main/source/core/src/test/com/csse3200/game/components/minigame/GridTest.java)

6. **MiniGameScoresTest.java**  
   [28/08]  
   - Tests the scoring system for the mini-games, ensuring accuracy in score calculations and display.  
   [View Source](https://github.com/UQcsse3200/2024-studio-2/blame/main/source/core/src/test/com/csse3200/game/components/minigame/MiniGameScoresTest.java)

### Classes Unable to Be Tested

Some classes require visual confirmation and cannot be easily tested through unit tests:

1. **EndSnakeScreen**
   - Works as expected if all labels are visible, and the exit, restart, and menu buttons are functional. Additionally, 'R' and 'Esc' keys should restart the game or return to the mini-game menu. The background color and message should change depending on the medal earned (green for fail, bronze for bronze, silver for silver, and gold for gold).

2. **MiniGameMenuScreen**
   - Works as expected if the images for Snake, Bird, and Fish with corresponding buttons and an exit button in the corner load and work. The 'Esc' key should return to the previous menu.

3. **SnakeScreen, Events, and SnakeController**
   - Works as expected if the grid, apples, snake, and scoreboard are loaded correctly. The snake should respond to "WASD" and arrow keys, and the game should terminate upon collision with itself or the border. Additionally, 'R' and 'Esc' keys should restart the game or return to the mini-game menu.

4. **Rendering Classes**
   - Classes like `AppleRenderer`, `GridRenderer`, `SnakeRenderer` and `SnakeGameRenderer` are confirmed to work if
 the corresponding visuals are displayed correctly on the respective screens.