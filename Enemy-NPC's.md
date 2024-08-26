# Overview #

The enemy NPC feature will introduce dynamic and challenging opponents and diverse animal types that increase in stat difficulty as the player progresses through levels. Enemies will spawn and then initiate battles when within a certain radius, and each animal type will have unique abilities and potentially super effective moves. Defeated enemies will drop items, and players will face a new set of enemies in each elemental kingdom, ensuring a fresh and exciting experience.
 
## Enemy NPC Documentation ## 
A list of enemy NPCs implemented in the game, as well as their respective stats, attacks and other details can be found below.
 * [Chicken (Enemy NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Chicken-(Enemy-NPC))
 * [Frog (Enemy NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Frog-(Enemy-NPC))

## Feature Components ##
### NPC Design ###
The NPC enemy design will be consistent using pixel art for enemies which aligning with the game's aesthetic and style guidelines. Unique and recognisable enemy character sprites will be used, collaborating with the design committee and studio to ensure consistency with the game's vision.

### Player Interaction
Enemy NPCs remain invisible and dormant until the player enters a designated proximity radius, at which point they spawn and give chase. Upon reaching a specific distance from the player, they engage the player in battle (developed in conjunction with the combat feature team). 
Details about each sub-feature functionality can be found below: 
 * [Enemy NPC Spawns](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-NPC-Spawns)
 * [Enemy NPC Player Detection](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-NPC-Player-Detection)
 * [Initiating Combat with Player](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-NPC-Combat-Initiation)

## Enemy NPC Implementation ##
### Example Chicken NPC ###
Enemies are under the NPC category and is configured through NPC configs, where enemy configs inherits Base Entity. 
Configurations:
``` java 
public class NPCConfigs {
  public BaseEntityConfig ghost = new BaseEntityConfig();
  public GhostKingConfig ghostKing = new GhostKingConfig();
  public ChickenConfig chicken = new ChickenConfig();
  public FrogConfig frog = new FrogConfig();
} 
```

Implementation for a basic new enemy entity:
```java
public static Entity createChicken(Entity target) {
    // Create a new entity called chicken that accepts the target's properties
    Entity chicken = createBaseNPC(target);
    BaseEntityConfig config = configs.chicken; //references chicken configs (i.e. stats);
```

## Testing Plan ##
We plan to test the following sub-feature functionalities visually and using JUnit tests:
 * Enemy Creation
    * All enemy NPCs are created properly with corresponding stats and show up in game 
    * Animations are loaded correctly
 * Enemy Spawn
    * Enemy NPCs correctly change visibility states depending on player vicinity 
 * Player Detection
    * Enemy NPCs correctly detect and react to player
 * Combat Initiation
    * Enemy NPCs initiate combat depending on player vicinity and correctly triggers the combat functionality
## UML Diagram ##
https://app.diagrams.net/?src=about#G13Lg-GFjGIDFUxJXVp2gWFWbUtIachVYz#%7B%22pageId%22%3A%22dXNSxf_BK2U--S1mxvdj%22%7D