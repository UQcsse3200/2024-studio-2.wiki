## Testing Plan for BirdieDash Mini-Game

This wiki outlines the testing plan for the BirdieDash mini-game, covering the testing approach, key testing files, and components that require visual checks instead of traditional unit tests. The focus is on ensuring the proper functionality of game entities, renderers, and screen interactions.

### Testing Approach

#### 1. **Unit Testing**
   - **Objective**: Validate individual game components for correctness and proper interaction in isolation.
   - **Tools**: JUnit for automated testing of core logic, such as collision detection and score calculations.
   - **Scope**: Focuses on testing the primary entities (Bird, Coin, Pipe, Spike), ensuring each behaves as expected during gameplay.

#### 2. **UI/Visual Checks**
   - **Objective**: Ensure that all visual elements are displayed correctly and interact smoothly within the game.
   - **Scope**: Includes verifying animations, screen transitions, and responsiveness to user input.

### Testing Files

Key files for unit testing the BirdieDash mini-game components include:

1. **BirdTest.java**  
   - Tests the behaviour and movement of the bird, including responses to player input and collision detection with other game objects (Pipes, Coins, and Spikes).  
   [View Source](https://github.com/UQcsse3200/2024-studio-2/blob/Minigame/source/core/src/test/com/csse3200/game/components/minigames/birdieDash/entities/BirdTest.java)

2. **CoinTest.java**  
   - Ensures that the coin component functions correctly, particularly its interaction with the bird (when collected) and disappearance upon collection.  
   [View Source](https://github.com/UQcsse3200/2024-studio-2/blob/Minigame/source/core/src/test/com/csse3200/game/components/minigames/birdieDash/entities/CoinTest.java)

3. **PipeTest.java**  
   - Validates the Pipe's behavior, ensuring it moves correctly and triggers appropriate game events upon collision with the bird.  
   [View Source](https://github.com/UQcsse3200/2024-studio-2/blob/Minigame/source/core/src/test/com/csse3200/game/components/minigames/birdieDash/entities/PipeTest.java)

4. **SpikeTest.java**  
   - Confirms the proper interaction between the bird and the spikes, including triggering game over events upon collision.  
   [View Source](https://github.com/UQcsse3200/2024-studio-2/blob/Minigame/source/core/src/test/com/csse3200/game/components/minigames/birdieDash/entities/SpikeTest.java)

### Classes Unable to Be Tested

Some components of the BirdieDash mini-game require visual confirmation rather than unit testing, as they involve graphical rendering or complex screen interactions.

1. **BirdieDashGameScreen**
   - Works as expected if the bird, pipes, coins, and spikes are displayed and interact correctly. The screen should transition appropriately between game states (e.g., start, game over) and respond to player input such as spacebar for jumping or key presses for pause/restart.

2. **BirdRenderer, CoinRenderer, PipeRenderer, SpikeRenderer**
   - Each renderer class is visually confirmed if the corresponding game entities (Bird, Coin, Pipe, Spike) appear as expected on the screen and animate or interact correctly during gameplay.

3. **BackgroundRenderer**
   - Works as expected if the background scrolls seamlessly during gameplay, without graphical glitches or interruptions.

4. **CollisionHandler**
   - Works if collisions between the bird and pipes, coins, or spikes trigger appropriate game events, such as increasing the score, ending the game, or playing an animation.

### Visual Checks

To confirm the visual elements work as intended:

- **BirdieDashGameScreen** should display all entities, such as the bird, pipes, spikes, and coins. User inputs (spacebar for jumping) should be responsive.
- **BirdRenderer, CoinRenderer, PipeRenderer, SpikeRenderer** should ensure smooth animations and that all objects appear correctly.
- **CollisionHandler** should accurately detect interactions between entities.