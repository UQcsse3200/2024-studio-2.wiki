# Overview #

The enemy NPC feature will introduce dynamic and challenging opponents and diverse animal types that increase in stat difficulty as the player progresses through levels. Enemies will spawn and then initiate battles when within a certain radius, and each animal type will have unique abilities and potentially super effective moves. Defeated enemies will drop items, and players will face a new set of enemies in each element
al kingdom, ensuring a fresh and exciting experience.

## Entity-Specific Documentation 
Each entity has unique characteristics like whether they attack or shock player by throwing items, drop items that can prove fruitful later etc. Their details can be found below: 

### Land Enemies ###
In the land area, players will encounter various enemies, each with unique characteristics and abilities. These enemies include:

<div align="center">

| NPC    | Image                                                                 | Documentation Link                                             |
|--------|-----------------------------------------------------------------------|----------------------------------------------------------------|
| Chicken    | <img src="https://github.com/user-attachments/assets/6a414d08-3903-46c8-b7be-d0835a6df39d" width="100">  | [Chicken Documentation](ChickenEnemy (NPC))                                  |
| Monkey | <img src="https://github.com/user-attachments/assets/bbf79db9-7990-4ec2-95f1-83cd04046b1f" width="100">  | [Monkey Documentation](Monkey (NPC))                            |
| Bear  | <img src="https://github.com/user-attachments/assets/7f728eb8-1d75-4d28-a236-4b60e81e6fb9" width="100">  | [Bear Documentation](Bear (NPC))                              |                         |
</div>

### Underwater Enemies ###
In the water area, enemies have adapted to the aquatic environment, offering unique challenges:

<div align="center">

| NPC    | Image                                                                 | Documentation Link                                             |
|--------|-----------------------------------------------------------------------|----------------------------------------------------------------|
| Frog   | <img src="https://github.com/user-attachments/assets/c901355f-6324-4df3-b410-25170ae51367" width="100">  | [Frog Documentation](Frog (NPC))           |
| Eel   | <img src="https://github.com/user-attachments/assets/79fe59dc-4da0-407c-b647-75ac62265c5a" width="100">  | [Eel Documentation](Eel (NPC))                                |
| BigSawFish | <img src="https://github.com/user-attachments/assets/81bf8735-349f-4cb2-9392-e9cbe3b0ab5d" width="100">  | [BigSawFish Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/BigSawFish) |
| Octopus | <img src="https://github.com/user-attachments/assets/6aa10f5c-0ecc-4d4d-9620-62db1c76889a" width="100">  | [Octopus Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Octopus) |
</div>

### Sky Enemies ###
Sky enemies take advantage of aerial mobility, offering unique tactics to challenge players:

<div align="center">

| NPC    | Image                                                                 | Documentation Link                                             |
|--------|-----------------------------------------------------------------------|----------------------------------------------------------------|
| Bee | <img src="https://github.com/user-attachments/assets/734a6ffa-fc57-4d28-bdc1-761b6e99920f" width="100">  | [Bee Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Bee) |
| Pigeon  | <img src="https://github.com/user-attachments/assets/6b723003-6163-4ec8-9548-86e2754c6258" width="100">  | [Pigeon Documentation](Pigeon (NPC))     
| Macaw | <img src="https://github.com/user-attachments/assets/8a3ef7ec-3469-41d6-ae14-8b4f8df94f2d" width="100">  | [Macaw Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Macaw) |
</div>

## Programming Guide
For specifics about how to develop and use Enemy NPCs in game see [Enemy NPCs Programming Guide](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-NPCs-Programming-Guide)

## Testing Plan
The [testing plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-NPCs-Testing-Plan) for the game project will focus on a combination of unit tests, integration tests, and visual testing. The primary goal is to ensure that key features, such as cutscenes, enemy interactions, and animations, function correctly without introducing new bugs. Visual testing will confirm that the cutscenes and animations display properly, while regression tests will ensure that changes made during refactoring do not break existing functionality. Additionally, playtesting will be used to verify that gameplay behaves as expected in various scenarios.

