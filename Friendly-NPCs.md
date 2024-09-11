# Overview #
The game includes a variety of Friendly Non-Playable Characters (NPCs) designed to enhance the immersive experience and contribute to the game's dynamic environment. These NPCs — such as Cow, Lion, Turtle, Snake, Eagle, Fish and Magpie — provide atmosphere, interact with players by giving helpful hints, and may offer quests. NPCs do not have collision boxes, allowing them to move freely and interact naturally with the game world. 

The updated NPC spawning system in the game now utilises JSON configuration files to manage NPC attributes, behaviours, and assets. This approach allows for greater flexibility and ease of maintenance, as NPC properties are defined externally rather than hard-coded in the game.

### Key Changes
* **NPC Configuration:** NPCs are now configured using JSON files located in the configs/ directory. Each NPC type (e.g., Cow, Lion, Turtle) has specific configurations stored in NPCs.json.
* **Dynamic Creation:** NPC entities are dynamically created in the game using the NPCFactory class. This factory reads the JSON configurations and initialises NPC entities with the appropriate components and behaviours.

## Extra Documentation ## 
Details specific to the NPCs, including their respective quests and progression tasks, as well the interactive dialogue box can be found below.
 * [Cow (NPC)](Cow (NPC))
 * [Lion (NPC)](Lion (NPC))
 * [Turtle (NPC)](Turtle (NPC))
 * [Snake (NPC)](Snake (NPC))
 * [Eagle (NPC)](Eagle (NPC))
 * [Fish (NPC)](Fish (NPC))
 * [Magpie (NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Magpie)

## Key Components ## 

### AI and Behaviour ### 
Each NPC is controlled by a simple AI system responsible for managing its movement and avoidance behaviours. The AI ensures that NPCs navigate the game world realistically, avoiding obstacles and other entities while engaging in their designated routines.

Details on the AI can be found here: [NPC AI Details](https://github.com/UQcsse3200/2024-studio-2/wiki/AI)

### Dialogue Box
A dialogue box is used to deliver hints and mini-games to the player. Details can be found here: [Dialogue Box (NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Dialogue-Box)

Details on how the Entities access the Dialogue box can be found here: [Service Locator (DialogueBoxService)](https://github.com/UQcsse3200/2024-studio-2/wiki/Service-Locator)

### Entity Conversion (Enemy NPCs)
Once an enemy NPC has been beat by the player, it is transformed into a friendly NPC which will accompany the player throughout the game, helping them with combat and game-progression. This means that extra FNPCs will be added throughout gameplay. 

Details on the enemy conversion can be found here: [Enemy Converting to Friendly Upon Defeat](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-Converting-to-Friendly-Upon-Defeat)

###  Environmental Interaction ### 
NPCs do not initiate interaction with the player. Instead, they add to the overall atmosphere of the game and reflect natural behaviour. The player can interact with NPCs that have been designed to deliver quests and/or progression hints.

### Pixel-Art Design ### 
The NPCs are designed with a pixel-art aesthetic that matches the game's visual style, making them visually cohesive with the rest of the world.

## JSON Configuration
Each NPC type is defined in JSON format with specific attributes such as:

* **Animation:** Defines the animation paths and speed.
* **Sound Effects:** Specifies paths to sound assets that play during interactions.
* **Behaviour:** Includes AI tasks such as wandering, avoiding enemies, or pausing.

### Example JSON snippet for a lion NPC:
```json

"cow": {
  "baseHint": [["Moo there, adventurer! Welcome to the kingdom.",
    "We will be your guides",
    "but before you can roam free...",
    "you must complete the first steps and 2 step quests."]],
  "spritePath": "images/Cow.atlas",
  "animationSpeed": 0.2,
  "soundPath": ["sounds/mooing-cow.wav"],
  "animalName": "Cow"
}
```
### Sound and Atlas Storage 
**sounds.json**
```json 
{
  "gameSounds" : [
    "sounds/aus-magpie.wav",
    "sounds/mooing-cow.wav", // sound for cow example
    "sounds/tiger-roar.wav",
    "sounds/turtle-hiss.wav",
    "sounds/snake-hiss.wav",
    "sounds/FishBubble.wav",
    "sounds/eagle-scream.wav",
    "sounds/QuestComplete.wav",
    "sounds/Impact4.ogg"
  ],
  "gameMusic" : [
    "sounds/BGM_03_mp3.mp3",
    "sounds/heartbeat.mp3"
  ],
  "backgroundMusic" : "sounds/BGM_03_mp3.mp3"
}
```
**textures.json**
```json
{ // ... rest of the textures for other components
  "forestTextureAtlases" : [
    "images/terrain_iso_grass.atlas",
    "images/chicken.atlas",
    "images/frog.atlas",
    "images/monkey.atlas",
    "images/Cow.atlas", // cow gif/atlas
    "images/Fish.atlas",
    "images/snake.atlas",
    "images/lion.atlas",
    "images/eagle.atlas",
    "images/turtle.atlas",
    "images/magpie.atlas",
    "images/final_boss_kangaroo.atlas"
  ]
}
```
## Updated NPC Factory Methods
* **Factory Structure:** NPCFactory contains methods like createCow, createFish, createLion, etc. Each method fetches the relevant configuration from the JSON file and passes it to a base creation method.
* **Component Addition:** Each NPC is equipped with essential components such as PhysicsComponent, AITaskComponent, AnimationRenderComponent, and specific AI tasks like WanderTask and AvoidTask.

### Example Creation of Cow NPC
The FNPC is first set up in a base method called `createFriendlyNPC(Entity target, List<Entity> enemies, BaseFriendlyEntityConfig config)`. 
```java
private static final NPCConfigs configs =
      FileLoader.readClass(NPCConfigs.class, "configs/NPCs.json");

// ... createFriendlyNPC method 

public static Entity createCow(Entity target, List<Entity> enemies) {
    BaseFriendlyEntityConfig config = configs.cow;
    return createFriendlyNPC(target, enemies, config);
}
```

## Dialogue and Sound Integration
* **Dialogue Handling:** Each friendly NPC can initiate dialogues through the DialogueBoxService, using predefined hint texts and sound effects from their configuration.
* **Sound Effects:** The NPCs can play associated sound effects during specific events, enhancing the game's immersion.

This is all done in the `initiateDialogue(String[] animalSoundPaths, String[][] hintText)` method, which plays the NPC's corresponding sound, and initiates the dialogue by updating the dialogue box with the given text. 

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
- [Magpie Testing](https://github.com/UQcsse3200/2024-studio-2/wiki/Magpie-Testing)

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
  - `createFish(Entity target, List<Entity> enemies)`: Creates a Fish NPC.
  - `createMagpie(Entity target, List<Entity> enemies)`: Creates a Magpie NPC.

#### **Class `Entity`**:
- **Methods**:
  - `addComponent(Component component)`: Adds a component to the entity.

#### **Class `DialogueBoxService`**:
- **Methods**:
  - `updateText(String[][] text)`: Updates the chat overlay with new text.
  - `disposeCurrentOverlay()`: Disposes of the current chat overlay.

#### **Class `ServiceLocator`**:
- **Methods**:
  - `getDialogueBoxService()`: Provides access to the `DialogueBoxService`.
  - `getRenderService()`: Provides access to the `RenderService`.
  - `getResourceService()`: Provides access to the `ResourceService`.

### Relationships:
- The `NPCFactory` class **uses** the `NPCConfigs` class to access various configurations.
- The `NPCFactory` class **depends** on `Entity` for creating NPC instances and on `ServiceLocator` to access required services.
- The `DialogueBoxService` class is used within the context of NPC interactions for handling dialogues.

This diagram illustrates the clear separation between configuration data and the logic responsible for creating NPCs, allowing for easy extension and maintenance of NPC types in the game.
***
![DialogueBox_DialogueBoxService_UML_v2](https://github.com/user-attachments/assets/1b9cac30-f9f9-4991-8d28-6b6f6e491741)

### UML Diagram: Entity Chat Service and Chat Overlay

This UML diagram represents the interaction between the `DialogueBoxService` and the `DialogueBox` components within the game. The design is organised into two primary packages: `com.csse3200.game.entities` and `com.csse3200.game.ui`.

#### 1. **Package: `com.csse3200.game.entities`**

This package contains the `DialogueBoxService` class, which is responsible for managing chat overlays within the game.

- **`DialogueBoxService`**:
  - **Attributes**:
    - `static final Logger logger`: A logger instance used for logging purposes.
    - `DialogueBox currentOverlay`: The current chat overlay being displayed.
  - **Methods**:
    - `DialogueBoxService()`: Constructor that initialises the `DialogueBoxService` object.
    - `void disposeCurrentOverlay()`: Disposes of the current chat overlay if one exists.
    - `void updateText(String[][] text)`: Updates the chat overlay with new text, replacing the current overlay.
    - `void updateText(String[] text)`: Updates the chat overlay with new text, replacing the current overlay.

- **Relationships**:
  - `DialogueBoxService` **uses**:
    - `DialogueBox`: To manage and display chat overlays.
    - `Logger`: For logging activities.
    - `LoggerFactory`: To create the logger instance.

#### 2. **Package: `com.csse3200.game.ui`**

This package contains the `DialogueBox` class, which handles the display and interaction of chat messages in the game.

- **`DialogueBox`**:
  - **Attributes**:
    - `Stage stage`: The stage used to display UI elements.
    - `Skin skin`: A skin for styling the UI components.
    - `Texture backgroundTexture`: The texture used for the background of the chat overlay.
    - `Image backgroundImage`: An image created from the background texture.
    - `Label label`: A label for displaying chat messages or hints.
    - `TextButton forwardButton`: A button for navigating to the next chat message.
    - `TextButton backwardButton`: A button for navigating to the previous chat message.
    - `final int screenWidth`: The width of the screen, used to position elements.
    - `String[][] hints`: An array of strings containing hints or messages to display.
    - `int currentHint`: An index that tracks the current hint being displayed.
  - **Methods**:
    - `DialogueBox(String[][] labelText)`: Constructor that initialises the chat overlay with the provided text.
    - `void createBackgroundImage(String backgroundPath, float desiredHeight)`: Creates and positions the background image for the chat overlay.
    - `void createButtons(float labelX, float labelY, float newWidth)`: Creates the navigation buttons for the chat overlay.
    - `void handleForwardButtonClick()`: Handles the logic when the forward button is clicked.
    - `void handleBackwardButtonClick()`: Handles the logic when the backward button is clicked.
    - `void dispose()`: Disposes of resources used by the chat overlay.

- **Relationships**:
  - `DialogueBox` **uses**:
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

This diagram illustrates the integration between the `DialogueBoxService` and `DialogueBox` classes, highlighting the responsibilities and dependencies within the chat system of the game.
