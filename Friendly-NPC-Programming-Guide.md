The creation of each friendly NPC is handled by `NPCFactory.json` and follows the factory design pattern. Each specific entity follows Composite Pattern which allows components to be added to the entity. This allowed for flexibility in building complex objects from simple ones, i.e., an entity.

## JSON Configuration
Each NPC type is defined in JSON format from `NPCs.json` file, with specific attributes such as:

* **spritePath:** Defines the animation path for the entity.
* **animationSpeed:** Specifies the speed in which to play the animation.
* **soundPath:** The directory to the .wav file that plays when you speak to the entity.
* **animalName:** Specifies the animal's name.
* **itemProbability:** Specifies the probability in which to drop an item after speaking to the entity. It is important to note that `handleConditionalDrop` must be used when wanting an animal to drop an item. 

An example for this json can be seen below:
```json
  "magpie": {
    "baseHint": [["I LOVE GOLD!!"]],
    "spritePath": "images/friendly_npcs/magpie.atlas",
    "animationSpeed": 0.2,
    "soundPath": ["sounds/aus-magpie.wav"],
    "animalName": "Magpie",
    "itemProbability": 0.0
    }
```

# Sounds and Atlas registration
In order to use sounds and atlas' in the game, they must first be registered with the ResourceService. The sounds for the main game screen are stored in `sounds.json` and the atlas' are stored in `textures.json` and read by the FileLoader. It is crucial to add the directories too here, for example:

<div align="center">
  <table>
    <tr>
      <th>textures.json Example</th>
      <th>sounds.json Example</th>
    </tr>
    <tr>
      <td>
        <pre>
{
  "forestTextureAtlases": [
    ...,
    "images/magpie.atlas",
    ...
  ]
}
        </pre>
      </td>
      <td>
        <pre>
{
  "gameSounds": [
    ...,
    "sounds/aus-magpie.wav",
    ...
  ]
}
        </pre>
      </td>
    </tr>
  </table>
</div>

# Dialogue and Sound Integration
Each friendly entity is equipped with an event listener that triggers the `updateText` function in `DialogueBoxService`, ensuring dialogue boxes appear at the right moments during gameplay. The event listener follows the format `PauseStart%s`, where `%s` is dynamically replaced by the animal's name, as specified in its respective configuration component.

When the event is triggered, it invokes `initiateDialogue`, which not only updates the dialogue box but also plays a corresponding sound to simulate the animal "talking." This creates a more immersive experience by synchronising dialogue and sound with the entity's behavior.

# Example Entity Creation 
Now the magpie's information is stored and registered in the system it is possible to create one and put it on the game map. An example of this is: 
```java
  public static Entity createMagpie(Entity target, List<Entity> enemies) {
    BaseFriendlyEntityConfig config = configs.magpie;
    return createFriendlyNPC(target, enemies, config);
  }
```

As previously mentioned in the [Friendly NPC Guide](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-NPCs) some entities have the option to drop items. This is done by adding a function call to `handleConditionalDrop` like in this example: 

```java
  private static final NPCConfigs configs =
      FileLoader.readClass(NPCConfigs.class, "configs/NPCs.json");

  ...

  public static Entity createFish(Entity target, List<Entity> enemies) {
    BaseFriendlyEntityConfig config = configs.fish;
    Entity fish = createFriendlyNPC(target, enemies, config);
    handleConditionalDrop(fish, target);
    return fish;
  }
```

This adds an event listener to the specific entity that listens for the completion of a pause interaction, triggering the item drop once the interaction is finished.


## TODO FIX THIS UP
Details on how the Entities access the Dialogue box can be found here: [Service Locator (DialogueBoxService)](https://github.com/UQcsse3200/2024-studio-2/wiki/Service-Locator)

### Key Changes
* **NPC Configuration:** NPCs are now configured using JSON files located in the configs/ directory. Each NPC type (e.g., Cow, Lion, Turtle) has specific configurations stored in NPCs.json.
* **Dynamic Creation:** NPC entities are dynamically created in the game using the NPCFactory class. This factory reads the JSON configurations and initialises NPC entities with the appropriate components and behaviours.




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
  - `Vector2(float x, float y)`: Constructor to initialise a new `Vector2` with x and y coordinates.

### Class `RandomUtils`:
- **Methods:**
  - `random(GridPoint2 minPos, GridPoint2 maxPos)`: Generates a random position between the specified minimum and maximum grid points.

### Relationships:
- **`ForestGameArea`** calls **`NPCFactory`** to create new NPCs such as chickens, frogs, monkeys, and bears.
- **`ForestGameArea`** uses **`Entity`** to interact with the entities in the game and obtain their position via `getPosition()`.
- **`ForestGameArea`** uses **`Vector2`** to handle the positions of NPCs.
- **`ForestGameArea`** utilises **`RandomUtils`** to generate random spawn positions within a specific range.
- **`Entity`** interacts with **`Vector2`** to retrieve its positional data.

> **Note**: This diagram provides a partial view of the `ForestGameArea` class and its associated relationships. The full class contains additional attributes and methods not covered in this diagram.