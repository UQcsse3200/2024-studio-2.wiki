## Overview

The BirdieDash Mini-Game is an exciting addition to the main game, inspired by the popular Flappy Bird game. In this mini-game, players control a bird character as it flies through a series of pipes while avoiding obstacles such as the pipes and the spike. The goal is to navigate through the pipes, collect coins, and achieve the highest score possible.

## Game Mechanics

### Controls

The `BirdieDash` mini-game features simple yet challenging controls:
- **Spacebar / Tap Screen**: Flap the bird to ascend.
- **Gravity**: The bird falls automatically, requiring precise timing to stay airborne and navigate through obstacles.

### Birdie Dash Pop-Ups ###

Before the Birdie Dash game begins, a pop-up screen will appear with all the essential instructions. It will guide players on how to control the bird, explaining the key movements, actions, and how to navigate through obstacles. The pop-up will introduce the main character, the bird, along with any other key elements or objects the player will encounter. It will also clearly state the objective of the game, such as how to earn points by flying as far as possible and dodging obstacles, as well as how to win. Additionally, how to pause/ restart or exit the game. 

<img width="702" alt="Screenshot 2024-10-15 at 7 58 21 PM" src="https://github.com/user-attachments/assets/8cd17261-8930-46ac-abaf-58e7b3f10db5">

### Scoring

- **Pipes** and **Spikes**: Colliding with the pipes and spikes results in a game over.
- **Coins**: Collecting coins adds points to the score.

The score is displayed prominently on the game screen and updates in real-time as the player progresses, collecting the coins.

<img width="136" alt="Screenshot 2024-10-15 at 12 36 19 PM" src="https://github.com/user-attachments/assets/4ca44f14-e920-4b06-b904-9bfcd308c152">

The High Score is now saved and carried over for the next gameplay session. Refer to the images below: 

<img width="139" alt="Screenshot 2024-10-15 at 12 36 52 PM" src="https://github.com/user-attachments/assets/c95f6a8c-0c3c-422c-b509-84f371ffcc7a">

<img width="137" alt="Screenshot 2024-10-15 at 12 37 03 PM" src="https://github.com/user-attachments/assets/18dc740e-3b9e-48f1-9f6d-5899e8b84fd8">

## Game Elements

### Bird 

The `Bird` class represents the player's character, which is controlled to fly through the game. The `Bird` class handles the bird's flapping and gravity effects, as well as its collision with game elements.

- The bird's position and velocity are controlled based on player input and gravity.
- The bird can collect coins and must avoid spikes and pipes.

These images also shows how the birds animate.

<img width="69" alt="Screenshot 2024-10-15 at 12 38 57 PM" src="https://github.com/user-attachments/assets/38d89773-ebec-49e2-8699-e4a9050c18db">
<img width="64" alt="Screenshot 2024-10-15 at 12 39 06 PM" src="https://github.com/user-attachments/assets/c0255acf-665b-4783-9f0a-5f20c1f45e30">
<img width="52" alt="Screenshot 2024-10-15 at 12 39 18 PM" src="https://github.com/user-attachments/assets/4e3fc2b1-706f-4f22-84ee-4ac8143adf8e">

### Pipes

The `Pipes` class manages the obstacles the bird must navigate through. Pipes are generated at regular intervals and move horizontally across the screen.

- Each pipe pair consists of an upper and lower pipe with a gap for the bird to pass through.
- Pipes are positioned randomly within a certain range to increase difficulty.

<img width="116" alt="Screenshot 2024-10-15 at 12 40 09 PM" src="https://github.com/user-attachments/assets/8b8dfc21-173f-426f-b294-be026fd8c7cb">

<img width="124" alt="Screenshot 2024-10-15 at 12 40 20 PM" src="https://github.com/user-attachments/assets/a5047a2c-00ce-42e8-97d6-f76eb7aa166d">

<img width="133" alt="Screenshot 2024-10-15 at 12 40 31 PM" src="https://github.com/user-attachments/assets/e609b32a-150e-4e76-853b-6e68b5733f96">

### Spikes

