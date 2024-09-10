## Overview

The BirdieDash Mini-Game is an exciting addition to the main game, inspired by the popular Flappy Bird game. In this mini-game, players control a bird character as it flies through a series of pipes while avoiding obstacles such as the pipes and the spike. The goal is to navigate through the pipes, collect coins, and achieve the highest score possible.

### Mini-Game Menu Screen

The `MiniGameMenuScreen` class provides players with a menu to select among various mini-games, including BirdieDash. Players can choose to play BirdieDash or navigate back to the main menu. This screen utilises LibGDX's Scene2D module for managing UI elements and handling user input.

![Mini-Game Menu Screen](https://github.com/user-attachments/assets/e48a34ca-7dd8-4878-ad71-4c5a8a113d14)

## Game Mechanics

### Controls

The `BirdieDash` mini-game features simple yet challenging controls:
- **Spacebar / Tap Screen**: Flap the bird to ascend.
- **Gravity**: The bird falls automatically, requiring precise timing to stay airborne and navigate through obstacles.

### Scoring

- **Pipes** and **Spikes**: Colliding with the pipes and spikes results in a game over.
- **Coins**: Collecting coins adds points to the score.

The score is displayed prominently on the game screen and updates in real-time as the player progresses, collecting the coins.

<img width="196" alt="Screenshot 2024-09-10 at 8 28 38 PM" src="https://github.com/user-attachments/assets/d3466618-98e1-482a-af09-92540c67d23f">

## Game Elements

### Bird Character (** NOTE: The Bird Image will be updated)

The `Bird` class represents the player's character, which is controlled to fly through the game. The `Bird` class handles the bird's flapping and gravity effects, as well as its collision with game elements.

- The bird's position and velocity are controlled based on player input and gravity.
- The bird can collect coins and must avoid spikes and pipes.

### Bird

<img width="59" alt="Screenshot 2024-09-10 at 6 14 52 PM" src="https://github.com/user-attachments/assets/cb6beefb-c5e2-4d5f-96bb-46e316ebe703">

### Pipes

The `Pipes` class manages the obstacles the bird must navigate through. Pipes are generated at regular intervals and move horizontally across the screen.

- Each pipe pair consists of an upper and lower pipe with a gap for the bird to pass through.
- Pipes are positioned randomly within a certain range to increase difficulty.

<img width="363" alt="Screenshot 2024-09-10 at 4 43 46 PM" src="https://github.com/user-attachments/assets/bcb04cfb-5b07-4f7d-bac9-ea3f6f881754">

<img width="371" alt="Screenshot 2024-09-10 at 4 43 53 PM" src="https://github.com/user-attachments/assets/58b6fba3-8a9b-455f-816e-3c18420d78bf">

### Spikes

The `Spikes` class represents additional obstacles that appear randomly and pose a challenge to the player.

- Spikes are placed at the side of the screen, increasing the difficulty of the game.
- Colliding with a spike results in an immediate game over.

<img width="162" alt="Screenshot 2024-09-10 at 4 45 23 PM" src="https://github.com/user-attachments/assets/7eaf90f0-8e16-48cd-bcf0-6744ed44d08b">

### Coins

The `Coins` class represents collectible items that increase the player's score.

- Coins appear randomly within the game and are positioned to reward skilled play.
- Collecting coins adds points to the player's score.

<img width="126" alt="Screenshot 2024-09-10 at 4 42 17 PM" src="https://github.com/user-attachments/assets/a7ec4914-bdbd-4981-87ef-842671eb2d13">

### Game Grid

The `GameGrid` class provides the background and management of the game area where the bird, pipes, spikes, and coins interact. It handles the placement and movement of game elements and manages collisions.

### BirdieDash Screen

The `BirdieDashScreen` class manages the game's various states, including starting the game, updating the game, and displaying the end-of-game screen.

### End Screen

The `EndBirdieDashScreen` class displays the player's final score, awards medals based on performance, and offers options to restart or return to the mini-game menu.

![Screenshot 2024-09-10 at 8 26 11 PM](https://github.com/user-attachments/assets/084aec4d-a796-4572-a331-e4e08f9bfa12)

### End Screen Color Changes Based on Medal
The colour of the end screen changes depending on the medal earned based on the final score:

- Fail: If the score is less than 2, the end screen colour will be green, indicating a fail.

![Screenshot 2024-09-10 at 8 22 21 PM](https://github.com/user-attachments/assets/839fcb74-9e6b-439d-94bb-0e21accc3ccc)

- Bronze: For scores of 2 or greater but less than 4, the end screen will turn bronze.

![Screenshot 2024-09-10 at 8 22 08 PM](https://github.com/user-attachments/assets/bddb7775-892c-4295-8ea5-f6666ff8669b)

- Silver: If the score is 4 or greater but less than 6, the end screen will be silver.

![Screenshot 2024-09-10 at 8 23 03 PM](https://github.com/user-attachments/assets/7584334b-fc55-48ef-a817-0351aa2ac817)

- Gold: For scores of 6 or above, the end screen colour will be gold.

![Screenshot 2024-09-10 at 8 24 18 PM](https://github.com/user-attachments/assets/7d8fe698-b549-4b59-b5fc-b9fc7b66eed2)

This colour-coding helps players visually identify their performance level at the end of the game.

## Game Flow

1. **Initialisation**: The game starts with the bird and a set of pipes, spikes, and coins randomly placed on the screen.
2. **Gameplay**: The bird flies through the screen, controlled by the player’s input. The player must navigate through pipes, avoid the spike, and collect coins.
3. **Obstacle Collision**: Colliding with pipes or spikes ends the game.
4. **Coin Collection**: Collecting coins increases the score and adds to the overall gameplay experience.

### Wireframes

Wireframe for the Mini-Game Menu Screen

<img width="809" alt="Screenshot 2024-09-10 at 6 23 28 PM" src="https://github.com/user-attachments/assets/c5c77e25-6012-4930-8370-9ffdf73ba53b">

Wireframe for the BirdieDash Game Screen

<img width="409" alt="Screenshot 2024-09-10 at 6 20 43 PM" src="https://github.com/user-attachments/assets/4b46f783-499a-4a87-8dcc-9aa28cf9d42a">

### Sequence Diagram

<img width="1086" alt="Screenshot 2024-09-10 at 6 13 44 PM" src="https://github.com/user-attachments/assets/029a12dd-69c8-4557-b959-5434bc004ea0">

### UML Diagram

<img width="934" alt="Screenshot 2024-09-10 at 5 17 55 PM" src="https://github.com/user-attachments/assets/db28337d-5396-4bbd-bd09-36a2b5469d06">