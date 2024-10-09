# Overview #
The game includes a variety of Friendly Non-Playable Characters (NPCs) designed to enhance the immersive experience and contribute to the game's dynamic environment. These NPCs — such as Cow, Lion, Turtle, Snake, Eagle, Fish and Magpie — provide atmosphere, interact with players by giving helpful hints, may offer quests and provide items. NPCs do not have collision boxes, allowing them to move freely and interact naturally with the game world. 

## Friendly NPC Behaviours 
To simulate natural wild animal behavior, the animals in the game display various behaviors and transition between states based on the situation. These behaviors are implemented as tasks that can be assigned to the [AITaskComponent](https://github.com/UQcsse3200/2024-studio-2/wiki/AI). You can find more information on how to implement custom behaviors here. The behaviors are listed below in ascending order of priority (e.g., Interested takes precedence over Wandering).

### Wandering
Wandering is the most basic type of behaviour the friendly NPCs may exhibit, animals in a wandering state move around a certain position at their defined speed with no clear goal.

### Pausing
Pausing occurs when a player is within visible range of the entity, causing the NPC to move towards the player until they're in speaking range. When they are in speaking range of the player the entity will stop moving. 

### Avoiding 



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



