# Overview #

The game features a range of Friendly Non-Playable Characters (NPCs) designed to enhance the immersive experience for the player and contribute to the game's dynamic environment. The game currently includes the following NPCs: Cow, Lion, Turtle, Snake, and Eagle. Some NPCs may interact directly with the player giving helpful hints and may provide quests to the player. They do not possess a bounce box, but play a crucial role in the gameplay, avoiding other entities and moving around in a natural manner.
 
## Extra Documentation ## 
Details specific to the NPCs, including their respective quests and progression tasks, as well the interactive dialogue box can be found below.
 * [Cow (NPC)](Cow (NPC))
 * [Lion (NPC)](Lion (NPC))
 * [Turtle (NPC)](Turtle (NPC))
 * [Snake (NPC)](Snake (NPC))
 * [Eagle (NPC)](Eagle (NPC))
 * [Fish (NPC)](Fish (NPC))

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
- [Fish Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Fish-Testing)

There were some additional non specific entity tests as seen below:
1. **Initiate Dialogue with Sound**:
   - **Verifies**: Dialogue initiation updates text and plays sounds.
   - **Checks**: Text update and sound playback with volume and looping settings.

2. **End Dialogue**:
   - **Verifies**: Ending dialogue hides the current overlay.

## UML Diagram ## 
![Configs_UML_v2](https://github.com/user-attachments/assets/85850392-5104-458b-965e-817341dc64d6)

### UML Diagram: NPC Configuration and Factory Design

#### **Class `BaseEntityConfig`**:
- **Attributes**:
  - `health`: The health points of the entity, defaulting to 1.
  - `baseAttack`: The base attack strength of the entity, defaulting to 0.
  - `animalName`: (Protected) The name of the animal.
  - `baseHint`: (Protected) Array of hint strings related to the entity.
  - `soundPath`: (Protected) Array of paths for the entity's sounds.
- **Methods**:
  - `getSoundPath()`: Returns the paths to the entity's sound files.
  - `getHealth()`: Returns the entity's health points.
  - `getAnimalName()`: Returns the animal's name.
  - `getBaseAttack()`: Returns the entity's base attack value.
  - `getBaseHint()`: Returns the hint strings.

#### **Class `NPCConfigs`**:
- **Attributes**:
  - Instances of various entity configurations such as `GhostKingConfig`, `CowConfig`, `LionConfig`, `TurtleConfig`, `EagleConfig`, and `SnakeConfig`.

#### **Class `NPCFactory`**:
- **Attributes**:
  - `configs`: Static instance of `NPCConfigs` holding all NPC configurations.
- **Methods**:
  - `createBaseNPC(Entity target)`: Creates a base NPC entity.
  - `createFriendlyBaseNPC(Entity target, List<Entity> enemies)`: Creates a friendly base NPC entity.
  - `createGhost(Entity target)`: Creates a Ghost NPC.
  - `createGhostKing(Entity target)`: Creates a Ghost King NPC.
  - `createCow(Entity target, List<Entity> enemies)`: Creates a Cow NPC.
  - `createLion(Entity target, List<Entity> enemies)`: Creates a Lion NPC.
  - `createTurtle(Entity target, List<Entity> enemies)`: Creates a Turtle NPC.
  - `createEagle(Entity target, List<Entity> enemies)`: Creates an Eagle NPC.
  - `createSnake(Entity target, List<Entity> enemies)`: Creates a Snake NPC.

#### **Class `Entity`**:
- **Methods**:
  - `addComponent(Component component)`: Adds a component to the entity.

#### **Class `EntityChatService`**:
- **Methods**:
  - `updateText(String[] text)`: Updates the chat overlay with new text.
  - `disposeCurrentOverlay()`: Disposes of the current chat overlay.

#### **Class `ServiceLocator`**:
- **Methods**:
  - `getEntityChatService()`: Provides access to the `EntityChatService`.
  - `getRenderService()`: Provides access to the `RenderService`.
  - `getResourceService()`: Provides access to the `ResourceService`.

### Relationships:
- The `NPCFactory` class **uses** the `NPCConfigs` class to access various configurations.
- The `NPCFactory` class **depends** on `Entity` for creating NPC instances and on `ServiceLocator` to access required services.
- The `EntityChatService` class is used within the context of NPC interactions for handling dialogues.

This diagram illustrates the clear separation between configuration data and the logic responsible for creating NPCs, allowing for easy extension and maintenance of NPC types in the game.
***
![ChatOverlay_EntityChatService_UML_v2](https://github.com/user-attachments/assets/1b9cac30-f9f9-4991-8d28-6b6f6e491741)

### UML Diagram: Entity Chat Service and Chat Overlay

This UML diagram represents the interaction between the `EntityChatService` and the `ChatOverlay` components within the game. The design is organised into two primary packages: `com.csse3200.game.entities` and `com.csse3200.game.ui`.

#### 1. **Package: `com.csse3200.game.entities`**

This package contains the `EntityChatService` class, which is responsible for managing chat overlays within the game.

- **`EntityChatService`**:
  - **Attributes**:
    - `static final Logger logger`: A logger instance used for logging purposes.
    - `ChatOverlay currentOverlay`: The current chat overlay being displayed.
  - **Methods**:
    - `EntityChatService()`: Constructor that initialises the `EntityChatService` object.
    - `void disposeCurrentOverlay()`: Disposes of the current chat overlay if one exists.
    - `void updateText(String[] text)`: Updates the chat overlay with new text, replacing the current overlay.

- **Relationships**:
  - `EntityChatService` **uses**:
    - `ChatOverlay`: To manage and display chat overlays.
    - `Logger`: For logging activities.
    - `LoggerFactory`: To create the logger instance.

#### 2. **Package: `com.csse3200.game.ui`**

This package contains the `ChatOverlay` class, which handles the display and interaction of chat messages in the game.

- **`ChatOverlay`**:
  - **Attributes**:
    - `Stage stage`: The stage used to display UI elements.
    - `Skin skin`: A skin for styling the UI components.
    - `Texture backgroundTexture`: The texture used for the background of the chat overlay.
    - `Image backgroundImage`: An image created from the background texture.
    - `Label label`: A label for displaying chat messages or hints.
    - `TextButton forwardButton`: A button for navigating to the next chat message.
    - `TextButton backwardButton`: A button for navigating to the previous chat message.
    - `final int screenWidth`: The width of the screen, used to position elements.
    - `String[] hints`: An array of strings containing hints or messages to display.
    - `int currentHint`: An index that tracks the current hint being displayed.
  - **Methods**:
    - `ChatOverlay(String[] labelText)`: Constructor that initialises the chat overlay with the provided text.
    - `void createBackgroundImage(String backgroundPath, float desiredHeight)`: Creates and positions the background image for the chat overlay.
    - `void createButtons(float labelX, float labelY, float newWidth)`: Creates the navigation buttons for the chat overlay.
    - `void handleForwardButtonClick()`: Handles the logic when the forward button is clicked.
    - `void handleBackwardButtonClick()`: Handles the logic when the backward button is clicked.
    - `void dispose()`: Disposes of resources used by the chat overlay.

- **Relationships**:
  - `ChatOverlay` **uses**:
    - `Stage`: To render UI elements.
    - `Skin`: To apply styles to UI components.
    - `Texture`: For managing the background image texture.
    - `Image`: To display the background image.
    - `Label`: To display chat text.
    - `TextButton`: For forward and backward navigation buttons.
    - `InputListener`: To handle user input for the buttons.
    - `TextureRegionDrawable`: For creating drawable regions from textures.
    - `Gdx`: To access global game resources.
    - `ServiceLocator`: To retrieve services needed by the overlay.
    - `Align`: To align UI components within the overlay.

This diagram illustrates the integration between the `EntityChatService` and `ChatOverlay` classes, highlighting the responsibilities and dependencies within the chat system of the game.
