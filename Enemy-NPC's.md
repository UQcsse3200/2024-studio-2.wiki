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

## Feature Components ##
### NPC Design ###
The NPC enemy design will be consistent using pixel art for enemies which aligning with the game's aesthetic and style guidelines. Unique and recognisable enemy character sprites will be used, collaborating with the design committee and studio to ensure consistency with the game's vision.

### Player Interaction
Enemy NPCs remain invisible and dormant until the player enters a designated proximity radius, at which point they spawn and give chase. Upon reaching a specific distance from the player, they engage the player in battle (developed in conjunction with the combat feature team).
An [enemy cut screen](https://github.com/UQcsse3200/2024-studio-2/wiki/Transition-to-Combat-Screen-for-Enemy-NPCs) displaying the enemy's stats - attack and health, is displayed before combat is engaged. 

Details about each sub-feature functionality can be found below: 
 * [Enemy NPC Spawns](https://github.com/UQcsse3200/2024-studio-2/wiki/Spawn-animation)
 * [Enemy NPC Player Detection](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-NPC-Player-Detection)
 * [Initiating Combat with Player](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-NPC-Combat-Initiation)
 * [Enemy Converting to Friendly Upon Defeat](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-Converting-to-Friendly-Upon-Defeat)
 * [Enemy Animation in Combat](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat-Animal-Animations)

### Statistics
As mentioned earlier, each enemy has slightly different statistics, and as the game progresses, the general strength of enemies will increase. Enemies have four base statistics:  

* **Health**: an enemy endures more hits.
* **baseAttack**: an enemy deals more damage with each attack.
* **baseDefense**: an enemy has a higher success rate when blocking an attack.
* **Speed**: an enemy attacks faster and is more likely to parry attacks.
* [**Experience**](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-NPCs-Experience): an enemy has an associated experience value that is transferred to the player upon defeat.

On each enemy spawn, these statistics (except for speed) will be altered by around 10%. So for example, if an enemies baseAttack is 50 then the actual in game value will be between 45 and 55. Note that these values will always be a round integer. 

Generally, these statistics will be reflected in the type of enemy animal. For example, a chicken has low health, attack and defense but is moderately fast. Whereas a bear has high health and attack, moderate defense and fairly low speed.

As mentioned earlier the general strength of enemies is increased as the game progresses, but within each kingdom (forest, aquatic and aerial) there is also a gradient in animal strength. There will be 4-5 enemy types in each kingdom and there will be varying overall strength between them. In the forest, for example, the chicken is the weakest overall animal, then the monkey, frog and the bear is the strongest. Note that 'strength' here is defined as the sum of all the enemy base stats.

The speed stat is implemented so that a speed of 0.5 is defined as 50 in the enemyNPCs.json file. This is because speed is defined as an int value, but we need to define some speed as a float value, such as 0.5.

To see how these statistics will function in battle, refer to the [Combat Wiki](https://github.com/UQcsse3200/2024-studio-2/wiki/Combat).  <br />
To see the specific statistic for each enemy NPC, refer to the [Enemy NPC Statistics Wiki](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-NPC-Statistics)

## Enemy NPC Implementation ##
Types of enemies: 
```java 
private enum EnemyType {
    FROG,
    CHICKEN,
    MONKEY,
    BEAR;
  }
```
Example implementation of Base Enemy to create a new enemy NPC of Monkey type: 
```java
Entity monkey = createBaseEnemy(playerEntity, EnemyType.MONKEY);
```
Create Base Enemy Function:
``` java 
private static Entity createBaseEnemy(Entity target, EnemyType type) {
    AITaskComponent aiComponent = new AITaskComponent();

    if (type == EnemyType.MONKEY) {
      aiComponent.addTask(new SpecialWanderTask(new Vector2(2f, 2f), 2f));
      aiComponent.addTask(new RunTask(target, 10, 3f));
    } else {
      aiComponent.addTask(new WanderTask(new Vector2(2f, 2f), 2f));
      aiComponent.addTask(new ChaseTask(target, 10, 3f, 4f));
    }

    Entity npc =
        new Entity()
            .addComponent(new PhysicsComponent())
            .addComponent(new PhysicsMovementComponent())
            .addComponent(new ColliderComponent())
            .addComponent(new HitboxComponent().setLayer(PhysicsLayer.NPC))
            .addComponent(new TouchAttackComponent(PhysicsLayer.PLAYER))
            .addComponent(aiComponent);

    PhysicsUtils.setScaledCollider(npc, 0.9f, 0.4f);
    return npc;
  }
```

## Testing Plan ##
### Sprint 1 ###
#### Sub-Feature Functionalities to be Tested & Validated ####
- Enemy creation
- Enemies show up in the game
- Animations are loaded correctly
- Enemies spawn correctly
- Enemy NPCs rise from the ground based on player vicinity
- Player Detection
- Enemy NPCs correctly detect and react to the player
- Combat Initiation
- Enemy NPCs initiate combat depending on player vicinity.

#### Testing Methods ####
* Visual Testing through running the game to ensure that: 
  * Enemy NPCs have spawned in the correct locations.
  * Animations and textures have loaded for the monkey, chicken and frog.
  * Combat is initiated when a player collides with an enemy.
  * Run task makes the owner (monkey) run from player.

* JUnit Tests to cover entity behaviour and event triggers (see [Enemy NPC Test Cases](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-NPC-Test-Cases))
### [Sprint 2 Test Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Sprint-2-Test-Plan) ###
The test plan for Sprint 2 outlines the approach and scope for testing the latest iteration of the Enemy NPCs and functionalities and features implemented. The plan focuses on ensuring that the new features and functionality implemented during this sprint meet the required quality and functionality standards. By identifying key test areas, outlining the testing approach, and estimating resource requirements, this plan documents the testing done on these functionalities to ensure that all important aspects of this feature are thoroughly validated.

### [Sprint 3 Test Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Sprint-3-Test-Plan) ###
The test plan for Sprint 3 details the strategy and scope for testing the latest iteration of the Enemy NPCs and their implemented functionalities and features. This plan is centered on verifying that the new features and functionalities introduced during this sprint, specifically regarding Enemy NPC interactions (such as the BlindBearTask and Bee spawning from hives) align with the necessary quality and performance standards. By highlighting critical test areas, outlining the testing methodology, and estimating resource needs, this document records the testing conducted on these functionalities to ensure that all significant aspects of the feature are thoroughly validated.

## UML Diagram ##
<img width="1056" alt="image" src="https://github.com/user-attachments/assets/5c353cf1-dd14-4c55-9bd5-0f6f5b31d824">

## Sequence Diagram ## 
![Sequence Diagram (EnemyNPCs)](https://github.com/user-attachments/assets/b367e2d6-709c-4fe8-b71c-8b7084a92ccd)



