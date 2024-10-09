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

## Programming Guide
For specifics about how to develop and use FNPCs in game see [Friendly NPC Programming Guide](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-NPC-Programming-Guide)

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
![NPCConfig_and_Factory_Design](https://github.com/user-attachments/assets/88e86ebb-f3bf-4837-b43a-2b8cb6ee2d93)

***

### UML Diagram: NPC Configuration and Factory Design
### Class `BaseEntityConfig`:
- #### Attributes:
    * `health`: The health points of the entity, defaulting to 1.
    * `hunger`: The hunger level of the entity.
    * `defense`: The defense rating of the entity.
    * `speed`: The speed of the entity.
    * `experience`: The experience points gained from interacting with the entity.
    * `isPlayer`: Boolean indicating if the entity is a player.
    * `isEnemy`: Integer indicating if the entity is an enemy.
    * `spritePath`: The path to the entity’s sprite image.
    * `animationSpeed`: The speed at which the entity's animation plays.
    * `soundPath`: Array of paths to the entity’s sound files.
- #### Methods:
    * `getSpritePath()`: Returns the path to the entity's sprite image.
    * `isFriendly()`: Returns whether the entity is friendly.
    * `setFriendly(boolean friendly)`: Sets whether the entity is friendly.
    * `getAnimationSpeed()`: Returns the speed of the entity's animation.
    * `getSoundPath()`: Returns the paths to the entity's sound files.
### Class BaseFriendlyEntityConfig:
- #### Attributes:
    * `health`: The health points of the friendly entity.
    * `hunger`: The hunger level of the friendly entity.
    * `baseAttack`: The base attack strength of the friendly entity.
    * `strength`: The strength of the friendly entity.
    * `speed`: The speed of the friendly entity.
    * `experience`: The experience points associated with the friendly entity.
    * `hints`: Map of hint levels to hint strings.
    * `hintLevel`: Current hint level.
    * `currentHint`: The current hint being used.
    * `animalName`: The name of the animal represented by the entity.
    * `baseHint`: Array of base hint strings.
    * `spritePath`: Path to the entity’s sprite image.
    * `animationSpeed`: Speed of the entity's animation.
    * `soundPath`: Array of paths for the entity’s sounds.
- #### Methods:
    * `getStringHintLevel()`: Returns the hint level as strings.
    * `incrementHintLevel()`: Increments the hint level.
    * `getSpritePath()`: Returns the path to the entity's sprite image.
    * `setSpritePath(String spritePath)`: Sets the path to the entity's sprite image.
    * `getAnimationSpeed()`: Returns the speed of the entity's animation.
    * `setSoundPath(String[] soundPath)`: Sets the paths for the entity's sounds.
    * `getHealth()`: Returns the health points of the friendly entity.
    * `getAnimalName()`: Returns the name of the animal.
    * `getBaseAttack()`: Returns the base attack strength.
    * `getBaseHint()`: Returns the base hint strings.
    * `setBaseHint(String[] baseHint)`: Sets the base hint strings.
    * `restartCurrentHint()`: Resets the current hint to the initial state.
    * `setHealth(int health)`: Sets the health points of the friendly entity.
    * `getHunger()`: Returns the hunger level.
    * `setHunger(int hunger)`: Sets the hunger level.
    * `setBaseAttack(int baseAttack)`: Sets the base attack strength.
    * `getStrength()`: Returns the strength of the entity.
    * `setStrength(int strength)`: Sets the strength of the entity.
    * `getDefense()`: Returns the defense rating.
    * `setDefense(int defense)`: Sets the defense rating.
    * `getSpeed()`: Returns the speed of the entity.
    * `setSpeed(int speed)`: Sets the speed of the entity.
    * `getExperience()`: Returns the experience points.
    * `setExperience(int experience)`: Sets the experience points.
### Class `BaseEnemyEntityConfig`:
- #### Attributes:
    * `health`: The health points of the enemy entity.
    * `hunger`: The hunger level of the enemy entity.
    * `baseAttack`: The base attack strength of the enemy entity.
    * `strength`: The strength of the enemy entity.
    * `speed`: The speed of the enemy entity.
    * `experience`: The experience points associated with the enemy entity.
- #### Methods:
    * `getHealth()`: Returns the health points of the enemy entity.
    * `setHealth(int health)`: Sets the health points of the enemy entity.
    * `getHunger()`: Returns the hunger level.
    * `setHunger(int hunger)`: Sets the hunger level.
    * `getBaseAttack()`: Returns the base attack strength.
    * `setBaseAttack(int baseAttack)`: Sets the base attack strength.
    * `getStrength()`: Returns the strength of the enemy entity.
    * `setStrength(int strength)`: Sets the strength of the enemy entity.
    * `getDefense()`: Returns the defense rating.
    * `setDefense(int defense)`: Sets the defense rating.
    * `getSpeed()`: Returns the speed of the enemy entity.
    * `setSpeed(int speed)`: Sets the speed of the enemy entity.
    * `getExperience()`: Returns the experience points.
    * `setExperience(int experience)`: Sets the experience points.
### Class `NPCConfigs`:
- #### Attributes:
    * `BaseEntityConfig base`: Base configuration for all entities.
    * `BaseFriendlyEntityConfig cow`: Configuration for Cow NPC.
    * `BaseFriendlyEntityConfig fish`: Configuration for Fish NPC.
    * `BaseFriendlyEntityConfig lion`: Configuration for Lion NPC.
    * `BaseFriendlyEntityConfig turtle`: Configuration for Turtle NPC.
    * `BaseFriendlyEntityConfig eagle`: Configuration for Eagle NPC.
    * `BaseFriendlyEntityConfig snake`: Configuration for Snake NPC.
    * `BaseFriendlyEntityConfig magpie`: Configuration for Magpie NPC.
    * `BaseFriendlyEntityConfig friendlyChicken`: Configuration for Chicken NPC.
    * `BaseFriendlyEntityConfig friendlyFrog`: Configuration for Frog NPC.
    * `BaseFriendlyEntityConfig friendlyMonkey`: Configuration for Monkey NPC.
    * `BaseFriendlyEntityConfig friendlyBear`: Configuration for Bear NPC.
    * `BaseEnemyEntityConfig chicken`: Configuration for Chicken NPC.
    * `BaseEnemyEntityConfig frog`: Configuration for Frog NPC.
    * `BaseEnemyEntityConfig monkey`: Configuration for Monkey NPC.
    * `BaseEnemyEntityConfig bear`: Configuration for Bear NPC.
    * `BaseEnemyEntityConfig kangarooBoss`: Configuration for Kangaroo Boss NPC.
### Class `NPCFactory`:
- #### Attributes:
    * `configs`: Instance of NPCConfigs holding all NPC configurations.
- #### Methods:
    * `createCow(Entity target, List<Entity> enemies)`: Creates a Cow NPC.
    * `createFish(Entity target, List<Entity> enemies)`: Creates a Fish NPC.
    * `createLion(Entity target, List<Entity> enemies)`: Creates a Lion NPC.
    * `createTurtle(Entity target, List<Entity> enemies)`: Creates a Turtle NPC.
    * `createEagle(Entity target, List<Entity> enemies)`: Creates an Eagle NPC.
    * `createSnake(Entity target, List<Entity> enemies)`: Creates a Snake NPC.
    * `createMagpie(Entity target, List<Entity> enemies)`: Creates a Magpie NPC.
    * `createChicken(Entity target, List<Entity> enemies)`: Creates a Chicken NPC.
    * `createFrog(Entity target, List<Entity> enemies)`: Creates an Frog NPC.
    * `createMonkey(Entity target, List<Entity> enemies)`: Creates a Monkey NPC.
    * `createBear(Entity target, List<Entity> enemies)`: Creates a Bear NPC.
    * `createFriendlyNPC(Entity target, List<Entity> enemies, BaseFriendlyEntityConfig config)`: Creates a friendly NPC with specified configuration.
    * `createFriendlyBaseNPC(Entity target, List<Entity> enemies)`: Creates a base friendly NPC.
    * `initiateDialogue(String[] animalSoundPaths, String[] hintText)`: Initiates a dialogue with the NPC.
    * `endDialogue()`: Ends the current dialogue.

### Class `Entity`:
- #### Methods:
    * `addComponent(Component component)`: Adds a component to the entity.

### Class `DialogueBoxService`:
- #### Methods:
    * `updateText(String[][] text)`: Updates the chat overlay with new text.
    * `disposeCurrentOverlay()`: Disposes of the current chat overlay.

### Class `ServiceLocator`:
- #### Methods:
    * `getDialogueBoxService()`: Provides access to the DialogueBoxService.
    * `getRenderService()`: Provides access to the RenderService.
    * `getResourceService()`: Provides access to the ResourceService.

### Relationships:
* The `NPCFactory` class uses the `NPCConfigs` class to access various configurations.
* The `NPCFactory` class depends on `Entity` for creating NPC instances and on `ServiceLocator` to access required services.
* The `DialogueBoxService` class is used within the context of NPC interactions for handling dialogues.

This diagram illustrates the clear separation between configuration data and the logic responsible for creating NPCs, allowing for easy extension and maintenance of NPC types in the game.

***
![v2-DialoguBoxService-and-Related-Classes-UML](https://github.com/user-attachments/assets/a177cf03-b9d5-4436-9dd5-2aa163282607)

### UML Diagram: DialogueBoxService and ItemProximityTask

### Class `DialogueBoxService`:
- #### Attributes:
    * `logger`: Logger for logging debug and error messages.
    * `currentOverlay`: The current dialogue box overlay being displayed.
    * `hints`: A 2D array of strings containing hints to be displayed in the dialogue box.
- #### Methods:
    * `DialogueBoxService(Stage stage)`: Constructor that initialises the service with a stage.
    * `String[][] getHints()`: Returns the array of hints.
    * `DialogueBox getCurrentOverlay()`: Returns the current dialogue box overlay.
    * `void disposeCurrentOverlay()`: Disposes of the current dialogue box overlay.
    * `void hideCurrentOverlay()`: Hides the current dialogue box overlay.
    * `void updateText(String[][] text)`: Updates the text displayed in the dialogue box.
    * `void updateText(String[] text)`: Updates the text displayed in the dialogue box (overloaded).
  
### Class `DialogueBox`:
- #### Methods:
    * `DialogueBox(Stage stage)`: Constructor that initialises the dialogue box with a stage.
    * `void dispose()`: Disposes of the dialogue box.
    * `void hideDialogueBox()`: Hides the dialogue box.
    * `void showDialogueBox(String[][] text)`: Shows the dialogue box with the specified text.

### Class `ItemProximityTask`:
- #### Attributes:
    * `logger`: Logger for logging debug and error messages.
    * `item`: The item to be picked up when in proximity.
    * `itemPickedUp`: Boolean flag indicating if the item has been picked up.
- #### Methods:
    * `ItemProximityTask(Entity target, int priority, float proximityThreshold, AbstractItem item)`: Constructor initialising the task with a target entity, priority, proximity threshold, and item.
    * `void start()`: Starts the task and adds an event listener for item pick-up.
    * `void addToInventory()`: Adds the item to the player's inventory if in proximity.
    * `int getPriority()`: Returns the priority of the task based on item proximity or pick-up status.
    * `void handleTargetMovedAway()`: Handles the case when the target moves away, hiding the dialogue overlay.
    * `void handleTargetMovedClose()`: Updates the dialogue box with information about the item when the target moves close.
    * `boolean hasPlayerPickedUpNearItem()`: Checks if the item has been picked up by the player.

### Class `PlayerInventoryDisplay`:
- #### Methods:
    * `boolean hasSpaceFor()`: Checks if there is space in the player's inventory for a new item.
    * `void addItem(AbstractItem item)`: Adds the specified item to the inventory.

### Class `EventHandler`:
- #### Methods:
    * `String getLastTriggeredEvent()`: Returns the last triggered event.

### Class `AbstractItem`:
- #### Methods:
    * `String getDescription()`: Returns the description of the item.

### Class `ServiceLocator`:
- #### Methods:
    * `DialogueBoxService getDialogueBoxService()`: Provides access to the `DialogueBoxService`.
    * `void registerDialogueBoxService(DialogueBoxService service)`: Registers a new `DialogueBoxService`.
    * `RenderService getRenderService()`: Provides access to the `RenderService`.

### Class `RenderService`:
- #### Methods:
    * `Stage getStage()`: Provides access to the game stage.

### Relationships:
* The `DialogueBoxService` class uses `DialogueBox`, `Stage`, `Logger`, and `LoggerFactory`.
* The `ItemProximityTask` class interacts with `Entity`, `AbstractItem`, `PlayerInventoryDisplay`, `DialogueBoxService`, `EventHandler`, and `ServiceLocator`.
* `PlayerInventoryDisplay` handles `AbstractItem`.
* `EventHandler` and `ServiceLocator` provide necessary services and event management for `ItemProximityTask`.
* `ServiceLocator` provides instances of `DialogueBoxService` and `RenderService`, which are used by `ItemProximityTask`.

This diagram provides a comprehensive view of the components involved in managing dialogues and item interactions within the game. It clearly delineates responsibilities and interactions between classes, aiding in understanding and extending the system.

***
![EntityConversion_ForestGameArea](https://github.com/user-attachments/assets/ac7625d8-cb1d-4c33-bcaf-5587c5dae826)


### UML Diagram: Entity Conversion in ForestGameArea

### Class `ForestGameArea`:
- **Attributes:**
  - No explicit attributes are shown in this partial diagram, but the class relies on external utility classes like `RandomUtils` and `Vector2` to handle game logic.

- **Methods:**
  - `spawnConvertedNPCs(Entity defeatedEnemy)`: Spawns NPCs that have been converted after defeating an enemy.
  - `calculateSpawnPosition(Entity entity)`: Calculates a random spawn position for an entity within the game area.
  - `spawnEntityAtVector(Entity entity, Vector2 pos)`: Spawns the provided entity at the given `Vector2` position.
  - `loadAssets()`: Loads game assets, such as textures and sounds.
  - `logger.warn()`: Logs warning messages.
  - `logger.info()`: Logs informational messages.

### Class `NPCFactory`:
- **Methods:**
  - `createChicken(Entity player, List<Entity> enemies)`: Creates a chicken NPC in relation to the player and enemies.
  - `createFrog(Entity player, List<Entity> enemies)`: Creates a frog NPC in relation to the player and enemies.
  - `createMonkey(Entity player, List<Entity> enemies)`: Creates a monkey NPC in relation to the player and enemies.
  - `createBear(Entity player, List<Entity> enemies)`: Creates a bear NPC in relation to the player and enemies.

### Class `Entity`:
- **Methods:**
  - `getPosition()`: Retrieves the current position of the entity as a `Vector2`.
  - `getEnemyType()`: Returns a string indicating the type of enemy the entity represents.
  - `getEvents()`: Retrieves the event handler for the entity.

### Class `Vector2`:
- **Attributes:**
  - `x`: The x-coordinate of the position.
  - `y`: The y-coordinate of the position.

- **Methods:**
  - `Vector2(float x, float y)`: Constructor to initialize a new `Vector2` with x and y coordinates.

### Class `RandomUtils`:
- **Methods:**
  - `random(GridPoint2 minPos, GridPoint2 maxPos)`: Generates a random position between the specified minimum and maximum grid points.

### Relationships:
- **`ForestGameArea`** calls **`NPCFactory`** to create new NPCs such as chickens, frogs, monkeys, and bears.
- **`ForestGameArea`** uses **`Entity`** to interact with the entities in the game and obtain their position via `getPosition()`.
- **`ForestGameArea`** uses **`Vector2`** to handle the positions of NPCs.
- **`ForestGameArea`** utilizes **`RandomUtils`** to generate random spawn positions within a specific range.
- **`Entity`** interacts with **`Vector2`** to retrieve its positional data.

> **Note**: This diagram provides a partial view of the `ForestGameArea` class and its associated relationships. The full class contains additional attributes and methods not covered in this diagram.

