A non-playable character (NPC) of a lion. The lion comes from the land kingdom and may provide useful hints on storyline progression or provide a way for quests to be given to the player. Lions will free-roam around the map and pause when in close proximity to the player.

# Base NPC Attributes
 - Health: 40
 - Base Attack: 0
 - baseHint: {"Welcome to Animal Kingdom!", "I am Lenny the Lion."}
 - animalName: "Lion"
 - soundPath: "sounds/tiger-roar.wav"
 - spritePath: "images/lion.atlas"
 - AnimationSpeed: 0.2f

## Key Components ## 

### Message Box ### 
This entity has an event listener for when it is paused by a character's proximity. On initial pause the FNPC triggers initiateDialogue which creates a dialogue box from the DialogueBoxService and initiates that animals sound bite. 

### Drawing Lion ###
Details on Lion animation <br>
![Cow copy](https://github.com/UQcsse3200/2024-studio-2/blob/4-friendly-animals-npcs/source/core/assets/images/lion.png)

### Testing Plan ###
[Lion Testing Plan](https://github.com/UQcsse3200/2024-studio-2/wiki/Lion-Testing)