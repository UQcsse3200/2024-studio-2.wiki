A non-playable character (NPC) of a turtle. The turtle comes from the water kingdom and may provide useful hints on storyline progression, or provide a way for quests to be given to the player. Turtles will free roam around the map and pause when in close proximity to the player.

# Base NPC Attributes
 - Health: 20
 - Base Attack: 0
 - baseHint: {"Welcome to Animal Kingdom!", "I am Tilly the Turtle."}
 - animalName: "Turtle"
 - soundPath: {"sounds/turtle-hiss.mp3"}
 - spritePath: "images/turtle.atlas"
 - AnimationSpeed: 0.5f

## Key Components ## 

### Message Box ### 
This entity has an event listener for when it is paused by a character's proximity. On initial pause the FNPC triggers initiateDialogue which creates a dialogue box from the DialogueBoxService and initiates that animals sound bite. 

### Drawing Turtle ###
Details on Turtle animation <br>
![Turtle copy](https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/turtle.png)

### Testing Plan ###
[Turtle Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Turtle-Testing)