A non-playable character (NPC) of a snake. The snake comes from the land kingdom and may provide useful hints on storyline progression, or provide a way for quests to be given to the player. A Snake will free roam around the map and pause when in close proximity to the player.


# Base NPC Attributes
 - Health: 30
 - Base Attack: 0
 - baseHint: ["HHIISSSSSSS, I am the mighty Snake of the Jungle!","You look very tasty and I am very hungry","Go play a game and collect me some apples...","/msOr I will eat you whole!"]

 - animalName: "Snake"
 - soundPath: ["sounds/snake-hiss.wav"]
 - spritePath: "images/snake.atlas"
 - AnimationSpeed: 0.1f

## Key Components ## 

### Message Box ### 
This entity has an event listener that activates when it pauses near the player, triggering the `initiateDialogue` function. This function displays a dialogue box using the `DialogueChatService` and plays the NPC's designated sound bite. This interaction mechanism ensures that the NPC can communicate hints or quest information in an engaging manner.

### Drawing Snake ###
Details on Snake animation <br>
![Cow copy](https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/snake.png)

### Testing Plan ###
[Snake Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Snake-Testing)