The `Spikes` class represents additional obstacles that appear randomly and pose a challenge to the player.

- Spikes are placed at the side of the screen, increasing the difficulty of the game.
- Colliding with a spike results in an immediate game over.

<img width="91" alt="Screenshot 2024-10-15 at 12 42 02 PM" src="https://github.com/user-attachments/assets/095bdde5-d356-403c-aade-7dc615384b66">

### Coins

The `Coins` class represents collectible items that increase the player's score.

- Coins appear randomly within the game and are positioned to reward skilled play.
- Collecting coins adds points to the player's score.

These images also shows how the coins animates.

<img width="34" alt="Screenshot 2024-10-15 at 12 42 39 PM" src="https://github.com/user-attachments/assets/8278c2cf-df5e-4295-a10f-97b3a4559d0f">
<img width="51" alt="Screenshot 2024-10-15 at 12 42 47 PM" src="https://github.com/user-attachments/assets/06e6002d-f85f-40e4-9ee6-c7f56aaa3aac">
<img width="57" alt="Screenshot 2024-10-15 at 12 42 57 PM" src="https://github.com/user-attachments/assets/95d81caa-9a92-4f51-bc34-04a2c10278ac">
<img width="65" alt="Screenshot 2024-10-15 at 12 43 36 PM" src="https://github.com/user-attachments/assets/6c776952-9fcf-47d2-83e3-d7e1ee98eddd">

### Game Grid

The `GameGrid` class provides the background and management of the game area where the bird, pipes, spikes, and coins interact. It handles the placement and movement of game elements and manages collisions.

### BirdieDash Screen

The `BirdieDashScreen` class manages the game's various states, including starting the game, updating the game, and displaying the end-of-game screen.

Image of the BirdieDash Screen.
<img width="1033" alt="Screenshot 2024-10-15 at 12 53 00 PM" src="https://github.com/user-attachments/assets/76abbe62-f503-4346-adaf-ddd1062331aa">

### End Screen

The `EndBirdieDashScreen` class displays the player's final score, saves the high scores and awards medals based on performance, and offers options to restart or return to the mini-game menu.

- Fail: If the score is less than 10, the end screen will indicate a fail, without any medal. 

<img width="1281" alt="Screenshot 2024-10-15 at 1 01 36 PM" src="https://github.com/user-attachments/assets/de91e2da-0f5d-456e-85b4-aa59f69fa860">

- Bronze: For scores of 10 or greater but less than , the end screen will turn bronze.

<img width="1266" alt="Screenshot 2024-10-15 at 1 00 01 PM" src="https://github.com/user-attachments/assets/79e71a0b-fac3-4728-9a59-211d6112722a">

- Silver: If the score is 20 or greater but less than 10, the end screen will be silver.

<img width="1267" alt="Screenshot 2024-10-15 at 12 59 24 PM" src="https://github.com/user-attachments/assets/476881cc-0c1a-41d3-a4a4-c557c04487c8">

- Gold: For scores of 35 or above, the end screen colour will be gold.

<img width="1279" alt="Screenshot 2024-10-15 at 1 22 23 PM" src="https://github.com/user-attachments/assets/23eb7a65-b7bd-4045-a2f9-e25051997235">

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

UML Diagram for the main Classes (Bird, Coin, Pipe and Spike)

<img width="934" alt="Screenshot 2024-09-10 at 5 17 55 PM" src="https://github.com/user-attachments/assets/db28337d-5396-4bbd-bd09-36a2b5469d06">

UML Diagram for Rendering (Background, Bird, Coin, Pipe and Spike)

<img width="1476" alt="Screenshot 2024-09-10 at 9 00 25 PM" src="https://github.com/user-attachments/assets/8e8d453d-7189-4742-87ef-db3355892424">

### Testing Plans
For a comprehensive overview of the testing approach, including details on the classes that have been tested as well as those that remain to be tested, please refer to the [Birdie-Dash Testing Plan Wiki](https://github.com/UQcsse3200/2024-studio-2/wiki/Testing-Plan-%E2%80%90-BirdieDash-Mini-Game)