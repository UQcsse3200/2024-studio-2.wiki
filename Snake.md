A non-playable character (NPC) of a snake. The snake comes from the land kingdom and may provide useful hints on storyline progression, or provide a way for quests to be given to the player. A Snake will free roam around the map and pause when in close proximity to the player.


# Base NPC Attributes
 - Health: 30
 - Base Attack: 0
 - baseHint: {"Welcome to Animal Kingdom!", "I am Sam the Snake."}
 - animalName: "Snake"
 - soundPath: {"sounds/snake-hiss.mp3"}
 - spritePath: "images/snake.atlas"
 - AnimationSpeed: 0.1f

## Key Components ## 

### Message Box ### 
This entity has an event listener for when it is paused by a character's proximity. On initial pause the FNPC triggers initiateDialogue which creates a dialogue box from the ChatEntityService and initiates that animals sound bite. 

### Quest and Progression Hints ###
* The quest information is collected from the QuestManager which is passed through the event handler in the pause task as it is entity-specific and needs to only occur when paused.
* Each FNPC is able to give out hints which may help guide the player in the quest they are progressing though. They also may give out some general hints for the game.


### Drawing Snake ###
Details on Snake animation <br>
![Cow copy](https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/snake.png)

### Testing Plan ###
[Snake Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Snake-Testing)