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
Each NPC has an entity-specific message that appears in a message box, with buttons to accommodate switching between the displayed messages. This feature is crucial for the main functionality of the NPCs: providing hints and progression quests.

Details on the Dialogue Box can be found here: [Dialogue Box (NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Dialogue-Box)
Details on how the Entities access the Dialogue box can be found here: [Service Locator (EntityChatService)](https://github.com/UQcsse3200/2024-studio-2/wiki/Service-Locator)

###  Environmental Interaction ### 
NPCs do not initiate interaction with the player. Instead, they add to the overall atmosphere of the game and reflect natural behaviour. The player can interact with NPCs that have been designed to deliver quests and/or progression hints.

### Pixel-Art Design ### 
The NPCs are designed with a pixel-art aesthetic that matches the game's visual style, making them visually cohesive with the rest of the world.

## Example NPC: Turtle
A simple NPC implementation:
```java
  /**
   * Creates a Turtle NPC.
   */
  public static Entity createTurtle(Entity target, List<Entity> enemies) {
    TurtleConfig config = configs.turtle;
    return createFriendlyNPC(target, enemies, config);
  }
```

It is important to note that on the forest game area the sounds need to be loaded separately:

```java
  public void unloadAssets() {
    logger.debug("Unloading assets");
    ResourceService resourceService = ServiceLocator.getResourceService();
    resourceService.unloadAssets(forestTextures);
    resourceService.unloadAssets(forestTextureAtlases);
    resourceService.unloadAssets(forestSounds);
    for (String[] sounds : soundArrays) {
      resourceService.unloadAssets(sounds);
    }
    resourceService.unloadAssets(forestMusic);
  }
```
Where soundArrays is 
```java
  private static final List<String[]> soundArrays = List.of(
          new String[] {"sounds/mooing-cow.mp3"},
          new String[] {"sounds/tiger-roar.mp3"},
          new String[] {"sounds/turtle-hiss.mp3"},
          new String[] {"sounds/snake-hiss.mp3"},
          new String[] {"sounds/eagle-scream.mp3"}
  );

```

1. `createFriendlyBaseNPC` initialises common base properties between all friendly NPCS. This includes attaching entities for the sound and EnitytChatService
2. `TurtleConfig` provides specific settings for the Turtle, such as health and attack stats.

### TurtleConfig Class ### 
Below is a simple class outlining the Turtle's configurations, including the NPCs 'baseAttack', 'animalName', etc. All NPCs have a similar class, with differing values for their corresponding statistics as demonstrated by inheriting from BaseEntityConfig. This allowed for far more flexible implementation of the code above.

```java
public class TurtleConfig extends BaseEntityConfig {
    protected TurtleConfig() {
        this.baseHint = new String[]{"Welcome to Animal Kingdom!", "I am Tilly the Turtle."};
        this.spritePath = "images/turtle.atlas";
        this.animationSpeed = 0.5f;
        this.soundPath = new String[] {"sounds/turtle-hiss.mp3"};
        this.health = 20;
        this.baseAttack = 0;
        this.animalName = "Turtle";
    }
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
- **Creation:** Ensure NPCs are created properly with correct stats and components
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
![NPC_and_Configs_UML](https://github.com/user-attachments/assets/e6a82b0b-3ea1-40c9-886f-696f2d7a49c2)
### Overview

The following UML diagram represents the structure of the **NPC Configuration and Factory** in the game. The diagram is divided into two main packages: `com.csse3200.game.entities.configs` and `com.csse3200.game.entities.factories`. These packages contain classes responsible for configuring various non-playable characters (NPCs) and for creating instances of these NPCs during the game.

### Package: `com.csse3200.game.entities.configs`

This package contains the configuration classes for different NPCs in the game. All these configurations inherit from the `BaseEntityConfig` class.

#### `BaseEntityConfig`

- **Attributes:**
  - `+int health = 1`: The health value of the entity.
  - `+int baseAttack = 0`: The base attack value of the entity.
  - `#String animalName = ""`: The name of the entity (specific to animals).
  - `#String[] baseHint = null`: Array of hints related to the entity.
  - `#String spritePath = null`: Sprite path related to the entity.
  - `#float animationSpeed = 0.1f`: Sprite path related to the entity.
  - `#String[] soundPath = null`: Array of sound paths related to the entity.

- **Methods:**
  - `#BaseEntityConfig()`: Constructor for the class.
  - `+String getSpritePath()`: Returns the sprite path associated with the entity.
  - `+float getAnimationSpeed()`: Returns the animation speed associated with the entity.
  - `+String[] getSoundPath()`: Returns the sound paths associated with the entity.
  - `+int getHealth()`: Returns the health of the entity.
  - `+String getAnimalName()`: Returns the animal name of the entity.
  - `+int getBaseAttack()`: Returns the base attack value of the entity.
  - `+String[] getBaseHint()`: Returns the hints associated with the entity.

#### Derived Classes

The following classes inherit from `BaseEntityConfig` and are used to configure specific NPC types:

- **`CowConfig`**
  - `+CowConfig()`: Constructor specific to Cow configuration.
  
- **`GhostKingConfig`**
  - `+GhostKingConfig()`: Constructor specific to Ghost King configuration.
  
- **`LionConfig`**
  - `+LionConfig()`: Constructor specific to Lion configuration.
  
- **`TurtleConfig`**
  - `+TurtleConfig()`: Constructor specific to Turtle configuration.
  
- **`EagleConfig`**
  - `+EagleConfig()`: Constructor specific to Eagle configuration.
  
- **`SnakeConfig`**
  - `+SnakeConfig()`: Constructor specific to Snake configuration.

#### `NPCConfigs`

This class aggregates all the different NPC configurations. It has attributes representing each type of NPC:

- **Attributes:**
  - `+BaseEntityConfig ghost`: Configuration for a generic ghost.
  - `+GhostKingConfig ghostKing`: Configuration for the Ghost King.
  - `+CowConfig cow`: Configuration for a cow.
  - `+LionConfig lion`: Configuration for a lion.
  - `+TurtleConfig turtle`: Configuration for a turtle.
  - `+EagleConfig eagle`: Configuration for an eagle.
  - `+SnakeConfig snake`: Configuration for a snake.

### Package: `com.csse3200.game.entities.factories`

This package contains the factory class responsible for creating NPC instances using the configurations provided in the `com.csse3200.game.entities.configs` package.

#### `NPCFactory`

- **Attributes:**
  - `-NPCConfigs configs`: Reference to `NPCConfigs` which contains all the configurations.

- **Methods:**
  - `+Entity createGhost(Entity target)`: Creates a ghost NPC.
  - `+Entity createGhostKing(Entity target)`: Creates a Ghost King NPC.
  - `+Entity createCow(Entity target, List<Entity> enemies)`: Creates a cow NPC.
  - `+Entity createLion(Entity target, List<Entity> enemies)`: Creates a lion NPC.
  - `+Entity createTurtle(Entity target, List<Entity> enemies)`: Creates a turtle NPC.
  - `+Entity createEagle(Entity target, List<Entity> enemies)`: Creates an eagle NPC.
  - `+Entity createSnake(Entity target, List<Entity> enemies)`: Creates a snake NPC.
  - `+Entity createFriendlyNPC(Entity target, List<Entity> enemies, String atlasPath, float animationSpeed, BaseEntityConfig config)`: Creates a friendly NPC with specific parameters.
  - `+Entity createFriendlyBaseNPC(Entity target, List<Entity> enemies)`: Creates a basic friendly NPC.
  - `+Entity createBaseNPC(Entity target)`: Creates a basic NPC.

### Relationships

- **`NPCFactory` → `NPCConfigs`**: The `NPCFactory` class uses the `NPCConfigs` class to access the various configurations for NPC creation.
- **`NPCFactory` → `BaseEntityConfig`**: The factory methods in `NPCFactory` create instances of NPCs using the `BaseEntityConfig` and its derived classes.

Overall, this UML diagram provides a clear representation of how NPC configurations are structured and utilised within the game's entity system. By separating the configuration from the creation logic, the system is designed to be flexible and maintainable, allowing for easy adjustments or extensions to NPC behaviour and attributes.

***

![ChatOverlay_EntityChatService_UML](https://github.com/user-attachments/assets/6d627ae7-7f2c-4cc2-99d5-88010b1c49c9)

## UML Diagram: Chat Overlay and Entity Chat Service

This UML diagram provides an overview of the `ChatOverlay` and `EntityChatService` classes in the game, detailing their structure and interactions with other components.

### **Class Descriptions**

- **`com.badlogic.gdx.scenes.scene2d.Stage`**: Represents the stage where UI elements are rendered.
- **`com.badlogic.gdx.scenes.scene2d.ui.Skin`**: Manages the styling of UI components.
- **`com.badlogic.gdx.scenes.scene2d.ui.Label`**: Displays text within the UI.
- **`com.badlogic.gdx.scenes.scene2d.ui.TextButton`**: Provides clickable button functionality.
- **`com.badlogic.gdx.scenes.scene2d.ui.Image`**: Displays images within the UI.
- **`com.badlogic.gdx.graphics.Texture`**: Represents textures used for rendering images.

### **Package: `com.csse3200.game.ui`**

- **`ChatOverlay`**: Controls the chat interface in the game.
  - **Attributes**:
    - `stage`: The UI stage for rendering elements.
    - `skin`: The visual skin for UI components.
    - `backgroundTexture`: Texture for the background image.
    - `backgroundImage`: Background image for the overlay.
    - `label`: Text label for displaying messages.
    - `forwardButton`, `backwardButton`: Buttons for navigating chat history.
    - `screenWidth`: Width of the screen.
    - `hints`: Array of hint texts.
    - `currentHint`: Index of the currently displayed hint.
  - **Methods**:
    - `ChatOverlay(String[] labelText)`: Initialises the overlay with the provided labels.
    - `createBackgroundImage(String backgroundPath, float desiredHeight)`: Sets up the background image.
    - `createButtons(float labelX, float labelY, float newWidth)`: Configures and positions navigation buttons.
    - `handleForwardButtonClick()`: Handles forward button clicks.
    - `handleBackwardButtonClick()`: Handles backward button clicks.
    - `dispose()`: Cleans up resources.

### **Package: `com.csse3200.game.entities`**

- **`EntityChatService`**: Manages chat overlays for game entities.
  - **Attributes**:
    - `logger`: Logger for debugging and tracking events.
    - `currentOverlay`: The active chat overlay.
  - **Methods**:
    - `EntityChatService()`: Constructs the chat service.
    - `disposeCurrentOverlay()`: Disposes of the current overlay.
    - `updateText(String[] text)`: Updates the overlay with new text.

### **Relationships**

- **`EntityChatService`** uses **`ChatOverlay`**: Indicates that `EntityChatService` creates and manages instances of `ChatOverlay`.
- **`ChatOverlay`** depends on **`Stage`**, **`Skin`**, **`Label`**, **`TextButton`**, **`Image`**, and **`Texture`**: Shows the UI components that `ChatOverlay` utilises for rendering and interaction.

This diagram helps to visualise the design and interactions between the chat UI and entity management components in the game.
