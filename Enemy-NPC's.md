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

## Enemy NPC Documentation ## 
A list of enemy NPCs implemented in the game, as well as their respective stats, specific implementations and other details can be found below.
 * [Chicken (Enemy NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Chicken-(Enemy-NPC))
 * [Frog (Enemy NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Frog-(Enemy-NPC))
 * [Monkey (Enemy NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Monkey-(Enemy-NPC))
 * [Bear (Enemy NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Bear-(Enemy-NPC))
 * [Pigeon (Enemy NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Pigeon-(Enemy-NPC))
 * [Eel (Enemy NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Eel-(Enemy-NPC))
 * [Macaw (Enemy NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Macaw-(Enemy-NPC))
 * [Bee (Enemy NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Bee-(Enemy-NPC))
 * [BigSawFish (Enemy NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Big-Saw-Fish-(Enemy-NPC))


Enemies are spawned into the [ForestGameArea](https://github.com/UQcsse3200/2024-studio-2/blob/main/source/core/src/main/com/csse3200/game/areas/ForestGameArea.java), which consists of 3 different regions: Land, Water, and Air. Enemies only spawn in their appropriate region, meaning all land animals such as bears and monkeys only spawn in the land area, all water animals such as the eel and frog only spawn in the water area, and all air animals such as the pigeon and macaw only spawn in the air region. A supplier is used to generate entities of the selected enemy type and spawns them randomly within the specified area. The number of enemies spawned is determined in the configuration settings. This method of generation ensures that enemies are spawned in a way that is challenging for the player while keeping the game novel. 
The amount of enemies are determined by the spawn configurations:
 
```java public int NUM_CHICKENS;
    public int NUM_FROGS;
    public int NUM_MONKEYS;
    public int NUM_BEARS; ...
```

The numbers for each enemy type are defined in the `entitySpawn` json file:
```java "NUM_CHICKENS" : 4,
  "NUM_FROGS" : 4,
  "NUM_MONKEYS" : 5,
  "NUM_BEARS" : 4, ... 
```
## Programming Guide
For specifics about how to develop and use Enemy NPCs in game see [Enemy NPCs Programming Guide](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-NPCs-Programming-Guide)
