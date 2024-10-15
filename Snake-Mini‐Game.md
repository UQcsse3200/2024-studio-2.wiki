## Overview

The Snake Mini-Game is one of the mini-games featured within the main game. In this mini-game, players will control a snake character to collect apples (snake's food) and grow longer while avoiding collisions (self/ boundary). The goal is to achieve the highest score possible.

## Game Mechanics

### Controls

The [Direction enum](https://github.com/UQcsse3200/2024-studio-2/wiki/Direction-Enum) is an essential component for the Snake mini-game which defines the possible directions in which the snake can move within the game grid. The `Direction` enum defines four directions (right, left, up, and down) in which the snake can move in, and a `ZERO` state, which represents a stationary or an initial state.

- **Arrow Keys**: Navigate the snake in four directions (Up, Down, Left, Right)
- **W, A, S, D**: Alternative keys for directional movement

### Snake Screen 

The [SnakeScreen](https://github.com/UQcsse3200/2024-studio-2/wiki/SnakeScreen) ensures that the Snake mini-game is presented to the player, providing them a smooth and engaging gameplay experience.

### Snake Pop-Up Screen 

Before the [Snake Game](https://github.com/UQcsse3200/2024-studio-2/wiki/Snake-Game) begins, a pop-up screen will appear, providing detailed instructions on how to play. It will explain the game controls, including how to move the snake, how to interact with various game elements. The pop-up will also introduce the characters, describing their roles and significance in the game. Additionally, it will outline the winning conditions, explaining how to earn points, achieve goals, and win the game. The screen will include additional information such as how to pause/ restart or exit the game. 

<img width="701" alt="Screenshot 2024-10-15 at 8 00 48 PM" src="https://github.com/user-attachments/assets/c0ef9f5d-f533-4ee4-b5a4-7af83f02bc32">

### Scoring

- Each apple consumed adds one point to the score.
- The current score is displayed on the game screen.

In this example, the snake character consumed 8 apples, resulting in a score of 8

<img width="230" alt="Screenshot 2024-10-15 at 11 40 20 AM" src="https://github.com/user-attachments/assets/9f74ecfe-511d-4c40-bc01-27b777819581">

The High Score is now saved and carried over for the next gameplay session.

<img width="241" alt="Screenshot 2024-10-15 at 11 55 31 AM" src="https://github.com/user-attachments/assets/7dcf0fdc-141c-48a5-94bc-6e0cc8434ee0">

## Game Elements

### Snake Character

The [Snake](https://github.com/UQcsse3200/2024-studio-2/wiki/Snake-Component) class in the snake mini-game is the central component which defines the structure and the behaviour of the snake. 
This `Snake` class handles the movement, growth, and directional control of the snake on the grid while interacting with the other game components, such as the apple.

- The snake is composed of segments, with the head being the leading part and the body following.
- As the snake consumes apples, it grows by adding new segments.

The Snake UI has been enhanced to give it a more polished and appealing look. Refer to the Images below: 

Snake before consuming any apples 

<img width="73" alt="Screenshot 2024-10-15 at 12 16 32 PM" src="https://github.com/user-attachments/assets/3a99cabc-3813-4554-a602-20e65c501910">

Snake after consuming some apples 

<img width="178" alt="Screenshot 2024-10-15 at 11 42 31 AM" src="https://github.com/user-attachments/assets/92f543bc-7e32-4727-a7b2-070dabf1ec8f">

Refer to the Score and Medals Wiki for a more detailed explanation of how it works. Here's the link: [Medals and Scoring Wiki](https://github.com/UQcsse3200/2024-studio-2/wiki/Scoring-and-Medals)

### Apple Component

<img width="54" alt="Screenshot 2024-10-15 at 11 43 09 AM" src="https://github.com/user-attachments/assets/f5073994-3a91-421d-94f7-2671f65b6a55">

The snake mini-game has an [Apple](https://github.com/UQcsse3200/2024-studio-2/wiki/Apple-Component-(Snakes's-Food)) class which represents the food item that the snake consumes to increase it's size and grow longer. 
This `Apple` class plays a crucial role in handling the spawning of the apple on the game grid, ensuring it appears in a random, unoccupied cell each time. The player's goal in this mini-game is to guide the snake character to this apple to score points and increase the snake's length.

The `Apple` class is responsible for:
- Generating the apple at a random location on the game grid
- Making sure it does overlap with the snake's current position
- Checking if the snake's head is in the same position as the apple (this will trigger the snake to consume the apple)

### Grid

<img width="517" alt="Screenshot 2024-10-15 at 11 43 45 AM" src="https://github.com/user-attachments/assets/2ef78bd9-15e7-4ab1-965d-bf12d010d638">

The [Grid](https://github.com/UQcsse3200/2024-studio-2/wiki/Grid) class in the Snake mini-game represents the game board where the snake moves and the apples spawn. The grid is composed of individual cells, each of which can either be occupied or unoccupied. This class provides the functionality to manage and interact with the grid, such as checking occupancy and setting cell states.
The `Grid` class is responsible for creating and managing a two-dimensional grid. It tracks the occupancy status of each cell, ensuring that the game's logic (snake movement and apple spawning).

### Grid Cell

The [GridCell](https://github.com/UQcsse3200/2024-studio-2/wiki/Grid-Cell) class is an important component of the Snake mini-game, representing a single cell within the game's grid. Each `GridCell` has a fixed position on the grid and can be either occupied or unoccupied, which is essential for managing the game's logic, such as detecting collisions and determining valid spawn locations for the snake or apples.

### Snake Grid

The [SnakeGrid](https://github.com/UQcsse3200/2024-studio-2/wiki/Snake-Grid) class is a designed specifically for the Snake mini-game. This extends the general `Grid` class and provides additional functionality such as checking for collisions and having grid positions for rendering.

The Snake Game uses the [MiniGame Renderer](https://github.com/UQcsse3200/2024-studio-2/wiki/MinigameRenderer). Refer to the Renderers Wiki for a more detailed explanation of how each of the apple, snake, grid and SnakeGame renderers works. Here's the link: [Snake Renderers Wiki](https://github.com/UQcsse3200/2024-studio-2/wiki/Renderer-Components)

### Current Game Screenshot

<img width="1019" alt="Screenshot 2024-10-15 at 11 52 45 AM" src="https://github.com/user-attachments/assets/d269d141-ad34-41ec-b6fd-824d94c59d65">

### End Screen

The `EndSnakeScreen` class in the game handles the end-of-game state for the Snake mini-game. It displays the player's final score, awards a medal based on the score, and provides options to restart the game or return to the mini-game menu.

- Fail: If the score is less than 15, the player has failed the snake mini-game.

<img width="1022" alt="Screenshot 2024-10-15 at 11 50 53 AM" src="https://github.com/user-attachments/assets/9bafcc30-6419-4838-a1e6-9200b378b51d">

- Bronze: For scores of 15 or greater but less than 35, the bronze medal will be achieved.

<img width="1276" alt="Screenshot 2024-10-15 at 11 58 11 AM" src="https://github.com/user-attachments/assets/d64405ad-955c-4ebd-be39-d54aa79445c9">

- Silver: For scores of 35 or greater but less than 45, the silver medal will be achieved.

<img width="1280" alt="Screenshot 2024-10-15 at 12 11 52 PM" src="https://github.com/user-attachments/assets/d19a7c78-685f-498f-a455-30c0b1eeaf1d">

- Gold: For scores of 45 or greater, the gold medal will be achieved.

<img width="1273" alt="Screenshot 2024-10-15 at 1 20 49 PM" src="https://github.com/user-attachments/assets/666523d7-0071-4bb5-9225-53163d8a4069">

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

<img width="793" alt="Screenshot 2024-10-16 at 12 39 19 AM" src="https://github.com/user-attachments/assets/16e03016-fa1c-4f77-85d5-9e4808f2be69">

<img width="1308" alt="Screenshot 2024-10-16 at 12 42 24 AM" src="https://github.com/user-attachments/assets/308c980f-36f6-4a0a-91a5-952c3fc7a198">

### Testing Plans
For a comprehensive overview of the testing approach, including details on the classes that have been tested as well as those that remain to be tested, please refer to the [Snake Testing Plan Wiki](https://github.com/UQcsse3200/2024-studio-2/wiki/Testing-Plans)