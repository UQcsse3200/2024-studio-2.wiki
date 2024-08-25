# Overview #

The game features a range of Friendly Non-Playable Characters (NPCs) designed to enhance the immersive experience for the player and contribute to the game's dynamic environment. The game currently includes the following NPCs: Cow, Lion, Turtle, Snake, and Eagle. Some NPCs may interact directly with the player giving helpful hints and may provide quests to the player. They do not possess a bounce box, but play a crucial role in the gameplay, avoiding other entities and moving around in a natural manner.
 
## Extra Documentation ## 
Details specific to the NPCs, including their respective quests and progression tasks, as well the interactive dialogue box can be found below.
 * [Cow (NPC)](Cow (NPC))
 * [Lion (NPC)](Lion (NPC))
 * [Turtle (NPC)](Turtle (NPC))
 * [Snake (NPC)](Snake (NPC))
 * [Eagle (NPC)](Eagle (NPC))

## Key Components ## 

### AI and Behaviour ### 
Each NPC is controlled by a simple AI system responsible for managing its movement and avoidance behaviours. The AI ensures that NPCs navigate the game world realistically, avoiding obstacles and other entities while engaging in their designated routines.

Details on the AI can be found here: [NPC AI Details](https://github.com/UQcsse3200/2024-studio-2/wiki/AI)

Interactive Dialogue Box For Aiding Quest Progression
Each NPC has an entity-specific message that appears in a message box, with buttons to accomodate switching between the displayed messages. This feature is crucial for the main functionality of the NPCs: providing hints and progression quests.

Details on the Dialogue Box can be found here: [Dialogue Box (NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Dialogue-Box)

###  Environmental Interaction ### 
NPCs do not initiate interaction with the player. Instead, they add to the overall atmosphere of the game and reflect natural behaviour. The player can interact with NPCs that have been designed to deliver quests and/or progression hints.

### Pixel-Art Design ### 
The NPCs are designed with a pixel-art aesthetic that matches the game's visual style, making them visually cohesive with the rest of the world.

## Example NPC: Turtle
A simple NPC implementation:
```java
public static Entity createTurtle(Entity target, List<Entity> enemies) {
    Entity turtle = createFriendlyBaseNPC(target, enemies);
    TurtleConfig config = configs.turtle;

    // Will need to replace sprites for turtle instead of the ghost.
    AnimationRenderComponent animator =
            new AnimationRenderComponent(
                    ServiceLocator.getResourceService().getAsset("images/ghost.atlas", TextureAtlas.class));
    animator.addAnimation("float", 0.1f, Animation.PlayMode.LOOP);

    turtle
            .addComponent(new CombatStatsComponent(config.health, config.baseAttack))
            .addComponent(animator)
            .addComponent(new FriendlyNPCAnimationController());

    turtle.getComponent(AnimationRenderComponent.class).scaleEntity();

    return turtle;
  }
```

1. `createFriendlyBaseNPC` initializes common base properties between all friendly NPCS.
2. `TurtleConfig` provides specific settings for the Turtle, such as health and attack stats.
3. `AnimationRenderComponent` is used to manage the Turtle NPC's animations.
4. `CombatStatsComponent` and `FriendlyNPCAnimationController` are added to handle combat attributes and animation events.
- `FriendlyNPCAnimationController` listens for specific events to trigger animations, such as when the Turtle is wandering.

### TurtleConfig Class ### 
Below is a simple class outlining the Turtle's configurations, including the NPCs `favouritefood`, `health` and `baseAttack` stats. All NPCs have a similar class, with differing values for their corresponding statistics.

```java
public class TurtleConfig extends BaseEntityConfig {
    public String favouriteFood = "Algae";

    public int health = 20;

    public int baseAttack = 0;
}
```

### NPC Configurations ### 
NPCS are configured using the `NPCConfigs` class, which holds various configuration settings for different types of NPCs. This class is responsible for loading and providing access to these configurations, which are defined in JSON files.
```java
public class NPCConfigs {
  public BaseEntityConfig ghost = new BaseEntityConfig();
  public GhostKingConfig ghostKing = new GhostKingConfig();
  public CowConfig cow = new CowConfig();
  public LionConfig lion = new LionConfig();
  public TurtleConfig turtle = new TurtleConfig();
  public EagleConfig eagle = new EagleConfig();
}
```
We can see the configurations for all the NPCs above. This class is used by the `NPCFactory` to create NPC entities with the appropriate settings.

This class is crucial for managing NPCs, allowing for easy configuration and management of the multiple NPC types included in the game. Each NPC type will have its own set of parameters such as health, attack power, which are all specified in the respective configuration classes (CowConfig, TurtleConfig, etc.).

## Testing Plan ## 
- **Creation:** Ensure NPC's are created properly with correct stats and components
- **Movement:** Verify NPC moves correctly 
- **Interaction:** Ensure NPCs can interact with player when required 
- Check that animations and NPC creations work properly 

Refer to the following for specific testing methods:
- [Cow Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Cow-Testing)
- [Lion Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Lion-Testing)
- [Turtle Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Turtle-Testing)
- [Snake Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Snake-Testing)
- [Eagle Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Eagle-Testing)
## UML Diagram ## 
