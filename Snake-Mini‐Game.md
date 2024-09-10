## Overview

The Snake Mini-Game is one of the mini-games featured within the main game. In this mini-game, players will control a snake character to collect apples (snake's food) and grow longer while avoiding collisions (self/ boundary). The goal is to achieve the highest score possible.

### Mini-Game Menu Screen

The `MiniGameMenuScreen` class presents the user with a menu of mini-games. It allows the user to select among various mini-games—Snake, Flappy Bird, and Underwater Maze—and navigate back to the main menu. This class utilises LibGDX's Scene2D module to manage UI elements and handle user input.

![Screenshot 2024-08-28 at 11 03 14 PM](https://github.com/user-attachments/assets/e48a34ca-7dd8-4878-ad71-4c5a8a113d14)

## Game Mechanics

### Controls

The `Direction` enum is an essential component for the Snake mini-game which defines the possible directions in which the snake can move within the game grid. The `Direction` enum defines four directions (right, left, up, and down) in which the snake can move in, and a `ZERO` state, which represents a stationary or an initial state.

- **Arrow Keys**: Navigate the snake in four directions (Up, Down, Left, Right)
- **W, A, S, D**: Alternative keys for directional movement

### Scoring

- Each apple consumed adds one point to the score.
- The current score is displayed on the game screen.

In this example, the snake character consumed 5 apples, resulting in a score of 5

<img width="191" alt="Screenshot 2024-08-28 at 11 28 25 PM" src="https://github.com/user-attachments/assets/b7de04d2-1cab-4e4a-a175-067eeb33e406">

## Game Elements

### Snake Character

The `Snake` class in the snake mini-game is the central component which defines the structure and the behaviour of the snake. 
This `Snake` class handles the movement, growth, and directional control of the snake on the grid while interacting with the other game components, such as the apple.

- The snake is composed of segments, with the head being the leading part and the body following.
- As the snake consumes apples, it grows by adding new segments.

Snake before consuming any apples 

<img width="120" alt="Screenshot 2024-08-28 at 11 38 41 PM" src="https://github.com/user-attachments/assets/6ce9c92c-63bd-4a13-bb2b-cc28a5d449b9">

Snake after consuming some apples 

<img width="131" alt="Screenshot 2024-08-28 at 11 38 31 PM" src="https://github.com/user-attachments/assets/70c79c2e-ceb7-4242-a6bb-fafc7acd9fe2">

Refer to the Score and Medals Wiki for a more detailed explanation of how it works. Here's the link: [Medals and Scoring Wiki](https://github.com/UQcsse3200/2024-studio-2/wiki/Scoring-and-Medals)

### Apple Component

The snake mini-game has an `Apple` class which represents the food item that the snake consumes to increase it's size and grow longer. 
This `Apple` class plays a crucial role in handling the spawning of the apple on the game grid, ensuring it appears in a random, unoccupied cell each time. The player's goal in this mini-game is to guide the snake character to this apple to score points and increase the snake's length.

The `Apple` class is responsible for:
- Generating the apple at a random location on the game grid
- Making sure it does overlap with the snake's current position
- Checking if the snake's head is in the same position as the apple (this will trigger the snake to consume the apple)

### Grid

The `Grid` class in the Snake mini-game represents the game board where the snake moves and the apples spawn. The grid is composed of individual cells, each of which can either be occupied or unoccupied. This class provides the functionality to manage and interact with the grid, such as checking occupancy and setting cell states.
The `Grid` class is responsible for creating and managing a two-dimensional grid. It tracks the occupancy status of each cell, ensuring that the game's logic (snake movement and apple spawning).

### Grid Cell

The `GridCell` class is an important component of the Snake mini-game, representing a single cell within the game's grid. Each `GridCell` has a fixed position on the grid and can be either occupied or unoccupied, which is essential for managing the game's logic, such as detecting collisions and determining valid spawn locations for the snake or apples.

### Snake Grid

The `SnakeGrid` class is a designed specifically for the Snake mini-game. This extends the general `Grid` class and provides additional functionality such as checking for collisions and having grid positions for rendering.

Refer to the Renderers Wiki for a more detailed explanation of how each of the apple, snake, grid and SnakeGame renderers works. Here's the link: [Renderers Wiki](https://github.com/UQcsse3200/2024-studio-2/wiki/Renderer-Components)

## Visuals

The `SnakeScreen` class in the Snake mini-game manages the transitions between various game states, such as restarting the game or exiting to the menu. The `SnakeScreen` ensures that the Snake mini-game is presented to the player, providing them a smooth and engaging gameplay experience. Look at the images for references:

![Screenshot 2024-08-28 at 11 02 56 PM](https://github.com/user-attachments/assets/9194a8d1-973f-4b92-9279-74c73112bfe3)

The `EndSnakeScreen` class in the game handles the end-of-game state for the Snake mini-game. It displays the player's final score, awards a medal based on the score, and provides options to restart the game or return to the mini-game menu.

![Screenshot 2024-08-28 at 11 03 33 PM](https://github.com/user-attachments/assets/add70b48-c481-40ad-8f37-2d3798b40b76)

### Current Game Screenshot

![Screenshot 2024-08-28 at 11 03 27 PM](https://github.com/user-attachments/assets/5c852d8d-714c-447b-8551-d2a1b0ed3778)

### End Screen Color Changes Based on Medal
The color of the end screen changes depending on the medal earned based on the final score:

- Fail: If the score is less than 5, the end screen colour will be green, indicating a fail.

![Screenshot 2024-08-29 at 1 01 36 AM](https://github.com/user-attachments/assets/f4a3bc43-f995-4a36-9448-49df871da3b9)

- Bronze: For scores of 5 or greater but less than 15, the end screen will turn bronze.

![Screenshot 2024-08-29 at 1 01 59 AM](https://github.com/user-attachments/assets/cdfeddab-5cbe-493c-8385-ab71298869ad)

- Silver: If the score is 15 or greater but less than 30, the end screen will be silver.

![Screenshot 2024-08-29 at 1 01 14 AM](https://github.com/user-attachments/assets/694e9044-2e43-43ac-b65c-eace70313bd9)

- Gold: For scores of 30 or above, the end screen colour will be gold.

![Screenshot 2024-08-29 at 1 04 38 AM](https://github.com/user-attachments/assets/c2e72677-6089-47b0-8a24-6d5e14bf4d9a)

This colour-coding helps players visually identify their performance level at the end of the game.

## Game Flow

1. **Initialisation**: The game starts with a snake and a single apple randomly placed on the grid.
2. **Gameplay**: The snake moves in the direction specified by the player’s controls.
3. **Apple Collision**: When the snake’s head collides with an apple, the apple disappears, and a new apple appears randomly.
4. **Boundary and Self-Collision**: If the snake collides with the screen boundaries or itself, the game ends.

### Sequence Diagram
<img width="844" alt="Screenshot 2024-08-27 at 12 02 11 PM" src="https://github.com/user-attachments/assets/12dcf5bb-df60-4485-aec3-e0c107eaceea">

### Wireframes 

<img width="809" alt="Screenshot 2024-09-10 at 6 23 28 PM" src="https://github.com/user-attachments/assets/db47cd8a-ee06-4a61-9c31-7abed3f64a4f">

<img width="824" alt="Screenshot 2024-09-10 at 6 23 17 PM" src="https://github.com/user-attachments/assets/f6ba87ec-6ee4-456f-9403-ded1b54b1a93">

<img width="807" alt="Screenshot 2024-09-10 at 6 23 38 PM" src="https://github.com/user-attachments/assets/aa954863-900a-433b-925a-d65eb7bf41cd">

### UML Diagram
<img width="620" alt="Screenshot 2024-08-29 at 10 57 45 AM" src="https://github.com/user-attachments/assets/0e5e5159-0152-4e5c-9575-10a56eda1c4f">

### Testing Plans
For a comprehensive overview of the testing approach, including details on the classes that have been tested as well as those that remain to be tested, please refer to the [Testing Plan Wiki](https://github.com/UQcsse3200/2024-studio-2/wiki/Testing-Plans)
