# Overview #
The game includes a variety of Friendly Non-Playable Characters (NPCs) designed to enhance the immersive experience and contribute to the game's dynamic environment. These NPCs — such as Cow, Lion, Turtle, Snake, Eagle, Fish and Magpie — provide atmosphere, interact with players by giving helpful hints, may offer quests and provide items. NPCs do not have collision boxes, allowing them to move freely and interact naturally with the game world. 

## Friendly NPC Behaviours 
To simulate natural wild animal behavior, the animals in the game display various behaviors and transition between states based on the situation. These behaviors are implemented as tasks that can be assigned to the [AITaskComponent](https://github.com/UQcsse3200/2024-studio-2/wiki/AI). You can find more information on how to implement custom behaviors here. The behaviors are listed below in ascending order of priority (e.g., Interested takes precedence over Wandering).

### Wandering
Wandering is the most basic type of behaviour the friendly NPCs may exhibit, animals in a wandering state move around a certain position at their defined speed with no clear goal.

### Pausing
Pausing occurs when a player is within visible range of the entity, causing the NPC to move towards the player until they're in speaking range. When they are in speaking range of the player the entity will stop moving. 

### Avoiding 
When an enemy is in the visible range of a FNPC, they will do their best to avoid the enemy by running away.   

### Entity Conversion (Enemy NPC to Friendly NPC)
Once an enemy NPC has been beat by the player, it is transformed into a friendly NPC which will accompany the player throughout the game, helping them with combat and game progression. This means that extra FNPCs will be added throughout gameplay. Details on the enemy conversion can be found here: [Enemy Conversion to Friendly Upon Defeat](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-Converting-to-Friendly-Upon-Defeat)

### Dialogue Box
Every friendly entity offers dialogue to the player, whether it's useful or not. This helps shape the characters' personalities and adds depth to their interactions, enhancing the overall dynamics of the game. When the dialogue box appears the retrospective NPC also speaks, playing a realistic noise. For more information about how the Dialogue Box works, refer to this link: [Dialogue Box (NPC)](https://github.com/UQcsse3200/2024-studio-2/wiki/Dialogue-Box)

### Entity-Specific Documentation 
Each entity has unique characteristics like whether they provide general game hints, quest specific hints, drop items that can prove fruitful later etc. Their details can be found below: 

<div align="center">

| NPC    | Image                                                                 | Documentation Link                                             |
|--------|-----------------------------------------------------------------------|----------------------------------------------------------------|
| Cow    | <img src="https://github.com/user-attachments/assets/480fb2a6-c699-4533-9644-3462d7596bc5" width="100">  | [Cow Documentation](Cow (NPC))                                  |
| Lion   | <img src="https://github.com/user-attachments/assets/5e7f3aa3-42cd-48d1-8831-a514d2adffe7" width="100">  | [Lion Documentation](Lion (NPC))                                |
| Turtle | <img src="https://github.com/user-attachments/assets/83441800-6146-41bd-a226-bd20efe10e03" width="100">  | [Turtle Documentation](Turtle (NPC))                            |
| Snake  | <img src="https://github.com/user-attachments/assets/7382c37e-ed1b-422c-9d38-d7a9e61f3620" width="100">  | [Snake Documentation](Snake (NPC))                              |
| Eagle  | <img src="https://github.com/user-attachments/assets/01d907e7-69bd-441d-8a1c-7b754a9eefca" width="100">  | [Eagle Documentation](Eagle (NPC))                              |
| Fish   | <img src="https://github.com/user-attachments/assets/9ce2f41d-8f48-4e6d-a2e7-a76998d2a09d" width="100">  | [Fish Documentation](Fish (NPC))                                |
| Magpie | <img src="https://github.com/user-attachments/assets/6ecadc9b-e79a-4e5c-aefc-71b3b40b30f4" width="100">  | [Magpie Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Magpie) |

</div>

As the player defeats enemies, more friendly NPC's are at one's disposal as in the [Enemy Conversion to Friendly Upon Defeat](https://github.com/UQcsse3200/2024-studio-2/wiki/Enemy-Converting-to-Friendly-Upon-Defeat). An example of this is: 

<div align="center">

| Enemy NPC | Friendly NPC | Documentation Link |
|-----------|--------------|--------------------|
| <img src="https://github.com/user-attachments/assets/7e9a59ef-2956-4eec-a68b-ff9f06573e3f" width="100"> | <img src="https://github.com/user-attachments/assets/e5ddd4f4-09eb-469e-aae9-b415f08f172b" width="100"> | [Monkey Documentation](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-Monkey) |

</div>

### Pixel-Art Design ### 
The NPCs are designed with a pixel-art aesthetic that matches the game's visual style, making them visually cohesive with the rest of the world.

## Programming Guide
For specifics about how to develop and use FNPCs in game see [Friendly NPC Programming Guide](https://github.com/UQcsse3200/2024-studio-2/wiki/Friendly-NPC-Programming-Guide)



